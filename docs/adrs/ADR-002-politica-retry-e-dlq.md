# ADR-002: Política de Retry com Backoff Exponencial e Tabela Dedicada de DLQ

## Status
Aceito

## Contexto
Endpoints de clientes externos na internet estão sujeitos a indisponibilidades temporárias (falhas transitórias de rede, manutenções programadas, reinicializações de servidores e picos de carga). Para garantir a integridade da comunicação, o sistema de webhooks deve tentar reenviar notificações que não foram recebidas.

Entretanto, políticas de retry imediatas ou agressivas podem causar:
1. Efeito "thundering herd" ou piora do estado de clientes que já estão sobrecarregados.
2. Desperdício de recursos de rede e processamento do OMS tentando entregar eventos a clientes que mudaram de URL ou abandonaram a integração.
3. Se o retry for indefinido sem teto, a tabela de outbox acumulará um volume infinito de registros pendentes degradando os índices do banco.

Também se discutiu na reunião se eventos permanentemente falhos deveriam permanecer na tabela de outbox marcados como falhos ou ser movidos para uma estrutura dedicada de Dead Letter Queue (DLQ), e como seria viabilizado o reprocessamento.

## Decisão
1. **Política de Retry:** Adotamos um teto de 5 tentativas de entrega por evento, utilizando backoff exponencial escalonado nos intervalos:
   - Tentativa 1 (primeiro retry): após 1 minuto
   - Tentativa 2: após 5 minutos
   - Tentativa 3: após 30 minutos
   - Tentativa 4: após 2 horas
   - Tentativa 5: após 12 horas
   O tempo total acumulado da janela de tolerância a falhas é de aproximadamente 14 horas e 36 minutos (~15 horas), cobrindo paradas programadas de clientes.

2. **Timeout por Requisição:** Cada tentativa HTTP terá timeout estrito de 10 segundos. Se o cliente demorar mais de 10s ou responder status HTTP fora da faixa 2xx (status 4xx/5xx ou erro de rede/timeout), é contabilizada uma falha. Resposta 2xx (ex: 200, 201, 204) é considerada sucesso imediato.

3. **Isolamento de DLQ em Tabela Separada:** Se todas as 5 tentativas falharem, o evento é removido/marcado como falha definitiva na outbox e persistido em uma tabela separada: `webhook_dead_letter`. Essa tabela armazena o payload original, id do webhook, customer_id, quantidade de tentativas, timestamp da última falha, código HTTP ou mensagem de erro e stack trace.

4. **Replay Manual via Endpoint Admin:** O reprocessamento de eventos na DLQ será manual e exposto exclusivamente através de um endpoint administrativo protegido: `POST /admin/webhooks/dead-letter/:id/replay`. O replay recoloca o evento na tabela `webhook_outbox` com status pendente e contador de tentativas reiniciado, exigindo perfil de usuário `ADMIN` (`requireRole('ADMIN')` de [`src/middlewares/auth.middleware.ts`](file:///Users/wendlereis/Documents/projects/mba-ia-desafio-design-docs-com-ia/src/middlewares/auth.middleware.ts)) e registrando auditoria no Pino logger.

## Alternativas Consideradas

### 1. Retry Agressivo com Menos Tentativas (ex: 3 tentativas em intervalos curtos)
- **Descrição:** Tentar 3 vezes com intervalos de segundos ou poucos minutos.
- **Motivo do descarte:** Discussão direta na reunião apontou que clientes B2B passam por janelas de manutenção de até 2 horas. Uma política de 3 tentativas rápidas descartaria eventos legítimos antes do retorno do cliente, gerando falsos positivos de falha irreversível.

### 2. Retry Indefinido (Sem Limite de Tentativas)
- **Descrição:** Reenviar periodicamente com backoff até que o endpoint responda com sucesso.
- **Motivo do descarte:** Provoca inchaço perpétuo de registros na outbox ativa para clientes inativos ou que removeram seus servidores, consumindo IOPS de banco desnecessariamente.

### 3. Manter Falhas na Própria Tabela Outbox (Sem Tabela DLQ Separada)
- **Descrição:** Marcar o registro na `webhook_outbox` como status `DEAD_LETTER`.
- **Motivo do descarte:** Mistura o ciclo de vida da fila quente (alta taxa de leitura/escrita) com retenção fria para diagnóstico e auditoria. Uma tabela dedicada `webhook_dead_letter` simplifica os índices da outbox ativa e fornece um repositório isolado e limpo para análise e governança.

## Consequências

### Positivas
- **Alta Resiliência Operacional:** A janela de ~15 horas dá ampla margem para clientes recuperarem instabilidades sem intervenção humana.
- **Performance de Leitura Preservada:** Isolar eventos mortos na `webhook_dead_letter` mantém a tabela de outbox enxuta e focada em eventos transitórios.
- **Reprocessabilidade Controlada:** Permite suporte técnico e engenharia reprocessarem incidentes pontuais via endpoint autenticado de auditoria sem mexer diretamente em SQL de produção.

### Negativas / Trade-offs
- **Latência no Descarte:** Um evento incorreto ou destinado a um endpoint permanentemente quebrado demorará ~15 horas até atingir a DLQ.
- **Complexidade de Schema:** Exige criação e manutenção de uma entidade adicional no Prisma (`WebhookDeadLetter`) e lógica de movimentação entre tabelas.
