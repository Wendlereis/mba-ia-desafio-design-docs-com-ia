# RFC-001: Sistema de Webhooks de Notificação de Pedidos (Outbound Webhooks)

## Metadados
- **Título:** Sistema de Webhooks de Notificação de Pedidos
- **Autor:** Time de Engenharia do OMS (Engenharia e Plataforma)
- **Status:** Proposto (Em Revisão)
- **Data de Submissão:** Quinta-feira, 05 de Outubro de 2026
- **Revisores:**
  - Larissa (Tech Lead)
  - Marcos (Product Manager)
  - Bruno (Engenheiro Pleno — Time de Pedidos)
  - Diego (Engenheiro Sênior — Time de Plataforma)
  - Sofia (Engenheira de Segurança)

---

## Resumo Executivo (TL;DR)
Esta RFC propõe a implementação de um subsistema de **Webhooks de Notificação de Pedidos (Outbound Webhooks)** para o Order Management System (OMS). A solução visa substituir o modelo atual de polling contínuo que parceiros B2B realizam em `GET /orders` por um modelo orientado a eventos sob demanda.

A proposta arquitetural adota o padrão **Transactional Outbox** persistido diretamente no MySQL existente, assegurando atomicidade estrita com a transação de mudança de status (`changeStatus`). Um processo desacoplado (**Worker** em polling de 2s) realiza os despachos HTTP para as URLs cadastradas com timeout de 10s. A comunicação conta com autenticação e validação de integridade via **HMAC-SHA256** com segredo dedicado e rotacionável por endpoint, transporte compulsório sob **HTTPS**, garantia de entrega **at-least-once** com chave de desduplicação `X-Event-Id`, política de retries com **backoff exponencial em 5 tentativas** (~15h de tolerância cumulativa) e isolamento de falhas definitivas em **Dead Letter Queue (DLQ)** com endpoint administrativo de reprocessamento manual.

---

## Contexto e Problema
Grandes clientes corporativos B2B (notadamente Atlas Comercial, MaxDistribuição e Nova Cargo) realizam integração crítica de fulfillment e logística com o nosso OMS. Atualmente, para detectar mudanças de estado nos pedidos (ex: quando um pedido vai para `PAID`, `PROCESSING`, `SHIPPED` ou `DELIVERED`), esses clientes realizam requisições repetitivas de polling em alta frequência na rota `GET /orders`.

Esse cenário acarreta problemas graves:
1. **Sobrecarga de Infraestrutura e Custo:** Alto volume de requisições redundantes gerando carga inútil na API e no banco MySQL.
2. **Latência de Atualização e Descompasso Logístico:** O parceiro só toma ciência do evento no próximo ciclo de polling, atrasando despacho e expedição de mercadorias.
3. **Risco Crítico de Churn Comercial:** Clientes de grande porte formalizaram risco de migração para plataformas concorrentes caso a capacidade de notificação push em tempo real (< 10 segundos) não seja entregue até o encerramento do trimestre.

A aplicação atual não possui infraestrutura de mensageria, barramentos de eventos externos nem filas configuradas.

---

## Proposta Técnica (Visão Geral da Arquitetura)
A solução proposta opera em três componentes fundamentais, respeitando as fronteiras de responsabilidade:

```
+--------------------------------------------------------------------------------+
| API Express (src/server.ts)                                                    |
|                                                                                |
|  [Cliente B2B / Admin] ---> [Rotas /webhooks] ---> Configurações Webhook (DB)  |
|                                                                                |
|  [Operador] ---> POST /orders/:id/status                                       |
|                         |                                                      |
|                         v                                                      |
|            OrderService.changeStatus (Transação SQL Única)                     |
|             |-- 1. UPDATE orders SET status = ...                              |
|             |-- 2. INSERT INTO order_status_history                            |
|             |-- 3. Débito/Estorno stock_quantity                               |
|             +-- 4. publishWebhookEvent -> INSERT INTO webhook_outbox           |
+--------------------------------------------------------------------------------+
                                       |
                                       | (Persistência MySQL ACID)
                                       v
+--------------------------------------------------------------------------------+
| MySQL Database                                                                 |
|   - webhook_endpoints (configurações, secrets, filtros de status)              |
|   - webhook_outbox (eventos pendentes, tentativas, payload snapshot)           |
|   - webhook_deliveries (histórico de envios e respostas)                       |
|   - webhook_dead_letter (eventos esgotados após 5 retries)                     |
+--------------------------------------------------------------------------------+
                                       ^
                                       | Polling a cada 2s
+--------------------------------------------------------------------------------+
| Worker Dedicado (src/worker.ts)                                                |
|                                                                                |
|   1. Busca lotes PENDING/FAILED (next_retry_at <= now())                       |
|   2. Calcula Assinatura HMAC-SHA256 (Secret do endpoint)                       |
|   3. Dispara HTTP POST (Timeout 10s, Headers: X-Event-Id, X-Signature...)      |
|   4. Sucesso (HTTP 2xx) -> Registra entrega e remove/marca concluído           |
|   5. Falha / Timeout    -> Incrementa retry com Backoff Exponencial            |
|   6. Tentativas > 5     -> Move evento para webhook_dead_letter (DLQ)          |
+--------------------------------------------------------------------------------+
```

