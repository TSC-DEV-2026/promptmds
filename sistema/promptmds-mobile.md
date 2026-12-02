# 📘 AI RULES — APP DO SISTEMA DE NEGÓCIO (FLUTTER)

---

## 🎯 OBJETIVO

Gerar o app de **um** sistema de negócio. O app da academia não abre vendas. O app de vendas não abre a academia. Os dois usam o autenticador global por meio da API do próprio sistema (`promptmds-backend.md`, nesta pasta).

A IA DEVE:

- Seguir rigorosamente este documento
- Priorizar consistência
- Gerar código limpo e tipado
- Um `API_URL`, um nome de produto, um conjunto de telas deste negócio

---

## 🧱 STACK PADRÃO

- **Framework:** Flutter (Dart)
- **Navegação:** `go_router`
- **Tipagem:** Dart (fortemente tipado nativamente)
- **Gerenciamento de estado:** Riverpod (`flutter_riverpod`)
- **Estilização:** `ThemeData` centralizado (Material 3)
- **Componentes:** Widgets nativos do Flutter (Material, e Cupertino quando fizer sentido)
- **Ícones:** Lucide (`lucide_icons_flutter`)
- **HTTP:** Dio
- **Modelos/Serialização:** `freezed` + `json_serializable`
- **Armazenamento seguro:** `flutter_secure_storage`
- **Variáveis de ambiente:** `flutter_dotenv`

---

## 📁 ESTRUTURA DE PASTAS

O app fica em `mobile/` na raiz do repositório, ao lado de `backend/` e `frontend/`. As três pastas nascem juntas. A pasta `lib/app/` abaixo é o shell do Flutter. Não é a API e não é o site.

```
mobile/
└── lib/
    ├── main.dart
    ├── app/
    │   ├── app.dart               ← MaterialApp/CupertinoApp + ThemeData
    │   └── router.dart            ← configuração do go_router (auth guard aqui)
    │
    ├── core/
    │   ├── constants/
    │   ├── errors/                ← ApiException, Failure, etc.
    │   ├── theme/                 ← ThemeData, cores, tipografia
    │   └── utils/
    │
    ├── data/
    │   ├── network/
    │   │   └── dio_client.dart    ← baseURL + interceptors
    │   ├── models/
    │   └── repositories/
    │
    ├── features/
    │   ├── auth/
    │   │   ├── data/
    │   │   │   └── auth_service.dart
    │   │   ├── providers/
    │   │   │   └── auth_provider.dart
    │   │   └── presentation/
    │   │       ├── screens/
    │   │       │   ├── login_screen.dart
    │   │       │   ├── forgot_password_screen.dart
    │   │       │   └── reset_password_screen.dart
    │   │       └── widgets/
    │   │
    │   └── app/                   ← rotas/telas privadas (área logada)
    │       ├── providers/
    │       └── presentation/
    │           └── screens/
    │               ├── home_screen.dart
    │               └── change_password_screen.dart
    │
    └── shared/
        ├── widgets/                ← GlobalLoader e componentes globais
        └── providers/              ← loaderProvider, etc.
```

---

## ⚙️ REGRAS DE CAMADAS

- **Widgets (presentation)** → UI apenas
- **Providers/Notifiers** → lógica de estado e regras de negócio
- **Services/Repositories** → chamadas HTTP e acesso a dados
- Nunca colocar lógica de negócio dentro do `build()`

---

## 🧩 COMPONENTES (WIDGETS)

- Pequenos e reutilizáveis
- Preferir `StatelessWidget`; usar `StatefulWidget` apenas quando estritamente necessário (ex: `AnimationController`)
- Usar `const` em todos os construtores possíveis
- Extrair widgets complexos em arquivos próprios (nunca "widgets gigantes" em uma única tela)
- Usar componentes nativos do Flutter (Material/Cupertino); não reimplementar controles básicos já existentes no framework
- Ícones do chrome do app (botões, AppBar, NavigationBar, Drawer): **Lucide**, não `Icons.*` nem `CupertinoIcons.*`
- Nunca colocar lógica de negócio ou chamadas de API dentro do `build()`

---

## 🗂️ SHELL DE GESTÃO (QUANDO FOR PAINEL)

Vale para **app de gerenciamento** (backoffice no bolso: vários módulos logados). Não vale para app consumidor de uma função, onboarding único ou conteúdo público.

### Obrigatório nesse tipo de produto

