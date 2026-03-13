---
name: performance
description: When optimizing KMP performance, binary size, or build times. Use when the user says "performance," "binary size," "memory," "Kotlin/Native," "build time," or "optimization."
metadata:
  version: 1.0.0
  platform: kotlin-multiplatform
---

# Performance

KMP produces the leanest binaries and lowest idle-memory footprint among major cross-platform frameworks. iOS renders via Metal at 60fps through Compose Multiplatform. The new Kotlin/Native memory model with incremental GC has reduced pause times by roughly 60 percent compared to 2023.

## Kotlin/Native Memory Model

The new memory model (default since Kotlin 1.7.20, the only option since 2.0) removes the old freeze/immutability constraints. Objects can be shared freely between threads.

### Key Characteristics

- Tracing GC with incremental collection -- most GC work happens off the main thread
- Concurrent mark-and-sweep (cms) is the default
- No freeze requirement -- mutable state can be shared across threads
- Similar to JVM GC conceptually, but tuned for mobile/embedded

### Threading Model

```kotlin
// New memory model -- share objects freely between threads
class SharedRepository {
    private val cache = mutableMapOf<String, Any>()  // Safe now

    suspend fun getData(): List<Item> = withContext(Dispatchers.Default) {
        cache.getOrPut("items") { fetchFromNetwork() } as List<Item>
    }
}

// Dispatchers available in KMP:
// Dispatchers.Main -- UI thread (both platforms)
// Dispatchers.Default -- background computation
// Dispatchers.IO -- JVM/Android only, use Default on iOS
```

### GC Tuning

```kotlin
// gradle.properties -- usually the defaults are fine
kotlin.native.gc=cms  // Concurrent Mark-and-Sweep (default)

// Programmatic GC hints (rarely needed)
import kotlin.native.runtime.GC
GC.schedule()  // Suggest a GC cycle
```

## Startup Time Optimization

### iOS Startup

```kotlin
// 1. Use static frameworks -- avoids dynamic linking overhead
kotlin {
    iosArm64 {
        binaries.framework {
            isStatic = true  // Critical for startup time
        }
    }
}

// 2. Lazy initialization for non-critical services
class AppInitializer {
    private val analytics by lazy { AnalyticsService() }
    private val remoteConfig by lazy { RemoteConfigService() }

    fun initCriticalOnly() {
        // Only init what the first frame needs
        initDI()
        initNavigation()
    }

    fun initDeferred() {
        // Init the rest after first frame
        analytics.init()
        remoteConfig.fetch()
    }
}

// 3. Avoid heavy computation in module init blocks
// Bad -- runs at module load time
object Config {
    val data = parseJsonConfig()
}
// Good -- runs on first access
object Config {
    val data by lazy { parseJsonConfig() }
}
```

### Android Startup

```kotlin
// Use App Startup library for ordered initialization
class KmpInitializer : Initializer<Unit> {
    override fun create(context: Context) {
        startKoin { modules(appModule) }
    }
    override fun dependencies() = emptyList<Class<out Initializer<*>>>()
}

// Avoid Dispatchers.IO on the startup path -- use Default
// Profile with Android Studio Profiler or systrace
```

## Binary Size Reduction

### iOS Framework Size

```kotlin
// build.gradle.kts
kotlin {
    targets.withType<KotlinNativeTarget> {
        binaries.all {
            freeCompilerArgs += "-Xstrip-debug-symbols"
        }
        binaries.framework {
            isStatic = true
            optimized = true
        }
    }
}
```

```bash
# Check framework size
ls -lh shared/build/bin/iosArm64/releaseFramework/shared.framework/shared

# Strip symbols further after build
strip -x shared.framework/shared
```

### Android APK Size

```kotlin
// androidApp/build.gradle.kts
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

### Shared Module Tips

1. Minimize dependencies -- each library adds to iOS framework size
2. Use `implementation` not `api` -- reduces transitive dependency exposure
3. Remove unused source sets -- do not ship targets you do not need
4. Use R8/ProGuard on Android for APK shrinking
5. Consider modularization -- only ship features the app actually uses

## Compose Multiplatform Rendering Performance

iOS rendering goes through Metal (hardware-accelerated) via a Skia-based engine. 60fps is achievable for standard UIs.

```kotlin
// 1. Use remember and derivedStateOf to minimize recomposition
@Composable
fun ItemList(items: List<Item>, filter: String) {
    val filteredItems by remember(items, filter) {
        derivedStateOf { items.filter { it.name.contains(filter) } }
    }
    LazyColumn {
        items(filteredItems, key = { it.id }) { item ->
            ItemRow(item)
        }
    }
}

// 2. Use key parameter in LazyColumn for stable diffing

// 3. Use graphicsLayer for animations (no recomposition)
Box(
    modifier = Modifier.graphicsLayer {
        alpha = animatedAlpha
        scaleX = animatedScale
        scaleY = animatedScale
    }
)

// 4. Avoid allocations in composition
// Bad
Text(text = "Count: ${list.filter { it.active }.size}")
// Good
val activeCount by remember(list) { derivedStateOf { list.count { it.active } } }
Text(text = "Count: $activeCount")
```

## Compilation Time Optimization

```properties
# gradle.properties

# Enable Gradle build cache
org.gradle.caching=true

# Parallel compilation
org.gradle.parallel=true

# Kotlin daemon memory
org.gradle.jvmargs=-Xmx4g -XX:MaxMetaspaceSize=1g

# Kotlin/Native incremental compilation
kotlin.incremental.native=true

# Use pre-built Kotlin/Native distribution
kotlin.native.distribution.downloadFromMaven=true
```

### CI Caching

Cache `~/.konan` in your CI pipeline. This saves 2-5 minutes per build by avoiding repeated downloads of the Kotlin/Native compiler toolchain.

```yaml
# GitHub Actions example
- uses: actions/cache@v4
  with:
    path: ~/.konan
    key: konan-${{ runner.os }}-${{ hashFiles('**/*.gradle.kts') }}
    restore-keys: konan-${{ runner.os }}-
```

## Performance Benchmarks (2025)

| Metric | KMP Android (K/JVM) | KMP iOS (K/Native) | Notes |
|--------|---------------------|---------------------|-------|
| Startup time | ~44% slower than native Android | Near-native on iOS | JVM warm-up penalty |
| CPU operations | ~26% slower than native | Comparable to Swift | K/Native compiles to LLVM |
| Memory footprint | Similar to native | Leanest among cross-platform | Better than Flutter/RN |
| Binary size | Standard APK sizes | ~33MB framework vs ~1MB native | Kotlin runtime included |
| GC pause times | Sub-ms (JVM GC) | ~60% improved with new MM | Incremental GC |
| Animation frame rate | 60fps achievable | 60fps via Metal rendering | Compose Multiplatform |

## Rules

- Always use `isStatic = true` for iOS frameworks -- better startup time, simpler embedding
- Profile on real devices -- simulator performance is not representative
- Use lazy initialization -- defer non-critical work past the first frame
- Cache `~/.konan` in CI -- saves 2-5 minutes per build
- Monitor binary size per release -- track iOS framework growth over time
- Use Compose best practices -- `remember`, `key`, `derivedStateOf`, `graphicsLayer`
- Enable `kotlin.incremental.native=true` in gradle.properties for faster native builds
- Use `implementation` instead of `api` in shared module dependencies to limit transitive exposure
- Strip debug symbols from release iOS frameworks with `-Xstrip-debug-symbols`
- Benchmark with Kotlin 2.1+ for significant compiler performance improvements
