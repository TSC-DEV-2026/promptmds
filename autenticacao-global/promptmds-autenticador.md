# 📘 AI RULES — AUTENTICADOR GLOBAL

---

## 🎯 OBJETIVO

Gerar **um** sistema de autenticação, com **uma** base, usado por todos os sistemas de negócio (academia, vendas e os que vierem).

Este sistema prova quem é a pessoa e guarda o login. Ele não guarda CNPJ, cargo, nem dado de negócio.

Dois usos, os dois obrigatórios. Um não substitui o outro:

1. **Validação para os sistemas.** Academia, vendas e o app de cada um conferem CPF e senha aqui, de servidor para servidor (`/internal/*`). Nenhum deles grava senha. Nenhum abre este site.
2. **Login deste autenticador.** Quem opera a base entra neste site com e-mail e senha. Logado, abre a tela de pessoas e vê se a pessoa está cadastrada (CPF, e-mail, nome, se está ativa). Sem essa sessão, a tela não existe.

A IA DEVE:

* Seguir rigorosamente este documento
* Priorizar consistência sobre criatividade
* Gerar código pronto para produção
* Gerar a API internal **e** o site com login do admin e a tela de consulta de pessoas
* Tratar o contrato HTTP, as camadas, o envelope, a paginação, o `fields`, o Alembic e o log como na seção Contrato deste arquivo

Cada sistema de negócio é outro repositório e outro site. O app de cada sistema também é outro produto. Os dois falam com este autenticador. Nenhum deles grava senha.

---

## 🧱 STACK PADRÃO

* **API:** FastAPI + SQLAlchemy + PostgreSQL + Pydantic
* **Site de administração:** React + Vite + TypeScript, no mesmo origin da API (stack na seção Site de administração)
* **JWT:** `PyJWT[crypto]`. Emissão **EdDSA** (Ed25519) com `kid`. Janela `JWT_ACCEPT_HS256=true` valida HS256 legado. Refresh opaco é proibido
* **Senha:** `passlib` (bcrypt). Nunca texto plano

O site de administração é o login deste sistema: quem opera a base entra aqui e consulta pessoas. Academia e vendas não são telas deste site. Sem o site, o autenticador não está pronto.

---

## 📁 ESTRUTURA

A raiz do repositório tem três pastas. A API não fica solta na raiz. O site não fica em `web/`.

```
backend/
├── app/
│   ├── api/routes/
│   ├── api/dependencies/
│   ├── core/
│   │   ├── config.py
│   │   └── security.py
│   ├── models/
│   ├── schemas/
│   ├── services/
│   ├── repositories/
│   └── db/
├── main.py
└── alembic/
frontend/
└── src/          ← Vite. Proxy `/api` para o FastAPI
mobile/
```

`mobile/` nasce vazia: este autenticador não tem aplicativo. `_logs/` fica na raiz, ao lado das três pastas.

---

## 👤 O QUE ESTA BASE GUARDA

A pessoa, uma vez:

| Campo | Papel |
|---|---|
| `id` | `BigInteger`, PK |
| `cpf` | login dos sistemas de negócio. Único, só dígitos |
| `email` | obrigatório, único. Convite, verificação e troca de senha. Não é o login dos sistemas |
| `password_hash` | só aqui |
| `full_name` | nome |
| `email_verified` | o link do e-mail foi confirmado. Não trava o login |
| `is_active` | desativado não autentica |
| `is_platform_admin` | opera esta base. Nasce por seed |
| `auth_version` | inteiro. Sobe em troca de senha, desativação e **logout-all** (não sobe no logout de um aparelho) |

Não existem `tenant`, `tenant_id`, CNPJ, cargo, altura, peso, comissão ou meta.

O admin global nasce por seed: uma pessoa com `is_platform_admin`, CPF, e-mail e senha. Ele vê a base, corrige CPF ou e-mail e desativa a pessoa em todos os sistemas. Não escolhe cargo nem empresa. Cliente de academia ou de vendas não passa por ele.

---

## 🔗 ROTAS

Prefixo `/api/v1`.

### Sessão do próprio site (cookie)

O browser do site de administração fala só com esta API, no mesmo origin.

