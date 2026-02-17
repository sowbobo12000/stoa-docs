# Stoa -- Database Schema Design

> **Version**: 1.0.0
> **Last Updated**: 2026-02-17
> **Authors**: Stoa Platform Team
> **Status**: Production

---

## Table of Contents

1. [Overview](#1-overview)
2. [PostgreSQL Schema](#2-postgresql-schema)
3. [QuestDB Time-Series Tables](#3-questdb-time-series-tables)
4. [pgvector Tables](#4-pgvector-tables)
5. [Indexes](#5-indexes)
6. [Data Retention Policies](#6-data-retention-policies)
7. [Migration Strategy](#7-migration-strategy)
8. [Entity-Relationship Summary](#8-entity-relationship-summary)
9. [Performance Considerations](#9-performance-considerations)

---

## 1. Overview

Stoa employs a three-database architecture, with each system chosen to serve a specific data access pattern. This separation allows each engine to operate at peak efficiency for its intended workload while keeping operational complexity manageable.

### 1.1 Database Systems

| Database | Version | Purpose | Deployment |
|----------|---------|---------|------------|
| **PostgreSQL** | 17.x | Relational data -- users, subscriptions, portfolios, alerts, AI query logs | AWS RDS (Multi-AZ) |
| **QuestDB** | 8.x | Time-series data -- stock quotes, options chains, news sentiment, economic events | Dedicated EC2 (NVMe) |
| **pgvector** | 0.8.x (extension on PostgreSQL 17) | Vector embeddings for semantic search and RAG-based AI queries | Same RDS instance as PostgreSQL |

### 1.2 Design Principles

- **UUIDs as primary keys** across all PostgreSQL tables for global uniqueness and safe distributed generation.
- **JSONB columns** for semi-structured data (watchlist symbols, alert conditions, notification preferences) to avoid premature schema rigidity.
- **Timestamps in UTC** everywhere. Client-side rendering handles timezone conversion.
- **Soft deletes** are avoided in favor of hard deletes with audit logging in a separate `audit_log` table (outside the scope of this document).
- **Foreign key constraints** are enforced in PostgreSQL. QuestDB tables are denormalized and do not reference PostgreSQL rows.

### 1.3 Connection Topology

```
stoa-api (Go) ──────► PostgreSQL 17 (+ pgvector)
     │                     ▲
     │                     │  golang pgx driver
     │                     │
     ├──────────────► QuestDB 8.x
     │                 (ILP ingestion / REST query)
     │
     └──────────────► Redis 7.x (session cache, pub/sub -- not covered here)
```

---

## 2. PostgreSQL Schema

All tables reside in the `public` schema unless otherwise noted. The pgvector extension tables reside in the `embeddings` schema.

### 2.1 `users`

Stores account identity and authentication metadata.

```sql
CREATE TABLE users (
    id              UUID        PRIMARY KEY DEFAULT gen_random_uuid(),
    email           TEXT        NOT NULL,
    name            TEXT        NOT NULL DEFAULT '',
    avatar_url      TEXT,
    auth_provider   TEXT        NOT NULL DEFAULT 'email',
        -- Allowed values: 'email', 'google', 'apple', 'github'
    subscription_tier TEXT      NOT NULL DEFAULT 'free',
        -- Allowed values: 'free', 'starter', 'pro', 'elite'
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now(),

    CONSTRAINT users_email_unique UNIQUE (email),
    CONSTRAINT users_auth_provider_check CHECK (
        auth_provider IN ('email', 'google', 'apple', 'github')
    ),
    CONSTRAINT users_subscription_tier_check CHECK (
        subscription_tier IN ('free', 'starter', 'pro', 'elite')
    )
);

-- Trigger to auto-update updated_at
CREATE OR REPLACE FUNCTION update_updated_at_column()
RETURNS TRIGGER AS $$
BEGIN
    NEW.updated_at = now();
    RETURN NEW;
END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER trg_users_updated_at
    BEFORE UPDATE ON users
    FOR EACH ROW
    EXECUTE FUNCTION update_updated_at_column();
```

**Column Notes**:

| Column | Type | Description |
|--------|------|-------------|
| `id` | UUID | Auto-generated v4 UUID. Used as the primary identity across all services. |
| `email` | TEXT | Unique. Validated at the application layer with RFC 5322 regex. |
| `name` | TEXT | Display name. Defaults to empty string, never NULL. |
| `avatar_url` | TEXT | Nullable. Populated from OAuth provider or user upload (S3 presigned URL). |
| `auth_provider` | TEXT | OAuth provider or `email` for password-based accounts. |
| `subscription_tier` | TEXT | Denormalized from `subscriptions` for fast middleware checks. Updated via trigger on `subscriptions`. |
| `created_at` | TIMESTAMPTZ | Account creation time. Immutable after INSERT. |
| `updated_at` | TIMESTAMPTZ | Last profile modification. Auto-updated via trigger. |

### 2.2 `subscriptions`

Manages Stripe billing state. One active subscription per user at a time.

```sql
CREATE TABLE subscriptions (
    id                      UUID        PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id                 UUID        NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    tier                    TEXT        NOT NULL DEFAULT 'free',
    stripe_customer_id      TEXT,
    stripe_subscription_id  TEXT,
    status                  TEXT        NOT NULL DEFAULT 'active',
        -- Allowed values: 'active', 'past_due', 'canceled', 'incomplete',
        --                 'incomplete_expired', 'trialing', 'paused'
    current_period_start    TIMESTAMPTZ,
    current_period_end      TIMESTAMPTZ,
    created_at              TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at              TIMESTAMPTZ NOT NULL DEFAULT now(),

    CONSTRAINT subscriptions_tier_check CHECK (
        tier IN ('free', 'starter', 'pro', 'elite')
    ),
    CONSTRAINT subscriptions_status_check CHECK (
        status IN ('active', 'past_due', 'canceled', 'incomplete',
                   'incomplete_expired', 'trialing', 'paused')
    ),
    CONSTRAINT subscriptions_stripe_customer_unique UNIQUE (stripe_customer_id),
    CONSTRAINT subscriptions_stripe_subscription_unique UNIQUE (stripe_subscription_id)
);

CREATE TRIGGER trg_subscriptions_updated_at
    BEFORE UPDATE ON subscriptions
    FOR EACH ROW
    EXECUTE FUNCTION update_updated_at_column();

-- Sync tier back to users table on subscription change
CREATE OR REPLACE FUNCTION sync_user_subscription_tier()
RETURNS TRIGGER AS $$
BEGIN
    UPDATE users SET subscription_tier = NEW.tier WHERE id = NEW.user_id;
    RETURN NEW;
END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER trg_subscriptions_sync_tier
    AFTER INSERT OR UPDATE OF tier ON subscriptions
    FOR EACH ROW
    EXECUTE FUNCTION sync_user_subscription_tier();
```

**Column Notes**:

| Column | Type | Description |
|--------|------|-------------|
| `id` | UUID | Subscription record ID. |
| `user_id` | UUID | FK to `users.id`. Cascading delete removes subscription when user is deleted. |
| `tier` | TEXT | The subscription tier this record represents. |
| `stripe_customer_id` | TEXT | Nullable for free-tier users who have never entered payment. Unique when present. |
| `stripe_subscription_id` | TEXT | Nullable for free-tier. Maps to Stripe Subscription object ID. |
| `status` | TEXT | Mirrors Stripe subscription status. Webhook-driven updates. |
| `current_period_start` | TIMESTAMPTZ | Start of current billing cycle. NULL for free tier. |
| `current_period_end` | TIMESTAMPTZ | End of current billing cycle. Used for grace period logic. |

### 2.3 `watchlists`

Users can create multiple named watchlists. One watchlist per user is marked as default.

```sql
CREATE TABLE watchlists (
    id          UUID        PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id     UUID        NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    name        TEXT        NOT NULL DEFAULT 'My Watchlist',
    symbols     JSONB       NOT NULL DEFAULT '[]'::jsonb,
        -- Example: ["AAPL", "MSFT", "TSLA", "NVDA"]
    is_default  BOOLEAN     NOT NULL DEFAULT false,
    created_at  TIMESTAMPTZ NOT NULL DEFAULT now(),

    CONSTRAINT watchlists_name_per_user UNIQUE (user_id, name)
);

-- Ensure at most one default watchlist per user
CREATE UNIQUE INDEX idx_watchlists_default_per_user
    ON watchlists (user_id)
    WHERE is_default = true;
```

**Column Notes**:

| Column | Type | Description |
|--------|------|-------------|
| `symbols` | JSONB | Array of ticker symbols. Validated at app layer to ensure uppercase strings. Max 50 symbols for free tier, 200 for elite. |
| `is_default` | BOOLEAN | Partial unique index ensures only one default per user. The default watchlist is displayed on the dashboard. |

### 2.4 `portfolios`

Container for a set of holdings. Users may maintain multiple portfolios (e.g., "Retirement", "Trading").

```sql
CREATE TABLE portfolios (
    id          UUID        PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id     UUID        NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    name        TEXT        NOT NULL DEFAULT 'My Portfolio',
    created_at  TIMESTAMPTZ NOT NULL DEFAULT now(),

    CONSTRAINT portfolios_name_per_user UNIQUE (user_id, name)
);
```

### 2.5 `portfolio_holdings`

Current state of positions within a portfolio. This is a derived/materialized view of transactions, kept in sync by the transaction insertion logic.

```sql
CREATE TABLE portfolio_holdings (
    id              UUID        PRIMARY KEY DEFAULT gen_random_uuid(),
    portfolio_id    UUID        NOT NULL REFERENCES portfolios(id) ON DELETE CASCADE,
    symbol          TEXT        NOT NULL,
    shares          NUMERIC(18, 8) NOT NULL DEFAULT 0,
        -- 8 decimal places to support fractional shares
    avg_cost        NUMERIC(18, 4) NOT NULL DEFAULT 0,
        -- Volume-weighted average cost basis per share
    added_at        TIMESTAMPTZ NOT NULL DEFAULT now(),

    CONSTRAINT portfolio_holdings_symbol_per_portfolio UNIQUE (portfolio_id, symbol),
    CONSTRAINT portfolio_holdings_shares_non_negative CHECK (shares >= 0)
);
```

**Column Notes**:

| Column | Type | Description |
|--------|------|-------------|
| `shares` | NUMERIC(18,8) | Supports fractional shares down to 8 decimal places (e.g., 0.00000001 BTC equivalent). |
| `avg_cost` | NUMERIC(18,4) | Weighted average cost basis. Recomputed on every BUY transaction; unchanged on SELL (FIFO cost basis tracked separately if needed). |

### 2.6 `portfolio_transactions`

Immutable log of all buy/sell actions within a portfolio.

```sql
CREATE TABLE portfolio_transactions (
    id              UUID        PRIMARY KEY DEFAULT gen_random_uuid(),
    portfolio_id    UUID        NOT NULL REFERENCES portfolios(id) ON DELETE CASCADE,
    symbol          TEXT        NOT NULL,
    type            TEXT        NOT NULL,
        -- Allowed values: 'buy', 'sell', 'dividend', 'split'
    shares          NUMERIC(18, 8) NOT NULL,
    price           NUMERIC(18, 4) NOT NULL,
    executed_at     TIMESTAMPTZ NOT NULL DEFAULT now(),

    CONSTRAINT portfolio_transactions_type_check CHECK (
        type IN ('buy', 'sell', 'dividend', 'split')
    ),
    CONSTRAINT portfolio_transactions_shares_positive CHECK (shares > 0),
    CONSTRAINT portfolio_transactions_price_non_negative CHECK (price >= 0)
);
```

**Column Notes**:

| Column | Type | Description |
|--------|------|-------------|
| `type` | TEXT | `buy` and `sell` are standard trades. `dividend` records cash dividends (price = dividend amount, shares = shares held). `split` records stock splits (shares = multiplier, price = 0). |
| `executed_at` | TIMESTAMPTZ | User-provided execution time. Defaults to now() but can be backdated for manual entry of historical trades. |

### 2.7 `alerts`

User-configured alert rules. The alert engine evaluates active alerts against real-time data.

```sql
CREATE TABLE alerts (
    id              UUID        PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id         UUID        NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    symbol          TEXT        NOT NULL,
    type            TEXT        NOT NULL,
        -- Allowed values: 'price_above', 'price_below', 'price_pct_change',
        --                 'volume_spike', 'news_sentiment', 'technical_signal',
        --                 'earnings'
    condition       JSONB       NOT NULL DEFAULT '{}'::jsonb,
        -- Structure varies by type. Examples:
        -- price_above:     {"target": 195.50}
        -- price_pct_change: {"pct": 5.0, "window": "1d"}
        -- volume_spike:    {"multiplier": 3.0}
        -- news_sentiment:  {"below": 3, "source": "all"}
        -- technical_signal: {"indicator": "rsi", "threshold": 30, "direction": "below"}
    is_active       BOOLEAN     NOT NULL DEFAULT true,
    triggered_at    TIMESTAMPTZ,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),

    CONSTRAINT alerts_type_check CHECK (
        type IN ('price_above', 'price_below', 'price_pct_change',
                 'volume_spike', 'news_sentiment', 'technical_signal',
                 'earnings')
    )
);
```

**Column Notes**:

| Column | Type | Description |
|--------|------|-------------|
| `condition` | JSONB | Polymorphic condition payload. Schema validated at the application layer based on `type`. |
| `is_active` | BOOLEAN | Set to `false` after triggering (one-shot alerts) or by user deactivation. Recurring alerts remain `true`. |
| `triggered_at` | TIMESTAMPTZ | NULL if never triggered. Updated when the alert engine fires the alert. |

### 2.8 `ai_queries`

Audit log for all AI assistant interactions. Used for billing (token tracking), analytics, and compliance.

```sql
CREATE TABLE ai_queries (
    id          UUID        PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id     UUID        NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    query       TEXT        NOT NULL,
    response    TEXT        NOT NULL,
    tokens_used INTEGER     NOT NULL DEFAULT 0,
    model       TEXT        NOT NULL DEFAULT 'gpt-4o',
        -- e.g., 'gpt-4o', 'gpt-4o-mini', 'claude-3.5-sonnet'
    created_at  TIMESTAMPTZ NOT NULL DEFAULT now(),

    CONSTRAINT ai_queries_tokens_non_negative CHECK (tokens_used >= 0)
);
```

**Column Notes**:

| Column | Type | Description |
|--------|------|-------------|
| `query` | TEXT | The user's natural-language question. Truncated at 10,000 characters at the API layer. |
| `response` | TEXT | The AI-generated response. Stored in full for audit purposes. |
| `tokens_used` | INTEGER | Total token count (prompt + completion). Used for per-user rate limiting and billing. |
| `model` | TEXT | The LLM model identifier used for this query. Useful for cost tracking across model versions. |

### 2.9 `user_preferences`

One-to-one extension of `users` for application preferences. Separated to avoid bloating the frequently-read `users` row.

```sql
CREATE TABLE user_preferences (
    user_id                 UUID        PRIMARY KEY REFERENCES users(id) ON DELETE CASCADE,
    theme                   TEXT        NOT NULL DEFAULT 'dark',
        -- Allowed values: 'dark', 'light', 'system'
    default_chart_interval  TEXT        NOT NULL DEFAULT '1d',
        -- Allowed values: '1m', '5m', '15m', '1h', '4h', '1d', '1w', '1mo'
    notifications           JSONB       NOT NULL DEFAULT '{
        "push_enabled": true,
        "email_enabled": true,
        "price_alerts": true,
        "news_alerts": true,
        "earnings_alerts": true,
        "digest_morning": true,
        "digest_evening": false
    }'::jsonb,
    language                TEXT        NOT NULL DEFAULT 'en',
    timezone                TEXT        NOT NULL DEFAULT 'America/New_York',
    created_at              TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at              TIMESTAMPTZ NOT NULL DEFAULT now(),

    CONSTRAINT user_preferences_theme_check CHECK (
        theme IN ('dark', 'light', 'system')
    ),
    CONSTRAINT user_preferences_interval_check CHECK (
        default_chart_interval IN ('1m', '5m', '15m', '1h', '4h', '1d', '1w', '1mo')
    )
);

CREATE TRIGGER trg_user_preferences_updated_at
    BEFORE UPDATE ON user_preferences
    FOR EACH ROW
    EXECUTE FUNCTION update_updated_at_column();

-- Auto-create preferences row when a new user is inserted
CREATE OR REPLACE FUNCTION create_default_preferences()
RETURNS TRIGGER AS $$
BEGIN
    INSERT INTO user_preferences (user_id) VALUES (NEW.id);
    RETURN NEW;
END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER trg_users_create_preferences
    AFTER INSERT ON users
    FOR EACH ROW
    EXECUTE FUNCTION create_default_preferences();
```

**Notifications JSONB Schema**:

```json
{
    "push_enabled": true,
    "email_enabled": true,
    "price_alerts": true,
    "news_alerts": true,
    "earnings_alerts": true,
    "digest_morning": true,
    "digest_evening": false
}
```

---

## 3. QuestDB Time-Series Tables

QuestDB tables are created via SQL but use QuestDB's column-oriented, append-only storage engine. Data is ingested via the InfluxDB Line Protocol (ILP) over TCP for maximum throughput. Queries use standard SQL via the PostgreSQL wire protocol or REST API.

### 3.1 `stock_quotes`

Stores OHLCV data at the finest available granularity (1-minute bars from Polygon.io, tick-level from direct feeds).

```sql
CREATE TABLE stock_quotes (
    timestamp   TIMESTAMP,
    symbol      SYMBOL CAPACITY 10000 INDEX,
    open        DOUBLE,
    high        DOUBLE,
    low         DOUBLE,
    close       DOUBLE,
    volume      LONG,
    vwap        DOUBLE
) TIMESTAMP(timestamp) PARTITION BY MONTH
  WAL
  DEDUP KEYS(timestamp, symbol);
```

**Design Decisions**:

| Aspect | Decision | Rationale |
|--------|----------|-----------|
| `symbol` as SYMBOL type | Uses QuestDB's SYMBOL type (dictionary-encoded string) | Dramatically reduces storage for repeated ticker strings. CAPACITY 10000 accommodates all US-listed equities. |
| Partitioning | PARTITION BY MONTH | Balances query performance with partition count. Monthly partitions yield ~252 trading days per partition. |
| WAL | Write-Ahead Log enabled | Ensures durability and supports concurrent reads during writes. |
| DEDUP | Keyed on (timestamp, symbol) | Prevents duplicate bars from re-ingestion or provider retransmission. |

**Typical Query Patterns**:

```sql
-- Latest quote for a symbol
SELECT * FROM stock_quotes
WHERE symbol = 'AAPL'
ORDER BY timestamp DESC
LIMIT 1;

-- Daily OHLCV aggregation (for charts)
SELECT
    timestamp,
    first(open) AS open,
    max(high)   AS high,
    min(low)    AS low,
    last(close) AS close,
    sum(volume) AS volume,
    avg(vwap)   AS vwap
FROM stock_quotes
WHERE symbol = 'AAPL'
  AND timestamp IN '2026-01-01'
SAMPLE BY 1d;
```

### 3.2 `options_chain`

Stores full options chain snapshots. Ingested at configurable intervals (1-minute during market hours for Pro/Elite).

```sql
CREATE TABLE options_chain (
    timestamp   TIMESTAMP,
    symbol      SYMBOL CAPACITY 10000 INDEX,
    expiration  TIMESTAMP,
    strike      DOUBLE,
    type        SYMBOL CAPACITY 2 INDEX,
        -- 'call' or 'put'
    bid         DOUBLE,
    ask         DOUBLE,
    volume      LONG,
    oi          LONG,
        -- Open Interest
    iv          DOUBLE,
        -- Implied Volatility (decimal, e.g., 0.35 = 35%)
    delta       DOUBLE,
    gamma       DOUBLE,
    theta       DOUBLE,
    vega        DOUBLE
) TIMESTAMP(timestamp) PARTITION BY MONTH
  WAL
  DEDUP KEYS(timestamp, symbol, expiration, strike, type);
```

**Column Notes**:

| Column | Type | Description |
|--------|------|-------------|
| `symbol` | SYMBOL | Underlying ticker (e.g., `AAPL`), not the OCC option symbol. |
| `expiration` | TIMESTAMP | Option expiration date. Stored as midnight UTC of the expiration day. |
| `strike` | DOUBLE | Strike price in USD. |
| `type` | SYMBOL | `call` or `put`. Dictionary-encoded for storage efficiency. |
| `oi` | LONG | Open interest at time of snapshot. Updated daily by exchanges; intraday values may lag. |
| `iv` | DOUBLE | Implied volatility as a decimal fraction (0.35 = 35%). Computed by data provider (Polygon/OPRA). |
| `delta` through `vega` | DOUBLE | Greeks computed by the data provider or by Stoa's options pricing engine (Black-Scholes with dividend adjustment). |

### 3.3 `news_articles`

Stores news articles with pre-computed sentiment scores. Sentiment is computed by the AI pipeline at ingestion time.

```sql
CREATE TABLE news_articles (
    timestamp       TIMESTAMP,
    id              SYMBOL CAPACITY 500000,
        -- Unique article ID from the news provider
    symbol          SYMBOL CAPACITY 10000 INDEX,
    title           STRING,
    source          SYMBOL CAPACITY 500 INDEX,
        -- e.g., 'reuters', 'bloomberg', 'seekingalpha', 'cnbc'
    sentiment_score DOUBLE,
        -- Range: 1.0 (extremely bearish) to 10.0 (extremely bullish)
    url             STRING
) TIMESTAMP(timestamp) PARTITION BY MONTH
  WAL
  DEDUP KEYS(timestamp, id);
```

**Column Notes**:

| Column | Type | Description |
|--------|------|-------------|
| `id` | SYMBOL | Provider-assigned unique article ID (e.g., Benzinga article ID). Used for dedup. |
| `sentiment_score` | DOUBLE | 1.0-10.0 scale. Computed by GPT-4o-mini with a standardized prompt. 5.0 = neutral. Scores are source-credibility-weighted at query time, not at storage time. |
| `source` | SYMBOL | Normalized source name. Used for credibility weighting. |

### 3.4 `economic_events`

Stores macroeconomic calendar events with actual vs. forecast comparisons.

```sql
CREATE TABLE economic_events (
    timestamp   TIMESTAMP,
    event_name  SYMBOL CAPACITY 200 INDEX,
        -- e.g., 'CPI_YOY', 'NFP', 'FOMC_RATE', 'GDP_QOQ', 'RETAIL_SALES'
    actual      DOUBLE,
    forecast    DOUBLE,
    previous    DOUBLE,
    impact      SYMBOL CAPACITY 3
        -- 'high', 'medium', 'low'
) TIMESTAMP(timestamp) PARTITION BY YEAR
  WAL
  DEDUP KEYS(timestamp, event_name);
```

**Column Notes**:

| Column | Type | Description |
|--------|------|-------------|
| `event_name` | SYMBOL | Normalized event identifier. Uses a controlled vocabulary maintained in application config. |
| `actual` | DOUBLE | The reported value. NULL before the release. Updated in real-time when the figure is published. |
| `forecast` | DOUBLE | Consensus forecast prior to release. |
| `previous` | DOUBLE | The value from the prior period. May be revised; we store the value known at event time. |
| `impact` | SYMBOL | Subjective market impact classification. `high` = FOMC, CPI, NFP. `medium` = retail sales, housing. `low` = minor indicators. |

---

## 4. pgvector Tables

The `pgvector` extension is installed on the same PostgreSQL 17 instance. Tables reside in a dedicated `embeddings` schema for organizational clarity.

### 4.1 Extension Setup

```sql
-- Enable the pgvector extension
CREATE EXTENSION IF NOT EXISTS vector;

-- Create dedicated schema
CREATE SCHEMA IF NOT EXISTS embeddings;
```

### 4.2 `embeddings.document_embeddings`

Stores vector embeddings for semantic search across multiple content types (news articles, SEC filings, earnings transcripts, research reports).

```sql
CREATE TABLE embeddings.document_embeddings (
    id          UUID        PRIMARY KEY DEFAULT gen_random_uuid(),
    source_type TEXT        NOT NULL,
        -- Allowed values: 'news', 'sec_filing', 'earnings_transcript',
        --                 'research_report', 'fed_speech', 'user_note'
    source_id   TEXT        NOT NULL,
        -- External ID from the source system (e.g., QuestDB news_articles.id,
        -- SEC EDGAR accession number)
    content     TEXT        NOT NULL,
        -- The text chunk that was embedded. Stored for display in search results.
    embedding   vector(1536) NOT NULL,
        -- OpenAI text-embedding-3-small output (1536 dimensions)
    metadata    JSONB       NOT NULL DEFAULT '{}'::jsonb,
        -- Flexible metadata. Examples:
        -- news: {"symbol": "AAPL", "source": "reuters", "published_at": "2026-01-15T14:30:00Z"}
        -- sec_filing: {"symbol": "AAPL", "form_type": "10-K", "filed_at": "2026-01-28"}
        -- earnings_transcript: {"symbol": "MSFT", "quarter": "Q1-2026", "speaker": "CEO"}
    created_at  TIMESTAMPTZ NOT NULL DEFAULT now(),

    CONSTRAINT document_embeddings_source_type_check CHECK (
        source_type IN ('news', 'sec_filing', 'earnings_transcript',
                        'research_report', 'fed_speech', 'user_note')
    )
);
```

**Column Notes**:

| Column | Type | Description |
|--------|------|-------------|
| `source_type` | TEXT | Discriminator for the type of document. Enables filtered vector search (e.g., search only within SEC filings). |
| `source_id` | TEXT | Opaque identifier linking back to the source system. Combined with `source_type`, this is logically unique. |
| `content` | TEXT | The raw text chunk (typically 500-1000 tokens). Stored so that search results can display the matching passage without a round-trip to the source. |
| `embedding` | vector(1536) | 1536-dimensional vector from OpenAI `text-embedding-3-small`. Chosen for the balance between quality and storage cost. |
| `metadata` | JSONB | Flexible key-value metadata. Indexed via GIN for filtered queries (e.g., `metadata->>'symbol' = 'AAPL'`). |

### 4.3 Semantic Search Query Pattern

```sql
-- Find the 10 most semantically similar documents to a query embedding
-- with optional filtering by source type and symbol
SELECT
    id,
    source_type,
    content,
    metadata,
    1 - (embedding <=> $1::vector) AS similarity
FROM embeddings.document_embeddings
WHERE source_type = 'earnings_transcript'
  AND metadata->>'symbol' = 'AAPL'
ORDER BY embedding <=> $1::vector
LIMIT 10;
```

The `<=>` operator computes cosine distance. The HNSW index (see Section 5) accelerates this to sub-millisecond latency for datasets up to ~10M vectors.

---

## 5. Indexes

### 5.1 PostgreSQL B-Tree Indexes

```sql
-- users
CREATE INDEX idx_users_email ON users (email);
CREATE INDEX idx_users_auth_provider ON users (auth_provider);
CREATE INDEX idx_users_subscription_tier ON users (subscription_tier);
CREATE INDEX idx_users_created_at ON users (created_at);

-- subscriptions
CREATE INDEX idx_subscriptions_user_id ON subscriptions (user_id);
CREATE INDEX idx_subscriptions_status ON subscriptions (status);
CREATE INDEX idx_subscriptions_stripe_customer_id ON subscriptions (stripe_customer_id);
CREATE INDEX idx_subscriptions_current_period_end ON subscriptions (current_period_end);

-- watchlists
CREATE INDEX idx_watchlists_user_id ON watchlists (user_id);

-- portfolios
CREATE INDEX idx_portfolios_user_id ON portfolios (user_id);

-- portfolio_holdings
CREATE INDEX idx_portfolio_holdings_portfolio_id ON portfolio_holdings (portfolio_id);
CREATE INDEX idx_portfolio_holdings_symbol ON portfolio_holdings (symbol);

-- portfolio_transactions
CREATE INDEX idx_portfolio_transactions_portfolio_id ON portfolio_transactions (portfolio_id);
CREATE INDEX idx_portfolio_transactions_symbol ON portfolio_transactions (symbol);
CREATE INDEX idx_portfolio_transactions_executed_at ON portfolio_transactions (executed_at DESC);

-- alerts
CREATE INDEX idx_alerts_user_id ON alerts (user_id);
CREATE INDEX idx_alerts_symbol ON alerts (symbol);
CREATE INDEX idx_alerts_active ON alerts (is_active) WHERE is_active = true;
CREATE INDEX idx_alerts_type ON alerts (type);

-- ai_queries
CREATE INDEX idx_ai_queries_user_id ON ai_queries (user_id);
CREATE INDEX idx_ai_queries_created_at ON ai_queries (created_at DESC);
CREATE INDEX idx_ai_queries_model ON ai_queries (model);
```

### 5.2 GIN Indexes for JSONB Columns

```sql
-- Watchlist symbols: enables fast @> containment checks
-- e.g., WHERE symbols @> '["AAPL"]'
CREATE INDEX idx_watchlists_symbols ON watchlists USING GIN (symbols jsonb_path_ops);

-- Alert conditions: enables flexible querying of condition payloads
CREATE INDEX idx_alerts_condition ON alerts USING GIN (condition jsonb_path_ops);

-- User preferences notifications: enables querying by notification settings
CREATE INDEX idx_user_preferences_notifications
    ON user_preferences USING GIN (notifications jsonb_path_ops);

-- Document embeddings metadata: enables filtered vector search
CREATE INDEX idx_document_embeddings_metadata
    ON embeddings.document_embeddings USING GIN (metadata jsonb_path_ops);
```

### 5.3 HNSW Index for pgvector

```sql
-- HNSW index for approximate nearest neighbor search on document embeddings
-- Parameters tuned for recall vs. speed trade-off:
--   m = 16: number of bi-directional links per node (higher = better recall, more memory)
--   ef_construction = 128: search depth during index build (higher = better index quality)
CREATE INDEX idx_document_embeddings_hnsw
    ON embeddings.document_embeddings
    USING hnsw (embedding vector_cosine_ops)
    WITH (m = 16, ef_construction = 128);
```

**Runtime Tuning**:

```sql
-- Set search-time ef parameter (higher = better recall, slower query)
-- Default: 40. Recommended for production: 64-128.
SET hnsw.ef_search = 100;
```

### 5.4 Composite and Partial Indexes

```sql
-- Composite index for common portfolio query pattern
CREATE INDEX idx_portfolio_transactions_portfolio_symbol_date
    ON portfolio_transactions (portfolio_id, symbol, executed_at DESC);

-- Partial index for active alerts only (used by the alert engine)
CREATE INDEX idx_alerts_active_symbol
    ON alerts (symbol, type)
    WHERE is_active = true;

-- Partial index for users with active paid subscriptions
CREATE INDEX idx_subscriptions_active_paid
    ON subscriptions (user_id, tier)
    WHERE status = 'active' AND tier != 'free';
```

---

## 6. Data Retention Policies

### 6.1 QuestDB Partitioning and Retention

QuestDB tables are partitioned by time (MONTH or YEAR as defined above). Retention is enforced by dropping old partitions.

| Table | Partition | Free Tier Retention | Starter Retention | Pro Retention | Elite Retention |
|-------|-----------|--------------------|--------------------|---------------|-----------------|
| `stock_quotes` | MONTH | 3 months | 1 year | 5 years | 20 years |
| `options_chain` | MONTH | 1 month | 6 months | 2 years | 10 years |
| `news_articles` | MONTH | 1 month | 6 months | 3 years | Unlimited |
| `economic_events` | YEAR | 2 years | 10 years | 20 years | Unlimited |

**Retention Enforcement**:

```sql
-- Example: Drop stock_quotes partitions older than 3 months (free tier)
ALTER TABLE stock_quotes DROP PARTITION
WHERE timestamp < dateadd('M', -3, now());
```

Retention jobs run as scheduled cron tasks via the `stoa-scheduler` service (a Go binary using `robfig/cron`). The scheduler queries user tiers and applies the most restrictive retention policy that no active subscriber needs. In practice, we retain data for the longest-subscribed tier (Elite = unlimited for most tables) and enforce access control at the API layer.

### 6.2 PostgreSQL Data Retention

| Table | Policy |
|-------|--------|
| `users` | Retained indefinitely while account is active. GDPR deletion request triggers hard delete cascade. |
| `subscriptions` | Retained for 7 years for financial audit compliance. |
| `ai_queries` | Retained for 90 days. Aggregated statistics retained indefinitely. |
| `watchlists`, `portfolios` | Retained while user account exists. |
| `alerts` | Triggered/inactive alerts older than 90 days are archived then deleted. |

### 6.3 pgvector Data Retention

| Source Type | Retention |
|-------------|-----------|
| `news` | 1 year (embeddings are less useful for old news) |
| `sec_filing` | 5 years |
| `earnings_transcript` | 5 years |
| `research_report` | 2 years |
| `fed_speech` | 10 years |
| `user_note` | Retained while user account exists |

A nightly cleanup job deletes expired embeddings:

```sql
DELETE FROM embeddings.document_embeddings
WHERE source_type = 'news'
  AND created_at < now() - INTERVAL '1 year';
```

---

## 7. Migration Strategy

### 7.1 Tool: golang-migrate

Stoa uses [golang-migrate](https://github.com/golang-migrate/migrate) for PostgreSQL schema migrations. Migrations are stored in the `stoa-api` repository under `migrations/`.

**Directory Structure**:

```
stoa-api/
└── migrations/
    ├── 000001_create_users_table.up.sql
    ├── 000001_create_users_table.down.sql
    ├── 000002_create_subscriptions_table.up.sql
    ├── 000002_create_subscriptions_table.down.sql
    ├── 000003_create_watchlists_table.up.sql
    ├── 000003_create_watchlists_table.down.sql
    ├── 000004_create_portfolios_table.up.sql
    ├── 000004_create_portfolios_table.down.sql
    ├── 000005_create_portfolio_holdings_table.up.sql
    ├── 000005_create_portfolio_holdings_table.down.sql
    ├── 000006_create_portfolio_transactions_table.up.sql
    ├── 000006_create_portfolio_transactions_table.down.sql
    ├── 000007_create_alerts_table.up.sql
    ├── 000007_create_alerts_table.down.sql
    ├── 000008_create_ai_queries_table.up.sql
    ├── 000008_create_ai_queries_table.down.sql
    ├── 000009_create_user_preferences_table.up.sql
    ├── 000009_create_user_preferences_table.down.sql
    ├── 000010_create_pgvector_extension.up.sql
    ├── 000010_create_pgvector_extension.down.sql
    ├── 000011_create_document_embeddings_table.up.sql
    ├── 000011_create_document_embeddings_table.down.sql
    ├── 000012_create_indexes.up.sql
    └── 000012_create_indexes.down.sql
```

### 7.2 Migration Commands

```bash
# Run all pending migrations
migrate -path migrations/ -database "$DATABASE_URL" up

# Rollback the last migration
migrate -path migrations/ -database "$DATABASE_URL" down 1

# Go to a specific version
migrate -path migrations/ -database "$DATABASE_URL" goto 8

# Check current version
migrate -path migrations/ -database "$DATABASE_URL" version

# Force version (for fixing dirty state)
migrate -path migrations/ -database "$DATABASE_URL" force 8
```

### 7.3 Migration Best Practices

1. **Every migration must be reversible**. The `down` file must undo exactly what the `up` file does.
2. **No data migrations in schema files**. Data backfills are separate scripts.
3. **Use transactions**. Wrap each migration in `BEGIN; ... COMMIT;` (golang-migrate does not do this automatically for PostgreSQL).
4. **Test migrations on a staging snapshot** of production data before deploying.
5. **Never edit a deployed migration**. Always create a new migration to alter a previous one.
6. **Naming convention**: `NNNNNN_description.up.sql` / `NNNNNN_description.down.sql`.

### 7.4 QuestDB Migrations

QuestDB does not support traditional DDL migrations. Table creation and schema changes are managed via:

1. **Initialization scripts** run by the `stoa-scheduler` on startup.
2. **Column additions** use `ALTER TABLE ADD COLUMN` (QuestDB supports this).
3. **Breaking changes** require creating a new table and backfilling, then atomically switching the application config.

### 7.5 CI/CD Integration

```yaml
# .github/workflows/migrate.yml (excerpt)
- name: Run database migrations
  env:
    DATABASE_URL: ${{ secrets.DATABASE_URL }}
  run: |
    migrate -path migrations/ -database "$DATABASE_URL" up
```

Migrations are run as a pre-deploy step in the CI/CD pipeline. The deployment is blocked if any migration fails.

---

## 8. Entity-Relationship Summary

```
users 1───────* subscriptions
  │
  ├──1────────* watchlists
  │
  ├──1────────* portfolios
  │                │
  │                ├──1────* portfolio_holdings
  │                │
  │                └──1────* portfolio_transactions
  │
  ├──1────────* alerts
  │
  ├──1────────* ai_queries
  │
  └──1────────1 user_preferences

embeddings.document_embeddings  (standalone, no FK to other tables)
```

**Key Relationships**:

| Parent | Child | Cardinality | ON DELETE |
|--------|-------|-------------|-----------|
| users | subscriptions | 1:N | CASCADE |
| users | watchlists | 1:N | CASCADE |
| users | portfolios | 1:N | CASCADE |
| portfolios | portfolio_holdings | 1:N | CASCADE |
| portfolios | portfolio_transactions | 1:N | CASCADE |
| users | alerts | 1:N | CASCADE |
| users | ai_queries | 1:N | CASCADE |
| users | user_preferences | 1:1 | CASCADE |

---

## 9. Performance Considerations

### 9.1 Connection Pooling

- **PgBouncer** in front of PostgreSQL in transaction mode. Pool size: 50 connections per API instance.
- QuestDB connections are managed by a custom pool in the Go application (max 20 concurrent query connections, unlimited ILP ingestion connections).

### 9.2 Read Replicas

- PostgreSQL has one read replica for analytics queries and AI embedding searches.
- The API routes read-heavy endpoints (portfolio history, AI queries) to the replica.
- Write operations (alert creation, transaction recording) always target the primary.

### 9.3 Vacuum and Maintenance

```sql
-- Aggressive autovacuum settings for high-write tables
ALTER TABLE ai_queries SET (
    autovacuum_vacuum_scale_factor = 0.01,
    autovacuum_analyze_scale_factor = 0.005
);

ALTER TABLE alerts SET (
    autovacuum_vacuum_scale_factor = 0.02
);
```

### 9.4 Estimated Table Sizes (Production at Scale)

| Table | Row Estimate (1 year) | Estimated Size |
|-------|----------------------|----------------|
| users | 500K | ~200 MB |
| stock_quotes (QuestDB) | ~5B (all symbols, 1-min bars) | ~400 GB |
| options_chain (QuestDB) | ~50B | ~4 TB |
| news_articles (QuestDB) | ~10M | ~5 GB |
| document_embeddings | ~5M | ~45 GB (vectors dominate) |
| ai_queries | ~20M | ~40 GB |
| portfolio_transactions | ~10M | ~2 GB |

---

*End of Database Schema Design Document*
