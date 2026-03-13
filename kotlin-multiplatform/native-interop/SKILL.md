---
name: native-interop
description: When bridging Kotlin with Swift/ObjC, using SKIE, or accessing platform APIs. Use when the user says "interop," "SKIE," "Swift export," "expect/actual," "cinterop," or "Kotlin/Native."
metadata:
  version: 1.0.0
  platform: kotlin-multiplatform
---

# Native Interop

Bridging Kotlin with Swift/Objective-C, and techniques for accessing platform-specific APIs from shared code.

## Default Kotlin-to-ObjC Bridging

Kotlin/Native compiles shared code into an Objective-C framework. Swift consumes it via ObjC bridging. This works but loses several Kotlin features in translation.

### What Gets Lost

| Kotlin Feature | ObjC Representation | Problem |
|----------------|-------------------|---------|
| Sealed classes | Base class + subtypes | No exhaustive switch in Swift |
| Generics | Erased in ObjC | Type information lost |
| Suspend functions | Completion handler | No async/await |
| Flows | Not mapped | Manual bridging needed |
| Default parameters | Lost | Must pass all arguments |
| Enums with data | Static properties | No associated values |
| Extension functions | Global functions | Awkward syntax |
| Inline classes | Boxed | Performance penalty |

## SKIE -- Swift Kotlin Interface Enhancer

SKIE is a Kotlin Native compiler plugin by Touchlab that generates Swift wrappers to restore features lost in the Kotlin-to-ObjC-to-Swift translation. It is production-ready and the recommended solution for iOS interop.

### Setup

```kotlin
// build.gradle.kts
plugins {
    id("co.touchlab.skie") version "0.10.1"
}

// Optional configuration
skie {
    features {
        enableSwiftUIObservingPreview = true
    }
}
```

### Sealed Classes Become Exhaustive Swift Enums

```kotlin
// Kotlin
sealed class NetworkResult<out T> {
    data class Success<T>(val data: T) : NetworkResult<T>()
    data class Error(val message: String) : NetworkResult<Nothing>()
    data object Loading : NetworkResult<Nothing>()
}
```

```swift
// Without SKIE -- must use is/as checks, no exhaustive switch
if let success = result as? NetworkResultSuccess<NSString> {
    // ...
} else if let error = result as? NetworkResultError {
    // ...
}

// With SKIE -- exhaustive switch on generated enum
switch onEnum(of: result) {
case .success(let success):
    print(success.data)
case .error(let error):
    print(error.message)
case .loading:
    print("Loading...")
}
```

### Suspend Functions Become async/await

```kotlin
// Kotlin
class UserRepository {
    suspend fun getUser(id: String): User { ... }
    suspend fun saveUser(user: User) { ... }
}
```

```swift
// Without SKIE -- completion handler
repository.getUser(id: "123") { user, error in
    // callback style
}

// With SKIE -- native async/await with cancellation support
let user = try await repository.getUser(id: "123")
try await repository.saveUser(user: updatedUser)
```

### Flows Become AsyncSequence

```kotlin
// Kotlin
class UserViewModel {
    val users: StateFlow<List<User>> = ...
    val events: SharedFlow<Event> = ...
}
```

```swift
// With SKIE -- automatic AsyncSequence conversion
for await users in viewModel.users {
    self.users = users
}

// StateFlow also exposes .value for synchronous access
let currentUsers = viewModel.users.value
```

### Default Arguments Preserved

```kotlin
// Kotlin
fun createConfig(
    timeout: Long = 30_000,
    retries: Int = 3,
    baseUrl: String = "https://api.example.com"
) = Config(timeout, retries, baseUrl)
```

```swift
// With SKIE -- default arguments work as expected
let config = createConfig()
let customConfig = createConfig(timeout: 60_000)
let fullConfig = createConfig(timeout: 60_000, retries: 5, baseUrl: "https://staging.example.com")
```

## Direct Swift Export (Kotlin 2.2.20+, Experimental)

A newer approach that skips the ObjC layer entirely and generates Swift bindings directly from Kotlin. Targeted for stable release in 2026.

```kotlin
// gradle.properties
kotlin.swift.export.enabled=true

// build.gradle.kts
kotlin {
    iosArm64 {
        binaries.framework {
            // Direct Swift export -- preserves more Kotlin semantics
        }
    }
}
```

This will eventually eliminate many of the ObjC bridging limitations without needing SKIE. For now, use SKIE in production.

## Expect/Actual for Platform APIs

The standard pattern for accessing platform-specific functionality from shared code:

