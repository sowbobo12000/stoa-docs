# Stoa -- iOS Architecture (stoa-ios)

> **Version**: 1.0.0
> **Last Updated**: 2026-02-17
> **Authors**: Stoa iOS Team
> **Status**: Production
> **Minimum Deployment Target**: iOS 18.0

---

## Table of Contents

1. [Tech Stack](#1-tech-stack)
2. [Project Structure](#2-project-structure)
3. [MVVM Pattern](#3-mvvm-pattern)
4. [Networking Layer](#4-networking-layer)
5. [Real-Time Data Flow](#5-real-time-data-flow)
6. [Offline Caching](#6-offline-caching)
7. [Push Notifications](#7-push-notifications)
8. [Deep Linking](#8-deep-linking)
9. [Subscription Management](#9-subscription-management)
10. [Design System](#10-design-system)

---

## 1. Tech Stack

| Component | Technology | Version | Notes |
|-----------|-----------|---------|-------|
| Language | Swift | 6.2 | Strict concurrency checking enabled. Full `Sendable` conformance across the codebase. |
| UI Framework | SwiftUI | iOS 18+ | Uses `@Observable` macro (Observation framework), `NavigationStack`, and `ScrollView` with lazy loading. |
| Architecture | MVVM + Repository | -- | ViewModels are `@Observable` classes. Repositories abstract data sources. |
| Charts | Swift Charts + TradingView Lightweight Charts | Swift Charts 2.0 | Swift Charts for portfolio/analytics. TradingView via `WKWebView` bridge for stock charts. |
| Networking | URLSession async/await | -- | Custom `APIClient` with generic request/response handling. |
| WebSocket | URLSessionWebSocketTask | -- | Managed by `WebSocketManager` actor with automatic reconnection. |
| Local Database | SwiftData | iOS 18+ | Replaces Core Data. Used for offline caching of watchlists, portfolios, and preferences. |
| Push Notifications | APNs + UserNotifications | -- | Token-based authentication (.p8 key). Categories for actionable notifications. |
| Authentication | AuthenticationServices | -- | Apple Sign-In as primary. Google Sign-In via `GIDSignIn` SDK. Email/password via custom API. |
| Payments | StoreKit 2 | -- | Auto-renewable subscriptions. Server-side receipt validation. |
| Dependency Injection | Swift native (protocol-based) | -- | No third-party DI framework. Uses `@Environment` for SwiftUI injection. |
| Build System | Xcode 17 + Swift Package Manager | -- | No CocoaPods or Carthage. All dependencies via SPM. |
| Testing | XCTest + Swift Testing | -- | Unit tests with Swift Testing framework. UI tests with XCTest. |
| CI/CD | Xcode Cloud | -- | Automated builds, tests, and TestFlight distribution. |
| Analytics | TelemetryDeck | -- | Privacy-first analytics. No personal data collection. |
| Crash Reporting | Firebase Crashlytics | -- | Crash and non-fatal error reporting. |

### External SPM Dependencies

| Package | Purpose | Version |
|---------|---------|---------|
| `GoogleSignIn-iOS` | Google OAuth | 8.x |
| `Firebase` (Crashlytics only) | Crash reporting | 11.x |
| `TelemetryDeck` | Privacy analytics | 2.x |
| `Nuke` | Image loading + caching | 13.x |
| `KeychainAccess` | Secure token storage | 4.x |

---

## 2. Project Structure

```
stoa-ios/
├── Stoa/
│   ├── App/
│   │   ├── StoaApp.swift                    # @main entry point
│   │   ├── AppDelegate.swift                # UIKit lifecycle (push notifications, deep links)
│   │   ├── AppState.swift                   # Global app state (@Observable)
│   │   ├── AppRouter.swift                  # Navigation coordination
│   │   └── Environment/
│   │       ├── AppEnvironment.swift         # Dependency container
│   │       └── Configuration.swift          # Build configuration (API URLs, keys)
│   │
│   ├── Core/
│   │   ├── Network/
│   │   │   ├── APIClient.swift              # Generic HTTP client (async/await)
│   │   │   ├── APIEndpoint.swift            # Endpoint definition protocol
│   │   │   ├── APIError.swift               # Typed error handling
│   │   │   ├── RequestInterceptor.swift     # Auth token injection, logging
│   │   │   ├── ResponseInterceptor.swift    # Error mapping, token refresh
│   │   │   ├── TokenManager.swift           # JWT storage + refresh logic
│   │   │   ├── NetworkMonitor.swift         # NWPathMonitor wrapper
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
│   │   │   ├── WebSocketManager.swift       # Connection lifecycle (actor)
│   │   │   ├── WebSocketMessage.swift       # Message type definitions
│   │   │   ├── WebSocketRouter.swift        # Routes messages to subscribers
│   │   │   ├── ReconnectionStrategy.swift   # Exponential backoff logic
│   │   │   └── Subscriptions/
│   │   │       ├── QuoteSubscription.swift
│   │   │       ├── OptionsSubscription.swift
│   │   │       └── NewsSubscription.swift
│   │   │
│   │   ├── Storage/
│   │   │   ├── SwiftDataManager.swift       # ModelContainer setup
│   │   │   ├── CachePolicy.swift            # TTL + invalidation rules
│   │   │   └── Models/
│   │   │       ├── CachedWatchlist.swift     # @Model
│   │   │       ├── CachedPortfolio.swift     # @Model
│   │   │       ├── CachedQuote.swift         # @Model
│   │   │       └── CachedPreferences.swift   # @Model
│   │   │
│   │   └── Auth/
│   │       ├── AuthManager.swift            # Authentication state machine
│   │       ├── AppleSignInHandler.swift     # ASAuthorizationController
│   │       ├── GoogleSignInHandler.swift    # GIDSignIn wrapper
│   │       ├── EmailAuthHandler.swift       # Email/password flow
│   │       └── BiometricAuth.swift          # Face ID / Touch ID
│   │
│   ├── Features/
│   │   ├── Dashboard/
│   │   │   ├── DashboardView.swift          # Main tab view
│   │   │   ├── DashboardViewModel.swift
│   │   │   ├── Components/
│   │   │   │   ├── MarketOverviewCard.swift
│   │   │   │   ├── WatchlistCard.swift
│   │   │   │   ├── DigestCard.swift
│   │   │   │   └── QuickActionsBar.swift
│   │   │   └── DashboardRepository.swift
│   │   │
│   │   ├── StockDetail/
│   │   │   ├── StockDetailView.swift        # Full stock detail screen
│   │   │   ├── StockDetailViewModel.swift
│   │   │   ├── Components/
│   │   │   │   ├── StockChartView.swift     # TradingView WKWebView bridge
│   │   │   │   ├── StockHeaderView.swift    # Price + change display
│   │   │   │   ├── TimeframeSelector.swift
│   │   │   │   ├── IndicatorSheet.swift
│   │   │   │   ├── KeyStatsSection.swift
│   │   │   │   └── RelatedNewsSection.swift
│   │   │   ├── Chart/
│   │   │   │   ├── TradingViewBridge.swift  # JS ↔ Swift message passing
│   │   │   │   ├── ChartConfiguration.swift
│   │   │   │   └── chart-bundle.js          # TradingView Lightweight Charts bundle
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
│   │   │   ├── StoaButton.swift             # Primary/secondary/ghost variants
│   │   │   ├── StoaCard.swift               # Standard card container
│   │   │   ├── StoaTextField.swift          # Styled text input
│   │   │   ├── StoaLoadingView.swift        # Skeleton + spinner states
│   │   │   ├── StoaErrorView.swift          # Error state with retry
│   │   │   ├── StoaEmptyState.swift         # Empty state illustration + CTA
│   │   │   ├── SymbolAutocomplete.swift     # Ticker search with autocomplete
│   │   │   ├── PriceDisplay.swift           # Formatted price with change
│   │   │   ├── SparklineView.swift          # Mini inline chart
│   │   │   ├── SentimentIndicator.swift     # 1-10 sentiment visual
│   │   │   └── TierGate.swift              # Paywall gate for restricted features
│   │   │
│   │   ├── Extensions/
│   │   │   ├── Color+Stoa.swift             # Brand colors
│   │   │   ├── Font+Stoa.swift              # Typography
│   │   │   ├── Date+Formatting.swift        # Date helpers
│   │   │   ├── Double+Currency.swift        # Currency formatting
│   │   │   ├── Double+Percentage.swift      # Percentage formatting
│   │   │   ├── View+Conditional.swift       # Conditional view modifiers
│   │   │   ├── String+Validation.swift      # Email, ticker validation
│   │   │   └── Task+Retry.swift             # Retry logic for async tasks
│   │   │
│   │   └── Models/
│   │       ├── User.swift                   # User model (Codable + Sendable)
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
│       │   ├── Colors/                      # Brand colors (adaptive)
│       │   ├── Icons/                       # Custom SF Symbol overrides
│       │   └── Images/                      # Illustrations, onboarding
│       ├── Localizable.xcstrings            # String catalog (en base)
│       ├── chart-bundle/
│       │   ├── tradingview-lightweight.min.js
│       │   └── chart-bridge.html            # WKWebView HTML host
│       └── Fonts/
│           ├── Inter-Regular.ttf
│           ├── Inter-Medium.ttf
│           ├── Inter-SemiBold.ttf
│           ├── Inter-Bold.ttf
│           ├── JetBrainsMono-Regular.ttf    # Monospace for prices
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
├── Package.swift                            # SPM dependencies
└── Stoa.xcodeproj/
```

---

## 3. MVVM Pattern

### 3.1 Architecture Overview

Stoa iOS follows the MVVM (Model-View-ViewModel) pattern with a Repository layer that abstracts data access. The data flow is strictly unidirectional:

```
View  ──────►  ViewModel  ──────►  Repository  ──────►  Data Source
 │                │                     │                    │
 │   observes     │    calls            │    calls           │
 │   @Observable  │    async methods    │    APIClient /     │
 │                │                     │    WebSocket /     │
 ◄────────────────┘                     │    SwiftData       │
  state updates                         │                    │
  via Observation                       ◄────────────────────┘
  framework                              returns data
```

**Principles**:

1. **Views** are pure SwiftUI structs. They observe ViewModels and render state. They contain zero business logic.
2. **ViewModels** are `@Observable` classes that own the presentation state and expose async methods for user actions. They transform domain data into view-ready formats.
3. **Repositories** are protocol-defined abstractions over data sources (API, WebSocket, SwiftData). They decide whether to fetch from network, cache, or local storage.
4. **Models** are plain Swift structs conforming to `Codable` and `Sendable`. They represent domain entities.

### 3.2 Detailed Example: StockDetailView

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

#### Repository Protocol and Implementation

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
        // Try cache first (valid for 15 seconds during market hours)
        if let cached = try await cacheManager.fetchCachedQuote(symbol: symbol),
           cached.isValid(ttl: 15) {
            return cached.toQuote()
        }

        // Fetch from API
        let endpoint = StockEndpoints.quote(symbol: symbol)
        let quote: Quote = try await apiClient.request(endpoint)

        // Update cache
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

    // ... other methods
}
```

#### ViewModel

```swift
// Features/StockDetail/StockDetailViewModel.swift
import Observation

@Observable
final class StockDetailViewModel {
    // MARK: - Published State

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

    // MARK: - Dependencies

    private let symbol: String
    private let repository: StockDetailRepositoryProtocol
    private var quoteStreamTask: Task<Void, Never>?

    // MARK: - Computed Properties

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

    // MARK: - Initialization

    init(symbol: String, repository: StockDetailRepositoryProtocol) {
        self.symbol = symbol
        self.repository = repository
    }

    deinit {
        quoteStreamTask?.cancel()
        repository.unsubscribeFromQuotes(symbol: symbol)
    }

    // MARK: - Actions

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

    // MARK: - Private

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
            // Bars loading failure is non-fatal; chart shows empty state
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
                // Header: Price + Change
                StockHeaderView(
                    priceText: viewModel.priceText,
                    changeText: viewModel.changeText,
                    changeColor: viewModel.changeColor
                )
                .padding(.horizontal)

                // Timeframe Selector
                TimeframeSelector(
                    selected: $viewModel.selectedTimeframe
                )
                .padding(.vertical, 8)

                // Chart
                StockChartView(
                    bars: viewModel.bars,
                    timeframe: viewModel.selectedTimeframe
                )
                .frame(height: 320)

                // Key Stats
                if let detail = viewModel.detail {
                    KeyStatsSection(detail: detail)
                        .padding()
                }

                // Related News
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

### 3.3 ViewModel Lifecycle Rules

1. **Initialization**: ViewModels receive their dependencies (repositories) via initializer injection. No singletons.
2. **Data loading**: The `.task` modifier calls `viewModel.onAppear()`. This ensures data loading starts when the view appears and the task is automatically cancelled when the view disappears.
3. **Real-time subscriptions**: WebSocket subscriptions are started in `onAppear()` and cancelled in `deinit`. The `Task` is stored and cancelled to prevent leaks.
4. **Error handling**: Errors are stored as `AppError` in the ViewModel. The View checks for the error state and renders `StoaErrorView` with a retry action.
5. **No `@MainActor` on ViewModel**: State updates happen on the main actor automatically through the Observation framework. Repository calls run on cooperative threads.

---

## 4. Networking Layer

### 4.1 APIClient

The `APIClient` is a generic, protocol-based HTTP client that handles all REST API communication.

```swift
// Core/Network/APIClient.swift
protocol APIClientProtocol: Sendable {
    func request<T: Decodable & Sendable>(_ endpoint: APIEndpoint) async throws -> T
    func request(_ endpoint: APIEndpoint) async throws  // No response body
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

        // Apply request interceptors (auth token, logging, etc.)
        for interceptor in requestInterceptors {
            urlRequest = try await interceptor.intercept(urlRequest)
        }

        let (data, response) = try await session.data(for: urlRequest)

        // Apply response interceptors (error mapping, token refresh, etc.)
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

### 4.2 Endpoint Definition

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

// Example endpoint group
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

### 4.3 Request Interceptor (Auth Token Injection)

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

### 4.4 Response Interceptor (Token Refresh)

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

        // Attempt token refresh
        guard let refreshToken = await tokenManager.refreshToken else {
            throw APIError.unauthorized
        }

        do {
            let newTokens = try await authAPI.refreshTokens(refreshToken: refreshToken)
            await tokenManager.updateTokens(
                access: newTokens.accessToken,
                refresh: newTokens.refreshToken
            )
            // Retry the original request with new token
            _ = try await retry()
            // The retry succeeded but we need to return data/response
            // In practice, the retry throws or the caller handles the result
            return (data, response)
        } catch {
            await tokenManager.clearTokens()
            throw APIError.unauthorized
        }
    }
}
```

---

## 5. Real-Time Data Flow

### 5.1 WebSocketManager

The `WebSocketManager` is implemented as a Swift actor to ensure thread-safe connection state management.

```swift
// Core/WebSocket/WebSocketManager.swift
actor WebSocketManager {
    // MARK: - State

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

    // MARK: - Connection Lifecycle

    func connect() async {
        guard state == .disconnected else { return }
        state = .connecting

        let task = session.webSocketTask(with: url)
        self.webSocketTask = task
        task.resume()

        state = .connected
        startReceiving()
        startPinging()

        // Resubscribe to all active channels
        await resubscribeAll()
    }

    func disconnect() {
        pingTask?.cancel()
        receiveTask?.cancel()
        webSocketTask?.cancel(with: .goingAway, reason: nil)
        webSocketTask = nil
        state = .disconnected
    }

    // MARK: - Subscriptions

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

            // Send subscribe message to server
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

        // Finish all continuations for this key
        if let continuations = subscriptions[key] {
            for (_, continuation) in continuations {
                continuation.finish()
            }
        }
        subscriptions.removeValue(forKey: key)

        // Send unsubscribe message to server
        Task {
            let message = WebSocketMessage.unsubscribe(
                channel: channel,
                symbols: symbols
            )
            try? await send(message)
        }
    }

    // MARK: - Private: Receiving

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
                    // Connection lost, trigger reconnection
                    await self.handleDisconnection()
                    break
                }
            }
        }
    }

    private func routeMessage(_ message: WebSocketMessage) {
        // Route message to all matching subscriptions
        for (key, continuations) in subscriptions {
            if key.channel == message.channel &&
               key.symbols.contains(message.symbol ?? "") {
                for (_, continuation) in continuations {
                    continuation.yield(message)
                }
            }
        }
    }

    // MARK: - Private: Reconnection

    private func handleDisconnection() async {
        guard state == .connected else { return }

        for attempt in 1...reconnectionStrategy.maxAttempts {
            state = .reconnecting(attempt: attempt)

            let delay = reconnectionStrategy.delay(for: attempt)
            try? await Task.sleep(for: .seconds(delay))

            guard !Task.isCancelled else { return }

            // Attempt reconnection
            let task = session.webSocketTask(with: url)
            self.webSocketTask = task
            task.resume()

            // Verify connection with a ping
            do {
                try await task.sendPing()
                state = .connected
                startReceiving()
                startPinging()
                await resubscribeAll()
                return  // Reconnection successful
            } catch {
                continue  // Try next attempt
            }
        }

        // All attempts exhausted
        state = .disconnected
        // Notify all subscribers of disconnection
        for (_, continuations) in subscriptions {
            for (_, continuation) in continuations {
                continuation.finish()
            }
        }
        subscriptions.removeAll()
    }

    // MARK: - Private: Keep-Alive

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

### 5.2 Reconnection Strategy

```swift
// Core/WebSocket/ReconnectionStrategy.swift
protocol ReconnectionStrategy: Sendable {
    var maxAttempts: Int { get }
    func delay(for attempt: Int) -> TimeInterval
}

struct ExponentialBackoffStrategy: ReconnectionStrategy {
    let baseDelay: TimeInterval      // 1.0 second
    let maxDelay: TimeInterval       // 30.0 seconds
    let maxAttempts: Int             // 10

    func delay(for attempt: Int) -> TimeInterval {
        let exponentialDelay = baseDelay * pow(2.0, Double(attempt - 1))
        let jitter = Double.random(in: 0...1) * baseDelay  // Random jitter
        return min(exponentialDelay + jitter, maxDelay)
    }
}
```

**Reconnection behavior**:

| Attempt | Base Delay | With Jitter (approx.) |
|---------|------------|----------------------|
| 1 | 1s | 1.0 - 2.0s |
| 2 | 2s | 2.0 - 3.0s |
| 3 | 4s | 4.0 - 5.0s |
| 4 | 8s | 8.0 - 9.0s |
| 5 | 16s | 16.0 - 17.0s |
| 6+ | 30s (capped) | 30.0 - 31.0s |

### 5.3 Message Protocol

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

## 6. Offline Caching

### 6.1 SwiftData Configuration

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

    // MARK: - Quotes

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

    // MARK: - Watchlists

    func fetchCachedWatchlists() throws -> [CachedWatchlist] {
        let descriptor = FetchDescriptor<CachedWatchlist>(
            sortBy: [SortDescriptor(\.createdAt)]
        )
        return try modelContext.fetch(descriptor)
    }

    func cacheWatchlists(_ watchlists: [Watchlist]) throws {
        // Delete existing
        try modelContext.delete(model: CachedWatchlist.self)

        // Insert fresh
        for watchlist in watchlists {
            modelContext.insert(CachedWatchlist(from: watchlist))
        }

        try modelContext.save()
    }

    // MARK: - Cache Invalidation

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

### 6.2 SwiftData Models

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

### 6.3 Cache Invalidation Strategy

| Data Type | TTL (Market Hours) | TTL (After Hours) | Invalidation Trigger |
|-----------|--------------------|--------------------|---------------------|
| Quotes | 15 seconds | 1 hour | New WebSocket update |
| Watchlists | 5 minutes | 30 minutes | User edit, API sync |
| Portfolio Holdings | 1 minute | 1 hour | Transaction added |
| Stock Detail | 15 minutes | 1 hour | N/A |
| News Articles | 2 minutes | 10 minutes | New article push |
| User Preferences | Indefinite | Indefinite | User edit |

**Cache decision flow in Repositories**:

```
Request data
    │
    ├── Is network available?
    │   ├── YES ─── Is cache valid (within TTL)?
    │   │           ├── YES ─── Return cached data
    │   │           │           (also refresh in background)
    │   │           └── NO  ─── Fetch from API
    │   │                       ├── Success: Update cache, return fresh data
    │   │                       └── Failure: Return stale cache (if exists) + show error banner
    │   └── NO  ─── Return cached data (if exists)
    │               ├── Cache exists ─── Show with "Offline" indicator
    │               └── No cache ─── Show offline empty state
```

---

## 7. Push Notifications

### 7.1 APNs Setup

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
            // Send token to backend
            try? await APIClient.shared.request(
                AuthEndpoints.registerPushToken(token: token, platform: "ios")
            )
        }
    }

    func application(
        _ application: UIApplication,
        didFailToRegisterForRemoteNotificationsWithError error: Error
    ) {
        print("[Push] Registration failed: \(error.localizedDescription)")
    }

    // MARK: - Notification Categories

    private func registerNotificationCategories() {
        let viewAction = UNNotificationAction(
            identifier: "VIEW_ACTION",
            title: "View",
            options: [.foreground]
        )

        let dismissAction = UNNotificationAction(
            identifier: "DISMISS_ACTION",
            title: "Dismiss",
            options: [.destructive]
        )

        let muteAction = UNNotificationAction(
            identifier: "MUTE_ACTION",
            title: "Mute for 1h",
            options: []
        )

        // Price Alert Category
        let priceAlertCategory = UNNotificationCategory(
            identifier: "PRICE_ALERT",
            actions: [viewAction, muteAction, dismissAction],
            intentIdentifiers: [],
            options: [.customDismissAction]
        )

        // News Alert Category
        let newsAlertCategory = UNNotificationCategory(
            identifier: "NEWS_ALERT",
            actions: [viewAction, dismissAction],
            intentIdentifiers: [],
            options: []
        )

        // Earnings Alert Category
        let earningsCategory = UNNotificationCategory(
            identifier: "EARNINGS_ALERT",
            actions: [viewAction, dismissAction],
            intentIdentifiers: [],
            options: []
        )

        // Digest Category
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

    // Handle notification when app is in foreground
    func userNotificationCenter(
        _ center: UNUserNotificationCenter,
        willPresent notification: UNNotification
    ) async -> UNNotificationPresentationOptions {
        return [.banner, .sound, .badge]
    }

    // Handle notification tap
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
            break  // No action needed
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

### 7.2 Push Notification Payload Examples

**Price Alert**:

```json
{
    "aps": {
        "alert": {
            "title": "AAPL Price Alert",
            "subtitle": "Above $200.00",
            "body": "AAPL hit $201.30 (+2.1% today)"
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

**Daily Digest**:

```json
{
    "aps": {
        "alert": {
            "title": "Morning Brief",
            "body": "S&P 500 futures +0.3%. AAPL earnings today. 3 watchlist movers."
        },
        "sound": "default",
        "category": "DAILY_DIGEST",
        "thread-id": "digest"
    },
    "deep_link": "stoa://digest/2026-02-17-morning"
}
```

### 7.3 Permission Request Flow

Push notification permission is not requested at app launch. Instead, it is requested at a contextual moment:

1. **After creating the first alert**: "To receive alert notifications, allow push notifications."
2. **After viewing the digest feature**: "Get your morning brief as a push notification."
3. **Settings > Notifications**: Manual toggle that triggers the system permission dialog if not yet granted.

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

## 8. Deep Linking

### 8.1 URL Scheme

Stoa supports both custom URL schemes and Universal Links for navigation.

**Custom URL Scheme**: `stoa://`

| URL Pattern | Destination | Example |
|------------|-------------|---------|
| `stoa://stock/{symbol}` | Stock detail screen | `stoa://stock/AAPL` |
| `stoa://options/{symbol}` | Options chain for symbol | `stoa://options/TSLA` |
| `stoa://alert/{id}` | Alert detail / edit | `stoa://alert/a1b2c3d4` |
| `stoa://portfolio/{id}` | Portfolio detail | `stoa://portfolio/p5e6f7g8` |
| `stoa://news/{articleId}` | News article detail | `stoa://news/n9h0i1j2` |
| `stoa://digest/{date-type}` | Daily digest | `stoa://digest/2026-02-17-morning` |
| `stoa://search?q={query}` | Search with pre-filled query | `stoa://search?q=NVDA` |
| `stoa://settings/subscription` | Subscription management | `stoa://settings/subscription` |

**Universal Links**: `https://app.stoafinance.com/`

The same path patterns are supported via Universal Links for cross-platform compatibility (e.g., links shared from the web app or in emails).

### 8.2 Deep Link Router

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
            // Query parameter handled by SearchView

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

// Safe array subscript
extension Array {
    subscript(safe index: Index) -> Element? {
        indices.contains(index) ? self[index] : nil
    }
}
```

### 8.3 Universal Links Configuration

**apple-app-site-association** (hosted at `https://app.stoafinance.com/.well-known/apple-app-site-association`):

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

## 9. Subscription Management

### 9.1 StoreKit 2 Integration

```swift
// Features/Settings/SubscriptionManager.swift
import StoreKit

@Observable
final class SubscriptionManager {

    // MARK: - State

    private(set) var products: [Product] = []
    private(set) var purchasedSubscription: Product.SubscriptionInfo.Status?
    private(set) var currentTier: SubscriptionTier = .free
    private(set) var isLoading = false
    private(set) var error: SubscriptionError?

    // MARK: - Product IDs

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

    // MARK: - Load Products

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

    // MARK: - Purchase

    func purchase(_ product: Product) async throws -> StoreKit.Transaction? {
        isLoading = true
        defer { isLoading = false }

        let result = try await product.purchase()

        switch result {
        case .success(let verification):
            let transaction = try checkVerified(verification)

            // Send receipt to backend for server-side validation
            await sendReceiptToBackend(transaction: transaction)

            // Finish the transaction
            await transaction.finish()

            // Update local state
            await updateCurrentSubscription()

            return transaction

        case .pending:
            // Transaction is pending (e.g., Ask to Buy)
            return nil

        case .userCancelled:
            return nil

        @unknown default:
            return nil
        }
    }

    // MARK: - Restore

    func restorePurchases() async {
        isLoading = true
        try? await AppStore.sync()
        await updateCurrentSubscription()
        isLoading = false
    }

    // MARK: - Manage Subscription

    func showManageSubscription() async {
        guard let windowScene = UIApplication.shared
            .connectedScenes
            .compactMap({ $0 as? UIWindowScene })
            .first else { return }

        try? await AppStore.showManageSubscriptions(in: windowScene)
    }

    // MARK: - Private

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
            // Log but do not block -- backend will reconcile via App Store Server Notifications
            print("[Subscription] Backend validation failed: \(error)")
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

### 9.2 Tier Gating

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

// Usage in a feature view:
struct OptionsChainView: View {
    var body: some View {
        TierGate(requires: .starter) {
            // Full options chain content
            OptionsChainContent()
        }
    }
}
```

### 9.3 Subscription Tier Model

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

## 10. Design System

### 10.1 Typography

Stoa uses the **Inter** font family for UI text and **JetBrains Mono** for numerical/financial data to ensure tabular number alignment.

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

    // MARK: - Monospace (for prices and numbers)
    static let stoaPrice = Font.custom("JetBrainsMono-Medium", size: 28)
    static let stoaPriceLarge = Font.custom("JetBrainsMono-Medium", size: 36)
    static let stoaPriceSmall = Font.custom("JetBrainsMono-Regular", size: 15)
    static let stoaPriceCaption = Font.custom("JetBrainsMono-Regular", size: 12)

    // MARK: - Tabular Numbers
    static let stoaTabular = Font.custom("JetBrainsMono-Regular", size: 14)
}
```

### 10.2 Color Scheme

Stoa supports both dark and light modes with an adaptive color system. The dark theme is the default (financial apps are predominantly dark-themed for extended screen time).

```swift
// Shared/Extensions/Color+Stoa.swift
import SwiftUI

extension Color {
    // MARK: - Brand
    static let stoaPrimary = Color("StoaPrimary")           // #6C5CE7 (electric indigo)
    static let stoaPrimaryLight = Color("StoaPrimaryLight")  // #A29BFE
    static let stoaSecondary = Color("StoaSecondary")        // #00D2D3 (teal accent)

    // MARK: - Semantic: Market
    static let stoaPositive = Color("StoaPositive")          // #00B894 (green)
    static let stoaNegative = Color("StoaNegative")          // #FF6B6B (red)
    static let stoaNeutral = Color("StoaNeutral")            // #636E72 (gray)

    // MARK: - Semantic: Surfaces
    static let stoaBackground = Color("StoaBackground")
    // Dark: #0A0A0F    Light: #FFFFFF

    static let stoaSurface = Color("StoaSurface")
    // Dark: #16161E    Light: #F8F9FA

    static let stoaSurfaceElevated = Color("StoaSurfaceElevated")
    // Dark: #1E1E2A    Light: #FFFFFF

    static let stoaBorder = Color("StoaBorder")
    // Dark: #2D2D3F    Light: #E9ECEF

    // MARK: - Semantic: Text
    static let stoaTextPrimary = Color("StoaTextPrimary")
    // Dark: #FFFFFF     Light: #212529

    static let stoaTextSecondary = Color("StoaTextSecondary")
    // Dark: #A0A0B0     Light: #6C757D

    static let stoaTextTertiary = Color("StoaTextTertiary")
    // Dark: #636E72     Light: #ADB5BD

    // MARK: - Sentiment
    static let stoaSentimentBullish = Color("StoaSentimentBullish")   // #00B894
    static let stoaSentimentBearish = Color("StoaSentimentBearish")   // #FF6B6B
    static let stoaSentimentNeutral = Color("StoaSentimentNeutral")   // #FDCB6E

    // MARK: - Chart
    static let stoaChartLine = Color("StoaChartLine")         // #6C5CE7
    static let stoaChartVolume = Color("StoaChartVolume")     // #6C5CE7 at 30% opacity
    static let stoaChartGrid = Color("StoaChartGrid")
    // Dark: #1E1E2A     Light: #F1F3F5

    static let stoaChartCrosshair = Color("StoaChartCrosshair")
    // Dark: #A0A0B0     Light: #6C757D
}
```

**Color Palette Table (Dark Mode)**:

| Token | Hex | Usage |
|-------|-----|-------|
| `stoaPrimary` | `#6C5CE7` | Buttons, links, active states |
| `stoaPrimaryLight` | `#A29BFE` | Hover states, accents |
| `stoaSecondary` | `#00D2D3` | Secondary actions, highlights |
| `stoaPositive` | `#00B894` | Positive price change, bullish |
| `stoaNegative` | `#FF6B6B` | Negative price change, bearish |
| `stoaBackground` | `#0A0A0F` | Main app background |
| `stoaSurface` | `#16161E` | Cards, containers |
| `stoaSurfaceElevated` | `#1E1E2A` | Modals, sheets, elevated surfaces |
| `stoaBorder` | `#2D2D3F` | Dividers, borders |
| `stoaTextPrimary` | `#FFFFFF` | Primary text |
| `stoaTextSecondary` | `#A0A0B0` | Secondary/muted text |
| `stoaTextTertiary` | `#636E72` | Disabled text, timestamps |

### 10.3 Component Library

#### StoaButton

```swift
// Shared/Components/StoaButton.swift
import SwiftUI

struct StoaButton: View {
    enum Style {
        case primary        // Filled, brand color
        case secondary      // Outlined, brand color border
        case ghost          // No background, text only
        case destructive    // Filled, red
    }

    enum Size {
        case small      // 32pt height
        case medium     // 44pt height (default)
        case large      // 56pt height
    }

    let title: String
    let style: Style
    let size: Size
    let icon: String?         // SF Symbol name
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

    // MARK: - Computed Properties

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
        case compact    // Single line, small font
        case standard   // Price on top, change below
        case large      // Large price, prominent change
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

### 10.4 Spacing and Layout Constants

```swift
// Shared/Extensions/CGFloat+Stoa.swift
extension CGFloat {
    // MARK: - Spacing Scale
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

    // MARK: - Corner Radius
    static let stoaRadiusSmall: CGFloat = 8
    static let stoaRadiusMedium: CGFloat = 12
    static let stoaRadiusLarge: CGFloat = 16
    static let stoaRadiusXLarge: CGFloat = 24

    // MARK: - Component Heights
    static let stoaButtonHeight: CGFloat = 44
    static let stoaInputHeight: CGFloat = 48
    static let stoaNavBarHeight: CGFloat = 44
    static let stoaTabBarHeight: CGFloat = 83      // Including safe area
    static let stoaCardMinHeight: CGFloat = 80
    static let stoaChartHeight: CGFloat = 320
}
```

### 10.5 Dark Mode / Light Mode Handling

The app defaults to dark mode and respects the user's preference stored in `user_preferences.theme`:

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
        case .system: return nil  // Follow system setting
        }
    }

    enum Theme: String, Codable {
        case dark, light, system
    }

    private func updateColorScheme() {
        // Persist to SwiftData
    }
}
```

### 10.6 Animation Conventions

| Context | Animation | Duration |
|---------|-----------|----------|
| Price update (positive) | Flash green background, fade out | 0.3s |
| Price update (negative) | Flash red background, fade out | 0.3s |
| Card appearance | Scale from 0.95 + fade in | 0.2s, spring |
| Sheet presentation | Default SwiftUI sheet | System default |
| Tab switch | No animation (instant) | 0 |
| Navigation push/pop | Default SwiftUI navigation | System default |
| Loading skeleton | Shimmer left-to-right | 1.5s, repeat |
| Alert trigger | Haptic (notification type) + banner | 0.3s |

---

*End of iOS Architecture Document*
