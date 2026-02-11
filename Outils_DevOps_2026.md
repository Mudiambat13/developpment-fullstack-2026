# Outils DevOps Essentiels - Guide 2026

## 📌 Tl;dr - DevOps Stack Minimum 2026

```bash
# Version Control & CI/CD
Git + GitHub Actions

# Containerization
Docker + Docker Compose

# Orchestration
Kubernetes (optionnel pour débuter)

# Monitoring & Logging
Prometheus + Grafana + ELK Stack

# Infrastructure as Code
Terraform ou CloudFormation

# Container Registry
Docker Hub (gratuit)

# Cloud Platform
AWS Free Tier / GCP / Azure

# Deployment Automation
GitHub Actions ou GitLab CI

# Monitoring Logs
ELK Stack ou Loki + Promtail
```

**Coût:** Gratuit jusqu'à $300-400/mois avec cloud free tiers

---

## 🎯 Pourquoi DevOps en 2026?

### La réalité du marché
- ✅ **DevOps = compétence très demandée** - Pénurie majeure
- ✅ **Salaires élevés** - 20-30% plus que simple dev
- ✅ **Indispensable** - Toutes les entreprises l'utilisent
- ✅ **Carrière pérenne** - Toujours en croissance
- ✅ **Bridges Frontend/Backend/Ops** - Compréhension globale
- ✅ **Cloud-native standard** - Kubernetes partout

### DevOps en 2026 vs 2020
```
2020: DevOps = Linux + Shell scripts + Jenkins
2026: DevOps = Cloud + K8s + IaC + CI/CD + Monitoring

2020: Manual servers
2026: Infrastructure as Code (Terraform)

2020: Monolith + few deployments
2026: Microservices + 10+ deployments/day

2020: On-premise focus
2026: Multi-cloud strategy

La spécialité a ÉNORMÉMENT changé en 6 ans!
```

### Salaires DevOps 2026
```
Junior (0-2 years):   $80k - $120k USD
Mid-level (2-5):      $120k - $160k USD
Senior (5+):          $160k - $250k USD
Staff/Lead:           $200k - $350k+ USD

Python + DevOps = +$20k premium
Go + DevOps = +$15k premium
```

---

## 1️⃣ Version Control & Git Workflow

### Git Workflow Professionnel

**Git Flow (Branching strategy):**

```
main (production)
├── hotfix/security-patch
├── release/v1.2.0
└── develop
    ├── feature/new-auth
    ├── feature/api-v2
    └── bugfix/login-issue
```

**Commandes essentielles:**

```bash
# Créer une feature branch
git checkout -b feature/mon-feature

# Stage et commit
git add .
git commit -m "feat: ajouter authentification JWT"

# Push vers remote
git push origin feature/mon-feature

# Créer Pull Request sur GitHub

# Après review/approval, merge to develop
git checkout develop
git merge feature/mon-feature
git push origin develop

# Release vers production
git checkout main
git merge --no-ff develop
git tag v1.2.0
git push origin main
git push origin v1.2.0
```

### Conventional Commits

**Standard messages en 2026:**

```
feat(api): ajouter endpoint /users
fix(auth): corriger JWT expiration
docs(readme): mettre à jour installation
style(code): reformatter avec prettier
refactor(db): optimiser requêtes
perf(api): cacher réponses API
test(auth): ajouter tests login
chore(deps): update dépendances
```

**Format:**
```
<type>(<scope>): <subject>

<body>

<footer>
```

