---
name: error-handling
description: When implementing error handling, logging, crash reporting, or error display. Use when the user says "error handling," "Result," "Timber," "Crashlytics," "Snackbar," "logging," or "crash."
metadata:
  version: 1.0.0
  platform: jetpack-compose
---

# Error Handling

Errors should be typed, caught at boundaries, and surfaced to the user without crashing. Use sealed types for domain errors, Timber for structured logging, and Crashlytics for production visibility.

## Result Sealed Interface

Model every operation outcome as a sealed interface. This forces the caller to handle all cases explicitly.

```kotlin
sealed interface Result<out T> {
    data class Success<T>(val data: T) : Result<T>
    data class Error(val exception: AppException) : Result<Nothing>
    data object Loading : Result<Nothing>
}
```

Usage in a repository:

```kotlin
suspend fun getUser(id: String): Result<User> {
    return try {
        val user = api.fetchUser(id)
        Result.Success(user)
    } catch (e: IOException) {
        Result.Error(AppException.Network(e.message))
    } catch (e: HttpException) {
        when (e.code()) {
            404 -> Result.Error(AppException.NotFound("User not found"))
            in 500..599 -> Result.Error(AppException.Server(e.message()))
            else -> Result.Error(AppException.Unknown(e))
        }
    }
}
```

## AppException Sealed Class Hierarchy

Define a single exception hierarchy for your app. This keeps error handling consistent across all layers.

```kotlin
sealed class AppException(
    override val message: String?,
    override val cause: Throwable? = null
) : Exception(message, cause) {
    class Network(message: String? = "Network unavailable") : AppException(message)
    class Server(message: String? = "Server error") : AppException(message)
    class NotFound(message: String? = "Resource not found") : AppException(message)
    class Unauthorized(message: String? = "Session expired") : AppException(message)
    class Validation(message: String?) : AppException(message)
    class Unknown(cause: Throwable?) : AppException(cause?.message, cause)
}
```

Map platform exceptions to your domain exceptions at the repository boundary. ViewModels and UI should never see raw IOException or HttpException.

## runCatching Pattern

Kotlin's `runCatching` works for simple cases but swallows CancellationException, which breaks structured concurrency. Use it only in non-suspending code or wrap it carefully.

```kotlin
// Safe for non-suspending code
val result = runCatching { parseJson(raw) }
    .getOrElse { defaultValue }

// For suspending code, prefer explicit try-catch
suspend fun fetchData(): Result<Data> {
    return try {
        Result.Success(api.getData())
    } catch (e: CancellationException) {
        throw e // Always rethrow CancellationException
    } catch (e: Exception) {
        Result.Error(e.toAppException())
    }
}
```

## Coroutine Error Handling

### Flow.catch

Use `.catch` on Flows to handle upstream errors. Emit a fallback value or transform the error for the collector.

```kotlin
fun observeMessages(): Flow<Result<List<Message>>> {
    return messageDao.observeAll()
        .map<List<Message>, Result<List<Message>>> { Result.Success(it) }
        .catch { e ->
            Timber.e(e, "Failed to observe messages")
            emit(Result.Error(AppException.Unknown(e)))
        }
}
```

### CoroutineExceptionHandler

Use a CoroutineExceptionHandler as a last resort for uncaught exceptions in coroutine scopes. This is the catch-all -- do not rely on it for expected errors.

```kotlin
val handler = CoroutineExceptionHandler { _, throwable ->
    Timber.e(throwable, "Unhandled coroutine exception")
    // Report to Crashlytics
    Firebase.crashlytics.recordException(throwable)
}

// Attach to a scope
val scope = CoroutineScope(SupervisorJob() + Dispatchers.Main + handler)
```

Use `SupervisorJob` in ViewModel scopes so that one failed child coroutine does not cancel siblings.

## Snackbar Error Display in Compose

