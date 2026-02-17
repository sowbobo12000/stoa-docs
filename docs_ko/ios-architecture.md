# Stoa -- iOS 아키텍처 (stoa-ios)

> **버전**: 1.0.0
> **최종 업데이트**: 2026-02-17
> **작성자**: Stoa iOS 팀
> **상태**: Production
> **최소 배포 타겟**: iOS 18.0

---

## 목차

1. [기술 스택](#1-기술-스택)
2. [프로젝트 구조](#2-프로젝트-구조)
3. [MVVM 패턴](#3-mvvm-패턴)
4. [네트워킹 레이어](#4-네트워킹-레이어)
5. [실시간 데이터 흐름](#5-실시간-데이터-흐름)
6. [오프라인 캐싱](#6-오프라인-캐싱)
7. [푸시 알림](#7-푸시-알림)
8. [딥 링킹](#8-딥-링킹)
9. [구독 관리](#9-구독-관리)
10. [디자인 시스템](#10-디자인-시스템)

---

## 1. 기술 스택

| 컴포넌트 | 기술 | 버전 | 비고 |
|---------|------|------|------|
| 언어 | Swift | 6.2 | 엄격한 동시성 검사 활성화. 코드베이스 전체에 걸쳐 `Sendable` 준수. |
| UI 프레임워크 | SwiftUI | iOS 18+ | `@Observable` 매크로 (Observation 프레임워크), `NavigationStack`, 지연 로딩이 있는 `ScrollView` 사용. |
| 아키텍처 | MVVM + Repository | -- | ViewModel은 `@Observable` 클래스. Repository는 데이터 소스를 추상화. |
| 차트 | Swift Charts + TradingView Lightweight Charts | Swift Charts 2.0 | 포트폴리오/분석에는 Swift Charts. 주식 차트에는 `WKWebView` 브릿지를 통한 TradingView. |
| 네트워킹 | URLSession async/await | -- | 제네릭 요청/응답 처리가 있는 커스텀 `APIClient`. |
| WebSocket | URLSessionWebSocketTask | -- | 자동 재연결 기능이 있는 `WebSocketManager` 액터로 관리. |
| 로컬 데이터베이스 | SwiftData | iOS 18+ | Core Data 대체. 워치리스트, 포트폴리오, 설정의 오프라인 캐싱에 사용. |
| 푸시 알림 | APNs + UserNotifications | -- | 토큰 기반 인증 (.p8 키). 실행 가능한 알림을 위한 카테고리. |
| 인증 | AuthenticationServices | -- | Apple 로그인이 기본. `GIDSignIn` SDK를 통한 Google 로그인. 커스텀 API를 통한 이메일/비밀번호. |
| 결제 | StoreKit 2 | -- | 자동 갱신 구독. 서버 측 영수증 검증. |
| 의존성 주입 | Swift 네이티브 (프로토콜 기반) | -- | 서드파티 DI 프레임워크 없음. SwiftUI 주입을 위해 `@Environment` 사용. |
| 빌드 시스템 | Xcode 17 + Swift Package Manager | -- | CocoaPods나 Carthage 없음. 모든 의존성은 SPM을 통해. |
| 테스팅 | XCTest + Swift Testing | -- | Swift Testing 프레임워크로 유닛 테스트. XCTest로 UI 테스트. |
| CI/CD | Xcode Cloud | -- | 자동화된 빌드, 테스트, TestFlight 배포. |
| 분석 | TelemetryDeck | -- | 프라이버시 우선 분석. 개인 데이터 수집 없음. |
| 크래시 리포팅 | Firebase Crashlytics | -- | 크래시 및 비치명적 오류 보고. |

### 외부 SPM 의존성

| 패키지 | 목적 | 버전 |
|--------|------|------|
| `GoogleSignIn-iOS` | Google OAuth | 8.x |
| `Firebase` (Crashlytics만) | 크래시 리포팅 | 11.x |
| `TelemetryDeck` | 프라이버시 분석 | 2.x |
| `Nuke` | 이미지 로딩 + 캐싱 | 13.x |
| `KeychainAccess` | 안전한 토큰 저장 | 4.x |

---

## 2. 프로젝트 구조

```
stoa-ios/
├── Stoa/
│   ├── App/
│   │   ├── StoaApp.swift                    # @main 진입점
│   │   ├── AppDelegate.swift                # UIKit 라이프사이클 (푸시 알림, 딥 링크)
│   │   ├── AppState.swift                   # 전역 앱 상태 (@Observable)
│   │   ├── AppRouter.swift                  # 네비게이션 조정
│   │   └── Environment/
│   │       ├── AppEnvironment.swift         # 의존성 컨테이너
│   │       └── Configuration.swift          # 빌드 구성 (API URL, 키)
│   │
│   ├── Core/
│   │   ├── Network/
│   │   │   ├── APIClient.swift              # 제네릭 HTTP 클라이언트 (async/await)
│   │   │   ├── APIEndpoint.swift            # 엔드포인트 정의 프로토콜
│   │   │   ├── APIError.swift               # 타입화된 오류 처리
│   │   │   ├── RequestInterceptor.swift     # 인증 토큰 주입, 로깅
│   │   │   ├── ResponseInterceptor.swift    # 오류 매핑, 토큰 갱신
│   │   │   ├── TokenManager.swift           # JWT 저장 + 갱신 로직
│   │   │   ├── NetworkMonitor.swift         # NWPathMonitor 래퍼
│   │   │   └── Endpoints/
│   │   │       ├── AuthEndpoints.swift
│   │   │       ├── StockEndpoints.swift
│   │   │       ├── OptionsEndpoints.swift
│   │   │       ├── PortfolioEndpoints.swift
│   │   │       ├── AlertEndpoints.swift
│   │   │       ├── NewsEndpoints.swift
│   │   │       └── AIEndpoints.swift
│   │   │
│   │   ├── WebSocket/
│   │   │   ├── WebSocketManager.swift       # 연결 라이프사이클 (액터)
│   │   │   ├── WebSocketMessage.swift       # 메시지 타입 정의
│   │   │   ├── WebSocketRouter.swift        # 구독자에게 메시지 라우팅
│   │   │   ├── ReconnectionStrategy.swift   # 지수 백오프 로직
│   │   │   └── Subscriptions/
│   │   │       ├── QuoteSubscription.swift
│   │   │       ├── OptionsSubscription.swift
│   │   │       └── NewsSubscription.swift
│   │   │
│   │   ├── Storage/
│   │   │   ├── SwiftDataManager.swift       # ModelContainer 설정
│   │   │   ├── CachePolicy.swift            # TTL + 무효화 규칙
│   │   │   └── Models/
│   │   │       ├── CachedWatchlist.swift     # @Model
│   │   │       ├── CachedPortfolio.swift     # @Model
│   │   │       ├── CachedQuote.swift         # @Model
│   │   │       └── CachedPreferences.swift   # @Model
│   │   │
│   │   └── Auth/
│   │       ├── AuthManager.swift            # 인증 상태 머신
│   │       ├── AppleSignInHandler.swift     # ASAuthorizationController
│   │       ├── GoogleSignInHandler.swift    # GIDSignIn 래퍼
│   │       ├── EmailAuthHandler.swift       # 이메일/비밀번호 흐름
│   │       └── BiometricAuth.swift          # Face ID / Touch ID
│   │
│   ├── Features/
│   │   ├── Dashboard/
│   │   │   ├── DashboardView.swift          # 메인 탭 뷰
│   │   │   ├── DashboardViewModel.swift
│   │   │   ├── Components/
│   │   │   │   ├── MarketOverviewCard.swift
│   │   │   │   ├── WatchlistCard.swift
│   │   │   │   ├── DigestCard.swift
│   │   │   │   └── QuickActionsBar.swift
│   │   │   └── DashboardRepository.swift
│   │   │
│   │   ├── StockDetail/
│   │   │   ├── StockDetailView.swift        # 전체 주식 상세 화면
│   │   │   ├── StockDetailViewModel.swift
│   │   │   ├── Components/
│   │   │   │   ├── StockChartView.swift     # TradingView WKWebView 브릿지
│   │   │   │   ├── StockHeaderView.swift    # 가격 + 변동 표시
│   │   │   │   ├── TimeframeSelector.swift
│   │   │   │   ├── IndicatorSheet.swift
│   │   │   │   ├── KeyStatsSection.swift
│   │   │   │   └── RelatedNewsSection.swift
│   │   │   ├── Chart/
│   │   │   │   ├── TradingViewBridge.swift  # JS ↔ Swift 메시지 전달
│   │   │   │   ├── ChartConfiguration.swift
│   │   │   │   └── chart-bundle.js          # TradingView Lightweight Charts 번들
│   │   │   └── StockDetailRepository.swift
│   │   │
│   │   ├── Options/
│   │   │   ├── OptionsChainView.swift
│   │   │   ├── OptionsChainViewModel.swift
│   │   │   ├── Components/
│   │   │   │   ├── OptionsTableView.swift
│   │   │   │   ├── ExpirationSelector.swift
│   │   │   │   ├── GreeksDisplay.swift
│   │   │   │   └── IVSurfaceView.swift
│   │   │   └── OptionsRepository.swift
│   │   │
│   │   ├── News/
│   │   │   ├── NewsView.swift
│   │   │   ├── NewsViewModel.swift
│   │   │   ├── Components/
│   │   │   │   ├── NewsArticleRow.swift
│   │   │   │   ├── SentimentBadge.swift
│   │   │   │   ├── SentimentTrendChart.swift
│   │   │   │   └── NewsFilterBar.swift
│   │   │   └── NewsRepository.swift
│   │   │
│   │   ├── Portfolio/
│   │   │   ├── PortfolioView.swift
│   │   │   ├── PortfolioViewModel.swift
│   │   │   ├── Components/
│   │   │   │   ├── HoldingsTable.swift
│   │   │   │   ├── AllocationPieChart.swift
│   │   │   │   ├── AllocationTreemap.swift
│   │   │   │   ├── PerformanceChart.swift
│   │   │   │   ├── RiskMetricsCard.swift
│   │   │   │   └── AddTransactionSheet.swift
│   │   │   └── PortfolioRepository.swift
│   │   │
│   │   ├── Alerts/
│   │   │   ├── AlertsView.swift
│   │   │   ├── AlertsViewModel.swift
│   │   │   ├── Components/
│   │   │   │   ├── AlertRow.swift
│   │   │   │   ├── AlertHistorySection.swift
│   │   │   │   └── CreateAlertSheet.swift
│   │   │   └── AlertsRepository.swift
│   │   │
│   │   ├── Search/
│   │   │   ├── SearchView.swift
│   │   │   ├── SearchViewModel.swift
│   │   │   └── Components/
│   │   │       ├── SearchResultRow.swift
│   │   │       └── RecentSearches.swift
│   │   │
│   │   ├── AI/
│   │   │   ├── AIChatView.swift
│   │   │   ├── AIChatViewModel.swift
│   │   │   ├── Components/
│   │   │   │   ├── ChatBubble.swift
│   │   │   │   ├── SuggestedQuestions.swift
│   │   │   │   └── AIResponseCard.swift
│   │   │   └── AIRepository.swift
│   │   │
│   │   └── Settings/
│   │       ├── SettingsView.swift
│   │       ├── SettingsViewModel.swift
│   │       ├── Components/
│   │       │   ├── SubscriptionCard.swift
│   │       │   ├── NotificationSettings.swift
│   │       │   ├── AppearanceSettings.swift
│   │       │   └── AccountSection.swift
│   │       └── SettingsRepository.swift
│   │
│   ├── Shared/
│   │   ├── Components/
│   │   │   ├── StoaButton.swift             # Primary/secondary/ghost 변형
│   │   │   ├── StoaCard.swift               # 표준 카드 컨테이너
│   │   │   ├── StoaTextField.swift          # 스타일된 텍스트 입력
│   │   │   ├── StoaLoadingView.swift        # 스켈레톤 + 스피너 상태
│   │   │   ├── StoaErrorView.swift          # 재시도 가능한 오류 상태
│   │   │   ├── StoaEmptyState.swift         # 빈 상태 일러스트 + CTA
│   │   │   ├── SymbolAutocomplete.swift     # 자동완성이 있는 티커 검색
│   │   │   ├── PriceDisplay.swift           # 변동이 표시된 포맷된 가격
│   │   │   ├── SparklineView.swift          # 미니 인라인 차트
│   │   │   ├── SentimentIndicator.swift     # 1-10 감성 시각화
│   │   │   └── TierGate.swift              # 제한된 기능용 페이월 게이트
│   │   │
│   │   ├── Extensions/
│   │   │   ├── Color+Stoa.swift             # 브랜드 색상
│   │   │   ├── Font+Stoa.swift              # 타이포그래피
│   │   │   ├── Date+Formatting.swift        # 날짜 헬퍼
│   │   │   ├── Double+Currency.swift        # 통화 포맷팅
│   │   │   ├── Double+Percentage.swift      # 퍼센트 포맷팅
│   │   │   ├── View+Conditional.swift       # 조건부 뷰 수정자
│   │   │   ├── String+Validation.swift      # 이메일, 티커 유효성 검사
│   │   │   └── Task+Retry.swift             # 비동기 작업 재시도 로직
│   │   │
│   │   └── Models/
│   │       ├── User.swift                   # 사용자 모델 (Codable + Sendable)
│   │       ├── Subscription.swift
│   │       ├── Stock.swift
│   │       ├── Quote.swift
│   │       ├── OptionsContract.swift
│   │       ├── NewsArticle.swift
│   │       ├── Portfolio.swift
│   │       ├── Holding.swift
│   │       ├── Transaction.swift
│   │       ├── Alert.swift
│   │       ├── WatchlistItem.swift
│   │       ├── EconomicEvent.swift
│   │       ├── DigestEntry.swift
│   │       └── SubscriptionTier.swift       # Enum: free, starter, pro, elite
│   │
│   └── Resources/
│       ├── Assets.xcassets/
│       │   ├── Colors/                      # 브랜드 색상 (적응형)
│       │   ├── Icons/                       # 커스텀 SF Symbol 오버라이드
│       │   └── Images/                      # 일러스트레이션, 온보딩
│       ├── Localizable.xcstrings            # 문자열 카탈로그 (en 기본)
│       ├── chart-bundle/
│       │   ├── tradingview-lightweight.min.js
│       │   └── chart-bridge.html            # WKWebView HTML 호스트
│       └── Fonts/
│           ├── Inter-Regular.ttf
│           ├── Inter-Medium.ttf
│           ├── Inter-SemiBold.ttf
│           ├── Inter-Bold.ttf
│           ├── JetBrainsMono-Regular.ttf    # 가격용 고정폭 폰트
│           └── JetBrainsMono-Medium.ttf
│
├── StoaTests/
│   ├── ViewModels/
│   │   ├── StockDetailViewModelTests.swift
│   │   ├── PortfolioViewModelTests.swift
│   │   └── AlertsViewModelTests.swift
│   ├── Repositories/
│   │   ├── StockDetailRepositoryTests.swift
│   │   └── PortfolioRepositoryTests.swift
│   ├── Core/
│   │   ├── APIClientTests.swift
│   │   ├── WebSocketManagerTests.swift
│   │   └── TokenManagerTests.swift
│   └── Mocks/
│       ├── MockAPIClient.swift
│       ├── MockWebSocketManager.swift
│       └── MockRepositories.swift
│
├── StoaUITests/
│   ├── DashboardUITests.swift
│   ├── StockDetailUITests.swift
│   └── PortfolioUITests.swift
│
├── Package.swift                            # SPM 의존성
└── Stoa.xcodeproj/
```

---

## 3. MVVM 패턴

### 3.1 아키텍처 개요

Stoa iOS는 데이터 접근을 추상화하는 Repository 레이어와 함께 MVVM (Model-View-ViewModel) 패턴을 따릅니다. 데이터 흐름은 엄격하게 단방향입니다:

```
View  ──────►  ViewModel  ──────►  Repository  ──────►  Data Source
 │                │                     │                    │
 │   관찰          │    호출              │    호출             │
 │   @Observable  │    async 메서드      │    APIClient /     │
 │                │                     │    WebSocket /     │
 ◄────────────────┘                     │    SwiftData       │
  상태 업데이트                           │                    │
  Observation                           ◄────────────────────┘
  프레임워크 통해                          데이터 반환
```

**원칙**:

1. **View**는 순수 SwiftUI 구조체입니다. ViewModel을 관찰하고 상태를 렌더링합니다. 비즈니스 로직은 포함하지 않습니다.
2. **ViewModel**은 프레젠테이션 상태를 소유하고 사용자 액션을 위한 async 메서드를 노출하는 `@Observable` 클래스입니다. 도메인 데이터를 뷰에 맞는 형식으로 변환합니다.
3. **Repository**는 데이터 소스(API, WebSocket, SwiftData)에 대한 프로토콜 정의 추상화입니다. 네트워크, 캐시, 로컬 스토리지 중 어디서 가져올지 결정합니다.
4. **Model**은 `Codable`과 `Sendable`을 준수하는 일반 Swift 구조체입니다. 도메인 엔티티를 나타냅니다.

### 3.2 상세 예시: StockDetailView

#### Model

```swift
// Shared/Models/Quote.swift
struct Quote: Codable, Sendable, Equatable {
    let symbol: String
    let open: Double
    let high: Double
    let low: Double
    let close: Double
    let volume: Int64
    let vwap: Double
    let timestamp: Date

    var changePercent: Double {
        guard open > 0 else { return 0 }
        return ((close - open) / open) * 100
    }

    var isPositive: Bool { close >= open }
}

struct StockDetail: Codable, Sendable {
    let symbol: String
    let name: String
    let exchange: String
    let marketCap: Double?
    let peRatio: Double?
    let dividendYield: Double?
    let high52Week: Double
    let low52Week: Double
    let avgVolume: Int64
}
```

#### Repository 프로토콜 및 구현

```swift
// Features/StockDetail/StockDetailRepository.swift
protocol StockDetailRepositoryProtocol: Sendable {
    func fetchQuote(symbol: String) async throws -> Quote
    func fetchDetail(symbol: String) async throws -> StockDetail
    func fetchHistoricalBars(
        symbol: String,
        timeframe: ChartTimeframe,
        from: Date,
        to: Date
    ) async throws -> [Bar]
    func subscribeToQuotes(symbol: String) -> AsyncStream<Quote>
    func unsubscribeFromQuotes(symbol: String)
}

final class StockDetailRepository: StockDetailRepositoryProtocol {
    private let apiClient: APIClientProtocol
    private let webSocketManager: WebSocketManagerProtocol
    private let cacheManager: SwiftDataManager

    init(
        apiClient: APIClientProtocol,
        webSocketManager: WebSocketManagerProtocol,
        cacheManager: SwiftDataManager
    ) {
        self.apiClient = apiClient
        self.webSocketManager = webSocketManager
        self.cacheManager = cacheManager
    }

    func fetchQuote(symbol: String) async throws -> Quote {
        // 캐시 먼저 시도 (장중에는 15초 유효)
        if let cached = try await cacheManager.fetchCachedQuote(symbol: symbol),
           cached.isValid(ttl: 15) {
            return cached.toQuote()
        }

        // API에서 가져오기
        let endpoint = StockEndpoints.quote(symbol: symbol)
        let quote: Quote = try await apiClient.request(endpoint)

        // 캐시 업데이트
        try await cacheManager.cacheQuote(quote)

        return quote
    }

    func subscribeToQuotes(symbol: String) -> AsyncStream<Quote> {
        return AsyncStream { continuation in
            Task {
                let stream = await webSocketManager.subscribe(
                    channel: .quotes,
                    symbols: [symbol]
                )
                for await message in stream {
                    if let quote = message.decode(as: Quote.self) {
                        continuation.yield(quote)
                    }
                }
                continuation.finish()
            }
        }
    }

    func unsubscribeFromQuotes(symbol: String) {
        Task {
            await webSocketManager.unsubscribe(
                channel: .quotes,
                symbols: [symbol]
            )
        }
    }

    // ... 기타 메서드
}
```

#### ViewModel

```swift
// Features/StockDetail/StockDetailViewModel.swift
import Observation

@Observable
final class StockDetailViewModel {
    // MARK: - 공개 상태

    private(set) var quote: Quote?
    private(set) var detail: StockDetail?
    private(set) var bars: [Bar] = []
    private(set) var isLoading = false
    private(set) var error: AppError?

    var selectedTimeframe: ChartTimeframe = .oneDay {
        didSet {
            Task { await loadBars() }
        }
    }

    // MARK: - 의존성

    private let symbol: String
    private let repository: StockDetailRepositoryProtocol
    private var quoteStreamTask: Task<Void, Never>?

    // MARK: - 계산 프로퍼티

    var priceText: String {
        guard let quote else { return "--" }
        return quote.close.formatted(.currency(code: "USD"))
    }

    var changeText: String {
        guard let quote else { return "--" }
        let change = quote.close - quote.open
        let prefix = change >= 0 ? "+" : ""
        return "\(prefix)\(change.formatted(.currency(code: "USD"))) (\(prefix)\(quote.changePercent.formatted(.number.precision(.fractionLength(2))))%)"
    }

    var changeColor: StoaColor {
        guard let quote else { return .neutral }
        return quote.isPositive ? .positive : .negative
    }

    // MARK: - 초기화

    init(symbol: String, repository: StockDetailRepositoryProtocol) {
        self.symbol = symbol
        self.repository = repository
    }

    deinit {
        quoteStreamTask?.cancel()
        repository.unsubscribeFromQuotes(symbol: symbol)
    }

    // MARK: - 액션

    func onAppear() async {
        isLoading = true
        error = nil

        async let quoteResult = repository.fetchQuote(symbol: symbol)
        async let detailResult = repository.fetchDetail(symbol: symbol)
        async let barsResult = loadBarsInternal()

        do {
            let (fetchedQuote, fetchedDetail, _) = try await (quoteResult, detailResult, barsResult)
            self.quote = fetchedQuote
            self.detail = fetchedDetail
        } catch {
            self.error = AppError(error)
        }

        isLoading = false
        startQuoteStream()
    }

    func retry() async {
        await onAppear()
    }

    // MARK: - 비공개

    private func startQuoteStream() {
        quoteStreamTask?.cancel()
        quoteStreamTask = Task { [weak self] in
            guard let self else { return }
            let stream = repository.subscribeToQuotes(symbol: symbol)
            for await quote in stream {
                guard !Task.isCancelled else { break }
                self.quote = quote
            }
        }
    }

    private func loadBars() async {
        await loadBarsInternal()
    }

    @discardableResult
    private func loadBarsInternal() async -> Void {
        let (from, to) = selectedTimeframe.dateRange
        do {
            bars = try await repository.fetchHistoricalBars(
                symbol: symbol,
                timeframe: selectedTimeframe,
                from: from,
                to: to
            )
        } catch {
            // 바 로딩 실패는 비치명적; 차트가 빈 상태를 표시
        }
    }
}
```

#### View

```swift
// Features/StockDetail/StockDetailView.swift
import SwiftUI

struct StockDetailView: View {
    @State private var viewModel: StockDetailViewModel

    init(symbol: String, repository: StockDetailRepositoryProtocol) {
        _viewModel = State(
            wrappedValue: StockDetailViewModel(
                symbol: symbol,
                repository: repository
            )
        )
    }

    var body: some View {
        ScrollView {
            VStack(spacing: 0) {
                // 헤더: 가격 + 변동
                StockHeaderView(
                    priceText: viewModel.priceText,
                    changeText: viewModel.changeText,
                    changeColor: viewModel.changeColor
                )
                .padding(.horizontal)

                // 시간대 선택기
                TimeframeSelector(
                    selected: $viewModel.selectedTimeframe
                )
                .padding(.vertical, 8)

                // 차트
                StockChartView(
                    bars: viewModel.bars,
                    timeframe: viewModel.selectedTimeframe
                )
                .frame(height: 320)

                // 주요 통계
                if let detail = viewModel.detail {
                    KeyStatsSection(detail: detail)
                        .padding()
                }

                // 관련 뉴스
                RelatedNewsSection(symbol: viewModel.symbol)
                    .padding()
            }
        }
        .overlay {
            if viewModel.isLoading {
                StoaLoadingView()
            }
            if let error = viewModel.error {
                StoaErrorView(error: error) {
                    Task { await viewModel.retry() }
                }
            }
        }
        .task {
            await viewModel.onAppear()
        }
        .navigationTitle(viewModel.symbol)
        .navigationBarTitleDisplayMode(.inline)
    }
}
```

### 3.3 ViewModel 라이프사이클 규칙

1. **초기화**: ViewModel은 이니셜라이저 주입을 통해 의존성(repository)을 받습니다. 싱글톤 없음.
2. **데이터 로딩**: `.task` 수정자가 `viewModel.onAppear()`를 호출합니다. 뷰가 나타날 때 데이터 로딩이 시작되고 뷰가 사라질 때 자동으로 취소됩니다.
3. **실시간 구독**: WebSocket 구독은 `onAppear()`에서 시작되고 `deinit`에서 취소됩니다. `Task`는 누수 방지를 위해 저장 후 취소됩니다.
4. **오류 처리**: 오류는 ViewModel에 `AppError`로 저장됩니다. View는 오류 상태를 확인하고 재시도 액션이 있는 `StoaErrorView`를 렌더링합니다.
5. **ViewModel에 `@MainActor` 없음**: 상태 업데이트는 Observation 프레임워크를 통해 자동으로 메인 액터에서 발생합니다. Repository 호출은 협력적 스레드에서 실행됩니다.

---

## 4. 네트워킹 레이어

### 4.1 APIClient

`APIClient`는 모든 REST API 통신을 처리하는 제네릭, 프로토콜 기반 HTTP 클라이언트입니다.

```swift
// Core/Network/APIClient.swift
protocol APIClientProtocol: Sendable {
    func request<T: Decodable & Sendable>(_ endpoint: APIEndpoint) async throws -> T
    func request(_ endpoint: APIEndpoint) async throws  // 응답 본문 없음
    func upload<T: Decodable & Sendable>(
        _ endpoint: APIEndpoint,
        data: Data,
        mimeType: String
    ) async throws -> T
}

actor APIClient: APIClientProtocol {
    private let session: URLSession
    private let baseURL: URL
    private let requestInterceptors: [RequestInterceptor]
    private let responseInterceptors: [ResponseInterceptor]
    private let decoder: JSONDecoder

    init(
        baseURL: URL,
        session: URLSession = .shared,
        requestInterceptors: [RequestInterceptor] = [],
        responseInterceptors: [ResponseInterceptor] = []
    ) {
        self.baseURL = baseURL
        self.session = session
        self.requestInterceptors = requestInterceptors
        self.responseInterceptors = responseInterceptors
        self.decoder = JSONDecoder()
        self.decoder.dateDecodingStrategy = .iso8601
        self.decoder.keyDecodingStrategy = .convertFromSnakeCase
    }

    func request<T: Decodable & Sendable>(_ endpoint: APIEndpoint) async throws -> T {
        var urlRequest = try endpoint.asURLRequest(baseURL: baseURL)

        // 요청 인터셉터 적용 (인증 토큰, 로깅 등)
        for interceptor in requestInterceptors {
            urlRequest = try await interceptor.intercept(urlRequest)
        }

        let (data, response) = try await session.data(for: urlRequest)

        // 응답 인터셉터 적용 (오류 매핑, 토큰 갱신 등)
        var processedData = data
        var processedResponse = response
        for interceptor in responseInterceptors {
            (processedData, processedResponse) = try await interceptor.intercept(
                data: processedData,
                response: processedResponse,
                request: urlRequest,
                retry: { [self] in try await self.request(endpoint) as T }
            )
        }

        guard let httpResponse = processedResponse as? HTTPURLResponse else {
            throw APIError.invalidResponse
        }

        switch httpResponse.statusCode {
        case 200...299:
            return try decoder.decode(T.self, from: processedData)
        case 401:
            throw APIError.unauthorized
        case 403:
            throw APIError.forbidden
        case 404:
            throw APIError.notFound
        case 429:
            let retryAfter = httpResponse.value(forHTTPHeaderField: "Retry-After")
            throw APIError.rateLimited(retryAfter: Int(retryAfter ?? "60") ?? 60)
        case 500...599:
            throw APIError.serverError(statusCode: httpResponse.statusCode)
        default:
            throw APIError.unexpectedStatus(httpResponse.statusCode)
        }
    }
}
```

### 4.2 엔드포인트 정의

```swift
// Core/Network/APIEndpoint.swift
protocol APIEndpoint {
    var path: String { get }
    var method: HTTPMethod { get }
    var headers: [String: String]? { get }
    var queryItems: [URLQueryItem]? { get }
    var body: Encodable? { get }
}

extension APIEndpoint {
    var headers: [String: String]? { nil }
    var queryItems: [URLQueryItem]? { nil }
    var body: Encodable? { nil }

    func asURLRequest(baseURL: URL) throws -> URLRequest {
        var components = URLComponents(
            url: baseURL.appending(path: path),
            resolvingAgainstBaseURL: true
        )!
        components.queryItems = queryItems

        var request = URLRequest(url: components.url!)
        request.httpMethod = method.rawValue
        request.setValue("application/json", forHTTPHeaderField: "Content-Type")
        request.setValue("application/json", forHTTPHeaderField: "Accept")

        if let headers {
            for (key, value) in headers {
                request.setValue(value, forHTTPHeaderField: key)
            }
        }

        if let body {
            let encoder = JSONEncoder()
            encoder.keyEncodingStrategy = .convertToSnakeCase
            request.httpBody = try encoder.encode(AnyEncodable(body))
        }

        return request
    }
}

// 엔드포인트 그룹 예시
enum StockEndpoints {
    case quote(symbol: String)
    case detail(symbol: String)
    case historicalBars(symbol: String, timeframe: String, from: Date, to: Date)
    case search(query: String)
}

extension StockEndpoints: APIEndpoint {
    var path: String {
        switch self {
        case .quote(let symbol):
            return "/v1/stocks/\(symbol)/quote"
        case .detail(let symbol):
            return "/v1/stocks/\(symbol)"
        case .historicalBars(let symbol, _, _, _):
            return "/v1/stocks/\(symbol)/bars"
        case .search:
            return "/v1/stocks/search"
        }
    }

    var method: HTTPMethod {
        .get
    }

    var queryItems: [URLQueryItem]? {
        switch self {
        case .historicalBars(_, let timeframe, let from, let to):
            return [
                URLQueryItem(name: "timeframe", value: timeframe),
                URLQueryItem(name: "from", value: from.ISO8601Format()),
                URLQueryItem(name: "to", value: to.ISO8601Format())
            ]
        case .search(let query):
            return [URLQueryItem(name: "q", value: query)]
        default:
            return nil
        }
    }
}
```

### 4.3 요청 인터셉터 (인증 토큰 주입)

```swift
// Core/Network/RequestInterceptor.swift
protocol RequestInterceptor: Sendable {
    func intercept(_ request: URLRequest) async throws -> URLRequest
}

final class AuthTokenInterceptor: RequestInterceptor {
    private let tokenManager: TokenManager

    init(tokenManager: TokenManager) {
        self.tokenManager = tokenManager
    }

    func intercept(_ request: URLRequest) async throws -> URLRequest {
        var mutableRequest = request
        if let token = await tokenManager.accessToken {
            mutableRequest.setValue(
                "Bearer \(token)",
                forHTTPHeaderField: "Authorization"
            )
        }
        return mutableRequest
    }
}

final class LoggingInterceptor: RequestInterceptor {
    func intercept(_ request: URLRequest) async throws -> URLRequest {
        #if DEBUG
        print("[API] \(request.httpMethod ?? "?") \(request.url?.absoluteString ?? "?")")
        #endif
        return request
    }
}
```

### 4.4 응답 인터셉터 (토큰 갱신)

```swift
// Core/Network/ResponseInterceptor.swift
protocol ResponseInterceptor: Sendable {
    func intercept<T: Decodable & Sendable>(
        data: Data,
        response: URLResponse,
        request: URLRequest,
        retry: @Sendable () async throws -> T
    ) async throws -> (Data, URLResponse)
}

final class TokenRefreshInterceptor: ResponseInterceptor {
    private let tokenManager: TokenManager
    private let authAPI: AuthEndpointsProtocol

    init(tokenManager: TokenManager, authAPI: AuthEndpointsProtocol) {
        self.tokenManager = tokenManager
        self.authAPI = authAPI
    }

    func intercept<T: Decodable & Sendable>(
        data: Data,
        response: URLResponse,
        request: URLRequest,
        retry: @Sendable () async throws -> T
    ) async throws -> (Data, URLResponse) {
        guard let httpResponse = response as? HTTPURLResponse,
              httpResponse.statusCode == 401 else {
            return (data, response)
        }

        // 토큰 갱신 시도
        guard let refreshToken = await tokenManager.refreshToken else {
            throw APIError.unauthorized
        }

        do {
            let newTokens = try await authAPI.refreshTokens(refreshToken: refreshToken)
            await tokenManager.updateTokens(
                access: newTokens.accessToken,
                refresh: newTokens.refreshToken
            )
            // 새 토큰으로 원래 요청 재시도
            _ = try await retry()
            return (data, response)
        } catch {
            await tokenManager.clearTokens()
            throw APIError.unauthorized
        }
    }
}
```

---

## 5. 실시간 데이터 흐름

### 5.1 WebSocketManager

`WebSocketManager`는 스레드 안전한 연결 상태 관리를 보장하기 위해 Swift 액터로 구현됩니다.

```swift
// Core/WebSocket/WebSocketManager.swift
actor WebSocketManager {
    // MARK: - 상태

    enum ConnectionState: Sendable {
        case disconnected
        case connecting
        case connected
        case reconnecting(attempt: Int)
    }

    private(set) var state: ConnectionState = .disconnected
    private var webSocketTask: URLSessionWebSocketTask?
    private var subscriptions: [SubscriptionKey: [UUID: AsyncStream<WebSocketMessage>.Continuation]] = [:]
    private let session: URLSession
    private let url: URL
    private let reconnectionStrategy: ReconnectionStrategy
    private var pingTask: Task<Void, Never>?
    private var receiveTask: Task<Void, Never>?

    init(url: URL, session: URLSession = .shared) {
        self.url = url
        self.session = session
        self.reconnectionStrategy = ExponentialBackoffStrategy(
            baseDelay: 1.0,
            maxDelay: 30.0,
            maxAttempts: 10
        )
    }

    // MARK: - 연결 라이프사이클

    func connect() async {
        guard state == .disconnected else { return }
        state = .connecting

        let task = session.webSocketTask(with: url)
        self.webSocketTask = task
        task.resume()

        state = .connected
        startReceiving()
        startPinging()

        // 모든 활성 채널에 재구독
        await resubscribeAll()
    }

    func disconnect() {
        pingTask?.cancel()
        receiveTask?.cancel()
        webSocketTask?.cancel(with: .goingAway, reason: nil)
        webSocketTask = nil
        state = .disconnected
    }

    // MARK: - 구독

    func subscribe(
        channel: WebSocketChannel,
        symbols: [String]
    ) -> AsyncStream<WebSocketMessage> {
        let id = UUID()
        let key = SubscriptionKey(channel: channel, symbols: Set(symbols))

        return AsyncStream { continuation in
            continuation.onTermination = { [weak self] _ in
                Task { [weak self] in
                    await self?.removeSubscription(id: id, key: key)
                }
            }

            if subscriptions[key] == nil {
                subscriptions[key] = [:]
            }
            subscriptions[key]?[id] = continuation

            // 서버에 구독 메시지 전송
            Task {
                let message = WebSocketMessage.subscribe(
                    channel: channel,
                    symbols: symbols
                )
                try? await send(message)
            }
        }
    }

    func unsubscribe(channel: WebSocketChannel, symbols: [String]) {
        let key = SubscriptionKey(channel: channel, symbols: Set(symbols))

        // 이 키의 모든 continuation 완료
        if let continuations = subscriptions[key] {
            for (_, continuation) in continuations {
                continuation.finish()
            }
        }
        subscriptions.removeValue(forKey: key)

        // 서버에 구독 해제 메시지 전송
        Task {
            let message = WebSocketMessage.unsubscribe(
                channel: channel,
                symbols: symbols
            )
            try? await send(message)
        }
    }

    // MARK: - 비공개: 수신

    private func startReceiving() {
        receiveTask = Task { [weak self] in
            guard let self else { return }
            while !Task.isCancelled {
                do {
                    guard let task = await self.webSocketTask else { break }
                    let wsMessage = try await task.receive()

                    switch wsMessage {
                    case .string(let text):
                        if let data = text.data(using: .utf8),
                           let message = try? JSONDecoder().decode(
                            WebSocketMessage.self, from: data
                           ) {
                            await self.routeMessage(message)
                        }
                    case .data(let data):
                        if let message = try? JSONDecoder().decode(
                            WebSocketMessage.self, from: data
                        ) {
                            await self.routeMessage(message)
                        }
                    @unknown default:
                        break
                    }
                } catch {
                    // 연결 끊김, 재연결 트리거
                    await self.handleDisconnection()
                    break
                }
            }
        }
    }

    private func routeMessage(_ message: WebSocketMessage) {
        // 일치하는 모든 구독에 메시지 라우팅
        for (key, continuations) in subscriptions {
            if key.channel == message.channel &&
               key.symbols.contains(message.symbol ?? "") {
                for (_, continuation) in continuations {
                    continuation.yield(message)
                }
            }
        }
    }

    // MARK: - 비공개: 재연결

    private func handleDisconnection() async {
        guard state == .connected else { return }

        for attempt in 1...reconnectionStrategy.maxAttempts {
            state = .reconnecting(attempt: attempt)

            let delay = reconnectionStrategy.delay(for: attempt)
            try? await Task.sleep(for: .seconds(delay))

            guard !Task.isCancelled else { return }

            // 재연결 시도
            let task = session.webSocketTask(with: url)
            self.webSocketTask = task
            task.resume()

            // 핑으로 연결 확인
            do {
                try await task.sendPing()
                state = .connected
                startReceiving()
                startPinging()
                await resubscribeAll()
                return  // 재연결 성공
            } catch {
                continue  // 다음 시도
            }
        }

        // 모든 시도 소진
        state = .disconnected
        // 모든 구독자에게 연결 끊김 알림
        for (_, continuations) in subscriptions {
            for (_, continuation) in continuations {
                continuation.finish()
            }
        }
        subscriptions.removeAll()
    }

    // MARK: - 비공개: 킵얼라이브

    private func startPinging() {
        pingTask?.cancel()
        pingTask = Task { [weak self] in
            while !Task.isCancelled {
                try? await Task.sleep(for: .seconds(30))
                guard !Task.isCancelled,
                      let self,
                      let task = await self.webSocketTask else { break }
                try? await task.sendPing()
            }
        }
    }

    private func resubscribeAll() async {
        for key in subscriptions.keys {
            let message = WebSocketMessage.subscribe(
                channel: key.channel,
                symbols: Array(key.symbols)
            )
            try? await send(message)
        }
    }

    private func send(_ message: WebSocketMessage) async throws {
        let data = try JSONEncoder().encode(message)
        let string = String(data: data, encoding: .utf8) ?? ""
        try await webSocketTask?.send(.string(string))
    }
}
```

### 5.2 재연결 전략

```swift
// Core/WebSocket/ReconnectionStrategy.swift
protocol ReconnectionStrategy: Sendable {
    var maxAttempts: Int { get }
    func delay(for attempt: Int) -> TimeInterval
}

struct ExponentialBackoffStrategy: ReconnectionStrategy {
    let baseDelay: TimeInterval      // 1.0초
    let maxDelay: TimeInterval       // 30.0초
    let maxAttempts: Int             // 10

    func delay(for attempt: Int) -> TimeInterval {
        let exponentialDelay = baseDelay * pow(2.0, Double(attempt - 1))
        let jitter = Double.random(in: 0...1) * baseDelay  // 랜덤 지터
        return min(exponentialDelay + jitter, maxDelay)
    }
}
```

**재연결 동작**:

| 시도 | 기본 지연 | 지터 포함 (근사값) |
|------|----------|-------------------|
| 1 | 1초 | 1.0 - 2.0초 |
| 2 | 2초 | 2.0 - 3.0초 |
| 3 | 4초 | 4.0 - 5.0초 |
| 4 | 8초 | 8.0 - 9.0초 |
| 5 | 16초 | 16.0 - 17.0초 |
| 6+ | 30초 (상한) | 30.0 - 31.0초 |

### 5.3 메시지 프로토콜

```swift
// Core/WebSocket/WebSocketMessage.swift
struct WebSocketMessage: Codable, Sendable {
    let type: MessageType
    let channel: WebSocketChannel?
    let symbol: String?
    let payload: AnyCodable?
    let timestamp: Date?

    enum MessageType: String, Codable, Sendable {
        case subscribe
        case unsubscribe
        case quote
        case trade
        case optionsUpdate
        case newsAlert
        case notification
        case ping
        case pong
        case error
    }

    func decode<T: Decodable>(as type: T.Type) -> T? {
        guard let payload,
              let data = try? JSONEncoder().encode(payload) else { return nil }
        return try? JSONDecoder().decode(T.self, from: data)
    }

    static func subscribe(channel: WebSocketChannel, symbols: [String]) -> Self {
        WebSocketMessage(
            type: .subscribe,
            channel: channel,
            symbol: nil,
            payload: AnyCodable(["symbols": symbols]),
            timestamp: nil
        )
    }

    static func unsubscribe(channel: WebSocketChannel, symbols: [String]) -> Self {
        WebSocketMessage(
            type: .unsubscribe,
            channel: channel,
            symbol: nil,
            payload: AnyCodable(["symbols": symbols]),
            timestamp: nil
        )
    }
}

enum WebSocketChannel: String, Codable, Sendable {
    case quotes
    case trades
    case options
    case news
    case alerts
}
```

---

## 6. 오프라인 캐싱

### 6.1 SwiftData 구성

```swift
// Core/Storage/SwiftDataManager.swift
import SwiftData

actor SwiftDataManager {
    let modelContainer: ModelContainer
    private let modelContext: ModelContext

    init() throws {
        let schema = Schema([
            CachedWatchlist.self,
            CachedPortfolio.self,
            CachedQuote.self,
            CachedPreferences.self
        ])

        let configuration = ModelConfiguration(
            schema: schema,
            isStoredInMemoryOnly: false,
            allowsSave: true
        )

        modelContainer = try ModelContainer(
            for: schema,
            configurations: [configuration]
        )
        modelContext = ModelContext(modelContainer)
        modelContext.autosaveEnabled = true
    }

    // MARK: - 호가

    func fetchCachedQuote(symbol: String) throws -> CachedQuote? {
        let predicate = #Predicate<CachedQuote> { $0.symbol == symbol }
        let descriptor = FetchDescriptor(predicate: predicate)
        return try modelContext.fetch(descriptor).first
    }

    func cacheQuote(_ quote: Quote) throws {
        let existing = try fetchCachedQuote(symbol: quote.symbol)

        if let existing {
            existing.update(from: quote)
        } else {
            let cached = CachedQuote(from: quote)
            modelContext.insert(cached)
        }

        try modelContext.save()
    }

    // MARK: - 워치리스트

    func fetchCachedWatchlists() throws -> [CachedWatchlist] {
        let descriptor = FetchDescriptor<CachedWatchlist>(
            sortBy: [SortDescriptor(\.createdAt)]
        )
        return try modelContext.fetch(descriptor)
    }

    func cacheWatchlists(_ watchlists: [Watchlist]) throws {
        // 기존 삭제
        try modelContext.delete(model: CachedWatchlist.self)

        // 새로 삽입
        for watchlist in watchlists {
            modelContext.insert(CachedWatchlist(from: watchlist))
        }

        try modelContext.save()
    }

    // MARK: - 캐시 무효화

    func invalidateQuotesOlderThan(_ date: Date) throws {
        let predicate = #Predicate<CachedQuote> { $0.cachedAt < date }
        try modelContext.delete(model: CachedQuote.self, where: predicate)
        try modelContext.save()
    }

    func clearAllCache() throws {
        try modelContext.delete(model: CachedQuote.self)
        try modelContext.delete(model: CachedWatchlist.self)
        try modelContext.delete(model: CachedPortfolio.self)
        try modelContext.save()
    }
}
```

### 6.2 SwiftData 모델

```swift
// Core/Storage/Models/CachedQuote.swift
import SwiftData

@Model
final class CachedQuote {
    @Attribute(.unique) var symbol: String
    var open: Double
    var high: Double
    var low: Double
    var close: Double
    var volume: Int64
    var vwap: Double
    var timestamp: Date
    var cachedAt: Date

    init(from quote: Quote) {
        self.symbol = quote.symbol
        self.open = quote.open
        self.high = quote.high
        self.low = quote.low
        self.close = quote.close
        self.volume = quote.volume
        self.vwap = quote.vwap
        self.timestamp = quote.timestamp
        self.cachedAt = Date()
    }

    func update(from quote: Quote) {
        self.open = quote.open
        self.high = quote.high
        self.low = quote.low
        self.close = quote.close
        self.volume = quote.volume
        self.vwap = quote.vwap
        self.timestamp = quote.timestamp
        self.cachedAt = Date()
    }

    func isValid(ttl: TimeInterval) -> Bool {
        Date().timeIntervalSince(cachedAt) < ttl
    }

    func toQuote() -> Quote {
        Quote(
            symbol: symbol,
            open: open,
            high: high,
            low: low,
            close: close,
            volume: volume,
            vwap: vwap,
            timestamp: timestamp
        )
    }
}
```

### 6.3 캐시 무효화 전략

| 데이터 유형 | TTL (장중) | TTL (장외) | 무효화 트리거 |
|------------|-----------|-----------|-------------|
| 호가 | 15초 | 1시간 | 새 WebSocket 업데이트 |
| 워치리스트 | 5분 | 30분 | 사용자 편집, API 동기화 |
| 포트폴리오 보유 | 1분 | 1시간 | 거래 추가 |
| 주식 상세 | 15분 | 1시간 | 해당 없음 |
| 뉴스 기사 | 2분 | 10분 | 새 기사 푸시 |
| 사용자 설정 | 무제한 | 무제한 | 사용자 편집 |

**Repository에서의 캐시 결정 흐름**:

```
데이터 요청
    │
    ├── 네트워크 사용 가능?
    │   ├── 예 ─── 캐시 유효 (TTL 이내)?
    │   │           ├── 예 ─── 캐시 데이터 반환
    │   │           │           (백그라운드에서도 새로고침)
    │   │           └── 아니오 ─── API에서 가져오기
    │   │                       ├── 성공: 캐시 업데이트, 최신 데이터 반환
    │   │                       └── 실패: 만료된 캐시 반환 (있는 경우) + 오류 배너 표시
    │   └── 아니오 ─── 캐시 데이터 반환 (있는 경우)
    │               ├── 캐시 있음 ─── "오프라인" 표시와 함께 표시
    │               └── 캐시 없음 ─── 오프라인 빈 상태 표시
```

---

## 7. 푸시 알림

### 7.1 APNs 설정

```swift
// App/AppDelegate.swift
import UIKit
import UserNotifications

class AppDelegate: NSObject, UIApplicationDelegate, UNUserNotificationCenterDelegate {

    func application(
        _ application: UIApplication,
        didFinishLaunchingWithOptions launchOptions: [UIApplication.LaunchOptionsKey: Any]?
    ) -> Bool {
        UNUserNotificationCenter.current().delegate = self
        registerNotificationCategories()
        return true
    }

    func application(
        _ application: UIApplication,
        didRegisterForRemoteNotificationsWithDeviceToken deviceToken: Data
    ) {
        let token = deviceToken.map { String(format: "%02.2hhx", $0) }.joined()
        Task {
            // 백엔드에 토큰 전송
            try? await APIClient.shared.request(
                AuthEndpoints.registerPushToken(token: token, platform: "ios")
            )
        }
    }

    func application(
        _ application: UIApplication,
        didFailToRegisterForRemoteNotificationsWithError error: Error
    ) {
        print("[Push] 등록 실패: \(error.localizedDescription)")
    }

    // MARK: - 알림 카테고리

    private func registerNotificationCategories() {
        let viewAction = UNNotificationAction(
            identifier: "VIEW_ACTION",
            title: "보기",
            options: [.foreground]
        )

        let dismissAction = UNNotificationAction(
            identifier: "DISMISS_ACTION",
            title: "닫기",
            options: [.destructive]
        )

        let muteAction = UNNotificationAction(
            identifier: "MUTE_ACTION",
            title: "1시간 음소거",
            options: []
        )

        // 가격 알림 카테고리
        let priceAlertCategory = UNNotificationCategory(
            identifier: "PRICE_ALERT",
            actions: [viewAction, muteAction, dismissAction],
            intentIdentifiers: [],
            options: [.customDismissAction]
        )

        // 뉴스 알림 카테고리
        let newsAlertCategory = UNNotificationCategory(
            identifier: "NEWS_ALERT",
            actions: [viewAction, dismissAction],
            intentIdentifiers: [],
            options: []
        )

        // 실적 알림 카테고리
        let earningsCategory = UNNotificationCategory(
            identifier: "EARNINGS_ALERT",
            actions: [viewAction, dismissAction],
            intentIdentifiers: [],
            options: []
        )

        // 다이제스트 카테고리
        let digestCategory = UNNotificationCategory(
            identifier: "DAILY_DIGEST",
            actions: [viewAction],
            intentIdentifiers: [],
            options: []
        )

        UNUserNotificationCenter.current().setNotificationCategories([
            priceAlertCategory,
            newsAlertCategory,
            earningsCategory,
            digestCategory
        ])
    }

    // MARK: - UNUserNotificationCenterDelegate

    // 앱이 포그라운드에 있을 때 알림 처리
    func userNotificationCenter(
        _ center: UNUserNotificationCenter,
        willPresent notification: UNNotification
    ) async -> UNNotificationPresentationOptions {
        return [.banner, .sound, .badge]
    }

    // 알림 탭 처리
    func userNotificationCenter(
        _ center: UNUserNotificationCenter,
        didReceive response: UNNotificationResponse
    ) async {
        let userInfo = response.notification.request.content.userInfo

        switch response.actionIdentifier {
        case "VIEW_ACTION", UNNotificationDefaultActionIdentifier:
            handleDeepLink(from: userInfo)
        case "MUTE_ACTION":
            if let alertId = userInfo["alert_id"] as? String {
                try? await muteAlert(id: alertId, duration: 3600)
            }
        case "DISMISS_ACTION":
            break  // 별도 조치 필요 없음
        default:
            handleDeepLink(from: userInfo)
        }
    }

    private func handleDeepLink(from userInfo: [AnyHashable: Any]) {
        guard let deepLink = userInfo["deep_link"] as? String,
              let url = URL(string: deepLink) else { return }
        AppRouter.shared.navigate(to: url)
    }
}
```

### 7.2 푸시 알림 페이로드 예시

**가격 알림**:

```json
{
    "aps": {
        "alert": {
            "title": "AAPL 가격 알림",
            "subtitle": "$200.00 초과",
            "body": "AAPL이 $201.30에 도달 (오늘 +2.1%)"
        },
        "sound": "price_alert.caf",
        "badge": 1,
        "category": "PRICE_ALERT",
        "thread-id": "alerts"
    },
    "deep_link": "stoa://stock/AAPL",
    "alert_id": "a1b2c3d4",
    "symbol": "AAPL",
    "price": 201.30
}
```

**일일 다이제스트**:

```json
{
    "aps": {
        "alert": {
            "title": "모닝 브리핑",
            "body": "S&P 500 선물 +0.3%. AAPL 실적 발표 오늘. 워치리스트 3개 종목 변동."
        },
        "sound": "default",
        "category": "DAILY_DIGEST",
        "thread-id": "digest"
    },
    "deep_link": "stoa://digest/2026-02-17-morning"
}
```

### 7.3 권한 요청 흐름

푸시 알림 권한은 앱 실행 시 요청하지 않습니다. 대신 맥락에 맞는 적절한 시점에 요청합니다:

1. **첫 번째 알림 생성 후**: "알림을 수신하려면 푸시 알림을 허용해 주세요."
2. **다이제스트 기능 확인 후**: "모닝 브리핑을 푸시 알림으로 받아보세요."
3. **설정 > 알림**: 아직 권한이 부여되지 않은 경우 시스템 권한 대화상자를 표시하는 수동 토글.

```swift
// Shared/Components/PushPermissionHelper.swift
struct PushPermissionHelper {
    static func requestPermissionIfNeeded() async -> Bool {
        let center = UNUserNotificationCenter.current()
        let settings = await center.notificationSettings()

        switch settings.authorizationStatus {
        case .notDetermined:
            do {
                return try await center.requestAuthorization(
                    options: [.alert, .sound, .badge]
                )
            } catch {
                return false
            }
        case .authorized, .provisional:
            return true
        case .denied, .ephemeral:
            return false
        @unknown default:
            return false
        }
    }
}
```

---

## 8. 딥 링킹

### 8.1 URL 스키마

Stoa는 내비게이션을 위해 커스텀 URL 스키마와 Universal Links를 모두 지원합니다.

**커스텀 URL 스키마**: `stoa://`

| URL 패턴 | 목적지 | 예시 |
|----------|--------|------|
| `stoa://stock/{symbol}` | 주식 상세 화면 | `stoa://stock/AAPL` |
| `stoa://options/{symbol}` | 종목별 옵션 체인 | `stoa://options/TSLA` |
| `stoa://alert/{id}` | 알림 상세 / 편집 | `stoa://alert/a1b2c3d4` |
| `stoa://portfolio/{id}` | 포트폴리오 상세 | `stoa://portfolio/p5e6f7g8` |
| `stoa://news/{articleId}` | 뉴스 기사 상세 | `stoa://news/n9h0i1j2` |
| `stoa://digest/{date-type}` | 일일 다이제스트 | `stoa://digest/2026-02-17-morning` |
| `stoa://search?q={query}` | 미리 채워진 검색어로 검색 | `stoa://search?q=NVDA` |
| `stoa://settings/subscription` | 구독 관리 | `stoa://settings/subscription` |

**Universal Links**: `https://app.stoafinance.com/`

크로스 플랫폼 호환성을 위해 Universal Links를 통해 동일한 경로 패턴이 지원됩니다(예: 웹 앱이나 이메일에서 공유된 링크).

### 8.2 딥 링크 라우터

```swift
// App/AppRouter.swift
import SwiftUI

@Observable
final class AppRouter {
    static let shared = AppRouter()

    var selectedTab: Tab = .dashboard
    var navigationPath: [NavigationDestination] = []
    var presentedSheet: SheetDestination?

    enum Tab: Hashable {
        case dashboard
        case search
        case portfolio
        case alerts
        case settings
    }

    enum NavigationDestination: Hashable {
        case stockDetail(symbol: String)
        case optionsChain(symbol: String)
        case alertDetail(id: String)
        case portfolioDetail(id: String)
        case newsArticle(id: String)
        case digest(date: String, type: String)
    }

    enum SheetDestination: Identifiable {
        case createAlert(symbol: String?)
        case addTransaction(portfolioId: String?)
        case subscription

        var id: String {
            switch self {
            case .createAlert(let s): return "alert-\(s ?? "new")"
            case .addTransaction(let p): return "txn-\(p ?? "new")"
            case .subscription: return "subscription"
            }
        }
    }

    func navigate(to url: URL) {
        guard let components = URLComponents(url: url, resolvingAgainstBaseURL: false) else {
            return
        }

        let pathComponents = components.path
            .split(separator: "/")
            .map(String.init)

        switch (components.scheme, pathComponents.first) {
        case ("stoa", "stock"), (_, "stock"):
            guard let symbol = pathComponents[safe: 1] else { return }
            selectedTab = .dashboard
            navigationPath = [.stockDetail(symbol: symbol.uppercased())]

        case ("stoa", "options"), (_, "options"):
            guard let symbol = pathComponents[safe: 1] else { return }
            selectedTab = .dashboard
            navigationPath = [
                .stockDetail(symbol: symbol.uppercased()),
                .optionsChain(symbol: symbol.uppercased())
            ]

        case ("stoa", "alert"), (_, "alert"):
            guard let id = pathComponents[safe: 1] else { return }
            selectedTab = .alerts
            navigationPath = [.alertDetail(id: id)]

        case ("stoa", "portfolio"), (_, "portfolio"):
            guard let id = pathComponents[safe: 1] else { return }
            selectedTab = .portfolio
            navigationPath = [.portfolioDetail(id: id)]

        case ("stoa", "news"), (_, "news"):
            guard let id = pathComponents[safe: 1] else { return }
            navigationPath.append(.newsArticle(id: id))

        case ("stoa", "digest"), (_, "digest"):
            guard let dateType = pathComponents[safe: 1] else { return }
            let parts = dateType.split(separator: "-")
            if parts.count >= 4 {
                let date = parts[0...2].joined(separator: "-")
                let type = String(parts[3])
                selectedTab = .dashboard
                navigationPath = [.digest(date: date, type: type)]
            }

        case ("stoa", "search"), (_, "search"):
            selectedTab = .search

        case ("stoa", "settings"), (_, "settings"):
            if pathComponents[safe: 1] == "subscription" {
                presentedSheet = .subscription
            } else {
                selectedTab = .settings
            }

        default:
            break
        }
    }
}

// 안전한 배열 서브스크립트
extension Array {
    subscript(safe index: Index) -> Element? {
        indices.contains(index) ? self[index] : nil
    }
}
```

### 8.3 Universal Links 구성

**apple-app-site-association** (`https://app.stoafinance.com/.well-known/apple-app-site-association`에 호스팅):

```json
{
    "applinks": {
        "apps": [],
        "details": [
            {
                "appID": "TEAMID.com.stoafinance.stoa",
                "paths": [
                    "/stock/*",
                    "/options/*",
                    "/alert/*",
                    "/portfolio/*",
                    "/news/*",
                    "/digest/*",
                    "/search",
                    "/settings/*"
                ]
            }
        ]
    }
}
```

**Info.plist**:

```xml
<key>CFBundleURLTypes</key>
<array>
    <dict>
        <key>CFBundleURLName</key>
        <string>com.stoafinance.stoa</string>
        <key>CFBundleURLSchemes</key>
        <array>
            <string>stoa</string>
        </array>
    </dict>
</array>
```

---

## 9. 구독 관리

### 9.1 StoreKit 2 통합

```swift
// Features/Settings/SubscriptionManager.swift
import StoreKit

@Observable
final class SubscriptionManager {

    // MARK: - 상태

    private(set) var products: [Product] = []
    private(set) var purchasedSubscription: Product.SubscriptionInfo.Status?
    private(set) var currentTier: SubscriptionTier = .free
    private(set) var isLoading = false
    private(set) var error: SubscriptionError?

    // MARK: - 상품 ID

    static let productIDs: Set<String> = [
        "com.stoafinance.stoa.starter.monthly",
        "com.stoafinance.stoa.starter.annual",
        "com.stoafinance.stoa.pro.monthly",
        "com.stoafinance.stoa.pro.annual",
        "com.stoafinance.stoa.elite.monthly",
        "com.stoafinance.stoa.elite.annual"
    ]

    private var transactionListener: Task<Void, Never>?
    private let apiClient: APIClientProtocol

    init(apiClient: APIClientProtocol) {
        self.apiClient = apiClient
        startTransactionListener()
    }

    deinit {
        transactionListener?.cancel()
    }

    // MARK: - 상품 로드

    func loadProducts() async {
        isLoading = true
        do {
            products = try await Product.products(for: Self.productIDs)
                .sorted { $0.price < $1.price }
            await updateCurrentSubscription()
        } catch {
            self.error = .failedToLoadProducts(error)
        }
        isLoading = false
    }

    // MARK: - 구매

    func purchase(_ product: Product) async throws -> StoreKit.Transaction? {
        isLoading = true
        defer { isLoading = false }

        let result = try await product.purchase()

        switch result {
        case .success(let verification):
            let transaction = try checkVerified(verification)
            await sendReceiptToBackend(transaction: transaction)
            await transaction.finish()
            await updateCurrentSubscription()
            return transaction

        case .pending:
            return nil

        case .userCancelled:
            return nil

        @unknown default:
            return nil
        }
    }

    // MARK: - 복원

    func restorePurchases() async {
        isLoading = true
        try? await AppStore.sync()
        await updateCurrentSubscription()
        isLoading = false
    }

    // MARK: - 구독 관리

    func showManageSubscription() async {
        guard let windowScene = UIApplication.shared
            .connectedScenes
            .compactMap({ $0 as? UIWindowScene })
            .first else { return }

        try? await AppStore.showManageSubscriptions(in: windowScene)
    }

    // MARK: - 비공개

    private func startTransactionListener() {
        transactionListener = Task.detached { [weak self] in
            for await result in StoreKit.Transaction.updates {
                guard let self else { break }
                if let transaction = try? self.checkVerified(result) {
                    await self.sendReceiptToBackend(transaction: transaction)
                    await transaction.finish()
                    await self.updateCurrentSubscription()
                }
            }
        }
    }

    private func updateCurrentSubscription() async {
        var highestTier: SubscriptionTier = .free

        for await result in StoreKit.Transaction.currentEntitlements {
            if let transaction = try? checkVerified(result) {
                let tier = tierFromProductID(transaction.productID)
                if tier.rawValue > highestTier.rawValue {
                    highestTier = tier
                }
            }
        }

        currentTier = highestTier
    }

    private func checkVerified<T>(
        _ result: VerificationResult<T>
    ) throws -> T {
        switch result {
        case .unverified(_, let error):
            throw SubscriptionError.verificationFailed(error)
        case .verified(let safe):
            return safe
        }
    }

    private func sendReceiptToBackend(transaction: StoreKit.Transaction) async {
        do {
            try await apiClient.request(
                SubscriptionEndpoints.validateReceipt(
                    transactionID: String(transaction.id),
                    productID: transaction.productID,
                    originalTransactionID: String(transaction.originalID)
                )
            ) as EmptyResponse
        } catch {
            print("[Subscription] 백엔드 검증 실패: \(error)")
        }
    }

    private func tierFromProductID(_ productID: String) -> SubscriptionTier {
        if productID.contains("elite") { return .elite }
        if productID.contains("pro") { return .pro }
        if productID.contains("starter") { return .starter }
        return .free
    }
}
```

### 9.2 티어 게이팅

```swift
// Shared/Components/TierGate.swift
import SwiftUI

struct TierGate<Content: View>: View {
    let requiredTier: SubscriptionTier
    @Environment(SubscriptionManager.self) private var subscriptionManager
    let content: () -> Content

    init(
        requires tier: SubscriptionTier,
        @ViewBuilder content: @escaping () -> Content
    ) {
        self.requiredTier = tier
        self.content = content
    }

    var body: some View {
        if subscriptionManager.currentTier >= requiredTier {
            content()
        } else {
            UpgradePromptView(requiredTier: requiredTier)
        }
    }
}

// 기능 뷰에서의 사용 예시:
struct OptionsChainView: View {
    var body: some View {
        TierGate(requires: .starter) {
            OptionsChainContent()
        }
    }
}
```

### 9.3 구독 티어 모델

```swift
// Shared/Models/SubscriptionTier.swift
enum SubscriptionTier: Int, Codable, Sendable, Comparable {
    case free = 0
    case starter = 1
    case pro = 2
    case elite = 3

    var displayName: String {
        switch self {
        case .free: return "Free"
        case .starter: return "Starter"
        case .pro: return "Pro"
        case .elite: return "Elite"
        }
    }

    var monthlyPrice: String {
        switch self {
        case .free: return "Free"
        case .starter: return "$14.99/mo"
        case .pro: return "$39.99/mo"
        case .elite: return "$99.99/mo"
        }
    }

    var annualPrice: String {
        switch self {
        case .free: return "Free"
        case .starter: return "$149.99/yr"
        case .pro: return "$399.99/yr"
        case .elite: return "$999.99/yr"
        }
    }

    static func < (lhs: SubscriptionTier, rhs: SubscriptionTier) -> Bool {
        lhs.rawValue < rhs.rawValue
    }
}
```

---

## 10. 디자인 시스템

### 10.1 타이포그래피

Stoa는 UI 텍스트에 **Inter** 폰트 패밀리를, 숫자/금융 데이터에는 고정폭 숫자 정렬을 위해 **JetBrains Mono**를 사용합니다.

```swift
// Shared/Extensions/Font+Stoa.swift
import SwiftUI

extension Font {
    // MARK: - Display
    static let stoaLargeTitle = Font.custom("Inter-Bold", size: 34)
    static let stoaTitle1 = Font.custom("Inter-SemiBold", size: 28)
    static let stoaTitle2 = Font.custom("Inter-SemiBold", size: 22)
    static let stoaTitle3 = Font.custom("Inter-Medium", size: 20)

    // MARK: - Body
    static let stoaBody = Font.custom("Inter-Regular", size: 17)
    static let stoaBodyMedium = Font.custom("Inter-Medium", size: 17)
    static let stoaCallout = Font.custom("Inter-Regular", size: 16)
    static let stoaSubheadline = Font.custom("Inter-Regular", size: 15)
    static let stoaFootnote = Font.custom("Inter-Regular", size: 13)
    static let stoaCaption1 = Font.custom("Inter-Regular", size: 12)
    static let stoaCaption2 = Font.custom("Inter-Regular", size: 11)

    // MARK: - Monospace (가격 및 숫자용)
    static let stoaPrice = Font.custom("JetBrainsMono-Medium", size: 28)
    static let stoaPriceLarge = Font.custom("JetBrainsMono-Medium", size: 36)
    static let stoaPriceSmall = Font.custom("JetBrainsMono-Regular", size: 15)
    static let stoaPriceCaption = Font.custom("JetBrainsMono-Regular", size: 12)

    // MARK: - Tabular Numbers
    static let stoaTabular = Font.custom("JetBrainsMono-Regular", size: 14)
}
```

### 10.2 색상 체계

Stoa는 적응형 색상 시스템으로 다크 모드와 라이트 모드를 모두 지원합니다. 다크 테마가 기본값입니다(금융 앱은 장시간 화면 사용 시 다크 테마가 주로 사용됨).

```swift
// Shared/Extensions/Color+Stoa.swift
import SwiftUI

extension Color {
    // MARK: - 브랜드
    static let stoaPrimary = Color("StoaPrimary")           // #6C5CE7 (일렉트릭 인디고)
    static let stoaPrimaryLight = Color("StoaPrimaryLight")  // #A29BFE
    static let stoaSecondary = Color("StoaSecondary")        // #00D2D3 (틸 액센트)

    // MARK: - 시맨틱: 시장
    static let stoaPositive = Color("StoaPositive")          // #00B894 (녹색)
    static let stoaNegative = Color("StoaNegative")          // #FF6B6B (적색)
    static let stoaNeutral = Color("StoaNeutral")            // #636E72 (회색)

    // MARK: - 시맨틱: 표면
    static let stoaBackground = Color("StoaBackground")
    // 다크: #0A0A0F    라이트: #FFFFFF

    static let stoaSurface = Color("StoaSurface")
    // 다크: #16161E    라이트: #F8F9FA

    static let stoaSurfaceElevated = Color("StoaSurfaceElevated")
    // 다크: #1E1E2A    라이트: #FFFFFF

    static let stoaBorder = Color("StoaBorder")
    // 다크: #2D2D3F    라이트: #E9ECEF

    // MARK: - 시맨틱: 텍스트
    static let stoaTextPrimary = Color("StoaTextPrimary")
    // 다크: #FFFFFF     라이트: #212529

    static let stoaTextSecondary = Color("StoaTextSecondary")
    // 다크: #A0A0B0     라이트: #6C757D

    static let stoaTextTertiary = Color("StoaTextTertiary")
    // 다크: #636E72     라이트: #ADB5BD

    // MARK: - 감성
    static let stoaSentimentBullish = Color("StoaSentimentBullish")   // #00B894
    static let stoaSentimentBearish = Color("StoaSentimentBearish")   // #FF6B6B
    static let stoaSentimentNeutral = Color("StoaSentimentNeutral")   // #FDCB6E

    // MARK: - 차트
    static let stoaChartLine = Color("StoaChartLine")         // #6C5CE7
    static let stoaChartVolume = Color("StoaChartVolume")     // #6C5CE7, 30% 불투명도
    static let stoaChartGrid = Color("StoaChartGrid")
    // 다크: #1E1E2A     라이트: #F1F3F5

    static let stoaChartCrosshair = Color("StoaChartCrosshair")
    // 다크: #A0A0B0     라이트: #6C757D
}
```

**색상 팔레트 표 (다크 모드)**:

| 토큰 | Hex | 용도 |
|------|-----|------|
| `stoaPrimary` | `#6C5CE7` | 버튼, 링크, 활성 상태 |
| `stoaPrimaryLight` | `#A29BFE` | 호버 상태, 액센트 |
| `stoaSecondary` | `#00D2D3` | 보조 액션, 하이라이트 |
| `stoaPositive` | `#00B894` | 양의 가격 변동, 강세 |
| `stoaNegative` | `#FF6B6B` | 음의 가격 변동, 약세 |
| `stoaBackground` | `#0A0A0F` | 메인 앱 배경 |
| `stoaSurface` | `#16161E` | 카드, 컨테이너 |
| `stoaSurfaceElevated` | `#1E1E2A` | 모달, 시트, 부각된 표면 |
| `stoaBorder` | `#2D2D3F` | 구분선, 테두리 |
| `stoaTextPrimary` | `#FFFFFF` | 기본 텍스트 |
| `stoaTextSecondary` | `#A0A0B0` | 보조/약화된 텍스트 |
| `stoaTextTertiary` | `#636E72` | 비활성 텍스트, 타임스탬프 |

### 10.3 컴포넌트 라이브러리

#### StoaButton

```swift
// Shared/Components/StoaButton.swift
import SwiftUI

struct StoaButton: View {
    enum Style {
        case primary        // 채워진, 브랜드 색상
        case secondary      // 외곽선, 브랜드 색상 테두리
        case ghost          // 배경 없음, 텍스트만
        case destructive    // 채워진, 적색
    }

    enum Size {
        case small      // 32pt 높이
        case medium     // 44pt 높이 (기본값)
        case large      // 56pt 높이
    }

    let title: String
    let style: Style
    let size: Size
    let icon: String?         // SF Symbol 이름
    let isLoading: Bool
    let isDisabled: Bool
    let action: () -> Void

    init(
        _ title: String,
        style: Style = .primary,
        size: Size = .medium,
        icon: String? = nil,
        isLoading: Bool = false,
        isDisabled: Bool = false,
        action: @escaping () -> Void
    ) {
        self.title = title
        self.style = style
        self.size = size
        self.icon = icon
        self.isLoading = isLoading
        self.isDisabled = isDisabled
        self.action = action
    }

    var body: some View {
        Button(action: action) {
            HStack(spacing: 8) {
                if isLoading {
                    ProgressView()
                        .tint(foregroundColor)
                        .scaleEffect(0.8)
                } else {
                    if let icon {
                        Image(systemName: icon)
                            .font(iconFont)
                    }
                    Text(title)
                        .font(textFont)
                }
            }
            .frame(maxWidth: .infinity)
            .frame(height: height)
            .foregroundStyle(foregroundColor)
            .background(backgroundColor)
            .clipShape(RoundedRectangle(cornerRadius: cornerRadius))
            .overlay {
                if style == .secondary {
                    RoundedRectangle(cornerRadius: cornerRadius)
                        .strokeBorder(Color.stoaPrimary, lineWidth: 1.5)
                }
            }
        }
        .disabled(isDisabled || isLoading)
        .opacity(isDisabled ? 0.5 : 1.0)
    }

    private var height: CGFloat {
        switch size {
        case .small: return 32
        case .medium: return 44
        case .large: return 56
        }
    }

    private var cornerRadius: CGFloat {
        switch size {
        case .small: return 8
        case .medium: return 12
        case .large: return 16
        }
    }

    private var textFont: Font {
        switch size {
        case .small: return .stoaCaption1
        case .medium: return .stoaBodyMedium
        case .large: return .stoaTitle3
        }
    }

    private var iconFont: Font {
        switch size {
        case .small: return .system(size: 12)
        case .medium: return .system(size: 16)
        case .large: return .system(size: 20)
        }
    }

    private var foregroundColor: Color {
        switch style {
        case .primary, .destructive: return .white
        case .secondary: return .stoaPrimary
        case .ghost: return .stoaPrimary
        }
    }

    private var backgroundColor: Color {
        switch style {
        case .primary: return .stoaPrimary
        case .secondary: return .clear
        case .ghost: return .clear
        case .destructive: return .stoaNegative
        }
    }
}
```

#### StoaCard

```swift
// Shared/Components/StoaCard.swift
import SwiftUI

struct StoaCard<Content: View>: View {
    let padding: CGFloat
    let content: () -> Content

    init(
        padding: CGFloat = 16,
        @ViewBuilder content: @escaping () -> Content
    ) {
        self.padding = padding
        self.content = content
    }

    var body: some View {
        content()
            .padding(padding)
            .background(Color.stoaSurface)
            .clipShape(RoundedRectangle(cornerRadius: 16))
            .overlay {
                RoundedRectangle(cornerRadius: 16)
                    .strokeBorder(Color.stoaBorder, lineWidth: 0.5)
            }
    }
}
```

#### PriceDisplay

```swift
// Shared/Components/PriceDisplay.swift
import SwiftUI

struct PriceDisplay: View {
    let price: Double
    let change: Double
    let changePercent: Double
    let size: Size

    enum Size {
        case compact    // 한 줄, 작은 글꼴
        case standard   // 가격 위, 변동 아래
        case large      // 큰 가격, 강조된 변동
    }

    var body: some View {
        switch size {
        case .compact:
            HStack(spacing: 4) {
                Text(price.formatted(.currency(code: "USD")))
                    .font(.stoaPriceSmall)
                    .foregroundStyle(.stoaTextPrimary)
                Text(changeText)
                    .font(.stoaPriceCaption)
                    .foregroundStyle(changeColor)
            }

        case .standard:
            VStack(alignment: .leading, spacing: 2) {
                Text(price.formatted(.currency(code: "USD")))
                    .font(.stoaPrice)
                    .foregroundStyle(.stoaTextPrimary)
                Text(changeText)
                    .font(.stoaPriceSmall)
                    .foregroundStyle(changeColor)
            }

        case .large:
            VStack(alignment: .leading, spacing: 4) {
                Text(price.formatted(.currency(code: "USD")))
                    .font(.stoaPriceLarge)
                    .foregroundStyle(.stoaTextPrimary)
                HStack(spacing: 6) {
                    Image(systemName: change >= 0 ? "arrow.up.right" : "arrow.down.right")
                        .font(.system(size: 14, weight: .semibold))
                    Text(changeText)
                        .font(.stoaBodyMedium)
                }
                .foregroundStyle(changeColor)
            }
        }
    }

    private var changeText: String {
        let prefix = change >= 0 ? "+" : ""
        let absChange = change.formatted(.currency(code: "USD"))
        let pct = changePercent.formatted(.number.precision(.fractionLength(2)))
        return "\(prefix)\(absChange) (\(prefix)\(pct)%)"
    }

    private var changeColor: Color {
        if change > 0 { return .stoaPositive }
        if change < 0 { return .stoaNegative }
        return .stoaNeutral
    }
}
```

### 10.4 간격 및 레이아웃 상수

```swift
// Shared/Extensions/CGFloat+Stoa.swift
extension CGFloat {
    // MARK: - 간격 스케일
    static let stoaSpacing2: CGFloat = 2
    static let stoaSpacing4: CGFloat = 4
    static let stoaSpacing8: CGFloat = 8
    static let stoaSpacing12: CGFloat = 12
    static let stoaSpacing16: CGFloat = 16
    static let stoaSpacing20: CGFloat = 20
    static let stoaSpacing24: CGFloat = 24
    static let stoaSpacing32: CGFloat = 32
    static let stoaSpacing40: CGFloat = 40
    static let stoaSpacing48: CGFloat = 48

    // MARK: - 코너 반경
    static let stoaRadiusSmall: CGFloat = 8
    static let stoaRadiusMedium: CGFloat = 12
    static let stoaRadiusLarge: CGFloat = 16
    static let stoaRadiusXLarge: CGFloat = 24

    // MARK: - 컴포넌트 높이
    static let stoaButtonHeight: CGFloat = 44
    static let stoaInputHeight: CGFloat = 48
    static let stoaNavBarHeight: CGFloat = 44
    static let stoaTabBarHeight: CGFloat = 83      // 안전 영역 포함
    static let stoaCardMinHeight: CGFloat = 80
    static let stoaChartHeight: CGFloat = 320
}
```

### 10.5 다크 모드 / 라이트 모드 처리

앱은 기본적으로 다크 모드를 사용하며, `user_preferences.theme`에 저장된 사용자의 기본 설정을 따릅니다:

```swift
// App/StoaApp.swift
import SwiftUI

@main
struct StoaApp: App {
    @State private var appState = AppState()
    @State private var subscriptionManager: SubscriptionManager

    init() {
        let apiClient = APIClient(/* ... */)
        _subscriptionManager = State(
            wrappedValue: SubscriptionManager(apiClient: apiClient)
        )
    }

    var body: some Scene {
        WindowGroup {
            ContentView()
                .environment(appState)
                .environment(subscriptionManager)
                .environment(AppRouter.shared)
                .preferredColorScheme(appState.colorScheme)
                .tint(.stoaPrimary)
        }
    }
}

// App/AppState.swift
@Observable
final class AppState {
    var theme: Theme = .dark {
        didSet { updateColorScheme() }
    }

    var colorScheme: ColorScheme? {
        switch theme {
        case .dark: return .dark
        case .light: return .light
        case .system: return nil  // 시스템 설정 따르기
        }
    }

    enum Theme: String, Codable {
        case dark, light, system
    }

    private func updateColorScheme() {
        // SwiftData에 저장
    }
}
```

### 10.6 애니메이션 규칙

| 컨텍스트 | 애니메이션 | 지속 시간 |
|---------|-----------|----------|
| 가격 업데이트 (양수) | 녹색 배경 깜빡임, 페이드 아웃 | 0.3초 |
| 가격 업데이트 (음수) | 적색 배경 깜빡임, 페이드 아웃 | 0.3초 |
| 카드 등장 | 0.95에서 스케일 + 페이드 인 | 0.2초, 스프링 |
| 시트 표시 | 기본 SwiftUI 시트 | 시스템 기본값 |
| 탭 전환 | 애니메이션 없음 (즉시) | 0 |
| 네비게이션 푸시/팝 | 기본 SwiftUI 네비게이션 | 시스템 기본값 |
| 로딩 스켈레톤 | 좌에서 우로 쉬머 | 1.5초, 반복 |
| 알림 트리거 | 햅틱 (알림 유형) + 배너 | 0.3초 |

---

*iOS 아키텍처 문서 끝*
