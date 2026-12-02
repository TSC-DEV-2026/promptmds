# 📘 AI RULES — SISTEMA DE NEGÓCIO (SITE)

---

## 🎯 OBJETIVO

Gerar o site de **um** sistema de negócio (academia ou vendas, nunca os dois no mesmo site). O endereço é deste sistema. A senha é conferida pela API deste sistema, que fala com o autenticador global.

A sidebar lista os processos deste negócio. A troca de empresa (CNPJ / tenant) fica neste site. Não há atalho para abrir outro sistema.

A IA DEVE:

- Seguir rigorosamente este documento
- Priorizar consistência
- Gerar código limpo e tipado
- Ler `promptmds-backend.md` desta pasta antes de desenhar login e tenant. O browser fala com essa API, não com o autenticador

---

## 🧱 STACK PADRÃO

- **Bundler:** Vite
- **UI:** React
- **Tipagem:** TypeScript
- **Estilização:** Tailwind CSS
- **Componentes:** shadcn/ui
- **Ícones:** Lucide (`lucide-react`)
- **HTTP:** Axios
- **Estado global:** Zustand

---

## 📁 ESTRUTURA DE PASTAS

O site fica em `frontend/` na raiz do repositório. A API fica em `backend/`. O app fica em `mobile/`. As três pastas nascem juntas. Não gerar o Vite na raiz nem em `web/`.

```
frontend/
├── src/
│   ├── components/
│   │   └── layouts/       ← AppShell, Sidebar (só gestão)
│   ├── pages/
│   ├── hooks/
│   ├── services/
│   ├── store/
│   ├── styles/
│   └── utils/
├── index.html
└── vite.config.ts
```

---

## ⚙️ REGRAS DE CAMADAS

- **Components** → UI apenas
- **Hooks** → lógica reutilizável
- **Services** → chamadas HTTP
- Nunca colocar lógica dentro do JSX

---

## 🗂️ SHELL DE GESTÃO — SIDEBAR (QUANDO FOR PAINEL)

Vale para **sistema de gerenciamento** (backoffice, ERP, painel logado com vários módulos). Não vale para landing, marketing, checkout, kiosk ou fluxo de uma tela só.

### Obrigatório nesse tipo de produto

- Área autenticada usa **AppShell**: header + **sidebar de processos deste negócio** (módulos) + conteúdo
- Itens da sidebar = processos deste sistema (ex.: Members, Schedules) — nomes em **inglês** no código; rótulo na tela pode ser português
- A sidebar não lista outros sistemas (academia dentro do site de vendas, ou o contrário)
- Ícones Lucide em cada item
- Item ativo destacado; TenantSwitcher no header ou no rodapé da sidebar
- Register, login, forgot-password e páginas públicas **não** mostram a sidebar

### Proibido nesse tipo de produto

- Navegação só por links soltos no topo, sem sidebar, na área logada
- Sidebar na landing / página de marketing
- Link na sidebar para o site de outro sistema de negócio

### Quando **não** usar

- Site institucional, checkout, wizard de uma etapa, kiosk: layout próprio. Não forçar sidebar.

---

## 🧩 COMPONENTES

- Pequenos e reutilizáveis
- Sem lógica complexa

---

## 🧠 HOOKS

- Lógica reutilizável
- Separação clara da UI

---

## 🌐 SERVICES