```kotlin
// commonMain -- expect declaration
expect class PlatformFile {
    fun readText(): String
    fun writeText(content: String)
    fun exists(): Boolean
}

expect fun createPlatformFile(path: String): PlatformFile

// androidMain -- actual implementation
actual class PlatformFile(private val file: java.io.File) {
    actual fun readText(): String = file.readText()
    actual fun writeText(content: String) = file.writeText(content)
    actual fun exists(): Boolean = file.exists()
}

actual fun createPlatformFile(path: String) = PlatformFile(java.io.File(path))

// iosMain -- actual implementation
actual class PlatformFile(private val path: String) {
    actual fun readText(): String {
        return NSString.stringWithContentsOfFile(path, NSUTF8StringEncoding, null) ?: ""
    }
    actual fun writeText(content: String) {
        (content as NSString).writeToFile(path, true, NSUTF8StringEncoding, null)
    }
    actual fun exists(): Boolean {
        return NSFileManager.defaultManager.fileExistsAtPath(path)
    }
}

actual fun createPlatformFile(path: String) = PlatformFile(path)
```

## Interface + DI Pattern for Complex Platform APIs

When the platform API surface is large, prefer an interface in commonMain with platform implementations wired via Koin:

```kotlin
// commonMain -- interface
interface BiometricAuthenticator {
    suspend fun authenticate(): Result<Boolean>
    fun isAvailable(): Boolean
}

// androidMain
class AndroidBiometricAuthenticator(
    private val context: PlatformContext
) : BiometricAuthenticator {
    override suspend fun authenticate(): Result<Boolean> {
        return suspendCoroutine { continuation ->
            val biometricPrompt = BiometricPrompt(/* ... */)
            biometricPrompt.authenticate(/* ... */)
        }
    }
    override fun isAvailable(): Boolean {
        val manager = BiometricManager.from(context.context)
        return manager.canAuthenticate(BIOMETRIC_STRONG) == BIOMETRIC_SUCCESS
    }
}

// iosMain
class IOSBiometricAuthenticator : BiometricAuthenticator {
    override suspend fun authenticate(): Result<Boolean> {
        return suspendCoroutine { continuation ->
            val context = LAContext()
            context.evaluatePolicy(
                LAPolicyDeviceOwnerAuthenticationWithBiometrics,
                localizedReason = "Authenticate"
            ) { success, error ->
                continuation.resume(Result.success(success))
            }
        }
    }
    override fun isAvailable(): Boolean {
        return LAContext().canEvaluatePolicy(
            LAPolicyDeviceOwnerAuthenticationWithBiometrics, null
        )
    }
}

// DI wiring (Koin)
// androidMain
val androidModule = module {
    single<BiometricAuthenticator> { AndroidBiometricAuthenticator(get()) }
}

// iosMain
val iosModule = module {
    single<BiometricAuthenticator> { IOSBiometricAuthenticator() }
}
```

## cinterop for C Libraries

For consuming C libraries directly in Kotlin/Native:

```kotlin
// shared/src/nativeInterop/cinterop/libcrypto.def
headers = openssl/sha.h
linkerOpts.ios = -lssl -lcrypto
compilerOpts = -I/usr/local/include

// build.gradle.kts
kotlin {
    iosArm64 {
        compilations.getByName("main") {
            cinterops {
                val libcrypto by creating {
                    defFile(project.file("src/nativeInterop/cinterop/libcrypto.def"))
                }
            }
        }
    }
}

// Usage in iosMain
import libcrypto.*

fun sha256(input: ByteArray): ByteArray {
    // Use C API directly from Kotlin
}
```

## Rules

- Use SKIE for all production KMP projects that target iOS. It eliminates the most painful ObjC bridging limitations (sealed classes, suspend functions, Flows, default parameters) with zero runtime cost.
- Direct Swift Export is experimental (Kotlin 2.2.20+). Do not use it in production yet. Track its progress for future adoption.
- Prefer the interface + DI pattern over expect/actual when the platform API has more than a few methods. It is more testable and easier to extend.
- Use expect/actual for simple platform declarations (single functions, properties, simple classes). Use interfaces for complex platform contracts.
- When using cinterop, define `.def` files in `src/nativeInterop/cinterop/` and configure them in the Gradle build script.
- Always test Swift consumption of shared APIs in an actual Xcode project. The ObjC bridging can produce surprising API shapes that look fine in Kotlin but are awkward in Swift.
- SKIE adds compile time but no runtime overhead. The generated Swift wrappers are thin and get inlined by the Swift compiler.