| Rota | Uso |
|---|---|
| `POST /auth/login` | e-mail + senha. Só `is_platform_admin`. Cookie HttpOnly. JSON da pessoa, sem JWT. Cria `sessions.sid` |
| `POST /auth/refresh` | rotaciona o refresh da mesma `sid` |
| `POST /auth/logout` | revoga **só** a sessão corrente (`sid`) e os refresh dela; **não** sobe `auth_version` |
| `POST /auth/logout-all` | sobe `auth_version`, revoga todas as sessões e apaga cookies |
| `GET /auth/sessions` | lista sessões ativas (id, client, created_at, current) |
| `GET /auth/me` | pessoa da sessão |
| `POST /auth/forgot-password` | resposta igual exista ou não o e-mail |
| `POST /auth/reset-password` | token + senha nova |
| `POST /auth/change-password` | sessão ativa. Senha atual + senha nova. Kill global (`auth_version`) |
| `GET /auth/verify-email` | token do e-mail |
| `POST /auth/resend-verification` | reenvio |

`X-Client: web`. Mutations com `X-CSRF-Token`. Após mutation autenticada com sucesso, o CSRF rotaciona (`q9c` novo + header `X-CSRF-Token-New`). Access 15 min. Refresh 30 dias, JWT, hash no banco, rotação. Tabela `sessions` com claim `sid` no access e no refresh. Cada request compara `auth_version` e recusa `sid` revogado. Refresh já revogado, reapresentado depois de 15 segundos, revoga a família. Login/refresh/logout/logout-all respondem `Cache-Control: no-store`. Rate limit por IP e por conta (e-mail). Logs estruturados (`event=…`); pico de abuso emite `CRITICAL` com `event=auth_abuse_alert`.

Access e refresh são JWT (`PyJWT`, EdDSA). Os dois levam `sub` numérico e `sid`. No decode, desligar `verify_sub`. O `typ` separa os dois. O banco guarda só o SHA-256 do refresh, amarrado a `session_id`. O valor do cookie é o JWT.

Payload do access deste site:

```json
{
  "sub": 1,
  "auth_version": 3,
  "sid": "…",
  "typ": "access",
  "exp": 1234567890,
  "iat": 1234567890
}
```

Payload do refresh deste site:

```json
{
  "sub": 1,
  "auth_version": 3,
  "typ": "refresh",
  "jti": "identificador único",
  "exp": 1234567890,
  "iat": 1234567890
}
```

Sem `tenant_id`. Token de e-mail (convite, redefinição, verificação) continua opaco. Não é sessão.

### Pessoas (recurso)

`people` segue as 5 rotas do Contrato (lista paginada, detalhe, POST, PUT, DELETE). Só `is_platform_admin`. A lista aceita os filtros nomeados `cpf` e `email`: é assim que a tela do admin descobre se a pessoa está cadastrada.

`PersonCreate`: `cpf`, `email`, `full_name`. Sem senha no body e sem CNPJ. CPF só dígitos, único. A senha inicial nasce aqui (convite por e-mail, token de definição de senha). `PersonOut` não leva hash.

### Uso pelos sistemas de negócio (servidor a servidor)

Header `X-Api-Key` igual a `AUTHENTICATOR_API_KEY`. Sem cookie e sem JWT de usuário.

| Rota | Uso |
|---|---|
| `POST /internal/auth/verify` | CPF + senha. Devolve `person_id`, `cpf`, `email`, `full_name`, `email_verified`, `is_active`, `auth_version`. Senha errada: 401. E-mail não verificado não recusa. Pessoa inativa: 403 |
| `POST /internal/people` | achar por CPF ou criar. Corpo: `cpf`, `email`, `full_name`. `password` opcional. Sem senha: dispara o convite para a pessoa definir a senha. Com senha: grava o hash e não dispara esse convite. CPF já existente: devolve o mesmo `person_id`, não troca a senha e não altera o e-mail já gravado. Resposta: `person_id` e `created` |
| `GET /internal/people/{id}` | estado atual (`is_active`, `email_verified`, `auth_version`) |
| `POST /internal/auth/forgot-password` | o sistema de negócio repassa o e-mail |
| `POST /internal/auth/reset-password` | o sistema de negócio repassa token + senha nova |
| `POST /internal/auth/change-password` | o sistema de negócio repassa `person_id` + senhas |

Estas rotas não emitem cookie de negócio e não escolhem tenant.

---

## 🔐 REGRAS

