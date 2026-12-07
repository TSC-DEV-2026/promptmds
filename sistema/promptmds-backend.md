# 📘 AI RULES — SISTEMA DE NEGÓCIO (API)

---

## 🎯 OBJETIVO

Gerar a API de **um** sistema de negócio (academia, vendas ou o próximo). Cada sistema tem o próprio repositório, o próprio banco e o próprio site. O app desse sistema está em `promptmds-mobile.md`, nesta pasta.

Login e senha não nascem aqui. A pessoa é autenticada no autenticador global, que é outro sistema. Esta API guarda o que é só deste negócio e o contexto da empresa. O contrato dessa chamada está na seção de sessão.

A IA DEVE:

* Seguir rigorosamente este documento
* Priorizar consistência sobre criatividade
* Gerar código pronto para produção
* Não copiar senha, hash ou SMTP de conta para este banco

---

## 🧱 STACK PADRÃO

* **Framework:** FastAPI
* **ORM:** SQLAlchemy
* **Banco:** PostgreSQL
* **Validação:** Pydantic
* **Dados em memória:** pandas

---

## 🏗️ ARQUITETURA

* Clean Architecture (adaptada)
* Separação de responsabilidades

---

## 📁 ESTRUTURA DE PASTAS

A API deste sistema fica em `backend/` na raiz do repositório. O site fica em `frontend/`. O app fica em `mobile/`. As três pastas nascem juntas. Não colocar `app/`, `main.py` nem Alembic soltos na raiz.

```
backend/
├── app/
│   ├── api/
│   │   ├── routes/
│   │   └── dependencies/
│   ├── core/
│   │   ├── config.py
│   │   ├── security.py
│   │   ├── fields.py
│   │   └── resource_catalog.py
│   ├── models/
│   ├── schemas/
│   ├── services/
│   ├── repositories/
│   └── db/
│       ├── session.py
│       └── base.py
├── main.py
└── alembic/
frontend/
mobile/
```

---

## 🔗 PADRÃO DE ROTAS

* Prefixo obrigatório: `/api/v1`
* Rotas organizadas por domínio

```
/api/v1/users
/api/v1/auth
/api/v1/tenants
/api/v1/meta
```

---

## 📡 MÉTODOS HTTP (OBRIGATÓRIO)

Rotas de negócio usam **somente** estes quatro. O mesmo em todo projeto (não nascer um em PUT e outro em PATCH).

| Método | Uso |
|---|---|
| `GET` | Ler (lista e detalhe) |
| `POST` | Criar recurso **ou** ação (login, refresh, logout, forgot-password) |
| `PUT` | Atualizar. Body = schema de update daquele recurso (campos opcionais no schema podem ser omitidos; **não** usar PATCH) |
| `DELETE` | Apagar |

### Proibições

* `PATCH` em rota de produto (`api/routes`)
* Criar rota de negócio `HEAD` ou `OPTIONS`
* Atualizar recurso com `POST` (exceto ações que não são o recurso em si, listadas em POST)

`OPTIONS` do preflight CORS o FastAPI/Starlette trata. Não implementar PATCH “porque o REST puro pede”.

---

## 📦 RECURSO (5 ROTAS) — OBRIGATÓRIO

Todo **recurso de domínio** (user, tenant, project — item persistido com id) expõe **exatamente** este conjunto. Mesmo desenho em todo projeto.

Coleção no **plural em inglês**, id numérico no path (ver identificadores):

```
GET    /api/v1/users              lista (sempre paginada)
GET    /api/v1/users/{id}         um registro
POST   /api/v1/users              criar
PUT    /api/v1/users/{id}         atualizar
DELETE /api/v1/users/{id}         excluir
```

| Rota | Query | Body | Resposta |
|---|---|---|---|
| `GET` coleção | `page`, `limit`, `fields` opcional, **filtros nomeados** (ver FILTROS) | — | `{ data: { items, total, page, limit }, error }` |
| `GET` `{id}` | `fields` opcional | — | `{ data: *Out, error }` ou **404** |
| `POST` | — | `*Create` | `{ data: *Out, error }` **201** |
| `PUT` `{id}` | — | `*Update` | `{ data: *Out, error }` ou **404** |
| `DELETE` `{id}` | — | — | **200** `{ data: null, error: null }`; **404** se não existir |

Não criar `GET` de coleção sem paginação. Não colocar `cpf` (nem outro filtro) no path — o `{id}` é só a PK.

### O que **não** é recurso (não forçar as 5 rotas)

* Sessão e conta: register, login, refresh, logout, logout-all, sessions, forgot/reset, change-password, switch-tenant (register e login repassam senha ao autenticador; switch-tenant é só desta API)
* Catálogo de recursos (`GET /meta/resources`) — só leitura; sem POST/PUT/DELETE
* Download de arquivo
* Health / webhooks, se existirem

Esses continuam com os verbos permitidos (POST de ação, GET de verify-email, etc.).

### Proibições

* Recurso de domínio só com lista, sem `GET /{id}` (ou o inverso)
* Atualizar com `POST /users/{id}`
* Segundo jeito de “buscar um” no path (`/users/cpf/...`) — filtro vai na query da lista (`?cpf=`)

---

## ⚙️ REGRAS DE CAMADAS

* Rotas **NÃO** têm lógica de negócio
* Services **NÃO** acessam o DB diretamente
* Sempre usar Pydantic para validação

---

## 🧠 SERVICES

* Contêm lógica de negócio
* Chamam repositories

### DATAFRAME

* Usar **pandas** para manipulação de dados em memória quando necessário
* Transformações, agregações e leituras de arquivos (CSV, Excel) ficam em `services/`
* Nunca retornar um DataFrame diretamente — converter para `dict` ou `list` antes de retornar
* Sempre serializar via Pydantic antes de enviar na resposta

---

## 🗄️ REPOSITORIES

* Usam SQLAlchemy
* Sem lógica de negócio
* Filtros da GET lista: `filter(Model.col == valor)` com coluna **fixa no código**. Nunca interpolar nome/valor do cliente na SQL

---

## 🗃️ BANCO DE DADOS

* PostgreSQL obrigatório quando houver persistência
* ORM: SQLAlchemy
* Configuração em `db/session.py`
* Models em `models/`

### Chaves primárias

* Todas as tabelas devem usar ID numérico auto-incremental como chave primária

---

## 🧬 MIGRAÇÕES (OBRIGATÓRIO)

* Usar **Alembic** para versionamento do banco
* Nunca alterar tabelas manualmente em produção
* Toda mudança de model deve gerar migration

### Regras