- Área logada: lista de **processos deste negócio** (Drawer e/ou `NavigationRail` em tablet). Nomes em inglês no código. Sem entrada para outro sistema
- Login e telas públicas **não** mostram o menu de módulos
- Não copiar sidebar web permanente em telefone estreito: no mobile estreito use **Drawer**; rail só com largura suficiente

### Quando **não** usar

- App com 2–3 telas e barra inferior (`NavigationBar`) pode ficar só com a barra. Não forçar Drawer de ERP.

---

## 🧠 CONTROLLERS / PROVIDERS (equivalente a hooks)

- Lógica reutilizável centralizada em **Riverpod Providers/Notifiers**
- Separação clara entre estado (Provider) e UI (Widget)
- `flutter_hooks` pode ser usado como complemento para lógica local de UI (ex: `TextEditingController`), nunca como substituto do Riverpod para estado compartilhado

---

## 🌐 SERVICES

- Usar Dio com `baseURL` centralizada em `dio_client.dart`
- Retornar apenas `data`, nunca a resposta completa do Dio

```dart
return response.data['data'];
```

- DELETE de recurso responde **200** com `{ data: null, error: null }`. `remove` devolve `null`. Não esperar 204 nem corpo vazio

- Chamadas HTTP só com `GET`, `POST`, `PUT`, `DELETE` — **nunca** `PATCH`
- GET de lista/detalhe: query opcional `fields`. Não enviar `fields` em POST/PUT/DELETE
- Descobrir chaves de `fields`: `GET /meta/resources` e `GET /meta/resources/{name}` (JWT)
- GET lista: filtros nomeados do recurso. Não filtrar no getById
- Por recurso de domínio: lista paginada, getById, create, update (PUT), remove (DELETE). Auth e `meta` não seguem esse molde
- Arquivo de produto: sobe pela API (R2 no servidor). Nunca credencial R2 no app

---

## 🔄 DIO INTERCEPTORS (OBRIGATÓRIO)

### Interceptor de request

- Header `X-Client: mobile` em toda request
- Adicionar `Authorization: Bearer <token>` automaticamente
- **Não** usar cookie jar / `CookieManager` para auth — cookie HttpOnly é proteção de **browser**, não existe no app

### Interceptor de response

- Tratar erros globais
- Detectar `401` (exceto register, login e refresh): tentar o refresh **uma vez** e repetir a chamada. Vários 401 ao mesmo tempo compartilham esse único refresh
- Se o refresh falhar, limpar tokens e redirecionar para login

---

## 🚨 TRATAMENTO DE ERROS (OBRIGATÓRIO)

- Centralizar tratamento de erros nos interceptors do Dio
- Nunca tratar erro diretamente nos widgets
- Repositories/Services devem normalizar erros lançando uma exceção customizada (`ApiException`)

### Formato esperado de erro

```json
{
  "data": null,
  "error": {
    "message": "Descrição do erro"
  }
}
```

---

## 🗂️ ESTADO E SESSÃO

- Usar **Riverpod** para estado global em `providers/`
- Estado de autenticação deve ficar em um `authProvider` (Notifier)
- Guardar usuário autenticado e controlar login/logout
- Token deve ser persistido de forma segura usando `flutter_secure_storage`
- Nunca armazenar token em `SharedPreferences` diretamente

---

## 🔐 AUTENTICAÇÃO (OBRIGATÓRIO)

### Funcionalidades obrigatórias no app

- Login na API deste sistema com CPF e senha (a senha segue para o autenticador por essa API)
- Cadastro público: nome, CPF, e-mail, nome da empresa e senha. Sem CNPJ. `POST /auth/register`
- CPF já existente: a API devolve `must_login: true` e não troca a senha. O app pede para entrar com a senha atual
- Logout
- Esqueci a senha e troca de senha (a API deste sistema repassa; o campo continua o e-mail)
- Troca de empresa (tenant / CNPJ) entre as empresas **deste** sistema
- E-mail não verificado não bloqueia a área logada

### Fora do app

- Senha gravada no aparelho
- Entrada no outro sistema de negócio
- Cookie do autenticador

### Padrão

