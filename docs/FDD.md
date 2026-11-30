# FDD: Feature Design Document — Sistema de Webhooks de Notificação de Pedidos

## 1. Contexto e Motivação Técnica
A plataforma Order Management System (OMS) opera a gestão do ciclo de vida de pedidos em ambiente de produção sobre Node.js, Express, TypeScript, Prisma ORM e banco de dados MySQL. Clientes corporativos B2B necessitam receber notificações instantâneas sobre alterações de status dos seus pedidos para orquestrar fulfillment e transporte.

Atualmente, a aplicação não possui subsistemas de eventos nem capacidades de notificação assíncrona. Esta especificação detalha a implementação integral do módulo de Webhooks Outbound, cobrindo o modelo de dados, os fluxos de ponta a ponta, os contratos de API, os mecanismos de resiliência e a integração precisa com o código-fonte existente.

---

## 2. Objetivos Técnicos
- **Desacoplamento e Atomicidade:** Assegurar que a emissão de notificações ocorra de forma transacionalmente atômica com o pedido sem introduzir latência síncrona na API REST.
- **Latência de Notificação:** Garantir despacho das mensagens em menos de 10 segundos após a alteração de status em condições operacionais normais (alcançado via polling de 2 segundos).
- **Integridade Criptográfica e Autenticação:** Assinar payloads com HMAC-SHA256 utilizando segredo dedicado por endpoint, com rotação sem downtime.
- **Resiliência e Tolerância a Falhas:** Orquestrar retries com backoff exponencial escalonado (1m, 5m, 30m, 2h, 12h) e isolamento em Dead Letter Queue (DLQ).
- **Aderência Arquitetural Estrita:** Reutilizar convenções e middlewares existentes de logging, validação, erros e autenticação do repositório.

---

## 3. Escopo e Exclusões

### Incluso no Escopo
- Modelagem das entidades Prisma: `WebhookEndpoint`, `WebhookOutbox`, `WebhookDelivery` e `WebhookDeadLetter`.
- CRUD completo de configuração de webhooks com suporte a múltiplos endpoints por cliente e filtragem por lista de status de interesse.
- Endpoint de rotação de credenciais secretas com tolerância cruzada de 24 horas.
- Endpoint administrativo de consulta e replay manual de eventos na DLQ.
- Endpoint de consulta de histórico de entregas (`deliveries`).
- Script de inicialização do processo worker (`npm run worker` executando `src/worker.ts`).
- Utilitário transacional `publishWebhookEvent` integrado em `OrderService.changeStatus`.

### Exclusões (Fora de Escopo)
- **Webhooks Inbound:** Recepção de webhooks de terceiros para dentro do OMS (o sistema é estritamente emissor/outbound).
- **Interface Gráfica / Dashboard Web:** Criação de front-end ou telas de administração (todas as operações são consumidas via API REST).
- **Notificações por E-mail:** Envio de alertas de falha transacional via SMTP ou mensageria externa.
- **Purga e Arquivamento Automático:** Expurgo programado de registros entregues com mais de 30 dias (será abordado via job de cron de manutenção futura).
- **Rate Limiting de Saída por Cliente:** Mecanismos de limitação de taxa de despacho por destinatário (postergado para análise comportamental em produção).

---

## 4. Integração com o Sistema Existente (Codebase Integration)
O módulo de webhooks se integra de forma não-destrutiva e modular à base de código existente. A seguir, detalhamos como a feature se acopla a **4 caminhos de arquivos reais** do projeto:

### 1. `src/modules/orders/order.service.ts`
- **Ponto de Acoplamento:** Método `changeStatus(id: string, input: UpdateOrderStatusInput, userId: string)` (linhas 126 a 179).
- **Mecanismo de Extensão:** Dentro da transação atômica do Prisma (`this.prisma.$transaction(async (tx) => { ... })`), logo após a atualização `tx.order.update` e a criação do histórico `tx.orderStatusHistory.create`, invocaremos a função pura desacoplada:
  ```typescript
  await publishWebhookEvent(tx, {
    order: refreshed!,
    fromStatus: from,
    toStatus: to,
  });
  ```
