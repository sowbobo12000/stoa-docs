# Stoa -- Android 아키텍처 (stoa-android)

> Stoa AI 주식 분석 플랫폼 Android 클라이언트의 종합 아키텍처 문서입니다.

---

## 목차

1. [기술 스택](#1-기술-스택)
2. [프로젝트 구조](#2-프로젝트-구조)
3. [클린 아키텍처 레이어](#3-클린-아키텍처-레이어)
4. [Hilt 의존성 주입 설정](#4-hilt-의존성-주입-설정)
5. [네트워킹](#5-네트워킹)
6. [WebSocket](#6-websocket)
7. [로컬 저장소](#7-로컬-저장소)
8. [푸시 알림](#8-푸시-알림)
9. [구독 (Google Play Billing)](#9-구독-google-play-billing)
10. [디자인 시스템](#10-디자인-시스템)

---

## 1. 기술 스택

| 컴포넌트 | 기술 | 버전 |
|---------|------|------|
| 언어 | Kotlin | 2.3 |
| UI | Jetpack Compose | BOM 2026.01 |
| 아키텍처 | MVVM + Clean Architecture | - |
| DI | Hilt (Dagger) | 2.54 |
| 차트 | Vico + TradingView WebView | - |
| 네트워킹 | Retrofit + OkHttp | - |
| WebSocket | OkHttp WebSocket | - |
| 로컬 DB | Room | 2.7 |
| 푸시 | Firebase Cloud Messaging | - |
| 인증 | Google Sign-In, Credential Manager | - |
| 결제 | Google Play Billing 7 (구독) | - |
| 빌드 | Gradle KTS + Version Catalogs | - |

### 기술 선택 이유

- **Kotlin 2.3**: 완벽한 코루틴 지원, K2 컴파일러로 더 빠른 빌드, Android 공식 1순위 언어.
- **Jetpack Compose BOM 2026.01**: 선언적 UI로 XML 대비 보일러플레이트 감소, Google의 최신 Android 방향과 일치.
- **Hilt 2.54**: Dagger 기반 DI를 간소화하고 컴파일 타임 안전성, Android 라이프사이클 인식, 퍼스트파티 Jetpack 통합 제공.
- **Vico + TradingView WebView**: Vico는 간단한 스파크라인과 요약을 위한 네이티브 Compose 차트 제공; TradingView WebView는 트레이더가 기대하는 풀 기능 인터랙티브 캔들스틱 경험 제공.
- **Room 2.7**: 타입 안전 SQL, 코루틴/Flow 지원, 컴파일 타임 쿼리 검증, 원활한 오프라인 캐싱.
- **Google Play Billing 7**: Android 인앱 구독에 필수 라이브러리, 실시간 구매 상태를 위한 PurchasesUpdatedListener 제공.

---

## 2. 프로젝트 구조

프로젝트는 `data`, `domain`, `presentation` 레이어로 엄격하게 분리된 Clean Architecture를 따릅니다.

```
stoa-android/
├── app/
│   ├── src/
│   │   ├── main/
│   │   │   ├── java/ai/stoa/android/
│   │   │   │   ├── StoaApplication.kt          # @HiltAndroidApp 진입점
│   │   │   │   ├── MainActivity.kt              # Single Activity, Compose 호스트
│   │   │   │   │
│   │   │   │   ├── di/                          # Hilt 모듈
│   │   │   │   │   ├── NetworkModule.kt         # Retrofit, OkHttp, 인터셉터
│   │   │   │   │   ├── DatabaseModule.kt        # Room 데이터베이스, DAO
│   │   │   │   │   ├── RepositoryModule.kt      # Repository 바인딩
│   │   │   │   │   ├── WebSocketModule.kt       # WebSocket 클라이언트 프로바이더
│   │   │   │   │   ├── BillingModule.kt         # Play Billing 클라이언트
│   │   │   │   │   └── FirebaseModule.kt        # FCM, Analytics
│   │   │   │   │
│   │   │   │   ├── data/
│   │   │   │   │   ├── remote/                  # Retrofit 서비스, DTO
│   │   │   │   │   │   ├── api/
│   │   │   │   │   │   │   ├── StockApi.kt
│   │   │   │   │   │   │   ├── PortfolioApi.kt
│   │   │   │   │   │   │   ├── NewsApi.kt
│   │   │   │   │   │   │   ├── AlertApi.kt
│   │   │   │   │   │   │   ├── AuthApi.kt
│   │   │   │   │   │   │   └── OptionsApi.kt
│   │   │   │   │   │   ├── dto/
│   │   │   │   │   │   │   ├── StockDto.kt
│   │   │   │   │   │   │   ├── QuoteDto.kt
│   │   │   │   │   │   │   ├── NewsDto.kt
│   │   │   │   │   │   │   ├── PortfolioDto.kt
│   │   │   │   │   │   │   ├── OptionsChainDto.kt
│   │   │   │   │   │   │   └── UserDto.kt
│   │   │   │   │   │   └── interceptor/
│   │   │   │   │   │       ├── AuthInterceptor.kt
│   │   │   │   │   │       ├── TokenRefreshAuthenticator.kt
│   │   │   │   │   │       └── ErrorInterceptor.kt
│   │   │   │   │   │
│   │   │   │   │   ├── local/                   # Room DAO, 엔티티
│   │   │   │   │   │   ├── StoaDatabase.kt
│   │   │   │   │   │   ├── dao/
│   │   │   │   │   │   │   ├── WatchlistDao.kt
│   │   │   │   │   │   │   ├── PortfolioDao.kt
│   │   │   │   │   │   │   ├── CachedQuoteDao.kt
│   │   │   │   │   │   │   ├── NewsDao.kt
│   │   │   │   │   │   │   └── AlertDao.kt
│   │   │   │   │   │   ├── entity/
│   │   │   │   │   │   │   ├── WatchlistEntity.kt
│   │   │   │   │   │   │   ├── PortfolioEntity.kt
│   │   │   │   │   │   │   ├── CachedQuoteEntity.kt
│   │   │   │   │   │   │   ├── NewsEntity.kt
│   │   │   │   │   │   │   └── AlertEntity.kt
│   │   │   │   │   │   └── converter/
│   │   │   │   │   │       └── Converters.kt
│   │   │   │   │   │
│   │   │   │   │   └── repository/              # Repository 구현체
│   │   │   │   │       ├── StockRepositoryImpl.kt
│   │   │   │   │       ├── PortfolioRepositoryImpl.kt
│   │   │   │   │       ├── NewsRepositoryImpl.kt
│   │   │   │   │       ├── AlertRepositoryImpl.kt
│   │   │   │   │       ├── OptionsRepositoryImpl.kt
│   │   │   │   │       └── AuthRepositoryImpl.kt
│   │   │   │   │
│   │   │   │   ├── domain/
│   │   │   │   │   ├── model/                   # 도메인 모델
│   │   │   │   │   │   ├── Stock.kt
│   │   │   │   │   │   ├── Quote.kt
│   │   │   │   │   │   ├── Portfolio.kt
│   │   │   │   │   │   ├── Holding.kt
│   │   │   │   │   │   ├── NewsArticle.kt
│   │   │   │   │   │   ├── OptionsChain.kt
│   │   │   │   │   │   ├── Alert.kt
│   │   │   │   │   │   ├── User.kt
│   │   │   │   │   │   └── Subscription.kt
│   │   │   │   │   │
│   │   │   │   │   ├── repository/              # Repository 인터페이스
│   │   │   │   │   │   ├── StockRepository.kt
│   │   │   │   │   │   ├── PortfolioRepository.kt
│   │   │   │   │   │   ├── NewsRepository.kt
│   │   │   │   │   │   ├── AlertRepository.kt
│   │   │   │   │   │   ├── OptionsRepository.kt
│   │   │   │   │   │   └── AuthRepository.kt
│   │   │   │   │   │
│   │   │   │   │   └── usecase/                 # 비즈니스 로직
│   │   │   │   │       ├── stock/
│   │   │   │   │       │   ├── GetStockQuoteUseCase.kt
│   │   │   │   │       │   ├── SearchStocksUseCase.kt
│   │   │   │   │       │   └── GetStockHistoryUseCase.kt
│   │   │   │   │       ├── portfolio/
│   │   │   │   │       │   ├── GetPortfolioUseCase.kt
│   │   │   │   │       │   ├── AddHoldingUseCase.kt
│   │   │   │   │       │   └── CalculateReturnsUseCase.kt
│   │   │   │   │       ├── news/
│   │   │   │   │       │   └── GetNewsForStockUseCase.kt
│   │   │   │   │       ├── options/
│   │   │   │   │       │   ├── GetOptionsChainUseCase.kt
│   │   │   │   │       │   └── CalculateOptionsGreeksUseCase.kt
│   │   │   │   │       ├── alerts/
│   │   │   │   │       │   ├── CreateAlertUseCase.kt
│   │   │   │   │       │   └── GetAlertsUseCase.kt
│   │   │   │   │       └── auth/
│   │   │   │   │           ├── SignInUseCase.kt
│   │   │   │   │           └── SignOutUseCase.kt
│   │   │   │   │
│   │   │   │   ├── presentation/
│   │   │   │   │   ├── navigation/
│   │   │   │   │   │   ├── StoaNavHost.kt
│   │   │   │   │   │   ├── Screen.kt           # 라우트의 Sealed 클래스
│   │   │   │   │   │   └── BottomNavBar.kt
│   │   │   │   │   │
│   │   │   │   │   ├── dashboard/
│   │   │   │   │   │   ├── DashboardScreen.kt
│   │   │   │   │   │   ├── DashboardViewModel.kt
│   │   │   │   │   │   ├── DashboardUiState.kt
│   │   │   │   │   │   └── components/
│   │   │   │   │   │       ├── MarketOverviewCard.kt
│   │   │   │   │   │       ├── WatchlistSection.kt
│   │   │   │   │   │       └── TopMoversRow.kt
│   │   │   │   │   │
│   │   │   │   │   ├── stockdetail/
│   │   │   │   │   │   ├── StockDetailScreen.kt
│   │   │   │   │   │   ├── StockDetailViewModel.kt
│   │   │   │   │   │   ├── StockDetailUiState.kt
│   │   │   │   │   │   └── components/
│   │   │   │   │   │       ├── PriceHeader.kt
│   │   │   │   │   │       ├── CandlestickChart.kt
│   │   │   │   │   │       ├── KeyStatsGrid.kt
│   │   │   │   │   │       ├── AiAnalysisCard.kt
│   │   │   │   │   │       └── TimeframeSelector.kt
│   │   │   │   │   │
│   │   │   │   │   ├── options/
│   │   │   │   │   │   ├── OptionsScreen.kt
│   │   │   │   │   │   ├── OptionsViewModel.kt
│   │   │   │   │   │   └── components/
│   │   │   │   │   │       ├── OptionsChainTable.kt
│   │   │   │   │   │       ├── GreeksDisplay.kt
│   │   │   │   │   │       └── ExpirationPicker.kt
│   │   │   │   │   │
│   │   │   │   │   ├── news/
│   │   │   │   │   │   ├── NewsScreen.kt
│   │   │   │   │   │   ├── NewsViewModel.kt
│   │   │   │   │   │   └── components/
│   │   │   │   │   │       ├── NewsCard.kt
│   │   │   │   │   │       └── SentimentBadge.kt
│   │   │   │   │   │
│   │   │   │   │   ├── portfolio/
│   │   │   │   │   │   ├── PortfolioScreen.kt
│   │   │   │   │   │   ├── PortfolioViewModel.kt
│   │   │   │   │   │   └── components/
│   │   │   │   │   │       ├── HoldingCard.kt
│   │   │   │   │   │       ├── PerformanceChart.kt
│   │   │   │   │   │       └── AllocationPieChart.kt
│   │   │   │   │   │
│   │   │   │   │   ├── alerts/
│   │   │   │   │   │   ├── AlertsScreen.kt
│   │   │   │   │   │   ├── AlertsViewModel.kt
│   │   │   │   │   │   └── components/
│   │   │   │   │   │       ├── AlertCard.kt
│   │   │   │   │   │       └── CreateAlertDialog.kt
│   │   │   │   │   │
│   │   │   │   │   ├── search/
│   │   │   │   │   │   ├── SearchScreen.kt
│   │   │   │   │   │   ├── SearchViewModel.kt
│   │   │   │   │   │   └── components/
│   │   │   │   │   │       ├── SearchBar.kt
│   │   │   │   │   │       └── SearchResultItem.kt
│   │   │   │   │   │
│   │   │   │   │   └── settings/
│   │   │   │   │       ├── SettingsScreen.kt
│   │   │   │   │       ├── SettingsViewModel.kt
│   │   │   │   │       └── components/
│   │   │   │   │           ├── SubscriptionCard.kt
│   │   │   │   │           └── ThemeSelector.kt
│   │   │   │   │
│   │   │   │   ├── core/
│   │   │   │   │   ├── network/
│   │   │   │   │   │   ├── NetworkMonitor.kt       # ConnectivityManager 옵저버
│   │   │   │   │   │   ├── ApiResult.kt            # Sealed Result 래퍼
│   │   │   │   │   │   └── SafeApiCall.kt          # 코루틴 안전 API 호출
│   │   │   │   │   ├── websocket/
│   │   │   │   │   │   ├── StoaWebSocketClient.kt
│   │   │   │   │   │   ├── WebSocketEvent.kt
│   │   │   │   │   │   └── ReconnectionStrategy.kt
│   │   │   │   │   └── auth/
│   │   │   │   │       ├── TokenManager.kt
│   │   │   │   │       ├── SessionManager.kt
│   │   │   │   │       └── CredentialHelper.kt
│   │   │   │   │
│   │   │   │   └── ui/
│   │   │   │       ├── theme/
│   │   │   │       │   ├── Theme.kt
│   │   │   │       │   ├── Color.kt
│   │   │   │       │   ├── Type.kt
│   │   │   │       │   └── Shape.kt
│   │   │   │       └── components/
│   │   │   │           ├── StoaButton.kt
│   │   │   │           ├── StoaCard.kt
│   │   │   │           ├── StoaTextField.kt
│   │   │   │           ├── StoaTopBar.kt
│   │   │   │           ├── LoadingIndicator.kt
│   │   │   │           ├── ErrorState.kt
│   │   │   │           ├── PriceChangeText.kt
│   │   │   │           └── SparklineChart.kt
│   │   │   │
│   │   │   ├── res/
│   │   │   │   ├── values/
│   │   │   │   │   ├── strings.xml
│   │   │   │   │   ├── themes.xml
│   │   │   │   │   └── colors.xml
│   │   │   │   └── drawable/
│   │   │   └── AndroidManifest.xml
│   │   │
│   │   ├── test/                                # 유닛 테스트
│   │   │   └── java/ai/stoa/android/
│   │   │       ├── domain/usecase/
│   │   │       ├── data/repository/
│   │   │       └── presentation/
│   │   │
│   │   └── androidTest/                         # 계측 테스트
│   │       └── java/ai/stoa/android/
│   │           ├── data/local/
│   │           └── presentation/
│   │
│   ├── build.gradle.kts
│   └── proguard-rules.pro
│
├── gradle/
│   └── libs.versions.toml                       # Version Catalog
├── build.gradle.kts                             # 루트 빌드 파일
├── settings.gradle.kts
└── gradle.properties
```

---

## 3. 클린 아키텍처 레이어

Stoa Android는 세 가지 명확한 레이어를 가진 엄격한 Clean Architecture를 따릅니다. 의존성 규칙은 패키지 수준에서 적용됩니다: 외부 레이어가 내부 레이어에 의존하며, 그 반대는 절대 불가합니다.

```
┌─────────────────────────────────────────────────┐
│               Presentation 레이어               │
│         (ViewModel, Screen, UI State)           │
│                                                 │
│   ┌─────────────────────────────────────────┐   │
│   │             Domain 레이어              │   │
│   │    (Use Case, Model, Repo 인터페이스)  │   │
│   │                                         │   │
│   │   ┌─────────────────────────────────┐   │   │
│   │   │          Data 레이어           │   │   │
│   │   │   (Repo 구현체, API, Room)      │   │   │
│   │   └─────────────────────────────────┘   │   │
│   └─────────────────────────────────────────┘   │
└─────────────────────────────────────────────────┘
```

### 3.1 Data 레이어

Data 레이어는 모든 데이터 작업을 담당합니다. 원격 API, 로컬 데이터베이스, 데이터 변환에 대해 알고 있습니다.

**책임 범위:**
- Retrofit 서비스 정의 및 DTO (Data Transfer Object) 클래스
- Room 데이터베이스 엔티티, DAO, 타입 컨버터
- 원격 및 로컬 데이터 소스를 조정하는 Repository 구현체
- 매핑 함수: DTO -> Domain Model, Entity -> Domain Model

```kotlin
// data/remote/api/StockApi.kt
interface StockApi {
    @GET("v1/stocks/{symbol}/quote")
    suspend fun getQuote(@Path("symbol") symbol: String): QuoteDto

    @GET("v1/stocks/search")
    suspend fun searchStocks(@Query("q") query: String): List<StockDto>

    @GET("v1/stocks/{symbol}/history")
    suspend fun getHistory(
        @Path("symbol") symbol: String,
        @Query("interval") interval: String,
        @Query("range") range: String
    ): List<CandleDto>
}

// data/remote/dto/QuoteDto.kt
@Serializable
data class QuoteDto(
    val symbol: String,
    val price: Double,
    val change: Double,
    @SerialName("change_percent") val changePercent: Double,
    val volume: Long,
    @SerialName("market_cap") val marketCap: Long,
    @SerialName("updated_at") val updatedAt: String
) {
    fun toDomain(): Quote = Quote(
        symbol = symbol,
        price = price,
        change = change,
        changePercent = changePercent,
        volume = volume,
        marketCap = marketCap,
        updatedAt = Instant.parse(updatedAt)
    )
}
```

```kotlin
// data/repository/StockRepositoryImpl.kt
class StockRepositoryImpl @Inject constructor(
    private val stockApi: StockApi,
    private val cachedQuoteDao: CachedQuoteDao,
    private val networkMonitor: NetworkMonitor
) : StockRepository {

    override fun getQuote(symbol: String): Flow<ApiResult<Quote>> = flow {
        emit(ApiResult.Loading)

        // 캐시 데이터 먼저 발행
        cachedQuoteDao.getQuote(symbol)?.let { cached ->
            emit(ApiResult.Success(cached.toDomain()))
        }

        // 온라인이면 최신 데이터 가져오기
        if (networkMonitor.isOnline()) {
            try {
                val dto = stockApi.getQuote(symbol)
                val domain = dto.toDomain()
                cachedQuoteDao.upsert(domain.toEntity())
                emit(ApiResult.Success(domain))
            } catch (e: Exception) {
                emit(ApiResult.Error(e.message ?: "알 수 없는 오류"))
            }
        }
    }
}
```

### 3.2 Domain 레이어

Domain 레이어는 가장 안쪽 레이어입니다. Android 의존성이 전혀 없으며 순수 Kotlin 비즈니스 로직을 포함합니다.

**책임 범위:**
- 도메인 모델 정의 (일반 데이터 클래스)
- Repository 인터페이스 (Data 레이어가 구현하는 계약)
- 단일 비즈니스 로직 단위를 캡슐화하는 Use Case

```kotlin
// domain/model/Quote.kt
data class Quote(
    val symbol: String,
    val price: Double,
    val change: Double,
    val changePercent: Double,
    val volume: Long,
    val marketCap: Long,
    val updatedAt: Instant
)

// domain/repository/StockRepository.kt
interface StockRepository {
    fun getQuote(symbol: String): Flow<ApiResult<Quote>>
    fun searchStocks(query: String): Flow<ApiResult<List<Stock>>>
    fun getHistory(symbol: String, interval: String, range: String): Flow<ApiResult<List<Candle>>>
}

// domain/usecase/stock/GetStockQuoteUseCase.kt
class GetStockQuoteUseCase @Inject constructor(
    private val stockRepository: StockRepository
) {
    operator fun invoke(symbol: String): Flow<ApiResult<Quote>> {
        return stockRepository.getQuote(symbol.uppercase().trim())
    }
}
```

### 3.3 Presentation 레이어

Presentation 레이어는 모든 UI 로직을 포함합니다. ViewModel은 Use Case를 소비하고 UI 상태를 `StateFlow`로 노출합니다. Compose 화면은 이 상태를 관찰하고 그에 따라 렌더링합니다.

**책임 범위:**
- UI 상태를 보유하고 관리하는 ViewModel
- UI 상태 데이터 클래스 (화면 상태를 위한 sealed interface)
- Compose 화면 함수
- 네비게이션 그래프
- UI 이벤트 처리

```kotlin
// presentation/stockdetail/StockDetailUiState.kt
sealed interface StockDetailUiState {
    data object Loading : StockDetailUiState
    data class Success(
        val quote: Quote,
        val history: List<Candle>,
        val news: List<NewsArticle>,
        val aiAnalysis: String?
    ) : StockDetailUiState
    data class Error(val message: String) : StockDetailUiState
}

// presentation/stockdetail/StockDetailViewModel.kt
@HiltViewModel
class StockDetailViewModel @Inject constructor(
    private val getStockQuoteUseCase: GetStockQuoteUseCase,
    private val getStockHistoryUseCase: GetStockHistoryUseCase,
    private val getNewsForStockUseCase: GetNewsForStockUseCase,
    savedStateHandle: SavedStateHandle
) : ViewModel() {

    private val symbol: String = checkNotNull(savedStateHandle["symbol"])

    private val _uiState = MutableStateFlow<StockDetailUiState>(StockDetailUiState.Loading)
    val uiState: StateFlow<StockDetailUiState> = _uiState.asStateFlow()

    init {
        loadStockDetail()
    }

    private fun loadStockDetail() {
        viewModelScope.launch {
            combine(
                getStockQuoteUseCase(symbol),
                getStockHistoryUseCase(symbol, "1d", "1mo"),
                getNewsForStockUseCase(symbol)
            ) { quoteResult, historyResult, newsResult ->
                // 결과를 UI 상태로 결합
                when {
                    quoteResult is ApiResult.Success &&
                    historyResult is ApiResult.Success &&
                    newsResult is ApiResult.Success -> {
                        StockDetailUiState.Success(
                            quote = quoteResult.data,
                            history = historyResult.data,
                            news = newsResult.data,
                            aiAnalysis = null
                        )
                    }
                    quoteResult is ApiResult.Error -> StockDetailUiState.Error(quoteResult.message)
                    else -> StockDetailUiState.Loading
                }
            }.collect { _uiState.value = it }
        }
    }
}
```

### 의존성 규칙 요약

```
Presentation  -->  Domain  <--  Data
  (알고 있음)       (아무것도       (알고 있음)
                  모름)
```

- **Domain**은 아무것에도 의존하지 않습니다. 인터페이스를 정의합니다.
- **Data**는 Domain에 의존합니다. 인터페이스를 구현합니다.
- **Presentation**은 Domain에 의존합니다. Use Case를 호출하고 도메인 모델을 읽습니다.
- **Data**와 **Presentation**은 서로에 대해 절대 알지 못합니다.
- Hilt가 컴파일 타임에 구체적 구현을 인터페이스에 연결합니다.

---

## 4. Hilt 의존성 주입 설정

### 4.1 Application 진입점

```kotlin
// StoaApplication.kt
@HiltAndroidApp
class StoaApplication : Application() {
    override fun onCreate() {
        super.onCreate()
        // Firebase, 로깅 등 초기화
    }
}
```

### 4.2 Network 모듈

```kotlin
// di/NetworkModule.kt
@Module
@InstallIn(SingletonComponent::class)
object NetworkModule {

    @Provides
    @Singleton
    fun provideOkHttpClient(
        authInterceptor: AuthInterceptor,
        tokenRefreshAuthenticator: TokenRefreshAuthenticator
    ): OkHttpClient {
        return OkHttpClient.Builder()
            .addInterceptor(authInterceptor)
            .addInterceptor(
                HttpLoggingInterceptor().apply {
                    level = if (BuildConfig.DEBUG) Level.BODY else Level.NONE
                }
            )
            .authenticator(tokenRefreshAuthenticator)
            .connectTimeout(30, TimeUnit.SECONDS)
            .readTimeout(30, TimeUnit.SECONDS)
            .writeTimeout(30, TimeUnit.SECONDS)
            .build()
    }

    @Provides
    @Singleton
    fun provideRetrofit(okHttpClient: OkHttpClient): Retrofit {
        return Retrofit.Builder()
            .baseUrl(BuildConfig.API_BASE_URL)
            .client(okHttpClient)
            .addConverterFactory(
                Json { ignoreUnknownKeys = true }
                    .asConverterFactory("application/json".toMediaType())
            )
            .build()
    }

    @Provides
    @Singleton
    fun provideStockApi(retrofit: Retrofit): StockApi =
        retrofit.create(StockApi::class.java)

    @Provides
    @Singleton
    fun providePortfolioApi(retrofit: Retrofit): PortfolioApi =
        retrofit.create(PortfolioApi::class.java)

    @Provides
    @Singleton
    fun provideNewsApi(retrofit: Retrofit): NewsApi =
        retrofit.create(NewsApi::class.java)

    @Provides
    @Singleton
    fun provideAuthApi(retrofit: Retrofit): AuthApi =
        retrofit.create(AuthApi::class.java)

    @Provides
    @Singleton
    fun provideOptionsApi(retrofit: Retrofit): OptionsApi =
        retrofit.create(OptionsApi::class.java)

    @Provides
    @Singleton
    fun provideAlertApi(retrofit: Retrofit): AlertApi =
        retrofit.create(AlertApi::class.java)
}
```

### 4.3 Database 모듈

```kotlin
// di/DatabaseModule.kt
@Module
@InstallIn(SingletonComponent::class)
object DatabaseModule {

    @Provides
    @Singleton
    fun provideStoaDatabase(@ApplicationContext context: Context): StoaDatabase {
        return Room.databaseBuilder(
            context,
            StoaDatabase::class.java,
            "stoa_database"
        )
            .addMigrations(MIGRATION_1_2, MIGRATION_2_3)
            .fallbackToDestructiveMigration()
            .build()
    }

    @Provides fun provideWatchlistDao(db: StoaDatabase): WatchlistDao = db.watchlistDao()
    @Provides fun providePortfolioDao(db: StoaDatabase): PortfolioDao = db.portfolioDao()
    @Provides fun provideCachedQuoteDao(db: StoaDatabase): CachedQuoteDao = db.cachedQuoteDao()
    @Provides fun provideNewsDao(db: StoaDatabase): NewsDao = db.newsDao()
    @Provides fun provideAlertDao(db: StoaDatabase): AlertDao = db.alertDao()
}
```

### 4.4 Repository 모듈

```kotlin
// di/RepositoryModule.kt
@Module
@InstallIn(SingletonComponent::class)
abstract class RepositoryModule {

    @Binds
    @Singleton
    abstract fun bindStockRepository(impl: StockRepositoryImpl): StockRepository

    @Binds
    @Singleton
    abstract fun bindPortfolioRepository(impl: PortfolioRepositoryImpl): PortfolioRepository

    @Binds
    @Singleton
    abstract fun bindNewsRepository(impl: NewsRepositoryImpl): NewsRepository

    @Binds
    @Singleton
    abstract fun bindAlertRepository(impl: AlertRepositoryImpl): AlertRepository

    @Binds
    @Singleton
    abstract fun bindOptionsRepository(impl: OptionsRepositoryImpl): OptionsRepository

    @Binds
    @Singleton
    abstract fun bindAuthRepository(impl: AuthRepositoryImpl): AuthRepository
}
```

### 4.5 ViewModel 주입

ViewModel은 `@HiltViewModel` 어노테이션을 사용하여 자동으로 주입 가능합니다:

```kotlin
@HiltViewModel
class DashboardViewModel @Inject constructor(
    private val getStockQuoteUseCase: GetStockQuoteUseCase,
    private val getPortfolioUseCase: GetPortfolioUseCase
) : ViewModel() { /* ... */ }
```

Compose에서 ViewModel은 `hiltViewModel()`을 통해 접근합니다:

```kotlin
@Composable
fun DashboardScreen(
    viewModel: DashboardViewModel = hiltViewModel(),
    onNavigateToStock: (String) -> Unit
) {
    val uiState by viewModel.uiState.collectAsStateWithLifecycle()
    // ...
}
```

---

## 5. 네트워킹

### 5.1 Retrofit 서비스 패턴

모든 API 엔드포인트는 원시 DTO 또는 HTTP 상태 코드 검사가 필요한 경우 `Response<T>`를 생성하는 `suspend` 함수를 반환합니다.

```kotlin
interface StockApi {
    @GET("v1/stocks/{symbol}/quote")
    suspend fun getQuote(@Path("symbol") symbol: String): QuoteDto

    @GET("v1/stocks/search")
    suspend fun searchStocks(
        @Query("q") query: String,
        @Query("limit") limit: Int = 20
    ): List<StockDto>

    @GET("v1/stocks/{symbol}/history")
    suspend fun getHistory(
        @Path("symbol") symbol: String,
        @Query("interval") interval: String,
        @Query("range") range: String
    ): HistoryResponse
}
```

### 5.2 Auth 인터셉터

모든 나가는 요청에 Bearer 토큰을 첨부합니다:

```kotlin
class AuthInterceptor @Inject constructor(
    private val tokenManager: TokenManager
) : Interceptor {

    override fun intercept(chain: Interceptor.Chain): Response {
        val token = tokenManager.getAccessToken()
        val request = chain.request().newBuilder().apply {
            token?.let { addHeader("Authorization", "Bearer $it") }
            addHeader("Accept", "application/json")
            addHeader("X-Platform", "android")
            addHeader("X-App-Version", BuildConfig.VERSION_NAME)
        }.build()
        return chain.proceed(request)
    }
}
```

### 5.3 토큰 갱신 Authenticator

401 응답을 처리하여 액세스 토큰을 갱신합니다:

```kotlin
class TokenRefreshAuthenticator @Inject constructor(
    private val tokenManager: TokenManager,
    private val authApi: Lazy<AuthApi>   // 순환 의존성 방지를 위한 Lazy
) : Authenticator {

    private val mutex = Mutex()

    override fun authenticate(route: Route?, response: Response): Request? {
        // 무한 갱신 루프 방지
        if (response.request.header("X-Retry") != null) return null

        return runBlocking {
            mutex.withLock {
                val refreshToken = tokenManager.getRefreshToken() ?: return@runBlocking null

                try {
                    val tokenResponse = authApi.get().refreshToken(
                        RefreshTokenRequest(refreshToken)
                    )
                    tokenManager.saveTokens(
                        accessToken = tokenResponse.accessToken,
                        refreshToken = tokenResponse.refreshToken
                    )
                    response.request.newBuilder()
                        .header("Authorization", "Bearer ${tokenResponse.accessToken}")
                        .header("X-Retry", "true")
                        .build()
                } catch (e: Exception) {
                    tokenManager.clearTokens()
                    null  // 인증 실패 신호로 null 반환
                }
            }
        }
    }
}
```

### 5.4 오류 처리

Sealed 클래스가 모든 API 결과를 래핑합니다:

```kotlin
// core/network/ApiResult.kt
sealed class ApiResult<out T> {
    data object Loading : ApiResult<Nothing>()
    data class Success<T>(val data: T) : ApiResult<T>()
    data class Error(val message: String, val code: Int? = null) : ApiResult<Nothing>()
}

// core/network/SafeApiCall.kt
suspend fun <T> safeApiCall(apiCall: suspend () -> T): ApiResult<T> {
    return try {
        ApiResult.Success(apiCall())
    } catch (e: HttpException) {
        val errorBody = e.response()?.errorBody()?.string()
        val message = try {
            Json.decodeFromString<ApiError>(errorBody ?: "").message
        } catch (_: Exception) {
            "서버 오류 (${e.code()})"
        }
        ApiResult.Error(message, e.code())
    } catch (e: IOException) {
        ApiResult.Error("네트워크 오류. 연결을 확인해 주세요.")
    } catch (e: Exception) {
        ApiResult.Error(e.message ?: "예상치 못한 오류")
    }
}
```

---

## 6. WebSocket

### 6.1 WebSocket 클라이언트

OkHttp는 내장 WebSocket 구현을 제공합니다. Stoa 클라이언트는 라이프사이클 인식과 자동 재연결 기능으로 이를 래핑합니다.

```kotlin
// core/websocket/StoaWebSocketClient.kt
@Singleton
class StoaWebSocketClient @Inject constructor(
    private val okHttpClient: OkHttpClient,
    private val tokenManager: TokenManager
) {
    private var webSocket: WebSocket? = null
    private val _events = MutableSharedFlow<WebSocketEvent>(
        replay = 0,
        extraBufferCapacity = 64,
        onBufferOverflow = BufferOverflow.DROP_OLDEST
    )
    val events: SharedFlow<WebSocketEvent> = _events.asSharedFlow()

    private var reconnectAttempt = 0
    private val maxReconnectAttempts = 10
    private val scope = CoroutineScope(SupervisorJob() + Dispatchers.IO)
    private var reconnectJob: Job? = null

    fun connect() {
        val token = tokenManager.getAccessToken() ?: return
        val request = Request.Builder()
            .url("${BuildConfig.WS_BASE_URL}/ws?token=$token")
            .build()

        webSocket = okHttpClient.newWebSocket(request, object : WebSocketListener() {

            override fun onOpen(webSocket: WebSocket, response: Response) {
                reconnectAttempt = 0
                scope.launch { _events.emit(WebSocketEvent.Connected) }
            }

            override fun onMessage(webSocket: WebSocket, text: String) {
                scope.launch {
                    val event = parseMessage(text)
                    _events.emit(event)
                }
            }

            override fun onFailure(webSocket: WebSocket, t: Throwable, response: Response?) {
                scope.launch {
                    _events.emit(WebSocketEvent.Error(t.message ?: "연결 실패"))
                    scheduleReconnect()
                }
            }

            override fun onClosed(webSocket: WebSocket, code: Int, reason: String) {
                scope.launch {
                    _events.emit(WebSocketEvent.Disconnected(code, reason))
                    if (code != 1000) scheduleReconnect()
                }
            }
        })
    }

    fun subscribe(symbols: List<String>) {
        val message = Json.encodeToString(
            SubscribeMessage(action = "subscribe", symbols = symbols)
        )
        webSocket?.send(message)
    }

    fun unsubscribe(symbols: List<String>) {
        val message = Json.encodeToString(
            SubscribeMessage(action = "unsubscribe", symbols = symbols)
        )
        webSocket?.send(message)
    }

    fun disconnect() {
        reconnectJob?.cancel()
        webSocket?.close(1000, "사용자 연결 해제")
        webSocket = null
    }

    private fun scheduleReconnect() {
        if (reconnectAttempt >= maxReconnectAttempts) {
            scope.launch { _events.emit(WebSocketEvent.ReconnectFailed) }
            return
        }
        reconnectJob = scope.launch {
            val delayMs = calculateBackoff(reconnectAttempt)
            delay(delayMs)
            reconnectAttempt++
            connect()
        }
    }

    private fun calculateBackoff(attempt: Int): Long {
        // 지수 백오프: 1초, 2초, 4초, 8초, ... 30초 상한, 지터 포함
        val base = min(1000L * (1L shl attempt), 30_000L)
        val jitter = (0..base / 4).random()
        return base + jitter
    }
}
```

### 6.2 WebSocket 이벤트

```kotlin
// core/websocket/WebSocketEvent.kt
sealed class WebSocketEvent {
    data object Connected : WebSocketEvent()
    data class Disconnected(val code: Int, val reason: String) : WebSocketEvent()
    data class Error(val message: String) : WebSocketEvent()
    data object ReconnectFailed : WebSocketEvent()
    data class QuoteUpdate(val symbol: String, val price: Double, val change: Double) : WebSocketEvent()
    data class TradeUpdate(val symbol: String, val price: Double, val volume: Long) : WebSocketEvent()
    data class AlertTriggered(val alertId: String, val symbol: String, val message: String) : WebSocketEvent()
}
```

### 6.3 라이프사이클 통합

WebSocket 클라이언트는 `ProcessLifecycleOwner` 옵저버를 사용하여 앱의 라이프사이클에 따라 연결 및 해제됩니다:

```kotlin
@Singleton
class WebSocketLifecycleObserver @Inject constructor(
    private val webSocketClient: StoaWebSocketClient
) : DefaultLifecycleObserver {

    override fun onStart(owner: LifecycleOwner) {
        webSocketClient.connect()
    }

    override fun onStop(owner: LifecycleOwner) {
        webSocketClient.disconnect()
    }
}
```

---

## 7. 로컬 저장소

### 7.1 Room 데이터베이스

```kotlin
// data/local/StoaDatabase.kt
@Database(
    entities = [
        WatchlistEntity::class,
        PortfolioEntity::class,
        CachedQuoteEntity::class,
        NewsEntity::class,
        AlertEntity::class
    ],
    version = 3,
    exportSchema = true
)
@TypeConverters(Converters::class)
abstract class StoaDatabase : RoomDatabase() {
    abstract fun watchlistDao(): WatchlistDao
    abstract fun portfolioDao(): PortfolioDao
    abstract fun cachedQuoteDao(): CachedQuoteDao
    abstract fun newsDao(): NewsDao
    abstract fun alertDao(): AlertDao
}
```

### 7.2 엔티티 예시

```kotlin
// data/local/entity/CachedQuoteEntity.kt
@Entity(tableName = "cached_quotes")
data class CachedQuoteEntity(
    @PrimaryKey val symbol: String,
    val price: Double,
    val change: Double,
    val changePercent: Double,
    val volume: Long,
    val marketCap: Long,
    val updatedAt: Long,     // 에포크 밀리초
    val cachedAt: Long       // 캐시된 시점
) {
    fun toDomain(): Quote = Quote(
        symbol = symbol,
        price = price,
        change = change,
        changePercent = changePercent,
        volume = volume,
        marketCap = marketCap,
        updatedAt = Instant.fromEpochMilliseconds(updatedAt)
    )
}
```

### 7.3 DAO 예시

```kotlin
// data/local/dao/CachedQuoteDao.kt
@Dao
interface CachedQuoteDao {

    @Query("SELECT * FROM cached_quotes WHERE symbol = :symbol")
    suspend fun getQuote(symbol: String): CachedQuoteEntity?

    @Query("SELECT * FROM cached_quotes WHERE symbol IN (:symbols)")
    fun observeQuotes(symbols: List<String>): Flow<List<CachedQuoteEntity>>

    @Upsert
    suspend fun upsert(quote: CachedQuoteEntity)

    @Upsert
    suspend fun upsertAll(quotes: List<CachedQuoteEntity>)

    @Query("DELETE FROM cached_quotes WHERE cachedAt < :threshold")
    suspend fun deleteStaleQuotes(threshold: Long)
}
```

### 7.4 데이터 동기화 전략

Stoa는 다음 동기화 전략을 가진 **오프라인 우선** 접근 방식을 사용합니다:

| 데이터 유형 | 캐시 기간 | 동기화 트리거 |
|------------|----------|-------------|
| 호가 | 5분 | 화면 포커스, WebSocket 업데이트, 당겨서 새로고침 |
| 워치리스트 | 무제한 | 사용자 편집, 앱 실행 |
| 포트폴리오 | 무제한 | 사용자 편집, 앱 실행 |
| 뉴스 | 30분 | 화면 포커스, 당겨서 새로고침 |
| 알림 | 무제한 | 사용자 편집, FCM 푸시 |

**동기화 흐름:**
1. Room에서 캐시된 데이터를 즉시 로드하여 표시.
2. 캐시가 만료된 경우 (기간 임계값 초과), 백그라운드에서 API로부터 최신 데이터 가져오기.
3. 가져오기 성공 시, Room 업데이트하고 `Flow`를 통해 새 데이터 발행.
4. 네트워크가 불가한 경우, 캐시된 데이터를 계속 표시하고 미묘한 오프라인 배너 표시.
5. 연결이 복구되면, 모든 만료된 데이터에 대해 백그라운드 동기화 트리거.

---

## 8. 푸시 알림

### 8.1 FCM 설정

```kotlin
// core/fcm/StoaFirebaseMessagingService.kt
@AndroidEntryPoint
class StoaFirebaseMessagingService : FirebaseMessagingService() {

    @Inject lateinit var tokenManager: TokenManager
    @Inject lateinit var alertRepository: AlertRepository

    override fun onNewToken(token: String) {
        // 새 FCM 토큰을 백엔드에 전송
        CoroutineScope(Dispatchers.IO).launch {
            try {
                tokenManager.registerFcmToken(token)
            } catch (e: Exception) {
                // 로컬에 저장하고 나중에 재시도
                tokenManager.savePendingFcmToken(token)
            }
        }
    }

    override fun onMessageReceived(message: RemoteMessage) {
        val data = message.data
        when (data["type"]) {
            "price_alert" -> handlePriceAlert(data)
            "news_alert" -> handleNewsAlert(data)
            "portfolio_update" -> handlePortfolioUpdate(data)
            "ai_insight" -> handleAiInsight(data)
            else -> handleGenericNotification(message.notification)
        }
    }

    private fun handlePriceAlert(data: Map<String, String>) {
        val symbol = data["symbol"] ?: return
        val price = data["price"] ?: return
        val condition = data["condition"] ?: return

        showNotification(
            channelId = CHANNEL_PRICE_ALERTS,
            title = "$symbol 가격 알림",
            body = "가격 $condition $price",
            deepLink = "stoa://stock/$symbol"
        )
    }
}
```

### 8.2 알림 채널

```kotlin
// core/fcm/NotificationChannelManager.kt
object NotificationChannelManager {

    const val CHANNEL_PRICE_ALERTS = "price_alerts"
    const val CHANNEL_NEWS = "news_alerts"
    const val CHANNEL_PORTFOLIO = "portfolio_updates"
    const val CHANNEL_AI_INSIGHTS = "ai_insights"

    fun createChannels(context: Context) {
        val channels = listOf(
            NotificationChannel(
                CHANNEL_PRICE_ALERTS,
                "가격 알림",
                NotificationManager.IMPORTANCE_HIGH
            ).apply {
                description = "주가가 목표에 도달했을 때 알림"
                enableVibration(true)
            },
            NotificationChannel(
                CHANNEL_NEWS,
                "뉴스 알림",
                NotificationManager.IMPORTANCE_DEFAULT
            ).apply {
                description = "워치리스트 종목의 속보"
            },
            NotificationChannel(
                CHANNEL_PORTFOLIO,
                "포트폴리오 업데이트",
                NotificationManager.IMPORTANCE_LOW
            ).apply {
                description = "일일 포트폴리오 성과 요약"
            },
            NotificationChannel(
                CHANNEL_AI_INSIGHTS,
                "AI 인사이트",
                NotificationManager.IMPORTANCE_DEFAULT
            ).apply {
                description = "AI 생성 주식 분석 및 추천"
            }
        )

        val manager = context.getSystemService(NotificationManager::class.java)
        channels.forEach { manager.createNotificationChannel(it) }
    }
}
```

### 8.3 딥 링킹

알림은 관련 화면으로 직접 이동하는 딥 링크를 포함합니다:

| 딥 링크 패턴 | 대상 화면 |
|-------------|---------|
| `stoa://stock/{symbol}` | 주식 상세 |
| `stoa://portfolio` | 포트폴리오 |
| `stoa://alerts` | 알림 목록 |
| `stoa://news/{articleId}` | 뉴스 기사 |

딥 링크는 `MainActivity`에서 Compose Navigation 라이브러리의 `navDeepLink` DSL을 통해 처리됩니다.

---

## 9. 구독 (Google Play Billing)

### 9.1 구독 티어

| 티어 | 가격 | 기능 |
|------|------|------|
| Free | $0 | 워치리스트 5개 종목, 지연 호가, 기본 뉴스 |
| Plus | $9.99/월 | 무제한 워치리스트, 실시간 호가, AI 분석, 옵션 체인 |
| Pro | $29.99/월 | Plus 전부 + 포트폴리오 트래킹, 고급 알림, 우선 지원 |

### 9.2 Billing 클라이언트 통합

```kotlin
// core/billing/BillingManager.kt
@Singleton
class BillingManager @Inject constructor(
    @ApplicationContext private val context: Context,
    private val authRepository: AuthRepository
) {
    private var billingClient: BillingClient? = null

    private val _subscriptionState = MutableStateFlow<SubscriptionState>(SubscriptionState.Loading)
    val subscriptionState: StateFlow<SubscriptionState> = _subscriptionState.asStateFlow()

    fun initialize() {
        billingClient = BillingClient.newBuilder(context)
            .setListener(purchasesUpdatedListener)
            .enablePendingPurchases(
                PendingPurchasesParams.newBuilder()
                    .enableOneTimeProducts()
                    .enablePrepaidPlans()
                    .build()
            )
            .build()

        billingClient?.startConnection(object : BillingClientStateListener {
            override fun onBillingSetupFinished(billingResult: BillingResult) {
                if (billingResult.responseCode == BillingClient.BillingResponseCode.OK) {
                    querySubscriptions()
                }
            }

            override fun onBillingServiceDisconnected() {
                // 백오프로 연결 재시도
            }
        })
    }

    private val purchasesUpdatedListener = PurchasesUpdatedListener { billingResult, purchases ->
        when (billingResult.responseCode) {
            BillingClient.BillingResponseCode.OK -> {
                purchases?.forEach { purchase ->
                    handlePurchase(purchase)
                }
            }
            BillingClient.BillingResponseCode.USER_CANCELED -> {
                // 사용자 취소 -- 별도 조치 불필요
            }
            else -> {
                // 오류 처리
            }
        }
    }

    private fun handlePurchase(purchase: Purchase) {
        if (purchase.purchaseState == Purchase.PurchaseState.PURCHASED) {
            // 백엔드에서 검증
            CoroutineScope(Dispatchers.IO).launch {
                val verified = authRepository.verifyPurchase(
                    purchaseToken = purchase.purchaseToken,
                    productId = purchase.products.first()
                )
                if (verified) {
                    acknowledgePurchase(purchase)
                }
            }
        }
    }

    private fun acknowledgePurchase(purchase: Purchase) {
        if (!purchase.isAcknowledged) {
            val params = AcknowledgePurchaseParams.newBuilder()
                .setPurchaseToken(purchase.purchaseToken)
                .build()
            billingClient?.acknowledgePurchase(params) { /* 결과 처리 */ }
        }
    }

    suspend fun launchSubscriptionFlow(
        activity: Activity,
        productId: String
    ): BillingResult {
        val productList = listOf(
            QueryProductDetailsParams.Product.newBuilder()
                .setProductId(productId)
                .setProductType(BillingClient.ProductType.SUBS)
                .build()
        )
        val params = QueryProductDetailsParams.newBuilder()
            .setProductList(productList)
            .build()

        val (billingResult, productDetailsList) = billingClient!!.queryProductDetails(params)

        val productDetails = productDetailsList?.firstOrNull() ?: return billingResult
        val offerToken = productDetails.subscriptionOfferDetails?.firstOrNull()?.offerToken
            ?: return billingResult

        val flowParams = BillingFlowParams.newBuilder()
            .setProductDetailsParamsList(
                listOf(
                    BillingFlowParams.ProductDetailsParams.newBuilder()
                        .setProductDetails(productDetails)
                        .setOfferToken(offerToken)
                        .build()
                )
            )
            .build()

        return billingClient!!.launchBillingFlow(activity, flowParams)
    }
}
```

### 9.3 구독 검증 흐름

```
사용자가 구독 탭
        |
        v
Google Play Billing UI
        |
        v
PurchasesUpdatedListener가 Purchase 수신
        |
        v
purchaseToken을 Stoa 백엔드에 전송 (POST /v1/subscriptions/verify)
        |
        v
백엔드가 Google Play Developer API로 검증
        |
        v
백엔드가 데이터베이스의 사용자 구독 티어 업데이트
        |
        v
앱이 업데이트된 구독 상태 수신
        |
        v
Google Play에 구매 확인(Acknowledge)
```

---

## 10. 디자인 시스템

### 10.1 Material 3 테마

Stoa는 금융 데이터 가독성에 최적화된 커스텀 색상 체계를 가진 Material 3 (Material You)를 사용합니다.

```kotlin
// ui/theme/Color.kt
// 라이트 테마 색상
val StoaGreen = Color(0xFF00C853)            // 양수/수익
val StoaRed = Color(0xFFFF1744)              // 음수/손실
val StoaPrimary = Color(0xFF1A73E8)          // 브랜드 블루
val StoaPrimaryDark = Color(0xFF0D47A1)
val StoaSurface = Color(0xFFFFFFFF)
val StoaBackground = Color(0xFFF5F5F5)
val StoaOnSurface = Color(0xFF1C1B1F)

// 다크 테마 색상
val StoaGreenDark = Color(0xFF69F0AE)
val StoaRedDark = Color(0xFFFF8A80)
val StoaPrimaryNight = Color(0xFF82B1FF)
val StoaSurfaceDark = Color(0xFF1E1E2E)
val StoaBackgroundDark = Color(0xFF121212)
val StoaOnSurfaceDark = Color(0xFFE6E1E5)

// ui/theme/Theme.kt
private val LightColorScheme = lightColorScheme(
    primary = StoaPrimary,
    onPrimary = Color.White,
    surface = StoaSurface,
    background = StoaBackground,
    onSurface = StoaOnSurface,
    error = StoaRed
)

private val DarkColorScheme = darkColorScheme(
    primary = StoaPrimaryNight,
    onPrimary = Color.Black,
    surface = StoaSurfaceDark,
    background = StoaBackgroundDark,
    onSurface = StoaOnSurfaceDark,
    error = StoaRedDark
)

@Composable
fun StoaTheme(
    darkTheme: Boolean = isSystemInDarkTheme(),
    dynamicColor: Boolean = false,   // 브랜드 일관성을 위해 다이나믹 컬러 비활성화
    content: @Composable () -> Unit
) {
    val colorScheme = when {
        dynamicColor && Build.VERSION.SDK_INT >= Build.VERSION_CODES.S -> {
            val context = LocalContext.current
            if (darkTheme) dynamicDarkColorScheme(context) else dynamicLightColorScheme(context)
        }
        darkTheme -> DarkColorScheme
        else -> LightColorScheme
    }

    MaterialTheme(
        colorScheme = colorScheme,
        typography = StoaTypography,
        shapes = StoaShapes,
        content = content
    )
}
```

### 10.2 타이포그래피

```kotlin
// ui/theme/Type.kt
val StoaTypography = Typography(
    displayLarge = TextStyle(
        fontFamily = FontFamily(Font(R.font.inter_bold)),
        fontWeight = FontWeight.Bold,
        fontSize = 57.sp,
        lineHeight = 64.sp
    ),
    headlineLarge = TextStyle(
        fontFamily = FontFamily(Font(R.font.inter_semibold)),
        fontWeight = FontWeight.SemiBold,
        fontSize = 32.sp,
        lineHeight = 40.sp
    ),
    titleLarge = TextStyle(
        fontFamily = FontFamily(Font(R.font.inter_semibold)),
        fontWeight = FontWeight.SemiBold,
        fontSize = 22.sp,
        lineHeight = 28.sp
    ),
    bodyLarge = TextStyle(
        fontFamily = FontFamily(Font(R.font.inter_regular)),
        fontWeight = FontWeight.Normal,
        fontSize = 16.sp,
        lineHeight = 24.sp
    ),
    bodyMedium = TextStyle(
        fontFamily = FontFamily(Font(R.font.inter_regular)),
        fontWeight = FontWeight.Normal,
        fontSize = 14.sp,
        lineHeight = 20.sp
    ),
    labelLarge = TextStyle(
        fontFamily = FontFamily(Font(R.font.inter_medium)),
        fontWeight = FontWeight.Medium,
        fontSize = 14.sp,
        lineHeight = 20.sp
    ),
    // 가격/숫자용 고정폭 폰트
    labelMedium = TextStyle(
        fontFamily = FontFamily(Font(R.font.jetbrains_mono_medium)),
        fontWeight = FontWeight.Medium,
        fontSize = 12.sp,
        lineHeight = 16.sp
    )
)
```

### 10.3 컴포넌트 라이브러리

Stoa는 디자인 일관성을 강제하는 재사용 가능한 Compose 컴포넌트 세트를 제공합니다:

| 컴포넌트 | 용도 |
|---------|------|
| `StoaButton` | 로딩 상태가 있는 Primary, secondary, text 버튼 변형 |
| `StoaCard` | 일관된 패딩, 코너 반경, 그림자를 가진 Elevated 카드 |
| `StoaTextField` | 유효성 검사 상태, 오류 메시지, 라벨이 있는 텍스트 입력 |
| `StoaTopBar` | 뒤로가기 내비게이션, 타이틀, 선택적 액션이 있는 앱 바 |
| `LoadingIndicator` | 선택적 메시지가 있는 브랜드 로딩 스피너 |
| `ErrorState` | 재시도 버튼과 일러스트레이션이 있는 전체 화면 오류 |
| `PriceChangeText` | 화살표 표시와 함께 녹색(양수) 또는 적색(음수)으로 표시되는 가격 텍스트 |
| `SparklineChart` | 워치리스트 행을 위한 손익에 따라 색상이 지정된 미니어처 Vico 라인 차트 |

```kotlin
// ui/components/PriceChangeText.kt
@Composable
fun PriceChangeText(
    change: Double,
    changePercent: Double,
    modifier: Modifier = Modifier,
    style: TextStyle = MaterialTheme.typography.bodyMedium
) {
    val isPositive = change >= 0
    val color = if (isPositive) StoaGreen else StoaRed
    val arrow = if (isPositive) "+" else ""
    val formattedChange = "$arrow%.2f".format(change)
    val formattedPercent = "$arrow%.2f%%".format(changePercent)

    Text(
        text = "$formattedChange ($formattedPercent)",
        color = color,
        style = style.copy(fontFamily = FontFamily(Font(R.font.jetbrains_mono_medium))),
        modifier = modifier
    )
}
```

### 10.4 다크/라이트 테마 지원

- 테마 설정은 System, Light, Dark 옵션으로 `DataStore<Preferences>`에 저장됩니다.
- `StoaTheme` composable이 이 설정을 읽고 해당 색상 체계를 적용합니다.
- 모든 커스텀 컴포넌트는 하드코딩된 색상이 아닌 `MaterialTheme.colorScheme` 토큰을 참조합니다.
- 차트 색상도 테마 토큰을 Vico/TradingView 차트 구성에 매핑하는 `ChartColorProvider`를 통해 테마를 인식합니다.

---

## 부록: Gradle Version Catalog

```toml
# gradle/libs.versions.toml
[versions]
kotlin = "2.3.0"
compose-bom = "2026.01.00"
hilt = "2.54"
room = "2.7.0"
retrofit = "2.11.0"
okhttp = "4.12.0"
coroutines = "1.10.0"
lifecycle = "2.9.0"
navigation = "2.9.0"
vico = "2.1.0"
billing = "7.1.0"
firebase-bom = "33.8.0"

[libraries]
compose-bom = { group = "androidx.compose", name = "compose-bom", version.ref = "compose-bom" }
compose-ui = { group = "androidx.compose.ui", name = "ui" }
compose-material3 = { group = "androidx.compose.material3", name = "material3" }
compose-tooling = { group = "androidx.compose.ui", name = "ui-tooling" }
hilt-android = { group = "com.google.dagger", name = "hilt-android", version.ref = "hilt" }
hilt-compiler = { group = "com.google.dagger", name = "hilt-compiler", version.ref = "hilt" }
hilt-navigation-compose = { group = "androidx.hilt", name = "hilt-navigation-compose", version = "1.2.0" }
room-runtime = { group = "androidx.room", name = "room-runtime", version.ref = "room" }
room-compiler = { group = "androidx.room", name = "room-compiler", version.ref = "room" }
room-ktx = { group = "androidx.room", name = "room-ktx", version.ref = "room" }
retrofit = { group = "com.squareup.retrofit2", name = "retrofit", version.ref = "retrofit" }
okhttp = { group = "com.squareup.okhttp3", name = "okhttp", version.ref = "okhttp" }
okhttp-logging = { group = "com.squareup.okhttp3", name = "logging-interceptor", version.ref = "okhttp" }
kotlinx-serialization = { group = "org.jetbrains.kotlinx", name = "kotlinx-serialization-json", version = "1.8.0" }
retrofit-serialization = { group = "com.squareup.retrofit2", name = "converter-kotlinx-serialization", version.ref = "retrofit" }
coroutines-android = { group = "org.jetbrains.kotlinx", name = "kotlinx-coroutines-android", version.ref = "coroutines" }
lifecycle-viewmodel-compose = { group = "androidx.lifecycle", name = "lifecycle-viewmodel-compose", version.ref = "lifecycle" }
lifecycle-runtime-compose = { group = "androidx.lifecycle", name = "lifecycle-runtime-compose", version.ref = "lifecycle" }
navigation-compose = { group = "androidx.navigation", name = "navigation-compose", version.ref = "navigation" }
vico-compose = { group = "com.patrykandpatrick.vico", name = "compose-m3", version.ref = "vico" }
billing = { group = "com.android.billingclient", name = "billing-ktx", version.ref = "billing" }
firebase-bom = { group = "com.google.firebase", name = "firebase-bom", version.ref = "firebase-bom" }
firebase-messaging = { group = "com.google.firebase", name = "firebase-messaging-ktx" }
firebase-analytics = { group = "com.google.firebase", name = "firebase-analytics-ktx" }

[plugins]
android-application = { id = "com.android.application", version = "8.8.0" }
kotlin-android = { id = "org.jetbrains.kotlin.android", version.ref = "kotlin" }
kotlin-compose = { id = "org.jetbrains.kotlin.plugin.compose", version.ref = "kotlin" }
kotlin-serialization = { id = "org.jetbrains.kotlin.plugin.serialization", version.ref = "kotlin" }
hilt = { id = "com.google.dagger.hilt.android", version.ref = "hilt" }
ksp = { id = "com.google.devtools.ksp", version = "2.3.0-1.0.30" }
google-services = { id = "com.google.gms.google-services", version = "4.4.2" }
```

---

*Android 아키텍처 문서 끝*
