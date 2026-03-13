---
name: ci-cd
description: When setting up CI/CD for KMP projects. Use when the user says "CI/CD," "GitHub Actions," "KMMBridge," "XCFramework," "CocoaPods," "SPM," or "build pipeline."
metadata:
  version: 1.0.0
  platform: kotlin-multiplatform
---

# CI/CD

Build pipelines for Kotlin Multiplatform projects. Android and iOS have different toolchain requirements, so they run as separate jobs.

## GitHub Actions -- Android Build and Deploy

```yaml
# .github/workflows/android-release.yml
name: Android Release

on:
  push:
    tags:
      - 'v*'

jobs:
  build-android:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - name: Set up JDK 17
        uses: actions/setup-java@v4
        with:
          java-version: '17'
          distribution: 'temurin'

      - name: Setup Gradle
        uses: gradle/actions/setup-gradle@v4

      - name: Cache Gradle packages
        uses: actions/cache@v4
        with:
          path: |
            ~/.gradle/caches
            ~/.gradle/wrapper
          key: ${{ runner.os }}-gradle-${{ hashFiles('**/*.gradle*', '**/gradle-wrapper.properties') }}

      - name: Decode Keystore
        env:
          KEYSTORE_BASE64: ${{ secrets.KEYSTORE_BASE64 }}
        run: echo "$KEYSTORE_BASE64" | base64 -d > androidApp/keystore.jks

      - name: Build Release AAB
        run: ./gradlew androidApp:bundleRelease
        env:
          KEYSTORE_PASSWORD: ${{ secrets.KEYSTORE_PASSWORD }}
          KEY_ALIAS: ${{ secrets.KEY_ALIAS }}
          KEY_PASSWORD: ${{ secrets.KEY_PASSWORD }}

      - name: Upload to Play Store
        uses: r0adkll/upload-google-play@v1
        with:
          serviceAccountJsonPlainText: ${{ secrets.PLAY_SERVICE_ACCOUNT_JSON }}
          packageName: com.example.app
          releaseFiles: androidApp/build/outputs/bundle/release/androidApp-release.aab
          track: internal
```

## GitHub Actions -- iOS Build and Deploy

```yaml
# .github/workflows/ios-release.yml
name: iOS Release

on:
  push:
    tags:
      - 'v*'

jobs:
  build-ios:
    runs-on: macos-14  # Apple Silicon runner
    steps:
      - uses: actions/checkout@v4

      - name: Set up JDK 17
        uses: actions/setup-java@v4
        with:
          java-version: '17'
          distribution: 'temurin'

      - name: Setup Gradle
        uses: gradle/actions/setup-gradle@v4

      - name: Cache Kotlin/Native
        uses: actions/cache@v4
        with:
          path: ~/.konan
          key: ${{ runner.os }}-konan-${{ hashFiles('**/*.gradle*') }}

      - name: Install CocoaPods
        run: gem install cocoapods

      - name: Pod Install
        working-directory: iosApp
        run: pod install

      - name: Install Fastlane
        run: gem install fastlane

      - name: Build and Upload to App Store Connect
        working-directory: iosApp
        run: fastlane release
        env:
          APP_STORE_CONNECT_API_KEY_ID: ${{ secrets.ASC_KEY_ID }}
          APP_STORE_CONNECT_API_ISSUER_ID: ${{ secrets.ASC_ISSUER_ID }}
          APP_STORE_CONNECT_API_KEY: ${{ secrets.ASC_API_KEY }}
          MATCH_PASSWORD: ${{ secrets.MATCH_PASSWORD }}
```

## Shared Tests CI

```yaml
# .github/workflows/test.yml
name: Tests

on:
  pull_request:
    branches: [main]

jobs:
  shared-tests:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-java@v4
        with:
          java-version: '17'
          distribution: 'temurin'
      - name: Run shared tests (JVM)
        run: ./gradlew shared:jvmTest

  android-tests:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-java@v4
        with:
          java-version: '17'
          distribution: 'temurin'
      - name: Run Android tests
        run: ./gradlew androidApp:testDebugUnitTest

  ios-tests:
    runs-on: macos-14
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-java@v4
        with:
          java-version: '17'
          distribution: 'temurin'
      - name: Run iOS tests
        run: ./gradlew shared:iosSimulatorArm64Test
```

## iOS Framework Distribution -- CocoaPods

The officially supported KMP integration for iOS:

```kotlin
// shared/build.gradle.kts
kotlin {
    cocoapods {
        summary = "Shared KMP module"
        homepage = "https://example.com"
        version = "1.0"
        ios.deploymentTarget = "16.0"
        podfile = project.file("../iosApp/Podfile")
        framework {
            baseName = "shared"
            isStatic = true
        }
    }
}
```

```ruby
# iosApp/Podfile
platform :ios, '16.0'

target 'iosApp' do
  use_frameworks!
  pod 'shared', :path => '../shared'
end
```

## iOS Framework Distribution -- SPM via KMMBridge

KMMBridge publishes pre-built XCFrameworks that iOS teams consume via Swift Package Manager. This is the recommended approach when the iOS team works in a separate repository.

```kotlin
// shared/build.gradle.kts
plugins {
    kotlin("multiplatform")
    id("co.touchlab.kmmbridge") version "1.1.2"
}

kmmbridge {
    mavenPublishArtifacts()  // or githubReleaseArtifacts()
    spm()
}
```

The iOS team then adds the published package as an SPM dependency pointing to the generated repository.

## Direct XCFramework (Manual)

```kotlin
kotlin {
    val xcf = XCFramework("shared")
    listOf(iosX64(), iosArm64(), iosSimulatorArm64()).forEach {
        it.binaries.framework {
            baseName = "shared"
            isStatic = true
            xcf.add(this)
        }
    }
}
```

```bash
# Build command
./gradlew assembleSharedXCFramework
# Output: shared/build/XCFrameworks/release/shared.xcframework
```

## Fastlane Configuration for iOS

```ruby
# iosApp/fastlane/Fastfile
default_platform(:ios)

platform :ios do
  desc "Build and upload to TestFlight"
  lane :release do
    setup_ci if is_ci

    match(
      type: "appstore",
      readonly: true,
      git_url: "https://github.com/org/certificates.git"
    )

    build_app(
      workspace: "iosApp.xcworkspace",
      scheme: "iosApp",
      export_method: "app-store"
    )

    upload_to_testflight(
      api_key: app_store_connect_api_key
    )
  end
end
```

## CocoaPods vs SPM Comparison

| Aspect | CocoaPods | SPM (via KMMBridge) |
|--------|-----------|-------------------|
| Official KMP support | Yes | Community tooling (KMMBridge) |
| Setup complexity | Low | Medium |
| iOS team familiarity | Declining | Growing (Apple-native) |
| Pre-built binaries | Via KMMBridge | Via KMMBridge |
| Local development | Pod install from source | Requires published framework |
| CI caching | Mature | Good |

## Play Store Release — KMP-Specific Gotchas

KMP release has several multi-module traps that don't exist in single-module Android projects.

### Identify the Android Module First

KMP templates name the Android module differently:
- `composeApp/` — Compose Multiplatform (KMP Wizard default)
- `androidApp/` — classic KMP template

The module name determines the build command AND the output filename — it is never `app-release.aab`:

```bash
# Compose Multiplatform template
./gradlew :composeApp:bundleRelease
# Output: composeApp/build/outputs/bundle/release/composeApp-release.aab

# Classic KMP template
./gradlew :androidApp:bundleRelease
# Output: androidApp/build/outputs/bundle/release/androidApp-release.aab
```

### Shared Module Variant Mismatch

The #1 KMP release build failure: `Could not resolve :shared` or `No matching variant of :shared was found`.

This happens when the shared module doesn't define a `release` build type but the Android module requests one for `bundleRelease`.

Fix in the **consuming** module (preferred — no changes to shared):

```kotlin
// composeApp/build.gradle.kts
android {
    buildTypes {
        release {
            matchingFallbacks += listOf("release", "debug")
        }
    }
}
```

Or fix in the **shared** module by explicitly declaring build types:

```kotlin
// shared/build.gradle.kts
android {
    buildTypes {
        release { }
        debug { }
    }
}
```

### consumerProguardFiles for Shared Modules

R8 rules in `composeApp/proguard-rules.pro` do NOT apply to shared module classes. If `shared/` uses Ktor, kotlinx.serialization, or kotlinx.datetime, those rules must be published via `consumerProguardFiles`:

```kotlin
// shared/build.gradle.kts
android {
    defaultConfig {
        consumerProguardFiles("consumer-rules.pro")
    }
}
```

