# Tracker de Rastreabilidade

Este documento estabelece a matriz bidirecional de rastreabilidade entre os artefatos de documentação técnica gerados ([PRD](file:///Users/wendlereis/Documents/projects/mba-ia-desafio-design-docs-com-ia/docs/PRD.md), [RFC](file:///Users/wendlereis/Documents/projects/mba-ia-desafio-design-docs-com-ia/docs/RFC.md), [FDD](file:///Users/wendlereis/Documents/projects/mba-ia-desafio-design-docs-com-ia/docs/FDD.md) e [ADRs](file:///Users/wendlereis/Documents/projects/mba-ia-desafio-design-docs-com-ia/docs/adrs/)) e suas origens estritas na transcrição da reunião ([`TRANSCRICAO.md`](file:///Users/wendlereis/Documents/projects/mba-ia-desafio-design-docs-com-ia/TRANSCRICAO.md)) ou no código-fonte do repositório.

## Matriz de Rastreabilidade

| ID | Documento | Tipo | Conteúdo (resumo) | Fonte | Localização |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **PRD-CTX-01** | docs/PRD.md | Contexto | Clientes B2B (Atlas, MaxDistribuição, Nova Cargo) pedem notificação de pedidos | TRANSCRICAO | [09:00] Marcos |
| **PRD-CTX-02** | docs/PRD.md | Restrição de Negócio | Prazo limite de entrega até o fim do trimestre sob risco de perda da Atlas | TRANSCRICAO | [09:00] Marcos |
| **PRD-MET-01** | docs/PRD.md | Métrica de Sucesso | Latência de entrega aceitável pelos clientes é abaixo de 10 segundos | TRANSCRICAO | [09:02] Marcos |
| **PRD-ESC-01** | docs/PRD.md | Escopo | Webhooks estritamente de saída da plataforma para os clientes (outbound) | TRANSCRICAO | [09:02] Marcos |
| **PRD-OOS-01** | docs/PRD.md | Fora de Escopo | Disparo de alertas por e-mail em caso de falhas consecutivas de webhook | TRANSCRICAO | [09:37] Larissa |
| **PRD-OOS-02** | docs/PRD.md | Fora de Escopo | Dashboard visual/painel para gerenciamento e histórico de webhooks | TRANSCRICAO | [09:40] Larissa |
| **PRD-OOS-03** | docs/PRD.md | Fora de Escopo | Rate limiting de envio para clientes com alto volume postergado | TRANSCRICAO | [09:39] Larissa |
| **PRD-FR-01** | docs/PRD.md | Requisito Funcional | Endpoint de cadastro de webhook com URL, secret gerada e lista de status | TRANSCRICAO | [09:31] Marcos |
| **PRD-FR-02** | docs/PRD.md | Requisito Funcional | Validação obrigatória de protocolo seguro HTTPS para URLs cadastradas | TRANSCRICAO | [09:23] Sofia |
| **PRD-FR-03** | docs/PRD.md | Requisito Funcional | Filtragem na inserção da outbox apenas para status ouvidos pelo cliente | TRANSCRICAO | [09:34] Bruno |
| **PRD-FR-04** | docs/PRD.md | Requisito Funcional | CRUD completo de webhooks (POST, GET lista, PATCH, DELETE) autenticado | TRANSCRICAO | [09:33] Bruno |
| **PRD-FR-05** | docs/PRD.md | Requisito Funcional | Rotação de secret via API com período de tolerância ativa de 24 horas | TRANSCRICAO | [09:21] Sofia |
| **PRD-FR-06** | docs/PRD.md | Requisito Funcional | Histórico de entregas de webhooks consultável via GET /webhooks/:id/deliveries | TRANSCRICAO | [09:34] Marcos |
| **PRD-FR-07** | docs/PRD.md | Requisito Funcional | Emissão atômica na mesma transação de mudança de status do pedido | TRANSCRICAO | [09:40] Bruno |
| **PRD-FR-08** | docs/PRD.md | Requisito Funcional | Autenticação e integridade do payload com assinatura HMAC-SHA256 | TRANSCRICAO | [09:20] Sofia |
| **PRD-FR-09** | docs/PRD.md | Requisito Funcional | Cabeçalhos HTTP obrigatórios X-Event-Id, X-Signature, X-Timestamp, X-Webhook-Id | TRANSCRICAO | [09:44] Diego |
| **PRD-FR-10** | docs/PRD.md | Requisito Funcional | Payload enxuto com dados essenciais do pedido sem a lista de items | TRANSCRICAO | [09:43] Diego |
| **PRD-FR-11** | docs/PRD.md | Requisito Funcional | Retry com backoff exponencial em 5 tentativas (1m, 5m, 30m, 2h, 12h) | TRANSCRICAO | [09:17] Diego |
| **PRD-FR-12** | docs/PRD.md | Requisito Funcional | Eventos esgotados movidos para tabela separada de Dead Letter Queue (DLQ) | TRANSCRICAO | [09:18] Diego |
| **PRD-FR-13** | docs/PRD.md | Requisito Funcional | Endpoint de replay manual de DLQ restrito a usuários com perfil ADMIN | TRANSCRICAO | [09:36] Larissa |
| **PRD-NFR-01** | docs/PRD.md | Requisito Não Funcional | Latência máxima de processamento do polling do worker em 2 segundos | TRANSCRICAO | [09:10] Larissa |
| **PRD-NFR-02** | docs/PRD.md | Requisito Não Funcional | Timeout de 10 segundos para chamadas HTTP do worker para os clientes | TRANSCRICAO | [09:42] Diego |
| **PRD-NFR-03** | docs/PRD.md | Requisito Não Funcional | Limite rígido de tamanho de payload em 64KB com erro se ultrapassado | TRANSCRICAO | [09:24] Diego |
| **PRD-NFR-04** | docs/PRD.md | Requisito Não Funcional | Garantia de entrega at-least-once com desduplicação pelo cliente via event_id | TRANSCRICAO | [09:24] Diego |
| **PRD-NFR-05** | docs/PRD.md | Requisito Não Funcional | Worker rodando como processo separado da API HTTP Express | TRANSCRICAO | [09:11] Diego |
| **PRD-NFR-06** | docs/PRD.md | Requisito Não Funcional | Padrão de códigos de erro com prefixo WEBHOOK_* e reuso do AppError | TRANSCRICAO | [09:28] Bruno |
| **PRD-DEP-01** | docs/PRD.md | Dependência | Transação de status no OrderService que atualiza order, history e estoque | CODIGO | src/modules/orders/order.service.ts |
| **PRD-DEP-02** | docs/PRD.md | Dependência | Validação de roles de usuário reutilizando requireRole('ADMIN') | CODIGO | src/middlewares/auth.middleware.ts |
| **RFC-TLDR-01** | docs/RFC.md | Proposta | Adoção do padrão Transactional Outbox no MySQL com worker em background | TRANSCRICAO | [09:06] Diego |
| **RFC-ALT-01** | docs/RFC.md | Trade-off / Alternativa | Descarte de chamada síncrona HTTP para evitar travamento da transação de pedidos | TRANSCRICAO | [09:04] Bruno |
| **RFC-ALT-02** | docs/RFC.md | Trade-off / Alternativa | Descarte de broker externo Redis/Streams para evitar overengineering e dual-write | TRANSCRICAO | [09:07] Diego |
| **RFC-ALT-03** | docs/RFC.md | Trade-off / Alternativa | Descarte de triggers no MySQL pela ausência de suporte nativo a listeners externos | TRANSCRICAO | [09:09] Diego |
| **RFC-OPEN-01** | docs/RFC.md | Questão em Aberto | Avaliação de necessidade de rate limiting de saída após observação em produção | TRANSCRICAO | [09:39] Diego |
| **RFC-OPEN-02** | docs/RFC.md | Questão em Aberto | Alertas automáticos por e-mail em caso de falhas consecutivas adiados para fase 2 | TRANSCRICAO | [09:37] Larissa |
| **RFC-OPEN-03** | docs/RFC.md | Questão em Aberto | Particionamento ou lock para escalabilidade com múltiplos workers concorrentes | TRANSCRICAO | [09:13] Diego |
| **FDD-INT-01** | docs/FDD.md | Integração de Código | Invocação da publicação na outbox dentro de OrderService.changeStatus | CODIGO | src/modules/orders/order.service.ts |
| **FDD-INT-02** | docs/FDD.md | Integração de Código | Classes de erro de webhook estendendo AppError e catálogo compartilhado | CODIGO | src/shared/errors/index.ts |
| **FDD-INT-03** | docs/FDD.md | Integração de Código | Proteção de rota de replay manual de DLQ via requireRole('ADMIN') | CODIGO | src/middlewares/auth.middleware.ts |
| **FDD-INT-04** | docs/FDD.md | Integração de Código | Criação de src/worker.ts com ciclo de vida independente de src/server.ts | CODIGO | src/server.ts |
| **FDD-INT-05** | docs/FDD.md | Integração de Código | Reuso do logger estruturado Pino para ciclo de vida do worker e entregas | CODIGO | src/shared/logger/index.ts |
| **FDD-INT-06** | docs/FDD.md | Integração de Código | Middleware centralizado de tratamento de erros compatível com AppError | CODIGO | src/middlewares/error.middleware.ts |
| **FDD-MODEL-01** | docs/FDD.md | Modelagem de Dados | Modelagem de tabelas de webhooks utilizando UUID como chave primária | TRANSCRICAO | [09:51] Larissa |
| **FDD-SNAP-01** | docs/FDD.md | Decisão Técnica | Armazenamento de payload como snapshot renderizado no momento da inserção | TRANSCRICAO | [09:52] Larissa |
| **FDD-SEC-01** | docs/FDD.md | Segurança | Segredo criptográfico gerado exclusivamente por endpoint cadastrado | TRANSCRICAO | [09:21] Sofia |
| **FDD-SEC-02** | docs/FDD.md | Segurança | Rotação de credencial mantendo a anterior válida em paralelo por 24 horas | TRANSCRICAO | [09:21] Sofia |
| **FDD-SEC-03** | docs/FDD.md | Segurança | Cabeçalho X-Timestamp para detecção e mitigação de replay attacks pelo receptor | TRANSCRICAO | [09:44] Diego |
| **FDD-SEC-04** | docs/FDD.md | Segurança | Revisão de segurança reservada de 2 dias úteis pela Sofia antes do deploy | TRANSCRICAO | [09:46] Sofia |
| **FDD-POLL-01** | docs/FDD.md | Execução Técnica | Intervalo de polling contínuo do worker fixado em 2000 milissegundos | TRANSCRICAO | [09:09] Diego |
| **FDD-TO-01** | docs/FDD.md | Resiliência | Timeout estrito de requisição de saída fixado em 10 segundos | TRANSCRICAO | [09:42] Diego |
| **FDD-BACKOFF-01**| docs/FDD.md | Resiliência | Grade de retries escalonada em 1m, 5m, 30m, 2h, 12h perfazendo 5 tentativas | TRANSCRICAO | [09:17] Diego |
| **FDD-DLQ-01** | docs/FDD.md | Resiliência | Isolamento de eventos esgotados em tabela separada webhook_dead_letter | TRANSCRICAO | [09:18] Diego |
| **FDD-REPLAY-01**| docs/FDD.md | Resiliência | Endpoint de replay manual de eventos da DLQ recolocando na outbox como PENDING | TRANSCRICAO | [09:18] Diego |
| **FDD-EP-01** | docs/FDD.md | Contrato Público | POST /webhooks para criação de endpoints de notificação | TRANSCRICAO | [09:31] Marcos |
| **FDD-EP-02** | docs/FDD.md | Contrato Público | GET /webhooks listando endpoints ativos por cliente | TRANSCRICAO | [09:33] Bruno |
| **FDD-EP-03** | docs/FDD.md | Contrato Público | POST /webhooks/:id/rotate-secret para geração de nova chave | TRANSCRICAO | [09:21] Sofia |
| **FDD-EP-04** | docs/FDD.md | Contrato Público | GET /webhooks/:id/deliveries com histórico de envios e respostas | TRANSCRICAO | [09:34] Marcos |
| **FDD-EP-05** | docs/FDD.md | Contrato Público | POST /admin/webhooks/dead-letter/:id/replay restrito a administradores | TRANSCRICAO | [09:35] Diego |
| **FDD-RISK-01** | docs/FDD.md | Risco de Implementação | Acúmulo na outbox em queda do worker com controle de lotes e gauge | TRANSCRICAO | [09:08] Diego |
| **FDD-RISK-02** | docs/FDD.md | Risco de Implementação | Condição de corrida no replay manual da DLQ mitigada com transação atômica | TRANSCRICAO | [09:18] Diego |
| **ADR-001** | docs/adrs/ADR-001-outbox-no-mysql.md | Decisão de Arquitetura | Adoção do padrão Outbox no MySQL em vez de chamadas síncronas ou Redis | TRANSCRICAO | [09:06] Diego |
| **ADR-002** | docs/adrs/ADR-002-politica-retry-e-dlq.md | Decisão de Arquitetura | Política de retry com 5 tentativas, backoff de até 15h e tabela isolada de DLQ | TRANSCRICAO | [09:17] Diego |
| **ADR-003** | docs/adrs/ADR-003-autenticacao-hmac-sha256.md | Decisão de Arquitetura | Autenticação via HMAC-SHA256, segredo individual e rotação com grace period 24h | TRANSCRICAO | [09:20] Sofia |
| **ADR-004** | docs/adrs/ADR-004-entrega-at-least-once-e-idempotencia.md | Decisão de Arquitetura | Garantia at-least-once com cabeçalho X-Event-Id para desduplicação no cliente | TRANSCRICAO | [09:24] Diego |
| **ADR-005** | docs/adrs/ADR-005-worker-em-processo-separado-e-polling.md | Decisão de Arquitetura | Worker em processo Node independente com polling a cada 2 segundos no MySQL | TRANSCRICAO | [09:11] Diego |
| **ADR-006** | docs/adrs/ADR-006-reuso-de-padroes-da-codebase.md | Decisão de Arquitetura | Reuso estrito dos padrões da base de código (AppError, Pino, Zod, modules) | TRANSCRICAO | [09:28] Bruno |
| **ADR-007** | docs/adrs/ADR-007-payload-enxuto-e-snapshot-na-insercao.md | Decisão de Arquitetura | Payload enxuto sem items com snapshot serializado na inserção da outbox | TRANSCRICAO | [09:43] Diego |
