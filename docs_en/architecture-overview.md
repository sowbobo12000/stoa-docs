# Stoa -- System Architecture Overview

> **Version:** 1.0.0
> **Last Updated:** 2026-02-17
> **Status:** Living Document
> **Audience:** Engineering team, technical leadership, infrastructure partners

---

## Table of Contents

1. [Introduction](#1-introduction)
2. [Architecture Diagram](#2-architecture-diagram)
3. [Tech Stack Decisions & Rationale](#3-tech-stack-decisions--rationale)
4. [High-Level Data Flow](#4-high-level-data-flow)
5. [Module Breakdown](#5-module-breakdown)
6. [Cross-Cutting Concerns](#6-cross-cutting-concerns)
7. [Deployment Architecture](#7-deployment-architecture)
8. [Evolution Roadmap](#8-evolution-roadmap)

---

## 1. Introduction

### 1.1 What is Stoa?

Stoa is a premium, membership-based AI stock analysis platform designed to democratize institutional-grade financial analysis for retail investors. The name derives from the *Stoa Poikile* -- the painted porch in ancient Athens where Stoic philosophers gathered. Just as Stoicism teaches mastery over emotion through reason and discipline, Stoa the platform embodies **emotion-free, data-driven investing**.

Every design decision in the system flows from this philosophy: remove human bias, surface quantitative signal from noise, and present actionable intelligence with the clarity and rigor that was once available only to hedge funds and institutional desks.

### 1.2 Design Principles

| Principle | Description |
|-----------|-------------|
| **Data-Driven** | Every recommendation and score is backed by quantifiable data, never sentiment or hype. |
| **Real-Time First** | Market data, news, and AI signals are streamed to clients the moment they are available. |
| **Modular Monolith** | Start cohesive, split deliberately. Premature microservices are a tax on velocity. |
| **Cost-Aware** | Infrastructure choices optimize for cost-per-query, not hype cycles. |
| **Fail Gracefully** | Degraded service is always preferable to no service. Circuit breakers everywhere. |
| **Observable** | If it is not measured, it does not exist. Structured logging, distributed tracing, and metrics from day one. |

### 1.3 Scope

This document covers the complete server-side architecture of the Stoa platform. Frontend architecture (web and mobile clients) is documented separately. This document assumes familiarity with distributed systems concepts, financial market data, and modern cloud-native infrastructure patterns.

---

## 2. Architecture Diagram

```
                            +---------------------------+
                            |       CLIENT LAYER        |
                            |                           |
                            |  Web App    iOS    Android |
                            |  (Next.js) (Swift) (Kotlin)|
                            +-------------|-------------+
                                          |
                                   HTTPS / WSS
                                          |
                            +-------------|-------------+
                            |      EDGE / GATEWAY       |
                            |                           |
                            |  Cloudflare CDN + WAF     |
                            |  Rate Limiting (per tier) |
                            |  DDoS Protection          |
                            |  TLS Termination          |
                            +-------------|-------------+
                                          |
                            +-------------|-------------+
                            |      LOAD BALANCER        |
                            |    (AWS ALB / NLB)        |
                            +-------------|-------------+
                                          |
                     +--------------------+--------------------+
                     |                                         |
              REST / GraphQL                              WebSocket
                     |                                         |
        +------------|------------+              +-------------|-------------+
        |    STOA API SERVER      |              |   STOA STREAMING SERVER   |
        |    (Go + Gin)           |              |   (Go + goroutines)       |
        |                         |              |                           |
        |  +-------------------+  |              |  +---------------------+  |
        |  | Auth Module       |  |              |  | Connection Manager  |  |
        |  | Market Module     |  |              |  | Channel Router      |  |
        |  | Portfolio Module  |  |              |  | Subscription Mgr    |  |
        |  | AI/ML Module      |  |              |  | Heartbeat Monitor   |  |
        |  | Alerts Module     |  |              |  +---------------------+  |
        |  | Search Module     |  |              +-------------|-------------+
        |  | Admin Module      |  |                            |
        |  +-------------------+  |                  +---------+---------+
        +------|---------|--------+                  |                   |
               |         |                           |                   |
    +----------+    +----+----+            +---------+-------+   +------+------+
    |               |         |            |                 |   |             |
    v               v         v            v                 v   v             |
+--------+  +----------+  +-------+  +---------+  +----------+  |             |
|Postgres|  | QuestDB  |  |Valkey |  |Redpanda |  |Typesense |  |             |
|  17    |  |  8.x     |  |  8   |  |         |  |    27    |  |             |
|        |  |          |  |       |  |         |  |          |  |             |
|Users   |  |OHLCV     |  |Cache  |  |Market   |  |Ticker    |  |             |
|Subs    |  |Tick Data |  |Session|  |Events   |  |Search    |  |             |
|Watch-  |  |Indicator |  |Rate   |  |News     |  |News      |  |             |
|lists   |  |History   |  |Limits |  |AI Pipe  |  |Filings   |  |             |
|Portfol.|  |          |  |       |  |         |  |          |  |             |
|pgvector|  |          |  |       |  |         |  |          |  |             |
+--------+  +----------+  +-------+  +---------+  +----------+  |             |
                                          |                      |             |
                              +-----------+-----------+          |             |
                              |                       |          |             |
                    +---------+--------+  +-----------+----+     |             |
                    | AI/ML PIPELINE   |  | DATA INGEST    |     |             |
                    | (Temporal.io)    |  | WORKERS        |     |             |
                    |                  |  |                |     |             |
                    | Claude 4.5 API   |  | Polygon.io     |     |             |
                    | GPT-4o API       |  | IEX Cloud      |     |             |
                    | Whisper/Deepgram |  | SEC EDGAR      |     |             |
                    | Voyage AI Embed. |  | Fed RSS/API    |     |             |
                    +------------------+  +----------------+     |             |
                                                                 |             |
                              +----------------------------------+             |
                              |      EXTERNAL DATA PROVIDERS                   |
                              |                                                |
                              |  Polygon.io  -- Real-time & historical quotes  |
                              |  IEX Cloud   -- Fundamentals & reference data  |
                              |  SEC EDGAR   -- Filings (10-K, 10-Q, 8-K)     |
                              |  Federal Reserve -- FRED API, speeches         |
                              |  News APIs   -- Benzinga, NewsAPI              |
                              +------------------------------------------------+
```

---

## 3. Tech Stack Decisions & Rationale

Every technology choice was evaluated against three criteria: (1) fitness for the specific workload, (2) operational simplicity, and (3) long-term cost at scale. What follows is the full decision record.

### 3.1 Backend (stoa repo)

| Component | Technology | Why |
|-----------|-----------|-----|
| Language | Go 1.24 | Goroutines for real-time streaming, single binary deploy |
| Framework | Gin | Largest Go ecosystem, battle-tested |
| Architecture | Modular Monolith | Split later as needed (streaming module first candidate) |

**Go 1.24** was chosen over alternatives for the following reasons:

- **vs. Rust:** Go's goroutine model maps naturally to per-connection WebSocket handling. Rust's async ecosystem (tokio) is powerful but adds significant development overhead for a small team. Go's compilation speed keeps the feedback loop tight.
- **vs. TypeScript/Node.js:** Node's single-threaded event loop requires careful orchestration for CPU-bound AI pipeline coordination. Go's goroutines handle both I/O-bound streaming and CPU-bound data processing natively.
- **vs. Python:** Python dominates ML, but the API server is not doing model training. The AI/ML work is delegated to external APIs (Claude, GPT-4o, Whisper). Go handles the orchestration, fanout, and aggregation far more efficiently.
- **Single binary deployment** eliminates runtime dependency management, simplifies Docker images (scratch base), and reduces attack surface.

**Gin** was chosen over Chi, Echo, and Fiber. While Chi is more idiomatic and Fiber claims higher benchmarks, Gin's middleware ecosystem (CORS, rate limiting, JWT, Prometheus) is the most mature. At our expected scale (<10K RPS initially), framework overhead is negligible -- ecosystem breadth matters more.

**Modular Monolith** is the architecture pattern. Each domain module (auth, market, ai, portfolio, alerts, search, admin) lives in its own Go package with explicit public interfaces. Modules communicate through well-defined Go interfaces, not HTTP calls. This gives us:

- Single deployment unit (one binary, one container)
- Compile-time dependency checking between modules
- Shared database transactions where needed (e.g., creating a user and their default watchlist atomically)
- Clear seams for future extraction when a module's scaling needs diverge

### 3.2 Data Layer

| Component | Technology | Why |
|-----------|-----------|-----|
| Relational DB | PostgreSQL 17 | Users, subscriptions, watchlists, portfolios |
| Time-Series | QuestDB 8.x | Purpose-built for financial time-series, SQL compatible, 10x faster than ClickHouse for market data queries, built-in InfluxDB line protocol |
| Cache | Valkey 8 (Redis fork) | AWS-backed Redis successor, fully compatible, open source |
| Message Streaming | Redpanda | Kafka-compatible but 10x lower latency, no JVM/Zookeeper, single binary |
| Search | Typesense 27 | Real-time search for tickers, news, filings |

#### PostgreSQL 17

PostgreSQL serves as the system of record for all transactional data: user accounts, subscription state, watchlists, portfolio holdings, alert configurations, and audit logs. Version 17 brings incremental JSON path improvements and enhanced logical replication that will support our read replica strategy.

We also use the **pgvector** extension within the same PostgreSQL instance for vector similarity search (financial document embeddings). This eliminates the need for a separate vector database like Pinecone or Weaviate, reducing operational overhead while keeping embedding queries co-located with the relational data they reference.

Schema design follows a **multi-schema** approach:
- `public` -- Core entities (users, subscriptions)
- `market` -- Reference data (instruments, exchanges, sectors)
- `portfolio` -- Holdings, transactions, performance snapshots
- `ai` -- AI analysis results, embedding vectors, prompt logs

#### QuestDB 8.x

QuestDB is a column-oriented time-series database optimized for financial workloads. It was chosen over TimescaleDB, ClickHouse, and InfluxDB for these reasons:

- **10x faster than ClickHouse** for our primary query pattern: `SELECT * FROM quotes WHERE symbol = 'AAPL' AND timestamp BETWEEN ... LATEST ON timestamp PARTITION BY symbol`. QuestDB's designated timestamp and symbol-indexed partitioning are purpose-built for this.
- **SQL compatibility** means our Go team does not need to learn a custom query language (unlike InfluxQL or Flux).
- **Built-in InfluxDB line protocol (ILP)** ingestion over TCP/UDP provides a high-throughput write path. Market data ingest workers write directly via ILP without HTTP overhead.
- **Columnar storage with compression** keeps storage costs manageable for multi-year tick data.

Data stored in QuestDB:
- Real-time and historical OHLCV (open/high/low/close/volume)
- Tick-level trade data for Elite tier subscribers
- Pre-computed technical indicators (SMA, EMA, RSI, MACD, Bollinger Bands)
- Market breadth and sector rotation metrics

#### Valkey 8

Valkey is the AWS-backed, fully open-source fork of Redis created after the Redis license change. It maintains full protocol compatibility with Redis 7.x clients, so we use the standard Go Redis client library (`go-redis/redis`).

Valkey serves multiple roles:
- **Session cache:** JWT token blacklist (for logout/revocation), session metadata
- **Rate limiting:** Sliding window counters per user per tier
- **Hot data cache:** Most-requested stock quotes, AI analysis results, user preferences
- **Pub/Sub backbone:** Internal pub/sub for WebSocket fan-out across multiple server instances
- **Distributed locks:** Preventing duplicate AI analysis runs via Redlock

TTL strategy:
- Stock quotes: 1 second (real-time) to 15 minutes (free tier delayed)
- AI analysis results: 1 hour (market hours) to 6 hours (after hours)
- User sessions: 30 days (sliding)
- Rate limit windows: 1 minute (sliding)

#### Redpanda

Redpanda is the event streaming backbone of the platform. It is Kafka API-compatible but written in C++ with a thread-per-core architecture, eliminating the need for a JVM, Zookeeper, or KRaft controllers.

Why Redpanda over Kafka:
- **10x lower p99 tail latency** (single-digit ms vs. Kafka's 10-50ms)
- **Single binary** -- no JVM tuning, no Zookeeper cluster, no KRaft migration headaches
- **Lower resource footprint** -- runs well on 3-node clusters with 4 vCPUs each
- **Built-in Schema Registry** -- Avro/Protobuf schema management without Confluent
- **Admin API + Console** -- built-in monitoring without additional tooling

Topic design:
- `market.quotes.raw` -- Raw quote data from providers (partitioned by symbol hash)
- `market.trades.raw` -- Raw trade data
- `market.news.raw` -- Raw news articles
- `ai.analysis.requests` -- AI analysis job requests
- `ai.analysis.results` -- Completed AI analysis results
- `alerts.triggers` -- Triggered alert events
- `user.events` -- User activity events (for analytics)

#### Typesense 27

Typesense provides sub-10ms search across tickers, company names, news articles, and SEC filings. It was chosen over Elasticsearch and Meilisearch for:

- **Simpler operations** -- single binary, no cluster management for our scale
- **Typo tolerance built-in** -- critical for ticker/company name search ("Appple" -> "Apple")
- **Real-time indexing** -- documents are searchable within 1 second of ingestion
- **Lower memory footprint** -- important for keeping infrastructure costs manageable

Collections:
- `instruments` -- Ticker symbols, company names, sectors, market cap
- `news` -- Articles with timestamps, sentiment scores, related tickers
- `filings` -- SEC filings with full-text content
- `analysts` -- Analyst names, firms, ratings history

### 3.3 AI/ML Layer

| Component | Technology | Why |
|-----------|-----------|-----|
| LLM | Claude 4.5 Sonnet API + OpenAI GPT-4o | News analysis, transcript scoring, market summaries |
| Speech-to-Text | Whisper API / Deepgram | Fed speech real-time transcription |
| Embeddings | Voyage AI / OpenAI | Financial document embeddings |
| Vector Store | pgvector (in PostgreSQL) | No separate vector DB needed |
| Orchestration | Temporal.io | Workflow orchestration for ML pipelines |

#### LLM Strategy: Dual-Provider

We use both Claude 4.5 Sonnet and GPT-4o, not for redundancy but because each excels at different financial analysis tasks:

- **Claude 4.5 Sonnet** is the primary model for:
  - Earnings call transcript analysis (superior at long-context reasoning)
  - SEC filing summarization (10-K, 10-Q documents routinely exceed 50K tokens)
  - Multi-factor stock scoring (better at structured output with numerical reasoning)
  - Market summary generation (more nuanced tone, less prone to hype language)

- **GPT-4o** handles:
  - Real-time news sentiment classification (lower latency for streaming use cases)
  - Quick ticker-specific Q&A in the chat interface
  - Fallback when Claude API experiences degradation

Both providers are accessed through a unified internal `LLMClient` interface that abstracts provider differences, handles retries, implements circuit breaking, and logs all prompts/responses for quality monitoring.

#### Speech-to-Text

Federal Reserve speeches and FOMC press conferences are transcribed in real-time:
- **Deepgram** is the primary provider for live streaming transcription (lower latency)
- **Whisper API** serves as batch fallback for processing recorded audio after the fact

Transcriptions are immediately fed into the Claude pipeline for Fed sentiment analysis.

#### Embeddings

Financial documents are embedded for semantic search and RAG (Retrieval-Augmented Generation):
- **Voyage AI** (`voyage-finance-2`) is the primary embedding model, specifically trained on financial text
- **OpenAI** (`text-embedding-3-large`) is the fallback
- Embeddings are stored in PostgreSQL via **pgvector** with HNSW indexes for approximate nearest neighbor search
- Documents are chunked using a financial-aware splitter that respects table boundaries and section headers

#### Temporal.io Orchestration

Temporal.io orchestrates all multi-step AI/ML workflows:

- **Earnings Analysis Workflow:** Detect earnings release -> fetch transcript -> chunk -> embed -> LLM analysis -> score -> store -> notify subscribers
- **Daily Digest Workflow:** Aggregate day's events -> rank by portfolio relevance -> generate personalized summary -> deliver via push/email
- **SEC Filing Workflow:** Detect new filing on EDGAR -> download -> parse XBRL -> chunk -> embed -> LLM summarize -> compare to previous filing -> store
- **Fed Speech Workflow:** Detect speech event -> stream audio -> transcribe -> analyze for policy signals -> update Fed sentiment index -> alert subscribers

Temporal was chosen over simpler job queues (like Asynq or River) because financial analysis workflows are inherently multi-step, long-running, and must be exactly-once. Temporal's durable execution guarantees that a workflow interrupted mid-analysis (e.g., LLM API timeout) resumes from the exact point of failure without re-processing completed steps.

### 3.4 Infrastructure & Observability

| Component | Technology | Why |
|-----------|-----------|-----|
| Container Runtime | Docker + ECS Fargate | Serverless containers, no EC2 management |
| IaC | Pulumi (Go) | Same language as application code, real programming constructs |
| CI/CD | GitHub Actions | Integrated with repo, sufficient for our scale |
| Observability | OpenTelemetry + Grafana Stack | Vendor-neutral telemetry, Grafana for visualization |
| Secrets | AWS Secrets Manager | Native ECS integration, automatic rotation |
| DNS + CDN | Cloudflare | DDoS protection, edge caching, WAF |

---

## 4. High-Level Data Flow

### 4.1 Market Data Ingestion Flow

```
External Providers              Ingest Workers           Redpanda              Consumers
+---------------+              +---------------+        +----------+          +------------------+
| Polygon.io    |--WebSocket-->| Quote Worker  |------->| market.  |--------->| QuestDB Writer   |
| (real-time)   |              | (Go routine)  |        | quotes.  |    |     | (batch insert)   |
+---------------+              +---------------+        | raw      |    |     +------------------+
                                                        +----------+    |
                                                                        |---->| Valkey Cache     |
                                                                        |     | (latest quote)   |
                                                                        |     +------------------+
                                                                        |
                                                                        |---->| WS Fan-out       |
                                                                        |     | (to subscribers) |
                                                                        |     +------------------+
                                                                        |
                                                                        +---->| Alert Evaluator  |
                                                                              | (price triggers) |
                                                                              +------------------+
```

**Step-by-step:**

1. **Ingest workers** maintain persistent WebSocket connections to Polygon.io (primary) and IEX Cloud (backup). Each worker runs as a dedicated goroutine pool handling ~1,000 symbols.
2. Raw quote/trade messages are normalized to the internal `MarketEvent` Protobuf schema and published to Redpanda topic `market.quotes.raw`, partitioned by symbol hash for ordering guarantees.
3. **QuestDB Writer** consumes from Redpanda in micro-batches (100ms window) and writes via ILP for maximum throughput. Target: >500K inserts/second.
4. **Valkey Cache** consumer updates the latest quote for each symbol. This serves the REST API for single-quote lookups without hitting QuestDB.
5. **WebSocket Fan-out** consumer pushes updates to all connected clients subscribed to the relevant symbol channel via Valkey Pub/Sub.
6. **Alert Evaluator** consumer checks each quote against active alert conditions (price above/below, percent change, volume spike) and publishes triggered alerts to `alerts.triggers`.

### 4.2 API Request Flow

```
Client Request
      |
      v
+------------------+
| Cloudflare Edge  |  -- WAF rules, bot detection, TLS termination
+--------|---------+
         |
+--------|---------+
| AWS ALB          |  -- Health checks, SSL offload, sticky sessions (WS)
+--------|---------+
         |
+--------|---------+
| Gin Router       |  -- Route matching, middleware chain
|  |               |
|  +-> Auth MW     |  -- JWT validation, user context injection
|  +-> RateLimit MW|  -- Tier-based rate limiting via Valkey
|  +-> Trace MW    |  -- OpenTelemetry span creation
|  +-> CORS MW     |  -- Origin validation
|  |               |
|  +-> Handler     |  -- Business logic delegation to module
|       |          |
|       v          |
|  Module Service  |  -- Domain logic (e.g., market.Service)
|       |          |
|       v          |
|  Repository      |  -- Data access (PostgreSQL, QuestDB, Valkey)
+------------------+
         |
         v
   JSON Response
```

**Key characteristics:**
- Every request gets a unique trace ID (propagated via `X-Request-ID` header or generated)
- Auth middleware extracts the JWT, validates it, and injects `UserContext` (user ID, tier, permissions) into the Gin context
- Rate limiting is enforced before any business logic executes
- Repository layer abstracts storage -- handlers never know if data came from cache or database

### 4.3 AI Analysis Pipeline Flow

```
Trigger (user request or scheduled)
      |
      v
+------------------+
| Temporal Workflow |
| "AnalyzeStock"   |
+--------|---------+
         |
         +---> Activity: Fetch latest data (quotes, fundamentals, news)
         |          |
         |          v
         |     Aggregate into analysis context
         |
         +---> Activity: Generate embeddings (Voyage AI)
         |          |
         |          v
         |     Store in pgvector, retrieve similar historical analyses
         |
         +---> Activity: LLM Analysis (Claude 4.5 Sonnet)
         |          |
         |          v
         |     Structured output: {score, reasoning, risks, catalysts}
         |
         +---> Activity: Validate & Store
         |          |
         |          v
         |     Write to PostgreSQL (ai.analyses table)
         |     Invalidate Valkey cache
         |
         +---> Activity: Notify subscribers
                    |
                    v
               Push notification + WebSocket event
```

---

## 5. Module Breakdown

### 5.1 Auth Module (`internal/auth`)

**Responsibility:** User registration, authentication, authorization, session management.

| Component | Description |
|-----------|-------------|
| `handler.go` | HTTP handlers for /auth/* endpoints |
| `service.go` | Business logic: registration flow, login, token refresh |
| `repository.go` | PostgreSQL queries for users, sessions |
| `jwt.go` | JWT generation, validation, refresh token rotation |
| `oauth.go` | Google and Apple OAuth2 flows |
| `middleware.go` | Gin middleware for JWT validation, role checking |

**Token Strategy:**
- Access token: JWT, 15-minute expiry, contains user ID + tier + permissions
- Refresh token: Opaque token stored in PostgreSQL, 30-day expiry, single-use (rotation)
- API key (Elite tier): 256-bit random, stored as bcrypt hash, no expiry but revocable

### 5.2 Market Data Module (`internal/market`)

**Responsibility:** Stock quotes, charts, fundamentals, options chains, technical indicators.

| Component | Description |
|-----------|-------------|
| `handler.go` | HTTP handlers for /stocks/* endpoints |
| `service.go` | Aggregation logic, tier-based data filtering |
| `quote_repo.go` | QuestDB queries for OHLCV and tick data |
| `fundamental_repo.go` | PostgreSQL queries for financials, ratios |
| `indicator.go` | Technical indicator calculations (SMA, EMA, RSI, MACD, Bollinger) |
| `options.go` | Options chain assembly, unusual activity detection |
| `provider.go` | External API client abstraction (Polygon, IEX) |

**Tier-based filtering:**
- Free tier: Quotes delayed by 15 minutes (stale cache TTL), daily OHLCV only
- Starter tier: Real-time quotes, 1-minute OHLCV
- Pro tier: + options chain, full technical indicators, tick data
- Elite tier: + dark pool prints, unusual options flow, Level 2 data

### 5.3 AI/ML Module (`internal/ai`)

**Responsibility:** AI-powered analysis, chat, daily digests, embeddings.

| Component | Description |
|-----------|-------------|
| `handler.go` | HTTP handlers for /ai/* endpoints |
| `service.go` | Orchestration of analysis workflows |
| `llm_client.go` | Unified interface for Claude + GPT-4o |
| `prompt.go` | Prompt templates with financial context injection |
| `embedder.go` | Document embedding via Voyage AI / OpenAI |
| `rag.go` | Retrieval-augmented generation pipeline |
| `scorer.go` | Multi-factor stock scoring algorithm |
| `digest.go` | Daily/weekly digest generation |
| `workflow.go` | Temporal workflow definitions |

**AI Query Limits:**
- Free: 0 (receives daily AI summary only)
- Starter: 5 AI queries/day
- Pro: 50 AI queries/day
- Elite: Unlimited

### 5.4 Portfolio Module (`internal/portfolio`)

**Responsibility:** Portfolio tracking, performance calculation, allocation analysis.

| Component | Description |
|-----------|-------------|
| `handler.go` | HTTP handlers for /portfolios/* endpoints |
| `service.go` | Portfolio CRUD, performance calculations |
| `repository.go` | PostgreSQL queries for holdings, transactions |
| `performance.go` | TWR, MWR, daily P&L, Sharpe ratio calculations |
| `allocation.go` | Sector, geography, asset class allocation analysis |
| `import.go` | CSV/broker import (Schwab, Fidelity, Interactive Brokers) |

### 5.5 Alerts Module (`internal/alerts`)

**Responsibility:** Price alerts, volume alerts, AI signal alerts, custom condition alerts.

| Component | Description |
|-----------|-------------|
| `handler.go` | HTTP handlers for /alerts/* endpoints |
| `service.go` | Alert CRUD, evaluation logic |
| `repository.go` | PostgreSQL queries for alert configurations |
| `evaluator.go` | Real-time alert condition evaluation (consumes from Redpanda) |
| `notifier.go` | Push notification, email, WebSocket delivery |

**Alert types:**
- Price above/below threshold
- Percent change (intraday, from entry price)
- Volume spike (>2x 20-day average)
- AI signal (sentiment shift, score change)
- Earnings/filing event
- Custom expression (Elite tier: `RSI(14) > 70 AND MACD_HIST < 0`)

### 5.6 Search Module (`internal/search`)

**Responsibility:** Full-text and fuzzy search across tickers, companies, news, and filings.

| Component | Description |
|-----------|-------------|
| `handler.go` | HTTP handlers for /search endpoint |
| `service.go` | Query parsing, multi-collection fan-out |
| `indexer.go` | Real-time index updates from Redpanda events |
| `typesense.go` | Typesense client wrapper |

**Search features:**
- Typo-tolerant ticker/company search ("TSLA", "Tesla", "Tesle" all resolve correctly)
- Weighted multi-field search (ticker > company name > sector > description)
- Faceted filtering (sector, market cap range, exchange)
- News search with date range and sentiment filters

### 5.7 Admin Module (`internal/admin`)

**Responsibility:** Internal admin dashboard, user management, system health, feature flags.

| Component | Description |
|-----------|-------------|
| `handler.go` | HTTP handlers for /admin/* endpoints (role-gated) |
| `service.go` | Admin operations: user lookup, subscription management |
| `metrics.go` | System health aggregation for admin dashboard |
| `flags.go` | Feature flag management (stored in PostgreSQL + cached in Valkey) |

---

## 6. Cross-Cutting Concerns

### 6.1 Structured Logging

All application logs are emitted as structured JSON using `slog` (Go 1.21+ standard library):

```json
{
  "time": "2026-02-17T14:30:00.123Z",
  "level": "INFO",
  "msg": "stock analysis completed",
  "trace_id": "abc123def456",
  "span_id": "789ghi",
  "user_id": "usr_01H...",
  "symbol": "AAPL",
  "model": "claude-4.5-sonnet",
  "latency_ms": 2340,
  "tokens_used": 4521,
  "module": "ai"
}
```

Log levels:
- `DEBUG` -- Detailed diagnostic information (disabled in production)
- `INFO` -- Normal operational events (request served, analysis completed)
- `WARN` -- Recoverable issues (cache miss, retry attempt, rate limit approaching)
- `ERROR` -- Failures requiring attention (external API error, database timeout)

Logs are shipped to **Grafana Loki** via the OpenTelemetry Collector for centralized querying and alerting.

### 6.2 Distributed Tracing (OpenTelemetry)

Every request is traced end-to-end using OpenTelemetry:

```
[Client] --> [Cloudflare] --> [ALB] --> [Gin] --> [Auth MW] --> [Handler] --> [Service] --> [Repository]
  |              |              |          |           |             |              |             |
  trace_id propagated via W3C Trace Context headers across all hops
```

Key instrumentation points:
- HTTP request/response (automatic via `otelgin` middleware)
- Database queries (PostgreSQL via `otelpgx`, QuestDB via custom spans)
- External API calls (LLM providers, market data providers)
- Redpanda produce/consume
- Valkey operations

Traces are exported to **Grafana Tempo** for visualization and correlation with logs and metrics.

### 6.3 Metrics (Prometheus)

Application metrics exposed at `/metrics` in Prometheus format:

| Metric | Type | Description |
|--------|------|-------------|
| `stoa_http_requests_total` | Counter | Total HTTP requests by method, path, status |
| `stoa_http_request_duration_seconds` | Histogram | Request latency distribution |
| `stoa_ws_connections_active` | Gauge | Current active WebSocket connections |
| `stoa_ws_messages_sent_total` | Counter | WebSocket messages sent by channel type |
| `stoa_ai_analysis_duration_seconds` | Histogram | AI analysis pipeline latency |
| `stoa_ai_tokens_used_total` | Counter | LLM tokens consumed by model, operation |
| `stoa_market_quotes_ingested_total` | Counter | Market data events ingested |
| `stoa_cache_hit_ratio` | Gauge | Valkey cache hit/miss ratio by key pattern |
| `stoa_alert_evaluations_total` | Counter | Alert conditions evaluated |
| `stoa_alert_triggers_total` | Counter | Alerts triggered and sent |

Dashboards in **Grafana** cover: system overview, per-module deep dives, AI cost tracking, and business metrics (active users, tier distribution, query volume).

### 6.4 Rate Limiting

Rate limiting is implemented as Gin middleware using Valkey sliding window counters:

```go
// Simplified rate limit check
func RateLimit(tier string) gin.HandlerFunc {
    limits := map[string]int{
        "free":    60,    // 60 req/min
        "starter": 300,   // 300 req/min
        "pro":     1000,  // 1000 req/min
        "elite":   5000,  // 5000 req/min
    }
    // Uses MULTI/EXEC with INCR + EXPIRE in Valkey
    // Returns 429 with Retry-After header when exceeded
}
```

Rate limit headers are included in every response:
```
X-RateLimit-Limit: 300
X-RateLimit-Remaining: 247
X-RateLimit-Reset: 1708185660
```

### 6.5 Circuit Breakers

External dependencies (LLM APIs, market data providers, database connections) are wrapped in circuit breakers using `sony/gobreaker`:

| Dependency | Failure Threshold | Reset Timeout | Fallback |
|-----------|-------------------|---------------|----------|
| Claude API | 5 failures / 30s | 60s | Switch to GPT-4o |
| GPT-4o API | 5 failures / 30s | 60s | Return cached analysis |
| Polygon.io | 3 failures / 10s | 30s | Switch to IEX Cloud |
| PostgreSQL | 3 failures / 10s | 15s | Serve from Valkey cache |
| QuestDB | 3 failures / 10s | 15s | Return stale cached data |
| Typesense | 5 failures / 30s | 30s | Fallback to PostgreSQL LIKE query |

Circuit breaker state transitions are logged and trigger PagerDuty alerts on OPEN state.

### 6.6 Security

| Concern | Implementation |
|---------|---------------|
| Authentication | JWT (RS256) with short-lived access tokens |
| Authorization | Role-based (user, admin) + tier-based feature gates |
| Input Validation | Request struct validation via `go-playground/validator` |
| SQL Injection | Parameterized queries only, no string concatenation |
| XSS | Response Content-Type enforcement, CSP headers |
| CORS | Strict origin allowlist per environment |
| Secrets | AWS Secrets Manager, never in environment variables |
| Encryption | TLS 1.3 in transit, AES-256 at rest (RDS, S3) |
| Audit Log | All admin actions and sensitive operations logged to immutable audit table |

---

## 7. Deployment Architecture

### 7.1 Environment Strategy

| Environment | Purpose | Infrastructure |
|-------------|---------|---------------|
| `local` | Developer machines | Docker Compose (all dependencies) |
| `staging` | Pre-production testing | AWS ECS Fargate (scaled down) |
| `production` | Live traffic | AWS ECS Fargate (auto-scaled) |

### 7.2 Production Topology

```
Region: us-east-1 (primary)
        us-west-2 (DR, future)

VPC: 10.0.0.0/16
  +-- Public Subnets (ALB, NAT Gateway)
  +-- Private Subnets (ECS tasks, databases)
  +-- Isolated Subnets (RDS, QuestDB, Redpanda)

ECS Services:
  stoa-api:       min 3, max 20 tasks (CPU/memory auto-scale)
  stoa-streaming: min 2, max 10 tasks (connection-count auto-scale)
  stoa-ingest:    min 2, max 5 tasks  (fixed, per-provider)
  stoa-worker:    min 2, max 10 tasks (queue-depth auto-scale)
  temporal-server: 3 tasks (fixed)

Databases:
  PostgreSQL: RDS Multi-AZ, db.r7g.xlarge, 500GB gp3
  QuestDB:    EC2 i4i.xlarge (NVMe for time-series), 3-node cluster
  Valkey:     ElastiCache Serverless (auto-scales)
  Redpanda:   3x i3en.xlarge (dedicated NVMe)
  Typesense:  3x c7g.xlarge (HA cluster)
```

### 7.3 CI/CD Pipeline

```
Push to main
      |
      v
GitHub Actions
      |
      +-> Lint (golangci-lint)
      +-> Test (unit + integration)
      +-> Build (Docker multi-stage)
      +-> Security Scan (Trivy)
      |
      v
Push to ECR
      |
      v
Deploy to Staging (automatic)
      |
      v
Integration Tests (against staging)
      |
      v
Manual Approval Gate
      |
      v
Deploy to Production (rolling update, 1 task at a time)
      |
      v
Smoke Tests + Canary Monitoring (5 minutes)
      |
      v
Full rollout or automatic rollback
```

---

## 8. Evolution Roadmap

### 8.1 Phase 1: Monolith (Current)

Single Go binary containing all modules. Single deployment, single scaling unit. This is the correct architecture for a team of 2-5 engineers building the initial product.

**When to move to Phase 2:** When the streaming module's resource profile (persistent WebSocket connections, high memory per connection) begins to conflict with the API server's scaling characteristics (stateless, CPU-bound, fast scale-up).

### 8.2 Phase 2: Extract Streaming Service

The WebSocket streaming server is the first extraction candidate because:
- It has fundamentally different scaling characteristics (connection-count vs. request-count)
- It has minimal shared state with other modules (reads from Redpanda + Valkey, no PostgreSQL writes)
- It benefits from different instance types (memory-optimized for connection state)

```
Before:  [Stoa Monolith] handles REST + WebSocket + Workers
After:   [Stoa API] handles REST
         [Stoa Stream] handles WebSocket (extracted)
         [Stoa Workers] handles background jobs
```

Communication between API and Stream services uses Redpanda topics (already in place) and Valkey pub/sub (already in place). No new infrastructure required.

### 8.3 Phase 3: Extract AI Service

If AI query volume grows significantly (>1M queries/day) or the AI team grows to 3+ engineers:
- Extract AI module into its own service with independent scaling
- Allows dedicated GPU instances if we bring model inference in-house
- Temporal workflows already provide clean service boundaries

### 8.4 Phase 4: Multi-Region

When user base expands beyond North America:
- Deploy read replicas and cache layers in eu-west-1 (London) and ap-northeast-1 (Tokyo)
- Market data ingest remains in us-east-1 (closest to NYSE/NASDAQ)
- Use Cloudflare Workers for edge-side request routing
- PostgreSQL logical replication for cross-region read replicas

### 8.5 Decision Framework

We extract a module into a separate service only when **at least two** of these conditions are true:

1. **Scaling divergence:** The module needs a fundamentally different scaling profile (instance type, min/max replicas, scaling trigger).
2. **Team autonomy:** A dedicated sub-team (3+ engineers) owns the module and their deployment cadence conflicts with others.
3. **Technology divergence:** The module would benefit from a different language/runtime (e.g., Python for ML model training).
4. **Failure isolation:** A failure in the module should not impact other modules (e.g., AI API outage should not affect portfolio tracking).

---

## Appendix A: Decision Records

| Decision | Date | Options Considered | Chosen | Rationale |
|----------|------|--------------------|--------|-----------|
| Primary language | 2026-01 | Go, Rust, TypeScript | Go | Best balance of performance, developer productivity, and ecosystem for financial streaming |
| Time-series DB | 2026-01 | TimescaleDB, QuestDB, ClickHouse | QuestDB | Purpose-built for financial OHLCV queries, ILP ingestion, SQL compatibility |
| Message broker | 2026-01 | Kafka, Redpanda, NATS | Redpanda | Kafka-compatible API with dramatically simpler operations |
| LLM provider | 2026-01 | Claude only, GPT-4o only, dual | Dual | Different models excel at different financial analysis tasks; redundancy for uptime |
| Vector DB | 2026-01 | Pinecone, Weaviate, pgvector | pgvector | Co-located with relational data, sufficient performance for our embedding volume |
| Workflow engine | 2026-02 | Temporal, Asynq, River | Temporal | Durable execution critical for multi-step financial analysis pipelines |
| Search engine | 2026-02 | Elasticsearch, Meilisearch, Typesense | Typesense | Simplest operations, built-in typo tolerance, sufficient for our search volume |
| Cache | 2026-02 | Redis, Valkey, Dragonfly | Valkey | Open source, AWS-backed, full Redis compatibility, no license risk |

---

## Appendix B: Glossary

| Term | Definition |
|------|-----------|
| OHLCV | Open, High, Low, Close, Volume -- standard price bar format |
| ILP | InfluxDB Line Protocol -- text-based protocol for time-series ingestion |
| TWR | Time-Weighted Return -- portfolio performance metric that eliminates cash flow timing effects |
| MWR | Money-Weighted Return -- portfolio performance metric that includes cash flow timing |
| RAG | Retrieval-Augmented Generation -- technique to ground LLM responses in factual documents |
| HNSW | Hierarchical Navigable Small World -- approximate nearest neighbor algorithm used by pgvector |
| FOMC | Federal Open Market Committee -- Fed's monetary policy body |
| Dark Pool | Private exchanges for trading securities not accessible on public exchanges |

---

*This is a living document. All architecture decisions are subject to revision as the product evolves and we learn from production data. Changes should be proposed via Architecture Decision Records (ADRs) and reviewed by the engineering team.*