- **Comportamento Transacional:** Se a inserção na tabela `WebhookOutbox` falhar por qualquer motivo (ou se o payload violar o teto de 64 KB), a transação inteira do pedido sofre rollback automático, garantindo que nenhum status mude sem o respectivo evento ser enfileirado. Se o cliente do pedido não possuir nenhum webhook ativo ouvindo `toStatus`, a função retorna sem gerar overhead no banco.

### 2. `src/shared/errors/index.ts` e `src/shared/errors/http-errors.ts`
- **Ponto de Acoplamento:** Hierarquia de classes de erro derivadas de `AppError` ([`src/shared/errors/app-error.ts`](file:///Users/wendlereis/Documents/projects/mba-ia-desafio-design-docs-com-ia/src/shared/errors/app-error.ts)).
- **Mecanismo de Extensão:** Criação de classes de erro especializadas para o domínio em `src/modules/webhooks/webhook.errors.ts` reexportadas e padronizadas no catálogo, tais como:
  - `WebhookNotFoundError` (estende `NotFoundError`, status 404, código `WEBHOOK_NOT_FOUND`).
  - `WebhookInvalidUrlError` (estende `BadRequestError`, status 400, código `WEBHOOK_INVALID_URL`).
  - `WebhookPayloadTooLargeError` (estende `UnprocessableEntityError`, status 422, código `WEBHOOK_PAYLOAD_TOO_LARGE`).
  - `WebhookDeadLetterNotFoundError` (estende `NotFoundError`, status 404, código `WEBHOOK_DLQ_NOT_FOUND`).
- **Compatibilidade com Middleware:** Todos os erros herdam de `AppError`, sendo automaticamente interceptados e tratados pelo middleware [`src/middlewares/error.middleware.ts`](file:///Users/wendlereis/Documents/projects/mba-ia-desafio-design-docs-com-ia/src/middlewares/error.middleware.ts) sem necessidade de nenhuma alteração na camada global de tratamento de exceções.

### 3. `src/middlewares/auth.middleware.ts`
- **Ponto de Acoplamento:** Middlewares `authenticate` e `requireRole` (linhas 27 a 61).
- **Mecanismo de Extensão:** As rotas de webhook em `src/modules/webhooks/webhook.routes.ts` utilizam:
  - `authenticate` em todas as rotas de gerenciamento de webhooks e histórico de entregas.
  - `requireRole('ADMIN')` estritamente na rota de reprocessamento manual de DLQ (`POST /admin/webhooks/dead-letter/:id/replay`), garantindo que apenas operadores com permissão administrativa máxima possam acionar disparos manuais.

### 4. `src/server.ts` e Criação de `src/worker.ts`
- **Ponto de Acoplamento:** Ciclo de vida de inicialização da aplicação e bootstrap do Prisma.
- **Mecanismo de Extensão:** Enquanto [`src/server.ts`](file:///Users/wendlereis/Documents/projects/mba-ia-desafio-design-docs-com-ia/src/server.ts) continua atuando unicamente como entry-point do servidor web HTTP Express, criamos o arquivo correspondente `src/worker.ts` como entry-point autônomo do consumidor de eventos:
  ```typescript
  // src/worker.ts
  import { prisma } from './config/database.js';
  import { logger } from './shared/logger/index.js';
  import { WebhookProcessor } from './modules/webhooks/webhook.processor.js';

  async function startWorker() {
    logger.info('Starting Webhook Worker process...');
    const processor = new WebhookProcessor(prisma, logger);
    await processor.start(); // loop com setInterval ou recursive setTimeout de 2000ms
  }
  ```
  Ele importa o mesmo pool de configuração do banco (`src/config/database.ts`) e logger Pino (`src/shared/logger/index.ts`), tratando sinais `SIGINT` e `SIGTERM` para graceful shutdown sem interromper despachos HTTP em andamento.

---

## 5. Modelagem de Dados (Prisma Schema Extensions)

```prisma
enum WebhookStatus {
  PENDING
  PROCESSING
  FAILED
  DELIVERED
}

model WebhookEndpoint {
  id                      String            @id @default(uuid()) @db.Char(36)
  customerId              String            @db.Char(36)
  url                     String            @db.VarChar(500)
  secret                  String            @db.VarChar(128)
  previousSecret          String?           @db.VarChar(128)
  previousSecretExpiresAt DateTime?
  events                  Json              // Array de status monitorados: ["PAID", "SHIPPED"]
  active                  Boolean           @default(true)
  createdAt               DateTime          @default(now())
  updatedAt               DateTime          @updatedAt

  customer                Customer          @relation(fields: [customerId], references: [id])
  outboxEntries           WebhookOutbox[]
  deliveries              WebhookDelivery[]
  deadLetters             WebhookDeadLetter[]

  @@index([customerId])
  @@index([active])
  @@map("webhook_endpoints")
}

model WebhookOutbox {
  id          String         @id @default(uuid()) @db.Char(36)
  endpointId  String         @db.Char(36)
  orderId     String         @db.Char(36)
  status      WebhookStatus  @default(PENDING)
  payload     Json           // Snapshot imutável gerado na inserção
  attempts    Int            @default(0)
  nextRetryAt DateTime       @default(now())
  lastError   String?        @db.Text
  createdAt   DateTime       @default(now())
  updatedAt   DateTime       @updatedAt

  endpoint    WebhookEndpoint @relation(fields: [endpointId], references: [id])
  order       Order           @relation(fields: [orderId], references: [id])

  @@index([status, nextRetryAt])
  @@index([createdAt])
  @@index([orderId])
  @@map("webhook_outbox")
}

model WebhookDelivery {
  id             String          @id @default(uuid()) @db.Char(36)
  endpointId     String          @db.Char(36)
  eventId        String          @db.Char(36) // X-Event-Id correspondente
  statusCode     Int?
  requestPayload Json
  responseBody   String?         @db.Text
  durationMs     Int
  success        Boolean
  attemptNumber  Int
  createdAt      DateTime        @default(now())

  endpoint       WebhookEndpoint @relation(fields: [endpointId], references: [id])

  @@index([endpointId, createdAt])
  @@index([eventId])
  @@map("webhook_deliveries")
}

model WebhookDeadLetter {
  id            String          @id @default(uuid()) @db.Char(36)
  endpointId    String          @db.Char(36)
  orderId       String          @db.Char(36)
  eventId       String          @db.Char(36)
  payload       Json
  attemptsCount Int
  lastError     String          @db.Text
  failedAt      DateTime        @default(now())

  endpoint      WebhookEndpoint @relation(fields: [endpointId], references: [id])

  @@index([endpointId])
  @@index([failedAt])
  @@map("webhook_dead_letter")
}
```

---

## 6. Fluxos Detalhados de Execução

### Fluxo 1: Enfileiramento na Mudança de Status (Transactional Outbox)
1. Operador aciona `PATCH /orders/:id/status` com o novo status.
2. `OrderService.changeStatus` abre transação `tx` no MySQL.
3. Valida transição de máquina de estados (`canTransition`) e debita/repõe estoque de produtos.
4. Executa `tx.order.update` e grava histórico em `tx.orderStatusHistory.create`.
5. Executa `publishWebhookEvent(tx, order, fromStatus, toStatus)`:
   - Consulta endpoints ativos cadastrados para o `customerId` do pedido que incluam `toStatus` em sua lista de `events`.
   - Se não houver endpoints correspondentes, encerra silenciosamente.
   - Para cada endpoint elegível, monta o payload de snapshot enxuto.
   - Valida tamanho do payload em memória (`byteLength(JSON.stringify(payload)) <= 64KB`).
   - Insere registro na tabela `WebhookOutbox` com status `PENDING`, `attempts = 0`, `nextRetryAt = now()`.
6. Transação `tx` comita no banco de dados.

### Fluxo 2: Processamento e Despacho pelo Worker
1. O worker acorda no tick de 2000ms e busca até $N$ registros (ex: batch size 50) com:
   `status IN ('PENDING', 'FAILED') AND nextRetryAt <= NOW() ORDER BY createdAt ASC`.
2. Para cada registro, atualiza de forma atômica para status `PROCESSING`.
3. Carrega a configuração do `WebhookEndpoint` (incluindo URL e segredo ativo).
4. Gera assinatura criptográfica:
   - `signature = crypto.createHmac('sha256', endpoint.secret).update(JSON.stringify(outbox.payload)).digest('hex')`
5. Dispara requisição HTTP POST para a URL do endpoint:
   - **Headers:**
     - `Content-Type: application/json`
     - `X-Event-Id: <outbox.id>`
     - `X-Signature: <signature>`
     - `X-Timestamp: <ISO-8601>`
     - `X-Webhook-Id: <endpoint.id>`
   - **Timeout:** 10.000 milissegundos (`AbortSignal.timeout(10000)`).
6. **Em caso de Sucesso (HTTP Status 2xx):**
   - Grava histórico em `WebhookDelivery` (`success = true`, `durationMs`, `statusCode`).
   - Atualiza `WebhookOutbox` para `DELIVERED` (ou remove registro).
   - Loga evento no Pino logger em nível `info`.
7. **Em caso de Falha (Status fora de 2xx, Timeout de 10s ou Erro de Socket/Rede):**
   - Grava histórico em `WebhookDelivery` (`success = false`, `responseBody`, `lastError`).
   - Incrementa `attempts = attempts + 1`.
   - Se `attempts < 5`:
     - Calcula próximo intervalo de backoff (Tentativa 1: +1min; Tentativa 2: +5min; Tentativa 3: +30min; Tentativa 4: +2h; Tentativa 5: +12h).
     - Atualiza status para `FAILED` e define `nextRetryAt = now() + intervalo`.
   - Se `attempts >= 5`:
     - Move evento para a tabela `WebhookDeadLetter` com os metadados de diagnóstico.
     - Remove da tabela ativa `WebhookOutbox`.
     - Emite log de erro crítico (`logger.error`) para observabilidade.

### Fluxo 3: Replay Administrativo de DLQ
1. Administrador autenticado (`role: ADMIN`) faz requisição para `POST /admin/webhooks/dead-letter/:id/replay`.
2. O serviço localiza o registro na tabela `WebhookDeadLetter`.
3. Insere uma nova linha na tabela `WebhookOutbox` com o mesmo payload, `attempts = 0`, `status = PENDING` e `nextRetryAt = now()`.
4. Remove o registro correspondente da `WebhookDeadLetter`.
5. Registra log estruturado de auditoria informando o `userId` do administrador que disparou a ação.

---

## 7. Contratos Públicos (API Endpoints)

### Endpoint 1: Criar Configuração de Webhook
- **Rota:** `POST /webhooks`
- **Autenticação:** Bearer Token JWT (Qualquer Role Autenticada)
- **Request Body (JSON):**
  ```json
  {
    "customerId": "8f9a2b1c-3d4e-5f6a-7b8c-9d0e1f2a3b4c",
    "url": "https://api.atlascomercial.com.br/webhooks/orders",
    "events": ["PAID", "PROCESSING", "SHIPPED", "DELIVERED", "CANCELLED"]
  }
  ```
- **Responses:**
  - `201 Created`:
    ```json
    {
      "success": true,
      "data": {
        "id": "e4b1c2d3-4a5f-6b7c-8d9e-0f1a2b3c4d5e",
        "customerId": "8f9a2b1c-3d4e-5f6a-7b8c-9d0e1f2a3b4c",
        "url": "https://api.atlascomercial.com.br/webhooks/orders",
        "secret": "whsec_9a8b7c6d5e4f3a2b1c0d9e8f7a6b5c4d3e2f1a0b9c8d7e6f5a4b3c2d1e0f9a8b",
        "events": ["PAID", "PROCESSING", "SHIPPED", "DELIVERED", "CANCELLED"],
        "active": true,
        "createdAt": "2026-10-05T12:00:00.000Z",
        "updatedAt": "2026-10-05T12:00:00.000Z"
      }
    }
    ```
  - `400 Bad Request` (validação Zod, URL não HTTPS):
    ```json
    {
      "success": false,
      "error": {
        "code": "WEBHOOK_INVALID_URL",
        "message": "Webhook URL must be secure and start with https://"
      }
    }
    ```

### Endpoint 2: Listar Webhooks de um Cliente
- **Rota:** `GET /webhooks?customerId=8f9a2b1c-3d4e-5f6a-7b8c-9d0e1f2a3b4c`
- **Autenticação:** Bearer Token JWT
- **Responses:**
  - `200 OK`:
    ```json
    {
      "success": true,
      "data": [
        {
          "id": "e4b1c2d3-4a5f-6b7c-8d9e-0f1a2b3c4d5e",
          "customerId": "8f9a2b1c-3d4e-5f6a-7b8c-9d0e1f2a3b4c",
          "url": "https://api.atlascomercial.com.br/webhooks/orders",
          "events": ["PAID", "PROCESSING", "SHIPPED"],
          "active": true,
          "hasRotationInProgress": false,
          "createdAt": "2026-10-05T12:00:00.000Z",
          "updatedAt": "2026-10-05T12:00:00.000Z"
        }
      ]
    }
    ```

### Endpoint 3: Rotacionar Segredo do Webhook
- **Rota:** `POST /webhooks/:id/rotate-secret`
- **Autenticação:** Bearer Token JWT
- **Responses:**
  - `200 OK`:
    ```json
    {
      "success": true,
      "data": {
        "id": "e4b1c2d3-4a5f-6b7c-8d9e-0f1a2b3c4d5e",
        "newSecret": "whsec_new_7f6e5d4c3b2a10987654321fedcba09876543210abcdef1234567890abcdef",
        "previousSecretExpiresAt": "2026-10-06T12:00:00.000Z",
        "message": "Previous secret remains valid for verification during the next 24 hours."
      }
    }
    ```
  - `404 Not Found`:
    ```json
    {
      "success": false,
      "error": {
        "code": "WEBHOOK_NOT_FOUND",
        "message": "Webhook endpoint configuration not found"
      }
    }
    ```

### Endpoint 4: Consultar Histórico de Entregas
- **Rota:** `GET /webhooks/:id/deliveries?limit=20`
- **Autenticação:** Bearer Token JWT
- **Responses:**
  - `200 OK`:
    ```json
    {
      "success": true,
      "data": [
        {
          "id": "a1b2c3d4-e5f6-7a8b-9c0d-1e2f3a4b5c6d",
          "eventId": "f7e6d5c4-b3a2-1098-7654-3210fedcba98",
          "statusCode": 200,
          "durationMs": 142,
          "success": true,
          "attemptNumber": 1,
          "createdAt": "2026-10-05T12:05:02.140Z"
        },
        {
          "id": "b2c3d4e5-f6a7-8b9c-0d1e-2f3a4b5c6d7e",
          "eventId": "c8d7e6f5-a4b3-2109-8765-43210fedcba7",
          "statusCode": 504,
          "durationMs": 10005,
          "success": false,
          "attemptNumber": 1,
          "createdAt": "2026-10-05T12:01:00.000Z"
        }
      ]
    }
    ```

### Endpoint 5: Replay Manual de Evento na DLQ (Admin Only)
- **Rota:** `POST /admin/webhooks/dead-letter/:id/replay`
- **Autenticação:** Bearer Token JWT (`requireRole('ADMIN')`)
- **Responses:**
  - `200 OK`:
    ```json
    {
      "success": true,
      "data": {
        "deadLetterId": "d1e2f3a4-b5c6-7d8e-9f0a-1b2c3d4e5f6a",
        "outboxId": "c3d4e5f6-a7b8-9c0d-1e2f-3a4b5c6d7e8f",
        "status": "PENDING",
        "requeuedAt": "2026-10-05T14:30:00.000Z"
      }
    }
    ```
  - `403 Forbidden`:
    ```json
    {
      "success": false,
      "error": {
        "code": "FORBIDDEN",
        "message": "Insufficient permissions"
      }
    }
    ```

---

## 8. Payload de Notificação de Evento (Outbound Contract)
Enviado no corpo do HTTP POST disparado pelo worker para a URL do cliente:

```json
{
  "event_id": "f7e6d5c4-b3a2-1098-7654-3210fedcba98",
  "event_type": "order.status_changed",
  "timestamp": "2026-10-05T12:05:00.123Z",
  "order_id": "4b6c8f9e-2a1d-4e7b-9c3f-5d8e2a1b4c6d",
  "order_number": "ORD-2026-0042",
  "from_status": "PROCESSING",
  "to_status": "SHIPPED",
  "customer_id": "8f9a2b1c-3d4e-5f6a-7b8c-9d0e1f2a3b4c",
  "total_cents": 125000
}
```

### Cabeçalhos HTTP Enviados no Request:
- `Content-Type`: `application/json`
- `User-Agent`: `OMS-Webhook-Dispatcher/1.0`
- `X-Event-Id`: `f7e6d5c4-b3a2-1098-7654-3210fedcba98`
- `X-Signature`: `e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855`
- `X-Timestamp`: `2026-10-05T12:05:00.123Z`
- `X-Webhook-Id`: `e4b1c2d3-4a5f-6b7c-8d9e-0f1a2b3c4d5e`

---

## 9. Matriz de Erros do Módulo (Padrão WEBHOOK_*)

| Código de Erro | HTTP Status | Causa | Ação de Mitigação |
| :--- | :--- | :--- | :--- |
| `WEBHOOK_NOT_FOUND` | 404 Not Found | O `id` do webhook endpoint requisitado não existe no banco de dados. | Verificar ID ou cadastrar novo webhook. |
| `WEBHOOK_INVALID_URL` | 400 Bad Request | A URL informada não segue sintaxe de URL válida ou não utiliza protocolo `https://`. | Corrigir URL para endpoint seguro HTTPS. |
| `WEBHOOK_CUSTOMER_NOT_FOUND` | 404 Not Found | O `customerId` referenciado não existe no cadastro de clientes. | Validar `customerId` na API de Customers. |
| `WEBHOOK_INVALID_EVENTS` | 400 Bad Request | A lista de eventos fornecida contém status inválidos fora do enum `OrderStatus`. | Fornecer status válidos (`PENDING`, `PAID`, `PROCESSING`, etc.). |
| `WEBHOOK_PAYLOAD_TOO_LARGE` | 422 Unprocessable | O payload serializado do evento excedeu o limite máximo estrito de 64 KB. | Auditar propriedades do pedido ou abortar emissão. |
| `WEBHOOK_DLQ_NOT_FOUND` | 404 Not Found | O registro na fila morta (`dead-letter/:id`) não existe ou já foi reprocessado. | Verificar identificador na listagem de DLQ. |
| `WEBHOOK_ROTATION_IN_PROGRESS` | 409 Conflict | Tentativa de iniciar nova rotação enquanto há uma rotação anterior no período de grace ativo. | Aguardar expiração da janela de 24 horas. |
| `WEBHOOK_DELIVERY_TIMEOUT` | 504 Gateway Timeout | O servidor do cliente não respondeu dentro do tempo limite estrito de 10.000 ms. | Registrado no histórico; agendado próximo retry com backoff. |
| `WEBHOOK_CLIENT_REJECTED` | 502 Bad Gateway | O servidor do parceiro respondeu com status HTTP fora da faixa 2xx (ex: 500, 404). | Registrado no histórico; agendado próximo retry com backoff. |
| `WEBHOOK_MAX_RETRIES_EXCEEDED` | 500 Internal Error | O evento atingiu o limite de 5 tentativas sem sucesso de resposta 2xx. | Movido para `webhook_dead_letter` para auditoria manual. |

---

## 10. Estratégias de Resiliência

### 1. Backoff Exponencial Escalonado
| Tentativa | Atraso após Falha Anterior | Tempo Acumulado Desde a Criação | Comportamento do Worker |
| :---: | :---: | :---: | :--- |
| 1 | 1 minuto | 1 minuto | Reagenda evento com `nextRetryAt = now + 60s` |
| 2 | 5 minutos | 6 minutos | Reagenda evento com `nextRetryAt = now + 300s` |
| 3 | 30 minutos | 36 minutos | Reagenda evento com `nextRetryAt = now + 1800s` |
| 4 | 2 horas | 2 horas e 36 min | Reagenda evento com `nextRetryAt = now + 7200s` |
| 5 | 12 horas | 14 horas e 36 min | Reagenda evento com `nextRetryAt = now + 43200s` |
| > 5 | Esgotado | ~15 horas | Move para `WebhookDeadLetter`, remove da outbox ativa |

### 2. Timeouts Rígidos
Cada requisição HTTP externa disparada pelo worker possui timeout imperativo de **10 segundos** configurado via `AbortSignal.timeout(10000)`. Se o socket não responder ou o handshake TLS não concluir em 10s, a requisição é cancelada e registrada como falha.

### 3. Graceful Shutdown
O worker gerencia os sinais de término do sistema operacional (`SIGTERM` e `SIGINT`):
- Pára de puxar novos lotes de eventos na outbox.
- Aguarda requisições HTTP atualmente em trânsito completarem (até o limite de 10s).
- Desconecta ordenadamente o `prisma.$disconnect()`.

---

## 11. Observabilidade (Métricas, Logs e Tracing)

### Logging Estruturado (Pino)
Todos os logs utilizam a instância compartilhada de [`src/shared/logger/index.ts`](file:///Users/wendlereis/Documents/projects/mba-ia-desafio-design-docs-com-ia/src/shared/logger/index.ts) com formato JSON estruturado e campos padronizados:
- `worker_poll_cycle`: Metadados do ciclo (`batch_size`, `events_found`, `duration_ms`).
- `webhook_dispatch_success`: `{ event_id, endpoint_id, customer_id, attempt, status_code: 200, latency_ms }`.
- `webhook_dispatch_failure`: `{ event_id, endpoint_id, customer_id, attempt, next_retry_at, error_message, status_code }`.
- `webhook_dead_letter_moved`: `{ event_id, endpoint_id, customer_id, total_attempts: 5, reason }`.
- `webhook_dlq_replayed`: `{ dead_letter_id, new_outbox_id, admin_user_id }`.

### Métricas (Prometheus / Telemetria)
- Contadores:
  - `webhooks_dispatched_total{status="success|failure", endpoint_id}`: Total de requisições de webhooks disparadas.
  - `webhooks_dead_letter_total{endpoint_id}`: Total de eventos movidos para DLQ.
  - `webhooks_dlq_replayed_total`: Total de replays manuais executados.
- Histogramas:
  - `webhook_dispatch_duration_seconds{endpoint_id}`: Duração das requisições HTTP externas para os clientes.
  - `webhook_outbox_lag_seconds`: Diferença de tempo entre `createdAt` do evento no outbox e a primeira tentativa de despacho.
- Gauges:
  - `webhook_outbox_pending_count`: Quantidade de eventos com status `PENDING` ou `FAILED` na outbox.

### Tracing Distribuído
- Injeção e propagação de cabeçalhos W3C TraceContext (`traceparent`, `tracestate`) nas requisições HTTP enviadas para permitir correlação ponta a ponta com clientes que suportem OpenTelemetry.

---

## 12. Dependências e Compatibilidade
- **Node.js:** Versão LTS (>= 20) com suporte nativo a `fetch` global e módulo de criptografia `node:crypto`.
- **Prisma Client:** Migração de banco de dados executada via `prisma migrate dev` criando as quatro novas tabelas no MySQL.
- **Zod:** Reuso da biblioteca Zod já instalada no projeto para validação de esquemas de entrada.

---

## 13. Riscos de Implementação e Mitigação

| Risco de Implementação | Probabilidade | Impacto | Mitigação Técnica |
| :--- | :---: | :---: | :--- |
| **Acúmulo Excessivo na Outbox por Queda Prolongada do Worker** | Média | Alto | Se o processo `src/worker.ts` falhar ou for interrompido, os eventos acumulam-se em `webhook_outbox`, gerando atraso e sobrecarga de banco ao reiniciar. **Mitigação:** (1) Monitoramento de gauge `webhook_outbox_pending_count` e alertas de lag via Prometheus; (2) Processamento em lotes limitados (*batch size* de 50 registros por ciclo) ordenados por `createdAt ASC` para evitar esgotamento de memória no reinício; (3) Gerenciamento do processo por supervisor (Docker restart policy / PM2 / systemd / Kubernetes) para recuperação automática imediata. |
| **Condição de Corrida no Replay Manual da DLQ** | Baixa | Médio | Múltiplas requisições concorrentes disparadas por administradores ao mesmo endpoint `POST /admin/webhooks/dead-letter/:id/replay` para o mesmo registro de DLQ podem tentar reenfileirar o evento duas vezes na outbox. **Mitigação:** Executar o replay dentro de transação atômica do Prisma (`prisma.$transaction`) com exclusão idempotente na DLQ (`tx.webhookDeadLetter.delete`), ou bloqueio pessimista. Se a deleção retornar que o registro já não existe, lançar `WEBHOOK_DLQ_NOT_FOUND` imediatamente para os demais requests concorrentes. |
| **Bloqueio e Esgotamento do Pool de Conexões do Prisma no Worker** | Média | Alto | Conexões abertas no MySQL pelo worker podem se esgotar durante disparos HTTP de alta latência se conexões do banco forem retidas durante a chamada de rede. **Mitigação:** O worker busca o lote de eventos, atualiza atomicamente seus status para `PROCESSING` e libera a conexão do Prisma antes de executar as chamadas HTTP externas (`fetch` com timeout de 10s). A conexão do banco só é reaberta após o término da requisição para registrar a entrega e atualizar o status final. |
| **Degradação de Throughput por Endpoints de Destino Lentos** | Alta | Médio | Clientes externos com latência de resposta próxima ao teto de 10 segundos podem estagnar o loop do worker mono-thread/único. **Mitigação:** Executar despachos do mesmo lote de forma assíncrona concorrente controlada (`Promise.allSettled` com limitador de concorrência / p-limit) respeitando o isolamento por endpoint/pedido, garantindo que a lentidão de um parceiro não bloqueie o envio para os demais clientes. |
| **Inconsistência de Rotação de Segredo Concorrente** | Baixa | Baixo | Disparo repetido de `POST /webhooks/:id/rotate-secret` em rápida sucessão pode sobrescrever o `previousSecret` antes que o cliente tenha configurado o anterior. **Mitigação:** Bloqueio de rotações adicionais enquanto houver uma janela de rotação ativa (`previousSecretExpiresAt > NOW()`), respondendo com código de erro `WEBHOOK_ROTATION_IN_PROGRESS` (HTTP 409 Conflict). |

---

## 14. Critérios de Aceite Técnicos
1. Ao atualizar o status de um pedido via `PATCH /orders/:id/status`, caso ocorra rollback da transação de pedido, nenhum evento correspondente deve persistir na tabela `webhook_outbox`.
2. Quando a transação de pedido comitar com sucesso, o registro correspondente deve ser inserido na `webhook_outbox` em menos de 50ms, com payload JSON imutável refletindo os dados do pedido no momento da transição.
3. Se um endpoint de cliente estiver configurado para ouvir apenas `["SHIPPED"]`, nenhuma linha deve ser inserida na outbox para transições para `PAID` ou `PROCESSING`.
4. O worker deve consumir e despachar eventos pendentes com latência média inferior a 5 segundos (teto de 10s).
5. O header `X-Signature` deve conferir com a validação local HMAC-SHA256 utilizando a `secret` correspondente do webhook.
6. A rotação de secret deve permitir que payloads sejam assinados com a nova secret, mas mantendo a antiga funcional em testes de verificação do cliente durante 24 horas.
7. Requisições que falharem devem ser retentadas exatamente 5 vezes nos intervalos estipulados (1m, 5m, 30m, 2h, 12h) antes de serem transferidas para a `webhook_dead_letter`.
8. O endpoint `POST /admin/webhooks/dead-letter/:id/replay` deve rejeitar requisições de operadores comuns com status 403 e aceitar apenas usuários com role `ADMIN`.
