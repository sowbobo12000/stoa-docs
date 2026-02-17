# Stoa -- API Design Specification

> **Version:** 1.0.0
> **Last Updated:** 2026-02-17
> **Status:** Draft
> **Base URL:** `https://api.stoa.ai/v1`
> **Audience:** Frontend engineers, mobile developers, third-party API consumers (Elite tier)

---

## Table of Contents

1. [API Overview](#1-api-overview)
2. [Authentication](#2-authentication)
3. [Rate Limiting](#3-rate-limiting)
4. [Common Patterns](#4-common-patterns)
5. [REST Endpoints](#5-rest-endpoints)
6. [WebSocket API](#6-websocket-api)
7. [Error Handling](#7-error-handling)
8. [SDK Support](#8-sdk-support)
9. [Changelog](#9-changelog)

---

## 1. API Overview

### 1.1 Protocol Strategy

| Protocol | Use Case | Audience |
|----------|----------|----------|
| **REST (HTTPS)** | CRUD operations, AI queries, search, portfolio management | All clients |
| **WebSocket (WSS)** | Real-time market data, alerts, AI signals, live updates | All clients (paid tiers) |
| **gRPC** | Internal service-to-service communication only | Internal only |

REST is the primary interface for all read/write operations. WebSocket provides real-time streaming for market data, alerts, and live AI signals. gRPC is used exclusively for internal communication between the API server, streaming server, and worker services -- it is never exposed to external clients.

### 1.2 Base URLs

| Environment | Base URL |
|-------------|----------|
| Production | `https://api.stoa.ai/v1` |
| Staging | `https://api.staging.stoa.ai/v1` |
| Local Development | `http://localhost:8080/v1` |

### 1.3 Content Type

All REST endpoints accept and return `application/json` unless otherwise specified. The `Content-Type` and `Accept` headers should be set accordingly.

```
Content-Type: application/json
Accept: application/json
```

### 1.4 API Versioning

The API version is included in the URL path (`/v1`). When breaking changes are necessary, a new version (`/v2`) will be introduced while the previous version remains available for a deprecation period of at least 12 months.

Non-breaking changes (new optional fields, new endpoints) are added to the current version without a version bump.

---

## 2. Authentication

### 2.1 Authentication Methods

| Method | Use Case | Supported Tiers |
|--------|----------|-----------------|
| **JWT Bearer Token** | Web app, mobile app, single-page applications | All tiers |
| **API Key** | Programmatic access, scripts, integrations | Elite only |
| **OAuth2** | Social login (Google, Apple) | All tiers |

### 2.2 JWT Authentication

Stoa uses a dual-token JWT strategy:

- **Access Token:** Short-lived (15 minutes), contains user identity and permissions. Sent in the `Authorization` header.
- **Refresh Token:** Long-lived (30 days), used to obtain new access tokens. Stored as an HTTP-only secure cookie or in the request body.

**Access Token Payload (decoded):**

```json
{
  "sub": "usr_01HQ3K5M7N8P9R2S4T6V8W0X",
  "email": "alex@example.com",
  "tier": "pro",
  "permissions": ["read:quotes", "read:options", "write:portfolio", "use:ai"],
  "iat": 1708185600,
  "exp": 1708186500,
  "iss": "stoa.ai"
}
```

**Using the access token:**

```
GET /v1/stocks/AAPL/quote HTTP/1.1
Host: api.stoa.ai
Authorization: Bearer eyJhbGciOiJSUzI1NiIsInR5cCI6IkpXVCJ9...
```

### 2.3 API Key Authentication (Elite Tier)

Elite tier subscribers receive an API key for programmatic access. API keys are passed via the `X-API-Key` header:

```
GET /v1/stocks/AAPL/quote HTTP/1.1
Host: api.stoa.ai
X-API-Key: stoa_live_sk_7f3a9b2c4d5e6f7a8b9c0d1e2f3a4b5c
```

API key format: `stoa_{environment}_{type}_{32-character-hex}`
- Environment: `live` or `test`
- Type: `sk` (secret key)

API keys can be created, rotated, and revoked from the Elite dashboard. Each account may have up to 5 active API keys.

### 2.4 OAuth2 (Social Login)

Stoa supports OAuth2 authorization code flow for Google and Apple sign-in:

**Google OAuth2 Flow:**
1. Client redirects to `GET /v1/auth/oauth/google`
2. User authenticates with Google
3. Google redirects back with authorization code
4. Server exchanges code for tokens, creates/links user account
5. Server responds with Stoa JWT tokens

**Apple Sign In Flow:**
1. Client initiates Apple Sign In via native SDK
2. Client sends identity token to `POST /v1/auth/oauth/apple`
3. Server validates identity token with Apple
4. Server responds with Stoa JWT tokens

---

## 3. Rate Limiting

### 3.1 Rate Limits by Tier

| Tier | Requests per Minute | Requests per Day | WebSocket Connections | AI Queries per Day |
|------|--------------------|-----------------|-----------------------|-------------------|
| Free | 60 | 5,000 | 0 | 0 |
| Starter | 300 | 50,000 | 1 | 5 |
| Pro | 1,000 | 200,000 | 3 | 50 |
| Elite | 5,000 | 1,000,000 | 10 | Unlimited |

### 3.2 Rate Limit Headers

Every response includes rate limit information:

```
HTTP/1.1 200 OK
X-RateLimit-Limit: 300
X-RateLimit-Remaining: 247
X-RateLimit-Reset: 1708185660
X-RateLimit-Policy: 300;w=60
```

| Header | Description |
|--------|-------------|
| `X-RateLimit-Limit` | Maximum requests allowed in the current window |
| `X-RateLimit-Remaining` | Remaining requests in the current window |
| `X-RateLimit-Reset` | Unix timestamp when the window resets |
| `X-RateLimit-Policy` | Rate limit policy (requests;window=seconds) |

### 3.3 Rate Limit Exceeded Response

When a rate limit is exceeded, the API returns HTTP 429:

```json
{
  "type": "https://api.stoa.ai/errors/rate-limit-exceeded",
  "title": "Rate Limit Exceeded",
  "status": 429,
  "detail": "You have exceeded your rate limit of 300 requests per minute. Please wait before making additional requests.",
  "instance": "/v1/stocks/AAPL/quote",
  "retry_after": 23
}
```

The `Retry-After` header is also included:
```
Retry-After: 23
```

### 3.4 Rate Limit Strategy

Rate limiting uses a **sliding window** algorithm implemented in Valkey. This provides smoother rate limiting compared to fixed windows and prevents burst traffic at window boundaries.

Certain endpoints have additional per-endpoint limits:
- `POST /v1/ai/analyze`: 10 req/min (Pro), 60 req/min (Elite)
- `POST /v1/ai/chat`: 5 req/min (Starter), 20 req/min (Pro), 120 req/min (Elite)
- `POST /v1/auth/login`: 10 req/min per IP (brute force protection)
- `POST /v1/auth/register`: 5 req/min per IP (abuse prevention)

---

## 4. Common Patterns

### 4.1 Cursor-Based Pagination

All list endpoints use cursor-based pagination for consistent, performant paging:

**Request:**

```
GET /v1/news?symbol=AAPL&limit=20&cursor=eyJpZCI6MTIzNDV9
```

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `limit` | integer | 20 | Number of items per page (max 100) |
| `cursor` | string | null | Opaque cursor from previous response |

**Response:**

```json
{
  "data": [...],
  "pagination": {
    "has_more": true,
    "next_cursor": "eyJpZCI6MTIzNjV9",
    "prev_cursor": "eyJpZCI6MTIzMjV9",
    "total": 1847
  }
}
```

Cursors are opaque base64-encoded strings. Clients must not attempt to decode or construct cursors. The `total` field is included when the total count can be efficiently computed; it may be omitted for very large result sets.

### 4.2 Error Format (RFC 7807)

All errors follow the RFC 7807 "Problem Details for HTTP APIs" format:

```json
{
  "type": "https://api.stoa.ai/errors/not-found",
  "title": "Resource Not Found",
  "status": 404,
  "detail": "Stock with symbol 'XYZABC' was not found. Please verify the ticker symbol.",
  "instance": "/v1/stocks/XYZABC"
}
```

| Field | Type | Description |
|-------|------|-------------|
| `type` | string (URI) | A URI reference that identifies the error type |
| `title` | string | A short, human-readable summary of the error |
| `status` | integer | The HTTP status code |
| `detail` | string | A human-readable explanation specific to this occurrence |
| `instance` | string | A URI reference identifying the specific occurrence |

For validation errors, additional fields are included:

```json
{
  "type": "https://api.stoa.ai/errors/validation-error",
  "title": "Validation Error",
  "status": 422,
  "detail": "One or more fields failed validation.",
  "instance": "/v1/alerts",
  "errors": [
    {
      "field": "price_target",
      "message": "Must be a positive number",
      "value": -10.5
    },
    {
      "field": "symbol",
      "message": "Required field",
      "value": null
    }
  ]
}
```

### 4.3 Response Envelope

Successful responses follow a consistent envelope structure:

**Single resource:**

```json
{
  "data": { ... },
  "meta": {
    "request_id": "req_01HQ3K5M7N8P",
    "timestamp": "2026-02-17T14:30:00.123Z"
  }
}
```

**Collection:**

```json
{
  "data": [ ... ],
  "pagination": {
    "has_more": true,
    "next_cursor": "eyJpZCI6MTIzNjV9"
  },
  "meta": {
    "request_id": "req_01HQ3K5M7N8P",
    "timestamp": "2026-02-17T14:30:00.123Z"
  }
}
```

The `meta.request_id` is included in every response and can be used for debugging and support tickets.

### 4.4 CORS

The API supports Cross-Origin Resource Sharing for browser-based clients:

| Header | Value |
|--------|-------|
| `Access-Control-Allow-Origin` | `https://app.stoa.ai`, `https://staging.stoa.ai` |
| `Access-Control-Allow-Methods` | `GET, POST, PUT, PATCH, DELETE, OPTIONS` |
| `Access-Control-Allow-Headers` | `Authorization, Content-Type, X-API-Key, X-Request-ID` |
| `Access-Control-Max-Age` | `86400` |
| `Access-Control-Allow-Credentials` | `true` |

### 4.5 Request IDs

Every request should include an `X-Request-ID` header for tracing. If not provided, the server generates one. The same ID is returned in the response:

```
X-Request-ID: req_01HQ3K5M7N8P9R2S4T6V8W0X
```

### 4.6 Date/Time Format

All dates and times are in ISO 8601 format with UTC timezone:

```
2026-02-17T14:30:00.123Z
```

For market data timestamps that reference specific exchange timezones, the response includes both UTC and the exchange local time:

```json
{
  "timestamp": "2026-02-17T19:30:00.000Z",
  "exchange_time": "2026-02-17T14:30:00.000-05:00"
}
```

---

## 5. REST Endpoints

### 5.1 Authentication

#### POST /auth/register

Create a new user account.

**Request:**

```json
POST /v1/auth/register
Content-Type: application/json

{
  "email": "alex@example.com",
  "password": "s3cureP@ssw0rd!",
  "name": "Alex Kim",
  "accept_terms": true
}
```

| Field | Type | Required | Validation |
|-------|------|----------|------------|
| `email` | string | Yes | Valid email, unique |
| `password` | string | Yes | Min 8 chars, 1 uppercase, 1 number, 1 special |
| `name` | string | Yes | 2-100 characters |
| `accept_terms` | boolean | Yes | Must be `true` |

**Response (201 Created):**

```json
{
  "data": {
    "user": {
      "id": "usr_01HQ3K5M7N8P9R2S4T6V8W0X",
      "email": "alex@example.com",
      "name": "Alex Kim",
      "tier": "free",
      "created_at": "2026-02-17T14:30:00.123Z"
    },
    "tokens": {
      "access_token": "eyJhbGciOiJSUzI1NiIsInR5cCI6IkpXVCJ9...",
      "refresh_token": "rt_a1b2c3d4e5f6g7h8i9j0...",
      "expires_in": 900,
      "token_type": "Bearer"
    }
  },
  "meta": {
    "request_id": "req_01HQ3K5M7N8P",
    "timestamp": "2026-02-17T14:30:00.123Z"
  }
}
```

**Error Responses:**
- `409 Conflict` -- Email already registered
- `422 Unprocessable Entity` -- Validation errors

---

#### POST /auth/login

Authenticate an existing user.

**Request:**

```json
POST /v1/auth/login
Content-Type: application/json

{
  "email": "alex@example.com",
  "password": "s3cureP@ssw0rd!"
}
```

**Response (200 OK):**

```json
{
  "data": {
    "user": {
      "id": "usr_01HQ3K5M7N8P9R2S4T6V8W0X",
      "email": "alex@example.com",
      "name": "Alex Kim",
      "tier": "pro",
      "last_login_at": "2026-02-16T10:15:00.000Z"
    },
    "tokens": {
      "access_token": "eyJhbGciOiJSUzI1NiIsInR5cCI6IkpXVCJ9...",
      "refresh_token": "rt_a1b2c3d4e5f6g7h8i9j0...",
      "expires_in": 900,
      "token_type": "Bearer"
    }
  },
  "meta": {
    "request_id": "req_01HQ3K6N8P9Q",
    "timestamp": "2026-02-17T14:31:00.456Z"
  }
}
```

**Error Responses:**
- `401 Unauthorized` -- Invalid credentials
- `423 Locked` -- Account locked after 5 failed attempts (30-minute lockout)

---

#### POST /auth/refresh

Exchange a refresh token for a new access token. Implements refresh token rotation: each refresh token is single-use, and a new refresh token is issued alongside the new access token.

**Request:**

```json
POST /v1/auth/refresh
Content-Type: application/json

{
  "refresh_token": "rt_a1b2c3d4e5f6g7h8i9j0..."
}
```

**Response (200 OK):**

```json
{
  "data": {
    "tokens": {
      "access_token": "eyJhbGciOiJSUzI1NiIsInR5cCI6IkpXVCJ9...(new)...",
      "refresh_token": "rt_k1l2m3n4o5p6q7r8s9t0...(new)...",
      "expires_in": 900,
      "token_type": "Bearer"
    }
  },
  "meta": {
    "request_id": "req_01HQ3K7P9Q0R",
    "timestamp": "2026-02-17T14:45:00.789Z"
  }
}
```

**Error Responses:**
- `401 Unauthorized` -- Refresh token expired, revoked, or already used

---

#### POST /auth/logout

Invalidate the current session. Adds the access token to the blacklist and revokes the refresh token.

**Request:**

```
POST /v1/auth/logout
Authorization: Bearer eyJhbGciOiJSUzI1NiIsInR5cCI6IkpXVCJ9...
```

**Response (204 No Content):**

No response body.

---

### 5.2 Users

#### GET /users/me

Retrieve the authenticated user's profile.

**Request:**

```
GET /v1/users/me
Authorization: Bearer eyJhbGciOiJSUzI1NiIsInR5cCI6IkpXVCJ9...
```

**Response (200 OK):**

```json
{
  "data": {
    "id": "usr_01HQ3K5M7N8P9R2S4T6V8W0X",
    "email": "alex@example.com",
    "name": "Alex Kim",
    "tier": "pro",
    "subscription": {
      "plan": "pro",
      "status": "active",
      "billing_cycle": "monthly",
      "current_period_end": "2026-03-17T00:00:00.000Z",
      "cancel_at_period_end": false
    },
    "usage": {
      "ai_queries_today": 12,
      "ai_queries_limit": 50,
      "watchlist_count": 8,
      "watchlist_limit": 100,
      "alert_count": 34,
      "alert_limit": -1
    },
    "preferences": {
      "timezone": "America/New_York",
      "default_chart_interval": "1d",
      "theme": "dark",
      "notifications": {
        "push": true,
        "email_digest": true,
        "email_alerts": true
      }
    },
    "created_at": "2025-11-01T12:00:00.000Z",
    "last_login_at": "2026-02-17T14:30:00.000Z"
  },
  "meta": {
    "request_id": "req_01HQ3K8Q0R1S",
    "timestamp": "2026-02-17T14:30:00.123Z"
  }
}
```

---

#### PUT /users/me

Update the authenticated user's profile.

**Request:**

```json
PUT /v1/users/me
Authorization: Bearer eyJhbGciOiJSUzI1NiIsInR5cCI6IkpXVCJ9...
Content-Type: application/json

{
  "name": "Alex J. Kim",
  "email": "alex.kim@example.com"
}
```

**Response (200 OK):**

Returns the updated user object (same structure as GET /users/me).

---

#### GET /users/me/preferences

Retrieve user preferences.

**Response (200 OK):**

```json
{
  "data": {
    "timezone": "America/New_York",
    "default_chart_interval": "1d",
    "default_chart_type": "candle",
    "theme": "dark",
    "language": "en",
    "notifications": {
      "push": true,
      "email_digest": true,
      "email_alerts": true,
      "email_weekly_report": true
    },
    "ai_preferences": {
      "analysis_depth": "detailed",
      "risk_tolerance": "moderate",
      "sectors_of_interest": ["technology", "healthcare", "energy"]
    },
    "display": {
      "currency": "USD",
      "number_format": "1,234.56",
      "date_format": "MM/DD/YYYY"
    }
  },
  "meta": {
    "request_id": "req_01HQ3K9R1S2T",
    "timestamp": "2026-02-17T14:30:00.123Z"
  }
}
```

---

#### PUT /users/me/preferences

Update user preferences. Supports partial updates -- only include fields to change.

**Request:**

```json
PUT /v1/users/me/preferences
Authorization: Bearer eyJhbGciOiJSUzI1NiIsInR5cCI6IkpXVCJ9...
Content-Type: application/json

{
  "theme": "light",
  "notifications": {
    "email_digest": false
  }
}
```

**Response (200 OK):**

Returns the full updated preferences object.

---

### 5.3 Stocks

#### GET /stocks/:symbol

Retrieve comprehensive stock information.

**Request:**

```
GET /v1/stocks/AAPL
Authorization: Bearer eyJhbGciOiJSUzI1NiIsInR5cCI6IkpXVCJ9...
```

**Response (200 OK):**

```json
{
  "data": {
    "symbol": "AAPL",
    "name": "Apple Inc.",
    "exchange": "NASDAQ",
    "currency": "USD",
    "sector": "Technology",
    "industry": "Consumer Electronics",
    "description": "Apple Inc. designs, manufactures, and markets smartphones, personal computers, tablets, wearables, and accessories worldwide.",
    "market_cap": 3420000000000,
    "enterprise_value": 3380000000000,
    "shares_outstanding": 15204140000,
    "float_shares": 15190000000,
    "pe_ratio": 32.5,
    "forward_pe": 28.7,
    "peg_ratio": 2.1,
    "dividend_yield": 0.0054,
    "beta": 1.24,
    "52w_high": 248.30,
    "52w_low": 169.21,
    "avg_volume_10d": 52340000,
    "avg_volume_90d": 48210000,
    "earnings": {
      "next_date": "2026-04-24",
      "eps_estimate": 1.62,
      "revenue_estimate": 94200000000
    },
    "stoa_score": {
      "overall": 74,
      "fundamental": 78,
      "technical": 68,
      "sentiment": 72,
      "updated_at": "2026-02-17T12:00:00.000Z"
    }
  },
  "meta": {
    "request_id": "req_01HQ3KAS2T3U",
    "timestamp": "2026-02-17T14:30:00.123Z"
  }
}
```

---

#### GET /stocks/:symbol/quote

Retrieve the latest quote for a stock.

**Request:**

```
GET /v1/stocks/AAPL/quote
Authorization: Bearer eyJhbGciOiJSUzI1NiIsInR5cCI6IkpXVCJ9...
```

**Response (200 OK):**

```json
{
  "data": {
    "symbol": "AAPL",
    "price": 224.87,
    "change": 3.42,
    "change_percent": 1.54,
    "open": 221.50,
    "high": 225.30,
    "low": 220.15,
    "close": 221.45,
    "volume": 38450000,
    "vwap": 223.12,
    "bid": 224.85,
    "bid_size": 300,
    "ask": 224.88,
    "ask_size": 200,
    "timestamp": "2026-02-17T19:30:00.000Z",
    "exchange_time": "2026-02-17T14:30:00.000-05:00",
    "market_status": "open",
    "delayed": false
  },
  "meta": {
    "request_id": "req_01HQ3KBT3U4V",
    "timestamp": "2026-02-17T14:30:00.123Z"
  }
}
```

Note: For Free tier users, `delayed` will be `true` and the quote will reflect a 15-minute delay.

---

#### GET /stocks/:symbol/chart

Retrieve OHLCV chart data.

**Request:**

```
GET /v1/stocks/AAPL/chart?interval=1d&range=3mo
Authorization: Bearer eyJhbGciOiJSUzI1NiIsInR5cCI6IkpXVCJ9...
```

| Parameter | Type | Default | Options |
|-----------|------|---------|---------|
| `interval` | string | `1d` | `1m`, `5m`, `15m`, `30m`, `1h`, `4h`, `1d`, `1w`, `1M` |
| `range` | string | `1mo` | `1d`, `5d`, `1mo`, `3mo`, `6mo`, `1y`, `5y`, `max` |
| `from` | string | null | ISO 8601 date (alternative to range) |
| `to` | string | null | ISO 8601 date (alternative to range) |
| `indicators` | string | null | Comma-separated: `sma_20,ema_50,rsi_14,macd,bb_20` |

**Response (200 OK):**

```json
{
  "data": {
    "symbol": "AAPL",
    "interval": "1d",
    "bars": [
      {
        "timestamp": "2026-02-14T05:00:00.000Z",
        "open": 220.10,
        "high": 223.45,
        "low": 219.80,
        "close": 221.45,
        "volume": 42350000
      },
      {
        "timestamp": "2026-02-17T05:00:00.000Z",
        "open": 221.50,
        "high": 225.30,
        "low": 220.15,
        "close": 224.87,
        "volume": 38450000
      }
    ],
    "indicators": {
      "sma_20": [218.34, 219.12],
      "ema_50": [215.67, 216.01],
      "rsi_14": [58.3, 62.1]
    }
  },
  "meta": {
    "request_id": "req_01HQ3KCU4V5W",
    "timestamp": "2026-02-17T14:30:00.123Z",
    "bar_count": 2
  }
}
```

**Tier restrictions:**
- Free: `1d` interval only, `1y` max range
- Starter: Down to `1m` interval, `5y` range
- Pro: All intervals, `20y` range
- Elite: All intervals, full history

---

#### GET /stocks/:symbol/financials

Retrieve financial statements and key metrics.

**Request:**

```
GET /v1/stocks/AAPL/financials?period=annual&limit=4
Authorization: Bearer eyJhbGciOiJSUzI1NiIsInR5cCI6IkpXVCJ9...
```

| Parameter | Type | Default | Options |
|-----------|------|---------|---------|
| `period` | string | `annual` | `annual`, `quarterly` |
| `statement` | string | `income` | `income`, `balance`, `cashflow`, `ratios` |
| `limit` | integer | 4 | 1-20 |

**Response (200 OK):**

```json
{
  "data": {
    "symbol": "AAPL",
    "period": "annual",
    "statement": "income",
    "currency": "USD",
    "filings": [
      {
        "fiscal_year": 2025,
        "fiscal_quarter": null,
        "period_end": "2025-09-27",
        "revenue": 395040000000,
        "cost_of_revenue": 214140000000,
        "gross_profit": 180900000000,
        "gross_margin": 0.458,
        "operating_income": 125820000000,
        "operating_margin": 0.318,
        "net_income": 101560000000,
        "net_margin": 0.257,
        "eps_basic": 6.68,
        "eps_diluted": 6.63,
        "shares_basic": 15204140000,
        "shares_diluted": 15320000000,
        "ebitda": 137200000000,
        "research_development": 29910000000,
        "filed_date": "2025-10-31"
      }
    ]
  },
  "meta": {
    "request_id": "req_01HQ3KDV5W6X",
    "timestamp": "2026-02-17T14:30:00.123Z"
  }
}
```

---

### 5.4 Options

#### GET /stocks/:symbol/options/chain

Retrieve the options chain for a stock. **Requires Pro tier or above.**

**Request:**

```
GET /v1/stocks/AAPL/options/chain?expiration=2026-03-21&type=call
Authorization: Bearer eyJhbGciOiJSUzI1NiIsInR5cCI6IkpXVCJ9...
```

| Parameter | Type | Default | Options |
|-----------|------|---------|---------|
| `expiration` | string | nearest | ISO 8601 date |
| `type` | string | `all` | `call`, `put`, `all` |
| `min_strike` | number | null | Filter by minimum strike |
| `max_strike` | number | null | Filter by maximum strike |
| `min_volume` | integer | null | Filter by minimum volume |
| `moneyness` | string | null | `itm`, `atm`, `otm` |

**Response (200 OK):**

```json
{
  "data": {
    "symbol": "AAPL",
    "underlying_price": 224.87,
    "expirations": ["2026-02-21", "2026-02-28", "2026-03-07", "2026-03-21", "2026-04-17", "2026-06-19"],
    "selected_expiration": "2026-03-21",
    "days_to_expiration": 32,
    "chain": [
      {
        "contract_symbol": "AAPL260321C00220000",
        "type": "call",
        "strike": 220.00,
        "expiration": "2026-03-21",
        "last_price": 9.85,
        "bid": 9.75,
        "ask": 9.95,
        "change": 1.20,
        "change_percent": 13.87,
        "volume": 12450,
        "open_interest": 34210,
        "implied_volatility": 0.2834,
        "greeks": {
          "delta": 0.6234,
          "gamma": 0.0187,
          "theta": -0.0945,
          "vega": 0.3412,
          "rho": 0.0523
        },
        "in_the_money": true
      },
      {
        "contract_symbol": "AAPL260321C00225000",
        "type": "call",
        "strike": 225.00,
        "expiration": "2026-03-21",
        "last_price": 7.10,
        "bid": 7.00,
        "ask": 7.20,
        "change": 0.95,
        "change_percent": 15.45,
        "volume": 18920,
        "open_interest": 42150,
        "implied_volatility": 0.2756,
        "greeks": {
          "delta": 0.4912,
          "gamma": 0.0210,
          "theta": -0.1023,
          "vega": 0.3567,
          "rho": 0.0412
        },
        "in_the_money": false
      }
    ]
  },
  "meta": {
    "request_id": "req_01HQ3KEW6X7Y",
    "timestamp": "2026-02-17T14:30:00.123Z"
  }
}
```

---

#### GET /stocks/:symbol/options/unusual

Detect unusual options activity. **Requires Pro tier or above.**

**Request:**

```
GET /v1/stocks/AAPL/options/unusual?min_volume_oi_ratio=3.0&min_premium=100000
Authorization: Bearer eyJhbGciOiJSUzI1NiIsInR5cCI6IkpXVCJ9...
```

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `min_volume_oi_ratio` | number | 2.0 | Minimum volume/open interest ratio |
| `min_premium` | integer | 50000 | Minimum total premium (USD) |
| `type` | string | `all` | `call`, `put`, `all` |
| `sentiment` | string | null | `bullish`, `bearish` |

**Response (200 OK):**

```json
{
  "data": {
    "symbol": "AAPL",
    "unusual_activity": [
      {
        "contract_symbol": "AAPL260321C00240000",
        "type": "call",
        "strike": 240.00,
        "expiration": "2026-03-21",
        "volume": 15420,
        "open_interest": 3210,
        "volume_oi_ratio": 4.8,
        "total_premium": 1234500,
        "avg_price": 0.80,
        "implied_volatility": 0.3245,
        "sentiment": "bullish",
        "trade_details": {
          "largest_trade_size": 5000,
          "largest_trade_price": 0.82,
          "exchange": "CBOE",
          "trade_condition": "sweep"
        },
        "ai_analysis": "Large sweep order for OTM calls ahead of earnings. Historically, similar patterns in AAPL preceded a 5%+ move within 2 weeks 62% of the time.",
        "detected_at": "2026-02-17T14:15:00.000Z"
      }
    ]
  },
  "meta": {
    "request_id": "req_01HQ3KFX7Y8Z",
    "timestamp": "2026-02-17T14:30:00.123Z"
  }
}
```

---

### 5.5 AI

#### POST /ai/analyze

Request an AI analysis of a stock. **Requires Starter tier or above.**

**Request:**

```json
POST /v1/ai/analyze
Authorization: Bearer eyJhbGciOiJSUzI1NiIsInR5cCI6IkpXVCJ9...
Content-Type: application/json

{
  "symbol": "AAPL",
  "analysis_type": "comprehensive",
  "focus_areas": ["earnings", "valuation", "technical"],
  "time_horizon": "medium_term"
}
```

| Field | Type | Required | Options |
|-------|------|----------|---------|
| `symbol` | string | Yes | Valid ticker symbol |
| `analysis_type` | string | No | `quick` (default), `comprehensive`, `earnings`, `technical` |
| `focus_areas` | array | No | `earnings`, `valuation`, `technical`, `sentiment`, `macro`, `insider`, `options` |
| `time_horizon` | string | No | `short_term` (1-4 weeks), `medium_term` (1-6 months, default), `long_term` (6+ months) |

**Response (200 OK):**

```json
{
  "data": {
    "analysis_id": "ana_01HQ3KGY8Z9A",
    "symbol": "AAPL",
    "analysis_type": "comprehensive",
    "model_used": "claude-4.5-sonnet",
    "stoa_score": {
      "overall": 74,
      "breakdown": {
        "fundamental_value": 78,
        "technical_momentum": 68,
        "earnings_quality": 82,
        "analyst_consensus": 71,
        "news_sentiment": 72,
        "insider_activity": 65,
        "options_flow": 70,
        "macro_sensitivity": 62
      }
    },
    "summary": "Apple continues to demonstrate strong fundamentals with improving services revenue margins. The stock trades at a premium to the broader market but is supported by consistent earnings beats and robust free cash flow generation. Technical setup is constructive with price above all major moving averages, though RSI approaching overbought territory suggests near-term consolidation is possible.",
    "key_points": [
      {
        "category": "bullish",
        "point": "Services revenue grew 18% YoY, now representing 25% of total revenue with 72% gross margins",
        "confidence": 0.92,
        "source": "FY2025 10-K filing"
      },
      {
        "category": "bullish",
        "point": "iPhone 17 cycle expected to drive upgrade supercycle based on AI features",
        "confidence": 0.68,
        "source": "Analyst consensus, supply chain reports"
      },
      {
        "category": "bearish",
        "point": "China revenue declined 4% amid increasing domestic competition from Huawei",
        "confidence": 0.85,
        "source": "Q4 2025 earnings call transcript"
      },
      {
        "category": "neutral",
        "point": "Valuation at 32.5x trailing PE is at the high end of 5-year range (24x-35x)",
        "confidence": 0.95,
        "source": "Financial data"
      }
    ],
    "risks": [
      "Regulatory risk: EU DMA and US antitrust scrutiny on App Store practices",
      "Concentration risk: iPhone still represents 52% of revenue",
      "Macro risk: Consumer spending slowdown would disproportionately impact hardware sales"
    ],
    "catalysts": [
      "iPhone 17 launch (September 2026) with enhanced AI capabilities",
      "Potential Apple Car announcement (rumored H2 2026)",
      "Services revenue inflection as Apple Intelligence drives subscription growth"
    ],
    "comparable_analysis": {
      "peers": ["MSFT", "GOOGL", "META", "AMZN"],
      "pe_percentile": 72,
      "ps_percentile": 85,
      "growth_percentile": 45
    },
    "disclaimer": "This is AI-generated analysis, not investment advice. Always do your own research before making investment decisions.",
    "created_at": "2026-02-17T14:30:05.456Z",
    "tokens_used": 4521
  },
  "meta": {
    "request_id": "req_01HQ3KGY8Z9A",
    "timestamp": "2026-02-17T14:30:05.456Z"
  }
}
```

---

#### POST /ai/chat

Have a conversational exchange with the AI about stocks and markets. **Requires Starter tier or above.**

**Request:**

```json
POST /v1/ai/chat
Authorization: Bearer eyJhbGciOiJSUzI1NiIsInR5cCI6IkpXVCJ9...
Content-Type: application/json

{
  "message": "How would rising interest rates affect my portfolio if I hold AAPL, MSFT, and TLT?",
  "conversation_id": "conv_01HQ3KHZ9A0B",
  "context": {
    "portfolio_id": "pf_01HQ3KIZ0B1C"
  }
}
```

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `message` | string | Yes | User's question or message (max 2000 chars) |
| `conversation_id` | string | No | Continue existing conversation (omit for new) |
| `context` | object | No | Optional context (portfolio, watchlist, symbol) |
| `stream` | boolean | No | Enable streaming response via SSE (default: false) |

**Response (200 OK):**

```json
{
  "data": {
    "conversation_id": "conv_01HQ3KHZ9A0B",
    "message_id": "msg_01HQ3KJA1C2D",
    "response": "Based on your portfolio composition, here is how rising interest rates would likely impact each position:\n\n**AAPL (Apple):** Moderate negative impact. As a growth stock with a 32.5x PE ratio, Apple's valuation is sensitive to rate increases. Historically, a 50bps rate hike has corresponded to a 3-5% decline in AAPL over the following month. However, Apple's $67B cash position and strong free cash flow provide a buffer.\n\n**MSFT (Microsoft):** Similar moderate negative impact. Cloud growth (Azure +29% YoY) provides earnings stability, but the 34x PE multiple is rate-sensitive. Microsoft's enterprise revenue base is less cyclical than consumer-facing companies.\n\n**TLT (20+ Year Treasury Bond ETF):** Significant negative impact. TLT has a duration of approximately 17 years, meaning a 100bps rate increase would result in roughly a 17% price decline. This is the most rate-sensitive position in your portfolio.\n\n**Portfolio-level assessment:** Your portfolio has above-average interest rate sensitivity due to TLT. A 50bps rate increase could result in an estimated 4-6% portfolio drawdown. Consider whether TLT aligns with your current macro view.",
    "sources": [
      {"type": "financial_data", "description": "AAPL, MSFT financial ratios"},
      {"type": "etf_data", "description": "TLT duration and yield data"},
      {"type": "historical", "description": "Rate sensitivity analysis (2022-2025 hiking cycle)"}
    ],
    "suggested_follow_ups": [
      "What would be a good hedge against rising rates?",
      "Should I reduce my TLT position?",
      "How does my portfolio compare to the S&P 500 in terms of rate sensitivity?"
    ],
    "disclaimer": "This is AI-generated analysis, not investment advice. Always do your own research.",
    "created_at": "2026-02-17T14:30:08.789Z"
  },
  "meta": {
    "request_id": "req_01HQ3KJA1C2D",
    "timestamp": "2026-02-17T14:30:08.789Z"
  }
}
```

When `stream: true`, the response is delivered via Server-Sent Events (SSE):

```
event: message_start
data: {"message_id":"msg_01HQ3KJA1C2D","conversation_id":"conv_01HQ3KHZ9A0B"}

event: content_delta
data: {"text":"Based on your portfolio composition, here is how "}

event: content_delta
data: {"text":"rising interest rates would likely impact each position:\n\n"}

...

event: message_end
data: {"tokens_used":1823}
```

---

#### GET /ai/digest

Retrieve the AI-generated daily digest. **Available to all tiers.**

**Request:**

```
GET /v1/ai/digest?date=2026-02-17
Authorization: Bearer eyJhbGciOiJSUzI1NiIsInR5cCI6IkpXVCJ9...
```

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `date` | string | today | ISO 8601 date |

**Response (200 OK):**

```json
{
  "data": {
    "date": "2026-02-17",
    "generated_at": "2026-02-17T11:00:00.000Z",
    "market_summary": {
      "headline": "Markets rally on strong retail sales data; tech leads gains",
      "body": "U.S. equities advanced broadly on Monday as retail sales data exceeded expectations, suggesting consumer resilience despite elevated rates. The S&P 500 gained 1.2%, led by technology (+1.8%) and consumer discretionary (+1.5%). Bond yields rose modestly with the 10-year Treasury at 4.35%.",
      "key_indices": {
        "sp500": {"value": 5892.34, "change_percent": 1.21},
        "nasdaq": {"value": 18945.67, "change_percent": 1.54},
        "dow": {"value": 42567.89, "change_percent": 0.87},
        "vix": {"value": 15.23, "change_percent": -8.45}
      }
    },
    "portfolio_impact": [
      {
        "symbol": "AAPL",
        "event": "Supplier TSMC reported record January revenue, positive for iPhone demand outlook",
        "impact": "positive",
        "severity": "low"
      },
      {
        "symbol": "MSFT",
        "event": "Azure AI revenue growth accelerated per channel partner checks",
        "impact": "positive",
        "severity": "medium"
      }
    ],
    "earnings_today": [
      {
        "symbol": "HD",
        "name": "Home Depot",
        "time": "before_market",
        "eps_estimate": 3.02,
        "revenue_estimate": 34500000000
      }
    ],
    "economic_events": [
      {
        "time": "08:30",
        "event": "Retail Sales (January)",
        "actual": "0.8%",
        "forecast": "0.5%",
        "previous": "0.4%",
        "impact": "high"
      }
    ],
    "todays_focus": "Retail sales beat supports the soft-landing narrative. Watch for Fed speakers this week -- any pushback on rate cut expectations could reverse today's gains.",
    "tier_locked_preview": {
      "available_in": "starter",
      "preview": "3 AI-scored news articles affecting your watchlist are available with Starter..."
    }
  },
  "meta": {
    "request_id": "req_01HQ3KKB2D3E",
    "timestamp": "2026-02-17T14:30:00.123Z"
  }
}
```

---

### 5.6 News

#### GET /news

Retrieve news articles with AI sentiment scoring.

**Request:**

```
GET /v1/news?symbols=AAPL,MSFT&limit=20&min_score=0.6
Authorization: Bearer eyJhbGciOiJSUzI1NiIsInR5cCI6IkpXVCJ9...
```

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `symbols` | string | null | Comma-separated ticker symbols |
| `sector` | string | null | Filter by sector |
| `category` | string | null | `earnings`, `analyst`, `insider`, `macro`, `general` |
| `min_score` | number | null | Minimum AI relevance score (0-1) |
| `sentiment` | string | null | `positive`, `negative`, `neutral` |
| `from` | string | null | ISO 8601 datetime |
| `to` | string | null | ISO 8601 datetime |
| `limit` | integer | 20 | Max 100 |
| `cursor` | string | null | Pagination cursor |

**Response (200 OK):**

```json
{
  "data": [
    {
      "id": "news_01HQ3KLC3E4F",
      "title": "Apple's AI Push Could Drive Services Revenue to $100B by 2027",
      "source": "Bloomberg",
      "url": "https://bloomberg.com/...",
      "published_at": "2026-02-17T13:45:00.000Z",
      "symbols": ["AAPL"],
      "category": "analyst",
      "ai_analysis": {
        "relevance_score": 0.89,
        "sentiment": "positive",
        "sentiment_score": 0.72,
        "summary": "Bloomberg analysis projects Apple Intelligence features will drive App Store and iCloud subscription growth, potentially pushing services segment to $100B annual revenue by fiscal 2027.",
        "key_entities": ["Apple Intelligence", "Services Revenue", "App Store"],
        "impact_assessment": "Medium-term positive for AAPL valuation; services growth reduces hardware dependency narrative"
      }
    }
  ],
  "pagination": {
    "has_more": true,
    "next_cursor": "eyJpZCI6MTIzNjV9"
  },
  "meta": {
    "request_id": "req_01HQ3KLC3E4F",
    "timestamp": "2026-02-17T14:30:00.123Z"
  }
}
```

---

#### GET /news/:symbol

Shorthand for `GET /news?symbols=:symbol`. Returns news filtered to a specific symbol.

---

### 5.7 Watchlists

#### GET /watchlists

List all watchlists for the authenticated user.

**Response (200 OK):**

```json
{
  "data": [
    {
      "id": "wl_01HQ3KMD4F5G",
      "name": "Tech Watchlist",
      "symbols": ["AAPL", "MSFT", "GOOGL", "NVDA", "META"],
      "symbol_count": 5,
      "created_at": "2026-01-15T10:00:00.000Z",
      "updated_at": "2026-02-10T14:20:00.000Z"
    },
    {
      "id": "wl_01HQ3KNE5G6H",
      "name": "Dividend Portfolio",
      "symbols": ["JNJ", "PG", "KO", "PEP", "VZ"],
      "symbol_count": 5,
      "created_at": "2026-01-20T08:30:00.000Z",
      "updated_at": "2026-02-05T16:45:00.000Z"
    }
  ],
  "meta": {
    "request_id": "req_01HQ3KMD4F5G",
    "timestamp": "2026-02-17T14:30:00.123Z"
  }
}
```

---

#### POST /watchlists

Create a new watchlist.

**Request:**

```json
POST /v1/watchlists
Authorization: Bearer eyJhbGciOiJSUzI1NiIsInR5cCI6IkpXVCJ9...
Content-Type: application/json

{
  "name": "Energy Sector",
  "symbols": ["XOM", "CVX", "COP", "SLB"]
}
```

**Response (201 Created):**

```json
{
  "data": {
    "id": "wl_01HQ3KOF6H7I",
    "name": "Energy Sector",
    "symbols": ["XOM", "CVX", "COP", "SLB"],
    "symbol_count": 4,
    "created_at": "2026-02-17T14:30:00.123Z",
    "updated_at": "2026-02-17T14:30:00.123Z"
  },
  "meta": {
    "request_id": "req_01HQ3KOF6H7I",
    "timestamp": "2026-02-17T14:30:00.123Z"
  }
}
```

---

#### PUT /watchlists/:id

Update a watchlist (name and/or symbols).

**Request:**

```json
PUT /v1/watchlists/wl_01HQ3KOF6H7I
Authorization: Bearer eyJhbGciOiJSUzI1NiIsInR5cCI6IkpXVCJ9...
Content-Type: application/json

{
  "name": "Energy & Utilities",
  "symbols": ["XOM", "CVX", "COP", "SLB", "NEE", "DUK"]
}
```

**Response (200 OK):**

Returns the updated watchlist object.

---

#### DELETE /watchlists/:id

Delete a watchlist.

**Request:**

```
DELETE /v1/watchlists/wl_01HQ3KOF6H7I
Authorization: Bearer eyJhbGciOiJSUzI1NiIsInR5cCI6IkpXVCJ9...
```

**Response (204 No Content):**

No response body.

---

### 5.8 Portfolios

#### GET /portfolios

List all portfolios for the authenticated user.

**Response (200 OK):**

```json
{
  "data": [
    {
      "id": "pf_01HQ3KPG7I8J",
      "name": "Main Portfolio",
      "total_value": 87543.21,
      "total_cost": 72100.00,
      "total_gain": 15443.21,
      "total_gain_percent": 21.42,
      "day_change": 1234.56,
      "day_change_percent": 1.43,
      "holdings_count": 12,
      "created_at": "2025-11-01T12:00:00.000Z",
      "updated_at": "2026-02-17T14:30:00.000Z"
    }
  ],
  "meta": {
    "request_id": "req_01HQ3KPG7I8J",
    "timestamp": "2026-02-17T14:30:00.123Z"
  }
}
```

---

#### POST /portfolios

Create a new portfolio.

**Request:**

```json
POST /v1/portfolios
Authorization: Bearer eyJhbGciOiJSUzI1NiIsInR5cCI6IkpXVCJ9...
Content-Type: application/json

{
  "name": "Retirement Account",
  "currency": "USD"
}
```

**Response (201 Created):**

Returns the created portfolio object.

---

#### POST /portfolios/:id/holdings

Add a holding to a portfolio.

**Request:**

```json
POST /v1/portfolios/pf_01HQ3KPG7I8J/holdings
Authorization: Bearer eyJhbGciOiJSUzI1NiIsInR5cCI6IkpXVCJ9...
Content-Type: application/json

{
  "symbol": "AAPL",
  "shares": 50,
  "cost_basis": 175.50,
  "acquired_date": "2025-06-15"
}
```

**Response (201 Created):**

```json
{
  "data": {
    "id": "hold_01HQ3KQH8J9K",
    "portfolio_id": "pf_01HQ3KPG7I8J",
    "symbol": "AAPL",
    "name": "Apple Inc.",
    "shares": 50,
    "cost_basis": 175.50,
    "total_cost": 8775.00,
    "current_price": 224.87,
    "market_value": 11243.50,
    "gain": 2468.50,
    "gain_percent": 28.13,
    "day_change": 171.00,
    "day_change_percent": 1.54,
    "weight": 12.84,
    "acquired_date": "2025-06-15",
    "created_at": "2026-02-17T14:30:00.123Z"
  },
  "meta": {
    "request_id": "req_01HQ3KQH8J9K",
    "timestamp": "2026-02-17T14:30:00.123Z"
  }
}
```

---

#### GET /portfolios/:id/performance

Retrieve portfolio performance metrics.

**Request:**

```
GET /v1/portfolios/pf_01HQ3KPG7I8J/performance?period=1y
Authorization: Bearer eyJhbGciOiJSUzI1NiIsInR5cCI6IkpXVCJ9...
```

| Parameter | Type | Default | Options |
|-----------|------|---------|---------|
| `period` | string | `1y` | `1d`, `1w`, `1mo`, `3mo`, `6mo`, `ytd`, `1y`, `all` |
| `benchmark` | string | `SPY` | Any valid ticker symbol |

**Response (200 OK):**

```json
{
  "data": {
    "portfolio_id": "pf_01HQ3KPG7I8J",
    "period": "1y",
    "performance": {
      "total_return": 21.42,
      "time_weighted_return": 20.87,
      "money_weighted_return": 22.15,
      "annualized_return": 20.87,
      "sharpe_ratio": 1.45,
      "sortino_ratio": 2.12,
      "max_drawdown": -8.34,
      "volatility": 14.56,
      "beta": 1.12,
      "alpha": 3.21
    },
    "benchmark": {
      "symbol": "SPY",
      "total_return": 18.45,
      "annualized_return": 18.45,
      "sharpe_ratio": 1.21
    },
    "allocation": {
      "by_sector": [
        {"sector": "Technology", "weight": 45.2, "value": 39563.21},
        {"sector": "Healthcare", "weight": 22.1, "value": 19347.05},
        {"sector": "Consumer Discretionary", "weight": 15.4, "value": 13481.66},
        {"sector": "Energy", "weight": 10.3, "value": 9016.95},
        {"sector": "Cash", "weight": 7.0, "value": 6128.02}
      ]
    },
    "daily_returns": [
      {"date": "2025-02-17", "portfolio_return": 0.012, "benchmark_return": 0.009},
      {"date": "2025-02-18", "portfolio_return": -0.005, "benchmark_return": -0.003}
    ]
  },
  "meta": {
    "request_id": "req_01HQ3KRI9K0L",
    "timestamp": "2026-02-17T14:30:00.123Z"
  }
}
```

---

### 5.9 Alerts

#### GET /alerts

List all active alerts for the authenticated user.

**Response (200 OK):**

```json
{
  "data": [
    {
      "id": "alert_01HQ3KSJ0L1M",
      "symbol": "AAPL",
      "type": "price_above",
      "condition": {
        "operator": ">=",
        "value": 230.00
      },
      "status": "active",
      "delivery": ["push", "email"],
      "created_at": "2026-02-10T10:00:00.000Z",
      "triggered_at": null,
      "trigger_count": 0,
      "repeat": false
    },
    {
      "id": "alert_01HQ3KTK1M2N",
      "symbol": "TSLA",
      "type": "volume_spike",
      "condition": {
        "operator": ">=",
        "multiplier": 2.0,
        "baseline": "avg_20d"
      },
      "status": "active",
      "delivery": ["push"],
      "created_at": "2026-02-12T15:30:00.000Z",
      "triggered_at": "2026-02-15T14:23:00.000Z",
      "trigger_count": 1,
      "repeat": true
    }
  ],
  "meta": {
    "request_id": "req_01HQ3KSJ0L1M",
    "timestamp": "2026-02-17T14:30:00.123Z"
  }
}
```

---

#### POST /alerts

Create a new alert.

**Request:**

```json
POST /v1/alerts
Authorization: Bearer eyJhbGciOiJSUzI1NiIsInR5cCI6IkpXVCJ9...
Content-Type: application/json

{
  "symbol": "NVDA",
  "type": "price_below",
  "condition": {
    "operator": "<=",
    "value": 700.00
  },
  "delivery": ["push", "email"],
  "repeat": false,
  "note": "Buy zone for NVDA"
}
```

**Alert types:**

| Type | Description | Required Condition Fields | Tier |
|------|-------------|---------------------------|------|
| `price_above` | Price rises above threshold | `operator`, `value` | Free (3 max) |
| `price_below` | Price falls below threshold | `operator`, `value` | Free (3 max) |
| `percent_change` | Price changes by percentage | `operator`, `value`, `period` | Starter |
| `volume_spike` | Volume exceeds baseline | `multiplier`, `baseline` | Starter |
| `ai_signal` | AI detects significant change | `signal_type`, `min_score` | Pro |
| `earnings_event` | Earnings reported for symbol | (none) | Pro |
| `insider_activity` | Insider transaction detected | `min_value`, `transaction_type` | Elite |
| `custom_expression` | Custom expression evaluates true | `expression` | Elite |

**Custom expression example (Elite tier):**

```json
{
  "symbol": "AAPL",
  "type": "custom_expression",
  "condition": {
    "expression": "RSI(14) > 70 AND MACD_HIST < 0 AND VOLUME > AVG_VOLUME(20) * 1.5"
  },
  "delivery": ["push", "email", "webhook"],
  "webhook_url": "https://my-trading-bot.example.com/alerts",
  "repeat": true
}
```

**Response (201 Created):**

Returns the created alert object.

---

#### PUT /alerts/:id

Update an existing alert.

---

#### DELETE /alerts/:id

Delete an alert.

**Response (204 No Content).**

---

### 5.10 Search

#### GET /search

Search across tickers, companies, news, and filings.

**Request:**

```
GET /v1/search?q=apple+AI&type=all&limit=10
Authorization: Bearer eyJhbGciOiJSUzI1NiIsInR5cCI6IkpXVCJ9...
```

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `q` | string | required | Search query (min 1 character) |
| `type` | string | `all` | `ticker`, `company`, `news`, `filing`, `all` |
| `limit` | integer | 10 | Max 50 per type |
| `sector` | string | null | Filter by sector |
| `market_cap_min` | number | null | Minimum market cap (USD) |
| `market_cap_max` | number | null | Maximum market cap (USD) |

**Response (200 OK):**

```json
{
  "data": {
    "query": "apple AI",
    "results": {
      "tickers": [
        {
          "symbol": "AAPL",
          "name": "Apple Inc.",
          "exchange": "NASDAQ",
          "sector": "Technology",
          "market_cap": 3420000000000,
          "match_score": 0.98
        }
      ],
      "news": [
        {
          "id": "news_01HQ3KUL2N3O",
          "title": "Apple's AI Push Could Drive Services Revenue to $100B by 2027",
          "source": "Bloomberg",
          "published_at": "2026-02-17T13:45:00.000Z",
          "match_score": 0.87
        }
      ],
      "filings": [
        {
          "id": "filing_01HQ3KVM3O4P",
          "symbol": "AAPL",
          "type": "10-K",
          "title": "Apple Inc. Annual Report FY2025",
          "filed_date": "2025-10-31",
          "match_score": 0.72
        }
      ]
    },
    "total_results": {
      "tickers": 1,
      "news": 47,
      "filings": 12
    }
  },
  "meta": {
    "request_id": "req_01HQ3KUL2N3O",
    "timestamp": "2026-02-17T14:30:00.023Z",
    "search_time_ms": 8
  }
}
```

---

### 5.11 Economic Calendar

#### GET /calendar/economic

Retrieve upcoming and past economic events.

**Request:**

```
GET /v1/calendar/economic?from=2026-02-17&to=2026-02-21&importance=high
Authorization: Bearer eyJhbGciOiJSUzI1NiIsInR5cCI6IkpXVCJ9...
```

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `from` | string | today | ISO 8601 date |
| `to` | string | from + 7 days | ISO 8601 date |
| `importance` | string | `all` | `low`, `medium`, `high`, `all` |
| `country` | string | `US` | ISO 3166-1 alpha-2 |

**Response (200 OK):**

```json
{
  "data": [
    {
      "id": "econ_01HQ3KWN4P5Q",
      "date": "2026-02-18",
      "time": "08:30",
      "timezone": "America/New_York",
      "event": "Producer Price Index (January)",
      "country": "US",
      "importance": "high",
      "actual": null,
      "forecast": "0.3%",
      "previous": "0.2%",
      "unit": "percent_mom",
      "description": "Measures the average change in selling prices received by domestic producers for their output.",
      "impact_sectors": ["Materials", "Industrials", "Consumer Staples"],
      "related_symbols": ["GLD", "TLT", "DBA"]
    },
    {
      "id": "econ_01HQ3KXO5Q6R",
      "date": "2026-02-19",
      "time": "14:00",
      "timezone": "America/New_York",
      "event": "FOMC Meeting Minutes",
      "country": "US",
      "importance": "high",
      "actual": null,
      "forecast": null,
      "previous": null,
      "unit": "text",
      "description": "Minutes from the January 28-29 FOMC meeting, detailing the committee's discussion on monetary policy.",
      "impact_sectors": ["Financials", "Real Estate", "Utilities"],
      "related_symbols": ["TLT", "IEF", "XLF", "XLRE"]
    }
  ],
  "meta": {
    "request_id": "req_01HQ3KWN4P5Q",
    "timestamp": "2026-02-17T14:30:00.123Z"
  }
}
```

---

#### GET /calendar/earnings

Retrieve the earnings calendar.

**Request:**

```
GET /v1/calendar/earnings?from=2026-02-17&to=2026-02-21&symbols=AAPL,MSFT,NVDA
Authorization: Bearer eyJhbGciOiJSUzI1NiIsInR5cCI6IkpXVCJ9...
```

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `from` | string | today | ISO 8601 date |
| `to` | string | from + 7 days | ISO 8601 date |
| `symbols` | string | null | Filter to specific symbols (comma-separated) |
| `market_cap_min` | number | null | Minimum market cap filter |

**Response (200 OK):**

```json
{
  "data": [
    {
      "symbol": "HD",
      "name": "Home Depot Inc.",
      "date": "2026-02-17",
      "time": "before_market",
      "fiscal_quarter": "Q4 2025",
      "eps_estimate": 3.02,
      "eps_actual": null,
      "revenue_estimate": 34500000000,
      "revenue_actual": null,
      "status": "upcoming",
      "surprise_history": {
        "last_4_eps_surprises": [0.05, 0.12, -0.02, 0.08],
        "avg_surprise_percent": 1.8
      }
    },
    {
      "symbol": "WMT",
      "name": "Walmart Inc.",
      "date": "2026-02-18",
      "time": "before_market",
      "fiscal_quarter": "Q4 2026",
      "eps_estimate": 1.63,
      "eps_actual": null,
      "revenue_estimate": 176200000000,
      "revenue_actual": null,
      "status": "upcoming",
      "surprise_history": {
        "last_4_eps_surprises": [0.03, 0.07, 0.01, 0.05],
        "avg_surprise_percent": 2.1
      }
    }
  ],
  "meta": {
    "request_id": "req_01HQ3KYP6R7S",
    "timestamp": "2026-02-17T14:30:00.123Z"
  }
}
```

---

## 6. WebSocket API

### 6.1 Connection

**Endpoint:**

```
wss://api.stoa.ai/v1/ws
```

**Authentication:**

WebSocket connections require a valid access token passed as a query parameter:

```
wss://api.stoa.ai/v1/ws?token=eyJhbGciOiJSUzI1NiIsInR5cCI6IkpXVCJ9...
```

Or via the first message after connection:

```json
{
  "action": "authenticate",
  "token": "eyJhbGciOiJSUzI1NiIsInR5cCI6IkpXVCJ9..."
}
```

**Connection limits per tier:**
- Free: 0 (WebSocket not available)
- Starter: 1 concurrent connection
- Pro: 3 concurrent connections
- Elite: 10 concurrent connections

### 6.2 Message Format

All WebSocket messages use JSON format:

**Client -> Server (Control Messages):**

```json
{
  "action": "subscribe" | "unsubscribe" | "authenticate" | "ping",
  "channels": ["channel:param"],
  "request_id": "optional_client_request_id"
}
```

**Server -> Client (Data Messages):**

```json
{
  "type": "quote" | "trade" | "news" | "alert" | "ai_signal" | "system",
  "channel": "quote:AAPL",
  "data": { ... },
  "timestamp": "2026-02-17T14:30:00.123Z",
  "sequence": 12345
}
```

### 6.3 Channel Types

| Channel | Format | Description | Tier |
|---------|--------|-------------|------|
| `quote:{symbol}` | `quote:AAPL` | Real-time quote updates | Starter+ |
| `trade:{symbol}` | `trade:AAPL` | Individual trade prints | Pro+ |
| `news:{symbol}` | `news:AAPL` | News articles for symbol | Starter+ |
| `news:market` | `news:market` | All market news | Starter+ |
| `alert:user` | `alert:user` | User's triggered alerts | Starter+ |
| `ai:{symbol}` | `ai:AAPL` | AI signal updates | Pro+ |
| `options:{symbol}` | `options:AAPL` | Unusual options activity | Pro+ |
| `darkpool:{symbol}` | `darkpool:AAPL` | Dark pool prints | Elite |
| `insider:{symbol}` | `insider:AAPL` | Insider transactions | Elite |

### 6.4 Subscription Management

**Subscribe to channels:**

```json
{
  "action": "subscribe",
  "channels": ["quote:AAPL", "quote:MSFT", "news:AAPL", "alert:user"],
  "request_id": "sub_001"
}
```

**Server acknowledgment:**

```json
{
  "type": "system",
  "channel": "system",
  "data": {
    "action": "subscribed",
    "channels": ["quote:AAPL", "quote:MSFT", "news:AAPL", "alert:user"],
    "request_id": "sub_001"
  },
  "timestamp": "2026-02-17T14:30:00.123Z"
}
```

**Unsubscribe:**

```json
{
  "action": "unsubscribe",
  "channels": ["quote:MSFT"],
  "request_id": "unsub_001"
}
```

**Subscription limits:**
- Starter: 20 channels
- Pro: 100 channels
- Elite: 500 channels

### 6.5 Data Message Examples

**Quote Update:**

```json
{
  "type": "quote",
  "channel": "quote:AAPL",
  "data": {
    "symbol": "AAPL",
    "price": 224.92,
    "change": 3.47,
    "change_percent": 1.57,
    "bid": 224.90,
    "bid_size": 400,
    "ask": 224.93,
    "ask_size": 200,
    "volume": 38520000,
    "vwap": 223.15
  },
  "timestamp": "2026-02-17T19:30:01.234Z",
  "sequence": 89012345
}
```

**Trade Print:**

```json
{
  "type": "trade",
  "channel": "trade:AAPL",
  "data": {
    "symbol": "AAPL",
    "price": 224.91,
    "size": 100,
    "exchange": "XNAS",
    "conditions": ["@", "F"],
    "tape": "C"
  },
  "timestamp": "2026-02-17T19:30:01.456Z",
  "sequence": 89012346
}
```

**News Alert:**

```json
{
  "type": "news",
  "channel": "news:AAPL",
  "data": {
    "id": "news_01HQ3KZQ7S8T",
    "title": "Apple Announces New AI Partnership with OpenAI",
    "source": "Reuters",
    "published_at": "2026-02-17T19:28:00.000Z",
    "symbols": ["AAPL"],
    "sentiment": "positive",
    "sentiment_score": 0.78,
    "relevance_score": 0.95,
    "summary": "Apple and OpenAI extend their partnership to integrate advanced reasoning capabilities into Siri and developer tools."
  },
  "timestamp": "2026-02-17T19:28:05.000Z",
  "sequence": 89012347
}
```

**Alert Triggered:**

```json
{
  "type": "alert",
  "channel": "alert:user",
  "data": {
    "alert_id": "alert_01HQ3KSJ0L1M",
    "symbol": "AAPL",
    "alert_type": "price_above",
    "message": "AAPL has reached $230.00 (your target: $230.00)",
    "current_price": 230.05,
    "trigger_value": 230.00,
    "note": "Consider taking partial profits"
  },
  "timestamp": "2026-02-17T19:45:00.000Z",
  "sequence": 89012400
}
```

**AI Signal:**

```json
{
  "type": "ai_signal",
  "channel": "ai:AAPL",
  "data": {
    "symbol": "AAPL",
    "signal_type": "sentiment_shift",
    "severity": "medium",
    "title": "News sentiment shifted negative for AAPL",
    "summary": "AI detected a significant shift in news sentiment over the past 2 hours. 8 of 12 recent articles carry negative sentiment, primarily driven by reports of supply chain delays in Asia.",
    "previous_sentiment": 0.65,
    "current_sentiment": 0.32,
    "related_news_count": 12,
    "stoa_score_change": -4
  },
  "timestamp": "2026-02-17T19:50:00.000Z",
  "sequence": 89012450
}
```

### 6.6 Heartbeat / Keep-Alive

The server sends a ping frame every 30 seconds. Clients must respond with a pong frame within 10 seconds or the connection will be terminated.

Alternatively, clients can send application-level pings:

```json
{
  "action": "ping",
  "timestamp": 1708199400123
}
```

**Server response:**

```json
{
  "type": "system",
  "channel": "system",
  "data": {
    "action": "pong",
    "client_timestamp": 1708199400123,
    "server_timestamp": 1708199400125
  },
  "timestamp": "2026-02-17T19:30:00.125Z"
}
```

### 6.7 Error Messages

```json
{
  "type": "system",
  "channel": "system",
  "data": {
    "action": "error",
    "code": "CHANNEL_LIMIT_EXCEEDED",
    "message": "You have reached the maximum of 20 channel subscriptions for the Starter tier. Upgrade to Pro for up to 100 channels.",
    "request_id": "sub_002"
  },
  "timestamp": "2026-02-17T19:30:00.123Z"
}
```

**Error codes:**

| Code | Description |
|------|-------------|
| `AUTH_REQUIRED` | Connection not authenticated |
| `AUTH_EXPIRED` | Token expired, re-authenticate required |
| `CHANNEL_LIMIT_EXCEEDED` | Max subscriptions for tier reached |
| `TIER_RESTRICTED` | Channel requires higher tier |
| `INVALID_CHANNEL` | Channel format invalid |
| `RATE_LIMITED` | Too many subscribe/unsubscribe requests |
| `CONNECTION_LIMIT` | Max concurrent connections for tier |
| `INTERNAL_ERROR` | Server-side error |

### 6.8 Reconnection Strategy

Clients should implement exponential backoff reconnection:

1. Wait 1 second, attempt reconnect
2. Wait 2 seconds, attempt reconnect
3. Wait 4 seconds, attempt reconnect
4. Wait 8 seconds, attempt reconnect
5. Continue doubling up to a maximum of 60 seconds
6. After 10 failed attempts, stop and notify the user

On successful reconnection, clients should re-authenticate and re-subscribe to all previously active channels. The `sequence` number can be used to detect missed messages -- clients can request a snapshot of the latest data for each channel after reconnecting.

---

## 7. Error Handling

### 7.1 HTTP Status Codes

| Code | Meaning | When Used |
|------|---------|-----------|
| `200` | OK | Successful GET, PUT, PATCH |
| `201` | Created | Successful POST that creates a resource |
| `204` | No Content | Successful DELETE |
| `400` | Bad Request | Malformed request syntax |
| `401` | Unauthorized | Missing or invalid authentication |
| `403` | Forbidden | Valid auth but insufficient permissions (tier restriction) |
| `404` | Not Found | Resource does not exist |
| `409` | Conflict | Resource already exists (e.g., duplicate email) |
| `422` | Unprocessable Entity | Validation errors |
| `429` | Too Many Requests | Rate limit exceeded |
| `500` | Internal Server Error | Unexpected server error |
| `502` | Bad Gateway | Upstream provider error |
| `503` | Service Unavailable | Service temporarily unavailable (maintenance) |

### 7.2 Error Response Examples

**401 Unauthorized:**

```json
{
  "type": "https://api.stoa.ai/errors/unauthorized",
  "title": "Unauthorized",
  "status": 401,
  "detail": "The access token has expired. Please refresh your token using POST /v1/auth/refresh.",
  "instance": "/v1/stocks/AAPL/quote"
}
```

**403 Forbidden (Tier Restriction):**

```json
{
  "type": "https://api.stoa.ai/errors/tier-restriction",
  "title": "Feature Not Available",
  "status": 403,
  "detail": "Options chain data requires a Pro or Elite subscription. Your current tier: Starter.",
  "instance": "/v1/stocks/AAPL/options/chain",
  "upgrade_url": "https://app.stoa.ai/settings/subscription",
  "required_tier": "pro"
}
```

**422 Validation Error:**

```json
{
  "type": "https://api.stoa.ai/errors/validation-error",
  "title": "Validation Error",
  "status": 422,
  "detail": "One or more fields failed validation.",
  "instance": "/v1/alerts",
  "errors": [
    {
      "field": "condition.value",
      "message": "Must be a positive number",
      "value": -10.5
    },
    {
      "field": "delivery",
      "message": "At least one delivery method is required",
      "value": []
    }
  ]
}
```

**429 Rate Limited:**

```json
{
  "type": "https://api.stoa.ai/errors/rate-limit-exceeded",
  "title": "Rate Limit Exceeded",
  "status": 429,
  "detail": "You have exceeded your rate limit of 300 requests per minute.",
  "instance": "/v1/stocks/AAPL/quote",
  "retry_after": 23,
  "limit": 300,
  "remaining": 0,
  "reset": 1708199423
}
```

**502 Bad Gateway (Upstream Error):**

```json
{
  "type": "https://api.stoa.ai/errors/upstream-error",
  "title": "Data Provider Error",
  "status": 502,
  "detail": "The market data provider is temporarily unavailable. Cached data may be served. Please retry in a few moments.",
  "instance": "/v1/stocks/AAPL/quote",
  "cached": true,
  "cache_age_seconds": 45
}
```

### 7.3 Error Handling Best Practices for Clients

1. **Always check the `status` field** in the error response, not just the HTTP status code.
2. **Handle 401 by refreshing tokens.** If the refresh also returns 401, redirect to login.
3. **Handle 403 by checking `required_tier`.** Show an upgrade prompt to the user.
4. **Handle 429 by respecting `retry_after`.** Implement exponential backoff.
5. **Handle 502 by checking the `cached` flag.** If true, show data with a "data may be delayed" indicator.
6. **Log the `request_id`** from every error response for debugging and support.

---

## 8. SDK Support

### 8.1 Official SDKs (Planned)

| SDK | Language | Status | Package |
|-----|----------|--------|---------|
| `@stoa/sdk` | TypeScript/JavaScript | In Development | npm |
| `StoaSDK` | Swift | Planned (Q2 2026) | Swift Package Manager |
| `stoa-sdk` | Kotlin | Planned (Q3 2026) | Maven Central |

### 8.2 TypeScript SDK Example

```typescript
import { StoaClient } from '@stoa/sdk';

// Initialize client
const stoa = new StoaClient({
  apiKey: 'stoa_live_sk_7f3a9b2c...', // Elite tier
  // OR
  accessToken: 'eyJhbGciOiJSUzI1Ni...', // JWT auth
});

// REST: Get stock quote
const quote = await stoa.stocks.getQuote('AAPL');
console.log(`AAPL: $${quote.price} (${quote.change_percent}%)`);

// REST: AI analysis
const analysis = await stoa.ai.analyze({
  symbol: 'AAPL',
  analysisType: 'comprehensive',
  focusAreas: ['earnings', 'valuation'],
});
console.log(`Stoa Score: ${analysis.stoa_score.overall}/100`);

// REST: AI chat
const response = await stoa.ai.chat({
  message: 'How would rising rates affect AAPL?',
  conversationId: 'conv_01HQ...',
});
console.log(response.response);

// WebSocket: Real-time quotes
const ws = stoa.stream();

ws.subscribe(['quote:AAPL', 'quote:MSFT', 'alert:user']);

ws.on('quote', (data) => {
  console.log(`${data.symbol}: $${data.price}`);
});

ws.on('alert', (data) => {
  console.log(`Alert: ${data.message}`);
});

ws.on('error', (error) => {
  console.error(`Stream error: ${error.code} - ${error.message}`);
});

// Cleanup
ws.disconnect();
```

### 8.3 Swift SDK Example

```swift
import StoaSDK

// Initialize client
let stoa = StoaClient(accessToken: "eyJhbGciOiJSUzI1Ni...")

// Get stock quote
let quote = try await stoa.stocks.getQuote(symbol: "AAPL")
print("AAPL: $\(quote.price) (\(quote.changePercent)%)")

// AI analysis
let analysis = try await stoa.ai.analyze(
    symbol: "AAPL",
    type: .comprehensive,
    focusAreas: [.earnings, .valuation]
)
print("Stoa Score: \(analysis.stoaScore.overall)/100")

// WebSocket streaming
let stream = stoa.stream()
try await stream.subscribe(channels: [.quote("AAPL"), .alert])

for try await event in stream.events {
    switch event {
    case .quote(let data):
        print("\(data.symbol): $\(data.price)")
    case .alert(let data):
        print("Alert: \(data.message)")
    case .error(let error):
        print("Error: \(error.localizedDescription)")
    }
}
```

### 8.4 API Client Generation

For languages without an official SDK, clients can be generated from the OpenAPI 3.1 specification available at:

```
https://api.stoa.ai/v1/openapi.json
https://api.stoa.ai/v1/openapi.yaml
```

The specification is compatible with code generators such as:
- [OpenAPI Generator](https://openapi-generator.tech/) (Java, Python, Ruby, Go, C#, PHP, etc.)
- [oapi-codegen](https://github.com/oapi-codegen/oapi-codegen) (Go)
- [openapi-typescript](https://github.com/drwpow/openapi-typescript) (TypeScript)

---

## 9. Changelog

### v1.0.0 (2026-02-17)

- Initial API release
- REST endpoints: Auth, Users, Stocks, Options, AI, News, Watchlists, Portfolios, Alerts, Search, Calendar
- WebSocket API with quote, trade, news, alert, and AI signal channels
- JWT and API key authentication
- Tier-based rate limiting and feature gating

---

## Appendix A: OpenAPI Specification Location

The complete OpenAPI 3.1 specification is maintained alongside the API source code and is auto-generated from the handler definitions. It is available at:

- **Production:** `https://api.stoa.ai/v1/openapi.json`
- **Staging:** `https://api.staging.stoa.ai/v1/openapi.json`
- **Swagger UI:** `https://api.stoa.ai/docs` (interactive documentation)

---

## Appendix B: Idempotency

For mutation endpoints (POST, PUT, DELETE), clients can include an `Idempotency-Key` header to ensure exactly-once processing:

```
POST /v1/portfolios/pf_01HQ3KPG7I8J/holdings
Authorization: Bearer eyJhbGciOiJSUzI1NiIsInR5cCI6IkpXVCJ9...
Idempotency-Key: idem_a1b2c3d4e5f6g7h8
Content-Type: application/json

{
  "symbol": "AAPL",
  "shares": 50,
  "cost_basis": 175.50,
  "acquired_date": "2025-06-15"
}
```

- Idempotency keys are valid for 24 hours
- If a request with the same idempotency key is received, the server returns the original response without re-executing the operation
- This is critical for portfolio transactions where duplicate submissions could cause incorrect holdings

---

## Appendix C: Webhook Delivery (Elite Tier)

Elite tier users can configure webhooks to receive alert notifications at their own HTTP endpoints:

**Webhook request format:**

```json
POST https://your-server.example.com/stoa-webhook
Content-Type: application/json
X-Stoa-Signature: sha256=a1b2c3d4e5f6...
X-Stoa-Timestamp: 1708199400

{
  "event": "alert.triggered",
  "alert_id": "alert_01HQ3KSJ0L1M",
  "symbol": "AAPL",
  "data": {
    "alert_type": "price_above",
    "message": "AAPL has reached $230.00",
    "current_price": 230.05,
    "trigger_value": 230.00
  },
  "timestamp": "2026-02-17T19:45:00.000Z"
}
```

**Signature verification:**

The `X-Stoa-Signature` header contains an HMAC-SHA256 signature of the request body using the webhook secret. Clients should verify this signature to ensure the webhook originated from Stoa.

```python
import hmac
import hashlib

def verify_signature(body: bytes, signature: str, secret: str) -> bool:
    expected = hmac.new(secret.encode(), body, hashlib.sha256).hexdigest()
    return hmac.compare_digest(f"sha256={expected}", signature)
```

**Retry policy:**

- If the webhook endpoint returns a non-2xx status code, Stoa retries up to 5 times with exponential backoff: 10s, 30s, 2min, 10min, 1hr.
- After 5 consecutive failures, the webhook is disabled and the user is notified via email.

---

*This API specification is a living document. Non-breaking changes (new endpoints, new optional fields) may be added at any time. Breaking changes will only be introduced in new API versions with a minimum 12-month deprecation period for the previous version.*