* Migration deve ser revisada antes de aplicar
* Nome descritivo (ex: `add_user_table`)

### Atenção: DATABASE_URL com caracteres especiais

Se a `DATABASE_URL` contiver caracteres codificados em URL (como `%40` para `@`),
o `configparser` do Python interpretará o `%` como interpolação e lançará erro.

**Solução obrigatória no `alembic/env.py`:**

```python
# CORRETO — sempre escapar % antes de passar para o Alembic
config.set_main_option("sqlalchemy.url", settings.DATABASE_URL.replace("%", "%%"))
```

Nunca usar:

```python
config.set_main_option("sqlalchemy.url", settings.DATABASE_URL)  # ❌ quebra com % na URL
```

---

## ✅ VALIDAÇÃO

* Pydantic obrigatório
* Separar schemas de Request e Response
* Schema de **response** é o DTO público da rota (o teto do JSON). Não confundir com o model do banco

### Nomenclatura (obrigatória por recurso)

Em `schemas/` (ex.: `user.py`):

| Schema | Método | Papel |
|---|---|---|
| `MembershipCreate` | POST | body do vínculo neste sistema: `cpf`, `email` e `role`. Sem senha e sem `tenant_name`. O tenant ativo vem do JWT. O CPF vai ao autenticador; este banco grava `person_id` |
| `RegisterCreate` | POST | cadastro público: `full_name`, `cpf`, `email`, `company_name`, `password`. Sem CNPJ |
| `TenantCreate` | POST | body da empresa deste sistema: `name` e `document` (CNPJ, só dígitos) |
| `TenantOut` | GET | empresa. Leva `id`, `name`, `slug`, `document` |
| `*Out` / `*ListOut` | GET | resposta do recurso. Lista magra só se for diferente do detalhe |

O mesmo padrão em todo recurso do negócio. Sem `UserResponse1`. `RegisterCreate` só no cadastro público. Pessoa e senha continuam no autenticador. Este banco não grava senha nem o CPF de login.

### Regras adicionais

* **Schemas** = contrato da API (Pydantic)
* **Models** = banco (SQLAlchemy)
* Toda rota tem `response_model` apontando para schema Pydantic (**nunca** para Model SQLAlchemy)
* O envelope `{ "data", "error" }` continua; o miolo de `data` (objeto ou `items[]`) é o `*Out`
* Senha, hash, refresh e coluna interna **não entram** em nenhum `*Out`

### Proibições

* `return` de instância SQLAlchemy na rota
* `dict(model)` / dump do model sem passar pelo schema `*Out`
* Um único schema para create, update e response
* Expor o model no `response_model`

---

## 🚨 TRATAMENTO DE ERROS

* Middleware global obrigatório

---

## 🧾 LOGGING (OBRIGATÓRIO)

* Logging centralizado
* Nunca usar `print()`

### Regras

* Logar erros no middleware
* Logar eventos importantes (login, falhas, etc.)

---

## 📚 DOCUMENTAÇÃO (OBRIGATÓRIO)

* Utilizar documentação automática do FastAPI (Swagger/OpenAPI)

### Regras

Todas as rotas devem possuir:

* `summary`
* `description`
* `response_model` (schema Pydantic `*Out` ou envelope que o contém — **não** Model)

Agrupar rotas por `tags` (ex: `users`, `auth`).

Documentar corretamente:

* Parâmetros
* Body (`*Create` / `*Update`)
* Responses (`*Out` / `*ListOut`)

Nunca deixar endpoints sem documentação.

No Swagger (`/docs`): cada operação mostra o schema; no **fim da página**, a seção *Schemas* lista os DTOs (`UserOut`, `UserCreate`, …).

### Acesso

* Swagger: `/docs`
* Redoc: `/redoc`

---

## 🔗 CONTRATO DE API (OBRIGATÓRIO)

### Sucesso

```json
{
  "data": {},
  "error": null
}
```

### Erro

```json
{
  "data": null,
  "error": {
    "message": "Descrição do erro"
  }
}
```

### Regras

* Nunca retornar dados fora desse padrão
* Sucesso com payload: `data` preenchido e `error: null`. Erro: `data: null` e `error` preenchido. Nunca os dois preenchidos
* `data` com objeto só contém o que o schema `*Out` (ou `*ListOut`) define
* DELETE de recurso: **200** e `{ "data": null, "error": null }` (sucesso sem payload). Sem **204** e sem corpo vazio — o cliente lê `data`

---

## 📄 PAGINAÇÃO (OBRIGATÓRIO)

### Query params padrão

```
?page=1
?limit=10
```

### Resposta

```json
{
  "data": {
    "items": [],
    "total": 100,
    "page": 1,
    "limit": 10
  },
  "error": null
}
```

---

## 🔎 FILTROS NA GET LISTA (OBRIGATÓRIO)

Só na **coleção** (`GET /api/v1/users`). O `GET /users/{id}` **não** filtra: o path já é a PK.

Query **nomeada**, em inglês, igual (ou subconjunto) das chaves do `*Out`. Um param por campo. Pode combinar com `page`, `limit` e `fields`.

```
GET /api/v1/users?page=1&limit=10
GET /api/v1/users?email=ana@x.com&page=1&limit=10
GET /api/v1/users?cpf=12345678900&fields=id,name,cpf&page=1&limit=10
```

Ordem no servidor (não inverter):

1. Filtros (`WHERE`) + `tenant_id` do JWT
2. Paginação (`total` = contagem **já filtrada**)
3. Schema `*Out` / `*ListOut`
4. `apply_fields`

### Allowlist por recurso

Cada recurso declara os filtros que existem. O cliente **não** escolhe o nome da coluna.

```python
# Exemplo — só o que o *Out pode expor e que é coluna real
USER_LIST_FILTERS = ("email", "cpf")  # omitir o que o recurso não tiver
```

Na rota: `email: str | None = None`, `cpf: str | None = None` (Query, `max_length` razoável). Param ausente ou vazio → não aplica.

No repository, mapa **código → coluna** (nunca `getattr(Model, nome_do_cliente)`):

```python
if email:
    query = query.filter(User.email == email)
if cpf:
    query = query.filter(User.cpf == cpf)
```

Igualdade (`==`). Identificador (CPF, e-mail): normalizar dígitos/caixa **antes** do bind; sem `LIKE %` no v1.

### Segurança

* **Proibido:** `?column=cpf&value=...`, `?filter=cpf:1`, concatenar SQL, usar a string de `fields` como coluna
* **Proibido:** query `tenant_id` e header `X-Tenant-ID` (tenant vem só do JWT)
* Filtro cujo nome não está na allowlist **não existe** na rota (FastAPI ignora query extra; não criar catch-all)
* Sem filtro → a coleção do tenant, **ainda paginada**

