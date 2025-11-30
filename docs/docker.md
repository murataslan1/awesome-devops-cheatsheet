# 🐳 Docker & BuildKit

[← Back to Main](../README.md)

## Table of Contents
- [BuildKit Fundamentals](#buildkit-fundamentals)
- [Secure Secret Injection](#secure-secret-injection)
- [SSH Agent Forwarding](#ssh-agent-forwarding)
- [Multi-Stage Builds](#multi-stage-builds)
- [Docker Compose](#docker-compose)
- [Anti-Patterns](#anti-patterns)
- [Cleanup Commands](#cleanup-commands)

---

## BuildKit Fundamentals

BuildKit is now the default Docker builder. It provides:
- Concurrent execution of independent build stages
- Intelligent caching
- Secure secret handling

```bash
# Enable BuildKit (now default in Docker 27.x)
export DOCKER_BUILDKIT=1

# Build with progress output
docker build --progress=plain -t myapp:1.0 .

# Multi-platform build
docker buildx build --platform linux/amd64,linux/arm64 -t myapp:1.0 --push .
```

---

## Secure Secret Injection

> ⚠️ **Never use `ARG` or `ENV` for secrets** - they persist in image layers!

### Mount-Type Secrets (Recommended)

Secrets are mounted only during the RUN instruction and leave no trace in the image.

**Dockerfile:**
```dockerfile
# syntax=docker/dockerfile:1
FROM alpine:3.20

# Secret is mounted at /run/secrets/aws_creds during this RUN only
RUN --mount=type=secret,id=aws_creds,env=AWS_SHARED_CREDENTIALS_FILE \
    aws s3 cp s3://config-bucket/app.json /app/config.json
```

**Build Command:**
```bash
docker build \
    --secret id=aws_creds,src=$HOME/.aws/credentials \
    -t myapp:secure .
```

### Environment Variable Secrets

```dockerfile
RUN --mount=type=secret,id=api_key \
    API_KEY=$(cat /run/secrets/api_key) ./configure.sh
```

```bash
echo "sk-12345" | docker build --secret id=api_key -t myapp .
```

---

## SSH Agent Forwarding

For building apps that depend on private Git repositories.

**Dockerfile:**
```dockerfile
# syntax=docker/dockerfile:1
FROM golang:1.22

# Forward SSH agent for private module access
RUN --mount=type=ssh \
    git clone git@github.com:company/private-module.git
```

**Build Command:**
```bash
# Ensure SSH agent is running with your key
eval $(ssh-agent) && ssh-add ~/.ssh/id_ed25519

# Build with SSH forwarding
docker build --ssh default -t myapp .
```

---

## Multi-Stage Builds

Separate build environment from runtime for minimal, secure images.

### Node.js Production Pattern

```dockerfile
# Stage 1: Build
FROM node:22-alpine AS builder
WORKDIR /app
COPY package*.json ./

# Cache npm dependencies
RUN --mount=type=cache,target=/root/.npm \
    npm ci --omit=dev

COPY . .
RUN npm run build

# Stage 2: Production Runtime
FROM node:22-alpine AS runner
WORKDIR /app
ENV NODE_ENV=production

# Create non-root user
RUN addgroup -S appgroup && adduser -S appuser -G appgroup

# Copy only production artifacts
COPY --from=builder --chown=appuser:appgroup /app/dist ./dist
COPY --from=builder --chown=appuser:appgroup /app/node_modules ./node_modules

USER appuser
EXPOSE 3000
CMD ["node", "dist/main.js"]
```

### Go Production Pattern

```dockerfile
# Stage 1: Build
FROM golang:1.22-alpine AS builder
WORKDIR /app
COPY go.mod go.sum ./
RUN go mod download
COPY . .
RUN CGO_ENABLED=0 GOOS=linux go build -ldflags="-s -w" -o /app/server

# Stage 2: Minimal Runtime (distroless)
FROM gcr.io/distroless/static-debian12
COPY --from=builder /app/server /server
USER nonroot:nonroot
ENTRYPOINT ["/server"]
```

---

## Docker Compose

### Production-Ready Template

```yaml
# docker-compose.yml
version: '3.8'

services:
  app:
    build:
      context: .
      dockerfile: Dockerfile
      args:
        - BUILD_VERSION=${VERSION:-dev}
    image: myapp:${VERSION:-latest}
    ports:
      - "3000:3000"
    environment:
      - NODE_ENV=production
      - DATABASE_URL=postgres://db:5432/app
    depends_on:
      db:
        condition: service_healthy
    deploy:
      resources:
        limits:
          cpus: '1.0'
          memory: 512M
        reservations:
          cpus: '0.5'
          memory: 256M
    restart: unless-stopped
    healthcheck:
      test: ["CMD", "curl", "-f", "http://localhost:3000/health"]
      interval: 30s
      timeout: 10s
      retries: 3
      start_period: 40s

  db:
    image: postgres:16-alpine
    volumes:
      - postgres_data:/var/lib/postgresql/data
    environment:
      POSTGRES_PASSWORD: ${DB_PASSWORD}
      POSTGRES_DB: app
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U postgres"]
      interval: 10s
      timeout: 5s
      retries: 5

volumes:
  postgres_data:
```

### Compose Commands

```bash
# Start services
docker compose up -d

# View logs
docker compose logs -f app

# Execute in container
docker compose exec app sh

# Stop and remove volumes
docker compose down -v

# Rebuild specific service
docker compose up -d --build app
```

---

## Anti-Patterns

| Anti-Pattern | Impact | Solution |
|--------------|--------|----------|
| **Root execution** | Container breakout risk | `USER <uid>:<gid>` |
| **Bloated base images** | Large attack surface | Use `alpine` or `distroless` |
| **No .dockerignore** | Large context, secret leaks | Match `.gitignore` + build artifacts |
| **Late COPY** | Cache invalidation | Copy manifests → install deps → copy source |
| **No init process** | Zombie processes, signal issues | `docker run --init` or use `tini` |
| **Secrets in ARG/ENV** | Persist in layers | Use `--mount=type=secret` |

### Bad vs Good Dockerfile

```dockerfile
# ❌ BAD
FROM ubuntu:latest
COPY . .
RUN apt-get update && apt-get install -y nodejs npm
RUN npm install
ARG API_KEY
ENV API_KEY=$API_KEY
CMD node app.js

# ✅ GOOD
FROM node:22-alpine
WORKDIR /app
COPY package*.json ./
RUN npm ci --omit=dev
COPY . .
USER node
CMD ["node", "app.js"]
```

---

## Cleanup Commands

```bash
# Remove all stopped containers
docker container prune -f

# Remove unused images
docker image prune -a -f

# Remove unused volumes
docker volume prune -f

# Remove unused networks
docker network prune -f

# Nuclear option - remove everything
docker system prune -a --volumes -f

# Check disk usage
docker system df
```

---

## Quick Reference

| Command | Purpose |
|---------|---------|
| `docker build -t app:1.0 .` | Build image |
| `docker run -d -p 8080:80 app` | Run container |
| `docker exec -it <container> sh` | Shell into container |
| `docker logs -f <container>` | Follow logs |
| `docker inspect <container>` | View container details |
| `docker stats` | Live resource usage |
| `docker cp <container>:/path ./local` | Copy from container |

---

[← Back to Main](../README.md) | [Next: Kubernetes →](kubernetes.md)
