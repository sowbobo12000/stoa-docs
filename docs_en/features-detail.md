# Stoa -- Feature Specifications

> **Version**: 1.0.0
> **Last Updated**: 2026-02-17
> **Authors**: Stoa Platform Team
> **Status**: Production

---

## Table of Contents

1. [Real-Time Stock Charts](#1-real-time-stock-charts)
2. [Real-Time Options Chain](#2-real-time-options-chain)
3. [AI News Analysis](#3-ai-news-analysis)
4. [Fed/FOMC Analysis](#4-fedfomc-analysis)
5. [Cross-Asset Correlation Matrix](#5-cross-asset-correlation-matrix)
6. [Technical Indicators](#6-technical-indicators)
7. [Unusual Options Activity Scanner](#7-unusual-options-activity-scanner)
8. [Dark Pool Flow Tracking](#8-dark-pool-flow-tracking)
9. [Insider Trading Tracker](#9-insider-trading-tracker)
10. [Earnings Calendar](#10-earnings-calendar)
11. [Economic Calendar](#11-economic-calendar)
12. [AI Daily Digest](#12-ai-daily-digest)
13. [Portfolio Tracker](#13-portfolio-tracker)
14. [Smart Alerts](#14-smart-alerts)
15. [Subscription Tier Summary](#15-subscription-tier-summary)

---

## 1. Real-Time Stock Charts

### Description

The charting engine is the centerpiece of the Stoa platform. It provides interactive, real-time price charts for all US-listed equities, ETFs, and major indices. Charts update in real-time during market hours via WebSocket and support multiple timeframes, chart types, and drawing tools.

### Tier Availability

| Capability | Free | Starter | Pro | Elite |
|-----------|------|---------|-----|-------|
| Timeframes | D, W, M | 15m, 1h, 4h, D, W, M | 1m, 5m, 15m, 1h, 4h, D, W, M | All + custom |
| Real-time updates | 15-min delayed | Real-time | Real-time | Real-time |
| Chart types | Line only | Candlestick, Line | All types | All types |
| Drawing tools | None | Basic (trendline, horizontal) | Full suite | Full suite + templates |
| Max open charts | 1 | 4 | 8 | Unlimited |
| Historical data | 3 months | 1 year | 5 years | 20 years |

### Data Sources

| Source | Data | Protocol |
|--------|------|----------|
| Polygon.io | OHLCV bars, real-time trades | WebSocket + REST |
| QuestDB | Historical bars (cached/aggregated) | PostgreSQL wire protocol |
| Stoa Compute | Technical indicator overlays | Internal gRPC |

### UI Wireframe Description

The chart occupies the main content area (approximately 70% of the viewport width on desktop). The layout is:

- **Top bar**: Symbol search input (left), timeframe selector buttons (1m through M), chart type dropdown (candlestick/line/area), indicator button (+), fullscreen toggle (right).
- **Main chart area**: Price chart with Y-axis (price) on the right side, X-axis (time) at the bottom. Crosshair follows cursor showing price and time. Last price is highlighted with a horizontal dashed line extending to the Y-axis label.
- **Volume subplot**: Below the main chart, a bar chart showing volume. Green bars for up candles, red bars for down candles. Height is proportional to volume. This subplot takes approximately 20% of the chart height.
- **Drawing toolbar**: Vertical toolbar on the left edge of the chart. Tools include: crosshair, trendline, horizontal line, vertical line, rectangle, Fibonacci retracement, text annotation, measure tool, eraser.
- **Chart legend**: Top-left overlay showing OHLCV values for the candle under the cursor.

On mobile (iOS), the chart is full-width. The timeframe selector is a horizontally scrollable pill bar. Drawing tools are accessed via a floating action button. Landscape orientation triggers a fullscreen chart mode with minimal chrome.

### Technical Implementation Notes

- **Library**: TradingView Lightweight Charts v5.x rendered in a `WKWebView` on iOS, native `<canvas>` on web. The library is loaded from a local bundle (no CDN dependency) for offline capability.
- **Data format**: Bars are delivered as `{ time: number, open: number, high: number, low: number, close: number, volume: number }`. Time is a Unix timestamp in seconds (UTC).
- **Real-time updates**: A single WebSocket connection per symbol delivers trade-level updates. The client aggregates trades into the current bar locally. On bar close, the server sends a confirmed bar to reconcile any client-side discrepancies.
- **Rendering performance**: The chart targets 60fps during pan/zoom operations. For symbols with 20+ years of daily data (~5,000 bars), all bars are loaded and the library handles virtualized rendering. For intraday timeframes, data is fetched in chunks (1 month at a time) with lazy loading on scroll.
- **State management**: Chart state (timeframe, indicators, drawings) is persisted to `SwiftData` (iOS) or `localStorage` (web) so the user returns to their last configuration.

### Edge Cases

- **Pre/post-market hours**: Extended hours data is shown as a shaded region. Extended hours bars use the same OHLCV schema but with a reduced volume subplot to reflect thinner liquidity.
- **Stock splits**: Historical prices are adjusted using Polygon.io's split-adjusted data. The chart shows a vertical annotation line at the split date with the split ratio (e.g., "4:1 split").
- **Halted trading**: When a stock is halted (LULD, news, etc.), the real-time feed stops. The chart shows a "HALTED" badge near the last price label. The badge clears when trading resumes.
- **Symbol changes/delistings**: Ticker changes (e.g., FB to META) are handled by maintaining a symbol alias table. Delisted symbols show historical data but display a "Delisted" warning.
- **Low-liquidity stocks**: For stocks with very thin volume, candle wicks may appear exaggerated. The chart automatically switches to a line chart when the bid-ask spread exceeds 2% to avoid misleading visual patterns.

---

## 2. Real-Time Options Chain

### Description

The options chain view displays a comprehensive, real-time table of all listed options contracts for a given underlying symbol. It includes all five Greeks (Delta, Gamma, Theta, Vega, Rho), implied volatility, open interest, volume, and bid/ask prices. An IV surface visualization provides a 3D view of implied volatility across strikes and expirations.

### Tier Availability

| Capability | Free | Starter | Pro | Elite |
|-----------|------|---------|-----|-------|
| Access | None | View only (delayed) | Full real-time | Full real-time |
| Greeks display | N/A | Delta only | All Greeks | All Greeks + custom models |
| IV surface | N/A | N/A | View only | Interactive + export |
| Unusual activity | N/A | N/A | Highlighting | Highlighting + alerts |
| Expirations shown | N/A | Next 2 | All | All + LEAPS |
| Historical chain data | N/A | None | 30 days | 2 years |

### Data Sources

| Source | Data | Update Frequency |
|--------|------|-----------------|
| Polygon.io (OPRA) | Quotes, volume, OI | Real-time (streaming) |
| Stoa Options Engine | Greeks, IV | Computed per tick |
| CBOE | IV index reference | 15-min delayed (free), real-time (paid) |

### UI Wireframe Description

The options chain screen is divided into three sections:

- **Header**: Underlying symbol, current price, daily change, and a row of expiration date buttons (horizontally scrollable). The nearest expiration is selected by default. A filter row allows filtering by strike range (e.g., +/- 10 strikes from ATM), moneyness (ITM/OTM/All), and minimum volume.
- **Chain table**: A two-panel table with Calls on the left and Puts on the right, sharing a center column for the Strike price. Each side shows columns: Last, Bid, Ask, Volume, OI, IV, Delta, Gamma, Theta, Vega. The at-the-money (ATM) strike is highlighted with a distinct background color. In-the-money rows have a subtle shading. Rows with unusual activity (volume > 3x average OI) are flagged with an indicator icon.
- **IV Surface** (expandable panel): A 3D surface plot with Strike on the X-axis, Expiration on the Y-axis, and IV on the Z-axis. The surface uses a color gradient from blue (low IV) to red (high IV). Users can rotate and zoom the surface. On mobile, this is a 2D heatmap instead of a 3D surface.

### Technical Implementation Notes

- **Greeks computation**: Greeks are computed server-side using a Black-Scholes model with continuous dividend yield adjustment. For American-style options, the binomial tree model (Cox-Ross-Rubinstein, 200 steps) is used when the dividend yield exceeds 2%. Results are cached for 1 second and served to all clients requesting the same contract.
- **IV computation**: Implied volatility is computed by inverting the Black-Scholes formula using the Newton-Raphson method (max 100 iterations, tolerance 1e-8). When the market price is below the intrinsic value (arbitrage), IV is reported as 0 with a warning flag.
- **WebSocket delivery**: Options chain updates are delivered as delta patches (only changed fields) to minimize bandwidth. A full snapshot is sent on initial subscription and every 60 seconds as a reconciliation checkpoint.
- **IV surface rendering**: Uses Plotly.js (web) or SceneKit (iOS) for 3D rendering. The surface is recalculated every 5 seconds using a cubic spline interpolation across the strike/expiration grid.

### Edge Cases

- **Zero-volume contracts**: Contracts with zero volume and zero OI are hidden by default. Users can toggle to show all contracts.
- **Expired options**: On expiration day (3rd Friday), contracts transition from "active" to "expired" at 4:00 PM ET. The chain view removes expired contracts after market close.
- **Weekly vs. monthly expirations**: Weekly options are labeled with a "W" suffix. Monthly options use the standard labeling. LEAPS (>1 year expiration) are grouped in a separate section.
- **Split-adjusted strikes**: After a stock split, option strikes are adjusted (e.g., a 4:1 split on a $200 strike becomes a $50 strike with 4x the contract multiplier). The chain view displays the adjusted values with a footnote.

---

## 3. AI News Analysis

### Description

The AI News Analysis feature aggregates financial news from multiple sources and applies real-time sentiment analysis using large language models. Each article is scored on a 1-10 scale (1 = extremely bearish, 10 = extremely bullish) for each relevant ticker. Source credibility is weighted to reduce the impact of low-quality or clickbait articles. Users see a sentiment trend chart overlaid on the price chart, enabling correlation of news sentiment with price movements.

### Tier Availability

| Capability | Free | Starter | Pro | Elite |
|-----------|------|---------|-----|-------|
| News feed | Top 10 per day (delayed) | Real-time, all sources | Real-time, all sources | Real-time + proprietary |
| Sentiment scores | None | Per-article | Per-article + trend chart | All + entity-level |
| Source credibility | N/A | Basic (2 tiers) | Full (5 tiers) | Full + custom weighting |
| Historical sentiment | N/A | 7 days | 90 days | Unlimited |
| Entity extraction | N/A | N/A | Key entities | Full NER + relationships |
| Alerts | N/A | N/A | Sentiment drop alerts | Custom threshold alerts |
| AI summary | N/A | N/A | Daily summary | Real-time per-ticker summary |

### Data Sources

| Source | Type | Credibility Tier |
|--------|------|-----------------|
| Reuters | Wire service | 5 (Highest) |
| Bloomberg | Wire service | 5 |
| Associated Press | Wire service | 5 |
| Wall Street Journal | Publication | 4 |
| Financial Times | Publication | 4 |
| CNBC | Broadcast/digital | 3 |
| Seeking Alpha | Community/editorial | 2 |
| Benzinga | Aggregator | 2 |
| Yahoo Finance | Aggregator | 2 |
| Reddit (r/wallstreetbets, r/stocks) | Social | 1 |
| StockTwits | Social | 1 |

### UI Wireframe Description

The news analysis screen has three panels:

- **Sentiment trend** (top): A line chart showing the 7-day weighted sentiment score (Y-axis: 1-10) for the selected ticker. A shaded band shows the 25th-75th percentile range across all covered tickers for context. Vertical markers indicate high-impact news events.
- **News feed** (middle): A scrollable list of articles, each showing: publication time (relative, e.g., "2h ago"), source logo and name, headline, sentiment badge (color-coded: green 7-10, yellow 4-6, red 1-3), and extracted entities as tags (e.g., "CEO", "Earnings", "FDA"). Clicking an article expands an AI-generated summary and key takeaways without leaving the app.
- **Sentiment heatmap** (bottom): A grid showing sentiment scores for the user's watchlist symbols over the past 7 days. Each cell is color-coded. This provides at-a-glance watchlist-level sentiment.

### Technical Implementation Notes

- **Sentiment pipeline**: Articles are ingested via RSS, API (Benzinga, Polygon news), and web scraping (with rate limits). Each article is sent to GPT-4o-mini with a standardized prompt that outputs a JSON response: `{"score": 7.2, "reasoning": "...", "entities": [...], "tickers": ["AAPL"]}`. Processing latency target: <5 seconds per article.
- **Source credibility weighting**: The displayed "weighted sentiment" is calculated as: `weighted_score = sum(score_i * credibility_i) / sum(credibility_i)` across all articles in the time window.
- **Real-time delivery**: New articles and their scores are pushed to connected clients via WebSocket. The client maintains a local ring buffer of the last 100 articles per symbol.
- **Entity extraction**: GPT-4o-mini extracts named entities (people, organizations, products, regulatory bodies) and classifies them. For Elite tier, a secondary NER model (fine-tuned spaCy) provides relationship extraction (e.g., "Tim Cook [CEO of] Apple").
- **Embedding generation**: Each article is also embedded via `text-embedding-3-small` and stored in pgvector for semantic search. This powers the AI assistant's ability to answer questions like "What happened with AAPL last week?"

### Edge Cases

- **Duplicate articles**: Wire service articles are often republished by multiple outlets. Deduplication uses a combination of headline similarity (Jaccard index > 0.7) and entity overlap. Only the highest-credibility source is scored; duplicates are linked but not re-scored.
- **Multilingual content**: Non-English articles are translated to English via GPT-4o-mini before scoring. The original language is noted in metadata.
- **Retracted articles**: If a source retracts or significantly corrects an article, the sentiment score is recalculated and the historical trend is updated. Retraction events are flagged in the UI.
- **Market-moving rumors**: Unverified rumors from low-credibility sources (tier 1-2) are flagged with a "Rumor" badge and excluded from the weighted sentiment calculation by default. Users can opt to include them.
- **After-hours news**: Articles published outside market hours are timestamped and shown with a "Pre-market" or "After-hours" label. Their sentiment impact is attributed to the next trading session.

---

## 4. Fed/FOMC Analysis

### Description

The Fed/FOMC Analysis feature provides real-time monitoring and analysis of Federal Reserve communications, including FOMC meetings, Fed Chair press conferences, speeches by Federal Reserve governors, and Fedspeak from regional bank presidents. The system transcribes live speeches using AI, scores their market impact, and maintains a historical database of Fed actions and their market effects.

### Tier Availability

| Capability | Free | Starter | Pro | Elite |
|-----------|------|---------|-----|-------|
| FOMC meeting summaries | Post-meeting (1h delay) | Real-time summary | Real-time + live transcript | Real-time + sentiment scoring |
| Speech transcription | N/A | N/A | Live transcript | Live + real-time impact scoring |
| Dot plot visualization | Static (latest) | Static | Interactive + historical | Interactive + projection models |
| Rate probability calculator | CME FedWatch link | Basic (next meeting) | Full (12 months) | Full + custom scenarios |
| Historical Fed actions | Last 5 meetings | 2 years | 10 years | Full history (1990+) |
| Market impact scoring | N/A | N/A | Per-event | Per-sentence + real-time |

### Data Sources

| Source | Data | Access Method |
|--------|------|--------------|
| Federal Reserve (federalreserve.gov) | Statements, minutes, dot plot | Web scraping + RSS |
| C-SPAN / YouTube | Live speech audio | Stream URL extraction + audio capture |
| Deepgram | Speech-to-text transcription | Streaming API |
| OpenAI Whisper | Backup transcription | Local inference (fallback) |
| CME Group | Fed funds futures | API |
| Stoa AI | Market impact scoring | Internal GPT-4o pipeline |

### UI Wireframe Description

The Fed Analysis screen has a tabbed layout:

- **Live tab** (during events): Full-width live transcript with real-time text appearing sentence by sentence. Each sentence has a small inline sentiment indicator (hawk/dove/neutral icon). A sidebar shows the real-time "Hawk-Dove Meter" -- a gauge from -10 (extremely dovish) to +10 (extremely hawkish) that updates with each sentence. Below the transcript, a mini chart shows SPY and TLT price action synchronized to the transcript timeline.
- **Dot Plot tab**: Interactive scatter chart showing each FOMC member's rate projection for the current year, next year, and two years out. Historical dot plots are overlaid with reduced opacity. The median and mean projections are highlighted. Users can hover over dots to see (anonymized) individual projections.
- **Rate Probabilities tab**: A table showing the probability of each rate outcome (hold, +25bp, +50bp, -25bp, etc.) for each upcoming FOMC meeting. Probabilities are derived from Fed funds futures prices. A line chart shows how probabilities have changed over the past 30 days.
- **History tab**: Timeline of all FOMC meetings and major Fed speeches. Each event shows the date, action taken (if any), market impact score, and SPY return in the 24 hours following. Expandable details show the full statement diff (additions in green, removals in red).

### Technical Implementation Notes

- **Live transcription pipeline**: Audio is captured from the live stream URL (typically C-SPAN YouTube stream) using `yt-dlp` for extraction. The audio stream is piped to Deepgram's streaming API for real-time transcription (< 500ms latency). Whisper serves as a fallback if Deepgram is unavailable or if accuracy drops below a threshold.
- **Market impact scoring**: Each transcribed sentence is classified by GPT-4o as hawkish, dovish, or neutral, with a confidence score. The cumulative hawk-dove meter is a weighted moving average of sentence-level scores, with more recent sentences weighted higher.
- **Dot plot data extraction**: The dot plot PDF is downloaded from the Fed's website, parsed using `pdfplumber` (Python microservice), and the coordinates of each dot are extracted via image analysis (GPT-4V as a backup for OCR edge cases).
- **Rate probability calculation**: Probabilities are derived from the 30-day Fed funds futures contracts using the standard CME FedWatch methodology: `P(hike) = (implied_rate - current_target) / 0.25`.
- **Statement diffing**: FOMC statements are compared word-by-word using a modified Longest Common Subsequence algorithm. The diff is rendered with inline additions (green) and deletions (red), similar to a Git diff.

### Edge Cases

- **Unscheduled Fed communications**: Emergency rate decisions or unscheduled speeches trigger an urgent alert to all Pro/Elite users. The system monitors the Fed's RSS feed and Twitter account for unexpected announcements.
- **Transcription errors**: Proper nouns (e.g., "quantitative tightening", "dot plot") are added to a custom dictionary for Deepgram. The transcript is post-processed with GPT-4o-mini to correct financial terminology errors.
- **Multiple speakers**: During press conferences (Q&A), the transcript differentiates between the Fed Chair and journalists using speaker diarization. Only the Chair's statements are scored for the hawk-dove meter.
- **Market closure during events**: When Fed events occur outside US market hours, the market impact is measured against S&P 500 futures (ES) and Treasury futures (ZN) instead of cash equities.

---

## 5. Cross-Asset Correlation Matrix

### Description

The Cross-Asset Correlation Matrix visualizes the rolling correlation between a configurable set of assets spanning equities, indices, bonds, volatility, currencies, and commodities. It helps users identify regime changes, diversification opportunities, and cross-asset contagion effects. The matrix updates daily using historical return data.

### Tier Availability

| Capability | Free | Starter | Pro | Elite |
|-----------|------|---------|-----|-------|
| Access | N/A | Basic (5 assets) | Full (20 assets) | Full (50+ assets) |
| Rolling windows | N/A | 30d only | 30d, 60d, 90d | Custom windows + tick-level |
| Custom asset selection | N/A | No (preset) | Yes | Yes + custom indices |
| Correlation breakdowns | N/A | N/A | By sector | By factor, sector, regime |
| Historical playback | N/A | N/A | 1 year | 10 years |
| Export | N/A | N/A | CSV | CSV, JSON, API |

### Data Sources

| Asset Class | Symbols | Source |
|------------|---------|--------|
| Equities | Any US-listed stock/ETF | Polygon.io |
| Indices | SPX, NDX, DJIA, RUT | Polygon.io |
| Bonds | TLT, IEF, SHY, HYG, LQD | Polygon.io |
| Volatility | VIX, VVIX | CBOE / Polygon.io |
| Currencies | DXY, EUR/USD, USD/JPY | Polygon.io Forex |
| Commodities | GLD, SLV, USO, UNG | Polygon.io |

### UI Wireframe Description

The correlation matrix screen consists of:

- **Control bar** (top): Asset selector (multi-select dropdown with search), rolling window selector (30d/60d/90d buttons), date range picker (for historical analysis), and a "Correlation Mode" toggle (Pearson / Spearman).
- **Heatmap** (center): An N x N grid where each cell represents the correlation between two assets. The color scale ranges from dark red (-1.0, strong negative correlation) through white (0.0, no correlation) to dark blue (+1.0, strong positive correlation). Hovering over a cell shows a tooltip with the exact correlation value, the R-squared, and a sparkline of the rolling correlation over the selected window. The diagonal is always 1.0 (self-correlation) and is grayed out.
- **Detail panel** (right sidebar, expandable): When a cell is clicked, the detail panel shows: a scatter plot of the two assets' daily returns, the rolling correlation over time (line chart), and a summary of the current regime (e.g., "SPY-TLT correlation has shifted from -0.42 to +0.18 over the past 30 days, indicating a potential regime change").
- **Preset buttons**: Quick-select presets like "Macro Dashboard" (SPY, TLT, DXY, VIX, GLD), "Tech vs. Macro" (QQQ, TLT, DXY, BTC-USD), "Sector Rotation" (XLK, XLF, XLE, XLV, XLI, XLU).

### Technical Implementation Notes

- **Correlation computation**: Pearson correlation is computed using daily log returns over the rolling window. The formula is standard: `r = cov(X, Y) / (std(X) * std(Y))`. For Spearman rank correlation, returns are rank-transformed first.
- **Matrix updates**: The correlation matrix is recomputed daily at market close (4:15 PM ET) by the `stoa-scheduler`. For Pro/Elite users, intraday updates using 5-minute returns are available on demand.
- **Rendering**: The heatmap uses D3.js (web) or a custom SwiftUI `Canvas` view (iOS). Color interpolation uses the RdBu (Red-Blue) diverging color map from ColorBrewer for accessibility.
- **Performance**: For a 50x50 matrix, computation requires 1,225 unique correlation pairs. Each pair uses a rolling window of daily returns (max 252 days for 90d). Total computation time is <100ms on the server.

### Edge Cases

- **Missing data**: If an asset has missing data for a day (holiday, halt), that day is excluded from all pairs involving that asset. The effective window size is noted in the tooltip.
- **Low-variance assets**: When an asset has near-zero variance in the window (e.g., a money market ETF), correlation is undefined. These cells are displayed as gray with a "N/A" label.
- **Regime detection**: The detail panel uses a hidden Markov model (2 states) to classify the correlation time series into "high correlation" and "low correlation" regimes. Regime transitions are highlighted on the rolling correlation chart.
- **Currency-adjusted correlations**: For international assets, users can toggle between USD-denominated and local-currency returns. The default is USD-denominated.

---

## 6. Technical Indicators

### Description

Stoa provides a comprehensive library of technical analysis indicators that can be overlaid on the price chart or displayed in separate panels below the chart. Indicators are computed server-side for consistency and delivered via the same WebSocket connection as price data. Users can configure indicator parameters and save custom presets.

### Tier Availability

| Capability | Free | Starter | Pro | Elite |
|-----------|------|---------|-----|-------|
| Available indicators | SMA, EMA (2 total) | 6 indicators | All indicators | All + custom formulas |
| Simultaneous indicators | 1 | 3 | 8 | Unlimited |
| Parameter customization | N/A | Basic | Full | Full + saved presets |
| Multi-timeframe analysis | N/A | N/A | 2 timeframes | Unlimited |

### Supported Indicators

#### Overlay Indicators (rendered on the price chart)

| Indicator | Full Name | Default Parameters | Description |
|-----------|-----------|-------------------|-------------|
| **SMA** | Simple Moving Average | Period: 20 | Arithmetic mean of closing prices over N periods. Commonly used periods: 20, 50, 100, 200. |
| **EMA** | Exponential Moving Average | Period: 20 | Weighted moving average giving more weight to recent prices. Multiplier: `2 / (period + 1)`. |
| **Bollinger Bands** | Bollinger Bands | Period: 20, StdDev: 2 | Upper band = SMA + (StdDev * N), Lower band = SMA - (StdDev * N). Middle band = SMA. |
| **VWAP** | Volume Weighted Average Price | Reset: Daily | Cumulative (typical price * volume) / cumulative volume. Resets at market open. |
| **Fibonacci** | Fibonacci Retracements | Manual anchor points | Horizontal lines at 23.6%, 38.2%, 50%, 61.8%, 78.6% retracement levels between two user-selected price points. |

#### Separate Panel Indicators (rendered below the price chart)

| Indicator | Full Name | Default Parameters | Description |
|-----------|-----------|-------------------|-------------|
| **RSI** | Relative Strength Index | Period: 14 | Momentum oscillator (0-100). Overbought > 70, Oversold < 30. Uses Wilder's smoothing. |
| **MACD** | Moving Average Convergence Divergence | Fast: 12, Slow: 26, Signal: 9 | MACD Line = EMA(12) - EMA(26). Signal Line = EMA(9) of MACD. Histogram = MACD - Signal. |
| **Stochastic** | Stochastic Oscillator | %K Period: 14, %D Period: 3 | %K = (Close - Low14) / (High14 - Low14) * 100. %D = SMA(3) of %K. |
| **ATR** | Average True Range | Period: 14 | Smoothed average of true range (max of: High-Low, abs(High-PrevClose), abs(Low-PrevClose)). Measures volatility. |
| **OBV** | On-Balance Volume | N/A | Cumulative volume where volume is added on up days and subtracted on down days. Measures buying/selling pressure. |

### UI Wireframe Description

- **Indicator selector**: Accessed via the "+" button in the chart toolbar. Opens a searchable modal with all available indicators grouped by type (Trend, Momentum, Volatility, Volume). Each indicator has a brief description and a small preview thumbnail.
- **Overlay indicators**: Rendered directly on the price chart as colored lines (SMA, EMA) or bands (Bollinger). Each indicator has a small legend entry in the top-left of the chart showing its name, parameters, and current value. Clicking the legend entry opens a parameter editor.
- **Separate panel indicators**: Rendered in panels below the price chart. Each panel has its own Y-axis and shares the X-axis with the price chart. Panels can be reordered by drag-and-drop and resized vertically. Overbought/oversold zones are shaded (e.g., RSI > 70 zone is light red, < 30 is light green).
- **Parameter editor**: A compact form that appears as a popover from the legend entry. Shows all configurable parameters with numeric inputs and a "Reset to Default" button. Changes are applied in real-time as the user types.

### Technical Implementation Notes

- **Server-side computation**: All indicators are computed on the `stoa-api` server in Go for consistency across platforms. The computation pipeline receives OHLCV data from QuestDB and outputs indicator values alongside the bar data. This ensures that all clients (iOS, web) see identical indicator values.
- **Incremental updates**: For real-time bars, indicators are updated incrementally. For example, SMA(20) requires only the new bar value and the dropped bar value, not a full recomputation. This keeps per-tick update latency under 1ms.
- **Multi-timeframe**: Pro/Elite users can overlay indicators from a higher timeframe onto a lower timeframe chart (e.g., Daily SMA(200) on a 15-minute chart). The server computes the higher-timeframe indicator and maps it to the lower-timeframe bars.
- **Custom formulas (Elite)**: Elite users can write custom indicators using a simplified expression language: `SMA(CLOSE, 20) + 2 * ATR(14)`. The expression parser supports basic arithmetic, built-in functions (SMA, EMA, MAX, MIN, ABS), and field references (OPEN, HIGH, LOW, CLOSE, VOLUME).

### Edge Cases

- **Insufficient data**: When the chart has fewer bars than the indicator period (e.g., SMA(200) on 50 bars of data), the indicator is not plotted for those early bars. A tooltip explains: "Insufficient data for the first 200 bars."
- **VWAP on non-daily timeframes**: VWAP is only meaningful for intraday charts and resets daily. On daily/weekly/monthly charts, VWAP is not available and the selector disables it with a note.
- **Fibonacci anchoring**: Fibonacci retracements require the user to select two anchor points (high and low). The system auto-detects the most recent swing high/low as default anchor suggestions, which the user can override.
- **Divergence detection**: The system automatically detects bullish/bearish divergences between price and RSI/MACD. Divergences are highlighted with a dashed line connecting the diverging peaks/troughs on both the price chart and the indicator panel.

---

## 7. Unusual Options Activity Scanner

### Description

The Unusual Options Activity (UOA) Scanner identifies options contracts with abnormally high volume relative to their open interest, large block trades, and sweep orders that may indicate institutional positioning. The scanner runs continuously during market hours and surfaces actionable signals to users.

### Tier Availability

| Capability | Free | Starter | Pro | Elite |
|-----------|------|---------|-----|-------|
| Access | N/A | N/A | Full scanner | Full + custom filters |
| Real-time alerts | N/A | N/A | Top 5 per day | Unlimited |
| Historical UOA | N/A | N/A | 7 days | 90 days |
| Block trade details | N/A | N/A | Size + direction | Full tape (price, exchange, time) |
| Sweep detection | N/A | N/A | Yes | Yes + sweep flow tracking |
| Custom screener | N/A | N/A | Basic filters | Advanced filters + saved screens |

### Data Sources

| Source | Data | Latency |
|--------|------|---------|
| Polygon.io (OPRA) | Real-time options trades | <100ms |
| CBOE | Reference data (OI, contract specs) | Updated daily (pre-market) |
| Stoa Compute Engine | UOA scoring and classification | <500ms from trade |

### UI Wireframe Description

The scanner screen features:

- **Filter bar** (top): Filters for minimum volume, minimum premium, trade type (block/sweep/all), sentiment (bullish/bearish/all), expiration range (weekly/monthly/LEAPS), and sector. A "Smart Filter" toggle shows only signals with a UOA score > 7.
- **Scanner table** (main area): A real-time updating table with columns: Time, Symbol, Strike, Exp, Type (C/P), Volume, OI, Vol/OI Ratio, Premium ($), Trade Type (Block/Sweep/Split), Sentiment (Bullish/Bearish), UOA Score (1-10). Rows appear at the top with a subtle animation as new signals are detected. Rows are color-coded: green background for bullish signals, red for bearish.
- **Detail drawer** (slide-in from right): Clicking a row opens a detail drawer showing: the full trade tape for that contract (all fills), the options chain context (surrounding strikes), the underlying stock chart with the trade time annotated, and a 30-day history of UOA for that symbol.
- **Aggregate view**: A secondary tab shows a summary table: Symbol, Total Call Premium, Total Put Premium, Call/Put Ratio, Net Sentiment, Top Signal. This summarizes the day's unusual activity by underlying symbol.

### Technical Implementation Notes

- **Volume/OI ratio detection**: A contract is flagged when its intraday volume exceeds 3x its open interest (OI). The threshold is configurable. OI is sourced from the previous day's end-of-day data.
- **Block trade detection**: A trade is classified as a "block" when it meets all of: single fill, size >= 100 contracts, and premium >= $100,000. Block trades are further classified as bullish (bought at ask or above) or bearish (sold at bid or below) using trade-and-quote (TAQ) analysis.
- **Sweep detection**: A sweep is identified when the same order is filled across multiple exchanges within a 1-second window with the same directional intent. Sweeps indicate urgency and are weighted higher in the UOA score.
- **UOA scoring algorithm**: Each signal is scored 1-10 based on: Volume/OI ratio (weight: 30%), premium size (20%), days to expiration (10%), trade type (20% -- sweeps score higher), and consistency with prior signals in the same symbol (20%).
- **Real-time delivery**: Signals are pushed to subscribed clients via WebSocket. The server maintains a sorted list of the day's signals, delivering new additions and score updates.

### Edge Cases

- **Market maker activity**: Large trades near the midpoint in highly liquid options (e.g., SPY, QQQ) are often market maker inventory management, not directional bets. The scanner applies a "market maker filter" that reduces the UOA score for trades with characteristics of hedging (delta-neutral pairs, inter-exchange spreads).
- **Earnings-related volume**: Options volume naturally spikes before earnings. The scanner adjusts its baseline expectations when a symbol has earnings within 5 trading days, increasing the volume threshold from 3x to 5x OI.
- **Options expiration week**: During opex week (especially Friday), closing transactions inflate volume. The scanner flags "closing" vs. "opening" transactions where determinable.
- **Illiquid options**: Very low OI contracts (< 10) can produce false positives with small absolute volume. A minimum OI threshold of 50 is applied (configurable).

---

## 8. Dark Pool Flow Tracking

### Description

The Dark Pool Flow Tracking feature monitors off-exchange trading activity reported via FINRA's Alternative Trading System (ATS) data. It shows block trade volume, dark pool percentage of total volume, and identifies potential institutional accumulation or distribution patterns. Dark pool data is inherently delayed (reported T+1 for ATS weekly data, real-time for individual prints via FINRA TRF).

### Tier Availability

| Capability | Free | Starter | Pro | Elite |
|-----------|------|---------|-----|-------|
| Access | N/A | N/A | Full | Full + raw data |
| Dark pool % chart | N/A | N/A | Daily resolution | Intraday resolution |
| Block trade feed | N/A | N/A | Summary (top 20) | Full feed |
| Institutional signals | N/A | N/A | Basic | Advanced + historical patterns |
| ATS venue breakdown | N/A | N/A | N/A | Full venue-level data |
| Historical data | N/A | N/A | 30 days | 2 years |

### Data Sources

| Source | Data | Frequency |
|--------|------|-----------|
| FINRA ATS Transparency Data | Weekly aggregate dark pool volume by symbol and ATS venue | Weekly (published Wednesday for prior week) |
| FINRA TRF (Trade Reporting Facility) | Individual off-exchange prints | Real-time (via Polygon.io consolidated tape) |
| Stoa Compute | Accumulation/distribution signals | Computed hourly |

### UI Wireframe Description

The dark pool screen includes:

- **Summary card row** (top): Cards showing: Today's Dark Pool Volume (absolute + % of total), 5-Day Average DP %, DP % Trend (up/down arrow vs. 20-day avg), and Institutional Signal (Accumulating / Distributing / Neutral).
- **Dark Pool % chart** (main): A dual-axis chart with price (line) on the left Y-axis and dark pool % (bar chart) on the right Y-axis. The X-axis is time (daily or intraday depending on tier). A 20-day moving average of DP % is shown as a dashed line. When DP % exceeds 45%, the bar is highlighted in blue to indicate elevated institutional activity.
- **Block trade table** (below chart): A table of significant dark pool prints showing: Time, Price, Size (shares), Dollar Value, and Price vs. NBBO (Above/At/Below). Trades are color-coded: blue for prints above midpoint (accumulation signal), orange for prints below midpoint (distribution signal).
- **ATS venue breakdown** (Elite only): A pie chart showing the distribution of dark pool volume by ATS venue (e.g., UBS ATS, Credit Suisse Crossfinder, MS Pool, etc.). Historical venue concentration trends are shown as a stacked area chart.

### Technical Implementation Notes

- **Dark pool identification**: Off-exchange trades are identified from the consolidated tape by exchange code. FINRA TRF trades that are not on any lit exchange are classified as dark pool. The classification is: `if exchange in ('FINRA_TRF', 'ATS') then dark_pool = true`.
- **Block trade threshold**: A dark pool print is classified as a "block" when it exceeds 10,000 shares or $200,000 in notional value. These thresholds are standard in industry practice.
- **Accumulation/Distribution signal**: The signal is computed using a modified Accumulation/Distribution Line formula adapted for dark pool data: `A/D = sum(((close - low) - (high - close)) / (high - low) * dp_volume)`. When the A/D line is rising while price is flat or declining, it signals institutional accumulation.
- **Data reconciliation**: Weekly FINRA ATS data is reconciled against real-time TRF data. Discrepancies (typically < 3%) are noted in the UI.

### Edge Cases

- **Low dark pool volume**: Some small-cap stocks have negligible dark pool activity. When DP volume is < 1% of total volume, the feature displays a "Low dark pool activity" message and does not generate signals.
- **ATS data lag**: FINRA ATS weekly data is published on Wednesday for the prior Monday-Friday period. The UI clearly labels the data as "as of [date]" to avoid confusion.
- **End-of-day prints**: A significant portion of dark pool volume is reported at market close (4:00 PM ET) as part of crossing sessions. The intraday chart shows this as a spike at close; the system annotates this as "Closing cross volume."
- **Regulatory changes**: FINRA periodically updates reporting requirements. The system is designed to adapt to schema changes in ATS data feeds.

---

## 9. Insider Trading Tracker

### Description

The Insider Trading Tracker monitors SEC Form 4 filings in real-time to surface insider buying and selling activity across all publicly traded companies. It detects cluster buying (multiple insiders buying within a short window), tracks insider performance (returns after insider trades), and identifies patterns that historically correlate with future stock performance.

### Tier Availability

| Capability | Free | Starter | Pro | Elite |
|-----------|------|---------|-----|-------|
| Access | N/A | Latest filings (24h delay) | Real-time filings | Real-time + analytics |
| Cluster buying alerts | N/A | N/A | Yes | Yes + customizable |
| Insider performance tracking | N/A | N/A | 3-month returns | Full history + benchmarking |
| Sector-level insider view | N/A | N/A | N/A | Yes |
| Historical data | N/A | 90 days | 2 years | 10 years |
| Custom filters | N/A | Basic (buy/sell) | Advanced (role, size) | Full + saved screens |

### Data Sources

| Source | Data | Latency |
|--------|------|---------|
| SEC EDGAR | Form 4 filings (XML) | Real-time (RSS feed polling every 60s) |
| Stoa Compute | Parsed transactions, performance tracking | <5 min from filing |
| OpenInsider (reference) | Cross-validation of parsed data | Daily |

### UI Wireframe Description

The insider tracker screen includes:

- **Filter bar** (top): Filters for transaction type (Buy/Sell/Exercise), insider role (CEO/CFO/Director/10% Owner), minimum transaction value, and symbol search. A "Cluster Buy" toggle shows only cluster buying events.
- **Filing feed** (main): A chronological feed of insider transactions showing: Filing Date, Symbol, Insider Name + Title, Transaction Type (green "BUY" or red "SELL" badge), Shares, Price, Total Value, and Shares Remaining (% of holding). Each entry has an expandable section showing the full Form 4 details and a mini chart with the trade date marked.
- **Cluster buying section**: A separate card section highlighting symbols with 3+ insiders buying within a 14-day window. Each cluster card shows: Symbol, number of insiders, total dollar value, and a list of the individual transactions.
- **Performance leaderboard**: A table showing the top-performing insider trades over the past 3/6/12 months. Columns: Symbol, Insider, Buy Date, Buy Price, Current Price, Return (%), and the S&P 500 return over the same period for comparison.

### Technical Implementation Notes

- **SEC EDGAR parsing**: Form 4 XML files are downloaded from the EDGAR full-text search RSS feed. The XML is parsed using Go's `encoding/xml` package with a custom struct mapping to the Form 4 schema. Derivative transactions (options exercises) are differentiated from non-derivative transactions (open market purchases/sales).
- **Transaction classification**: Each transaction is classified as: Open Market Buy, Open Market Sell, Option Exercise (and hold), Option Exercise (and sell), Gift, or Other. Only Open Market Buy and Sell are included in the main feed by default.
- **Cluster detection algorithm**: A cluster event is generated when 3 or more distinct insiders at the same company execute open market purchases within a rolling 14-day window. The detection runs on every new filing and checks against recent filings for the same symbol.
- **Performance tracking**: For each insider buy, the system tracks the stock's performance at 1-week, 1-month, 3-month, 6-month, and 1-year intervals. Performance is computed as total return vs. the S&P 500 (alpha). A daily job updates these performance numbers.
- **Deduplication**: Some insiders file amendments to Form 4 (Form 4/A). The system detects amendments by the filing accession number and replaces the original transaction record.

### Edge Cases

- **10b5-1 plans**: Pre-planned trades executed under 10b5-1 plans are often uninformative (they are scheduled, not discretionary). When a filing indicates a 10b5-1 plan (noted in footnotes), the transaction is flagged with a "Planned" badge and excluded from cluster detection.
- **Related entities**: Some insiders file through trusts, LLCs, or family members. The system attempts to link related entities to the same insider using the CIK (Central Index Key) and reporting owner information in the filing.
- **High-frequency filers**: Some insiders (particularly at financial firms) file frequently. The system has a configurable threshold to suppress notifications from insiders with more than 10 filings per month (likely systematic/planned activity).
- **Option exercises**: The exercise of stock options followed by an immediate sale (cashless exercise) is not a bearish signal. These transactions are classified separately and marked as "Exercise + Sell (Cashless)."

---

## 10. Earnings Calendar

### Description

The Earnings Calendar provides a forward-looking view of upcoming earnings announcements with AI-generated impact predictions, historical earnings surprise data, expected move calculations (derived from options pricing), and post-earnings drift analysis. It helps users prepare for earnings events and understand their potential market impact.

### Tier Availability

| Capability | Free | Starter | Pro | Elite |
|-----------|------|---------|-----|-------|
| Calendar view | Next 7 days | Next 30 days | Next 90 days | Full year |
| AI impact predictions | N/A | N/A | Confidence score only | Full analysis + rationale |
| Historical surprises | N/A | Last 4 quarters | 3 years | 10 years |
| Expected move | N/A | Straddle-derived | Full smile-adjusted | Custom scenario modeling |
| Post-earnings drift | N/A | N/A | 5-day drift | Full drift analysis (60 days) |
| Watchlist integration | N/A | Highlight only | Highlight + alerts | Highlight + alerts + auto-positions |

### Data Sources

| Source | Data | Frequency |
|--------|------|-----------|
| Polygon.io | Earnings dates, EPS estimates | Daily updates |
| SEC EDGAR | 8-K filings (actual results) | Real-time |
| Stoa AI | Impact predictions, drift analysis | Pre-earnings (updated daily) |
| Options Chain | Expected move computation | Real-time |

### UI Wireframe Description

The earnings calendar screen consists of:

- **Calendar grid** (main): A weekly view (default) or monthly view showing each trading day as a column. Each day lists the companies reporting earnings, separated into "Before Market Open (BMO)" and "After Market Close (AMC)" sections. Each entry shows: Symbol, Company Name, Expected EPS, and an AI Impact Score (1-5 stars). Watchlist symbols are highlighted with a distinct border.
- **Earnings detail modal** (on click): Shows a comprehensive earnings preview: Company summary, consensus EPS estimate, revenue estimate, whisper number (if available), expected move (from options), historical earnings surprise chart (bar chart: actual vs. estimate for the past 8 quarters), post-earnings day-1 returns for the past 8 quarters, and the AI's impact prediction with a written rationale.
- **Expected move calculator**: A standalone tool (accessible from the detail modal or as a sidebar widget) that computes the expected move using the nearest weekly straddle price: `Expected Move = Straddle Price / Current Price * 100%`. A visual bar shows the expected range overlaid on the current price.
- **Post-earnings drift chart**: After earnings are reported, the modal updates to show: actual EPS, surprise %, and a chart of the stock's performance over the following 60 trading days compared to the historical average drift for similar surprise magnitudes.

### Technical Implementation Notes

- **AI impact prediction**: For each upcoming earnings event, GPT-4o analyzes: the company's recent news sentiment, options-implied expected move, historical earnings patterns (does the stock typically beat? by how much?), sector trends, and guidance expectations. The output is a structured prediction: `{"impact_score": 4, "direction": "bullish", "confidence": 0.72, "rationale": "..."}`.
- **Expected move calculation**: The expected move is derived from the at-the-money straddle expiring immediately after earnings: `EM = (ATM_Call_Ask + ATM_Put_Ask) / 2`. For a more accurate estimate, the smile-adjusted method uses the full IV surface to compute the probability distribution.
- **Post-earnings drift**: The drift analysis uses historical data to compute the average cumulative abnormal return (CAR) over 1, 5, 10, 20, and 60 trading days following earnings, segmented by surprise magnitude (large beat, small beat, in-line, small miss, large miss).
- **Date verification**: Earnings dates are cross-referenced between Polygon.io, Nasdaq earnings calendar, and company IR pages. When sources disagree, the most recent source is used and the uncertainty is noted.

### Edge Cases

- **Date changes**: Companies occasionally change their earnings date. The system monitors for changes and sends an alert to users who have the symbol on their watchlist.
- **Pre-announcements**: Some companies pre-announce results before the official earnings date. Pre-announcements are tracked as separate events and linked to the corresponding earnings date.
- **Multiple share classes**: Companies like Alphabet (GOOG/GOOGL) or Berkshire (BRK.A/BRK.B) have multiple share classes. Earnings are shown once under the primary ticker with a note about the other class.
- **Non-standard reporting**: Some companies report non-GAAP metrics that differ significantly from GAAP EPS. The system displays both GAAP and non-GAAP estimates where available, clearly labeled.

---

## 11. Economic Calendar

### Description

The Economic Calendar tracks major macroeconomic data releases and events, including CPI, Non-Farm Payrolls, FOMC meetings, GDP, retail sales, housing data, and more. Each event includes consensus forecasts, historical data, and a market impact scoring system. The calendar integrates with the cross-asset correlation matrix to show how economic releases have historically affected different asset classes.

### Tier Availability

| Capability | Free | Starter | Pro | Elite |
|-----------|------|---------|-----|-------|
| Calendar view | Next 7 days (high impact only) | Next 30 days | Full calendar | Full + custom events |
| Market impact scoring | N/A | Basic (H/M/L) | Quantitative score | Score + historical analysis |
| Historical data comparison | N/A | Previous value only | 2 years of history | 10 years + statistical analysis |
| Consensus tracking | N/A | Current consensus | Consensus evolution over time | Full + whisper numbers |
| Asset impact analysis | N/A | N/A | SPY impact only | Multi-asset impact |
| Alerts | N/A | N/A | 15 min before release | Customizable + instant results |

### Data Sources

| Source | Data | Frequency |
|--------|------|-----------|
| Forex Factory | Event dates, forecasts | Daily |
| Trading Economics | Historical data, consensus evolution | Daily |
| BLS (Bureau of Labor Statistics) | CPI, NFP, PPI | Real-time (on release) |
| BEA (Bureau of Economic Analysis) | GDP, PCE | Real-time (on release) |
| Federal Reserve | FOMC dates, Fed Funds rate | Updated per meeting |

### UI Wireframe Description

The economic calendar screen features:

- **Weekly strip** (top): A horizontal strip showing the next 7 days with small dots indicating events (red = high impact, yellow = medium, gray = low). Clicking a day scrolls the main calendar to that day.
- **Event list** (main): Grouped by day, each event shows: Scheduled time (ET), Event Name (e.g., "CPI Year-over-Year"), Impact badge (High/Medium/Low with color coding), Previous value, Forecast value, Actual value (blank until released, then animated in with green/red coloring based on beat/miss), and a "Surprise" column showing the deviation from forecast.
- **Event detail panel** (expandable): Clicking an event expands a detail panel showing: A line chart of historical values (actual vs. forecast) for the past 2 years, a bar chart of surprises (actual - forecast), the market reaction to each historical release (SPY return in the 1-hour and 1-day following), and an AI-generated analysis of the current release's significance.
- **Countdown timer**: For upcoming high-impact events, a countdown timer (HH:MM:SS) is displayed prominently. When the timer hits zero, the actual value is shown as soon as the data source publishes it (typically within 2 seconds of the official release time).

### Technical Implementation Notes

- **Event scheduling**: Economic events are scheduled in advance (typically 6-12 months out). The calendar is pre-populated from Forex Factory's annual schedule and updated weekly for any changes.
- **Real-time data capture**: For major releases (CPI, NFP, GDP), a dedicated microservice monitors the official government source (BLS, BEA) with sub-second polling starting 5 seconds before the scheduled release time. The first captured value is immediately pushed to all connected clients.
- **Market impact scoring**: Each event category has a base impact score (e.g., CPI = 9, NFP = 9, GDP = 8, Retail Sales = 6). The actual impact score is adjusted by: surprise magnitude (larger surprise = higher impact), market conditions (higher VIX = higher impact), and proximity to FOMC meetings (events closer to FOMC are higher impact because they influence rate expectations).
- **Historical analysis**: For each event, the system stores the actual value, forecast, previous value, and the market's reaction (SPY, TLT, DXY, GLD returns at +5min, +1h, +1d, +1w). This enables statistical analysis like "In the last 20 CPI releases that beat expectations by > 0.2%, SPY averaged -0.8% on the day."

### Edge Cases

- **Revised data**: Many economic indicators are revised in subsequent months (e.g., NFP revisions). The system stores both the initial release and all revisions, clearly labeling which is which.
- **Schedule changes**: Government shutdowns, holidays, or exceptional circumstances can delay releases. The system monitors official sources for schedule changes and updates the calendar in real-time.
- **Multi-component releases**: Some releases have multiple components (e.g., CPI headline, CPI core, CPI MoM, CPI YoY). Each component is listed as a separate event but grouped under a parent event.
- **Global events**: While the focus is US economic data, major global events (ECB rate decisions, China PMI, Japan CPI) are included when they historically impact US markets significantly.

---

## 12. AI Daily Digest

### Description

The AI Daily Digest generates personalized, AI-written market summaries twice daily: a morning brief (delivered pre-market, 7:00 AM ET) and a closing summary (delivered post-market, 4:30 PM ET). Each digest is personalized to the user's watchlist and portfolio holdings, covering key movers, sector rotation signals, upcoming catalysts, and actionable insights.

### Tier Availability

| Capability | Free | Starter | Pro | Elite |
|-----------|------|---------|-----|-------|
| Morning brief | N/A | Generic (not personalized) | Personalized to watchlist | Personalized + portfolio-specific |
| Closing summary | N/A | N/A | Personalized | Personalized + P&L attribution |
| Key movers analysis | N/A | Top 5 market movers | Top 10 + watchlist movers | Comprehensive + sector breakdown |
| Sector rotation | N/A | N/A | Weekly signals | Daily signals + historical patterns |
| Delivery method | N/A | In-app only | In-app + email | In-app + email + push summary |
| Historical digests | N/A | 7 days | 30 days | Unlimited |

### Data Sources

| Source | Data | Used In |
|--------|------|---------|
| QuestDB stock_quotes | Price data, volume | Key movers, performance |
| QuestDB news_articles | Sentiment scores | News summary |
| PostgreSQL watchlists | User watchlist symbols | Personalization |
| PostgreSQL portfolios | User holdings | P&L attribution |
| Polygon.io | Pre-market data, earnings calendar | Morning brief |
| Stoa AI Pipeline | Generated content | All sections |

### UI Wireframe Description

The digest is displayed as a card-based reading experience:

- **Header card**: Date, market status (e.g., "Markets open in 2h 15m"), and overnight futures summary (ES, NQ, YM with % change and arrow).
- **Market overview card**: A 3-sentence summary of overall market conditions. Includes a mini heatmap of sector performance (11 S&P sectors).
- **Your watchlist card**: A table of the user's watchlist symbols with columns: Symbol, Last Price, Change (%), Pre-Market Change (morning) or Day's Change (closing), and a 1-sentence AI note for any symbol with significant news.
- **Key movers card**: The top 5 gainers and losers (by % change) across the broader market, each with a 1-sentence explanation of the move.
- **Sector rotation card**: A visualization showing money flow between sectors over the past 5 days. Sectors gaining relative strength are highlighted in green; sectors losing relative strength are in red. A 2-sentence AI commentary explains the rotation trend.
- **Upcoming catalysts card**: Events in the next 24 hours that could impact the user's watchlist: earnings, economic releases, FDA decisions, ex-dividend dates.
- **Portfolio summary card** (Pro/Elite, closing digest only): Today's P&L (absolute + %), top contributors and detractors, and a comparison to the S&P 500.

### Technical Implementation Notes

- **Generation pipeline**: The digest is generated by a scheduled job (`stoa-scheduler`) that runs at 6:45 AM ET (morning) and 4:15 PM ET (closing). The pipeline: (1) Aggregates data from all sources, (2) Constructs a structured prompt with the user's watchlist and portfolio context, (3) Calls GPT-4o to generate each section, (4) Validates the output (fact-checks price data against QuestDB), (5) Stores the digest, (6) Delivers via push/email/in-app.
- **Personalization at scale**: Digests are not generated individually for each user. Instead, the system generates "building blocks" (market overview, sector analysis, per-ticker summaries for the top 500 stocks) and assembles personalized digests by combining relevant blocks. This reduces API costs by approximately 95% compared to per-user generation.
- **Fact-checking**: After generation, a validation step cross-references any price or percentage mentioned in the text against QuestDB data. Discrepancies > 1% trigger a regeneration of that section.
- **Email delivery**: Emails are sent via AWS SES with a responsive HTML template. The template is designed for dark mode compatibility in email clients that support it.
- **Push notification summary**: The push notification contains a 1-sentence highlight (e.g., "AAPL up 3.2% on strong iPhone sales data. Your portfolio gained $1,240 today."). Tapping the notification deep-links to the full digest in the app.

### Edge Cases

- **Empty watchlist**: Users with no watchlist symbols receive a generic market overview digest. The digest includes a CTA: "Add symbols to your watchlist for personalized insights."
- **Market holidays**: On market holidays, the morning brief is replaced with a "Markets Closed" notice and a weekly recap. No closing digest is generated.
- **Extreme market events**: On days with extreme market moves (>3% SPY move), the digest adds a "Market Alert" section at the top with context and historical comparison of similar moves.
- **New users**: Users who signed up in the past 24 hours receive a welcome digest that explains the format and includes a tutorial on setting up their watchlist.
- **Time zone handling**: Digests are generated in ET but delivered according to the user's timezone preference. A user in PST receives the morning brief at 4:00 AM PT (still 7:00 AM ET).

---

## 13. Portfolio Tracker

### Description

The Portfolio Tracker allows users to create and manage virtual portfolios by manually entering trades. It calculates realized and unrealized P&L, provides allocation visualizations (pie chart and treemap), compares performance against benchmarks (S&P 500, QQQ, or custom), and computes risk metrics including beta, Sharpe ratio, and maximum drawdown. This is a tracking tool, not a brokerage connection -- users input their trades manually.

### Tier Availability

| Capability | Free | Starter | Pro | Elite |
|-----------|------|---------|-----|-------|
| Number of portfolios | 1 | 3 | 10 | Unlimited |
| Holdings per portfolio | 10 | 30 | 100 | Unlimited |
| P&L tracking | Unrealized only | Realized + unrealized | Full + tax lot tracking | Full + tax optimization |
| Allocation visualization | Pie chart only | Pie + treemap | All visualizations | All + custom groupings |
| Benchmark comparison | N/A | S&P 500 only | S&P 500, QQQ, custom | Multiple simultaneous |
| Risk metrics | N/A | Beta only | Beta, Sharpe, Max DD | Full suite + Monte Carlo |
| Transaction history | Last 30 | Last 100 | Unlimited | Unlimited + export |
| Dividends/splits | N/A | Automatic | Automatic + reinvestment | Full corporate actions |

### Data Sources

| Source | Data | Purpose |
|--------|------|---------|
| PostgreSQL (portfolios, holdings, transactions) | User-entered trades | Core data |
| Polygon.io | Real-time prices | Mark-to-market |
| QuestDB stock_quotes | Historical prices | Performance charting |
| Stoa Compute | Risk metrics, benchmarking | Analytics |

### UI Wireframe Description

The portfolio tracker has a tabbed layout:

- **Overview tab**: A summary dashboard showing: Total Value, Total Cost, Total Return ($ and %), and Day's Change ($ and %) at the top. Below, a line chart shows portfolio value over time (configurable: 1W, 1M, 3M, 6M, 1Y, YTD, All) with the benchmark overlaid as a dashed line. Below the chart, the allocation section shows a pie chart (by holding) and a treemap (by sector) side by side.
- **Holdings tab**: A table showing all current holdings: Symbol, Name, Shares, Avg Cost, Current Price, Market Value, Unrealized P&L ($ and %), Day's Change ($ and %), % of Portfolio, and a 30-day sparkline. The table is sortable by any column. A summary row at the bottom shows portfolio totals.
- **Transactions tab**: A chronological list of all transactions: Date, Symbol, Type (Buy/Sell), Shares, Price, Total Cost, and Notes (user-entered). An "Add Transaction" button opens a form to enter new trades.
- **Risk tab**: A dashboard of risk metrics: Portfolio Beta (vs. S&P 500), Sharpe Ratio (annualized, using 3-month T-bill as risk-free rate), Maximum Drawdown (peak-to-trough % decline), Volatility (annualized standard deviation of daily returns), and a correlation table of all holdings. For Elite users, a Monte Carlo simulation section shows 1,000 simulated 1-year return paths with percentile bands (10th, 25th, 50th, 75th, 90th).
- **Add transaction modal**: Fields for Symbol (with autocomplete), Type (Buy/Sell/Dividend/Split), Date (defaults to today), Shares, Price per Share (auto-populated with current price), and Notes (optional).

### Technical Implementation Notes

- **P&L calculation**: Unrealized P&L = (Current Price - Avg Cost) * Shares. Realized P&L is computed using FIFO (First-In, First-Out) by default. When a sell transaction is recorded, the system matches it against the earliest buy lots and computes the gain/loss. Elite users can switch to specific lot identification or LIFO.
- **Mark-to-market**: Portfolio values are updated in real-time during market hours via WebSocket price feeds. After hours, the last closing price is used. The system re-marks all holdings every 15 seconds and pushes the updated portfolio value to the client.
- **Benchmark comparison**: The portfolio's time-weighted return (TWR) is compared against the benchmark's total return (including dividends) over the same period. TWR accounts for the timing of cash flows (deposits/withdrawals via buy/sell transactions).
- **Risk metrics computation**:
  - **Beta**: `Cov(Portfolio Returns, Market Returns) / Var(Market Returns)` using 252-day daily returns.
  - **Sharpe Ratio**: `(Annualized Portfolio Return - Risk-Free Rate) / Annualized Portfolio Volatility`. Risk-free rate is sourced from the 3-month T-bill yield.
  - **Max Drawdown**: Maximum peak-to-trough percentage decline in portfolio value over the measurement period.
  - **Monte Carlo**: 1,000 simulations using the portfolio's mean return and covariance matrix with Cholesky decomposition for correlated random walks.
- **Dividend handling**: When a dividend is recorded for a holding, the system creates a `dividend` transaction with the dividend amount. Dividends can be marked as reinvested (DRIP), in which case a corresponding `buy` transaction is automatically generated.

### Edge Cases

- **Partial shares**: The system supports fractional shares down to 0.00000001 (8 decimal places). This accommodates brokerage platforms that offer fractional trading.
- **Stock splits**: When a stock split is detected (via Polygon.io corporate actions API), the system prompts the user to confirm the split and automatically adjusts the shares and average cost of the affected holding.
- **Delisted stocks**: Holdings in delisted stocks are marked as "Delisted" and their value is frozen at the last traded price. Users can manually mark them as worthless ($0) via a "Write Off" transaction.
- **Empty portfolio**: A newly created portfolio with no transactions shows a welcome state with instructions on how to add the first trade. No charts or metrics are displayed.
- **Currency**: All values are in USD. International stocks listed on US exchanges (ADRs) are tracked at their USD price. Currency conversion for foreign exchanges is out of scope for v1.

---

## 14. Smart Alerts

### Description

Smart Alerts allow users to set up automated notifications triggered by market conditions. Alerts span six categories: price, volume, news sentiment, technical signals, earnings, and custom compound alerts. Alerts can be delivered via push notification, email, or in-app notification. Each alert is evaluated in real-time (or near-real-time depending on the data source) and can be configured as one-shot (triggers once then deactivates) or recurring.

### Tier Availability

| Capability | Free | Starter | Pro | Elite |
|-----------|------|---------|-----|-------|
| Total active alerts | 3 | 15 | 50 | Unlimited |
| Alert types | Price only | Price, Volume | All types | All + compound alerts |
| Delivery channels | In-app only | In-app + push | In-app + push + email | All channels + webhook |
| Recurring alerts | N/A | N/A | Yes | Yes + scheduled suppression |
| Alert history | Last 10 | Last 50 | 90 days | Unlimited |
| Response time | ~5 min | ~1 min | ~15 sec | ~5 sec (priority queue) |

### Alert Types

#### 14.1 Price Alerts

| Sub-type | Condition | Example |
|----------|-----------|---------|
| Price Above | `price > target` | "Alert me when AAPL crosses above $200" |
| Price Below | `price < target` | "Alert me when TSLA drops below $150" |
| Percentage Change | `abs(pct_change) > threshold` | "Alert me when NVDA moves more than 5% in a day" |
| Price Range Exit | `price < lower OR price > upper` | "Alert me when SPY exits the 490-510 range" |

**Condition JSONB Examples**:

```json
// Price Above
{"target": 200.00}

// Price Below
{"target": 150.00}

// Percentage Change
{"pct": 5.0, "window": "1d"}

// Price Range Exit
{"lower": 490.00, "upper": 510.00}
```

#### 14.2 Volume Alerts

| Sub-type | Condition | Example |
|----------|-----------|---------|
| Volume Spike | `current_volume > avg_volume * multiplier` | "Alert me when GME volume exceeds 3x average" |
| Volume Threshold | `current_volume > threshold` | "Alert me when AAPL volume exceeds 100M shares" |

**Condition JSONB Examples**:

```json
// Volume Spike
{"multiplier": 3.0, "avg_window": "20d"}

// Volume Threshold
{"threshold": 100000000}
```

#### 14.3 News Sentiment Alerts

| Sub-type | Condition | Example |
|----------|-----------|---------|
| Sentiment Drop | `weighted_sentiment < threshold` | "Alert me when AAPL sentiment drops below 3" |
| Sentiment Surge | `weighted_sentiment > threshold` | "Alert me when TSLA sentiment rises above 8" |
| Breaking News | Any new article from tier 4-5 source | "Alert me on breaking news for MSFT" |

**Condition JSONB Examples**:

```json
// Sentiment Drop
{"below": 3.0, "source": "all"}

// Sentiment Surge
{"above": 8.0, "source": "tier_4_5"}

// Breaking News
{"source": "tier_4_5", "type": "breaking"}
```

#### 14.4 Technical Signal Alerts

| Sub-type | Condition | Example |
|----------|-----------|---------|
| RSI Overbought/Oversold | `RSI > 70 or RSI < 30` | "Alert me when AAPL RSI drops below 30" |
| MACD Crossover | `MACD crosses above/below Signal` | "Alert me on NVDA MACD bullish crossover" |
| Moving Average Cross | `SMA(50) crosses SMA(200)` | "Alert me on SPY golden cross" |
| Bollinger Band Breakout | `price > upper_band or price < lower_band` | "Alert me when TSLA breaks above Bollinger Band" |

**Condition JSONB Examples**:

```json
// RSI Oversold
{"indicator": "rsi", "period": 14, "threshold": 30, "direction": "below"}

// MACD Bullish Crossover
{"indicator": "macd", "fast": 12, "slow": 26, "signal": 9, "crossover": "bullish"}

// Golden Cross (SMA 50 crosses above SMA 200)
{"indicator": "sma_cross", "fast_period": 50, "slow_period": 200, "crossover": "bullish"}

// Bollinger Band Breakout
{"indicator": "bollinger", "period": 20, "stddev": 2, "breakout": "upper"}
```

#### 14.5 Earnings Alerts

| Sub-type | Condition | Example |
|----------|-----------|---------|
| Upcoming Earnings | `N days before earnings` | "Alert me 3 days before AAPL earnings" |
| Earnings Released | `actual EPS published` | "Alert me when MSFT reports earnings" |
| Earnings Surprise | `surprise_pct > threshold` | "Alert me on any earnings beat > 10%" |

**Condition JSONB Examples**:

```json
// Upcoming Earnings (3 days before)
{"days_before": 3}

// Earnings Released
{"event": "earnings_released"}

// Earnings Surprise
{"surprise_pct": 10.0, "direction": "beat"}
```

#### 14.6 Compound Alerts (Elite Only)

Compound alerts combine multiple conditions with AND/OR logic:

```json
{
    "operator": "AND",
    "conditions": [
        {"type": "price_above", "target": 200.00},
        {"type": "volume_spike", "multiplier": 2.0},
        {"type": "technical_signal", "indicator": "rsi", "threshold": 70, "direction": "above"}
    ]
}
```

### UI Wireframe Description

The alerts screen has two sections:

- **Active alerts** (top): A list of active alerts grouped by symbol. Each alert shows: Symbol, Alert Type (icon + label), Condition (human-readable summary, e.g., "AAPL price above $200"), Status (Active/Triggered with timestamp), and toggle switch to activate/deactivate. A "Create Alert" button opens the creation form.
- **Alert history** (bottom): A chronological list of triggered alerts showing: Triggered At (timestamp), Symbol, Alert Type, Condition, and the market data at trigger time (e.g., "AAPL hit $201.30 at 2:15 PM ET"). Each entry has a "Recreate" button to quickly set up the same alert again.
- **Create alert form**: Step 1: Select symbol (autocomplete search). Step 2: Select alert type (visual cards for each type). Step 3: Configure condition (dynamic form based on type). Step 4: Select delivery channels (push, email, in-app checkboxes). Step 5: Choose one-shot or recurring. Step 6: Review and activate.

### Technical Implementation Notes

- **Alert evaluation engine**: The alert engine is a dedicated Go service (`stoa-alerter`) that subscribes to real-time price feeds (WebSocket from Polygon.io) and evaluates all active price/volume alerts against each tick. The engine maintains an in-memory index of active alerts keyed by symbol for O(1) lookup.
- **Evaluation frequency by type**:
  - Price alerts: every tick (real-time)
  - Volume alerts: every 1 minute (aggregated)
  - News sentiment alerts: on every new article (event-driven)
  - Technical signal alerts: every 1 minute (recomputed)
  - Earnings alerts: daily check (scheduled)
- **Delivery pipeline**: When an alert triggers, the engine publishes a message to a Redis pub/sub channel. The delivery service (`stoa-notifier`) consumes from this channel and dispatches to the appropriate channels:
  - **Push**: APNs (iOS) via HTTP/2 provider API, FCM (Android/web) via Admin SDK.
  - **Email**: AWS SES with a pre-compiled HTML template.
  - **In-app**: WebSocket push to connected clients; stored in PostgreSQL for retrieval on next app open.
  - **Webhook** (Elite): POST request to a user-configured URL with a signed JSON payload.
- **Rate limiting**: To prevent alert spam, a per-user rate limit of 60 alerts per hour is enforced. If exceeded, alerts are queued and delivered in batch every 5 minutes.
- **Priority queuing**: Elite users' alerts are evaluated on a priority queue, ensuring <5 second response times even during high-load periods (e.g., FOMC announcements).

### Edge Cases

- **Price gaps**: A stock may gap past the alert target (e.g., alert at $200, stock opens at $210 after earnings). The alert triggers on the first available price that satisfies the condition, even if that price is significantly past the target. The notification includes the actual trigger price.
- **Alert fatigue**: Recurring percentage change alerts (e.g., "alert on 2% move") can trigger multiple times in volatile markets. The system enforces a configurable cooldown period (default: 1 hour) between recurring triggers.
- **Pre/post-market**: By default, alerts evaluate only during regular market hours (9:30 AM - 4:00 PM ET). Users can opt in to extended hours evaluation for price alerts.
- **Stale data**: If the WebSocket feed is disconnected, the alert engine pauses evaluation and resumes on reconnection. No alerts are fired based on stale data. A "degraded service" indicator is shown in the app.
- **Symbol changes**: If a symbol changes (e.g., FB to META), alerts are automatically migrated to the new symbol. The user is notified of the change.

---

## 15. Subscription Tier Summary

| Feature | Free | Starter ($14.99/mo) | Pro ($39.99/mo) | Elite ($99.99/mo) |
|---------|------|---------------------|------------------|--------------------|
| Real-Time Charts | Delayed, daily only | Real-time, 15m+ | Real-time, 1m+ | All + custom |
| Options Chain | None | Delayed, limited | Real-time, full | Full + custom models |
| AI News Analysis | 10/day, no sentiment | Real-time, basic sentiment | Full sentiment + trends | Full + entity extraction |
| Fed/FOMC Analysis | Post-meeting summary | Real-time summary | Live transcript + scoring | Full suite |
| Correlation Matrix | None | 5 assets, 30d | 20 assets, multi-window | 50+ assets, custom |
| Technical Indicators | 2 indicators | 6 indicators | All indicators | All + custom formulas |
| UOA Scanner | None | None | Full scanner | Full + custom filters |
| Dark Pool Flow | None | None | Full tracking | Full + raw data |
| Insider Tracker | None | Delayed | Real-time + patterns | Full analytics |
| Earnings Calendar | 7-day view | 30-day + history | Full + AI predictions | Full + modeling |
| Economic Calendar | High impact only | 30-day view | Full + impact scoring | Full + analysis |
| AI Daily Digest | None | Generic morning brief | Personalized AM + PM | Full + P&L attribution |
| Portfolio Tracker | 1 portfolio, 10 holdings | 3 portfolios, 30 each | 10 portfolios, risk metrics | Unlimited + Monte Carlo |
| Smart Alerts | 3 price alerts | 15 alerts, 2 types | 50 alerts, all types | Unlimited + compound |
| AI Chat Queries | 5/day | 25/day | 100/day | Unlimited |
| Data History | 3 months | 1 year | 5 years | 20 years |

---

*End of Feature Specifications Document*
