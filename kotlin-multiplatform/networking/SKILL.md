---
name: networking
description: When implementing networking, API clients, or HTTP in KMP. Use when the user says "networking," "Ktor," "HTTP," "API client," "REST," "WebSocket," or "serialization."
metadata:
  version: 1.0.0
  platform: kotlin-multiplatform
---

# Networking

Ktor Client is the standard HTTP client for KMP. It is coroutine-native, multiplatform, and extensible through a plugin architecture. Use the OkHttp engine on Android and the Darwin engine on iOS. Pair it with kotlinx.serialization for compile-time safe JSON parsing -- no reflection needed.

## Ktor Client Setup

```kotlin
// Dependencies
commonMain.dependencies {
    implementation("io.ktor:ktor-client-core:3.0.3")
    implementation("io.ktor:ktor-client-content-negotiation:3.0.3")
    implementation("io.ktor:ktor-serialization-kotlinx-json:3.0.3")
    implementation("io.ktor:ktor-client-logging:3.0.3")
    implementation("io.ktor:ktor-client-auth:3.0.3")
}
androidMain.dependencies {
    implementation("io.ktor:ktor-client-okhttp:3.0.3")
}
iosMain.dependencies {
    implementation("io.ktor:ktor-client-darwin:3.0.3")
}
```

### Platform Engines

| Platform | Engine | Based On | Notes |
|----------|--------|----------|-------|
| Android | OkHttp | OkHttp 4+ | Most mature, HTTP/2, connection pooling |
| Android | CIO | Coroutine-based | Pure Kotlin, no native deps |
| iOS | Darwin | NSURLSession | Uses iOS networking stack, respects system proxy |

## Shared API Client

```kotlin
// commonMain
class ApiClient(engine: HttpClientEngine) {
    val httpClient = HttpClient(engine) {
        // JSON serialization
        install(ContentNegotiation) {
            json(Json {
                prettyPrint = false
                isLenient = true
                ignoreUnknownKeys = true
                encodeDefaults = true
            })
        }

        // Logging
        install(Logging) {
            logger = Logger.DEFAULT
            level = LogLevel.HEADERS
            sanitizeHeader { header -> header == HttpHeaders.Authorization }
        }

        // Timeout
        install(HttpTimeout) {
            requestTimeoutMillis = 30_000
            connectTimeoutMillis = 15_000
            socketTimeoutMillis = 15_000
        }

        // Default request configuration
        defaultRequest {
            url("https://api.example.com/v1/")
            header(HttpHeaders.ContentType, ContentType.Application.Json.toString())
        }

        // Response validation
        expectSuccess = true
        HttpResponseValidator {
            handleResponseExceptionWithRequest { exception, _ ->
                val clientException = exception as? ClientRequestException
                    ?: return@handleResponseExceptionWithRequest
                val response = clientException.response
                when (response.status.value) {
                    401 -> throw AppError.Auth.Unauthorized
                    403 -> throw AppError.Auth.Forbidden
                    404 -> throw AppError.Data.NotFound
                    in 500..599 -> throw AppError.Network.ServerError
                }
            }
        }

        // Bearer auth with automatic token refresh
        install(Auth) {
            bearer {
                loadTokens {
                    val token = tokenStorage.getAccessToken()
                    BearerTokens(token ?: "", "")
                }
                refreshTokens {
                    val newToken = refreshAccessToken()
                    BearerTokens(newToken, "")
                }
            }
        }

        // Retry on server errors
        install(HttpRequestRetry) {
            retryOnServerErrors(maxRetries = 3)
            exponentialDelay()
        }
    }
}
```

### Engine Factory via Expect/Actual

```kotlin
// commonMain
expect fun createHttpEngine(): HttpClientEngine

// androidMain
actual fun createHttpEngine(): HttpClientEngine = OkHttp.create {
    config {
        retryOnConnectionFailure(true)
        connectTimeout(15, TimeUnit.SECONDS)
    }
}

// iosMain
actual fun createHttpEngine(): HttpClientEngine = Darwin.create {
    configureRequest {
        setAllowsCellularAccess(true)
    }
}
```

## kotlinx.serialization for JSON

Use `@SerialName` to decouple Kotlin property names from API field names. This lets you rename Kotlin properties freely without breaking the wire format.

```kotlin
// commonMain
@Serializable
data class UserDto(
    @SerialName("id") val id: String,
    @SerialName("name") val name: String,
    @SerialName("email") val email: String,
    @SerialName("created_at") val createdAt: Long,
    @SerialName("avatar_url") val avatarUrl: String? = null
)

@Serializable
data class ApiResponse<T>(
    @SerialName("data") val data: T,
    @SerialName("meta") val meta: Meta? = null
)

@Serializable
data class Meta(
    @SerialName("total") val total: Int,
    @SerialName("page") val page: Int,
    @SerialName("per_page") val perPage: Int
)

@Serializable
data class ApiError(
    @SerialName("error") val error: String,
    @SerialName("message") val message: String,
    @SerialName("code") val code: Int
)
```

## Shared API Service Pattern

