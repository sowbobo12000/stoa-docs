# Stoa — 데이터베이스 스키마 설계

> **문서 버전:** 1.0
> **최종 수정일:** 2026-02-17
> **작성자:** Stoa Engineering
> **상태:** 승인됨

---

## 목차

1. [개요](#1-개요)
2. [PostgreSQL 스키마](#2-postgresql-스키마)
3. [QuestDB 테이블](#3-questdb-테이블)
4. [pgvector 테이블](#4-pgvector-테이블)
5. [인덱스 전략](#5-인덱스-전략)
6. [데이터 보존 정책](#6-데이터-보존-정책)
7. [마이그레이션 전략](#7-마이그레이션-전략)
8. [성능 최적화](#8-성능-최적화)

---

## 1. 개요

### 1.1 데이터베이스 아키텍처

Stoa는 데이터 특성에 따라 세 가지 데이터 저장소를 사용한다:

```
┌─────────────────────────────────────────────────────────────────────┐
│                     Stoa 데이터 아키텍처                             │
│                                                                     │
│  ┌──────────────────────┐  ┌──────────────┐  ┌──────────────────┐  │
│  │   PostgreSQL 17      │  │  QuestDB 8.x │  │ pgvector         │  │
│  │                      │  │              │  │ (PG 확장)         │  │
│  │  - 사용자            │  │  - 주가 시세  │  │                  │  │
│  │  - 구독              │  │  - 옵션 체인  │  │  - 문서 임베딩   │  │
│  │  - 워치리스트        │  │  - 뉴스       │  │  - 뉴스 임베딩   │  │
│  │  - 포트폴리오        │  │  - 경제 이벤트│  │  - 실적 임베딩   │  │
│  │  - 알림              │  │              │  │                  │  │
│  │  - AI 질의 기록      │  │  초고속 시계열 │  │  벡터 유사도     │  │
│  │  - 설정              │  │  읽기/쓰기    │  │  검색            │  │
│  │                      │  │              │  │                  │  │
│  │  관계형 ACID         │  │  초당 400만행 │  │  RAG 검색 지원   │  │
│  │  트랜잭션 보장       │  │  수집 가능    │  │                  │  │
│  └──────────────────────┘  └──────────────┘  └──────────────────┘  │
│                                                                     │
│  ┌──────────────┐  ┌──────────────┐                                │
│  │   Valkey 8   │  │  Typesense   │                                │
│  │   (캐시)     │  │  (검색 엔진) │                                │
│  │              │  │              │                                │
│  │  - 세션      │  │  - 종목 검색  │                                │
│  │  - 최신 시세 │  │  - 뉴스 검색  │                                │
│  │  - Rate Limit│  │  - 자동완성   │                                │
│  │  - 임시 데이터│  │              │                                │
│  └──────────────┘  └──────────────┘                                │
└─────────────────────────────────────────────────────────────────────┘
```

### 1.2 데이터 분류 기준

| 데이터 특성 | 저장소 | 이유 |
|------------|--------|------|
| 관계형 데이터 (사용자, 구독, 설정) | PostgreSQL | ACID 트랜잭션, 외래 키 제약, 복잡한 JOIN |
| 시계열 데이터 (시세, 거래, 이벤트) | QuestDB | 초고속 시간 기반 쿼리, 높은 수집 처리량 |
| 벡터 데이터 (임베딩) | pgvector (PostgreSQL) | 별도 인프라 불필요, SQL 통합 쿼리 |
| 캐시/세션 데이터 | Valkey | 밀리초 읽기, TTL 기반 만료 |
| 검색 데이터 | Typesense | 밀리초 전문 검색, 오타 허용 |

### 1.3 네이밍 규칙

| 대상 | 규칙 | 예시 |
|------|------|------|
| 테이블명 | snake_case, 복수형 | `users`, `portfolio_holdings` |
| 컬럼명 | snake_case | `created_at`, `user_id` |
| 인덱스명 | `idx_{테이블}_{컬럼}` | `idx_users_email` |
| 유니크 제약 | `uq_{테이블}_{컬럼}` | `uq_users_email` |
| 외래 키 | `fk_{테이블}_{참조 테이블}` | `fk_watchlists_users` |
| 체크 제약 | `ck_{테이블}_{조건}` | `ck_alerts_status` |
| ENUM 타입 | `{도메인}_{항목}_type` | `subscription_tier_type` |

---

## 2. PostgreSQL 스키마

### 2.1 ENUM 타입 정의

```sql
-- 구독 등급
CREATE TYPE subscription_tier AS ENUM ('free', 'starter', 'pro', 'elite');

-- 구독 상태
CREATE TYPE subscription_status AS ENUM ('active', 'past_due', 'canceled', 'trialing');

-- 결제 주기
CREATE TYPE billing_cycle AS ENUM ('monthly', 'yearly');

-- 거래 유형
CREATE TYPE transaction_type AS ENUM ('buy', 'sell', 'dividend', 'split');

-- 알림 유형
CREATE TYPE alert_type AS ENUM (
    'price_above', 'price_below',
    'change_percent_above', 'change_percent_below',
    'volume_above', 'technical', 'news', 'earnings',
    'insider', 'options_flow', 'custom'
);

-- 알림 상태
CREATE TYPE alert_status AS ENUM ('active', 'triggered', 'expired', 'disabled');

-- 알림 채널
CREATE TYPE alert_channel AS ENUM ('in_app', 'email', 'push', 'sms', 'slack', 'webhook');

-- OAuth 프로바이더
CREATE TYPE oauth_provider AS ENUM ('google', 'apple');

-- AI 질의 상태
CREATE TYPE ai_query_status AS ENUM ('pending', 'processing', 'completed', 'failed');
```

### 2.2 users — 사용자

```sql
CREATE TABLE users (
    id              TEXT PRIMARY KEY,               -- ULID: 'usr_...'
    email           VARCHAR(255) NOT NULL,
    password_hash   VARCHAR(255),                   -- OAuth 전용 사용자는 NULL
    name            VARCHAR(100) NOT NULL,
    profile_image_url VARCHAR(500),
    timezone        VARCHAR(50) NOT NULL DEFAULT 'UTC',
    tier            subscription_tier NOT NULL DEFAULT 'free',
    email_verified  BOOLEAN NOT NULL DEFAULT FALSE,
    email_verified_at TIMESTAMPTZ,

    -- OAuth 연결
    oauth_provider  oauth_provider,
    oauth_provider_id VARCHAR(255),

    -- 보안
    failed_login_attempts INTEGER NOT NULL DEFAULT 0,
    locked_until    TIMESTAMPTZ,
    last_login_at   TIMESTAMPTZ,
    last_login_ip   INET,
    password_changed_at TIMESTAMPTZ,

    -- 메타데이터
    created_at      TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    deleted_at      TIMESTAMPTZ,                    -- 소프트 삭제

    -- 제약 조건
    CONSTRAINT uq_users_email UNIQUE (email),
    CONSTRAINT uq_users_oauth UNIQUE (oauth_provider, oauth_provider_id),
    CONSTRAINT ck_users_email CHECK (email ~* '^[A-Za-z0-9._%+-]+@[A-Za-z0-9.-]+\.[A-Za-z]{2,}$')
);

-- 소프트 삭제 필터링을 위한 부분 인덱스
CREATE INDEX idx_users_active ON users (id) WHERE deleted_at IS NULL;
CREATE INDEX idx_users_email_active ON users (email) WHERE deleted_at IS NULL;
CREATE INDEX idx_users_tier ON users (tier) WHERE deleted_at IS NULL;
CREATE INDEX idx_users_created_at ON users (created_at);

-- updated_at 자동 갱신 트리거
CREATE OR REPLACE FUNCTION update_updated_at()
RETURNS TRIGGER AS $$
BEGIN
    NEW.updated_at = NOW();
    RETURN NEW;
END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER trg_users_updated_at
    BEFORE UPDATE ON users
    FOR EACH ROW
    EXECUTE FUNCTION update_updated_at();
```

### 2.3 subscriptions — 구독

```sql
CREATE TABLE subscriptions (
    id                  TEXT PRIMARY KEY,            -- ULID: 'sub_...'
    user_id             TEXT NOT NULL REFERENCES users(id),
    tier                subscription_tier NOT NULL,
    status              subscription_status NOT NULL DEFAULT 'active',
    billing_cycle       billing_cycle NOT NULL DEFAULT 'monthly',

    -- Stripe 연동
    stripe_customer_id  VARCHAR(255),
    stripe_subscription_id VARCHAR(255),
    stripe_price_id     VARCHAR(255),

    -- 결제 정보
    price_cents         INTEGER NOT NULL,            -- 센트 단위 (예: 1900 = $19.00)
    currency            VARCHAR(3) NOT NULL DEFAULT 'usd',

    -- 기간
    current_period_start TIMESTAMPTZ NOT NULL,
    current_period_end  TIMESTAMPTZ NOT NULL,
    trial_start         TIMESTAMPTZ,
    trial_end           TIMESTAMPTZ,

    -- 취소
    cancel_at_period_end BOOLEAN NOT NULL DEFAULT FALSE,
    canceled_at         TIMESTAMPTZ,
    cancellation_reason TEXT,

    -- 메타데이터
    created_at          TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at          TIMESTAMPTZ NOT NULL DEFAULT NOW(),

    -- 제약 조건
    CONSTRAINT uq_subscriptions_stripe UNIQUE (stripe_subscription_id),
    CONSTRAINT ck_subscriptions_price CHECK (price_cents >= 0)
);

CREATE INDEX idx_subscriptions_user ON subscriptions (user_id);
CREATE INDEX idx_subscriptions_status ON subscriptions (status);
CREATE INDEX idx_subscriptions_stripe_customer ON subscriptions (stripe_customer_id);
CREATE INDEX idx_subscriptions_period_end ON subscriptions (current_period_end);

CREATE TRIGGER trg_subscriptions_updated_at
    BEFORE UPDATE ON subscriptions
    FOR EACH ROW
    EXECUTE FUNCTION update_updated_at();
```

### 2.4 watchlists — 워치리스트

```sql
CREATE TABLE watchlists (
    id              TEXT PRIMARY KEY,                -- ULID: 'wl_...'
    user_id         TEXT NOT NULL REFERENCES users(id),
    name            VARCHAR(100) NOT NULL,
    description     TEXT,
    sort_order      INTEGER NOT NULL DEFAULT 0,      -- 사용자 정렬 순서
    is_default      BOOLEAN NOT NULL DEFAULT FALSE,  -- 기본 워치리스트 여부

    created_at      TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT NOW(),

    -- 사용자별 워치리스트 이름 유니크
    CONSTRAINT uq_watchlists_user_name UNIQUE (user_id, name)
);

CREATE INDEX idx_watchlists_user ON watchlists (user_id);
CREATE INDEX idx_watchlists_user_order ON watchlists (user_id, sort_order);

CREATE TRIGGER trg_watchlists_updated_at
    BEFORE UPDATE ON watchlists
    FOR EACH ROW
    EXECUTE FUNCTION update_updated_at();
```

### 2.5 watchlist_items — 워치리스트 종목

```sql
CREATE TABLE watchlist_items (
    id              TEXT PRIMARY KEY,                -- ULID: 'wli_...'
    watchlist_id    TEXT NOT NULL REFERENCES watchlists(id) ON DELETE CASCADE,
    symbol          VARCHAR(10) NOT NULL,
    sort_order      INTEGER NOT NULL DEFAULT 0,
    notes           TEXT,                            -- 사용자 메모
    added_price     NUMERIC(12, 4),                  -- 추가 시점 가격 기록

    created_at      TIMESTAMPTZ NOT NULL DEFAULT NOW(),

    -- 워치리스트 내 종목 중복 방지
    CONSTRAINT uq_watchlist_items_symbol UNIQUE (watchlist_id, symbol)
);

CREATE INDEX idx_watchlist_items_watchlist ON watchlist_items (watchlist_id);
CREATE INDEX idx_watchlist_items_symbol ON watchlist_items (symbol);
```

### 2.6 portfolios — 포트폴리오

```sql
CREATE TABLE portfolios (
    id              TEXT PRIMARY KEY,                -- ULID: 'ptf_...'
    user_id         TEXT NOT NULL REFERENCES users(id),
    name            VARCHAR(100) NOT NULL,
    description     TEXT,
    currency        VARCHAR(3) NOT NULL DEFAULT 'USD',
    is_default      BOOLEAN NOT NULL DEFAULT FALSE,
    benchmark_symbol VARCHAR(10) DEFAULT 'SPY',      -- 벤치마크 종목

    created_at      TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT NOW(),

    CONSTRAINT uq_portfolios_user_name UNIQUE (user_id, name)
);

CREATE INDEX idx_portfolios_user ON portfolios (user_id);

CREATE TRIGGER trg_portfolios_updated_at
    BEFORE UPDATE ON portfolios
    FOR EACH ROW
    EXECUTE FUNCTION update_updated_at();
```

### 2.7 portfolio_holdings — 포트폴리오 보유 종목

```sql
CREATE TABLE portfolio_holdings (
    id              TEXT PRIMARY KEY,                -- ULID: 'hold_...'
    portfolio_id    TEXT NOT NULL REFERENCES portfolios(id) ON DELETE CASCADE,
    symbol          VARCHAR(10) NOT NULL,

    -- 보유 수량 및 비용
    shares          NUMERIC(16, 6) NOT NULL,         -- 소수점 주식 지원
    avg_cost_per_share NUMERIC(12, 4) NOT NULL,
    total_cost      NUMERIC(16, 4) NOT NULL,

    -- 실현 손익
    realized_gain   NUMERIC(16, 4) NOT NULL DEFAULT 0,

    -- 메타데이터
    first_bought_at TIMESTAMPTZ NOT NULL,
    last_traded_at  TIMESTAMPTZ NOT NULL,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT NOW(),

    -- 포트폴리오 내 종목 중복 방지
    CONSTRAINT uq_holdings_portfolio_symbol UNIQUE (portfolio_id, symbol),
    CONSTRAINT ck_holdings_shares CHECK (shares >= 0),
    CONSTRAINT ck_holdings_avg_cost CHECK (avg_cost_per_share >= 0)
);

CREATE INDEX idx_holdings_portfolio ON portfolio_holdings (portfolio_id);
CREATE INDEX idx_holdings_symbol ON portfolio_holdings (symbol);

CREATE TRIGGER trg_holdings_updated_at
    BEFORE UPDATE ON portfolio_holdings
    FOR EACH ROW
    EXECUTE FUNCTION update_updated_at();
```

### 2.8 portfolio_transactions — 포트폴리오 거래 기록

```sql
CREATE TABLE portfolio_transactions (
    id              TEXT PRIMARY KEY,                -- ULID: 'txn_...'
    portfolio_id    TEXT NOT NULL REFERENCES portfolios(id) ON DELETE CASCADE,
    holding_id      TEXT REFERENCES portfolio_holdings(id),
    symbol          VARCHAR(10) NOT NULL,
    type            transaction_type NOT NULL,

    -- 거래 상세
    shares          NUMERIC(16, 6) NOT NULL,
    price_per_share NUMERIC(12, 4) NOT NULL,
    total_amount    NUMERIC(16, 4) NOT NULL,         -- shares * price_per_share
    commission      NUMERIC(10, 4) NOT NULL DEFAULT 0,
    currency        VARCHAR(3) NOT NULL DEFAULT 'USD',

    -- 거래일
    trade_date      DATE NOT NULL,
    settlement_date DATE,

    -- 메모
    notes           TEXT,

    -- 메타데이터
    created_at      TIMESTAMPTZ NOT NULL DEFAULT NOW(),

    -- 제약 조건
    CONSTRAINT ck_transactions_shares CHECK (shares > 0),
    CONSTRAINT ck_transactions_price CHECK (price_per_share >= 0),
    CONSTRAINT ck_transactions_commission CHECK (commission >= 0)
);

CREATE INDEX idx_transactions_portfolio ON portfolio_transactions (portfolio_id);
CREATE INDEX idx_transactions_symbol ON portfolio_transactions (symbol);
CREATE INDEX idx_transactions_date ON portfolio_transactions (trade_date DESC);
CREATE INDEX idx_transactions_holding ON portfolio_transactions (holding_id);
CREATE INDEX idx_transactions_portfolio_date ON portfolio_transactions (portfolio_id, trade_date DESC);
```

### 2.9 alerts — 알림

```sql
CREATE TABLE alerts (
    id              TEXT PRIMARY KEY,                -- ULID: 'alt_...'
    user_id         TEXT NOT NULL REFERENCES users(id),
    symbol          VARCHAR(10),                     -- 커스텀 알림은 NULL 가능
    type            alert_type NOT NULL,
    status          alert_status NOT NULL DEFAULT 'active',

    -- 조건 (JSONB로 유연한 조건 저장)
    condition       JSONB NOT NULL,
    /*
      가격 알림:     {"threshold": 195.00}
      변동률 알림:   {"threshold": 5.0, "direction": "up"}
      기술적 알림:   {"indicator": "rsi_14", "operator": "below", "threshold": 30}
      커스텀 알림:   {"expression": "AAPL.volume > ...", "description": "..."}
    */

    -- 알림 채널 (배열)
    channels        alert_channel[] NOT NULL DEFAULT '{in_app}',

    -- 메시지
    message         TEXT NOT NULL,

    -- 웹훅 (Elite)
    webhook_url     VARCHAR(500),

    -- 반복 설정
    repeat          BOOLEAN NOT NULL DEFAULT FALSE,
    cooldown_minutes INTEGER DEFAULT 60,             -- 반복 알림 최소 간격

    -- 트리거 기록
    triggered_count INTEGER NOT NULL DEFAULT 0,
    last_triggered_at TIMESTAMPTZ,

    -- 만료
    expires_at      TIMESTAMPTZ,

    -- 메타데이터
    created_at      TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT NOW(),

    -- 제약 조건
    CONSTRAINT ck_alerts_status CHECK (status IN ('active', 'triggered', 'expired', 'disabled')),
    CONSTRAINT ck_alerts_cooldown CHECK (cooldown_minutes IS NULL OR cooldown_minutes > 0)
);

CREATE INDEX idx_alerts_user ON alerts (user_id);
CREATE INDEX idx_alerts_user_status ON alerts (user_id, status);
CREATE INDEX idx_alerts_symbol ON alerts (symbol) WHERE symbol IS NOT NULL;
CREATE INDEX idx_alerts_active ON alerts (status) WHERE status = 'active';
CREATE INDEX idx_alerts_expires ON alerts (expires_at) WHERE expires_at IS NOT NULL AND status = 'active';
CREATE INDEX idx_alerts_condition ON alerts USING GIN (condition);

CREATE TRIGGER trg_alerts_updated_at
    BEFORE UPDATE ON alerts
    FOR EACH ROW
    EXECUTE FUNCTION update_updated_at();
```

### 2.10 ai_queries — AI 질의 기록

```sql
CREATE TABLE ai_queries (
    id              TEXT PRIMARY KEY,                -- ULID: 'aiq_...'
    user_id         TEXT NOT NULL REFERENCES users(id),
    status          ai_query_status NOT NULL DEFAULT 'pending',

    -- 질문
    question        TEXT NOT NULL,
    context_symbols VARCHAR(10)[],                   -- 관련 종목
    context_params  JSONB,                           -- 추가 컨텍스트 파라미터

    -- 응답
    answer          TEXT,
    sources         JSONB,                           -- 사용된 소스 목록
    confidence_score NUMERIC(3, 2),                  -- 0.00 ~ 1.00

    -- AI 모델 정보
    model           VARCHAR(50),                     -- 'claude-4.5-sonnet', 'gpt-4o'
    tokens_input    INTEGER,
    tokens_output   INTEGER,
    total_tokens    INTEGER,

    -- 비용 추적
    cost_cents      INTEGER,                         -- API 비용 (센트)

    -- 성능
    processing_time_ms INTEGER,                      -- 처리 시간 (밀리초)

    -- 피드백
    user_rating     SMALLINT,                        -- 1~5 사용자 평가
    user_feedback   TEXT,                            -- 사용자 피드백 텍스트

    -- 메타데이터
    created_at      TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    completed_at    TIMESTAMPTZ,

    -- 제약 조건
    CONSTRAINT ck_ai_queries_rating CHECK (user_rating IS NULL OR user_rating BETWEEN 1 AND 5),
    CONSTRAINT ck_ai_queries_confidence CHECK (confidence_score IS NULL OR confidence_score BETWEEN 0 AND 1)
);

CREATE INDEX idx_ai_queries_user ON ai_queries (user_id);
CREATE INDEX idx_ai_queries_user_date ON ai_queries (user_id, created_at DESC);
CREATE INDEX idx_ai_queries_status ON ai_queries (status);
CREATE INDEX idx_ai_queries_model ON ai_queries (model);
CREATE INDEX idx_ai_queries_created_at ON ai_queries (created_at DESC);
-- 일일 사용량 계산을 위한 인덱스
CREATE INDEX idx_ai_queries_user_daily ON ai_queries (user_id, created_at)
    WHERE status IN ('completed', 'processing');
```

### 2.11 user_preferences — 사용자 설정

```sql
CREATE TABLE user_preferences (
    id              TEXT PRIMARY KEY,                -- ULID: 'pref_...'
    user_id         TEXT NOT NULL REFERENCES users(id) ON DELETE CASCADE,

    -- UI 설정
    theme           VARCHAR(10) NOT NULL DEFAULT 'dark',     -- 'light', 'dark', 'auto'
    language        VARCHAR(5) NOT NULL DEFAULT 'en',        -- 'en', 'ko', 'ja'
    default_chart_type VARCHAR(20) NOT NULL DEFAULT 'candlestick',
    chart_color_scheme VARCHAR(20) NOT NULL DEFAULT 'default',

    -- 알림 설정
    notification_email BOOLEAN NOT NULL DEFAULT TRUE,
    notification_push  BOOLEAN NOT NULL DEFAULT TRUE,
    notification_sms   BOOLEAN NOT NULL DEFAULT FALSE,
    quiet_hours_start  TIME,                         -- 방해 금지 시작 (로컬 시간)
    quiet_hours_end    TIME,                         -- 방해 금지 종료

    -- 데이터 설정
    default_market     VARCHAR(10) NOT NULL DEFAULT 'US',
    currency_display   VARCHAR(3) NOT NULL DEFAULT 'USD',
    number_format      VARCHAR(10) NOT NULL DEFAULT 'en-US',  -- 숫자 포맷 로케일

    -- 대시보드 설정 (JSONB로 유연하게 저장)
    dashboard_layout   JSONB DEFAULT '{}',
    /*
      {
        "widgets": ["market_summary", "watchlist", "portfolio", "news", "alerts"],
        "widget_sizes": {"market_summary": "large", "watchlist": "medium"},
        "collapsed": ["alerts"]
      }
    */

    -- 메타데이터
    created_at      TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT NOW(),

    -- 사용자당 하나의 설정
    CONSTRAINT uq_preferences_user UNIQUE (user_id),
    CONSTRAINT ck_preferences_theme CHECK (theme IN ('light', 'dark', 'auto'))
);

CREATE INDEX idx_preferences_user ON user_preferences (user_id);

CREATE TRIGGER trg_preferences_updated_at
    BEFORE UPDATE ON user_preferences
    FOR EACH ROW
    EXECUTE FUNCTION update_updated_at();
```

### 2.12 refresh_tokens — 리프레시 토큰

```sql
CREATE TABLE refresh_tokens (
    id              TEXT PRIMARY KEY,                -- ULID: 'rt_...'
    user_id         TEXT NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    token_hash      VARCHAR(64) NOT NULL,            -- SHA-256 해시
    device_info     JSONB,                           -- 디바이스 정보
    /*
      {
        "user_agent": "Mozilla/5.0...",
        "ip": "203.0.113.50",
        "device_type": "web",
        "os": "macOS",
        "browser": "Chrome 121"
      }
    */
    expires_at      TIMESTAMPTZ NOT NULL,
    revoked_at      TIMESTAMPTZ,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT NOW(),

    CONSTRAINT uq_refresh_tokens_hash UNIQUE (token_hash)
);

CREATE INDEX idx_refresh_tokens_user ON refresh_tokens (user_id);
CREATE INDEX idx_refresh_tokens_hash ON refresh_tokens (token_hash) WHERE revoked_at IS NULL;
CREATE INDEX idx_refresh_tokens_expires ON refresh_tokens (expires_at);
```

### 2.13 api_keys — API 키 (Elite 전용)

```sql
CREATE TABLE api_keys (
    id              TEXT PRIMARY KEY,                -- ULID: 'apk_...'
    user_id         TEXT NOT NULL REFERENCES users(id),
    name            VARCHAR(100) NOT NULL,           -- 키 식별 이름
    key_hash        VARCHAR(64) NOT NULL,            -- SHA-256 해시
    key_prefix      VARCHAR(12) NOT NULL,            -- 'sk_live_a1b2' (식별용)

    -- 제한 설정
    ip_whitelist    INET[],                          -- 허용 IP 목록 (비어있으면 전체 허용)

    -- 사용 기록
    last_used_at    TIMESTAMPTZ,
    total_requests  BIGINT NOT NULL DEFAULT 0,

    -- 상태
    is_active       BOOLEAN NOT NULL DEFAULT TRUE,
    expires_at      TIMESTAMPTZ,

    -- 메타데이터
    created_at      TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    revoked_at      TIMESTAMPTZ,

    CONSTRAINT uq_api_keys_hash UNIQUE (key_hash)
);

CREATE INDEX idx_api_keys_user ON api_keys (user_id);
CREATE INDEX idx_api_keys_hash ON api_keys (key_hash) WHERE is_active = TRUE;
CREATE INDEX idx_api_keys_prefix ON api_keys (key_prefix);
```

### 2.14 audit_logs — 감사 로그

```sql
CREATE TABLE audit_logs (
    id              TEXT PRIMARY KEY,                -- ULID: 'aud_...'
    user_id         TEXT REFERENCES users(id),       -- 시스템 작업은 NULL
    action          VARCHAR(50) NOT NULL,            -- 'user.login', 'subscription.upgrade' 등
    resource_type   VARCHAR(50) NOT NULL,            -- 'user', 'subscription', 'alert' 등
    resource_id     TEXT,
    changes         JSONB,                           -- 변경 전/후 값
    /*
      {
        "before": {"tier": "starter"},
        "after": {"tier": "pro"}
      }
    */
    ip_address      INET,
    user_agent      TEXT,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

-- 파티셔닝 (월별)
-- 실제 운영에서는 파티션 테이블로 생성
CREATE INDEX idx_audit_logs_user ON audit_logs (user_id);
CREATE INDEX idx_audit_logs_action ON audit_logs (action);
CREATE INDEX idx_audit_logs_resource ON audit_logs (resource_type, resource_id);
CREATE INDEX idx_audit_logs_created_at ON audit_logs (created_at DESC);
```

### 2.15 ER 다이어그램

```
┌─────────────┐       ┌──────────────────┐       ┌─────────────────┐
│   users     │       │  subscriptions   │       │ refresh_tokens  │
├─────────────┤       ├──────────────────┤       ├─────────────────┤
│ id (PK)     │──┐    │ id (PK)          │       │ id (PK)         │
│ email       │  │    │ user_id (FK)─────│──┐    │ user_id (FK)────│──┐
│ name        │  │    │ tier             │  │    │ token_hash      │  │
│ tier        │  │    │ status           │  │    │ expires_at      │  │
│ ...         │  │    │ ...              │  │    │ ...             │  │
└─────────────┘  │    └──────────────────┘  │    └─────────────────┘  │
                 │                          │                         │
                 │    ┌──────────────────┐  │    ┌─────────────────┐  │
                 │    │   watchlists     │  │    │   api_keys      │  │
                 │    ├──────────────────┤  │    ├─────────────────┤  │
                 ├────│ user_id (FK)     │  │    │ user_id (FK)────│──┤
                 │    │ name             │  │    │ key_hash        │  │
                 │    │ ...              │  │    │ ...             │  │
                 │    └────────┬─────────┘  │    └─────────────────┘  │
                 │             │            │                         │
                 │    ┌────────▼─────────┐  │                         │
                 │    │ watchlist_items  │  │                         │
                 │    ├──────────────────┤  │                         │
                 │    │ watchlist_id(FK) │  │                         │
                 │    │ symbol           │  │                         │
                 │    │ ...              │  │                         │
                 │    └──────────────────┘  │                         │
                 │                          │                         │
                 │    ┌──────────────────┐  │                         │
                 │    │   portfolios     │  │                         │
                 │    ├──────────────────┤  │                         │
                 ├────│ user_id (FK)     │  │                         │
                 │    │ name             │  │                         │
                 │    │ ...              │  │                         │
                 │    └────────┬─────────┘  │                         │
                 │             │            │                         │
                 │    ┌────────▼─────────┐  │                         │
                 │    │portfolio_holdings│  │                         │
                 │    ├──────────────────┤  │                         │
                 │    │ portfolio_id(FK) │  │                         │
                 │    │ symbol           │  │                         │
                 │    │ shares           │  │                         │
                 │    │ ...              │  │                         │
                 │    └────────┬─────────┘  │                         │
                 │             │            │                         │
                 │    ┌────────▼──────────┐ │                         │
                 │    │portfolio_         │ │                         │
                 │    │ transactions     │ │                         │
                 │    ├──────────────────┤ │                         │
                 │    │ portfolio_id(FK) │ │                         │
                 │    │ holding_id(FK)   │ │                         │
                 │    │ symbol           │ │                         │
                 │    │ type             │ │                         │
                 │    │ ...              │ │                         │
                 │    └──────────────────┘ │                         │
                 │                         │                         │
                 │    ┌──────────────────┐ │                         │
                 │    │     alerts       │ │                         │
                 │    ├──────────────────┤ │                         │
                 ├────│ user_id (FK)     │ │                         │
                 │    │ symbol           │ │                         │
                 │    │ type             │ │                         │
                 │    │ condition (JSONB)│ │                         │
                 │    │ ...              │ │                         │
                 │    └──────────────────┘ │                         │
                 │                         │                         │
                 │    ┌──────────────────┐ │                         │
                 │    │   ai_queries     │ │                         │
                 │    ├──────────────────┤ │                         │
                 ├────│ user_id (FK)     │ │                         │
                 │    │ question         │ │                         │
                 │    │ answer           │ │                         │
                 │    │ model            │ │                         │
                 │    │ ...              │ │                         │
                 │    └──────────────────┘ │                         │
                 │                         │                         │
                 │    ┌──────────────────┐ │                         │
                 │    │user_preferences  │ │                         │
                 │    ├──────────────────┤ │                         │
                 ├────│ user_id (FK)(UQ) │ │                         │
                 │    │ theme            │ │                         │
                 │    │ language         │ │                         │
                 │    │ ...              │ │                         │
                 │    └──────────────────┘ │                         │
                 │                         │                         │
                 │    ┌──────────────────┐ │                         │
                 │    │  audit_logs      │ │                         │
                 │    ├──────────────────┤ │                         │
                 └────│ user_id (FK)     │─┘─────────────────────────┘
                      │ action           │
                      │ resource_type    │
                      │ changes (JSONB)  │
                      │ ...              │
                      └──────────────────┘
```

---

## 3. QuestDB 테이블

### 3.1 개요

QuestDB는 금융 시계열 데이터에 최적화된 전용 데이터베이스이다. PostgreSQL 호환 SQL을 지원하면서도, 시계열 데이터에 대해 압도적인 성능을 제공한다.

**QuestDB의 핵심 특성:**
- **컬럼 스토리지**: 열 기반 저장으로 집계 쿼리 최적화
- **타임스탬프 파티셔닝**: 시간 기반 자동 파티셔닝
- **지정 타임스탬프**: `DESIGNATED TIMESTAMP`로 시간 순서 보장
- **InfluxDB 라인 프로토콜**: 고속 데이터 수집 (초당 400만 행)
- **SQL 호환**: `SAMPLE BY`, `LATEST ON` 등 시계열 전용 확장 SQL

### 3.2 stock_quotes — 주가 시세

```sql
CREATE TABLE stock_quotes (
    symbol          SYMBOL CAPACITY 10000,           -- 종목 심볼 (인덱싱된 심볼 타입)
    price           DOUBLE,                          -- 현재가
    open            DOUBLE,                          -- 시가
    high            DOUBLE,                          -- 고가
    low             DOUBLE,                          -- 저가
    close           DOUBLE,                          -- 종가
    volume          LONG,                            -- 거래량
    vwap            DOUBLE,                          -- 거래량 가중 평균 가격
    bid             DOUBLE,                          -- 매수 호가
    ask             DOUBLE,                          -- 매도 호가
    bid_size        INT,                             -- 매수 호가 수량
    ask_size        INT,                             -- 매도 호가 수량
    trade_count     INT,                             -- 체결 건수
    source          SYMBOL CAPACITY 20,              -- 데이터 소스 ('polygon', 'alphaVantage')
    timestamp       TIMESTAMP                        -- 시세 타임스탬프
) TIMESTAMP(timestamp) PARTITION BY DAY WAL
  DEDUP KEYS(symbol, timestamp);

-- QuestDB는 DESIGNATED TIMESTAMP에 자동 인덱스 생성
-- symbol은 SYMBOL 타입으로 자동 인덱싱
```

**시계열 쿼리 예시:**

```sql
-- 특정 종목의 최신 시세
SELECT * FROM stock_quotes
WHERE symbol = 'AAPL'
LATEST ON timestamp PARTITION BY symbol;

-- 1분봉 집계 (SAMPLE BY)
SELECT
    timestamp,
    first(price) AS open,
    max(price) AS high,
    min(price) AS low,
    last(price) AS close,
    sum(volume) AS volume,
    sum(price * volume) / sum(volume) AS vwap
FROM stock_quotes
WHERE symbol = 'AAPL'
    AND timestamp >= dateadd('d', -1, now())
SAMPLE BY 1m
ALIGN TO CALENDAR;

-- 1일봉 집계
SELECT
    timestamp,
    first(price) AS open,
    max(price) AS high,
    min(price) AS low,
    last(price) AS close,
    sum(volume) AS volume
FROM stock_quotes
WHERE symbol = 'AAPL'
    AND timestamp >= dateadd('y', -1, now())
SAMPLE BY 1d
ALIGN TO CALENDAR;

-- 여러 종목의 최신 시세 한 번에 조회
SELECT * FROM stock_quotes
WHERE symbol IN ('AAPL', 'NVDA', 'TSLA', 'MSFT')
LATEST ON timestamp PARTITION BY symbol;
```

### 3.3 options_chain — 옵션 체인

```sql
CREATE TABLE options_chain (
    underlying_symbol SYMBOL CAPACITY 10000,         -- 기초자산 심볼
    contract_symbol  SYMBOL CAPACITY 500000,         -- 옵션 계약 심볼
    option_type      SYMBOL CAPACITY 2,              -- 'call', 'put'
    strike           DOUBLE,                         -- 행사가
    expiry           TIMESTAMP,                      -- 만기일
    last_price       DOUBLE,                         -- 최종 거래가
    bid              DOUBLE,                         -- 매수 호가
    ask              DOUBLE,                         -- 매도 호가
    volume           INT,                            -- 거래량
    open_interest    INT,                            -- 미결제 약정
    implied_volatility DOUBLE,                       -- 내재 변동성

    -- 그릭스 (Greeks)
    delta            DOUBLE,
    gamma            DOUBLE,
    theta            DOUBLE,
    vega             DOUBLE,
    rho              DOUBLE,

    in_the_money     BOOLEAN,                        -- ITM 여부
    source           SYMBOL CAPACITY 20,
    timestamp        TIMESTAMP
) TIMESTAMP(timestamp) PARTITION BY DAY WAL
  DEDUP KEYS(contract_symbol, timestamp);
```

**옵션 쿼리 예시:**

```sql
-- AAPL 특정 만기일의 콜 옵션 체인
SELECT * FROM options_chain
WHERE underlying_symbol = 'AAPL'
    AND option_type = 'call'
    AND expiry = '2026-03-21'
LATEST ON timestamp PARTITION BY contract_symbol
ORDER BY strike;

-- 이상 옵션 플로우 감지 (거래량 > 미결제 약정 * 2)
SELECT
    underlying_symbol,
    contract_symbol,
    option_type,
    strike,
    expiry,
    volume,
    open_interest,
    implied_volatility,
    timestamp
FROM options_chain
WHERE timestamp >= dateadd('h', -1, now())
    AND volume > open_interest * 2
    AND volume > 1000
LATEST ON timestamp PARTITION BY contract_symbol
ORDER BY volume DESC
LIMIT 20;
```

### 3.4 news_articles — 뉴스 기사

```sql
CREATE TABLE news_articles (
    article_id       SYMBOL CAPACITY 1000000,        -- 뉴스 ID
    title            STRING,                         -- 제목
    summary          STRING,                         -- 요약
    source           SYMBOL CAPACITY 200,            -- 뉴스 소스
    url              STRING,                         -- 원문 URL
    symbols          STRING,                         -- 관련 종목 (쉼표 구분)
    topics           STRING,                         -- 관련 토픽

    -- AI 분석 결과
    sentiment_score  DOUBLE,                         -- 감정 점수 (-1.0 ~ 1.0)
    relevance_score  DOUBLE,                         -- 관련성 점수 (0 ~ 1.0)
    impact_level     SYMBOL CAPACITY 5,              -- 'low', 'medium', 'high', 'critical'
    ai_summary       STRING,                         -- AI 요약
    ai_model         SYMBOL CAPACITY 10,             -- 분석에 사용된 모델

    published_at     TIMESTAMP,                      -- 발행 시각
    analyzed_at      TIMESTAMP,                      -- AI 분석 시각
    timestamp        TIMESTAMP                       -- 수집 시각
) TIMESTAMP(timestamp) PARTITION BY DAY WAL
  DEDUP KEYS(article_id, timestamp);
```

**뉴스 쿼리 예시:**

```sql
-- AAPL 관련 최근 뉴스 (감정 점수 포함)
SELECT
    article_id,
    title,
    source,
    sentiment_score,
    impact_level,
    ai_summary,
    published_at
FROM news_articles
WHERE symbols LIKE '%AAPL%'
    AND timestamp >= dateadd('d', -7, now())
ORDER BY published_at DESC
LIMIT 20;

-- 특정 종목의 감정 추이 (일별 평균)
SELECT
    timestamp,
    avg(sentiment_score) AS avg_sentiment,
    count() AS article_count
FROM news_articles
WHERE symbols LIKE '%NVDA%'
    AND timestamp >= dateadd('d', -30, now())
SAMPLE BY 1d;
```

### 3.5 economic_events — 경제 이벤트

```sql
CREATE TABLE economic_events (
    event_id         SYMBOL CAPACITY 100000,         -- 이벤트 ID
    event_type       SYMBOL CAPACITY 50,             -- 'fomc', 'cpi', 'jobs', 'gdp', 'fed_speech' 등
    title            STRING,                         -- 이벤트 제목
    description      STRING,                         -- 설명

    -- 경제 지표 데이터
    actual_value     DOUBLE,                         -- 실제 값
    forecast_value   DOUBLE,                         -- 예상 값
    previous_value   DOUBLE,                         -- 이전 값
    unit             SYMBOL CAPACITY 20,             -- '%', 'K', 'B' 등

    -- 영향도
    impact_level     SYMBOL CAPACITY 5,              -- 'low', 'medium', 'high', 'critical'
    affected_markets STRING,                         -- 영향 받는 시장

    -- AI 분석 (Fed 발언 등)
    ai_analysis      STRING,                         -- AI 분석 결과
    transcript       STRING,                         -- 트랜스크립트 (Fed 발언)
    ai_tone          SYMBOL CAPACITY 10,             -- 'hawkish', 'dovish', 'neutral'

    -- 시간
    event_time       TIMESTAMP,                      -- 이벤트 예정/발생 시각
    timestamp        TIMESTAMP                       -- 기록 시각
) TIMESTAMP(timestamp) PARTITION BY MONTH WAL
  DEDUP KEYS(event_id, timestamp);
```

**경제 이벤트 쿼리 예시:**

```sql
-- 이번 주 주요 경제 이벤트
SELECT
    event_id,
    event_type,
    title,
    actual_value,
    forecast_value,
    previous_value,
    impact_level,
    event_time
FROM economic_events
WHERE event_time >= dateadd('d', -1, now())
    AND event_time <= dateadd('d', 7, now())
ORDER BY event_time;

-- FOMC 관련 이벤트 및 AI 분석
SELECT
    title,
    ai_analysis,
    ai_tone,
    event_time
FROM economic_events
WHERE event_type = 'fomc'
    AND timestamp >= dateadd('y', -1, now())
ORDER BY event_time DESC;
```

---

## 4. pgvector 테이블

### 4.1 개요

pgvector는 PostgreSQL 확장으로, 벡터 임베딩의 저장과 유사도 검색을 지원한다. Stoa에서는 RAG(Retrieval-Augmented Generation) 파이프라인의 벡터 저장소로 사용한다.

```sql
-- pgvector 확장 설치
CREATE EXTENSION IF NOT EXISTS vector;
```

### 4.2 document_embeddings — 문서 임베딩

```sql
CREATE TABLE document_embeddings (
    id              TEXT PRIMARY KEY,                -- ULID: 'emb_...'

    -- 원본 문서 참조
    source_type     VARCHAR(20) NOT NULL,            -- 'news', 'earnings', 'sec_filing', 'research'
    source_id       TEXT NOT NULL,                   -- 원본 문서 ID (QuestDB의 article_id 등)
    symbol          VARCHAR(10),                     -- 관련 종목 (없을 수 있음)

    -- 문서 내용
    chunk_index     INTEGER NOT NULL DEFAULT 0,      -- 문서 분할 인덱스
    chunk_text      TEXT NOT NULL,                   -- 분할된 텍스트 원문
    chunk_tokens    INTEGER,                         -- 토큰 수

    -- 임베딩 벡터
    embedding       vector(1536) NOT NULL,           -- OpenAI ada-002 차원
    -- embedding    vector(1024),                    -- Voyage AI 차원 (대안)

    -- 임베딩 모델 정보
    model           VARCHAR(50) NOT NULL,            -- 'text-embedding-3-small', 'voyage-finance-2'
    model_version   VARCHAR(20),

    -- 메타데이터
    metadata        JSONB DEFAULT '{}',              -- 추가 메타데이터
    /*
      {
        "title": "Apple Q4 2025 Earnings Call Transcript",
        "source": "Seeking Alpha",
        "published_at": "2026-01-28",
        "section": "Q&A",
        "speaker": "Tim Cook"
      }
    */

    created_at      TIMESTAMPTZ NOT NULL DEFAULT NOW(),

    -- 원본 문서의 동일 청크 중복 방지
    CONSTRAINT uq_embeddings_source_chunk UNIQUE (source_type, source_id, chunk_index)
);

-- HNSW 인덱스 (코사인 유사도)
CREATE INDEX idx_embeddings_vector ON document_embeddings
    USING hnsw (embedding vector_cosine_ops)
    WITH (m = 16, ef_construction = 200);

-- 필터링 인덱스
CREATE INDEX idx_embeddings_source_type ON document_embeddings (source_type);
CREATE INDEX idx_embeddings_symbol ON document_embeddings (symbol);
CREATE INDEX idx_embeddings_model ON document_embeddings (model);
CREATE INDEX idx_embeddings_created_at ON document_embeddings (created_at DESC);
-- 복합 인덱스 (종목별 검색 최적화)
CREATE INDEX idx_embeddings_symbol_source ON document_embeddings (symbol, source_type);
```

**벡터 검색 쿼리 예시:**

```sql
-- 시맨틱 검색: 가장 유사한 문서 청크 10개
SELECT
    id,
    source_type,
    source_id,
    symbol,
    chunk_text,
    metadata,
    1 - (embedding <=> $1::vector) AS similarity  -- 코사인 유사도
FROM document_embeddings
WHERE symbol = 'AAPL'
ORDER BY embedding <=> $1::vector                  -- 코사인 거리
LIMIT 10;

-- 특정 종목 + 소스 타입 필터링 + 시맨틱 검색
SELECT
    id,
    chunk_text,
    metadata,
    1 - (embedding <=> $1::vector) AS similarity
FROM document_embeddings
WHERE symbol = 'NVDA'
    AND source_type IN ('earnings', 'sec_filing')
    AND created_at >= NOW() - INTERVAL '90 days'
ORDER BY embedding <=> $1::vector
LIMIT 5;

-- 하이브리드 검색 (벡터 + 키워드)
SELECT
    id,
    chunk_text,
    metadata,
    1 - (embedding <=> $1::vector) AS similarity
FROM document_embeddings
WHERE symbol = 'TSLA'
    AND chunk_text ILIKE '%autonomous%driving%'
ORDER BY embedding <=> $1::vector
LIMIT 10;
```

---

## 5. 인덱스 전략

### 5.1 PostgreSQL 인덱스 전략

#### 5.1.1 인덱스 유형 선택 기준

| 인덱스 유형 | 사용 시나리오 | Stoa 적용 |
|------------|-------------|----------|
| **B-Tree** (기본) | 등호, 범위, 정렬 쿼리 | 대부분의 인덱스 |
| **GIN** | JSONB 쿼리, 배열 검색 | `alerts.condition`, `audit_logs.changes` |
| **HNSW** | 벡터 유사도 검색 | `document_embeddings.embedding` |
| **부분 인덱스** | 특정 조건의 행만 인덱싱 | 소프트 삭제, 활성 상태 필터 |

#### 5.1.2 핵심 인덱스 정리

```sql
-- === 고빈도 쿼리 최적화 인덱스 ===

-- 사용자 인증 (초당 수백 회)
CREATE INDEX idx_users_email_active
    ON users (email) WHERE deleted_at IS NULL;

-- 일일 AI 사용량 체크 (모든 AI 요청 시)
CREATE INDEX idx_ai_queries_user_daily
    ON ai_queries (user_id, created_at)
    WHERE status IN ('completed', 'processing');

-- 활성 알림 조건 확인 (시세 변경마다)
CREATE INDEX idx_alerts_active_symbol
    ON alerts (symbol, type) WHERE status = 'active';

-- 워치리스트 조회 (대시보드 로딩마다)
CREATE INDEX idx_watchlist_items_watchlist
    ON watchlist_items (watchlist_id, sort_order);

-- 포트폴리오 보유 종목 (대시보드 로딩마다)
CREATE INDEX idx_holdings_portfolio
    ON portfolio_holdings (portfolio_id);

-- === 중빈도 쿼리 인덱스 ===

-- 구독 상태 확인
CREATE INDEX idx_subscriptions_user_active
    ON subscriptions (user_id) WHERE status = 'active';

-- 만료 리프레시 토큰 정리
CREATE INDEX idx_refresh_tokens_expires
    ON refresh_tokens (expires_at) WHERE revoked_at IS NULL;

-- 감사 로그 조회
CREATE INDEX idx_audit_logs_user_date
    ON audit_logs (user_id, created_at DESC);
```

#### 5.1.3 인덱스 모니터링

```sql
-- 사용되지 않는 인덱스 확인 (정기 점검용)
SELECT
    schemaname,
    tablename,
    indexname,
    idx_scan,
    idx_tup_read,
    idx_tup_fetch,
    pg_size_pretty(pg_relation_size(indexrelid)) AS index_size
FROM pg_stat_user_indexes
WHERE idx_scan = 0
    AND schemaname = 'public'
ORDER BY pg_relation_size(indexrelid) DESC;

-- 인덱스 블로트 확인
SELECT
    tablename,
    indexname,
    pg_size_pretty(pg_relation_size(indexrelid)) AS index_size,
    idx_scan
FROM pg_stat_user_indexes
ORDER BY pg_relation_size(indexrelid) DESC
LIMIT 20;
```

### 5.2 QuestDB 인덱스 전략

QuestDB는 전통적인 B-Tree 인덱스 대신 시계열 데이터에 최적화된 인덱싱 방식을 사용한다:

| 인덱싱 방식 | 설명 | Stoa 적용 |
|------------|------|----------|
| **DESIGNATED TIMESTAMP** | 시간 기반 자동 인덱싱 + 파티셔닝 | 모든 테이블의 `timestamp` 컬럼 |
| **SYMBOL** | 해시 기반 심볼 인덱스 | `symbol`, `source`, `event_type` 등 |
| **파티셔닝** | DAY/MONTH 단위 파티셔닝 | `stock_quotes`(DAY), `economic_events`(MONTH) |
| **DEDUP** | 중복 제거 키 | 심볼+타임스탬프 조합 |

### 5.3 Valkey 키 설계

```
# 키 네이밍 규칙: {도메인}:{리소스}:{ID}:{속성}

# 최신 시세 캐시 (TTL: 5초)
quote:latest:{symbol}                    → JSON (최신 시세)
quote:latest:AAPL                        → {"price":189.50,"change":2.35,...}

# 사용자 세션 (TTL: 15분)
session:user:{user_id}                   → JSON (세션 데이터)

# Rate Limiting (TTL: 60초)
ratelimit:{user_id}:{window}             → Integer (요청 횟수)
ratelimit:usr_01HZX...:1708185600        → 42

# AI 일일 사용량 (TTL: 24시간, 자정 리셋)
ai:usage:{user_id}:{date}               → Integer
ai:usage:usr_01HZX...:2026-02-17        → 12

# 시장 요약 캐시 (TTL: 1시간)
ai:market_summary:{date}                → JSON

# 종목 정보 캐시 (TTL: 5분)
stock:info:{symbol}                      → JSON

# 워치리스트 캐시 (TTL: 30초)
watchlist:items:{watchlist_id}           → JSON (종목 리스트 + 실시간 시세)

# WebSocket 구독 레지스트리
ws:subscriptions:{connection_id}         → Set (구독 중인 심볼)
ws:symbol_subscribers:{symbol}           → Set (구독자 connection_id)
```

---

## 6. 데이터 보존 정책

### 6.1 보존 기간 정의

| 데이터 | 저장소 | 보존 기간 | 근거 |
|--------|--------|----------|------|
| **사용자 데이터** | PostgreSQL | 계정 삭제 후 30일 | GDPR 준수, 복구 기간 |
| **구독/결제 기록** | PostgreSQL | 7년 | 세법 준수 |
| **AI 질의 기록** | PostgreSQL | 1년 (상세), 영구 (집계) | 비용 분석 + 모델 개선 |
| **감사 로그** | PostgreSQL | 3년 | 보안 감사 요건 |
| **틱 데이터 (시세)** | QuestDB | 90일 | 스토리지 비용 최적화 |
| **분봉 데이터** | QuestDB | 2년 | 기술적 분석 지원 |
| **일봉 데이터** | QuestDB | 20년+ | 장기 차트, 백테스팅 |
| **옵션 데이터** | QuestDB | 2년 | 과거 변동성 분석 |
| **뉴스 기사** | QuestDB | 5년 | 과거 이벤트 분석 |
| **경제 이벤트** | QuestDB | 영구 | 매크로 분석 참조 |
| **문서 임베딩** | pgvector | 원본 보존 기간과 동일 | 원본 삭제 시 함께 삭제 |
| **Valkey 캐시** | Valkey | TTL 기반 (5초~24시간) | 자동 만료 |
| **리프레시 토큰** | PostgreSQL | 7일 (만료 후 24시간) | 보안 |

### 6.2 데이터 아카이빙

```
┌──────────────────────────────────────────────────────┐
│                  데이터 라이프사이클                    │
│                                                      │
│  핫 데이터        ──▶  웜 데이터      ──▶  콜드 데이터 │
│  (NVMe SSD)           (S3 Standard)       (S3 Glacier)│
│                                                      │
│  최근 90일 시세    90일~2년 시세        2년+ 시세      │
│  활성 사용자 데이터  비활성 사용자        삭제된 계정    │
│  최근 뉴스         과거 뉴스            아카이브       │
└──────────────────────────────────────────────────────┘
```

### 6.3 자동 정리 작업 (Temporal 워크플로우)

```go
// 데이터 정리 스케줄 (Temporal cron workflow)
type DataRetentionConfig struct {
    // QuestDB 틱 데이터 정리 (매일 02:00 UTC)
    TickDataRetention: 90 * 24 * time.Hour,

    // 만료 리프레시 토큰 정리 (매시간)
    ExpiredTokenCleanup: 1 * time.Hour,

    // AI 질의 상세 데이터 집계 (매일 03:00 UTC)
    AIQueryAggregation: 365 * 24 * time.Hour,

    // 감사 로그 아카이빙 (매주 일요일 04:00 UTC)
    AuditLogArchive: 3 * 365 * 24 * time.Hour,
}
```

---

## 7. 마이그레이션 전략

### 7.1 마이그레이션 도구

| 도구 | 대상 | 선택 이유 |
|------|------|----------|
| **golang-migrate** | PostgreSQL | Go 네이티브, CLI + 라이브러리 모두 지원, 롤백 지원 |
| **수동 SQL 스크립트** | QuestDB | QuestDB는 ALTER TABLE 제한적, 별도 관리 |

### 7.2 PostgreSQL 마이그레이션

#### 7.2.1 파일 구조

```
migrations/
├── postgres/
│   ├── 000001_create_users.up.sql
│   ├── 000001_create_users.down.sql
│   ├── 000002_create_subscriptions.up.sql
│   ├── 000002_create_subscriptions.down.sql
│   ├── 000003_create_watchlists.up.sql
│   ├── 000003_create_watchlists.down.sql
│   ├── 000004_create_portfolios.up.sql
│   ├── 000004_create_portfolios.down.sql
│   ├── 000005_create_alerts.up.sql
│   ├── 000005_create_alerts.down.sql
│   ├── 000006_create_ai_queries.up.sql
│   ├── 000006_create_ai_queries.down.sql
│   ├── 000007_create_user_preferences.up.sql
│   ├── 000007_create_user_preferences.down.sql
│   ├── 000008_create_auth_tables.up.sql
│   ├── 000008_create_auth_tables.down.sql
│   ├── 000009_create_audit_logs.up.sql
│   ├── 000009_create_audit_logs.down.sql
│   └── 000010_create_document_embeddings.up.sql
│   └── 000010_create_document_embeddings.down.sql
└── questdb/
    ├── 001_create_stock_quotes.sql
    ├── 002_create_options_chain.sql
    ├── 003_create_news_articles.sql
    └── 004_create_economic_events.sql
```

#### 7.2.2 마이그레이션 명령

```bash
# 마이그레이션 실행 (최신까지)
migrate -path migrations/postgres -database "${DATABASE_URL}" up

# 특정 버전까지 마이그레이션
migrate -path migrations/postgres -database "${DATABASE_URL}" up 5

# 롤백 (1단계)
migrate -path migrations/postgres -database "${DATABASE_URL}" down 1

# 현재 버전 확인
migrate -path migrations/postgres -database "${DATABASE_URL}" version

# 강제 버전 설정 (더티 상태 해결)
migrate -path migrations/postgres -database "${DATABASE_URL}" force 5
```

### 7.3 마이그레이션 규칙

#### 7.3.1 안전한 마이그레이션 원칙

| 원칙 | 설명 |
|------|------|
| **하위 호환** | 새 마이그레이션은 기존 코드와 호환되어야 한다 |
| **무중단** | `CREATE INDEX CONCURRENTLY` 사용, 테이블 락 최소화 |
| **롤백 가능** | 모든 `up` 마이그레이션에 대응하는 `down` 마이그레이션 작성 |
| **멱등성** | `IF NOT EXISTS`, `IF EXISTS` 사용 |
| **소규모** | 하나의 마이그레이션은 하나의 논리적 변경만 포함 |

#### 7.3.2 위험한 작업 가이드

```sql
-- 컬럼 추가 (안전): 기본값이 없으면 즉시 완료
ALTER TABLE users ADD COLUMN bio TEXT;

-- 컬럼 추가 (안전): NOT NULL + DEFAULT는 PG 11+에서 즉시 완료
ALTER TABLE users ADD COLUMN is_premium BOOLEAN NOT NULL DEFAULT FALSE;

-- 인덱스 생성 (안전): CONCURRENTLY 사용
CREATE INDEX CONCURRENTLY idx_users_bio ON users (bio);

-- 컬럼 삭제 (2단계):
-- 1단계: 코드에서 컬럼 사용 제거 후 배포
-- 2단계: 다음 마이그레이션에서 컬럼 삭제
ALTER TABLE users DROP COLUMN IF EXISTS old_column;

-- 컬럼 이름 변경 (3단계):
-- 1단계: 새 컬럼 추가 + 데이터 복사 트리거
-- 2단계: 코드를 새 컬럼으로 전환
-- 3단계: 이전 컬럼 삭제
```

### 7.4 QuestDB 마이그레이션

QuestDB는 ALTER TABLE 지원이 제한적이므로 다음 전략을 사용한다:

1. **새 컬럼 추가**: `ALTER TABLE stock_quotes ADD COLUMN new_col DOUBLE;` (지원됨)
2. **컬럼 삭제/이름 변경**: 새 테이블 생성 → 데이터 마이그레이션 → 이전 테이블 삭제
3. **스키마 변경 시**: 점검 시간(maintenance window)에 실행

### 7.5 CI/CD 통합

```yaml
# GitHub Actions - 마이그레이션 검증
name: Migration Check
on: [pull_request]

jobs:
  migration-test:
    runs-on: ubuntu-latest
    services:
      postgres:
        image: pgvector/pgvector:pg17
        env:
          POSTGRES_DB: stoa_test
          POSTGRES_PASSWORD: test
    steps:
      - uses: actions/checkout@v4
      - name: Run migrations up
        run: |
          migrate -path migrations/postgres \
            -database "postgres://postgres:test@localhost:5432/stoa_test?sslmode=disable" \
            up
      - name: Run migrations down (rollback test)
        run: |
          migrate -path migrations/postgres \
            -database "postgres://postgres:test@localhost:5432/stoa_test?sslmode=disable" \
            down -all
      - name: Run migrations up again (idempotency test)
        run: |
          migrate -path migrations/postgres \
            -database "postgres://postgres:test@localhost:5432/stoa_test?sslmode=disable" \
            up
```

---

## 8. 성능 최적화

### 8.1 PostgreSQL 최적화

#### 8.1.1 연결 관리

```
┌──────────┐    ┌──────────────┐    ┌──────────────┐
│ Go 서비스 │───▶│  PgBouncer   │───▶│ PostgreSQL   │
│ (N개 인스턴스)│  │ (커넥션 풀)  │    │ (최대 200)   │
│           │    │              │    │              │
│ 인스턴스당 │    │ 모드:        │    │ 공유 버퍼:    │
│ 50 커넥션  │    │ transaction  │    │ 4GB          │
└──────────┘    └──────────────┘    └──────────────┘
```

| 설정 | 값 | 설명 |
|------|------|------|
| `max_connections` | 200 | PostgreSQL 최대 연결 |
| PgBouncer `pool_mode` | transaction | 트랜잭션 완료 후 연결 반환 |
| PgBouncer `max_client_conn` | 1000 | 클라이언트 최대 연결 |
| PgBouncer `default_pool_size` | 40 | 데이터베이스당 풀 크기 |

#### 8.1.2 주요 설정 튜닝

```ini
# postgresql.conf 핵심 설정

# 메모리
shared_buffers = 4GB                  # RAM의 25%
effective_cache_size = 12GB           # RAM의 75%
work_mem = 64MB                       # 복잡한 쿼리용
maintenance_work_mem = 1GB            # VACUUM, CREATE INDEX용

# WAL
wal_buffers = 64MB
max_wal_size = 4GB
min_wal_size = 1GB

# 쿼리 플래너
random_page_cost = 1.1                # SSD 기준
effective_io_concurrency = 200        # SSD 기준
default_statistics_target = 200       # 더 정확한 통계

# 병렬 쿼리
max_parallel_workers_per_gather = 4
max_parallel_workers = 8
max_parallel_maintenance_workers = 4

# 자동 VACUUM
autovacuum_max_workers = 4
autovacuum_naptime = 10s
autovacuum_vacuum_cost_delay = 2ms
```

#### 8.1.3 파티셔닝

```sql
-- audit_logs: 월별 파티셔닝
CREATE TABLE audit_logs (
    id              TEXT,
    user_id         TEXT,
    action          VARCHAR(50) NOT NULL,
    resource_type   VARCHAR(50) NOT NULL,
    resource_id     TEXT,
    changes         JSONB,
    ip_address      INET,
    user_agent      TEXT,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT NOW()
) PARTITION BY RANGE (created_at);

-- 파티션 생성 (자동화 스크립트로 월초에 미리 생성)
CREATE TABLE audit_logs_2026_01 PARTITION OF audit_logs
    FOR VALUES FROM ('2026-01-01') TO ('2026-02-01');
CREATE TABLE audit_logs_2026_02 PARTITION OF audit_logs
    FOR VALUES FROM ('2026-02-01') TO ('2026-03-01');
CREATE TABLE audit_logs_2026_03 PARTITION OF audit_logs
    FOR VALUES FROM ('2026-03-01') TO ('2026-04-01');
-- ...

-- ai_queries: 월별 파티셔닝 (대량 데이터 예상)
CREATE TABLE ai_queries (
    -- ... (컬럼 정의)
) PARTITION BY RANGE (created_at);
```

### 8.2 QuestDB 최적화

#### 8.2.1 데이터 수집 최적화

```
# InfluxDB 라인 프로토콜로 고속 수집
stock_quotes,symbol=AAPL price=189.50,volume=54230000i,bid=189.48,ask=189.52 1708185000000000000
stock_quotes,symbol=NVDA price=875.20,volume=32100000i,bid=875.15,ask=875.25 1708185000000000000
```

| 설정 | 값 | 설명 |
|------|------|------|
| 수집 프로토콜 | ILP (InfluxDB Line Protocol) | TCP 9009 포트 |
| 배치 크기 | 10,000행 | 단일 네트워크 요청 |
| WAL 모드 | 활성화 | 안정성 + 쓰기 성능 균형 |
| 파티션 크기 | DAY (시세), MONTH (이벤트) | 쿼리 범위에 최적화 |

#### 8.2.2 쿼리 최적화 패턴

```sql
-- BAD: 파티션 프루닝 불가능
SELECT * FROM stock_quotes WHERE symbol = 'AAPL';

-- GOOD: 타임스탬프 범위로 파티션 프루닝
SELECT * FROM stock_quotes
WHERE symbol = 'AAPL'
    AND timestamp >= dateadd('d', -1, now());

-- BAD: 대량 데이터 정렬
SELECT * FROM stock_quotes ORDER BY price DESC;

-- GOOD: LATEST ON으로 최적화
SELECT * FROM stock_quotes
LATEST ON timestamp PARTITION BY symbol;

-- GOOD: SAMPLE BY로 효율적 집계
SELECT timestamp, avg(price), sum(volume)
FROM stock_quotes
WHERE symbol = 'AAPL' AND timestamp >= dateadd('M', -1, now())
SAMPLE BY 1h;
```

### 8.3 pgvector 최적화

#### 8.3.1 HNSW 인덱스 튜닝

| 파라미터 | 값 | 설명 |
|---------|------|------|
| `m` | 16 | 그래프 연결 수. 높을수록 정확하지만 메모리 증가 |
| `ef_construction` | 200 | 인덱스 구축 시 탐색 범위. 높을수록 정확하지만 빌드 시간 증가 |
| `ef_search` | 100 | 검색 시 탐색 범위. 쿼리마다 설정 가능 |

```sql
-- 검색 시 ef_search 설정 (정확도 vs 속도 트레이드오프)
SET hnsw.ef_search = 100;  -- 기본값보다 높게 설정하여 정확도 향상

-- 벡터 차원 축소 사용 시 (비용 절감)
-- 1536 → 768 차원으로 축소하면 메모리 50% 절감, 성능 미미하게 감소
```

#### 8.3.2 임베딩 관리

```sql
-- 오래된 임베딩 삭제 (원본이 삭제된 경우)
DELETE FROM document_embeddings
WHERE source_type = 'news'
    AND created_at < NOW() - INTERVAL '5 years';

-- 임베딩 통계
SELECT
    source_type,
    COUNT(*) AS total_embeddings,
    AVG(chunk_tokens) AS avg_tokens,
    pg_size_pretty(SUM(pg_column_size(embedding))) AS vector_size
FROM document_embeddings
GROUP BY source_type;
```

### 8.4 캐시 전략

```
┌─────────────────────────────────────────────────────────────────┐
│                      다층 캐시 아키텍처                          │
│                                                                 │
│  Layer 1: CDN (CloudFront)                                     │
│  ├─ 정적 자산 (JS, CSS, 이미지): TTL 1년 (해시 기반 무효화)     │
│  └─ API 응답: 캐시하지 않음 (개인화 데이터)                     │
│                                                                 │
│  Layer 2: 애플리케이션 메모리 (sync.Map / ristretto)            │
│  ├─ 종목 메타데이터 (이름, 섹터): TTL 1시간                     │
│  ├─ 구독 등급 정보: TTL 5분                                    │
│  └─ 설정/상수: TTL 10분                                        │
│                                                                 │
│  Layer 3: Valkey                                                │
│  ├─ 최신 시세: TTL 5초                                         │
│  ├─ AI 시장 요약: TTL 1시간                                    │
│  ├─ 종목 상세 정보: TTL 5분                                    │
│  ├─ 사용자 세션: TTL 15분                                      │
│  ├─ Rate Limit 카운터: TTL 60초                                │
│  └─ AI 일일 사용량: TTL 24시간                                 │
│                                                                 │
│  Layer 4: 데이터베이스                                          │
│  ├─ PostgreSQL: 관계형 데이터 (최종 소스)                      │
│  ├─ QuestDB: 시계열 데이터 (최종 소스)                         │
│  └─ pgvector: 벡터 데이터 (최종 소스)                          │
└─────────────────────────────────────────────────────────────────┘
```

#### 캐시 무효화 전략

| 전략 | 적용 대상 | 설명 |
|------|----------|------|
| **TTL 기반** | 시세, 세션, Rate Limit | 자연 만료 |
| **이벤트 기반** | 워치리스트, 알림 | 변경 시 즉시 삭제 |
| **Write-Through** | 사용자 설정 | 쓰기 시 캐시도 함께 갱신 |
| **Cache-Aside** | 종목 정보, 재무제표 | 읽기 시 캐시 미스면 DB 조회 후 캐싱 |

---

## 부록

### A. 데이터 볼륨 추정

| 데이터 | 일일 증가량 | 월간 증가량 | 연간 증가량 |
|--------|-----------|-----------|-----------|
| 주가 시세 (틱) | 500GB | 15TB | 180TB |
| 주가 시세 (분봉) | 2GB | 60GB | 720GB |
| 옵션 체인 | 5GB | 150GB | 1.8TB |
| 뉴스 기사 | 200MB | 6GB | 72GB |
| 문서 임베딩 | 100MB | 3GB | 36GB |
| 사용자 데이터 | 10MB | 300MB | 3.6GB |
| 감사 로그 | 50MB | 1.5GB | 18GB |
| AI 질의 기록 | 100MB | 3GB | 36GB |

### B. 백업 전략

| 대상 | 방법 | 주기 | 보관 기간 |
|------|------|------|----------|
| PostgreSQL | pg_dump + WAL 아카이빙 | 일 1회 전체 + 연속 WAL | 30일 |
| QuestDB | 스냅샷 + 복제 | 일 1회 스냅샷 | 7일 |
| Valkey | RDB 스냅샷 | 1시간마다 | 24시간 |
| 전체 | AWS 스냅샷 | 일 1회 | 7일 |

### C. 관련 문서

- [시스템 아키텍처 개요](./architecture-overview.md)
- [제품 요구사항 문서 (PRD)](./product-requirements.md)
- [API 설계 명세서](./api-design.md)
