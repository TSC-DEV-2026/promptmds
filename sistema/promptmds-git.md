# 📘 AI RULES — GIT, PULL REQUEST E RELEASE

Fonte do fluxo: [GitHub Flow](https://docs.github.com/pt/get-started/using-github/github-flow)

Mensagens de commit e SemVer: ver `promptmds-commits.md`. Este arquivo cobre **branches, PR, aceite e o que sobe para produção**.

---

## 🎯 OBJETIVO

Um jeito só em todo projeto: ninguém empurra código direto para `main`. Quem define o que entra em produção é o **gestor** (aceite do Pull Request). Docker é de **produção**. Desenvolvimento é na máquina (venv, Vite, Postgres local).

A IA DEVE:

- Ler este documento antes de criar branch, PR, tag de release ou orientar o time sobre Git
- Não inventar Git Flow (`develop`, `release/*`, `hotfix/*`) neste v1
- Não fazer push para `main` / `master` se o repositório já usa este fluxo

---

## 🧭 PAPÉIS

| Quem | Faz | Não faz |
|---|---|---|
| **Desenvolvedor** (e a IA, no código) | Branch, commits, push da branch, abrir PR | Push / merge em `main` |
| **Gestor** | Lê o PR, pede mudança ou **aceita** (merge), decide release | Não precisa escrever o código do PR |

Um PR não entra em `main` sem aceite do gestor. O hábito antigo (“subi na main e se quebrar a gente conserta agora”) é o que este playbook substitui.

---

## 🌊 FLUXO (OBRIGATÓRIO)

```
main  ──►  branch feat/… ou fix/…  ──►  Pull Request  ──►  gestor aceita  ──►  main  ──►  (opcional) tag vX.Y.Z  ──►  produção (Docker)
```

1. `main` está sempre no estado que **pode** ir para produção (depois de um merge aceito)
2. Trabalho novo nasce de `main` atualizado
3. Push só da **branch**
4. PR aponta para `main`
5. Gestor revisa e faz merge (squash)
6. Branch remota apagada depois do merge
7. Tag / GitHub Release **somente** quando o gestor pedir para versionar (ver `promptmds-commits.md`)

`development` / `staging` / `production` no backend são **variáveis de ambiente**, não nomes de branch.

---

## 📁 REPOSITÓRIO

- Um repositório Git por **sistema**. O autenticador é um repositório. Cada negócio (academia, vendas) é outro repositório, com a API, o site e o app daquele negócio. Não misturar dois negócios no mesmo repo e não colocar o autenticador dentro do repo da academia
- Na raiz desse repositório, sempre: `backend/` (API), `frontend/` (site) e `mobile/` (app). O autenticador também tem as três. A `mobile/` dele nasce vazia, sem aplicativo
- `Dockerfile` / compose de **produção** versionados no repo
- No PC do dev: **não** subir a aplicação com Docker. Backend: `.venv` dentro de `backend/`. Frontend: `npm run dev` dentro de `frontend/`. PostgreSQL instalado local
- O mesmo código; o que muda é `.env` e o processo (uvicorn/Vite vs container)

---

## 🌿 BRANCHES

Branch default: `main` (nunca `master` em projeto novo).

| Prefixo | Uso |
|---|---|
| `feat/` | Feature |
| `fix/` | Bug |
| `docs/` | Só documentação |
| `chore/` | Manutenção (gitignore, CI) |

Nome em inglês, hífen, curto: `feat/cookie-auth`, `fix/refresh-401`.

Uma branch = um assunto. Não misturar login e redesign no mesmo PR.

```bash
git checkout main
git pull origin main
git checkout -b feat/cookie-auth
```

---

## 📬 PULL REQUEST

- Título no formato de commit (`feat(auth): ...`) — ver `promptmds-commits.md`
- Corpo: o que mudou e como o gestor testa
- Base: `main`. Compare: a branch do autor
- Merge padrão: **squash** (um commit limpo em `main`)
- Depois do merge: apagar a branch no GitHub
- Quem abre o PR **não** aperta Merge (salvo o gestor ser a mesma pessoa e ter revisado o diff)

### O que a IA faz quando o usuário pede commit + push

1. Commit na **branch atual** (criar `feat/` ou `fix/` se estiver em `main`)
2. `git push -u origin HEAD` dessa branch
3. Abrir ou atualizar o PR (`gh pr create` se o `gh` estiver autenticado)
4. **Não** mergear. Avisar o gestor que o PR está pronto

---

## 🔒 PROTEÇÃO DA `main` (GESTOR CONFIGURA NO GITHUB)

Uma vez por repositório. Settings → Branches → Add branch protection rule → `main`:

- Require a pull request before merging
- Do not allow bypassing the above settings (se a conta permitir)
- Do not allow force pushes
- Do not allow deletions

Quem não é gestor: permissão **Write** no repo (cria branch e PR). Só o gestor (ou um grupo de maintainers) mergeia.

Sem essa trava, o time volta a dar `git push origin main`.

---

## 🏷️ RELEASE

Quando o gestor pedir para **soltar versão**:

1. `main` já contém o que vai sair (PRs aceitos)
2. Bump SemVer nos arquivos que o projeto já usa (`promptmds-commits.md`)
3. Tag `vMAJOR.MINOR.PATCH` (ex.: `v1.2.0`)
4. GitHub → Releases → gerar release a partir da tag
5. Produção sobe essa tag **com Docker**

Não taguear cada PR. Não inventar branch `release/`.

---

## 🐳 DEV vs PRODUÇÃO

**Desenvolvimento (máquina)**

- Backend: `.venv` + Uvicorn, dentro de `backend/`
- Frontend: Vite (`npm run dev`), dentro de `frontend/`
- Mobile: Flutter, dentro de `mobile/`. No autenticador essa pasta fica vazia
- Postgres local (serviço Windows / instalador), não o stack Docker da API
- `.env` de dev (`COOKIE_SECURE=false`, origin localhost)

**Produção (servidor)**

- Docker (API + nginx: site e `/api` no mesmo host)
- `.env` de produção (HTTPS, secrets, R2, SMTP)
- Deploy a partir da tag (ou de `main` depois do merge — um artefato só)

O `Dockerfile` existe no repo para o servidor. `docker compose up` da aplicação **não** é o fluxo de desenvolvimento.

---

## 🚫 PROIBIÇÕES

- `git push origin main` / `master`
- Force push em `main`
- Commit direto em `main` “só dessa vez”
- Branch eterna que nunca vira PR
- Docker da aplicação como ambiente de desenvolvimento
- `develop` + `release/*` + `hotfix/*` neste v1
- Merge do próprio PR sem o gestor ter aceito (quando há gestor)

---

## ✅ CHECKLIST (PROJETO NOVO)

- [ ] Repo com `main` como default
- [ ] Proteção de `main` (PR obrigatório, sem force push)
- [ ] `.gitignore` e `.env.example` (sem secrets)
- [ ] `Dockerfile` pensado para produção
- [ ] README aponta este fluxo (branch → PR → gestor)
- [ ] Time avisado: não se sobe mais na `main`

---

## 🤖 PROCESSO OBRIGATÓRIO (IA)

1. Ler este arquivo e `promptmds-commits.md`
2. Se o working copy estiver em `main` com mudanças: criar branch `feat/` ou `fix/` antes do commit
3. Commit no formato Conventional Commits
4. Push só da branch; abrir PR se o usuário pediu push
5. Não mergear, não taguear, a menos que o **gestor** peça explicitamente release/merge
6. Log em `_logs/` no projeto, se a sessão gerou código

---

# 📘 TUTORIAL (QUANDO O FLUXO JÁ ESTÁ NO REPO)

As seções abaixo são para **pessoas**, não para a IA gerar código. Seguir na ordem a primeira vez.

Por que não subir na `main`: um push direto mistura trabalho inacabado com o que o servidor pode puxar. Se quebrar, o conserto vira outra corrida na `main`. O PR deixa o gestor ver o diff **antes** e a `main` só muda quando ele aceita.

---

## 👤 DESENVOLVEDOR — do zero até o PR

### 0. Uma vez: clonar e nunca mais usar `main` para trabalhar

```bash
git clone https://github.com/ORG/REPO.git
cd REPO
git checkout main
git pull
```

Confirme que você **não** commita em `main`. Se o GitHub recusar push na `main`, a proteção está certa.

### 1. Começar uma tarefa

```bash
git checkout main
git pull origin main
git checkout -b feat/minha-tarefa
```

Troque `feat/minha-tarefa` por `fix/...` se for bug. Nomes iguais aos da tabela de branches.

### 2. Programar, commitar, repetir

Commits no formato do `promptmds-commits.md`. Pode haver vários commits na branch; o squash na hora do merge junta isso.

Não commitar `.env`, senha, `.venv`.

### 3. Enviar a branch (não a `main`)

```bash
git push -u origin HEAD
```

Se aparecer convite para abrir PR no terminal ou no GitHub, abra.

**Errado:** `git push origin main`  
**Certo:** push da branch `feat/...`

### 4. Abrir o Pull Request no GitHub

1. GitHub → o repositório → **Pull requests** → **New pull request**
2. **base:** `main` ← **compare:** a sua branch
3. Título: `feat(api): descreve a mudança` (mesmo estilo do commit)
4. Descrição: o que mudou; como o gestor testa (URL local, usuário, o que clicar)
5. **Create pull request**
6. Avisar o gestor (mensagem, issue, o que o time usar)

Não aperte **Merge**. Isso é do gestor.

### 5. Se o gestor pedir mudança

```bash
git checkout feat/minha-tarefa
# altera, commit
git push
```

O PR atualiza sozinho. Não abra um PR novo para o mesmo assunto.

### 6. Depois que o gestor aceitar

```bash
git checkout main
git pull origin main
git branch -d feat/minha-tarefa
```

A próxima tarefa **recomeça no passo 1** (main atualizada, branch nova). Não reaproveitar a branch antiga.

### 7. “Estou acostumado a subir na main”

Pare. A `main` protegida deve recusar. Se ainda aceitar, o gestor ainda não ligou a proteção — avise-o; não use o furo.

Urgência (produção fora) **ainda** é `fix/...` + PR. O gestor pode aceitar em minutos. Direto na `main` só recria o mesmo incêndio.

---

## 👔 GESTOR — como aceitar (ou recusar) o que sobe para `main`

Você não precisa commitar. Você decide se aquele diff entra.

### Onde fica a fila

GitHub → repositório → **Pull requests**. Cada item aberto é uma proposta. `main` não muda até você mergear.

### Abrir um PR e entender o pedido

1. Clique no PR
2. Aba **Conversation**: título, descrição, o que o autor disse para testar
3. Aba **Files changed**: o diff (vermelho some, verde entra)

Leia o diff. Se não entender um arquivo, pergunte no PR (**Review changes** → **Comment**).

### O que olhar (mínimo)

- Resolve o que foi combinado, ou veio “extra” sem pedido?
- Tem `.env`, senha, chave R2, `.venv`?
- Frontend/API batem com o contrato (sem `PATCH`, nomes em inglês)?
- Dá para testar com o que o autor escreveu?

Você não precisa aprovar no escuro. Pode clonar a branch e rodar local, ou pedir um print/screencast.

### Três botões (Review changes)

No **Files changed** (ou Conversation) → **Review changes**:

| Ação | Quando |
|---|---|
| **Comment** | Só uma pergunta; ainda não aceita nem bloqueia |
| **Request changes** | Não sobe. Escreva o que falta (ex.: “tira o PATCH”, “não commitar o .env”) |
| **Approve** | Diff ok; você autoriza o merge |

**Request changes** não é briga: é a `main` não receber trabalho pela metade. O autor empurra commits na **mesma** branch e avisa de novo.

### Aceitar e mergear (o “sim, sobe”)

1. Review **Approve** (ou você mesmo leu e está ok)
2. **Merge pull request**
3. Método: **Squash and merge** (padrão deste playbook)
4. Confirmar merge
5. **Delete branch** (botão que o GitHub mostra)

Agora isso está em `main`. Produção **não** atualiza sozinha: alguém precisa fazer deploy da imagem/tag. Merge ≠ servidor já atualizado, a menos que exista CD.

### Recusar de vez

Se o PR estiver errado de assunto (feature que não vai entrar): **Close pull request** e um comentário do porquê. Não mergear “para não perder o código” — o código continua na branch até alguém apagar.

### Vários PRs abertos

Aceite **um de cada vez**, o que for para produção agora. PR antigo: peça rebase / atualizar com `main` se o GitHub mostrar conflito. Conflito não se resolve na `main` na mão: o **autor** atualiza a branch dele.

```bash
# autor, se o GitHub pedir update:
git checkout feat/minha-tarefa
git fetch origin
git merge origin/main
# resolve conflitos, commit, git push
```

### Release (quando você quiser versionar)

1. `main` com os PRs que entram nessa versão
2. Pedir tag `vX.Y.Z` (você ou a IA, se você pedir)
3. GitHub → **Releases** → **Draft a new release** → escolher a tag → publicar
4. Deploy Docker **dessa** tag

### Checklist do gestor (cada PR)

- [ ] Li o diff (Files changed)
- [ ] Não tem secret no commit
- [ ] Approve **ou** Request changes (nunca merge sem olhar)
- [ ] Squash and merge
- [ ] Delete branch
- [ ] Se for release: tag + deploy consciente, não “já que mergeou, o servidor se vira”

---

## 📌 INSTRUÇÃO FINAL

`main` só muda com aceite. Dev na máquina; Docker no servidor. Histórico no PR > consertar em pânico na `main`.