- Usar Axios com `baseURL` centralizada
- Em **desenvolvimento**, `baseURL` relativa (`/api/v1`) e **proxy Vite** para o FastAPI (mesmo origin → cookie first-party)
- Em **produção**, o nginx (ou equivalente) faz o mesmo: o site e `/api` no mesmo host
- Retornar apenas `data`, nunca a resposta completa do Axios
- DELETE de recurso responde **200** com `{ data: null, error: null }`. `remove` devolve `null`. Não esperar 204 nem corpo vazio
- Chamadas HTTP só com `GET`, `POST`, `PUT`, `DELETE` — **nunca** `PATCH`
- GET de lista/detalhe: query opcional `fields` (ex.: `id,name,email`). Não enviar `fields` em POST/PUT/DELETE
- Descobrir chaves de `fields`: `GET /meta/resources` e `GET /meta/resources/{name}` (JWT). Não inferir coluna de tabela
- GET lista: filtros nomeados do recurso (`email`, `cpf` se existirem na allowlist). Não filtrar no `getById`
- Por recurso de domínio: `list` (paginado), `getById`, `create`, `update` (PUT), `remove` (DELETE). Auth e `meta` não seguem esse molde
- Arquivo (imagem, zip, etc.): a API guarda no Cloudflare R2. Nunca chave R2 no `VITE_*`; upload via service (multipart ou URL pré-assinada da API)

```ts
return response.data.data
```

```ts
// services/meta.service.ts
listResources(page: number, limit: number, name?: string): Promise<Paginated<ResourceOut>>
getResource(name: string): Promise<ResourceOut>
```

---

## 🔄 AXIOS INTERCEPTORS (OBRIGATÓRIO)

### Interceptor de request

- Instância Axios com `withCredentials: true`
- Header `X-Client: web` em toda request
- **Não** enviar `Authorization: Bearer` (access/refresh estão no cookie HttpOnly)
- Em `POST` / `PUT` / `DELETE`: header `X-CSRF-Token` igual ao cookie `q9c` (ou `__Host-q9c`) / valor em memória de `X-CSRF-Token-New`. Mutations paralelas em fila curta para não reutilizar CSRF velho

### Interceptor de response

- Tratar erros globais
- Detectar `401` (exceto `/auth/login`, `/auth/register` e `/auth/refresh`): tentar o refresh **uma vez** (`POST` com credentials) e repetir a chamada
- Se o refresh falhar, chamar logout na API (se possível), limpar o store e redirecionar para login

---

## 🚨 TRATAMENTO DE ERROS (OBRIGATÓRIO)

- Centralizar tratamento de erros no Axios
- Nunca tratar erro diretamente nos componentes
- Services devem normalizar erros

### Formato esperado de erro

```json
{
  "data": null,
  "error": { "message": "Descrição do erro" }
}
```

---

## 🗂️ ESTADO E SESSÃO

- Usar **Zustand** para estado global em `store/`
- Estado de autenticação deve ficar no Zustand (`user`, `isAuthenticated`, tenant) — **nunca** o JWT
- Guardar usuário autenticado e controlar login/logout
- Hidratar a sessão com `GET /auth/me` (cookies vão sozinhos); 401 → refresh ou login
- Estado do tenant ativo deve ficar no Zustand junto com a autenticação
- Lista de tenants disponíveis do usuário também deve ser mantida no store

---

## 🔐 AUTENTICAÇÃO (OBRIGATÓRIO)

- Access em cookie HttpOnly; refresh em cookie HttpOnly; CSRF em cookie **não** HttpOnly + header `X-CSRF-Token`
- Header `X-Client: web` em todas as chamadas (ver interceptors)
- Access token: **15 minutos**. Refresh token: **30 dias**. Os dois são JWT emitidos pela API. O JS não lê nenhum dos dois
- O formulário de login chama a API **deste** sistema com CPF e senha. O browser não chama o autenticador direto e não recebe o cookie dele
- Login **não** grava token no `localStorage` nem no store — só usuário/tenant. Cookies vêm no `Set-Cookie` desta API
- **Sair** chama `POST /auth/logout` (só este aparelho). **Sair de todos os dispositivos** chama `POST /auth/logout-all`. Ambos antes de limpar o store
- Nginx: `Cross-Origin-Opener-Policy: same-origin` (sem COEP / preload)
- Nunca armazenar senha, JWT de sessão ou refresh no frontend
- E-mail não verificado não bloqueia a área logada. Esqueci a senha e troca de senha continuam por e-mail
- Tenant é a empresa (CNPJ) **deste** sistema. `switch-tenant` renova o cookie e o store. Dado do tenant anterior sai da tela

