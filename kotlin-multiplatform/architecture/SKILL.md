---
name: architecture
description: When setting up KMP project structure, shared modules, expect/actual, or DI. Use when the user says "architecture," "project structure," "shared module," "expect/actual," "Koin," or "KMP setup."
metadata:
  version: 1.0.0
  platform: kotlin-multiplatform
---

# Architecture

Patterns for structuring Kotlin Multiplatform projects. Two main approaches depending on how much UI you want to share.

## Project Structure

```
project/
  shared/                        # Shared Kotlin module
    src/
      commonMain/                # Shared business logic, models, interfaces
        kotlin/
          data/                  # Repositories, data sources
          domain/                # Use cases, entities, repository interfaces
          presentation/          # Shared ViewModels (if using Compose Multiplatform)
          di/                    # Koin DI modules
          util/                  # Shared utilities
      commonTest/                # Shared tests (kotlin.test)
      androidMain/               # Android-specific implementations (expect/actual)
      iosMain/                   # iOS-specific implementations (expect/actual)
    build.gradle.kts             # KMP Gradle config (kotlin("multiplatform"))
  composeApp/                    # Compose Multiplatform shared UI (if sharing UI)
    src/
      commonMain/
        composeResources/        # Shared resources (strings, images, fonts)
      androidMain/
      iosMain/
  androidApp/                    # Android application module
    src/main/
    build.gradle.kts
  iosApp/                        # Xcode project / SwiftUI entry point
    iosApp.xcodeproj
    iosApp/
      ContentView.swift
      iOSApp.swift
  build.gradle.kts               # Root Gradle config
  settings.gradle.kts            # Module declarations
  gradle.properties              # KMP flags (kotlin.mpp.stability.nowarn=true)
```

## Two Architecture Patterns

### Pattern A: Shared UI with Compose Multiplatform

Share both business logic and UI in `composeApp/`. Platform apps are thin wrappers (Activity host on Android, SwiftUI host on iOS). This approach achieves 90-95% code sharing. Best for new projects and teams comfortable with Compose.

### Pattern B: Shared Logic, Platform-Specific UI

Share only business logic in `shared/`. Android uses Jetpack Compose, iOS uses SwiftUI. This gives 50-70% code sharing. Best for existing apps or teams with strong native iOS developers who want to keep SwiftUI.

## Expect/Actual Pattern

The core mechanism for platform-specific implementations behind a shared interface:

```kotlin
// commonMain -- declaration
expect class PlatformContext

expect fun getPlatform(): Platform

interface Platform {
    val name: String
    val version: String
}

// androidMain -- implementation
actual class PlatformContext(val context: android.content.Context)

actual fun getPlatform(): Platform = object : Platform {
    override val name = "Android"
    override val version = "${android.os.Build.VERSION.SDK_INT}"
}

// iosMain -- implementation
actual class PlatformContext

actual fun getPlatform(): Platform = object : Platform {
    override val name = "iOS"
    override val version = UIDevice.currentDevice.systemVersion
}
```

What can be expect/actual: functions (top-level and member), properties, classes, objects, interfaces, enums, annotations, and typealiases.

## Gradle Multiplatform Setup

```kotlin
// shared/build.gradle.kts
plugins {
    kotlin("multiplatform")
    kotlin("plugin.serialization")
    id("com.android.library")
}

kotlin {
    androidTarget {
        compilations.all {
            kotlinOptions {
                jvmTarget = "17"
            }
        }
    }

    listOf(
        iosX64(),
        iosArm64(),
        iosSimulatorArm64()
    ).forEach {
        it.binaries.framework {
            baseName = "shared"
            isStatic = true  // Recommended for iOS
        }
    }

    sourceSets {
        commonMain.dependencies {
            implementation("org.jetbrains.kotlinx:kotlinx-coroutines-core:1.9.0")
            implementation("org.jetbrains.kotlinx:kotlinx-serialization-json:1.7.3")
            implementation("io.ktor:ktor-client-core:3.0.3")
            implementation("io.insert-koin:koin-core:4.0.2")
        }
        commonTest.dependencies {
            implementation(kotlin("test"))
        }
        androidMain.dependencies {
            implementation("io.ktor:ktor-client-okhttp:3.0.3")
        }
        iosMain.dependencies {
            implementation("io.ktor:ktor-client-darwin:3.0.3")
        }
    }
}
```

