# Política de segurança

A at Hand leva a segurança dos dados dos clientes a sério. Esta política vale para todos os repositórios da organização `At-Hand`.

## Como reportar uma vulnerabilidade

**Não abra uma issue pública** para relatar uma falha de segurança.

Use o recurso de relato privado do GitHub: na aba **Security** do repositório, clique em **Report a vulnerability**. Se não tiver acesso ao repositório, fale com a equipe at Hand pelos canais oficiais e peça um contato de segurança.

Inclua, se possível:

- o repositório e a versão ou commit afetados;
- os passos para reproduzir;
- o impacto que você observou;
- qualquer sugestão de correção.

## O que esperar

| Etapa | Prazo |
|---|---|
| Confirmação do recebimento | até 2 dias úteis |
| Avaliação inicial e severidade | até 5 dias úteis |
| Correção de falhas críticas | o mais rápido possível, com acompanhamento do relator |

Pedimos que o relato fique em sigilo até a correção ser publicada.

## Boas práticas internas

- Nunca faça commit de segredos, tokens, chaves ou arquivos `.env`. Use o AWS Secrets Manager ou as variáveis de ambiente do provedor.
- Nunca faça commit de dados pessoais ou de clientes (LGPD).
- Se um segredo vazar, revogue-o imediatamente e avise a equipe; apagar o commit não basta.
