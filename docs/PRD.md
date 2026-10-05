# PRD: Product Requirements Document — Sistema de Webhooks de Notificação de Pedidos

## 1. Resumo e Contexto da Feature
O Order Management System (OMS) gerencia operações de pedidos, clientes e estoque para empresas e distribuidores parceiros. Três grandes clientes corporativos B2B — **Atlas Comercial**, **MaxDistribuição** e **Nova Cargo** — solicitaram formalmente a capacidade de receber notificações automatizadas e em tempo real no momento em que o status dos seus pedidos é atualizado na nossa plataforma.

Atualmente, esses clientes realizam consultas repetitivas e frequentes via polling na rota `GET /orders` para identificar mudanças de status. Esse modelo consome recursos computacionais excessivos, gera lentidão nas operações de ambas as partes e coloca nossa empresa em risco direto de perda de clientes estratégicos (a Atlas Comercial sinalizou possibilidade de migração para a concorrência caso o recurso não seja entregue até o fim do trimestre corrente).

Esta feature introduz um subsistema de **Webhooks Outbound de Notificação de Pedidos**, permitindo que os parceiros registrem suas URLs seguras e recebam notificações instantâneas e confiáveis sempre que ocorrerem transições no ciclo de vida de seus pedidos.

---

## 2. Problema e Motivação
- **Ineficiência Operacional do Polling:** Parceiros consultam periodicamente a listagem de pedidos, gerando alto tráfego inútil na nossa infraestrutura quando nada mudou e atraso na identificação de status quando uma mudança ocorre entre intervalos de consulta.
- **Latência no Fluxo Logístico:** Para operações B2B de distribuição e carga, atrasos na percepção de mudanças para `PAID`, `PROCESSING` ou `SHIPPED` causam filas de espera em galpões e atrasos no despacho de caminhões.
- **Risco Iminente de Churn:** Risco real de cancelamento de contrato por parte de grandes contas corporativas que exigem integração moderna orientada a eventos.
- **Falta de Padronização e Segurança:** Clientes necessitam de garantias de integridade (saber que a mensagem veio da nossa plataforma e não foi forjada) e mecanismos de tolerância caso seus próprios servidores passem por instabilidades ou manutenções.

---

## 3. Público-Alvo e Cenários de Uso

### Público-Alvo
1. **Desenvolvedores e Engenheiros de Integração B2B:** Responsáveis técnicos em clientes como Atlas Comercial e MaxDistribuição que integram seus ERPs/WMSs à nossa API.
2. **Gerentes de Operações e Logística de Clientes B2B:** Usuários que dependem do fluxo de status para expedir pedidos rapidamente.
3. **Equipe de Suporte e Engenharia Interna (OMS):** Operadores e administradores internos que necessitam auditar entregas e reprocessar falhas.

### Cenários de Uso
- **Cenário 1: Notificação Automática de Expedição:** O operador no OMS altera o status do pedido da Atlas Comercial para `SHIPPED`. O sistema detecta o evento e dispara uma notificação HTTP POST para o endpoint do ERP da Atlas Comercial em menos de 10 segundos. O ERP da Atlas agenda o recebimento no centro de distribuição sem intervenção humana.
- **Cenário 2: Tolerância a Falhas durante Manutenção do Cliente:** O servidor da MaxDistribuição fica fora do ar para manutenção de banco por 2 horas. O OMS tenta entregar o evento, detecta falha e realiza novas tentativas automáticas com intervalos crescentes. Quando a MaxDistribuição restabelece seus servidores, o evento é entregue com sucesso e confirmado.
- **Cenário 3: Rotação Preventiva de Chave de Segurança:** Um parceiro suspeita que o segredo do seu webhook foi exposto internamente. Ele solicita rotação de chave via API e recebe um novo segredo, mantendo o antigo ativo por 24 horas para atualizar seus serviços sem qualquer indisponibilidade de entrega.

---

## 4. Objetivos e Métricas de Sucesso

### Objetivos de Negócio
- Eliminar o risco de churn dos clientes B2B (Atlas Comercial, MaxDistribuição e Nova Cargo) até o final do trimestre.
- Reduzir drasticamente o tráfego ocioso de leitura na rota `GET /orders`.
- Prover um mecanismo moderno e confiável de integração orientado a eventos.