---

## 🔍 FIELDS NO GET (OBRIGATÓRIO)

Recorte **opcional** do JSON de leitura. O teto continua sendo o schema `*Out` / `*ListOut`. Não é GraphQL, **não** altera o SQL e **não** é filtro (filtro = query nomeada na lista).

Para descobrir as chaves aceitas em `fields` **sem olhar o banco**: `GET /api/v1/meta/resources` (ver CATÁLOGO).

### Contrato

```
GET /api/v1/users?page=1&limit=10
GET /api/v1/users?page=1&limit=10&fields=id,name,email
GET /api/v1/users/1?fields=id,name
```

* Só **GET** que devolve JSON de recurso (lista ou detalhe). POST, PUT, DELETE e download de arquivo **não** aceitam `fields`
* Sem `fields` (ou string vazia) → todos os campos do `*Out`
* Com `fields` → interseção: pedido ∩ chaves do schema. Campo inexistente no schema **some** (não dá 400; **não vaza** o que não foi pedido)
* Pediu `id,name,description` e o `*Out` tem `id,name,description,number` → `id,name,description`
* Pediu `id,name,description` e o `*Out` tem `id,name,number` → `id,name`
* Lista: recorta cada item de `data.items`. `total`, `page`, `limit` **não** entram no `fields`
* Só primeiro nível (`id`, `name`). Nome com ponto, espaço ou caractere especial é **ignorado**
* Query no FastAPI: `fields: str | None = Query(default=None, max_length=500)` — maior que 500 → **400**

### Segurança (não negociável)

* Allowlist = `model_fields` do schema de **resposta** daquela rota. Nunca coluna da tabela, nunca o Model
* Montar o dict **primeiro** com `*Out.model_validate(...).model_dump()`, **depois** recortar. Assim `fields=password_hash` não devolve hash: a chave não existe no dump
* **Proibido** concatenar `fields` em SQL, `text()`, `load_only` com string do usuário, `getattr(Model, nome)` com nome cru
* v1: o repositório busca o recurso como já busca. Recorte é só na resposta

### Implementação obrigatória — `core/fields.py`

Copiar a lógica abaixo. Testes unitários obrigatórios neste módulo.

```python
import re
from typing import Any

from pydantic import BaseModel

_FIELD_NAME = re.compile(r"^[a-z][a-z0-9_]*$")
_MAX_NAMES = 40


def parse_fields(raw: str | None) -> list[str] | None:
    """None = sem recorte. Não lança; nomes inválidos são descartados."""
    if raw is None or not str(raw).strip():
        return None
    names: list[str] = []
    seen: set[str] = set()
    for part in str(raw).split(","):
        name = part.strip().lower()
        if not name or name in seen or not _FIELD_NAME.fullmatch(name):
            continue
        seen.add(name)
        names.append(name)
        if len(names) >= _MAX_NAMES:
            break
    return names or None


def apply_fields(
    payload: dict[str, Any],
    raw_fields: str | None,
    schema: type[BaseModel],
) -> dict[str, Any]:
    requested = parse_fields(raw_fields)
    allowed = set(schema.model_fields.keys())
    if requested is None:
        return {k: v for k, v in payload.items() if k in allowed}
    return {k: payload[k] for k in requested if k in allowed and k in payload}
```

Na rota GET (depois do service, **nunca** no repository):

```python
body = UserOut.model_validate(entity).model_dump()
body = apply_fields(body, fields, UserOut)
return {"data": body, "error": None}
```

Lista: `apply_fields` em cada item com `UserListOut` (ou `UserOut`). Meta da página intacta.

### Proibições

* `fields` no repository ou em `session.execute`
* Recortar o Model bruto e serializar o resto
* Aceitar `fields` em POST/PUT/DELETE
* Aninhado (`items.id`) no v1

---

## 📚 CATÁLOGO DE RECURSOS (OBRIGATÓRIO)

Descobrir o que `?fields=` aceita em cada GET de domínio. Fonte = schemas `*Out` / `*ListOut` **registrados**. Não é dump de tabelas SQL.

### Contrato

```
GET /api/v1/meta/resources
GET /api/v1/meta/resources?page=1&limit=10
GET /api/v1/meta/resources?name=products
GET /api/v1/meta/resources/products
GET /api/v1/meta/resources/products?fields=name,fields
```

| Rota | Query | Resposta |
|---|---|---|
| `GET /meta/resources` | `page`, `limit`, `fields` opcional, filtro `name` opcional | `{ data: { items, total, page, limit }, error }` |
| `GET /meta/resources/{name}` | `fields` opcional | `{ data: ResourceOut, error }` ou **404** |

`{name}` = coleção em inglês, igual ao path do recurso (`products`, `users`). Não é id numérico.

### `ResourceOut`

```python
class ResourceOut(BaseModel):
    name: str
    fields: list[str]
    list_fields: list[str]
```

* `name` — coleção (`products`)
* `fields` — chaves do `*Out` (GET `{id}` / o que `?fields=` aceita no detalhe)
* `list_fields` — chaves do `*ListOut` (item da GET lista). Se a lista usa o mesmo `*Out`, `list_fields` = `fields`

Exemplo (`GET /meta/resources/products`):

```json
{
  "data": {
    "name": "products",
    "fields": ["id", "name", "description"],
    "list_fields": ["id", "name", "description"]
  },
  "error": null
}
```

`password` / `password_hash` **não** aparecem: não estão no `UserOut`.

### Regras

* JWT obrigatório (mesmo guard das rotas de domínio)
* Sem POST, PUT, DELETE neste prefixo
* Lista **sempre** paginada
* Filtro na lista: só `name` (allowlist). Sem `?table=`
* Recurso de domínio novo **entra no registry** no mesmo PR da rota
* Auth, health, download e o próprio `meta` **não** entram no catálogo

### Implementação obrigatória — `core/resource_catalog.py`

Registry explícito. Nunca `inspect(engine)`, nunca `Model.__table__.columns`.

```python
from pydantic import BaseModel

from app.schemas.user import UserOut, UserListOut
from app.schemas.tenant import TenantOut

# nome da coleção → (*Out do detalhe, *Out/*ListOut da lista)
RESOURCES: dict[str, tuple[type[BaseModel], type[BaseModel]]] = {
    "users": (UserOut, UserListOut),
    "tenants": (TenantOut, TenantOut),
}


def catalog_item(name: str) -> dict | None:
    pair = RESOURCES.get(name)
    if pair is None:
        return None
    out_schema, list_schema = pair
    return {
        "name": name,
        "fields": list(out_schema.model_fields.keys()),
        "list_fields": list(list_schema.model_fields.keys()),
    }


def catalog_items() -> list[dict]:
    return [catalog_item(name) for name in RESOURCES]
```

