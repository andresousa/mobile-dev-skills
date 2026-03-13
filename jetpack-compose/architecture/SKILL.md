---
name: architecture
description: When setting up project structure, MVVM architecture, Hilt DI, or module organization. Use when the user says "architecture," "project structure," "MVVM," "ViewModel," "Hilt," or "Clean Architecture."
metadata:
  version: 1.0.0
  platform: jetpack-compose
---

# Architecture

Patterns for structuring Jetpack Compose apps using MVVM, Hilt, and feature-based modules.

## Feature-Based Module Structure

```
app/                          # Application module — MainActivity, Hilt setup
  src/main/
    MyApplication.kt         # @HiltAndroidApp
    MainActivity.kt          # setContent entry point
feature/
  auth/                       # Self-contained feature module
    data/
      repository/
      datasource/
    domain/
      model/
      usecase/
    presentation/
      screen/
      viewmodel/
  home/
    data/
    domain/
    presentation/
core/
  network/                    # Retrofit, OkHttp, interceptors
  database/                   # Room database, DAOs
  designsystem/               # Theme, shared composables
  common/                     # Extensions, utilities
```

Each feature module depends on `core/` but never on other features. The `app` module wires features together via navigation.

## MVVM with ViewModel and StateFlow

Define a single sealed interface for each screen's state, then expose it as a StateFlow from the ViewModel:

```kotlin
// feature/auth/presentation/viewmodel/LoginViewModel.kt
@HiltViewModel
class LoginViewModel @Inject constructor(
    private val loginUseCase: LoginUseCase
) : ViewModel() {

    data class UiState(
        val email: String = "",
        val password: String = "",
        val isLoading: Boolean = false,
        val error: String? = null
    )

    sealed interface UiEvent {
        data class EmailChanged(val email: String) : UiEvent
        data class PasswordChanged(val password: String) : UiEvent
        data object Submit : UiEvent
    }

    private val _uiState = MutableStateFlow(UiState())
    val uiState: StateFlow<UiState> = _uiState.asStateFlow()

    fun onEvent(event: UiEvent) {
        when (event) {
            is UiEvent.EmailChanged -> _uiState.update { it.copy(email = event.email) }
            is UiEvent.PasswordChanged -> _uiState.update { it.copy(password = event.password) }
            is UiEvent.Submit -> login()
        }
    }

    private fun login() {
        viewModelScope.launch {
            _uiState.update { it.copy(isLoading = true, error = null) }
            loginUseCase(_uiState.value.email, _uiState.value.password)
                .onSuccess { _uiState.update { it.copy(isLoading = false) } }
                .onFailure { e -> _uiState.update { it.copy(isLoading = false, error = e.message) } }
        }
    }
}
```

## Collecting State in Compose

Use `collectAsStateWithLifecycle` so collection respects the lifecycle and stops when the UI is not visible:

```kotlin
// feature/auth/presentation/screen/LoginScreen.kt
@Composable
fun LoginScreen(
    viewModel: LoginViewModel = hiltViewModel(),
    onLoginSuccess: () -> Unit
) {
    val uiState by viewModel.uiState.collectAsStateWithLifecycle()

    LoginContent(
        uiState = uiState,
        onEvent = viewModel::onEvent
    )
}

@Composable
private fun LoginContent(
    uiState: LoginViewModel.UiState,
    onEvent: (LoginViewModel.UiEvent) -> Unit
) {
    Column(modifier = Modifier.fillMaxSize().padding(16.dp)) {
        OutlinedTextField(
            value = uiState.email,
            onValueChange = { onEvent(LoginViewModel.UiEvent.EmailChanged(it)) },
            label = { Text("Email") }
        )
        // ...
    }
}
```

The outer composable owns the ViewModel; the inner composable is stateless and receives everything through parameters. This makes the inner composable previewable and testable.

## Kotlin 2.0 Compose Compiler Plugin

Starting with Kotlin 2.0, the Compose compiler is a Kotlin compiler plugin rather than a separate dependency. Configure it in your version catalog and build files:

```toml
# gradle/libs.versions.toml
[versions]
kotlin = "2.0.21"
compose-bom = "2024.12.01"

[plugins]
kotlin-android = { id = "org.jetbrains.kotlin.android", version.ref = "kotlin" }
compose-compiler = { id = "org.jetbrains.kotlin.plugin.compose", version.ref = "kotlin" }
```