### Métricas de Sucesso Quantitativas
1. **Tempo de Entrega (Latência de Notificação):** Pelo menos **99% das notificações de webhook despachadas em menos de 10 segundos** após a confirmação da mudança de status no banco de dados (`p99 < 10s`).
2. **Taxa de Sucesso na Entrega:** Alcançar **99,5% de entregas bem-sucedidas** para endpoints de clientes que estejam operacionais dentro da janela de retry de 15 horas.
3. **Redução de Carga de Polling:** **Redução de no mínimo 60% no volume de requisições `GET /orders`** originadas pelos clientes B2B piloto após 30 dias de adoção dos webhooks.
4. **Retenção de Clientes:** **Zero churn** dos clientes estratégicos (Atlas, MaxDistribuição e Nova Cargo) decorrente de limitações na integração de pedidos no fechamento do trimestre.

---

## 5. Escopo

### Incluso no Escopo
- Cadastro, consulta, atualização e remoção de endpoints de webhook via API REST autenticada.
- Suporte a múltiplos endpoints por cliente e filtragem seletiva de eventos por status de pedido desejado.
- Assinatura criptográfica HMAC-SHA256 para todas as notificações de saída, com chave secreta exclusiva por endpoint.
- Rotação de credencial secreta via API com janela de tolerância (*grace period*) de 24 horas.
- Garantia de entrega *at-least-once* com identificador único `X-Event-Id` para desduplicação no cliente.
- Mecanismo automático de retry com backoff exponencial em 5 tentativas cobrindo uma janela de até ~15 horas.
- Dead Letter Queue (DLQ) para isolamento de eventos que falharem após todas as 5 tentativas.
- Endpoint de consulta ao histórico de entregas de cada webhook.
- Endpoint administrativo exclusivo para replay manual de eventos retidos na DLQ (restrito a `ADMIN`).

### Fora de Escopo (Explicitamente Descartados ou Adiados na Reunião)
1. **Disparo de E-mails em Falhas Consecutivas:** Descartado explicitamente na reunião (adiado para fases futuras) para não sobrecarregar o escopo com integrações a provedores de e-mail transacional.
2. **Dashboard Visual / Interface Gráfica:** Descartado na reunião. Todo o gerenciamento e histórico nesta fase inicial serão operados exclusivamente via API REST; interfaces visuais são responsabilidade de projetos futuros do time de front-end.
3. **Webhooks Inbound (Recebimento):** O escopo contempla apenas notificações de saída (*outbound webhooks*). O OMS não receberá webhooks de parceiros.
4. **Rate Limiting de Saída por Destinatário:** Adiado na reunião como ponto em aberto para observação de tráfego real em produção antes de introduzir regras de estrangulamento.
5. **Arquivamento e Purga Automática de Registros Entregues:** A limpeza de registros antigos com mais de 30 dias será tratada como tarefa operacional futura.

---

## 6. Requisitos Funcionais