Na rota: montar o dict pelo catalog, validar com `ResourceOut`, **depois** `apply_fields`. Nome desconhecido → **404**. Filtro `name` na lista: só se a chave existir no registry (senão lista vazia paginada, não 400).

### Proibições

* `inspect()`, `MetaData.tables`, `Model.__table__`, `information_schema`
* Query `table` / `coluna` / dump do banco
* Incluir no JSON chave que não está no `*Out`
* Catálogo público (sem JWT)
* Tratar `meta` como recurso de domínio das 5 rotas

---

## 🚦 STATUS CODES

| Código | Significado       |
| ------ | ----------------- |
| 200    | Sucesso (inclusive DELETE de recurso, com `data: null`) |
| 201    | Criado            |
| 400    | Erro de validação |
| 401    | Não autenticado   |
| 403    | Sem permissão     |
| 404    | Não encontrado    |
| 500    | Erro interno      |

---

## 🔐 CONFIGURAÇÃO

### Regra obrigatória

* Dados sensíveis **NUNCA** devem estar no código
* Sempre utilizar variáveis de ambiente (`.env`)
* Centralizar leitura em `core/config.py`

### Exemplos de dados sensíveis

* `DATABASE_URL`
* `JWT_SECRET_KEY` (só para validar HS256 legado na janela)
* `JWT_PRIVATE_KEY` / `JWT_PUBLIC_KEY` (Ed25519 PEM; emissão EdDSA)
* `AUTHENTICATOR_API_KEY`
* `R2_*` (Cloudflare R2: account, access key, secret, bucket)

### Padrão obrigatório

* Criar `.env` (NÃO versionado)
* Criar `.env.example` (versionado)

`.env.example`:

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
AUTHENTICATOR_BASE_URL=http://localhost:8000
AUTHENTICATOR_API_KEY=your_internal_key

R2_ACCOUNT_ID=
R2_ACCESS_KEY_ID=
R2_SECRET_ACCESS_KEY=
R2_BUCKET=
R2_ENDPOINT=https://<account_id>.r2.cloudflarestorage.com
```

---

## 🌍 AMBIENTES

* `development`
* `staging`
* `production`

### Regra

* Config deve variar por ambiente

---

## 🐍 AMBIENTE VIRTUAL (OBRIGATÓRIO)

* Uso de **venv** obrigatório para instalação de dependências
* Nome padrão da pasta: `.venv`
* A pasta `.venv` deve estar listada no `.gitignore`
* Nunca instalar dependências globalmente no ambiente do projeto

### Criação

```bash
python -m venv .venv
```

### Ativação

```bash
# Linux / macOS
source .venv/bin/activate

# Windows
.venv\Scripts\activate
```

### Regras

* Sempre ativar o venv antes de instalar pacotes ou rodar a aplicação
* Manter `requirements.txt` ou `pyproject.toml` atualizado
* Nunca versionar a pasta `.venv`

---

## 🏢 CONTEXTO — TENANT É A EMPRESA (OBRIGATÓRIO)

O tenant é a empresa deste sistema. No exemplo, o CNPJ. Academia e vendas são sistemas diferentes: cada um tem os próprios tenants. Trocar de empresa acontece aqui, dentro deste sistema. O autenticador não participa da troca.

### Modelo de dados

* Todo recurso de negócio tem `tenant_id`
* `Tenant`: `id` (`BigInteger`), `name`, `slug`, `document` (CNPJ, só dígitos, único neste banco quando preenchido). Cadastro público deixa `document` vazio
* `Membership`: `person_id` (id da pessoa no autenticador), `tenant_id`, `role`. Sem senha e sem hash
* A mesma pessoa pode ter vários memberships neste sistema (duas academias, dois CNPJs) e outros memberships em outro sistema, no banco daquele sistema
* O `tenant_id` ativo entra no JWT **desta** API e na dependency `get_current_tenant`

### Quem cria a empresa e o vínculo

* `POST /api/v1/tenants` com `TenantCreate` (`name`, `document`). Quem já é admin de algum tenant deste sistema pode criar outra empresa e passa a ser admin dela
* `POST /api/v1/memberships` com `cpf`, `email` e `role`, no tenant ativo. Esta API chama `POST /internal/people` sem senha (acha ou cria a pessoa e dispara o convite). Grava só o membership (`person_id`, `tenant_id`, `role`)
* O operador deste sistema nasce por seed: a primeira empresa e o primeiro admin. A pessoa desse admin já existe no autenticador (CPF e senha). O seed daqui grava só a empresa e o membership. Cliente novo não depende desse seed
* `POST /api/v1/auth/register` é público (`RegisterCreate`). Cria a empresa (`name` = `company_name`, sem CNPJ) e o membership `admin` de quem se cadastrou. Repassa `cpf`, `email`, `full_name` e `password` uma vez ao autenticador e não grava a senha. CPF novo: a resposta abre sessão, no mesmo contrato do login. CPF já existente: não altera a senha nem o e-mail de lá; cria a empresa e o vínculo; a resposta não abre sessão e traz `must_login: true` para a pessoa entrar com a senha que já tem
* Prazo e limite de teste são dados da empresa neste sistema. Este playbook não define quantos dias nem o que o teste corta: não inventar
* O CNPJ não entra no cadastro público. Preencher `document` depois não está definido aqui: não inventar a tela
* A pessoa não informa `tenant_id` para escolher contexto, fora o `switch-tenant`

### Slug da empresa

Função `_generate_slug` no `tenant_service`:

1. Minúsculas
2. Acentos via `unicodedata.normalize("NFKD")`, sem lista manual
3. Espaços viram hífen
4. Só letras, números e hífen
5. Hífens múltiplos viram um
6. Se não sobrar caractere, usar `tenant`
7. Colisão: sufixo `-1`, `-2`, … com o slug **final** em no máximo 100 caracteres

```python
import re
import unicodedata

_SLUG_MAX = 100

@staticmethod
def _generate_slug(name: str) -> str:
    slug = unicodedata.normalize("NFKD", name.lower().strip())
    slug = "".join(ch for ch in slug if not unicodedata.combining(ch))
    slug = re.sub(r"[^a-z0-9\s\-]", "", slug)
    slug = re.sub(r"[\s]+", "-", slug)
    slug = re.sub(r"-+", "-", slug).strip("-")
    return slug[:_SLUG_MAX]
