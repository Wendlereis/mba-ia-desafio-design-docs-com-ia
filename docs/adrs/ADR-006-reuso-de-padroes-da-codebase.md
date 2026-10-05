# ADR-006: Reuso dos Padrões Arquiteturais e Estruturais da Codebase Existente

## Status
Aceito

## Contexto
O Order Management System possui uma arquitetura modular bem estabelecida e consistente. Os domínios existentes (`auth`, `users`, `customers`, `products`, `orders`) seguem convenções uniformes em relação à divisão de camadas, tratamento e modelagem de erros, log estruturado, validação de requisições e controle de autorização.

Ao introduzir a nova capacidade de webhooks no sistema, foi necessário decidir se adotaríamos bibliotecas de terceiros externas de enfileiramento (como BullMQ, Agenda, etc.), frameworks adicionais de injeção de dependência ou se manteríamos estrita coerência e conformidade com o ecossistema existente.

## Decisão
Decidimos pela aderência integral aos padrões estabelecidos da codebase existente:

1. **Estrutura Modular por Domínio:** Todo o código do módulo de webhooks residirá em `src/modules/webhooks/`, estruturado exatamente como os demais módulos:
   - `webhook.schemas.ts`: Schemas de validação de entrada usando Zod (ex: validação de HTTPS, listas de status).
   - `webhook.routes.ts`: Roteamento Express registrando middlewares de autenticação e validação.
   - `webhook.controller.ts`: Manipulação de requisições HTTP e mapeamento para chamadas de serviço.
   - `webhook.service.ts`: Casos de uso de negócio do ciclo de vida de webhooks e entregas.
   - `webhook.repository.ts`: Camada de persistência interagindo via Prisma ORM.
   - `webhook.processor.ts`: Lógica de execução de envio HTTP, cálculo HMAC e retries utilizada pelo worker.
2. **Tratamento e Nomenclatura de Erros:**
   - Estender a hierarquia existente baseada em `AppError` ([`src/shared/errors/app-error.ts`](file:///Users/wendlereis/Documents/projects/mba-ia-desafio-design-docs-com-ia/src/shared/errors/app-error.ts)).
   - Adotar o prefixo obrigatório `WEBHOOK_` para todos os códigos de erro do módulo (ex: `WEBHOOK_NOT_FOUND`, `WEBHOOK_INVALID_URL`, `WEBHOOK_PAYLOAD_TOO_LARGE`, `WEBHOOK_ALREADY_EXISTS`, `WEBHOOK_MAX_RETRIES_EXCEEDED`).
   - Reuso integral do middleware centralizado de erros ([`src/middlewares/error.middleware.ts`](file:///Users/wendlereis/Documents/projects/mba-ia-desafio-design-docs-com-ia/src/middlewares/error.middleware.ts)), que intercepta `AppError`, `ZodError` e exceções do Prisma com serialização consistente.
3. **Logging Estruturado:**
   - Uso exclusivo do logger Pino já configurado em [`src/shared/logger/index.ts`](file:///Users/wendlereis/Documents/projects/mba-ia-desafio-design-docs-com-ia/src/shared/logger/index.ts). Todos os logs do worker e endpoints emitem metadados estruturados (ex: `event_id`, `webhook_id`, `attempt`, `status_code`, `latency_ms`).
4. **Controle de Acesso e Autenticação:**
   - Reuso de `authenticate` e `requireRole` definidos em [`src/middlewares/auth.middleware.ts`](file:///Users/wendlereis/Documents/projects/mba-ia-desafio-design-docs-com-ia/src/middlewares/auth.middleware.ts). O replay manual de DLQ exige explicitamente `requireRole('ADMIN')`.
5. **Integração Transacional Não-Invasiva com Pedidos:**
   - Para desacoplar `OrderService` sem violar a transação do Prisma, será exposta uma função utilitária `publishWebhookEvent(tx, order, fromStatus, toStatus)` consumida dentro de `changeStatus` em [`src/modules/orders/order.service.ts`](file:///Users/wendlereis/Documents/projects/mba-ia-desafio-design-docs-com-ia/src/modules/orders/order.service.ts).

## Alternativas Consideradas

### 1. Adoção de Frameworks ou Bibliotecas de Jobs (ex: BullMQ com Redis)
- **Descrição:** Introduzir BullMQ ou Agenda para gerenciar a execução em background.
- **Motivo do descarte:** Exigiria inclusão de Redis, alteração de padrões arquiteturais e criação de novas abstrações díspares da simplicidade das demais rotinas do backend. O projeto ganha maior manutenibilidade mantendo código TypeScript idiomático integrado ao Prisma.

### 2. Criação de um Microsserviço Independente para Webhooks
- **Descrição:** Desenvolver um serviço separado em outro repositório para gerenciar configurações e envios.
- **Motivo do descarte:** Incompatível com o tamanho da equipe e complexidade atual do produto. Dividir em microsserviço acarretaria duplicação de entidades (clientes, pedidos) ou necessidade de comunicação RPC/HTTP síncrona, quebrando a atomicidade da transação de banco.

## Consequências

### Positivas
- **Curva de Aprendizado Zero:** Qualquer engenheiro da equipe que já atua nos módulos de `orders`, `customers` ou `products` consegue navegar, debugar e evoluir o módulo de `webhooks` imediatamente.
- **Tratamento Centralizado e Observabilidade Unificada:** Erros e logs seguem as mesmas métricas, streams do Pino e contratos JSON de resposta de erro da API.
- **Facilidade em Testes:** Os testes de integração podem reutilizar os mesmos utilitários e fixtures (`factories`, Vitest e Prisma transactions) já presentes no repositório.

### Negativas / Trade-offs
- **Acoplamento ao Código Principal:** As alterações de schema e endpoints continuam no mesmo monorepo/base de código, exigindo alinhamento de deploys conjuntos da API e do Worker.
