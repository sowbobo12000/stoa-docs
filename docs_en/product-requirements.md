# Stoa -- Product Requirements Document

> **Version:** 1.0.0
> **Last Updated:** 2026-02-17
> **Status:** Approved
> **Author:** Product Team
> **Audience:** Engineering, Design, Business Development, Investors

---

## Table of Contents

1. [Product Vision](#1-product-vision)
2. [Target Personas](#2-target-personas)
3. [Competitive Analysis](#3-competitive-analysis)
4. [Membership Tiers](#4-membership-tiers)
5. [Feature Specifications](#5-feature-specifications)
6. [Revenue Model](#6-revenue-model)
7. [Unit Economics](#7-unit-economics)
8. [Success Metrics](#8-success-metrics)
9. [Non-Functional Requirements](#9-non-functional-requirements)
10. [Go-to-Market Strategy](#10-go-to-market-strategy)
11. [Risks & Mitigations](#11-risks--mitigations)

---

## 1. Product Vision

### 1.1 Mission Statement

**Democratize institutional-grade stock analysis with AI. Make every retail investor trade like a professional.**

Today, a Bloomberg Terminal costs $25,000 per year. Institutional traders have teams of analysts, proprietary models, real-time alternative data, and decades of accumulated expertise. Retail investors have Reddit threads, CNBC talking heads, and gut feelings.

Stoa closes this gap. By combining real-time market data with frontier AI models, Stoa delivers the analytical depth of an institutional research desk at a price point accessible to any investor willing to take their portfolio seriously.

### 1.2 Philosophy

The name "Stoa" comes from the *Stoa Poikile*, the painted porch in ancient Athens where Zeno of Citium founded Stoic philosophy. Stoicism teaches that rational analysis should govern decisions, not emotions.

This philosophy is embedded in every product decision:

- **No gamification.** We do not use confetti animations, streak rewards, or social trading pressure. These mechanics exploit behavioral biases -- the opposite of our mission.
- **No prediction claims.** Stoa provides analysis, not predictions. We score probability, not certainty. Language throughout the product reflects epistemic humility.
- **Data transparency.** Every AI-generated insight links back to its source data. Users can always audit why Stoa reached a conclusion.
- **Cooling mechanisms.** Before executing trades based on Stoa signals, users see a "Stoic Check" prompt that surfaces counter-arguments and risks.

### 1.3 Product Pillars

| Pillar | Description |
|--------|-------------|
| **Intelligence** | AI-powered analysis that surfaces signal from noise -- earnings transcripts, SEC filings, Fed speeches, market microstructure |
| **Speed** | Real-time data and alerts. When the Fed chair changes one word in a speech, Stoa users know within seconds what it means for their portfolio |
| **Clarity** | Complex financial data presented with the clarity of the best financial journalism. No jargon without explanation |
| **Trust** | Every insight is auditable. We show our work. No black boxes |

### 1.4 Long-Term Vision (5-Year)

- **Year 1:** Core platform with US equities, options, and AI analysis
- **Year 2:** International markets (EU, Asia-Pacific), crypto integration, portfolio optimization engine
- **Year 3:** Automated trade execution via broker integrations (Schwab, Interactive Brokers, Alpaca)
- **Year 4:** Custom AI model fine-tuned on financial data, institutional-grade alternative data
- **Year 5:** Full wealth management platform with tax optimization, estate planning, and advisor collaboration tools

---

## 2. Target Personas

### 2.1 Persona 1: "Casual Casey" -- The Casual Investor

| Attribute | Detail |
|-----------|--------|
| **Portfolio Size** | < $10,000 |
| **Trading Frequency** | 1-5 trades/month |
| **Experience** | 0-2 years |
| **Age Range** | 22-35 |
| **Current Tools** | Robinhood, Reddit (r/wallstreetbets, r/investing), TikTok finance |
| **Pain Points** | Information overload, no framework for evaluating stocks, FOMO-driven decisions |
| **Goals** | Learn to invest properly, grow savings, understand what moves markets |
| **Stoa Value** | Daily AI digest explains what happened and why. Plain-English analysis of stocks they own. Educational framing of every insight. |
| **Target Tier** | Free -> Starter conversion |

**Casey's typical day with Stoa:**
Morning: Opens the app, reads the personalized AI daily digest covering her 3 watchlist stocks. Sees that AAPL dropped 2% after hours and the AI explains it was due to a supplier warning in Asia, with a "Low Impact" severity rating. Feels informed instead of anxious. Considers upgrading to Starter for real-time alerts.

### 2.2 Persona 2: "Active Alex" -- The Active Investor

| Attribute | Detail |
|-----------|--------|
| **Portfolio Size** | $10,000 - $100,000 |
| **Trading Frequency** | 5-20 trades/month |
| **Experience** | 2-7 years |
| **Age Range** | 28-45 |
| **Current Tools** | TradingView (free), Seeking Alpha, Yahoo Finance, brokerage research |
| **Pain Points** | Spends 1-2 hours daily reading news/analysis, misses important filings, cannot monitor everything |
| **Goals** | Beat the market consistently, build a systematic investment process, save research time |
| **Stoa Value** | AI-scored news saves hours of reading. Earnings analysis catches what humans miss. Real-time alerts on portfolio-affecting events. |
| **Target Tier** | Starter -> Pro conversion |

**Alex's typical day with Stoa:**
Pre-market: Checks Stoa's overnight news feed, AI-scored by relevance to his portfolio. Sees an 8-K filing from one of his holdings flagged as "Material -- Executive Departure." Reads the AI summary in 30 seconds instead of the 15-page filing. Sets a price alert. During market hours: Gets a push notification that unusual call volume is detected in a watchlist stock (Pro feature teaser). After hours: Reviews the AI-generated earnings scorecard for a company that reported.

### 2.3 Persona 3: "Serious Sam" -- The Serious Trader

| Attribute | Detail |
|-----------|--------|
| **Portfolio Size** | $100,000 - $1,000,000 |
| **Trading Frequency** | 20-100 trades/month |
| **Experience** | 5-15 years |
| **Age Range** | 35-55 |
| **Current Tools** | TradingView Pro+, Koyfin, brokerage platforms, multiple news services |
| **Pain Points** | Paying $200+/month across tools, no unified view, options analysis is fragmented, Fed speeches require real-time interpretation |
| **Goals** | Consolidate tools, get edge on options flow, understand macro impact on portfolio, manage risk |
| **Stoa Value** | All-in-one platform replaces 3-4 tools. Options chain with AI-scored unusual activity. Real-time Fed speech analysis. Cross-asset correlation maps. |
| **Target Tier** | Pro |

**Sam's typical day with Stoa:**
Pre-market: Reviews Stoa's macro dashboard -- Fed funds futures, VIX term structure, sector rotation signals. Checks options unusual activity scanner for his universe. During FOMC: Watches the real-time Fed speech transcription with AI highlighting key policy shifts as they happen. His alerts fire on correlated position impacts. After hours: Runs AI analysis on 3 potential trades, comparing Stoa's multi-factor scores with his own thesis. Uses the correlation tool to check portfolio-level exposure.

### 2.4 Persona 4: "Professional Pat" -- The Professional

| Attribute | Detail |
|-----------|--------|
| **Portfolio Size** | $1,000,000+ |
| **Trading Frequency** | Daily, multiple strategies |
| **Experience** | 10+ years, may have institutional background |
| **Age Range** | 40-65 |
| **Current Tools** | Bloomberg Terminal (wants to leave), FactSet, proprietary models |
| **Pain Points** | Bloomberg is $25K/year and 80% unused features, needs API access for custom models, wants dark pool visibility without institutional contracts |
| **Goals** | Bloomberg-quality data at 10% of the cost, API access for model integration, dark pool and insider tracking |
| **Stoa Value** | Elite tier at $149/month ($1,788/year) vs. Bloomberg at $25,000/year. API access for programmatic analysis. Dark pool and insider tracking. Custom alert expressions. |
| **Target Tier** | Elite |

**Pat's typical day with Stoa:**
Pre-market: His custom scripts pull overnight data via Stoa API, run through proprietary models, flag opportunities. Reviews Stoa's dark pool activity for positions he is tracking. During market hours: Monitors insider transaction alerts -- a CEO just bought $2M of their own stock, flagged by Stoa within minutes of the Form 4 filing. Asks Stoa AI detailed questions about a company's cash flow waterfall from the latest 10-Q. After hours: Exports analysis data via API for portfolio risk models.

---

## 3. Competitive Analysis

### 3.1 Competitive Landscape

```
                    HIGH PRICE
                        |
         Bloomberg      |      FactSet
         ($25K/yr)      |      ($12K/yr)
                        |
                        |
   ---- LOW AI ---------+------------ HIGH AI ----
                        |
                        |       *** STOA ***
         TradingView    |       ($0-$149/mo)
         ($0-$60/mo)    |
                        |
         Yahoo Finance  |     Seeking Alpha
         (Free)         |     ($240/yr)
                        |
                    LOW PRICE
```

### 3.2 Detailed Comparison

| Feature | Bloomberg Terminal | TradingView | Koyfin | Seeking Alpha | Stoa |
|---------|-------------------|-------------|--------|---------------|------|
| **Price** | $25,000/yr | $0-$720/yr | $0-$468/yr | $0-$2,388/yr | $0-$1,788/yr |
| **Real-time Data** | All markets | US equities | US equities | Delayed | US equities + options |
| **AI Analysis** | None (human analysts) | None | None | Human articles | Full AI pipeline |
| **Options Flow** | Full | Basic | None | None | Full (Pro+) |
| **Dark Pool** | Full | None | None | None | Full (Elite) |
| **Fed Analysis** | Human reports | None | None | Human articles | Real-time AI transcription |
| **Earnings Analysis** | Human reports | None | Basic | Human articles | AI transcript scoring |
| **SEC Filing Analysis** | Full text | None | None | Human summaries | AI summarization |
| **API Access** | Proprietary | Webhooks only | Limited | None | Full REST + WebSocket |
| **Technical Analysis** | Full | Best-in-class | Good | None | Good (not primary focus) |
| **Mobile App** | Limited | Good | Basic | Good | Native (planned) |
| **AI Chat** | None | None | None | None | Full (context-aware) |

### 3.3 Competitive Advantages

1. **AI-Native Architecture:** Stoa is built from the ground up around AI analysis. Competitors are adding AI as a feature; Stoa is built with AI as the foundation.

2. **Price-to-Value Ratio:** At $149/month for Elite, Stoa offers dark pool data, insider tracking, and AI analysis that previously required a Bloomberg Terminal ($2,083/month) or multiple expensive subscriptions.

3. **Unified Experience:** Active investors currently juggle 3-5 tools (TradingView for charts, Seeking Alpha for analysis, brokerage for options, news aggregator for news). Stoa unifies these into a single platform.

4. **Speed of Insight:** When a company files an 8-K at 4:15 PM, Stoa's AI reads, summarizes, and scores it in under 60 seconds. Human analysts on Seeking Alpha might publish their take in 2-4 hours.

5. **Stoic Philosophy Differentiation:** No other platform actively helps users make calmer, more rational decisions. The "Stoic Check" feature and absence of gamification create a unique brand position.

### 3.4 Competitive Risks

| Risk | Severity | Mitigation |
|------|----------|------------|
| Bloomberg adds AI features | High | Speed of iteration. Bloomberg moves slowly; we ship weekly. Our AI is the product, not a feature. |
| TradingView adds AI | High | TradingView's strength is charting. AI analysis requires fundamentally different data infrastructure. |
| OpenAI / Anthropic launch financial products | Medium | We have domain-specific prompt engineering, financial data pipelines, and UX. LLM providers lack financial data moats. |
| New AI-native competitor | Medium | First-mover advantage in data accumulation, user trust, and prompt refinement. Network effects from community features (planned Year 2). |
| Regulatory changes on AI financial advice | Medium | Stoa provides analysis, not advice. We never say "buy" or "sell." Legal review of all AI output templates. |

---

## 4. Membership Tiers

### 4.1 Tier Comparison

| Tier | Price | Target | Key Features |
|------|-------|--------|-------------|
| Free | $0 | Casual investors | Delayed data (15min), 3 watchlist, basic charts, daily AI summary |
| Starter | $19/mo | Active investors | Real-time data, 20 watchlist, AI news scoring, basic alerts, 5 AI queries/day |
| Pro | $49/mo | Serious traders | + options chain, technicals, unlimited alerts, Fed analysis, correlations, 50 AI queries/day |
| Elite | $149/mo | Professional traders | + dark pool, unusual options, insider tracking, API access, unlimited AI, custom alerts |

### 4.2 Detailed Feature Matrix

| Feature Category | Feature | Free | Starter | Pro | Elite |
|-----------------|---------|------|---------|-----|-------|
| **Data** | Quote latency | 15-min delay | Real-time | Real-time | Real-time |
| | OHLCV history | 1 year | 5 years | 20 years | Full history |
| | Tick data | -- | -- | Intraday | Full |
| | Options chain | -- | -- | Yes | Yes |
| | Dark pool data | -- | -- | -- | Yes |
| | Insider transactions | -- | -- | Basic | Full + alerts |
| | Level 2 / depth | -- | -- | -- | Yes |
| **Watchlists** | Max symbols | 3 | 20 | 100 | Unlimited |
| | Watchlists count | 1 | 5 | 20 | Unlimited |
| **Charts** | Basic line/candle | Yes | Yes | Yes | Yes |
| | Technical indicators | 3 (SMA, EMA, Vol) | 10 | All (50+) | All + custom |
| | Drawing tools | -- | Basic | Full | Full |
| | Multi-chart layout | -- | -- | 4-panel | 8-panel |
| **AI Features** | Daily digest | Yes (generic) | Yes (personalized) | Yes (personalized) | Yes (personalized) |
| | News sentiment scoring | -- | Yes | Yes | Yes |
| | AI chat queries | -- | 5/day | 50/day | Unlimited |
| | Earnings analysis | -- | Summary only | Full transcript scoring | Full + historical comparison |
| | SEC filing analysis | -- | -- | Yes | Yes + diff vs. prior |
| | Fed speech analysis | -- | -- | Yes (real-time) | Yes (real-time) |
| | Stock scoring (multi-factor) | -- | Basic (3 factors) | Full (12 factors) | Full + custom weights |
| **Alerts** | Price alerts | 3 | 20 | Unlimited | Unlimited |
| | Volume alerts | -- | 5 | Unlimited | Unlimited |
| | AI signal alerts | -- | -- | 10 | Unlimited |
| | Custom expression alerts | -- | -- | -- | Yes |
| | Alert delivery | In-app only | In-app + push | All channels | All + webhook |
| **Portfolio** | Portfolios | 1 | 3 | 10 | Unlimited |
| | Holdings limit | 10 | 50 | 500 | Unlimited |
| | Performance tracking | Basic (%) | Detailed (TWR, MWR) | Full + benchmarks | Full + attribution |
| | Broker import | -- | Manual CSV | CSV + API (2 brokers) | All brokers |
| | Allocation analysis | -- | Sector only | Full breakdown | Full + custom groups |
| **Search** | Ticker search | Yes | Yes | Yes | Yes |
| | News search | -- | 7 days | 1 year | Full archive |
| | Filing search | -- | -- | 1 year | Full archive |
| **API** | REST API access | -- | -- | -- | Yes |
| | WebSocket API | -- | -- | -- | Yes |
| | Rate limit | -- | -- | -- | 5000 req/min |
| **Support** | Support channel | Community forum | Email | Email + chat | Priority + phone |
| | Response SLA | -- | 48 hours | 24 hours | 4 hours |

### 4.3 Annual Discount

| Tier | Monthly | Annual (per month) | Savings |
|------|---------|-------------------|---------|
| Starter | $19/mo | $15/mo ($180/yr) | 21% |
| Pro | $49/mo | $39/mo ($468/yr) | 20% |
| Elite | $149/mo | $119/mo ($1,428/yr) | 20% |

### 4.4 Tier Upgrade Triggers

Each tier is designed with natural upgrade triggers:

- **Free -> Starter:** User hits the 3-watchlist limit, or the 15-minute delay causes them to miss a move. "If you had real-time data, you would have seen this 14 minutes ago."
- **Starter -> Pro:** User asks an AI question that requires Pro features (options analysis, Fed impact). Or they hit the 5 AI queries/day limit during earnings season. Earnings analysis teasers shown with "Upgrade to see full transcript scoring."
- **Pro -> Elite:** User wants API access for custom analysis, or discovers dark pool activity they cannot access. Insider transaction alerts shown as "[Elite] CEO bought $5M -- upgrade to get insider alerts."

---

## 5. Feature Specifications

### 5.1 AI Daily Digest

**Priority:** P0 (Core differentiator)

The AI Daily Digest is a personalized morning briefing generated at 6:00 AM ET for each user:

**Content includes:**
- Market overnight summary (futures, international markets, crypto if relevant to holdings)
- Per-watchlist stock updates (price change, any material events)
- Earnings reports from the previous session (scored and summarized)
- New SEC filings for watchlist/portfolio companies
- Macro events (Fed speeches, economic data releases, geopolitical)
- AI-generated "Today's Focus" -- the one thing the user should pay attention to

**Personalization factors:**
- Watchlist and portfolio holdings
- Tier (depth of analysis varies)
- User-set preferences (sectors of interest, risk tolerance level)
- Historical engagement (topics they click on most)

**Delivery:**
- In-app notification
- Email (opt-in)
- Push notification summary (opt-in)

### 5.2 AI Stock Scoring

**Priority:** P0 (Core differentiator)

Multi-factor AI scoring system that rates stocks on a 0-100 scale across multiple dimensions:

| Factor | Weight (default) | Data Source |
|--------|-----------------|-------------|
| Fundamental Value | 20% | Financial statements, ratios, growth rates |
| Technical Momentum | 15% | Price action, volume, indicator signals |
| Earnings Quality | 15% | Earnings surprise history, guidance accuracy, accrual quality |
| Analyst Consensus | 10% | Price targets, rating changes, estimate revisions |
| News Sentiment | 10% | AI-scored news articles, social media signal |
| Insider Activity | 10% | Form 4 filings, cluster buys/sells |
| Options Flow | 10% | Put/call ratios, unusual volume, smart money indicators |
| Macro Sensitivity | 10% | Correlation to rates, dollar, sector rotation signals |

Elite tier users can customize factor weights to match their investment style.

### 5.3 Real-Time Fed Analysis

**Priority:** P1 (Key differentiator)

When a Federal Reserve official speaks:

1. Audio is transcribed in real-time via Deepgram
2. Each sentence is analyzed by Claude for policy implications
3. Key phrase changes from previous speeches are highlighted (e.g., "considerable time" changed to "patient")
4. Impact scores are generated for: rates, equities, dollar, gold, crypto
5. Users receive push alerts with the key takeaway within 30 seconds of the statement

This feature alone justifies the Pro tier for macro-sensitive traders.

### 5.4 Options Intelligence

**Priority:** P1

**Available in Pro and Elite tiers:**
- Full options chain display with Greeks (delta, gamma, theta, vega)
- Implied volatility surface visualization
- Unusual options activity scanner (volume > 3x open interest)
- Options flow scoring: "Smart money" classification based on trade size, exchange, and timing
- Max pain analysis
- Put/call ratio trending

**Elite-only:**
- Dark pool print data with block trade detection
- Options flow AI analysis ("Unusual call buying in XYZ ahead of earnings -- historically, this pattern preceded a 5%+ move 67% of the time")

### 5.5 Earnings Analysis Engine

**Priority:** P0

When a company reports earnings:

1. **T+0 seconds:** Earnings numbers detected (revenue, EPS, guidance) and compared to consensus
2. **T+30 seconds:** Beat/miss classification with magnitude scoring
3. **T+5 minutes:** AI analysis of the earnings release text, highlighting key metrics, guidance changes, and language shifts
4. **T+60 minutes:** Full earnings call transcript analysis when available:
   - Management tone scoring (confidence, evasiveness, uncertainty)
   - Key topic extraction (supply chain, pricing power, margin pressure)
   - Comparison to prior quarter transcript
   - Analyst question sentiment analysis
5. **T+24 hours:** Comprehensive earnings report with price action analysis, analyst reaction summary, and forward implications

### 5.6 Portfolio Intelligence

**Priority:** P1

Beyond basic portfolio tracking:

- **AI Portfolio Review:** Monthly AI-generated portfolio analysis covering concentration risk, sector exposure gaps, dividend sustainability, and rebalancing suggestions
- **Correlation Heatmap:** Real-time correlation matrix across portfolio holdings, with alerts when correlations spike (indicating reduced diversification)
- **Event Calendar:** Personalized calendar of upcoming earnings, ex-dividend dates, options expirations, and economic events for portfolio holdings
- **What-If Scenarios:** "What happens to my portfolio if rates rise 50bps?" -- stress testing using historical factor sensitivities
- **Tax Lot Awareness:** Track tax lots for optimal tax-loss harvesting suggestions

---

## 6. Revenue Model

### 6.1 Revenue Streams

| Stream | Year 1 Target | Year 3 Target | Description |
|--------|--------------|---------------|-------------|
| **Subscriptions** | $1.2M ARR | $15M ARR | Core membership revenue |
| **API Access Fees** | $50K ARR | $1M ARR | Elite tier API overage charges |
| **Data Licensing** | $0 | $500K ARR | Anonymized, aggregated user sentiment data |
| **Referral Partnerships** | $100K | $2M | Broker referral fees (Interactive Brokers, Schwab) |

### 6.2 Subscription Revenue Model

**Year 1 subscriber projections:**

| Tier | Subscribers (End Y1) | Monthly Revenue | Annual Revenue |
|------|---------------------|-----------------|----------------|
| Free | 50,000 | $0 | $0 |
| Starter | 3,000 | $57,000 | $684,000 |
| Pro | 800 | $39,200 | $470,400 |
| Elite | 50 | $7,450 | $89,400 |
| **Total** | **53,850** | **$103,650** | **$1,243,800** |

**Year 3 subscriber projections:**

| Tier | Subscribers (End Y3) | Monthly Revenue | Annual Revenue |
|------|---------------------|-----------------|----------------|
| Free | 500,000 | $0 | $0 |
| Starter | 25,000 | $475,000 | $5,700,000 |
| Pro | 7,000 | $343,000 | $4,116,000 |
| Elite | 500 | $74,500 | $894,000 |
| **Total** | **532,500** | **$892,500** | **$10,710,000** |

### 6.3 Pricing Rationale

**Starter at $19/month:**
- Anchored below TradingView Pro ($14.95/month) + Seeking Alpha Premium ($19.99/month) = $35/month
- A user consolidating these two services saves money while getting AI features neither offers
- $19 is an impulse purchase for anyone with a $10K+ portfolio

**Pro at $49/month:**
- Anchored below Koyfin Plus ($39/month) + TradingView Pro+ ($29.95/month) = $69/month
- Options data alone costs $30-50/month from most brokers
- The Fed analysis feature has no direct consumer competitor

**Elite at $149/month:**
- Anchored against Bloomberg ($2,083/month) at 7% of the cost
- Dark pool data historically available only via institutional terminals ($500+/month)
- API access alone would cost $200+/month from most data providers

---

## 7. Unit Economics

### 7.1 Customer Acquisition Cost (CAC)

| Channel | CAC Target | Notes |
|---------|-----------|-------|
| Organic (SEO, content) | $5 | Finance blog, YouTube, podcast |
| Paid social (Twitter/X, Reddit) | $25 | Targeted at finance communities |
| Paid search (Google) | $40 | High intent: "AI stock analysis" |
| Influencer partnerships | $15 | Finance YouTubers, Twitter/X FinTwit |
| Referral program | $10 | 1 month free for referrer + referee |
| **Blended CAC** | **$18** | Weighted average |

### 7.2 Lifetime Value (LTV)

| Tier | Monthly ARPU | Avg. Lifetime (months) | LTV |
|------|-------------|----------------------|-----|
| Starter | $19 | 14 | $266 |
| Pro | $49 | 20 | $980 |
| Elite | $149 | 30 | $4,470 |
| **Blended** | **$34** | **17** | **$578** |

### 7.3 LTV/CAC Ratio

**Blended LTV/CAC = $578 / $18 = 32.1x**

This is exceptionally healthy (benchmark: 3x is good, 5x+ is excellent). The high ratio is driven by:
- Low blended CAC due to strong organic channel (finance content)
- High retention in Pro and Elite tiers (sticky due to portfolio tracking + custom alerts)
- Upsell path from Starter to Pro increases effective LTV

### 7.4 Monthly Cost Per User

| Cost Category | Free | Starter | Pro | Elite |
|--------------|------|---------|-----|-------|
| Infrastructure (compute, storage) | $0.05 | $0.15 | $0.30 | $0.50 |
| Market data fees (per user allocation) | $0.00 | $0.50 | $1.50 | $5.00 |
| AI/LLM API costs | $0.10 | $0.80 | $3.50 | $12.00 |
| Support | $0.00 | $0.10 | $0.50 | $5.00 |
| **Total cost/user/month** | **$0.15** | **$1.55** | **$5.80** | **$22.50** |
| **Gross margin** | **N/A** | **91.8%** | **88.2%** | **84.9%** |

### 7.5 Break-Even Analysis

| Expense Category | Monthly Cost |
|-----------------|-------------|
| Team (5 engineers, 1 PM, 1 designer) | $120,000 |
| Infrastructure | $15,000 |
| Market data licenses | $8,000 |
| AI API costs (variable) | $12,000 |
| Office + misc | $5,000 |
| **Total monthly burn** | **$160,000** |

**Break-even point:** ~4,000 paid subscribers at blended $34 ARPU = $136,000/month (need $160K, so ~4,700 paid subscribers).

**Target timeline:** Month 10-12 post-launch.

### 7.6 Churn Targets

| Tier | Monthly Churn Target | Industry Benchmark |
|------|---------------------|-------------------|
| Starter | < 8% | 10-15% (consumer SaaS) |
| Pro | < 4% | 5-8% |
| Elite | < 2% | 3-5% |

Churn reduction strategies:
- Portfolio tracking creates data lock-in (users do not want to lose history)
- Custom alerts are high-effort to recreate on another platform
- AI learns user preferences over time, improving personalization
- Annual plans lock in commitment (20% discount incentive)

---

## 8. Success Metrics

### 8.1 North Star Metric

**Weekly Active Paid Subscribers (WAPS):** Paid subscribers who performed at least one meaningful action (viewed analysis, set alert, asked AI question) in the past 7 days.

This metric captures both acquisition (subscriber count) and engagement (active usage), which together predict retention.

### 8.2 Primary Metrics Dashboard

| Metric | Year 1 Target | Measurement |
|--------|--------------|-------------|
| MAU (Monthly Active Users) | 30,000 | Unique users with at least 1 session/month |
| Paid Conversion Rate | 7% | Free users converting to any paid tier within 90 days |
| Monthly Paid Subscribers | 3,850 | Total active paid subscriptions |
| Net Revenue Retention (NRR) | 115% | Expansion revenue from upgrades offsets churn |
| MRR (Monthly Recurring Revenue) | $103,650 | Total monthly subscription revenue |
| Gross Margin | > 85% | Revenue minus direct costs (infra, AI, data) |

### 8.3 Engagement Metrics

| Metric | Target | Rationale |
|--------|--------|-----------|
| DAU/MAU ratio | > 40% | Indicates daily habit formation |
| Sessions per user per week | > 4 | Multiple touchpoints = retention |
| AI queries per paid user per day | > 2 | Core feature engagement |
| Alert interaction rate | > 60% | Alerts driving re-engagement |
| Daily digest open rate | > 45% | Email/push engagement |
| Average session duration | > 5 min | Depth of engagement |
| Feature adoption (Pro+ features) | > 70% | Users getting value from what they pay for |

### 8.4 Quality Metrics

| Metric | Target | Rationale |
|--------|--------|-----------|
| NPS (Net Promoter Score) | > 50 | Exceptional = 50+, good = 30+ |
| App Store rating | > 4.7 | Top-tier finance app |
| Support ticket volume | < 2% of MAU/month | Product quality indicator |
| AI analysis accuracy (user feedback) | > 85% helpful | Users rate AI outputs |
| Time to first value | < 3 minutes | Onboarding effectiveness |

### 8.5 Financial Metrics

| Metric | Target | Tracking |
|--------|--------|----------|
| ARR | $1.2M (Year 1) | Monthly calculation |
| CAC Payback Period | < 3 months | By channel |
| LTV/CAC | > 10x | By tier and channel |
| Gross Margin | > 85% | Monthly P&L |
| Burn Multiple | < 2x | Net burn / net new ARR |

---

## 9. Non-Functional Requirements

### 9.1 Performance

| Requirement | Target | Measurement Method |
|-------------|--------|-------------------|
| API response time (p50) | < 50ms | Prometheus histograms |
| API response time (p99) | < 200ms | Prometheus histograms |
| WebSocket message latency | < 50ms | End-to-end (market event to client delivery) |
| AI analysis response time | < 10 seconds | Temporal workflow metrics |
| Search response time | < 30ms | Typesense query metrics |
| Page load time (web) | < 2 seconds | Lighthouse CI |
| Time to interactive (mobile) | < 3 seconds | Firebase Performance |

### 9.2 Availability & Reliability

| Requirement | Target | Notes |
|-------------|--------|-------|
| Overall uptime | 99.9% | 8.76 hours downtime/year maximum |
| Market hours uptime | 99.95% | 23 minutes downtime/year during market hours |
| Data freshness (real-time) | < 500ms | Quote staleness threshold |
| Data freshness (delayed) | < 15 minutes | Free tier data |
| RTO (Recovery Time Objective) | < 15 minutes | Full service restoration |
| RPO (Recovery Point Objective) | < 1 minute | Maximum data loss on failure |
| Planned maintenance window | Sunday 2-6 AM ET | Market-closed hours only |

### 9.3 Scalability

| Requirement | Target | Notes |
|-------------|--------|-------|
| Concurrent WebSocket connections | 100,000 | Per cluster, horizontally scalable |
| API requests per second | 10,000 | Sustained, with burst to 50,000 |
| Market data events per second | 500,000 | Peak market hours |
| Concurrent AI analysis workflows | 1,000 | Temporal capacity |
| User database size | 1M+ users | PostgreSQL capacity planning |
| Time-series storage | 5+ years tick data | QuestDB retention |

### 9.4 Security & Compliance

| Requirement | Target | Timeline |
|-------------|--------|----------|
| Data encryption at rest | AES-256 | Launch |
| Data encryption in transit | TLS 1.3 | Launch |
| Authentication | JWT (RS256) + OAuth2 | Launch |
| SOC 2 Type I | Certified | Month 12 |
| SOC 2 Type II | Certified | Month 18 |
| GDPR compliance | Compliant | Launch |
| CCPA compliance | Compliant | Launch |
| Penetration testing | Annual | Month 6 (first) |
| Vulnerability scanning | Weekly automated | Launch |
| PII handling | Encrypted, access-logged | Launch |
| Data retention policy | Published, user-deletable | Launch |

### 9.5 Accessibility

| Requirement | Target |
|-------------|--------|
| WCAG compliance | 2.1 Level AA |
| Screen reader support | Full (web and mobile) |
| Keyboard navigation | Complete (web) |
| Color contrast | 4.5:1 minimum |
| Font scaling | Up to 200% without loss of function |

---

## 10. Go-to-Market Strategy

### 10.1 Launch Strategy

**Phase 1: Closed Beta (Month 1-2)**
- 500 users from FinTwit, finance subreddits, and personal networks
- Focus: Core feature validation, AI quality tuning, infrastructure load testing
- Feedback mechanism: In-app surveys, weekly user interviews, dedicated Discord

**Phase 2: Open Beta (Month 3-4)**
- Public signup with waitlist (build demand)
- Free tier available to all, paid tiers at 50% launch discount
- Focus: Conversion funnel optimization, onboarding flow iteration
- PR push: Tech blogs (TechCrunch, The Verge), finance media (MarketWatch)

**Phase 3: General Availability (Month 5+)**
- Full pricing in effect
- Referral program launch
- Paid marketing begins (targeted Twitter/X, Google Search)

### 10.2 Content Marketing

- **Stoa Insights Blog:** Weekly deep-dive analysis posts (SEO play)
- **YouTube Channel:** Weekly market analysis using Stoa, building brand + demonstrating product
- **Stoa Podcast:** Interviews with professional traders on data-driven investing
- **Twitter/X Presence:** Real-time market commentary using Stoa AI, building FinTwit audience
- **Reddit:** Active participation in r/investing, r/options, r/stocks (value-add, not promotional)

### 10.3 Partnership Strategy

| Partner Type | Examples | Value Exchange |
|-------------|---------|----------------|
| Brokers | Interactive Brokers, Schwab, Alpaca | Referral fees, data integration |
| Finance influencers | FinTwit accounts (50K+) | Free Elite + revenue share |
| Finance education | Investopedia, Khan Academy | Co-branded content |
| Data providers | Polygon.io, IEX | Joint marketing, volume discounts |

---

## 11. Risks & Mitigations

### 11.1 Product Risks

| Risk | Probability | Impact | Mitigation |
|------|-------------|--------|------------|
| AI hallucination in financial analysis | High | Critical | Fact-verification layer, source linking, confidence scores, human review of prompt templates |
| LLM API cost exceeds projections | Medium | High | Cost monitoring per query, tier-based limits, caching of common analyses, batch processing during off-hours |
| Market data provider price increase | Medium | High | Multi-provider strategy (Polygon + IEX), annual contract negotiation, build self-service EDGAR pipeline |
| User perceives AI as financial advice | Medium | Critical | Clear disclaimers, legal review of all AI output, "analysis not advice" branding, Stoic Check feature |
| Free tier attracts only non-converting users | Medium | Medium | Aggressive free tier limitations, clear upgrade triggers, value demonstration in free tier |

### 11.2 Technical Risks

| Risk | Probability | Impact | Mitigation |
|------|-------------|--------|------------|
| WebSocket scaling bottleneck | Medium | High | Early extraction from monolith (Phase 2 architecture), load testing with 100K simulated connections |
| QuestDB operational complexity | Low | Medium | Dedicated monitoring, failover to TimescaleDB as backup, regular backup testing |
| Redpanda data loss | Low | Critical | 3-node cluster with replication factor 3, regular consumer offset monitoring |
| AI model degradation (API changes) | Medium | High | Automated quality monitoring, A/B testing of model versions, quick provider switching |

### 11.3 Business Risks

| Risk | Probability | Impact | Mitigation |
|------|-------------|--------|------------|
| Bloomberg / major player enters AI space | Medium | High | Speed of iteration, niche focus on retail, community moat |
| Regulatory scrutiny on AI financial tools | Medium | High | Proactive legal compliance, "analysis not advice" positioning, industry association participation |
| Bear market reduces retail trading interest | Medium | Medium | Portfolio protection features become more valuable in down markets; position as "all-weather" tool |
| Key person dependency (small team) | High | High | Documentation, pair programming, cross-training, competitive compensation |

---

## Appendix A: User Stories (Priority Ordered)

### P0 -- Must Have for Launch

| ID | As a... | I want to... | So that... |
|----|---------|-------------|-----------|
| US-001 | Free user | See a daily AI market summary | I stay informed without effort |
| US-002 | Free user | Search for any stock ticker | I can find companies I am interested in |
| US-003 | Free user | View basic stock charts (delayed) | I can see price history |
| US-004 | Starter user | Get real-time stock quotes | I see current prices when making decisions |
| US-005 | Starter user | See AI-scored news for my watchlist | I know which news matters |
| US-006 | Starter user | Ask the AI questions about a stock | I get analysis without reading 10-K filings |
| US-007 | Pro user | View options chains with Greeks | I can evaluate options trades |
| US-008 | Pro user | See real-time Fed speech analysis | I understand macro impact immediately |
| US-009 | Pro user | Set unlimited price and volume alerts | I never miss important moves |
| US-010 | Elite user | Access the API programmatically | I can integrate Stoa data into my models |

### P1 -- Should Have for Launch

| ID | As a... | I want to... | So that... |
|----|---------|-------------|-----------|
| US-011 | Any user | Create and manage watchlists | I can organize stocks I am tracking |
| US-012 | Paid user | Track my portfolio performance | I know my returns over time |
| US-013 | Pro user | See cross-asset correlations | I understand portfolio-level risk |
| US-014 | Pro user | Get AI earnings transcript analysis | I understand earnings beyond the numbers |
| US-015 | Elite user | See dark pool activity | I know what institutions are doing |
| US-016 | Elite user | Track insider transactions | I see when insiders buy or sell |

### P2 -- Nice to Have for Launch

| ID | As a... | I want to... | So that... |
|----|---------|-------------|-----------|
| US-017 | Any user | Import portfolio from brokerage CSV | I do not have to enter positions manually |
| US-018 | Pro user | Run what-if scenarios on my portfolio | I can stress-test my positions |
| US-019 | Elite user | Write custom alert expressions | I can alert on complex conditions |
| US-020 | Elite user | Access historical AI analyses | I can see how AI views evolved over time |

---

## Appendix B: Regulatory Considerations

Stoa must be clearly positioned as a **financial analysis tool**, not a **financial advisor**. Key distinctions:

1. **No buy/sell recommendations.** Stoa provides scores, analysis, and data. It never tells users to buy or sell a specific security.
2. **Disclaimers on every AI output.** Every AI-generated analysis includes: "This is AI-generated analysis, not investment advice. Always do your own research."
3. **No performance promises.** Marketing materials never claim or imply guaranteed returns.
4. **SEC Regulation Best Interest (Reg BI) compliance.** While Stoa is not a broker-dealer, we proactively comply with disclosure requirements.
5. **Data source attribution.** All data is attributed to its source (exchange, filing, news provider).

Legal counsel should review all AI prompt templates, marketing copy, and user-facing disclaimers before launch.

---

*This PRD is a living document. Features and priorities may shift based on user research, technical constraints, and market conditions. All changes require product team review and stakeholder notification.*
