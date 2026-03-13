---
name: state-management
description: When managing shared state, ViewModels, or Flows across platforms. Use when the user says "state management," "ViewModel," "StateFlow," "MVI," "SKIE," or "shared state."
metadata:
  version: 1.0.0
  platform: kotlin-multiplatform
---

# State Management

Patterns for sharing state and ViewModels across Android and iOS in Kotlin Multiplatform.

## Shared ViewModels with lifecycle-viewmodel-compose

The official way to share ViewModels in KMP. Works in `commonMain` and integrates with Compose Multiplatform.

```kotlin
// Dependencies
commonMain.dependencies {
    implementation("org.jetbrains.androidx.lifecycle:lifecycle-viewmodel-compose:2.8.4")
    implementation("org.jetbrains.kotlinx:kotlinx-coroutines-core:1.9.0")
}
```

### ViewModel with StateFlow and Events

```kotlin
// commonMain
class HomeViewModel(
    private val repository: ItemRepository
) : ViewModel() {

    private val _uiState = MutableStateFlow(HomeUiState())
    val uiState: StateFlow<HomeUiState> = _uiState.asStateFlow()

    private val _events = Channel<HomeEvent>()
    val events = _events.receiveAsFlow()

    fun onAction(action: HomeAction) {
        when (action) {
            is HomeAction.LoadItems -> loadItems()
            is HomeAction.SelectItem -> selectItem(action.id)
        }
    }

    private fun loadItems() {
        viewModelScope.launch {
            _uiState.update { it.copy(isLoading = true) }
            try {
                val items = repository.getItems()
                _uiState.update { it.copy(items = items, isLoading = false) }
            } catch (e: Exception) {
                _uiState.update { it.copy(error = e.message, isLoading = false) }
                _events.send(HomeEvent.ShowError(e.message ?: "Unknown error"))
            }
        }
    }
}

data class HomeUiState(
    val items: List<Item> = emptyList(),
    val isLoading: Boolean = false,
    val error: String? = null
)

sealed interface HomeAction {
    data object LoadItems : HomeAction
    data class SelectItem(val id: String) : HomeAction
}

sealed interface HomeEvent {
    data class ShowError(val message: String) : HomeEvent
}
```

### Consuming in Compose Multiplatform

```kotlin
@Composable
fun HomeScreen(viewModel: HomeViewModel = koinViewModel()) {
    val uiState by viewModel.uiState.collectAsStateWithLifecycle()

    LaunchedEffect(Unit) {
        viewModel.events.collect { event ->
            when (event) {
                is HomeEvent.ShowError -> { /* show snackbar */ }
            }
        }
    }

    when {
        uiState.isLoading -> LoadingIndicator()
        uiState.error != null -> ErrorView(uiState.error!!)
        else -> ItemList(
            uiState.items,
            onItemClick = { viewModel.onAction(HomeAction.SelectItem(it)) }
        )
    }
}
```

## Consuming StateFlow from Swift

### With SKIE (Recommended)

SKIE automatically converts Flow to AsyncSequence and suspend functions to async/await. No manual bridging needed.

```swift
// SKIE converts StateFlow to AsyncSequence automatically
class HomeViewModelWrapper: ObservableObject {
    @Published var state = HomeUiState()
    private let viewModel = SharedHomeViewModel()

    func observe() async {
        for await state in viewModel.uiState {
            await MainActor.run {
                self.state = state
            }
        }
    }
}

// In SwiftUI View
struct HomeView: View {
    @StateObject var wrapper = HomeViewModelWrapper()

    var body: some View {
        List(wrapper.state.items) { item in
            Text(item.name)
        }
        .task {
            await wrapper.observe()
        }
    }
}
```

### Without SKIE (Manual Bridging)

When SKIE is not available, create a wrapper in the shared module:

```kotlin
// commonMain -- helper for iOS
class FlowWrapper<T>(private val flow: StateFlow<T>) {
    fun collect(onEach: (T) -> Unit, onCompletion: (Throwable?) -> Unit): Cancellable {
        val scope = CoroutineScope(SupervisorJob() + Dispatchers.Main)
        scope.launch {
            flow.collect { onEach(it) }
        }
        return object : Cancellable {
            override fun cancel() { scope.cancel() }
        }
    }

    val value: T get() = flow.value
}

interface Cancellable {
    fun cancel()
}
```

