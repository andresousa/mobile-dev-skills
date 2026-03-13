---
name: performance
description: When optimizing performance, RecyclerView lists, or memory. Use when the user says "performance," "RecyclerView," "ListAdapter," "DiffUtil," "ViewHolder," "leak," "memory," "LeakCanary," "baseline profile," "startup," "layout optimization," "overdraw," "ViewStub," or "merge tag."
metadata:
  version: 1.0.0
  platform: android-views
  category: performance
---

# Performance — RecyclerView, Layout, Memory, Startup

Measure before optimizing. Use Layout Inspector, Systrace, and Compose compiler metrics to identify real bottlenecks. RecyclerView is the most performance-critical component in Views apps — get DiffUtil right and most list performance issues disappear.

## RecyclerView with ListAdapter and DiffUtil

ListAdapter handles DiffUtil on a background thread automatically. Always use it instead of raw RecyclerView.Adapter with notifyDataSetChanged().

```kotlin
data class Product(
    val id: String,
    val name: String,
    val price: Double,
    val imageUrl: String
)

class ProductAdapter(
    private val onClick: (Product) -> Unit,
    private val onDelete: (Product) -> Unit
) : ListAdapter<Product, ProductAdapter.ViewHolder>(ProductDiffCallback) {

    private object ProductDiffCallback : DiffUtil.ItemCallback<Product>() {
        override fun areItemsTheSame(oldItem: Product, newItem: Product): Boolean =
            oldItem.id == newItem.id  // Identity check

        override fun areContentsTheSame(oldItem: Product, newItem: Product): Boolean =
            oldItem == newItem  // Content check (data class equals)
    }

    override fun onCreateViewHolder(parent: ViewGroup, viewType: Int): ViewHolder {
        val binding = ItemProductBinding.inflate(
            LayoutInflater.from(parent.context), parent, false
        )
        return ViewHolder(binding)
    }

    override fun onBindViewHolder(holder: ViewHolder, position: Int) {
        holder.bind(getItem(position))
    }

    inner class ViewHolder(
        private val binding: ItemProductBinding
    ) : RecyclerView.ViewHolder(binding.root) {

        init {
            binding.root.setOnClickListener {
                val pos = bindingAdapterPosition
                if (pos != RecyclerView.NO_POSITION) onClick(getItem(pos))
            }
            binding.deleteButton.setOnClickListener {
                val pos = bindingAdapterPosition
                if (pos != RecyclerView.NO_POSITION) onDelete(getItem(pos))
            }
        }

        fun bind(product: Product) {
            binding.nameText.text = product.name
            binding.priceText.text = "$${product.price}"
            binding.productImage.load(product.imageUrl) {
                crossfade(true)
                placeholder(R.drawable.placeholder)
            }
        }
    }
}

// Usage in Fragment
adapter.submitList(newList)  // DiffUtil runs on background thread
```

## RecyclerView Optimization Techniques

```kotlin
private fun setupRecyclerView() {
    binding.recyclerView.apply {
        adapter = productAdapter
        layoutManager = LinearLayoutManager(requireContext())

        // Fixed size when RecyclerView dimensions don't depend on content
        setHasFixedSize(true)

        // Expand item view cache for smoother scrolling
        setItemViewCacheSize(20)

        // Prefetch items for nested RecyclerViews
        (layoutManager as LinearLayoutManager).initialPrefetchItemCount = 4

        // Shared pool for multiple RecyclerViews with same item types
        recycledViewPool = sharedPool

        addItemDecoration(
            MaterialDividerItemDecoration(requireContext(), LinearLayoutManager.VERTICAL).apply {
                isLastItemDecorated = false
            }
        )
    }
}

// Nested RecyclerViews share a RecycledViewPool
class ParentAdapter : ListAdapter<Category, ParentAdapter.ViewHolder>(...) {
    private val sharedPool = RecyclerView.RecycledViewPool()

    inner class ViewHolder(binding: ItemCategoryBinding) : RecyclerView.ViewHolder(binding.root) {
        val childRecyclerView = binding.childRecyclerView.apply {
            setRecycledViewPool(sharedPool)
            setHasFixedSize(true)
        }
    }
}
```

