---
name: performance
description: When optimizing performance, reducing recomposition, or profiling. Use when the user says "performance," "recomposition," "@Stable," "@Immutable," "LazyColumn," "Baseline Profile," or "profiling."
metadata:
  version: 1.0.0
  platform: jetpack-compose
---

# Performance

The goal is 60fps rendering with minimal recomposition. Compose is smart about skipping recomposition, but only when you give it the right signals. Measure with Compose compiler metrics and Layout Inspector before optimizing -- do not guess at bottlenecks.

## Recomposition Skipping with Stable Parameters

Compose can skip recomposing a composable when all its parameters are unchanged. This only works when every parameter is considered stable by the compiler. Primitive types, strings, and lambda types are stable by default. Custom classes need explicit stability.

```kotlin
// Stable -- all properties are val with stable types
data class UserProfile(
    val id: String,
    val name: String,
    val avatarUrl: String
)

@Composable
fun ProfileCard(profile: UserProfile) {
    // Compose skips this if profile has not changed
    Column {
        Text(profile.name)
        AsyncImage(model = profile.avatarUrl)
    }
}
```

If a composable recomposes when it should not, the most common cause is an unstable parameter. Check the compiler metrics to find it.

## @Stable and @Immutable Annotations

These annotations are a contract with the Compose compiler. They tell it how to treat your class for recomposition decisions. They are not magic -- if you lie, you get incorrect skipping behavior.

```kotlin
// @Immutable: every public property is val and will never change after construction
@Immutable
data class ChartData(
    val points: List<Float>,
    val label: String
)

// @Stable: the class may have mutable properties, but Compose will be notified
// of any changes through Compose's snapshot system (e.g., MutableState)
@Stable
class FormState {
    var name by mutableStateOf("")
    var email by mutableStateOf("")
    var isValid by mutableStateOf(false)
}
```

Use `@Immutable` when the object is truly immutable after construction. Use `@Stable` when the object has mutable state tracked by Compose's snapshot system. Do not annotate classes that hold mutable collections or mutable properties without snapshot tracking.

## LazyColumn Best Practices

LazyColumn only composes items that are visible on screen. Use `key` so Compose can identify items across recomposition and reordering. Use `contentType` so it can reuse compositions across items of the same type.

```kotlin
LazyColumn {
    items(
        items = messages,
        key = { it.id },
        contentType = { it.type } // "text", "image", "system"
    ) { message ->
        when (message.type) {
            "text" -> TextMessage(message)
            "image" -> ImageMessage(message)
            "system" -> SystemMessage(message)
        }
    }
}
```

Without `key`, insertions at the top of the list cause every visible item to recompose. Without `contentType`, Compose cannot reuse the composition of a text message slot for another text message.

## derivedStateOf for Computed Values

Use `derivedStateOf` when a value is computed from other state and changes less often than its inputs. This avoids recomposition on every input change when the derived value has not actually changed.

```kotlin
@Composable
fun MessageList(messages: List<Message>) {
    val showScrollToBottom by remember {
        derivedStateOf {
            listState.firstVisibleItemIndex > 5
        }
    }

    // showScrollToBottom only triggers recomposition when it flips
    // between true and false, not on every scroll pixel
    if (showScrollToBottom) {
        ScrollToBottomButton()
    }
}
```

Do not use `derivedStateOf` for simple transformations that change as often as the input. It adds overhead that is only worth it when the derived value changes less frequently.

## Deferred State Reads in Lambdas

Move state reads as close to where they are used as possible. When you pass a lambda instead of a resolved value, the composable that owns the lambda does not recompose -- only the scope that reads the state inside the lambda does.

```kotlin
// Bad -- offset change triggers recomposition of the parent
@Composable
fun AnimatedHeader(scrollOffset: Int) {
    Box(modifier = Modifier.offset(y = (-scrollOffset).dp)) {
        Text("Header")
    }
}

// Good -- lambda defers the read to the layout phase
@Composable
fun AnimatedHeader(scrollOffsetProvider: () -> Int) {
    Box(
        modifier = Modifier.offset {
            IntOffset(0, -scrollOffsetProvider())
        }
    ) {
        Text("Header")
    }
}
```

This pattern is especially important for scroll offsets and animations where state changes on every frame.

## graphicsLayer for GPU-Backed Animations

Use `Modifier.graphicsLayer` for animations that only affect visual properties like alpha, scale, rotation, and translation. These run on the GPU without triggering recomposition or relayout.

```kotlin
Modifier.graphicsLayer {
    alpha = animatedAlpha.value
    scaleX = animatedScale.value
    scaleY = animatedScale.value
    rotationZ = animatedRotation.value
    translationY = animatedOffset.value
}
```

Prefer the lambda version of `graphicsLayer` over the function call version. The lambda defers state reads to the draw phase, avoiding recomposition entirely.

## Baseline Profiles

Baseline Profiles precompile critical code paths ahead of time, reducing jank on first launch and during key user journeys. The system compiles these methods to native code during app installation instead of waiting for JIT.

```kotlin
// benchmark/src/main/java/BaselineProfileGenerator.kt
@ExperimentalBaselineProfilesApi
@RunWith(AndroidJUnit4::class)
class BaselineProfileGenerator {

    @get:Rule
    val rule = BaselineProfileRule()

    @Test
    fun generateProfile() {
        rule.collect("com.example.app") {
            // Critical user journey
            pressHome()
            startActivityAndWait()
            device.findObject(By.text("Sign In")).click()
            device.waitForIdle()
        }
    }
}
```

Add the Baseline Profile Gradle plugin and run the generator as an instrumented test. The output is a `baseline-prof.txt` file included in the release APK.

## R8 in Release Mode

R8 shrinks, obfuscates, and optimizes bytecode in release builds. Always verify performance measurements are on release builds with R8 enabled. Debug builds have significant overhead from debug flags, logging, and disabled optimizations that make profiling unreliable.

```kotlin
// build.gradle.kts
android {
    buildTypes {
        release {
            isMinifyEnabled = true
            isShrinkResources = true
            proguardFiles(
                getDefaultProguardFile("proguard-android-optimize.txt"),
                "proguard-rules.pro"
            )
        }
    }
}
```

## Compose Compiler Metrics

The Compose compiler can generate reports showing which classes are stable, which composables are skippable, and which are restartable. Use these to find unstable classes that are causing unnecessary recomposition.

```kotlin
// build.gradle.kts
composeCompiler {
    reportsDestination = layout.buildDirectory.dir("compose_reports")
    metricsDestination = layout.buildDirectory.dir("compose_metrics")
}
```

After building, check the generated files:
- `*-composables.txt` shows which composables are restartable and skippable
- `*-classes.txt` shows stability of each class used as a parameter
- Look for composables marked restartable but NOT skippable -- those have unstable parameters

## Rules

- Always provide `key` and `contentType` in LazyColumn/LazyRow items calls
- Use `derivedStateOf` only when the derived value changes less frequently than its inputs
- Defer state reads with lambdas for frequently changing values like scroll offsets
- Use `graphicsLayer` lambda for visual-only animations to avoid recomposition
- Annotate data classes with `@Immutable` only when they are truly immutable
- Annotate classes with `@Stable` only when mutations go through Compose snapshot state
- Profile on release builds with R8 enabled -- debug builds are not representative
- Run Compose compiler metrics to identify unstable classes causing recomposition
- Generate Baseline Profiles for critical user journeys
- Measure before optimizing -- use Layout Inspector and compiler metrics, not intuition
