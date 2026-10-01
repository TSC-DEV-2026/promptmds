# 🤖 AI Rules

Duas pastas. Cada uma é o pacote de markdowns para gerar aquele sistema.

O projeto gerado, autenticador ou sistema de negócio, nasce com três pastas na raiz: `backend/` (API), `frontend/` (site) e `mobile/` (app).

O fluxo de pessoas (alteração, verificação, teste, liberação) está em `promptmds-fluxo.md`.

---

# 1. Autenticação global

Pasta: `autenticacao-global/`

Use estes arquivos para criar o autenticador. Ele faz duas coisas:

1. Cada sistema de negócio pergunta aqui se o CPF e a senha da pessoa conferem.
2. Ele próprio tem login. O admin global entra com e-mail e senha e abre a tela de pessoas, para ver se a pessoa está cadastrada.

| Arquivo | Papel |
|---|---|
| `promptmds-autenticador.md` | API, login do admin, tela de pessoas e rotas internal |
| `promptmds-commits.md` | Mensagem de commit e SemVer |
| `promptmds-git.md` | Branch, pull request e release |

Não guarda CNPJ, cargo nem dado de negócio.

---

# 2. Sistema do negócio

Pasta: `sistema/`

Use estes arquivos para criar academia, vendas ou o próximo negócio (API, site e app exclusivos daquele sistema):

| Arquivo | Papel |
|---|---|
| `promptmds-backend.md` | API. Tenant = empresa (CNPJ). Sem senha neste banco |
| `promptmds-frontend.md` | Site deste negócio. Troca de empresa aqui |
| `promptmds-mobile.md` | App deste negócio. Não abre o outro sistema |
| `promptmds-commits.md` | Mensagem de commit e SemVer |
| `promptmds-git.md` | Branch, pull request e release |

O login do site e do app é CPF e senha, na API deste sistema. Essa API pergunta ao autenticador se as credenciais conferem. O autenticador, à parte, tem o próprio login: o admin global entra com e-mail e senha e consulta o cadastro da pessoa.

---

# 📌 Princípio

Consistência > criatividade
