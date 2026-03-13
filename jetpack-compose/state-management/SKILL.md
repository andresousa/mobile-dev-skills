---
name: state-management
description: When managing UI state, handling side effects, or connecting ViewModels. Use when the user says "state," "remember," "StateFlow," "LaunchedEffect," "side effect," "derivedStateOf," or "state hoisting."
metadata:
  version: 1.0.0
  platform: jetpack-compose
---

# State Management

Patterns for managing state in Jetpack Compose, from local composable state to ViewModel-backed flows and side effects.

## Local State -- remember and mutableStateOf

```kotlin
@Composable
fun Counter() {
    var count by remember { mutableIntStateOf(0) }

    Button(onClick = { count++ }) {
        Text("Count: $count")
    }
}
```

`remember` survives recomposition but not configuration changes. Use `rememberSaveable` to persist through config changes and process death:

```kotlin
var text by rememberSaveable { mutableStateOf("") }
```

Use the typed state primitives when possible for better performance:

| Type | Function |
|------|----------|
| Int | `mutableIntStateOf()` |
| Long | `mutableLongStateOf()` |
| Float | `mutableFloatStateOf()` |
| Double | `mutableDoubleStateOf()` |
| Any object | `mutableStateOf()` |

## State Hoisting Pattern

Separate stateless composables (display + callbacks) from stateful wrappers (own the state):

```kotlin
// Stateless -- receives state, emits events
@Composable
fun SearchBar(
    query: String,
    onQueryChange: (String) -> Unit,
    modifier: Modifier = Modifier
) {
    OutlinedTextField(
        value = query,
        onValueChange = onQueryChange,
        modifier = modifier
    )
}

// Stateful wrapper -- owns the state
@Composable
fun SearchBarStateful() {
    var query by rememberSaveable { mutableStateOf("") }
    SearchBar(query = query, onQueryChange = { query = it })
}
```

The stateless version is previewable and testable. Hoist state to the lowest common ancestor that needs it.

## ViewModel + StateFlow

For screen-level state, use a ViewModel with MutableStateFlow:

```kotlin
@HiltViewModel
class SearchViewModel @Inject constructor(
    private val searchUseCase: SearchUseCase
) : ViewModel() {

    data class UiState(
        val query: String = "",
        val results: List<Item> = emptyList(),
        val isLoading: Boolean = false,
        val error: String? = null
    )

    private val _uiState = MutableStateFlow(UiState())
    val uiState: StateFlow<UiState> = _uiState.asStateFlow()

    fun onQueryChange(query: String) {
        _uiState.update { it.copy(query = query) }
    }

    fun search() {
        viewModelScope.launch {
            _uiState.update { it.copy(isLoading = true) }
            searchUseCase(_uiState.value.query)
                .onSuccess { results ->
                    _uiState.update { it.copy(results = results, isLoading = false, error = null) }
                }
                .onFailure { e ->
                    _uiState.update { it.copy(isLoading = false, error = e.message) }
                }
        }
    }
}
```

Collect in Compose with lifecycle awareness:

```kotlin
@Composable
fun SearchScreen(viewModel: SearchViewModel = hiltViewModel()) {
    val uiState by viewModel.uiState.collectAsStateWithLifecycle()

    SearchContent(
        uiState = uiState,
        onQueryChange = viewModel::onQueryChange,
        onSearch = viewModel::search
    )
}
```

Always use `collectAsStateWithLifecycle()` from `androidx.lifecycle:lifecycle-runtime-compose`. It stops collection when the UI is in the background, preventing unnecessary work and crashes from updating invisible UI.

## derivedStateOf

Use `derivedStateOf` when a value is computed from other state and you want to avoid recomposition unless the derived result actually changes:

```kotlin
@Composable
fun ItemList(items: List<Item>) {
    val sortedItems by remember(items) {
        derivedStateOf { items.sortedBy { it.name } }
    }

    LazyColumn {
        items(sortedItems) { item ->
            Text(item.name)
        }
    }
}
```

A common use case is enabling a button only when form input is valid:

```kotlin
val isSubmitEnabled by remember {
    derivedStateOf { email.isNotBlank() && password.length >= 8 }
}
```