### Principais Pilares da Proposta
1. **Gravação Transacional Atômica (Outbox):** A emissão do evento é gravada na tabela `webhook_outbox` como parte inseparável da transação que atualiza o pedido.
2. **Processamento Desacoplado:** Execução isolada em `src/worker.ts`, operando via pooling contínuo (2s) de eventos pendentes, sem concorrer por threads de I/O com a API REST.
3. **Segurança de Borda:** Assinatura criptográfica HMAC-SHA256 gerada com segredo exclusivo por endpoint, proteção contra replay attacks (`X-Timestamp`) e rotação com 24 horas de grace period.
4. **Resiliência e Recuperabilidade:** Retries automatizados com backoff exponencial (1m, 5m, 30m, 2h, 12h) e retenção em tabela dedicada de DLQ, permitindo auditoria e reprocessamento manual por usuários `ADMIN`.

---

## Alternativas Consideradas

### Alternativa 1: Disparo HTTP Síncrono direto no OrderService
* **Descrição:** Executar o envio da notificação via `fetch` diretamente dentro da execução do método `changeStatus` no fluxo HTTP de alteração de pedido.
* **Trade-off e Motivo do Descarte:** Foi descartada na reunião porque transformaria a disponibilidade de sistemas externos de terceiros em gargalo direto do nosso banco de dados. Um cliente lento travaria a transação SQL, esgotando conexões do pool do Prisma e bloqueando a atualização de outros pedidos na empresa. Em caso de queda do cliente externo, incorreria no dilema inaceitável de dar rollback em uma transação válida de negócio ou perder a notificação.

### Alternativa 2: Adoção de Broker Externo de Mensageria (ex: Redis Streams / RabbitMQ / Kafka)
* **Descrição:** Provisionar um cluster de mensageria externo para o qual o OrderService publicaria eventos e consumidores assinariam.
* **Trade-off e Motivo do Descarte:** Descartada por trazer complexidade operacional excessiva e aumento de custos de infraestrutura incompatíveis com a escala de equipe. Além disso, publicar mensagens em fila externa após um commit relacional cria o clássico problema de "dual-write" (se o commit no banco tem sucesso e a publicação na fila externa falha, o evento é perdido silenciosamente). O padrão Outbox no MySQL garante atomicidade ACID perfeita sem novas dependências de infraestrutura.

### Alternativa 3: Notificação Reativa via Triggers de Banco de Dados
* **Descrição:** Implementar triggers de banco no MySQL para notificar o processo consumidor no exato momento da inserção do registro.
* **Trade-off e Motivo do Descarte:** Descartada por limitações técnicas do MySQL, que não possui mecanismos nativos de publicação assíncrona para fora do banco (como o `LISTEN/NOTIFY` do PostgreSQL). Notificar processos externos via trigger no MySQL exigiria UDFs não confiáveis ou scripts no sistema operacional, introduzindo vulnerabilidades e pontos graves de quebra. O polling de 2s atende com sobra o SLA exigido (< 10s) com complexidade mínima.

---

## Questões em Aberto e Pontos Posteriores
1. **Rate Limiting de Saída para Clientes com Alto Volume:**
   - *Descrição:* Caso um cliente tenha dezenas ou centenas de pedidos alterados em um curto intervalo de tempo (ex: processamento em lote de expedição matinal), o worker poderá disparar dezenas de requisições simultâneas contra o servidor do cliente, potencialmente provocando saturação ou HTTP 429 (Too Many Requests) no receptor.
   - *Status:* Discutido na reunião e decidido por **observar o comportamento em produção** nesta fase inicial. Caso identificado estrangulamento nos clientes, desenharemos um mecanismo de throttling/leaky bucket por `customerId` em fase futura.
