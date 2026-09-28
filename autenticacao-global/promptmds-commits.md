# 📘 AI RULES — COMMITS E VERSIONAMENTO

Fonte: [Conventional Commits 1.0.0](https://www.conventionalcommits.org/pt-br/v1.0.0/)

---

## 🎯 OBJETIVO

Padronizar mensagens de commit e o impacto no versionamento (SemVer) em **todos** os projetos.

A IA DEVE:

- Ler este documento **antes** de criar commit, tag ou bump de versão
- Seguir o formato abaixo com rigor
- Não inventar outro estilo de mensagem
- Branches, PR e o que sobe para `main`: `promptmds-git.md`

---

## 🧾 FORMATO OBRIGATÓRIO

```
<tipo>[escopo opcional][!]: <descrição>

[corpo opcional]

[rodapé(s) opcional(is)]
```

Regras:

- `tipo` em inglês, minúsculo
- `descrição` em português, modo imperativo, sem ponto final
- Sem linha com mais de ~72 caracteres no título
- Título e corpo separados por linha em branco
- Nunca usar mensagem genérica (`update`, `fix stuff`, `wip`, `ajustes`)

---

## 🧱 TIPOS

| Tipo | Quando usar | SemVer |
|---|---|---|
| `feat` | Novo comportamento visível ao usuário | MINOR |
| `fix` | Correção de bug | PATCH |
| `refactor` | Reorganização sem mudar comportamento | — |
| `perf` | Melhoria de desempenho | PATCH |
| `docs` | Só documentação | — |
| `style` | Formatação, sem mudança de lógica | — |
| `test` | Testes | — |
| `build` | Build, empacotamento, dependências de compilação | — |
| `ci` | Pipeline / automação | — |
| `chore` | Manutenção (gitignore, regras, tarefas) | — |
| `revert` | Reverte um commit anterior | PATCH se desfaz um `fix`; avaliar o caso |

`BREAKING CHANGE` (qualquer tipo, com `!` no prefixo e/ou rodapé) → MAJOR.

---

## 🏷️ ESCOPO

Opcional. Um substantivo curto da área afetada.

Exemplos: `northfile`, `gui`, `api`, `auth`, `desktop`

```
feat(northfile): adiciona ícone na bandeja do Windows
fix(api): corrige retry em conflito de branch
refactor(northfile): reorganiza o código na arquitetura desktop
```

---

## ✅ EXEMPLOS

### Feature

```
feat(northfile): gera o nome do arquivo exportado a partir do cliente e da data
```

### Correção

```
fix(gui): impede iniciar a sincronização sem salvar a configuração
```

### Refatoração (sem mudança de comportamento)

```
refactor(northfile): aplica a arquitetura desktop das ai-rules

Move UI, services, infrastructure e core para src/ sem alterar
a janela, o tray nem o fluxo de sincronização.
```

### Quebra de compatibilidade

```
feat(api)!: exige JWT com tenant_id em todas as rotas protegidas

BREAKING CHANGE: rotas que aceitavam token sem tenant_id passam a responder 401.
```

### Documentação / chore

```
docs(northfile): documenta o fluxo de exportação no README
chore(northfile): atualiza o gitignore para ignorar arquivos temporários
```

---

## 📦 VERSIONAMENTO (SemVer)

Formato: `MAJOR.MINOR.PATCH`

| Commit | Versão |
|---|---|
| `fix` / `perf` (sem `!`) | PATCH (`1.0.0` → `1.0.1`) |
| `feat` (sem `!`) | MINOR (`1.0.0` → `1.1.0`) |
| `BREAKING CHANGE` ou `tipo!` | MAJOR (`1.0.0` → `2.0.0`) |
| `docs` `style` `test` `chore` `ci` `refactor` | não bump, salvo pedido explícito |

Onde atualizar (somente os arquivos que o projeto já usa):

- Frontend: `package.json`
- Backend: `__version__` / `pyproject.toml` se existir
- Mobile: `pubspec.yaml`

Não criar sistema de versão novo só para cumprir esta regra.

Não criar tag git a menos que o usuário peça.

---

## 🤖 PROCESSO OBRIGATÓRIO (quando o usuário pedir commit)

1. Ler este arquivo
2. `git status` + `git diff` + `git log` recente
3. Escolher **um** tipo (e escopo, se fizer sentido)
4. Se o pedido incluir versionar: bump SemVer nos arquivos do projeto
5. Commit com a mensagem no formato acima (HEREDOC)
6. Push **somente** se o usuário pedir — e para a **branch do PR**, não para `main` (ver `promptmds-git.md`)
7. Nunca `--no-verify`, nunca force push em `main`/`master`

Se a mudança misturar tipos (`feat` + `refactor`), preferir o tipo do efeito principal no título e explicar o resto no corpo. Não inventar dois commits a menos que o usuário peça para separar.

---

## 🚫 PROIBIÇÕES

- Mensagem só em inglês se o restante deste playbook estiver em português (o **tipo** é que fica em inglês)
- Commit sem o usuário pedir
- Incluir `.env`, secrets, `.venv`, `dist/` ou artefatos de build no commit
- `feat` para refactor puro
- `fix` para feature nova

---

## 📌 INSTRUÇÃO FINAL

Histórico explícito > criatividade na mensagem. Uma linha deve dizer **o que mudou e por quê isso importa**.
