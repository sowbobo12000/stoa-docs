# Stoa — API 설계 명세서

> **문서 버전:** 1.0
> **최종 수정일:** 2026-02-17
> **작성자:** Stoa Engineering
> **상태:** 승인됨

---

## 목차

1. [API 개요](#1-api-개요)
2. [인증 및 인가](#2-인증-및-인가)
3. [Rate Limiting](#3-rate-limiting)
4. [공통 패턴](#4-공통-패턴)
5. [REST API 엔드포인트](#5-rest-api-엔드포인트)
6. [WebSocket API](#6-websocket-api)
7. [gRPC API (내부 전용)](#7-grpc-api-내부-전용)
8. [에러 처리](#8-에러-처리)
9. [SDK 지원 계획](#9-sdk-지원-계획)

---

## 1. API 개요

### 1.1 설계 철학

Stoa API는 세 가지 통신 프로토콜을 목적에 따라 분리하여 사용한다:

| 프로토콜 | 용도 | 대상 |
|---------|------|------|
| **REST (HTTP/JSON)** | CRUD 작업, 조회, 관리 | 외부 클라이언트 (웹, 모바일, API 사용자) |
| **WebSocket** | 실시간 데이터 스트리밍 | 외부 클라이언트 (실시간 시세, 알림, AI 스트리밍) |
| **gRPC (Protocol Buffers)** | 내부 서비스 간 통신 | 내부 전용 (스트리밍 모듈 분리 시) |

### 1.2 기본 URL

| 환경 | Base URL |
|------|----------|
| 프로덕션 | `https://api.stoa.ai/v1` |
| 스테이징 | `https://api.staging.stoa.ai/v1` |
| 개발 | `http://localhost:8080/v1` |
| WebSocket (프로덕션) | `wss://ws.stoa.ai/v1` |
| WebSocket (스테이징) | `wss://ws.staging.stoa.ai/v1` |

### 1.3 API 버저닝

URL 경로에 메이저 버전을 포함한다:

```
https://api.stoa.ai/v1/stocks/AAPL
https://api.stoa.ai/v2/stocks/AAPL    (향후)
```

**버저닝 정책:**
- **마이너 변경 (하위 호환)**: 새 필드 추가, 새 엔드포인트 추가 → 버전 변경 없음
- **메이저 변경 (하위 비호환)**: 필드 제거, 응답 구조 변경 → 새 버전 (`v2`)
- **지원 기간**: 이전 버전은 새 버전 출시 후 최소 12개월 지원
- **Deprecation 헤더**: `Sunset: Sat, 01 Jan 2028 00:00:00 GMT`

### 1.4 공통 헤더

**요청 헤더:**

| 헤더 | 필수 | 설명 |
|------|------|------|
| `Authorization` | 조건부 | `Bearer <access_token>` 또는 `ApiKey <api_key>` |
| `Content-Type` | POST/PUT/PATCH | `application/json` |
| `Accept` | 권장 | `application/json` |
| `X-Request-ID` | 권장 | 클라이언트 생성 UUID, 디버깅 및 멱등성 보장 |
| `X-Client-Version` | 권장 | 클라이언트 앱 버전 (예: `web/1.2.3`) |

**응답 헤더:**

| 헤더 | 설명 |
|------|------|
| `X-Request-ID` | 요청 추적 ID (클라이언트 제공 시 반환, 미제공 시 서버 생성) |
| `X-RateLimit-Limit` | 분당 최대 요청 수 |
| `X-RateLimit-Remaining` | 잔여 요청 수 |
| `X-RateLimit-Reset` | 제한 초기화 Unix 타임스탬프 |
| `X-Response-Time` | 서버 처리 시간 (밀리초) |

---

## 2. 인증 및 인가

### 2.1 인증 방식

Stoa는 세 가지 인증 방식을 지원한다:

#### 2.1.1 JWT 토큰 (기본)

모든 등급에서 사용 가능한 기본 인증 방식이다.

```
┌──────────┐                    ┌──────────┐
│ 클라이언트 │                    │  Stoa API │
└────┬─────┘                    └────┬─────┘
     │                               │
     │  POST /v1/auth/login          │
     │  {email, password}            │
     ├──────────────────────────────▶│
     │                               │
     │  200 OK                       │
     │  {access_token, refresh_token}│
     │◀──────────────────────────────┤
     │                               │
     │  GET /v1/stocks/AAPL          │
     │  Authorization: Bearer <AT>   │
     ├──────────────────────────────▶│
     │                               │
     │  200 OK                       │
     │  {stock data}                 │
     │◀──────────────────────────────┤
     │                               │
     │  (15분 후 AT 만료)              │
     │                               │
     │  POST /v1/auth/refresh        │
     │  {refresh_token}              │
     ├──────────────────────────────▶│
     │                               │
     │  200 OK                       │
     │  {new_access_token,           │
     │   new_refresh_token}          │
     │◀──────────────────────────────┤
```

**토큰 사양:**

| 항목 | 액세스 토큰 | 리프레시 토큰 |
|------|------------|-------------|
| 형식 | JWT (RS256) | Opaque (UUID v7) |
| 만료 시간 | 15분 | 7일 |
| 저장 위치 (웹) | 메모리 | HttpOnly Secure Cookie |
| 저장 위치 (모바일) | Secure Enclave / Keystore | Secure Enclave / Keystore |
| 갱신 | 리프레시 토큰으로 갱신 | 사용 시마다 회전 (Rotation) |

**JWT 페이로드 구조:**

```json
{
  "sub": "usr_01HZXK5V7N3M8T9Q2W4P6R8Y",
  "email": "user@example.com",
  "tier": "pro",
  "iat": 1708185600,
  "exp": 1708186500,
  "iss": "https://api.stoa.ai",
  "aud": "stoa-client"
}
```

#### 2.1.2 API 키 (Elite 전용)

Elite 등급 사용자에게 제공되는 프로그래밍 접근용 API 키이다.

```bash
# API 키 사용 예시
curl -H "Authorization: ApiKey sk_live_a1b2c3d4e5f6..." \
     https://api.stoa.ai/v1/stocks/AAPL/quote
```

**API 키 사양:**

| 항목 | 설명 |
|------|------|
| 형식 | `sk_live_` + 32바이트 랜덤 (Base62) |
| 저장 | SHA-256 해시만 서버에 저장, 원문은 생성 시 1회만 표시 |
| 개수 | 계정당 최대 5개 |
| 회전 | 수동 재생성 (이전 키는 24시간 유예 후 무효화) |
| 제한 | IP 화이트리스트 설정 가능 |

#### 2.1.3 OAuth2 소셜 로그인

```
┌──────────┐     ┌──────────┐     ┌───────────────┐
│ 클라이언트 │     │  Stoa API │     │ OAuth Provider│
└────┬─────┘     └────┬─────┘     │ (Google/Apple)│
     │                │           └───────┬───────┘
     │  소셜 로그인 요청│                   │
     ├───────────────▶│                   │
     │                │  인가 코드 요청     │
     │                ├──────────────────▶│
     │  리다이렉트      │                   │
     │◀───────────────┤                   │
     │                │                   │
     │  인가 코드 전달  │                   │
     ├───────────────▶│                   │
     │                │  토큰 교환         │
     │                ├──────────────────▶│
     │                │  사용자 정보       │
     │                │◀──────────────────┤
     │                │                   │
     │  JWT 토큰 발급  │                   │
     │◀───────────────┤                   │
```

**지원 프로바이더:**

| 프로바이더 | 클라이언트 | 수집 정보 |
|-----------|----------|----------|
| Google | 웹, iOS, Android | 이메일, 이름, 프로필 이미지 |
| Apple | 웹, iOS | 이메일 (릴레이 가능), 이름 |

### 2.2 인가 (Authorization)

등급 기반 접근 제어를 적용한다. 각 엔드포인트는 최소 요구 등급이 명시된다.

```go
// 미들웨어 예시 (Go)
func RequireTier(minTier string) gin.HandlerFunc {
    return func(c *gin.Context) {
        userTier := c.GetString("user_tier")
        if !hasAccess(userTier, minTier) {
            c.JSON(403, ProblemDetail{
                Type:   "https://api.stoa.ai/errors/insufficient-tier",
                Title:  "Insufficient subscription tier",
                Status: 403,
                Detail: fmt.Sprintf(
                    "이 기능은 %s 등급 이상에서 사용 가능합니다. 현재 등급: %s",
                    minTier, userTier,
                ),
            })
            c.Abort()
        }
    }
}
```

---

## 3. Rate Limiting

### 3.1 등급별 제한

| 등급 | 분당 요청 수 | 일일 AI 질문 | WebSocket 구독 | 동시 연결 |
|------|-------------|-------------|---------------|----------|
| Free | 60 | 0 | 5종목 | 1 |
| Starter | 300 | 5 | 50종목 | 3 |
| Pro | 1,000 | 50 | 200종목 | 5 |
| Elite | 5,000 | 무제한 | 무제한 | 10 |

### 3.2 Rate Limiting 알고리즘

**토큰 버킷(Token Bucket)** 알고리즘을 사용한다:

```
┌─────────────────────────────────────────┐
│           토큰 버킷 (Token Bucket)       │
│                                         │
│  버킷 용량: 등급별 분당 한도             │
│  토큰 보충 속도: 1초당 (한도/60)개       │
│                                         │
│  요청 → 토큰 1개 소모                   │
│  토큰 없음 → 429 Too Many Requests      │
│                                         │
│  버스트 허용: 최대 토큰의 120%까지        │
│  (짧은 트래픽 스파이크 수용)             │
└─────────────────────────────────────────┘
```

### 3.3 Rate Limit 응답

**한도 초과 시 응답:**

```http
HTTP/1.1 429 Too Many Requests
Content-Type: application/problem+json
X-RateLimit-Limit: 60
X-RateLimit-Remaining: 0
X-RateLimit-Reset: 1708186560
Retry-After: 45

{
  "type": "https://api.stoa.ai/errors/rate-limit-exceeded",
  "title": "Rate limit exceeded",
  "status": 429,
  "detail": "Free 등급의 분당 요청 한도(60회)를 초과했습니다. 45초 후 재시도하거나, 더 높은 등급으로 업그레이드하세요.",
  "instance": "/v1/stocks/AAPL/quote",
  "extensions": {
    "retry_after": 45,
    "current_tier": "free",
    "upgrade_url": "https://stoa.ai/pricing"
  }
}
```

---

## 4. 공통 패턴

### 4.1 커서 기반 페이지네이션

오프셋 기반 대신 커서 기반 페이지네이션을 사용한다. 이유:

1. **일관성**: 새 데이터 삽입 시에도 중복/누락 없음
2. **성능**: OFFSET은 큰 값에서 성능 저하, 커서는 인덱스 활용으로 O(1)
3. **실시간 데이터 적합**: 지속적으로 업데이트되는 주가/뉴스 데이터에 적합

**요청:**

```http
GET /v1/news?symbol=AAPL&limit=20&cursor=eyJpZCI6MTIzNDV9
```

| 파라미터 | 타입 | 필수 | 설명 |
|---------|------|------|------|
| `limit` | integer | 아니오 | 반환할 항목 수 (기본: 20, 최대: 100) |
| `cursor` | string | 아니오 | 다음 페이지 커서 (Base64 인코딩) |

**응답:**

```json
{
  "data": [
    {
      "id": "news_01HZX...",
      "title": "Apple Reports Record Q1 Revenue",
      "symbol": "AAPL",
      "sentiment_score": 0.82,
      "published_at": "2026-02-17T09:30:00Z"
    }
  ],
  "pagination": {
    "has_more": true,
    "next_cursor": "eyJpZCI6MTIzNjV9",
    "total_count": 1543
  }
}
```

### 4.2 응답 봉투 (Response Envelope)

모든 성공 응답은 통일된 봉투 구조를 따른다:

**단일 리소스:**

```json
{
  "data": {
    "id": "usr_01HZX...",
    "email": "user@example.com",
    "tier": "pro"
  },
  "meta": {
    "request_id": "req_abc123",
    "response_time_ms": 12
  }
}
```

**컬렉션:**

```json
{
  "data": [...],
  "pagination": {
    "has_more": true,
    "next_cursor": "...",
    "total_count": 100
  },
  "meta": {
    "request_id": "req_abc123",
    "response_time_ms": 45
  }
}
```

### 4.3 에러 형식 (RFC 7807)

모든 에러 응답은 RFC 7807 (Problem Details for HTTP APIs) 표준을 따른다:

```json
{
  "type": "https://api.stoa.ai/errors/not-found",
  "title": "Resource not found",
  "status": 404,
  "detail": "심볼 'AAAA'에 해당하는 주식을 찾을 수 없습니다.",
  "instance": "/v1/stocks/AAAA",
  "extensions": {
    "suggestions": ["AAPL", "AAL", "AABA"]
  }
}
```

| 필드 | 타입 | 필수 | 설명 |
|------|------|------|------|
| `type` | string (URI) | O | 에러 유형 식별자 |
| `title` | string | O | 사람이 읽을 수 있는 짧은 설명 |
| `status` | integer | O | HTTP 상태 코드 |
| `detail` | string | O | 구체적인 에러 설명 |
| `instance` | string | 아니오 | 에러가 발생한 구체적 요청 경로 |
| `extensions` | object | 아니오 | 추가 정보 (에러 유형에 따라 다름) |

### 4.4 필드 필터링

클라이언트가 필요한 필드만 요청할 수 있다:

```http
GET /v1/stocks/AAPL?fields=symbol,price,change_percent,market_cap
```

### 4.5 리소스 확장 (Embedding)

관련 리소스를 한 번의 요청으로 함께 조회할 수 있다:

```http
GET /v1/stocks/AAPL?expand=financials,news,ai_analysis
```

### 4.6 날짜/시간 형식

모든 날짜/시간은 ISO 8601 형식, UTC 기준이다:

```
2026-02-17T09:30:00Z
2026-02-17T09:30:00.123Z    (밀리초 포함)
```

### 4.7 ID 형식

모든 리소스 ID는 ULID (Universally Unique Lexicographically Sortable Identifier) 기반이며, 접두사로 리소스 유형을 표시한다:

```
usr_01HZXK5V7N3M8T9Q2W4P6R8Y    (사용자)
stk_01HZXK6A2B4C5D6E7F8G9H0J    (주식)
ptf_01HZXK7K1L2M3N4O5P6Q7R8S    (포트폴리오)
wl_01HZXK8T9U0V1W2X3Y4Z5A6B     (워치리스트)
alt_01HZXK9C8D7E6F5G4H3I2J1K    (알림)
news_01HZXKA0B1C2D3E4F5G6H7I    (뉴스)
```

---

## 5. REST API 엔드포인트

### 5.1 인증 (Auth)

#### POST /v1/auth/register — 회원가입

**요청:**

```http
POST /v1/auth/register HTTP/1.1
Content-Type: application/json

{
  "email": "investor@example.com",
  "password": "SecureP@ssw0rd123",
  "name": "김투자",
  "timezone": "Asia/Seoul"
}
```

**응답 (201 Created):**

```json
{
  "data": {
    "id": "usr_01HZXK5V7N3M8T9Q2W4P6R8Y",
    "email": "investor@example.com",
    "name": "김투자",
    "tier": "free",
    "email_verified": false,
    "created_at": "2026-02-17T10:00:00Z"
  },
  "tokens": {
    "access_token": "eyJhbGciOiJSUzI1NiIs...",
    "refresh_token": "rt_01HZXK...",
    "expires_in": 900
  },
  "meta": {
    "request_id": "req_abc123"
  }
}
```

#### POST /v1/auth/login — 로그인

**요청:**

```http
POST /v1/auth/login HTTP/1.1
Content-Type: application/json

{
  "email": "investor@example.com",
  "password": "SecureP@ssw0rd123"
}
```

**응답 (200 OK):**

```json
{
  "data": {
    "id": "usr_01HZXK5V7N3M8T9Q2W4P6R8Y",
    "email": "investor@example.com",
    "name": "김투자",
    "tier": "pro",
    "last_login_at": "2026-02-17T10:30:00Z"
  },
  "tokens": {
    "access_token": "eyJhbGciOiJSUzI1NiIs...",
    "refresh_token": "rt_01HZXL...",
    "expires_in": 900
  }
}
```

#### POST /v1/auth/refresh — 토큰 갱신

**요청:**

```http
POST /v1/auth/refresh HTTP/1.1
Content-Type: application/json

{
  "refresh_token": "rt_01HZXK..."
}
```

**응답 (200 OK):**

```json
{
  "tokens": {
    "access_token": "eyJhbGciOiJSUzI1NiIs...(새 토큰)",
    "refresh_token": "rt_01HZXM...(새 리프레시 토큰)",
    "expires_in": 900
  }
}
```

#### POST /v1/auth/oauth/{provider} — 소셜 로그인

**요청:**

```http
POST /v1/auth/oauth/google HTTP/1.1
Content-Type: application/json

{
  "code": "4/0AX4XfWj...",
  "redirect_uri": "https://stoa.ai/auth/callback"
}
```

**응답:** 로그인과 동일한 형식.

#### POST /v1/auth/logout — 로그아웃

**요청:**

```http
POST /v1/auth/logout HTTP/1.1
Authorization: Bearer eyJhbGciOiJSUzI1NiIs...
```

**응답 (204 No Content):** 빈 응답.

---

### 5.2 사용자 (Users)

#### GET /v1/users/me — 내 프로필 조회

**최소 등급:** Free

**응답 (200 OK):**

```json
{
  "data": {
    "id": "usr_01HZXK5V7N3M8T9Q2W4P6R8Y",
    "email": "investor@example.com",
    "name": "김투자",
    "tier": "pro",
    "email_verified": true,
    "profile_image_url": "https://cdn.stoa.ai/avatars/usr_01HZX...",
    "timezone": "Asia/Seoul",
    "preferences": {
      "theme": "dark",
      "default_chart_type": "candlestick",
      "notification_email": true,
      "notification_push": true,
      "language": "ko"
    },
    "usage": {
      "ai_queries_today": 12,
      "ai_queries_limit": 50,
      "watchlists_count": 8,
      "watchlists_limit": 50
    },
    "subscription": {
      "tier": "pro",
      "billing_cycle": "monthly",
      "current_period_end": "2026-03-17T00:00:00Z",
      "cancel_at_period_end": false
    },
    "created_at": "2025-06-15T08:00:00Z",
    "updated_at": "2026-02-17T10:00:00Z"
  }
}
```

#### PATCH /v1/users/me — 프로필 수정

**요청:**

```http
PATCH /v1/users/me HTTP/1.1
Authorization: Bearer eyJhbGciOiJSUzI1NiIs...
Content-Type: application/json

{
  "name": "김스토아",
  "timezone": "America/New_York",
  "preferences": {
    "theme": "light",
    "default_chart_type": "line"
  }
}
```

**응답:** 수정된 사용자 데이터 반환.

---

### 5.3 주식 (Stocks)

#### GET /v1/stocks/{symbol} — 종목 정보 조회

**최소 등급:** Free

**요청:**

```http
GET /v1/stocks/AAPL?expand=financials,ai_analysis HTTP/1.1
Authorization: Bearer eyJhbGciOiJSUzI1NiIs...
```

**응답 (200 OK):**

```json
{
  "data": {
    "symbol": "AAPL",
    "name": "Apple Inc.",
    "exchange": "NASDAQ",
    "sector": "Technology",
    "industry": "Consumer Electronics",
    "market_cap": 3450000000000,
    "description": "Apple Inc. designs, manufactures, and markets smartphones...",
    "website": "https://www.apple.com",
    "employees": 164000,
    "country": "US",
    "ipo_date": "1980-12-12",
    "quote": {
      "price": 189.50,
      "change": 2.35,
      "change_percent": 1.26,
      "open": 187.15,
      "high": 190.20,
      "low": 186.80,
      "previous_close": 187.15,
      "volume": 54230000,
      "avg_volume_30d": 48500000,
      "fifty_two_week_high": 199.62,
      "fifty_two_week_low": 164.08,
      "market_status": "open",
      "updated_at": "2026-02-17T15:30:00Z"
    },
    "financials": {
      "pe_ratio": 31.58,
      "forward_pe": 28.90,
      "peg_ratio": 2.15,
      "price_to_book": 48.20,
      "price_to_sales": 8.50,
      "eps_ttm": 6.00,
      "revenue_ttm": 405000000000,
      "profit_margin": 0.2620,
      "operating_margin": 0.3010,
      "roe": 1.5280,
      "debt_to_equity": 1.87,
      "dividend_yield": 0.0052,
      "next_earnings_date": "2026-04-24T16:30:00Z"
    },
    "ai_analysis": {
      "overall_score": 78,
      "sentiment_score": 0.72,
      "technical_score": 65,
      "fundamental_score": 85,
      "summary": "Apple은 서비스 매출의 지속적 성장과 AI 기능 통합으로 견고한 실적을 보이고 있습니다. Vision Pro의 채택률은 예상보다 느리지만, iPhone 교체 주기가 다가오면서 긍정적 전망이 우세합니다.",
      "key_factors": [
        {
          "factor": "서비스 매출 성장",
          "impact": "positive",
          "detail": "서비스 매출이 전년 대비 14% 성장하여 전체 마진 개선에 기여"
        },
        {
          "factor": "중국 시장 경쟁",
          "impact": "negative",
          "detail": "Huawei의 부상으로 중국 iPhone 점유율 3% 하락"
        },
        {
          "factor": "AI 통합",
          "impact": "positive",
          "detail": "Apple Intelligence 기능이 iPhone 16 시리즈 업그레이드 수요 견인"
        }
      ],
      "updated_at": "2026-02-17T06:00:00Z"
    }
  }
}
```

#### GET /v1/stocks/{symbol}/quote — 실시간 시세

**최소 등급:** Free (15분 지연), Starter+ (실시간)

**응답 (200 OK):**

```json
{
  "data": {
    "symbol": "AAPL",
    "price": 189.50,
    "bid": 189.48,
    "ask": 189.52,
    "bid_size": 200,
    "ask_size": 350,
    "change": 2.35,
    "change_percent": 1.26,
    "volume": 54230000,
    "vwap": 188.75,
    "market_status": "open",
    "is_delayed": false,
    "timestamp": "2026-02-17T15:30:00.123Z"
  }
}
```

#### GET /v1/stocks/{symbol}/history — 과거 시세

**최소 등급:** Free (1년), Starter (5년), Pro (10년), Elite (20년+)

**요청:**

```http
GET /v1/stocks/AAPL/history?interval=1d&from=2026-01-01&to=2026-02-17&limit=50 HTTP/1.1
```

| 파라미터 | 타입 | 필수 | 설명 |
|---------|------|------|------|
| `interval` | string | O | `1m`, `5m`, `15m`, `1h`, `1d`, `1w`, `1M` |
| `from` | date | 아니오 | 시작일 (YYYY-MM-DD) |
| `to` | date | 아니오 | 종료일 (YYYY-MM-DD) |
| `limit` | integer | 아니오 | 최대 데이터 포인트 수 (기본: 500) |

**응답 (200 OK):**

```json
{
  "data": {
    "symbol": "AAPL",
    "interval": "1d",
    "candles": [
      {
        "timestamp": "2026-02-17T00:00:00Z",
        "open": 187.15,
        "high": 190.20,
        "low": 186.80,
        "close": 189.50,
        "volume": 54230000,
        "vwap": 188.75
      },
      {
        "timestamp": "2026-02-14T00:00:00Z",
        "open": 186.00,
        "high": 188.50,
        "low": 185.20,
        "close": 187.15,
        "volume": 42150000,
        "vwap": 186.90
      }
    ]
  },
  "pagination": {
    "has_more": true,
    "next_cursor": "eyJ0cyI6IjIwMjYtMDItMTMifQ=="
  }
}
```

#### GET /v1/stocks/{symbol}/financials — 재무제표

**최소 등급:** Free (연간), Starter+ (분기)

**요청:**

```http
GET /v1/stocks/AAPL/financials?period=quarterly&statement=income&limit=4 HTTP/1.1
```

| 파라미터 | 타입 | 필수 | 설명 |
|---------|------|------|------|
| `period` | string | 아니오 | `quarterly` (기본) 또는 `annual` |
| `statement` | string | 아니오 | `income`, `balance_sheet`, `cash_flow` |
| `limit` | integer | 아니오 | 분기/연도 수 (기본: 4) |

#### GET /v1/stocks/{symbol}/options — 옵션 체인

**최소 등급:** Pro

**요청:**

```http
GET /v1/stocks/AAPL/options?expiry=2026-03-21&type=call HTTP/1.1
```

**응답 (200 OK):**

```json
{
  "data": {
    "symbol": "AAPL",
    "underlying_price": 189.50,
    "expiry": "2026-03-21",
    "options": [
      {
        "contract_symbol": "AAPL260321C00190000",
        "type": "call",
        "strike": 190.00,
        "expiry": "2026-03-21",
        "last_price": 5.20,
        "bid": 5.15,
        "ask": 5.25,
        "change": 0.35,
        "volume": 12500,
        "open_interest": 45000,
        "implied_volatility": 0.2850,
        "delta": 0.4820,
        "gamma": 0.0280,
        "theta": -0.0520,
        "vega": 0.1850,
        "in_the_money": false
      }
    ]
  }
}
```

#### GET /v1/stocks/search — 종목 검색

**최소 등급:** Free

**요청:**

```http
GET /v1/stocks/search?q=apple&limit=5 HTTP/1.1
```

**응답 (200 OK):**

```json
{
  "data": [
    {
      "symbol": "AAPL",
      "name": "Apple Inc.",
      "exchange": "NASDAQ",
      "type": "stock",
      "relevance_score": 0.99
    },
    {
      "symbol": "APLE",
      "name": "Apple Hospitality REIT",
      "exchange": "NYSE",
      "type": "reit",
      "relevance_score": 0.65
    }
  ]
}
```

---

### 5.4 포트폴리오 (Portfolios)

#### GET /v1/portfolios — 포트폴리오 목록

**최소 등급:** Free (1개), Starter (5개), Pro (15개), Elite (무제한)

**응답 (200 OK):**

```json
{
  "data": [
    {
      "id": "ptf_01HZXK7K1L2M3N4O5P6Q7R8S",
      "name": "메인 포트폴리오",
      "description": "장기 투자 포트폴리오",
      "total_value": 125430.50,
      "total_cost": 98500.00,
      "total_gain": 26930.50,
      "total_gain_percent": 27.34,
      "day_change": 1250.30,
      "day_change_percent": 1.01,
      "holdings_count": 12,
      "created_at": "2025-06-15T08:00:00Z",
      "updated_at": "2026-02-17T15:30:00Z"
    }
  ]
}
```

#### POST /v1/portfolios — 포트폴리오 생성

**요청:**

```http
POST /v1/portfolios HTTP/1.1
Authorization: Bearer eyJhbGciOiJSUzI1NiIs...
Content-Type: application/json

{
  "name": "기술주 포트폴리오",
  "description": "빅테크 중심 성장 포트폴리오"
}
```

#### POST /v1/portfolios/{id}/transactions — 거래 기록 추가

**요청:**

```http
POST /v1/portfolios/ptf_01HZXK7K.../transactions HTTP/1.1
Content-Type: application/json

{
  "symbol": "AAPL",
  "type": "buy",
  "shares": 10,
  "price_per_share": 185.00,
  "commission": 0,
  "date": "2026-02-15",
  "notes": "실적 발표 전 매수"
}
```

**응답 (201 Created):**

```json
{
  "data": {
    "id": "txn_01HZXKB1C2D3E4F5G6H7I8J",
    "portfolio_id": "ptf_01HZXK7K1L2M3N4O5P6Q7R8S",
    "symbol": "AAPL",
    "type": "buy",
    "shares": 10,
    "price_per_share": 185.00,
    "total_amount": 1850.00,
    "commission": 0,
    "date": "2026-02-15",
    "notes": "실적 발표 전 매수",
    "created_at": "2026-02-17T10:00:00Z"
  }
}
```

#### GET /v1/portfolios/{id}/analysis — AI 포트폴리오 분석

**최소 등급:** Pro

**응답 (200 OK):**

```json
{
  "data": {
    "portfolio_id": "ptf_01HZXK7K1L2M3N4O5P6Q7R8S",
    "analysis": {
      "diversification_score": 62,
      "risk_score": 45,
      "sector_concentration": {
        "Technology": 0.68,
        "Healthcare": 0.15,
        "Finance": 0.12,
        "Consumer": 0.05
      },
      "top_risks": [
        {
          "type": "sector_concentration",
          "severity": "high",
          "detail": "기술 섹터에 68% 집중되어 있습니다. 섹터 조정 시 큰 손실 가능성이 있습니다.",
          "suggestion": "헬스케어, 에너지, 유틸리티 섹터 비중 확대를 고려하세요."
        },
        {
          "type": "correlation",
          "severity": "medium",
          "detail": "보유 종목 간 평균 상관계수가 0.78로 높습니다.",
          "suggestion": "상관관계가 낮은 자산(채권 ETF, 원자재)을 추가하여 분산 효과를 높이세요."
        }
      ],
      "benchmark_comparison": {
        "benchmark": "SPY",
        "portfolio_return_ytd": 12.5,
        "benchmark_return_ytd": 8.3,
        "alpha": 4.2,
        "beta": 1.35,
        "sharpe_ratio": 1.82
      }
    },
    "generated_at": "2026-02-17T15:30:00Z"
  }
}
```

---

### 5.5 워치리스트 (Watchlists)

#### GET /v1/watchlists — 워치리스트 목록

**최소 등급:** Free (3개), Starter (20개), Pro (50개), Elite (무제한)

#### POST /v1/watchlists — 워치리스트 생성

**요청:**

```http
POST /v1/watchlists HTTP/1.1
Content-Type: application/json

{
  "name": "반도체 관련주",
  "symbols": ["NVDA", "AMD", "INTC", "TSM", "ASML"]
}
```

#### PUT /v1/watchlists/{id}/symbols — 종목 추가/제거

**요청:**

```http
PUT /v1/watchlists/wl_01HZXK8T.../symbols HTTP/1.1
Content-Type: application/json

{
  "add": ["AVGO", "QCOM"],
  "remove": ["INTC"]
}
```

---

### 5.6 알림 (Alerts)

#### POST /v1/alerts — 알림 생성

**최소 등급:** Starter

**요청 (가격 알림):**

```http
POST /v1/alerts HTTP/1.1
Content-Type: application/json

{
  "symbol": "AAPL",
  "type": "price_above",
  "condition": {
    "threshold": 195.00
  },
  "channels": ["push", "email"],
  "message": "AAPL이 $195를 돌파했습니다!",
  "expires_at": "2026-03-17T00:00:00Z",
  "repeat": false
}
```

**요청 (기술적 알림, Pro+):**

```http
POST /v1/alerts HTTP/1.1
Content-Type: application/json

{
  "symbol": "NVDA",
  "type": "technical",
  "condition": {
    "indicator": "rsi_14",
    "operator": "below",
    "threshold": 30
  },
  "channels": ["push", "email", "sms"],
  "message": "NVDA RSI(14)가 과매도 영역 진입",
  "repeat": true,
  "cooldown_minutes": 60
}
```

**요청 (커스텀 조건 알림, Elite):**

```http
POST /v1/alerts HTTP/1.1
Content-Type: application/json

{
  "type": "custom",
  "condition": {
    "expression": "AAPL.volume > AAPL.avg_volume_30d * 2 AND AAPL.change_percent > 3",
    "description": "AAPL 거래량이 30일 평균의 2배를 넘으면서 3% 이상 상승 시"
  },
  "channels": ["push", "email", "slack"],
  "webhook_url": "https://hooks.slack.com/services/...",
  "repeat": true,
  "cooldown_minutes": 120
}
```

**응답 (201 Created):**

```json
{
  "data": {
    "id": "alt_01HZXK9C8D7E6F5G4H3I2J1K",
    "symbol": "AAPL",
    "type": "price_above",
    "condition": {
      "threshold": 195.00
    },
    "channels": ["push", "email"],
    "status": "active",
    "triggered_count": 0,
    "created_at": "2026-02-17T10:00:00Z",
    "expires_at": "2026-03-17T00:00:00Z"
  }
}
```

---

### 5.7 AI 분석 (AI)

#### POST /v1/ai/ask — AI 질문 응답

**최소 등급:** Starter (5회/일), Pro (50회/일), Elite (무제한)

**요청:**

```http
POST /v1/ai/ask HTTP/1.1
Authorization: Bearer eyJhbGciOiJSUzI1NiIs...
Content-Type: application/json

{
  "question": "엔비디아의 최근 실적에서 데이터센터 매출 성장의 지속 가능성을 어떻게 평가하시나요?",
  "context": {
    "symbols": ["NVDA"],
    "include_financials": true,
    "include_news": true,
    "time_range": "30d"
  },
  "stream": true
}
```

**응답 (스트리밍, SSE):**

```http
HTTP/1.1 200 OK
Content-Type: text/event-stream

event: start
data: {"query_id": "aiq_01HZXKD1E2F3G4H5I6J7K8L"}

event: token
data: {"content": "엔비디아의"}

event: token
data: {"content": " 데이터센터 매출은"}

event: token
data: {"content": " 지난 분기에 전년 대비 "}

event: token
data: {"content": "409% 성장"}

event: token
data: {"content": "했습니다."}

...

event: sources
data: {"sources": [
  {"type": "earnings", "title": "NVDA Q4 2025 Earnings Call", "date": "2026-02-12"},
  {"type": "news", "title": "Nvidia Data Center Revenue Tops $35B", "date": "2026-02-13"},
  {"type": "sec_filing", "title": "NVDA 10-K FY2025", "date": "2026-02-14"}
]}

event: usage
data: {"tokens_used": 1250, "remaining_today": 48}

event: done
data: {"query_id": "aiq_01HZXKD1E2F3G4H5I6J7K8L", "total_tokens": 1250}
```

**응답 (비스트리밍):**

```json
{
  "data": {
    "query_id": "aiq_01HZXKD1E2F3G4H5I6J7K8L",
    "question": "엔비디아의 최근 실적에서...",
    "answer": "엔비디아의 데이터센터 매출은 지난 분기에 전년 대비 409% 성장했습니다...(전체 답변)",
    "sources": [
      {
        "type": "earnings",
        "title": "NVDA Q4 2025 Earnings Call",
        "url": "https://stoa.ai/stocks/NVDA/earnings/2025-q4",
        "date": "2026-02-12"
      }
    ],
    "confidence_score": 0.92,
    "tokens_used": 1250
  },
  "meta": {
    "remaining_today": 48,
    "model": "claude-4.5-sonnet"
  }
}
```

#### GET /v1/ai/market-summary — 일일 시장 요약

**최소 등급:** Free (기본), Starter+ (상세)

**응답 (200 OK):**

```json
{
  "data": {
    "date": "2026-02-17",
    "market_status": "open",
    "summary": "미국 증시는 예상을 상회하는 고용 데이터와 Fed 위원의 매파적 발언에 혼조세를 보이고 있습니다...",
    "key_movers": [
      {
        "symbol": "NVDA",
        "change_percent": 5.2,
        "reason": "AI 칩 수요 전망 상향에 따른 애널리스트 목표가 인상"
      },
      {
        "symbol": "BA",
        "change_percent": -3.8,
        "reason": "FAA의 추가 안전 점검 요구"
      }
    ],
    "sector_performance": {
      "Technology": 1.8,
      "Healthcare": -0.5,
      "Financials": 0.3,
      "Energy": -1.2,
      "Consumer Discretionary": 0.8
    },
    "upcoming_events": [
      {
        "event": "FOMC 회의록 공개",
        "date": "2026-02-19T19:00:00Z",
        "expected_impact": "high"
      }
    ],
    "generated_at": "2026-02-17T06:00:00Z"
  }
}
```

#### GET /v1/ai/news-analysis/{symbol} — 뉴스 감정 분석

**최소 등급:** Starter

**응답 (200 OK):**

```json
{
  "data": {
    "symbol": "AAPL",
    "overall_sentiment": 0.72,
    "sentiment_trend": "improving",
    "articles_analyzed": 45,
    "period": "7d",
    "articles": [
      {
        "id": "news_01HZXKA0B1C2D3...",
        "title": "Apple's Services Revenue Hits Record High",
        "source": "Reuters",
        "sentiment_score": 0.88,
        "relevance_score": 0.95,
        "key_topics": ["services", "revenue", "growth"],
        "ai_summary": "Apple의 서비스 매출이 분기 사상 최고를 기록하며 하드웨어 의존도 감소 전략의 성공을 시사합니다.",
        "published_at": "2026-02-17T08:30:00Z"
      }
    ],
    "sentiment_distribution": {
      "very_positive": 12,
      "positive": 18,
      "neutral": 10,
      "negative": 4,
      "very_negative": 1
    }
  }
}
```

---

### 5.8 구독 (Subscriptions)

#### GET /v1/subscriptions/plans — 요금제 목록

**응답 (200 OK):**

```json
{
  "data": [
    {
      "id": "plan_starter_monthly",
      "name": "Starter",
      "tier": "starter",
      "billing_cycle": "monthly",
      "price": {
        "amount": 1900,
        "currency": "usd",
        "display": "$19.00/월"
      },
      "features": [
        "실시간 시세",
        "20개 워치리스트",
        "AI 뉴스 스코어링",
        "기본 알림",
        "AI 질문 5회/일"
      ]
    },
    {
      "id": "plan_starter_yearly",
      "name": "Starter (연간)",
      "tier": "starter",
      "billing_cycle": "yearly",
      "price": {
        "amount": 19000,
        "currency": "usd",
        "display": "$190.00/년 ($15.83/월)"
      },
      "discount_percent": 17
    }
  ]
}
```

#### POST /v1/subscriptions — 구독 생성

**요청:**

```http
POST /v1/subscriptions HTTP/1.1
Content-Type: application/json

{
  "plan_id": "plan_pro_monthly",
  "payment_method_id": "pm_1234..."
}
```

#### POST /v1/subscriptions/upgrade — 등급 업그레이드

#### POST /v1/subscriptions/cancel — 구독 취소

---

### 5.9 검색 (Search)

#### GET /v1/search — 통합 검색

**최소 등급:** Free

**요청:**

```http
GET /v1/search?q=nvidia+earnings&types=stock,news,filing&limit=10 HTTP/1.1
```

**응답 (200 OK):**

```json
{
  "data": {
    "query": "nvidia earnings",
    "results": [
      {
        "type": "stock",
        "symbol": "NVDA",
        "name": "NVIDIA Corporation",
        "exchange": "NASDAQ",
        "highlight": "<em>NVIDIA</em> Corporation"
      },
      {
        "type": "news",
        "id": "news_01HZXKA...",
        "title": "NVIDIA Reports Record Earnings, Data Center Revenue Surges",
        "source": "Bloomberg",
        "published_at": "2026-02-12T16:30:00Z",
        "highlight": "<em>NVIDIA</em> Reports Record <em>Earnings</em>..."
      },
      {
        "type": "filing",
        "id": "filing_01HZXKB...",
        "title": "NVDA 10-K Annual Report FY2025",
        "filing_type": "10-K",
        "filed_date": "2026-02-14",
        "highlight": "<em>NVIDIA</em>... annual <em>earnings</em> report"
      }
    ],
    "total_count": 156
  }
}
```

---

## 6. WebSocket API

### 6.1 연결

**연결 URL:**

```
wss://ws.stoa.ai/v1?token=eyJhbGciOiJSUzI1NiIs...
```

또는 연결 후 인증:

```json
{
  "type": "auth",
  "payload": {
    "token": "eyJhbGciOiJSUzI1NiIs..."
  }
}
```

### 6.2 메시지 형식

모든 WebSocket 메시지는 JSON 형식이며 다음 구조를 따른다:

```json
{
  "type": "메시지_타입",
  "payload": { ... },
  "timestamp": "2026-02-17T15:30:00.123Z"
}
```

### 6.3 클라이언트 → 서버 메시지

#### 구독 (subscribe)

```json
{
  "type": "subscribe",
  "payload": {
    "channel": "quotes",
    "symbols": ["AAPL", "NVDA", "TSLA"]
  }
}
```

#### 구독 해제 (unsubscribe)

```json
{
  "type": "unsubscribe",
  "payload": {
    "channel": "quotes",
    "symbols": ["TSLA"]
  }
}
```

#### 핑 (ping)

```json
{
  "type": "ping",
  "payload": {
    "seq": 1
  }
}
```

**사용 가능한 채널:**

| 채널 | 설명 | 최소 등급 |
|------|------|----------|
| `quotes` | 실시간 시세 | Starter |
| `trades` | 체결 데이터 | Pro |
| `news` | 실시간 뉴스 (AI 감정 포함) | Starter |
| `alerts` | 알림 트리거 | Starter |
| `ai_stream` | AI 응답 스트리밍 | Starter |
| `options_flow` | 이상 옵션 플로우 | Elite |
| `darkpool` | 다크풀 거래 | Elite |
| `fed_live` | Fed 실시간 트랜스크립션 | Pro |

### 6.4 서버 → 클라이언트 메시지

#### 시세 업데이트 (quote_update)

```json
{
  "type": "quote_update",
  "payload": {
    "symbol": "AAPL",
    "price": 189.52,
    "change": 2.37,
    "change_percent": 1.27,
    "volume": 54250000,
    "bid": 189.50,
    "ask": 189.54,
    "timestamp": "2026-02-17T15:30:01.456Z"
  }
}
```

#### 뉴스 알림 (news_alert)

```json
{
  "type": "news_alert",
  "payload": {
    "id": "news_01HZXKA...",
    "title": "Fed Chair Powell Signals Patience on Rate Cuts",
    "source": "Reuters",
    "symbols": ["SPY", "QQQ"],
    "sentiment_score": -0.35,
    "impact_level": "high",
    "ai_summary": "파월 의장이 금리 인하에 신중한 입장을 재확인하며, 인플레이션 데이터의 추가 확인이 필요하다고 발언했습니다.",
    "published_at": "2026-02-17T14:00:00Z"
  }
}
```

#### 알림 트리거 (alert_triggered)

```json
{
  "type": "alert_triggered",
  "payload": {
    "alert_id": "alt_01HZXK9C...",
    "symbol": "AAPL",
    "condition": "price_above",
    "threshold": 195.00,
    "current_value": 195.15,
    "message": "AAPL이 $195를 돌파했습니다!",
    "triggered_at": "2026-02-17T15:30:00Z"
  }
}
```

#### AI 스트리밍 (ai_token)

```json
{
  "type": "ai_token",
  "payload": {
    "query_id": "aiq_01HZXKD...",
    "content": "엔비디아의 ",
    "is_complete": false
  }
}
```

```json
{
  "type": "ai_complete",
  "payload": {
    "query_id": "aiq_01HZXKD...",
    "sources": [...],
    "tokens_used": 1250
  }
}
```

#### Fed 실시간 트랜스크립션 (fed_transcript)

```json
{
  "type": "fed_transcript",
  "payload": {
    "event": "FOMC Press Conference",
    "speaker": "Jerome Powell",
    "text": "We need to see more progress on inflation before considering rate adjustments.",
    "ai_analysis": {
      "tone": "hawkish",
      "market_impact": "bearish",
      "key_phrases": ["more progress on inflation", "before considering"],
      "interpretation": "기존 매파적 기조를 유지하며 금리 인하 시기가 추가로 지연될 수 있음을 시사"
    },
    "timestamp": "2026-02-17T14:35:00Z"
  }
}
```

#### 퐁 (pong)

```json
{
  "type": "pong",
  "payload": {
    "seq": 1
  }
}
```

#### 에러 (error)

```json
{
  "type": "error",
  "payload": {
    "code": "SUBSCRIPTION_LIMIT",
    "message": "Starter 등급의 구독 한도(50종목)를 초과했습니다.",
    "upgrade_url": "https://stoa.ai/pricing"
  }
}
```

### 6.5 연결 관리

| 항목 | 설명 |
|------|------|
| 하트비트 | 클라이언트가 30초마다 `ping` 전송, 서버가 `pong` 응답 |
| 타임아웃 | 60초간 하트비트 없으면 서버가 연결 종료 |
| 재연결 | 클라이언트는 지수 백오프로 재연결 (1초, 2초, 4초, 8초, 최대 30초) |
| 압축 | permessage-deflate 확장 지원 |
| 최대 메시지 크기 | 64KB |

---

## 7. gRPC API (내부 전용)

### 7.1 개요

gRPC는 스트리밍 모듈이 독립 서비스로 분리될 때 내부 통신에 사용된다. 외부에는 노출되지 않는다.

### 7.2 서비스 정의 (Proto)

```protobuf
syntax = "proto3";
package stoa.streaming.v1;

service StreamingService {
  // 실시간 시세 스트림
  rpc StreamQuotes(QuoteSubscription) returns (stream QuoteUpdate);

  // 뉴스 스트림
  rpc StreamNews(NewsSubscription) returns (stream NewsUpdate);

  // 알림 스트림
  rpc StreamAlerts(AlertSubscription) returns (stream AlertUpdate);
}

message QuoteSubscription {
  repeated string symbols = 1;
  string user_id = 2;
  string tier = 3;
}

message QuoteUpdate {
  string symbol = 1;
  double price = 2;
  double change = 3;
  double change_percent = 4;
  int64 volume = 5;
  google.protobuf.Timestamp timestamp = 6;
}

message NewsSubscription {
  repeated string symbols = 1;
  repeated string topics = 2;
  string user_id = 3;
}

message NewsUpdate {
  string id = 1;
  string title = 2;
  string source = 3;
  repeated string symbols = 4;
  double sentiment_score = 5;
  string ai_summary = 6;
  google.protobuf.Timestamp published_at = 7;
}

message AlertSubscription {
  string user_id = 1;
}

message AlertUpdate {
  string alert_id = 1;
  string symbol = 2;
  string condition_type = 3;
  string message = 4;
  google.protobuf.Timestamp triggered_at = 5;
}
```

---

## 8. 에러 처리

### 8.1 표준 에러 코드

| HTTP 상태 | 에러 유형 | 설명 |
|-----------|----------|------|
| 400 | `bad-request` | 잘못된 요청 형식 또는 유효성 검사 실패 |
| 401 | `unauthorized` | 인증 필요 (토큰 없음 또는 만료) |
| 403 | `forbidden` | 권한 부족 (등급 제한 등) |
| 404 | `not-found` | 리소스를 찾을 수 없음 |
| 409 | `conflict` | 리소스 충돌 (중복 생성 등) |
| 422 | `validation-error` | 요청 데이터 유효성 검사 실패 |
| 429 | `rate-limit-exceeded` | Rate Limit 초과 |
| 500 | `internal-error` | 서버 내부 오류 |
| 502 | `bad-gateway` | 외부 서비스 연결 실패 |
| 503 | `service-unavailable` | 서비스 일시 불가 (유지보수 등) |

### 8.2 에러 응답 예시

#### 유효성 검사 실패 (422)

```json
{
  "type": "https://api.stoa.ai/errors/validation-error",
  "title": "Validation failed",
  "status": 422,
  "detail": "요청 데이터에 유효성 검사 오류가 있습니다.",
  "instance": "/v1/alerts",
  "extensions": {
    "errors": [
      {
        "field": "condition.threshold",
        "message": "가격 임계값은 0보다 커야 합니다.",
        "value": -10
      },
      {
        "field": "channels",
        "message": "최소 하나의 알림 채널을 지정해야 합니다.",
        "value": []
      }
    ]
  }
}
```

#### 등급 제한 (403)

```json
{
  "type": "https://api.stoa.ai/errors/insufficient-tier",
  "title": "Insufficient subscription tier",
  "status": 403,
  "detail": "옵션 체인 데이터는 Pro 등급 이상에서 사용 가능합니다. 현재 등급: Starter",
  "instance": "/v1/stocks/AAPL/options",
  "extensions": {
    "required_tier": "pro",
    "current_tier": "starter",
    "upgrade_url": "https://stoa.ai/pricing"
  }
}
```

#### AI 한도 초과 (429)

```json
{
  "type": "https://api.stoa.ai/errors/ai-quota-exceeded",
  "title": "AI query quota exceeded",
  "status": 429,
  "detail": "오늘의 AI 질문 한도(5회)를 모두 사용했습니다. 내일 초기화되거나, Pro 등급으로 업그레이드하면 50회/일까지 사용 가능합니다.",
  "instance": "/v1/ai/ask",
  "extensions": {
    "daily_limit": 5,
    "used_today": 5,
    "resets_at": "2026-02-18T00:00:00Z",
    "upgrade_url": "https://stoa.ai/pricing",
    "credit_purchase_url": "https://stoa.ai/ai-credits"
  }
}
```

### 8.3 재시도 전략 권장사항

| 상태 코드 | 재시도 여부 | 전략 |
|-----------|-----------|------|
| 400, 401, 403, 404, 422 | 재시도 불필요 | 요청 수정 후 재시도 |
| 429 | `Retry-After` 후 재시도 | 지수 백오프 |
| 500 | 최대 3회 재시도 | 지수 백오프 (1초, 2초, 4초) |
| 502, 503 | 최대 5회 재시도 | 지수 백오프 (2초, 4초, 8초, 16초, 32초) |

---

## 9. SDK 지원 계획

### 9.1 공식 SDK 로드맵

| SDK | 언어 | 우선순위 | 예상 출시 |
|-----|------|---------|----------|
| `stoa-js` | TypeScript/JavaScript | P0 | GA와 동시 |
| `stoa-py` | Python | P1 | GA + 1개월 |
| `stoa-swift` | Swift (iOS) | P1 | GA + 2개월 |
| `stoa-kt` | Kotlin (Android) | P1 | GA + 2개월 |
| `stoa-go` | Go | P2 | GA + 3개월 |

### 9.2 SDK 공통 기능

모든 공식 SDK는 다음 기능을 제공한다:

- **인증 자동 관리**: 토큰 갱신, 세션 관리
- **타입 안전성**: 모든 요청/응답에 대한 타입 정의
- **자동 재시도**: 설정 가능한 재시도 정책
- **Rate Limit 처리**: 자동 대기 및 재시도
- **WebSocket 관리**: 자동 재연결, 하트비트
- **스트리밍 지원**: AI 응답 스트리밍 콜백/이터레이터

### 9.3 SDK 사용 예시 (TypeScript)

```typescript
import { StoaClient } from '@stoa/sdk';

const stoa = new StoaClient({
  apiKey: 'sk_live_a1b2c3d4...',  // Elite API 키
  // 또는
  // accessToken: 'eyJhbGci...',
});

// 종목 조회
const apple = await stoa.stocks.get('AAPL', {
  expand: ['financials', 'ai_analysis'],
});
console.log(apple.ai_analysis.overall_score); // 78

// AI 질문 (스트리밍)
const stream = await stoa.ai.ask({
  question: '테슬라의 자율주행 진행 상황은?',
  stream: true,
});

for await (const token of stream) {
  process.stdout.write(token.content);
}

// 실시간 시세 구독
const ws = stoa.streaming.connect();
ws.subscribe('quotes', ['AAPL', 'NVDA', 'TSLA']);

ws.on('quote_update', (quote) => {
  console.log(`${quote.symbol}: $${quote.price}`);
});

// 알림 생성
const alert = await stoa.alerts.create({
  symbol: 'NVDA',
  type: 'price_above',
  condition: { threshold: 1000 },
  channels: ['push', 'email'],
});
```

### 9.4 SDK 사용 예시 (Python)

```python
from stoa import StoaClient

client = StoaClient(api_key="sk_live_a1b2c3d4...")

# 종목 조회
apple = client.stocks.get("AAPL", expand=["financials", "ai_analysis"])
print(f"AI Score: {apple.ai_analysis.overall_score}")

# AI 질문 (스트리밍)
stream = client.ai.ask(
    question="반도체 섹터의 향후 전망은?",
    stream=True,
)

for token in stream:
    print(token.content, end="", flush=True)

# 과거 데이터 조회
history = client.stocks.history(
    "AAPL",
    interval="1d",
    from_date="2026-01-01",
    to_date="2026-02-17",
)

for candle in history.candles:
    print(f"{candle.timestamp}: O={candle.open} H={candle.high} "
          f"L={candle.low} C={candle.close}")
```

---

## 부록

### A. 전체 엔드포인트 목록

| 메서드 | 경로 | 설명 | 최소 등급 |
|--------|------|------|----------|
| POST | `/v1/auth/register` | 회원가입 | - |
| POST | `/v1/auth/login` | 로그인 | - |
| POST | `/v1/auth/refresh` | 토큰 갱신 | - |
| POST | `/v1/auth/oauth/{provider}` | 소셜 로그인 | - |
| POST | `/v1/auth/logout` | 로그아웃 | Free |
| GET | `/v1/users/me` | 내 프로필 | Free |
| PATCH | `/v1/users/me` | 프로필 수정 | Free |
| GET | `/v1/stocks/{symbol}` | 종목 정보 | Free |
| GET | `/v1/stocks/{symbol}/quote` | 실시간 시세 | Free* |
| GET | `/v1/stocks/{symbol}/history` | 과거 시세 | Free |
| GET | `/v1/stocks/{symbol}/financials` | 재무제표 | Free |
| GET | `/v1/stocks/{symbol}/options` | 옵션 체인 | Pro |
| GET | `/v1/stocks/{symbol}/darkpool` | 다크풀 데이터 | Elite |
| GET | `/v1/stocks/{symbol}/insider` | 내부자 거래 | Pro |
| GET | `/v1/stocks/search` | 종목 검색 | Free |
| GET | `/v1/portfolios` | 포트폴리오 목록 | Free |
| POST | `/v1/portfolios` | 포트폴리오 생성 | Free |
| GET | `/v1/portfolios/{id}` | 포트폴리오 상세 | Free |
| PUT | `/v1/portfolios/{id}` | 포트폴리오 수정 | Free |
| DELETE | `/v1/portfolios/{id}` | 포트폴리오 삭제 | Free |
| POST | `/v1/portfolios/{id}/transactions` | 거래 기록 추가 | Free |
| GET | `/v1/portfolios/{id}/analysis` | AI 분석 | Pro |
| GET | `/v1/watchlists` | 워치리스트 목록 | Free |
| POST | `/v1/watchlists` | 워치리스트 생성 | Free |
| PUT | `/v1/watchlists/{id}` | 워치리스트 수정 | Free |
| DELETE | `/v1/watchlists/{id}` | 워치리스트 삭제 | Free |
| PUT | `/v1/watchlists/{id}/symbols` | 종목 추가/제거 | Free |
| GET | `/v1/alerts` | 알림 목록 | Starter |
| POST | `/v1/alerts` | 알림 생성 | Starter |
| DELETE | `/v1/alerts/{id}` | 알림 삭제 | Starter |
| POST | `/v1/ai/ask` | AI 질문 | Starter |
| GET | `/v1/ai/market-summary` | 시장 요약 | Free |
| GET | `/v1/ai/news-analysis/{symbol}` | 뉴스 분석 | Starter |
| GET | `/v1/subscriptions/plans` | 요금제 목록 | - |
| POST | `/v1/subscriptions` | 구독 생성 | Free |
| POST | `/v1/subscriptions/upgrade` | 업그레이드 | Starter |
| POST | `/v1/subscriptions/cancel` | 구독 취소 | Starter |
| GET | `/v1/search` | 통합 검색 | Free |

*Free 등급은 15분 지연 데이터

### B. 관련 문서

- [시스템 아키텍처 개요](./architecture-overview.md)
- [제품 요구사항 문서 (PRD)](./product-requirements.md)
- [데이터베이스 스키마 설계](./database-schema.md)