## Clean Architecture Layers in commonMain

```
commonMain/
  domain/
    model/              # Entities (pure Kotlin data classes)
    repository/         # Repository interfaces
    usecase/            # Use cases (single-responsibility)
  data/
    repository/         # Repository implementations
    remote/             # API DTOs, mappers
    local/              # Local data source interfaces
  presentation/
    viewmodel/          # Shared ViewModels (StateFlow-based)
    mapper/             # Domain to UI model mappers
```

Key boundaries: the domain layer has zero platform dependencies. The data layer uses expect/actual for platform APIs. The presentation layer exposes StateFlow for both platforms to consume. Koin wires everything together per platform.

## Dependency Injection with Koin 4.x

```kotlin
// commonMain/di/AppModule.kt
val appModule = module {
    single<UserRepository> { UserRepositoryImpl(get()) }
    factory { GetUserUseCase(get()) }
    viewModel { HomeViewModel(get()) }
}

// androidMain/di/PlatformModule.kt
val platformModule = module {
    single { PlatformContext(get<android.content.Context>()) }
    single<HttpClient> { HttpClient(OkHttp) }
}

// iosMain/di/PlatformModule.kt
val platformModule = module {
    single { PlatformContext() }
    single<HttpClient> { HttpClient(Darwin) }
}

// Android Application class
class MyApplication : Application() {
    override fun onCreate() {
        super.onCreate()
        startKoin {
            androidContext(this@MyApplication)
            modules(appModule, platformModule)
        }
    }
}

// iOS entry point (in Swift)
// KoinApplication.start() called from iOSApp.swift
```

## Recommended Libraries

| Purpose | Library | Notes |
|---------|---------|-------|
| DI | Koin 4.x | First-class KMP support, Compose integration |
| DI (alternative) | Kodein | Lighter, also KMP-native |
| Serialization | kotlinx.serialization | Official, compile-time safe |
| Async | kotlinx.coroutines | Official, new memory model compatible |
| Logging | Kermit (Touchlab) | Multiplatform logging |
| Date/Time | kotlinx-datetime | Official multiplatform date/time |

## The jvmAndroid Intermediate Source Set

When Android and Desktop share JVM-only libraries that can't run on iOS/WASM (Jackson, OkHttp, url-detector), use an intermediate `jvmAndroid` source set instead of duplicating in both `androidMain` and `jvmMain`:

```kotlin
// shared/build.gradle.kts
kotlin {
    sourceSets {
        val jvmAndroid by creating {
            dependsOn(commonMain.get())
            dependencies {
                api(libs.jackson.module.kotlin)  // JVM only — iOS can't use this
                api(libs.okhttp)
            }
        }
        jvmMain { dependsOn(jvmAndroid) }
        androidMain { dependsOn(jvmAndroid) }
    }
}
```

Use `jvmAndroid` when:
- A library only works on JVM (Jackson, OkHttp, url-detector)
- Android and Desktop have identical implementations
- The code definitely won't need to run on iOS or WASM

Don't use `jvmAndroid` for pure Kotlin code — that belongs in `commonMain`.

## Multi-Module Architecture: api/impl Split

For larger apps, split each feature into a public interface module and a private implementation module:

```
feature/
  auth/
    api/         # Public interfaces, models, sealed states only — no implementation
    impl/        # Implementation, UI composables, ViewModels
  home/
    api/
    impl/
core/
  common/        # Shared utilities, Result types, extensions
  network/       # Ktor client
  database/      # Room / SQLDelight
  ui/            # Design system, shared composables, theme
composeApp/      # Android + iOS entry points, DI graph assembly
```

