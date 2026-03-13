---
name: error-handling
description: When handling errors, exceptions, or crashes. Use when the user says "error," "exception," "Result," "sealed class," "crash," "Crashlytics," "retry," "error handling," "CoroutineExceptionHandler," "try catch," "failure," "network error," "safeApiCall," or "exponential backoff."
metadata:
  version: 1.0.0
  platform: android-views
  category: error-handling
---

# Error Handling — Result Types, Coroutine Errors, Crash Reporting

Map exceptions to domain errors at the data layer boundary. ViewModels should never see HttpException or IOException — they work with sealed AppResult types that enable exhaustive when expressions and carry user-friendly messages.

## Sealed AppResult Type

```kotlin
sealed interface AppResult<out T> {
    data class Success<T>(val data: T) : AppResult<T>
    data class Error(val error: AppError) : AppResult<Nothing>

    val isSuccess get() = this is Success
    val isError get() = this is Error

    fun getOrNull(): T? = (this as? Success)?.data
    fun errorOrNull(): AppError? = (this as? Error)?.error

    fun <R> map(transform: (T) -> R): AppResult<R> = when (this) {
        is Success -> Success(transform(data))
        is Error -> this
    }

    suspend fun <R> flatMap(transform: suspend (T) -> AppResult<R>): AppResult<R> = when (this) {
        is Success -> transform(data)
        is Error -> this
    }

    fun onSuccess(action: (T) -> Unit): AppResult<T> {
        if (this is Success) action(data)
        return this
    }

    fun onError(action: (AppError) -> Unit): AppResult<T> {
        if (this is Error) action(error)
        return this
    }
}
```

## AppError Hierarchy

```kotlin
sealed interface AppError {
    val message: String

    sealed interface Network : AppError {
        data object NoConnection : Network { override val message = "No internet connection" }
        data object Timeout : Network { override val message = "Request timed out" }
        data class ServerError(val code: Int, override val message: String) : Network
        data class Unknown(override val message: String) : Network
    }

    sealed interface Data : AppError {
        data class NotFound(override val message: String = "Resource not found") : Data
        data class Validation(override val message: String) : Data
        data class Conflict(override val message: String) : Data
    }

    sealed interface Auth : AppError {
        data object Unauthorized : Auth { override val message = "Session expired" }
        data object Forbidden : Auth { override val message = "Access denied" }
    }

    data class Unexpected(override val message: String, val cause: Throwable? = null) : AppError
}
```

## safeApiCall Exception Mapper

```kotlin
suspend fun <T> safeApiCall(block: suspend () -> T): AppResult<T> =
    try {
        AppResult.Success(block())
    } catch (e: CancellationException) {
        throw e  // Never catch CancellationException — breaks structured concurrency
    } catch (e: HttpException) {
        val error = when (e.code()) {
            401 -> AppError.Auth.Unauthorized
            403 -> AppError.Auth.Forbidden
            404 -> AppError.Data.NotFound()
            409 -> AppError.Data.Conflict("Resource conflict")
            in 500..599 -> AppError.Network.ServerError(e.code(), e.message())
            else -> AppError.Network.Unknown(e.message())
        }
        AppResult.Error(error)
    } catch (e: UnknownHostException) {
        AppResult.Error(AppError.Network.NoConnection)
    } catch (e: SocketTimeoutException) {
        AppResult.Error(AppError.Network.Timeout)
    } catch (e: IOException) {
        AppResult.Error(AppError.Network.Unknown(e.message ?: "Network error"))
    } catch (e: Exception) {
        AppResult.Error(AppError.Unexpected(e.message ?: "Unexpected error", e))
    }
```

## Repository with Error Handling

```kotlin
class ProductRepositoryImpl @Inject constructor(
    private val api: ProductApiService,
    private val dao: ProductDao,
    @IoDispatcher private val ioDispatcher: CoroutineDispatcher
) : ProductRepository {

    override suspend fun getProducts(): AppResult<List<Product>> =
        withContext(ioDispatcher) {
            safeApiCall {
                val response = api.getProducts()
                val products = response.map { it.toDomain() }
                dao.upsertAll(products.map { it.toEntity() })
                products
            }
        }

    override suspend fun getProductById(id: String): AppResult<Product> =
        withContext(ioDispatcher) {
            dao.getById(id)?.toDomain()?.let { return@withContext AppResult.Success(it) }
            safeApiCall {
                val dto = api.getProduct(id)
                val product = dto.toDomain()
                dao.upsert(product.toEntity())
                product
            }
        }
}
```

## ViewModel Error Handling

```kotlin
@HiltViewModel
class ProductDetailViewModel @Inject constructor(
    private val getProductUseCase: GetProductUseCase,
    private val savedStateHandle: SavedStateHandle
) : ViewModel() {

    private val productId: String = savedStateHandle["productId"]!!

    private val _uiState = MutableStateFlow<DetailUiState>(DetailUiState.Loading)
    val uiState: StateFlow<DetailUiState> = _uiState.asStateFlow()

    private val _events = Channel<DetailEvent>(Channel.BUFFERED)
    val events: Flow<DetailEvent> = _events.receiveAsFlow()

    init { loadProduct() }

    fun loadProduct() {
        viewModelScope.launch {
            _uiState.value = DetailUiState.Loading
            getProductUseCase(productId)
                .onSuccess { product ->
                    _uiState.value = DetailUiState.Success(product)
                }
                .onError { error ->
                    _uiState.value = DetailUiState.Error(
                        message = error.message,
                        isRetryable = error is AppError.Network
                    )
                    if (error is AppError.Auth.Unauthorized) {
                        _events.send(DetailEvent.NavigateToLogin)
                    }
                }
        }
    }
}

sealed interface DetailUiState {
    data object Loading : DetailUiState
    data class Success(val product: Product) : DetailUiState
    data class Error(val message: String, val isRetryable: Boolean) : DetailUiState
}
```