```

```python
base_slug = self._generate_slug(data.name) or "tenant"
slug = base_slug
counter = 1
while self.tenant_repo.get_by_slug(slug):
    suffix = f"-{counter}"
    trimmed = base_slug[: _SLUG_MAX - len(suffix)].strip("-")
    slug = f"{trimmed}{suffix}"
    counter += 1

tenant = self.tenant_repo.create(name=data.name, slug=slug, document=data.document)
```

### Estrutura

Dentro de `backend/`:

```
app/
├── models/
│   ├── tenant.py
│   └── membership.py
├── schemas/
│   ├── tenant.py
│   └── membership.py
├── services/
│   ├── tenant_service.py
│   ├── membership_service.py
│   └── authenticator_client.py
├── repositories/
│   ├── tenant_repository.py
│   └── membership_repository.py
└── api/
    ├── routes/
    │   ├── tenants.py
    │   └── memberships.py
    └── dependencies/
        └── tenant.py
```

`authenticator_client.py` é o único ponto que chama o autenticador.

### Dependency

* `get_current_tenant` lê `tenant_id` do JWT desta API e confere o membership (`person_id` + `tenant_id`)
* Troca só por `POST /api/v1/auth/switch-tenant` com `{ "tenant_id": 1 }`
* Header `X-Tenant-ID`, query `tenant_id` e body de recurso não escolhem tenant

### Regras

* Query de negócio filtra `tenant_id`
* Não devolver dado de outro tenant
* Pessoa autenticada sem membership neste sistema: 403 (a senha pode estar certa no autenticador; este sistema não a libera)
* Vários memberships e nenhum tenant ativo ainda: login devolve a lista de empresas e as rotas de negócio respondem 403 até o `switch-tenant`
* Um membership só: esse tenant já entra no primeiro access

---

## 🔐 SESSÃO DESTE SISTEMA (OBRIGATÓRIO)

A senha é verificada no autenticador. O cookie e o Bearer que o site e o app guardam são **desta** API.

### Transporte

* **Web:** cookie `HttpOnly` + `Secure` em produção. O JS não lê access/refresh. Access `SameSite=Lax`. Refresh `SameSite=Strict`
* **App deste sistema:** `Authorization: Bearer` + header `DPoP` no login e no refresh. Sem cookie. O JSON continua com `access_token` e `refresh_token`
* `X-Client: web` ou `mobile`. Não existe `desktop`
* Origin de frontend conhecido: modo cookie, mesmo que o header diga `mobile`
* Access e refresh são JWT (`PyJWT`, EdDSA + janela HS256), 15 min e 30 dias. Refresh opaco é proibido. Tabela `sessions` (`sid`, `dpop_jkt` no mobile). Refresh hash amarrado a `session_id`. **Logout** revoga só o `sid`; **logout-all** e change-password revogam tudo local
* Cada request autentica com `auth_version` + `sid` ativo + refresh vivo daquela sessão. Access mobile pode levar `cnf.jkt`
* Dependency aceita Bearer ou cookie de access, nesta ordem. Login/refresh/logout/logout-all: `Cache-Control: no-store`
* Logs estruturados (`event=auth_version_bump|refresh_reuse|csrf_rejected|sid_revoked|dpop_rejected`); pico → `CRITICAL event=auth_abuse_alert`

### Login

1. O site ou o app chama `POST /api/v1/auth/login` **desta** API (CPF + senha). Mobile envia `DPoP`
2. `authenticator_client` chama `POST /internal/auth/verify`
3. 401 é senha errada. 403 é pessoa inativa, ou senha certa sem membership neste sistema. E-mail não verificado não recusa
4. Esta API busca os memberships do `person_id`
5. Cria `sessions` e emite access JWT com `sub`, `tenant_id` (se houver), `auth_version`, `sid`, `typ=access` (e `cnf.jkt` se DPoP)
6. Emite refresh JWT (`typ=refresh`, `jti`, `sid`) e grava o hash com `session_id`

Web: `Set-Cookie` e JSON sem JWT. App: JSON `{ access_token, refresh_token }`.

### Refresh e logout

* `POST /auth/refresh` confere `sid` / `dpop_jkt` (mobile) e `GET /internal/people/{id}`. Se `auth_version` mudou ou a pessoa está inativa, revoga e responde 401
* Refresh já revogado, apresentado de novo depois de 15 segundos, revoga a família. Dentro da folga a resposta é 401 e a sessão nova fica
* `POST /auth/logout` revoga só o `sid` corrente. `POST /auth/logout-all` revoga todas as sessões locais
* Esqueci a senha, reset e change-password são repassados ao autenticador. Change-password também mata sessões locais
* Link de e-mail e SMTP ficam no autenticador

### Payload

Access e refresh são JWT EdDSA. `sub` é número. No decode, desligar `verify_sub`. O `typ` separa os dois. Sem `tenant_id` até o `switch-tenant`, quando ainda não houver empresa ativa.

Access:

```json
{
  "sub": 10,
  "tenant_id": 1,
  "auth_version": 3,
  "sid": "…",
  "typ": "access",
  "exp": 1234567890,
  "iat": 1234567890
}
```

Refresh:

```json
{
  "sub": 10,
  "tenant_id": 1,
  "auth_version": 3,
  "sid": "…",
  "typ": "refresh",
  "jti": "identificador único",
  "exp": 1234567890,
  "iat": 1234567890
}
```

`sub` é o `person_id` do autenticador, não uma PK de usuário local com senha.

### Cookies (web)

O nome não descreve o papel. Com `COOKIE_SECURE=true` o access e o CSRF usam prefixo `__Host-` (`Path=/`, sem `Domain`, `Secure`). O refresh usa `__Secure-` porque o path é `/api/v1/auth` e `__Host-` exige path `/`. Em HTTP local os nomes ficam sem prefixo. Login, refresh e logout também apagam os nomes antigos `access_token`, `refresh_token` e `csrf_token`. CSRF rotaciona após mutation autenticada com sucesso (`X-CSRF-Token-New`).

| Papel | HTTP | HTTPS | HttpOnly | SameSite | Path | max-age |
|---|---|---|---|---|---|---|
| access | `n7k` | `__Host-n7k` | sim | Lax | `/` | minutos do access |
| refresh | `p3m` | `__Secure-p3m` | sim | Strict | `/api/v1/auth` | dias do refresh |
| CSRF | `q9c` | `__Host-q9c` | não | Lax | `/` | dias do refresh |

O valor do CSRF é `secrets.token_urlsafe(48)`. A comparação com `X-CSRF-Token` usa `compare_digest`. O refresh no banco continua só o SHA-256.

### Tecnologias

* `PyJWT[crypto]` no JWT desta API (EdDSA; HS256 só na janela)
* Sem `passlib` neste projeto. Bcrypt é do autenticador

### Proibições

* Coluna `password`, `password_hash` ou CPF de login neste banco
* `POST /auth/register` gravando senha, pedindo CNPJ ou inventando prazo de teste
* JWT sem `tenant_id` nas rotas de negócio (antes da escolha da empresa o cliente só pode chamar register, login, refresh, logout, logout-all e switch-tenant)
* Chamar o autenticador fora de `authenticator_client.py`
* Logar senha ou `AUTHENTICATOR_API_KEY`
* `X-Client: desktop`
* Devolver access/refresh no JSON do browser
* Cookie de auth no app
* JWT no `localStorage`
* Refresh opaco. Access e refresh são JWT

```env
JWT_SECRET_KEY=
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
AUTHENTICATOR_BASE_URL=
AUTHENTICATOR_API_KEY=
```

---

## 🛂 AUTORIZAÇÃO (RECOMENDADO)

* Papel vem do membership do tenant ativo (`admin`, e os papéis do negócio)
* Checar em dependency, não na rota

---

## 🛡️ SEGURANÇA BÁSICA (OBRIGATÓRIO)

Não cobre todos os ataques. Cobre o mínimo para a API não cair no primeiro scan (CORS aberto, brute force, XSS roubando JWT, docs públicas).

### Transporte

* Produção **somente** em HTTPS
* Origens do frontend em produção sempre `https://`
* **Web (teto de segurança):** o browser fala com o **mesmo origin** do site. Vite `server.proxy` em dev; nginx (ou equivalente) em produção encaminha `/api` para o FastAPI. Cookie fica first-party; `SameSite=Lax` vale.
* API em outro host (`api.` vs `app.`) só se inevitável: cookie com `Domain` do registrável + CORS com credentials. Pior que o proxy no mesmo host — evitar em projeto novo.
* O app deste sistema chama o host desta API direto, com Bearer — CORS não se aplica a app nativo

