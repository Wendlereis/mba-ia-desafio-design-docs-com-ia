# ADR-007: Formato de Payload Enxuto com Snapshot na Inserção do Outbox

## Status
Aceito

## Contexto
Durante a modelagem da emissão de eventos para os webhooks, duas decisões essenciais relacionadas aos dados foram debatidas:
1. **Momento da Renderização do Payload:** Devemos renderizar o JSON do payload no momento exato em que a alteração de status ocorre (snapshot) ou salvar apenas referências (`order_id`, `status`) na outbox e montar o payload no momento do envio pelo worker?
2. **Granularidade do Conteúdo do Payload:** Devemos incluir todos os detalhes do pedido (incluindo lista completa de itens, skus, descrições e endereços) ou enviar apenas metadados essenciais da transição de status?
3. **Limite de Tamanho:** Qual o teto máximo aceitável para o tamanho do payload e como lidar com violações?

## Decisão
1. **Renderização de Snapshot na Inserção:** O payload do evento é serializado e gravado como JSON no momento da inserção na `webhook_outbox` (dentro da transação de `changeStatus`). Isso garante que o evento represente fidedignamente o estado histórico do pedido naquele instante exato, evitando anomalias temporais caso o pedido sofra novas alterações subsequentes antes de o worker processar o evento anterior.
2. **Payload Enxuto (Thin Payload):** O corpo do webhook conterá apenas dados de identificação e cabeçalho do pedido, omitindo listas de itens (`items`):
   - `event_id`: Identificador único do evento (UUID).
   - `event_type`: Identificador de tipo de evento fixo (`order.status_changed`).
   - `timestamp`: Timestamp ISO 8601 da ocorrência.
   - `order_id`: UUID do pedido.
   - `order_number`: Código amigável do pedido (ex: `ORD-0001`).
   - `from_status`: Status anterior (ex: `PENDING`, `PAID`, `PROCESSING`).
   - `to_status`: Novo status (ex: `PAID`, `SHIPPED`, `DELIVERED`, `CANCELLED`).
   - `customer_id`: Identificador do cliente proprietário do pedido.
   - `total_cents`: Valor total do pedido em centavos.
   Caso o parceiro necessite de detalhes aprofundados dos itens comprados, ele utilizará a API já existente executando `GET /orders/:id`.
3. **Limite Máximo de 64 KB e Rejeição com Erro:** Estabelecemos o teto rígido de 64 KB para qualquer evento de webhook gerado. Caso a serialização ultrapasse 64 KB, a emissão é abortada com erro e logada, em vez de truncar silenciosamente os dados.
4. **Filtro de Inserção Antecipado:** Se nenhum endpoint ativo do respectivo cliente estiver configurado para ouvir o status de destino (`to_status`), o registro sequer é inserido na tabela `webhook_outbox`, poupando IOPS e espaço em disco.

## Alternativas Consideradas

### 1. Fat Payload (Payload Completo com Itens e Detalhes de Produtos)
- **Descrição:** Incluir a lista completa de itens, produtos, SKUs, endereços e histórico de transições dentro do corpo do webhook.
- **Motivo do descarte:** Aumenta exponencialmente o tamanho do payload, o consumo de banda de rede e o uso de armazenamento na tabela `webhook_outbox`. Clientes que processam dezenas de pedidos simultâneos receberiam mensagens desnecessariamente pesadas.

### 2. Renderização Sob Demanda (Just-in-Time pelo Worker)
- **Descrição:** Gravar apenas `order_id` na outbox e fazer `order.findUnique` no momento do envio pelo worker.
- **Motivo do descarte:** Gera inconsistência temporal crítica: se um pedido mudar de `PAID` para `PROCESSING` e logo em seguida para `SHIPPED` antes do worker disparar a primeira mensagem, a leitura tardia do pedido refletiria dados incoerentes com a transição original do evento em fila.

## Consequências

### Positivas
- **Imutabilidade e Consistência Histórica:** O payload capturado reflete com precisão o momento da transição de status.
- **Eficiência de Rede e Armazenamento:** Payloads leves (< 2 KB) trafegam velozmente e diminuem a pegada de I/O no banco relacional.
- **Economia de Linhas na Outbox:** O filtro antecipado por status de interesse do cliente evita escrita inútil de linhas não consumidas.

### Negativas / Trade-offs
- **Chamada Adicional para Clientes que Exigem Itens:** Clientes B2B que precisam verificar imediatamente os itens do pedido recebido precisarão efetuar uma requisição subsequente `GET /orders/:id`.
