# Sistema de Webhooks de Notificação de Pedidos — Design Docs

## Sobre o Desafio
Este projeto consiste na concepção e especificação de engenharia de software para a introdução de uma nova feature no Order Management System (OMS) existente: um **Sistema de Webhooks de Notificação de Pedidos (Outbound Webhooks)**. A partir da transcrição literal de uma reunião técnica interdisciplinar (`TRANSCRICAO.md`) entre Tech Lead, Product Manager, Engenheiro de Pedidos, Engenheiro de Plataforma e Engenheira de Segurança, além da análise aprofundada da base de código em Node.js, Express, TypeScript e Prisma ORM, foi concebido um pacote integral de artefatos de documentação técnica em nível executável para o time de desenvolvimento.

O objetivo central foi atuar como maestro técnico na utilização de modelos de Inteligência Artificial: formular o planejamento arquitetural, estruturar os prompts direcionados, auditar criticamente cada decisão, mitigar alucinações e assegurar total consistência e rastreabilidade bidirecional entre o código-fonte, a reunião e os documentos entregues.

---

## Ferramentas de IA Utilizadas
- **Claude / Gemini (Antigravity Agentic Assistant):** Utilizado como motor de raciocínio principal para análise estática da codebase, inspeção e interpretação detalhada da transcrição técnica, síntese arquitetural e geração iterativa dos documentos de design em formato Markdown.
- **Ferramentas de Navegação e Leitura de Código (`view_file`, `run_command`):** Empregadas pelo agente para analisar com precisão os arquivos de modelo de dados (`prisma/schema.prisma`), rotas, middlewares de autenticação e erro, e a lógica transacional do serviço de pedidos (`src/modules/orders/order.service.ts`).

---

## Workflow Adotado
Para garantir que a documentação técnica fosse consistente e que cada documento operasse no seu nível adequado de abstração sem redundâncias desnecessárias, o trabalho foi estruturado na seguinte ordem lógica:

1. **Exploração do Código e Transcrição:** Varredura completa da transcrição (`TRANSCRICAO.md`) para extrair participantes, requisitos declarados, alternativas descartadas, decisões acordadas e pontos adiados. Concomitantemente, inspeção profunda da arquitetura do repositório (`src/modules/orders/order.service.ts`, `src/middlewares/auth.middleware.ts`, `src/middlewares/error.middleware.ts`, `src/server.ts`, `src/shared/errors/`).
2. **Elaboração dos ADRs (Architectural Decision Records):** Formalização isolada das decisões arquiteturais fundamentais em formato MADR (`ADR-001` a `ADR-007`). As decisões serviram como alicerce técnico fechado para todo o pacote.
3. **Redação da Proposta Técnica (RFC):** Consolidação da visão arquitetural ampla com base nos ADRs, detalhando o problema, o resumo executivo, as alternativas descartadas com seus trade-offs e os pontos que permaneceram abertos para fases futuras.
4. **Especificação de Implementação (FDD):** Detalhamento técnico aprofundado com fluxos, contratos de endpoints, modelagem de dados no Prisma, matriz de erros no padrão `WEBHOOK_*`, estratégias de resiliência e a seção mandatória de integração com 4 caminhos reais da codebase existente.
5. **Consolidação de Requisitos de Negócio (PRD):** Alinhamento de objetivos de produto, métricas quantitativas de sucesso, personas, requisitos funcionais e não funcionais, critérios de aceite e escopo negativo (itens fora de escopo).
6. **Mapeamento de Rastreabilidade (Tracker):** Construção da matriz cruzada no `TRACKER.md` vinculando 100% dos itens às falas na transcrição (`[hh:mm] Nome`) ou aos arquivos do código-fonte.
7. **Revisão e Auditoria de Critérios:** Validação cruzada de cada item contra o checklist oficial de critérios de aceite do desafio.

---

## Prompts Customizados

Abaixo estão apresentados dois exemplos de prompts direcionados e estruturados que foram adaptados e aplicados durante o processo:

### Prompt 1: Extração Crítica de Decisões e Elaboração dos ADRs
```markdown
Você é o Tech Lead encarregado de documentar as decisões de arquitetura de um Order Management System (Node.js/TypeScript/Prisma).
Com base estrita na reunião em TRANSCRICAO.md e na análise dos arquivos reais em src/ e prisma/, produza os Architectural Decision Records (ADRs) no formato MADR:
- Status, Contexto, Decisão, Alternativas Consideradas (com trade-off real do descarte), Consequências (positivas e negativas).
- Garanta que pelo menos um ADR referencie explicitamente caminhos de arquivos e classes da codebase atual (ex: order.service.ts, auth.middleware.ts).
- Cubra com rigor:
  1. Transactional Outbox no MySQL
  2. Retry com Backoff e DLQ
  3. HMAC-SHA256 e rotação de secret
  4. Garantia at-least-once com X-Event-Id
  5. Worker em processo separado com polling
  6. Reuso dos padrões da codebase (AppError, Pino, modules)
Não alucine tecnologias não mencionadas. Mantenha os trade-offs ancorados no contexto de um time pequeno e SLA de 10s.
```

