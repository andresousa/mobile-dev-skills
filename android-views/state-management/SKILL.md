---
name: android-views-state-management
description: |
  State management with ViewModel, StateFlow, Channel for one-time events, SavedStateHandle
  for process death survival, combine/stateIn for derived state, and shared ViewModels.
  Trigger: state, ViewModel, LiveData, StateFlow, SavedStateHandle, process death,
  configuration change, UI state, events, side effects, repeatOnLifecycle, Channel
metadata:
  version: 1.0.0
  platform: android-views
  category: state-management
---

# State Management -- ViewModel, StateFlow, SavedStateHandle

## StateFlow as Primary State Holder

```kotlin
@HiltViewModel
class ProductListViewModel @Inject constructor(
    private val getProductsUseCase: GetProductsUseCase,
    private val deleteProductUseCase: DeleteProductUseCase,
    private val savedStateHandle: SavedStateHandle
) : ViewModel() {

    // Restore search query across process death
    private val searchQuery = savedStateHandle.getStateFlow("searchQuery", "")

    private val _uiState = MutableStateFlow(ProductListUiState())
    val uiState: StateFlow<ProductListUiState> = _uiState.asStateFlow()

    // One-time events via Channel
    private val _events = Channel<ProductListEvent>(Channel.BUFFERED)
    val events: Flow<ProductListEvent> = _events.receiveAsFlow()

    init {
        loadProducts()
        observeSearchQuery()
    }

    fun onSearchQueryChanged(query: String) {
        savedStateHandle["searchQuery"] = query
    }

    fun onProductClicked(productId: String) {
        viewModelScope.launch {
            _events.send(ProductListEvent.NavigateToDetail(productId))
        }
    }

    fun onRetryClicked() {
        loadProducts()
    }

    fun onDeleteClicked(productId: String) {
        viewModelScope.launch {
            _uiState.update { it.copy(deletingId = productId) }
            try {
                deleteProductUseCase(productId)
                _events.send(ProductListEvent.ShowSnackbar("Product deleted"))
            } catch (e: Exception) {
                _events.send(ProductListEvent.ShowSnackbar("Delete failed: ${e.message}"))
            } finally {
                _uiState.update { it.copy(deletingId = null) }
            }
        }
    }

    private fun loadProducts() {
        viewModelScope.launch {
            _uiState.update { it.copy(isLoading = true, error = null) }
            getProductsUseCase()
                .catch { e ->
                    _uiState.update { it.copy(isLoading = false, error = e.message) }
                }
                .collect { products ->
                    _uiState.update { it.copy(isLoading = false, products = products) }
                }
        }
    }

    private fun observeSearchQuery() {
        viewModelScope.launch {
            searchQuery
                .debounce(300)
                .distinctUntilChanged()
                .collectLatest { query ->
                    _uiState.update { it.copy(filteredQuery = query) }
                }
        }
    }
}

// UI state -- single immutable data class
data class ProductListUiState(
    val isLoading: Boolean = false,
    val products: List<Product> = emptyList(),
    val error: String? = null,
    val filteredQuery: String = "",
    val deletingId: String? = null
) {
    // Derived property -- no need to maintain separately
    val filteredProducts: List<Product>
        get() = if (filteredQuery.isBlank()) products
                else products.filter { it.name.contains(filteredQuery, ignoreCase = true) }
}

// One-time events
sealed interface ProductListEvent {
    data class NavigateToDetail(val productId: String) : ProductListEvent
    data class ShowSnackbar(val message: String) : ProductListEvent
}
```

## Collecting State in Fragments

```kotlin
@AndroidEntryPoint
class ProductListFragment :
    BaseFragment<FragmentProductListBinding>(FragmentProductListBinding::inflate) {

    private val viewModel: ProductListViewModel by viewModels()
    private val adapter = ProductAdapter(
        onClick = { viewModel.onProductClicked(it.id) },
        onDelete = { viewModel.onDeleteClicked(it.id) }
    )

    override fun onViewCreated(view: View, savedInstanceState: Bundle?) {
        super.onViewCreated(view, savedInstanceState)
        binding.recyclerView.adapter = adapter
        binding.searchInput.doAfterTextChanged { text ->
            viewModel.onSearchQueryChanged(text?.toString().orEmpty())
        }
        binding.retryButton.setOnClickListener { viewModel.onRetryClicked() }

        collectState()
        collectEvents()
    }

    private fun collectState() {
        // CRITICAL: use repeatOnLifecycle to be lifecycle-aware
        viewLifecycleOwner.lifecycleScope.launch {
            viewLifecycleOwner.repeatOnLifecycle(Lifecycle.State.STARTED) {
                viewModel.uiState.collect { state ->
                    binding.progressBar.isVisible = state.isLoading
                    binding.errorGroup.isVisible = state.error != null
                    binding.errorText.text = state.error
                    binding.recyclerView.isVisible = !state.isLoading && state.error == null
                    adapter.submitList(state.filteredProducts)
                }
            }
        }
    }

    private fun collectEvents() {
        viewLifecycleOwner.lifecycleScope.launch {
            viewLifecycleOwner.repeatOnLifecycle(Lifecycle.State.STARTED) {
                viewModel.events.collect { event ->
                    when (event) {
                        is ProductListEvent.NavigateToDetail -> {
                            val action = ProductListFragmentDirections
                                .actionProductListToDetail(event.productId)
                            findNavController().navigate(action)
                        }
                        is ProductListEvent.ShowSnackbar -> {
                            Snackbar.make(binding.root, event.message, Snackbar.LENGTH_SHORT).show()
                        }
                    }
                }
            }
        }
    }
}
```

