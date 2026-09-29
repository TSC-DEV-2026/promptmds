# 🤖 AI Rules

Duas pastas. Cada uma é o pacote de markdowns para gerar aquele sistema.

---

# 1. Autenticação global

Pasta: `autenticacao-global/`

Use estes arquivos para criar o autenticador (uma base de pessoas, login e senha):

| Arquivo | Papel |
|---|---|
| `promptmds-autenticador.md` | API, site de administração e rotas internal |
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

O login do site e do app é CPF e senha, na API deste sistema. Essa API pergunta ao autenticador. O admin global entra no autenticador com e-mail e senha.

---

# 📌 Princípio

Consistência > criatividade
