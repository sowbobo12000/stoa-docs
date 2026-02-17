# Stoa -- Web Architecture (stoa-web)

> Comprehensive architecture documentation for the Stoa AI Stock Analysis Platform web client.

---

## Table of Contents

1. [Tech Stack](#1-tech-stack)
2. [Project Structure](#2-project-structure)
3. [SSR/CSR Strategy](#3-ssrcsr-strategy)
4. [Component Design System](#4-component-design-system)
5. [Real-Time Streaming](#5-real-time-streaming)
6. [State Management](#6-state-management)
7. [Chart Architecture](#7-chart-architecture)
8. [Auth Flow](#8-auth-flow)
9. [Payment Integration](#9-payment-integration)
10. [Performance](#10-performance)

---

## 1. Tech Stack

| Component | Technology | Version |
|-----------|-----------|---------|
| Framework | Next.js | 15.3 (App Router) |
| UI | React | 19.2 |
| Language | TypeScript | 5.8 |
| Styling | Tailwind CSS | 4.1 |
| State (Client) | Zustand | 5.0 |
| State (Server) | TanStack Query | 6.0 |
| Charts | TradingView Lightweight Charts | 5.0 |
| Forms | React Hook Form + Zod | - |
| Real-time | Native WebSocket | - |
| Auth | Auth.js (next-auth) | 5.0 |
| Payments | Stripe.js (subscriptions) | - |
| Testing | Vitest + Playwright | - |

### Why These Choices

- **Next.js 15.3 (App Router)**: Server components for SEO, streaming SSR, route groups, parallel routes, and built-in image/font optimization. The App Router is the stable default as of Next.js 14+ and provides the best DX for server/client component colocation.
- **React 19.2**: Server components, `use()` hook, Actions, optimistic updates, and the new compiler for automatic memoization.
- **TypeScript 5.8**: Full type safety, improved type inference, satisfies operator, and decorator support.
- **Tailwind CSS 4.1**: Utility-first CSS with CSS-native configuration (no more `tailwind.config.js` file), lightning-fast builds via the new Oxide engine, and zero-runtime CSS output.
- **Zustand 5.0**: Minimal boilerplate, TypeScript-first, no providers needed, and middleware support for persistence and devtools.
- **TanStack Query 6.0**: Automatic caching, background refetching, optimistic updates, and built-in stale-while-revalidate pattern.
- **TradingView Lightweight Charts 5.0**: Industry-standard financial charting with candlesticks, volume, technical indicators, and drawing tools. Lightweight (~45KB gzipped) compared to full TradingView widget.

---

## 2. Project Structure

```
stoa-web/
├── src/
│   ├── app/                                 # Next.js App Router
│   │   ├── (auth)/                          # Auth route group (no layout nesting)
│   │   │   ├── login/
│   │   │   │   └── page.tsx                 # Login page
│   │   │   ├── register/
│   │   │   │   └── page.tsx                 # Registration page
│   │   │   ├── forgot-password/
│   │   │   │   └── page.tsx
│   │   │   └── layout.tsx                   # Auth layout (centered card)
│   │   │
│   │   ├── (dashboard)/                     # Main dashboard route group
│   │   │   ├── page.tsx                     # Dashboard home (market overview)
│   │   │   ├── stocks/
│   │   │   │   ├── [symbol]/
│   │   │   │   │   ├── page.tsx             # Stock detail page
│   │   │   │   │   ├── loading.tsx          # Streaming loading UI
│   │   │   │   │   └── error.tsx            # Error boundary
│   │   │   │   └── page.tsx                 # Stock screener/list
│   │   │   ├── portfolio/
│   │   │   │   └── page.tsx                 # Portfolio tracker
│   │   │   ├── options/
│   │   │   │   ├── [symbol]/
│   │   │   │   │   └── page.tsx             # Options chain for a stock
│   │   │   │   └── page.tsx                 # Options scanner
│   │   │   ├── news/
│   │   │   │   ├── [articleId]/
│   │   │   │   │   └── page.tsx             # Single news article
│   │   │   │   └── page.tsx                 # News feed
│   │   │   ├── alerts/
│   │   │   │   └── page.tsx                 # Price & news alerts
│   │   │   ├── search/
│   │   │   │   └── page.tsx                 # Global search
│   │   │   ├── settings/
│   │   │   │   ├── page.tsx                 # General settings
│   │   │   │   ├── subscription/
│   │   │   │   │   └── page.tsx             # Subscription management
│   │   │   │   └── profile/
│   │   │   │       └── page.tsx             # Profile settings
│   │   │   └── layout.tsx                   # Dashboard layout (sidebar + header)
│   │   │
│   │   ├── api/                             # API routes (Route Handlers)
│   │   │   ├── auth/
│   │   │   │   └── [...nextauth]/
│   │   │   │       └── route.ts             # Auth.js catch-all route
│   │   │   ├── webhooks/
│   │   │   │   └── stripe/
│   │   │   │       └── route.ts             # Stripe webhook handler
│   │   │   └── trpc/
│   │   │       └── [trpc]/
│   │   │           └── route.ts             # Optional tRPC handler
│   │   │
│   │   ├── layout.tsx                       # Root layout
│   │   ├── loading.tsx                      # Root loading
│   │   ├── error.tsx                        # Root error boundary
│   │   ├── not-found.tsx                    # 404 page
│   │   └── global-error.tsx                 # Global error boundary
│   │
│   ├── components/
│   │   ├── ui/                              # Base UI components (atoms)
│   │   │   ├── button.tsx
│   │   │   ├── card.tsx
│   │   │   ├── input.tsx
│   │   │   ├── select.tsx
│   │   │   ├── dialog.tsx
│   │   │   ├── dropdown-menu.tsx
│   │   │   ├── badge.tsx
│   │   │   ├── skeleton.tsx
│   │   │   ├── toast.tsx
│   │   │   ├── tooltip.tsx
│   │   │   ├── tabs.tsx
│   │   │   ├── table.tsx
│   │   │   ├── switch.tsx
│   │   │   └── separator.tsx
│   │   │
│   │   ├── charts/                          # Chart components
│   │   │   ├── candlestick-chart.tsx        # Full TradingView candlestick
│   │   │   ├── line-chart.tsx               # Simple line chart
│   │   │   ├── volume-chart.tsx             # Volume bars
│   │   │   ├── sparkline.tsx                # Mini inline chart
│   │   │   ├── pie-chart.tsx                # Portfolio allocation
│   │   │   ├── indicator-overlay.tsx        # Technical indicator overlays
│   │   │   └── chart-toolbar.tsx            # Timeframe & drawing tools
│   │   │
│   │   ├── stock/                           # Stock-related components
│   │   │   ├── price-header.tsx             # Symbol, price, change display
│   │   │   ├── key-stats.tsx                # Market cap, P/E, volume, etc.
│   │   │   ├── watchlist-row.tsx            # Single watchlist entry
│   │   │   ├── watchlist-table.tsx          # Full watchlist table
│   │   │   ├── top-movers.tsx               # Gainers/losers carousel
│   │   │   ├── options-chain-table.tsx      # Options chain grid
│   │   │   ├── ai-analysis-card.tsx         # AI-generated analysis
│   │   │   └── sentiment-badge.tsx          # Bullish/bearish/neutral badge
│   │   │
│   │   ├── portfolio/                       # Portfolio components
│   │   │   ├── holdings-table.tsx
│   │   │   ├── performance-summary.tsx
│   │   │   └── allocation-chart.tsx
│   │   │
│   │   ├── news/                            # News components
│   │   │   ├── news-card.tsx
│   │   │   ├── news-feed.tsx
│   │   │   └── news-filters.tsx
│   │   │
│   │   └── layout/                          # Layout components
│   │       ├── header.tsx                   # Top navigation bar
│   │       ├── sidebar.tsx                  # Side navigation
│   │       ├── footer.tsx
│   │       ├── mobile-nav.tsx               # Mobile bottom navigation
│   │       ├── search-command.tsx            # Cmd+K global search
│   │       └── theme-toggle.tsx             # Dark/light mode switch
│   │
│   ├── hooks/                               # Custom React hooks
│   │   ├── use-websocket.ts                 # WebSocket connection hook
│   │   ├── use-stock-quote.ts               # Real-time quote subscription
│   │   ├── use-debounce.ts                  # Debounced value hook
│   │   ├── use-media-query.ts               # Responsive breakpoint hook
│   │   ├── use-local-storage.ts             # Persisted state hook
│   │   ├── use-intersection-observer.ts     # Lazy loading hook
│   │   └── use-keyboard-shortcut.ts         # Keyboard shortcut handler
│   │
│   ├── lib/                                 # Utility libraries
│   │   ├── api/                             # API client
│   │   │   ├── client.ts                    # Fetch wrapper with auth
│   │   │   ├── stocks.ts                    # Stock API functions
│   │   │   ├── portfolio.ts                 # Portfolio API functions
│   │   │   ├── news.ts                      # News API functions
│   │   │   ├── options.ts                   # Options API functions
│   │   │   ├── alerts.ts                    # Alerts API functions
│   │   │   └── types.ts                     # API response types
│   │   │
│   │   ├── ws/                              # WebSocket client
│   │   │   ├── client.ts                    # WebSocket connection manager
│   │   │   ├── messages.ts                  # Message types & serialization
│   │   │   └── reconnect.ts                 # Reconnection strategy
│   │   │
│   │   └── utils/
│   │       ├── format.ts                    # Number/date/currency formatting
│   │       ├── cn.ts                        # Tailwind class merge utility
│   │       ├── constants.ts                 # App constants
│   │       └── validators.ts                # Zod schemas
│   │
│   ├── stores/                              # Zustand stores
│   │   ├── theme-store.ts                   # Dark/light mode
│   │   ├── watchlist-store.ts               # Watchlist symbols
│   │   ├── websocket-store.ts               # WebSocket state & messages
│   │   ├── search-store.ts                  # Search state
│   │   └── ui-store.ts                      # UI state (sidebar open, modals)
│   │
│   ├── types/                               # TypeScript types
│   │   ├── stock.ts                         # Stock, Quote, Candle types
│   │   ├── portfolio.ts                     # Portfolio, Holding types
│   │   ├── options.ts                       # Options chain types
│   │   ├── news.ts                          # News article types
│   │   ├── user.ts                          # User, Subscription types
│   │   └── ws.ts                            # WebSocket message types
│   │
│   └── styles/                              # Global styles
│       └── globals.css                      # Tailwind directives, CSS variables
│
├── public/
│   ├── fonts/                               # Self-hosted fonts (Inter, JetBrains Mono)
│   ├── icons/                               # Favicons, PWA icons
│   └── og/                                  # Open Graph images
│
├── tests/
│   ├── unit/                                # Vitest unit tests
│   │   ├── components/
│   │   ├── hooks/
│   │   ├── stores/
│   │   └── lib/
│   └── e2e/                                 # Playwright end-to-end tests
│       ├── auth.spec.ts
│       ├── dashboard.spec.ts
│       ├── stock-detail.spec.ts
│       ├── portfolio.spec.ts
│       └── search.spec.ts
│
├── .env.local                               # Local environment variables
├── .env.example                             # Environment variable template
├── next.config.ts                           # Next.js configuration
├── tailwind.config.ts                       # Tailwind CSS configuration (v4 CSS-first)
├── tsconfig.json                            # TypeScript configuration
├── vitest.config.ts                         # Vitest configuration
├── playwright.config.ts                     # Playwright configuration
├── package.json
└── pnpm-lock.yaml
```

---

## 3. SSR/CSR Strategy

Stoa web uses a hybrid rendering strategy that leverages Next.js App Router's server and client component model to balance SEO, performance, and interactivity.

### 3.1 Server Components (Default)

By default, all components in the App Router are React Server Components (RSC). These run only on the server, produce zero client-side JavaScript, and stream HTML to the browser.

**Used for:**
- Stock detail page shell (meta tags, key stats, company info)
- News article pages (SEO-critical content)
- Search results pages
- Settings pages
- Layout components (sidebar, header structure)

```tsx
// app/(dashboard)/stocks/[symbol]/page.tsx  (Server Component)
import { getStockDetail } from '@/lib/api/stocks';
import { PriceHeader } from '@/components/stock/price-header';
import { KeyStats } from '@/components/stock/key-stats';
import { CandlestickChart } from '@/components/charts/candlestick-chart';
import { AiAnalysisCard } from '@/components/stock/ai-analysis-card';
import type { Metadata } from 'next';

interface StockPageProps {
  params: Promise<{ symbol: string }>;
}

export async function generateMetadata({ params }: StockPageProps): Promise<Metadata> {
  const { symbol } = await params;
  const stock = await getStockDetail(symbol);
  return {
    title: `${stock.name} (${stock.symbol}) - Stoa`,
    description: `Real-time stock analysis for ${stock.name}. Price: $${stock.price}, Change: ${stock.changePercent}%`,
    openGraph: {
      title: `${stock.symbol} Stock Analysis - Stoa`,
      description: `AI-powered analysis for ${stock.name}`,
      images: [`/api/og/stock/${stock.symbol}`],
    },
  };
}

export default async function StockPage({ params }: StockPageProps) {
  const { symbol } = await params;
  const stock = await getStockDetail(symbol);

  return (
    <div className="flex flex-col gap-6 p-6">
      {/* Server-rendered shell */}
      <PriceHeader stock={stock} />
      <KeyStats stock={stock} />

      {/* Client components for interactivity */}
      <CandlestickChart symbol={symbol} initialData={stock.history} />
      <AiAnalysisCard symbol={symbol} />
    </div>
  );
}
```

### 3.2 Client Components

Components that require browser APIs, event handlers, state, or effects are marked with `'use client'`.

**Used for:**
- Chart components (TradingView Lightweight Charts requires DOM)
- Real-time price tickers (WebSocket-connected)
- Search autocomplete (keyboard events, debouncing)
- Watchlist management (drag-and-drop, real-time updates)
- Theme toggle (client-side state)
- All form components

```tsx
// components/charts/candlestick-chart.tsx
'use client';

import { useRef, useEffect, useState } from 'react';
import { createChart, type IChartApi } from 'lightweight-charts';
import { useStockQuote } from '@/hooks/use-stock-quote';
import { ChartToolbar } from './chart-toolbar';
import type { Candle } from '@/types/stock';

interface CandlestickChartProps {
  symbol: string;
  initialData: Candle[];
}

export function CandlestickChart({ symbol, initialData }: CandlestickChartProps) {
  const chartContainerRef = useRef<HTMLDivElement>(null);
  const chartRef = useRef<IChartApi | null>(null);
  const [timeframe, setTimeframe] = useState('1D');
  const { quote } = useStockQuote(symbol); // Real-time via WebSocket

  useEffect(() => {
    if (!chartContainerRef.current) return;

    const chart = createChart(chartContainerRef.current, {
      layout: { background: { type: 'solid', color: 'transparent' } },
      grid: { vertLines: { visible: false }, horzLines: { visible: false } },
      timeScale: { timeVisible: true },
    });

    const candleSeries = chart.addCandlestickSeries({
      upColor: '#00C853',
      downColor: '#FF1744',
      borderVisible: false,
      wickUpColor: '#00C853',
      wickDownColor: '#FF1744',
    });

    candleSeries.setData(initialData);
    chartRef.current = chart;

    return () => chart.remove();
  }, [initialData]);

  // Update chart with real-time data
  useEffect(() => {
    if (quote && chartRef.current) {
      // Update the last candle with real-time price
    }
  }, [quote]);

  return (
    <div className="rounded-xl border bg-card p-4">
      <ChartToolbar timeframe={timeframe} onTimeframeChange={setTimeframe} />
      <div ref={chartContainerRef} className="h-[400px] w-full" />
    </div>
  );
}
```

### 3.3 Streaming & Suspense

Next.js streaming SSR is used to progressively render the page. Heavy data fetches do not block the initial HTML:

```tsx
// app/(dashboard)/stocks/[symbol]/page.tsx
import { Suspense } from 'react';
import { StockNewsSkeleton } from '@/components/ui/skeleton';
import { StockNews } from '@/components/stock/stock-news';

export default async function StockPage({ params }: StockPageProps) {
  const { symbol } = await params;

  return (
    <div className="flex flex-col gap-6 p-6">
      {/* Immediately rendered */}
      <PriceHeader symbol={symbol} />

      {/* Streamed in when ready */}
      <Suspense fallback={<StockNewsSkeleton />}>
        <StockNews symbol={symbol} />
      </Suspense>
    </div>
  );
}
```

### 3.4 Rendering Strategy Summary

| Page / Component | Rendering | Reason |
|-----------------|-----------|--------|
| Stock detail shell | SSR (Server Component) | SEO, fast initial paint |
| News articles | SSR (Server Component) | SEO, shareable |
| Dashboard home | SSR + Client hydration | SEO for top-level, interactive widgets |
| Candlestick chart | Client Component | Requires DOM, WebSocket |
| Real-time prices | Client Component | WebSocket updates |
| Options chain | Client Component | Interactive table, filters |
| Portfolio | Client Component | User-specific, interactive |
| Auth pages | Server Component + Client form | Progressive enhancement |
| Search | Client Component | Keyboard events, debounce |
| Settings | Server Component | Mostly static content |

---

## 4. Component Design System

### 4.1 Design Principles

Stoa follows an **Atomic Design** methodology adapted to the React component model:

| Level | Name | Examples |
|-------|------|---------|
| Atoms | `ui/` | Button, Input, Badge, Skeleton, Tooltip |
| Molecules | `stock/`, `news/` | PriceHeader, NewsCard, SentimentBadge |
| Organisms | Page sections | WatchlistTable, OptionsChainTable, NewsFeed |
| Templates | `layout/` | DashboardLayout, AuthLayout |
| Pages | `app/` routes | StockPage, PortfolioPage, DashboardPage |

### 4.2 Base UI Components

All base UI components are headless-first, using `class-variance-authority` (CVA) for variant management and `tailwind-merge` for safe class composition.

```tsx
// components/ui/button.tsx
import { cva, type VariantProps } from 'class-variance-authority';
import { cn } from '@/lib/utils/cn';
import { forwardRef, type ButtonHTMLAttributes } from 'react';

const buttonVariants = cva(
  'inline-flex items-center justify-center whitespace-nowrap rounded-lg text-sm font-medium transition-colors focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-ring disabled:pointer-events-none disabled:opacity-50',
  {
    variants: {
      variant: {
        default: 'bg-primary text-primary-foreground hover:bg-primary/90',
        destructive: 'bg-destructive text-destructive-foreground hover:bg-destructive/90',
        outline: 'border border-input bg-background hover:bg-accent hover:text-accent-foreground',
        ghost: 'hover:bg-accent hover:text-accent-foreground',
        link: 'text-primary underline-offset-4 hover:underline',
      },
      size: {
        default: 'h-10 px-4 py-2',
        sm: 'h-9 rounded-md px-3',
        lg: 'h-11 rounded-md px-8',
        icon: 'h-10 w-10',
      },
    },
    defaultVariants: {
      variant: 'default',
      size: 'default',
    },
  }
);

export interface ButtonProps
  extends ButtonHTMLAttributes<HTMLButtonElement>,
    VariantProps<typeof buttonVariants> {
  isLoading?: boolean;
}

const Button = forwardRef<HTMLButtonElement, ButtonProps>(
  ({ className, variant, size, isLoading, children, disabled, ...props }, ref) => {
    return (
      <button
        className={cn(buttonVariants({ variant, size, className }))}
        ref={ref}
        disabled={disabled || isLoading}
        {...props}
      >
        {isLoading ? (
          <span className="mr-2 h-4 w-4 animate-spin rounded-full border-2 border-current border-t-transparent" />
        ) : null}
        {children}
      </button>
    );
  }
);
Button.displayName = 'Button';

export { Button, buttonVariants };
```

### 4.3 Theme System

Stoa supports dark and light themes using CSS custom properties and Tailwind CSS:

```css
/* styles/globals.css */
@import 'tailwindcss';

@layer base {
  :root {
    --background: 0 0% 100%;
    --foreground: 240 10% 3.9%;
    --card: 0 0% 100%;
    --card-foreground: 240 10% 3.9%;
    --primary: 217 91% 60%;
    --primary-foreground: 0 0% 100%;
    --secondary: 240 4.8% 95.9%;
    --secondary-foreground: 240 5.9% 10%;
    --muted: 240 4.8% 95.9%;
    --muted-foreground: 240 3.8% 46.1%;
    --accent: 240 4.8% 95.9%;
    --accent-foreground: 240 5.9% 10%;
    --destructive: 0 84.2% 60.2%;
    --border: 240 5.9% 90%;
    --ring: 217 91% 60%;
    --radius: 0.75rem;

    /* Financial colors */
    --gain: 145 100% 39%;
    --loss: 350 100% 55%;
  }

  .dark {
    --background: 240 10% 3.9%;
    --foreground: 0 0% 90%;
    --card: 240 6% 10%;
    --card-foreground: 0 0% 90%;
    --primary: 217 91% 75%;
    --primary-foreground: 240 10% 3.9%;
    --secondary: 240 3.7% 15.9%;
    --secondary-foreground: 0 0% 90%;
    --muted: 240 3.7% 15.9%;
    --muted-foreground: 240 5% 64.9%;
    --accent: 240 3.7% 15.9%;
    --accent-foreground: 0 0% 90%;
    --destructive: 0 72% 51%;
    --border: 240 3.7% 15.9%;
    --ring: 217 91% 75%;

    /* Financial colors - dark mode */
    --gain: 145 100% 63%;
    --loss: 0 100% 75%;
  }
}
```

### 4.4 Responsive Breakpoints

| Breakpoint | Width | Target |
|-----------|-------|--------|
| `sm` | 640px | Mobile landscape |
| `md` | 768px | Tablets |
| `lg` | 1024px | Small laptops |
| `xl` | 1280px | Desktops |
| `2xl` | 1536px | Large monitors |

**Layout behavior:**
- **Mobile (< 768px)**: Single column, bottom navigation, simplified charts, swipeable watchlist.
- **Tablet (768px - 1024px)**: Two-column layout, collapsible sidebar, full charts.
- **Desktop (> 1024px)**: Three-column layout (sidebar + main + detail panel), persistent sidebar, full chart with drawing tools.

---

## 5. Real-Time Streaming

### 5.1 WebSocket Client

```typescript
// lib/ws/client.ts
import { WebSocketMessage, parseMessage, serializeMessage } from './messages';
import { createReconnectStrategy } from './reconnect';

export type ConnectionStatus = 'connecting' | 'connected' | 'disconnected' | 'reconnecting';

export interface WebSocketClient {
  connect: (token: string) => void;
  disconnect: () => void;
  subscribe: (symbols: string[]) => void;
  unsubscribe: (symbols: string[]) => void;
  onMessage: (callback: (msg: WebSocketMessage) => void) => () => void;
  onStatusChange: (callback: (status: ConnectionStatus) => void) => () => void;
  getStatus: () => ConnectionStatus;
}

export function createWebSocketClient(url: string): WebSocketClient {
  let ws: WebSocket | null = null;
  let status: ConnectionStatus = 'disconnected';
  const messageListeners = new Set<(msg: WebSocketMessage) => void>();
  const statusListeners = new Set<(status: ConnectionStatus) => void>();
  const messageQueue: string[] = [];
  const reconnect = createReconnectStrategy({
    maxAttempts: 10,
    baseDelayMs: 1000,
    maxDelayMs: 30000,
  });

  function setStatus(newStatus: ConnectionStatus) {
    status = newStatus;
    statusListeners.forEach((cb) => cb(newStatus));
  }

  function flushQueue() {
    while (messageQueue.length > 0 && ws?.readyState === WebSocket.OPEN) {
      const msg = messageQueue.shift()!;
      ws.send(msg);
    }
  }

  function send(data: object) {
    const serialized = JSON.stringify(data);
    if (ws?.readyState === WebSocket.OPEN) {
      ws.send(serialized);
    } else {
      messageQueue.push(serialized);
    }
  }

  function connect(token: string) {
    if (ws?.readyState === WebSocket.OPEN) return;

    setStatus('connecting');
    ws = new WebSocket(`${url}?token=${token}`);

    ws.onopen = () => {
      setStatus('connected');
      reconnect.reset();
      flushQueue();
    };

    ws.onmessage = (event) => {
      const msg = parseMessage(event.data);
      if (msg) {
        messageListeners.forEach((cb) => cb(msg));
      }
    };

    ws.onclose = (event) => {
      setStatus('disconnected');
      if (event.code !== 1000) {
        // Abnormal close -- attempt reconnection
        setStatus('reconnecting');
        reconnect.attempt(() => connect(token));
      }
    };

    ws.onerror = () => {
      // onerror is always followed by onclose, so reconnect happens there
    };
  }

  function disconnect() {
    reconnect.reset();
    ws?.close(1000, 'User disconnect');
    ws = null;
    setStatus('disconnected');
  }

  function subscribe(symbols: string[]) {
    send({ action: 'subscribe', symbols });
  }

  function unsubscribe(symbols: string[]) {
    send({ action: 'unsubscribe', symbols });
  }

  function onMessage(callback: (msg: WebSocketMessage) => void) {
    messageListeners.add(callback);
    return () => messageListeners.delete(callback);
  }

  function onStatusChange(callback: (status: ConnectionStatus) => void) {
    statusListeners.add(callback);
    return () => statusListeners.delete(callback);
  }

  return {
    connect,
    disconnect,
    subscribe,
    unsubscribe,
    onMessage,
    onStatusChange,
    getStatus: () => status,
  };
}
```

### 5.2 Reconnection Strategy

```typescript
// lib/ws/reconnect.ts
interface ReconnectOptions {
  maxAttempts: number;
  baseDelayMs: number;
  maxDelayMs: number;
}

export function createReconnectStrategy(options: ReconnectOptions) {
  let attempt = 0;
  let timeoutId: ReturnType<typeof setTimeout> | null = null;

  function calculateDelay(): number {
    const exponential = Math.min(
      options.baseDelayMs * Math.pow(2, attempt),
      options.maxDelayMs
    );
    // Add jitter: +/- 25%
    const jitter = exponential * 0.25 * (Math.random() * 2 - 1);
    return Math.floor(exponential + jitter);
  }

  return {
    attempt(callback: () => void) {
      if (attempt >= options.maxAttempts) {
        console.error('[WS] Max reconnection attempts reached');
        return;
      }

      const delay = calculateDelay();
      console.log(`[WS] Reconnecting in ${delay}ms (attempt ${attempt + 1}/${options.maxAttempts})`);

      timeoutId = setTimeout(() => {
        attempt++;
        callback();
      }, delay);
    },

    reset() {
      attempt = 0;
      if (timeoutId) {
        clearTimeout(timeoutId);
        timeoutId = null;
      }
    },

    getAttempt: () => attempt,
  };
}
```

### 5.3 WebSocket React Hook

```typescript
// hooks/use-websocket.ts
'use client';

import { useEffect, useRef } from 'react';
import { useSession } from 'next-auth/react';
import { createWebSocketClient, type WebSocketClient, type ConnectionStatus } from '@/lib/ws/client';
import { useWebSocketStore } from '@/stores/websocket-store';

const WS_URL = process.env.NEXT_PUBLIC_WS_URL!;

let sharedClient: WebSocketClient | null = null;

function getSharedClient(): WebSocketClient {
  if (!sharedClient) {
    sharedClient = createWebSocketClient(WS_URL);
  }
  return sharedClient;
}

export function useWebSocket() {
  const { data: session } = useSession();
  const setStatus = useWebSocketStore((s) => s.setStatus);
  const clientRef = useRef(getSharedClient());

  useEffect(() => {
    const client = clientRef.current;
    const token = session?.accessToken;
    if (!token) return;

    client.connect(token);

    const unsubStatus = client.onStatusChange((status: ConnectionStatus) => {
      setStatus(status);
    });

    return () => {
      unsubStatus();
    };
  }, [session?.accessToken, setStatus]);

  return clientRef.current;
}
```

### 5.4 Real-Time Quote Hook

```typescript
// hooks/use-stock-quote.ts
'use client';

import { useEffect, useState } from 'react';
import { useWebSocket } from './use-websocket';
import type { Quote } from '@/types/stock';
import type { WebSocketMessage } from '@/lib/ws/messages';

export function useStockQuote(symbol: string) {
  const ws = useWebSocket();
  const [quote, setQuote] = useState<Quote | null>(null);

  useEffect(() => {
    ws.subscribe([symbol]);

    const unsub = ws.onMessage((msg: WebSocketMessage) => {
      if (msg.type === 'quote_update' && msg.symbol === symbol) {
        setQuote({
          symbol: msg.symbol,
          price: msg.price,
          change: msg.change,
          changePercent: msg.changePercent,
          volume: msg.volume,
          updatedAt: new Date(msg.timestamp),
        });
      }
    });

    return () => {
      ws.unsubscribe([symbol]);
      unsub();
    };
  }, [symbol, ws]);

  return { quote };
}
```

---

## 6. State Management

### 6.1 Architecture Overview

Stoa separates state into two categories:

| Category | Tool | Examples |
|----------|------|---------|
| **Client State** | Zustand | Theme preference, sidebar open/closed, selected timeframe, watchlist order, search query |
| **Server State** | TanStack Query | Stock quotes, portfolio data, news articles, options chains, user profile |

This separation prevents the common pitfall of mixing UI state with server cache, leading to cleaner code and better caching behavior.

### 6.2 Zustand Stores

```typescript
// stores/theme-store.ts
import { create } from 'zustand';
import { persist } from 'zustand/middleware';

type Theme = 'light' | 'dark' | 'system';

interface ThemeState {
  theme: Theme;
  setTheme: (theme: Theme) => void;
  resolvedTheme: 'light' | 'dark';
}

export const useThemeStore = create<ThemeState>()(
  persist(
    (set) => ({
      theme: 'system',
      resolvedTheme: 'dark',
      setTheme: (theme) => {
        const resolved =
          theme === 'system'
            ? window.matchMedia('(prefers-color-scheme: dark)').matches
              ? 'dark'
              : 'light'
            : theme;

        document.documentElement.classList.toggle('dark', resolved === 'dark');
        set({ theme, resolvedTheme: resolved });
      },
    }),
    {
      name: 'stoa-theme',
    }
  )
);
```

```typescript
// stores/watchlist-store.ts
import { create } from 'zustand';
import { persist } from 'zustand/middleware';

interface WatchlistState {
  symbols: string[];
  addSymbol: (symbol: string) => void;
  removeSymbol: (symbol: string) => void;
  reorderSymbols: (symbols: string[]) => void;
}

export const useWatchlistStore = create<WatchlistState>()(
  persist(
    (set) => ({
      symbols: ['AAPL', 'GOOGL', 'MSFT', 'AMZN', 'TSLA'],
      addSymbol: (symbol) =>
        set((state) => ({
          symbols: state.symbols.includes(symbol)
            ? state.symbols
            : [...state.symbols, symbol],
        })),
      removeSymbol: (symbol) =>
        set((state) => ({
          symbols: state.symbols.filter((s) => s !== symbol),
        })),
      reorderSymbols: (symbols) => set({ symbols }),
    }),
    {
      name: 'stoa-watchlist',
    }
  )
);
```

```typescript
// stores/websocket-store.ts
import { create } from 'zustand';
import type { ConnectionStatus } from '@/lib/ws/client';
import type { Quote } from '@/types/stock';

interface WebSocketState {
  status: ConnectionStatus;
  quotes: Record<string, Quote>;
  setStatus: (status: ConnectionStatus) => void;
  updateQuote: (symbol: string, quote: Quote) => void;
}

export const useWebSocketStore = create<WebSocketState>()((set) => ({
  status: 'disconnected',
  quotes: {},
  setStatus: (status) => set({ status }),
  updateQuote: (symbol, quote) =>
    set((state) => ({
      quotes: { ...state.quotes, [symbol]: quote },
    })),
}));
```

### 6.3 TanStack Query (Server State)

```typescript
// hooks/use-stock-detail.ts (example TanStack Query usage)
import { useQuery } from '@tanstack/react-query';
import { getStockDetail, getStockHistory } from '@/lib/api/stocks';
import type { StockDetail, Candle } from '@/types/stock';

export function useStockDetail(symbol: string) {
  return useQuery<StockDetail>({
    queryKey: ['stock', symbol],
    queryFn: () => getStockDetail(symbol),
    staleTime: 5 * 60 * 1000,      // 5 minutes
    gcTime: 30 * 60 * 1000,         // 30 minutes garbage collection
    refetchOnWindowFocus: true,
    refetchInterval: 60 * 1000,     // Refetch every minute during market hours
  });
}

export function useStockHistory(symbol: string, interval: string, range: string) {
  return useQuery<Candle[]>({
    queryKey: ['stock-history', symbol, interval, range],
    queryFn: () => getStockHistory(symbol, interval, range),
    staleTime: interval === '1m' ? 60 * 1000 : 5 * 60 * 1000,
    placeholderData: (previousData) => previousData, // Keep old data while fetching new
  });
}
```

### 6.4 Query Client Configuration

```typescript
// app/providers.tsx
'use client';

import { QueryClient, QueryClientProvider } from '@tanstack/react-query';
import { ReactQueryDevtools } from '@tanstack/react-query-devtools';
import { useState, type ReactNode } from 'react';

export function Providers({ children }: { children: ReactNode }) {
  const [queryClient] = useState(
    () =>
      new QueryClient({
        defaultOptions: {
          queries: {
            staleTime: 60 * 1000,          // 1 minute default
            gcTime: 10 * 60 * 1000,         // 10 minutes
            retry: 3,
            retryDelay: (attemptIndex) => Math.min(1000 * 2 ** attemptIndex, 30000),
            refetchOnWindowFocus: true,
            refetchOnReconnect: true,
          },
          mutations: {
            retry: 1,
          },
        },
      })
  );

  return (
    <QueryClientProvider client={queryClient}>
      {children}
      {process.env.NODE_ENV === 'development' && <ReactQueryDevtools />}
    </QueryClientProvider>
  );
}
```

---

## 7. Chart Architecture

### 7.1 TradingView Lightweight Charts Integration

Stoa uses TradingView Lightweight Charts v5.0 as its primary charting library. The integration is wrapped in a set of React components that handle lifecycle, resizing, theming, and real-time updates.

### 7.2 Chart Component Hierarchy

```
CandlestickChart (organism)
├── ChartToolbar (molecule)
│   ├── TimeframeSelector
│   ├── ChartTypeToggle (candle, line, area)
│   ├── IndicatorDropdown
│   └── DrawingToolPicker
├── ChartCanvas (atom - the <div> where LWC renders)
├── IndicatorOverlay (molecule)
│   ├── MA (Moving Average lines)
│   ├── RSI (separate pane)
│   ├── MACD (separate pane)
│   └── BollingerBands (overlay)
└── VolumeChart (atom - attached as a secondary series)
```

### 7.3 Timeframe Switching

| Button | Interval | Range | Data Points |
|--------|----------|-------|-------------|
| 1D | 5min | 1 day | ~78 |
| 1W | 15min | 1 week | ~130 |
| 1M | 1hour | 1 month | ~160 |
| 3M | 1day | 3 months | ~63 |
| 1Y | 1day | 1 year | ~252 |
| 5Y | 1week | 5 years | ~260 |
| All | 1month | max | varies |

### 7.4 Custom Indicators

Indicators are computed client-side from the raw candle data:

```typescript
// lib/indicators/moving-average.ts
export function calculateSMA(data: number[], period: number): (number | null)[] {
  const result: (number | null)[] = [];
  for (let i = 0; i < data.length; i++) {
    if (i < period - 1) {
      result.push(null);
      continue;
    }
    const slice = data.slice(i - period + 1, i + 1);
    const sum = slice.reduce((a, b) => a + b, 0);
    result.push(sum / period);
  }
  return result;
}

export function calculateEMA(data: number[], period: number): (number | null)[] {
  const result: (number | null)[] = [];
  const multiplier = 2 / (period + 1);
  let ema: number | null = null;

  for (let i = 0; i < data.length; i++) {
    if (i < period - 1) {
      result.push(null);
      continue;
    }
    if (ema === null) {
      // First EMA is the SMA
      const slice = data.slice(0, period);
      ema = slice.reduce((a, b) => a + b, 0) / period;
    } else {
      ema = (data[i] - ema) * multiplier + ema;
    }
    result.push(ema);
  }
  return result;
}
```

### 7.5 Drawing Tools

Drawing tools (trendlines, horizontal lines, Fibonacci retracements) are implemented using the Lightweight Charts plugin API. Drawing state is persisted to `localStorage` per symbol.

| Tool | Type | Persistence |
|------|------|-------------|
| Trendline | Line from point A to B | localStorage |
| Horizontal Line | Fixed price level | localStorage |
| Fibonacci Retracement | Multi-line overlay | localStorage |
| Rectangle | Highlight zone | localStorage |
| Text Note | Annotation at point | localStorage |

---

## 8. Auth Flow

### 8.1 Auth.js Configuration

```typescript
// app/api/auth/[...nextauth]/route.ts
import NextAuth from 'next-auth';
import { authConfig } from '@/lib/auth/config';

const handler = NextAuth(authConfig);
export { handler as GET, handler as POST };
```

```typescript
// lib/auth/config.ts
import type { NextAuthConfig } from 'next-auth';
import Google from 'next-auth/providers/google';
import Apple from 'next-auth/providers/apple';
import Credentials from 'next-auth/providers/credentials';
import { z } from 'zod';

export const authConfig: NextAuthConfig = {
  providers: [
    Google({
      clientId: process.env.GOOGLE_CLIENT_ID!,
      clientSecret: process.env.GOOGLE_CLIENT_SECRET!,
    }),
    Apple({
      clientId: process.env.APPLE_CLIENT_ID!,
      clientSecret: process.env.APPLE_CLIENT_SECRET!,
    }),
    Credentials({
      name: 'Email',
      credentials: {
        email: { label: 'Email', type: 'email' },
        password: { label: 'Password', type: 'password' },
      },
      async authorize(credentials) {
        const parsed = z
          .object({
            email: z.string().email(),
            password: z.string().min(8),
          })
          .safeParse(credentials);

        if (!parsed.success) return null;

        const res = await fetch(`${process.env.API_URL}/v1/auth/login`, {
          method: 'POST',
          headers: { 'Content-Type': 'application/json' },
          body: JSON.stringify(parsed.data),
        });

        if (!res.ok) return null;
        const user = await res.json();
        return user;
      },
    }),
  ],

  callbacks: {
    async jwt({ token, user, account }) {
      if (account && user) {
        // Initial sign in -- exchange provider token for Stoa API tokens
        const res = await fetch(`${process.env.API_URL}/v1/auth/oauth`, {
          method: 'POST',
          headers: { 'Content-Type': 'application/json' },
          body: JSON.stringify({
            provider: account.provider,
            providerToken: account.access_token,
            idToken: account.id_token,
          }),
        });
        const data = await res.json();
        token.accessToken = data.accessToken;
        token.refreshToken = data.refreshToken;
        token.accessTokenExpires = data.expiresAt;
        token.userId = data.userId;
        token.subscriptionTier = data.subscriptionTier;
      }

      // Return previous token if the access token has not expired
      if (Date.now() < (token.accessTokenExpires as number)) {
        return token;
      }

      // Access token has expired, try to refresh it
      return refreshAccessToken(token);
    },

    async session({ session, token }) {
      session.accessToken = token.accessToken as string;
      session.userId = token.userId as string;
      session.subscriptionTier = token.subscriptionTier as string;
      return session;
    },
  },

  pages: {
    signIn: '/login',
    error: '/login',
  },

  session: {
    strategy: 'jwt',
    maxAge: 30 * 24 * 60 * 60, // 30 days
  },
};
```

### 8.2 Route Protection Middleware

```typescript
// middleware.ts
import { auth } from '@/lib/auth/config';
import { NextResponse } from 'next/server';

const protectedRoutes = ['/portfolio', '/alerts', '/settings'];
const authRoutes = ['/login', '/register', '/forgot-password'];

export default auth((req) => {
  const { pathname } = req.nextUrl;
  const isAuthenticated = !!req.auth;

  // Redirect authenticated users away from auth pages
  if (isAuthenticated && authRoutes.some((route) => pathname.startsWith(route))) {
    return NextResponse.redirect(new URL('/', req.url));
  }

  // Redirect unauthenticated users to login
  if (!isAuthenticated && protectedRoutes.some((route) => pathname.startsWith(route))) {
    const loginUrl = new URL('/login', req.url);
    loginUrl.searchParams.set('callbackUrl', pathname);
    return NextResponse.redirect(loginUrl);
  }

  return NextResponse.next();
});

export const config = {
  matcher: ['/((?!api|_next/static|_next/image|favicon.ico|public).*)'],
};
```

### 8.3 Auth Flow Diagram

```
User clicks "Sign in with Google"
        |
        v
Auth.js redirects to Google OAuth consent
        |
        v
Google returns authorization code
        |
        v
Auth.js exchanges code for Google tokens
        |
        v
jwt callback: POST /v1/auth/oauth to Stoa backend
        |
        v
Backend verifies Google token, creates/finds user
        |
        v
Backend returns Stoa access token + refresh token
        |
        v
Tokens stored in encrypted JWT session cookie
        |
        v
Subsequent requests: middleware checks session
        |
        v
API calls use session.accessToken as Bearer token
        |
        v
On token expiry: jwt callback refreshes via /v1/auth/refresh
```

---

## 9. Payment Integration

### 9.1 Subscription Tiers

| Tier | Monthly Price | Annual Price | Features |
|------|--------------|-------------|----------|
| Free | $0 | $0 | 5 watchlist stocks, delayed quotes, basic news |
| Plus | $9.99 | $99/yr | Unlimited watchlist, real-time quotes, AI analysis, options chain |
| Pro | $29.99 | $249/yr | Everything in Plus + portfolio tracking, advanced alerts, priority support |

### 9.2 Stripe Checkout Flow

```typescript
// app/(dashboard)/settings/subscription/page.tsx
'use client';

import { useState } from 'react';
import { useSession } from 'next-auth/react';
import { loadStripe } from '@stripe/stripe-js';
import { Button } from '@/components/ui/button';
import { Card } from '@/components/ui/card';

const stripePromise = loadStripe(process.env.NEXT_PUBLIC_STRIPE_PUBLISHABLE_KEY!);

const plans = [
  {
    name: 'Plus',
    monthlyPriceId: 'price_plus_monthly',
    annualPriceId: 'price_plus_annual',
    monthlyPrice: '$9.99',
    annualPrice: '$99',
    features: ['Unlimited watchlist', 'Real-time quotes', 'AI analysis', 'Options chain'],
  },
  {
    name: 'Pro',
    monthlyPriceId: 'price_pro_monthly',
    annualPriceId: 'price_pro_annual',
    monthlyPrice: '$29.99',
    annualPrice: '$249',
    features: ['Everything in Plus', 'Portfolio tracking', 'Advanced alerts', 'Priority support'],
  },
];

export default function SubscriptionPage() {
  const { data: session } = useSession();
  const [isAnnual, setIsAnnual] = useState(false);
  const [loading, setLoading] = useState<string | null>(null);

  async function handleSubscribe(priceId: string) {
    setLoading(priceId);
    try {
      const res = await fetch('/api/stripe/create-checkout-session', {
        method: 'POST',
        headers: { 'Content-Type': 'application/json' },
        body: JSON.stringify({ priceId }),
      });
      const { sessionId } = await res.json();
      const stripe = await stripePromise;
      await stripe?.redirectToCheckout({ sessionId });
    } catch (error) {
      console.error('Checkout error:', error);
    } finally {
      setLoading(null);
    }
  }

  return (
    <div className="mx-auto max-w-4xl p-6">
      <h1 className="text-3xl font-bold">Choose Your Plan</h1>
      {/* Billing toggle, plan cards, subscribe buttons */}
    </div>
  );
}
```

### 9.3 Stripe Checkout API Route

```typescript
// app/api/stripe/create-checkout-session/route.ts
import { NextResponse } from 'next/server';
import Stripe from 'stripe';
import { auth } from '@/lib/auth/config';

const stripe = new Stripe(process.env.STRIPE_SECRET_KEY!);

export async function POST(request: Request) {
  const session = await auth();
  if (!session?.userId) {
    return NextResponse.json({ error: 'Unauthorized' }, { status: 401 });
  }

  const { priceId } = await request.json();

  const checkoutSession = await stripe.checkout.sessions.create({
    customer_email: session.user?.email ?? undefined,
    mode: 'subscription',
    payment_method_types: ['card'],
    line_items: [{ price: priceId, quantity: 1 }],
    success_url: `${process.env.NEXT_PUBLIC_APP_URL}/settings/subscription?success=true`,
    cancel_url: `${process.env.NEXT_PUBLIC_APP_URL}/settings/subscription?canceled=true`,
    metadata: {
      userId: session.userId,
    },
    subscription_data: {
      metadata: {
        userId: session.userId,
      },
    },
  });

  return NextResponse.json({ sessionId: checkoutSession.id });
}
```

### 9.4 Stripe Webhook Handler

```typescript
// app/api/webhooks/stripe/route.ts
import { NextResponse } from 'next/server';
import Stripe from 'stripe';

const stripe = new Stripe(process.env.STRIPE_SECRET_KEY!);
const webhookSecret = process.env.STRIPE_WEBHOOK_SECRET!;

export async function POST(request: Request) {
  const body = await request.text();
  const signature = request.headers.get('stripe-signature')!;

  let event: Stripe.Event;
  try {
    event = stripe.webhooks.constructEvent(body, signature, webhookSecret);
  } catch (err) {
    console.error('Webhook signature verification failed:', err);
    return NextResponse.json({ error: 'Invalid signature' }, { status: 400 });
  }

  switch (event.type) {
    case 'checkout.session.completed': {
      const session = event.data.object as Stripe.Checkout.Session;
      const userId = session.metadata?.userId;
      if (userId) {
        // Notify backend to update subscription
        await fetch(`${process.env.API_URL}/v1/subscriptions/activate`, {
          method: 'POST',
          headers: {
            'Content-Type': 'application/json',
            'Authorization': `Bearer ${process.env.SERVICE_API_KEY}`,
          },
          body: JSON.stringify({
            userId,
            stripeSubscriptionId: session.subscription,
            stripeCustomerId: session.customer,
          }),
        });
      }
      break;
    }

    case 'customer.subscription.updated': {
      const subscription = event.data.object as Stripe.Subscription;
      const userId = subscription.metadata?.userId;
      await updateSubscriptionStatus(userId, subscription.status, subscription.items.data[0]?.price.id);
      break;
    }

    case 'customer.subscription.deleted': {
      const subscription = event.data.object as Stripe.Subscription;
      const userId = subscription.metadata?.userId;
      await deactivateSubscription(userId);
      break;
    }

    case 'invoice.payment_failed': {
      const invoice = event.data.object as Stripe.Invoice;
      // Notify user of failed payment
      break;
    }
  }

  return NextResponse.json({ received: true });
}

async function updateSubscriptionStatus(userId: string | undefined, status: string, priceId: string | undefined) {
  if (!userId) return;
  await fetch(`${process.env.API_URL}/v1/subscriptions/update`, {
    method: 'POST',
    headers: {
      'Content-Type': 'application/json',
      'Authorization': `Bearer ${process.env.SERVICE_API_KEY}`,
    },
    body: JSON.stringify({ userId, status, priceId }),
  });
}

async function deactivateSubscription(userId: string | undefined) {
  if (!userId) return;
  await fetch(`${process.env.API_URL}/v1/subscriptions/deactivate`, {
    method: 'POST',
    headers: {
      'Content-Type': 'application/json',
      'Authorization': `Bearer ${process.env.SERVICE_API_KEY}`,
    },
    body: JSON.stringify({ userId }),
  });
}
```

### 9.5 Subscription Flow Diagram

```
User selects plan on /settings/subscription
        |
        v
POST /api/stripe/create-checkout-session
        |
        v
Stripe returns checkout session ID
        |
        v
Redirect to Stripe hosted checkout page
        |
        v
User completes payment
        |
        v
Stripe redirects to success URL
        |
        v
Stripe fires checkout.session.completed webhook
        |
        v
POST /api/webhooks/stripe processes event
        |
        v
Backend activates subscription, updates user tier
        |
        v
User session refreshed with new subscription tier
```

---

## 10. Performance

### 10.1 Core Web Vitals Targets

| Metric | Target | Strategy |
|--------|--------|----------|
| **LCP** (Largest Contentful Paint) | < 2.5s | Server components, streaming SSR, font preloading, image optimization |
| **FID** (First Input Delay) | < 100ms | Minimal client-side JS, code splitting, React 19 compiler |
| **CLS** (Cumulative Layout Shift) | < 0.1 | Explicit dimensions on images/charts, skeleton loaders, font-display: swap |
| **INP** (Interaction to Next Paint) | < 200ms | Optimistic updates, concurrent rendering, transition API |
| **TTFB** (Time to First Byte) | < 800ms | Edge runtime, CDN caching, efficient server components |

### 10.2 Image Optimization

```tsx
// Next.js Image component with automatic optimization
import Image from 'next/image';

<Image
  src={article.imageUrl}
  alt={article.title}
  width={800}
  height={400}
  loading="lazy"
  placeholder="blur"
  blurDataURL={article.blurHash}
  sizes="(max-width: 768px) 100vw, (max-width: 1200px) 50vw, 33vw"
/>
```

- All images served through Next.js Image Optimization (automatic WebP/AVIF conversion).
- Remote image domains allowlisted in `next.config.ts`.
- Blur placeholders generated at build time for known images.

### 10.3 Code Splitting

```tsx
// Lazy load heavy components
import dynamic from 'next/dynamic';

const CandlestickChart = dynamic(
  () => import('@/components/charts/candlestick-chart'),
  {
    loading: () => <ChartSkeleton />,
    ssr: false, // TradingView requires browser APIs
  }
);

const OptionsChainTable = dynamic(
  () => import('@/components/stock/options-chain-table'),
  {
    loading: () => <TableSkeleton rows={10} />,
  }
);
```

### 10.4 Suspense Boundaries

```tsx
// Strategic Suspense boundaries for progressive loading
export default function DashboardPage() {
  return (
    <div className="grid grid-cols-12 gap-6 p-6">
      {/* Market overview loads first (critical) */}
      <Suspense fallback={<MarketOverviewSkeleton />}>
        <MarketOverview />
      </Suspense>

      {/* Watchlist streams in next */}
      <Suspense fallback={<WatchlistSkeleton />}>
        <Watchlist />
      </Suspense>

      {/* News and movers can load last */}
      <Suspense fallback={<TopMoversSkeleton />}>
        <TopMovers />
      </Suspense>

      <Suspense fallback={<NewsFeedSkeleton />}>
        <NewsFeed />
      </Suspense>
    </div>
  );
}
```

### 10.5 Bundle Size Budget

| Chunk | Budget | Contents |
|-------|--------|----------|
| Framework | < 100KB | React, Next.js runtime |
| First Load JS | < 150KB | App shell, layout, critical UI |
| Chart Library | < 50KB | TradingView Lightweight Charts (loaded on demand) |
| Per-Route JS | < 50KB | Route-specific code |
| Total First Load | < 300KB | Gzipped transfer size |

### 10.6 Caching Strategy

| Resource | Cache Policy | Duration |
|----------|-------------|----------|
| Static assets (JS, CSS, fonts) | `immutable` | 1 year (fingerprinted filenames) |
| Images | `stale-while-revalidate` | 1 day |
| API responses (TanStack Query) | In-memory + stale-while-revalidate | 1-5 minutes (varies by endpoint) |
| Server Component output | ISR | 60 seconds (for public pages like stock detail) |
| WebSocket data | No cache (real-time) | - |

### 10.7 Performance Monitoring

```typescript
// app/layout.tsx
import { SpeedInsights } from '@vercel/speed-insights/next';
import { Analytics } from '@vercel/analytics/react';

export default function RootLayout({ children }: { children: React.ReactNode }) {
  return (
    <html lang="en" suppressHydrationWarning>
      <body>
        <Providers>{children}</Providers>
        <SpeedInsights />
        <Analytics />
      </body>
    </html>
  );
}
```

Additionally, custom Web Vitals reporting is sent to the backend analytics service:

```typescript
// app/web-vitals.ts
import { onCLS, onFID, onLCP, onINP, onTTFB } from 'web-vitals';

function sendToAnalytics(metric: { name: string; value: number; id: string }) {
  fetch('/api/analytics/vitals', {
    method: 'POST',
    headers: { 'Content-Type': 'application/json' },
    body: JSON.stringify(metric),
    keepalive: true, // Ensure it sends even on page unload
  });
}

export function reportWebVitals() {
  onCLS(sendToAnalytics);
  onFID(sendToAnalytics);
  onLCP(sendToAnalytics);
  onINP(sendToAnalytics);
  onTTFB(sendToAnalytics);
}
```

---

## Appendix: Environment Variables

```bash
# .env.example

# App
NEXT_PUBLIC_APP_URL=http://localhost:3000

# API
API_URL=http://localhost:8080
NEXT_PUBLIC_API_URL=http://localhost:8080
SERVICE_API_KEY=your-service-api-key

# WebSocket
NEXT_PUBLIC_WS_URL=ws://localhost:8080

# Auth.js
AUTH_SECRET=your-auth-secret
AUTH_URL=http://localhost:3000

# Google OAuth
GOOGLE_CLIENT_ID=your-google-client-id
GOOGLE_CLIENT_SECRET=your-google-client-secret

# Apple OAuth
APPLE_CLIENT_ID=your-apple-client-id
APPLE_CLIENT_SECRET=your-apple-client-secret

# Stripe
NEXT_PUBLIC_STRIPE_PUBLISHABLE_KEY=pk_test_...
STRIPE_SECRET_KEY=sk_test_...
STRIPE_WEBHOOK_SECRET=whsec_...

# Vercel Analytics (optional)
NEXT_PUBLIC_VERCEL_ANALYTICS_ID=your-analytics-id
```
