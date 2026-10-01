# Fluxo de alteração

Passo a passo para pessoas. Vale para o autenticador e para cada sistema de negócio.

O chamado nasce fora deste arquivo. Aqui o trabalho começa quando a alteração entra no Git. O número do chamado vai no pull request, para achar o pedido.

Mensagens de commit: `promptmds-commits.md` da pasta do projeto. Branch, proteção da `main` e release: `promptmds-git.md` da mesma pasta.

---

## O que cada coisa é

| Nome | O que é |
|---|---|
| `main` | Linha oficial do repositório. É o que pode ir para produção depois |
| Branch | Cópia em que a alteração é feita. A `main` não muda enquanto a branch existe |
| Pull request | Proposta de trazer essa branch para a `main`. É também o lugar da conversa, da verificação e do teste |
| **Approve** | Aceite registrado no pull request. Não altera a `main` |
| **Request changes** | Devolução. A branch volta para quem alterou. A `main` continua igual |
| **Squash and merge** | O único botão que grava a alteração na `main` |

Há dois **Approve**. Os dois precisam existir antes do merge.

1. O verificador aceita o código.
2. Quem testa aceita o teste.

---

## Quem faz o quê

| Pessoa | Faz | Não faz |
|---|---|---|
| **Autor** (desenvolvedor ou a IA) | Branch, commits, push, abre o pull request, avisa o verificador | Merge. Approve do próprio código |
| **Verificador** | Lê o diff. **Approve** ou **Request changes**. Depois dos dois aceites, **Squash and merge** | Merge no momento em que aprova o código |
| **Quem testa** | Pega a branch, roda o roteiro, **Approve** se passou ou **Request changes** se falhou | Merge |

---

## O que cada um precisa ter

### Autor

- Conta no GitHub da organização, permissão **Write** no repositório (cria branch e pull request)
- Git na máquina
- O repositório clonado

### Verificador

- Permissão **Maintain** ou **Admin** no repositório, para o **Approve** contar e para conseguir mergear
- **Admin** uma vez, para ligar a proteção da `main` (seção abaixo)
- Acesso ao GitHub no navegador. Não precisa clonar para verificar o código: o diff está no pull request

### Quem testa

- Permissão **Write** no repositório, para o **Approve** contar como uma das duas aprovações
- Git na máquina e o repositório clonado
- Ambiente de desenvolvimento daquele projeto, na máquina: backend com `.venv` e Uvicorn, site com Vite, app com Flutter, Postgres local. Docker da aplicação fica para produção

### Uma vez em cada repositório

Quem tem **Admin** configura. Sem isso, o GitHub deixa mergear com um aceite só, ou direto na `main`.

**Settings → General → Pull Requests**

- **Allow squash merging** ligado
- **Allow merge commits** desligado
- **Allow rebase merging** desligado

**Settings → Branches → Add branch protection rule** (ou editar a regra de `main`)

- **Require a pull request before merging**
- **Required approvals: 2**
- **Dismiss stale pull request approvals when new commits are pushed**
- **Require approval of the most recent push**
- **Do not allow bypassing the above settings**, se a conta permitir
- **Do not allow force pushes**
- **Do not allow deletions**

As duas aprovações são de pessoas diferentes de quem deu o último push. O autor não aprova o próprio pull request.

---

## Passo a passo

A `main` só muda no passo 4.

### 1. Alteração

O autor atualiza a `main` e abre a branch. Um assunto por branch.

```bash
git checkout main
git pull origin main
git checkout -b feat/nome-curto
```

Prefixo `feat/` para função nova, `fix/` para correção, `docs/` para documentação, `chore/` para manutenção. Nome em inglês, com hífen.

Commits no formato de `promptmds-commits.md`. Vários commits na branch são normais: o squash junta tudo na hora do merge.

Quando a alteração estiver pronta:

```bash
git push -u origin HEAD
```

No GitHub: **Pull requests → New pull request**. Base: `main`. Compare: a branch.

Título no formato de commit, por exemplo `feat(auth): descreve a mudança`.

Corpo do pull request:

- Número do chamado
- O que mudou
- Roteiro de teste: URL local, usuário, o que clicar, o que deve acontecer

Avisar o verificador. O autor não clica em **Merge**.

### 2. Verificação do código

O verificador abre o pull request.

1. Aba **Conversation**: chamado, o que mudou, roteiro de teste
2. Aba **Files changed**: o diff. Vermelho sai, verde entra

Olhar no mínimo:

- A alteração cobre o chamado, sem assunto extra
- Não entrou `.env`, senha, chave nem `.venv`
- API e site batem com o contrato do playbook

**Review changes**:

| Botão | Quando usar |
|---|---|
| **Comment** | Pergunta. Não aceita e não devolve |
| **Request changes** | O código não segue. Escrever o que falta. A `main` não muda |
| **Approve** | O código está certo para ir ao teste. A `main` não muda |

**Approve** neste passo libera o teste. Não libera a `main`.

### 3. Teste

Quem testa espera o **Approve** do verificador. Aí pega a branch, não a `main`:

```bash
git fetch origin
git checkout feat/nome-curto
```

Roda o roteiro escrito no pull request, no ambiente local.

No mesmo pull request, **Review changes**:

| Resultado | Botão | O que escrever |
|---|---|---|
| Passou | **Approve** | O que foi executado e que passou |
| Falhou | **Request changes** | O que foi executado e o que quebrou |

O **Approve** de quem testa é o aceite do teste. Ainda não grava nada na `main`.

### 4. Liberação

O verificador volta ao pull request. O GitHub precisa mostrar **duas** aprovações: a da verificação e a do teste.

1. **Squash and merge**
2. Confirmar
3. **Delete branch**

Agora a alteração está na `main`. Produção não sobe sozinha. Deploy é tag, quando for pedido release (`promptmds-git.md`).

Quem ficou com a branch local atualiza:

```bash
git checkout main
git pull origin main
git branch -d feat/nome-curto
```

A próxima alteração começa de novo no passo 1, com branch nova.

---

## Retorno

**Request changes** devolve o trabalho. O pull request continua o mesmo. Não se abre outro para o mesmo assunto.

O autor, na mesma branch:

```bash
git checkout feat/nome-curto
git pull origin feat/nome-curto
```

Corrige, commita e envia:

```bash
git push
```

O pull request atualiza sozinho. A aprovação antiga cai, porque entrou commit novo. A verificação recomeça no passo 2. O teste recomeça no passo 3, depois do novo **Approve** do verificador. A `main` segue intocada até uma liberação nova.

Se o GitHub mostrar conflito com a `main`, o autor atualiza a branch e resolve:

```bash
git checkout feat/nome-curto
git fetch origin
git merge origin/main
git push
```

### Recusar de vez

Assunto que não vai entrar: **Close pull request**, com o motivo no comentário. Não se mergeia para “não perder o código”. A branch guarda o trabalho até alguém apagá-la.

---

## Ordem que não se pula

1. Alteração na branch, pull request aberto
2. Verificador dá **Approve** no código
3. Quem testa dá **Approve** no teste
4. Verificador dá **Squash and merge**

Pular do passo 2 para a `main` coloca em produção algo que ainda não foi testado. O teste é feito na branch. A `main` recebe a alteração depois que o teste passou.