```kotlin
// feature/auth/api/build.gradle.kts — only models and interfaces
sourceSets {
    commonMain.dependencies {
        api(projects.core.common)  // api() so consumers see types too
    }
}

// feature/auth/impl/build.gradle.kts — full implementation
sourceSets {
    commonMain.dependencies {
        implementation(projects.feature.auth.api)
        implementation(projects.core.ui)
        implementation(projects.core.network)
        implementation(libs.decompose)
    }
}
```

Benefits: `composeApp` only depends on `api` modules — implementation details are hidden. Features are independently buildable. Circular dependencies are structurally impossible.

## Abstraction Decision Framework

Before creating expect/actual or moving code to commonMain, ask:

1. **Is it used by 2+ platforms?** No → keep platform-specific.
2. **Is it pure Kotlin with no platform APIs?** Yes → `commonMain`.
3. **Does behavior vary by platform?** Yes → `expect/actual`.
4. **Is `jvmAndroid` sufficient?** (Android = Desktop, but not iOS) → use `jvmAndroid`.
5. **Is abstraction cost < duplication cost?** Consider complexity before abstracting.

**Always abstract:** Business logic, state machines, ViewModels (StateFlow/SharedFlow), protocol/API logic, serialization.

**Often abstract:** I/O, logging, crypto (Secp256k1, encryption).

**Never abstract:** Navigation (Activity vs Window are fundamentally different), permissions (Android vs iOS APIs incompatible), screen layouts (platform UI paradigms differ).

## AppResult Sealed Type (Shared)

Define once in `core/common/`, use everywhere:

```kotlin
// core/common/src/commonMain/kotlin/AppResult.kt
sealed class AppResult<out T> {
    data class Success<T>(val data: T) : AppResult<T>()
    data class Error(val message: String, val cause: Throwable? = null) : AppResult<Nothing>()
    data object Loading : AppResult<Nothing>()
}

inline fun <T, R> AppResult<T>.map(transform: (T) -> R): AppResult<R> = when (this) {
    is AppResult.Success -> AppResult.Success(transform(data))
    is AppResult.Error -> this
    is AppResult.Loading -> this
}

inline fun <T> AppResult<T>.onSuccess(action: (T) -> Unit): AppResult<T> {
    if (this is AppResult.Success) action(data)
    return this
}

inline fun <T> AppResult<T>.onError(action: (String, Throwable?) -> Unit): AppResult<T> {
    if (this is AppResult.Error) action(message, cause)
    return this
}
```

## WASM/Web Target Considerations

If targeting `wasmJs` in addition to iOS and Android:

- **Room**: NOT supported on WASM — use `localStorage`/`IndexedDB` via expect/actual
- **No `Dispatchers.IO`** on WASM — use `Dispatchers.Default`
- **CORS**: All HTTP requests subject to browser CORS policy
- **No `platform.posix`** — file I/O doesn't exist in browsers

Future-proof commonMain for WASM by preferring:
- `kotlinx.serialization` over Jackson
- `ktor` over OkHttp
- `kotlinx.datetime` over custom date handling

## Rules

- Always set `isStatic = true` on iOS framework binaries to avoid dynamic framework embedding issues.
- Put domain models and repository interfaces in `commonMain/domain/` with zero platform dependencies.
- Use expect/actual only when you genuinely need a platform API. Prefer interfaces with platform-specific implementations injected via Koin when the contract is complex.
- Keep `androidMain` and `iosMain` as thin as possible. The more code in `commonMain`, the more you share.
- Set `jvmTarget = "17"` in the Android target to match modern Android toolchains.
- Declare all three iOS targets (iosX64, iosArm64, iosSimulatorArm64) in the Gradle config so the framework works on both simulators and devices.
- Use `kotlin("plugin.serialization")` in the plugins block, not as a dependency. The serialization compiler plugin generates code at compile time.
- Use the `jvmAndroid` intermediate source set for JVM-only libraries rather than duplicating them in `androidMain` and `jvmMain`.
- In multi-module projects, use the api/impl split — `api` modules expose only interfaces and models, `impl` modules contain all implementation details.
- Never put navigation or permission handling in commonMain — these APIs are too different across platforms to abstract cleanly.
