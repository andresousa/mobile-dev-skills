---
name: navigation
description: When implementing navigation, routing, deep linking, or bottom navigation. Use when the user says "navigation," "NavHost," "NavController," "deep link," "bottom nav," or "routing."
metadata:
  version: 1.0.0
  platform: jetpack-compose
---

# Navigation -- Navigation Compose

Type-safe navigation using Navigation Compose 2.8+ with Kotlin Serialization route definitions.

## Dependencies

```toml
# gradle/libs.versions.toml
[versions]
navigation = "2.8.5"
serialization = "1.7.3"

[libraries]
navigation-compose = { module = "androidx.navigation:navigation-compose", version.ref = "navigation" }
serialization-json = { module = "org.jetbrains.kotlinx:kotlinx-serialization-json", version.ref = "serialization" }

[plugins]
kotlin-serialization = { id = "org.jetbrains.kotlin.plugin.serialization", version.ref = "kotlin" }
```

## Type-Safe Route Definitions

Define routes as serializable data classes and objects. Objects for static screens, data classes for screens that take arguments:

```kotlin
// navigation/Routes.kt
import kotlinx.serialization.Serializable

@Serializable data object Home
@Serializable data object Settings
@Serializable data class Detail(val id: String)
@Serializable data class Profile(val userId: Int)
@Serializable data object AuthGraph        // Nested graph marker
@Serializable data object Login
@Serializable data object Register
```

## NavHost Setup

```kotlin
// navigation/AppNavigation.kt
@Composable
fun AppNavigation(
    navController: NavHostController = rememberNavController()
) {
    NavHost(
        navController = navController,
        startDestination = Home
    ) {
        composable<Home> {
            HomeScreen(
                onItemClick = { id -> navController.navigate(Detail(id = id)) }
            )
        }

        composable<Detail> { backStackEntry ->
            val detail: Detail = backStackEntry.toRoute()
            DetailScreen(
                itemId = detail.id,
                onBack = { navController.popBackStack() }
            )
        }

        composable<Settings> {
            SettingsScreen()
        }
    }
}
```

The `toRoute()` extension deserializes the route arguments automatically from the back stack entry.

## Nested Navigation Graphs

Group related screens into sub-graphs using `navigation<>()`:

```kotlin
NavHost(
    navController = navController,
    startDestination = Home
) {
    composable<Home> { /* ... */ }

    navigation<AuthGraph>(startDestination = Login) {
        composable<Login> {
            LoginScreen(
                onLoginSuccess = {
                    navController.navigate(Home) {
                        popUpTo<AuthGraph> { inclusive = true }
                    }
                },
                onRegister = { navController.navigate(Register) }
            )
        }
        composable<Register> {
            RegisterScreen(
                onSuccess = {
                    navController.navigate(Home) {
                        popUpTo<AuthGraph> { inclusive = true }
                    }
                }
            )
        }
    }
}
```

`popUpTo<AuthGraph> { inclusive = true }` clears the entire auth graph from the back stack after login so the user cannot navigate back to login by pressing back.

## Bottom Navigation with Material 3

```kotlin
@Serializable data object HomeTab
@Serializable data object SearchTab
@Serializable data object ProfileTab

data class TopLevelRoute(val label: String, val route: Any, val icon: ImageVector)

val topLevelRoutes = listOf(
    TopLevelRoute("Home", HomeTab, Icons.Default.Home),
    TopLevelRoute("Search", SearchTab, Icons.Default.Search),
    TopLevelRoute("Profile", ProfileTab, Icons.Default.Person)
)

@Composable
fun MainScreen() {
    val navController = rememberNavController()
    val navBackStackEntry by navController.currentBackStackEntryAsState()
    val currentDestination = navBackStackEntry?.destination

    Scaffold(
        bottomBar = {
            NavigationBar {
                topLevelRoutes.forEach { topLevelRoute ->
                    NavigationBarItem(
                        icon = { Icon(topLevelRoute.icon, contentDescription = topLevelRoute.label) },
                        label = { Text(topLevelRoute.label) },
                        selected = currentDestination?.hierarchy?.any {
                            it.hasRoute(topLevelRoute.route::class)
                        } == true,
                        onClick = {
                            navController.navigate(topLevelRoute.route) {
                                popUpTo(navController.graph.findStartDestination().id) {
                                    saveState = true
                                }
                                launchSingleTop = true
                                restoreState = true
                            }
                        }
                    )
                }
            }
        }
    ) { innerPadding ->
        NavHost(
            navController = navController,
            startDestination = HomeTab,
            modifier = Modifier.padding(innerPadding)
        ) {
            composable<HomeTab> { HomeScreen() }
            composable<SearchTab> { SearchScreen() }
            composable<ProfileTab> { ProfileScreen() }
        }
    }
}
```

The `saveState = true` and `restoreState = true` flags preserve each tab's back stack when switching between tabs. `launchSingleTop = true` prevents creating duplicate instances of the same destination.

## Deep Linking

Define deep links using `navDeepLink` with a URI pattern:

```kotlin
composable<Detail>(
    deepLinks = listOf(
        navDeepLink<Detail>(basePath = "https://example.com/item")
    )
) { backStackEntry ->
    val detail: Detail = backStackEntry.toRoute()
    DetailScreen(itemId = detail.id)
}
```

Register the scheme in `AndroidManifest.xml`:

```xml
<activity android:name=".MainActivity">
    <intent-filter>
        <action android:name="android.intent.action.VIEW" />
        <category android:name="android.intent.category.DEFAULT" />
        <category android:name="android.intent.category.BROWSABLE" />
        <data android:scheme="https" android:host="example.com" />
    </intent-filter>
</activity>
```

A link to `https://example.com/item/abc123` will navigate to `Detail(id = "abc123")`.

## Auth Flow Pattern

Use `popUpTo` with `inclusive = true` to prevent back-navigation to auth screens:

```kotlin
// After successful login
navController.navigate(Home) {
    popUpTo<Login> { inclusive = true }
}

// After logout -- clear entire back stack
navController.navigate(Login) {
    popUpTo(navController.graph.id) { inclusive = true }
}
```

## Passing Complex Data

For data that cannot be serialized into a route (bitmaps, large objects), pass a key and retrieve the data from a shared ViewModel scoped to the navigation graph:

```kotlin
val sharedViewModel: SharedViewModel = hiltViewModel(
    navController.getBackStackEntry<AuthGraph>()
)
```

## Rules

- Define routes as `@Serializable` data classes (with args) or objects (no args) -- never use raw string paths
- Use `toRoute()` to extract typed arguments from the back stack entry
- Use `popUpTo` with `inclusive = true` after auth transitions to prevent back-navigation
- Use `saveState`/`restoreState` on bottom navigation items to preserve tab state
- Use `launchSingleTop = true` on tab clicks to avoid duplicate destinations
- Keep NavHost in a single top-level composable -- do not scatter navigation logic across features
- Pass only primitive or serializable data through routes -- use a shared ViewModel for complex objects
- Scope shared ViewModels to navigation graphs, not to individual composables