* Uma pessoa, um CPF, um e-mail, uma senha, para todos os sistemas
* O admin global entra neste site com e-mail e senha. Os sistemas de negócio conferem CPF e senha
* Ariel na academia e na loja é o mesmo `person_id`
* Troca de senha, desativação e **logout-all** sobem `auth_version` e revogam sessões/refresh **deste** autenticador. **Logout** revoga só o `sid` corrente
* O sistema de negócio compara `auth_version` em cada request (cache de cerca de 60 segundos) e no refresh. Se mudou, encerra a sessão daquele sistema
* E-mail não verificado não impede o `verify`. O e-mail segue para convite, verificação e troca de senha
* Pessoa inativa: `verify` responde 403
* CPF normalizado para só dígitos antes de gravar e antes de buscar
* Access e refresh são JWT EdDSA (`sid` obrigatório nas emissões novas). Refresh opaco é proibido
* Nunca logar senha, hash, refresh ou `AUTHENTICATOR_API_KEY`
* Rate limit em login, forgot, reset, refresh e logout-all (`slowapi` por IP + limite por conta no processo)
* `/docs` desligado em produção
* CORS só com a origem do site de administração. Os sites de academia e de vendas não são origem deste cookie

### Cookies (somente o site de administração)

O nome não descreve o papel. Em HTTPS: `__Host-` no access e no CSRF, `__Secure-` no refresh (o path do refresh não é `/`). Em HTTP local, sem prefixo. O JSON do app, quando existir, continua `access_token` e `refresh_token`.

| Papel | HTTP | HTTPS | HttpOnly | SameSite | Path | max-age |
|---|---|---|---|---|---|---|
| access | `n7k` | `__Host-n7k` | sim | Lax | `/` | minutos do access |
| refresh | `p3m` | `__Secure-p3m` | sim | Strict | `/api/v1/auth` | dias do refresh |
| CSRF | `q9c` | `__Host-q9c` | não | Lax | `/` | dias do refresh |

---

## 📧 E-MAIL

SMTP só neste sistema. Verificação, convite e esqueci a senha saem daqui.

```env
SMTP_HOST=smtp.gmail.com
SMTP_PORT=587
SMTP_USER=your_email@gmail.com
SMTP_PASSWORD=your_smtp_password
SMTP_FROM=your_email@gmail.com
```

O link do e-mail aponta para o site que pediu a ação (o corpo do internal traz `redirect_url` já allowlisted). A senha nova volta para este autenticador.

`services/email_service.py` é o único ponto de envio.

---

## 🔐 CONFIGURAÇÃO

```env
DATABASE_URL=your_database_url
JWT_SECRET_KEY=your_secret_key
JWT_PRIVATE_KEY=
JWT_PUBLIC_KEY=
JWT_KID=v1
JWT_ACCEPT_HS256=true
JWT_ALGORITHM=EdDSA
ACCESS_TOKEN_EXPIRE_MINUTES=15
REFRESH_TOKEN_EXPIRE_DAYS=30
CORS_ORIGINS=http://localhost:5173
COOKIE_SECURE=false
COOKIE_SAMESITE=lax
AUTHENTICATOR_API_KEY=your_internal_key
```

Gerar o par: `openssl genpkey -algorithm Ed25519`. Em produção as PEMs são obrigatórias. Deploy: (1) código que aceita EdDSA+HS256, (2) chaves e emissão EdDSA, (3) depois ~30 dias `JWT_ACCEPT_HS256=false`.

`.env` fora do git. `.env.example` versionado. Alembic com `replace("%", "%%")` no `env.py`.

---

## 🌐 SITE DE ADMINISTRAÇÃO

Stack: Vite, React, TypeScript, Tailwind, shadcn/ui, Lucide (`lucide-react`), Axios, Zustand.

* `withCredentials`, header `X-Client: web`, `X-CSRF-Token` nas mutations; ler `X-CSRF-Token-New` após mutation
* UI: **Sair** → logout do `sid`; **Sair de todos** → logout-all
* Nginx do site: `Cross-Origin-Opener-Policy: same-origin` (sem COEP)
* Loader fixo no topo da viewport. Não empurra o layout
* Texto de usuário só como texto. Sem `dangerouslySetInnerHTML`

Telas obrigatórias, nesta ordem de uso:

1. **Login** por e-mail e senha. Só `is_platform_admin`. Quem não é admin da plataforma não entra. Sem sessão, o restante do site não abre.
2. **Pessoas**, já logado. Lista paginada e busca por CPF ou e-mail, para responder se a pessoa está cadastrada. A linha mostra nome, CPF, e-mail e se está ativa. O detalhe mostra o cadastro. Senha e hash não aparecem.
3. Convite, esqueci a senha e verificar e-mail.