## snapshotFlow

Convert Compose State into a Flow for debouncing, filtering, or other Flow operations:

```kotlin
@Composable
fun SearchWithDebounce(viewModel: SearchViewModel = hiltViewModel()) {
    var query by rememberSaveable { mutableStateOf("") }

    LaunchedEffect(Unit) {
        snapshotFlow { query }
            .debounce(300)
            .filter { it.length >= 2 }
            .distinctUntilChanged()
            .collectLatest { viewModel.search(it) }
    }

    OutlinedTextField(value = query, onValueChange = { query = it })
}
```

## Side Effects

### LaunchedEffect

Runs a suspend function when a key changes. Cancels and relaunches when keys change:

```kotlin
@Composable
fun UserProfile(userId: String) {
    var user by remember { mutableStateOf<User?>(null) }

    LaunchedEffect(userId) {
        user = api.getUser(userId)  // re-fetches when userId changes
    }

    user?.let { Text(it.name) }
}
```

### DisposableEffect

For effects that need cleanup (listeners, callbacks, registrations):

```kotlin
@Composable
fun LocationTracker(onLocationUpdate: (Location) -> Unit) {
    val context = LocalContext.current

    DisposableEffect(Unit) {
        val locationManager = context.getSystemService(Context.LOCATION_SERVICE) as LocationManager
        val listener = LocationListener { location -> onLocationUpdate(location) }
        locationManager.requestLocationUpdates(LocationManager.GPS_PROVIDER, 1000L, 0f, listener)

        onDispose {
            locationManager.removeUpdates(listener)
        }
    }
}
```

### SideEffect

Runs after every successful recomposition. Use for publishing Compose state to non-Compose code:

```kotlin
@Composable
fun AnalyticsScreen(screenName: String) {
    val analytics = LocalAnalytics.current

    SideEffect {
        analytics.setCurrentScreen(screenName)
    }
}
```

### rememberCoroutineScope

Get a coroutine scope tied to the composable's lifecycle, for launching coroutines from callbacks:

```kotlin
@Composable
fun SnackbarDemo(snackbarHostState: SnackbarHostState) {
    val scope = rememberCoroutineScope()

    Button(onClick = {
        scope.launch {
            snackbarHostState.showSnackbar("Action completed")
        }
    }) {
        Text("Show Snackbar")
    }
}
```

### rememberUpdatedState

Capture the latest value of a parameter inside a long-lived effect without restarting the effect:

```kotlin
@Composable
fun Timer(onTimeout: () -> Unit) {
    val currentOnTimeout by rememberUpdatedState(onTimeout)

    LaunchedEffect(Unit) {
        delay(5000)
        currentOnTimeout()  // always calls the latest callback
    }
}
```

## Side Effect Decision Guide

| Need | Use |
|------|-----|
| Run suspend code when key changes | `LaunchedEffect(key)` |
| Setup + cleanup (listeners, observers) | `DisposableEffect(key)` |
| Publish state to non-Compose system after recomposition | `SideEffect` |
| Launch coroutine from a callback | `rememberCoroutineScope()` |
| Keep callback reference fresh in a long-lived effect | `rememberUpdatedState()` |
| Convert Compose state to Flow | `snapshotFlow { }` |

## Rules

- Use `rememberSaveable` for state that must survive configuration changes -- `remember` alone does not persist
- Always collect StateFlow with `collectAsStateWithLifecycle`, not `collectAsState`
- Use `derivedStateOf` only when the derived computation is expensive or the source changes more often than the result -- do not wrap trivial expressions
- Use `LaunchedEffect(Unit)` for one-time setup; use `LaunchedEffect(key)` when the effect depends on a changing value
- Every `DisposableEffect` must have a matching `onDispose` block that cleans up resources
- Do not call suspend functions directly in composition -- use `LaunchedEffect` or `rememberCoroutineScope`
- Hoist state to the lowest common ancestor, not to the top of the tree
- Use a single `UiState` data class per ViewModel rather than multiple individual StateFlow fields
- Prefer `MutableStateFlow.update {}` over direct `.value =` assignment to avoid lost updates under concurrency
