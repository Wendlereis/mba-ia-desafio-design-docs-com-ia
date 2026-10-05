# ADR-001: Padrão Outbox no MySQL para Notificação de Eventos de Pedidos

## Status
Aceito

## Contexto
O Order Management System (OMS) precisa notificar sistemas clientes B2B (como Atlas Comercial, MaxDistribuição e Nova Cargo) sempre que o status de um pedido é alterado. Atualmente, a transação de mudança de status (`changeStatus` em [`src/modules/orders/order.service.ts`](file:///Users/wendlereis/Documents/projects/mba-ia-desafio-design-docs-com-ia/src/modules/orders/order.service.ts)) já executa múltiplas operações críticas: atualização da tabela `orders`, inserção em `order_status_history` e débito/estorno de estoque (`stockQuantity` em `products`).

Se as chamadas HTTP de webhook fossem disparadas de forma síncrona dentro dessa transação:
1. A latência de rede ou lentidão de endpoints de clientes travaria a transação do banco, degradando o throughput geral de pedidos e esgotando o pool de conexões do Prisma.
2. Uma indisponibilidade momentânea ou falha de rede do cliente forçaria a escolha entre:
   - Fazer rollback da transação de negócio (inaceitável para uma mudança válida de status de pedido); ou
   - Perder a notificação de forma irrecuperável.

Portanto, é obrigatório dissociar a persistência da mudança de status da sua entrega via HTTP, assegurando consistência estrita (o evento só é agendado se a transação for commitada com sucesso, e se houver rollback na transação de pedido, o evento é descartado conjuntamente).

## Decisão
Adotamos o padrão Transactional Outbox utilizando o próprio banco de dados relacional existente (MySQL via Prisma ORM).

Ao executar `changeStatus`, gravamos uma linha na tabela `webhook_outbox` dentro da mesma transação SQL (`tx`) que atualiza o pedido e o histórico. Um processo worker em background lê os registros pendentes de forma assíncrona e executa os despachos HTTP para as URLs cadastradas.

A tabela de outbox utilizará UUID como chave primária (`id`), campos de status de processamento (`PENDING`, `PROCESSING`, `FAILED`, `DELIVERED`), campos de controle de agendamento/tentativas (`attempts`, `next_retry_at`), índices específicos (`[status, next_retry_at]`, `[created_at]`) e o payload serializado no momento da inserção (snapshot).

## Alternativas Consideradas

### 1. Chamada Síncrona HTTP no OrderService
- **Descrição:** Disparar requisições HTTP para os clientes diretamente no fluxo de `changeStatus`.
- **Motivo do descarte:** Cria acoplamento temporal severo. Viola isolamento e resiliência; falhas do cliente impactariam a gravação no banco ou causariam inconsistências com pedidos atualizados sem evento emitido.

### 2. Mensageria Externa / Fila Dedicada (ex: Redis Streams, RabbitMQ, Kafka)
- **Descrição:** Publicar mensagens em um cluster Redis ou broker dedicado durante ou logo após a transação.
- **Motivo do descarte:** A introdução de broker externo adiciona complexidade operacional e custos de infraestrutura para uma equipe enxuta. Além disso, publicar no broker após o commit ou via two-phase commit (2PC) cria o risco de "dual-write problem" (o commit no MySQL passa, mas a escrita no Redis falha, gerando perda silenciosa de eventos). O Outbox no MySQL garante atomicidade ACID nativa.

## Consequências

### Positivas
- **Garantia de Consistência (ACID):** O evento de webhook só é gravado se a transação do pedido comitar. Em caso de rollback no pedido, o evento também sofre rollback.
- **Simplicidade de Infraestrutura:** Não exige provisionamento de novos middlewares de mensagens (Redis/Kafka), reaproveitando o MySQL e Prisma já configurados.
- **Resiliência e Desacoplamento:** O tempo de resposta do OMS aos usuários e operadores não é afetado pelo tempo de resposta dos endpoints externos dos clientes.

### Negativas / Trade-offs
- **Carga no Banco Relacional:** O polling e a gravação de outbox aumentam a concorrência e volume de IOPS no MySQL.
- **Necessidade de Manutenção/Purga:** A tabela `webhook_outbox` acumulará dados históricos, demandando política futura de arquivamento/limpeza de registros entregues (planejada para 30 dias após entrega, fora do escopo desta fase).
- **Latência Não-Instantânea:** A notificação não é entregue no milissegundo do commit, dependendo do intervalo de varredura do worker (mitigado pelo polling de 2 segundos, atendendo o SLA acordado de < 10 segundos).
