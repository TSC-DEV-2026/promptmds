# Autenticação global

Markdowns para gerar o autenticador. Uma base: pessoa, CPF, e-mail e senha. Sem CNPJ e sem dado de negócio.

Dois usos, os dois obrigatórios:

1. Cada sistema de negócio valida CPF e senha aqui, de servidor para servidor.
2. O autenticador é um login em si. O admin global entra com e-mail e senha e, na tela de pessoas, vê se a pessoa está cadastrada.

| Arquivo | Quando ler |
|---|---|
| `promptmds-autenticador.md` | Sempre, antes de gerar a API, o login do admin e a tela de pessoas |
| `promptmds-commits.md` | Antes de commit, tag ou bump |
| `promptmds-git.md` | Antes de branch, pull request ou release |
| `../promptmds-fluxo.md` | Passo a passo: alteração, verificação, teste, liberação |

O sistema de negócio (academia, vendas, app) não sai desta pasta.

O repositório gerado tem `backend/`, `frontend/` e `mobile/` na raiz.