```swift
// Swift consumption without SKIE
class HomeViewModelWrapper: ObservableObject {
    @Published var state = HomeUiState()
    private var cancellable: Cancellable?
    private let viewModel = SharedHomeViewModel()

    init() {
        cancellable = viewModel.uiState.collect(
            onEach: { [weak self] state in
                self?.state = state
            },
            onCompletion: { _ in }
        )
    }

    deinit {
        cancellable?.cancel()
    }
}
```

### With KMP-ObservableViewModel (Alternative)

```kotlin
// Dependencies
commonMain.dependencies {
    implementation("com.rickclephas.kmp:kmp-observableviewmodel-core:1.0.0-BETA-8")
}

// Shared ViewModel
open class SharedViewModel : KMPViewModel() {
    private val _uiState = MutableStateFlow(UiState())
    val uiState = _uiState.asStateFlow()
}
```

```swift
// Swift -- automatically @Published via KMP-ObservableViewModel
@ObservableViewModel
class IOSViewModel: SharedViewModel {
    // uiState is automatically observable in SwiftUI
}
```

## MVI Pattern (Model-View-Intent)

For complex screens where predictable state transitions matter. Uses sealed interfaces for Intent, State, and Effect.

```kotlin
// Contract defines the screen's entire interaction surface
interface HomeContract {
    data class State(
        val items: List<Item> = emptyList(),
        val isLoading: Boolean = false,
        val error: String? = null
    )

    sealed interface Intent {
        data object LoadItems : Intent
        data class SelectItem(val id: String) : Intent
        data object Refresh : Intent
    }

    sealed interface Effect {
        data class NavigateToDetail(val id: String) : Effect
        data class ShowToast(val message: String) : Effect
    }
}

// ViewModel with MVI
class HomeViewModel(
    private val getItemsUseCase: GetItemsUseCase
) : ViewModel() {

    private val _state = MutableStateFlow(HomeContract.State())
    val state: StateFlow<HomeContract.State> = _state.asStateFlow()

    private val _effects = Channel<HomeContract.Effect>(Channel.BUFFERED)
    val effects = _effects.receiveAsFlow()

    fun processIntent(intent: HomeContract.Intent) {
        when (intent) {
            is HomeContract.Intent.LoadItems -> loadItems()
            is HomeContract.Intent.SelectItem -> {
                viewModelScope.launch {
                    _effects.send(HomeContract.Effect.NavigateToDetail(intent.id))
                }
            }
            is HomeContract.Intent.Refresh -> loadItems()
        }
    }

    private fun loadItems() {
        viewModelScope.launch {
            _state.update { it.copy(isLoading = true) }
            getItemsUseCase().fold(
                onSuccess = { items ->
                    _state.update { it.copy(items = items, isLoading = false) }
                },
                onFailure = { error ->
                    _state.update { it.copy(error = error.message, isLoading = false) }
                }
            )
        }
    }
}
```

## Rules

- Use StateFlow for UI state. It always has a value and is the single source of truth for the screen.
- Use Channel or SharedFlow for one-time events (navigation, toasts, error dialogs). These should not be replayed on recomposition.
- Keep ViewModels in shared code (`commonMain`). Platform layers only observe and render.
- Use SKIE for iOS consumption of shared ViewModels. It eliminates all manual Flow bridging boilerplate.
- Prefer `collectAsStateWithLifecycle()` in Compose over `collectAsState()`. The lifecycle-aware variant pauses collection when the UI is not visible.
- Use MVI for complex screens with many user interactions. For simple screens, a plain ViewModel with StateFlow is sufficient.
- Never expose MutableStateFlow publicly from a ViewModel. Always expose the read-only StateFlow via `asStateFlow()`.
- Inject ViewModels via Koin using `koinViewModel()` in Compose. This integrates with the Compose lifecycle and handles scoping correctly.