Use `SnackbarHostState` with `LaunchedEffect` to show errors as Snackbars. The Snackbar is tied to the Scaffold and appears at the bottom of the screen.

```kotlin
@Composable
fun UserScreen(viewModel: UserViewModel = hiltViewModel()) {
    val state by viewModel.state.collectAsStateWithLifecycle()
    val snackbarHostState = remember { SnackbarHostState() }

    LaunchedEffect(state.error) {
        state.error?.let { error ->
            val result = snackbarHostState.showSnackbar(
                message = error.userMessage(),
                actionLabel = "Retry",
                duration = SnackbarDuration.Long
            )
            if (result == SnackbarResult.ActionPerformed) {
                viewModel.retry()
            }
        }
    }

    Scaffold(
        snackbarHost = { SnackbarHost(snackbarHostState) }
    ) { padding ->
        // Screen content
    }
}
```

Map exceptions to user-facing messages in an extension function, not in the composable:

```kotlin
fun AppException.userMessage(): String = when (this) {
    is AppException.Network -> "Check your internet connection and try again."
    is AppException.Server -> "Something went wrong on our end. Try again later."
    is AppException.NotFound -> "The item you are looking for was not found."
    is AppException.Unauthorized -> "Your session has expired. Please sign in again."
    is AppException.Validation -> message ?: "Invalid input."
    is AppException.Unknown -> "An unexpected error occurred."
}
```

## Timber Logging

Timber is a logging facade that delegates to pluggable trees. Plant different trees for debug and release builds.

```kotlin
// Application.onCreate
class App : Application() {
    override fun onCreate() {
        super.onCreate()
        if (BuildConfig.DEBUG) {
            Timber.plant(Timber.DebugTree())
        } else {
            Timber.plant(CrashReportingTree())
        }
    }
}
```

The DebugTree automatically includes the calling class name as the tag. In release builds, use a custom tree that forwards warnings and errors to Crashlytics.

```kotlin
class CrashReportingTree : Timber.Tree() {
    override fun log(priority: Int, tag: String?, message: String, t: Throwable?) {
        if (priority < Log.WARN) return

        Firebase.crashlytics.log("$tag: $message")
        t?.let { Firebase.crashlytics.recordException(it) }
    }
}
```

Use Timber throughout the codebase instead of `Log.d` or `println`. This way, log output is controlled by which trees are planted, not by scattering `if (DEBUG)` checks everywhere.

## Firebase Crashlytics

Set custom keys to add context to crash reports. Use breadcrumb logs to trace the sequence of events leading to a crash.

```kotlin
// Set user context
Firebase.crashlytics.setUserId(user.id)
Firebase.crashlytics.setCustomKey("subscription_tier", user.tier)
Firebase.crashlytics.setCustomKey("screen", "checkout")

// Breadcrumb logs -- appear in the Crashlytics timeline
Firebase.crashlytics.log("User tapped checkout with ${items.size} items")
Firebase.crashlytics.log("Payment method: ${paymentMethod.type}")

// Record non-fatal exceptions for issues you handle but want to track
try {
    processPayment()
} catch (e: PaymentException) {
    Firebase.crashlytics.recordException(e)
    showRetryDialog()
}
```

Non-fatal exceptions show up in Crashlytics as a separate section from crashes. Use them to track errors that are handled gracefully but still indicate problems worth investigating.

## Rules

- Model operation outcomes with a Result sealed interface -- never return nullable types to indicate failure
- Map platform exceptions to AppException at the repository boundary
- Always rethrow CancellationException in suspending code
- Use `.catch` on Flows for upstream error handling
- Display errors in Compose with SnackbarHostState and LaunchedEffect
- Map exceptions to user-facing messages in an extension function, not inline
- Plant Timber.DebugTree in debug builds and CrashReportingTree in release
- Use Timber instead of Log.d or println throughout the codebase
- Set Crashlytics custom keys for screen name, user tier, and other context
- Record non-fatal exceptions for errors that are handled but worth tracking