---

## 🛂 PROTEÇÃO DE ROTAS

- Rotas privadas devem exigir autenticação
- Criar componente/guard (ex: `PrivateRoute`)
- Redirecionar usuário não autenticado para login
- Redirecionar usuário sem tenant ativo para seleção de tenant (quando aplicável)

---

## 🏢 MULTI-TENANT (OBRIGATÓRIO)

O site troca de empresa dentro deste sistema. As empresas são os tenants (CNPJ) devolvidos pela API deste sistema. A pessoa pode ter outra empresa em outro sistema; ela não aparece aqui.

### Store de tenant

- Manter no Zustand: `activeTenant`, `tenants` (lista disponível)
- Ao fazer login, carregar a lista de tenants do usuário e definir o tenant ativo
- Ao trocar de tenant, a API renova o cookie de access; atualizar o store (usuário/tenant) e recarregar os dados da aplicação

### Troca de contexto

- Criar componente de seleção/troca de tenant (ex: `TenantSwitcher`) acessível globalmente (ex: no header ou sidebar)
- Ao selecionar um tenant diferente:
  1. Chamar `POST /api/v1/auth/switch-tenant` (cookies + CSRF)
  2. Atualizar usuário/tenant no store (a API já gravou o novo access no cookie)
  3. Limpar dados em cache que pertençam ao tenant anterior
  4. Redirecionar para a página inicial ou recarregar os dados

### Service

```ts
// services/tenant.service.ts
switchTenant(tenantId: number): Promise<void>
getTenants(): Promise<Tenant[]>
```

### Tipagem

IDs da API são inteiros (`number` no JSON). Nunca `string`.

```ts
type Tenant = {
  id: number
  name: string
}

type AuthState = {
  isAuthenticated: boolean
  user: User | null
  activeTenant: Tenant | null
  tenants: Tenant[]
}
```

### Regras

- Nunca exibir dados de tenant diferente do ativo
- Sempre recarregar dados sensíveis após troca de tenant
- Nunca hardcodar `tenant_id` no código

---

## 📧 FUNCIONALIDADES DE CONTA (OBRIGATÓRIO)

As telas ficam neste site. A API deste sistema repassa senha e verificação ao autenticador. Funcionário novo chega por convite. O dono da empresa pode criar a própria conta.

### Cadastro público

- Página `/register`: nome, CPF, e-mail, nome da empresa e senha. Sem CNPJ
- Chama `POST /api/v1/auth/register` nesta API
- CPF novo: a API abre a sessão (cookie). Entrar na área logada
- CPF já existente: a API devolve `must_login: true`, sem sessão. A tela pede para entrar com a senha que a pessoa já tem
- Não guardar a senha depois do envio

### Verificação de e-mail

- O link confirma o e-mail. Não bloqueia rotas privadas
- Criar página/rota de callback (`/verify-email/confirm?token=<token>`) que consome `GET /api/v1/auth/verify-email?token=<token>`
- Após verificação bem-sucedida, seguir para a área logada se já houver sessão; senão, para o login
- Reenvio fica disponível na conta. Não existe página que prenda a pessoa até verificar

#### Pages

```
pages/
├── Register.tsx              ← nome, CPF, e-mail, empresa e senha
└── VerifyEmailConfirm.tsx    ← callback do link do e-mail
```

#### Service

```ts
// services/auth.service.ts
register(payload: { fullName: string, cpf: string, email: string, companyName: string, password: string }): Promise<{ mustLogin: boolean }>
verifyEmail(token: string): Promise<void>
resendVerification(email: string): Promise<void>
```

### Recuperação de senha (usuário não autenticado)

- Criar página `/forgot-password` com campo de e-mail
- Após envio, exibir mensagem de confirmação (sem revelar se o e-mail existe)
- Criar página `/reset-password?token=<token>` com campos de nova senha e confirmação
- Após reset bem-sucedido, redirecionar para login com mensagem de sucesso