```pro
# shared/consumer-rules.pro

# Coroutines
-keepnames class kotlinx.coroutines.internal.MainDispatcherFactory {}
-keepnames class kotlinx.coroutines.CoroutineExceptionHandler {}
-keepclassmembers class kotlinx.coroutines.** { volatile <fields>; }

# kotlinx.serialization
-keepattributes *Annotation*, InnerClasses
-dontnote kotlinx.serialization.AnnotationsKt
-keepclassmembers class kotlinx.serialization.json.** { *** Companion; }
-keep,includedescriptorclasses class **$$serializer { *; }
-keepclassmembers class * { @kotlinx.serialization.Serializable *; }

# Ktor (engine loaded via ServiceLoader — R8 strips it without this)
-keep class io.ktor.** { *; }
-dontwarn io.ktor.**
-keep class io.ktor.client.engine.** { *; }

# kotlinx.datetime (JVM implementation classes stripped by R8)
-keep class kotlinx.datetime.** { *; }
-dontwarn kotlinx.datetime.**
```

### Keystore Generation (PKCS12)

```bash
keytool -genkeypair \
  -alias upload \
  -keyalg RSA -keysize 2048 \
  -validity 10000 \
  -storetype PKCS12 \
  -keystore upload-keystore.jks
```

**Critical**: With PKCS12, store password and key password must be identical. `keytool` silently uses the store password for the key. Different passwords → signing fails with misleading "Cannot recover key" error.

### Signing Configuration

```kotlin
// composeApp/build.gradle.kts
import java.util.Properties

val keystoreProperties = Properties().apply {
    val file = rootProject.file("keystore.properties")
    if (file.exists()) load(file.inputStream())
}

android {
    signingConfigs {
        create("release") {
            keyAlias = keystoreProperties["keyAlias"] as String
            keyPassword = keystoreProperties["keyPassword"] as String
            storeFile = file(keystoreProperties["storeFile"] as String)
            storePassword = keystoreProperties["storePassword"] as String
        }
    }
    buildTypes {
        release {
            isMinifyEnabled = true
            isShrinkResources = true
            signingConfig = signingConfigs.getByName("release")
            proguardFiles(
                getDefaultProguardFile("proguard-android-optimize.txt"),
                "proguard-rules.pro"
            )
            // Variant fallback for shared modules that don't define release
            matchingFallbacks += listOf("release", "debug")
        }
    }
}
```

### Release Checklist

- [ ] AAB signed with **upload** key (not debug) — verify with `keytool -printcert -jarfile`
- [ ] `versionCode` is higher than previous upload
- [ ] `keystore.properties` and `*.jks` are in `.gitignore`
- [ ] `isMinifyEnabled = true` and `isShrinkResources = true` both set
- [ ] Shared module has `consumerProguardFiles` if it uses Ktor/serialization/datetime
- [ ] Variant alignment set (`matchingFallbacks` or explicit `release` build type in shared)
- [ ] CI uploads `<module>-release.aab`, not `app-release.aab`
- [ ] Tested signed AAB on a real device — R8 issues only appear in release builds

## Rules

- Always cache `~/.konan` in CI. The Kotlin/Native compiler cache saves 2-5 minutes per build.
- Set `isStatic = true` on all iOS framework binaries. Dynamic frameworks cause embedding issues and increase app launch time.
- Run shared tests on JVM first (`shared:jvmTest`). JVM tests are roughly 10x faster than iOS simulator tests and catch most issues.
- Use `macos-14` (Apple Silicon) runners for iOS jobs. They are significantly faster for Kotlin/Native compilation than Intel runners.
- Use Ubuntu runners for Android and JVM-only jobs. They are cheaper and faster to provision.
- Run Android and iOS build jobs in parallel. They have no dependencies on each other.
- Use Fastlane with `match` for iOS code signing in CI. It handles certificate and provisioning profile management cleanly.
- Use KMMBridge when the iOS team works in a separate repository and wants to consume the shared module as a pre-built binary via SPM.
- Use CocoaPods when the iOS app lives in the same repository as the KMP project and you want the simplest local development experience.
- Never assume the Android AAB is named `app-release.aab` — KMP output filenames match the module name (`composeApp-release.aab` or `androidApp-release.aab`).
- Never use Groovy DSL (`.gradle`) in a KMP project — the KMP Gradle plugin only supports `.gradle.kts`. Mixing DSLs silently breaks multiplatform dependency resolution.
- Put ProGuard rules for shared module libraries in `shared/consumer-rules.pro` via `consumerProguardFiles` — rules in the Android module's `proguard-rules.pro` do not apply to shared module code.
- Always test the signed AAB on a real device before submitting to Play Store — R8 stripping issues (Ktor engine, serialization) only manifest in release builds, not debug builds.
- With PKCS12 keystores, store password and key password must be identical — use the same value for both when running `keytool`.
