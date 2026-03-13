---
name: navigation
description: When implementing navigation in KMP apps. Use when the user says "navigation," "Voyager," "Decompose," "NavHost," "routing," or "deep link."
metadata:
  version: 1.0.0
  platform: kotlin-multiplatform
---

# Navigation

Navigation options for Kotlin Multiplatform apps, from the official Compose Navigation to community libraries with more features.

## Official Compose Navigation (Recommended for New Projects)

The Jetpack Navigation library now supports Compose Multiplatform. Type-safe routes available since Navigation 2.8.0+ using `@Serializable` data classes.

```kotlin
// Dependencies
commonMain.dependencies {
    implementation("org.jetbrains.androidx.navigation:navigation-compose:2.8.0-alpha10")
}
```

### Route Definitions and NavHost

```kotlin
// Define routes as serializable data classes
@Serializable
data object Home

@Serializable
data class Detail(val id: String)

@Serializable
data object Settings

// NavHost setup in shared Compose code
@Composable
fun AppNavigation() {
    val navController = rememberNavController()

    NavHost(navController = navController, startDestination = Home) {
        composable<Home> {
            HomeScreen(
                onItemClick = { id -> navController.navigate(Detail(id)) }
            )
        }
        composable<Detail> { backStackEntry ->
            val detail: Detail = backStackEntry.toRoute()
            DetailScreen(id = detail.id)
        }
        composable<Settings> {
            SettingsScreen()
        }
    }
}
```

### Deep Linking

```kotlin
composable<Detail>(
    deepLinks = listOf(
        navDeepLink<Detail>(basePath = "myapp://detail")
    )
) { backStackEntry ->
    val detail: Detail = backStackEntry.toRoute()
    DetailScreen(id = detail.id)
}
```

## Voyager (Batteries-Included)

Pragmatic, Compose-first navigation library with mature KMP support. Has built-in tab navigation, bottom sheets, and ScreenModel.

```kotlin
// Dependencies
commonMain.dependencies {
    implementation("cafe.adriel.voyager:voyager-navigator:1.1.0-beta03")
    implementation("cafe.adriel.voyager:voyager-tab-navigator:1.1.0-beta03")
    implementation("cafe.adriel.voyager:voyager-transitions:1.1.0-beta03")
    implementation("cafe.adriel.voyager:voyager-screenmodel:1.1.0-beta03")
}
```

### Screen Definition and Navigation

```kotlin
class HomeScreen : Screen {
    @Composable
    override fun Content() {
        val navigator = LocalNavigator.currentOrThrow
        Button(onClick = { navigator.push(DetailScreen(id = "123")) }) {
            Text("Go to Detail")
        }
    }
}

data class DetailScreen(val id: String) : Screen {
    @Composable
    override fun Content() {
        Text("Detail: $id")
    }
}

// Root setup with transitions
@Composable
fun App() {
    Navigator(HomeScreen()) { navigator ->
        SlideTransition(navigator)
    }
}
```

Voyager features: linear navigation, tab navigation, bottom sheet navigation, nested navigation, ScreenModel (like ViewModel but KMP-native), state restoration, deep linking support, and Koin integration for DI.

## Decompose (When You Need Compose + SwiftUI)

Best when the project needs to support both Compose Multiplatform and native platform UI (SwiftUI/UIKit). Uses component trees with full lifecycle management.

```kotlin
interface RootComponent {
    val stack: Value<ChildStack<*, Child>>

    sealed class Child {
        class HomeChild(val component: HomeComponent) : Child()
        class DetailChild(val component: DetailComponent) : Child()
    }
}

class DefaultRootComponent(
    componentContext: ComponentContext
) : RootComponent, ComponentContext by componentContext {

    private val navigation = StackNavigation<Config>()

    override val stack = childStack(
        source = navigation,
        serializer = Config.serializer(),
        initialConfiguration = Config.Home,
        handleBackButton = true,
        childFactory = ::child,
    )

    private fun child(config: Config, ctx: ComponentContext): RootComponent.Child =
        when (config) {
            Config.Home -> RootComponent.Child.HomeChild(DefaultHomeComponent(ctx))
            is Config.Detail -> RootComponent.Child.DetailChild(
                DefaultDetailComponent(ctx, config.id)
            )
        }

    @Serializable
    sealed interface Config {
        @Serializable data object Home : Config
        @Serializable data class Detail(val id: String) : Config
    }
}
```

Decompose advantages: works with Compose Multiplatform, SwiftUI, and UIKit. Full lifecycle management and state preservation across configuration changes. Components are plain Kotlin classes, making them highly testable.

## Navigation 3 (Experimental, CMP 1.10+)

A newer scene-based navigation model available in Compose Multiplatform 1.10.0+. Still experimental but worth watching for future projects.

## Comparison

| Feature | Official Navigation | Voyager | Decompose |
|---------|-------------------|---------|-----------|
| Type-safe routes | Yes (@Serializable) | Partial | Yes (@Serializable) |
| Deep linking | Yes | Yes | Manual |
| Compose-only | Yes | Yes | No (also native UI) |
| Tab navigation | Yes | Built-in | Manual |
| Bottom sheets | Manual | Built-in | Manual |
| State restoration | Yes | Yes | Yes |
| Lifecycle-aware | Yes | ScreenModel | Full component lifecycle |
| Learning curve | Low (Jetpack familiar) | Low | Medium |
| KMP maturity | Growing (2025 stable) | Mature | Very mature |

## Rules

- For new Compose Multiplatform projects, default to Official Compose Navigation. It is Google/JetBrains-backed with type-safe routes.
- Use Voyager when you need built-in tab navigation, bottom sheets, or a batteries-included experience without assembling pieces yourself.
- Use Decompose when the iOS side will be built in SwiftUI rather than shared Compose UI. Decompose is the only option that cleanly supports both.
- Always define routes as `@Serializable` data classes or data objects for type safety. Avoid string-based route matching.
- Deep linking setup differs per platform. On Android it maps to intent filters, on iOS to URL schemes or universal links. The shared layer defines the route structure, but platform entry points must be configured separately.
- Navigation 3 is experimental. Do not use it in production apps yet.
- When using Voyager, pass data through Screen constructor parameters rather than through navigation arguments. Screens are data classes, so this is natural.
