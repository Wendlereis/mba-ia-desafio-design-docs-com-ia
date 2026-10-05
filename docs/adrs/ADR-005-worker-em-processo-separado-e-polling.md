# ADR-005: Worker em Processo Separado com Polling de 2 Segundos

## Status
Aceito

## Contexto
O padrão Outbox necessita de um componente ativo para consumir registros de eventos pendentes na tabela `webhook_outbox` e disparar requisições HTTP aos endpoints cadastrados. 

Surgiram duas questões técnicas centrais na reunião:
1. **Topologia de Execução:** O consumidor deve rodar como rotina interna (ex: `setInterval`) dentro do mesmo processo da API HTTP Express ([`src/server.ts`](file:///Users/wendlereis/Documents/projects/mba-ia-desafio-design-docs-com-ia/src/server.ts)) ou em um processo Node.js dedicado?
2. **Mecanismo de Despertar/Consumo:** Deve-se utilizar polling periódico no banco de dados relacional ou mecanismos reativos como triggers de banco de dados?

Também foi levantado o requisito de latência estipulado pelo Product Manager (Marcos): os clientes B2B toleram até 10 segundos para a notificação ser recebida após a mudança de status, caracterizando "tempo real" aceitável para seus fluxos operacionais.

## Decisão
1. **Processo Separado (`src/worker.ts`):** O worker rodará em um processo Node.js dedicado, iniciado independentemente através do script `npm run worker`. Ele utiliza o mesmo schema Prisma e banco MySQL, porém com sua própria instância de `PrismaClient` para isolamento de pools de conexão e ciclo de vida de memória independente do servidor HTTP.
2. **Polling em Loop a Cada 2 Segundos:** O worker executa um loop assíncrono contínuo que realiza queries na `webhook_outbox` a cada 2000 milissegundos (`POLL_INTERVAL_MS = 2000`), selecionando lotes (*batches*) de eventos com status `PENDING` ou `FAILED` cujo `nextRetryAt <= now()`, ordenados por `createdAt ASC`.
3. **Execução Single-Worker Inicial com Ordenação por Pedido:** Na fase 1, rodamos uma única réplica do processo worker. Como os eventos são processados sequencialmente em lotes ordenados por data de criação (`createdAt`), a ordenação cronológica das transições de um mesmo pedido (`orderId`) é mantida de forma natural. A garantia de ordenação global entre múltiplos pedidos não é necessária e escalonamento horizontal concorrente foi postergado (com partição ou lock pessimista quando necessário no futuro).

## Alternativas Consideradas

### 1. Execução In-Process na API Express (ex: `setInterval` em `src/server.ts`)
- **Descrição:** Executar o loop de envio diretamente na memória da API web.
- **Motivo do descarte:** Se a API sofrer crash, deploy ou reiniciar por alta carga de tráfego web, o despacho de webhooks é interrompido. Além disso, operações de I/O pesado de rede e retries concorreriam com o event-loop de requisições de clientes da API REST, violando a separação de responsabilidades.

### 2. Triggers de Banco de Dados Notificando Processo Externo
- **Descrição:** Criar triggers no MySQL para notificar o worker no momento do `INSERT`.
- **Motivo do descarte:** O MySQL não dispõe de suporte nativo a mensageria ou pub/sub como o comando `LISTEN/NOTIFY` do PostgreSQL. Emular notificações via triggers no MySQL exigiria truques arriscados (como User Defined Functions - UDFs em C para escrever sockets ou chamar scripts shell externos), gerando graves riscos de segurança, instabilidade e dependência de extensões nativas de SO. O polling de 2 segundos é simples, confiável, não exige privilégios de DBA e atende folgadamente o SLA de 10 segundos.

## Consequências

### Positivas
- **Resiliência e Isolamento de Falhas:** Problemas de esgotamento de conexões HTTP ou lentidão do worker não derrubam nem degradam a API REST de pedidos.
- **SLA Respeitado com Baixa Complexidade:** Latência máxima típica no pior caso de ~2 segundos, muito abaixo do teto de 10 segundos tolerado pelos clientes.
- **Ciclo de Vida Independente:** Permite reiniciar o worker sem reiniciar a API e vice-versa, facilitando deploys e monitoramento operacional.

### Negativas / Trade-offs
- **Consumo Contínuo de Conexão no Banco:** O polling gera queries periódicas a cada 2 segundos no MySQL mesmo em períodos de ociosidade (mitigado por índice composto em `status` e `next_retry_at`).
- **Limitação de Escalabilidade Horizontal:** Limitar a um único worker rodando simultaneamente evita condições de corrida simples, mas exige evolução futura (ex: locks distribuídos ou `SELECT ... FOR UPDATE SKIP LOCKED`) quando o volume de pedidos escalar drasticamente.
