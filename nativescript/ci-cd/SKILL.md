---
name: ci-cd
description: When setting up continuous integration and deployment for NativeScript apps — GitHub Actions, Fastlane, build signing, TestFlight, Play Store uploads, or caching. Use when the user says "CI," "CD," "GitHub Actions," "Fastlane," "TestFlight," "Play Store," "build pipeline," "signing," "keystore," "provision profile," "release build," or "deploy."
metadata:
  version: 1.0.0
  platform: nativescript
  category: ci-cd
---

# CI/CD

GitHub Actions workflows, Fastlane integration, build commands with signing, and caching strategies for NativeScript apps.

## GitHub Actions — iOS Build (macOS Runner)

```yaml
# .github/workflows/build-ios.yml
name: Build iOS
on:
  push:
    branches: [main]

jobs:
  build-ios:
    runs-on: macos-14
    steps:
      - uses: actions/checkout@v4

      - name: Setup Node.js
        uses: actions/setup-node@v4
        with:
          node-version: '20'

      - name: Cache node_modules
        uses: actions/cache@v4
        with:
          path: node_modules
          key: ${{ runner.os }}-node-${{ hashFiles('package-lock.json') }}
          restore-keys: ${{ runner.os }}-node-

      - name: Install NativeScript CLI
        run: npm install -g nativescript

      - name: Install dependencies
        run: npm install

      - name: Setup Ruby & Fastlane
        uses: ruby/setup-ruby@v1
        with:
          ruby-version: '3.2'
          bundler-cache: true

      - name: Build iOS
        run: |
          ns build ios --release \
            --for-device \
            --provision "${{ secrets.PROVISION_PROFILE }}" \
            --certificate "${{ secrets.CERTIFICATE }}"

      - name: Deploy to TestFlight
        run: bundle exec fastlane ios beta
        env:
          APP_STORE_CONNECT_API_KEY: ${{ secrets.ASC_API_KEY }}
```

## GitHub Actions — Android Build (Ubuntu Runner)

```yaml
# .github/workflows/build-android.yml
name: Build Android
on:
  push:
    branches: [main]

jobs:
  build-android:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - name: Setup Node.js
        uses: actions/setup-node@v4
        with:
          node-version: '20'

      - name: Cache node_modules
        uses: actions/cache@v4
        with:
          path: node_modules
          key: ${{ runner.os }}-node-${{ hashFiles('package-lock.json') }}
          restore-keys: ${{ runner.os }}-node-

      - name: Cache Gradle
        uses: actions/cache@v4
        with:
          path: |
            ~/.gradle/caches
            ~/.gradle/wrapper
          key: ${{ runner.os }}-gradle-${{ hashFiles('**/*.gradle*') }}
          restore-keys: ${{ runner.os }}-gradle-

      - name: Setup Java
        uses: actions/setup-java@v4
        with:
          distribution: 'temurin'
          java-version: '17'

      - name: Install NativeScript CLI
        run: npm install -g nativescript

      - name: Install dependencies
        run: npm install

      - name: Decode keystore
        run: echo "${{ secrets.KEYSTORE_BASE64 }}" | base64 -d > keystore.jks

      - name: Build Android Release
        run: |
          ns build android --release \
            --key-store-path keystore.jks \
            --key-store-password ${{ secrets.KEYSTORE_PASSWORD }} \
            --key-store-alias ${{ secrets.KEYSTORE_ALIAS }} \
            --key-store-alias-password ${{ secrets.KEY_ALIAS_PASSWORD }} \
            --aab

      - name: Upload to Google Play
        uses: r0adkll/upload-google-play@v1
        with:
          serviceAccountJsonPlainText: ${{ secrets.GOOGLE_PLAY_JSON }}
          packageName: com.mycompany.myapp
          releaseFiles: platforms/android/app/build/outputs/bundle/release/app-release.aab
          track: internal
```

## Fastlane Configuration

### iOS Fastfile

```ruby
# ios/fastlane/Fastfile
default_platform(:ios)

platform :ios do
  desc "Push to TestFlight"
  lane :beta do
    match(type: "appstore", readonly: true)

    build_app(
      workspace: "platforms/ios/myapp.xcworkspace",
      scheme: "myapp",
      export_method: "app-store",
    )

    upload_to_testflight(skip_waiting_for_build_processing: true)
  end

  desc "Deploy to App Store"
  lane :release do
    match(type: "appstore", readonly: true)

    build_app(
      workspace: "platforms/ios/myapp.xcworkspace",
      scheme: "myapp",
      export_method: "app-store",
    )

    upload_to_app_store(
      skip_metadata: true,
      skip_screenshots: true,
    )
  end
end
```

### Android Fastfile

```ruby
# android/fastlane/Fastfile
default_platform(:android)

platform :android do
  desc "Deploy to Google Play Internal Track"
  lane :beta do
    upload_to_play_store(
      track: 'internal',
      aab: 'platforms/android/app/build/outputs/bundle/release/app-release.aab',
      json_key_data: ENV['GOOGLE_PLAY_JSON'],
    )
  end

  desc "Promote to Production"
  lane :release do
    upload_to_play_store(
      track: 'production',
      aab: 'platforms/android/app/build/outputs/bundle/release/app-release.aab',
      json_key_data: ENV['GOOGLE_PLAY_JSON'],
    )
  end
end
```

## NativeScript CLI Build Commands

```bash
# iOS Release Build
ns build ios --release --for-device

# Android Release Build (AAB for Play Store)
ns build android --release \
  --key-store-path ./keystore.jks \
  --key-store-password $STORE_PASS \
  --key-store-alias myalias \
  --key-store-alias-password $KEY_PASS \
  --aab  # Generate Android App Bundle

# Angular AOT + snapshot for best performance
ns build android --release --env.aot --env.snapshot

# Clean before release builds
ns clean
```

## Caching Strategy

Cache these paths in CI for faster builds:

| Path | Purpose | Key |
|------|---------|-----|
| `node_modules/` | npm packages | `hashFiles('package-lock.json')` |
| `~/.gradle/caches` | Android Gradle deps | `hashFiles('**/*.gradle*')` |
| `~/.gradle/wrapper` | Gradle wrapper | same as above |
| `platforms/` | Generated native projects | optional, rebuild is safer |

## Platform Version Requirements

- **iOS**: Apps must be built with Xcode 16+ (iOS 18 SDK) for App Store submission
- **Android**: New apps must target API level 35+ for Play Store submission

## Rules

- DO run `ns clean` before release builds to ensure a fresh build state
- DO cache `node_modules` and Gradle caches in CI — they save 2-5 minutes per build
- DO use `--aab` flag for Android Play Store builds — APKs are no longer accepted for new apps
- DO store signing credentials (keystores, provisioning profiles) as encrypted CI secrets
- DO use `macos-14` (or latest) runners for iOS builds — older runners may lack required Xcode versions
- DO use Fastlane `match` for iOS code signing management in team environments
- DON'T cache `platforms/` in CI — it is safer to regenerate it each build to avoid stale native code
- DON'T commit keystores or provisioning profiles to the repository
- DON'T skip the `--for-device` flag on iOS release builds — simulator builds cannot be submitted
- DON'T use `--env.snapshot` on iOS — V8 snapshots are Android-only