```kotlin
// app/build.gradle.kts
plugins {
    alias(libs.plugins.kotlin.android)
    alias(libs.plugins.compose.compiler)
}
```

No more manual `composeOptions { kotlinCompilerExtensionVersion = "..." }` block.

## Hilt Dependency Injection

### Application Setup

```kotlin
// app/src/main/MyApplication.kt
@HiltAndroidApp
class MyApplication : Application()
```

```kotlin
// app/src/main/MainActivity.kt
@AndroidEntryPoint
class MainActivity : ComponentActivity() {
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        setContent {
            MyAppTheme {
                AppNavigation()
            }
        }
    }
}
```

### Providing Dependencies

```kotlin
// core/network/di/NetworkModule.kt
@Module
@InstallIn(SingletonComponent::class)
object NetworkModule {

    @Provides
    @Singleton
    fun provideRetrofit(): Retrofit {
        return Retrofit.Builder()
            .baseUrl("https://api.example.com/")
            .addConverterFactory(kotlinx.serialization.json.Json.asConverterFactory("application/json".toMediaType()))
            .build()
    }

    @Provides
    @Singleton
    fun provideApiService(retrofit: Retrofit): ApiService {
        return retrofit.create(ApiService::class.java)
    }
}
```

### ViewModel Injection

```kotlin
@HiltViewModel
class HomeViewModel @Inject constructor(
    private val getItemsUseCase: GetItemsUseCase,
    private val savedStateHandle: SavedStateHandle
) : ViewModel() {
    // savedStateHandle is automatically provided by Hilt
}
```

Access in Compose with `hiltViewModel()`:

```kotlin
@Composable
fun HomeScreen(viewModel: HomeViewModel = hiltViewModel()) {
    // ...
}
```

## Clean Architecture Layers

```
data/           --> Repositories impl, data sources, DTOs, mappers
domain/         --> Use cases, repository interfaces, domain models
presentation/   --> Screens, ViewModels, UI models
```

Dependencies flow inward: `presentation -> domain <- data`. The domain layer has no Android dependencies.

```kotlin
// domain/usecase/GetItemsUseCase.kt
class GetItemsUseCase @Inject constructor(
    private val repository: ItemRepository
) {
    suspend operator fun invoke(): Result<List<Item>> {
        return repository.getItems()
    }
}

// domain/repository/ItemRepository.kt
interface ItemRepository {
    suspend fun getItems(): Result<List<Item>>
}

// data/repository/ItemRepositoryImpl.kt
class ItemRepositoryImpl @Inject constructor(
    private val apiService: ApiService,
    private val itemDao: ItemDao
) : ItemRepository {
    override suspend fun getItems(): Result<List<Item>> {
        return runCatching {
            val response = apiService.getItems()
            itemDao.insertAll(response.map { it.toDomain() })
            itemDao.getAll().map { it.toDomain() }
        }
    }
}
```

## Lifecycle-Aware Collection

Handle lifecycle events in Compose using `LifecycleEventEffect`:

```kotlin
@Composable
fun HomeScreen(viewModel: HomeViewModel = hiltViewModel()) {
    LifecycleEventEffect(Lifecycle.Event.ON_RESUME) {
        viewModel.refresh()
    }

    val uiState by viewModel.uiState.collectAsStateWithLifecycle()
    // ...
}
```

## Rules

- Screens are thin -- they render UI and delegate logic to ViewModels
- One ViewModel per screen -- share data through use cases or a shared ViewModel scoped to the navigation graph
- Use a single UiState data class per screen, updated via `MutableStateFlow.update { copy(...) }`
- Always collect StateFlow with `collectAsStateWithLifecycle`, never `collectAsState`
- Split composables into a stateful wrapper (owns ViewModel) and a stateless content function (receives state as parameters)
- Domain layer must be pure Kotlin -- no Android framework imports
- Use `Result` or a sealed class for operation outcomes, never throw across layer boundaries
- Prefer constructor injection via Hilt over manual service locators
- Keep modules focused -- a feature module should not depend on another feature module
