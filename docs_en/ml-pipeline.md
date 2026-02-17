# Stoa — ML/AI Pipeline Architecture

> **Last updated:** 2026-02-17
> **Status:** Living document — updated as pipelines evolve
> **Owner:** ML/AI Team

---

## Table of Contents

1. [Overview](#1-overview)
2. [Model Serving Architecture](#2-model-serving-architecture)
3. [Pipeline 1: News Sentiment Analysis](#3-pipeline-1-news-sentiment-analysis)
4. [Pipeline 2: Fed/FOMC Real-Time Transcription](#4-pipeline-2-fedfomc-real-time-transcription)
5. [Pipeline 3: Anomaly Detection](#5-pipeline-3-anomaly-detection)
6. [Pipeline 4: Cross-Asset Correlation Engine](#6-pipeline-4-cross-asset-correlation-engine)
7. [Pipeline 5: Earnings Impact Prediction](#7-pipeline-5-earnings-impact-prediction)
8. [Pipeline 6: AI Daily Digest](#8-pipeline-6-ai-daily-digest)
9. [Pipeline 7: Feature Engineering](#9-pipeline-7-feature-engineering)
10. [Embedding & Vector Search](#10-embedding--vector-search)
11. [Temporal.io Workflows](#11-temporalio-workflows)
12. [Infrastructure](#12-infrastructure)

---

## 1. Overview

AI is the core differentiator of the Stoa platform. While competitors offer charts and delayed data, Stoa delivers actionable intelligence powered by a multi-model AI architecture. The platform employs three categories of models working in concert:

| Model Category | Purpose | Examples |
|---|---|---|
| **Large Language Models (LLMs)** | Text analysis, summarization, sentiment extraction, conversational AI | Claude 4.5 Sonnet, GPT-4o |
| **Custom ML Models** | Prediction, anomaly detection, classification, regression | XGBoost, LightGBM, PyTorch custom models |
| **Embedding Models** | Semantic search, document similarity, clustering | Voyage AI `voyage-finance-2` |

### Design Principles

- **Multi-model redundancy:** No single model is a point of failure. Every critical pipeline has a primary and fallback model.
- **Latency-first design:** All real-time pipelines target sub-5-second end-to-end latency.
- **Cost awareness:** Model selection balances accuracy against inference cost. Cheaper models handle high-volume, lower-stakes tasks.
- **Observability:** Every inference call is logged with input hash, model version, latency, token count, and output confidence.
- **Deterministic where possible:** Temperature is set to 0 for analytical tasks. Structured output (JSON mode) is enforced wherever supported.

---

## 2. Model Serving Architecture

### High-Level Architecture

```
                         +------------------+
                         |   Client (Web/   |
                         |   Mobile/API)    |
                         +--------+---------+
                                  |
                                  | HTTPS / WebSocket
                                  v
                         +--------+---------+
                         |   Go Backend     |
                         |   (API Gateway)  |
                         +--------+---------+
                                  |
                    +-------------+-------------+
                    |                           |
                    v                           v
           +-------+--------+         +--------+--------+
           |   Temporal.io  |         |   Valkey Cache   |
           |   (Workflow    |         |   (Results +     |
           |   Orchestrator)|         |   Rate Limits)   |
           +-------+--------+         +-----------------+
                    |
                    | gRPC (protobuf)
                    v
           +-------+--------+
           |  Python ML     |
           |  Service       |
           |  (Inference)   |
           +-------+--------+
                    |
          +---------+---------+
          |         |         |
          v         v         v
      +---+---+ +--+---+ +---+---+
      |Claude | |Custom| |Voyage |
      |API    | |Models| |AI API |
      +-------+ +------+ +-------+
```

### Component Responsibilities

**Go Backend (API Gateway)**
- Receives client requests and validates input
- Routes ML tasks to the appropriate pipeline via Temporal workflows
- Manages authentication, rate limiting, and subscription-tier enforcement
- Aggregates results from ML service and other data sources before responding to clients
- Handles WebSocket connections for streaming real-time results

**Python ML Service**
- Runs all ML inference (LLM calls, custom model predictions, embedding generation)
- Exposes a gRPC interface defined in shared `.proto` files
- Manages model loading, batching, and GPU allocation
- Handles prompt construction, output parsing, and validation
- Maintains a local model cache for custom trained models

**Temporal.io (Workflow Orchestrator)**
- Orchestrates multi-step ML pipelines with built-in retry logic
- Manages dependencies between pipeline stages (e.g., transcription must complete before sentiment analysis)
- Provides visibility into pipeline state, enabling debugging and monitoring
- Handles scheduling for periodic pipelines (daily digest, feature engineering)

### gRPC Interface

```protobuf
syntax = "proto3";

package stoa.ml.v1;

service MLService {
  // News sentiment analysis
  rpc AnalyzeSentiment(SentimentRequest) returns (SentimentResponse);

  // Real-time transcription
  rpc TranscribeAudio(stream AudioChunk) returns (stream TranscriptSegment);

  // Anomaly detection
  rpc DetectAnomalies(AnomalyRequest) returns (AnomalyResponse);

  // Correlation computation
  rpc ComputeCorrelations(CorrelationRequest) returns (CorrelationResponse);

  // Earnings prediction
  rpc PredictEarningsImpact(EarningsRequest) returns (EarningsResponse);

  // Daily digest generation
  rpc GenerateDigest(DigestRequest) returns (DigestResponse);

  // Feature engineering
  rpc ComputeFeatures(FeatureRequest) returns (FeatureResponse);

  // Embedding generation
  rpc GenerateEmbeddings(EmbeddingRequest) returns (EmbeddingResponse);

  // Vector similarity search
  rpc SearchSimilar(SearchRequest) returns (SearchResponse);

  // Health check
  rpc HealthCheck(Empty) returns (HealthStatus);
}
```

### Communication Flow

1. Go backend receives a request (e.g., "analyze this news article").
2. Go creates a Temporal workflow for the task.
3. Temporal dispatches activity functions that call the Python ML service via gRPC.
4. Python ML service performs inference (calling external APIs or running local models).
5. Results flow back through Temporal to the Go backend.
6. Go caches results in Valkey and returns the response to the client.

For latency-critical paths (e.g., real-time transcription), Go calls the Python ML service directly via gRPC streaming, bypassing Temporal.

---

## 3. Pipeline 1: News Sentiment Analysis

### Purpose

Ingest financial news from multiple sources, extract sentiment per ticker, identify key themes, and make results available for alerts, dashboards, and downstream pipelines.

### Data Sources

| Source | Type | Frequency | Ingestion Method |
|---|---|---|---|
| Reuters | Wire service | Real-time | API polling (30s interval) |
| Bloomberg | Wire service | Real-time | API polling (30s interval) |
| SEC Filings | Regulatory | Event-driven | EDGAR RSS + full-text fetch |
| Social Media (X/Reddit) | User-generated | Real-time | Streaming API + keyword filters |
| Earnings call transcripts | Corporate | Event-driven | Provider API (post-call) |

### Processing Pipeline

```
News Source --> Redpanda Topic: raw-news
                    |
                    v
            +-------+-------+
            | Deduplication |  (MinHash LSH on title + first 200 chars)
            +-------+-------+
                    |
                    v
            +-------+-------+
            | Ticker         |  (NER + symbol lookup table)
            | Extraction     |  (Handles aliases: "Apple" -> AAPL)
            +-------+-------+
                    |
                    v
            +-------+-------+
            | LLM Sentiment  |  Primary: Claude 4.5 Sonnet
            | Analysis       |  Fallback: GPT-4o
            +-------+-------+
                    |
                    v
            +-------+-------+
            | Result         |  Redpanda Topic: analyzed-news
            | Publishing     |  PostgreSQL: news_sentiment table
            +-------+-------+
                    |
                    v
            +-------+-------+
            | Alert          |  Trigger alerts if sentiment < 3 or > 8
            | Evaluation     |  for tickers on user watchlists
            +-------+-------+
```

### LLM Analysis Details

**Primary Model:** Claude 4.5 Sonnet

- Selected for superior financial text comprehension and structured output reliability.
- Temperature: 0 (deterministic output).
- Max tokens: 1,024 (response).
- Output format: Strict JSON schema enforced.

**Prompt Structure (simplified):**

```
You are a financial news analyst. Analyze the following article and
return a JSON object with the specified schema.

Article:
{article_text}

Required output schema:
{
  "tickers": ["AAPL"],
  "sentiment_score": 7,          // 1 (extremely bearish) to 10 (extremely bullish)
  "sentiment_label": "bullish",  // bearish | slightly_bearish | neutral | slightly_bullish | bullish
  "confidence": 0.85,            // 0.0 to 1.0
  "key_themes": ["earnings_beat", "guidance_raise"],
  "entities": [{"name": "Tim Cook", "role": "CEO", "company": "Apple"}],
  "market_impact": "medium",     // low | medium | high
  "summary": "One sentence summary of the article's market relevance."
}
```

**Fallback Model:** GPT-4o

- Activated when Claude API returns 5xx errors or latency exceeds 10 seconds.
- Same prompt template with minor format adjustments.
- Fallback is automatic and transparent to downstream consumers.

### Output Schema

```sql
CREATE TABLE news_sentiment (
    id              BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    article_id      UUID NOT NULL UNIQUE,
    source          TEXT NOT NULL,           -- reuters, bloomberg, sec, social
    published_at    TIMESTAMPTZ NOT NULL,
    analyzed_at     TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    ticker          TEXT NOT NULL,           -- one row per ticker per article
    sentiment_score SMALLINT NOT NULL CHECK (sentiment_score BETWEEN 1 AND 10),
    sentiment_label TEXT NOT NULL,
    confidence      REAL NOT NULL CHECK (confidence BETWEEN 0 AND 1),
    key_themes      TEXT[] NOT NULL DEFAULT '{}',
    entities        JSONB NOT NULL DEFAULT '[]',
    market_impact   TEXT NOT NULL,
    summary         TEXT NOT NULL,
    model_used      TEXT NOT NULL,           -- claude-4.5-sonnet, gpt-4o
    model_latency   INTEGER NOT NULL,        -- milliseconds
    raw_article_url TEXT,
    embedding_id    UUID                     -- FK to embeddings table
);

CREATE INDEX idx_news_sentiment_ticker_time ON news_sentiment (ticker, published_at DESC);
CREATE INDEX idx_news_sentiment_score ON news_sentiment (sentiment_score);
```

### Performance Targets

| Metric | Target | Current |
|---|---|---|
| End-to-end latency (per article) | < 5 seconds | ~3.2 seconds |
| Throughput | ~10,000 articles/day | Scales horizontally |
| Sentiment accuracy (vs human labels) | > 85% | 87% (backtested) |
| Model fallback rate | < 2% | ~0.8% |
| Deduplication accuracy | > 99% | 99.3% |

### Cost Estimate

- Claude 4.5 Sonnet: ~$0.003 per article (avg 800 input tokens, 300 output tokens)
- 10,000 articles/day = ~$30/day = ~$900/month
- GPT-4o fallback adds < $20/month at current fallback rates

---

## 4. Pipeline 2: Fed/FOMC Real-Time Transcription

### Purpose

Provide real-time transcription of Federal Reserve press conferences, FOMC meetings, and Fed governor speeches. Simultaneously analyze the transcript for market-moving statements, sentiment shifts, and predicted market impact.

### Why This Matters

Fed communications are the single most impactful market-moving events. A single word change ("patient" to "data-dependent") can move the S&P 500 by 1-2%. Institutional traders have real-time transcription; retail traders rely on delayed summaries. Stoa closes this gap.

### Architecture

```
Fed Livestream (Audio)
        |
        v
+-------+-------+
| Audio Capture  |  FFmpeg: RTMP/HLS → PCM 16kHz mono
| & Preprocessing|
+-------+-------+
        |
        | Raw audio chunks (100ms frames)
        v
+-------+-------+
| Deepgram       |  Model: Nova-3 (real-time streaming)
| Nova-3         |  Language: en-US, financial vocabulary boost
| (Primary)      |  Interim results enabled
+-------+-------+
        |
        | Transcript segments (streaming)
        v
+-------+-------+
| Sentence       |  Buffer until sentence boundary detected
| Boundary       |  Punctuation + pause-based detection
| Detection      |
+-------+-------+
        |
        | Complete sentences
        v
+-------+-------+
| Claude         |  Per-sentence analysis:
| Analysis       |  - Hawkish/Dovish score (-5 to +5)
|                |  - Market impact (low/medium/high)
|                |  - Key policy signal extraction
+-------+-------+
        |
        v
+-------+-------+
| WebSocket      |  Broadcast to connected clients:
| Broadcast      |  - Transcript text
|                |  - Running sentiment
|                |  - Cumulative analysis
+-------+-------+
```

### Transcription Configuration

**Primary: Deepgram Nova-3**

```json
{
  "model": "nova-3",
  "language": "en",
  "smart_format": true,
  "punctuate": true,
  "diarize": true,
  "interim_results": true,
  "endpointing": 300,
  "vad_events": true,
  "keywords": [
    "quantitative tightening:2",
    "basis points:2",
    "dot plot:2",
    "terminal rate:2",
    "soft landing:1.5",
    "labor market:1.5",
    "core PCE:2",
    "fed funds rate:2"
  ]
}
```

**Backup: OpenAI Whisper (large-v3)**

- Activated if Deepgram connection fails or Word Error Rate exceeds threshold.
- Runs locally in the ML service container (GPU required).
- Higher latency (~2-3s additional) but no external dependency.

### Real-Time Analysis

For each completed sentence, Claude 4.5 Sonnet performs:

```json
{
  "sentence": "We remain data-dependent and will adjust policy as appropriate.",
  "hawkish_dovish_score": 0.5,
  "interpretation": "Neutral with slight hawkish lean — 'data-dependent' suggests no imminent cuts.",
  "market_impact": "low",
  "policy_signals": ["data_dependent", "flexibility"],
  "comparison_to_previous": "Consistent with December statement language.",
  "running_sentiment": -0.3
}
```

### Output: Live Transcript Object

```json
{
  "event_id": "fomc-2026-01-29",
  "event_type": "fomc_press_conference",
  "speaker": "Jerome Powell",
  "status": "live",
  "started_at": "2026-01-29T14:30:00Z",
  "segments": [
    {
      "id": 1,
      "timestamp": "2026-01-29T14:30:05Z",
      "text": "Good afternoon. The Federal Open Market Committee decided today to maintain the target range for the federal funds rate at 4.25 to 4.5 percent.",
      "speaker": "Jerome Powell",
      "sentiment": {
        "hawkish_dovish": 0.0,
        "market_impact": "medium",
        "interpretation": "As expected — no rate change."
      }
    }
  ],
  "cumulative_analysis": {
    "overall_tone": "neutral_hawkish",
    "key_themes": ["inflation_persistent", "labor_strong", "data_dependent"],
    "rate_path_signal": "hold",
    "market_prediction": {
      "sp500_direction": "flat_to_slightly_negative",
      "treasury_10y_direction": "slightly_higher",
      "dxy_direction": "slightly_higher",
      "confidence": 0.65
    }
  }
}
```

### Latency Budget

| Stage | Target | Notes |
|---|---|---|
| Audio capture + preprocessing | < 200ms | FFmpeg transcoding |
| Deepgram transcription | < 1,500ms | Streaming, interim results |
| Sentence boundary detection | < 100ms | Buffering logic |
| Claude analysis | < 1,000ms | Streaming response |
| WebSocket broadcast | < 200ms | Fan-out to clients |
| **Total end-to-end** | **< 3,000ms** | From spoken word to client screen |

### Event Schedule

FOMC meetings occur 8 times per year. The pipeline is also activated for:
- Fed Chair press conferences
- Congressional testimonies (Fed Chair)
- Jackson Hole symposium
- Major Fed governor speeches (Waller, Williams, etc.)

Estimated: ~30-40 events per year, each lasting 30-90 minutes.

---

## 5. Pipeline 3: Anomaly Detection

### Purpose

Detect unusual market activity in real-time across multiple dimensions: volume, price, options flow, and dark pool activity. Surface these anomalies as alerts to help users identify potential catalysts before they become mainstream news.

### Detection Methods

#### 5.1 Unusual Volume Detection (Z-Score Based)

Compares current volume against the rolling statistical distribution of historical volume for the same ticker and time-of-day.

```python
# Pseudocode for volume anomaly detection
def detect_volume_anomaly(ticker: str, current_volume: int, window: int = 20) -> AnomalyResult:
    # Fetch historical volume for same time-of-day bucket
    historical = get_historical_volume(ticker, days=window, time_bucket=current_bucket())

    mean = np.mean(historical)
    std = np.std(historical)

    if std == 0:
        return None

    z_score = (current_volume - mean) / std

    if z_score > 3.0:       # > 3 sigma
        severity = "critical"
    elif z_score > 2.5:     # > 2.5 sigma
        severity = "high"
    elif z_score > 2.0:     # > 2 sigma
        severity = "medium"
    else:
        return None

    return AnomalyResult(
        type="unusual_volume",
        ticker=ticker,
        z_score=z_score,
        severity=severity,
        current_value=current_volume,
        expected_value=mean,
        multiple=current_volume / mean  # e.g., "3.2x normal volume"
    )
```

**Thresholds:**

| Z-Score | Severity | Action |
|---|---|---|
| > 2.0 | Medium | Log + include in anomaly feed |
| > 2.5 | High | Log + push to relevant watchlists |
| > 3.0 | Critical | Log + push notification + highlight in dashboard |

#### 5.2 Price Spike Detection (Statistical Outliers)

Detects abnormal price movements relative to historical volatility using a combination of Z-score and percentage-based thresholds.

```python
def detect_price_spike(ticker: str, price_change_pct: float, window: int = 20) -> AnomalyResult:
    historical_changes = get_historical_price_changes(ticker, days=window)

    mean = np.mean(historical_changes)
    std = np.std(historical_changes)
    z_score = (price_change_pct - mean) / std if std > 0 else 0

    # Dual threshold: must exceed BOTH z-score AND minimum percentage
    abs_change = abs(price_change_pct)
    abs_z = abs(z_score)

    if abs_z > 3.0 and abs_change > 3.0:
        severity = "critical"
    elif abs_z > 2.5 and abs_change > 2.0:
        severity = "high"
    elif abs_z > 2.0 and abs_change > 1.5:
        severity = "medium"
    else:
        return None

    return AnomalyResult(
        type="price_spike",
        ticker=ticker,
        z_score=z_score,
        severity=severity,
        price_change_pct=price_change_pct,
        direction="up" if price_change_pct > 0 else "down"
    )
```

#### 5.3 Options Flow Anomalies

Monitors the ratio of options volume to open interest, unusual call/put ratios, and large single-trade blocks.

**Detection Signals:**

| Signal | Trigger | Significance |
|---|---|---|
| Volume/OI Ratio > 3x | Daily volume exceeds 3x open interest | Indicates new large position being established |
| Call/Put Ratio Extreme | Ratio > 3.0 or < 0.3 (vs 20-day average) | Strong directional bet |
| Large Block Trade | Single trade > $1M premium | Institutional-size bet |
| Unusual Strike Selection | High volume at far OTM strikes | Potential knowledge of upcoming catalyst |
| Near-expiry Concentration | > 50% of volume in < 5 DTE options | Short-term event speculation |

```python
def detect_options_anomaly(ticker: str, options_data: OptionsSnapshot) -> list[AnomalyResult]:
    anomalies = []

    # Volume/OI ratio check
    vol_oi_ratio = options_data.total_volume / max(options_data.total_oi, 1)
    hist_vol_oi = get_historical_vol_oi_ratio(ticker, days=20)
    if vol_oi_ratio > np.mean(hist_vol_oi) + 2 * np.std(hist_vol_oi):
        anomalies.append(AnomalyResult(
            type="options_vol_oi_spike",
            ticker=ticker,
            severity="high",
            vol_oi_ratio=vol_oi_ratio,
            historical_avg=np.mean(hist_vol_oi)
        ))

    # Call/put ratio check
    cp_ratio = options_data.call_volume / max(options_data.put_volume, 1)
    hist_cp = get_historical_cp_ratio(ticker, days=20)
    cp_z = (cp_ratio - np.mean(hist_cp)) / max(np.std(hist_cp), 0.01)
    if abs(cp_z) > 2.5:
        anomalies.append(AnomalyResult(
            type="options_cp_ratio_extreme",
            ticker=ticker,
            severity="high",
            cp_ratio=cp_ratio,
            z_score=cp_z,
            bias="bullish" if cp_z > 0 else "bearish"
        ))

    return anomalies
```

#### 5.4 Dark Pool Flow Changes

Monitors changes in dark pool (off-exchange) trading activity which often precede large price moves.

**Signals:**

- Dark pool volume percentage significantly higher than 20-day average
- Large dark pool prints at or above the ask (bullish) or at or below the bid (bearish)
- Shift in dark pool sentiment (ratio of buy vs. sell-tagged prints)

#### 5.5 Custom Rules Engine + ML-Based Detection

In addition to statistical methods, Stoa employs:

**Rules Engine:**
- User-configurable rules (e.g., "Alert me when AAPL volume exceeds 2x average AND sentiment drops below 4")
- Pre-built rule templates for common patterns
- Rules stored in PostgreSQL, evaluated in Go for performance

**ML-Based Detection (Isolation Forest):**
- Trained on multi-dimensional feature vectors (price, volume, options, sentiment)
- Catches complex anomalies that single-metric approaches miss
- Retrained weekly on rolling 90-day data
- Complements statistical detection — both must agree for "critical" severity

### Anomaly Output Schema

```json
{
  "anomaly_id": "anom_29f8a1b3",
  "detected_at": "2026-02-17T15:32:00Z",
  "ticker": "NVDA",
  "anomaly_type": "unusual_volume",
  "severity": "critical",
  "details": {
    "current_volume": 45000000,
    "expected_volume": 12000000,
    "multiple": 3.75,
    "z_score": 4.2,
    "time_bucket": "14:30-15:00 ET"
  },
  "context": {
    "recent_news_sentiment": 8.2,
    "price_change_pct": 2.1,
    "options_activity": "elevated_calls"
  },
  "confidence": 0.92
}
```

---

## 6. Pipeline 4: Cross-Asset Correlation Engine

### Purpose

Compute and track rolling correlations between major asset classes in real-time. Detect correlation regime changes (risk-on vs. risk-off transitions) that signal shifts in market behavior.

### Tracked Assets

| Asset | Symbol | Data Source | Update Frequency |
|---|---|---|---|
| S&P 500 | SPY | Market data feed | Real-time |
| Nasdaq 100 | QQQ | Market data feed | Real-time |
| CBOE Volatility Index | VIX | Market data feed | Real-time |
| US Dollar Index | DXY | Market data feed | 1-minute |
| 10-Year Treasury Yield | TNX | Market data feed | 1-minute |
| Gold | GLD | Market data feed | Real-time |
| Crude Oil (WTI) | CL=F | Market data feed | Real-time |
| Bitcoin | BTC-USD | Crypto feed | Real-time |
| Russell 2000 | IWM | Market data feed | Real-time |
| Investment Grade Bonds | LQD | Market data feed | Real-time |

### Correlation Calculation

**Rolling Windows:** 30-day, 60-day, and 90-day windows computed in parallel.

```python
def compute_rolling_correlation(
    asset_a: str,
    asset_b: str,
    window: int,
    returns: pd.DataFrame
) -> CorrelationResult:
    """
    Compute Pearson correlation on log returns over a rolling window.
    """
    ret_a = returns[asset_a].tail(window)
    ret_b = returns[asset_b].tail(window)

    correlation = ret_a.corr(ret_b)

    # Compute change from previous day's correlation
    prev_ret_a = returns[asset_a].iloc[-(window+1):-1]
    prev_ret_b = returns[asset_b].iloc[-(window+1):-1]
    prev_correlation = prev_ret_a.corr(prev_ret_b)

    delta = correlation - prev_correlation

    return CorrelationResult(
        asset_a=asset_a,
        asset_b=asset_b,
        window=window,
        correlation=round(correlation, 4),
        previous_correlation=round(prev_correlation, 4),
        delta=round(delta, 4),
        updated_at=datetime.utcnow()
    )
```

### Correlation Matrix Output

```json
{
  "timestamp": "2026-02-17T16:00:00Z",
  "window": 30,
  "matrix": {
    "SPY": { "QQQ": 0.94, "VIX": -0.82, "DXY": -0.35, "TNX": -0.21, "GLD": 0.12, "CL": 0.28, "BTC": 0.45 },
    "QQQ": { "VIX": -0.78, "DXY": -0.31, "TNX": -0.18, "GLD": 0.08, "CL": 0.22, "BTC": 0.52 },
    "VIX": { "DXY": 0.25, "TNX": 0.15, "GLD": 0.18, "CL": -0.20, "BTC": -0.38 }
  },
  "regime": "risk_on",
  "regime_confidence": 0.78,
  "notable_changes": [
    {
      "pair": ["SPY", "BTC"],
      "window": 30,
      "current": 0.45,
      "previous_30d": 0.22,
      "change": 0.23,
      "interpretation": "Increasing equity-crypto correlation suggests BTC trading as risk asset"
    }
  ]
}
```

### Correlation Regime Detection

The engine classifies the current market into one of four regimes:

| Regime | Characteristics | Typical Correlations |
|---|---|---|
| **Risk-On** | Equities up, VIX down, yields up, DXY down | SPY-VIX < -0.7, SPY-GLD < 0.2 |
| **Risk-Off** | Equities down, VIX up, yields down, GLD up | SPY-VIX < -0.8, SPY-GLD > 0.3 |
| **Reflation** | Equities up, yields up, commodities up, DXY down | SPY-CL > 0.4, SPY-TNX > 0.3 |
| **Stagflation** | Equities flat/down, yields up, commodities up | SPY-CL < 0, TNX-GLD > 0.3 |

Regime classification uses a Random Forest model trained on historical correlation matrices with manually labeled regime periods.

### Update Frequency

- **Intraday:** Correlation matrix recomputed every 5 minutes during market hours using minute-level returns.
- **End-of-day:** Full recalculation using daily close prices. Stored in PostgreSQL for historical analysis.
- **Regime detection:** Evaluated every 15 minutes. Regime changes trigger alerts.

### Storage

```sql
CREATE TABLE correlation_matrix (
    id          BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    computed_at TIMESTAMPTZ NOT NULL,
    window_days INTEGER NOT NULL,            -- 30, 60, or 90
    asset_a     TEXT NOT NULL,
    asset_b     TEXT NOT NULL,
    correlation REAL NOT NULL,
    regime      TEXT,                         -- risk_on, risk_off, reflation, stagflation
    UNIQUE (computed_at, window_days, asset_a, asset_b)
);

CREATE INDEX idx_correlation_assets ON correlation_matrix (asset_a, asset_b, computed_at DESC);
```

---

## 7. Pipeline 5: Earnings Impact Prediction

### Purpose

Predict the market impact of upcoming earnings reports by analyzing historical patterns, options-implied expectations, and AI-based surprise direction prediction. Provide actionable insights before, during, and after earnings announcements.

### Sub-Pipelines

#### 7.1 Historical Earnings Analysis

For each upcoming earnings report, compute:

- **Historical beat/miss rate:** Last 8 quarters
- **Average post-earnings move:** Magnitude and direction
- **Revenue vs. EPS surprise correlation:** Does this company tend to surprise on both?
- **Guidance impact:** How much does guidance affect the stock vs. the actual numbers?
- **Sector peer comparison:** How do peers typically react?

```json
{
  "ticker": "AAPL",
  "earnings_date": "2026-01-30",
  "historical": {
    "beat_rate_eps": 0.875,
    "beat_rate_revenue": 0.75,
    "avg_post_earnings_move_pct": 4.2,
    "avg_positive_surprise_move": 3.8,
    "avg_negative_surprise_move": -5.1,
    "last_8_quarters": [
      { "date": "2025-10-30", "eps_surprise_pct": 5.2, "move_pct": 3.1 },
      { "date": "2025-07-31", "eps_surprise_pct": -1.8, "move_pct": -4.5 }
    ]
  }
}
```

#### 7.2 Options-Implied Expected Move

Calculate the market's expected move using at-the-money straddle pricing:

```python
def compute_expected_move(ticker: str, earnings_date: date) -> ExpectedMove:
    """
    Calculate the options-implied expected move for an earnings event.
    Uses the nearest-expiry ATM straddle straddling the earnings date.
    """
    chain = get_options_chain(ticker)
    atm_strike = get_atm_strike(chain, current_price)

    # Find nearest expiry after earnings date
    post_earnings_expiry = find_nearest_expiry(chain, earnings_date, after=True)
    pre_earnings_expiry = find_nearest_expiry(chain, earnings_date, before=True)

    # ATM straddle price
    atm_call = chain.get_option(atm_strike, post_earnings_expiry, "call")
    atm_put = chain.get_option(atm_strike, post_earnings_expiry, "put")
    straddle_price = atm_call.mid_price + atm_put.mid_price

    # Subtract non-earnings theta decay
    days_to_expiry = (post_earnings_expiry - date.today()).days
    daily_theta = straddle_price / days_to_expiry  # simplified
    earnings_implied_move = straddle_price - (daily_theta * days_to_expiry * 0.3)

    expected_move_pct = (earnings_implied_move / current_price) * 100

    return ExpectedMove(
        ticker=ticker,
        expected_move_pct=round(expected_move_pct, 2),
        expected_move_dollars=round(earnings_implied_move, 2),
        straddle_price=round(straddle_price, 2),
        implied_volatility=atm_call.iv,
        atm_strike=atm_strike,
        expiry=post_earnings_expiry
    )
```

#### 7.3 AI-Based Surprise Direction Prediction

A custom XGBoost model predicts the direction of the earnings surprise (beat or miss):

**Features:**

| Feature | Description |
|---|---|
| `analyst_revision_trend` | Direction and magnitude of estimate revisions (30d) |
| `whisper_number_delta` | Difference between consensus and "whisper" estimates |
| `pre_earnings_price_drift` | Stock movement in 10 days before earnings |
| `options_skew` | Call vs. put implied volatility skew |
| `sector_earnings_trend` | How sector peers have performed this earnings season |
| `management_sentiment` | Sentiment from recent management communications |
| `macro_regime` | Current market regime (from correlation engine) |
| `historical_beat_rate` | Trailing 8-quarter beat rate |
| `revenue_growth_trend` | QoQ and YoY revenue growth trajectory |

**Model Performance (backtested):**

| Metric | Value |
|---|---|
| Accuracy (beat/miss direction) | 64% |
| Precision (beat prediction) | 68% |
| Recall (beat prediction) | 72% |
| AUC-ROC | 0.67 |

Note: Even modest edge in earnings prediction is valuable given the large moves involved.

#### 7.4 Post-Earnings Drift Analysis

After earnings are released, analyze the post-earnings drift pattern:

- Immediate after-hours move
- Gap at next open
- 1-day, 5-day, and 20-day drift
- Comparison to historical drift patterns for this ticker
- Volume profile post-earnings

### Earnings Dashboard Output

```json
{
  "ticker": "AAPL",
  "earnings_date": "2026-01-30T16:30:00Z",
  "status": "upcoming",
  "pre_earnings": {
    "consensus_eps": 2.35,
    "consensus_revenue": "124.1B",
    "whisper_eps": 2.42,
    "options_expected_move_pct": 4.8,
    "ai_prediction": {
      "direction": "beat",
      "confidence": 0.62,
      "predicted_surprise_pct": 3.5,
      "key_factors": [
        "Strong iPhone 16 demand signals",
        "Services revenue acceleration",
        "Positive analyst revision trend"
      ]
    },
    "historical_context": {
      "avg_move_pct": 4.2,
      "beat_rate": "7/8 quarters"
    }
  }
}
```

---

## 8. Pipeline 6: AI Daily Digest

### Purpose

Generate personalized daily market summaries for each user, delivered as a morning brief (pre-market) and closing summary (post-market). The digest synthesizes data from all other pipelines into a concise, actionable narrative.

### Digest Types

#### 8.1 Morning Brief (Delivered 7:00 AM ET)

**Content:**

| Section | Data Source | Priority |
|---|---|---|
| Pre-market movers | Market data feed (futures, pre-market) | High |
| Overnight developments | News sentiment pipeline | High |
| Economic calendar | Economic data provider | High |
| Earnings on deck | Earnings pipeline | Medium |
| Watchlist overnight changes | User watchlist + market data | High |
| Correlation regime check | Correlation engine | Medium |
| Key technical levels | Feature engineering pipeline | Low |

**Generation Process:**

1. Fetch all relevant data for the user's watchlist and market overview.
2. Construct a structured prompt for Claude 4.5 Sonnet.
3. Generate the digest with specific formatting requirements.
4. Cache the result in Valkey (TTL: 6 hours).
5. Deliver via push notification (mobile) and in-app (web).

**Prompt Template (Morning Brief):**

```
You are Stoa's AI market analyst. Generate a concise morning brief
for the user based on the following data. Write in a professional but
accessible tone. Use bullet points. Be specific with numbers. Flag
the most important items first.

User's watchlist: {watchlist_tickers}
User's subscription tier: {tier}

Pre-market data:
{premarket_data}

Overnight news (sorted by relevance to watchlist):
{overnight_news}

Economic calendar for today:
{economic_calendar}

Earnings reports today:
{earnings_today}

Correlation regime:
{correlation_regime}

Key technical levels for watchlist stocks:
{technical_levels}

Format:
1. "What You Need to Know" — 2-3 most important items
2. "Your Watchlist" — Changes relevant to user's holdings
3. "Market Overview" — Broader market context
4. "Today's Calendar" — Key events and times
5. "Levels to Watch" — Support/resistance for watchlist stocks

Keep total length under 500 words. Be concise. No filler.
```

#### 8.2 Closing Summary (Delivered 4:30 PM ET)

**Content:**

| Section | Data Source |
|---|---|
| Market recap | Market data (daily close) |
| Top movers (up and down) | Market data + news sentiment |
| Sector performance heatmap | Market data (sector ETFs) |
| Watchlist performance | User watchlist + daily returns |
| Anomalies detected today | Anomaly detection pipeline |
| Correlation changes | Correlation engine |
| After-hours earnings preview | Earnings pipeline |
| AI insights | Cross-pipeline synthesis |

### Personalization

The digest is personalized along several dimensions:

| Dimension | How |
|---|---|
| **Watchlist** | Prioritize stocks the user tracks |
| **Holdings** | Highlight changes in stocks the user owns |
| **Sector focus** | Weight sectors where user has positions |
| **Tier** | Pro/Elite get more detailed analysis |
| **History** | Learn from what the user clicks on and engages with |

### Generation Infrastructure

- **Model:** Claude 4.5 Sonnet (temperature: 0.3 for slight variety in language)
- **Batch processing:** Morning digests generated 6:00-6:45 AM ET for all users
- **Parallelism:** 50 concurrent digest generations (rate-limited by Claude API)
- **Caching:** Identical watchlist compositions share the same market overview section
- **Cost per digest:** ~$0.005 (avg 2,000 input tokens, 500 output tokens)
- **Cost at 10,000 users:** ~$50/day morning + $50/day closing = ~$3,000/month

### Output Format

```json
{
  "digest_id": "dg_2026-02-17_morning_user123",
  "type": "morning_brief",
  "generated_at": "2026-02-17T11:45:00Z",
  "user_id": "user_123",
  "content": {
    "headline": "Markets eye CPI data as tech earnings continue to impress",
    "sections": [
      {
        "title": "What You Need to Know",
        "bullets": [
          "S&P 500 futures +0.3% ahead of January CPI report (8:30 AM ET). Consensus: 2.9% YoY.",
          "NVDA +2.1% pre-market after Morgan Stanley raises PT to $180.",
          "10Y yield steady at 4.52%; market pricing 62% chance of June rate cut."
        ]
      },
      {
        "title": "Your Watchlist",
        "bullets": [
          "AAPL: -0.4% pre-market. No specific catalyst. RSI(14) at 62 — approaching overbought.",
          "TSLA: +1.2% pre-market. European delivery numbers beat estimates per local reports.",
          "MSFT: Flat. Reports earnings Thursday — implied move of 5.2%."
        ]
      }
    ]
  },
  "metadata": {
    "model": "claude-4.5-sonnet",
    "generation_time_ms": 2800,
    "input_tokens": 2150,
    "output_tokens": 480
  }
}
```

---

## 9. Pipeline 7: Feature Engineering

### Purpose

Compute a comprehensive set of technical indicators, market regime classifications, and breadth indicators that serve as inputs to other pipelines (anomaly detection, earnings prediction) and are displayed directly to users in the dashboard.

### 9.1 Technical Indicators

Computed for every tracked ticker at multiple timeframes (daily, weekly, monthly).

| Category | Indicators | Parameters |
|---|---|---|
| **Trend** | SMA, EMA, WMA | 10, 20, 50, 100, 200 periods |
| **Momentum** | RSI, Stochastic RSI, MACD, ROC, Williams %R | RSI(14), MACD(12,26,9), Stoch(14,3,3) |
| **Volatility** | Bollinger Bands, ATR, Keltner Channels, Historical Vol | BB(20,2), ATR(14), HV(20,60) |
| **Volume** | OBV, VWAP, MFI, A/D Line, Volume Profile | MFI(14), VWAP(daily) |
| **Support/Resistance** | Pivot Points, Fibonacci Retracements | Standard, Woodie, Camarilla |

**Computation Engine:**

```python
class FeatureEngine:
    def compute_all_indicators(self, ticker: str, ohlcv: pd.DataFrame) -> dict:
        features = {}

        # Trend
        for period in [10, 20, 50, 100, 200]:
            features[f"sma_{period}"] = ta.sma(ohlcv["close"], length=period)
            features[f"ema_{period}"] = ta.ema(ohlcv["close"], length=period)

        # Momentum
        features["rsi_14"] = ta.rsi(ohlcv["close"], length=14)
        macd = ta.macd(ohlcv["close"], fast=12, slow=26, signal=9)
        features["macd_line"] = macd["MACD_12_26_9"]
        features["macd_signal"] = macd["MACDs_12_26_9"]
        features["macd_histogram"] = macd["MACDh_12_26_9"]

        # Volatility
        bb = ta.bbands(ohlcv["close"], length=20, std=2)
        features["bb_upper"] = bb["BBU_20_2.0"]
        features["bb_middle"] = bb["BBM_20_2.0"]
        features["bb_lower"] = bb["BBL_20_2.0"]
        features["atr_14"] = ta.atr(ohlcv["high"], ohlcv["low"], ohlcv["close"], length=14)

        # Volume
        features["obv"] = ta.obv(ohlcv["close"], ohlcv["volume"])
        features["mfi_14"] = ta.mfi(ohlcv["high"], ohlcv["low"], ohlcv["close"], ohlcv["volume"], length=14)

        return features
```

**Update Schedule:**
- Intraday: Every 1 minute during market hours (for VWAP, intraday RSI, etc.)
- Daily: Full recalculation at 4:15 PM ET after market close
- Weekly/Monthly: Recalculated on respective close

### 9.2 Market Regime Classification

Classifies the current market environment to help contextualize signals.

**Regime Categories:**

| Regime | Definition | Indicators Used |
|---|---|---|
| **Bull - Strong** | Sustained uptrend, low volatility | SPY > 200 SMA, VIX < 15, > 70% stocks above 200 SMA |
| **Bull - Weakening** | Uptrend with deteriorating breadth | SPY > 200 SMA, VIX 15-20, < 60% stocks above 200 SMA |
| **Bear - Developing** | Transition phase, increasing volatility | SPY near/below 200 SMA, VIX 20-25, declining breadth |
| **Bear - Strong** | Sustained downtrend, high volatility | SPY < 200 SMA, VIX > 25, < 40% stocks above 200 SMA |
| **Sideways - Low Vol** | Range-bound, low volatility | SPY in 5% range for 20+ days, VIX < 18 |
| **Sideways - High Vol** | Range-bound, high volatility | SPY in 8% range, VIX > 20, choppy |

**Classification Model:**

A gradient-boosted classifier (LightGBM) trained on historical market data with manually labeled regimes:

```python
regime_features = [
    "spy_vs_sma200",          # SPY price relative to 200 SMA
    "spy_vs_sma50",           # SPY price relative to 50 SMA
    "vix_level",              # Current VIX
    "vix_term_structure",     # VIX vs VIX3M ratio
    "pct_above_200sma",       # Market breadth
    "advance_decline_ratio",  # A/D ratio (10-day avg)
    "new_highs_lows_ratio",   # NH/NL ratio
    "sector_dispersion",      # Cross-sector return dispersion
    "credit_spreads",         # HY-IG spread
    "put_call_ratio"          # Equity P/C ratio (10-day avg)
]
```

### 9.3 Sector Rotation Signals

Tracks relative performance of 11 GICS sectors to identify rotation patterns.

**Sector ETFs Tracked:**

| Sector | ETF | Weight in S&P 500 |
|---|---|---|
| Technology | XLK | ~30% |
| Healthcare | XLV | ~13% |
| Financials | XLF | ~13% |
| Consumer Discretionary | XLY | ~10% |
| Communication Services | XLC | ~9% |
| Industrials | XLI | ~9% |
| Consumer Staples | XLP | ~6% |
| Energy | XLE | ~4% |
| Utilities | XLU | ~2.5% |
| Real Estate | XLRE | ~2.5% |
| Materials | XLB | ~2% |

**Signals Generated:**
- Relative strength ranking (1-week, 1-month, 3-month)
- Sector momentum scores
- Defensive vs. cyclical ratio (XLP+XLU+XLV vs. XLY+XLI+XLB)
- Sector breakout/breakdown alerts

### 9.4 Breadth Indicators

Market-wide health metrics computed from individual stock data.

| Indicator | Description | Update Frequency |
|---|---|---|
| Advance/Decline Line | Cumulative advances minus declines | Daily |
| New 52-Week Highs/Lows | Count of stocks at 52-week extremes | Daily |
| % Above 200 SMA | Market breadth indicator | Daily |
| % Above 50 SMA | Short-term breadth | Daily |
| McClellan Oscillator | Momentum of A/D data | Daily |
| McClellan Summation Index | Cumulative McClellan Oscillator | Daily |
| Arms Index (TRIN) | Volume-weighted A/D ratio | Intraday (1-min) |

### Storage

Technical indicators are stored in QuestDB for time-series efficiency:

```sql
-- QuestDB table (columnar, time-partitioned)
CREATE TABLE technical_indicators (
    ticker SYMBOL,
    ts TIMESTAMP,
    sma_10 DOUBLE,
    sma_20 DOUBLE,
    sma_50 DOUBLE,
    sma_100 DOUBLE,
    sma_200 DOUBLE,
    ema_10 DOUBLE,
    ema_20 DOUBLE,
    ema_50 DOUBLE,
    rsi_14 DOUBLE,
    macd_line DOUBLE,
    macd_signal DOUBLE,
    macd_histogram DOUBLE,
    bb_upper DOUBLE,
    bb_middle DOUBLE,
    bb_lower DOUBLE,
    atr_14 DOUBLE,
    obv DOUBLE,
    mfi_14 DOUBLE,
    vwap DOUBLE
) TIMESTAMP(ts) PARTITION BY DAY;
```

---

## 10. Embedding & Vector Search

### Purpose

Enable semantic search and similarity matching across financial documents, news articles, SEC filings, and stock characteristics. Power features like "find similar stocks," "search related news," and "find relevant SEC filings."

### Embedding Model

**Provider:** Voyage AI
**Model:** `voyage-finance-2`
**Dimensions:** 1536
**Max input tokens:** 16,000

Voyage AI was selected specifically for its financial domain optimization. Benchmarks show 15-20% better retrieval accuracy on financial text compared to general-purpose embedding models.

### Storage: pgvector

Embeddings are stored in PostgreSQL using the pgvector extension, co-located with relational data for efficient joins.

```sql
-- Enable pgvector
CREATE EXTENSION IF NOT EXISTS vector;

-- Embeddings table
CREATE TABLE embeddings (
    id          UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    source_type TEXT NOT NULL,               -- news, sec_filing, stock_profile, earnings_transcript
    source_id   TEXT NOT NULL,               -- ID in source table
    content     TEXT NOT NULL,               -- Original text (for display)
    embedding   VECTOR(1536) NOT NULL,       -- Voyage AI embedding
    metadata    JSONB NOT NULL DEFAULT '{}', -- Flexible metadata (ticker, date, etc.)
    created_at  TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    UNIQUE (source_type, source_id)
);

-- HNSW index for fast nearest neighbor search
CREATE INDEX idx_embeddings_hnsw ON embeddings
    USING hnsw (embedding vector_cosine_ops)
    WITH (m = 16, ef_construction = 256);

-- Metadata index for filtered searches
CREATE INDEX idx_embeddings_source_type ON embeddings (source_type);
CREATE INDEX idx_embeddings_metadata ON embeddings USING gin (metadata);
```

### HNSW Index Configuration

| Parameter | Value | Rationale |
|---|---|---|
| `m` | 16 | Good balance of recall and memory. Higher values increase recall but use more memory. |
| `ef_construction` | 256 | High value for better index quality. Set at build time. |
| `ef_search` | 128 | Query-time parameter. Adjustable per query based on recall requirements. |

**Performance Characteristics (estimated at 1M vectors):**

| Metric | Value |
|---|---|
| Search latency (top-10) | < 10ms |
| Recall@10 | > 95% |
| Index memory | ~6 GB |
| Insert throughput | ~5,000 vectors/second |

### Embedding Generation Pipeline

```python
class EmbeddingPipeline:
    def __init__(self):
        self.voyage_client = voyageai.Client(api_key=VOYAGE_API_KEY)
        self.batch_size = 64  # Voyage AI batch limit

    async def generate_embeddings(self, documents: list[Document]) -> list[Embedding]:
        """
        Generate embeddings for a batch of documents using Voyage AI.
        """
        results = []

        for batch in chunked(documents, self.batch_size):
            texts = [self._prepare_text(doc) for doc in batch]

            response = self.voyage_client.embed(
                texts=texts,
                model="voyage-finance-2",
                input_type="document"  # "query" for search queries
            )

            for doc, embedding in zip(batch, response.embeddings):
                results.append(Embedding(
                    source_type=doc.type,
                    source_id=doc.id,
                    content=doc.text[:2000],  # Truncate for storage
                    embedding=embedding,
                    metadata={
                        "ticker": doc.ticker,
                        "date": doc.date.isoformat(),
                        "title": doc.title
                    }
                ))

        return results

    def _prepare_text(self, doc: Document) -> str:
        """
        Prepare document text for embedding. Prefix with type-specific context.
        """
        prefixes = {
            "news": f"Financial news about {doc.ticker}: ",
            "sec_filing": f"SEC filing ({doc.filing_type}) for {doc.ticker}: ",
            "stock_profile": f"Company profile for {doc.ticker}: ",
            "earnings_transcript": f"Earnings call transcript for {doc.ticker} Q{doc.quarter} {doc.year}: "
        }
        prefix = prefixes.get(doc.type, "")
        return prefix + doc.text
```

### Search API

```python
async def semantic_search(
    query: str,
    source_type: str | None = None,
    ticker: str | None = None,
    limit: int = 10,
    ef_search: int = 128
) -> list[SearchResult]:
    """
    Perform semantic search across financial documents.
    """
    # Generate query embedding (note: input_type="query" for asymmetric search)
    query_embedding = voyage_client.embed(
        texts=[query],
        model="voyage-finance-2",
        input_type="query"
    ).embeddings[0]

    # Build SQL with optional filters
    filters = []
    params = [query_embedding, limit]

    if source_type:
        filters.append(f"source_type = ${len(params) + 1}")
        params.append(source_type)

    if ticker:
        filters.append(f"metadata->>'ticker' = ${len(params) + 1}")
        params.append(ticker)

    where_clause = f"WHERE {' AND '.join(filters)}" if filters else ""

    sql = f"""
        SET hnsw.ef_search = {ef_search};
        SELECT id, source_type, source_id, content, metadata,
               1 - (embedding <=> $1::vector) AS similarity
        FROM embeddings
        {where_clause}
        ORDER BY embedding <=> $1::vector
        LIMIT $2;
    """

    return await db.fetch(sql, *params)
```

### Use Cases

| Use Case | How It Works |
|---|---|
| **Find Similar Stocks** | Embed stock profile (sector, financials, description) and find nearest neighbors. Returns stocks with similar business models and characteristics. |
| **Related News Search** | User selects an article; system finds semantically similar articles across time. Useful for tracking developing stories. |
| **SEC Filing Search** | Semantic search across 10-K, 10-Q, 8-K filings. Find specific risk factors, revenue discussions, or management commentary. |
| **AI Chat Context** | When users ask questions, retrieve relevant documents as context for the LLM (RAG pattern). |
| **Earnings Transcript Search** | Search across earnings call transcripts for mentions of specific topics (e.g., "AI spending," "margin guidance"). |

### Cost Estimate

- Voyage AI pricing: ~$0.10 per 1M tokens
- Average document: ~500 tokens
- 10,000 new documents/day = 5M tokens/day = $0.50/day
- Search queries: ~$0.05/day (query embeddings)
- **Total: ~$17/month** (extremely cost-effective)

---

## 11. Temporal.io Workflows

### Purpose

Temporal.io serves as the backbone for orchestrating all ML pipelines. It provides durable execution, automatic retries, visibility, and scheduling — eliminating the need to build custom workflow infrastructure.

### Why Temporal

| Challenge | Temporal Solution |
|---|---|
| ML pipeline steps can fail (API errors, timeouts) | Automatic retry with configurable policies |
| Long-running processes need state tracking | Durable execution with full state persistence |
| Need to schedule periodic tasks (daily digest, feature computation) | Built-in cron scheduling |
| Complex dependencies between pipeline steps | Workflow-as-code with explicit ordering |
| Observability into pipeline status | Temporal Web UI + metrics export |
| Exactly-once semantics | Built into Temporal's execution model |

### Workflow Definitions

#### News Sentiment Workflow

```go
// Go workflow definition
func NewsSentimentWorkflow(ctx workflow.Context, article Article) (SentimentResult, error) {
    options := workflow.ActivityOptions{
        StartToCloseTimeout: 30 * time.Second,
        RetryPolicy: &temporal.RetryPolicy{
            InitialInterval:    time.Second,
            BackoffCoefficient: 2.0,
            MaximumInterval:    30 * time.Second,
            MaximumAttempts:    3,
        },
    }
    ctx = workflow.WithActivityOptions(ctx, options)

    // Step 1: Deduplicate
    var isDuplicate bool
    err := workflow.ExecuteActivity(ctx, DeduplicateArticle, article).Get(ctx, &isDuplicate)
    if err != nil {
        return SentimentResult{}, err
    }
    if isDuplicate {
        return SentimentResult{Skipped: true, Reason: "duplicate"}, nil
    }

    // Step 2: Extract tickers
    var tickers []string
    err = workflow.ExecuteActivity(ctx, ExtractTickers, article).Get(ctx, &tickers)
    if err != nil {
        return SentimentResult{}, err
    }

    // Step 3: Analyze sentiment (calls Python ML service via gRPC)
    var sentiment SentimentAnalysis
    err = workflow.ExecuteActivity(ctx, AnalyzeSentimentActivity, article, tickers).Get(ctx, &sentiment)
    if err != nil {
        return SentimentResult{}, err
    }

    // Step 4: Generate embedding
    var embeddingID string
    err = workflow.ExecuteActivity(ctx, GenerateEmbedding, article).Get(ctx, &embeddingID)
    if err != nil {
        // Non-critical — log and continue
        workflow.GetLogger(ctx).Warn("Embedding generation failed", "error", err)
    }

    // Step 5: Store results
    err = workflow.ExecuteActivity(ctx, StoreSentimentResult, sentiment, embeddingID).Get(ctx, nil)
    if err != nil {
        return SentimentResult{}, err
    }

    // Step 6: Evaluate alerts
    err = workflow.ExecuteActivity(ctx, EvaluateAlerts, sentiment).Get(ctx, nil)
    if err != nil {
        workflow.GetLogger(ctx).Warn("Alert evaluation failed", "error", err)
    }

    return SentimentResult{
        ArticleID:  article.ID,
        Tickers:    tickers,
        Sentiment:  sentiment,
        EmbeddingID: embeddingID,
    }, nil
}
```

#### Daily Digest Workflow

```go
func DailyDigestWorkflow(ctx workflow.Context, digestType string) error {
    options := workflow.ActivityOptions{
        StartToCloseTimeout: 5 * time.Minute,
        RetryPolicy: &temporal.RetryPolicy{
            MaximumAttempts: 2,
        },
    }
    ctx = workflow.WithActivityOptions(ctx, options)

    // Step 1: Fetch all active users
    var users []User
    err := workflow.ExecuteActivity(ctx, FetchActiveUsers).Get(ctx, &users)
    if err != nil {
        return err
    }

    // Step 2: Fetch market data (shared across all users)
    var marketData MarketData
    err = workflow.ExecuteActivity(ctx, FetchMarketData, digestType).Get(ctx, &marketData)
    if err != nil {
        return err
    }

    // Step 3: Generate digests in parallel (batched)
    batchSize := 50
    for i := 0; i < len(users); i += batchSize {
        batch := users[i:min(i+batchSize, len(users))]

        var futures []workflow.Future
        for _, user := range batch {
            future := workflow.ExecuteActivity(ctx, GenerateUserDigest, user, marketData, digestType)
            futures = append(futures, future)
        }

        // Wait for batch to complete
        for _, future := range futures {
            err := future.Get(ctx, nil)
            if err != nil {
                workflow.GetLogger(ctx).Error("Digest generation failed", "error", err)
            }
        }
    }

    return nil
}
```

### Activity Functions

Activities are the actual units of work. Each activity is a function that performs a specific task.

| Activity | Pipeline | Timeout | Max Retries |
|---|---|---|---|
| `DeduplicateArticle` | News Sentiment | 5s | 3 |
| `ExtractTickers` | News Sentiment | 5s | 3 |
| `AnalyzeSentimentActivity` | News Sentiment | 15s | 3 (with fallback model on 3rd retry) |
| `GenerateEmbedding` | News Sentiment | 10s | 2 |
| `StoreSentimentResult` | News Sentiment | 5s | 5 |
| `EvaluateAlerts` | News Sentiment | 5s | 2 |
| `FetchActiveUsers` | Daily Digest | 10s | 3 |
| `FetchMarketData` | Daily Digest | 30s | 3 |
| `GenerateUserDigest` | Daily Digest | 30s | 2 |
| `TranscribeAudioChunk` | Fed Transcription | 3s | 1 (real-time, no retry) |
| `AnalyzeTranscriptSegment` | Fed Transcription | 5s | 2 |
| `ComputeCorrelationMatrix` | Correlation | 60s | 3 |
| `DetectAnomalies` | Anomaly Detection | 10s | 2 |
| `ComputeTechnicalIndicators` | Feature Engineering | 120s | 3 |
| `ClassifyMarketRegime` | Feature Engineering | 30s | 2 |

### Retry Policies

```go
// Standard retry policy for API calls
var StandardRetryPolicy = &temporal.RetryPolicy{
    InitialInterval:        1 * time.Second,
    BackoffCoefficient:     2.0,
    MaximumInterval:        30 * time.Second,
    MaximumAttempts:        3,
    NonRetryableErrorTypes: []string{"InvalidInputError", "AuthenticationError"},
}

// Aggressive retry policy for critical storage operations
var StorageRetryPolicy = &temporal.RetryPolicy{
    InitialInterval:    500 * time.Millisecond,
    BackoffCoefficient: 1.5,
    MaximumInterval:    10 * time.Second,
    MaximumAttempts:    5,
}

// No-retry policy for real-time operations
var RealTimeRetryPolicy = &temporal.RetryPolicy{
    MaximumAttempts: 1,
}
```

### Scheduling

| Workflow | Schedule | Trigger |
|---|---|---|
| News Sentiment | Continuous | Event-driven (new article in Redpanda) |
| Morning Digest | Cron: `0 11 * * 1-5` (7 AM ET) | Scheduled |
| Closing Digest | Cron: `30 20 * * 1-5` (4:30 PM ET) | Scheduled |
| Feature Engineering (daily) | Cron: `15 20 * * 1-5` (4:15 PM ET) | Scheduled |
| Feature Engineering (intraday) | Every 1 minute | Scheduled (market hours only) |
| Correlation Matrix | Every 5 minutes | Scheduled (market hours only) |
| Anomaly Detection | Continuous | Event-driven (price/volume updates) |
| Fed Transcription | Manual start | Event-triggered (Fed event calendar) |
| Earnings Prediction | Cron: `0 10 * * 1-5` (6 AM ET) | Scheduled (earnings season) |

### Monitoring

Temporal provides a web UI and metrics for workflow monitoring:

- **Workflow execution history:** Full audit trail of every step
- **Failed workflow investigation:** Stack traces, input/output for each activity
- **Latency tracking:** P50, P95, P99 per workflow type
- **Throughput metrics:** Workflows started/completed per minute
- **Queue depth:** Pending activities per task queue

Metrics are exported to Prometheus and visualized in Grafana alongside application metrics.

---

## 12. Infrastructure

### Python ML Service Deployment

The Python ML service runs as a separate container, decoupled from the Go backend.

```dockerfile
# Dockerfile for Python ML service
FROM python:3.12-slim AS base

# Install system dependencies
RUN apt-get update && apt-get install -y --no-install-recommends \
    build-essential \
    && rm -rf /var/lib/apt/lists/*

# Install Python dependencies
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

# Copy application code
COPY . /app
WORKDIR /app

# gRPC server port
EXPOSE 50051

# Health check
HEALTHCHECK --interval=30s --timeout=5s --retries=3 \
    CMD python -c "import grpc; channel = grpc.insecure_channel('localhost:50051'); stub = ...; stub.HealthCheck(...)"

CMD ["python", "-m", "stoa_ml.server"]
```

**Key Dependencies:**

```
# requirements.txt (key packages)
grpcio==1.62.0
grpcio-tools==1.62.0
anthropic==0.42.0          # Claude API
openai==1.60.0             # GPT-4o fallback
voyageai==0.3.2            # Embedding generation
numpy==1.26.4
pandas==2.2.1
scikit-learn==1.4.1
xgboost==2.0.3
lightgbm==4.3.0
pandas-ta==0.3.14b1        # Technical indicators
deepgram-sdk==3.5.0        # Transcription
temporalio==1.4.0           # Temporal Python SDK
prometheus-client==0.21.0   # Metrics
structlog==24.1.0           # Structured logging
```

### gRPC Interface Definition

```protobuf
// stoa_ml.proto — shared between Go and Python
syntax = "proto3";

package stoa.ml.v1;

message SentimentRequest {
    string article_id = 1;
    string article_text = 2;
    string source = 3;
    repeated string pre_extracted_tickers = 4;
}

message SentimentResponse {
    string article_id = 1;
    repeated TickerSentiment sentiments = 2;
    string model_used = 3;
    int32 latency_ms = 4;
}

message TickerSentiment {
    string ticker = 1;
    int32 sentiment_score = 2;
    string sentiment_label = 3;
    float confidence = 4;
    repeated string key_themes = 5;
    string summary = 6;
    string market_impact = 7;
}

message EmbeddingRequest {
    string text = 1;
    string source_type = 2;
    string source_id = 3;
    map<string, string> metadata = 4;
}

message EmbeddingResponse {
    string embedding_id = 1;
    repeated float embedding = 2;
    int32 dimensions = 3;
}
```

### Scaling Strategy

| Component | Scaling Approach | Triggers |
|---|---|---|
| Python ML Service | Horizontal pod autoscaling | CPU > 70% or gRPC queue depth > 100 |
| Temporal Workers (Go) | Horizontal scaling | Task queue depth > 50 |
| Temporal Workers (Python) | Horizontal scaling | Activity queue depth > 50 |
| Embedding Generation | Batch processing | Queue size (batch every 60s or 64 docs) |
| LLM API Calls | Rate limiting + queuing | Provider rate limits (Claude: 4000 RPM) |

**Resource Allocation:**

| Service | CPU (request/limit) | Memory (request/limit) | Replicas (min/max) |
|---|---|---|---|
| Python ML Service | 2 / 4 cores | 4 GB / 8 GB | 2 / 8 |
| Temporal Worker (Go) | 1 / 2 cores | 512 MB / 1 GB | 2 / 10 |
| Temporal Worker (Python) | 1 / 2 cores | 2 GB / 4 GB | 2 / 6 |

### Cost Summary (Monthly Estimates)

| Component | Cost | Notes |
|---|---|---|
| Claude 4.5 Sonnet (News) | $900 | 10K articles/day |
| Claude 4.5 Sonnet (Digest) | $3,000 | 10K users, 2x daily |
| Claude 4.5 Sonnet (Fed) | $50 | ~30-40 events/year |
| Claude 4.5 Sonnet (Chat) | $500 | Estimated, usage-dependent |
| GPT-4o (fallback) | $50 | < 2% of traffic |
| Deepgram Nova-3 | $100 | ~30-40 hours/year |
| Voyage AI Embeddings | $17 | 10K docs/day |
| Compute (ML Service) | $800 | 2-8 pods on cloud |
| Temporal Cloud | $200 | Managed Temporal |
| **Total ML/AI** | **~$5,600/month** | Scales with user count |

### Monitoring & Observability

All ML pipelines export metrics to a unified observability stack:

- **Metrics:** Prometheus (latency, throughput, error rate, model usage, cost)
- **Logs:** Structured JSON logs via structlog, shipped to centralized logging
- **Traces:** OpenTelemetry distributed traces across Go <-> Python <-> external APIs
- **Dashboards:** Grafana dashboards for each pipeline
- **Alerts:** PagerDuty integration for critical pipeline failures

**Key Metrics Tracked:**

| Metric | Alert Threshold |
|---|---|
| Sentiment pipeline latency P95 | > 8 seconds |
| Sentiment pipeline error rate | > 5% |
| Daily digest generation completion | < 95% of users served by 7:15 AM |
| Fed transcription latency | > 5 seconds |
| Model fallback rate | > 10% |
| Embedding generation backlog | > 1,000 pending |
| gRPC error rate | > 2% |
| Temporal workflow failure rate | > 3% |

---

## Appendix: Model Selection Matrix

| Task | Primary Model | Fallback | Selection Rationale |
|---|---|---|---|
| News Sentiment | Claude 4.5 Sonnet | GPT-4o | Superior structured output, financial understanding |
| Fed Transcript Analysis | Claude 4.5 Sonnet | GPT-4o | Best nuance detection for policy language |
| Daily Digest Generation | Claude 4.5 Sonnet | GPT-4o | Best writing quality, tone consistency |
| AI Chat | Claude 4.5 Sonnet | GPT-4o | Best conversational quality |
| Earnings Surprise Prediction | XGBoost (custom) | LightGBM | Tabular data, interpretable features |
| Market Regime Classification | LightGBM (custom) | Random Forest | Fast inference, good with mixed features |
| Anomaly Detection | Isolation Forest + Z-Score | - | Unsupervised, no labeled data needed |
| Correlation Regime | Random Forest (custom) | - | Classification on correlation matrix features |
| Embeddings | Voyage AI voyage-finance-2 | OpenAI text-embedding-3-large | Financial domain optimization |
| Transcription | Deepgram Nova-3 | Whisper large-v3 | Best real-time accuracy, financial vocabulary |