## Retry with Exponential Backoff

```kotlin
suspend fun <T> retryWithBackoff(
    maxRetries: Int = 3,
    initialDelayMs: Long = 1000,
    maxDelayMs: Long = 10_000,
    factor: Double = 2.0,
    shouldRetry: (AppError) -> Boolean = { it is AppError.Network },
    block: suspend () -> AppResult<T>
): AppResult<T> {
    var currentDelay = initialDelayMs
    var lastError: AppError? = null

    repeat(maxRetries) { attempt ->
        val result = block()
        when (result) {
            is AppResult.Success -> return result
            is AppResult.Error -> {
                lastError = result.error
                if (!shouldRetry(result.error) || attempt == maxRetries - 1) return result
                delay(currentDelay)
                currentDelay = (currentDelay * factor).toLong().coerceAtMost(maxDelayMs)
            }
        }
    }
    return AppResult.Error(lastError ?: AppError.Unexpected("Max retries exceeded"))
}

// Usage
suspend fun fetchWithRetry(): AppResult<List<Product>> =
    retryWithBackoff(maxRetries = 3) {
        repository.getProducts()
    }
```

## CoroutineExceptionHandler

```kotlin
@HiltViewModel
class MyViewModel @Inject constructor(
    private val crashReporter: CrashReporter
) : ViewModel() {

    private val exceptionHandler = CoroutineExceptionHandler { _, throwable ->
        crashReporter.recordException(throwable)
        _uiState.value = UiState.Error("Something went wrong")
    }

    fun doRiskyWork() {
        viewModelScope.launch(exceptionHandler) {
            riskyOperation()
        }
    }
}
```

## Firebase Crashlytics with CrashReporter Interface

```kotlin
// build.gradle.kts
plugins {
    id("com.google.gms.google-services")
    id("com.google.firebase.crashlytics")
}
dependencies {
    implementation(platform("com.google.firebase:firebase-bom:33.7.0"))
    implementation("com.google.firebase:firebase-crashlytics-ktx")
    implementation("com.google.firebase:firebase-analytics-ktx")
}
```

```kotlin
interface CrashReporter {
    fun recordException(throwable: Throwable)
    fun log(message: String)
    fun setUserId(id: String)
    fun setCustomKey(key: String, value: String)
}

class FirebaseCrashReporter @Inject constructor() : CrashReporter {
    override fun recordException(throwable: Throwable) {
        Firebase.crashlytics.recordException(throwable)
    }
    override fun log(message: String) {
        Firebase.crashlytics.log(message)
    }
    override fun setUserId(id: String) {
        Firebase.crashlytics.setUserId(id)
    }
    override fun setCustomKey(key: String, value: String) {
        Firebase.crashlytics.setCustomKey(key, value)
    }
}

// Log non-fatal errors from AppResult
fun AppResult.Error.report(crashReporter: CrashReporter) {
    val throwable = when (val err = error) {
        is AppError.Unexpected -> err.cause ?: RuntimeException(err.message)
        else -> RuntimeException("${err::class.simpleName}: ${err.message}")
    }
    crashReporter.recordException(throwable)
}
```

## Error UI in Fragment

```kotlin
private fun renderState(state: DetailUiState) {
    when (state) {
        is DetailUiState.Loading -> {
            binding.progressBar.isVisible = true
            binding.contentGroup.isVisible = false
            binding.errorGroup.isVisible = false
        }
        is DetailUiState.Success -> {
            binding.progressBar.isVisible = false
            binding.contentGroup.isVisible = true
            binding.errorGroup.isVisible = false
            bindProduct(state.product)
        }
        is DetailUiState.Error -> {
            binding.progressBar.isVisible = false
            binding.contentGroup.isVisible = false
            binding.errorGroup.isVisible = true
            binding.errorMessage.text = state.message
            binding.retryButton.isVisible = state.isRetryable
            binding.retryButton.setOnClickListener { viewModel.loadProduct() }
        }
    }
}
```

## Rules

- DO use a sealed interface hierarchy for errors — it enables exhaustive `when` expressions.
- DO rethrow `CancellationException` in catch blocks — swallowing it breaks structured concurrency.
- DO map exceptions to domain errors at the data layer boundary — ViewModels should not handle `HttpException`.
- DO use `Channel` for one-time error events (navigation to login) and `StateFlow` for persistent error states.
- DO log non-fatal exceptions to Crashlytics for visibility into production issues.
- DO implement retry with exponential backoff for transient network errors.
- DO wrap Crashlytics behind an interface (`CrashReporter`) for testability and to avoid vendor lock-in.
- DON'T use `try/catch` in ViewModels for every coroutine — use `safeApiCall` at the repository level.
- DON'T show raw exception messages to users — map them to user-friendly strings.
- DON'T catch `Exception` broadly without rethrowing `CancellationException`.
- DON'T use `CoroutineExceptionHandler` as a primary error handling mechanism — it is a last resort for truly unexpected exceptions. Use `AppResult` for expected failures.
- DON'T swallow errors silently — at minimum, log them.
