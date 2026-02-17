# Stoa — 웹 아키텍처 (stoa-web)

> Stoa AI 주식 분석 플랫폼 웹 클라이언트의 종합 아키텍처 문서

---

## 목차

1. [기술 스택](#1-기술-스택)
2. [프로젝트 구조](#2-프로젝트-구조)
3. [SSR/CSR 전략](#3-ssrcsr-전략)
4. [컴포넌트 디자인 시스템](#4-컴포넌트-디자인-시스템)
5. [실시간 스트리밍](#5-실시간-스트리밍)
6. [상태 관리](#6-상태-관리)
7. [차트 아키텍처](#7-차트-아키텍처)
8. [인증 플로우](#8-인증-플로우)
9. [결제 통합](#9-결제-통합)
10. [성능](#10-성능)

---

## 1. 기술 스택

| 컴포넌트 | 기술 | 버전 |
|----------|------|------|
| 프레임워크 | Next.js | 15.3 (App Router) |
| UI | React | 19.2 |
| 언어 | TypeScript | 5.8 |
| 스타일링 | Tailwind CSS | 4.1 |
| 클라이언트 상태 | Zustand | 5.0 |
| 서버 상태 | TanStack Query | 6.0 |
| 차트 | TradingView Lightweight Charts | 5.0 |
| 폼 | React Hook Form + Zod | - |
| 실시간 | Native WebSocket | - |
| 인증 | Auth.js (next-auth) | 5.0 |
| 결제 | Stripe.js (구독) | - |
| 테스팅 | Vitest + Playwright | - |

### 선택 근거

- **Next.js 15.3 (App Router)**: SEO를 위한 서버 컴포넌트, 스트리밍 SSR, 라우트 그룹, 병렬 라우트, 이미지/폰트 최적화 내장. App Router는 Next.js 14+ 이후 안정 기본값으로 서버/클라이언트 컴포넌트 공존에 최적화된 DX를 제공한다.
- **React 19.2**: 서버 컴포넌트, `use()` 훅, Actions, 낙관적 업데이트, 자동 메모이제이션을 위한 새로운 컴파일러 지원.
- **TypeScript 5.8**: 완전한 타입 안전성, 향상된 타입 추론, `satisfies` 연산자, 데코레이터 지원.
- **Tailwind CSS 4.1**: CSS 네이티브 설정을 활용한 유틸리티 우선 CSS, Oxide 엔진 기반 초고속 빌드, 제로 런타임 CSS 출력.
- **Zustand 5.0**: 최소 보일러플레이트, TypeScript 우선, Provider 불필요, 영속성 및 devtools 미들웨어 지원.
- **TanStack Query 6.0**: 자동 캐싱, 백그라운드 리페칭, 낙관적 업데이트, stale-while-revalidate 패턴 내장.
- **TradingView Lightweight Charts 5.0**: 캔들스틱, 볼륨, 기술적 지표, 그리기 도구를 지원하는 업계 표준 금융 차트. 전체 TradingView 위젯 대비 경량 (~45KB gzipped).

---

## 2. 프로젝트 구조

```
stoa-web/
├── src/
│   ├── app/                                 # Next.js App Router
│   │   ├── (auth)/                          # 인증 라우트 그룹
│   │   │   ├── login/
│   │   │   │   └── page.tsx                 # 로그인 페이지
│   │   │   ├── register/
│   │   │   │   └── page.tsx                 # 회원가입 페이지
│   │   │   ├── forgot-password/
│   │   │   │   └── page.tsx
│   │   │   └── layout.tsx                   # 인증 레이아웃 (중앙 카드)
│   │   │
│   │   ├── (dashboard)/                     # 메인 대시보드 라우트 그룹
│   │   │   ├── page.tsx                     # 대시보드 홈 (시장 개요)
│   │   │   ├── stocks/
│   │   │   │   ├── [symbol]/
│   │   │   │   │   ├── page.tsx             # 종목 상세 페이지
│   │   │   │   │   ├── loading.tsx          # 스트리밍 로딩 UI
│   │   │   │   │   └── error.tsx            # 에러 바운더리
│   │   │   │   └── page.tsx                 # 종목 스크리너/목록
│   │   │   ├── portfolio/
│   │   │   │   └── page.tsx                 # 포트폴리오 트래커
│   │   │   ├── options/
│   │   │   │   ├── [symbol]/
│   │   │   │   │   └── page.tsx             # 종목별 옵션 체인
│   │   │   │   └── page.tsx                 # 옵션 스캐너
│   │   │   ├── news/
│   │   │   │   ├── [articleId]/
│   │   │   │   │   └── page.tsx             # 뉴스 기사 상세
│   │   │   │   └── page.tsx                 # 뉴스 피드
│   │   │   ├── alerts/
│   │   │   │   └── page.tsx                 # 가격 & 뉴스 알림
│   │   │   ├── search/
│   │   │   │   └── page.tsx                 # 글로벌 검색
│   │   │   ├── settings/
│   │   │   │   ├── page.tsx                 # 일반 설정
│   │   │   │   ├── subscription/
│   │   │   │   │   └── page.tsx             # 구독 관리
│   │   │   │   └── profile/
│   │   │   │       └── page.tsx             # 프로필 설정
│   │   │   └── layout.tsx                   # 대시보드 레이아웃 (사이드바 + 헤더)
│   │   │
│   │   ├── api/                             # API 라우트 (Route Handlers)
│   │   │   ├── auth/
│   │   │   │   └── [...nextauth]/
│   │   │   │       └── route.ts             # Auth.js catch-all 라우트
│   │   │   └── webhooks/
│   │   │       └── stripe/
│   │   │           └── route.ts             # Stripe 웹훅 핸들러
│   │   │
│   │   ├── layout.tsx                       # 루트 레이아웃
│   │   ├── loading.tsx                      # 루트 로딩
│   │   ├── error.tsx                        # 루트 에러 바운더리
│   │   ├── not-found.tsx                    # 404 페이지
│   │   └── global-error.tsx                 # 글로벌 에러 바운더리
│   │
│   ├── components/
│   │   ├── ui/                              # 기본 UI 컴포넌트 (atoms)
│   │   │   ├── button.tsx
│   │   │   ├── card.tsx
│   │   │   ├── input.tsx
│   │   │   ├── select.tsx
│   │   │   ├── dialog.tsx
│   │   │   ├── badge.tsx
│   │   │   ├── skeleton.tsx
│   │   │   ├── toast.tsx
│   │   │   ├── tooltip.tsx
│   │   │   ├── tabs.tsx
│   │   │   └── table.tsx
│   │   │
│   │   ├── charts/                          # 차트 컴포넌트
│   │   │   ├── candlestick-chart.tsx        # TradingView 캔들스틱
│   │   │   ├── line-chart.tsx               # 라인 차트
│   │   │   ├── volume-chart.tsx             # 볼륨 바
│   │   │   ├── sparkline.tsx                # 미니 인라인 차트
│   │   │   ├── pie-chart.tsx                # 포트폴리오 배분
│   │   │   ├── indicator-overlay.tsx        # 기술적 지표 오버레이
│   │   │   └── chart-toolbar.tsx            # 타임프레임 & 그리기 도구
│   │   │
│   │   ├── stock/                           # 종목 관련 컴포넌트
│   │   │   ├── price-header.tsx             # 심볼, 가격, 변동 표시
│   │   │   ├── key-stats.tsx                # 시가총액, P/E, 거래량 등
│   │   │   ├── watchlist-row.tsx            # 워치리스트 항목
│   │   │   ├── watchlist-table.tsx          # 워치리스트 테이블
│   │   │   ├── top-movers.tsx               # 상승/하락 종목 캐러셀
│   │   │   ├── options-chain-table.tsx      # 옵션 체인 그리드
│   │   │   ├── ai-analysis-card.tsx         # AI 분석 카드
│   │   │   └── sentiment-badge.tsx          # 강세/약세/중립 배지
│   │   │
│   │   ├── portfolio/                       # 포트폴리오 컴포넌트
│   │   │   ├── holdings-table.tsx
│   │   │   ├── performance-summary.tsx
│   │   │   └── allocation-chart.tsx
│   │   │
│   │   ├── news/                            # 뉴스 컴포넌트
│   │   │   ├── news-card.tsx
│   │   │   ├── news-feed.tsx
│   │   │   └── news-filters.tsx
│   │   │
│   │   └── layout/                          # 레이아웃 컴포넌트
│   │       ├── header.tsx                   # 상단 네비게이션
│   │       ├── sidebar.tsx                  # 사이드 네비게이션
│   │       ├── footer.tsx
│   │       ├── mobile-nav.tsx               # 모바일 하단 네비게이션
│   │       ├── search-command.tsx           # Cmd+K 글로벌 검색
│   │       └── theme-toggle.tsx             # 다크/라이트 모드 토글
│   │
│   ├── hooks/                               # 커스텀 React 훅
│   │   ├── use-websocket.ts                 # WebSocket 연결 훅
│   │   ├── use-stock-quote.ts               # 실시간 시세 구독
│   │   ├── use-debounce.ts                  # 디바운스 값 훅
│   │   ├── use-media-query.ts               # 반응형 브레이크포인트 훅
│   │   ├── use-local-storage.ts             # 영속 상태 훅
│   │   └── use-keyboard-shortcut.ts         # 키보드 단축키 핸들러
│   │
│   ├── lib/                                 # 유틸리티 라이브러리
│   │   ├── api/                             # API 클라이언트
│   │   │   ├── client.ts                    # 인증 포함 Fetch 래퍼
│   │   │   ├── stocks.ts                    # 종목 API 함수
│   │   │   ├── portfolio.ts                 # 포트폴리오 API 함수
│   │   │   ├── news.ts                      # 뉴스 API 함수
│   │   │   ├── options.ts                   # 옵션 API 함수
│   │   │   ├── alerts.ts                    # 알림 API 함수
│   │   │   └── types.ts                     # API 응답 타입
│   │   │
│   │   ├── ws/                              # WebSocket 클라이언트
│   │   │   ├── client.ts                    # WebSocket 연결 매니저
│   │   │   ├── messages.ts                  # 메시지 타입 & 직렬화
│   │   │   └── reconnect.ts                 # 재연결 전략
│   │   │
│   │   └── utils/
│   │       ├── format.ts                    # 숫자/날짜/통화 포맷팅
│   │       ├── cn.ts                        # Tailwind 클래스 병합 유틸
│   │       ├── constants.ts                 # 앱 상수
│   │       └── validators.ts                # Zod 스키마
│   │
│   ├── stores/                              # Zustand 스토어
│   │   ├── theme-store.ts                   # 다크/라이트 모드
│   │   ├── watchlist-store.ts               # 워치리스트 심볼
│   │   ├── websocket-store.ts               # WebSocket 상태 & 메시지
│   │   ├── search-store.ts                  # 검색 상태
│   │   └── ui-store.ts                      # UI 상태 (사이드바, 모달)
│   │
│   ├── types/                               # TypeScript 타입
│   │   ├── stock.ts                         # Stock, Quote, Candle 타입
│   │   ├── portfolio.ts                     # Portfolio, Holding 타입
│   │   ├── options.ts                       # 옵션 체인 타입
│   │   ├── news.ts                          # 뉴스 기사 타입
│   │   ├── user.ts                          # User, Subscription 타입
│   │   └── ws.ts                            # WebSocket 메시지 타입
│   │
│   └── styles/                              # 글로벌 스타일
│       └── globals.css                      # Tailwind 지시어, CSS 변수
│
├── public/
│   ├── fonts/                               # 셀프 호스팅 폰트 (Inter, JetBrains Mono)
│   ├── icons/                               # 파비콘, PWA 아이콘
│   └── og/                                  # Open Graph 이미지
│
├── tests/
│   ├── unit/                                # Vitest 유닛 테스트
│   │   ├── components/
│   │   ├── hooks/
│   │   ├── stores/
│   │   └── lib/
│   └── e2e/                                 # Playwright E2E 테스트
│       ├── auth.spec.ts
│       ├── dashboard.spec.ts
│       ├── stock-detail.spec.ts
│       └── portfolio.spec.ts
│
├── next.config.ts
├── tailwind.config.ts
├── tsconfig.json
├── vitest.config.ts
├── playwright.config.ts
├── package.json
└── pnpm-lock.yaml
```

---

## 3. SSR/CSR 전략

Stoa 웹은 Next.js App Router의 서버/클라이언트 컴포넌트 모델을 활용하는 하이브리드 렌더링 전략을 사용한다.

### 3.1 서버 컴포넌트 (기본값)

App Router의 모든 컴포넌트는 기본적으로 React 서버 컴포넌트(RSC)이다. 서버에서만 실행되며, 클라이언트 측 JavaScript를 생성하지 않고, HTML을 브라우저로 스트리밍한다.

**사용 대상:**
- 종목 상세 페이지 셸 (메타 태그, 핵심 통계, 기업 정보)
- 뉴스 기사 페이지 (SEO 중요 콘텐츠)
- 검색 결과 페이지
- 설정 페이지
- 레이아웃 컴포넌트 (사이드바, 헤더 구조)

```tsx
// app/(dashboard)/stocks/[symbol]/page.tsx (서버 컴포넌트)
import { getStockDetail } from '@/lib/api/stocks';
import { PriceHeader } from '@/components/stock/price-header';
import { KeyStats } from '@/components/stock/key-stats';
import { CandlestickChart } from '@/components/charts/candlestick-chart';
import type { Metadata } from 'next';

interface StockPageProps {
  params: Promise<{ symbol: string }>;
}

export async function generateMetadata({ params }: StockPageProps): Promise<Metadata> {
  const { symbol } = await params;
  const stock = await getStockDetail(symbol);
  return {
    title: `${stock.name} (${stock.symbol}) - Stoa`,
    description: `${stock.name} 실시간 주식 분석. 가격: $${stock.price}, 변동: ${stock.changePercent}%`,
  };
}

export default async function StockPage({ params }: StockPageProps) {
  const { symbol } = await params;
  const stock = await getStockDetail(symbol);

  return (
    <div className="flex flex-col gap-6 p-6">
      <PriceHeader stock={stock} />
      <KeyStats stock={stock} />
      <CandlestickChart symbol={symbol} initialData={stock.history} />
    </div>
  );
}
```

### 3.2 클라이언트 컴포넌트

브라우저 API, 이벤트 핸들러, 상태, 이펙트가 필요한 컴포넌트는 `'use client'`로 표시한다.

**사용 대상:**
- 차트 컴포넌트 (TradingView Lightweight Charts는 DOM 필요)
- 실시간 가격 티커 (WebSocket 연결)
- 검색 자동완성 (키보드 이벤트, 디바운싱)
- 워치리스트 관리 (드래그 앤 드롭, 실시간 업데이트)
- 테마 토글 (클라이언트 측 상태)
- 모든 폼 컴포넌트

### 3.3 렌더링 전략 요약

| 페이지 / 컴포넌트 | 렌더링 | 이유 |
|-------------------|--------|------|
| 종목 상세 셸 | SSR (서버 컴포넌트) | SEO, 빠른 초기 렌더 |
| 뉴스 기사 | SSR (서버 컴포넌트) | SEO, 공유 가능 |
| 대시보드 홈 | SSR + 클라이언트 하이드레이션 | 최상위 SEO, 인터랙티브 위젯 |
| 캔들스틱 차트 | 클라이언트 컴포넌트 | DOM, WebSocket 필요 |
| 실시간 가격 | 클라이언트 컴포넌트 | WebSocket 업데이트 |
| 옵션 체인 | 클라이언트 컴포넌트 | 인터랙티브 테이블, 필터 |
| 포트폴리오 | 클라이언트 컴포넌트 | 사용자별 데이터, 인터랙티브 |
| 인증 페이지 | 서버 컴포넌트 + 클라이언트 폼 | 점진적 향상 |
| 검색 | 클라이언트 컴포넌트 | 키보드 이벤트, 디바운스 |
| 설정 | 서버 컴포넌트 | 대부분 정적 콘텐츠 |

---

## 4. 컴포넌트 디자인 시스템

### 4.1 설계 원칙

**아토믹 디자인** 방법론을 React 컴포넌트 모델에 맞게 적용한다:

| 레벨 | 이름 | 예시 |
|------|------|------|
| Atoms | `ui/` | Button, Input, Badge, Skeleton, Tooltip |
| Molecules | `stock/`, `news/` | PriceHeader, NewsCard, SentimentBadge |
| Organisms | 페이지 섹션 | WatchlistTable, OptionsChainTable, NewsFeed |
| Templates | `layout/` | DashboardLayout, AuthLayout |
| Pages | `app/` 라우트 | StockPage, PortfolioPage, DashboardPage |

### 4.2 기본 UI 컴포넌트

모든 기본 UI 컴포넌트는 `class-variance-authority`(CVA)를 사용한 변형 관리와 `tailwind-merge`를 사용한 안전한 클래스 조합을 지원한다.

```tsx
// components/ui/button.tsx
import { cva, type VariantProps } from 'class-variance-authority';
import { cn } from '@/lib/utils/cn';
import { forwardRef, type ButtonHTMLAttributes } from 'react';

const buttonVariants = cva(
  'inline-flex items-center justify-center whitespace-nowrap rounded-lg text-sm font-medium transition-colors focus-visible:outline-none focus-visible:ring-2 disabled:pointer-events-none disabled:opacity-50',
  {
    variants: {
      variant: {
        default: 'bg-primary text-primary-foreground hover:bg-primary/90',
        destructive: 'bg-destructive text-destructive-foreground hover:bg-destructive/90',
        outline: 'border border-input bg-background hover:bg-accent',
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
    defaultVariants: { variant: 'default', size: 'default' },
  }
);

export interface ButtonProps
  extends ButtonHTMLAttributes<HTMLButtonElement>,
    VariantProps<typeof buttonVariants> {
  isLoading?: boolean;
}

const Button = forwardRef<HTMLButtonElement, ButtonProps>(
  ({ className, variant, size, isLoading, children, disabled, ...props }, ref) => (
    <button
      className={cn(buttonVariants({ variant, size, className }))}
      ref={ref}
      disabled={disabled || isLoading}
      {...props}
    >
      {isLoading && <span className="mr-2 h-4 w-4 animate-spin rounded-full border-2 border-current border-t-transparent" />}
      {children}
    </button>
  )
);
Button.displayName = 'Button';

export { Button, buttonVariants };
```

### 4.3 테마 시스템

CSS 커스텀 프로퍼티와 Tailwind CSS를 사용하여 다크/라이트 테마를 지원한다:

```css
/* styles/globals.css */
@import 'tailwindcss';

@layer base {
  :root {
    --background: 0 0% 100%;
    --foreground: 240 10% 3.9%;
    --card: 0 0% 100%;
    --primary: 217 91% 60%;
    --gain: 145 100% 39%;      /* 상승 색상 */
    --loss: 350 100% 55%;      /* 하락 색상 */
  }

  .dark {
    --background: 240 10% 3.9%;
    --foreground: 0 0% 90%;
    --card: 240 6% 10%;
    --primary: 217 91% 75%;
    --gain: 145 100% 63%;
    --loss: 0 100% 75%;
  }
}
```

### 4.4 반응형 브레이크포인트

| 브레이크포인트 | 너비 | 대상 |
|--------------|------|------|
| `sm` | 640px | 모바일 가로 |
| `md` | 768px | 태블릿 |
| `lg` | 1024px | 소형 노트북 |
| `xl` | 1280px | 데스크톱 |
| `2xl` | 1536px | 대형 모니터 |

**레이아웃 동작:**
- **모바일 (< 768px)**: 단일 컬럼, 하단 네비게이션, 간소화된 차트
- **태블릿 (768px - 1024px)**: 2컬럼 레이아웃, 접이식 사이드바, 전체 차트
- **데스크톱 (> 1024px)**: 3컬럼 레이아웃 (사이드바 + 메인 + 상세 패널), 고정 사이드바, 그리기 도구 포함 전체 차트

---

## 5. 실시간 스트리밍

### 5.1 WebSocket 클라이언트

```typescript
// lib/ws/client.ts
export type ConnectionStatus = 'connecting' | 'connected' | 'disconnected' | 'reconnecting';

export function createWebSocketClient(url: string) {
  let ws: WebSocket | null = null;
  let status: ConnectionStatus = 'disconnected';
  const messageListeners = new Set<(msg: any) => void>();
  const statusListeners = new Set<(status: ConnectionStatus) => void>();
  const messageQueue: string[] = [];

  function setStatus(newStatus: ConnectionStatus) {
    status = newStatus;
    statusListeners.forEach((cb) => cb(newStatus));
  }

  function connect(token: string) {
    if (ws?.readyState === WebSocket.OPEN) return;
    setStatus('connecting');
    ws = new WebSocket(`${url}?token=${token}`);

    ws.onopen = () => {
      setStatus('connected');
      // 대기열에 있는 메시지 전송
      while (messageQueue.length > 0 && ws?.readyState === WebSocket.OPEN) {
        ws.send(messageQueue.shift()!);
      }
    };

    ws.onmessage = (event) => {
      const msg = JSON.parse(event.data);
      messageListeners.forEach((cb) => cb(msg));
    };

    ws.onclose = (event) => {
      if (event.code !== 1000) {
        setStatus('reconnecting');
        // 지수 백오프 + 지터를 사용한 재연결
        const delay = Math.min(1000 * Math.pow(2, reconnectAttempt), 30000);
        const jitter = delay * 0.25 * (Math.random() * 2 - 1);
        setTimeout(() => connect(token), delay + jitter);
      } else {
        setStatus('disconnected');
      }
    };
  }

  return {
    connect,
    disconnect: () => { ws?.close(1000); setStatus('disconnected'); },
    subscribe: (symbols: string[]) => send({ action: 'subscribe', symbols }),
    unsubscribe: (symbols: string[]) => send({ action: 'unsubscribe', symbols }),
    onMessage: (cb: (msg: any) => void) => { messageListeners.add(cb); return () => messageListeners.delete(cb); },
    onStatusChange: (cb: (s: ConnectionStatus) => void) => { statusListeners.add(cb); return () => statusListeners.delete(cb); },
    getStatus: () => status,
  };
}
```

### 5.2 useWebSocket 훅

```typescript
// hooks/use-websocket.ts
'use client';

import { useEffect, useRef } from 'react';
import { useSession } from 'next-auth/react';
import { createWebSocketClient } from '@/lib/ws/client';
import { useWebSocketStore } from '@/stores/websocket-store';

const WS_URL = process.env.NEXT_PUBLIC_WS_URL!;
let sharedClient: ReturnType<typeof createWebSocketClient> | null = null;

export function useWebSocket() {
  const { data: session } = useSession();
  const setStatus = useWebSocketStore((s) => s.setStatus);
  const clientRef = useRef(sharedClient ?? (sharedClient = createWebSocketClient(WS_URL)));

  useEffect(() => {
    const token = session?.accessToken;
    if (!token) return;
    clientRef.current.connect(token);
    return clientRef.current.onStatusChange(setStatus);
  }, [session?.accessToken, setStatus]);

  return clientRef.current;
}
```

### 5.3 useStockQuote 훅

```typescript
// hooks/use-stock-quote.ts
'use client';

import { useEffect, useState } from 'react';
import { useWebSocket } from './use-websocket';
import type { Quote } from '@/types/stock';

export function useStockQuote(symbol: string) {
  const ws = useWebSocket();
  const [quote, setQuote] = useState<Quote | null>(null);

  useEffect(() => {
    ws.subscribe([symbol]);
    const unsub = ws.onMessage((msg: any) => {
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
    return () => { ws.unsubscribe([symbol]); unsub(); };
  }, [symbol, ws]);

  return { quote };
}
```

---

## 6. 상태 관리

### 6.1 아키텍처 개요

| 카테고리 | 도구 | 예시 |
|---------|------|------|
| **클라이언트 상태** | Zustand | 테마 설정, 사이드바 열림/닫힘, 선택된 타임프레임, 워치리스트 순서, 검색 쿼리 |
| **서버 상태** | TanStack Query | 주식 시세, 포트폴리오 데이터, 뉴스 기사, 옵션 체인, 사용자 프로필 |

UI 상태와 서버 캐시를 혼합하는 일반적인 함정을 방지하여 깔끔한 코드와 더 나은 캐싱 동작을 제공한다.

### 6.2 Zustand 스토어

```typescript
// stores/theme-store.ts
import { create } from 'zustand';
import { persist } from 'zustand/middleware';

type Theme = 'light' | 'dark' | 'system';

interface ThemeState {
  theme: Theme;
  setTheme: (theme: Theme) => void;
}

export const useThemeStore = create<ThemeState>()(
  persist(
    (set) => ({
      theme: 'system',
      setTheme: (theme) => {
        const resolved = theme === 'system'
          ? (window.matchMedia('(prefers-color-scheme: dark)').matches ? 'dark' : 'light')
          : theme;
        document.documentElement.classList.toggle('dark', resolved === 'dark');
        set({ theme });
      },
    }),
    { name: 'stoa-theme' }
  )
);
```

### 6.3 TanStack Query (서버 상태)

```typescript
// QueryClient 설정
const queryClient = new QueryClient({
  defaultOptions: {
    queries: {
      staleTime: 60 * 1000,          // 1분 기본값
      gcTime: 10 * 60 * 1000,         // 10분 가비지 컬렉션
      retry: 3,
      retryDelay: (attempt) => Math.min(1000 * 2 ** attempt, 30000),
      refetchOnWindowFocus: true,
      refetchOnReconnect: true,
    },
  },
});
```

---

## 7. 차트 아키텍처

### 7.1 TradingView Lightweight Charts 통합

TradingView Lightweight Charts v5.0을 기본 차트 라이브러리로 사용한다. 생명주기, 리사이즈, 테마, 실시간 업데이트를 처리하는 React 컴포넌트 세트로 래핑한다.

### 7.2 컴포넌트 계층 구조

```
CandlestickChart (organism)
├── ChartToolbar (molecule)
│   ├── TimeframeSelector
│   ├── ChartTypeToggle (캔들, 라인, 영역)
│   ├── IndicatorDropdown
│   └── DrawingToolPicker
├── ChartCanvas (atom - LWC가 렌더링하는 <div>)
├── IndicatorOverlay (molecule)
│   ├── MA (이동평균선)
│   ├── RSI (별도 패널)
│   ├── MACD (별도 패널)
│   └── BollingerBands (오버레이)
└── VolumeChart (atom - 보조 시리즈)
```

### 7.3 타임프레임 전환

| 버튼 | 간격 | 범위 | 데이터 포인트 |
|------|------|------|-------------|
| 1D | 5분 | 1일 | ~78 |
| 1W | 15분 | 1주 | ~130 |
| 1M | 1시간 | 1개월 | ~160 |
| 3M | 1일 | 3개월 | ~63 |
| 1Y | 1일 | 1년 | ~252 |
| 5Y | 1주 | 5년 | ~260 |

### 7.4 커스텀 인디케이터

클라이언트 측에서 원시 캔들 데이터로부터 인디케이터를 계산한다:

```typescript
// lib/indicators/moving-average.ts
export function calculateSMA(data: number[], period: number): (number | null)[] {
  return data.map((_, i) => {
    if (i < period - 1) return null;
    const slice = data.slice(i - period + 1, i + 1);
    return slice.reduce((a, b) => a + b, 0) / period;
  });
}

export function calculateEMA(data: number[], period: number): (number | null)[] {
  const result: (number | null)[] = [];
  const multiplier = 2 / (period + 1);
  let ema: number | null = null;

  for (let i = 0; i < data.length; i++) {
    if (i < period - 1) { result.push(null); continue; }
    if (ema === null) {
      ema = data.slice(0, period).reduce((a, b) => a + b, 0) / period;
    } else {
      ema = (data[i] - ema) * multiplier + ema;
    }
    result.push(ema);
  }
  return result;
}
```

### 7.5 그리기 도구

Lightweight Charts 플러그인 API를 사용하여 구현한다. 그리기 상태는 심볼별로 `localStorage`에 영속화한다.

| 도구 | 타입 | 영속화 |
|------|------|--------|
| 추세선 | A→B 직선 | localStorage |
| 수평선 | 고정 가격 레벨 | localStorage |
| 피보나치 되돌림 | 다중 라인 오버레이 | localStorage |
| 사각형 | 하이라이트 영역 | localStorage |
| 텍스트 메모 | 특정 포인트 주석 | localStorage |

---

## 8. 인증 플로우

### 8.1 Auth.js 설정

```typescript
// lib/auth/config.ts
import type { NextAuthConfig } from 'next-auth';
import Google from 'next-auth/providers/google';
import Apple from 'next-auth/providers/apple';
import Credentials from 'next-auth/providers/credentials';

export const authConfig: NextAuthConfig = {
  providers: [
    Google({ clientId: process.env.GOOGLE_CLIENT_ID!, clientSecret: process.env.GOOGLE_CLIENT_SECRET! }),
    Apple({ clientId: process.env.APPLE_CLIENT_ID!, clientSecret: process.env.APPLE_CLIENT_SECRET! }),
    Credentials({
      async authorize(credentials) {
        // Stoa 백엔드 /v1/auth/login으로 인증
        const res = await fetch(`${process.env.API_URL}/v1/auth/login`, {
          method: 'POST',
          headers: { 'Content-Type': 'application/json' },
          body: JSON.stringify(credentials),
        });
        if (!res.ok) return null;
        return await res.json();
      },
    }),
  ],

  callbacks: {
    async jwt({ token, user, account }) {
      if (account && user) {
        // 최초 로그인 — 프로바이더 토큰을 Stoa API 토큰으로 교환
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
        token.subscriptionTier = data.subscriptionTier;
      }

      // 액세스 토큰 만료 시 리프레시
      if (Date.now() < (token.accessTokenExpires as number)) return token;
      return refreshAccessToken(token);
    },

    async session({ session, token }) {
      session.accessToken = token.accessToken as string;
      session.subscriptionTier = token.subscriptionTier as string;
      return session;
    },
  },

  pages: { signIn: '/login', error: '/login' },
  session: { strategy: 'jwt', maxAge: 30 * 24 * 60 * 60 },
};
```

### 8.2 라우트 보호 미들웨어

```typescript
// middleware.ts
import { auth } from '@/lib/auth/config';
import { NextResponse } from 'next/server';

const protectedRoutes = ['/portfolio', '/alerts', '/settings'];
const authRoutes = ['/login', '/register'];

export default auth((req) => {
  const { pathname } = req.nextUrl;
  const isAuthenticated = !!req.auth;

  if (isAuthenticated && authRoutes.some((r) => pathname.startsWith(r))) {
    return NextResponse.redirect(new URL('/', req.url));
  }

  if (!isAuthenticated && protectedRoutes.some((r) => pathname.startsWith(r))) {
    const loginUrl = new URL('/login', req.url);
    loginUrl.searchParams.set('callbackUrl', pathname);
    return NextResponse.redirect(loginUrl);
  }

  return NextResponse.next();
});
```

### 8.3 인증 플로우 다이어그램

```
사용자가 "Google로 로그인" 클릭
        |
        v
Auth.js가 Google OAuth 동의 화면으로 리다이렉트
        |
        v
Google이 인가 코드 반환
        |
        v
Auth.js가 코드를 Google 토큰으로 교환
        |
        v
jwt 콜백: Stoa 백엔드 POST /v1/auth/oauth
        |
        v
백엔드가 Google 토큰 검증, 사용자 생성/조회
        |
        v
백엔드가 Stoa 액세스 토큰 + 리프레시 토큰 반환
        |
        v
암호화된 JWT 세션 쿠키에 토큰 저장
        |
        v
이후 요청: 미들웨어가 세션 확인
        |
        v
API 호출 시 session.accessToken을 Bearer 토큰으로 사용
```

---

## 9. 결제 통합

### 9.1 구독 등급

| 등급 | 월간 가격 | 연간 가격 | 주요 기능 |
|------|----------|----------|----------|
| Free | $0 | $0 | 지연 시세, 3개 워치리스트, 기본 차트 |
| Starter | $19/월 | $190/년 | 실시간 시세, 20개 워치리스트, AI 뉴스 스코어링 |
| Pro | $49/월 | $490/년 | + 옵션 체인, 기술적 지표, 무제한 알림 |
| Elite | $149/월 | $1,490/년 | + 다크풀, API 접근, 무제한 AI |

### 9.2 Stripe 체크아웃 플로우

```
사용자가 /settings/subscription에서 플랜 선택
        |
        v
POST /api/stripe/create-checkout-session
        |
        v
Stripe 체크아웃 세션 ID 반환
        |
        v
Stripe 호스팅 체크아웃 페이지로 리다이렉트
        |
        v
사용자가 결제 완료
        |
        v
Stripe가 checkout.session.completed 웹훅 발송
        |
        v
POST /api/webhooks/stripe에서 이벤트 처리
        |
        v
백엔드가 구독 활성화, 사용자 등급 업데이트
```

---

## 10. 성능

### 10.1 Core Web Vitals 목표

| 메트릭 | 목표 | 전략 |
|--------|------|------|
| **LCP** (Largest Contentful Paint) | < 2.5s | 서버 컴포넌트, 스트리밍 SSR, 폰트 프리로딩, 이미지 최적화 |
| **FID** (First Input Delay) | < 100ms | 최소 클라이언트 JS, 코드 분할, React 19 컴파일러 |
| **CLS** (Cumulative Layout Shift) | < 0.1 | 이미지/차트에 명시적 크기, 스켈레톤 로더, font-display: swap |
| **INP** (Interaction to Next Paint) | < 200ms | 낙관적 업데이트, 동시 렌더링, Transition API |
| **TTFB** (Time to First Byte) | < 800ms | 엣지 런타임, CDN 캐싱, 효율적 서버 컴포넌트 |

### 10.2 코드 분할

```tsx
import dynamic from 'next/dynamic';

// 무거운 컴포넌트 지연 로딩
const CandlestickChart = dynamic(
  () => import('@/components/charts/candlestick-chart'),
  { loading: () => <ChartSkeleton />, ssr: false }
);

const OptionsChainTable = dynamic(
  () => import('@/components/stock/options-chain-table'),
  { loading: () => <TableSkeleton rows={10} /> }
);
```

### 10.3 번들 크기 예산

| 청크 | 예산 | 내용 |
|------|------|------|
| 프레임워크 | < 100KB | React, Next.js 런타임 |
| First Load JS | < 150KB | 앱 셸, 레이아웃, 핵심 UI |
| 차트 라이브러리 | < 50KB | TradingView Lightweight Charts (주문형 로딩) |
| 라우트별 JS | < 50KB | 라우트 고유 코드 |
| **총 First Load** | **< 300KB** | Gzipped 전송 크기 |

### 10.4 캐싱 전략

| 리소스 | 캐시 정책 | 기간 |
|--------|----------|------|
| 정적 자산 (JS, CSS, 폰트) | `immutable` | 1년 (fingerprinted 파일명) |
| 이미지 | `stale-while-revalidate` | 1일 |
| API 응답 (TanStack Query) | 인메모리 + SWR | 1-5분 (엔드포인트별) |
| 서버 컴포넌트 출력 | ISR | 60초 (공개 페이지) |
| WebSocket 데이터 | 캐시 없음 (실시간) | - |

---

> **문서 버전:** 1.0
> **작성자:** Stoa Engineering
> **다음 검토 예정일:** 2026-03-17
