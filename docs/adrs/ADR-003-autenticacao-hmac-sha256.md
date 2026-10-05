# ADR-003: Autenticação de Mensagens via Assinatura HMAC-SHA256 e Segredo por Endpoint

## Status
Aceito

## Contexto
Como os webhooks trafegam pela internet pública em direção aos servidores de parceiros B2B, é imprescindível que os destinatários tenham capacidade de:
1. **Autenticar a origem:** Comprovar com certeza criptográfica que a notificação foi emitida pelo nosso OMS e não por um invasor malicioso simulando eventos.
2. **Garantir a integridade do payload:** Certificar que os dados do pedido (como status, valores e número do pedido) não foram adulterados em trânsito (MitM - Man-in-the-Middle).
3. **Prevenir ataques de repetição (Replay Attacks):** Permitir que os clientes detectem mensagens válidas reenviadas maliciosamente fora do tempo hábil.

Além disso, em termos de gerenciamento de chaves, compartilhar uma chave simétrica global entre todos os clientes traria alto risco de segurança: o vazamento de credenciais por parte de um único parceiro comprometeria toda a plataforma.

## Decisão
1. **Algoritmo de Assinatura:** Adotamos **HMAC-SHA256** computado sobre o corpo bruto (`raw JSON body`) do webhook despachado.
2. **Segredo Único por Endpoint (Webhook Secret):** Cada registro de webhook cadastrado no sistema terá um segredo criptográfico dedicado (gerado automaticamente no cadastro via `crypto.randomBytes(32).toString('hex')`).
3. **Headers Padronizados de Segurança:** Cada despacho HTTP incluirá:
   - `X-Signature`: Assinatura hexadecimal gerada pelo HMAC-SHA256 (`hmac.digest('hex')`).
   - `X-Timestamp`: Timestamp UNIX em segundos ou formato ISO 8601 no momento do despacho, permitindo ao cliente validar tolerância de clock e rejeitar replays antigos.
   - `X-Webhook-Id`: Identificador do webhook cadastrado para identificação da configuração e segredo correspondente pelo cliente.
4. **Transporte Seguro Obrigatório:** Validação estrita via Zod exigindo protocolo `https://` nas URLs de destino cadastradas. URLs `http://` serão rejeitadas no cadastro/atualização.
5. **Rotação com Grace Period de 24 Horas:** O sistema proverá um endpoint `POST /webhooks/:id/rotate-secret` para geração de nova chave. Para não derrubar integrações em produção durante a troca de chaves, o segredo antigo permanecerá válido e suportado em paralelo por um período de tolerância de 24 horas (`previousSecret` e `previousSecretExpiresAt`), sendo permanentemente descartado após essa janela.

## Alternativas Consideradas

### 1. Segredo Global da Plataforma
- **Descrição:** Usar uma única chave secreta compartilhada configurada em variáveis de ambiente para todos os clientes.
- **Motivo do descarte:** Extremamente inseguro. Caso um cliente logasse a secret acidentalmente (cenário já ocorrido historicamente), todos os demais parceiros estariam vulneráveis e uma rotação global forçada paralisaria todas as integrações.

### 2. Autenticação via Chaves Assimétricas (Assinatura RSA / Ed25519)
- **Descrição:** A plataforma assina com chave privada e publica chave pública em endpoint JWKS.
- **Motivo do descarte:** Adiciona complexidade computacional e de implementação para os desenvolvedores dos parceiros B2B. HMAC-SHA256 é o padrão amplamente aceito pela indústria (utilizado por Stripe, GitHub, Shopify) e possui suporte nativo imediato em qualquer linguagem moderna.

### 3. Autenticação via Basic Auth ou API Key estática no Header
- **Descrição:** Enviar uma API Key no header `Authorization` ou `X-Api-Key`.
- **Motivo do descarte:** Apenas verifica a presença de um token estático, mas não garante a integridade criptográfica do conteúdo do payload, não protegendo contra adulteração em trânsito nem replays.

## Consequências

### Positivas
- **Isolamento de Risco:** Comprometimento do segredo de um cliente afeta apenas seu próprio endpoint.
- **Integridade e Não-Repúdio:** O cliente tem certeza matemática de que o payload não foi forjado nem alterado.
- **Operação Segura sem Downtime:** O grace period de 24 horas garante que rotações de segurança possam ser executadas com zero tempo de inatividade para os clientes B2B.

### Negativas / Trade-offs
- **Complexidade do Cliente:** O cliente precisa implementar a lógica de cálculo HMAC e verificação de assinatura em seu receptor.
- **Modelagem de Banco de Dados:** Exige persistência segura de `secret`, `previousSecret` e `previousSecretExpiresAt` na tabela de configurações de webhook.