### Prompt 2: Elaboração da Especificação Técnica de Implementação (FDD)
```markdown
Atue como Engenheiro de Software Sênior e gere o Feature Design Document (docs/FDD.md) acionável para o time de desenvolvimento.
Requisitos obrigatórios:
1. Apresentar fluxos detalhados (enfileiramento na transação de orders, polling do worker, retry e DLQ).
2. Definir contratos públicos de API para pelo menos 4 endpoints HTTP com exemplos de request, response e status codes.
3. Especificar matriz de erros com códigos no padrão "WEBHOOK_*".
4. Detalhar resiliência (timeout de 10s, retries com backoff em 5 etapas) e observabilidade (métricas, Pino logs estruturados, tracing).
5. Seção obrigatória: "Integração com o sistema existente", citando nominalmente pelo menos 4 caminhos de arquivos reais do repositório (ex: src/modules/orders/order.service.ts, src/shared/errors/index.ts, src/middlewares/auth.middleware.ts, src/server.ts) e descrevendo com precisão o acoplamento de código.
```

---

## Iterações e Ajustes

Durante a produção com os modelos de IA, intervenções críticas foram necessárias para garantir conformidade rigorosa com a reunião e com a codebase:

1. **Ajuste na Origem do `customerId` no Cadastro de Webhooks:**
   - *Desvio Inicial da IA:* Na primeira geração da rota `POST /webhooks`, a IA assumiu que o `customerId` seria extraído automaticamente do token JWT do usuário conectado.
   - *Ajuste Crítico:* Ao analisar a discussão entre Bruno e Marcos na reunião (`[09:32]`), corrigiu-se que os operadores do OMS utilizam seus próprios logins internos (`UserRole: ADMIN | OPERATOR`) para gerenciar recursos em nome dos clientes. Portanto, o `customerId` deve ser recebido explicitamente no corpo da requisição ou parâmetros de rota, e não derivado de uma claim de cliente no JWT. O contrato do endpoint no FDD e no PRD foi retificado.
2. **Prevenção de Inclusão de Itens no Payload do Evento (Thin Payload):**
   - *Desvio Inicial da IA:* O modelo tentou incluir a lista completa de produtos (`items: [{ productId, quantity, price }]`) no JSON do evento de notificação disparado aos parceiros.
   - *Ajuste Crítico:* A fala de Diego (`[09:43]`) determinou categoricamente que o payload deve ser enxuto (sem `items`) para não inflar o banco e a rede, orientando os parceiros a bater em `GET /orders/:id` caso demandem o detalhamento dos itens comprados. O contrato de payload no FDD e o ADR-007 foram refinados para assegurar essa restrição técnica de dados.
3. **Correção no Momento de Renderização do Payload (Snapshot vs Just-in-Time):**
   - *Desvio Inicial da IA:* Inicialmente, o worker foi orientado a ler o `orderId` da outbox e buscar o pedido no banco no momento do envio.
   - *Ajuste Crítico:* Conforme acordado no fechamento da reunião por Larissa, Diego e Bruno (`[09:51] - [09:52]`), o evento deve armazenar o snapshot renderizado no ato do `INSERT` na outbox, garantindo imutabilidade histórica mesmo se o pedido sofrer transições posteriores antes da entrega. O schema Prisma e a lógica do FDD foram adaptados.
4. **Inclusão da Seção Obrigatória de Riscos de Implementação e Mitigação no FDD:**
   - *Refinamento Pós-Feedback:* Identificou-se que o FDD original carecia da seção de riscos de implementação especificada nos mínimos do enunciado. Foram adicionados e quantificados (com probabilidade, impacto e mitigação) os riscos de acúmulo na outbox por queda do worker, condições de corrida no replay concorrente da DLQ por administradores, esgotamento de pool do Prisma em chamadas lentas e degradação de concorrência por clientes lentos.

---

## Como Navegar a Entrega

A documentação gerada está organizada na pasta [`docs/`](file:///Users/wendlereis/Documents/projects/mba-ia-desafio-design-docs-com-ia/docs/) e recomenda-se a seguinte ordem sequencial de leitura:

```
.
├── README.md                                # Documentação do processo e visão geral
├── TRANSCRICAO.md                           # Transcrição literal da reunião técnica
└── docs/
    ├── PRD.md                              # 1. Por que e o quê: Visão de Produto, Requisitos e Métricas
    ├── RFC.md                              # 2. Como propor: Arquitetura, Alternativas e Questões em Aberto
    ├── adrs/                               # 3. Decisões pontuais fundamentadas:
    │   ├── ADR-001-outbox-no-mysql.md
    │   ├── ADR-002-politica-retry-e-dlq.md
    │   ├── ADR-003-autenticacao-hmac-sha256.md
    │   ├── ADR-004-entrega-at-least-once-e-idempotencia.md
    │   ├── ADR-005-worker-em-processo-separado-e-polling.md
    │   ├── ADR-006-reuso-de-padroes-da-codebase.md
    │   └── ADR-007-payload-enxuto-e-snapshot-na-insercao.md
    ├── FDD.md                              # 4. Como construir: Especificação detalhada de implementação
    └── TRACKER.md                          # 5. Rastreabilidade: Matriz de cruzamento dos itens com a fonte
```
