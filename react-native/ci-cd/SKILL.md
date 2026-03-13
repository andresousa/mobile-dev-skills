---
name: ci-cd
description: When setting up CI/CD pipelines, build scripts, EAS Build, Xcode Cloud, or deployment workflows. Use when the user says "CI/CD," "build script," "deploy," "EAS," "Xcode Cloud," "GitHub Actions," or "app submission."
metadata:
  version: 2.0.0
  platform: react-native
---

# CI/CD

Build, test, and deploy pipelines for React Native apps. Choose the approach that fits your infrastructure.

## EAS Build (Expo Application Services)

Managed build service by Expo. Builds iOS and Android in the cloud without local Xcode/Android Studio.

### Setup

```bash
npm install -g eas-cli
eas login
eas build:configure
```

### Build Profiles

```json
// eas.json
{
  "build": {
    "development": {
      "developmentClient": true,
      "distribution": "internal"
    },
    "preview": {
      "distribution": "internal"
    },
    "production": {}
  },
  "submit": {
    "production": {
      "ios": { "ascAppId": "your-app-id" },
      "android": { "track": "internal" }
    }
  }
}
```

### Commands

```bash
eas build --platform ios --profile production
eas build --platform android --profile production
eas submit --platform ios                          # Submit to App Store
eas submit --platform android                      # Submit to Google Play
eas update --branch production --message "Bug fix" # OTA update
```

## Xcode Cloud

Native Apple CI. Runs post-clone scripts to set up the JS environment.

### Post-Clone Script

```bash
#!/bin/sh
# ios/ci_scripts/ci_post_clone.sh
set -e

export NVM_DIR="$HOME/.nvm"
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.39.7/install.sh | bash
[ -s "$NVM_DIR/nvm.sh" ] && \. "$NVM_DIR/nvm.sh"
nvm install 18
nvm use 18

cd ../..
npm install
npx expo prebuild --platform ios --clean
cd ios && pod install
```

```bash
chmod +x ios/ci_scripts/ci_post_clone.sh
```

Set secrets (API keys, tokens) in the Xcode Cloud workflow settings — never hardcode in the script.

## GitHub Actions

For teams that want full control. Example workflow for building and testing:

```yaml
# .github/workflows/build.yml
name: Build
on:
  push:
    branches: [main]
  pull_request:

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with: { node-version: 18 }
      - run: npm ci
      - run: npm test

  build-ios:
    needs: test
    runs-on: macos-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with: { node-version: 18 }
      - run: npm ci
      - run: npx expo prebuild --platform ios --clean
      - run: cd ios && pod install
      - run: xcodebuild -workspace ios/*.xcworkspace -scheme YourApp -sdk iphonesimulator -configuration Release build
```

## Local Build Commands

```bash
# Full clean build
npm install
npx expo prebuild --platform ios --clean
cd ios && pod install && cd ..
npx expo run:ios

# Quick rebuild (code changes only)
npx expo run:ios

# Reset Metro cache
npx expo start --clear

# Fix pod issues
cd ios && rm -rf Pods Podfile.lock && pod install --repo-update
```

## OTA Updates

EAS Update enables pushing JS bundle updates without a full App Store release:

```bash
eas update --branch production --message "Fix crash on settings screen"
```

Use for JS-only changes. Native code changes still require a full build.

## Rules

- Never hardcode API keys or secrets in build scripts — use environment variables or secrets managers
- Use `--clean` flag on prebuild in CI to avoid stale native code
- Test CI scripts locally before pushing
- Keep build profiles (dev/preview/prod) separate with appropriate signing
- OTA updates are for JS changes only — native changes require a full build and store submission
- Pin Node version in CI to avoid inconsistencies
