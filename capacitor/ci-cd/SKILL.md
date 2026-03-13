---
name: ci-cd
description: When setting up build pipelines, continuous integration, deployment, or OTA updates for a Capacitor app. Use when the user says "CI/CD," "build pipeline," "deploy," "GitHub Actions," "Appflow," "Capgo," "cap sync," or "release."
metadata:
  version: 1.0.0
  platform: capacitor
---

# CI/CD

Capacitor build pipelines follow a multi-stage process: install dependencies, build web assets, sync to native projects, compile native binaries, and distribute. For web-only updates, OTA (over-the-air) tools can skip the app store entirely.

## Build Flow

```
npm install → npm run build → npx cap sync → native compile → distribute
```

- `npx cap sync` = `npx cap copy` (copies web assets to native dirs) + `npx cap update` (installs/updates native plugins)
- For web-only changes, `npx cap sync` alone can reduce rebuild time by ~40% vs full native rebuild

## Local Build Commands

```bash
# iOS
npm run build && npx cap sync ios
npx cap open ios                    # Opens Xcode, build from there
# Or command-line build:
xcodebuild -workspace ios/App/App.xcworkspace -scheme App \
  -configuration Release -archivePath build/App.xcarchive archive

# Android
npm run build && npx cap sync android
npx cap open android                # Opens Android Studio
# Or command-line build:
cd android && ./gradlew assembleRelease
```

## GitHub Actions: iOS Build

```yaml
# .github/workflows/ios.yml
name: iOS Build

on:
  push:
    branches: [main]

jobs:
  build-ios:
    runs-on: macos-14
    steps:
      - uses: actions/checkout@v4

      - uses: actions/setup-node@v4
        with:
          node-version: 20
          cache: 'npm'

      - name: Install dependencies
        run: npm ci

      - name: Build web
        run: npm run build

      - name: Sync Capacitor
        run: npx cap sync ios

      - name: Install CocoaPods
        run: cd ios/App && pod install

      - name: Import signing certificate
        env:
          P12_BASE64: ${{ secrets.IOS_P12_BASE64 }}
          P12_PASSWORD: ${{ secrets.IOS_P12_PASSWORD }}
          PROVISION_PROFILE_BASE64: ${{ secrets.IOS_PROVISION_PROFILE_BASE64 }}
        run: |
          CERT_PATH=$RUNNER_TEMP/cert.p12
          PP_PATH=$RUNNER_TEMP/profile.mobileprovision
          KEYCHAIN_PATH=$RUNNER_TEMP/app-signing.keychain-db

          echo -n "$P12_BASE64" | base64 --decode -o $CERT_PATH
          echo -n "$PROVISION_PROFILE_BASE64" | base64 --decode -o $PP_PATH

          security create-keychain -p "" $KEYCHAIN_PATH
          security set-keychain-settings -lut 21600 $KEYCHAIN_PATH
          security unlock-keychain -p "" $KEYCHAIN_PATH
          security import $CERT_PATH -P "$P12_PASSWORD" -A -t cert -f pkcs12 -k $KEYCHAIN_PATH
          security list-keychain -d user -s $KEYCHAIN_PATH

          mkdir -p ~/Library/MobileDevice/Provisioning\ Profiles
          cp $PP_PATH ~/Library/MobileDevice/Provisioning\ Profiles/

      - name: Build archive
        run: |
          xcodebuild -workspace ios/App/App.xcworkspace \
            -scheme App \
            -configuration Release \
            -archivePath build/App.xcarchive \
            archive \
            CODE_SIGN_STYLE=Manual

      - name: Export IPA
        run: |
          xcodebuild -exportArchive \
            -archivePath build/App.xcarchive \
            -exportOptionsPlist ios/exportOptions.plist \
            -exportPath build/

      - name: Upload to App Store Connect
        uses: apple-actions/upload-testflight-build@v1
        with:
          app-path: build/App.ipa
          issuer-id: ${{ secrets.APPSTORE_ISSUER_ID }}
          api-key-id: ${{ secrets.APPSTORE_KEY_ID }}
          api-private-key: ${{ secrets.APPSTORE_PRIVATE_KEY }}
```

## GitHub Actions: Android Build