* Sem `TenantSwitcher`
* Sem sidebar de academia, vendas ou qualquer outro sistema
* Sem dado de negócio
* Cookie deste origin. Sem JWT no `localStorage`
* A consulta usa `GET /api/v1/people` (filtros nomeados `cpf` e `email`). O browser não chama `/internal/*`

---

## 🚫 PROIBIÇÕES

* Login deste site por CPF
* Sessão neste site para quem não é `is_platform_admin`
* Tabela ou coluna de tenant, CNPJ, cargo ou dado de negócio
* `switch-tenant`
* Senha em outro sistema
* Cookie deste autenticador no site da academia ou da loja
* App dentro de `mobile/` (a pasta existe e fica vazia)
* Desktop
* `PATCH`
* PK `Integer` de 32 bits ou UUID
* Refresh opaco. Access e refresh são JWT

---

## ✅ CHECKLIST

* [ ] CPF único, só dígitos. Login dos sistemas por CPF. Login deste site por e-mail, só `is_platform_admin`
* [ ] Admin global criado por seed (CPF, e-mail e senha)
* [ ] E-mail não verificado não recusa o `verify`
* [ ] Pessoas com as 5 rotas, sem senha no `*Out`
* [ ] Login, refresh, logout, convite, verify, forgot, reset, change-password
* [ ] Rotas `/internal/*` só com `X-Api-Key`
* [ ] `auth_version` sobe na troca de senha e na desativação
* [ ] SMTP e templates só aqui
* [ ] Site admin com login próprio (e-mail e senha, só `is_platform_admin`) antes de qualquer tela de pessoas
* [ ] Tela de pessoas, logada, para ver se a pessoa está cadastrada (busca por CPF ou e-mail; sem senha na tela)
* [ ] Raiz com `backend/`, `frontend/` e `mobile/`. A `mobile/` fica vazia
* [ ] Site admin sem tenant e sem outro sistema na sidebar
* [ ] Access e refresh são JWT. Access 15 min, refresh 30 dias com hash. Cada request compara `auth_version`. Cookies `n7k`, `p3m` e `q9c`
* [ ] `.env`, `.gitignore`, Alembic, testes com mock de e-mail, log em `_logs/`

---

## 🤖 PROCESSO OBRIGATÓRIO

1. Ler este arquivo, `promptmds-commits.md` e `promptmds-git.md` desta pasta
2. Criar API e site admin. O site é o login deste autenticador, não um extra
3. Sessão do admin (e-mail e senha) e tela de pessoas para consultar o cadastro. Sem tenant. Admin global por seed
4. Rotas internal para os sistemas de negócio
5. E-mail de conta
6. Testes
7. Log em `_logs/` com o template abaixo

---

## 📜 CONTRATO HTTP

* Envelope `{ "data", "error" }`. Sucesso preenche `data`. Erro preenche `error.message`. DELETE de recurso: **200** e `{ "data": null, "error": null }`
* Só `GET`, `POST`, `PUT`, `DELETE`
* Recurso `people`: lista paginada (`page`, `limit`), `GET /{id}`, `POST`, `PUT /{id}`, `DELETE /{id}`
* `?fields=` recorta o `*Out` depois do DTO. Não entra no SQL. Campo fora do schema some
* Filtro da lista é query nomeada e coluna fixa no código
* Rota sem lógica de negócio. Service sem SQL. Repository sem regra de negócio
* `response_model` é schema Pydantic. Model SQLAlchemy não sai na API
* PK `BigInteger` / `BIGSERIAL`
* Nomes de path, tabela, model e arquivo em inglês
* Alembic. No `env.py`: `settings.DATABASE_URL.replace("%", "%%")`
* Logging. Sem `print()`
* Testes com `pytest`, sem banco real. E-mail mockado

---

## 📋 LOG

Arquivo `_logs/YYYY-MM-DD_descricao-curta.md`, um por sessão, versionado.

```md
# Log — [descrição curta]

**Data:** YYYY-MM-DD  
**Sessão:** [setup inicial / feature / correção]

---

## ✅ O que foi feito

- [ação]

## 📁 Arquivos criados

- `caminho` — [motivo]

## ✏️ Arquivos modificados

- `caminho` — [o que mudou]

## 🗑️ Arquivos removidos

- —

## 🔗 Dependências adicionadas

- —

## ⚠️ Decisões tomadas

- [decisão]

## 🐛 Problemas encontrados e soluções

- —

## 📌 Pendências / próximos passos

- —
```

---

## 📌 INSTRUÇÃO FINAL

Um autenticador para todas as aplicações. A pessoa mora aqui. A empresa mora no sistema de negócio.
