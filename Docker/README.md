# 🐳 Manual de Docker — do Básico ao Avançado

> Guia prático e progressivo. Cada nível assume que você já domina o anterior.

## Índice

- [Nível 1 — Fundamentos](#nível-1--fundamentos)
  - [1.1 O problema que o Docker resolve](#11-o-problema-que-o-docker-resolve)
  - [1.2 Contêiner x Máquina Virtual](#12-contêiner-x-máquina-virtual)
  - [1.3 Conceitos-chave](#13-conceitos-chave)
  - [1.4 Instalação](#14-instalação)
- [Nível 2 — Imagens e contêineres na prática](#nível-2--imagens-e-contêineres-na-prática)
  - [2.1 Primeiros comandos](#21-primeiros-comandos)
  - [2.2 docker run em detalhes](#22-docker-run-em-detalhes)
  - [2.3 Gerenciando contêineres](#23-gerenciando-contêineres)
  - [2.4 Gerenciando imagens](#24-gerenciando-imagens)
- [Nível 3 — Dockerfile: criando suas imagens](#nível-3--dockerfile-criando-suas-imagens)
  - [3.1 Instruções principais](#31-instruções-principais)
  - [3.2 Exemplo: API Node.js](#32-exemplo-api-nodejs)
  - [3.3 Camadas e cache](#33-camadas-e-cache)
  - [3.4 .dockerignore](#34-dockerignore)
  - [3.5 CMD x ENTRYPOINT](#35-cmd-x-entrypoint)
- [Nível 4 — Volumes e redes](#nível-4--volumes-e-redes)
  - [4.1 Persistência de dados](#41-persistência-de-dados)
  - [4.2 Redes](#42-redes)
- [Nível 5 — Docker Compose](#nível-5--docker-compose)
  - [5.1 Estrutura do compose.yaml](#51-estrutura-do-composeyaml)
  - [5.2 Exemplo completo: API + MongoDB + Mongo Express](#52-exemplo-completo-api--mongodb--mongo-express)
  - [5.3 Comandos do Compose](#53-comandos-do-compose)
  - [5.4 Ambiente de desenvolvimento com hot reload](#54-ambiente-de-desenvolvimento-com-hot-reload)
- [Nível 6 — Avançado](#nível-6--avançado)
  - [6.1 Multi-stage builds](#61-multi-stage-builds)
  - [6.2 Otimização de imagens](#62-otimização-de-imagens)
  - [6.3 Segurança](#63-segurança)
  - [6.4 Healthchecks, restart e limites de recursos](#64-healthchecks-restart-e-limites-de-recursos)
  - [6.5 Registries: publicando imagens](#65-registries-publicando-imagens)
  - [6.6 BuildKit, buildx e multiplataforma](#66-buildkit-buildx-e-multiplataforma)
  - [6.7 Debug e troubleshooting](#67-debug-e-troubleshooting)
  - [6.8 Docker em CI/CD](#68-docker-em-cicd)
  - [6.9 Orquestração: Swarm e Kubernetes](#69-orquestração-swarm-e-kubernetes)
- [Cheat sheet final](#cheat-sheet-final)

---

## Nível 1 — Fundamentos

### 1.1 O problema que o Docker resolve

"Na minha máquina funciona." Versões diferentes de Node, Python, banco de dados e bibliotecas entre os computadores dos desenvolvedores e o servidor geram bugs difíceis de reproduzir.

O Docker empacota **a aplicação + tudo de que ela precisa** (runtime, bibliotecas, configurações) em uma unidade padronizada que roda igual em qualquer lugar que tenha Docker.

### 1.2 Contêiner x Máquina Virtual

```
     Máquina Virtual                      Contêiner
┌─────────┬─────────┐            ┌─────────┬─────────┐
│  App A  │  App B  │            │  App A  │  App B  │
│  Libs   │  Libs   │            │  Libs   │  Libs   │
│ SO conv.│ SO conv.│            ├─────────┴─────────┤
├─────────┴─────────┤            │   Docker Engine   │
│    Hypervisor     │            ├───────────────────┤
├───────────────────┤            │  SO do host (kernel)
│     Hardware      │            │     Hardware      │
└───────────────────┘            └───────────────────┘
```

| | VM | Contêiner |
|---|---|---|
| Isolamento | SO completo por VM | Compartilha o kernel do host |
| Tamanho | GBs | MBs |
| Inicialização | minutos | segundos ou menos |
| Uso de recursos | alto | baixo |

> No Windows e macOS, o Docker Desktop roda uma VM Linux leve (WSL2 no Windows) e os contêineres rodam dentro dela.

### 1.3 Conceitos-chave

- **Imagem:** modelo **somente leitura** com o sistema de arquivos e a configuração da aplicação. É como uma *classe*.
- **Contêiner:** uma **instância em execução** de uma imagem, com uma camada gravável por cima. É como um *objeto*.
- **Dockerfile:** receita de texto para construir uma imagem.
- **Registry:** repositório de imagens (Docker Hub, GitHub Container Registry, AWS ECR...).
- **Volume:** armazenamento persistente que sobrevive à remoção do contêiner.
- **Network:** rede virtual para contêineres conversarem entre si.
- **Docker Compose:** ferramenta para definir e subir **vários contêineres** com um arquivo YAML.

Nome de imagem: `registry/usuario/nome:tag` → ex.: `docker.io/library/node:20-alpine`. Sem tag = `latest`.

### 1.4 Instalação

- **Windows/macOS:** instale o **Docker Desktop** (no Windows, habilite o WSL2).
- **Linux:** instale o Docker Engine pelo guia oficial (<https://docs.docker.com/engine/install/>) e adicione seu usuário ao grupo `docker`:

```bash
sudo usermod -aG docker $USER    # depois faça logout/login
```

Teste:

```bash
docker --version
docker run hello-world
```

---

## Nível 2 — Imagens e contêineres na prática

### 2.1 Primeiros comandos

```bash
docker pull nginx                  # baixa a imagem
docker images                      # lista imagens locais
docker run -d -p 8080:80 nginx     # sobe o nginx → abra http://localhost:8080
docker ps                          # contêineres rodando
docker ps -a                       # todos, inclusive parados
docker stop <id|nome>              # para
docker rm <id|nome>                # remove
```

### 2.2 docker run em detalhes

```bash
docker run [opções] imagem [comando]
```

| Opção | Significado |
|---|---|
| `-d` | *detached*: roda em segundo plano |
| `-it` | interativo com terminal (para shells) |
| `--name meu-app` | dá um nome ao contêiner |
| `-p 8080:80` | publica porta `HOST:CONTÊINER` |
| `-e CHAVE=valor` | variável de ambiente |
| `--env-file .env` | variáveis a partir de arquivo |
| `-v volume:/caminho` | monta volume |
| `-v $(pwd):/app` | monta pasta do host (bind mount) |
| `--network minha-rede` | conecta a uma rede |
| `--rm` | remove o contêiner automaticamente ao parar |
| `--restart unless-stopped` | política de reinício |
| `-w /app` | diretório de trabalho |

Exemplos:

```bash
# Shell interativo em um Ubuntu descartável
docker run -it --rm ubuntu bash

# MongoDB com usuário/senha e dados persistidos
docker run -d --name mongo \
  -p 27017:27017 \
  -e MONGO_INITDB_ROOT_USERNAME=admin \
  -e MONGO_INITDB_ROOT_PASSWORD=secret \
  -v mongo-data:/data/db \
  mongo:7

# Executar um script Python da pasta atual sem instalar Python
docker run --rm -v "$(pwd)":/app -w /app python:3.12 python script.py
```

> No PowerShell use `${PWD}` em vez de `$(pwd)`.

### 2.3 Gerenciando contêineres

```bash
docker start meu-app             # inicia um parado
docker restart meu-app
docker stop meu-app              # para com SIGTERM (graceful)
docker kill meu-app              # para na hora (SIGKILL)
docker rm -f meu-app             # para e remove

docker logs meu-app              # logs
docker logs -f --tail 100 meu-app   # segue os logs, últimas 100 linhas

docker exec -it meu-app sh       # abre um shell dentro do contêiner em execução
docker exec meu-app ls /app      # roda um comando

docker inspect meu-app           # JSON com todos os detalhes
docker stats                     # uso de CPU/memória em tempo real
docker top meu-app               # processos
docker cp meu-app:/app/log.txt . # copia arquivo do contêiner para o host
docker cp arquivo.txt meu-app:/tmp/

docker container prune           # remove todos os parados
```

Ciclo de vida: `created → running → paused → stopped (exited) → removed`.

### 2.4 Gerenciando imagens

```bash
docker images                    # ou: docker image ls
docker pull node:20-alpine
docker rmi node:20-alpine        # remove imagem
docker image prune               # remove imagens "dangling" (sem tag)
docker image prune -a            # remove todas as não usadas
docker history nginx             # camadas da imagem
docker tag meu-app:1.0 usuario/meu-app:1.0

docker system df                 # espaço usado pelo Docker
docker system prune -a --volumes # ⚠️ limpa TUDO que não está em uso
```

**Escolhendo tags:** prefira versões fixas (`node:20.11-alpine`) em vez de `latest` para builds reproduzíveis. Variantes comuns:
- `alpine` → muito pequena (usa musl libc)
- `slim` → Debian enxuto
- sem sufixo → Debian completo (maior, mais ferramentas)

---

## Nível 3 — Dockerfile: criando suas imagens

### 3.1 Instruções principais

| Instrução | Função |
|---|---|
| `FROM imagem:tag` | imagem base (sempre a primeira) |
| `WORKDIR /app` | define (e cria) o diretório de trabalho |
| `COPY origem destino` | copia arquivos do contexto de build para a imagem |
| `ADD` | como COPY, mas aceita URLs e extrai `.tar` — prefira `COPY` |
| `RUN comando` | executa durante o **build** (instalar pacotes etc.) |
| `ENV CHAVE=valor` | variável de ambiente (build e execução) |
| `ARG CHAVE=valor` | variável só do **build** (`--build-arg`) |
| `EXPOSE 3000` | documenta a porta usada (não publica!) |
| `USER node` | usuário que executa os próximos comandos |
| `VOLUME /data` | declara ponto de montagem |
| `CMD [...]` | comando padrão ao iniciar o contêiner |
| `ENTRYPOINT [...]` | executável principal do contêiner |
| `HEALTHCHECK` | verificação de saúde |
| `LABEL` | metadados |

### 3.2 Exemplo: API Node.js

```dockerfile
FROM node:20-alpine

WORKDIR /app

# 1) Copia só os manifestos primeiro (aproveita cache)
COPY package*.json ./
RUN npm ci --omit=dev

# 2) Depois o código
COPY . .

ENV NODE_ENV=production
EXPOSE 3000

USER node
CMD ["node", "src/server.js"]
```

```bash
docker build -t minha-api:1.0 .        # "." = contexto de build
docker run -d -p 3000:3000 --name api minha-api:1.0
```

Opções úteis de build:

```bash
docker build -t app -f docker/Dockerfile.prod .   # outro Dockerfile
docker build --build-arg VERSION=1.2 -t app .
docker build --no-cache -t app .                  # ignora o cache
```

### 3.3 Camadas e cache

Cada instrução (`RUN`, `COPY`, `ADD`) gera uma **camada**. O Docker reaproveita camadas que não mudaram. Quando uma camada muda, **todas as seguintes** são refeitas.

Por isso a ordem importa: **o que muda menos vai primeiro.**

```dockerfile
# ❌ Ruim: qualquer alteração no código reinstala as dependências
COPY . .
RUN npm install

# ✅ Bom: dependências só reinstalam se package.json mudar
COPY package*.json ./
RUN npm ci
COPY . .
```

Junte comandos relacionados em um único `RUN` e limpe na mesma camada:

```dockerfile
RUN apt-get update \
 && apt-get install -y --no-install-recommends curl \
 && rm -rf /var/lib/apt/lists/*
```

### 3.4 .dockerignore

Evita mandar lixo (e segredos) para o contexto de build — builds mais rápidos e imagens menores:

```
node_modules
npm-debug.log
.git
.gitignore
.env
*.md
dist
coverage
Dockerfile
docker-compose*.yml
```

### 3.5 CMD x ENTRYPOINT

- `CMD` → comando padrão, **substituído** se você passar outro no `docker run`.
- `ENTRYPOINT` → executável fixo; o que vier no `docker run` (ou no `CMD`) vira **argumento**.

```dockerfile
ENTRYPOINT ["python", "app.py"]
CMD ["--port", "8000"]
# docker run img                 → python app.py --port 8000
# docker run img --port 9000     → python app.py --port 9000
```

Use sempre a **forma exec** (JSON, `["a","b"]`) em vez da forma shell (`CMD node app.js`): assim o processo vira o PID 1 e recebe sinais como `SIGTERM` corretamente (desligamento gracioso).

---

## Nível 4 — Volumes e redes

### 4.1 Persistência de dados

O sistema de arquivos do contêiner é **efêmero**: removeu o contêiner, perdeu os dados. Para persistir:

| Tipo | Sintaxe | Uso |
|---|---|---|
| **Volume nomeado** | `-v meu-volume:/data` | dados de bancos; gerenciado pelo Docker (recomendado) |
| **Bind mount** | `-v /caminho/host:/app` | desenvolvimento: editar código no host e refletir no contêiner |
| **tmpfs** | `--tmpfs /tmp` | dados temporários em memória |

```bash
docker volume create mongo-data
docker volume ls
docker volume inspect mongo-data
docker volume rm mongo-data
docker volume prune                 # remove volumes não usados ⚠️

# Sintaxe mais explícita com --mount
docker run -d --mount type=volume,source=mongo-data,target=/data/db mongo:7
docker run -d --mount type=bind,source="$(pwd)",target=/app,readonly nginx
```

**Backup de um volume:**

```bash
docker run --rm -v mongo-data:/data -v "$(pwd)":/backup alpine \
  tar czf /backup/mongo-backup.tar.gz -C /data .
```

### 4.2 Redes

Drivers principais:

| Driver | Descrição |
|---|---|
| `bridge` | padrão; rede privada no host |
| `host` | usa a rede do host diretamente (Linux) |
| `none` | sem rede |
| `overlay` | rede entre vários hosts (Swarm) |

**Ponto mais importante:** em uma rede **bridge criada por você**, os contêineres se encontram **pelo nome** (DNS interno). Na bridge padrão isso não funciona.

```bash
docker network create minha-rede

docker run -d --name mongo --network minha-rede mongo:7
docker run -d --name api --network minha-rede -p 3000:3000 \
  -e MONGO_URL=mongodb://mongo:27017/app minha-api
#                       ^^^^^ nome do contêiner vira hostname

docker network ls
docker network inspect minha-rede
docker network connect minha-rede outro-container
docker network disconnect minha-rede outro-container
```

Lembre: `-p` só é necessário para acessar **do host**. Contêineres na mesma rede se falam pela porta interna, sem publicar nada.

> De dentro do contêiner, para acessar um serviço rodando no seu computador, use `host.docker.internal` (Docker Desktop).

---

## Nível 5 — Docker Compose

Em vez de vários `docker run` gigantes, você descreve tudo em um arquivo `compose.yaml` (ou `docker-compose.yml`) e sobe com um comando. O Compose cria automaticamente uma rede para o projeto, onde cada **serviço** é acessível pelo nome.

### 5.1 Estrutura do compose.yaml

```yaml
services:          # contêineres
  nome-servico:
    image: ...     # ou build: .
    ports: [...]
    environment: ...
    volumes: [...]
    depends_on: [...]

volumes:           # volumes nomeados
networks:          # redes (opcional)
```

### 5.2 Exemplo completo: API + MongoDB + Mongo Express

```yaml
services:
  api:
    build: .
    container_name: api
    ports:
      - "3000:3000"
    environment:
      MONGO_URL: mongodb://admin:secret@mongo:27017/app?authSource=admin
      NODE_ENV: production
    depends_on:
      mongo:
        condition: service_healthy
    restart: unless-stopped

  mongo:
    image: mongo:7
    environment:
      MONGO_INITDB_ROOT_USERNAME: admin
      MONGO_INITDB_ROOT_PASSWORD: secret
    volumes:
      - mongo-data:/data/db
      - ./init:/docker-entrypoint-initdb.d:ro   # scripts .js de inicialização
    healthcheck:
      test: ["CMD", "mongosh", "--quiet", "--eval", "db.adminCommand('ping')"]
      interval: 10s
      timeout: 5s
      retries: 5

  mongo-express:
    image: mongo-express
    ports:
      - "8081:8081"
    environment:
      ME_CONFIG_MONGODB_URL: mongodb://admin:secret@mongo:27017/
      ME_CONFIG_BASICAUTH: "false"
    depends_on:
      - mongo

volumes:
  mongo-data:
```

**Variáveis com arquivo `.env`:** o Compose lê automaticamente um `.env` na mesma pasta.

```env
# .env
MONGO_USER=admin
MONGO_PASS=secret
```

```yaml
environment:
  MONGO_INITDB_ROOT_USERNAME: ${MONGO_USER}
  MONGO_INITDB_ROOT_PASSWORD: ${MONGO_PASS}
# ou carregar o arquivo inteiro no contêiner:
env_file:
  - .env
```

### 5.3 Comandos do Compose

```bash
docker compose up               # sobe tudo (logs no terminal)
docker compose up -d            # em segundo plano
docker compose up -d --build    # reconstrói imagens antes
docker compose down             # para e remove contêineres e rede
docker compose down -v          # ...e também os volumes ⚠️
docker compose ps
docker compose logs -f api
docker compose exec api sh
docker compose run --rm api npm test   # contêiner avulso de um serviço
docker compose restart api
docker compose build
docker compose pull
docker compose config           # mostra o arquivo final resolvido (ótimo p/ debug)
docker compose up -d --scale api=3     # múltiplas réplicas (sem container_name/porta fixa)
```

> `docker compose` (com espaço) é a versão atual (v2). `docker-compose` (com hífen) é a antiga.

### 5.4 Ambiente de desenvolvimento com hot reload

```yaml
# compose.override.yaml — aplicado automaticamente junto com compose.yaml
services:
  api:
    build:
      context: .
      target: dev            # estágio "dev" de um multi-stage build
    command: npm run dev
    volumes:
      - .:/app               # código do host dentro do contêiner
      - /app/node_modules    # preserva node_modules do contêiner
    environment:
      NODE_ENV: development
```

Alternativa moderna — **Compose Watch**:

```yaml
services:
  api:
    build: .
    develop:
      watch:
        - action: sync
          path: ./src
          target: /app/src
        - action: rebuild
          path: package.json
```

```bash
docker compose watch
```

Vários arquivos / perfis:

```bash
docker compose -f compose.yaml -f compose.prod.yaml up -d
```

```yaml
services:
  debug-tools:
    image: busybox
    profiles: ["debug"]     # só sobe com: docker compose --profile debug up
```

---

## Nível 6 — Avançado

### 6.1 Multi-stage builds

Use uma imagem "pesada" para compilar e copie só o resultado para uma imagem final enxuta.

**Node.js (TypeScript):**

```dockerfile
# ---- base ----
FROM node:20-alpine AS base
WORKDIR /app
COPY package*.json ./

# ---- dev ----
FROM base AS dev
RUN npm ci
COPY . .
CMD ["npm", "run", "dev"]

# ---- build ----
FROM base AS build
RUN npm ci
COPY . .
RUN npm run build

# ---- produção ----
FROM node:20-alpine AS prod
WORKDIR /app
ENV NODE_ENV=production
COPY package*.json ./
RUN npm ci --omit=dev && npm cache clean --force
COPY --from=build /app/dist ./dist
USER node
EXPOSE 3000
CMD ["node", "dist/server.js"]
```

```bash
docker build --target dev -t app:dev .
docker build --target prod -t app:prod .
```

**Go (imagem final de poucos MB):**

```dockerfile
FROM golang:1.22 AS build
WORKDIR /src
COPY . .
RUN CGO_ENABLED=0 go build -o /app

FROM gcr.io/distroless/static
COPY --from=build /app /app
ENTRYPOINT ["/app"]
```

### 6.2 Otimização de imagens

- Use bases pequenas: `alpine`, `slim` ou `distroless`.
- Multi-stage para não levar compiladores e dependências de dev.
- Ordene as instruções para maximizar o cache.
- Junte `RUN`s e limpe caches na mesma camada.
- Use `.dockerignore`.
- Fixe versões (`node:20.11.1-alpine` ou até por digest `@sha256:...`).
- Use cache mounts do BuildKit para gerenciadores de pacote:

```dockerfile
# syntax=docker/dockerfile:1
RUN --mount=type=cache,target=/root/.npm npm ci
RUN --mount=type=cache,target=/root/.cache/pip pip install -r requirements.txt
```

Inspecione tamanho e camadas com `docker history` ou a ferramenta **dive**.

### 6.3 Segurança

- **Não rode como root:** use `USER` (a imagem `node` já tem o usuário `node`).

```dockerfile
RUN addgroup -S app && adduser -S app -G app
USER app
```

- **Nunca coloque segredos** no Dockerfile (`ENV SENHA=...`) nem os copie para a imagem — ficam gravados nas camadas. Use variáveis em tempo de execução, *secrets* do Compose/Swarm/Kubernetes, ou secrets de build:

```dockerfile
RUN --mount=type=secret,id=npmrc,target=/root/.npmrc npm ci
```

```bash
docker build --secret id=npmrc,src=$HOME/.npmrc -t app .
```

- **Escaneie vulnerabilidades:** `docker scout cves minha-imagem` ou **Trivy** (`trivy image minha-imagem`).
- Use imagens oficiais/verificadas e mínimas.
- Restrinja o contêiner em produção:

```bash
docker run --read-only --cap-drop ALL --security-opt no-new-privileges minha-imagem
```

- Não exponha o socket do Docker (`/var/run/docker.sock`) a contêineres sem necessidade — equivale a dar root no host.

### 6.4 Healthchecks, restart e limites de recursos

```dockerfile
HEALTHCHECK --interval=30s --timeout=3s --retries=3 \
  CMD wget -qO- http://localhost:3000/health || exit 1
```

Políticas de reinício: `no` (padrão), `on-failure[:N]`, `always`, `unless-stopped`.

Limites:

```bash
docker run -d --memory=512m --cpus=1.5 minha-api
```

```yaml
services:
  api:
    deploy:
      resources:
        limits:
          cpus: "1.5"
          memory: 512M
```

### 6.5 Registries: publicando imagens

```bash
# Docker Hub
docker login
docker tag minha-api:1.0 usuario/minha-api:1.0
docker push usuario/minha-api:1.0

# GitHub Container Registry
echo $GITHUB_TOKEN | docker login ghcr.io -u usuario --password-stdin
docker tag minha-api:1.0 ghcr.io/usuario/minha-api:1.0
docker push ghcr.io/usuario/minha-api:1.0
```

Boas práticas de tag: versão semântica (`1.4.2`), hash do commit (`sha-abc123`) e opcionalmente `latest`.

Exportar/importar sem registry:

```bash
docker save -o app.tar minha-api:1.0
docker load -i app.tar
```

### 6.6 BuildKit, buildx e multiplataforma

BuildKit é o motor de build padrão atual (paralelismo, cache mounts, secrets). O `buildx` permite gerar imagens para várias arquiteturas (ex.: servidor x86 e Mac/Raspberry ARM):

```bash
docker buildx create --use
docker buildx build --platform linux/amd64,linux/arm64 \
  -t usuario/minha-api:1.0 --push .
```

### 6.7 Debug e troubleshooting

| Sintoma | O que verificar |
|---|---|
| Contêiner sai imediatamente | `docker logs <id>`; o processo principal precisa ficar em primeiro plano |
| "port is already allocated" | outra coisa usa a porta: troque `-p 8081:80` |
| API não conecta no banco | estão na mesma rede? usa o **nome do serviço** como host, não `localhost` |
| Mudança no código não aparece | rebuild: `docker compose up -d --build` |
| Permissão negada em volume | UID/GID do usuário do contêiner x dono dos arquivos |
| Disco cheio | `docker system df` e `docker system prune` |

Ferramentas:

```bash
docker logs -f api
docker exec -it api sh
docker inspect api --format '{{.State.Health.Status}}'
docker inspect api --format '{{json .NetworkSettings.Networks}}'
docker events                         # eventos do daemon em tempo real
docker run -it --entrypoint sh imagem # entra na imagem ignorando o entrypoint
docker debug api                      # shell de debug (Docker Desktop, mesmo em imagens sem shell)
```

> Dentro de um contêiner, `localhost` é **o próprio contêiner**, não o seu computador.

### 6.8 Docker em CI/CD

GitHub Actions — build e push para o GHCR a cada push na `main`:

```yaml
name: Docker

on:
  push:
    branches: [main]

jobs:
  build:
    runs-on: ubuntu-latest
    permissions:
      contents: read
      packages: write
    steps:
      - uses: actions/checkout@v4
      - uses: docker/setup-buildx-action@v3
      - uses: docker/login-action@v3
        with:
          registry: ghcr.io
          username: ${{ github.actor }}
          password: ${{ secrets.GITHUB_TOKEN }}
      - uses: docker/build-push-action@v6
        with:
          push: true
          tags: ghcr.io/${{ github.repository }}:latest,ghcr.io/${{ github.repository }}:${{ github.sha }}
          cache-from: type=gha
          cache-to: type=gha,mode=max
```

### 6.9 Orquestração: Swarm e Kubernetes

Quando você precisa rodar contêineres em **vários servidores**, com escalonamento, *rolling updates* e auto-recuperação, entra um orquestrador.

**Docker Swarm** (nativo, simples; reaproveita o formato do Compose):

```bash
docker swarm init
docker stack deploy -c compose.yaml minha-stack
docker service ls
docker service scale minha-stack_api=5
docker stack rm minha-stack
```

**Kubernetes** é o padrão de mercado. Conceitos equivalentes:

| Docker / Compose | Kubernetes |
|---|---|
| contêiner | Pod (1+ contêineres) |
| serviço com réplicas | Deployment |
| rede / nome do serviço | Service |
| volume | PersistentVolumeClaim |
| `.env` / secrets | ConfigMap / Secret |
| porta publicada | Service (NodePort/LoadBalancer) / Ingress |

Para estudar localmente: Kubernetes do Docker Desktop, **kind** ou **minikube**.

---

## Cheat sheet final

```bash
# Imagens
docker pull img:tag | docker images | docker rmi img | docker build -t nome:tag .

# Contêineres
docker run -d --name x -p 8080:80 -e K=v -v vol:/data img
docker ps -a | docker stop x | docker start x | docker rm -f x
docker logs -f x | docker exec -it x sh | docker inspect x | docker stats

# Volumes e redes
docker volume ls | docker volume create v | docker network create n

# Compose
docker compose up -d --build | docker compose down | docker compose logs -f
docker compose exec svc sh | docker compose ps | docker compose config

# Limpeza
docker system df | docker system prune -a

# Registry
docker login | docker tag img usuario/img:1.0 | docker push usuario/img:1.0
```
