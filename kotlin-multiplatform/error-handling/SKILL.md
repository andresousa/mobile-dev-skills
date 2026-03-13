---
name: error-handling
description: When implementing error handling across platforms in KMP. Use when the user says "error handling," "Result," "@Throws," "exception," "error mapping," or "Swift error."
metadata:
  version: 1.0.0
  platform: kotlin-multiplatform
---

# Error Handling

KMP error handling requires deliberate design because Kotlin exceptions behave differently on iOS than on Android. Without `@Throws`, a thrown exception in a suspend function will fatally crash the iOS app. Use a custom sealed `AppResult<T>` type instead of `kotlin.Result` (which is an inline class that maps poorly to ObjC/Swift), and model errors in return types rather than relying on thrown exceptions -- especially for Flows.

## Custom Result Type

`kotlin.Result` is an inline class. Inline classes do not map cleanly to Objective-C or Swift -- they get boxed and erased. A custom sealed class gives better interop and exhaustive switching with SKIE.

```kotlin
// commonMain
sealed class AppResult<out T> {
    data class Success<T>(val data: T) : AppResult<T>()
    data class Error(val error: AppError) : AppResult<Nothing>()

    val isSuccess: Boolean get() = this is Success
    val isError: Boolean get() = this is Error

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

## Sealed Error Hierarchy

```kotlin
// commonMain
sealed class AppError : Exception() {
    sealed class Network : AppError() {
        data class HttpError(val code: Int, val body: String?) : Network()
        data object Timeout : Network()
        data object NoConnection : Network()
        data object ServerError : Network()
    }

    sealed class Data : AppError() {
        data object NotFound : Data()
        data object ParseError : Data()
        data class ValidationError(val field: String, override val message: String) : Data()
    }

    sealed class Auth : AppError() {
        data object Unauthorized : Auth()
        data object TokenExpired : Auth()
        data object Forbidden : Auth()
    }

    data class Unknown(override val message: String, override val cause: Throwable? = null) : AppError()
}
```

## The @Throws Requirement for iOS

By default, Kotlin exceptions in suspend functions cause fatal crashes on iOS. `CancellationException` is the only exception handled automatically. Every other thrown exception requires `@Throws` to become catchable in Swift.

```kotlin
// Without @Throws -- FATAL crash on iOS
suspend fun fetchData(): Data {
    throw IOException("Network failed")  // Kills the app
}

// With @Throws -- catchable in Swift
@Throws(AppError::class)
suspend fun fetchData(): Data {
    throw AppError.Network.NoConnection
}

// Non-suspend version
@Throws(AppError::class)
fun parseConfig(json: String): Config {
    // ...
}
```

```swift
// Swift consumption
do {
    let data = try await fetchData()
} catch let error as AppError.NetworkNoConnection {
    // Handle specific error
} catch {
    // Handle generic error
}
```

## SKIE and Error Handling

### Sealed Classes with SKIE

SKIE generates exhaustive Swift enums from Kotlin sealed classes:

```kotlin
// Kotlin
sealed class FetchError {
    data class NetworkError(val code: Int) : FetchError()
    data class ParseError(val message: String) : FetchError()
    data object AuthRequired : FetchError()
}
```

```swift
// Swift with SKIE -- exhaustive switch
switch onEnum(of: error) {
case .networkError(let e):
    print("HTTP \(e.code)")
case .parseError(let e):
    print("Parse: \(e.message)")
case .authRequired:
    navigateToLogin()
}
```

### Flows Do Not Propagate Exceptions

SKIE does not throw exceptions from Flows. If a Flow throws internally, Swift will not see that error. You must model errors in the emission type itself.

```kotlin
// Bad -- exception will not propagate to Swift
val items: Flow<List<Item>> = flow {
    emit(repository.getItems())  // If this throws, Swift won't see it
}

// Good -- model errors in the emission type
val items: StateFlow<AppResult<List<Item>>> = flow {
    emit(AppResult.Success(repository.getItems()))
}.catch { e ->
    emit(AppResult.Error(e.toAppError()))
}.stateIn(viewModelScope, SharingStarted.Lazily, AppResult.Loading)
```

```swift
// Swift with SKIE -- consume the Result type
for await result in viewModel.items {
    switch onEnum(of: result) {
    case .success(let data):
        self.items = data.data
    case .error(let error):
        self.showError(error.error)
    }
}
```

### Suspend Functions Do Propagate Exceptions

Unlike Flows, errors from suspend functions are propagated by SKIE. You still need `@Throws`.

```kotlin
@Throws(Exception::class)
suspend fun login(email: String, password: String): User {
    throw AppError.Auth.Unauthorized
}
```

```swift
do {
    let user = try await shared.login(email: email, password: password)
} catch {
    handleError(error)
}
```

## Repository Error Mapping

Map platform and library exceptions to domain errors at the repository boundary:

```kotlin
class ItemRepositoryImpl(
    private val api: ApiClient,
    private val db: ItemDao
) : ItemRepository {

    override suspend fun getItems(): AppResult<List<Item>> {
        return try {
            val response = api.getItems()
            when (response.status.value) {
                in 200..299 -> AppResult.Success(response.body<List<ItemDto>>().map { it.toDomain() })
                401 -> AppResult.Error(AppError.Auth.Unauthorized)
                404 -> AppResult.Error(AppError.Data.NotFound)
                in 500..599 -> AppResult.Error(AppError.Network.ServerError)
                else -> AppResult.Error(AppError.Network.HttpError(response.status.value, null))
            }
        } catch (e: kotlinx.io.IOException) {
            AppResult.Error(AppError.Network.NoConnection)
        } catch (e: kotlinx.serialization.SerializationException) {
            AppResult.Error(AppError.Data.ParseError)
        } catch (e: Exception) {
            AppResult.Error(AppError.Unknown(e.message ?: "Unknown", e))
        }
    }
}
```

## Throwable Extension for Mapping

```kotlin
fun Throwable.toAppError(): AppError = when (this) {
    is AppError -> this
    is kotlinx.io.IOException -> AppError.Network.NoConnection
    is kotlinx.serialization.SerializationException -> AppError.Data.ParseError
    is CancellationException -> throw this  // Never catch cancellation
    else -> AppError.Unknown(message ?: "Unknown error", this)
}
```

## Rules

- Use a custom sealed `AppResult<T>` instead of `kotlin.Result` -- inline classes map poorly to ObjC/Swift
- Always add `@Throws` to suspend functions consumed by iOS -- without it, exceptions fatally crash the app
- Never catch `CancellationException` -- always re-throw it
- Model errors in return types, not as thrown exceptions -- this is mandatory for Flows with SKIE
- SKIE does not propagate exceptions from Flows -- wrap emissions in a sealed Result type
- SKIE does propagate exceptions from suspend functions -- but `@Throws` is still required
- Map library and platform exceptions to domain errors at the repository boundary
- Use sealed class hierarchies for errors -- enables exhaustive switching in both Kotlin and Swift
- Use SKIE for exhaustive `switch onEnum(of:)` on sealed error types in Swift
