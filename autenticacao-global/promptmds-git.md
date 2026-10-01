# 📘 AI RULES — GIT, PULL REQUEST E RELEASE

Fonte do fluxo: [GitHub Flow](https://docs.github.com/pt/get-started/using-github/github-flow)

Mensagens de commit e SemVer: ver `promptmds-commits.md`. Este arquivo cobre **branches, PR, aceite e o que sobe para produção**.

Passo a passo de cada pessoa (autor, verificador, quem testa): `../promptmds-fluxo.md`.

---

## 🎯 OBJETIVO

Um jeito só em todo projeto: ninguém empurra código direto para `main`. A `main` recebe a alteração no squash merge, depois de dois aceites: o verificador no código e quem testa no roteiro. Docker é de **produção**. Desenvolvimento é na máquina (venv, Vite, Postgres local).

A IA DEVE:

- Ler este documento antes de criar branch, PR, tag de release ou orientar o time sobre Git
- Ler `../promptmds-fluxo.md` antes de explicar o fluxo para uma pessoa
- Não inventar Git Flow (`develop`, `release/*`, `hotfix/*`) neste v1
- Não fazer push para `main` / `master` se o repositório já usa este fluxo

---

## 🧭 PAPÉIS

| Quem | Faz | Não faz |
|---|---|---|
| **Autor** (desenvolvedor e a IA, no código) | Branch, commits, push da branch, abrir PR | Push / merge em `main`. Approve do próprio PR |
| **Verificador** | Lê o diff. **Approve** ou **Request changes**. Squash merge só depois do teste | Merge no momento do **Approve** do código |
| **Quem testa** | Roda a branch. **Approve** se passou, **Request changes** se falhou | Merge |

O passo a passo e o que cada um precisa ter estão em `../promptmds-fluxo.md`. Release (tag e deploy) continua com o gestor, quando ele pedir.

---

## 🌊 FLUXO (OBRIGATÓRIO)

```
main ──► branch ──► Pull Request ──► verificador aprova o código ──► quem testa aprova o teste ──► squash merge ──► main ──► (opcional) tag vX.Y.Z ──► produção (Docker)
```

1. `main` está sempre no estado que **pode** ir para produção (depois de um merge aceito)
2. Trabalho novo nasce de `main` atualizado
3. Push só da **branch**
4. PR aponta para `main`
5. Verificador dá **Approve** no código. A `main` ainda não muda
6. Quem testa roda a branch e dá **Approve** se passou
7. Verificador faz o merge (squash) e apaga a branch
8. Tag / GitHub Release **somente** quando o gestor pedir para versionar (ver `promptmds-commits.md`)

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
- Corpo: número do chamado, o que mudou, roteiro de teste
- Base: `main`. Compare: a branch do autor
- Merge padrão: **squash** (um commit limpo em `main`), só com o **Approve** do verificador e o **Approve** de quem testou
- Depois do merge: apagar a branch no GitHub
- Quem abre o PR **não** aperta Merge. O **Approve** do código também não é merge

### O que a IA faz quando o usuário pede commit + push

1. Commit na **branch atual** (criar `feat/` ou `fix/` se estiver em `main`)
2. `git push -u origin HEAD` dessa branch
3. Abrir ou atualizar o PR (`gh pr create` se o `gh` estiver autenticado)
4. **Não** mergear. Avisar o verificador que o PR está pronto para a verificação do código

---

## 🔒 PROTEÇÃO DA `main` (GESTOR CONFIGURA NO GITHUB)

Uma vez por repositório. Quem tem **Admin**.

Settings → General → Pull Requests: só **Allow squash merging**.

Settings → Branches → Add branch protection rule → `main`:

- Require a pull request before merging
- Required approvals: **2** (verificador e quem testa)
- Dismiss stale pull request approvals when new commits are pushed
- Require approval of the most recent push
- Do not allow bypassing the above settings (se a conta permitir)
- Do not allow force pushes
- Do not allow deletions

Autor: permissão **Write** (branch e PR). Quem testa: **Write**, para o **Approve** contar. Verificador: **Maintain** ou **Admin**, e é quem faz o squash merge.

Sem essa trava, o time volta a dar `git push origin main` ou a mergear antes do teste.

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
- Merge antes do **Approve** de quem testou
- Approve do próprio PR
- Merge do PR sem o verificador ter aceitado o código

---

## ✅ CHECKLIST (PROJETO NOVO)

- [ ] Repo com `main` como default
- [ ] Proteção de `main` (PR obrigatório, 2 aprovações, sem force push, só squash)
- [ ] `.gitignore` e `.env.example` (sem secrets)
- [ ] `Dockerfile` pensado para produção
- [ ] README aponta este fluxo (branch → verificação → teste → squash)
- [ ] Time avisado: não se sobe mais na `main`

---

## 🤖 PROCESSO OBRIGATÓRIO (IA)

1. Ler este arquivo, `promptmds-commits.md` e, ao explicar o fluxo para uma pessoa, `../promptmds-fluxo.md`
2. Se o working copy estiver em `main` com mudanças: criar branch `feat/` ou `fix/` antes do commit
3. Commit no formato Conventional Commits
4. Push só da branch; abrir PR se o usuário pediu push
5. Não mergear e não taguear. Merge só se o verificador pedir e o PR já tiver os dois **Approve** (código e teste). Tag só se pedirem release
6. Log em `_logs/` no projeto, se a sessão gerou código

---

# 📘 PASSO A PASSO DAS PESSOAS

Autor, verificador e quem testa seguem `../promptmds-fluxo.md`. Esse arquivo diz o que cada um precisa ter, a ordem dos botões e quando a `main` muda.

---

## 📌 INSTRUÇÃO FINAL

`main` só muda no squash merge, com o **Approve** do verificador e o **Approve** de quem testou. Dev na máquina; Docker no servidor.
