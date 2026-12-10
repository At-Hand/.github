# Como contribuir

Este é o guia padrão para os repositórios da at Hand. Quando um repositório tiver o próprio `CONTRIBUTING.md`, ele vale acima deste.

## Fluxo de trabalho

1. Crie uma branch a partir de `main`, com prefixo pelo tipo:
   - `feature/` nova funcionalidade
   - `fix/` correção
   - `docs/` documentação
   - `chore/` manutenção, dependências, configuração
2. Faça commits pequenos e descritivos.
3. Garanta que build, lint e testes passam localmente.
4. Abra um Pull Request para `main` usando o template.
5. Aguarde a revisão. Ninguém faz merge do próprio PR sem revisão, salvo correção urgente combinada com a equipe.

## Mensagens de commit

Seguimos o padrão [Conventional Commits](https://www.conventionalcommits.org/pt-br/):

```
feat: exporta questionário respondido em PDF
fix: corrige cálculo de conversão no painel
docs: adiciona guia de deploy
```

## Padrões de código

- **TypeScript**: `strict` ligado, sem `any` sem justificativa, componentes pequenos.
- **Python**: type hints em funções públicas, formatação com `ruff` ou `black`.
- Nomes de variáveis e funções em inglês; textos de interface em português (Brasil).

## Segurança e dados

- Nunca faça commit de `.env`, chaves, tokens ou dados de clientes.
- Use `.env.example` com valores fictícios para documentar variáveis.
- Veja a [política de segurança](SECURITY.md).

## Nomes de repositório

`kebab-case`, em minúsculas, pelo nome do produto: `crm`, `hub`, `assessment-platform`, `solomon-ia`. Não repita "at-hand" no nome; a organização já diz de quem é.