- Autenticação via JWT obrigatória — **só Bearer**, nunca cookie
- Access token: **15 minutos**. Refresh token: **30 dias**. Os dois são JWT. Ambos obrigatórios
- Login e refresh enviam header `DPoP` (proof ES256). Par de chaves no aparelho; privada só no `flutter_secure_storage`
- Login lê `access_token` e `refresh_token` do JSON (a API **não** manda `Set-Cookie` neste cliente)
- Token enviado via header `Authorization: Bearer <token>`
- Access e refresh armazenados com `flutter_secure_storage` (Keychain / Keystore)
- Nunca armazenar dados sensíveis em `SharedPreferences`
- Header `X-Client: mobile` em todas as chamadas do app do **funcionário** (sessão de pessoa + DPoP)
- O app do **aparelho compartilhado** (`mobile2`) usa `X-Client: device` + `X-Device-Id` / `X-Device-Keys`. Não usa login de pessoa nem DPoP
- CSRF **não** se aplica (não há cookie de sessão para o browser anexar)

### Estrutura

```
lib/features/auth/
├── data/
│   └── auth_service.dart
└── providers/
    └── auth_provider.dart
```

### Regras

- Ao fazer login, salvar access e refresh no `flutter_secure_storage` e no `authProvider`
- **Sair** → `POST /auth/logout` (só este `sid`). **Sair de todos** → `POST /auth/logout-all`. Depois limpar storage e provider
- Nunca armazenar senha

---

## 🛂 PROTEÇÃO DE ROTAS

- Usar `go_router` com `redirect` global baseado no estado de autenticação
- Separar rotas públicas (register, login, forgot/reset password) das privadas (área logada)
- O `redirect` do router deve verificar o `authProvider` e redirecionar para `/login` se necessário

```dart
// app/router.dart
final routerProvider = Provider<GoRouter>((ref) {
  final authState = ref.watch(authProvider);

  return GoRouter(
    redirect: (context, state) {
      final isAuthenticated = authState.token != null;
      final isAuthRoute = state.matchedLocation == '/login' ||
          state.matchedLocation == '/register' ||
          state.matchedLocation == '/forgot-password' ||
          state.matchedLocation == '/reset-password';

      if (!isAuthenticated && !isAuthRoute) return '/login';
      if (isAuthenticated && isAuthRoute) return '/';
      return null;
    },
    routes: [...],
  );
});
```

---

## 📧 FUNCIONALIDADES DE CONTA (OBRIGATÓRIO)

### Troca de senha — usuário deslogado (esqueceu a senha)

- Tela `/forgot-password` com campo de e-mail
- Após envio, exibir mensagem de confirmação (sem revelar se o e-mail existe)
- Tela `/reset-password` com campo de token (ou deep link) + nova senha + confirmação
- Após reset bem-sucedido, redirecionar para login com mensagem de sucesso

#### Screens

```
lib/features/auth/presentation/screens/
├── forgot_password_screen.dart
└── reset_password_screen.dart
```

#### Service

```dart
Future<void> forgotPassword(String email);
Future<void> resetPassword(String token, String newPassword);
```

### Troca de senha — usuário logado

- Tela acessível via perfil do usuário
- Campos: senha atual, nova senha, confirmação da nova senha
- Validar no frontend que nova senha e confirmação são iguais antes de enviar
- Exibir feedback claro de sucesso ou erro

#### Screen

```
lib/features/app/presentation/screens/
└── change_password_screen.dart
```

#### Service

```dart
Future<void> changePassword(String currentPassword, String newPassword);
```

### Regras gerais

- Nunca exibir ou logar senhas no console (`print`/`debugPrint`)
- Tokens de reset devem ser lidos via deep link (`app_links` / `go_router`) ou digitados manualmente pelo usuário

---

## 🧾 TIPAGEM

- Dart é fortemente tipado nativamente — nunca usar `dynamic` sem necessidade real
- Usar `freezed` + `json_serializable` para models, estado e responses
- Tipar providers, services e parâmetros de widgets
- O model de response de cada service **é** o schema `*Out` da rota, não a tabela do banco nem `dynamic`
- IDs da API são inteiros (`int`). Nunca `String`

### Tipo genérico de resposta

```dart
class ApiResponse<T> {
  final T? data;
  final ApiError? error;

  const ApiResponse({this.data, this.error});
}

class ApiError {
  final String message;
  const ApiError({required this.message});
}
```

---

## 🔗 INTEGRAÇÃO COM BACKEND

- Comunicação via REST com JSON obrigatório
- Models Dart devem refletir o contrato do backend
- Nunca consumir endpoints sem entender o contrato
- Sempre validar payload de request, formato de response e status codes
- Manter models sincronizados com o backend; atualizar services sempre que a API mudar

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