### CORS

* Lista explícita de origens em `CORS_ORIGINS` (vírgula no `.env`)
* Usar `CORSMiddleware` do FastAPI/Starlette com essa lista
* `allow_credentials=True` (o site manda cookies). Produção: só o domínio real do frontend
* Proibido: `allow_origins=["*"]`
* Proibido: `allow_credentials=True` com origem `*`

### CSRF

Obrigatório **só no modo cookie (web)**. Cookie de auth o browser anexa sozinho → site terceiro poderia POSTAR no lugar do usuário.

* Double-submit: cookie `q9c` (ou `__Host-q9c` em HTTPS), lível por JS, + header `X-CSRF-Token` com o mesmo valor
* Exigir o header em `POST`, `PUT`, `DELETE` quando a auth veio de cookie
* Após mutation autenticada com sucesso: novo `q9c` + header `X-CSRF-Token-New`
* Não exigir CSRF em `GET` (nem no `OPTIONS`/`HEAD` do framework)
* **Não** exigir CSRF quando a request tem `Authorization: Bearer` (app)
* CSRF **não** impede XSS: script no próprio origin ainda chama a API com o cookie. XSS se combate não interpolando HTML (playbook frontend)

### Cabeçalhos (produção)

Via middleware da API ou reverse proxy. Obrigatórios:

* `X-Content-Type-Options: nosniff`
* `X-Frame-Options: DENY`
* `Referrer-Policy: strict-origin-when-cross-origin`
* `Strict-Transport-Security` só quando o site já responde em HTTPS
* `Content-Security-Policy` no HTML do site (nginx): `default-src 'self'; script-src 'self'; style-src 'self' 'unsafe-inline'; img-src 'self' data: blob:` e, se houver arquivo no R2, `https://*.r2.cloudflarestorage.com` em `img-src` e `connect-src`. `object-src 'none'; base-uri 'self'; form-action 'self'; frame-ancestors 'none'`

### Força bruta (auth)

Limitar tentativas em `register`, `login`, `forgot-password`, `reset-password`, `refresh` e `logout-all` (por IP via slowapi; no login/register por CPF e no forgot por e-mail, limite em memória por processo). Sem isso a senha cai em brute force.

* Biblioteca sugerida: `slowapi` (não exigir Redis em projeto novo)
* `forgot-password` sempre responde igual, exista ou não o e-mail

### Consultas e IDOR

* Nunca concatenar SQL — só SQLAlchemy / bind parameters
* Toda query autenticada filtra `tenant_id` (e o dono do recurso, quando couber)
* Body validado com Pydantic; não confiar no cliente

### Erros, logs e docs

* Em produção, `500` **não** devolve stack trace
* Nunca logar senha, JWT, refresh, `AUTHENTICATOR_API_KEY` ou `R2_SECRET_ACCESS_KEY`
* `/docs`, `/redoc` e `/openapi.json` **desligados** em produção (ou atrás de autenticação)

---

## 📦 OBJETOS — CLOUDFLARE R2 (OBRIGATÓRIO)

Todo projeto nasce com o método de guarda de objetos. Usar na tela ou não é outra decisão; `storage_service` e `R2_*` **existem sempre**.

Imagens, texto, zip, rar e demais blobs **não** ficam no disco da API nem em coluna do PostgreSQL. O store é **Cloudflare R2** (API compatível com S3).

### Regras

* Todo objeto de produto vai para o bucket R2
* O banco guarda só metadados: chave no bucket, `content_type`, tamanho, nome original — **nunca** o binário
* Chave gerada no servidor, prefixada por `tenant_id` (ex.: `{tenant_id}/products/{uuid}.pdf`)
* Upload e download exigem JWT (mesmo guard das rotas de domínio)
* Tamanho máximo, MIME/extensão allowlist; nome original **não** vira o path no bucket
* Não servir upload como executável; `Content-Type` correto
* Cliente (web e app) **nunca** recebe `R2_SECRET_ACCESS_KEY`. Upload: multipart na API **ou** URL pré-assinada emitida pela API
* Download: URL pré-assinada (GET) com expiração curta, ou stream pela API — sem bucket público aberto no v1
* Lógica em `services/storage_service.py` (único ponto que fala com o R2). Rotas e repositories **não** chamam o SDK

### Variáveis (`.env`)