2. **Notificação de Alerta por E-mail em Falhas Consecutivas:**
   - *Descrição:* Envio automático de e-mail aos contatos técnicos do parceiro quando um webhook falhar repetidamente (ex: 3 falhas consecutivas ou envio para DLQ).
   - *Status:* Considerado fora de escopo para esta primeira entrega para não expandir o escopo com integrações a serviços SMTP/transacionais (ex: SendGrid/SES). Será reavaliado para a fase 2 após métricas iniciais de estabilidade dos clientes.
3. **Escalonamento Horizontal Concorrente de Múltiplos Workers:**
   - *Descrição:* Na fase 1, o worker operará em instância única (*single-worker*), garantindo ordenação natural por `createdAt`. Caso o volume futuro exija múltiplos workers distribuídos, precisaremos implementar particionamento por hash de `orderId` ou travas atômicas via `SELECT ... FOR UPDATE SKIP LOCKED` para evitar condições de corrida entre consumidores.
   - *Status:* Mapeado como dívida técnica aceita para a fase 1 e documentado como limitação conhecida.

---

## Impacto e Riscos
- **Impacto no Banco de Dados:** Aumento do volume de I/O por escritas na outbox e queries frequentes a cada 2 segundos.
  - *Mitigação:* Índices compostos otimizados (`[status, nextRetryAt]`), polling em lotes com limitador e política planejada de purga de registros entregues após 30 dias.
- **Risco de Segurança (Vazamento de Dados em Trânsito / Falsificação):** Transmissão de eventos sobre redes abertas.
  - *Mitigação:* Validação estrita de HTTPS no cadastro, assinatura HMAC-SHA256 inviolável, segredos únicos e isolados por endpoint e janela de rotação com grace period de 24h.
- **Impacto nos Clientes (Duplicidade Transitória):** Em cenários de timeout de resposta com entrega bem-sucedida no destino, retries gerarão duplicatas.
  - *Mitigação:* Contrato claro de entrega at-least-once com cabeçalho de desduplicação `X-Event-Id` formalizado na documentação para desenvolvedores parceiros.

---

## Decisões Relacionadas (ADRs)
Esta proposta técnica fundamenta-se e consolida os seguintes Architectural Decision Records:
- [ADR-001: Padrão Outbox no MySQL](file:///Users/wendlereis/Documents/projects/mba-ia-desafio-design-docs-com-ia/docs/adrs/ADR-001-outbox-no-mysql.md)
- [ADR-002: Política de Retry com Backoff e DLQ](file:///Users/wendlereis/Documents/projects/mba-ia-desafio-design-docs-com-ia/docs/adrs/ADR-002-politica-retry-e-dlq.md)
- [ADR-003: Autenticação HMAC-SHA256 e Segredo por Endpoint](file:///Users/wendlereis/Documents/projects/mba-ia-desafio-design-docs-com-ia/docs/adrs/ADR-003-autenticacao-hmac-sha256.md)
- [ADR-004: Garantia At-Least-Once com X-Event-Id](file:///Users/wendlereis/Documents/projects/mba-ia-desafio-design-docs-com-ia/docs/adrs/ADR-004-entrega-at-least-once-e-idempotencia.md)
- [ADR-005: Worker em Processo Separado com Polling de 2 Segundos](file:///Users/wendlereis/Documents/projects/mba-ia-desafio-design-docs-com-ia/docs/adrs/ADR-005-worker-em-processo-separado-e-polling.md)
- [ADR-006: Reuso dos Padrões Arquiteturais da Codebase](file:///Users/wendlereis/Documents/projects/mba-ia-desafio-design-docs-com-ia/docs/adrs/ADR-006-reuso-de-padroes-da-codebase.md)
- [ADR-007: Formato de Payload Enxuto e Snapshot na Inserção](file:///Users/wendlereis/Documents/projects/mba-ia-desafio-design-docs-com-ia/docs/adrs/ADR-007-payload-enxuto-e-snapshot-na-insercao.md)