## 🔄 LOADER GLOBAL (OBRIGATÓRIO NA ÁREA LOGADA)

App autenticado: barra fina no **topo**, overlay, **sem empurrar** o conteúdo (`Stack` + `Positioned` / `LinearProgressIndicator` no overlay).

- Acionar em: navegação, carga de entidades e ações assíncronas
- Um único `GlobalLoader` no root (`builder` do `MaterialApp`)
- Sem spinner de tela cheia para esses casos
- Telas 100% públicas / marketing: **não** obrigatório

### Provider

```dart
// shared/providers/loader_provider.dart
final loaderProvider = StateProvider<bool>((ref) => false);
```

### Uso

```dart
ref.read(loaderProvider.notifier).state = true;
try {
  await minhaRequisicao();
} finally {
  ref.read(loaderProvider.notifier).state = false;
}
```

### Regras

- O loader deve sempre ser parado mesmo em caso de erro (usar `try/finally`)
- Ativar o loader antes de qualquer operação assíncrona relevante
- Desativar o loader no `finally` da operação
- Overlay no topo: o restante da tela **não** desce quando a barra aparece

---

## 🎨 ESTILIZAÇÃO (OBRIGATÓRIO)

- Usar **`ThemeData` centralizado** (Material 3) em `core/theme/`
- Nunca hardcodar cores, espaçamentos ou tamanhos de fonte diretamente nos widgets — sempre referenciar o tema (`Theme.of(context)`)
- Customizações específicas de plataforma podem usar `Platform.isIOS` / widgets Cupertino quando necessário

### Regras

- Cores, tipografia e espaçamentos definidos como tokens em `core/theme/`
- Nunca hardcodar valores fora do sistema de design definido no `ThemeData`

### Ícones (obrigatório)