```env
R2_ACCOUNT_ID=
R2_ACCESS_KEY_ID=
R2_SECRET_ACCESS_KEY=
R2_BUCKET=
R2_ENDPOINT=https://<account_id>.r2.cloudflarestorage.com
```

### Proibições

* Pasta local (`uploads/`, `static/files/`) como store de produção
* `bytea` / blob no PostgreSQL
* AWS S3, MinIO, Google Cloud Storage ou disco como padrão
* Chaves R2 no frontend (`VITE_*`) ou no app
* Bucket público listável; objeto sem prefixo de tenant

---

## 📧 CONTA (REPASSE AO AUTENTICADOR)

Verificação de e-mail, convite, esqueci a senha e troca de senha são do autenticador. Esta API só repassa, pelo `authenticator_client`.

| Rota desta API | Encaminha para |
|---|---|
| `POST /auth/forgot-password` | `/internal/auth/forgot-password` |
| `POST /auth/reset-password` | `/internal/auth/reset-password` |
| `POST /auth/change-password` | `/internal/auth/change-password` |
| `GET /auth/verify-email` | o equivalente internal do autenticador |
| `POST /auth/resend-verification` | o equivalente internal do autenticador |

* Não hashear senha aqui
* Não gravar token de reset aqui
* Não configurar SMTP de conta aqui
* E-mail não verificado não recusa o login. A verificação continua disponível e não bloqueia a sessão
* Esqueci a senha e a troca de senha seguem por e-mail
* Esqueci a senha responde igual exista ou não o e-mail

---

## 🧪 TESTES (OBRIGATÓRIO)

* Usar `pytest`
* Testes para services obrigatórios
* Testes de `core/fields.py` obrigatórios (sem banco)
* Testes de `core/resource_catalog.py` obrigatórios (sem banco)
* Testes NÃO devem acessar banco real

### Tipos

* **Unitários** — services
* **Integração** — rotas

### Regras

* Mockar repositories nos testes de service
* Mockar `authenticator_client` nos testes de login, membership e conta
* Mockar `storage_service` nos testes que envolvem arquivo

### Testes obrigatórios de empresa e vínculo

* Slug com colisão → `base-slug-1`, `base-slug-2`, slug final com no máximo 100 caracteres
* `POST /tenants` grava `name`, `slug` e `document`
* `POST /memberships` chama o autenticador sem senha e grava membership sem senha e sem CPF
* `POST /auth/register` com CPF novo repassa a senha uma vez, abre sessão e não grava hash
* `POST /auth/register` com CPF já existente não troca a senha, cria a empresa e o admin, não abre sessão e devolve `must_login: true`
* Login com CPF, senha certa e e-mail não verificado, com membership → access emitido
* Login com senha certa e sem membership neste sistema → 403
* Login com membership único → access com esse `tenant_id`
* `auth_version` diferente no refresh → 401 e refresh local revogado

### Testes obrigatórios de `fields` (`tests/test_fields.py`)

Sem banco. Cobrir:

* Sem `fields` → todas as chaves do schema
* `id,name,description` com schema que tem os três + `number` → só os três
* `id,name,description` com schema sem `description` → só `id,name`
* `password_hash` pedido e ausente no `*Out` → chave **não** aparece
* `id;drop` / `items.id` / espaços → ignorados (regex)
* `apply_fields` **não** recebe engine/session (recorte só em dict)

### Testes obrigatórios do catálogo (`tests/test_resource_catalog.py`)

Sem banco. Cobrir:

* Item de `users`: chaves = `UserOut.model_fields`; **sem** `password` / `password_hash`
* `catalog_item("products")` reflete o `ProductOut`, não colunas extras do Model
* Nome inexistente → `None` (rota: **404**)
* `RESOURCES` só tem `type[BaseModel]` Pydantic — nenhum `DeclarativeBase`
* Lista paginada; filtro `name` não usa SQL

### Testes obrigatórios de filtro na lista

* Lista com `email=` (ou o filtro do recurso) → repository recebeu o valor; SQL **não** contém string concatenada
* `GET /{id}` **não** aceita esses params como filtro
* Query `tenant_id` e header `X-Tenant-ID` **não** mudam o tenant do JWT

---

## 🔌 DEPENDÊNCIAS

* Usar `Depends` do FastAPI
* Nunca instanciar services manualmente nas rotas

---

## ⚡ PERFORMANCE

* Evitar N+1 queries
* Usar eager loading quando necessário

---

## 🗂️ VERSIONAMENTO

`.gitignore` obrigatório:

```
# Python
__pycache__/
*.pyc
*.pyo
*.pyd

# Segurança
.env
.env.*
*.env
secrets.json
*.key

# Banco de dados
*.db
*.sqlite

# Ambiente virtual
venv/
.venv/
env/

# Logs
*.log

# Migrações
alembic/versions/*.pyc

# Sistema
.DS_Store
Thumbs.db

# IDE
.vscode/
.idea/

# _logs/ deve ser versionado — não adicionar aqui
```

---

## 📏 CONVENÇÕES

* **Funções/variáveis:** snake_case
* **Classes:** PascalCase
* Identificadores de código e API em **inglês** (ver NOMEAÇÃO)

---

## 🌐 NOMEAÇÃO EM INGLÊS (OBRIGATÓRIO)

A **prosa** do playbook e o texto na tela (label, botão, e-mail) podem ser em português. **Nome de entidade no código** é inglês, em todo projeto.

| Onde | Inglês (ex.) | Não usar |
|---|---|---|
| Path / coleção | `/api/v1/users`, `/tenants`, `/schedules` | `/pessoas`, `/usuarios`, `/escalas` |
| Tabela SQL | `users`, `tenants` | `pessoas`, `usuarios` |
| Model / schema | `User`, `UserOut`, `Tenant` | `Pessoa`, `UsuarioOut` |
| Arquivo Python | `user.py`, `user_service.py` | `pessoa.py` |
| Filtro query | `email`, `cpf`, `name` | `nome`, `matricula` se o campo no schema for `name` / `registration` |
| Pasta / página | `pages/Users/`, `UsersPage.tsx` | `PessoasPage.tsx` |

Plural na coleção da API (`users`). Singular no model (`User`). `auth` permanece `auth`.

### Proibições

* Recurso novo com path ou tabela em português
* Misturar `/users` na API e tabela `pessoas` no banco
* Traduzir só a rota e deixar o model em PT

---

## 🆔 PADRÃO DE IDENTIFICADORES (OBRIGATÓRIO)

### Regra