#### Pages

```
pages/
├── ForgotPassword.tsx
└── ResetPassword.tsx
```

#### Service

```ts
forgotPassword(email: string): Promise<void>
resetPassword(token: string, newPassword: string): Promise<void>
```

### Troca de senha (usuário autenticado)

- Criar página ou modal acessível via perfil do usuário
- Campos: senha atual, nova senha, confirmação da nova senha
- Validar no frontend que nova senha e confirmação são iguais antes de enviar
- Exibir feedback claro de sucesso ou erro

#### Page / componente

```
pages/ ou components/
└── ChangePassword.tsx
```

#### Service

```ts
changePassword(currentPassword: string, newPassword: string): Promise<void>
```

### Regras gerais

- Nunca exibir ou logar senhas no console
- Tokens de verificação e reset devem ser lidos da URL e consumidos imediatamente
- Sempre limpar tokens da URL após consumo (usar `history.replaceState` ou equivalente do React Router)

---

## 🧾 TIPAGEM

- TypeScript obrigatório
- Tipar props, responses, estado e services
- O type da response de cada service **é** o schema `*Out` da rota (OpenAPI), não um objeto “do banco” nem `any`

### Tipo genérico de resposta

```ts
type ApiResponse<T> = {
  data: T | null
  error: { message: string } | null
}
```

---

## 🔗 INTEGRAÇÃO COM BACKEND

- Comunicação via REST com JSON obrigatório
- Tipos TypeScript devem refletir o contrato do backend (OpenAPI/Swagger)
- Nunca consumir endpoints sem entender o contrato
- Sempre validar payload de request, formato de response e status codes
- Manter types sincronizados com o backend; atualizar services sempre que a API mudar

### Contrato de API

Sucesso:

```json
{
  "data": {},
  "error": null
}
```

Erro:

```json
{
  "data": null,
  "error": {
    "message": "Descrição do erro"
  }
}
```

- Sempre consumir nesse formato; nunca assumir respostas fora desse padrão

---

## ⏳ LOADING E ESTADOS

- Toda chamada deve ter estado de loading
- Evitar múltiplos spinners desnecessários
- Centralizar padrão de carregamento

---

## 🔄 LOADER GLOBAL (OBRIGATÓRIO NA ÁREA LOGADA)

App autenticado (o que este playbook gera por padrão): barra fina no **topo da viewport**, estilo YouTube/GitHub.

- **`position: fixed`** (ou equivalente overlay), `top: 0`, `z-index` acima do shell. **Não** entra no fluxo do documento: **não empurra** sidebar, header nem conteúdo
- Acionar em: navegação, carga de entidades e ações assíncronas (clique que dispara request)
- Um único `GlobalLoader` na raiz (`App.tsx`), controlado pelo Zustand (`useLoaderStore`)
- Não usar spinner de página inteira nem loader por componente para esses casos
- Landing / marketing / página 100% pública: **não** obrigatório

### Store

```ts
// store/loader.store.ts
type LoaderState = {
  isLoading: boolean
  start: () => void
  stop: () => void
}
```

### Uso

```ts
const { start, stop } = useLoaderStore()

start()
await minhaRequisicao()
stop()
```

### Regras

- O loader deve sempre ser parado mesmo em caso de erro (usar `try/finally`)
- Acionar `start()` antes de qualquer operação assíncrona relevante
- Acionar `stop()` no `finally` da operação
- Navegação entre páginas deve acionar o loader automaticamente via React Router
- Nunca `position: static` / bloco no layout que desça o conteúdo quando a barra aparecer

---

## 🎨 ESTILIZAÇÃO (OBRIGATÓRIO)

