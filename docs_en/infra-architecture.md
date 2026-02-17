# Stoa -- Infrastructure Architecture (stoa-infra)

> Comprehensive infrastructure documentation for the Stoa AI Stock Analysis Platform.

---

## Table of Contents

1. [AWS Architecture](#1-aws-architecture)
2. [Architecture Diagram](#2-architecture-diagram)
3. [Docker Compose (Local Development)](#3-docker-compose-local-development)
4. [Terraform Modules](#4-terraform-modules)
5. [CI/CD Pipeline](#5-cicd-pipeline)
6. [Environment Strategy](#6-environment-strategy)
7. [Cost Estimation](#7-cost-estimation)
8. [Monitoring Stack](#8-monitoring-stack)
9. [Security](#9-security)
10. [Disaster Recovery](#10-disaster-recovery)

---

## 1. AWS Architecture

| Component | AWS Service | Purpose |
|-----------|------------|---------|
| Compute | ECS Fargate | Go server (auto-scaling) |
| Relational DB | RDS PostgreSQL 17 | Users, subscriptions, portfolios |
| Time-Series | EC2 (QuestDB) | Market data storage |
| Cache | ElastiCache Valkey | Sessions, real-time cache |
| Streaming | MSK Serverless or self-hosted Redpanda | Market data streaming |
| Search | EC2 (Typesense) | Ticker/news search |
| Storage | S3 + CloudFront | Static assets, ML models |
| Load Balancer | ALB | HTTPS + WebSocket |
| DNS | Route 53 | Domain management |
| Monitoring | Grafana Cloud / CloudWatch | Observability |
| CI/CD | GitHub Actions -> ECR -> ECS | Automated deployment |

### Service Selection Rationale

- **ECS Fargate**: Serverless containers eliminate EC2 instance management. Fargate auto-scales based on CPU/memory utilization and supports both HTTP and WebSocket connections through ALB.
- **RDS PostgreSQL 17**: Managed relational database with multi-AZ failover, automated backups, and point-in-time recovery. PostgreSQL 17 provides improved performance for JSON operations and parallel query execution.
- **QuestDB on EC2**: Purpose-built time-series database optimized for high-throughput ingestion of market data (millions of rows per second). Self-hosted on EC2 because no managed QuestDB service exists on AWS. Achieves sub-millisecond query latency for time-range scans.
- **ElastiCache Valkey**: Open-source Redis-compatible cache. Used for session storage, real-time quote caching, rate limiting, and pub/sub for WebSocket message distribution.
- **Redpanda (self-hosted) / MSK Serverless**: Kafka-compatible streaming platform for market data ingestion. Redpanda is preferred for self-hosted due to lower operational overhead (single binary, no ZooKeeper). MSK Serverless is an alternative for teams preferring fully managed infrastructure.
- **Typesense on EC2**: Typo-tolerant search engine for ticker symbols and news articles. Sub-50ms search latency. Self-hosted because no managed Typesense service exists on AWS.
- **S3 + CloudFront**: Global CDN for static assets (web app bundle, images, fonts) and ML model artifacts.

---

## 2. Architecture Diagram

```
                                    ┌──────────────┐
                                    │   Route 53   │
                                    │  stoa.ai DNS │
                                    └──────┬───────┘
                                           │
                                    ┌──────┴───────┐
                                    │  CloudFront  │
                                    │   (CDN)      │──── S3 Bucket (static assets, ML models)
                                    └──────┬───────┘
                                           │
                              ┌────────────┴────────────┐
                              │                         │
                    ┌─────────┴─────────┐    ┌─────────┴──────────┐
                    │   ALB (HTTPS)     │    │  ALB (WebSocket)   │
                    │   api.stoa.ai     │    │   ws.stoa.ai       │
                    │   Port 443        │    │   Port 443         │
                    └─────────┬─────────┘    └─────────┬──────────┘
                              │                         │
┌─────────────────────────────┴─────────────────────────┴──────────────────────┐
│                                VPC (10.0.0.0/16)                              │
│                                                                               │
│  ┌─ Public Subnets (10.0.1.0/24, 10.0.2.0/24) ────────────────────────────┐ │
│  │                                                                          │ │
│  │   ┌──────────────┐    ┌──────────────┐                                  │ │
│  │   │  NAT Gateway │    │  NAT Gateway │   (one per AZ for HA)            │ │
│  │   │    AZ-a      │    │    AZ-b      │                                  │ │
│  │   └──────┬───────┘    └──────┬───────┘                                  │ │
│  └──────────┼───────────────────┼──────────────────────────────────────────┘ │
│             │                   │                                             │
│  ┌─ Private Subnets (10.0.10.0/24, 10.0.11.0/24) ─────────────────────────┐ │
│  │                                                                          │ │
│  │   ┌─────────────────────────────────────┐                               │ │
│  │   │         ECS Fargate Cluster         │                               │ │
│  │   │                                     │                               │ │
│  │   │  ┌───────────┐  ┌───────────┐      │                               │ │
│  │   │  │  Go API   │  │  Go API   │      │   Auto-scaling:               │ │
│  │   │  │  Task 1   │  │  Task 2   │ ...  │   min=2, max=20               │ │
│  │   │  │  (1vCPU,  │  │  (1vCPU,  │      │   target CPU: 60%             │ │
│  │   │  │   2GB)    │  │   2GB)    │      │                               │ │
│  │   │  └───────────┘  └───────────┘      │                               │ │
│  │   └─────────────────────────────────────┘                               │ │
│  │                                                                          │ │
│  │   ┌──────────────┐   ┌──────────────┐   ┌──────────────┐               │ │
│  │   │   QuestDB    │   │  Typesense   │   │  Redpanda    │               │ │
│  │   │   (EC2)      │   │   (EC2)      │   │  (EC2 x3)    │               │ │
│  │   │  r6g.xlarge  │   │  c6g.large   │   │  i3.large    │               │ │
│  │   │  Time-series │   │  Search      │   │  Streaming   │               │ │
│  │   └──────────────┘   └──────────────┘   └──────────────┘               │ │
│  │                                                                          │ │
│  └──────────────────────────────────────────────────────────────────────────┘ │
│                                                                               │
│  ┌─ Data Subnets (10.0.20.0/24, 10.0.21.0/24) ────────────────────────────┐ │
│  │                                                                          │ │
│  │   ┌──────────────────┐      ┌──────────────────┐                        │ │
│  │   │  RDS PostgreSQL  │      │  ElastiCache     │                        │ │
│  │   │  17 (Multi-AZ)   │      │  Valkey          │                        │ │
│  │   │  db.r6g.large    │      │  cache.r6g.large │                        │ │
│  │   │                  │      │  (2 nodes)       │                        │ │
│  │   │  Users           │      │  Sessions        │                        │ │
│  │   │  Subscriptions   │      │  Quote Cache     │                        │ │
│  │   │  Portfolios      │      │  Rate Limits     │                        │ │
│  │   │  Alerts          │      │  Pub/Sub         │                        │ │
│  │   └──────────────────┘      └──────────────────┘                        │ │
│  │                                                                          │ │
│  └──────────────────────────────────────────────────────────────────────────┘ │
│                                                                               │
└───────────────────────────────────────────────────────────────────────────────┘

External Integrations:
  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐
  │  Market Data  │  │  News APIs   │  │  OpenAI /    │
  │  Providers    │  │  (News API,  │  │  Anthropic   │
  │  (Polygon,   │  │   Benzinga)  │  │  (AI         │
  │   Alpaca)    │  │              │  │   Analysis)  │
  └──────────────┘  └──────────────┘  └──────────────┘

CI/CD:
  GitHub Actions  -->  ECR  -->  ECS (rolling deploy)
```

---

## 3. Docker Compose (Local Development)

This `docker-compose.yml` replicates the full production architecture locally. All services are accessible from the Go application via Docker networking.

```yaml
# docker-compose.yml
version: "3.9"

services:
  # ============================================================
  # Go API Server
  # ============================================================
  api:
    build:
      context: .
      dockerfile: Dockerfile
      target: dev
    ports:
      - "8080:8080"
    environment:
      - ENV=development
      - PORT=8080
      - DATABASE_URL=postgres://stoa:stoa_dev_pass@postgres:5432/stoa?sslmode=disable
      - QUESTDB_URL=http://questdb:9000
      - QUESTDB_PG_URL=postgres://admin:quest@questdb:8812/qdb
      - VALKEY_URL=valkey:6379
      - REDPANDA_BROKERS=redpanda:9092
      - TYPESENSE_URL=http://typesense:8108
      - TYPESENSE_API_KEY=stoa_dev_typesense_key
      - JWT_SECRET=dev-jwt-secret-change-in-production
      - GOOGLE_CLIENT_ID=${GOOGLE_CLIENT_ID}
      - GOOGLE_CLIENT_SECRET=${GOOGLE_CLIENT_SECRET}
      - STRIPE_SECRET_KEY=${STRIPE_SECRET_KEY}
      - STRIPE_WEBHOOK_SECRET=${STRIPE_WEBHOOK_SECRET}
      - OPENAI_API_KEY=${OPENAI_API_KEY}
    volumes:
      - .:/app
    depends_on:
      postgres:
        condition: service_healthy
      questdb:
        condition: service_healthy
      valkey:
        condition: service_healthy
      redpanda:
        condition: service_healthy
      typesense:
        condition: service_started
    networks:
      - stoa-network

  # ============================================================
  # PostgreSQL 17 - Relational data
  # ============================================================
  postgres:
    image: postgres:17-alpine
    ports:
      - "5432:5432"
    environment:
      POSTGRES_DB: stoa
      POSTGRES_USER: stoa
      POSTGRES_PASSWORD: stoa_dev_pass
    volumes:
      - postgres_data:/var/lib/postgresql/data
      - ./scripts/init-db.sql:/docker-entrypoint-initdb.d/01-init.sql
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U stoa -d stoa"]
      interval: 5s
      timeout: 5s
      retries: 5
    networks:
      - stoa-network

  # ============================================================
  # QuestDB - Time-series market data
  # ============================================================
  questdb:
    image: questdb/questdb:8.2.1
    ports:
      - "9000:9000"   # REST API & Web Console
      - "8812:8812"   # PostgreSQL wire protocol
      - "9009:9009"   # InfluxDB Line Protocol (high-throughput ingestion)
    volumes:
      - questdb_data:/var/lib/questdb
    environment:
      QDB_LOG_W_STDOUT_LEVEL: ERROR
      QDB_SHARED_WORKER_COUNT: 4
      QDB_PG_USER: admin
      QDB_PG_PASSWORD: quest
      QDB_TELEMETRY_ENABLED: "false"
    healthcheck:
      test: ["CMD", "curl", "-f", "http://localhost:9000/exec?query=SELECT%201"]
      interval: 5s
      timeout: 5s
      retries: 5
    networks:
      - stoa-network

  # ============================================================
  # Valkey - Cache, sessions, pub/sub (Redis-compatible)
  # ============================================================
  valkey:
    image: valkey/valkey:8.0-alpine
    ports:
      - "6379:6379"
    command: >
      valkey-server
      --maxmemory 256mb
      --maxmemory-policy allkeys-lru
      --appendonly yes
    volumes:
      - valkey_data:/data
    healthcheck:
      test: ["CMD", "valkey-cli", "ping"]
      interval: 5s
      timeout: 5s
      retries: 5
    networks:
      - stoa-network

  # ============================================================
  # Redpanda - Kafka-compatible streaming
  # ============================================================
  redpanda:
    image: redpandadata/redpanda:v24.3.1
    command:
      - redpanda
      - start
      - --smp 1
      - --memory 512M
      - --reserve-memory 0M
      - --overprovisioned
      - --node-id 0
      - --kafka-addr internal://0.0.0.0:9092,external://0.0.0.0:19092
      - --advertise-kafka-addr internal://redpanda:9092,external://localhost:19092
      - --pandaproxy-addr internal://0.0.0.0:8082,external://0.0.0.0:18082
      - --advertise-pandaproxy-addr internal://redpanda:8082,external://localhost:18082
      - --schema-registry-addr internal://0.0.0.0:8081,external://0.0.0.0:18081
    ports:
      - "19092:19092"  # Kafka API (external)
      - "18082:18082"  # HTTP Proxy (external)
      - "18081:18081"  # Schema Registry (external)
    volumes:
      - redpanda_data:/var/lib/redpanda/data
    healthcheck:
      test: ["CMD", "rpk", "cluster", "health"]
      interval: 10s
      timeout: 5s
      retries: 5
    networks:
      - stoa-network

  # ============================================================
  # Redpanda Console - Web UI for Redpanda
  # ============================================================
  redpanda-console:
    image: redpandadata/console:v2.8.0
    ports:
      - "8888:8080"
    environment:
      KAFKA_BROKERS: redpanda:9092
      KAFKA_SCHEMAREGISTRY_ENABLED: "true"
      KAFKA_SCHEMAREGISTRY_URLS: http://redpanda:8081
    depends_on:
      redpanda:
        condition: service_healthy
    networks:
      - stoa-network

  # ============================================================
  # Typesense - Search engine
  # ============================================================
  typesense:
    image: typesense/typesense:27.1
    ports:
      - "8108:8108"
    environment:
      TYPESENSE_DATA_DIR: /data
      TYPESENSE_API_KEY: stoa_dev_typesense_key
      TYPESENSE_ENABLE_CORS: "true"
    volumes:
      - typesense_data:/data
    networks:
      - stoa-network

  # ============================================================
  # Grafana - Monitoring dashboards (optional for local dev)
  # ============================================================
  grafana:
    image: grafana/grafana:11.4.0
    ports:
      - "3001:3000"
    environment:
      GF_SECURITY_ADMIN_PASSWORD: admin
      GF_AUTH_ANONYMOUS_ENABLED: "true"
    volumes:
      - grafana_data:/var/lib/grafana
      - ./monitoring/grafana/provisioning:/etc/grafana/provisioning
      - ./monitoring/grafana/dashboards:/var/lib/grafana/dashboards
    networks:
      - stoa-network

  # ============================================================
  # Prometheus - Metrics collection (optional for local dev)
  # ============================================================
  prometheus:
    image: prom/prometheus:v2.55.0
    ports:
      - "9090:9090"
    volumes:
      - ./monitoring/prometheus/prometheus.yml:/etc/prometheus/prometheus.yml
      - prometheus_data:/prometheus
    networks:
      - stoa-network

volumes:
  postgres_data:
  questdb_data:
  valkey_data:
  redpanda_data:
  typesense_data:
  grafana_data:
  prometheus_data:

networks:
  stoa-network:
    driver: bridge
```

### Local Development Commands

```bash
# Start all services
docker compose up -d

# Start only infrastructure (no Go app -- run Go app locally with 'go run')
docker compose up -d postgres questdb valkey redpanda typesense

# View logs
docker compose logs -f api

# Reset all data
docker compose down -v

# Rebuild Go app image
docker compose build api

# Access QuestDB console: http://localhost:9000
# Access Redpanda console: http://localhost:8888
# Access Grafana: http://localhost:3001 (admin/admin)
# Access Typesense: http://localhost:8108
```

---

## 4. Terraform Modules

The infrastructure is organized into reusable Terraform modules. Each module is self-contained with its own variables, outputs, and documentation.

```
terraform/
├── environments/
│   ├── staging/
│   │   ├── main.tf
│   │   ├── variables.tf
│   │   ├── terraform.tfvars
│   │   └── backend.tf
│   └── production/
│       ├── main.tf
│       ├── variables.tf
│       ├── terraform.tfvars
│       └── backend.tf
├── modules/
│   ├── vpc/
│   ├── ecs/
│   ├── rds/
│   ├── elasticache/
│   ├── alb/
│   ├── route53/
│   ├── s3-cloudfront/
│   ├── ecr/
│   ├── iam/
│   ├── ec2-questdb/
│   ├── ec2-typesense/
│   ├── ec2-redpanda/
│   └── secrets/
└── shared/
    └── state/                    # S3 backend for Terraform state
```

### 4.1 VPC Module

```hcl
# modules/vpc/main.tf
resource "aws_vpc" "main" {
  cidr_block           = var.vpc_cidr
  enable_dns_hostnames = true
  enable_dns_support   = true

  tags = {
    Name        = "${var.project}-${var.environment}-vpc"
    Environment = var.environment
    Project     = var.project
  }
}

# Public subnets (ALB, NAT Gateway)
resource "aws_subnet" "public" {
  count                   = length(var.availability_zones)
  vpc_id                  = aws_vpc.main.id
  cidr_block              = cidrsubnet(var.vpc_cidr, 8, count.index + 1)
  availability_zone       = var.availability_zones[count.index]
  map_public_ip_on_launch = true

  tags = {
    Name = "${var.project}-${var.environment}-public-${var.availability_zones[count.index]}"
    Type = "public"
  }
}

# Private subnets (ECS Fargate, EC2 instances)
resource "aws_subnet" "private" {
  count             = length(var.availability_zones)
  vpc_id            = aws_vpc.main.id
  cidr_block        = cidrsubnet(var.vpc_cidr, 8, count.index + 10)
  availability_zone = var.availability_zones[count.index]

  tags = {
    Name = "${var.project}-${var.environment}-private-${var.availability_zones[count.index]}"
    Type = "private"
  }
}

# Data subnets (RDS, ElastiCache)
resource "aws_subnet" "data" {
  count             = length(var.availability_zones)
  vpc_id            = aws_vpc.main.id
  cidr_block        = cidrsubnet(var.vpc_cidr, 8, count.index + 20)
  availability_zone = var.availability_zones[count.index]

  tags = {
    Name = "${var.project}-${var.environment}-data-${var.availability_zones[count.index]}"
    Type = "data"
  }
}

# Internet Gateway
resource "aws_internet_gateway" "main" {
  vpc_id = aws_vpc.main.id
  tags   = { Name = "${var.project}-${var.environment}-igw" }
}

# NAT Gateways (one per AZ for high availability)
resource "aws_eip" "nat" {
  count  = length(var.availability_zones)
  domain = "vpc"
  tags   = { Name = "${var.project}-${var.environment}-nat-eip-${count.index}" }
}

resource "aws_nat_gateway" "main" {
  count         = length(var.availability_zones)
  allocation_id = aws_eip.nat[count.index].id
  subnet_id     = aws_subnet.public[count.index].id
  tags          = { Name = "${var.project}-${var.environment}-nat-${count.index}" }
}

# Route tables
resource "aws_route_table" "public" {
  vpc_id = aws_vpc.main.id

  route {
    cidr_block = "0.0.0.0/0"
    gateway_id = aws_internet_gateway.main.id
  }

  tags = { Name = "${var.project}-${var.environment}-public-rt" }
}

resource "aws_route_table" "private" {
  count  = length(var.availability_zones)
  vpc_id = aws_vpc.main.id

  route {
    cidr_block     = "0.0.0.0/0"
    nat_gateway_id = aws_nat_gateway.main[count.index].id
  }

  tags = { Name = "${var.project}-${var.environment}-private-rt-${count.index}" }
}
```

### 4.2 ECS Module

```hcl
# modules/ecs/main.tf
resource "aws_ecs_cluster" "main" {
  name = "${var.project}-${var.environment}-cluster"

  setting {
    name  = "containerInsights"
    value = "enabled"
  }
}

resource "aws_ecs_task_definition" "api" {
  family                   = "${var.project}-${var.environment}-api"
  network_mode             = "awsvpc"
  requires_compatibilities = ["FARGATE"]
  cpu                      = var.task_cpu
  memory                   = var.task_memory
  execution_role_arn       = var.execution_role_arn
  task_role_arn            = var.task_role_arn

  container_definitions = jsonencode([
    {
      name      = "api"
      image     = "${var.ecr_repository_url}:${var.image_tag}"
      essential = true
      portMappings = [
        {
          containerPort = 8080
          protocol      = "tcp"
        }
      ]
      environment = [
        { name = "ENV", value = var.environment },
        { name = "PORT", value = "8080" },
      ]
      secrets = [
        { name = "DATABASE_URL", valueFrom = "${var.secrets_arn}:DATABASE_URL::" },
        { name = "QUESTDB_URL", valueFrom = "${var.secrets_arn}:QUESTDB_URL::" },
        { name = "VALKEY_URL", valueFrom = "${var.secrets_arn}:VALKEY_URL::" },
        { name = "JWT_SECRET", valueFrom = "${var.secrets_arn}:JWT_SECRET::" },
        { name = "STRIPE_SECRET_KEY", valueFrom = "${var.secrets_arn}:STRIPE_SECRET_KEY::" },
        { name = "OPENAI_API_KEY", valueFrom = "${var.secrets_arn}:OPENAI_API_KEY::" },
      ]
      logConfiguration = {
        logDriver = "awslogs"
        options = {
          awslogs-group         = "/ecs/${var.project}-${var.environment}-api"
          awslogs-region        = var.aws_region
          awslogs-stream-prefix = "ecs"
        }
      }
      healthCheck = {
        command     = ["CMD-SHELL", "curl -f http://localhost:8080/health || exit 1"]
        interval    = 30
        timeout     = 5
        retries     = 3
        startPeriod = 60
      }
    }
  ])
}

resource "aws_ecs_service" "api" {
  name            = "${var.project}-${var.environment}-api"
  cluster         = aws_ecs_cluster.main.id
  task_definition = aws_ecs_task_definition.api.arn
  desired_count   = var.desired_count
  launch_type     = "FARGATE"

  network_configuration {
    subnets          = var.private_subnet_ids
    security_groups  = [var.ecs_security_group_id]
    assign_public_ip = false
  }

  load_balancer {
    target_group_arn = var.target_group_arn
    container_name   = "api"
    container_port   = 8080
  }

  deployment_configuration {
    maximum_percent         = 200
    minimum_healthy_percent = 100
  }

  deployment_circuit_breaker {
    enable   = true
    rollback = true
  }
}

# Auto-scaling
resource "aws_appautoscaling_target" "api" {
  max_capacity       = var.max_count
  min_capacity       = var.min_count
  resource_id        = "service/${aws_ecs_cluster.main.name}/${aws_ecs_service.api.name}"
  scalable_dimension = "ecs:service:DesiredCount"
  service_namespace  = "ecs"
}

resource "aws_appautoscaling_policy" "cpu" {
  name               = "${var.project}-${var.environment}-cpu-scaling"
  policy_type        = "TargetTrackingScaling"
  resource_id        = aws_appautoscaling_target.api.resource_id
  scalable_dimension = aws_appautoscaling_target.api.scalable_dimension
  service_namespace  = aws_appautoscaling_target.api.service_namespace

  target_tracking_scaling_policy_configuration {
    predefined_metric_specification {
      predefined_metric_type = "ECSServiceAverageCPUUtilization"
    }
    target_value       = 60.0
    scale_in_cooldown  = 300
    scale_out_cooldown = 60
  }
}

resource "aws_appautoscaling_policy" "memory" {
  name               = "${var.project}-${var.environment}-memory-scaling"
  policy_type        = "TargetTrackingScaling"
  resource_id        = aws_appautoscaling_target.api.resource_id
  scalable_dimension = aws_appautoscaling_target.api.scalable_dimension
  service_namespace  = aws_appautoscaling_target.api.service_namespace

  target_tracking_scaling_policy_configuration {
    predefined_metric_specification {
      predefined_metric_type = "ECSServiceAverageMemoryUtilization"
    }
    target_value       = 70.0
    scale_in_cooldown  = 300
    scale_out_cooldown = 60
  }
}
```

### 4.3 RDS Module

```hcl
# modules/rds/main.tf
resource "aws_db_subnet_group" "main" {
  name       = "${var.project}-${var.environment}-db-subnet"
  subnet_ids = var.data_subnet_ids

  tags = { Name = "${var.project}-${var.environment}-db-subnet-group" }
}

resource "aws_db_instance" "main" {
  identifier = "${var.project}-${var.environment}-postgres"

  engine         = "postgres"
  engine_version = "17.2"
  instance_class = var.instance_class   # db.r6g.large for prod

  allocated_storage     = var.allocated_storage
  max_allocated_storage = var.max_allocated_storage
  storage_type          = "gp3"
  storage_encrypted     = true

  db_name  = "stoa"
  username = "stoa_admin"
  password = var.db_password   # From AWS Secrets Manager

  multi_az               = var.multi_az
  db_subnet_group_name   = aws_db_subnet_group.main.name
  vpc_security_group_ids = [var.db_security_group_id]

  backup_retention_period = var.environment == "production" ? 30 : 7
  backup_window           = "03:00-04:00"
  maintenance_window      = "Mon:04:00-Mon:05:00"

  deletion_protection = var.environment == "production"
  skip_final_snapshot = var.environment != "production"

  performance_insights_enabled = true
  monitoring_interval          = 60
  monitoring_role_arn          = var.enhanced_monitoring_role_arn

  parameter_group_name = aws_db_parameter_group.main.name

  tags = {
    Name        = "${var.project}-${var.environment}-postgres"
    Environment = var.environment
  }
}

resource "aws_db_parameter_group" "main" {
  family = "postgres17"
  name   = "${var.project}-${var.environment}-pg-params"

  parameter {
    name  = "log_min_duration_statement"
    value = "1000"   # Log queries slower than 1s
  }

  parameter {
    name  = "shared_preload_libraries"
    value = "pg_stat_statements"
  }

  parameter {
    name  = "max_connections"
    value = "200"
  }
}
```

### 4.4 ElastiCache Module

```hcl
# modules/elasticache/main.tf
resource "aws_elasticache_subnet_group" "main" {
  name       = "${var.project}-${var.environment}-cache-subnet"
  subnet_ids = var.data_subnet_ids
}

resource "aws_elasticache_replication_group" "main" {
  replication_group_id = "${var.project}-${var.environment}-valkey"
  description          = "Valkey cluster for ${var.project} ${var.environment}"

  engine         = "valkey"
  engine_version = "8.0"
  node_type      = var.node_type   # cache.r6g.large for prod

  num_cache_clusters = var.num_cache_clusters   # 2 for prod (primary + replica)

  port                 = 6379
  subnet_group_name    = aws_elasticache_subnet_group.main.name
  security_group_ids   = [var.cache_security_group_id]
  parameter_group_name = "default.valkey8"

  automatic_failover_enabled = var.environment == "production"
  multi_az_enabled           = var.environment == "production"

  at_rest_encryption_enabled = true
  transit_encryption_enabled = true

  snapshot_retention_limit = var.environment == "production" ? 7 : 1
  snapshot_window          = "02:00-03:00"
  maintenance_window       = "Mon:03:00-Mon:04:00"

  tags = {
    Name        = "${var.project}-${var.environment}-valkey"
    Environment = var.environment
  }
}
```

### 4.5 ALB Module

```hcl
# modules/alb/main.tf
resource "aws_lb" "main" {
  name               = "${var.project}-${var.environment}-alb"
  internal           = false
  load_balancer_type = "application"
  security_groups    = [var.alb_security_group_id]
  subnets            = var.public_subnet_ids

  enable_deletion_protection = var.environment == "production"

  tags = { Name = "${var.project}-${var.environment}-alb" }
}

# HTTPS Listener
resource "aws_lb_listener" "https" {
  load_balancer_arn = aws_lb.main.arn
  port              = "443"
  protocol          = "HTTPS"
  ssl_policy        = "ELBSecurityPolicy-TLS13-1-2-2021-06"
  certificate_arn   = var.certificate_arn

  default_action {
    type             = "forward"
    target_group_arn = aws_lb_target_group.api.arn
  }
}

# HTTP -> HTTPS redirect
resource "aws_lb_listener" "http_redirect" {
  load_balancer_arn = aws_lb.main.arn
  port              = "80"
  protocol          = "HTTP"

  default_action {
    type = "redirect"
    redirect {
      port        = "443"
      protocol    = "HTTPS"
      status_code = "HTTP_301"
    }
  }
}

# Target group for API
resource "aws_lb_target_group" "api" {
  name        = "${var.project}-${var.environment}-api-tg"
  port        = 8080
  protocol    = "HTTP"
  vpc_id      = var.vpc_id
  target_type = "ip"   # Required for Fargate

  health_check {
    enabled             = true
    healthy_threshold   = 3
    unhealthy_threshold = 3
    interval            = 30
    matcher             = "200"
    path                = "/health"
    port                = "traffic-port"
    protocol            = "HTTP"
    timeout             = 5
  }

  # Enable sticky sessions for WebSocket
  stickiness {
    enabled         = true
    type            = "lb_cookie"
    cookie_duration = 86400
  }

  deregistration_delay = 30
}
```

### 4.6 S3 + CloudFront Module

```hcl
# modules/s3-cloudfront/main.tf
resource "aws_s3_bucket" "static" {
  bucket = "${var.project}-${var.environment}-static"
  tags   = { Name = "${var.project}-${var.environment}-static" }
}

resource "aws_s3_bucket_versioning" "static" {
  bucket = aws_s3_bucket.static.id
  versioning_configuration {
    status = "Enabled"
  }
}

resource "aws_s3_bucket_server_side_encryption_configuration" "static" {
  bucket = aws_s3_bucket.static.id
  rule {
    apply_server_side_encryption_by_default {
      sse_algorithm = "AES256"
    }
  }
}

resource "aws_cloudfront_distribution" "cdn" {
  origin {
    domain_name              = aws_s3_bucket.static.bucket_regional_domain_name
    origin_id                = "s3-static"
    origin_access_control_id = aws_cloudfront_origin_access_control.s3.id
  }

  enabled             = true
  is_ipv6_enabled     = true
  default_root_object = "index.html"
  aliases             = [var.cdn_domain]   # e.g., cdn.stoa.ai

  default_cache_behavior {
    allowed_methods  = ["GET", "HEAD", "OPTIONS"]
    cached_methods   = ["GET", "HEAD"]
    target_origin_id = "s3-static"

    forwarded_values {
      query_string = false
      cookies { forward = "none" }
    }

    viewer_protocol_policy = "redirect-to-https"
    compress               = true
    min_ttl                = 0
    default_ttl            = 86400
    max_ttl                = 31536000
  }

  restrictions {
    geo_restriction { restriction_type = "none" }
  }

  viewer_certificate {
    acm_certificate_arn      = var.certificate_arn
    ssl_support_method       = "sni-only"
    minimum_protocol_version = "TLSv1.2_2021"
  }

  tags = { Name = "${var.project}-${var.environment}-cdn" }
}
```

### 4.7 Environment Composition (Production)

```hcl
# environments/production/main.tf
terraform {
  required_version = ">= 1.9"

  backend "s3" {
    bucket         = "stoa-terraform-state"
    key            = "production/terraform.tfstate"
    region         = "us-east-1"
    dynamodb_table = "stoa-terraform-locks"
    encrypt        = true
  }
}

provider "aws" {
  region = var.aws_region

  default_tags {
    tags = {
      Project     = "stoa"
      Environment = "production"
      ManagedBy   = "terraform"
    }
  }
}

module "vpc" {
  source             = "../../modules/vpc"
  project            = "stoa"
  environment        = "production"
  vpc_cidr           = "10.0.0.0/16"
  availability_zones = ["us-east-1a", "us-east-1b"]
}

module "ecr" {
  source      = "../../modules/ecr"
  project     = "stoa"
  environment = "production"
}

module "alb" {
  source               = "../../modules/alb"
  project              = "stoa"
  environment          = "production"
  vpc_id               = module.vpc.vpc_id
  public_subnet_ids    = module.vpc.public_subnet_ids
  alb_security_group_id = module.vpc.alb_security_group_id
  certificate_arn      = var.certificate_arn
}

module "ecs" {
  source                = "../../modules/ecs"
  project               = "stoa"
  environment           = "production"
  aws_region            = var.aws_region
  private_subnet_ids    = module.vpc.private_subnet_ids
  ecs_security_group_id = module.vpc.ecs_security_group_id
  target_group_arn      = module.alb.target_group_arn
  ecr_repository_url    = module.ecr.repository_url
  image_tag             = var.image_tag
  execution_role_arn    = module.iam.ecs_execution_role_arn
  task_role_arn         = module.iam.ecs_task_role_arn
  secrets_arn           = module.secrets.secret_arn
  task_cpu              = 1024    # 1 vCPU
  task_memory           = 2048   # 2 GB
  desired_count         = 2
  min_count             = 2
  max_count             = 20
}

module "rds" {
  source                       = "../../modules/rds"
  project                      = "stoa"
  environment                  = "production"
  data_subnet_ids              = module.vpc.data_subnet_ids
  db_security_group_id         = module.vpc.db_security_group_id
  instance_class               = "db.r6g.large"
  allocated_storage            = 100
  max_allocated_storage        = 500
  multi_az                     = true
  db_password                  = var.db_password
  enhanced_monitoring_role_arn = module.iam.rds_monitoring_role_arn
}

module "elasticache" {
  source                  = "../../modules/elasticache"
  project                 = "stoa"
  environment             = "production"
  data_subnet_ids         = module.vpc.data_subnet_ids
  cache_security_group_id = module.vpc.cache_security_group_id
  node_type               = "cache.r6g.large"
  num_cache_clusters      = 2
}

module "s3_cloudfront" {
  source          = "../../modules/s3-cloudfront"
  project         = "stoa"
  environment     = "production"
  cdn_domain      = "cdn.stoa.ai"
  certificate_arn = var.cdn_certificate_arn
}

module "route53" {
  source           = "../../modules/route53"
  domain           = "stoa.ai"
  alb_dns_name     = module.alb.dns_name
  alb_zone_id      = module.alb.zone_id
  cdn_domain_name  = module.s3_cloudfront.cdn_domain_name
  cdn_hosted_zone  = module.s3_cloudfront.cdn_hosted_zone_id
}

module "iam" {
  source      = "../../modules/iam"
  project     = "stoa"
  environment = "production"
  secrets_arn = module.secrets.secret_arn
  ecr_arn     = module.ecr.repository_arn
  s3_arn      = module.s3_cloudfront.bucket_arn
}

module "secrets" {
  source      = "../../modules/secrets"
  project     = "stoa"
  environment = "production"
}
```

---

## 5. CI/CD Pipeline

### 5.1 Pipeline Overview

```
Push to main branch
        |
        v
GitHub Actions Triggered
        |
        ├── Lint (golangci-lint)
        ├── Unit Tests (go test ./...)
        ├── Integration Tests (docker compose)
        └── Security Scan (gosec, trivy)
        |
        v (all pass)
Build Docker Image
        |
        v
Push to Amazon ECR
        |
        v
Deploy to Staging (ECS)
        |
        v
Run E2E Tests against Staging
        |
        v (pass)
Manual Approval Gate
        |
        v
Deploy to Production (ECS rolling update)
        |
        v
Post-deploy Health Check
        |
        v
Notify Slack
```

### 5.2 GitHub Actions Workflow

```yaml
# .github/workflows/deploy.yml
name: Build, Test, Deploy

on:
  push:
    branches: [main]
  pull_request:
    branches: [main]

env:
  AWS_REGION: us-east-1
  ECR_REPOSITORY: stoa-api
  ECS_CLUSTER_STAGING: stoa-staging-cluster
  ECS_SERVICE_STAGING: stoa-staging-api
  ECS_CLUSTER_PROD: stoa-production-cluster
  ECS_SERVICE_PROD: stoa-production-api

permissions:
  id-token: write
  contents: read

jobs:
  # ============================================================
  # Lint & Static Analysis
  # ============================================================
  lint:
    name: Lint
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - uses: actions/setup-go@v5
        with:
          go-version: '1.23'

      - name: Run golangci-lint
        uses: golangci/golangci-lint-action@v6
        with:
          version: latest

      - name: Run gosec (security scanner)
        uses: securego/gosec@master
        with:
          args: ./...

  # ============================================================
  # Unit Tests
  # ============================================================
  test:
    name: Test
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - uses: actions/setup-go@v5
        with:
          go-version: '1.23'

      - name: Run unit tests
        run: go test -race -coverprofile=coverage.out -covermode=atomic ./...

      - name: Upload coverage
        uses: codecov/codecov-action@v4
        with:
          files: ./coverage.out

  # ============================================================
  # Integration Tests
  # ============================================================
  integration-test:
    name: Integration Tests
    runs-on: ubuntu-latest
    services:
      postgres:
        image: postgres:17-alpine
        env:
          POSTGRES_DB: stoa_test
          POSTGRES_USER: stoa
          POSTGRES_PASSWORD: test_pass
        ports:
          - 5432:5432
        options: --health-cmd pg_isready --health-interval 5s --health-timeout 5s --health-retries 5

      valkey:
        image: valkey/valkey:8.0-alpine
        ports:
          - 6379:6379
        options: --health-cmd "valkey-cli ping" --health-interval 5s --health-timeout 5s --health-retries 5

    steps:
      - uses: actions/checkout@v4

      - uses: actions/setup-go@v5
        with:
          go-version: '1.23'

      - name: Run integration tests
        env:
          DATABASE_URL: postgres://stoa:test_pass@localhost:5432/stoa_test?sslmode=disable
          VALKEY_URL: localhost:6379
        run: go test -tags=integration -race ./...

  # ============================================================
  # Build & Push Docker Image
  # ============================================================
  build:
    name: Build & Push
    needs: [lint, test, integration-test]
    if: github.ref == 'refs/heads/main'
    runs-on: ubuntu-latest
    outputs:
      image_tag: ${{ steps.meta.outputs.tags }}

    steps:
      - uses: actions/checkout@v4

      - name: Configure AWS credentials
        uses: aws-actions/configure-aws-credentials@v4
        with:
          role-to-assume: ${{ secrets.AWS_DEPLOY_ROLE_ARN }}
          aws-region: ${{ env.AWS_REGION }}

      - name: Login to Amazon ECR
        id: login-ecr
        uses: aws-actions/amazon-ecr-login@v2

      - name: Docker meta
        id: meta
        uses: docker/metadata-action@v5
        with:
          images: ${{ steps.login-ecr.outputs.registry }}/${{ env.ECR_REPOSITORY }}
          tags: |
            type=sha,prefix=
            type=raw,value=latest

      - name: Build and push
        uses: docker/build-push-action@v6
        with:
          context: .
          push: true
          tags: ${{ steps.meta.outputs.tags }}
          cache-from: type=gha
          cache-to: type=gha,mode=max

      - name: Scan image with Trivy
        uses: aquasecurity/trivy-action@master
        with:
          image-ref: ${{ steps.login-ecr.outputs.registry }}/${{ env.ECR_REPOSITORY }}:latest
          format: 'sarif'
          output: 'trivy-results.sarif'

  # ============================================================
  # Deploy to Staging
  # ============================================================
  deploy-staging:
    name: Deploy to Staging
    needs: [build]
    runs-on: ubuntu-latest
    environment: staging

    steps:
      - uses: actions/checkout@v4

      - name: Configure AWS credentials
        uses: aws-actions/configure-aws-credentials@v4
        with:
          role-to-assume: ${{ secrets.AWS_DEPLOY_ROLE_ARN }}
          aws-region: ${{ env.AWS_REGION }}

      - name: Login to Amazon ECR
        id: login-ecr
        uses: aws-actions/amazon-ecr-login@v2

      - name: Update ECS service
        run: |
          aws ecs update-service \
            --cluster ${{ env.ECS_CLUSTER_STAGING }} \
            --service ${{ env.ECS_SERVICE_STAGING }} \
            --force-new-deployment

      - name: Wait for deployment
        run: |
          aws ecs wait services-stable \
            --cluster ${{ env.ECS_CLUSTER_STAGING }} \
            --services ${{ env.ECS_SERVICE_STAGING }}

      - name: Health check
        run: |
          for i in {1..10}; do
            STATUS=$(curl -s -o /dev/null -w "%{http_code}" https://staging-api.stoa.ai/health)
            if [ "$STATUS" = "200" ]; then
              echo "Staging health check passed"
              exit 0
            fi
            echo "Attempt $i: status $STATUS, retrying..."
            sleep 10
          done
          echo "Staging health check failed"
          exit 1

  # ============================================================
  # Deploy to Production
  # ============================================================
  deploy-production:
    name: Deploy to Production
    needs: [deploy-staging]
    runs-on: ubuntu-latest
    environment: production   # Requires manual approval in GitHub

    steps:
      - uses: actions/checkout@v4

      - name: Configure AWS credentials
        uses: aws-actions/configure-aws-credentials@v4
        with:
          role-to-assume: ${{ secrets.AWS_DEPLOY_ROLE_ARN }}
          aws-region: ${{ env.AWS_REGION }}

      - name: Login to Amazon ECR
        id: login-ecr
        uses: aws-actions/amazon-ecr-login@v2

      - name: Update ECS service
        run: |
          aws ecs update-service \
            --cluster ${{ env.ECS_CLUSTER_PROD }} \
            --service ${{ env.ECS_SERVICE_PROD }} \
            --force-new-deployment

      - name: Wait for deployment
        run: |
          aws ecs wait services-stable \
            --cluster ${{ env.ECS_CLUSTER_PROD }} \
            --services ${{ env.ECS_SERVICE_PROD }}

      - name: Production health check
        run: |
          for i in {1..15}; do
            STATUS=$(curl -s -o /dev/null -w "%{http_code}" https://api.stoa.ai/health)
            if [ "$STATUS" = "200" ]; then
              echo "Production health check passed"
              exit 0
            fi
            echo "Attempt $i: status $STATUS, retrying..."
            sleep 10
          done
          echo "Production health check failed"
          exit 1

      - name: Notify Slack
        if: always()
        uses: slackapi/slack-github-action@v2.0.0
        with:
          webhook: ${{ secrets.SLACK_WEBHOOK_URL }}
          webhook-type: incoming-webhook
          payload: |
            {
              "text": "Production deploy ${{ job.status }}: ${{ github.sha }}"
            }
```

---

## 6. Environment Strategy

### 6.1 Environment Overview

| Environment | Purpose | Infrastructure | Access |
|-------------|---------|---------------|--------|
| **Development** | Local development & debugging | Docker Compose on developer machine | localhost |
| **Staging** | Pre-production testing, QA | AWS (smaller instances, single AZ) | staging.stoa.ai |
| **Production** | Live user-facing | AWS (full scale, multi-AZ) | stoa.ai |

### 6.2 Environment Comparison

| Resource | Development | Staging | Production |
|----------|-------------|---------|------------|
| Compute | `go run` locally | 1x Fargate (0.5 vCPU, 1GB) | 2-20x Fargate (1 vCPU, 2GB) |
| PostgreSQL | Docker (latest) | db.t4g.medium, single-AZ | db.r6g.large, multi-AZ |
| QuestDB | Docker | t3.medium EC2 | r6g.xlarge EC2 |
| Valkey | Docker | cache.t4g.medium, 1 node | cache.r6g.large, 2 nodes |
| Redpanda | Docker (single node) | t3.medium EC2 (1 node) | i3.large EC2 (3 nodes) |
| Typesense | Docker | t3.small EC2 | c6g.large EC2 |
| S3/CDN | Local filesystem | S3 + CloudFront | S3 + CloudFront |
| SSL | Self-signed / none | ACM (auto-renewed) | ACM (auto-renewed) |
| Monitoring | Prometheus + Grafana (Docker) | Grafana Cloud (free tier) | Grafana Cloud (pro) |
| Backups | None | Daily, 7-day retention | Continuous, 30-day retention |

### 6.3 Configuration Management

Environment-specific configuration is managed through:

1. **AWS Secrets Manager**: Sensitive values (database passwords, API keys, JWT secrets)
2. **Terraform `.tfvars` files**: Infrastructure sizing (instance types, counts)
3. **ECS Task Definition environment variables**: Non-sensitive runtime config
4. **GitHub Actions environment secrets**: CI/CD credentials

```bash
# Example: Promoting from staging to production
# 1. Staging deploys automatically on merge to main
# 2. Run E2E tests against staging
# 3. Manual approval gate in GitHub Actions
# 4. Same Docker image tag deploys to production
```

---

## 7. Cost Estimation

All estimates are monthly costs in USD. Assumes `us-east-1` region pricing as of early 2026.

### 7.1 Development Environment

| Service | Specification | Monthly Cost |
|---------|--------------|-------------|
| AWS account overhead (Route53, etc.) | 1 hosted zone | $0.50 |
| S3 (minimal) | < 1GB | $0.02 |
| ECR (image storage) | ~2GB | $0.20 |
| **Total** | | **~$1/mo** |

> Development runs locally via Docker Compose at no AWS cost. The minimal AWS cost is for shared infrastructure (DNS, container registry).

### 7.2 Staging Environment

| Service | Specification | Monthly Cost |
|---------|--------------|-------------|
| ECS Fargate | 1 task (0.5 vCPU, 1GB) | ~$15 |
| RDS PostgreSQL | db.t4g.medium, single-AZ, 50GB | ~$55 |
| EC2 (QuestDB) | t3.medium | ~$30 |
| EC2 (Typesense) | t3.small | ~$15 |
| EC2 (Redpanda) | t3.medium | ~$30 |
| ElastiCache Valkey | cache.t4g.medium, 1 node | ~$45 |
| ALB | 1 ALB | ~$25 |
| NAT Gateway | 1 (single AZ) | ~$32 |
| S3 + CloudFront | Minimal usage | ~$5 |
| CloudWatch Logs | ~5GB/mo | ~$3 |
| Secrets Manager | ~10 secrets | ~$5 |
| **Total** | | **~$260/mo** |

### 7.3 Production (1K Users)

| Service | Specification | Monthly Cost |
|---------|--------------|-------------|
| ECS Fargate | 2 tasks (1 vCPU, 2GB each) | ~$120 |
| RDS PostgreSQL | db.r6g.large, multi-AZ, 100GB | ~$370 |
| EC2 (QuestDB) | r6g.xlarge | ~$150 |
| EC2 (Typesense) | c6g.large | ~$80 |
| EC2 (Redpanda) | i3.large x3 | ~$350 |
| ElastiCache Valkey | cache.r6g.large, 2 nodes | ~$250 |
| ALB | 1 ALB + traffic | ~$40 |
| NAT Gateway | 2 (multi-AZ) | ~$64 |
| S3 + CloudFront | ~50GB storage, ~100GB transfer | ~$20 |
| CloudWatch Logs | ~20GB/mo | ~$10 |
| Secrets Manager | ~15 secrets | ~$7 |
| Route 53 | Hosted zone + queries | ~$2 |
| ACM | Free | $0 |
| **Total** | | **~$1,463/mo** |

### 7.4 Production (10K Users)

| Service | Specification | Monthly Cost |
|---------|--------------|-------------|
| ECS Fargate | 4-8 tasks (1 vCPU, 2GB) | ~$400 |
| RDS PostgreSQL | db.r6g.xlarge, multi-AZ, 250GB | ~$720 |
| EC2 (QuestDB) | r6g.2xlarge | ~$300 |
| EC2 (Typesense) | c6g.xlarge | ~$160 |
| EC2 (Redpanda) | i3.xlarge x3 | ~$700 |
| ElastiCache Valkey | cache.r6g.xlarge, 2 nodes | ~$500 |
| ALB | 1 ALB + higher traffic | ~$80 |
| NAT Gateway | 2 (multi-AZ) + data | ~$100 |
| S3 + CloudFront | ~200GB storage, ~1TB transfer | ~$120 |
| CloudWatch / Grafana Cloud | Pro tier | ~$100 |
| Secrets Manager + misc | | ~$20 |
| **Total** | | **~$3,200/mo** |

### 7.5 Production (100K Users)

| Service | Specification | Monthly Cost |
|---------|--------------|-------------|
| ECS Fargate | 10-20 tasks (2 vCPU, 4GB) | ~$2,400 |
| RDS PostgreSQL | db.r6g.2xlarge, multi-AZ, 1TB, read replica | ~$2,200 |
| EC2 (QuestDB) | r6g.4xlarge, EBS io2 | ~$800 |
| EC2 (Typesense) | c6g.2xlarge, HA cluster (3 nodes) | ~$900 |
| EC2 (Redpanda) | i3.2xlarge x3 | ~$1,800 |
| ElastiCache Valkey | cache.r6g.2xlarge, 3 nodes | ~$1,800 |
| ALB | 2 ALBs (API + WS) + high traffic | ~$300 |
| NAT Gateway | 2 + significant data transfer | ~$250 |
| S3 + CloudFront | ~1TB storage, ~10TB transfer | ~$900 |
| Grafana Cloud Pro | Full stack observability | ~$300 |
| WAF | Web Application Firewall | ~$100 |
| Misc (Secrets, Route53, ACM) | | ~$50 |
| **Total** | | **~$11,800/mo** |

### 7.6 Cost Optimization Strategies

| Strategy | Savings | When to Apply |
|----------|---------|--------------|
| Reserved Instances (1-year) for RDS, EC2 | 30-40% | After validating instance sizes (month 3+) |
| Savings Plans for Fargate | 20-30% | After stable task count patterns |
| Spot Instances for non-critical EC2 (staging) | 60-70% | Staging environment |
| S3 Intelligent Tiering | 10-30% on storage | Large datasets with varying access patterns |
| Right-sizing reviews | 10-20% | Monthly cost review |
| Graviton instances (ARM) | 20% | All workloads (already specified above) |

---

## 8. Monitoring Stack

### 8.1 Architecture

```
┌─────────────────────────────────────────────────────┐
│                    Grafana Cloud                     │
│                                                     │
│  ┌───────────┐  ┌────────────┐  ┌───────────────┐  │
│  │ Dashboards│  │  Alerting  │  │  Explore /    │  │
│  │           │  │  Rules     │  │  Log Search   │  │
│  └─────┬─────┘  └──────┬─────┘  └───────┬───────┘  │
│        │               │                │           │
│  ┌─────┴───────────────┴────────────────┴───────┐   │
│  │            Grafana Data Sources               │   │
│  └──────┬──────────────┬────────────────┬───────┘   │
└─────────┼──────────────┼────────────────┼───────────┘
          │              │                │
   ┌──────┴──────┐ ┌────┴──────┐ ┌──────┴───────┐
   │ Prometheus  │ │   Loki    │ │  CloudWatch  │
   │ (Metrics)   │ │  (Logs)   │ │   (AWS)      │
   └──────┬──────┘ └────┬──────┘ └──────┬───────┘
          │              │                │
   ┌──────┴──────────────┴────────────────┴───────┐
   │              ECS Fargate Tasks                │
   │                                               │
   │  Go App  -->  /metrics (Prometheus format)    │
   │  Go App  -->  stdout (JSON structured logs)   │
   └───────────────────────────────────────────────┘
```

### 8.2 Application Metrics

The Go server exposes Prometheus-format metrics at `/metrics`:

| Metric | Type | Description |
|--------|------|-------------|
| `stoa_http_requests_total` | Counter | Total HTTP requests by method, path, status |
| `stoa_http_request_duration_seconds` | Histogram | Request latency distribution |
| `stoa_ws_connections_active` | Gauge | Currently active WebSocket connections |
| `stoa_ws_messages_total` | Counter | WebSocket messages sent/received |
| `stoa_db_query_duration_seconds` | Histogram | Database query latency |
| `stoa_cache_hits_total` | Counter | Valkey cache hit/miss by key pattern |
| `stoa_market_data_ingestion_rate` | Gauge | Market data events ingested per second |
| `stoa_ai_analysis_duration_seconds` | Histogram | AI analysis generation time |
| `stoa_subscription_active_users` | Gauge | Active subscribers by tier |
| `stoa_billing_events_total` | Counter | Billing events (success, failure, refund) |

### 8.3 Grafana Dashboards

| Dashboard | Panels | Purpose |
|-----------|--------|---------|
| **API Overview** | Request rate, error rate, p50/p95/p99 latency, active connections | Service health at a glance |
| **WebSocket** | Active connections, message throughput, connection duration, reconnection rate | Real-time feature health |
| **Database** | Query latency, connection pool, slow queries, replication lag | Database performance |
| **Cache** | Hit rate, memory usage, evictions, key count | Cache effectiveness |
| **Market Data** | Ingestion rate, pipeline lag, QuestDB query time | Data pipeline health |
| **Business** | Active users, subscription conversions, revenue, churn | Business metrics |
| **Infrastructure** | CPU, memory, network I/O per service, disk usage | Resource utilization |

### 8.4 Structured Logging

All application logs are JSON-formatted for machine parsing:

```json
{
  "timestamp": "2026-02-17T10:30:45.123Z",
  "level": "info",
  "msg": "HTTP request completed",
  "method": "GET",
  "path": "/v1/stocks/AAPL/quote",
  "status": 200,
  "duration_ms": 45,
  "user_id": "usr_abc123",
  "request_id": "req_xyz789",
  "ip": "203.0.113.42",
  "user_agent": "StoaAndroid/2.1.0"
}
```

Log levels and their usage:

| Level | Usage |
|-------|-------|
| `debug` | Detailed debugging (disabled in production) |
| `info` | Normal operations (request completed, user action, scheduled job) |
| `warn` | Recoverable issues (retry succeeded, rate limit approaching, deprecated API usage) |
| `error` | Failures requiring attention (database error, external API failure, payment failure) |
| `fatal` | Unrecoverable errors (app cannot start, critical config missing) |

### 8.5 Alerting Rules

| Alert | Condition | Severity | Notification |
|-------|-----------|----------|-------------|
| High Error Rate | 5xx rate > 5% for 5 minutes | Critical | Slack + PagerDuty |
| High Latency | p95 > 2s for 5 minutes | Warning | Slack |
| Service Down | Health check fails 3 times | Critical | Slack + PagerDuty |
| WebSocket Spike | Reconnection rate > 100/min | Warning | Slack |
| Database Connection Pool | Active connections > 80% | Warning | Slack |
| Database Replication Lag | Lag > 30s | Critical | Slack + PagerDuty |
| Cache Eviction Rate | Evictions > 1000/min | Warning | Slack |
| Disk Usage | > 80% on any volume | Warning | Slack |
| Market Data Lag | Pipeline delay > 5s | Critical | Slack + PagerDuty |
| Certificate Expiry | < 30 days to expiry | Warning | Slack + Email |
| Cost Anomaly | Daily spend > 2x average | Warning | Slack + Email |

---

## 9. Security

### 9.1 Network Security

#### VPC Design

- **Public subnets**: Only ALB and NAT Gateways have public IP addresses.
- **Private subnets**: ECS tasks, EC2 instances (QuestDB, Typesense, Redpanda) have no public access. All outbound traffic goes through NAT Gateways.
- **Data subnets**: RDS and ElastiCache are in isolated subnets with no route to the internet.

#### Security Groups

| Security Group | Inbound Rules | Outbound Rules |
|---------------|---------------|----------------|
| ALB | 80/443 from `0.0.0.0/0` | All traffic to VPC |
| ECS Tasks | 8080 from ALB SG only | All traffic (via NAT) |
| RDS | 5432 from ECS SG only | None |
| ElastiCache | 6379 from ECS SG only | None |
| QuestDB | 9000, 8812, 9009 from ECS SG only | None |
| Typesense | 8108 from ECS SG only | None |
| Redpanda | 9092, 8082, 8081 from ECS SG only | Redpanda SG (inter-node) |

### 9.2 IAM Roles

| Role | Purpose | Key Permissions |
|------|---------|-----------------|
| ECS Execution Role | Pull images, read secrets | `ecr:GetDownloadUrlForLayer`, `secretsmanager:GetSecretValue`, `logs:PutLogEvents` |
| ECS Task Role | Application runtime permissions | `s3:GetObject`, `s3:PutObject`, `sqs:SendMessage` |
| CI/CD Deploy Role | GitHub Actions deployment | `ecr:PushImage`, `ecs:UpdateService`, `ecs:DescribeServices` |
| RDS Monitoring Role | Enhanced monitoring | `monitoring:PutMetricData` |

All roles follow the principle of least privilege. No wildcard (`*`) resource permissions are used.

### 9.3 Secrets Management

All sensitive configuration is stored in **AWS Secrets Manager**:

| Secret | Key | Rotation |
|--------|-----|----------|
| Database credentials | `stoa/{env}/database` | 90 days (automatic) |
| JWT signing key | `stoa/{env}/jwt-secret` | Manual (on compromise) |
| Stripe API key | `stoa/{env}/stripe` | Manual |
| OpenAI API key | `stoa/{env}/openai` | Manual |
| Google OAuth credentials | `stoa/{env}/google-oauth` | Manual |
| Typesense API key | `stoa/{env}/typesense` | Manual |

ECS tasks access secrets at runtime via the `secrets` field in the task definition, which injects them as environment variables without storing them in the image or task definition.

### 9.4 SSL/TLS

- **ALB termination**: All HTTPS traffic terminates at the ALB using ACM-managed certificates (auto-renewed).
- **Internal traffic**: Communication within the VPC is unencrypted (within trusted network boundary), except:
  - ElastiCache Valkey: Transit encryption enabled (TLS).
  - RDS PostgreSQL: SSL enforced via `rds.force_ssl = 1` parameter.
- **WebSocket**: `wss://` only (TLS via ALB).

### 9.5 Web Application Firewall (WAF)

Applied to the ALB in production:

| Rule | Purpose |
|------|---------|
| Rate limiting | 1000 requests per 5 minutes per IP |
| AWS Managed Rules (Common) | Protection against common web exploits |
| AWS Managed Rules (SQL Injection) | SQL injection prevention |
| AWS Managed Rules (Known Bad Inputs) | Block known malicious payloads |
| IP reputation list | Block known malicious IPs |
| Geo-blocking | Optional: restrict to target markets |

### 9.6 Application-Level Security

| Measure | Implementation |
|---------|---------------|
| Authentication | JWT with RS256 signing, 15-minute access token, 30-day refresh token |
| Authorization | Role-based access control (free, plus, pro tiers) |
| Input validation | Zod schemas (web), Go struct validation tags (API) |
| Rate limiting | Per-user rate limits via Valkey (100 req/min free, 1000 req/min paid) |
| CORS | Strict origin allowlist (`stoa.ai`, `*.stoa.ai`) |
| CSP | Content Security Policy headers on web responses |
| Dependency scanning | Dependabot (Go, npm), Trivy (Docker images) |
| Penetration testing | Quarterly third-party pen tests |

---

## 10. Disaster Recovery

### 10.1 RTO/RPO Targets

| Tier | RTO (Recovery Time) | RPO (Recovery Point) | Scope |
|------|--------------------|--------------------|-------|
| **Tier 1** (critical) | < 15 minutes | < 5 minutes | API service, authentication, payments |
| **Tier 2** (important) | < 1 hour | < 30 minutes | Market data pipeline, real-time quotes |
| **Tier 3** (standard) | < 4 hours | < 1 hour | Search, news aggregation, AI analysis |
| **Tier 4** (low) | < 24 hours | < 24 hours | Monitoring dashboards, analytics |

### 10.2 Backup Strategy

| Service | Backup Method | Frequency | Retention | Storage |
|---------|--------------|-----------|-----------|---------|
| RDS PostgreSQL | Automated snapshots | Continuous (point-in-time) | 30 days | Same region |
| RDS PostgreSQL | Manual snapshot | Weekly | 90 days | Cross-region (us-west-2) |
| QuestDB | EBS snapshots | Daily | 14 days | Same region |
| QuestDB | Data export to S3 | Daily | 30 days | Cross-region |
| Valkey | AOF persistence + snapshots | Every 6 hours | 7 days | ElastiCache managed |
| S3 (static assets) | Versioning enabled | Continuous | 30 days | Cross-region replication |
| Terraform state | S3 versioning + DynamoDB lock | On every apply | 90 days | Same region |
| Application code | Git (GitHub) | Continuous | Indefinite | GitHub (SaaS) |

### 10.3 High Availability Design

| Component | HA Strategy | Failover Time |
|-----------|------------|--------------|
| ECS Fargate | Multi-AZ, min 2 tasks, ALB health checks | ~30 seconds (unhealthy task replaced) |
| RDS PostgreSQL | Multi-AZ standby with automatic failover | ~60 seconds |
| ElastiCache Valkey | Primary + replica, automatic failover | ~30 seconds |
| ALB | Multi-AZ by design | Automatic (AWS managed) |
| NAT Gateway | One per AZ | Automatic (traffic routes to other AZ) |
| QuestDB | EBS snapshots, AMI for fast rebuild | ~15 minutes (launch from AMI) |
| Redpanda | 3-node cluster, replication factor 3 | Automatic (Raft consensus) |
| Typesense | Periodic snapshots, AMI for rebuild | ~15 minutes (launch from AMI) |

### 10.4 Disaster Recovery Runbooks

#### Runbook 1: RDS Failover

```
Trigger: RDS primary becomes unavailable
Detection: CloudWatch alarm -> PagerDuty -> on-call engineer

Steps:
1. Verify: Check RDS console for failover event
2. Automatic: Multi-AZ failover happens automatically (~60s)
3. Verify: Application reconnects (connection pooler handles retry)
4. Monitor: Watch error rates for 15 minutes post-failover
5. Post-mortem: Investigate root cause, update runbook if needed
```

#### Runbook 2: Complete Region Failure

```
Trigger: Entire us-east-1 region becomes unavailable
Detection: External uptime monitoring (e.g., Pingdom) -> PagerDuty

Steps:
1. Assess: Confirm region-wide outage (not just our services)
2. DNS: Update Route 53 to point to maintenance page (S3 static site)
3. Communicate: Post status update on status.stoa.ai
4. Restore RDS: Create instance from cross-region snapshot in us-west-2
5. Restore EC2: Launch QuestDB/Typesense from cross-region AMIs
6. Deploy: Run Terraform for us-west-2 environment
7. Deploy app: Push to new ECS cluster
8. DNS: Update Route 53 to new ALB in us-west-2
9. Verify: Run smoke tests against new environment
10. Monitor: Watch for 1 hour, then declare recovery complete
```

#### Runbook 3: Data Corruption

```
Trigger: Data integrity check fails or user reports incorrect data
Detection: Automated data validation job or support ticket

Steps:
1. Identify: Determine scope of corruption (which tables, time range)
2. Isolate: If actively corrupting, stop the write path (disable API writes)
3. Assess: Determine if point-in-time recovery or manual fix is needed
4. Recover (option A): RDS point-in-time recovery to moment before corruption
5. Recover (option B): Restore specific tables from backup, replay WAL
6. Verify: Run data integrity checks
7. Resume: Re-enable write path
8. Communicate: Notify affected users if any data was lost
9. Post-mortem: Root cause analysis, add validation to prevent recurrence
```

#### Runbook 4: Security Incident

```
Trigger: Security alert (WAF, GuardDuty, anomaly detection, user report)
Detection: Automated alerting or manual report

Steps:
1. Assess: Determine nature and scope of incident
2. Contain:
   - If API key compromised: Rotate immediately in Secrets Manager, redeploy
   - If unauthorized access: Revoke affected sessions, force password resets
   - If DDoS: Enable AWS Shield advanced, tighten WAF rules
3. Investigate: Review CloudTrail, application logs, access patterns
4. Remediate: Patch vulnerability, update security groups, add WAF rules
5. Recover: Verify system integrity, restore if needed
6. Communicate: Notify affected users per legal requirements
7. Post-mortem: Detailed incident report, preventive measures
```

### 10.5 Testing Disaster Recovery

| Test | Frequency | Method |
|------|-----------|--------|
| RDS failover | Quarterly | Trigger manual failover via AWS console |
| ECS task failure | Monthly | Kill a running task, verify replacement |
| Full backup restore | Quarterly | Restore RDS from snapshot to test instance, validate data |
| Chaos engineering | Monthly | Use AWS Fault Injection Simulator to simulate AZ failure |
| Runbook review | Quarterly | Table-top exercise with engineering team |

---

## Appendix: Key Decisions Log

| Decision | Choice | Rationale | Date |
|----------|--------|-----------|------|
| Compute | ECS Fargate over EKS | Simpler operations, no cluster management, sufficient for our scale | 2026-01 |
| Time-series DB | QuestDB over TimescaleDB | 10x faster ingestion, purpose-built for market data, SQL-compatible | 2026-01 |
| Cache | ElastiCache Valkey over Redis | Open-source, AWS-managed, drop-in Redis replacement, no licensing concerns | 2026-01 |
| Streaming | Redpanda over Kafka/MSK | Single binary, lower resource usage, Kafka-compatible API, simpler ops | 2026-01 |
| Search | Typesense over OpenSearch | Lower resource requirements, simpler to operate, typo-tolerant by default | 2026-01 |
| IaC | Terraform over CDK/CloudFormation | Multi-cloud flexibility, mature ecosystem, state management, team familiarity | 2026-01 |
| CI/CD | GitHub Actions over Jenkins/CircleCI | Native GitHub integration, OIDC for AWS, matrix builds, no self-hosting | 2026-01 |
| Monitoring | Grafana Cloud over Datadog | More cost-effective at scale, open-source stack, flexible data sources | 2026-01 |
