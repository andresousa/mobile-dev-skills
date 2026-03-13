---
name: android-views-navigation
description: |
  Navigation Component with SafeArgs, deep linking, bottom navigation, multi-module navigation,
  Fragment Result API, and dialog destinations for Android Views apps.
  Trigger: navigation, navigate, SafeArgs, deep link, back stack, bottom navigation,
  nav graph, fragment navigation, navigation component, drawer, dialog destination
metadata:
  version: 1.0.0
  platform: android-views
  category: navigation
---

# Navigation -- Navigation Component, SafeArgs, Deep Linking

## Setup

### build.gradle.kts (project level)

```kotlin
plugins {
    id("androidx.navigation.safeargs.kotlin") version libs.versions.navigation apply false
}
```

### build.gradle.kts (app module)

```kotlin
plugins {
    id("androidx.navigation.safeargs.kotlin")
}

dependencies {
    implementation(libs.navigation.fragment.ktx)  // 2.8+
    implementation(libs.navigation.ui.ktx)
}
```

## Navigation Graph (XML)

### res/navigation/nav_graph.xml

```xml
<?xml version="1.0" encoding="utf-8"?>
<navigation xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:app="http://schemas.android.com/apk/res-auto"
    android:id="@+id/nav_graph"
    app:startDestination="@id/homeFragment">

    <fragment
        android:id="@+id/homeFragment"
        android:name="com.example.ui.home.HomeFragment"
        android:label="@string/home"
        tools:layout="@layout/fragment_home">

        <action
            android:id="@+id/action_home_to_detail"
            app:destination="@id/detailFragment"
            app:enterAnim="@anim/slide_in_right"
            app:exitAnim="@anim/slide_out_left"
            app:popEnterAnim="@anim/slide_in_left"
            app:popExitAnim="@anim/slide_out_right" />
    </fragment>

    <fragment
        android:id="@+id/detailFragment"
        android:name="com.example.ui.detail.DetailFragment"
        android:label="@string/detail"
        tools:layout="@layout/fragment_detail">

        <argument
            android:name="itemId"
            app:argType="string" />

        <argument
            android:name="showEdit"
            app:argType="boolean"
            android:defaultValue="false" />

        <deepLink
            android:id="@+id/deepLinkDetail"
            app:uri="example://items/{itemId}" />
    </fragment>

    <!-- Nested graph for settings flow -->
    <navigation
        android:id="@+id/settings_graph"
        app:startDestination="@id/settingsFragment">

        <fragment
            android:id="@+id/settingsFragment"
            android:name="com.example.ui.settings.SettingsFragment"
            android:label="@string/settings" />
    </navigation>
</navigation>
```

## Activity Setup with NavHostFragment

### activity_main.xml

```xml
<?xml version="1.0" encoding="utf-8"?>
<androidx.constraintlayout.widget.ConstraintLayout
    xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:app="http://schemas.android.com/apk/res-auto"
    android:layout_width="match_parent"
    android:layout_height="match_parent">

    <androidx.fragment.app.FragmentContainerView
        android:id="@+id/nav_host_fragment"
        android:name="androidx.navigation.fragment.NavHostFragment"
        android:layout_width="0dp"
        android:layout_height="0dp"
        app:layout_constraintTop_toTopOf="parent"
        app:layout_constraintBottom_toTopOf="@id/bottom_nav"
        app:layout_constraintStart_toStartOf="parent"
        app:layout_constraintEnd_toEndOf="parent"
        app:defaultNavHost="true"
        app:navGraph="@navigation/nav_graph" />

    <com.google.android.material.bottomnavigation.BottomNavigationView
        android:id="@+id/bottom_nav"
        android:layout_width="0dp"
        android:layout_height="wrap_content"
        app:layout_constraintBottom_toBottomOf="parent"
        app:layout_constraintStart_toStartOf="parent"
        app:layout_constraintEnd_toEndOf="parent"
        app:menu="@menu/bottom_nav_menu" />

</androidx.constraintlayout.widget.ConstraintLayout>
```

### MainActivity.kt

```kotlin
@AndroidEntryPoint
class MainActivity : AppCompatActivity() {

    private lateinit var binding: ActivityMainBinding
    private lateinit var navController: NavController

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        binding = ActivityMainBinding.inflate(layoutInflater)
        setContentView(binding.root)

        val navHostFragment = supportFragmentManager
            .findFragmentById(R.id.nav_host_fragment) as NavHostFragment
        navController = navHostFragment.navController

        // Bottom navigation
        binding.bottomNav.setupWithNavController(navController)

        // Toolbar with up button
        val appBarConfig = AppBarConfiguration(
            topLevelDestinations = setOf(R.id.homeFragment, R.id.settingsFragment),
            fallbackOnNavigateUpListener = ::onSupportNavigateUp
        )
        setupActionBarWithNavController(navController, appBarConfig)

        // Hide bottom nav on detail screens
        navController.addOnDestinationChangedListener { _, destination, _ ->
            binding.bottomNav.isVisible = destination.id in setOf(
                R.id.homeFragment, R.id.settingsFragment
            )
        }
    }

    override fun onSupportNavigateUp(): Boolean =
        navController.navigateUp() || super.onSupportNavigateUp()
}
```

## SafeArgs Navigation

