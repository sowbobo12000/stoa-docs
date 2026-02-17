# Stoa — 인프라 아키텍처 (stoa-infra)

> **최종 업데이트:** 2026-02-17
> **담당:** 인프라/DevOps 팀
> **레포지토리:** `stoa-infra`

---

## 목차

1. [개요](#1-개요)
2. [AWS 아키텍처](#2-aws-아키텍처)
3. [아키텍처 다이어그램](#3-아키텍처-다이어그램)
4. [Docker Compose — 로컬 개발 환경](#4-docker-compose--로컬-개발-환경)
5. [Terraform 모듈 구성](#5-terraform-모듈-구성)
6. [CI/CD 파이프라인](#6-cicd-파이프라인)
7. [환경 전략](#7-환경-전략)
8. [비용 추정](#8-비용-추정)
9. [모니터링 스택](#9-모니터링-스택)
10. [보안](#10-보안)
11. [재해 복구](#11-재해-복구)
12. [부록](#12-부록)

---

## 1. 개요

Stoa 플랫폼의 인프라는 **고가용성, 저지연, 비용 효율성**을 핵심 설계 원칙으로 삼는다. 실시간 주식 시장 데이터를 처리하면서 AI/ML 파이프라인을 안정적으로 운영하기 위해, AWS 매니지드 서비스와 자체 호스팅 특수 목적 데이터베이스를 조합한 하이브리드 아키텍처를 채택하였다.

### 핵심 설계 원칙

- **컨테이너 우선(Container-First):** 모든 애플리케이션 워크로드는 Docker 컨테이너로 패키징하며, ECS Fargate를 통해 서버리스 방식으로 운영한다.
- **이벤트 드리븐 아키텍처:** 시장 데이터 파이프라인은 스트리밍 플랫폼(Redpanda/MSK)을 중심으로 비동기 이벤트 기반 처리를 수행한다.
- **Infrastructure as Code (IaC):** 모든 인프라 자원은 Terraform으로 정의하고, 수동 콘솔 조작을 원칙적으로 금지한다.
- **환경 격리:** dev, staging, production 환경을 완전히 분리하여 운영하며, 각 환경은 독립된 VPC를 갖는다.
- **비용 최적화:** 사용자 증가에 따라 단계적으로 리소스를 확장하며, 초기에는 비용을 최소화한다.

---

## 2. AWS 아키텍처

### 2.1 핵심 컴포넌트 매핑

| 컴포넌트 | AWS 서비스 | 용도 | 가용 영역 |
|----------|-----------|------|-----------|
| 컴퓨트 | ECS Fargate | Go 서버 (오토 스케일링) | Multi-AZ |
| 관계형 DB | RDS PostgreSQL 17 | 사용자, 구독, 포트폴리오 | Multi-AZ |
| 시계열 DB | EC2 (QuestDB) | 시장 데이터 저장 | Single-AZ (스테이징), Multi-AZ (프로덕션) |
| 캐시 | ElastiCache Valkey | 세션, 실시간 캐시 | Multi-AZ |
| 스트리밍 | MSK Serverless 또는 자체 호스팅 Redpanda | 시장 데이터 스트리밍 | Multi-AZ |
| 검색 | EC2 (Typesense) | 티커/뉴스 검색 | Single-AZ (스테이징), Multi-AZ (프로덕션) |
| 스토리지 | S3 + CloudFront | 정적 자산, ML 모델 | 글로벌 |
| 로드 밸런서 | ALB | HTTPS + WebSocket | Multi-AZ |
| DNS | Route 53 | 도메인 관리 | 글로벌 |
| 모니터링 | Grafana Cloud / CloudWatch | 옵저버빌리티 | 글로벌 |
| CI/CD | GitHub Actions → ECR → ECS | 자동화 배포 | - |

### 2.2 컴퓨트 — ECS Fargate

Go 백엔드 서버는 ECS Fargate에서 실행된다. 서버리스 컨테이너 방식이므로 EC2 인스턴스를 직접 관리할 필요가 없으며, 트래픽에 따라 자동으로 스케일링된다.

```hcl
# ECS 서비스 구성 예시
resource "aws_ecs_service" "stoa_api" {
  name            = "stoa-api"
  cluster         = aws_ecs_cluster.main.id
  task_definition = aws_ecs_task_definition.stoa_api.arn
  desired_count   = 2
  launch_type     = "FARGATE"

  network_configuration {
    subnets          = var.private_subnets
    security_groups  = [aws_security_group.ecs_tasks.id]
    assign_public_ip = false
  }

  load_balancer {
    target_group_arn = aws_lb_target_group.stoa_api.arn
    container_name   = "stoa-api"
    container_port   = 8080
  }
}
```

**오토 스케일링 정책:**

| 메트릭 | 임계값 | 스케일링 액션 |
|--------|--------|--------------|
| CPU 사용률 | > 70% (3분) | +2 태스크 |
| CPU 사용률 | < 30% (10분) | -1 태스크 |
| 요청 수/태스크 | > 1,000 req/min | +1 태스크 |
| 메모리 사용률 | > 80% | +1 태스크 |

**태스크 정의 사양:**

| 환경 | vCPU | 메모리 | 최소 태스크 | 최대 태스크 |
|------|------|--------|-----------|-----------|
| Staging | 0.5 | 1 GB | 1 | 3 |
| Production | 1 | 2 GB | 2 | 20 |

### 2.3 관계형 DB — RDS PostgreSQL 17

사용자 계정, 구독 정보, 포트폴리오, 워치리스트 등 구조적 데이터를 저장한다.

```hcl
resource "aws_db_instance" "stoa_postgres" {
  identifier     = "stoa-postgres"
  engine         = "postgres"
  engine_version = "17.2"
  instance_class = var.rds_instance_class  # db.t4g.medium (스테이징), db.r7g.large (프로덕션)

  allocated_storage     = 50
  max_allocated_storage = 500
  storage_encrypted     = true

  multi_az               = var.environment == "production" ? true : false
  backup_retention_period = 7
  deletion_protection     = true

  vpc_security_group_ids = [aws_security_group.rds.id]
  db_subnet_group_name   = aws_db_subnet_group.main.name

  performance_insights_enabled = true
}
```

**핵심 스키마 영역:**
- `users` — 사용자 계정, 인증 정보
- `subscriptions` — 구독 플랜, 결제 이력
- `portfolios` — 사용자 포트폴리오 구성
- `watchlists` — 종목 관심 목록
- `alerts` — 알림 규칙 및 이력
- `news_metadata` — 뉴스 메타데이터 (본문은 S3)

### 2.4 시계열 DB — EC2 (QuestDB)

QuestDB는 시계열 데이터에 특화된 고성능 데이터베이스로, 주가, 거래량, 기술적 지표 등 시장 데이터를 저장한다. AWS 매니지드 서비스가 존재하지 않으므로 EC2에서 직접 운영한다.

**인스턴스 사양:**

| 환경 | 인스턴스 타입 | 스토리지 | IOPS |
|------|-------------|---------|------|
| Staging | c6g.xlarge | 200 GB gp3 | 6,000 |
| Production | c6g.2xlarge | 1 TB gp3 | 16,000 |

**데이터 보존 정책:**
- 틱 데이터 (1초 간격): 최근 3개월
- 분봉 데이터: 최근 2년
- 일봉 데이터: 전체 이력 (영구 보존)
- 집계 데이터는 별도 파티셔닝으로 관리

### 2.5 캐시 — ElastiCache Valkey

Valkey(Redis 호환)는 세션 관리, API 응답 캐싱, 실시간 시세 캐싱, WebSocket 상태 관리에 사용된다.

```hcl
resource "aws_elasticache_replication_group" "stoa_cache" {
  replication_group_id = "stoa-cache"
  description          = "Stoa Valkey 캐시 클러스터"
  engine               = "valkey"
  node_type            = "cache.t4g.medium"
  num_cache_clusters   = 2

  automatic_failover_enabled = true
  multi_az_enabled          = true
  at_rest_encryption_enabled = true
  transit_encryption_enabled = true

  subnet_group_name  = aws_elasticache_subnet_group.main.name
  security_group_ids = [aws_security_group.cache.id]
}
```

**캐시 전략:**

| 데이터 유형 | TTL | 전략 |
|------------|-----|------|
| 세션 토큰 | 24시간 | Write-Through |
| 실시간 시세 | 1초 | Write-Through |
| API 응답 | 5-60초 | Cache-Aside |
| 사용자 프로필 | 5분 | Cache-Aside |
| 뉴스 피드 | 30초 | Cache-Aside |
| Rate Limit 카운터 | 1분 | Write-Through |

### 2.6 스트리밍 — MSK Serverless / Redpanda

시장 데이터 스트리밍은 초기에는 자체 호스팅 Redpanda를 사용하고, 규모가 커지면 MSK Serverless로 전환한다.

**토픽 설계:**

| 토픽 | 파티션 | 보존 기간 | 용도 |
|------|--------|----------|------|
| `market.quotes` | 10 | 24시간 | 실시간 시세 |
| `market.trades` | 10 | 7일 | 체결 데이터 |
| `market.options` | 5 | 7일 | 옵션 데이터 |
| `news.raw` | 3 | 30일 | 뉴스 원본 |
| `news.analyzed` | 3 | 30일 | AI 분석 결과 |
| `alerts.triggers` | 3 | 7일 | 알림 트리거 |
| `darkpool.flows` | 3 | 7일 | 다크풀 데이터 |

### 2.7 검색 — EC2 (Typesense)

Typesense는 티커 심볼 검색, 뉴스 전문 검색, 기업명 검색에 사용된다. 밀리초 단위 응답 속도와 오타 허용(typo-tolerance) 기능이 특징이다.

**검색 컬렉션:**
- `tickers` — 종목 심볼, 기업명, 섹터, 시가총액
- `news` — 뉴스 제목, 요약, 관련 종목, 날짜
- `companies` — 기업 상세 정보, 재무 요약

### 2.8 스토리지 — S3 + CloudFront

```hcl
resource "aws_s3_bucket" "stoa_assets" {
  bucket = "stoa-assets-${var.environment}"
}

resource "aws_cloudfront_distribution" "stoa_cdn" {
  origin {
    domain_name = aws_s3_bucket.stoa_assets.bucket_regional_domain_name
    origin_id   = "S3-stoa-assets"

    s3_origin_config {
      origin_access_identity = aws_cloudfront_origin_access_identity.main.cloudfront_access_identity_path
    }
  }

  enabled             = true
  default_root_object = "index.html"

  default_cache_behavior {
    allowed_methods  = ["GET", "HEAD"]
    cached_methods   = ["GET", "HEAD"]
    target_origin_id = "S3-stoa-assets"

    forwarded_values {
      query_string = false
      cookies { forward = "none" }
    }

    viewer_protocol_policy = "redirect-to-https"
    min_ttl                = 0
    default_ttl            = 86400
    max_ttl                = 31536000
    compress               = true
  }

  restrictions {
    geo_restriction { restriction_type = "none" }
  }

  viewer_certificate {
    acm_certificate_arn = var.acm_certificate_arn
    ssl_support_method  = "sni-only"
  }
}
```

**S3 버킷 구조:**

```
stoa-assets-{env}/
├── static/          # 웹 정적 파일 (JS, CSS, 이미지)
├── ml-models/       # ML 모델 아티팩트
├── news-content/    # 뉴스 원문 아카이브
├── reports/         # 생성된 리포트 PDF
└── backups/         # DB 백업 스냅샷
```

### 2.9 로드 밸런서 — ALB

Application Load Balancer는 HTTPS 종단 및 WebSocket 연결을 처리한다.

```hcl
resource "aws_lb" "stoa_alb" {
  name               = "stoa-alb"
  internal           = false
  load_balancer_type = "application"
  security_groups    = [aws_security_group.alb.id]
  subnets            = var.public_subnets

  enable_deletion_protection = true
}

resource "aws_lb_listener" "https" {
  load_balancer_arn = aws_lb.stoa_alb.arn
  port              = "443"
  protocol          = "HTTPS"
  ssl_policy        = "ELBSecurityPolicy-TLS13-1-2-2021-06"
  certificate_arn   = var.acm_certificate_arn

  default_action {
    type             = "forward"
    target_group_arn = aws_lb_target_group.stoa_api.arn
  }
}
```

**라우팅 규칙:**

| 경로 패턴 | 대상 그룹 | 설명 |
|-----------|----------|------|
| `/api/*` | `stoa-api` | REST API |
| `/ws/*` | `stoa-ws` | WebSocket 연결 |
| `/ml/*` | `stoa-ml` | ML 서비스 (내부 전용) |
| `/*` | `stoa-web` | 웹 프론트엔드 |

---

## 3. 아키텍처 다이어그램

### 3.1 전체 VPC 구조

```
┌──────────────────────────────────────────────────────────────────────┐
│                        AWS Region: us-east-1                         │
│                                                                      │
│  ┌────────────────────────────────────────────────────────────────┐  │
│  │                     VPC: 10.0.0.0/16                           │  │
│  │                                                                │  │
│  │  ┌─────────────────────┐    ┌─────────────────────┐           │  │
│  │  │  Public Subnet       │    │  Public Subnet       │           │  │
│  │  │  10.0.1.0/24 (AZ-a) │    │  10.0.2.0/24 (AZ-b) │           │  │
│  │  │                     │    │                     │           │  │
│  │  │  ┌───────────────┐  │    │  ┌───────────────┐  │           │  │
│  │  │  │     ALB       │  │    │  │   NAT Gateway │  │           │  │
│  │  │  └───────────────┘  │    │  └───────────────┘  │           │  │
│  │  └─────────────────────┘    └─────────────────────┘           │  │
│  │                                                                │  │
│  │  ┌─────────────────────┐    ┌─────────────────────┐           │  │
│  │  │  Private Subnet      │    │  Private Subnet      │           │  │
│  │  │  10.0.10.0/24 (AZ-a)│    │  10.0.20.0/24 (AZ-b)│           │  │
│  │  │                     │    │                     │           │  │
│  │  │  ┌───────────────┐  │    │  ┌───────────────┐  │           │  │
│  │  │  │  ECS Fargate  │  │    │  │  ECS Fargate  │  │           │  │
│  │  │  │  (Go API)     │  │    │  │  (Go API)     │  │           │  │
│  │  │  └───────────────┘  │    │  └───────────────┘  │           │  │
│  │  │                     │    │                     │           │  │
│  │  │  ┌───────────────┐  │    │  ┌───────────────┐  │           │  │
│  │  │  │  ECS Fargate  │  │    │  │  ECS Fargate  │  │           │  │
│  │  │  │  (ML Service) │  │    │  │  (ML Service) │  │           │  │
│  │  │  └───────────────┘  │    │  └───────────────┘  │           │  │
│  │  └─────────────────────┘    └─────────────────────┘           │  │
│  │                                                                │  │
│  │  ┌─────────────────────┐    ┌─────────────────────┐           │  │
│  │  │  Data Subnet         │    │  Data Subnet         │           │  │
│  │  │  10.0.100.0/24(AZ-a)│    │  10.0.200.0/24(AZ-b)│           │  │
│  │  │                     │    │                     │           │  │
│  │  │  ┌───────────────┐  │    │  ┌───────────────┐  │           │  │
│  │  │  │  RDS Primary  │  │    │  │  RDS Standby  │  │           │  │
│  │  │  │  PostgreSQL   │  │    │  │  PostgreSQL   │  │           │  │
│  │  │  └───────────────┘  │    │  └───────────────┘  │           │  │
│  │  │                     │    │                     │           │  │
│  │  │  ┌───────────────┐  │    │  ┌───────────────┐  │           │  │
│  │  │  │  ElastiCache  │  │    │  │  ElastiCache  │  │           │  │
│  │  │  │  Valkey (Pri) │  │    │  │  Valkey (Rep) │  │           │  │
│  │  │  └───────────────┘  │    │  └───────────────┘  │           │  │
│  │  │                     │    │                     │           │  │
│  │  │  ┌───────────────┐  │    │  ┌───────────────┐  │           │  │
│  │  │  │    QuestDB    │  │    │  │   Typesense   │  │           │  │
│  │  │  │    (EC2)      │  │    │  │    (EC2)      │  │           │  │
│  │  │  └───────────────┘  │    │  └───────────────┘  │           │  │
│  │  └─────────────────────┘    └─────────────────────┘           │  │
│  │                                                                │  │
│  └────────────────────────────────────────────────────────────────┘  │
│                                                                      │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────────────────┐   │
│  │  Route 53    │  │  CloudFront  │  │  S3 (Assets, Models)     │   │
│  └──────────────┘  └──────────────┘  └──────────────────────────┘   │
│                                                                      │
└──────────────────────────────────────────────────────────────────────┘
```

### 3.2 보안 그룹 구성

```
┌─────────────────────────────────────────────────────────────┐
│                     보안 그룹 매핑                            │
│                                                             │
│  [인터넷] ──443/80──→ [sg-alb]                               │
│                          │                                   │
│                       8080 ──→ [sg-ecs-api]                  │
│                          │        │                          │
│                          │     5432 ──→ [sg-rds]             │
│                          │     6379 ──→ [sg-cache]           │
│                          │     9000 ──→ [sg-questdb]         │
│                          │     8108 ──→ [sg-typesense]       │
│                          │     9092 ──→ [sg-streaming]       │
│                          │                                   │
│                       50051 ──→ [sg-ecs-ml]                  │
│                                   │                          │
│                                5432 ──→ [sg-rds]             │
│                                9000 ──→ [sg-questdb]         │
└─────────────────────────────────────────────────────────────┘
```

**보안 그룹 상세:**

| 보안 그룹 | 인바운드 규칙 | 소스 |
|-----------|-------------|------|
| `sg-alb` | 443 (HTTPS), 80 (HTTP) | 0.0.0.0/0 |
| `sg-ecs-api` | 8080 | sg-alb |
| `sg-ecs-ml` | 50051 (gRPC) | sg-ecs-api |
| `sg-rds` | 5432 | sg-ecs-api, sg-ecs-ml |
| `sg-cache` | 6379 | sg-ecs-api |
| `sg-questdb` | 9000 (HTTP), 8812 (PG Wire) | sg-ecs-api, sg-ecs-ml |
| `sg-typesense` | 8108 | sg-ecs-api |
| `sg-streaming` | 9092 (Kafka), 8082 (REST) | sg-ecs-api, sg-ecs-ml |

### 3.3 데이터 흐름 다이어그램

```
┌──────────────┐     ┌──────────────┐     ┌──────────────────┐
│  데이터 소스   │     │   Redpanda   │     │    컨슈머         │
│              │     │   / MSK      │     │                  │
│ Polygon.io  ─┼────→│              │────→│ Go 시세 서비스    │──→ Valkey
│ Unusual Wh. ─┼────→│  market.*    │────→│ QuestDB Writer  │──→ QuestDB
│ NewsAPI     ─┼────→│  news.*      │────→│ AI 분석 서비스    │──→ PostgreSQL
│ Deepgram    ─┼────→│  audio.*     │────→│ WebSocket Hub   │──→ 클라이언트
└──────────────┘     └──────────────┘     └──────────────────┘
```

---

## 4. Docker Compose — 로컬 개발 환경

로컬 개발 시에는 Docker Compose를 사용하여 전체 인프라를 로컬에서 실행한다. 프로덕션과 동일한 구성 요소를 사용하되, 리소스를 최소화한다.

### 4.1 docker-compose.yml

```yaml
version: "3.9"

services:
  # ──────────────────────────────────────────
  # Go 백엔드 API 서버
  # ──────────────────────────────────────────
  stoa-api:
    build:
      context: ../stoa-backend
      dockerfile: Dockerfile
      target: dev
    ports:
      - "8080:8080"
    environment:
      - ENV=development
      - DATABASE_URL=postgres://stoa:stoa_dev@postgres:5432/stoa?sslmode=disable
      - QUESTDB_URL=http://questdb:9000
      - VALKEY_URL=valkey:6379
      - REDPANDA_BROKERS=redpanda:9092
      - TYPESENSE_URL=http://typesense:8108
      - TYPESENSE_API_KEY=dev_api_key
      - ML_SERVICE_ADDR=ml-service:50051
    volumes:
      - ../stoa-backend:/app
    depends_on:
      postgres:
        condition: service_healthy
      questdb:
        condition: service_started
      valkey:
        condition: service_healthy
      redpanda:
        condition: service_started
    restart: unless-stopped
    networks:
      - stoa-network

  # ──────────────────────────────────────────
  # Python ML 서비스
  # ──────────────────────────────────────────
  ml-service:
    build:
      context: ../stoa-ml
      dockerfile: Dockerfile
      target: dev
    ports:
      - "50051:50051"
    environment:
      - ENV=development
      - DATABASE_URL=postgres://stoa:stoa_dev@postgres:5432/stoa?sslmode=disable
      - QUESTDB_URL=http://questdb:9000
      - ANTHROPIC_API_KEY=${ANTHROPIC_API_KEY}
      - VOYAGE_API_KEY=${VOYAGE_API_KEY}
      - DEEPGRAM_API_KEY=${DEEPGRAM_API_KEY}
    volumes:
      - ../stoa-ml:/app
    depends_on:
      - postgres
      - questdb
    restart: unless-stopped
    networks:
      - stoa-network

  # ──────────────────────────────────────────
  # PostgreSQL 17
  # ──────────────────────────────────────────
  postgres:
    image: pgvector/pgvector:pg17
    ports:
      - "5432:5432"
    environment:
      POSTGRES_DB: stoa
      POSTGRES_USER: stoa
      POSTGRES_PASSWORD: stoa_dev
    volumes:
      - postgres_data:/var/lib/postgresql/data
      - ./init-scripts/postgres:/docker-entrypoint-initdb.d
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U stoa"]
      interval: 5s
      timeout: 5s
      retries: 5
    networks:
      - stoa-network

  # ──────────────────────────────────────────
  # QuestDB (시계열 DB)
  # ──────────────────────────────────────────
  questdb:
    image: questdb/questdb:8.2.1
    ports:
      - "9000:9000"   # HTTP / 웹 콘솔
      - "8812:8812"   # PostgreSQL Wire Protocol
      - "9009:9009"   # InfluxDB Line Protocol
    volumes:
      - questdb_data:/var/lib/questdb
    environment:
      QDB_LOG_W_STDOUT_LEVEL: ERROR
      QDB_TELEMETRY_ENABLED: "false"
    networks:
      - stoa-network

  # ──────────────────────────────────────────
  # Valkey (Redis 호환 캐시)
  # ──────────────────────────────────────────
  valkey:
    image: valkey/valkey:8.0-alpine
    ports:
      - "6379:6379"
    volumes:
      - valkey_data:/data
    healthcheck:
      test: ["CMD", "valkey-cli", "ping"]
      interval: 5s
      timeout: 3s
      retries: 5
    networks:
      - stoa-network

  # ──────────────────────────────────────────
  # Redpanda (Kafka 호환 스트리밍)
  # ──────────────────────────────────────────
  redpanda:
    image: redpandadata/redpanda:v24.3.1
    command:
      - redpanda
      - start
      - --smp=1
      - --memory=512M
      - --reserve-memory=0M
      - --overprovisioned
      - --node-id=0
      - --kafka-addr=PLAINTEXT://0.0.0.0:9092
      - --advertise-kafka-addr=PLAINTEXT://redpanda:9092
      - --pandaproxy-addr=0.0.0.0:8082
      - --advertise-pandaproxy-addr=redpanda:8082
    ports:
      - "9092:9092"   # Kafka API
      - "8082:8082"   # Pandaproxy (REST)
      - "9644:9644"   # Admin API
    volumes:
      - redpanda_data:/var/lib/redpanda/data
    networks:
      - stoa-network

  # Redpanda 콘솔 (웹 UI)
  redpanda-console:
    image: redpandadata/console:v2.7.2
    ports:
      - "8484:8080"
    environment:
      KAFKA_BROKERS: redpanda:9092
    depends_on:
      - redpanda
    networks:
      - stoa-network

  # ──────────────────────────────────────────
  # Typesense (검색 엔진)
  # ──────────────────────────────────────────
  typesense:
    image: typesense/typesense:27.1
    ports:
      - "8108:8108"
    environment:
      TYPESENSE_DATA_DIR: /data
      TYPESENSE_API_KEY: dev_api_key
      TYPESENSE_ENABLE_CORS: "true"
    volumes:
      - typesense_data:/data
    networks:
      - stoa-network

volumes:
  postgres_data:
  questdb_data:
  valkey_data:
  redpanda_data:
  typesense_data:

networks:
  stoa-network:
    driver: bridge
```

### 4.2 로컬 개발 명령어

```bash
# 전체 스택 실행
docker compose up -d

# 로그 확인
docker compose logs -f stoa-api

# 특정 서비스만 재시작
docker compose restart stoa-api

# 전체 초기화 (데이터 포함)
docker compose down -v

# DB 마이그레이션 실행
docker compose exec stoa-api go run cmd/migrate/main.go up

# QuestDB 웹 콘솔: http://localhost:9000
# Redpanda 콘솔: http://localhost:8484
# Typesense: http://localhost:8108
```

---

## 5. Terraform 모듈 구성

### 5.1 디렉토리 구조

```
stoa-infra/
├── modules/
│   ├── vpc/                    # VPC, 서브넷, NAT Gateway, 라우팅
│   │   ├── main.tf
│   │   ├── variables.tf
│   │   ├── outputs.tf
│   │   └── security_groups.tf
│   ├── ecs/                    # ECS 클러스터, 서비스, 태스크 정의
│   │   ├── main.tf
│   │   ├── variables.tf
│   │   ├── outputs.tf
│   │   ├── autoscaling.tf
│   │   └── task_definitions/
│   │       ├── api.json.tpl
│   │       └── ml.json.tpl
│   ├── rds/                    # RDS PostgreSQL 인스턴스
│   │   ├── main.tf
│   │   ├── variables.tf
│   │   └── outputs.tf
│   ├── elasticache/            # ElastiCache Valkey 클러스터
│   │   ├── main.tf
│   │   ├── variables.tf
│   │   └── outputs.tf
│   ├── ec2-questdb/            # QuestDB EC2 인스턴스
│   │   ├── main.tf
│   │   ├── variables.tf
│   │   ├── outputs.tf
│   │   └── user_data.sh
│   ├── ec2-typesense/          # Typesense EC2 인스턴스
│   │   ├── main.tf
│   │   ├── variables.tf
│   │   ├── outputs.tf
│   │   └── user_data.sh
│   ├── alb/                    # Application Load Balancer
│   │   ├── main.tf
│   │   ├── variables.tf
│   │   └── outputs.tf
│   ├── route53/                # DNS 레코드 관리
│   │   ├── main.tf
│   │   ├── variables.tf
│   │   └── outputs.tf
│   ├── s3-cloudfront/          # S3 버킷 + CloudFront 배포
│   │   ├── main.tf
│   │   ├── variables.tf
│   │   └── outputs.tf
│   ├── streaming/              # MSK 또는 Redpanda 클러스터
│   │   ├── main.tf
│   │   ├── variables.tf
│   │   └── outputs.tf
│   └── monitoring/             # CloudWatch 알람, Grafana 연동
│       ├── main.tf
│       ├── variables.tf
│       └── dashboards/
│           ├── api.json
│           ├── database.json
│           └── streaming.json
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
├── scripts/
│   ├── init-terraform.sh
│   ├── plan.sh
│   └── apply.sh
└── README.md
```

### 5.2 핵심 모듈 상세

#### VPC 모듈

```hcl
# modules/vpc/main.tf
module "vpc" {
  source  = "terraform-aws-modules/vpc/aws"
  version = "~> 5.0"

  name = "stoa-${var.environment}"
  cidr = var.vpc_cidr  # 10.0.0.0/16

  azs             = ["us-east-1a", "us-east-1b"]
  public_subnets  = ["10.0.1.0/24", "10.0.2.0/24"]
  private_subnets = ["10.0.10.0/24", "10.0.20.0/24"]
  database_subnets = ["10.0.100.0/24", "10.0.200.0/24"]

  enable_nat_gateway     = true
  single_nat_gateway     = var.environment == "staging" ? true : false
  enable_dns_hostnames   = true
  enable_dns_support     = true

  create_database_subnet_group = true

  tags = {
    Environment = var.environment
    Project     = "stoa"
    ManagedBy   = "terraform"
  }
}
```

#### ECS 모듈

```hcl
# modules/ecs/main.tf
resource "aws_ecs_cluster" "main" {
  name = "stoa-${var.environment}"

  setting {
    name  = "containerInsights"
    value = "enabled"
  }

  configuration {
    execute_command_configuration {
      logging = "OVERRIDE"
      log_configuration {
        cloud_watch_log_group_name = aws_cloudwatch_log_group.ecs.name
      }
    }
  }
}

resource "aws_ecs_task_definition" "api" {
  family                   = "stoa-api-${var.environment}"
  network_mode             = "awsvpc"
  requires_compatibilities = ["FARGATE"]
  cpu                      = var.api_cpu
  memory                   = var.api_memory
  execution_role_arn       = aws_iam_role.ecs_execution.arn
  task_role_arn            = aws_iam_role.ecs_task.arn

  container_definitions = templatefile("${path.module}/task_definitions/api.json.tpl", {
    image          = "${var.ecr_repo_url}:${var.api_image_tag}"
    cpu            = var.api_cpu
    memory         = var.api_memory
    database_url   = var.database_url
    questdb_url    = var.questdb_url
    valkey_url     = var.valkey_url
    redpanda_brokers = var.redpanda_brokers
    log_group      = aws_cloudwatch_log_group.api.name
    region         = var.aws_region
  })
}

resource "aws_ecs_service" "api" {
  name            = "stoa-api"
  cluster         = aws_ecs_cluster.main.id
  task_definition = aws_ecs_task_definition.api.arn
  desired_count   = var.api_desired_count
  launch_type     = "FARGATE"

  deployment_circuit_breaker {
    enable   = true
    rollback = true
  }

  deployment_configuration {
    maximum_percent         = 200
    minimum_healthy_percent = 100
  }

  network_configuration {
    subnets          = var.private_subnets
    security_groups  = [var.ecs_security_group_id]
    assign_public_ip = false
  }

  load_balancer {
    target_group_arn = var.api_target_group_arn
    container_name   = "stoa-api"
    container_port   = 8080
  }

  lifecycle {
    ignore_changes = [desired_count]  # 오토스케일링 관리
  }
}
```

#### RDS 모듈

```hcl
# modules/rds/main.tf
resource "aws_db_instance" "main" {
  identifier     = "stoa-${var.environment}"
  engine         = "postgres"
  engine_version = "17.2"
  instance_class = var.instance_class

  db_name  = "stoa"
  username = "stoa_admin"
  password = var.db_password

  allocated_storage     = var.allocated_storage
  max_allocated_storage = var.max_allocated_storage
  storage_type          = "gp3"
  storage_encrypted     = true
  kms_key_id           = var.kms_key_arn

  multi_az                = var.multi_az
  db_subnet_group_name    = var.db_subnet_group_name
  vpc_security_group_ids  = [var.rds_security_group_id]

  backup_retention_period = var.backup_retention_period
  backup_window          = "03:00-04:00"
  maintenance_window     = "sun:04:00-sun:05:00"

  deletion_protection = var.environment == "production" ? true : false
  skip_final_snapshot = var.environment == "production" ? false : true

  performance_insights_enabled = true
  monitoring_interval         = 60
  monitoring_role_arn        = var.enhanced_monitoring_role_arn

  parameter_group_name = aws_db_parameter_group.main.name

  tags = {
    Environment = var.environment
    Project     = "stoa"
  }
}

resource "aws_db_parameter_group" "main" {
  family = "postgres17"
  name   = "stoa-${var.environment}"

  parameter {
    name  = "shared_preload_libraries"
    value = "pg_stat_statements,vector"
  }

  parameter {
    name  = "max_connections"
    value = var.environment == "production" ? "200" : "50"
  }

  parameter {
    name  = "work_mem"
    value = "16384"  # 16MB
  }
}
```

### 5.3 환경별 변수

```hcl
# environments/staging/terraform.tfvars
environment     = "staging"
aws_region      = "us-east-1"
vpc_cidr        = "10.0.0.0/16"

# ECS
api_cpu            = 512
api_memory         = 1024
api_desired_count  = 1
ml_cpu             = 1024
ml_memory          = 2048
ml_desired_count   = 1

# RDS
rds_instance_class    = "db.t4g.medium"
rds_allocated_storage = 20
rds_multi_az          = false

# ElastiCache
cache_node_type     = "cache.t4g.micro"
cache_num_nodes     = 1

# QuestDB EC2
questdb_instance_type = "c6g.large"
questdb_volume_size   = 100
```

```hcl
# environments/production/terraform.tfvars
environment     = "production"
aws_region      = "us-east-1"
vpc_cidr        = "10.0.0.0/16"

# ECS
api_cpu            = 1024
api_memory         = 2048
api_desired_count  = 2
ml_cpu             = 2048
ml_memory          = 4096
ml_desired_count   = 2

# RDS
rds_instance_class    = "db.r7g.large"
rds_allocated_storage = 50
rds_multi_az          = true

# ElastiCache
cache_node_type     = "cache.r7g.large"
cache_num_nodes     = 2

# QuestDB EC2
questdb_instance_type = "c6g.2xlarge"
questdb_volume_size   = 1000
```

---

## 6. CI/CD 파이프라인

### 6.1 전체 파이프라인 흐름

```
코드 푸시 → GitHub Actions → 빌드/테스트 → ECR 이미지 푸시 → ECS 배포
                                │
                                ├── 유닛 테스트
                                ├── 린트 (golangci-lint)
                                ├── 보안 스캔 (Trivy)
                                └── Docker 이미지 빌드
```

### 6.2 GitHub Actions 워크플로우 — API 배포

```yaml
# .github/workflows/deploy-api.yml
name: Deploy Stoa API

on:
  push:
    branches: [main]
    paths:
      - 'src/**'
      - 'go.mod'
      - 'go.sum'
      - 'Dockerfile'
  workflow_dispatch:
    inputs:
      environment:
        description: '배포 환경'
        required: true
        default: 'staging'
        type: choice
        options:
          - staging
          - production

env:
  AWS_REGION: us-east-1
  ECR_REPOSITORY: stoa-api

jobs:
  test:
    name: 테스트 및 검증
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - name: Go 설정
        uses: actions/setup-go@v5
        with:
          go-version: '1.23'
          cache: true

      - name: 의존성 다운로드
        run: go mod download

      - name: 린트 실행
        uses: golangci/golangci-lint-action@v6
        with:
          version: latest

      - name: 유닛 테스트 실행
        run: go test -race -coverprofile=coverage.txt ./...

      - name: 커버리지 업로드
        uses: codecov/codecov-action@v4
        with:
          file: ./coverage.txt

  build-and-deploy:
    name: 빌드 및 배포
    needs: test
    runs-on: ubuntu-latest
    environment: ${{ github.event.inputs.environment || 'staging' }}
    permissions:
      id-token: write
      contents: read

    steps:
      - uses: actions/checkout@v4

      - name: AWS 인증
        uses: aws-actions/configure-aws-credentials@v4
        with:
          role-to-arn: ${{ secrets.AWS_DEPLOY_ROLE_ARN }}
          aws-region: ${{ env.AWS_REGION }}

      - name: ECR 로그인
        id: ecr-login
        uses: aws-actions/amazon-ecr-login@v2

      - name: Docker 이미지 빌드 및 푸시
        env:
          ECR_REGISTRY: ${{ steps.ecr-login.outputs.registry }}
          IMAGE_TAG: ${{ github.sha }}
        run: |
          docker build \
            --build-arg VERSION=${{ github.sha }} \
            --build-arg BUILD_TIME=$(date -u +"%Y-%m-%dT%H:%M:%SZ") \
            -t $ECR_REGISTRY/$ECR_REPOSITORY:$IMAGE_TAG \
            -t $ECR_REGISTRY/$ECR_REPOSITORY:latest \
            .
          docker push $ECR_REGISTRY/$ECR_REPOSITORY:$IMAGE_TAG
          docker push $ECR_REGISTRY/$ECR_REPOSITORY:latest

      - name: 보안 스캔 (Trivy)
        uses: aquasecurity/trivy-action@master
        with:
          image-ref: '${{ steps.ecr-login.outputs.registry }}/${{ env.ECR_REPOSITORY }}:${{ github.sha }}'
          format: 'sarif'
          output: 'trivy-results.sarif'
          severity: 'CRITICAL,HIGH'

      - name: ECS 서비스 업데이트
        run: |
          aws ecs update-service \
            --cluster stoa-${{ github.event.inputs.environment || 'staging' }} \
            --service stoa-api \
            --force-new-deployment \
            --region ${{ env.AWS_REGION }}

      - name: 배포 상태 확인
        run: |
          aws ecs wait services-stable \
            --cluster stoa-${{ github.event.inputs.environment || 'staging' }} \
            --services stoa-api \
            --region ${{ env.AWS_REGION }}

      - name: Slack 알림
        if: always()
        uses: slackapi/slack-github-action@v1.27.0
        with:
          payload: |
            {
              "text": "Stoa API 배포 ${{ job.status }}: ${{ github.event.inputs.environment || 'staging' }} (${{ github.sha }})"
            }
        env:
          SLACK_WEBHOOK_URL: ${{ secrets.SLACK_WEBHOOK_URL }}
```

### 6.3 Terraform 인프라 배포 워크플로우

```yaml
# .github/workflows/terraform.yml
name: Terraform Infrastructure

on:
  pull_request:
    paths: ['stoa-infra/**']
  push:
    branches: [main]
    paths: ['stoa-infra/**']

jobs:
  terraform:
    name: Terraform ${{ matrix.environment }}
    runs-on: ubuntu-latest
    strategy:
      matrix:
        environment: [staging]  # production은 수동 승인 필요
    defaults:
      run:
        working-directory: stoa-infra/environments/${{ matrix.environment }}

    steps:
      - uses: actions/checkout@v4

      - name: Terraform 설정
        uses: hashicorp/setup-terraform@v3
        with:
          terraform_version: 1.9.x

      - name: AWS 인증
        uses: aws-actions/configure-aws-credentials@v4
        with:
          role-to-arn: ${{ secrets.AWS_INFRA_ROLE_ARN }}
          aws-region: us-east-1

      - name: Terraform Init
        run: terraform init

      - name: Terraform Format 검증
        run: terraform fmt -check -recursive

      - name: Terraform Validate
        run: terraform validate

      - name: Terraform Plan
        id: plan
        run: terraform plan -no-color -out=tfplan

      - name: PR 코멘트에 Plan 결과 추가
        if: github.event_name == 'pull_request'
        uses: actions/github-script@v7
        with:
          script: |
            const output = `#### Terraform Plan (${{ matrix.environment }})
            \`\`\`
            ${{ steps.plan.outputs.stdout }}
            \`\`\``;
            github.rest.issues.createComment({
              issue_number: context.issue.number,
              owner: context.repo.owner,
              repo: context.repo.repo,
              body: output
            })

      - name: Terraform Apply
        if: github.ref == 'refs/heads/main' && github.event_name == 'push'
        run: terraform apply -auto-approve tfplan
```

---

## 7. 환경 전략

### 7.1 환경 비교

| 구분 | dev (로컬) | staging (AWS) | production (AWS) |
|------|-----------|---------------|------------------|
| **인프라** | Docker Compose | AWS 소규모 | AWS 풀 스케일 |
| **컴퓨트** | 로컬 프로세스 | Fargate (최소) | Fargate (오토스케일) |
| **PostgreSQL** | Docker 컨테이너 | db.t4g.medium (Single-AZ) | db.r7g.large (Multi-AZ) |
| **QuestDB** | Docker 컨테이너 | c6g.large | c6g.2xlarge |
| **Valkey** | Docker 컨테이너 | cache.t4g.micro (1노드) | cache.r7g.large (2노드) |
| **스트리밍** | Redpanda (단일 노드) | Redpanda (단일 노드) | MSK Serverless 또는 Redpanda (3노드) |
| **Typesense** | Docker 컨테이너 | t4g.small | c6g.large |
| **CDN** | 없음 | CloudFront (최소) | CloudFront (풀 구성) |
| **모니터링** | 로컬 로그 | CloudWatch 기본 | Grafana Cloud + CloudWatch |
| **SSL** | 자체 서명 | ACM | ACM |
| **데이터** | 시드 데이터 | 스테이징 데이터 | 실시간 데이터 |
| **배포** | 수동 (`docker compose`) | 자동 (main 브랜치 머지) | 수동 승인 후 자동 |

### 7.2 환경 변수 관리

환경 변수는 AWS Systems Manager Parameter Store에서 관리한다. 민감한 정보는 SecureString 타입으로 암호화하여 저장한다.

```
/stoa/{environment}/database/url          # DB 연결 문자열
/stoa/{environment}/database/password     # DB 비밀번호 (SecureString)
/stoa/{environment}/api/jwt-secret        # JWT 서명 키 (SecureString)
/stoa/{environment}/api/stripe-key        # Stripe API 키 (SecureString)
/stoa/{environment}/ai/anthropic-key      # Anthropic API 키 (SecureString)
/stoa/{environment}/ai/voyage-key         # Voyage AI 키 (SecureString)
/stoa/{environment}/ai/deepgram-key       # Deepgram 키 (SecureString)
```

### 7.3 데이터 관리 전략

- **dev:** `seed.sql` 파일로 테스트 데이터를 자동으로 주입한다. 시장 데이터는 샘플 CSV에서 로드한다.
- **staging:** 프로덕션 데이터의 익명화된 스냅샷을 주기적으로 복원한다. 실시간 시장 데이터는 지연(delayed) 피드를 사용한다.
- **production:** 실시간 시장 데이터 피드를 수신한다. 일일 백업을 S3에 저장하며, Point-in-Time Recovery를 활성화한다.

---

## 8. 비용 추정

### 8.1 비용 요약

| 환경 | 월간 예상 비용 | 비고 |
|------|--------------|------|
| 개발 (로컬) | **~$200/월** | API 키 비용만 발생 (Anthropic, Polygon 등) |
| 스테이징 | **~$500/월** | 소규모 AWS 인스턴스 |
| 프로덕션 (1K 사용자) | **~$1,500/월** | 기본 프로덕션 구성 |
| 프로덕션 (10K 사용자) | **~$4,000/월** | 중간 규모 스케일 |
| 프로덕션 (100K 사용자) | **~$15,000/월** | 풀 스케일 고가용성 |

### 8.2 개발 환경 (~$200/월)

| 항목 | 비용 | 설명 |
|------|------|------|
| Anthropic API (Claude) | ~$80 | 개발 중 AI 호출 |
| Polygon.io (시장 데이터) | ~$30 | 기본 플랜 |
| Deepgram API | ~$20 | 개발 테스트용 |
| Voyage AI | ~$10 | 임베딩 테스트 |
| 기타 API | ~$20 | NewsAPI 등 |
| 도메인/DNS | ~$5 | Route 53 |
| GitHub (Pro) | ~$4 | Actions 시간 포함 |
| 기타 | ~$31 | 예비 비용 |
| **합계** | **~$200** | |

### 8.3 스테이징 환경 (~$500/월)

| 항목 | 비용 | 설명 |
|------|------|------|
| ECS Fargate (API) | ~$30 | 0.5 vCPU, 1GB 메모리 x 1 |
| ECS Fargate (ML) | ~$50 | 1 vCPU, 2GB 메모리 x 1 |
| RDS PostgreSQL | ~$55 | db.t4g.medium (Single-AZ) |
| EC2 (QuestDB) | ~$60 | c6g.large |
| ElastiCache Valkey | ~$15 | cache.t4g.micro |
| EC2 (Typesense) | ~$15 | t4g.small |
| NAT Gateway | ~$35 | 단일 게이트웨이 |
| ALB | ~$25 | 기본 비용 |
| S3 + CloudFront | ~$10 | 최소 사용량 |
| CloudWatch | ~$15 | 기본 모니터링 |
| API 키 (개발과 동일) | ~$165 | Anthropic, Polygon 등 |
| 기타 | ~$25 | 데이터 전송, EBS 등 |
| **합계** | **~$500** | |

### 8.4 프로덕션 — 1K 사용자 (~$1,500/월)

| 항목 | 비용 | 설명 |
|------|------|------|
| ECS Fargate (API) | ~$120 | 1 vCPU, 2GB x 2 태스크 |
| ECS Fargate (ML) | ~$150 | 2 vCPU, 4GB x 2 태스크 |
| RDS PostgreSQL | ~$200 | db.r7g.large (Multi-AZ) |
| EC2 (QuestDB) | ~$130 | c6g.2xlarge |
| ElastiCache Valkey | ~$170 | cache.r7g.large (2노드) |
| EC2 (Typesense) | ~$70 | c6g.large |
| NAT Gateway | ~$70 | 이중화 |
| ALB | ~$40 | 중간 트래픽 |
| S3 + CloudFront | ~$30 | ML 모델 + 정적 자산 |
| Anthropic API | ~$200 | 뉴스 분석, 다이제스트 |
| Polygon.io | ~$100 | 실시간 데이터 플랜 |
| Deepgram | ~$50 | FOMC 트랜스크립션 |
| 모니터링 (Grafana) | ~$50 | Pro 플랜 |
| 기타 | ~$120 | 데이터 전송, DNS 등 |
| **합계** | **~$1,500** | |

### 8.5 프로덕션 — 10K 사용자 (~$4,000/월)

| 항목 | 비용 | 설명 |
|------|------|------|
| ECS Fargate (API) | ~$400 | 오토스케일 (평균 5 태스크) |
| ECS Fargate (ML) | ~$350 | 오토스케일 (평균 3 태스크) |
| RDS PostgreSQL | ~$450 | db.r7g.xlarge (Multi-AZ) |
| EC2 (QuestDB) | ~$250 | c6g.4xlarge |
| ElastiCache Valkey | ~$350 | cache.r7g.xlarge (2노드) |
| MSK Serverless | ~$300 | Redpanda에서 전환 |
| EC2 (Typesense) | ~$130 | c6g.xlarge |
| NAT Gateway | ~$150 | 데이터 전송량 증가 |
| ALB | ~$80 | 높은 트래픽 |
| S3 + CloudFront | ~$100 | 대량 정적 자산 |
| Anthropic API | ~$500 | 대규모 AI 호출 |
| 기타 API | ~$250 | Polygon, Deepgram 등 |
| 모니터링 | ~$100 | Grafana Cloud |
| 기타 | ~$190 | 보안, 백업, 데이터 전송 등 |
| **합계** | **~$4,000** (사용자당 ~$0.40) | |

### 8.6 프로덕션 — 100K 사용자 (~$15,000/월)

| 항목 | 비용 | 설명 |
|------|------|------|
| ECS Fargate (API) | ~$2,000 | 오토스케일 (평균 15 태스크) |
| ECS Fargate (ML) | ~$1,500 | 오토스케일 (평균 8 태스크) |
| RDS PostgreSQL | ~$1,500 | db.r7g.2xlarge (Multi-AZ) + Read Replica |
| EC2 (QuestDB) | ~$800 | 클러스터 구성 (3노드) |
| ElastiCache Valkey | ~$1,200 | 클러스터 모드 (6노드) |
| MSK Serverless | ~$1,000 | 대규모 스트리밍 |
| EC2 (Typesense) | ~$500 | 클러스터 (3노드) |
| NAT Gateway | ~$500 | 대량 데이터 전송 |
| ALB | ~$300 | 매우 높은 트래픽 |
| S3 + CloudFront | ~$500 | 대규모 CDN |
| Anthropic API | ~$2,000 | Enterprise 요금 협상 |
| 기타 API | ~$1,000 | 모든 데이터 소스 |
| 모니터링 | ~$300 | Grafana Cloud Pro |
| WAF + Shield | ~$200 | 보안 강화 |
| 기타 | ~$1,700 | 예비 비용, 데이터 전송 |
| **합계** | **~$15,000** (사용자당 ~$0.15) | |

### 8.7 비용 최적화 전략

1. **Reserved Instances / Savings Plans:** RDS, EC2는 1년 예약으로 30-40% 절감
2. **Spot Instances:** ML 배치 작업에 Spot을 활용하여 70% 절감
3. **데이터 전송 최적화:** VPC 엔드포인트를 활용하여 NAT Gateway 비용 절감
4. **캐싱 계층 강화:** Valkey 캐시 적중률을 높여 DB 부하 및 API 호출 절감
5. **오토스케일링 최적화:** 시장 마감 시간(장 마감 후) 최소 인스턴스로 자동 축소
6. **S3 수명 주기 정책:** 30일 이상 된 로그/뉴스 데이터를 S3 Glacier로 이동

---

## 9. 모니터링 스택

### 9.1 옵저버빌리티 3대 축

```
┌──────────────────────────────────────────────────────┐
│                    Grafana Cloud                      │
│                                                      │
│  ┌──────────┐  ┌──────────┐  ┌──────────────────┐   │
│  │  메트릭   │  │   로그   │  │    트레이스       │   │
│  │ Prometheus│  │   Loki   │  │    Tempo         │   │
│  └──────────┘  └──────────┘  └──────────────────┘   │
│       ▲              ▲              ▲                 │
└───────┼──────────────┼──────────────┼─────────────────┘
        │              │              │
   ┌────┴───┐    ┌─────┴────┐   ┌────┴────┐
   │ Alloy  │    │ Alloy    │   │  OTel   │
   │(메트릭)│    │ (로그)   │   │Collector│
   └────────┘    └──────────┘   └─────────┘
        ▲              ▲              ▲
        │              │              │
   ECS Tasks     CloudWatch      Go App
   EC2 Nodes      Logs          (계측)
```

### 9.2 핵심 대시보드

**API 서비스 대시보드:**
- 요청/초 (RPS), 응답 시간 (p50, p95, p99)
- 에러율 (4xx, 5xx)
- 동시 WebSocket 연결 수
- ECS 태스크 수, CPU/메모리 사용률

**데이터베이스 대시보드:**
- PostgreSQL: 쿼리/초, 연결 수, 복제 지연, 디스크 사용률
- QuestDB: 수집 속도 (rows/sec), 쿼리 레이턴시, 디스크 사용률
- Valkey: 히트율, 메모리 사용률, 연결 수

**스트리밍 대시보드:**
- 토픽별 메시지/초, 컨슈머 랙
- 파티션 분포, 브로커 상태

**ML 서비스 대시보드:**
- 모델별 추론 시간
- API 호출 횟수 및 비용
- 큐 대기 시간

### 9.3 알림 규칙

| 알림 | 조건 | 심각도 | 채널 |
|------|------|--------|------|
| API 에러율 급증 | 5xx > 5% (5분) | Critical | Slack + PagerDuty |
| API 지연 시간 | p95 > 2초 (5분) | Warning | Slack |
| DB 연결 포화 | 연결 수 > 80% | Warning | Slack |
| DB 복제 지연 | > 30초 | Critical | Slack + PagerDuty |
| 디스크 사용률 | > 85% | Warning | Slack |
| ECS 태스크 실패 | 태스크 중단 > 3회/시간 | Critical | Slack + PagerDuty |
| Kafka 컨슈머 랙 | > 10,000 메시지 | Warning | Slack |
| 인증서 만료 | < 30일 | Warning | Slack |
| 비용 이상 | 일일 비용 > 예산 120% | Warning | Slack + 이메일 |

---

## 10. 보안

### 10.1 네트워크 보안

- **VPC 격리:** 모든 환경은 독립된 VPC에서 운영된다.
- **Private Subnet:** 데이터베이스와 애플리케이션 서버는 private subnet에 배치하여 직접적인 인터넷 접근을 차단한다.
- **보안 그룹 최소 권한:** 각 컴포넌트는 필요한 포트와 소스만 허용하는 보안 그룹을 적용한다.
- **VPC 엔드포인트:** S3, ECR, CloudWatch 등 AWS 서비스 접근은 VPC 엔드포인트를 통해 Private 경로로 통신한다.
- **WAF (Web Application Firewall):** ALB 앞단에 AWS WAF를 배치하여 SQL Injection, XSS, DDoS 등을 방어한다.

### 10.2 데이터 보안

- **전송 중 암호화:** 모든 통신은 TLS 1.3을 사용한다. 내부 서비스 간 통신도 mTLS를 적용한다.
- **저장 중 암호화:** RDS, ElastiCache, EBS, S3 모두 AWS KMS 키를 사용하여 암호화한다.
- **비밀 관리:** API 키, DB 비밀번호 등은 AWS Systems Manager Parameter Store (SecureString) 또는 AWS Secrets Manager에 저장한다. 코드에 하드코딩하지 않는다.
- **데이터 분류:** PII(개인 식별 정보)는 별도 암호화 키로 관리하고, 접근 로그를 기록한다.

### 10.3 접근 제어

- **IAM 최소 권한 원칙:** 각 ECS 태스크, Lambda 함수, CI/CD 파이프라인에 필요한 최소한의 권한만 부여한다.
- **OIDC 기반 CI/CD 인증:** GitHub Actions에서 AWS 접근 시 장기 자격 증명 대신 OIDC를 사용한다.
- **다중 요소 인증 (MFA):** AWS 콘솔 접근 시 MFA를 필수로 적용한다.
- **감사 로그:** AWS CloudTrail을 활성화하여 모든 API 호출을 기록하고 S3에 보존한다.

### 10.4 정기 보안 활동

| 활동 | 주기 | 도구 |
|------|------|------|
| 컨테이너 이미지 스캔 | 매 빌드 시 | Trivy |
| 의존성 취약점 점검 | 주간 | Dependabot, Snyk |
| 인프라 보안 점검 | 월간 | AWS Security Hub |
| 침투 테스트 | 분기별 | 외부 업체 |
| 보안 감사 | 연간 | SOC 2 준비 |

---

## 11. 재해 복구

### 11.1 복구 목표

| 메트릭 | 목표 | 설명 |
|--------|------|------|
| RPO (복구 시점 목표) | < 1시간 | 최대 허용 데이터 손실 기간 |
| RTO (복구 시간 목표) | < 4시간 | 서비스 복구까지 소요 시간 |

### 11.2 백업 전략

| 데이터 소스 | 백업 방법 | 주기 | 보존 기간 |
|------------|----------|------|----------|
| RDS PostgreSQL | 자동 스냅샷 + PITR | 연속 (PITR), 일일 (스냅샷) | 30일 |
| QuestDB | EBS 스냅샷 + S3 내보내기 | 일일 | 30일 |
| Valkey | RDB 스냅샷 | 6시간마다 | 7일 |
| S3 | 교차 리전 복제 | 실시간 | 영구 |
| Typesense | EBS 스냅샷 | 일일 | 14일 |
| 설정/코드 | Git 저장소 | 실시간 | 영구 |

### 11.3 장애 시나리오별 대응

**시나리오 1: 단일 AZ 장애**
- RDS: Multi-AZ 자동 페일오버 (~60초)
- ECS: 다른 AZ의 태스크가 자동으로 트래픽 수용
- ElastiCache: 자동 페일오버
- 예상 영향: 일시적 지연 증가 (~1-2분)

**시나리오 2: 전체 리전 장애**
- Route 53 헬스체크로 감지
- 백업 리전(us-west-2)에서 서비스 복구
- RDS 교차 리전 읽기 전용 복제본을 기본으로 승격
- S3 교차 리전 복제본 활용
- 예상 복구 시간: ~2-4시간

**시나리오 3: 데이터 손상/삭제**
- RDS PITR을 사용하여 특정 시점으로 복원
- QuestDB EBS 스냅샷에서 복원
- 예상 복구 시간: ~1-2시간

### 11.4 정기 훈련

- **월간:** 자동 페일오버 테스트 (RDS, ElastiCache)
- **분기별:** 전체 재해 복구 시뮬레이션
- **연간:** 카오스 엔지니어링 실습 (Chaos Monkey 등)

---

## 12. 부록

### 12.1 유용한 명령어 모음

```bash
# Terraform 초기화 및 배포
cd stoa-infra/environments/staging
terraform init
terraform plan -out=tfplan
terraform apply tfplan

# ECS 로그 실시간 확인
aws ecs execute-command \
  --cluster stoa-staging \
  --task <task-id> \
  --container stoa-api \
  --interactive \
  --command "/bin/sh"

# RDS 스냅샷 생성
aws rds create-db-snapshot \
  --db-instance-identifier stoa-production \
  --db-snapshot-identifier stoa-manual-$(date +%Y%m%d)

# QuestDB EBS 스냅샷
aws ec2 create-snapshot \
  --volume-id vol-xxx \
  --description "QuestDB 수동 백업 $(date +%Y%m%d)"

# ECR 이미지 정리 (30일 이상 된 이미지 삭제)
aws ecr describe-images --repository-name stoa-api \
  --query 'imageDetails[?imagePushedAt<`2026-01-17`].imageDigest' \
  --output text | xargs -I {} aws ecr batch-delete-image \
  --repository-name stoa-api --image-ids imageDigest={}
```

### 12.2 참고 자료

- [AWS Well-Architected Framework](https://aws.amazon.com/architecture/well-architected/)
- [ECS Fargate 모범 사례](https://docs.aws.amazon.com/AmazonECS/latest/bestpracticesguide/)
- [Terraform AWS Provider 문서](https://registry.terraform.io/providers/hashicorp/aws/latest)
- [QuestDB 운영 가이드](https://questdb.io/docs/)
- [Redpanda 문서](https://docs.redpanda.com/)
- [Typesense 가이드](https://typesense.org/docs/)

---

> **문서 버전:** 1.0
> **작성자:** Stoa 인프라팀
> **검토자:** CTO
> **다음 검토 예정일:** 2026-03-17
