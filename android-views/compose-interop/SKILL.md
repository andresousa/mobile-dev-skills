---
name: Compose Interop
description: >
  Use when embedding Jetpack Compose UI inside XML layouts or Fragments, or when wrapping
  legacy Views inside Compose. Enables incremental Compose migration without a full rewrite.
  Triggers: compose interop, composeview, androidview, migrate to compose, compose in fragment,
  jetpack compose migration, hybrid ui, compose inside xml, viewcompositionstrategy.
metadata:
  version: "1.0"
  platform: android-views
  category: architecture
---

# Compose Interop — Android Views

## ComposeView in XML Layout

```xml
<!-- fragment_home.xml -->
<LinearLayout
    xmlns:android="http://schemas.android.com/apk/res/android"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    android:orientation="vertical">

    <!-- Existing XML views stay as-is -->
    <TextView
        android:id="@+id/titleText"
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:text="@string/app_title" />

    <!-- New Compose UI embedded here -->
    <androidx.compose.ui.platform.ComposeView
        android:id="@+id/composeView"
        android:layout_width="match_parent"
        android:layout_height="0dp"
        android:layout_weight="1" />

</LinearLayout>
```

```kotlin
class HomeFragment : Fragment() {
    private lateinit var binding: FragmentHomeBinding

    override fun onCreateView(inflater: LayoutInflater, container: ViewGroup?, savedInstanceState: Bundle?): View {
        binding = FragmentHomeBinding.inflate(inflater, container, false)
        return binding.root
    }

    override fun onViewCreated(view: View, savedInstanceState: Bundle?) {
        super.onViewCreated(view, savedInstanceState)

        binding.composeView.apply {
            // Important: match Fragment's lifecycle so Compose disposes correctly
            setViewCompositionStrategy(ViewCompositionStrategy.DisposeOnViewTreeLifecycleDestroyed)
            setContent {
                MaterialTheme {
                    UserListScreen(viewModel = viewModel())
                }
            }
        }
    }
}
```

## ViewCompositionStrategy — Choosing Correctly

```kotlin
// For Fragments (most common)
setViewCompositionStrategy(ViewCompositionStrategy.DisposeOnViewTreeLifecycleDestroyed)
// Disposes when Fragment view is destroyed (onDestroyView).
// Prevents composition from lingering past the Fragment view lifecycle.

// For RecyclerView items or views that are pooled/reused
setViewCompositionStrategy(ViewCompositionStrategy.DisposeOnDetachedFromWindowOrReleasedFromPool)
// Correct for views that get recycled — avoids memory leaks in ViewPool.

// Default (if you don't set it)
// DisposeOnDetachedFromWindow — fine for Activities, wrong for Fragments
```

## Compose Screen as a Full Fragment

```kotlin
class FeedFragment : Fragment() {
    // Entire Fragment UI is Compose — no XML layout needed
    override fun onCreateView(
        inflater: LayoutInflater,
        container: ViewGroup?,
        savedInstanceState: Bundle?,
    ): View = ComposeView(requireContext()).apply {
        setViewCompositionStrategy(ViewCompositionStrategy.DisposeOnViewTreeLifecycleDestroyed)
        setContent {
            AppTheme {
                FeedScreen(
                    viewModel = viewModel<FeedViewModel>(),
                    onArticleClick = { id ->
                        findNavController().navigate(
                            FeedFragmentDirections.actionFeedToDetail(id)
                        )
                    }
                )
            }
        }
    }
}
```

## Shared ViewModel Between Views and Compose

```kotlin
// Same ViewModel works in both worlds — no changes needed

@HiltViewModel
class FeedViewModel @Inject constructor(
    private val repository: FeedRepository,
) : ViewModel() {
    val articles = repository.getArticles()
        .stateIn(viewModelScope, SharingStarted.WhileSubscribed(5_000), emptyList())
}

// In XML Fragment
viewLifecycleOwner.lifecycleScope.launch {
    repeatOnLifecycle(Lifecycle.State.STARTED) {
        viewModel.articles.collect { articles ->
            adapter.submitList(articles)  // ViewBinding + RecyclerView
        }
    }
}

// In Compose screen within the same app
@Composable
fun FeedScreen(viewModel: FeedViewModel = viewModel()) {
    val articles by viewModel.articles.collectAsStateWithLifecycle()
    LazyColumn {
        items(articles) { ArticleItem(it) }
    }
}
```

## AndroidView — Wrapping a Legacy View in Compose

```kotlin
// Use when a View doesn't have a Compose equivalent
@Composable
fun LegacyMapView(modifier: Modifier = Modifier) {
    AndroidView(
        factory = { context ->
            MapView(context).apply {
                onCreate(Bundle())
                onResume()
            }
        },
        modifier = modifier,
        update = { mapView ->
            // Called when recomposition occurs — update the view here
            mapView.getMapAsync { googleMap ->
                googleMap.moveCamera(CameraUpdateFactory.newLatLng(defaultLocation))
            }
        },
        onRelease = { mapView ->
            mapView.onDestroy()
        }
    )
}
```

## Navigation Between Views and Compose Screens

```kotlin
// Compose screen triggers Views-layer navigation via NavController
@Composable
fun ProductScreen(
    onAddToCart: (String) -> Unit,
    onCheckout: () -> Unit,
) {
    // ...
    Button(onClick = onCheckout) { Text("Checkout") }
}

// Fragment wires up the NavController callbacks
class ProductFragment : Fragment() {
    override fun onCreateView(...): View = ComposeView(requireContext()).apply {
        setViewCompositionStrategy(ViewCompositionStrategy.DisposeOnViewTreeLifecycleDestroyed)
        setContent {
            ProductScreen(
                onAddToCart = { id -> viewModel.addToCart(id) },
                onCheckout = {
                    findNavController().navigate(R.id.action_product_to_checkout)
                }
            )
        }
    }
}
```

## Incremental Migration Strategy

```
Phase 1 — Leaf screens first (lowest risk)
  Pick screens with no children navigating back to them.
  Replace Fragment XML layout with ComposeView.
  Keep Fragment shell for Nav Component integration.

Phase 2 — Feature screens
  Convert feature screens to full Compose fragments.
  Keep shared ViewModels — no changes needed.
  Navigation graph stays in XML.

Phase 3 — Navigation
  Migrate to Compose Navigation (optional — only if team wants single nav system).
  Replace NavHostFragment with ComposeView hosting NavHost.
  Final step — do this last when all screens are Compose.
```

## Rules

- **DO** use `DisposeOnViewTreeLifecycleDestroyed` in Fragments — the default causes leaks
- **DO** share ViewModels across Views and Compose — no migration of state logic needed
- **DO** migrate leaf screens first — they have no downstream navigation dependencies
- **DO** keep navigation in the Fragment (via NavController) when embedding Compose in Fragments
- **DO** use `AndroidView` for Maps, WebViews, Charts that lack Compose equivalents
- **DON'T** call `setContent` multiple times on the same `ComposeView` — set it once in `onViewCreated`
- **DON'T** mix Compose Navigation and Fragment Navigation until all screens are migrated
- **DON'T** use `DisposeOnDetachedFromWindow` in Fragments — it's the wrong lifecycle