### Ressources Git/GitHub:
- [GitHub Docs](https://docs.github.com)
- [Git Book](https://git-scm.com/book/en/v2)
- [Conventional Commits](https://www.conventionalcommits.org)
- [GitHub Skills](https://skills.github.com) - Interactif gratuit!

---

## 2️⃣ CI/CD Pipelines

### GitHub Actions (Recommandé - Gratuit!)

**Pourquoi GitHub Actions en 2026:**
- ✅ Intégré à GitHub nativement
- ✅ Gratuit (2000 min/mois)
- ✅ Aucune infrastructure externe
- ✅ Écosystème énorme (marketplace)
- ✅ Matrix builds
- ✅ Secrets management intégré

**Architecture pipeline:**

```
Developer Push
    ↓
GitHub Actions Triggered
    ├→ Lint
    ├→ Test
    ├→ Build
    ├→ Security Scan
    └→ Deploy
```

**Exemple Workflow Complet (.github/workflows/ci.yml):**

```yaml
name: CI/CD Pipeline

on:
  push:
    branches: [main, develop]
  pull_request:
    branches: [main, develop]

env:
  REGISTRY: ghcr.io
  IMAGE_NAME: ${{ github.repository }}

jobs:
  # Job 1: Code Quality
  quality:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3

      - name: Setup Node.js
        uses: actions/setup-node@v3
        with:
          node-version: '18'
          cache: 'npm'

      - name: Install dependencies
        run: npm ci

      - name: Lint code
        run: npm run lint

      - name: Format check
        run: npm run format:check

  # Job 2: Tests
  test:
    runs-on: ubuntu-latest
    services:
      postgres:
        image: postgres:15
        env:
          POSTGRES_PASSWORD: postgres
        options: >-
          --health-cmd pg_isready
          --health-interval 10s
          --health-timeout 5s
          --health-retries 5
        ports:
          - 5432:5432

    steps:
      - uses: actions/checkout@v3

      - name: Setup Node.js
        uses: actions/setup-node@v3
        with:
          node-version: '18'
          cache: 'npm'

      - name: Install dependencies
        run: npm ci

      - name: Run tests
        run: npm run test:coverage
        env:
          DATABASE_URL: postgresql://postgres:postgres@localhost:5432/test_db

      - name: Upload coverage
        uses: codecov/codecov-action@v3
        with:
          files: ./coverage/lcov.info

  # Job 3: Security Scan
  security:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3

      - name: Run Snyk scan
        uses: snyk/actions/node@master
        env:
          SNYK_TOKEN: ${{ secrets.SNYK_TOKEN }}

      - name: Run OWASP dependency check
        uses: dependency-check/Dependency-Check_Action@main
        with:
          project: 'my-app'
          path: '.'
          format: 'JSON'

  # Job 4: Build Docker Image
  build:
    needs: [quality, test, security]
    runs-on: ubuntu-latest
    permissions:
      contents: read
      packages: write

    steps:
      - uses: actions/checkout@v3

      - name: Set up Docker Buildx
        uses: docker/setup-buildx-action@v2

      - name: Log in to Container Registry
        uses: docker/login-action@v2
        with:
          registry: ${{ env.REGISTRY }}
          username: ${{ github.actor }}
          password: ${{ secrets.GITHUB_TOKEN }}

      - name: Extract metadata
        id: meta
        uses: docker/metadata-action@v4
        with:
          images: ${{ env.REGISTRY }}/${{ env.IMAGE_NAME }}
          tags: |
            type=ref,event=branch
            type=sha,prefix={{branch}}-
            type=semver,pattern={{version}}

      - name: Build and push Docker image
        uses: docker/build-push-action@v4
        with:
          context: .
          push: ${{ github.event_name != 'pull_request' }}
          tags: ${{ steps.meta.outputs.tags }}
          labels: ${{ steps.meta.outputs.labels }}
          cache-from: type=gha
          cache-to: type=gha,mode=max

  # Job 5: Deploy
  deploy:
    needs: build
    runs-on: ubuntu-latest
    if: github.ref == 'refs/heads/main' && github.event_name == 'push'

    steps:
      - uses: actions/checkout@v3

      - name: Deploy to Railway
        env:
          RAILWAY_TOKEN: ${{ secrets.RAILWAY_TOKEN }}
        run: |
          npm install -g @railway/cli
          railway up --service api

      - name: Run smoke tests
        run: |
          curl -f https://api.myapp.com/health || exit 1

      - name: Notify deployment
        uses: 8398a7/action-slack@v3
        if: always()
        with:
          status: ${{ job.status }}
          text: 'Deployment to production'
          webhook_url: ${{ secrets.SLACK_WEBHOOK }}
```

### Concepts clés GitHub Actions:

**Triggers (Quand le workflow lance):**
```yaml
on:
  push:           # Tout push
  pull_request:   # Tout PR
  schedule:       # Cron job
    - cron: '0 0 * * *'  # Chaque minuit
  workflow_dispatch: # Manuel
  release:        # Nouvelle release
```

**Jobs (Tâches parallèles):**
```yaml
jobs:
  test:
    runs-on: ubuntu-latest
    steps: [...]
  build:
    needs: test    # Dépend de test
    runs-on: ubuntu-latest
    steps: [...]
```

**Matrix Builds (Tester plusieurs versions):**
```yaml
jobs:
  test:
    runs-on: ubuntu-latest
    strategy:
      matrix:
        node-version: [16, 18, 20]
        os: [ubuntu-latest, windows-latest, macos-latest]
    steps:
      - uses: actions/setup-node@v3
        with:
          node-version: ${{ matrix.node-version }}
```

### Alternatives à GitHub Actions:

**GitLab CI (Puissant, self-hosted option):**
```yaml
# .gitlab-ci.yml
stages:
  - test
  - build
  - deploy

test:
  stage: test
  image: node:18
  script:
    - npm install
    - npm test

build:
  stage: build
  image: docker:latest
  script:
    - docker build -t my-app .

deploy:
  stage: deploy
  script:
    - curl https://api.railway.app/deploy
```

**Jenkins (Enterprise, auto-hosted):**
```groovy
pipeline {
  agent any
  stages {
    stage('Test') {
      steps {
        sh 'npm test'
      }
    }
    stage('Build') {
      steps {
        sh 'docker build -t my-app .'
      }
    }
  }
}
```

**Tekton (Kubernetes-native):**
- Cloud-native CI/CD
- Runs on K8s
- Ressource: [tekton.dev](https://tekton.dev)

**Conseil en 2026:**
**GitHub Actions = meilleur choix. Gratuit, intégré, simple. Débuter avec ça.**

---

## 3️⃣ Containerization & Docker

### Docker en Profondeur

**Pourquoi Docker en 2026:**
- ✅ Standard industry (100% des jobs le demandent)
- ✅ Isolate dependencies
- ✅ "Works on my machine" → Works anywhere
- ✅ Microservices foundation
- ✅ Kubernetes requirement
- ✅ Cloud-native mandatory

### Dockerfile Avancé

```dockerfile
# Multi-stage build (meilleure pratique)

# Stage 1: Build
FROM node:18-alpine as builder

WORKDIR /app

COPY package*.json ./
RUN npm ci --only=production

# Stage 2: Runtime (léger!)
FROM node:18-alpine

WORKDIR /app

# Create non-root user (security)
RUN addgroup -g 1001 -S nodejs
RUN adduser -S nodejs -u 1001

# Copy only built files
COPY --from=builder --chown=nodejs:nodejs /app/node_modules ./node_modules
COPY --chown=nodejs:nodejs . .

USER nodejs

EXPOSE 3000

HEALTHCHECK --interval=30s --timeout=10s --start-period=5s --retries=3 \
  CMD node healthcheck.js

CMD ["npm", "start"]
```

**Optimisation image:**

```dockerfile
# ❌ BAD - Image énorme 1.2GB
FROM ubuntu:20.04
RUN apt-get update && apt-get install -y nodejs

# ✅ GOOD - Image 300MB
FROM node:18-alpine

# ✅ BETTER - Image 150MB avec multi-stage
# (comme exemple ci-dessus)
```

### Docker Compose Avancé

```yaml
version: '3.8'

services:
  # Frontend
  web:
    build:
      context: ./frontend
      dockerfile: Dockerfile
    ports:
      - "3000:3000"
    environment:
      REACT_APP_API_URL: http://api:5000
    depends_on:
      - api
    volumes:
      - ./frontend/src:/app/src  # Dev hot reload
    networks:
      - app-network

  # Backend API
  api:
    build:
      context: ./backend
      dockerfile: Dockerfile
    ports:
      - "5000:5000"
    environment:
      DATABASE_URL: postgresql://user:password@db:5432/myapp
      JWT_SECRET: ${JWT_SECRET}
      NODE_ENV: ${NODE_ENV:-development}
    depends_on:
      db:
        condition: service_healthy
    volumes:
      - ./backend/src:/app/src
    networks:
      - app-network
    restart: unless-stopped
    healthcheck:
      test: ["CMD", "curl", "-f", "http://localhost:5000/health"]
      interval: 30s
      timeout: 10s
      retries: 3

  # Database
  db:
    image: postgres:15-alpine
    environment:
      POSTGRES_USER: user
      POSTGRES_PASSWORD: password
      POSTGRES_DB: myapp
    volumes:
      - postgres_data:/var/lib/postgresql/data
      - ./init.sql:/docker-entrypoint-initdb.d/init.sql
    ports:
      - "5432:5432"
    networks:
      - app-network
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U user"]
      interval: 10s
      timeout: 5s
      retries: 5

  # Cache
  redis:
    image: redis:7-alpine
    ports:
      - "6379:6379"
    networks:
      - app-network
    volumes:
      - redis_data:/data

  # Message Queue
  rabbitmq:
    image: rabbitmq:3.12-management-alpine
    ports:
      - "5672:5672"
      - "15672:15672"  # Management UI
    environment:
      RABBITMQ_DEFAULT_USER: guest
      RABBITMQ_DEFAULT_PASS: guest
    networks:
      - app-network
    volumes:
      - rabbitmq_data:/var/lib/rabbitmq

volumes:
  postgres_data:
  redis_data:
  rabbitmq_data:

networks:
  app-network:
    driver: bridge
```

**Commandes Docker essentielles:**

```bash
# Build image
docker build -t my-app:1.0 .
docker build -t my-app:latest .

# Run container
docker run -p 3000:3000 my-app:latest

# Interactive shell
docker run -it my-app:latest /bin/sh

# View logs
docker logs <container_id>
docker logs -f <container_id>  # Follow

# Docker Compose
docker-compose up              # Start all
docker-compose up -d           # Background
docker-compose down            # Stop all
docker-compose logs -f api     # Follow specific service
docker-compose exec api sh     # Shell in service

# Clean up
docker rm <container_id>
docker rmi <image_id>
docker system prune            # Remove unused
docker system prune -a         # Remove all dangling
```

**Docker Registry (Push images):**

```bash
# Login
docker login

# Tag image
docker tag my-app:latest myuser/my-app:latest
docker tag my-app:latest myuser/my-app:1.0

# Push to Docker Hub
docker push myuser/my-app:latest
docker push myuser/my-app:1.0

# Pull anywhere
docker pull myuser/my-app:latest
```

### Ressources Docker:
- [Docker Documentation](https://docs.docker.com)
- [Docker Best Practices](https://docs.docker.com/develop/dev-best-practices)
- [FreeCodeCamp Docker Course](https://www.freecodecamp.org)

**Conseil en 2026:**
**Multi-stage builds = standard. Optimization des images = important.**

---

## 4️⃣ Container Orchestration

### Kubernetes (K8s)

**Quand apprendre Kubernetes:**
- Production avec 10+ containers
- High availability required
- Auto-scaling needed
- Microservices architecture
- Enterprise level

**Non-débutant!** Apprenez Docker massivement d'abord.

### Kubernetes Basics

**Concepts clés:**
- **Pod** - Unité la plus petite, contient 1-n containers
- **Deployment** - Gérer répliques de Pods
- **Service** - Expose Pods avec load balancing
- **ConfigMap** - Configuration externalisée
- **Secret** - Secrets stockés sécurisé
- **Volume** - Persistent storage
- **Ingress** - HTTP routing

**Manifest Kubernetes (my-deployment.yaml):**

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: api
spec:
  replicas: 3  # 3 pods
  selector:
    matchLabels:
      app: api
  template:
    metadata:
      labels:
        app: api
    spec:
      containers:
      - name: api
        image: myuser/my-app:latest
        ports:
        - containerPort: 5000
        env:
        - name: DATABASE_URL
          valueFrom:
            secretKeyRef:
              name: db-secret
              key: url
        resources:
          requests:
            memory: "256Mi"
            cpu: "250m"
          limits:
            memory: "512Mi"
            cpu: "500m"
        livenessProbe:
          httpGet:
            path: /health
            port: 5000
          initialDelaySeconds: 30
          periodSeconds: 10
        readinessProbe:
          httpGet:
            path: /ready
            port: 5000
          initialDelaySeconds: 5
          periodSeconds: 5

---
apiVersion: v1
kind: Service
metadata:
  name: api-service
spec:
  selector:
    app: api
  ports:
  - protocol: TCP
    port: 80
    targetPort: 5000
  type: LoadBalancer
```

**kubectl Commands:**

```bash
# Apply manifest
kubectl apply -f my-deployment.yaml

# View
kubectl get deployments
kubectl get pods
kubectl describe pod <pod_name>

# Logs
kubectl logs <pod_name>
kubectl logs -f <pod_name>

# Scale
kubectl scale deployment api --replicas=5

# Update image
kubectl set image deployment/api api=myuser/my-app:2.0

# Delete
kubectl delete deployment api
```

### Kubernetes Alternatives (Débutants-friendly):

**Docker Swarm (Intégré à Docker):**
```bash
# Mode swarm
docker swarm init
docker service create --name api -p 5000:5000 my-app:latest
```

**Dokku (Heroku clone):**
- Personal VPS solution
- Déploie via Git push
- Ressource: [dokku.com](https://dokku.com)

**Nomad (HashiCorp):**
- Job orchestration
- Plus flexible que K8s
- Ressource: [nomadproject.io](https://www.nomadproject.io)

**Conseil en 2026:**
**Apprenez Kubernetes plus tard. D'abord Docker massivement + une app déployée.**

---

## 5️⃣ Infrastructure as Code (IaC)

### Terraform (Recommandé)

**Pourquoi Terraform en 2026:**
- ✅ Cloud-agnostic (AWS, Azure, GCP)
- ✅ Code versionnable (Git!)
- ✅ Reproducible infrastructure
- ✅ Destroy and recreate easily
- ✅ Team collaboration ready
- ✅ Free and open source

### Terraform Basics

**Structure:**

```
terraform/
├── main.tf        # Main config
├── variables.tf   # Input variables
├── outputs.tf     # Outputs
├── terraform.tfvars # Values
├── provider.tf    # Cloud provider
└── modules/
    └── networking/
        ├── main.tf
        └── variables.tf
```

**Exemple: AWS VPC + ECS (API deployment)**

```hcl
# terraform/provider.tf
terraform {
  required_version = ">= 1.0"
  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = "~> 5.0"
    }
  }
}

provider "aws" {
  region = var.aws_region
}

# terraform/variables.tf
variable "aws_region" {
  type    = string
  default = "us-east-1"
}

variable "app_name" {
  type = string
}

variable "environment" {
  type = string
}

variable "container_port" {
  type    = number
  default = 5000
}

variable "container_memory" {
  type    = number
  default = 512
}

# terraform/main.tf
# VPC
resource "aws_vpc" "main" {
  cidr_block           = "10.0.0.0/16"
  enable_dns_hostnames = true
  enable_dns_support   = true

  tags = {
    Name = "${var.app_name}-vpc"
  }
}

# Subnet
resource "aws_subnet" "main" {
  vpc_id            = aws_vpc.main.id
  cidr_block        = "10.0.1.0/24"
  availability_zone = "${var.aws_region}a"

  tags = {
    Name = "${var.app_name}-subnet"
  }
}

# Internet Gateway
resource "aws_internet_gateway" "main" {
  vpc_id = aws_vpc.main.id

  tags = {
    Name = "${var.app_name}-igw"
  }
}

# Route Table
resource "aws_route_table" "main" {
  vpc_id = aws_vpc.main.id

  route {
    cidr_block      = "0.0.0.0/0"
    gateway_id      = aws_internet_gateway.main.id
  }

  tags = {
    Name = "${var.app_name}-rt"
  }
}

# Route Table Association
resource "aws_route_table_association" "main" {
  subnet_id      = aws_subnet.main.id
  route_table_id = aws_route_table.main.id
}

# Security Group
resource "aws_security_group" "api" {
  name        = "${var.app_name}-api-sg"
  description = "Allow HTTP/HTTPS and ECS traffic"
  vpc_id      = aws_vpc.main.id

  ingress {
    from_port   = 80
    to_port     = 80
    protocol    = "tcp"
    cidr_blocks = ["0.0.0.0/0"]
  }

  ingress {
    from_port   = 443
    to_port     = 443
    protocol    = "tcp"
    cidr_blocks = ["0.0.0.0/0"]
  }

  egress {
    from_port   = 0
    to_port     = 0
    protocol    = "-1"
    cidr_blocks = ["0.0.0.0/0"]
  }

  tags = {
    Name = "${var.app_name}-api-sg"
  }
}

# ECS Cluster
resource "aws_ecs_cluster" "main" {
  name = "${var.app_name}-cluster"

  setting {
    name  = "containerInsights"
    value = "enabled"
  }

  tags = {
    Name = "${var.app_name}-cluster"
  }
}

# CloudWatch Log Group
resource "aws_cloudwatch_log_group" "ecs" {
  name              = "/ecs/${var.app_name}"
  retention_in_days = 7

  tags = {
    Name = "${var.app_name}-logs"
  }
}

# ECS Task Definition
resource "aws_ecs_task_definition" "api" {
  family                   = var.app_name
  network_mode             = "awsvpc"
  requires_compatibilities = ["FARGATE"]
  cpu                      = "256"
  memory                   = var.container_memory

  container_definitions = jsonencode([
    {
      name      = var.app_name
      image     = "myuser/my-app:latest"
      essential = true
      portMappings = [
        {
          containerPort = var.container_port
          hostPort      = var.container_port
          protocol      = "tcp"
        }
      ]
      logConfiguration = {
        logDriver = "awslogs"
        options = {
          "awslogs-group"         = aws_cloudwatch_log_group.ecs.name
          "awslogs-region"        = var.aws_region
          "awslogs-stream-prefix" = "ecs"
        }
      }
    }
  ])

  tags = {
    Name = "${var.app_name}-task"
  }
}

# ECS Service
resource "aws_ecs_service" "api" {
  name            = "${var.app_name}-service"
  cluster         = aws_ecs_cluster.main.id
  task_definition = aws_ecs_task_definition.api.arn
  desired_count   = 2
  launch_type     = "FARGATE"

  network_configuration {
    subnets          = [aws_subnet.main.id]
    security_groups  = [aws_security_group.api.id]
    assign_public_ip = true
  }

  tags = {
    Name = "${var.app_name}-service"
  }
}

# terraform/terraform.tfvars
aws_region      = "us-east-1"
app_name        = "my-api"
environment     = "production"
container_port  = 5000
container_memory = 512

# terraform/outputs.tf
output "cluster_name" {
  value = aws_ecs_cluster.main.name
}

output "service_name" {
  value = aws_ecs_service.api.name
}
```

**Commandes Terraform:**

```bash
# Initialize (download providers)
terraform init

# Plan (dry run)
terraform plan

# Apply (create infrastructure)
terraform apply

# Destroy (cleanup)
terraform destroy

# Format code
terraform fmt

# Validate
terraform validate

# Show state
terraform show
terraform state list
```

### Alternatives IaC:

**CloudFormation (AWS native):**
```yaml
AWSTemplateFormatVersion: '2010-09-09'
Resources:
  MyBucket:
    Type: AWS::S3::Bucket
    Properties:
      BucketName: my-bucket
```

**Pulumi (Infrastructure in Code):**
- Write IaC in Python/Go/TypeScript
- Ressource: [pulumi.com](https://www.pulumi.com)

**Ansible (Configuration Management):**
- Agent-less
- Playbooks in YAML
- Ressource: [ansible.com](https://www.ansible.com)

**Conseil en 2026:**
**Terraform = standard. Learn it. Essential for DevOps.**

---

## 6️⃣ Monitoring & Observability

### Prometheus (Metrics)

**Pourquoi Prometheus:**
- ✅ Time-series database
- ✅ Pull-based architecture
- ✅ Excellent query language (PromQL)
- ✅ Open source + free
- ✅ Industry standard

**prometheus.yml:**

```yaml
global:
  scrape_interval: 15s
  evaluation_interval: 15s

scrape_configs:
  - job_name: 'prometheus'
    static_configs:
      - targets: ['localhost:9090']

  - job_name: 'node'
    static_configs:
      - targets: ['localhost:9100']

  - job_name: 'api'
    static_configs:
      - targets: ['localhost:5000/metrics']
    scrape_interval: 10s
```

**Node.js Metrics:**

```javascript
// app.js
const prometheus = require('prom-client');
const express = require('express');

const app = express();

// Create metrics
const httpRequestDuration = new prometheus.Histogram({
  name: 'http_request_duration_seconds',
  help: 'Duration of HTTP requests in seconds',
  labelNames: ['method', 'route', 'status_code'],
  buckets: [0.1, 0.5, 1, 2, 5]
});

const httpRequestTotal = new prometheus.Counter({
  name: 'http_requests_total',
  help: 'Total number of HTTP requests',
  labelNames: ['method', 'route', 'status_code']
});

// Middleware
app.use((req, res, next) => {
  const start = Date.now();
  res.on('finish', () => {
    const duration = (Date.now() - start) / 1000;
    httpRequestDuration
      .labels(req.method, req.route?.path || req.path, res.statusCode)
      .observe(duration);
    httpRequestTotal
      .labels(req.method, req.route?.path || req.path, res.statusCode)
      .inc();
  });
  next();
});

// Metrics endpoint
app.get('/metrics', async (req, res) => {
  res.set('Content-Type', prometheus.register.contentType);
  res.end(await prometheus.register.metrics());
});

app.listen(5000);
```

### Grafana (Visualization)

**Pourquoi Grafana:**
- ✅ Beautiful dashboards
- ✅ Multiple data sources (Prometheus, InfluxDB, etc)
- ✅ Alerting built-in
- ✅ Free and open source

**Docker setup:**

```bash
docker run -d \
  -p 3000:3000 \
  -e GF_SECURITY_ADMIN_PASSWORD=admin \
  grafana/grafana:latest
```

**Access:** http://localhost:3000 (admin/admin)

**Create Dashboard:**
1. Add Data Source (Prometheus)
2. Create Panel with PromQL queries
3. Save Dashboard

**PromQL Examples:**

```promql
# Request rate (requests/sec)
rate(http_requests_total[5m])

# P95 latency
histogram_quantile(0.95, http_request_duration_seconds)

# Error rate
rate(http_requests_total{status_code="500"}[5m])

# Memory usage
node_memory_MemFree_bytes / node_memory_MemTotal_bytes * 100
```

### ELK Stack (Logging)

**ELK = Elasticsearch + Logstash + Kibana**

**Docker Compose setup:**

```yaml
version: '3.8'

services:
  elasticsearch:
    image: docker.elastic.co/elasticsearch/elasticsearch:8.5.0
    environment:
      - discovery.type=single-node
      - xpack.security.enabled=false
    ports:
      - "9200:9200"

  logstash:
    image: docker.elastic.co/logstash/logstash:8.5.0
    volumes:
      - ./logstash.conf:/usr/share/logstash/pipeline/logstash.conf
    ports:
      - "5000:5000"
    depends_on:
      - elasticsearch

  kibana:
    image: docker.elastic.co/kibana/kibana:8.5.0
    ports:
      - "5601:5601"
    depends_on:
      - elasticsearch
```

**Node.js Winston Logger:**

```javascript
const winston = require('winston');

const logger = winston.createLogger({
  level: 'info',
  format: winston.format.json(),
  transports: [
    new winston.transports.File({ filename: 'error.log', level: 'error' }),
    new winston.transports.File({ filename: 'combined.log' }),
    new winston.transports.Http({
      host: 'localhost',
      port: 5000,
      path: '/'
    })
  ]
});

// Usage
logger.info('User logged in', { userId: 123 });
logger.error('Database connection failed', { error: err.message });
```

### Loki + Promtail (Modern alternative)

**Lightweight logging:**

```yaml
version: '3.8'

services:
  loki:
    image: grafana/loki:latest
    ports:
      - "3100:3100"

  promtail:
    image: grafana/promtail:latest
    volumes:
      - /var/log:/var/log
      - ./promtail-config.yaml:/etc/promtail/config.yml
    command: -config.file=/etc/promtail/config.yml
```

**Conseil en 2026:**
**Prometheus + Grafana = standard. ELK ou Loki = pour logs.**

---

## 7️⃣ Deployment Platforms

### Railway (Recommandé pour débutants - Gratuit!)

**Pourquoi Railway:**
- ✅ $5 free credits monthly
- ✅ Deploy from Docker/GitHub
- ✅ Database incluse (PostgreSQL)
- ✅ Very generous free tier
- ✅ Excellent docs

**Déployer app Node.js:**

1. Connect GitHub repo
2. Select service type (Node.js)
3. Set environment variables
4. Deploy!

```bash
# Railway CLI
npm install -g @railway/cli
railway login
railway up
```

### Vercel (Frontend - Gratuit!)

**Deploy Next.js/React:**

```bash
npm install -g vercel
vercel
```

**Ou connecter GitHub directement sur vercel.com**

### AWS EC2 + Manual Deployment

**Setup simple server:**

```bash
# Launch EC2 instance (t3.micro free tier)
# SSH into instance

# Install Docker
curl -fsSL https://get.docker.com -o get-docker.sh
sudo sh get-docker.sh

# Pull and run container
sudo docker run -d -p 80:5000 myuser/my-app:latest

# Setup reverse proxy (Nginx)
sudo apt install nginx
# Configure /etc/nginx/sites-available/default
```

### Docker Hub + Deployment

```bash
# Build locally
docker build -t my-app:1.0 .

# Tag for Docker Hub
docker tag my-app:1.0 myuser/my-app:1.0

# Login and push
docker login
docker push myuser/my-app:1.0

# Pull and run anywhere
docker pull myuser/my-app:1.0
docker run -d -p 5000:5000 myuser/my-app:1.0
```

**Conseil en 2026:**
**Railway = meilleur choix débutants. Simple et gratuit.**

---

## 8️⃣ Configuration Management

### Environment Variables

**Best practice avec .env:**

```javascript
// .env (NEVER commit)
DATABASE_URL=postgresql://user:pass@localhost:5432/mydb
JWT_SECRET=super-secret-key
API_PORT=5000
NODE_ENV=development

// Load in code
require('dotenv').config();
const dbUrl = process.env.DATABASE_URL;
```

**GitHub Secrets (CI/CD):**

```yaml
# .github/workflows/deploy.yml
env:
  DATABASE_URL: ${{ secrets.DATABASE_URL }}
  JWT_SECRET: ${{ secrets.JWT_SECRET }}
```

### ConfigMap & Secrets (Kubernetes)

```yaml
# configmap.yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: app-config
data:
  LOG_LEVEL: "info"
  API_PORT: "5000"

# secret.yaml
apiVersion: v1
kind: Secret
metadata:
  name: app-secrets
type: Opaque
stringData:
  DATABASE_URL: postgresql://...
  JWT_SECRET: secret-key-123
```

### Consul (Distributed Configuration)

- Service mesh & configuration
- Ressource: [consul.io](https://www.consul.io)

**Conseil en 2026:**
**.env files = simple. GitHub Secrets = for CI. ConfigMaps = for K8s.**

---

## 9️⃣ Backup & Disaster Recovery

### Database Backups

**PostgreSQL:**

```bash
# Backup
pg_dump mydatabase > backup.sql

# Restore
psql mydatabase < backup.sql

# Automated backup (cron)
0 2 * * * pg_dump mydatabase | gzip > /backups/db_$(date +\%Y\%m\%d).sql.gz
```

**S3 Backup:**

```bash
# Backup to AWS S3
pg_dump mydatabase | gzip | aws s3 cp - s3://my-bucket/backups/db.sql.gz

# Lifecycle policy for old backups
# AWS S3 Console → Lifecycle policies → Delete after 30 days
```

### Volume Backups

**Docker Volumes:**

```bash
# Backup volume
docker run -v my_volume:/data -v $(pwd):/backup \
  alpine tar czf /backup/volume.tar.gz -C /data .

# Restore
docker run -v my_volume:/data -v $(pwd):/backup \
  alpine tar xzf /backup/volume.tar.gz -C /data
```

**RTO & RPO Planning:**

```
RTO (Recovery Time Objective): Max downtime acceptable
RPO (Recovery Point Objective): Max data loss acceptable

Example:
- RTO: 1 hour
- RPO: 15 minutes

Backup strategy:
- Hourly snapshots
- Daily full backups
- Weekly cold storage
```

**Conseil en 2026:**
**Backup = non-negotiable. Automated, tested regularly.**

---

## 🔟 Security in DevOps

### Secret Management

**HashiCorp Vault (Enterprise):**

```bash
# Store secret
vault kv put secret/myapp/db_password value=secret123

# Retrieve
vault kv get secret/myapp/db_password
```

**AWS Secrets Manager:**

```javascript
const AWS = require('aws-sdk');
const client = new AWS.SecretsManager();

const secret = await client.getSecretValue({
  SecretId: 'myapp/db-password'
}).promise();
```

### Image Security

**Scan Docker images:**

```bash
# Snyk
snyk container test my-app:latest

# Trivy
trivy image my-app:latest

# Docker Scout (built-in)
docker scout cves my-app:latest
```

### OWASP Compliance

**Key areas:**
- SQL Injection prevention
- XSS protection
- CSRF tokens
- Password hashing (bcrypt)
- Rate limiting
- HTTPS everywhere
- Input validation

**Ressource:**
- [OWASP Top 10](https://owasp.org/www-project-top-ten)
- [OWASP Cheat Sheets](https://cheatsheetseries.owasp.org)

### Network Security

**Firewall Rules:**

```hcl
# Terraform
resource "aws_security_group" "api" {
  ingress {
    from_port   = 443
    to_port     = 443
    protocol    = "tcp"
    cidr_blocks = ["0.0.0.0/0"]  # Production: restrict IPs
  }
  
  ingress {
    from_port   = 22
    to_port     = 22
    protocol    = "tcp"
    cidr_blocks = ["203.0.113.0/24"]  # Your IP only!
  }
}
```

**Conseil en 2026:**
**Security = everyone's job. Automate scanning in CI/CD.**

---

## 📚 Full DevOps Stack 2026

```
┌─────────────────────────────────────────────┐
│       COMPLETE DevOps STACK (FREE!)        │
└─────────────────────────────────────────────┘

VERSION CONTROL
├─ Git
├─ GitHub
└─ GitHub Actions (CI/CD)

CONTAINERIZATION
├─ Docker
├─ Docker Compose
└─ Docker Hub (Registry)

ORCHESTRATION (Optional)
├─ Kubernetes (K8s)
└─ Helm (K8s package manager)

INFRASTRUCTURE AS CODE
├─ Terraform
├─ Variables & Outputs
└─ State management

MONITORING & OBSERVABILITY
├─ Prometheus (Metrics)
├─ Grafana (Visualization)
├─ ELK Stack (Logging)
│  ├─ Elasticsearch
│  ├─ Logstash
│  └─ Kibana
└─ Alerting (Alert Manager)

DEPLOYMENT
├─ Railway (Backend)
├─ Vercel (Frontend)
└─ AWS/GCP/Azure (Infrastructure)

CONFIGURATION
├─ .env files
├─ GitHub Secrets
└─ ConfigMaps (K8s)

SECURITY
├─ Vault (Secret management)
├─ Snyk (Vulnerability scanning)
├─ HTTPS (TLS/SSL)
└─ Firewall rules

BACKUP & RECOVERY
├─ Database backups
├─ Volume snapshots
└─ S3/Cloud storage

TOTAL COST: $0-$50/month (depending on usage)
```

---

## 🎯 Learning Path DevOps 2026

### Month 1: Docker Mastery
```
Week 1-2: Docker fundamentals
- Images, containers, registries
- Dockerfile best practices
- Docker Compose

Week 3-4: Real app containerization
- Containerize frontend + backend
- Create docker-compose.yml
- Push to Docker Hub
```

### Month 2: CI/CD Pipeline
```
Week 1-2: GitHub Actions basics
- Workflows & triggers
- Jobs & steps
- Secrets management

Week 3-4: Full pipeline
- Test, build, deploy pipeline
- Deploy to Railway/Vercel
- Auto-deploy on push
```

### Month 3: Infrastructure
```
Week 1-2: Terraform basics
- Resources, variables, outputs
- VPC, EC2, RDS

Week 3-4: Deploy infrastructure
- Create infrastructure as code
- Manage state
- Destroy & recreate safely
```

### Month 4: Monitoring & Ops
```
Week 1-2: Prometheus + Grafana
- Metrics collection
- Dashboard creation
- PromQL queries

Week 3-4: Logging + Alerting
- ELK stack setup
- Log parsing
- Alert rules
```

**Total: 4 months to junior DevOps level**

---

## 💡 DevOps Best Practices 2026

✅ **Infrastructure as Code** - Everything in code
✅ **Immutable Deployments** - Never change running servers
✅ **Automated Testing** - Tests in CI pipeline
✅ **Continuous Deployment** - Deploy on every merge
✅ **Monitoring Everything** - Metrics, logs, traces
✅ **Security First** - Scan, audit, automate
✅ **Documentation** - README + Architecture diagrams
✅ **Disaster Recovery** - Regular backups, RTO/RPO planning
✅ **Cost Optimization** - Monitor cloud spending
✅ **Team Communication** - Document decisions in PR

---

## 🚀 Quick Start: Deploy Today

```bash
# 1. Containerize app
docker build -t my-app .
docker run -p 5000:5000 my-app

# 2. Push to registry
docker login
docker tag my-app:latest myuser/my-app:latest
docker push myuser/my-app:latest

# 3. Deploy to Railway
railway up

# 4. Setup monitoring
# Add GitHub Actions workflow for CI/CD
# Setup Grafana dashboard

# DONE! You're live!
```

---

## 📖 Resources

### Documentation
- [Docker Docs](https://docs.docker.com)
- [Kubernetes Docs](https://kubernetes.io/docs)
- [Terraform Registry](https://registry.terraform.io)
- [GitHub Actions Docs](https://docs.github.com/en/actions)

### Learning
- [FreeCodeCamp DevOps](https://www.freecodecamp.org)
- [DevOps Roadmap](https://roadmap.sh/devops)
- [Awesome DevOps](https://github.com/awesome-devops/awesome-devops)

### Communities
- [DevOps Handbook](https://itrevolution.com/the-devops-handbook)
- [Reddit r/devops](https://reddit.com/r/devops)
- [CNCF Community](https://www.cncf.io)

---

## 🎓 Conclusion

**DevOps en 2026 = Critical Skill**

- ✅ Tous les jobs le demandent
- ✅ Salaires très élevés
- ✅ Outils gratuits et excellents
- ✅ Carrière pérenne
- ✅ Bridge entre dev et ops

**Stack minimum gratuit = Docker + GitHub Actions + Terraform + Prometheus**

**Commencez avec Docker. Maîtrisez-le. Puis CI/CD. Puis Kubernetes.**

**Dans 6 mois: Junior DevOps ready!**

---

*Guide créé en février 2026*
*DevOps évolue rapidement, concepts fondamentaux restent*
