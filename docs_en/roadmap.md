# Stoa — Development Roadmap

> **Last updated:** 2026-02-17
> **Status:** Living document — updated at each sprint retrospective
> **Owner:** Product & Engineering

---

## Table of Contents

1. [Executive Summary](#executive-summary)
2. [Phase 1 — MVP (Months 1-3)](#phase-1--mvp-months-1-3)
3. [Phase 2 — Mobile + Advanced AI (Months 4-6)](#phase-2--mobile--advanced-ai-months-4-6)
4. [Phase 3 — Pro Features (Months 7-9)](#phase-3--pro-features-months-7-9)
5. [Phase 4 — Scale & Monetize (Months 10-12)](#phase-4--scale--monetize-months-10-12)
6. [KPIs & Success Metrics](#kpis--success-metrics)
7. [Team Structure & Scaling](#team-structure--scaling)
8. [Risk Mitigation](#risk-mitigation)
9. [Technical Debt Management](#technical-debt-management)

---

## Executive Summary

Stoa is an AI-powered stock analysis platform designed to bring institutional-grade market intelligence to retail investors. The 12-month roadmap is divided into four phases, each building on the previous one:

| Phase | Months | Goal | Users Target |
|---|---|---|---|
| **Phase 1: MVP** | 1-3 | Core backend + Web dashboard + basic data pipeline | 50 beta testers |
| **Phase 2: Mobile + AI** | 4-6 | iOS + Android apps + advanced AI features | 500 beta users |
| **Phase 3: Pro Features** | 7-9 | Options, dark pool, institutional-grade features | 2,000 users (public launch) |
| **Phase 4: Scale** | 10-12 | Full monetization, marketing, scaling infrastructure | 10,000 paid subscribers |

**Total estimated investment:** 12 months of engineering effort with a team scaling from 3 to 10 engineers.

---

## Phase 1 — MVP (Months 1-3)

**Goal:** Deliver a functional web-based stock analysis platform with real-time data, basic AI features, and a working subscription system. Validate core assumptions with 50 beta testers.

---

### Month 1: Foundation

**Theme:** Build the scaffolding. Every service running locally and in CI/CD.

#### Infrastructure & DevOps
- [ ] Set up monorepo structure (or multi-repo with clear boundaries)
- [ ] CI/CD pipeline: GitHub Actions for all services (lint, test, build, deploy)
- [ ] Docker Compose for local development (all services)
- [ ] Staging environment on cloud provider (single node to minimize cost)
- [ ] Infrastructure-as-code: Terraform for cloud resources
- [ ] Secrets management (Vault or cloud-native solution)

#### Database & Storage
- [ ] PostgreSQL schema design and initial migration
  - Users, subscriptions, watchlists, portfolios
  - News articles, sentiment results
  - Alerts, notifications
- [ ] QuestDB setup for time-series data
  - OHLCV candles, tick data
  - Technical indicators
- [ ] Valkey (Redis-compatible) cache layer setup
- [ ] Database migration tooling (golang-migrate)

#### Go Backend
- [ ] Project scaffolding: Chi router, structured logging, middleware
- [ ] Authentication system
  - JWT access tokens (15-min expiry) + refresh tokens (7-day expiry)
  - Email/password registration with bcrypt hashing
  - OAuth 2.0 preparation (Google, Apple — for mobile later)
- [ ] User management CRUD
- [ ] Subscription tier stub (Free, Pro, Elite — logic without payment)
- [ ] Rate limiting middleware (per-tier limits)
- [ ] Basic REST API:
  - `GET /api/v1/stocks/:ticker` — stock overview
  - `GET /api/v1/stocks/:ticker/quote` — current quote
  - `GET /api/v1/stocks/:ticker/history` — historical OHLCV
  - `GET /api/v1/market/overview` — market summary

#### Market Data Pipeline
- [ ] Market data provider integration (primary + backup)
- [ ] Redpanda setup (Kafka-compatible event streaming)
- [ ] Ingestion service: market data provider -> Redpanda -> QuestDB
- [ ] End-of-day data reconciliation job
- [ ] Basic data quality checks (gap detection, stale data alerts)

#### Deliverables
- All services running in Docker Compose locally
- CI/CD green on all repos
- API returning real stock data
- Database schemas deployed to staging

---

### Month 2: Web Dashboard

**Theme:** Users can sign up, view stocks, and get real-time data.

#### Web Frontend (Next.js)
- [ ] Project setup: Next.js 15, TypeScript, Tailwind CSS
- [ ] Authentication flow
  - Sign up / log in / forgot password pages
  - JWT token management (httpOnly cookies)
  - Protected route middleware
- [ ] Dashboard layout
  - Sidebar navigation
  - Top bar with search
  - Responsive design (desktop-first, tablet support)
- [ ] Stock detail page
  - TradingView Advanced Charts integration (lightweight library)
  - Key statistics panel (market cap, P/E, volume, etc.)
  - Price display with real-time updates
- [ ] Market overview page
  - Major indices (S&P 500, Nasdaq, Dow, Russell 2000)
  - Market status indicator (pre-market, open, after-hours, closed)
  - Top gainers/losers

#### Real-Time Data
- [ ] WebSocket server in Go backend
  - Connection management with gorilla/websocket
  - Authentication via token in connection query parameter
  - Channel subscription model (subscribe to tickers)
- [ ] WebSocket client in Next.js
  - Auto-reconnection with exponential backoff
  - Subscription management (subscribe/unsubscribe on page navigation)
  - Real-time quote updates on dashboard and stock pages

#### Watchlist
- [ ] Watchlist CRUD API
  - `POST /api/v1/watchlists` — create watchlist
  - `GET /api/v1/watchlists` — list user's watchlists
  - `PUT /api/v1/watchlists/:id/stocks` — add/remove stocks
  - `DELETE /api/v1/watchlists/:id` — delete watchlist
- [ ] Watchlist UI
  - Multiple watchlists per user
  - Drag-and-drop reordering
  - Real-time price updates for watchlist stocks
  - Quick add from search

#### News
- [ ] News ingestion pipeline
  - News API provider integration
  - Redpanda topic: `raw-news`
  - Deduplication logic
  - Storage in PostgreSQL
- [ ] News display on stock page
  - Reverse-chronological list
  - Source attribution and timestamp
  - Link to original article

#### Caching
- [ ] Valkey caching layer implementation
  - Stock quote cache (TTL: 5s during market hours)
  - Stock profile cache (TTL: 1 hour)
  - News article cache (TTL: 5 minutes)
  - Cache invalidation strategy
- [ ] API response caching for expensive queries

#### Deliverables
- Fully functional web app on staging
- Users can sign up, browse stocks, view charts, manage watchlists
- Real-time price updates via WebSocket
- News feed working

---

### Month 3: AI v1 + Payments + Beta Launch

**Theme:** First AI features go live. Payment system works. Ship to beta testers.

#### AI: News Sentiment Analysis (v1)
- [ ] Python ML service setup
  - gRPC server scaffolding
  - Claude API integration
  - Structured output parsing
- [ ] Sentiment analysis pipeline (Temporal workflow)
  - Article ingestion from Redpanda
  - Ticker extraction (NER + lookup table)
  - Claude 4.5 Sonnet sentiment scoring
  - Result storage in PostgreSQL
- [ ] Sentiment display on stock page
  - Current sentiment score (1-10) with color coding
  - Sentiment trend chart (7-day, 30-day)
  - Recent articles with individual sentiment scores
- [ ] GPT-4o fallback implementation

#### AI: Daily Digest (v1)
- [ ] Morning brief generation (Temporal cron workflow)
  - Market overview section (shared across users)
  - Watchlist-specific section (personalized)
- [ ] Digest display in dashboard
  - Dedicated "Today's Brief" card on dashboard
  - Full digest page
- [ ] Email delivery (optional, user preference)

#### Alerts (Basic)
- [ ] Alert system foundation
  - `POST /api/v1/alerts` — create alert
  - `GET /api/v1/alerts` — list user's alerts
  - `DELETE /api/v1/alerts/:id` — delete alert
- [ ] Price-based alert types:
  - Price crosses above/below threshold
  - Price changes by X% in Y time
- [ ] Alert evaluation engine (Go service, runs on every price update)
- [ ] In-app notification delivery
- [ ] Email notification delivery

#### Portfolio Tracker (Basic)
- [ ] Portfolio CRUD API
  - Add/remove holdings (manual entry)
  - Record buy/sell transactions
- [ ] Portfolio display
  - Holdings list with current value
  - Daily P&L, total P&L
  - Basic allocation pie chart

#### Stripe Payment Integration
- [ ] Stripe integration
  - Product and price setup (Free, Pro at $29/mo, Elite at $99/mo)
  - Checkout session creation
  - Webhook handling (subscription created, updated, canceled, payment failed)
  - Customer portal for self-service management
- [ ] Subscription enforcement in API middleware
  - Tier-based feature gating
  - Rate limit adjustment per tier
- [ ] Billing page in web app
  - Current plan display
  - Upgrade/downgrade flow
  - Invoice history

#### Beta Launch
- [ ] Production environment setup
  - Managed PostgreSQL, QuestDB, Valkey, Redpanda
  - SSL certificates, domain configuration
  - CDN for static assets
- [ ] Monitoring and alerting
  - Prometheus + Grafana stack
  - PagerDuty integration for critical alerts
  - Error tracking (Sentry)
- [ ] Invite 50 beta testers
  - Invite-code system
  - Feedback collection mechanism (in-app + Discord)
  - Analytics setup (Mixpanel or PostHog)

#### Phase 1 Milestone Deliverables
- Web application live in production
- 50 beta testers actively using the platform
- AI sentiment analysis running on all news articles
- Daily digest delivered every morning
- Payment system accepting subscriptions
- All core infrastructure operational and monitored

---

## Phase 2 — Mobile + Advanced AI (Months 4-6)

**Goal:** Launch native iOS and Android apps. Deploy advanced AI pipelines (Fed transcription, correlation engine, full technical indicators). Grow to 500 beta users.

---

### Month 4: Mobile Apps (Core)

**Theme:** Native mobile experience with feature parity for core functionality.

#### iOS App (Swift/SwiftUI)
- [ ] Project setup: SwiftUI, MVVM architecture, SPM dependencies
- [ ] Authentication
  - Email/password login
  - Sign in with Apple
  - Biometric authentication (Face ID / Touch ID)
  - Secure token storage (Keychain)
- [ ] Dashboard screen
  - Market overview (indices, market status)
  - Watchlist with real-time quotes
  - Daily digest card
- [ ] Stock detail screen
  - Interactive price chart (native charting library or TradingView mobile)
  - Key statistics
  - News feed with sentiment indicators
  - Sentiment trend chart
- [ ] Watchlist management
  - Add/remove stocks
  - Search with ticker autocomplete
- [ ] Tab-based navigation (Dashboard, Search, Watchlist, Portfolio, Settings)

#### Android App (Kotlin/Jetpack Compose)
- [ ] Project setup: Jetpack Compose, MVVM, Hilt DI
- [ ] Feature parity with iOS
  - Authentication (email/password, Google Sign-In)
  - Dashboard, stock detail, watchlist, portfolio
  - Real-time WebSocket updates
- [ ] Material 3 design system
- [ ] Biometric authentication support

#### WebSocket Support in Mobile
- [ ] Native WebSocket client implementation (iOS: URLSessionWebSocketTask, Android: OkHttp)
- [ ] Background connection management
  - Reconnect on network change
  - Suspend on app background, resume on foreground
  - Efficient battery usage
- [ ] Real-time quote updates on all screens

#### Deliverables
- iOS app in TestFlight
- Android app in internal testing
- Core features working on both platforms
- WebSocket streaming functional on mobile

---

### Month 5: Advanced AI Pipelines

**Theme:** Deploy the AI features that differentiate Stoa from competitors.

#### Fed/FOMC Real-Time Transcription
- [ ] Audio capture pipeline (FFmpeg integration)
- [ ] Deepgram Nova-3 real-time streaming integration
- [ ] Whisper backup implementation
- [ ] Claude analysis layer
  - Per-sentence hawkish/dovish scoring
  - Cumulative analysis and market impact prediction
- [ ] WebSocket broadcast for live transcript
- [ ] Web UI: dedicated Fed events page
  - Live transcript with sentiment annotations
  - Cumulative sentiment chart
  - Market impact indicators
- [ ] Mobile: Fed events screen
- [ ] Event calendar (upcoming Fed events)

#### Cross-Asset Correlation Matrix
- [ ] Correlation computation engine
  - Rolling 30d, 60d, 90d windows
  - Real-time updates every 5 minutes
- [ ] Correlation regime detection model
  - Random Forest classifier
  - Historical data labeling
  - Regime change alerts
- [ ] Web UI: Correlation matrix page
  - Interactive heatmap
  - Historical correlation charts
  - Regime indicator
- [ ] API endpoints for correlation data
- [ ] Storage in PostgreSQL (historical) + Valkey (real-time)

#### Technical Indicators (Full Set)
- [ ] Feature engineering pipeline (Python)
  - All indicators: SMA, EMA, RSI, MACD, Bollinger Bands, ATR, OBV, MFI, VWAP, Stochastic, Williams %R
  - Multiple timeframes (daily, weekly, monthly)
  - Intraday computation (1-min updates during market hours)
- [ ] QuestDB storage for indicator time-series
- [ ] Web UI: Technical analysis overlay on charts
  - Indicator selector panel
  - Customizable parameters
  - Multi-indicator overlay
- [ ] API endpoints for indicator data
- [ ] Mobile: Basic indicator display

#### Push Notifications (iOS + Android)
- [ ] Push notification infrastructure
  - APNs integration (iOS)
  - FCM integration (Android)
  - Device token management
  - Notification preferences per user
- [ ] Notification types:
  - Price alerts triggered
  - Daily digest available
  - Breaking news for watchlist stocks
  - Anomaly detected for watchlist stocks
- [ ] Notification center in-app (web + mobile)

#### Deliverables
- Fed transcription pipeline operational (tested against archived audio)
- Correlation matrix live and updating
- Full technical indicator suite available
- Push notifications working on iOS and Android

---

### Month 6: AI Chat + Earnings + Beta Expansion

**Theme:** Conversational AI interface. Earnings intelligence. Expand beta to 500 users.

#### AI Chat Interface
- [ ] Chat backend
  - Conversation management (create, continue, list, delete)
  - Context retrieval (RAG) using vector search
  - Claude 4.5 Sonnet with financial context
  - Streaming response support (SSE)
- [ ] Chat capabilities:
  - "What's happening with AAPL today?" (news + sentiment + price context)
  - "Compare NVDA and AMD" (fundamental + technical comparison)
  - "Explain today's market move" (macro analysis)
  - "What does the latest AAPL 10-K say about AI?" (SEC filing search)
- [ ] Web UI: Chat sidebar/page
  - Chat history
  - Inline stock cards and charts
  - Citation links to source data
- [ ] Mobile: Chat screen
  - Streaming responses
  - Tap-to-explore stock mentions

#### Improved Sentiment Analysis (v2)
- [ ] Multi-source sentiment aggregation
  - Weight by source reliability
  - Time-decay for older articles
- [ ] Social media sentiment (X/Reddit)
  - Volume tracking
  - Sentiment vs. normal baseline
  - Retail vs. institutional signal separation
- [ ] Sentiment momentum (rate of change)
- [ ] Improved accuracy: target > 88% (vs. v1's 87%)

#### Earnings Calendar + AI Predictions
- [ ] Earnings calendar data integration
  - Upcoming earnings dates for all tracked stocks
  - Consensus estimates (EPS, revenue)
  - Historical earnings data (last 8 quarters)
- [ ] AI earnings prediction pipeline
  - Options-implied expected move calculation
  - XGBoost surprise direction model
  - Historical pattern analysis
- [ ] Web UI: Earnings calendar page
  - Calendar view (daily/weekly)
  - Earnings detail card per stock
  - AI prediction display
- [ ] Mobile: Earnings tab
- [ ] Post-earnings analysis (automated, within 1 hour of release)

#### Economic Calendar
- [ ] Economic data provider integration
  - GDP, CPI, PPI, NFP, unemployment, PMI, FOMC, etc.
  - Consensus estimates and previous values
- [ ] Economic calendar page (web + mobile)
  - Filterable by importance (high/medium/low)
  - Countdown timers for upcoming releases
  - Historical data comparison
- [ ] Economic event notifications

#### Beta Expansion
- [ ] Scale infrastructure for 500 concurrent users
  - Load testing (k6 or similar)
  - Identify and fix bottlenecks
  - Database query optimization
- [ ] Expand beta invitations
  - Open application form
  - Referral mechanism (existing users invite friends)
- [ ] Feedback analysis and prioritization
- [ ] Bug fix sprint based on beta feedback

#### Phase 2 Milestone Deliverables
- iOS and Android apps available to beta testers
- Fed transcription, correlation engine, technical indicators all operational
- AI chat interface live and useful
- Earnings prediction pipeline running
- 500 active beta users
- NPS survey conducted (target: NPS > 40)

---

## Phase 3 — Pro Features (Months 7-9)

**Goal:** Build the features that justify the Pro ($29/mo) and Elite ($99/mo) subscription tiers. Options data, dark pool tracking, institutional-grade tools. Prepare for public launch.

---

### Month 7: Options & Dark Pool

**Theme:** Data that retail traders cannot easily get elsewhere.

#### Options Chain Data + Greeks
- [ ] Options data provider integration
  - Real-time options chain data
  - All listed strikes and expirations
  - Greeks: Delta, Gamma, Theta, Vega, Rho
  - Implied volatility per strike
- [ ] Options chain API
  - `GET /api/v1/stocks/:ticker/options` — full chain
  - `GET /api/v1/stocks/:ticker/options/expirations` — available expirations
  - `GET /api/v1/stocks/:ticker/options/greeks` — Greeks summary
- [ ] Web UI: Options chain page
  - Tabular view by expiration
  - Call/put side by side
  - Greeks display
  - IV skew visualization
  - Options P&L calculator
- [ ] Mobile: Options chain screen (simplified view)
- [ ] Options volume and OI tracking (stored in QuestDB)

#### Unusual Options Activity Scanner
- [ ] Anomaly detection for options (from ML pipeline)
  - Volume/OI ratio spikes
  - Call/put ratio extremes
  - Large block trades (> $500K premium)
  - Unusual strike selection
  - Near-expiry concentration
- [ ] Unusual activity feed
  - Real-time streaming of detected anomalies
  - Filterable by ticker, type, severity, direction (bullish/bearish)
  - Historical unusual activity lookup
- [ ] Web UI: Unusual Activity page
  - Live feed with auto-refresh
  - Detail modal per anomaly
  - Alert setup from anomaly
- [ ] Mobile: Unusual Activity screen

#### Dark Pool Flow Tracking
- [ ] Dark pool data provider integration
  - Off-exchange volume data
  - Dark pool prints (price, size, timestamp)
  - FINRA short volume data
- [ ] Dark pool analysis
  - Dark pool volume percentage (vs. total volume)
  - Sentiment analysis (buy vs. sell tagging)
  - Large print detection
  - Historical dark pool flow trends
- [ ] Web UI: Dark Pool page
  - Volume chart (lit vs. dark)
  - Large print feed
  - Sentiment indicator
- [ ] Mobile: Dark Pool summary on stock page

#### Deliverables
- Full options chain with Greeks for all optionable stocks
- Unusual options activity scanner live
- Dark pool data displayed and analyzed
- Pro-tier features gated and functional

---

### Month 8: Insider Trading + Advanced Alerts + Search

**Theme:** More data edges. Smarter alerts. Powerful search.

#### Insider Trading Tracker (SEC Form 4)
- [ ] SEC EDGAR integration for Form 4 filings
  - Real-time polling of EDGAR RSS
  - Form 4 XML parsing
  - Insider identification (officer, director, 10% owner)
- [ ] Insider trading analysis
  - Buy/sell ratio per ticker
  - Cluster buying detection (multiple insiders buying)
  - Historical insider accuracy tracking
  - Dollar-value weighted signals
- [ ] Web UI: Insider Trading page
  - Recent insider transactions table
  - Insider buy/sell trend chart
  - Notable insider activity feed (cluster buys, large transactions)
- [ ] Mobile: Insider activity section on stock page
- [ ] Insider activity alerts (significant cluster buying)

#### Advanced Alerts
- [ ] Alert types expansion:
  - **Volume alerts:** Volume exceeds X multiple of average
  - **News alerts:** News sentiment drops below/rises above threshold
  - **Technical alerts:** RSI overbought/oversold, MACD crossover, price crosses SMA
  - **Options alerts:** Unusual activity detected for ticker
  - **Insider alerts:** Insider buying/selling detected
  - **Earnings alerts:** Earnings in X days, post-earnings move alert
  - **Correlation alerts:** Correlation regime change
- [ ] Alert delivery channels:
  - In-app notification
  - Push notification (mobile)
  - Email
  - Webhook (Elite tier, for API integration)
- [ ] Alert builder UI
  - Visual builder for complex conditions
  - AND/OR logic for combining conditions
  - Preview matches before saving
  - Alert history and performance tracking
- [ ] Mobile: Alert management and delivery

#### Search (Typesense)
- [ ] Typesense deployment and configuration
- [ ] Search indexes:
  - **Tickers:** Symbol, company name, sector, industry (instant search)
  - **News articles:** Title, summary, tickers mentioned
  - **SEC filings:** Filing type, company, key content
  - **Earnings transcripts:** Speaker, topics, key quotes
- [ ] Search API
  - `GET /api/v1/search?q=...&type=...` — unified search endpoint
  - Autocomplete/suggest endpoint for type-ahead
  - Faceted search (filter by type, date, sector)
- [ ] Web UI: Global search
  - Search bar in top navigation
  - Type-ahead suggestions (tickers, companies)
  - Full search results page with tabs (Stocks, News, Filings)
- [ ] Mobile: Search screen with type-ahead
- [ ] Semantic search integration (Voyage AI embeddings for "find similar" features)

#### Deliverables
- Insider trading data flowing and displayed
- Advanced alert system with multiple conditions and channels
- Full-text search operational across all content types

---

### Month 9: API Access + Polish + Security + Public Launch

**Theme:** Ship the API for power users. Polish everything. Security audit. Go public.

#### API Access (Elite Tier)
- [ ] Public API design (RESTful, versioned)
  - API key management (create, revoke, rotate)
  - Rate limiting per API key (100 req/min for Elite)
  - Usage tracking and billing
- [ ] API documentation
  - OpenAPI 3.0 spec auto-generated
  - Interactive documentation (Swagger UI or Redoc)
  - Code examples (Python, JavaScript, Go)
- [ ] API endpoints (all existing endpoints exposed):
  - Quotes, historical data, technical indicators
  - News + sentiment
  - Options chain + unusual activity
  - Correlation matrix
  - AI digest
  - Alerts (CRUD via API)
- [ ] Webhook system for Elite API users
  - Real-time event delivery (price alerts, anomalies, news)
  - Webhook management (URL, events, secret)
  - Delivery retry logic

#### Custom Alerts Engine
- [ ] Rules engine for complex alert conditions
  - Multi-condition alerts (e.g., "AAPL volume > 2x average AND RSI > 70 AND sentiment < 4")
  - Cross-ticker alerts (e.g., "VIX > 25 AND SPY < 200 SMA")
  - Time-based conditions (e.g., "only during market hours")
- [ ] Alert templates (pre-built common patterns)
  - "Unusual Activity" (volume + options + dark pool)
  - "Earnings Play" (upcoming earnings + high IV + sentiment divergence)
  - "Momentum" (RSI + MACD + volume confirmation)
- [ ] User sharing of alert templates

#### Performance Optimization
- [ ] Database query optimization
  - Query analysis and index tuning
  - Connection pooling optimization (pgbouncer)
  - Slow query elimination (target: all queries < 100ms)
- [ ] API response time optimization
  - P95 < 200ms for all read endpoints
  - P95 < 500ms for AI-powered endpoints
- [ ] Frontend optimization
  - Bundle size analysis and reduction
  - Image optimization
  - Lazy loading for below-fold content
  - Core Web Vitals: LCP < 2.5s, FID < 100ms, CLS < 0.1
- [ ] Mobile optimization
  - Startup time < 2 seconds
  - Memory profiling and leak fixes
  - Offline mode for basic data (cached)

#### Security Audit
- [ ] Third-party security audit (penetration testing)
- [ ] OWASP Top 10 review
- [ ] Authentication security review
  - Token handling, session management
  - Password policy enforcement
  - Brute force protection
- [ ] API security
  - Input validation on all endpoints
  - SQL injection prevention verification
  - Rate limiting bypass testing
- [ ] Infrastructure security
  - Network segmentation review
  - Secrets rotation setup
  - Access control audit (principle of least privilege)
- [ ] Data protection
  - Encryption at rest and in transit verification
  - PII handling review
  - Data retention policy implementation
- [ ] Fix all critical and high findings before launch

#### Public Launch
- [ ] Remove invite-code requirement
- [ ] Landing page with product overview
- [ ] Onboarding flow for new users
  - Guided tour of key features
  - Watchlist setup wizard
  - Subscription tier selection
- [ ] Launch communications
  - Product Hunt launch
  - Hacker News Show HN
  - Financial subreddit community posts
  - Twitter/X announcement
- [ ] Support infrastructure
  - Help center / FAQ
  - In-app support chat (Intercom or similar)
  - Bug reporting flow

#### Phase 3 Milestone Deliverables
- Options, dark pool, insider trading features live for Pro/Elite users
- Public API available for Elite users
- Advanced alerts engine operational
- Security audit passed with no critical findings
- Public launch completed
- Target: 2,000 registered users, 500 paid subscribers

---

## Phase 4 — Scale & Monetize (Months 10-12)

**Goal:** Grow the user base aggressively. Optimize revenue. Scale infrastructure. Prepare for sustained growth beyond year one.

---

### Month 10: Marketing + Portfolio Analytics

**Theme:** Grow the funnel. Give users more reasons to stay.

#### Marketing Site + SEO
- [ ] Redesigned marketing/landing page
  - Clear value proposition above the fold
  - Feature showcase with interactive demos
  - Pricing page with feature comparison table
  - Testimonials and social proof
- [ ] SEO strategy
  - Target keywords: "AI stock analysis," "real-time market data," "options flow tracker," etc.
  - Blog setup with regular content (market analysis, platform updates)
  - Programmatic SEO: individual stock pages indexed (e.g., `/stocks/AAPL`)
  - Technical SEO: sitemap, structured data, page speed optimization
- [ ] Content marketing
  - Weekly market analysis blog posts (generated by AI, edited by human)
  - YouTube channel (market analysis, platform tutorials)
  - Twitter/X account with daily market insights

#### Referral Program
- [ ] Referral system implementation
  - Unique referral codes per user
  - Reward structure: 1 free month of Pro for referrer when referee subscribes
  - Double-sided incentive: referee gets 14-day free Pro trial
  - Referral tracking dashboard
- [ ] Viral mechanics
  - Share buttons on digest, alerts, and insights
  - "Shared via Stoa" watermark on exported charts
  - Referral leaderboard (gamification)

#### Advanced Portfolio Analytics
- [ ] Portfolio analytics engine
  - Time-weighted return calculation
  - Benchmark comparison (S&P 500, QQQ, sector-specific)
  - Sector allocation and rebalancing suggestions
  - Risk metrics: Beta, Sharpe ratio, max drawdown, VaR
  - Dividend tracking and income projection
- [ ] Tax lot tracking
  - FIFO/LIFO/specific lot selection
  - Wash sale detection
  - Estimated tax impact per trade
- [ ] Web UI: Portfolio analytics page
  - Performance chart with benchmark overlay
  - Risk dashboard
  - Allocation breakdown (sector, market cap, geography)
  - Dividend calendar and income tracking
- [ ] Mobile: Portfolio analytics screens

#### Deliverables
- Marketing site live and driving organic traffic
- Referral program active with measurable virality
- Advanced portfolio analytics available for Pro/Elite

---

### Month 11: AI v3 + Sector Analysis + Social

**Theme:** AI gets smarter. Add the features users are asking for.

#### AI Improvements (v3)
- [ ] Sentiment analysis v3
  - Multi-language support (earnings calls from non-US companies)
  - Sarcasm and nuance detection improvements
  - Source credibility weighting (institutional research > social media)
  - Real-time sentiment dashboard with streaming updates
- [ ] Improved daily digest
  - Learning from user engagement (click-through analysis)
  - Section ordering based on user preference
  - Market regime-aware tone adjustment
  - Integration of all new data sources (options, dark pool, insider)
- [ ] Enhanced AI chat
  - Multi-turn reasoning for complex analysis
  - Portfolio-aware responses ("Given your holdings, consider...")
  - Chart generation from chat (e.g., "Show me AAPL vs MSFT 6-month chart")
  - Proactive insights ("I noticed unusual activity in NVDA, which is on your watchlist")
- [ ] Model fine-tuning exploration
  - Evaluate fine-tuning Claude/GPT on financial Q&A dataset
  - A/B test fine-tuned vs. base model responses
  - Quality evaluation framework

#### Sector Analysis Tools
- [ ] Sector overview pages
  - Sector ETF performance
  - Top stocks by various metrics within sector
  - Sector rotation signals and trends
  - Sector-level sentiment aggregation
- [ ] Industry drill-down
  - Sub-industry groupings
  - Peer comparison tables
  - Industry-specific metrics (e.g., same-store sales for retail)
- [ ] Thematic investing views
  - AI/Machine Learning stocks
  - EV / Clean Energy stocks
  - Dividend Aristocrats
  - IPO tracking

#### Social Features
- [ ] Watchlist sharing
  - Public/private watchlists
  - Shareable links
  - Follow other users' public watchlists
- [ ] Community insights
  - Aggregated watchlist popularity (most-watched stocks)
  - Community sentiment indicators
  - "Trending on Stoa" feed
- [ ] Discussion system (lightweight)
  - Per-stock discussion thread
  - Upvote/downvote
  - Moderation tools (report, block, auto-filter)
- [ ] User profiles
  - Public profile page
  - Performance badges (optional)
  - Followed watchlists display

#### Deliverables
- AI v3 deployed with measurable improvement in user engagement
- Sector analysis tools live
- Social features launched (watchlist sharing, community)

---

### Month 12: Scale + International + Revenue

**Theme:** Prepare for 10x growth. Start international expansion. Optimize revenue.

#### Scale Infrastructure for 50K+ Users
- [ ] Infrastructure scaling
  - Horizontal scaling for all services (auto-scaling groups)
  - Database read replicas for PostgreSQL
  - QuestDB cluster mode (if needed) or sharding strategy
  - Redpanda cluster scaling (3+ brokers)
  - CDN optimization for global users
- [ ] Load testing
  - Simulate 50K concurrent WebSocket connections
  - API load testing: 10K req/s sustained
  - Database stress testing
  - Identify and eliminate single points of failure
- [ ] Cost optimization
  - Reserved instances / committed use discounts
  - Spot instances for batch ML workloads
  - Storage tiering (hot/warm/cold)
  - LLM cost optimization (prompt caching, response caching)
- [ ] Operational excellence
  - Runbook creation for all critical systems
  - On-call rotation setup
  - Incident management process (PagerDuty)
  - Disaster recovery testing

#### International Markets (Phase 1)
- [ ] Market data for additional exchanges
  - London Stock Exchange (LSE)
  - Tokyo Stock Exchange (TSE)
  - Frankfurt Stock Exchange (FRA)
- [ ] Currency conversion layer
- [ ] Time zone handling for international markets
- [ ] UI/UX adjustments for international data
  - Market hours display per exchange
  - Currency formatting
  - International stock search
- [ ] Regulatory research for international data distribution

#### Revenue Optimization
- [ ] Pricing optimization
  - Analyze conversion rates per tier
  - A/B test pricing points
  - Annual billing discount (20% off monthly)
  - Consider usage-based pricing component for API access
- [ ] Churn reduction
  - Exit survey analysis
  - Cancellation flow with win-back offers
  - Engagement-based retention campaigns
  - Feature usage analysis (which features retain users?)
- [ ] Upsell optimization
  - In-app upsell prompts at natural moments (hitting tier limits)
  - Feature comparison when accessing gated content
  - Trial of premium features for free users
- [ ] Revenue analytics dashboard (internal)
  - MRR, ARR, churn rate, LTV, CAC
  - Cohort analysis
  - Revenue forecasting

#### Phase 4 Milestone Deliverables
- Infrastructure proven to handle 50K+ concurrent users
- International market data available (3 exchanges)
- Revenue optimization initiatives deployed
- Target: 10,000 paid subscribers
- Target: $200K+ MRR

---

## KPIs & Success Metrics

### Phase 1 KPIs (Months 1-3)

| Metric | Target |
|---|---|
| Beta users onboarded | 50 |
| Daily active users (DAU) | 30 (60% of beta) |
| API uptime | > 99% |
| Average API response time | < 200ms |
| News sentiment pipeline uptime | > 95% |
| Critical bugs open | 0 |
| Beta user NPS | > 30 |

### Phase 2 KPIs (Months 4-6)

| Metric | Target |
|---|---|
| Beta users | 500 |
| DAU | 200 (40% of total) |
| Mobile app installs | 300 |
| Mobile app rating | > 4.0 stars |
| AI features usage rate | > 60% of DAU |
| Fed transcription latency | < 3 seconds |
| Sentiment accuracy | > 88% |
| WebSocket connection stability | > 99.5% uptime |
| NPS | > 40 |

### Phase 3 KPIs (Months 7-9)

| Metric | Target |
|---|---|
| Registered users | 2,000 |
| Paid subscribers | 500 |
| Conversion rate (free to paid) | > 10% |
| Monthly churn rate | < 5% |
| API uptime | > 99.9% |
| Average revenue per user (ARPU) | $35/mo |
| Customer support response time | < 4 hours |
| Security audit: critical findings | 0 |
| App Store rating | > 4.3 stars |

### Phase 4 KPIs (Months 10-12)

| Metric | Target |
|---|---|
| Registered users | 30,000 |
| Paid subscribers | 10,000 |
| Monthly Recurring Revenue (MRR) | $200K+ |
| Monthly churn rate | < 4% |
| LTV:CAC ratio | > 3:1 |
| Referral rate | > 15% of new users |
| Infrastructure cost per user | < $2/mo |
| DAU/MAU ratio | > 40% |
| NPS | > 50 |

---

## Team Structure & Scaling

### Phase 1 (Months 1-3): 3-4 Engineers

| Role | Count | Responsibilities |
|---|---|---|
| Full-Stack Lead (Backend-heavy) | 1 | Go backend, infrastructure, database, DevOps |
| Full-Stack Engineer (Frontend-heavy) | 1 | Next.js web app, WebSocket client, UI/UX |
| ML Engineer | 1 | Python ML service, sentiment pipeline, embedding |
| Part-time Designer | 0.5 | UI/UX design, design system |

### Phase 2 (Months 4-6): 5-6 Engineers

| Role | Count | Responsibilities |
|---|---|---|
| Backend Lead | 1 | Go backend, API, infrastructure |
| iOS Engineer | 1 | iOS app (SwiftUI) |
| Android Engineer | 1 | Android app (Kotlin/Compose) |
| Frontend Engineer | 1 | Web dashboard, new features |
| ML Engineer | 1 | Advanced AI pipelines |
| Part-time Designer | 0.5 | Mobile design, feature design |

### Phase 3 (Months 7-9): 7-8 Engineers

| Role | Count | Responsibilities |
|---|---|---|
| Backend Lead | 1 | Architecture, complex features |
| Backend Engineer | 1 | Options, dark pool, API access |
| iOS Engineer | 1 | iOS features, optimization |
| Android Engineer | 1 | Android features, optimization |
| Frontend Engineer | 1 | Web features, search, alerts |
| ML Engineer (Senior) | 1 | Pipeline optimization, new models |
| ML Engineer | 1 | Feature engineering, data pipelines |
| Designer | 1 | Full-time design across all platforms |

### Phase 4 (Months 10-12): 9-10 Engineers

| Role | Count | Responsibilities |
|---|---|---|
| Engineering Manager | 1 | Team coordination, process |
| Backend Engineers | 2 | Scaling, international, API |
| Mobile Engineers | 2 | iOS + Android feature parity, optimization |
| Frontend Engineer | 1 | Marketing site, web optimization |
| ML Engineers | 2 | AI v3, model improvements |
| Designer | 1 | Design system, new features |
| DevOps/SRE | 1 | Infrastructure scaling, reliability |

### Key Hiring Timeline

| Month | Hires |
|---|---|
| Month 1 | Core team of 3 (backend lead, frontend, ML engineer) |
| Month 3 | iOS engineer, Android engineer |
| Month 5 | Additional backend engineer |
| Month 7 | Senior ML engineer, full-time designer |
| Month 9 | Engineering manager |
| Month 10 | DevOps/SRE, additional ML engineer |

---

## Risk Mitigation

### Technical Risks

| Risk | Probability | Impact | Mitigation |
|---|---|---|---|
| Market data provider API instability | Medium | High | Dual-provider strategy from day one. Auto-failover. |
| LLM API rate limits or outages | Medium | High | Multi-model fallback (Claude -> GPT-4o). Response caching. Graceful degradation. |
| Real-time WebSocket scaling issues | Medium | Medium | Load test early (Month 3). Consider managed WebSocket service if needed. |
| Database performance at scale | Low | High | Query optimization sprints. Read replicas. Sharding strategy designed early (even if implemented later). |
| Mobile app store rejection | Low | Medium | Follow guidelines strictly. Use native UI components. No private APIs. |
| Security breach | Low | Critical | Security audit in Month 9. Penetration testing. Bug bounty program post-launch. Encryption everywhere. |

### Business Risks

| Risk | Probability | Impact | Mitigation |
|---|---|---|---|
| Low conversion rate (free to paid) | Medium | High | Iterate on pricing and feature gating based on beta feedback. A/B test aggressively. |
| High churn rate | Medium | High | Focus on engagement metrics early. Monthly user interviews. Quick iteration on feedback. |
| Competition launches similar features | Medium | Medium | Speed of execution is the moat. Deep AI integration is hard to replicate quickly. |
| Market data costs increase | Low | Medium | Negotiate volume contracts. Build flexibility to switch providers. |
| LLM costs increase significantly | Low | Medium | Prompt optimization. Response caching. Evaluate open-source models for non-critical tasks. |
| Regulatory issues (financial advice perception) | Low | High | Clear disclaimers. Legal review of all AI-generated content. No personalized investment advice. |

### Mitigation Strategies

**Dual-Provider Strategy:** For every critical external dependency (market data, LLM, transcription), maintain a tested fallback provider. The switching cost of testing a backup upfront is far less than the cost of an extended outage.

**Feature Flag System:** All new features launch behind feature flags. This enables:
- Gradual rollout to increasing percentages of users
- Quick rollback if issues are detected
- A/B testing of feature variations
- Per-tier feature gating

**Weekly User Feedback Loop:** During beta phases, maintain a structured feedback process:
- Weekly office hours with beta users (Discord or Zoom)
- In-app feedback widget
- Monthly NPS surveys
- Usage analytics review (which features are used, which are ignored)

---

## Technical Debt Management

### Philosophy

Technical debt is inevitable in a startup moving fast. The goal is not to eliminate it but to manage it intentionally. Every shortcut taken is documented with a plan for remediation.

### Debt Tracking

All technical debt is tracked as GitHub Issues with the `tech-debt` label and a severity rating:

| Severity | Definition | SLA |
|---|---|---|
| **Critical** | Actively causing user-facing issues or blocking development | Fix within current sprint |
| **High** | Will cause problems at 2-3x current scale | Fix within 2 sprints |
| **Medium** | Suboptimal but functional. Slows development. | Fix within current phase |
| **Low** | Nice to have. No immediate impact. | Fix when convenient |

### Scheduled Debt Reduction

Each phase includes a dedicated debt reduction allocation:

| Phase | Debt Budget | Approach |
|---|---|---|
| Phase 1 | 10% of sprint capacity | Minimal — move fast, document debt |
| Phase 2 | 15% of sprint capacity | Start paying down Phase 1 debt |
| Phase 3 | 20% of sprint capacity | Pre-launch quality push |
| Phase 4 | 15% of sprint capacity | Scaling-related refactoring |

### Common Debt Categories and Plans

| Category | Phase 1 Shortcut | Planned Fix |
|---|---|---|
| **Testing** | Minimal integration tests | Phase 2: 80% coverage target for critical paths |
| **Error handling** | Generic error responses | Phase 2: Structured error types, user-friendly messages |
| **Database** | Unoptimized queries | Phase 3: Query audit, index optimization sprint |
| **Documentation** | Inline comments only | Phase 3: API docs, architecture docs, runbooks |
| **Monitoring** | Basic health checks | Phase 2: Full observability stack (metrics, logs, traces) |
| **Code organization** | Some large files | Phase 3: Refactor into smaller, focused modules |
| **Mobile** | Shared business logic in each app | Phase 4: Evaluate KMM or shared logic layer |

### Refactoring Principles

1. **Never refactor without tests.** Add tests for the existing behavior before changing it.
2. **Refactor in small PRs.** Large refactoring PRs are risky and hard to review.
3. **Measure before and after.** If a refactor is for performance, prove it with benchmarks.
4. **Communicate.** Refactoring is real work. Track it, estimate it, and communicate its value to stakeholders.

---

## Appendix: Timeline Summary

```
Month 1  ████████ Foundation (repos, DB, auth, data pipeline)
Month 2  ████████ Web Dashboard (UI, WebSocket, watchlist, news)
Month 3  ████████ AI v1 + Payments + Beta Launch (50 users)
         ─────── Phase 1 Complete ───────
Month 4  ████████ Mobile Apps Core (iOS + Android)
Month 5  ████████ Advanced AI (Fed, correlation, indicators)
Month 6  ████████ AI Chat + Earnings + Beta Expansion (500 users)
         ─────── Phase 2 Complete ───────
Month 7  ████████ Options + Dark Pool
Month 8  ████████ Insider Trading + Alerts + Search
Month 9  ████████ API Access + Security Audit + Public Launch (2,000 users)
         ─────── Phase 3 Complete ───────
Month 10 ████████ Marketing + Portfolio Analytics
Month 11 ████████ AI v3 + Sector Analysis + Social
Month 12 ████████ Scale Infrastructure + International + Revenue (10,000 users)
         ─────── Phase 4 Complete ───────
```

---

## Revision History

| Date | Author | Changes |
|---|---|---|
| 2026-02-17 | Engineering Team | Initial roadmap creation |
