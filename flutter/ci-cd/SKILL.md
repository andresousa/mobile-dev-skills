---
name: ci-cd
description: When setting up CI/CD pipelines, build flavors, GitHub Actions, or deployment workflows. Use when the user says "CI/CD," "build," "deploy," "flavors," "GitHub Actions," "Fastlane," or "app submission."
metadata:
  version: 1.0.0
  platform: flutter
---

# CI/CD

Build, test, and deploy pipelines for Flutter apps.

## Build Flavors (dev / staging / prod)

### Configuration

```dart
// lib/core/config/app_config.dart
sealed class Flavor {
  static const dev = 'dev';
  static const staging = 'staging';
  static const prod = 'prod';
}

class AppConfig {
  final String apiBaseUrl;
  final String appName;

  const AppConfig({required this.apiBaseUrl, required this.appName});

  factory AppConfig.fromFlavor(String flavor) {
    return switch (flavor) {
      Flavor.dev => const AppConfig(
        apiBaseUrl: 'https://api-dev.example.com',
        appName: 'MyApp Dev',
      ),
      Flavor.staging => const AppConfig(
        apiBaseUrl: 'https://api-staging.example.com',
        appName: 'MyApp Staging',
      ),
      Flavor.prod => const AppConfig(
        apiBaseUrl: 'https://api.example.com',
        appName: 'MyApp',
      ),
      _ => throw ArgumentError('Unknown flavor: $flavor'),
    };
  }
}
```

### Running with Flavors

```bash
# Using --dart-define-from-file
flutter run --dart-define-from-file=config/dev.json
flutter run --dart-define-from-file=config/prod.json

# Or inline
flutter run --dart-define=FLAVOR=dev
```

### Config Files

```json
// config/dev.json
{
  "FLAVOR": "dev",
  "API_URL": "https://api-dev.example.com"
}
```

```dart
// Reading in code
const flavor = String.fromEnvironment('FLAVOR', defaultValue: 'dev');
const apiUrl = String.fromEnvironment('API_URL');
```

## GitHub Actions

### Test & Build Workflow

```yaml
# .github/workflows/build.yml
name: Build & Test
on:
  push:
    branches: [main]
  pull_request:

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: subosito/flutter-action@v2
        with:
          flutter-version: '3.x'
          channel: stable
          cache: true
      - run: flutter pub get
      - run: dart run build_runner build --delete-conflicting-outputs
      - run: flutter analyze
      - run: flutter test

  build-android:
    needs: test
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: subosito/flutter-action@v2
        with:
          flutter-version: '3.x'
          channel: stable
          cache: true
      - run: flutter pub get
      - run: dart run build_runner build --delete-conflicting-outputs
      - run: flutter build apk --release --dart-define-from-file=config/prod.json
      - uses: actions/upload-artifact@v4
        with:
          name: app-release.apk
          path: build/app/outputs/flutter-apk/app-release.apk

  build-ios:
    needs: test
    runs-on: macos-latest
    steps:
      - uses: actions/checkout@v4
      - uses: subosito/flutter-action@v2
        with:
          flutter-version: '3.x'
          channel: stable
          cache: true
      - run: flutter pub get
      - run: dart run build_runner build --delete-conflicting-outputs
      - run: flutter build ios --release --no-codesign --dart-define-from-file=config/prod.json
```

## Linting — analysis_options.yaml

```yaml
# analysis_options.yaml
include: package:flutter_lints/flutter.yaml

analyzer:
  language:
    strict-casts: true
    strict-inference: true
    strict-raw-types: true
  exclude:
    - '**/*.g.dart'
    - '**/*.freezed.dart'

linter:
  rules:
    prefer_const_constructors: true
    prefer_const_declarations: true
    avoid_print: true
    prefer_final_locals: true
    sort_constructors_first: true
```

## Local Build Commands

```bash
# Run development
flutter run

# Run with specific flavor
flutter run --dart-define-from-file=config/dev.json

# Build release APK
flutter build apk --release

# Build release iOS
flutter build ios --release

# Build App Bundle (Play Store)
flutter build appbundle --release

# Clean rebuild
flutter clean && flutter pub get && flutter run

# Check for issues
flutter doctor
flutter analyze
```

## Code Generation

Run after modifying annotated files (Freezed, json_serializable, injectable, Riverpod):

```bash
# One-time build
dart run build_runner build --delete-conflicting-outputs

# Watch mode (auto-rebuild)
dart run build_runner watch --delete-conflicting-outputs
```

## Rules

- Use `--dart-define-from-file` for flavor configuration — don't hardcode environment values
- Run `flutter analyze` in CI — catch issues before they reach review
- Run `build_runner` in CI before analyze/test — generated files are needed
- Cache Flutter SDK in CI (`cache: true` in flutter-action) — saves 2-3 minutes per run
- Never commit generated files (`*.g.dart`, `*.freezed.dart`) — add them to `.gitignore`
- Use `flutter clean` when builds behave unexpectedly — stale caches cause weird errors
- Pin Flutter version in CI — avoid surprise breakages from SDK updates
- Use `--no-codesign` for iOS CI builds that don't deploy — signing requires certificates