## Multiple View Types

```kotlin
sealed interface FeedItem {
    data class ProductItem(val product: Product) : FeedItem
    data class AdItem(val ad: Ad) : FeedItem
    data class HeaderItem(val title: String) : FeedItem
}

class FeedAdapter : ListAdapter<FeedItem, RecyclerView.ViewHolder>(FeedDiffCallback) {

    companion object {
        private const val TYPE_PRODUCT = 0
        private const val TYPE_AD = 1
        private const val TYPE_HEADER = 2
    }

    override fun getItemViewType(position: Int): Int = when (getItem(position)) {
        is FeedItem.ProductItem -> TYPE_PRODUCT
        is FeedItem.AdItem -> TYPE_AD
        is FeedItem.HeaderItem -> TYPE_HEADER
    }

    override fun onCreateViewHolder(parent: ViewGroup, viewType: Int): RecyclerView.ViewHolder {
        val inflater = LayoutInflater.from(parent.context)
        return when (viewType) {
            TYPE_PRODUCT -> ProductViewHolder(ItemProductBinding.inflate(inflater, parent, false))
            TYPE_AD -> AdViewHolder(ItemAdBinding.inflate(inflater, parent, false))
            TYPE_HEADER -> HeaderViewHolder(ItemHeaderBinding.inflate(inflater, parent, false))
            else -> throw IllegalArgumentException("Unknown view type: $viewType")
        }
    }

    override fun onBindViewHolder(holder: RecyclerView.ViewHolder, position: Int) {
        when (val item = getItem(position)) {
            is FeedItem.ProductItem -> (holder as ProductViewHolder).bind(item.product)
            is FeedItem.AdItem -> (holder as AdViewHolder).bind(item.ad)
            is FeedItem.HeaderItem -> (holder as HeaderViewHolder).bind(item.title)
        }
    }
}
```

## Layout Optimization — Flat Hierarchies with ConstraintLayout

```xml
<!-- GOOD: Flat with ConstraintLayout -->
<androidx.constraintlayout.widget.ConstraintLayout
    android:layout_width="match_parent"
    android:layout_height="wrap_content">

    <ImageView android:id="@+id/icon"
        android:layout_width="48dp"
        android:layout_height="48dp"
        app:layout_constraintStart_toStartOf="parent"
        app:layout_constraintTop_toTopOf="parent" />

    <TextView android:id="@+id/title"
        android:layout_width="0dp"
        android:layout_height="wrap_content"
        app:layout_constraintStart_toEndOf="@id/icon"
        app:layout_constraintEnd_toStartOf="@id/action"
        app:layout_constraintTop_toTopOf="@id/icon" />

    <Button android:id="@+id/action"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        app:layout_constraintEnd_toEndOf="parent"
        app:layout_constraintTop_toTopOf="parent" />
</androidx.constraintlayout.widget.ConstraintLayout>
```

## ViewStub for Lazy Inflation

```xml
<ViewStub
    android:id="@+id/errorStub"
    android:layout="@layout/layout_error"
    android:layout_width="match_parent"
    android:layout_height="wrap_content" />
```

```kotlin
private fun showError(message: String) {
    val errorView = binding.errorStub.inflate()
    errorView.findViewById<TextView>(R.id.errorMessage).text = message
}
```

## merge Tag to Reduce Nesting

```xml
<!-- layout_toolbar_content.xml -->
<merge xmlns:android="http://schemas.android.com/apk/res/android">
    <ImageView android:id="@+id/logo" ... />
    <TextView android:id="@+id/title" ... />
</merge>
```

## LeakCanary Setup

```kotlin
// build.gradle.kts — only in debug builds
dependencies {
    debugImplementation("com.squareup.leakcanary:leakcanary-android:2.14")
}
// No code changes needed — LeakCanary auto-initializes via ContentProvider
```

### Common Leak Patterns and Fixes