- **PRD-FR-01 (Cadastro de Webhook):** O sistema deve permitir o cadastro de novos endpoints de webhook para um cliente via `POST /webhooks`, informando a URL de destino e a lista de status de pedidos monitorados. O sistema deve gerar e retornar uma chave secreta exclusiva no momento da criação.
- **PRD-FR-02 (Obrigatoriedade de URL Segura HTTPS):** O sistema deve validar e exigir obrigatoriamente protocolo seguro `https://` para qualquer URL de webhook cadastrada ou atualizada, rejeitando URLs `http://` com erro de validação.
- **PRD-FR-03 (Filtro Seletivo de Eventos):** O sistema deve permitir que cada webhook configure quais transições de status deseja ouvir (ex: apenas `["SHIPPED", "DELIVERED"]`). O sistema não deve enfileirar eventos se o status do pedido não estiver na lista de interesse do webhook do cliente.
- **PRD-FR-04 (Consulta e Gestão de Webhooks):** O sistema deve permitir que o cliente consulte a lista de seus webhooks cadastrados (`GET /webhooks`), atualize configurações (`PATCH /webhooks/:id`) ou remova endpoints existentes (`DELETE /webhooks/:id`).
- **PRD-FR-05 (Rotação de Segredo com Grace Period):** O sistema deve disponibilizar um endpoint (`POST /webhooks/:id/rotate-secret`) para geração de uma nova chave secreta, mantendo a chave antiga funcional em paralelo durante 24 horas para garantir migração sem indisponibilidade.
- **PRD-FR-06 (Consulta de Histórico de Entregas):** O sistema deve permitir que o cliente consulte o histórico das últimas entregas realizadas para um webhook (`GET /webhooks/:id/deliveries`), exibindo status code retornado, tempo de resposta, timestamp e status de sucesso/falha.
- **PRD-FR-07 (Enfileiramento Atômico de Eventos):** O sistema deve enfileirar o evento de notificação dentro da mesma transação do banco de dados que executa a alteração de status do pedido (`changeStatus`), garantindo que nenhum evento seja perdido se a transação comitar, e nenhum evento seja criado se a transação sofrer rollback.
- **PRD-FR-08 (Assinatura de Autenticação HMAC-SHA256):** O sistema deve calcular a assinatura HMAC-SHA256 sobre o corpo JSON da mensagem utilizando a chave secreta do endpoint e enviá-la no cabeçalho HTTP `X-Signature`.
- **PRD-FR-09 (Cabeçalhos Padronizados de Rastreabilidade):** O sistema deve enviar em cada despacho os cabeçalhos `X-Event-Id` (UUID único do evento), `X-Timestamp` (timestamp do envio) e `X-Webhook-Id` (identificador do endpoint).
- **PRD-FR-10 (Payload Enxuto com Snapshot):** O sistema deve enviar um payload JSON no formato de snapshot capturado no momento da transição, contendo identificadores e metadados essenciais do pedido sem a lista detalhada de itens.
- **PRD-FR-11 (Mecanismo de Retentativas Automáticas com Backoff):** Em caso de falha de conexão ou resposta diferente de 2xx, o sistema deve retentar o envio em 5 etapas escalonadas (após 1m, 5m, 30m, 2h e 12h).
- **PRD-FR-12 (Isolamento em Dead Letter Queue - DLQ):** Eventos que falharem após todas as 5 tentativas devem ser movidos para uma tabela dedicada de DLQ com o motivo do erro e histórico de tentativas.
- **PRD-FR-13 (Replay Manual de DLQ Restrito a Admin):** O sistema deve disponibilizar um endpoint administrativo (`POST /admin/webhooks/dead-letter/:id/replay`) restrito a usuários com perfil `ADMIN`, permitindo reenfileirar eventos da DLQ para novo processamento e registrando auditoria.

---

## 7. Requisitos Não Funcionais

- **PRD-NFR-01 (Latência de Despacho):** O processamento do evento deve iniciar em menos de 2 segundos após a gravação na outbox, garantindo entrega em menos de 10 segundos no destino para clientes responsivos.
- **PRD-NFR-02 (Timeout de Requisição HTTP):** O worker deve interromper requisições que não responderem em até 10 segundos, marcando a tentativa como falha por timeout.
- **PRD-NFR-03 (Limite de Tamanho de Mensagem):** O payload do evento não deve ultrapassar 64 KB. Caso exceda, a emissão deve ser abortada com erro estruturado.
- **PRD-NFR-04 (Garantia de Entrega At-Least-Once):** O sistema garante que todo evento válido será entregue pelo menos uma vez, cabendo ao cliente implementar desduplicação pelo cabeçalho `X-Event-Id`.
- **PRD-NFR-05 (Isolamento de Processo):** O worker de envio deve rodar em processo Node.js separado da API web para que falhas ou sobrecargas de I/O de rede não afetem a disponibilidade das rotas REST de clientes.
- **PRD-NFR-06 (Conformidade com a Codebase):** Todo o tratamento de erros deve adotar códigos com prefixo `WEBHOOK_*`, herdar de `AppError` e ser integrado com o logger Pino e middleware existente.

---

## 8. Decisões e Trade-offs Principais
- **Transactional Outbox no MySQL vs. Fila Externa (Redis/Kafka):** Optamos por Outbox no MySQL para assegurar consistência ACID nativa sem o custo operacional e o risco de inconsistência (dual-write) de introduzir um broker de mensagens externo.
- **Polling de 2s vs. Triggers de Banco de Dados:** Adotamos polling simples no MySQL, pois o banco não possui recursos de pub/sub nativos com processos externos (`LISTEN/NOTIFY`), e 2s atende com folga a exigência de menos de 10s.
- **Payload Enxuto vs. Payload Completo:** Decidimos não incluir os itens do pedido no webhook para economizar banda e armazenamento. O cliente pode consultar `GET /orders/:id` caso precise do detalhe de itens.
- **5 Tentativas em ~15h vs. Tentativas Indefinidas:** Limitamos a 5 tentativas com backoff para cobrir janelas razoáveis de manutenção dos clientes sem inflar a base de dados com eventos de clientes abandonados.