```kotlin
// Navigate with type-safe arguments
class HomeFragment : BaseFragment<FragmentHomeBinding>(FragmentHomeBinding::inflate) {

    private val viewModel: HomeViewModel by viewModels()

    private fun navigateToDetail(item: Item) {
        val action = HomeFragmentDirections.actionHomeToDetail(
            itemId = item.id,
            showEdit = true
        )
        findNavController().navigate(action)
    }
}

// Receive arguments in the destination
class DetailFragment : BaseFragment<FragmentDetailBinding>(FragmentDetailBinding::inflate) {

    private val args: DetailFragmentArgs by navArgs()
    private val viewModel: DetailViewModel by viewModels()

    override fun onViewCreated(view: View, savedInstanceState: Bundle?) {
        super.onViewCreated(view, savedInstanceState)
        val itemId = args.itemId       // String
        val showEdit = args.showEdit   // Boolean
        viewModel.loadItem(itemId)
    }
}
```

## Deep Linking

### AndroidManifest.xml

```xml
<activity android:name=".MainActivity"
    android:exported="true">
    <intent-filter>
        <action android:name="android.intent.action.MAIN" />
        <category android:name="android.intent.category.LAUNCHER" />
    </intent-filter>

    <!-- Deep link intent filter (auto-generated from nav graph) -->
    <nav-graph android:value="@navigation/nav_graph" />
</activity>
```

### Programmatic deep link handling

```kotlin
override fun onCreate(savedInstanceState: Bundle?) {
    super.onCreate(savedInstanceState)
    // ... setup ...
    handleDeepLink(intent)
}

override fun onNewIntent(intent: Intent) {
    super.onNewIntent(intent)
    handleDeepLink(intent)
}

private fun handleDeepLink(intent: Intent) {
    navController.handleDeepLink(intent)
}

// Creating a deep link PendingIntent (e.g., for notifications)
val pendingIntent = NavDeepLinkBuilder(context)
    .setGraph(R.navigation.nav_graph)
    .setDestination(R.id.detailFragment)
    .setArguments(bundleOf("itemId" to "abc123"))
    .createPendingIntent()
```

## Multi-Module Navigation

### Shared navigation module (:core:navigation)

```kotlin
object AppDestinations {
    const val DEEP_LINK_HOME = "example://home"
    const val DEEP_LINK_DETAIL = "example://items/{itemId}"
    const val DEEP_LINK_SETTINGS = "example://settings"
}
```

### Feature module navigates via deep links

```kotlin
// Feature module doesn't need to know about other feature modules
fun navigateToDetail(navController: NavController, itemId: String) {
    val uri = Uri.parse(AppDestinations.DEEP_LINK_DETAIL.replace("{itemId}", itemId))
    navController.navigate(uri)
}
```

## Navigate with Results (Fragment Result API)

```kotlin
// Fragment A -- listen for result
class HomeFragment : BaseFragment<FragmentHomeBinding>(FragmentHomeBinding::inflate) {

    override fun onViewCreated(view: View, savedInstanceState: Bundle?) {
        super.onViewCreated(view, savedInstanceState)

        setFragmentResultListener("editResult") { _, bundle ->
            val updatedId = bundle.getString("itemId")
            // Refresh data
        }
    }
}

// Fragment B -- send result back
class EditFragment : BaseFragment<FragmentEditBinding>(FragmentEditBinding::inflate) {

    private fun onSaveClicked() {
        setFragmentResult("editResult", bundleOf("itemId" to args.itemId))
        findNavController().popBackStack()
    }
}
```

## Dialog Destination

```xml
<!-- In nav_graph.xml -->
<dialog
    android:id="@+id/confirmDeleteDialog"
    android:name="com.example.ui.ConfirmDeleteDialog"
    android:label="Confirm Delete">
    <argument
        android:name="itemId"
        app:argType="string" />
</dialog>
```

```kotlin
class ConfirmDeleteDialog : DialogFragment() {
    private val args: ConfirmDeleteDialogArgs by navArgs()

    override fun onCreateDialog(savedInstanceState: Bundle?): Dialog =
        MaterialAlertDialogBuilder(requireContext())
            .setTitle(R.string.confirm_delete)
            .setMessage(R.string.delete_warning)
            .setPositiveButton(R.string.delete) { _, _ ->
                setFragmentResult("deleteConfirmed", bundleOf("itemId" to args.itemId))
            }
            .setNegativeButton(R.string.cancel, null)
            .create()
}
```

## Rules

- DO use SafeArgs for all navigation with arguments -- provides compile-time safety.
- DO set `app:defaultNavHost="true"` on the NavHostFragment to intercept the system back button.
- DO use `popUpTo` with `inclusive = true` when navigating to a login screen to clear the back stack.
- DO use deep links for cross-module navigation in multi-module projects.
- DO use `setFragmentResultListener` / `setFragmentResult` instead of shared ViewModels for simple parent-child communication.
- DO hide/show bottom navigation based on destination using `addOnDestinationChangedListener`.
- DON'T call `findNavController().navigate()` from outside the main thread.
- DON'T pass large objects as SafeArgs arguments -- pass IDs and look up the data in the ViewModel.
- DON'T create multiple NavHostFragments unless you genuinely need independent back stacks.
- DON'T use `FragmentTransaction` directly -- let Navigation Component manage the back stack.
- DON'T hardcode destination IDs across module boundaries -- use deep link URIs instead.