```kotlin
// LEAK: Handler holds reference to Activity
class MyActivity : AppCompatActivity() {
    private val handler = Handler(Looper.getMainLooper())
    private val runnable = Runnable { updateUI() }

    override fun onDestroy() {
        super.onDestroy()
        handler.removeCallbacks(runnable)  // Fix: remove callbacks
    }
}

// LEAK: Anonymous listener holds Fragment reference
// Fix: use viewLifecycleOwner scope
override fun onViewCreated(view: View, savedInstanceState: Bundle?) {
    viewLifecycleOwner.lifecycleScope.launch {
        delay(5000)
        binding.text.text = "Updated"  // Safe — cancelled on view destroy
    }
}
```

## Baseline Profiles

```kotlin
// build.gradle.kts
dependencies {
    implementation("androidx.profileinstaller:profileinstaller:1.4.1")
    baselineProfile(project(":baselineprofile"))
}

// :baselineprofile module
@RunWith(AndroidJUnit4::class)
@LargeTest
class BaselineProfileGenerator {

    @get:Rule
    val rule = BaselineProfileRule()

    @Test
    fun generateBaselineProfile() {
        rule.collect(
            packageName = "com.example.myapp",
            maxIterations = 5
        ) {
            pressHome()
            startActivityAndWait()
            device.findObject(By.res("recyclerView"))?.also {
                it.setGestureMargin(device.displayWidth / 5)
                it.fling(Direction.DOWN)
                it.fling(Direction.UP)
            }
            device.findObject(By.text("Widget"))?.click()
            device.waitForIdle()
            device.pressBack()
        }
    }
}
```

## App Startup Library

```kotlin
class AnalyticsInitializer : Initializer<Analytics> {
    override fun create(context: Context): Analytics = Analytics.init(context)
    override fun dependencies(): List<Class<out Initializer<*>>> = emptyList()
}

class TimberInitializer : Initializer<Unit> {
    override fun create(context: Context) {
        if (BuildConfig.DEBUG) Timber.plant(Timber.DebugTree())
    }
    override fun dependencies(): List<Class<out Initializer<*>>> = emptyList()
}
```

```xml
<!-- AndroidManifest.xml -->
<provider
    android:name="androidx.startup.InitializationProvider"
    android:authorities="${applicationId}.androidx-startup"
    android:exported="false"
    tools:node="merge">
    <meta-data
        android:name="com.example.AnalyticsInitializer"
        android:value="androidx.startup" />
    <meta-data
        android:name="com.example.TimberInitializer"
        android:value="androidx.startup" />
</provider>
```

## Rules

- DO use `ListAdapter` with `DiffUtil.ItemCallback` instead of `RecyclerView.Adapter` with `notifyDataSetChanged()`.
- DO use `bindingAdapterPosition` (not `adapterPosition`) in click listeners — it returns `NO_POSITION` during animation.
- DO set click listeners in `init {}` of ViewHolder, not in `onBindViewHolder` — avoids allocating new listener objects on every bind.
- DO use `ConstraintLayout` to keep layout hierarchies flat (ideally under 3 levels deep).
- DO use `ViewStub` for views that are rarely shown (error states, empty states).
- DO use `setHasFixedSize(true)` when the RecyclerView dimensions don't change with content.
- DO use `SharedRecycledViewPool` for nested RecyclerViews with the same item types.
- DO generate baseline profiles for startup-critical user journeys.
- DO use the App Startup library to control initialization order and defer non-critical work.
- DON'T call `notifyDataSetChanged()` — use `submitList()` with `ListAdapter` or specific `notifyItem*` methods.
- DON'T inflate views inside `onBindViewHolder` — all inflation belongs in `onCreateViewHolder`.
- DON'T use `wrap_content` for RecyclerView height in a ScrollView — it defeats recycling by measuring all items.
- DON'T create objects in `onDraw()` or `onBindViewHolder()` — pre-allocate in the constructor.
- DON'T use `LinearLayout` with weights inside RecyclerView items — it causes double measurement. Use `ConstraintLayout`.
- DON'T block the main thread during `Application.onCreate()` — defer non-critical initialization with App Startup.