---

## 9. Dependências
- **Acesso ao Banco MySQL Existente:** Requer aplicação de migrações do Prisma criando as tabelas de suporte a webhooks.
- **Infraestrutura de Processamento (Worker):** Requer configuração de processo em background executando `npm run worker` no ambiente de hospedagem.
- **Implementação do Consumidor pelos Clientes:** A entrega depende de os clientes B2B configurarem servidores HTTP receptores compatíveis com validação HMAC-SHA256 e suporte a HTTPS.

---

## 10. Riscos e Mitigação

| Risco | Probabilidade | Impacto | Mitigação |
| :--- | :---: | :---: | :--- |
| **Sobrecarga de I/O no MySQL pelo Polling do Worker** | Média | Médio | Criar índices compostos específicos (`[status, nextRetryAt]`, `[createdAt]`) e processar em lotes controlados com limite de registros por ciclo. |
| **Comprometimento de Segredo Criptográfico por Cliente** | Baixa | Alto | Implementar segredos dedicados por webhook (sem chave global) e prover endpoint de rotação imediata com 24h de transição sem parada. |
| **Inundação de Requisições em Clientes Lentos (Thundering Herd)** | Média | Alto | Timeout rígido de 10s por chamada, backoff exponencial agressivo nos retries e monitoramento ativo para introdução de rate limiting de saída caso necessário. |
| **Vencimento do Prazo Comercial (Fim do Trimestre)** | Média | Alto | Escopo estritamente enxuto e priorizado (3 sprints planejadas), descartando recursos secundários como dashboard visual e alertas por e-mail. |

---

## 11. Critérios de Aceitação
1. Um usuário autenticado consegue criar um webhook informando uma URL HTTPS válida e lista de status, recebendo o segredo de validação na resposta.
2. URLs cadastradas com prefixo `http://` são imediatamente rejeitadas com erro de validação 400.
3. Quando um pedido de um cliente tem seu status alterado via `changeStatus`, o evento é gravado atomicamente na tabela de outbox na mesma transação.
4. O worker lê os eventos pendentes e entrega a notificação na URL cadastrada em menos de 10 segundos, com headers `X-Signature`, `X-Event-Id`, `X-Timestamp` e `X-Webhook-Id`.
5. Se o endpoint do cliente responder com código de erro (ou timeout de 10s), o sistema agenda o primeiro retry para 1 minuto depois, seguindo a tabela de backoff até a 5ª tentativa.
6. Após 5 falhas consecutivas, o evento é transferido para a tabela de DLQ e o histórico de entregas exibe os 5 registros de falha com seus respectivos códigos e motivos.
7. Apenas usuários com a role `ADMIN` conseguem acionar o endpoint de replay da DLQ; tentativas com perfil `OPERATOR` retornam HTTP 403 Forbidden.
8. Ao solicitar a rotação de secret, o cliente recebe uma nova chave e consegue validar requisições usando tanto a nova secret quanto a antiga durante o período de 24 horas.

---

## 12. Estratégia de Testes e Validação
- **Testes Unitários:** Validação dos schemas Zod (rejeição de HTTP, formatos de status), cálculo correto de assinatura HMAC-SHA256 e cálculo dos tempos de backoff exponencial.
- **Testes de Integração:** 
  - Teste da transação em `OrderService.changeStatus` assegurando rollback da outbox em falhas forçadas de pedido.
  - Testes do CRUD de webhooks e histórico de entregas com autenticação JWT.
  - Testes de autorização por perfil no endpoint de replay da DLQ.
- **Testes de Ponta a Ponta (End-to-End):**
  - Subir mock server HTTP simulando receptor do cliente (Atlas Comercial).
  - Executar mudança de status de pedido na API, verificar polling do worker e validar se o mock server recebeu a notificação com os headers corretos e assinatura válida dentro de 10 segundos.
  - Simular indisponibilidade temporária no mock server para validar os retries e migração final para DLQ.
