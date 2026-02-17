# Stoa -- Android Architecture (stoa-android)

> Comprehensive architecture documentation for the Stoa AI Stock Analysis Platform Android client.

---

## Table of Contents

1. [Tech Stack](#1-tech-stack)
2. [Project Structure](#2-project-structure)
3. [Clean Architecture Layers](#3-clean-architecture-layers)
4. [Hilt Dependency Injection Setup](#4-hilt-dependency-injection-setup)
5. [Networking](#5-networking)
6. [WebSocket](#6-websocket)
7. [Local Storage](#7-local-storage)
8. [Push Notifications](#8-push-notifications)
9. [Subscription (Google Play Billing)](#9-subscription-google-play-billing)
10. [Design System](#10-design-system)

---

## 1. Tech Stack

| Component | Technology | Version |
|-----------|-----------|---------|
| Language | Kotlin | 2.3 |
| UI | Jetpack Compose | BOM 2026.01 |
| Architecture | MVVM + Clean Architecture | - |
| DI | Hilt (Dagger) | 2.54 |
| Charts | Vico + TradingView WebView | - |
| Networking | Retrofit + OkHttp | - |
| WebSocket | OkHttp WebSocket | - |
| Local DB | Room | 2.7 |
| Push | Firebase Cloud Messaging | - |
| Auth | Google Sign-In, Credential Manager | - |
| Payments | Google Play Billing 7 (subscriptions) | - |
| Build | Gradle KTS + Version Catalogs | - |

### Why These Choices

- **Kotlin 2.3**: Full coroutine support, K2 compiler for faster builds, and first-class language for Android.
- **Jetpack Compose BOM 2026.01**: Declarative UI, less boilerplate than XML, and aligned with Google's modern Android direction.
- **Hilt 2.54**: Simplifies Dagger-based DI with compile-time safety, Android lifecycle awareness, and first-party Jetpack integration.
- **Vico + TradingView WebView**: Vico provides native Compose charting for simple sparklines and summaries; TradingView WebView delivers the full-featured interactive candlestick experience traders expect.
- **Room 2.7**: Type-safe SQL, coroutine/Flow support, compile-time query verification, and seamless offline caching.
- **Google Play Billing 7**: Required library for in-app subscriptions on Android, with PurchasesUpdatedListener for real-time purchase state.

---

## 2. Project Structure

The project follows Clean Architecture with a strict separation into `data`, `domain`, and `presentation` layers.

```
stoa-android/
├── app/
│   ├── src/
│   │   ├── main/
│   │   │   ├── java/ai/stoa/android/
│   │   │   │   ├── StoaApplication.kt          # @HiltAndroidApp entry point
│   │   │   │   ├── MainActivity.kt              # Single Activity, Compose host
│   │   │   │   │
│   │   │   │   ├── di/                          # Hilt modules
│   │   │   │   │   ├── NetworkModule.kt         # Retrofit, OkHttp, interceptors
│   │   │   │   │   ├── DatabaseModule.kt        # Room database, DAOs
│   │   │   │   │   ├── RepositoryModule.kt      # Repository bindings
│   │   │   │   │   ├── WebSocketModule.kt       # WebSocket client provider
│   │   │   │   │   ├── BillingModule.kt         # Play Billing client
│   │   │   │   │   └── FirebaseModule.kt        # FCM, Analytics
│   │   │   │   │
│   │   │   │   ├── data/
│   │   │   │   │   ├── remote/                  # Retrofit services, DTOs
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
│   │   │   │   │   ├── local/                   # Room DAOs, entities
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
│   │   │   │   │   └── repository/              # Repository implementations
│   │   │   │   │       ├── StockRepositoryImpl.kt
│   │   │   │   │       ├── PortfolioRepositoryImpl.kt
│   │   │   │   │       ├── NewsRepositoryImpl.kt
│   │   │   │   │       ├── AlertRepositoryImpl.kt
│   │   │   │   │       ├── OptionsRepositoryImpl.kt
│   │   │   │   │       └── AuthRepositoryImpl.kt
│   │   │   │   │
│   │   │   │   ├── domain/
│   │   │   │   │   ├── model/                   # Domain models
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
│   │   │   │   │   ├── repository/              # Repository interfaces
│   │   │   │   │   │   ├── StockRepository.kt
│   │   │   │   │   │   ├── PortfolioRepository.kt
│   │   │   │   │   │   ├── NewsRepository.kt
│   │   │   │   │   │   ├── AlertRepository.kt
│   │   │   │   │   │   ├── OptionsRepository.kt
│   │   │   │   │   │   └── AuthRepository.kt
│   │   │   │   │   │
│   │   │   │   │   └── usecase/                 # Business logic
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
│   │   │   │   │   │   ├── Screen.kt           # Sealed class of routes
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
│   │   │   │   │   │   ├── NetworkMonitor.kt       # ConnectivityManager observer
│   │   │   │   │   │   ├── ApiResult.kt            # Sealed Result wrapper
│   │   │   │   │   │   └── SafeApiCall.kt          # Coroutine-safe API call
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
│   │   ├── test/                                # Unit tests
│   │   │   └── java/ai/stoa/android/
│   │   │       ├── domain/usecase/
│   │   │       ├── data/repository/
│   │   │       └── presentation/
│   │   │
│   │   └── androidTest/                         # Instrumented tests
│   │       └── java/ai/stoa/android/
│   │           ├── data/local/
│   │           └── presentation/
│   │
│   ├── build.gradle.kts
│   └── proguard-rules.pro
│
├── gradle/
│   └── libs.versions.toml                       # Version Catalog
├── build.gradle.kts                             # Root build file
├── settings.gradle.kts
└── gradle.properties
```

---

## 3. Clean Architecture Layers

Stoa Android follows strict Clean Architecture with three distinct layers. The dependency rule is enforced at the package level: outer layers depend on inner layers, never the reverse.

```
┌─────────────────────────────────────────────────┐
│               Presentation Layer                │
│         (ViewModels, Screens, UI State)         │
│                                                 │
│   ┌─────────────────────────────────────────┐   │
│   │             Domain Layer                │   │
│   │    (Use Cases, Models, Repo Interfaces) │   │
│   │                                         │   │
│   │   ┌─────────────────────────────────┐   │   │
│   │   │          Data Layer             │   │   │
│   │   │   (Repo Impls, APIs, Room)      │   │   │
│   │   └─────────────────────────────────┘   │   │
│   └─────────────────────────────────────────┘   │
└─────────────────────────────────────────────────┘
```

### 3.1 Data Layer

The data layer is responsible for all data operations. It knows about remote APIs, local databases, and data transformation.

**Responsibilities:**
- Retrofit service definitions and DTO (Data Transfer Object) classes
- Room database entities, DAOs, and type converters
- Repository implementations that coordinate remote and local data sources
- Mapping functions: DTO -> Domain Model, Entity -> Domain Model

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

        // Emit cached data first
        cachedQuoteDao.getQuote(symbol)?.let { cached ->
            emit(ApiResult.Success(cached.toDomain()))
        }

        // Fetch fresh data if online
        if (networkMonitor.isOnline()) {
            try {
                val dto = stockApi.getQuote(symbol)
                val domain = dto.toDomain()
                cachedQuoteDao.upsert(domain.toEntity())
                emit(ApiResult.Success(domain))
            } catch (e: Exception) {
                emit(ApiResult.Error(e.message ?: "Unknown error"))
            }
        }
    }
}
```

### 3.2 Domain Layer

The domain layer is the innermost layer. It has zero Android dependencies and contains pure Kotlin business logic.

**Responsibilities:**
- Domain model definitions (plain data classes)
- Repository interfaces (contracts that the data layer implements)
- Use cases that encapsulate single units of business logic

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

### 3.3 Presentation Layer

The presentation layer contains all UI logic. ViewModels consume use cases and expose UI state as `StateFlow`. Compose screens observe this state and render accordingly.

**Responsibilities:**
- ViewModels that hold and manage UI state
- UI state data classes (sealed interfaces for screen states)
- Compose screen functions
- Navigation graph
- UI event handling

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
                // Combine results into UI state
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

### Dependency Rule Summary

```
Presentation  -->  Domain  <--  Data
  (knows)         (knows       (knows)
                   nothing)
```

- **Domain** depends on nothing. It defines interfaces.
- **Data** depends on Domain. It implements the interfaces.
- **Presentation** depends on Domain. It calls use cases and reads domain models.
- **Data** and **Presentation** never know about each other.
- Hilt wires the concrete implementations to the interfaces at compile time.

---

## 4. Hilt Dependency Injection Setup

### 4.1 Application Entry Point

```kotlin
// StoaApplication.kt
@HiltAndroidApp
class StoaApplication : Application() {
    override fun onCreate() {
        super.onCreate()
        // Initialize Firebase, logging, etc.
    }
}
```

### 4.2 Network Module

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

### 4.3 Database Module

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

### 4.4 Repository Module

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

### 4.5 ViewModel Injection

ViewModels are automatically injectable using the `@HiltViewModel` annotation:

```kotlin
@HiltViewModel
class DashboardViewModel @Inject constructor(
    private val getStockQuoteUseCase: GetStockQuoteUseCase,
    private val getPortfolioUseCase: GetPortfolioUseCase
) : ViewModel() { /* ... */ }
```

In Compose, ViewModels are accessed via `hiltViewModel()`:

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

## 5. Networking

### 5.1 Retrofit Service Pattern

All API endpoints return `suspend` functions that produce either a raw DTO or a `Response<T>` when HTTP status code inspection is needed.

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

### 5.2 Auth Interceptor

Attaches the bearer token to every outgoing request:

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

### 5.3 Token Refresh Authenticator

Handles 401 responses by refreshing the access token:

```kotlin
class TokenRefreshAuthenticator @Inject constructor(
    private val tokenManager: TokenManager,
    private val authApi: Lazy<AuthApi>   // Lazy to avoid circular dependency
) : Authenticator {

    private val mutex = Mutex()

    override fun authenticate(route: Route?, response: Response): Request? {
        // Avoid infinite refresh loops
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
                    null  // Return null to signal auth failure
                }
            }
        }
    }
}
```

### 5.4 Error Handling

A sealed class wraps all API results:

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
            "Server error (${e.code()})"
        }
        ApiResult.Error(message, e.code())
    } catch (e: IOException) {
        ApiResult.Error("Network error. Check your connection.")
    } catch (e: Exception) {
        ApiResult.Error(e.message ?: "Unexpected error")
    }
}
```

---

## 6. WebSocket

### 6.1 WebSocket Client

OkHttp provides a built-in WebSocket implementation. The Stoa client wraps it with lifecycle awareness and automatic reconnection.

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
                    _events.emit(WebSocketEvent.Error(t.message ?: "Connection failed"))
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
        webSocket?.close(1000, "User disconnect")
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
        // Exponential backoff: 1s, 2s, 4s, 8s, ... capped at 30s, with jitter
        val base = min(1000L * (1L shl attempt), 30_000L)
        val jitter = (0..base / 4).random()
        return base + jitter
    }
}
```

### 6.2 WebSocket Events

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

### 6.3 Lifecycle Integration

The WebSocket client is connected and disconnected based on the app's lifecycle using a `ProcessLifecycleOwner` observer:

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

## 7. Local Storage

### 7.1 Room Database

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

### 7.2 Entity Example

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
    val updatedAt: Long,     // Epoch millis
    val cachedAt: Long       // When we cached it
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

### 7.3 DAO Example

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

### 7.4 Data Sync Strategy

Stoa uses an **offline-first** approach with the following sync strategy:

| Data Type | Cache Duration | Sync Trigger |
|-----------|---------------|-------------|
| Quotes | 5 minutes | Screen focus, WebSocket update, pull-to-refresh |
| Watchlist | Indefinite | User edit, app launch |
| Portfolio | Indefinite | User edit, app launch |
| News | 30 minutes | Screen focus, pull-to-refresh |
| Alerts | Indefinite | User edit, FCM push |

**Sync flow:**
1. Load cached data immediately from Room and display it.
2. If the cache is stale (beyond the duration threshold), fetch fresh data from the API in the background.
3. On successful fetch, update Room and emit the new data via `Flow`.
4. If the network is unavailable, continue showing cached data and display a subtle offline banner.
5. When connectivity resumes, trigger a background sync for all stale data.

---

## 8. Push Notifications

### 8.1 FCM Setup

```kotlin
// core/fcm/StoaFirebaseMessagingService.kt
@AndroidEntryPoint
class StoaFirebaseMessagingService : FirebaseMessagingService() {

    @Inject lateinit var tokenManager: TokenManager
    @Inject lateinit var alertRepository: AlertRepository

    override fun onNewToken(token: String) {
        // Send the new FCM token to the backend
        CoroutineScope(Dispatchers.IO).launch {
            try {
                tokenManager.registerFcmToken(token)
            } catch (e: Exception) {
                // Store locally and retry later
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
            title = "$symbol Price Alert",
            body = "Price $condition $price",
            deepLink = "stoa://stock/$symbol"
        )
    }
}
```

### 8.2 Notification Channels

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
                "Price Alerts",
                NotificationManager.IMPORTANCE_HIGH
            ).apply {
                description = "Alerts when stock prices hit your targets"
                enableVibration(true)
            },
            NotificationChannel(
                CHANNEL_NEWS,
                "News Alerts",
                NotificationManager.IMPORTANCE_DEFAULT
            ).apply {
                description = "Breaking news for your watchlist stocks"
            },
            NotificationChannel(
                CHANNEL_PORTFOLIO,
                "Portfolio Updates",
                NotificationManager.IMPORTANCE_LOW
            ).apply {
                description = "Daily portfolio performance summaries"
            },
            NotificationChannel(
                CHANNEL_AI_INSIGHTS,
                "AI Insights",
                NotificationManager.IMPORTANCE_DEFAULT
            ).apply {
                description = "AI-generated stock analysis and recommendations"
            }
        )

        val manager = context.getSystemService(NotificationManager::class.java)
        channels.forEach { manager.createNotificationChannel(it) }
    }
}
```

### 8.3 Deep Linking

Notifications carry deep links that navigate directly to the relevant screen:

| Deep Link Pattern | Target Screen |
|-------------------|---------------|
| `stoa://stock/{symbol}` | Stock Detail |
| `stoa://portfolio` | Portfolio |
| `stoa://alerts` | Alerts List |
| `stoa://news/{articleId}` | News Article |

Deep links are handled in `MainActivity` via the Compose Navigation library's `navDeepLink` DSL.

---

## 9. Subscription (Google Play Billing)

### 9.1 Subscription Tiers

| Tier | Price | Features |
|------|-------|----------|
| Free | $0 | 5 watchlist stocks, delayed quotes, basic news |
| Plus | $9.99/mo | Unlimited watchlist, real-time quotes, AI analysis, options chain |
| Pro | $29.99/mo | Everything in Plus + portfolio tracking, advanced alerts, priority support |

### 9.2 Billing Client Integration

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
                // Retry connection with backoff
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
                // User canceled -- no action needed
            }
            else -> {
                // Handle error
            }
        }
    }

    private fun handlePurchase(purchase: Purchase) {
        if (purchase.purchaseState == Purchase.PurchaseState.PURCHASED) {
            // Verify on backend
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
            billingClient?.acknowledgePurchase(params) { /* handle result */ }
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

### 9.3 Subscription Verification Flow

```
User taps Subscribe
        |
        v
Google Play Billing UI
        |
        v
PurchasesUpdatedListener receives Purchase
        |
        v
Send purchaseToken to Stoa backend (POST /v1/subscriptions/verify)
        |
        v
Backend verifies with Google Play Developer API
        |
        v
Backend updates user subscription tier in database
        |
        v
App receives updated subscription state
        |
        v
Acknowledge purchase to Google Play
```

---

## 10. Design System

### 10.1 Material 3 Theme

Stoa uses Material 3 (Material You) with a custom color scheme optimized for financial data readability.

```kotlin
// ui/theme/Color.kt
// Light theme colors
val StoaGreen = Color(0xFF00C853)            // Positive/gain
val StoaRed = Color(0xFFFF1744)              // Negative/loss
val StoaPrimary = Color(0xFF1A73E8)          // Brand blue
val StoaPrimaryDark = Color(0xFF0D47A1)
val StoaSurface = Color(0xFFFFFFFF)
val StoaBackground = Color(0xFFF5F5F5)
val StoaOnSurface = Color(0xFF1C1B1F)

// Dark theme colors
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
    dynamicColor: Boolean = false,   // Opt out of dynamic color for brand consistency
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

### 10.2 Typography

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
    // Monospace for prices/numbers
    labelMedium = TextStyle(
        fontFamily = FontFamily(Font(R.font.jetbrains_mono_medium)),
        fontWeight = FontWeight.Medium,
        fontSize = 12.sp,
        lineHeight = 16.sp
    )
)
```

### 10.3 Component Library

Stoa provides a set of reusable Compose components that enforce design consistency:

| Component | Purpose |
|-----------|---------|
| `StoaButton` | Primary, secondary, and text button variants with loading state |
| `StoaCard` | Elevated card with consistent padding, corner radius, and shadow |
| `StoaTextField` | Text input with validation state, error message, and label |
| `StoaTopBar` | App bar with back navigation, title, and optional actions |
| `LoadingIndicator` | Branded loading spinner with optional message |
| `ErrorState` | Full-screen error with retry button and illustration |
| `PriceChangeText` | Price text that turns green (positive) or red (negative) with arrow indicator |
| `SparklineChart` | Miniature Vico line chart for watchlist rows, colored by gain/loss |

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

### 10.4 Dark/Light Theme Support

- Theme preference is stored in `DataStore<Preferences>` with options: System, Light, Dark.
- The `StoaTheme` composable reads this preference and applies the corresponding color scheme.
- All custom components reference `MaterialTheme.colorScheme` tokens, never hardcoded colors.
- Chart colors are also theme-aware through a `ChartColorProvider` that maps theme tokens to Vico/TradingView chart configurations.

---

## Appendix: Gradle Version Catalog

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