```yaml
# .github/workflows/android.yml
name: Android Build

on:
  push:
    branches: [main]

jobs:
  build-android:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - uses: actions/setup-node@v4
        with:
          node-version: 20
          cache: 'npm'

      - uses: actions/setup-java@v4
        with:
          distribution: 'zulu'
          java-version: '17'

      - name: Install dependencies
        run: npm ci

      - name: Build web
        run: npm run build

      - name: Sync Capacitor
        run: npx cap sync android

      - name: Build AAB
        run: |
          cd android
          ./gradlew bundleRelease

      - name: Sign AAB
        uses: r0adkll/sign-android-release@v1
        with:
          releaseDirectory: android/app/build/outputs/bundle/release
          signingKeyBase64: ${{ secrets.ANDROID_SIGNING_KEY }}
          alias: ${{ secrets.ANDROID_KEY_ALIAS }}
          keyStorePassword: ${{ secrets.ANDROID_KEYSTORE_PASSWORD }}
          keyPassword: ${{ secrets.ANDROID_KEY_PASSWORD }}

      - name: Upload to Google Play
        uses: r0adkll/upload-google-play@v1
        with:
          serviceAccountJsonPlainText: ${{ secrets.GOOGLE_PLAY_SERVICE_ACCOUNT }}
          packageName: com.example.myapp
          releaseFiles: android/app/build/outputs/bundle/release/*.aab
          track: internal
```

## OTA Updates with Capgo

Capgo enables live updates for web-only changes without app store review. This is the recommended OTA solution since Appflow is shutting down in 2026.

```bash
# Install
npm install @capgo/capacitor-updater
npx cap sync

# CLI setup
npx @capgo/cli@latest init
```

```typescript
// capacitor.config.ts
plugins: {
  CapacitorUpdater: {
    autoUpdate: true,
  },
}
```

```typescript
// In your app initialization
import { CapacitorUpdater } from '@capgo/capacitor-updater';

// Notify that the app is ready (confirms update is stable)
CapacitorUpdater.notifyAppReady();
```

### Capgo CI Integration

```yaml
# Add to your GitHub Actions workflow after web build
- name: Deploy to Capgo
  run: bunx @capgo/cli upload --channel production
  env:
    CAPGO_TOKEN: ${{ secrets.CAPGO_TOKEN }}
```

Note: `bunx @capgo/cli upload` is the current recommended command. If using npm, `npx @capgo/cli@latest bundle upload` also works.

### Capgo Features

- End-to-end encryption for update bundles
- Auto-rollback if update causes crash
- Channel-based deployment (production, beta, staging)
- Partial updates (only changed files)
- Self-hosted option available
- Starts at $12/month (Solo plan)

## Fastlane Integration

Fastlane automates code signing, building, and uploading:

```ruby
# ios/fastlane/Fastfile
default_platform(:ios)

platform :ios do
  desc "Build and upload to TestFlight"
  lane :beta do
    build_app(
      workspace: "App.xcworkspace",
      scheme: "App",
      configuration: "Release"
    )
    upload_to_testflight
  end
end
```

```ruby
# android/fastlane/Fastfile
default_platform(:android)

platform :android do
  desc "Build and upload to Play Store"
  lane :beta do
    gradle(task: "bundleRelease")
    upload_to_play_store(
      track: "internal",
      aab: "app/build/outputs/bundle/release/app-release.aab"
    )
  end
end
```

## Version Management

```bash
# Bump version in package.json, then sync to native projects:
npm version patch     # or minor, major
npx cap sync

# Or use trapeze for native version management:
npx @trapezedev/configure run config.yaml
```

```yaml
# config.yaml (trapeze)
vars:
  VERSION: 1.2.3
  BUILD: 42
platforms:
  ios:
    targets:
      App:
        version: $VERSION
        buildNumber: $BUILD
  android:
    versionName: $VERSION
    versionCode: $BUILD
```

## Security Scanning in CI

Use `capsec` to audit Capacitor plugins for known vulnerabilities as a CI gate:

```yaml
- name: Security scan
  run: npx capsec scan --ci
```

This checks installed Capacitor plugins against known vulnerability databases and fails the build if issues are found.

## Rules

- Always run `npx cap sync` after web build and before native compile
- Use GitHub Actions for CI/CD — macOS runners required for iOS builds
- Use Capgo for OTA web updates; Appflow is being discontinued
- Keep native project files in source control (they are not disposable)
- Automate code signing with secrets stored in CI, never in the repo
- Use Fastlane for complex signing and upload workflows
- Tag releases in git to track which web bundle ships with which native version
- Test OTA updates on a staging channel before promoting to production