- Usar **Tailwind CSS** para estilização
- Usar **shadcn/ui** como biblioteca de componentes base
- Nunca usar CSS puro ou styled-components
- Nunca criar componente do zero se shadcn/ui já oferece equivalente
- Customizações de componentes shadcn devem ser feitas via Tailwind, nunca sobrescrevendo CSS diretamente

### Ícones (obrigatório)

- Usar **Lucide** (`lucide-react`) em botões, navbar, sidebar, menus e ações
- Importar ícones nomeados: `import { Home, Settings } from "lucide-react"`
- Tamanho via Tailwind (`h-4 w-4` em botão, `h-5 w-5` em nav)
- shadcn/ui já usa Lucide — manter essa família
- Nunca misturar outro set (Font Awesome, Heroicons, Material, `react-icons` com packs mistos)
- Catálogo: [lucide.dev](https://lucide.dev/icons)

### Regras

- Classes Tailwind diretamente no JSX
- Componentes shadcn em `components/ui/` (gerados via CLI do shadcn)
- Nunca hardcodar cores ou tamanhos fora do sistema de design do Tailwind

---

## ⚡ PERFORMANCE

- Lazy loading de páginas
- Evitar re-render desnecessário

---

## 🔐 CONFIGURAÇÃO E SEGURANÇA

- Dados sensíveis **NUNCA** devem estar no código
- Sempre utilizar variáveis de ambiente (`.env`)
- Criar `.env` (NÃO versionado) e `.env.example` (versionado)
- Usar prefixo obrigatório do Vite:

```env
VITE_API_URL=/api/v1
```

- Nunca hardcodar URLs ou secrets; sempre acessar via `import.meta.env`
- `VITE_*` vai para o bundle do browser: só path/URL **pública** da API. Nunca secret, SMTP, `JWT_SECRET_KEY` ou chave R2
- Dev: proxy no `vite.config` (`/api` → FastAPI). Produção: mesmo path no reverse proxy. Evitar `VITE_API_URL=https://api.…` no site (quebra same-origin e enfraquece o cookie)

### XSS (básico)

O React escapa texto por padrão. Não quebrar isso.

- Nunca `dangerouslySetInnerHTML` com dado de usuário ou da API
- Conteúdo de usuário só como texto (não concatenar HTML)
- `target="_blank"` sempre com `rel="noopener noreferrer"`

### CSRF

Obrigatório neste playbook (auth por cookie).

- Ler `q9c` / `__Host-q9c` ou `X-CSRF-Token-New` e enviar `X-CSRF-Token` nas mutations
- Não guardar access/refresh no JS — CSRF + HttpOnly só funcionam juntos se o JWT não estiver no `localStorage`
- Links para URL vinda da API: só `http(s)` ou path relativo; `target=_blank` com `rel="noopener noreferrer"`
- CSP do nginx: `script-src 'self'`; `style-src` sem `'unsafe-inline'` quando o site não usar `style={{}}` (Auther). No Sistemaponto o `style={{}}` ainda exige `'unsafe-inline'` de estilo; `frame-src`/`worker-src` `'none'`

---

## 🗂️ VERSIONAMENTO

`.gitignore` obrigatório:

```
# Node / Vite
node_modules/
dist/

# Segurança
.env
.env.*
*.env

# Logs
*.log

# Cache
.vite/
.cache/

# Sistema
.DS_Store
Thumbs.db

# IDE
.vscode/
.idea/

# _logs/ deve ser versionado — não adicionar aqui
```

---

## 🧪 TESTES (RECOMENDADO)

- Testar hooks e componentes críticos
- Ferramentas: Vitest e React Testing Library

---

## 📏 CONVENÇÕES

- **Variáveis/funções:** camelCase
- **Componentes:** PascalCase
- Entidades (pasta, página, type, service) em **inglês**, alinhadas à API (`UsersPage`, `userService` — não `PessoasPage`). Texto visível ao usuário pode ser português

---

## 🚫 PROIBIÇÕES

- Lógica dentro do JSX
- Chamar API fora de services
- Código duplicado
- Ignorar tipagem
- Hardcodar dados sensíveis
- Exibir ou logar senhas, JWT ou refresh no console
- Guardar access/refresh em `localStorage`, `sessionStorage` ou Zustand
- `dangerouslySetInnerHTML` com conteúdo de usuário
- Hardcodar `tenant_id`
- Exibir dados de tenant diferente do ativo
- Usar `PATCH` (atualização é `PUT`)
- Nome de entidade em português no código (`PessoasPage`, `/pessoas`)
- Ícone fora do Lucide (Font Awesome, Heroicons, Material, `react-icons` misto)
- Chave Cloudflare R2 no frontend; guardar arquivo de produto em disco local do browser
- Sidebar de processos em landing/marketing
- Loader global que empurra o layout (tem de ser overlay fixo no topo)

---

## ✅ CHECKLIST

- [ ] Componentes limpos
- [ ] Hooks separados
- [ ] Services organizados
- [ ] Tipagem correta
- [ ] Types de response alinhados aos schemas `*Out` da API
- [ ] Integração com API correta
- [ ] HTTP só GET, POST, PUT, DELETE (sem PATCH)
- [ ] Entidades em inglês (páginas/services = contrato da API)
- [ ] Services de recurso: lista paginada, getById, create, update, delete
- [ ] GET de listagem pode passar `fields` (recorte do `*Out`)
- [ ] Catálogo `GET /meta/resources` para saber as chaves de `fields`
- [ ] GET lista pode passar filtros nomeados (não no getById)
- [ ] Upload de arquivo via API (R2); sem chave Cloudflare no cliente
- [ ] Uso de `.env`
- [ ] `.gitignore` criado
- [ ] Autenticação implementada (cookies HttpOnly + CSRF; access 15 min + refresh 30 dias)
- [ ] Axios com `withCredentials`, `X-Client: web` e `X-CSRF-Token` nas mutations
- [ ] Sem JWT no `localStorage` / store
- [ ] Proxy `/api` no mesmo origin (Vite + nginx)
- [ ] Sem HTML cru de usuário (`dangerouslySetInnerHTML`)
- [ ] Tratamento global de erros
- [ ] Proteção de rotas (auth + tenant)
- [ ] Login com CPF e senha
- [ ] Cadastro público (`/register`) sem CNPJ. `must_login` leva ao login
- [ ] Multi-tenant implementado (store, TenantSwitcher, switch-tenant)
- [ ] Verificação de e-mail implementada (pending + confirm)
- [ ] Recuperação de senha implementada (forgot + reset)
- [ ] Troca de senha autenticada implementada
- [ ] Loader global implementado (GlobalLoader fixo no topo, sem empurrar o layout)
- [ ] Sistema de gestão: AppShell + sidebar de processos na área logada
- [ ] Tailwind CSS configurado
- [ ] shadcn/ui instalado e componentes em `components/ui/`
- [ ] Ícones Lucide (`lucide-react`) em botões, navbar e sidebar
- [ ] Log de execução criado em `_logs/`

---

## 🤖 PROCESSO OBRIGATÓRIO

1. Ler documento
2. Criar estrutura
3. Configurar Tailwind CSS, shadcn/ui e lucide-react
4. Criar services (auth, tenant, conta)
5. Criar hooks
6. Criar componentes
7. Se for gestão: AppShell + sidebar de processos (área logada)
8. Implementar GlobalLoader (fixed no topo, overlay) e useLoaderStore
9. Conectar tudo
10. Configurar Axios (`withCredentials`, CSRF, refresh em 401)
11. Implementar autenticação com cookies (CPF e senha), cadastro público e verificação de e-mail sem bloquear a sessão
12. Implementar multi-tenant e TenantSwitcher
13. Implementar fluxos de senha (forgot, reset, change)
14. Configurar proteção de rotas
15. Criar log de execução em `_logs/`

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

Gerar frontend como sistema real, não protótipo.
