# Deploy de Agentes em Produção

> Versões de referência: `fastapi==0.115.6`, `uvicorn==0.32.0`, `docker` (versão mais recente)
> Verificar versões no PyPI e hub.docker.com

---

## Tabela de decisão de plataforma

```
Perfil                          → Plataforma recomendada
────────────────────────────────────────────────────────
MVP / startup / simplicidade    → Railway
Controle total / self-hosted    → VPS (Hostinger, DigitalOcean) + Traefik
Enterprise / auto-scaling       → Azure Container Apps
Alta disponibilidade + managed  → AWS ECS Fargate / Google Cloud Run
```

---

## Dockerfile — agente FastAPI

```dockerfile
# Dockerfile para agente FastAPI com Python
# Coloque na raiz do projeto

FROM python:3.12-slim

# Instalar dependências do sistema
RUN apt-get update && apt-get install -y --no-install-recommends \
    curl \
    && rm -rf /var/lib/apt/lists/*

WORKDIR /app

# Copiar e instalar dependências primeiro (cache de layers)
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

# Copiar código
COPY . .

# Usuário não-root por segurança
RUN useradd -m -u 1000 appuser && chown -R appuser:appuser /app
USER appuser

# Health check
HEALTHCHECK --interval=30s --timeout=10s --start-period=5s --retries=3 \
    CMD curl -f http://localhost:8000/health || exit 1

EXPOSE 8000

CMD ["uvicorn", "main:app", "--host", "0.0.0.0", "--port", "8000", "--workers", "2"]
```

```txt
# requirements.txt — versões pinadas
fastapi==0.115.6
uvicorn==0.32.0
anthropic==0.40.0
python-jose==3.3.0
passlib==1.7.4
pydantic==2.9.0
httpx==0.27.0
redis==5.2.0
asyncpg==0.30.0
# Verificar versões mais recentes no PyPI antes de usar em produção
```

```yaml
# docker-compose.yml — para desenvolvimento e testes locais
version: '3.9'
services:
  agente:
    build: .
    ports:
      - "8000:8000"
    environment:
      - ANTHROPIC_API_KEY=${ANTHROPIC_API_KEY}
      - JWT_SECRET_KEY=${JWT_SECRET_KEY}
      - DATABASE_URL=${DATABASE_URL}
      - REDIS_URL=redis://redis:6379
    depends_on:
      - redis
      - postgres
    restart: unless-stopped

  redis:
    image: redis:7.2-alpine
    ports:
      - "6379:6379"
    volumes:
      - redis_data:/data
    command: redis-server --appendonly yes  # persistência

  postgres:
    image: pgvector/pgvector:pg16
    environment:
      POSTGRES_DB: agentdb
      POSTGRES_USER: ${DB_USER}
      POSTGRES_PASSWORD: ${DB_PASSWORD}
    ports:
      - "5432:5432"
    volumes:
      - postgres_data:/var/lib/postgresql/data

volumes:
  redis_data:
  postgres_data:
```

---

## Railway — deploy em 5 minutos

```bash
# 1. Instalar Railway CLI
# npm install -g @railway/cli  (verificar versão mais recente em railway.app/docs)

# 2. Login e criação do projeto
railway login
railway init  # ou: railway link (para projeto existente)

# 3. Adicionar variáveis de ambiente
railway variables set ANTHROPIC_API_KEY=sua-chave
railway variables set JWT_SECRET_KEY=sua-chave-jwt-secreta
railway variables set DATABASE_URL=${{Postgres.DATABASE_URL}}  # Railway provisiona automaticamente

# 4. Deploy
railway up

# 5. Ver logs em tempo real
railway logs

# 6. Abrir no browser
railway open
```

```yaml
# railway.toml — configuração do Railway
[build]
builder = "DOCKERFILE"
dockerfilePath = "./Dockerfile"

[deploy]
startCommand = "uvicorn main:app --host 0.0.0.0 --port $PORT --workers 2"
healthcheckPath = "/health"
healthcheckTimeout = 30
restartPolicyType = "ON_FAILURE"
restartPolicyMaxRetries = 3
```

---

## VPS com Traefik — controle total