- Usar **Lucide** (`lucide_icons_flutter`) em botões, AppBar, NavigationBar, Drawer e ações
- `Icon(LucideIcons.house)` — nomes iguais ao site ([lucide.dev](https://lucide.dev/icons))
- Cor via `Theme.of(context)` / `IconTheme`, nunca hardcodar
- Nunca usar `Icons.*` (Material) nem `CupertinoIcons.*` no chrome do app
- Nunca misturar Font Awesome, Bootstrap Icons ou outro pack

---

## ⏳ LOADING E ESTADOS

- Toda chamada deve ter estado de loading
- Centralizar padrão de carregamento via loader global

---

## ⚡ PERFORMANCE

- Usar `ListView.builder` (ou `SliverList`) para listas longas, nunca `ListView` com children mapeados manualmente
- Usar `const` em widgets sempre que possível para evitar rebuilds desnecessários
- Usar `ref.watch` com `select` no Riverpod para observar apenas o que é necessário, evitando rebuilds desnecessários
- Evitar reconstruir widgets pesados dentro de `build()`

---

## 🔐 CONFIGURAÇÃO E SEGURANÇA

- Dados sensíveis **NUNCA** devem estar no código
- Sempre utilizar variáveis de ambiente com `flutter_dotenv`
- Criar `.env` (NÃO versionado) e `.env.example` (versionado)

```env
API_URL=https://api.exemplo.com
```

- Acessar via `dotenv.env['API_URL']`
- Nunca hardcodar URLs ou tokens
- Produção: `API_URL` **somente** `https://` — HTTP claro (cleartext) proibido no release
- Nunca logar senha, JWT ou refresh
- O app chama o **host da API** direto (não usa o proxy do site)

### CSRF

Não implementar. Auth é Bearer no header; cookie HttpOnly não existe no Flutter e não replica a proteção do browser.

---

## 🗂️ VERSIONAMENTO

`.gitignore` obrigatório:

```
# Flutter/Dart
.dart_tool/
.flutter-plugins
.flutter-plugins-dependencies
.packages
build/
.pub-cache/
.pub/

# Segurança
.env
.env.*
*.env

# IDE
.vscode/
.idea/
*.iml

# Sistema
.DS_Store
Thumbs.db

# _logs/ deve ser versionado — não adicionar aqui
```

---

## 🧪 TESTES (RECOMENDADO)

- Testar providers/notifiers e lógica de autenticação (unit tests)
- Testar widgets críticos (widget tests)
- Ferramentas: `flutter_test`, `mocktail`

---

## 📏 CONVENÇÕES

- **Variáveis/funções:** camelCase
- **Classes/Widgets:** PascalCase
- **Arquivos:** snake_case (padrão Dart, ex: `login_screen.dart`)
- Entidades (feature, arquivo, class) em **inglês**, alinhadas à API (`features/users/`, `user_service.dart` — não `pessoas`). Texto na UI pode ser português

---

## 🚫 PROIBIÇÕES

- Lógica de negócio dentro do `build()`
- Chamar API fora de services/repositories
- Código duplicado
- Ignorar tipagem (uso indevido de `dynamic`)
- Hardcodar dados sensíveis
- Exibir ou logar senhas, JWT ou refresh no console
- Usar `SharedPreferences` para armazenar tokens
- Usar cookie / `CookieManager` como auth do app
- Implementar CSRF token no app
- Hardcodar cores/tamanhos fora do `ThemeData`
- Abrir outro sistema de negócio dentro deste app
- Gravar senha ou hash no aparelho
- Chamar o host do autenticador direto, pulando a API deste sistema
- Usar `PATCH` (atualização é `PUT`)
- Nome de entidade em português no código (`pessoas_screen.dart`)
- Ícone Material (`Icons.*`) ou Cupertino no chrome do app (usar Lucide)
- Credencial Cloudflare R2 no app
- Drawer/rail de módulos em app que não é painel de gestão
- Loader global que empurra o layout (tem de ser overlay no topo)

---

## ✅ CHECKLIST

- [ ] Estrutura de pastas por feature criada (`features/auth`, `features/app`)
- [ ] Widgets limpos e reutilizáveis (StatelessWidget quando possível)
- [ ] Providers/Notifiers separados da UI
- [ ] Services/Repositories organizados
- [ ] Tipagem correta (freezed/json_serializable)
- [ ] Models de response alinhados aos schemas `*Out` da API
- [ ] Integração com API correta
- [ ] HTTP só GET, POST, PUT, DELETE (sem PATCH)
- [ ] Entidades em inglês (features/arquivos = contrato da API)
- [ ] Repositories de recurso: lista paginada, getById, create, update, delete
- [ ] GET de listagem pode passar `fields` (recorte do `*Out`)
- [ ] Catálogo `GET /meta/resources` para saber as chaves de `fields`
- [ ] GET lista pode passar filtros nomeados (não no getById)
- [ ] Upload de arquivo via API (R2); sem credencial Cloudflare no app
- [ ] Uso de `.env` com `flutter_dotenv`
- [ ] `.gitignore` criado
- [ ] Login com CPF e senha, e logout, na API deste sistema, com `X-Client: mobile`
- [ ] Cadastro público sem CNPJ. `must_login` leva ao login. E-mail não verificado não bloqueia a área logada
- [ ] Token no JSON + `flutter_secure_storage` (sem cookie de auth)
- [ ] `API_URL` em HTTPS no release (sem HTTP claro)
- [ ] Interceptors do Dio configurados (Bearer + refresh em 401)
- [ ] Tratamento global de erros
- [ ] Proteção de rotas via `redirect` do `go_router`
- [ ] Troca de senha (deslogado + logado) via API deste sistema
- [ ] Troca de empresa (tenant) só entre CNPJs deste sistema
- [ ] Loader global implementado (GlobalLoader overlay no topo, sem empurrar o layout)
- [ ] App de gestão: Drawer/rail de processos na área logada
- [ ] `ThemeData` centralizado configurado
- [ ] Ícones Lucide (`lucide_icons_flutter`) em botões, AppBar e navegação
- [ ] Log de execução criado em `_logs/`

---

## 🤖 PROCESSO OBRIGATÓRIO

1. Ler documento
2. Criar estrutura de pastas por feature
3. Configurar `ThemeData` centralizado
4. Adicionar `lucide_icons_flutter` e usar Lucide no chrome do app
5. Configurar `flutter_secure_storage`
6. Criar services (auth, conta)
7. Criar providers (Riverpod)
8. Criar `loaderProvider`
9. Implementar `GlobalLoader` overlay no topo (área logada)
10. Se for gestão: Drawer/rail de processos na área logada
11. Configurar interceptors do Dio (token JWT + refresh em 401)
12. Implementar autenticação (login e logout na API deste sistema)
13. Configurar proteção de rotas com `go_router`
14. Implementar fluxos de senha (forgot, reset, change)
15. Criar widgets de UI
16. Criar log de execução em `_logs/`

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

Gerar aplicativo mobile como sistema real, não protótipo.