```kotlin
// commonMain
class UserApi(private val client: ApiClient) {

    suspend fun getUsers(page: Int = 1): ApiResponse<List<UserDto>> {
        return client.httpClient.get("users") {
            parameter("page", page)
            parameter("per_page", 20)
        }.body()
    }

    suspend fun getUser(id: String): UserDto {
        return client.httpClient.get("users/$id").body()
    }

    suspend fun createUser(request: CreateUserRequest): UserDto {
        return client.httpClient.post("users") {
            setBody(request)
        }.body()
    }

    suspend fun updateUser(id: String, request: UpdateUserRequest): UserDto {
        return client.httpClient.put("users/$id") {
            setBody(request)
        }.body()
    }

    suspend fun deleteUser(id: String) {
        client.httpClient.delete("users/$id")
    }

    suspend fun uploadAvatar(id: String, imageBytes: ByteArray): UserDto {
        return client.httpClient.submitFormWithBinaryData(
            url = "users/$id/avatar",
            formData = formData {
                append("file", imageBytes, Headers.build {
                    append(HttpHeaders.ContentType, "image/jpeg")
                    append(HttpHeaders.ContentDisposition, "filename=\"avatar.jpg\"")
                })
            }
        ).body()
    }
}

@Serializable
data class CreateUserRequest(val name: String, val email: String)

@Serializable
data class UpdateUserRequest(val name: String? = null, val email: String? = null)
```

## Repository Layer with Error Handling

```kotlin
class UserRepository(
    private val api: UserApi,
    private val localDataSource: UserLocalDataSource
) {
    suspend fun getUsers(page: Int = 1): AppResult<List<User>> {
        return try {
            val response = api.getUsers(page)
            val users = response.data.map { it.toDomain() }
            localDataSource.saveUsers(users)
            AppResult.Success(users)
        } catch (e: AppError) {
            val cached = localDataSource.getUsers()
            if (cached.isNotEmpty()) {
                AppResult.Success(cached)
            } else {
                AppResult.Error(e)
            }
        } catch (e: Exception) {
            AppResult.Error(e.toAppError())
        }
    }
}
```

## WebSocket Support

```kotlin
class WebSocketService(private val client: ApiClient) {

    suspend fun connect(
        path: String,
        onMessage: (String) -> Unit,
        onClose: () -> Unit
    ) {
        client.httpClient.webSocket(
            method = HttpMethod.Get,
            host = "ws.example.com",
            path = path
        ) {
            send(Frame.Text("""{"type": "subscribe", "channel": "updates"}"""))

            for (frame in incoming) {
                when (frame) {
                    is Frame.Text -> onMessage(frame.readText())
                    is Frame.Close -> {
                        onClose()
                        return@webSocket
                    }
                    else -> {}
                }
            }
        }
    }

    // Flow-based WebSocket
    fun observeMessages(path: String): Flow<String> = callbackFlow {
        val session = client.httpClient.webSocketSession(
            method = HttpMethod.Get,
            host = "ws.example.com",
            path = path
        )

        launch {
            for (frame in session.incoming) {
                if (frame is Frame.Text) {
                    trySend(frame.readText())
                }
            }
        }

        awaitClose {
            launch { session.close() }
        }
    }
}
```

## Custom Ktor Plugins

Ktor's plugin system lets you inject API keys, track analytics, and intercept requests/responses without modifying service code.

```kotlin
// API key injection
val ApiKeyPlugin = createClientPlugin("ApiKeyPlugin") {
    onRequest { request, _ ->
        request.headers.append("X-API-Key", BuildConfig.API_KEY)
    }
}

// Analytics tracking
val AnalyticsPlugin = createClientPlugin("AnalyticsPlugin") {
    onRequest { request, _ ->
        request.attributes.put(AttributeKey("start_time"), Clock.System.now())
    }

    onResponse { response ->
        val startTime = response.request.attributes[AttributeKey("start_time")]
        val duration = Clock.System.now() - startTime
        analytics.trackApiCall(
            url = response.request.url.toString(),
            status = response.status.value,
            durationMs = duration.inWholeMilliseconds
        )
    }
}

// Install plugins
val client = HttpClient(engine) {
    install(ApiKeyPlugin)
    install(AnalyticsPlugin)
}
```

## DI Wiring with Koin

```kotlin
// commonMain
val networkModule = module {
    single { createHttpEngine() }
    single { ApiClient(get()) }
    single { UserApi(get()) }
}

// androidMain
val androidNetworkModule = module {
    single<HttpClientEngine> { OkHttp.create() }
}

// iosMain
val iosNetworkModule = module {
    single<HttpClientEngine> { Darwin.create() }
}
```

## Rules

- Use Ktor for all networking in KMP -- it is coroutine-native and multiplatform
- Use OkHttp engine on Android and Darwin engine on iOS -- leverage each platform's native networking stack
- Use kotlinx.serialization for JSON -- compile-time safe, no reflection, works on all targets
- Always use `@SerialName` on data class fields -- decouple Kotlin naming from API field naming
- Set `ignoreUnknownKeys = true` in the Json configuration -- the API can add fields without breaking the client
- Handle errors at the repository level -- map HTTP and network exceptions to domain errors
- Use the Bearer auth plugin for automatic token refresh -- do not manually attach tokens to every request
- Set timeouts explicitly -- do not rely on engine defaults
- Add retry with exponential backoff for server errors -- use `HttpRequestRetry` plugin
- Use custom Ktor plugins for cross-cutting concerns (API keys, analytics, logging) -- keeps service code clean
