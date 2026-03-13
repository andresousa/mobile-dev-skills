---
name: ci-cd
description: When setting up continuous integration, automated builds, TestFlight distribution, or code signing. Use when the user says "CI/CD," "Xcode Cloud," "fastlane," "TestFlight," "code signing," or "GitHub Actions."
metadata:
  version: 1.0.0
  platform: swiftui
---

# CI/CD

Build automation and distribution pipelines for SwiftUI apps.

## Xcode Cloud Overview

Apple's first-party CI/CD service. Best for teams that want minimal configuration.

- Automatic builds triggered by branch, tag, or pull request
- TestFlight distribution built in
- Code signing handled automatically via App Store Connect
- No certificate management required
- Limited to Apple ecosystem (no Android, no custom scripts beyond ci_scripts/)

## fastlane + GitHub Actions (Recommended for Flexibility)

For more control over the pipeline, combine fastlane for build/signing logic with GitHub Actions as the runner.

### Fastfile

```ruby
# Fastfile
default_platform(:ios)

platform :ios do
  desc "Build and upload to TestFlight"
  lane :beta do
    setup_ci                              # Temporary keychain on CI
    match(type: "appstore", readonly: true) # Fetch signing certs
    build_app(
      scheme: "MyApp",
      export_method: "app-store"
    )
    upload_to_testflight(skip_waiting_for_build_processing: true)
  end
end
```

### GitHub Actions Workflow

```yaml
# .github/workflows/ios.yml
name: iOS Build
on:
  push:
    branches: [main]

jobs:
  build:
    runs-on: macos-14
    steps:
      - uses: actions/checkout@v4
      - uses: maxim-lobanov/setup-xcode@v1
        with:
          xcode-version: latest-stable
      - run: bundle install
      - run: bundle exec fastlane beta
        env:
          MATCH_PASSWORD: ${{ secrets.MATCH_PASSWORD }}
          APP_STORE_CONNECT_API_KEY_KEY_ID: ${{ secrets.ASC_KEY_ID }}
          APP_STORE_CONNECT_API_KEY_ISSUER_ID: ${{ secrets.ASC_ISSUER_ID }}
          APP_STORE_CONNECT_API_KEY_KEY: ${{ secrets.ASC_KEY }}
```

## fastlane match for Code Signing

`match` stores certificates and provisioning profiles in a private Git repo. All team members and CI pull from the same source of truth.

- Use `setup_ci` to create a temporary keychain on CI runners
- Prefer App Store Connect API keys over Apple ID authentication
- Store all secrets in GitHub Actions secrets, never in code

## App Store Connect API Keys

Generate an API key in App Store Connect under Users and Access. Provide the key ID, issuer ID, and the `.p8` key content as CI secrets. This avoids Apple ID two-factor authentication issues on CI.

## SPM Caching on CI

SPM resolves packages on every build by default. Cache the resolution directory to speed up CI runs.

- Cache directory: `~/Library/Caches/org.swift.swiftpm/`
- Use `xcodebuild -resolvePackageDependencies` as an explicit step before building
- In GitHub Actions, use `actions/cache` targeting the SPM cache path

## macos-14 Runner

GitHub Actions `macos-14` runners ship with Apple Silicon (M1) and Xcode 15+. Use `maxim-lobanov/setup-xcode` to pin a specific Xcode version.

## Rules

- Xcode Cloud for simple TestFlight delivery; fastlane + GitHub Actions for complex pipelines.
- Always use API keys over passwords for App Store Connect authentication.
- Cache SPM dependencies on CI for faster builds.
- Keep signing certs in a fastlane match repo (separate private repo).
- Build with the latest Xcode version Apple requires for App Store submissions.