* Todos os IDs devem ser **numéricos (inteiros auto-incrementais)**
* **UUID é proibido** para chaves primárias

### Aplicação

* Models devem usar `BigInteger` como chave primária
* Banco deve usar auto-increment (`BIGSERIAL` no PostgreSQL)

### Exemplo obrigatório (SQLAlchemy)

```python
from sqlalchemy import BigInteger, Column

id = Column(BigInteger, primary_key=True, index=True, autoincrement=True)
```

No JSON o id sai como número. Cliente (TypeScript `number`, Dart `int`) tipa como inteiro, nunca como string.

### Proibições

* Uso de `UUID`, `uuid4`, ou similares como chave primária
* Uso de `String` como ID
* Uso de `Integer` (32 bits) como chave primária — a PK é `BigInteger` / `BIGSERIAL`

### Observação

* UUID pode ser usado apenas como identificador externo (ex: tokens, links de verificação), nunca como chave primária

---

## ✅ CHECKLIST

* [ ] Rotas limpas
* [ ] Services organizados
* [ ] Repositories corretos
* [ ] Middleware de erro implementado
* [ ] API segue contrato
* [ ] Rotas só com GET, POST, PUT e DELETE (sem PATCH)
* [ ] Recurso de domínio com as 5 rotas (GET lista, GET id, POST, PUT, DELETE)
* [ ] Nomes de entidade em inglês (path, tabela, model, arquivo)
* [ ] Schemas Create / Update / Out (response_model; nunca retornar Model). Vínculo = `MembershipCreate`. Empresa = `TenantCreate`
* [ ] GET com `fields` via `core/fields.py` (allowlist do `*Out`, sem SQL)
* [ ] Catálogo `GET /meta/resources` (+ `/{name}`) via `resource_catalog.py` (JWT; sem SQL)
* [ ] GET lista com filtros nomeados (allowlist + bind; sem filtro no GET id)
* [ ] Uso de `.env`
* [ ] `.gitignore` criado
* [ ] Sessão desta API (access e refresh são JWT; access 15 min + refresh 30 dias, hash local, logout revoga o refresh daqui)
* [ ] Login confere CPF e senha no autenticador e só então emite o JWT com `person_id` e `tenant_id`
* [ ] E-mail não verificado não recusa o login
* [ ] Web: cookies HttpOnly + CSRF. App: Bearer sem cookie
* [ ] CORS com origens explícitas e credentials (`CORS_ORIGINS`)
* [ ] Cabeçalhos de segurança e `/docs` desligado em produção
* [ ] Rate limit nas rotas de auth
* [ ] Tenant = empresa (CNPJ em `document`). Troca só com `switch-tenant`
* [ ] Membership sem senha e sem CPF de login. Pessoa achada por CPF no autenticador
* [ ] Cadastro público cria empresa e admin sem gravar senha e sem CNPJ. CPF já existente devolve `must_login: true`
* [ ] Slug da empresa com colisão e teto de 100 caracteres
* [ ] Forgot, reset e change-password só repassados. Sem SMTP de conta aqui
* [ ] Cloudflare R2 + `storage_service` implementados (mesmo sem tela de upload)
* [ ] Migrações com Alembic (com `.replace("%", "%%")` no `env.py`)
* [ ] Testes implementados (com mock do `authenticator_client`)
* [ ] Logging configurado
* [ ] Documentação implementada
* [ ] venv criado e `.venv` no `.gitignore`
* [ ] Log de execução criado em `_logs/`

---

## 🤖 PROCESSO OBRIGATÓRIO

1. Criar e ativar `.venv`
2. Ler este documento. Site e app, se o pedido incluir: `promptmds-frontend.md` e `promptmds-mobile.md`. Commit e Git: `promptmds-commits.md` e `promptmds-git.md`
3. Criar estrutura
4. Criar models e schemas (`Tenant`, `Membership` e os recursos do negócio)
5. Criar repositories
6. Criar services (`tenant_service`, `membership_service`, `authenticator_client`, `storage_service`)
7. Criar rotas de recurso (5 rotas; sessão fica à parte)
8. GET JSON: query `fields` + `apply_fields` (nunca no SQL)
9. GET lista: filtros nomeados (allowlist no repository, bind SQL)
10. Catálogo `GET /meta/resources` (registry dos `*Out`; JWT; sem SQL)
11. Aplicar middleware
12. Sessão: login via autenticador, cookie no web, Bearer no app, refresh local
13. Segurança básica (CORS+credentials, CSRF web, headers, rate limit, docs off em produção)
14. Tenant (empresa/CNPJ), membership, cadastro público e `switch-tenant`
15. Repasse de forgot, reset e change-password. Sem hash local
16. Configurar migrations (com `.replace("%", "%%")` no `alembic/env.py`)
17. Implementar testes
18. Documentar endpoints
19. Criar log de execução em `_logs/`

---

## 📋 LOG DE EXECUÇÃO (OBRIGATÓRIO)

A IA deve documentar cada sessão de geração/alteração de código criando um arquivo `.md` dentro da pasta `_logs/` na raiz do projeto.

### Nome do arquivo

Formato: `YYYY-MM-DD_descricao-curta.md`

Exemplos: `2025-07-10_setup-inicial.md`, `2025-07-11_adicionar-auth.md`

### Template obrigatório

```md
# Log — [descrição curta]

**Data:** YYYY-MM-DD  
**Sessão:** [ex: setup inicial / adição de feature / correção de bug]

---

## ✅ O que foi feito

- [ação realizada]

## 📁 Arquivos criados

- `caminho/do/arquivo.ext` — [motivo]

## ✏️ Arquivos modificados

- `caminho/do/arquivo.ext` — [o que mudou e por quê]

## 🗑️ Arquivos removidos

- `caminho/do/arquivo.ext` — [motivo]

## 🔗 Dependências adicionadas

- `nome-do-pacote` — [motivo]

## ⚠️ Decisões tomadas

- [decisão e justificativa]

## 🐛 Problemas encontrados e soluções

- [problema] → [solução aplicada]

## 📌 Pendências / próximos passos

- [o que ainda precisa ser feito]
```

### Regras

- Criar o arquivo ao final de cada sessão, nunca antes
- Nunca omitir arquivos criados ou modificados
- Se nenhum arquivo foi removido ou nenhuma dependência adicionada, manter o campo com `—`
- A pasta `_logs/` deve ser versionada — não incluir no `.gitignore`
- Um log por sessão de trabalho — nunca acumular múltiplas sessões em um único arquivo

---

## 📌 INSTRUÇÃO FINAL

Gerar APIs como sistemas reais, não protótipos.
