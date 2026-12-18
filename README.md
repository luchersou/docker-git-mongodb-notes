# 📝 Manuais de Estudo — Git, Docker e MongoDB

Este repositório reúne três manuais práticos, **do básico ao avançado**, escritos em português e organizados em níveis progressivos.

## 📂 Manuais

### 🌿 [Git e GitHub](./Git%20e%20GitHub/README.md)
- Fundamentos: as três áreas, ciclo `add` → `commit`, histórico e `.gitignore`
- Remotos: SSH, `clone`, `push`, `pull`, `fetch`
- Branches, merge, conflitos e Pull Requests
- Desfazendo coisas: `restore`, `reset`, `revert`, `amend`
- Intermediário: `stash`, `rebase`, `cherry-pick`, tags e commits semânticos
- Avançado: rebase interativo, `reflog`, `bisect`, fluxos de trabalho, hooks, GitHub Actions e GitHub CLI

### 🐳 [Docker](./Docker/README.md)
- Fundamentos: contêiner × VM, imagens, contêineres e registries
- `docker run` e gerenciamento de contêineres e imagens
- Dockerfile, camadas, cache, `.dockerignore`, `CMD` × `ENTRYPOINT`
- Volumes e redes
- Docker Compose (exemplo completo com API + MongoDB, ambiente de dev com hot reload)
- Avançado: multi-stage builds, otimização, segurança, healthchecks, registries, buildx, debug, CI/CD e orquestração

### 🍃 [MongoDB](./MongoDB/README.md)
- Fundamentos: documentos, BSON, SQL × MongoDB e instalação
- CRUD completo
- Operadores de consulta e de atualização (incluindo arrays e operadores posicionais)
- Índices, `explain()` e regra ESR
- Aggregation Pipeline (`$group`, `$lookup`, `$facet`, `$setWindowFields`...)
- Modelagem de dados e padrões de schema
- Avançado: validação, transações, replica sets, sharding, segurança, backup, change streams e uso com Node.js

## 🚀 Como usar

- Leia os manuais direto no GitHub: cada pasta tem um `README.md` com índice clicável.
- Siga os níveis em ordem; cada um assume o anterior.
- Ou clone o repositório:

```bash
git clone https://github.com/luchersou/docker-git-mongodb-notes.git
```
