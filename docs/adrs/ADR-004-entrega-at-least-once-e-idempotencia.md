# ADR-004: Garantia de Entrega At-Least-Once com Desduplicação por X-Event-Id

## Status
Aceito

## Contexto
Em sistemas distribuídos que realizam despachos assíncronos pela rede pública, falhas de conectividade podem ocorrer após o recebimento com sucesso do payload pelo servidor de destino, mas antes da resposta HTTP 200 chegar de volta ao worker emissor (falha de ack).

Se o worker sofrer timeout ou desconexão prematura de socket, ele reclassificará o envio como falho e tentará novamente no próximo ciclo de retry. Isso significa que cenários de duplicidade de mensagens são inevitáveis na presença de retries.

Precisamos definir o contrato formal de garantia de entrega do sistema de webhooks entre:
1. *At-most-once* (no máximo uma vez): nunca duplica, mas corre o risco de perder eventos.
2. *At-least-once* (pelo menos uma vez): garante que nenhum evento seja perdido, mas mensagens duplicadas podem ser entregues.
3. *Exactly-once* (exatamente uma vez): entrega uma única vez garantida sem duplicações.

## Decisão
1. **Modelo de Entrega At-Least-Once:** O sistema de webhooks garante entrega *at-least-once*. Priorizamos a integridade do negócio (nenhum evento de mudança de status é omitido silenciosamente) em detrimento da exclusividade de entrega.
2. **Identificador Único Global (`X-Event-Id`):** Cada evento gerado na outbox receberá um UUIDv4 único imutável persistido no banco de dados e injetado no header HTTP `X-Event-Id` de todas as tentativas de despacho.
3. **Desduplicação Delegada ao Cliente:** Os sistemas clientes são formalmente orientados a implementar idempotência e desduplicação através do valor de `X-Event-Id`. Ao receber um evento cujo `X-Event-Id` já foi processado com sucesso, o cliente deve responder HTTP 200/204 sem reprocessar suas regras de negócio internas (ou atualizar idempotentemente).

## Alternativas Consideradas

### 1. Garantia At-Most-Once (Disparo Único sem Retry)
- **Descrição:** Tentar enviar apenas uma vez. Se falhar, não tenta novamente.
- **Motivo do descarte:** Inaceitável para clientes B2B críticos (como Atlas Comercial, MaxDistribuição e Nova Cargo). Perder um evento de alteração de pedido para `CANCELLED` ou `DELIVERED` geraria descompasso operacional irreparável em suas logísticas.

### 2. Tentativa de Garantia Exactly-Once com Protocolos Coordenados (ex: Two-Phase Commit distribuído)
- **Descrição:** Implementar um protocolo síncrono distribuído de coordenação de estado e handshake entre o OMS e os servidores de terceiros.
- **Motivo do descarte:** Inviável na internet pública entre sistemas heterogêneos. Introduz acoplamento de estado catastrófico, lentidão extrema e pontos únicos de falha. Padrões de mercado estabelecidos (como Stripe, GitHub, Shopify e AWS SNS) operam estritamente no modelo *at-least-once* com chave de idempotência.

## Consequências

### Positivas
- **Prevenção de Perda de Dados:** Clientes recebem todas as atualizações de estado, mesmo sob instabilidade transitória de rede.
- **Simplicidade de Protocolo:** Baseado em cabeçalhos HTTP padrão e idempotência no consumidor.
- **Alinhamento com Padrões da Indústria:** Modelo universalmente compreendido por engenheiros de software e times de integração B2B.

### Negativas / Trade-offs
- **Responsabilidade do Consumidor:** Os clientes precisam manter um armazenamento de IDs de eventos já processados (ex: Redis cache ou índice de banco de dados com TTL) para evitar efeitos colaterais de reprocessamento.
- **Necessidade de Documentação Clara:** Exige detalhamento explícito e destacado nos guias de integração do portal de desenvolvedores da empresa.
