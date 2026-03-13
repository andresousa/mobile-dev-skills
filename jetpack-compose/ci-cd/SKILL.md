---
name: ci-cd
description: When setting up CI/CD, build variants, code signing, or Play Store deployment. Use when the user says "CI/CD," "GitHub Actions," "build variant," "signing," "R8," "ProGuard," or "Play Store."
metadata:
  version: 1.0.0
  platform: jetpack-compose
---

# CI/CD

Build variants, signing, GitHub Actions workflows, R8 optimization, and Play Store deployment.

## Gradle Build Variants

```kotlin
// app/build.gradle.kts
android {
    buildTypes {
        debug {
            applicationIdSuffix = ".debug"
            isDebuggable = true
        }
        release {
            isMinifyEnabled = true
            isShrinkResources = true
            proguardFiles(
                getDefaultProguardFile("proguard-android-optimize.txt"),
                "proguard-rules.pro"
            )
        }
    }

    flavorDimensions += "environment"
    productFlavors {
        create("staging") {
            dimension = "environment"
            applicationIdSuffix = ".staging"
            buildConfigField("String", "API_BASE_URL", "\"https://staging-api.example.com\"")
        }
        create("production") {
            dimension = "environment"
            buildConfigField("String", "API_BASE_URL", "\"https://api.example.com\"")
        }
    }
}
```

This produces variants: `stagingDebug`, `stagingRelease`, `productionDebug`, `productionRelease`.

## Signing Configuration

Store signing details in environment variables, never in version control:

```kotlin
// app/build.gradle.kts
android {
    signingConfigs {
        create("release") {
            storeFile = file(System.getenv("KEYSTORE_PATH") ?: "release.keystore")
            storePassword = System.getenv("KEYSTORE_PASSWORD") ?: ""
            keyAlias = System.getenv("KEY_ALIAS") ?: ""
            keyPassword = System.getenv("KEY_PASSWORD") ?: ""
        }
    }

    buildTypes {
        release {
            signingConfig = signingConfigs.getByName("release")
            // ...
        }
    }
}
```

For CI, encode the keystore as base64 and store it as a secret:

```bash
# Encode keystore locally
base64 -i release.keystore -o keystore.b64

# In CI, decode it back
echo "$KEYSTORE_BASE64" | base64 --decode > release.keystore
```

## GitHub Actions Workflow

```yaml
# .github/workflows/android.yml
name: Android CI

on:
  push:
    branches: [main]
  pull_request:
    branches: [main]

jobs:
  test:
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

      - name: Run unit tests
        run: ./gradlew testProductionDebugUnitTest

      - name: Run lint
        run: ./gradlew lintProductionDebug

  build-release:
    needs: test
    runs-on: ubuntu-latest
    if: github.ref == 'refs/heads/main'
    steps:
      - uses: actions/checkout@v4

      - name: Set up JDK 17
        uses: actions/setup-java@v4
        with:
          java-version: '17'
          distribution: 'temurin'

      - name: Setup Gradle
        uses: gradle/actions/setup-gradle@v4

      - name: Decode keystore
        run: echo "${{ secrets.KEYSTORE_BASE64 }}" | base64 --decode > app/release.keystore

      - name: Build release AAB
        env:
          KEYSTORE_PATH: release.keystore
          KEYSTORE_PASSWORD: ${{ secrets.KEYSTORE_PASSWORD }}
          KEY_ALIAS: ${{ secrets.KEY_ALIAS }}
          KEY_PASSWORD: ${{ secrets.KEY_PASSWORD }}
        run: ./gradlew bundleProductionRelease

      - name: Upload AAB artifact
        uses: actions/upload-artifact@v4
        with:
          name: release-aab
          path: app/build/outputs/bundle/productionRelease/*.aab
```

## R8 / ProGuard

R8 is the default code shrinker and obfuscator. Enable it in release builds:

```kotlin
buildTypes {
    release {
        isMinifyEnabled = true      // Enable R8 code shrinking and obfuscation
        isShrinkResources = true    // Remove unused resources
        proguardFiles(
            getDefaultProguardFile("proguard-android-optimize.txt"),
            "proguard-rules.pro"
        )
    }
}
```

Common ProGuard rules for Compose and serialization:

```pro
# proguard-rules.pro

# Kotlin Serialization
-keepattributes *Annotation*, InnerClasses
-dontnote kotlinx.serialization.AnnotationsKt
-keepclassmembers class kotlinx.serialization.json.** { *** Companion; }
-keepclasseswithmembers class kotlinx.serialization.json.** {
    kotlinx.serialization.KSerializer serializer(...);
}
-keep,includedescriptorclasses class com.example.app.**$$serializer { *; }
-keepclassmembers class com.example.app.** {
    *** Companion;
}
-keepclasseswithmembers class com.example.app.** {
    kotlinx.serialization.KSerializer serializer(...);
}

# Retrofit
-keepattributes Signature
-keepattributes Exceptions
-keep class retrofit2.** { *; }
-keepclassmembers,allowshrinking,allowobfuscation interface * {
    @retrofit2.http.* <methods>;
}
```

Test the release build locally before pushing to CI:

```bash
./gradlew assembleProductionRelease
```

## Play Store Deployment

### Using Gradle Play Publisher

```kotlin
// app/build.gradle.kts
plugins {
    id("com.github.triplet.play") version "3.11.0"
}

play {
    serviceAccountCredentials.set(file("play-service-account.json"))
    track.set("internal")           // internal -> alpha -> beta -> production
    defaultToAppBundles.set(true)
}
```

Deploy from CI:

```yaml
- name: Deploy to Play Store internal track
  env:
    ANDROID_PUBLISHER_CREDENTIALS: ${{ secrets.PLAY_SERVICE_ACCOUNT_JSON }}
  run: ./gradlew publishProductionReleaseBundle
```

### Using fastlane

```ruby
# fastlane/Fastfile
default_platform(:android)

platform :android do
  desc "Deploy to Play Store internal track"
  lane :deploy do
    gradle(task: "bundleProductionRelease")
    upload_to_play_store(
      track: "internal",
      aab: "app/build/outputs/bundle/productionRelease/app-production-release.aab",
      json_key: "play-service-account.json",
      skip_upload_metadata: true,
      skip_upload_images: true,
      skip_upload_screenshots: true
    )
  end
end
```

## AAB Format

The Play Store requires Android App Bundle (AAB) format, not APK. AAB lets Google Play generate optimized APKs per device configuration:

```bash
# Build AAB
./gradlew bundleProductionRelease

# Output at: app/build/outputs/bundle/productionRelease/app-production-release.aab
```

For local testing of AAB, use `bundletool`:

```bash
bundletool build-apks --bundle=app.aab --output=app.apks --local-testing
bundletool install-apks --apks=app.apks
```

## Version Management

Automate version codes based on CI build number:

```kotlin
// app/build.gradle.kts
android {
    defaultConfig {
        versionCode = System.getenv("BUILD_NUMBER")?.toIntOrNull() ?: 1
        versionName = "1.0.0"
    }
}
```

## Rules

- Never commit keystores, service account JSON files, or signing passwords to version control
- Always use AAB format for Play Store uploads -- APK uploads are no longer accepted for new apps
- Enable R8 (`isMinifyEnabled = true`) and resource shrinking (`isShrinkResources = true`) for all release builds
- Test release builds locally with `assembleRelease` before relying on CI -- R8 can strip code that debug builds preserve
- Use `productFlavors` for environment-specific configuration (API URLs, feature flags) and `buildTypes` for debug/release behavior
- Store the keystore as a base64-encoded GitHub secret, decode it in the CI workflow
- Use `setup-gradle` action for caching -- it handles Gradle wrapper and dependency caches automatically
- Pin JDK version to 17 for consistency across local and CI builds
- Run lint and unit tests before building the release artifact in CI
