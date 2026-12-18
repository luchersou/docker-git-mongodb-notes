# 🌿 Manual de Git e GitHub — do Básico ao Avançado

> Guia prático e progressivo. Cada nível assume que você já domina o anterior.

## Índice

- [Nível 1 — Fundamentos](#nível-1--fundamentos)
  - [1.1 O que é Git e o que é GitHub](#11-o-que-é-git-e-o-que-é-github)
  - [1.2 Instalação e configuração inicial](#12-instalação-e-configuração-inicial)
  - [1.3 As três áreas do Git](#13-as-três-áreas-do-git)
  - [1.4 Primeiro repositório](#14-primeiro-repositório)
  - [1.5 Ciclo básico: status, add, commit](#15-ciclo-básico-status-add-commit)
  - [1.6 Vendo o histórico](#16-vendo-o-histórico)
  - [1.7 .gitignore](#17-gitignore)
- [Nível 2 — Trabalhando com remotos (GitHub)](#nível-2--trabalhando-com-remotos-github)
  - [2.1 Autenticação (SSH e HTTPS)](#21-autenticação-ssh-e-https)
  - [2.2 clone, remote, push, pull, fetch](#22-clone-remote-push-pull-fetch)
- [Nível 3 — Branches e merge](#nível-3--branches-e-merge)
  - [3.1 Criando e trocando de branch](#31-criando-e-trocando-de-branch)
  - [3.2 Merge](#32-merge)
  - [3.3 Resolvendo conflitos](#33-resolvendo-conflitos)
  - [3.4 Pull Requests no GitHub](#34-pull-requests-no-github)
- [Nível 4 — Desfazendo coisas](#nível-4--desfazendo-coisas)
- [Nível 5 — Intermediário](#nível-5--intermediário)
  - [5.1 stash](#51-stash)
  - [5.2 rebase](#52-rebase)
  - [5.3 cherry-pick](#53-cherry-pick)
  - [5.4 tags e releases](#54-tags-e-releases)
  - [5.5 Commits semânticos (Conventional Commits)](#55-commits-semânticos-conventional-commits)
- [Nível 6 — Avançado](#nível-6--avançado)
  - [6.1 Rebase interativo](#61-rebase-interativo)
  - [6.2 reflog — a rede de segurança](#62-reflog--a-rede-de-segurança)
  - [6.3 bisect — caçando bugs](#63-bisect--caçando-bugs)
  - [6.4 Fluxos de trabalho (Git Flow, GitHub Flow, Trunk-Based)](#64-fluxos-de-trabalho)
  - [6.5 Hooks](#65-hooks)
  - [6.6 worktree, submodules, blame, aliases](#66-worktree-submodules-blame-aliases)
  - [6.7 GitHub Actions (CI/CD)](#67-github-actions-cicd)
  - [6.8 GitHub CLI (gh)](#68-github-cli-gh)
- [Cheat sheet final](#cheat-sheet-final)

---

## Nível 1 — Fundamentos

### 1.1 O que é Git e o que é GitHub

| | Git | GitHub |
|---|---|---|
| O que é | Sistema de **controle de versão** distribuído | **Plataforma online** que hospeda repositórios Git |
| Onde roda | Na sua máquina | Na nuvem |
| Para quê | Guardar o histórico de alterações do código | Colaborar: Pull Requests, Issues, Actions, revisão de código |

Ou seja: **Git é a ferramenta, GitHub é o lugar** onde você compartilha o que fez com ela (alternativas: GitLab, Bitbucket).

Conceitos-chave:

- **Repositório (repo):** pasta cujo histórico o Git acompanha (fica tudo em `.git/`).
- **Commit:** uma "foto" do projeto em um momento, com autor, data e mensagem.
- **Branch:** uma linha independente de desenvolvimento (um ponteiro para um commit).
- **HEAD:** ponteiro para "onde você está agora" (normalmente a branch atual).
- **Remote:** cópia do repositório em outro lugar (ex.: `origin` no GitHub).

### 1.2 Instalação e configuração inicial

```bash
# Verificar se está instalado
git --version

# Identidade (obrigatório — vai em todo commit)
git config --global user.name "Seu Nome"
git config --global user.email "seu@email.com"

# Branch padrão como "main"
git config --global init.defaultBranch main

# Editor padrão (ex.: VS Code)
git config --global core.editor "code --wait"

# Windows: evita problemas de fim de linha (CRLF/LF)
git config --global core.autocrlf true      # Windows
git config --global core.autocrlf input     # Linux/macOS

# Ver todas as configurações
git config --list
```

> `--global` vale para todos os repositórios do seu usuário. Sem ele, vale só para o repo atual.

### 1.3 As três áreas do Git

```
 Working Directory  ──git add──▶  Staging Area (Index)  ──git commit──▶  Repositório (.git)
 (seus arquivos)                  (o que vai no commit)                  (histórico)
```

1. **Working directory:** os arquivos como estão no disco.
2. **Staging area:** a "sala de espera" — você escolhe o que entra no próximo commit.
3. **Repositório:** onde os commits ficam guardados.

Estados de um arquivo: `untracked` (novo, Git não conhece) → `staged` → `committed` → `modified` (alterado depois do commit).

### 1.4 Primeiro repositório

```bash
mkdir meu-projeto && cd meu-projeto
git init                # cria a pasta .git
echo "# Meu Projeto" > README.md
git status
```

### 1.5 Ciclo básico: status, add, commit

```bash
git status                  # o que mudou?
git status -s               # versão curta

git add arquivo.txt         # adiciona um arquivo ao staging
git add pasta/              # adiciona uma pasta
git add .                   # adiciona tudo do diretório atual
git add -p                  # adiciona por partes (interativo, ótimo para revisar)

git commit -m "feat: adiciona página inicial"
git commit                  # abre o editor para mensagem longa
git commit -am "fix: ..."   # add + commit de arquivos JÁ rastreados

git diff                    # diferenças NÃO staged
git diff --staged           # diferenças staged (o que vai no commit)

git rm arquivo.txt          # remove e já coloca a remoção no staging
git rm --cached arquivo.txt # para de rastrear, mas mantém no disco
git mv antigo.txt novo.txt  # renomeia/move
```

**Boa mensagem de commit:** curta (≤ 72 caracteres), no imperativo, dizendo *o quê* e *por quê*:
`fix: corrige cálculo de frete para CEPs do Norte`

### 1.6 Vendo o histórico

```bash
git log                         # histórico completo
git log --oneline               # uma linha por commit
git log --oneline --graph --all # desenho das branches
git log -5                      # últimos 5
git log -p arquivo.js           # histórico com o diff de um arquivo
git log --author="Lucas"        # filtra por autor
git log --since="2 weeks ago"   # por data
git log -S "minhaFuncao"        # commits que adicionaram/removeram esse texto
git show <hash>                 # detalhes de um commit
```

### 1.7 .gitignore

Arquivo na raiz que lista o que o Git deve ignorar:

```gitignore
# Dependências
node_modules/
venv/

# Variáveis de ambiente (NUNCA suba segredos!)
.env
.env.*

# Build
dist/
build/
*.log

# Sistema / IDE
.DS_Store
Thumbs.db
.vscode/
.idea/

# Exceção: ignora todos .env menos o exemplo
!.env.example
```

> Se o arquivo já foi commitado, o `.gitignore` não basta: rode `git rm --cached arquivo` e faça commit.
> Modelos prontos: <https://github.com/github/gitignore>

---

## Nível 2 — Trabalhando com remotos (GitHub)

### 2.1 Autenticação (SSH e HTTPS)

O GitHub não aceita senha no terminal. Use **SSH** (recomendado) ou **HTTPS com token / GitHub CLI**.

**SSH:**

```bash
ssh-keygen -t ed25519 -C "seu@email.com"   # gera a chave (Enter para aceitar o padrão)
cat ~/.ssh/id_ed25519.pub                  # copie esta chave pública
# GitHub → Settings → SSH and GPG keys → New SSH key → cole
ssh -T git@github.com                      # testa: "Hi usuario! You've successfully authenticated"
```

**HTTPS:** a forma mais simples é `gh auth login` (GitHub CLI), que configura as credenciais para você.

### 2.2 clone, remote, push, pull, fetch

```bash
# Copiar um repositório existente
git clone git@github.com:usuario/repo.git
git clone git@github.com:usuario/repo.git minha-pasta

# Conectar um repo local a um repo novo no GitHub
git remote add origin git@github.com:usuario/repo.git
git branch -M main
git push -u origin main      # -u liga a branch local à remota (depois basta "git push")

# Gerenciar remotos
git remote -v                       # lista
git remote set-url origin <nova-url>
git remote remove origin

# Enviar e receber
git push                     # envia commits
git fetch                    # BAIXA as novidades, mas não mexe nos seus arquivos
git pull                     # fetch + merge (traz e aplica)
git pull --rebase            # fetch + rebase (histórico linear)
```

**fetch vs pull:** `fetch` só atualiza as referências remotas (`origin/main`) — é seguro, você inspeciona antes. `pull` já integra na sua branch.

```bash
git fetch
git log main..origin/main --oneline   # o que chegou no remoto e eu ainda não tenho
```

---

## Nível 3 — Branches e merge

### 3.1 Criando e trocando de branch

```bash
git branch                     # lista branches locais
git branch -a                  # inclui remotas
git branch feature/login       # cria
git switch feature/login       # troca (comando moderno)
git switch -c feature/login    # cria e troca
git checkout -b feature/login  # equivalente antigo

git branch -m novo-nome        # renomeia a branch atual
git branch -d feature/login    # apaga (só se já foi mergeada)
git branch -D feature/login    # força a remoção
git push origin --delete feature/login   # apaga no remoto

git push -u origin feature/login         # publica a branch
```

Convenção de nomes comum: `feature/...`, `fix/...`, `hotfix/...`, `chore/...`, `docs/...`.

### 3.2 Merge

```bash
git switch main
git merge feature/login
```

Tipos de merge:

- **Fast-forward:** se `main` não andou desde que a branch foi criada, o Git só move o ponteiro. Sem commit extra.
- **Three-way merge:** se as duas andaram, o Git cria um **commit de merge** com dois pais.

```bash
git merge --no-ff feature/login   # força commit de merge (preserva a "bolha" da feature)
git merge --squash feature/login  # junta tudo em UMA alteração para você commitar
git merge --abort                 # desiste do merge em andamento
```

### 3.3 Resolvendo conflitos

Conflito acontece quando as duas branches mudaram **a mesma parte** do mesmo arquivo. O Git marca o arquivo assim:

```
<<<<<<< HEAD
const preco = 10;        // sua versão (branch atual)
=======
const preco = 12;        // versão que está chegando
>>>>>>> feature/preco
```

Passo a passo:

1. `git status` → mostra os arquivos em conflito ("both modified").
2. Abra o arquivo, escolha/combine o conteúdo e **apague os marcadores** `<<<<<<<`, `=======`, `>>>>>>>`.
3. `git add arquivo`
4. `git commit` (no merge) ou `git rebase --continue` (no rebase).

Atalhos:

```bash
git checkout --ours arquivo     # fica com a sua versão
git checkout --theirs arquivo   # fica com a versão que chega
git mergetool                   # abre ferramenta visual
```

> No VS Code, os botões "Accept Current / Incoming / Both" facilitam muito.

### 3.4 Pull Requests no GitHub

Fluxo típico de colaboração:

1. Crie uma branch: `git switch -c feature/x`
2. Faça commits e `git push -u origin feature/x`
3. No GitHub, abra um **Pull Request** (PR) de `feature/x` → `main`.
4. Revisores comentam, pedem mudanças; você faz novos commits na mesma branch (o PR atualiza sozinho).
5. Merge pelo GitHub: **Merge commit**, **Squash and merge** (1 commit limpo) ou **Rebase and merge**.
6. Apague a branch e atualize sua `main` local: `git switch main && git pull`.

**Fork:** para contribuir com projeto de outra pessoa, você faz um *fork* (cópia na sua conta), clona, cria branch, faz push para o seu fork e abre o PR para o original. Mantenha o fork atualizado:

```bash
git remote add upstream git@github.com:dono/projeto.git
git fetch upstream
git switch main
git merge upstream/main
```

---

## Nível 4 — Desfazendo coisas

| Situação | Comando |
|---|---|
| Descartar mudanças de um arquivo (não staged) | `git restore arquivo` |
| Tirar arquivo do staging (mantém a mudança) | `git restore --staged arquivo` |
| Corrigir a mensagem / adicionar algo ao último commit | `git commit --amend` |
| Desfazer último commit, mantendo as mudanças staged | `git reset --soft HEAD~1` |
| Desfazer último commit, mantendo mudanças no disco | `git reset HEAD~1` (`--mixed`, padrão) |
| Desfazer último commit e **jogar fora** as mudanças | `git reset --hard HEAD~1` ⚠️ |
| Desfazer um commit **já enviado** (seguro) | `git revert <hash>` |
| Voltar um arquivo para versão de um commit | `git restore --source <hash> arquivo` |
| Apagar arquivos não rastreados | `git clean -n` (simula) → `git clean -fd` ⚠️ |

**reset vs revert — regra de ouro:**

- `reset` **reescreve** o histórico → use só em commits que **ainda não foram enviados**.
- `revert` cria um **novo commit** que desfaz o anterior → seguro para histórico público.

```bash
git commit --amend -m "nova mensagem"
git commit --amend --no-edit          # adiciona o que está staged ao último commit
```

> Se você reescreveu algo já enviado (amend, reset, rebase), o push precisa de força. Use sempre
> `git push --force-with-lease` — ele recusa se alguém enviou algo que você não tem.

---

## Nível 5 — Intermediário

### 5.1 stash

Guarda mudanças temporariamente para trocar de contexto sem commitar.

```bash
git stash                       # guarda (arquivos rastreados)
git stash -u                    # inclui arquivos novos (untracked)
git stash push -m "wip login"   # com nome
git stash list                  # lista
git stash pop                   # aplica o último e remove da lista
git stash apply stash@{1}       # aplica um específico e mantém na lista
git stash drop stash@{0}        # apaga um
git stash clear                 # apaga todos
git stash branch nova-branch    # cria branch a partir do stash
```

### 5.2 rebase

Rebase "re-aplica" seus commits em cima de outra base, gerando histórico **linear**.

```
Antes:              A---B---C  main
                         \
                          D---E  feature

git switch feature
git rebase main

Depois:             A---B---C  main
                             \
                              D'---E'  feature
```

```bash
git rebase main
# em caso de conflito: resolve → git add → git rebase --continue
git rebase --skip     # pula o commit atual
git rebase --abort    # cancela tudo
```

**Merge vs Rebase:**

- **Merge:** preserva a história exata, mas cria commits de merge (histórico "trançado").
- **Rebase:** histórico limpo e linear, mas reescreve commits.

> ⚠️ **Regra de ouro:** nunca faça rebase de commits que outras pessoas já baixaram (branches compartilhadas como `main`).

### 5.3 cherry-pick

Copia um commit específico de outra branch para a atual.

```bash
git cherry-pick <hash>
git cherry-pick <hash1> <hash2>
git cherry-pick A..B           # intervalo (exclui A)
git cherry-pick -n <hash>      # aplica sem commitar
```

Uso típico: levar um *hotfix* da `main` para uma branch de release.

### 5.4 tags e releases

Tags marcam versões (ex.: `v1.2.0`).

```bash
git tag                               # lista
git tag v1.0.0                        # tag leve
git tag -a v1.0.0 -m "Versão 1.0.0"   # tag anotada (recomendada)
git tag -a v0.9.0 <hash>              # tag em commit antigo
git push origin v1.0.0                # envia uma tag
git push --tags                       # envia todas
git tag -d v1.0.0                     # apaga local
git push origin --delete v1.0.0       # apaga remota
```

**Versionamento semântico (SemVer):** `MAJOR.MINOR.PATCH`
- `MAJOR` → mudança que quebra compatibilidade
- `MINOR` → nova funcionalidade compatível
- `PATCH` → correção de bug

No GitHub, uma **Release** é uma tag com notas e arquivos anexados (Releases → Draft a new release).

### 5.5 Commits semânticos (Conventional Commits)

Formato: `tipo(escopo opcional): descrição`

| Tipo | Quando usar |
|---|---|
| `feat` | nova funcionalidade |
| `fix` | correção de bug |
| `docs` | só documentação |
| `style` | formatação, sem mudar lógica |
| `refactor` | refatoração sem mudar comportamento |
| `perf` | melhoria de performance |
| `test` | testes |
| `build` | sistema de build / dependências |
| `ci` | configuração de CI |
| `chore` | tarefas gerais |

```
feat(auth): adiciona login com Google
fix(api): corrige timeout na rota /users
docs: atualiza instruções de instalação

feat!: remove suporte à API v1          ← "!" = breaking change

BREAKING CHANGE: clientes devem migrar para /v2   ← também no rodapé
```

Boas práticas:
- Commits **pequenos e atômicos** (uma ideia por commit).
- Faça commit de código que funciona.
- Nunca commite segredos (`.env`, chaves, senhas). Se aconteceu: **troque a credencial imediatamente** — apagar do histórico não basta.

---

## Nível 6 — Avançado

### 6.1 Rebase interativo

Reescreve uma sequência de commits: juntar, reordenar, renomear, apagar.

```bash
git rebase -i HEAD~4        # edita os 4 últimos commits
```

Abre algo assim:

```
pick a1b2c3 feat: cria formulário
pick d4e5f6 wip
pick 789abc corrige typo
pick def012 feat: validação do formulário
```

Troque a palavra no início de cada linha:

| Comando | Efeito |
|---|---|
| `pick` | mantém |
| `reword` (`r`) | mantém, mas edita a mensagem |
| `edit` (`e`) | para no commit para você alterá-lo |
| `squash` (`s`) | junta com o anterior e combina mensagens |
| `fixup` (`f`) | junta com o anterior e descarta esta mensagem |
| `drop` (`d`) | apaga o commit |

Reordenar as linhas reordena os commits.

**Fluxo com fixup automático:**

```bash
git commit --fixup <hash>          # cria "fixup! ..." apontando pro commit alvo
git rebase -i --autosquash main    # já organiza os fixups no lugar certo
```

### 6.2 reflog — a rede de segurança

O `reflog` registra **todo** movimento do HEAD (commits, resets, rebases, checkouts), mesmo os que sumiram do `git log`. Quase nada se perde de verdade no Git.

```bash
git reflog
# a1b2c3 HEAD@{0}: reset: moving to HEAD~3
# f9e8d7 HEAD@{1}: commit: feat: algo importante   ← o commit "perdido"

git reset --hard f9e8d7          # volta para lá
git branch resgate f9e8d7        # ou cria uma branch apontando pro commit
```

Também recupera branches apagadas por engano.

### 6.3 bisect — caçando bugs

Busca binária no histórico para achar **qual commit introduziu um bug**.

```bash
git bisect start
git bisect bad                 # versão atual tem o bug
git bisect good v1.2.0         # esta versão funcionava
# O Git faz checkout no meio. Teste e responda:
git bisect good    # ou
git bisect bad
# ... repete até ele dizer "<hash> is the first bad commit"
git bisect reset               # volta ao normal

# Automático com um script de teste (exit 0 = bom, ≠0 = ruim)
git bisect run npm test
```

### 6.4 Fluxos de trabalho

**GitHub Flow** (simples, ideal para deploy contínuo)
- `main` sempre pronta para produção.
- Toda mudança: branch → PR → revisão → merge → deploy.

**Git Flow** (releases planejadas)
- `main` (produção) e `develop` (integração).
- `feature/*` saem de `develop`; `release/*` preparam versão; `hotfix/*` saem de `main`.
- Mais burocrático; útil para software com versões (apps, bibliotecas).

**Trunk-Based Development**
- Todos integram na `main` (trunk) com frequência (branches de vida curtíssima).
- Usa *feature flags* para esconder funcionalidade incompleta. Exige boa suíte de testes/CI.

### 6.5 Hooks

Scripts executados automaticamente em eventos do Git, ficam em `.git/hooks/`.

| Hook | Quando roda | Uso comum |
|---|---|---|
| `pre-commit` | antes de criar o commit | lint, formatação |
| `commit-msg` | ao validar a mensagem | exigir Conventional Commits |
| `pre-push` | antes do push | rodar testes |

Exemplo `.git/hooks/pre-commit` (torne executável com `chmod +x`):

```bash
#!/bin/sh
npm run lint || exit 1
```

Como `.git/hooks` não é versionado, em equipes usa-se ferramentas como **Husky** + **lint-staged** (Node), **pre-commit** (Python) ou `git config core.hooksPath .githooks`.

### 6.6 worktree, submodules, blame, aliases

**worktree** — várias branches abertas ao mesmo tempo em pastas diferentes, sem stash:

```bash
git worktree add ../projeto-hotfix hotfix/urgente
git worktree list
git worktree remove ../projeto-hotfix
```

**submodules** — um repositório dentro de outro:

```bash
git submodule add git@github.com:org/lib.git libs/lib
git clone --recurse-submodules <url>
git submodule update --init --recursive
```

**blame** — quem alterou cada linha:

```bash
git blame arquivo.js
git blame -L 10,30 arquivo.js     # só as linhas 10–30
git log -L 10,30:arquivo.js       # histórico dessas linhas
```

**Aliases** — atalhos:

```bash
git config --global alias.st "status -s"
git config --global alias.lg "log --oneline --graph --all --decorate"
git config --global alias.undo "reset --soft HEAD~1"
# uso: git lg
```

**Outros úteis:**

```bash
git shortlog -sn                  # ranking de commits por autor
git grep "TODO"                   # busca no código versionado
git describe --tags               # versão mais próxima (ex.: v1.2.0-5-gabc123)
git gc                            # compacta o repositório
git sparse-checkout set pasta/    # baixa só parte de um repo gigante
git clone --depth 1 <url>         # clone raso (só o último commit)
```

### 6.7 GitHub Actions (CI/CD)

Automatiza tarefas a cada push/PR. Arquivo em `.github/workflows/ci.yml`:

```yaml
name: CI

on:
  push:
    branches: [main]
  pull_request:

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: 20
          cache: npm
      - run: npm ci
      - run: npm test
```

Conceitos:
- **workflow** → arquivo YAML; **job** → conjunto de passos em uma máquina; **step** → um comando ou *action*.
- **Secrets** (Settings → Secrets and variables → Actions) para tokens: `${{ secrets.MEU_TOKEN }}`.
- **Branch protection** (Settings → Branches): exigir PR, revisão e CI verde antes do merge na `main`.

### 6.8 GitHub CLI (gh)

```bash
gh auth login
gh repo create meu-repo --public --source=. --push
gh repo clone usuario/repo
gh pr create --fill
gh pr list
gh pr checkout 42
gh pr view --web
gh pr merge 42 --squash
gh issue create --title "Bug no login"
gh issue list
gh run list            # execuções do Actions
gh run watch
```

---

## Cheat sheet final

```bash
# Configuração
git config --global user.name "Nome" && git config --global user.email "email"

# Início
git init | git clone <url>

# Dia a dia
git status | git add . | git commit -m "msg" | git push | git pull

# Branches
git switch -c nova | git switch main | git merge nova | git branch -d nova

# Histórico
git log --oneline --graph --all | git diff | git show <hash>

# Desfazer
git restore arquivo | git restore --staged arquivo | git commit --amend
git reset --soft HEAD~1 | git revert <hash>

# Intermediário
git stash / pop | git rebase main | git cherry-pick <hash> | git tag -a v1.0.0

# Avançado
git rebase -i HEAD~n | git reflog | git bisect | git worktree | git push --force-with-lease
```