```yaml
# /opt/agente/docker-compose.prod.yml
version: '3.9'

services:
  traefik:
    image: traefik:v3.1  # verificar versão mais recente
    command:
      - "--api.insecure=false"
      - "--providers.docker=true"
      - "--providers.docker.exposedbydefault=false"
      - "--entrypoints.web.address=:80"
      - "--entrypoints.websecure.address=:443"
      - "--certificatesresolvers.le.acme.tlschallenge=true"
      - "--certificatesresolvers.le.acme.email=seu@email.com"
      - "--certificatesresolvers.le.acme.storage=/letsencrypt/acme.json"
    ports:
      - "80:80"
      - "443:443"
    volumes:
      - "/var/run/docker.sock:/var/run/docker.sock:ro"
      - "letsencrypt:/letsencrypt"

  agente:
    build: /opt/agente
    environment:
      - ANTHROPIC_API_KEY=${ANTHROPIC_API_KEY}
      - JWT_SECRET_KEY=${JWT_SECRET_KEY}
      - DATABASE_URL=${DATABASE_URL}
    labels:
      - "traefik.enable=true"
      - "traefik.http.routers.agente.rule=Host(`agente.seudominio.com`)"
      - "traefik.http.routers.agente.entrypoints=websecure"
      - "traefik.http.routers.agente.tls.certresolver=le"
      - "traefik.http.services.agente.loadbalancer.server.port=8000"
      # Buffer de streaming — crítico para SSE funcionar
      - "traefik.http.middlewares.agente-headers.headers.customresponseheaders.X-Accel-Buffering=no"
      - "traefik.http.routers.agente.middlewares=agente-headers"
    restart: unless-stopped

volumes:
  letsencrypt:
```

```bash
# Comandos de deploy no VPS
ssh usuario@seu-vps-ip
cd /opt/agente
git pull
docker compose -f docker-compose.prod.yml pull
docker compose -f docker-compose.prod.yml up -d --build
docker compose -f docker-compose.prod.yml logs -f agente
```

---

## Azure Container Apps

```bash
# Instalar Azure CLI (verificar versão mais recente em docs.microsoft.com)
az login
az extension add --name containerapp --upgrade

# Criar resource group e ambiente
az group create --name rg-agente --location brazilsouth
az containerapp env create \
  --name env-agente \
  --resource-group rg-agente \
  --location brazilsouth

# Build e push da imagem
az acr create --resource-group rg-agente --name acrmeusagente --sku Basic
az acr login --name acrmeusagente
docker build -t acrmeusagente.azurecr.io/agente:latest .
docker push acrmeusagente.azurecr.io/agente:latest

# Deploy do Container App
az containerapp create \
  --name agente-api \
  --resource-group rg-agente \
  --environment env-agente \
  --image acrmeusagente.azurecr.io/agente:latest \
  --target-port 8000 \
  --ingress external \
  --min-replicas 1 \
  --max-replicas 10 \
  --cpu 0.5 \
  --memory 1.0Gi \
  --secrets "anthropic-key=sua-chave" \
  --env-vars "ANTHROPIC_API_KEY=secretref:anthropic-key"
```

---

## GitHub Actions — CI/CD automático

```yaml
# .github/workflows/deploy.yml
name: Deploy Agente

on:
  push:
    branches: [main]

jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - name: Build Docker image
        run: docker build -t agente:${{ github.sha }} .

      - name: Run tests
        run: docker run --rm agente:${{ github.sha }} python -m pytest tests/ -v

      - name: Deploy para Railway
        uses: railwayapp/railway-action@v1  # verificar versão mais recente
        with:
          railway-token: ${{ secrets.RAILWAY_TOKEN }}
          service: agente-api
```

## Variáveis de ambiente — boas práticas

```bash
# Arquivo .env (nunca commitar no git)
ANTHROPIC_API_KEY=sk-ant-...
JWT_SECRET_KEY=uma-string-longa-e-aleatoria-minimo-32-chars
DATABASE_URL=postgresql://user:pass@host:5432/agentdb
REDIS_URL=redis://host:6379
ENVIRONMENT=production  # development | staging | production

# Gerar JWT_SECRET_KEY seguro:
python -c "import secrets; print(secrets.token_hex(32))"
```