## Extension for Cleaner Collection

```kotlin
// Reusable extension -- add to your :core:ui module
fun <T> Fragment.collectLatestLifecycleFlow(
    flow: Flow<T>,
    collect: suspend (T) -> Unit
) {
    viewLifecycleOwner.lifecycleScope.launch {
        viewLifecycleOwner.repeatOnLifecycle(Lifecycle.State.STARTED) {
            flow.collectLatest(collect)
        }
    }
}

// Usage becomes clean
override fun onViewCreated(view: View, savedInstanceState: Bundle?) {
    super.onViewCreated(view, savedInstanceState)

    collectLatestLifecycleFlow(viewModel.uiState) { state ->
        renderState(state)
    }

    collectLatestLifecycleFlow(viewModel.events) { event ->
        handleEvent(event)
    }
}
```

## SavedStateHandle for Process Death

```kotlin
@HiltViewModel
class FormViewModel @Inject constructor(
    private val savedStateHandle: SavedStateHandle
) : ViewModel() {

    // These survive process death automatically
    var title: String
        get() = savedStateHandle["title"] ?: ""
        set(value) { savedStateHandle["title"] = value }

    var description: String
        get() = savedStateHandle["description"] ?: ""
        set(value) { savedStateHandle["description"] = value }

    // StateFlow backed by SavedStateHandle
    val selectedCategory: StateFlow<String> =
        savedStateHandle.getStateFlow("category", "general")

    fun onCategorySelected(category: String) {
        savedStateHandle["category"] = category
    }

    // Works with SafeArgs arguments too
    private val itemId: String = savedStateHandle["itemId"]
        ?: throw IllegalStateException("itemId required")
}
```

## Combining Multiple Flows

```kotlin
@HiltViewModel
class DashboardViewModel @Inject constructor(
    private val userRepository: UserRepository,
    private val statsRepository: StatsRepository,
    private val notificationRepository: NotificationRepository
) : ViewModel() {

    val uiState: StateFlow<DashboardUiState> = combine(
        userRepository.currentUser,
        statsRepository.dailyStats,
        notificationRepository.unreadCount
    ) { user, stats, unreadCount ->
        DashboardUiState(
            userName = user?.displayName ?: "Guest",
            stats = stats,
            unreadNotifications = unreadCount
        )
    }.stateIn(
        scope = viewModelScope,
        started = SharingStarted.WhileSubscribed(5_000), // 5s stop delay
        initialValue = DashboardUiState()
    )
}
```

## Shared ViewModel Between Fragments

```kotlin
// Scoped to the Activity -- both fragments share this
@HiltViewModel
class SharedCartViewModel @Inject constructor(
    private val cartRepository: CartRepository
) : ViewModel() {

    private val _cartItems = MutableStateFlow<List<CartItem>>(emptyList())
    val cartItems: StateFlow<List<CartItem>> = _cartItems.asStateFlow()

    fun addToCart(item: CartItem) {
        _cartItems.update { current -> current + item }
    }
}

// Fragment A -- scoped to activity
class CatalogFragment : Fragment() {
    private val sharedCart: SharedCartViewModel by activityViewModels()

    fun onAddToCart(product: Product) {
        sharedCart.addToCart(CartItem(product.id, 1))
    }
}

// Fragment B -- same instance
class CartFragment : Fragment() {
    private val sharedCart: SharedCartViewModel by activityViewModels()

    override fun onViewCreated(view: View, savedInstanceState: Bundle?) {
        collectLatestLifecycleFlow(sharedCart.cartItems) { items ->
            adapter.submitList(items)
        }
    }
}

// For nav-graph-scoped sharing (smaller scope than activity):
class CheckoutFragment : Fragment() {
    private val checkoutVm: CheckoutViewModel by navGraphViewModels(R.id.checkout_graph) {
        defaultViewModelProviderFactory
    }
}
```

## Rules

- DO use `StateFlow` over `LiveData` for new code -- it has better null safety, operators, and testing support.
- DO use `repeatOnLifecycle(Lifecycle.State.STARTED)` when collecting flows in Fragments -- it stops collection when the view is not visible, preventing crashes and wasted work.
- DO use `SharingStarted.WhileSubscribed(5_000)` with `stateIn` -- the 5-second delay avoids restarting on quick config changes like rotation.
- DO use `Channel` with `receiveAsFlow()` for one-time events (navigation, snackbars) -- StateFlow replays the last value which causes repeated navigation.
- DO use `SavedStateHandle` for any state that must survive process death (form inputs, scroll position, selected filters).
- DO use `update {}` on MutableStateFlow for thread-safe atomic updates.
- DON'T collect flows in `onStart`/`onResume` without lifecycle awareness -- it leaks coroutines.
- DON'T use `SharedFlow(replay=1)` as a replacement for state -- use `StateFlow`.
- DON'T use `GlobalScope.launch` to collect flows -- it survives the lifecycle and causes leaks.
- DON'T store View references or Context in ViewModels.
- DON'T use `viewLifecycleOwner` in `onCreate` -- the view lifecycle doesn't exist yet, only use it from `onViewCreated` onward.
- DON'T emit to `_events` Channel from `init {}` -- the collector may not be ready yet.
