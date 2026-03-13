---
name: upgrade
description: When upgrading React Native versions, updating Expo SDK, or migrating between major versions. Use when the user says "upgrade," "update RN," "bump version," "migrate," or "upgrade React Native."
metadata:
  version: 1.0.0
  platform: react-native
---

# Upgrading React Native

Step-by-step process for upgrading React Native and Expo SDK versions safely.

## Before You Start

1. Ensure the app builds and runs successfully on the current version
2. Commit all changes — create a clean upgrade branch
3. Check the release notes for breaking changes

## Upgrade Process

### Step 1: Identify Current and Target Versions

```bash
# Current RN version
npx react-native --version

# Current Expo SDK
npx expo --version

# Check package.json for exact versions
cat package.json | grep -E "react-native|expo"
```

### Step 2: Get the Diff

Use the React Native Upgrade Helper to see what changed between versions:

```
https://react-native-community.github.io/upgrade-helper/?from=CURRENT&to=TARGET
```

Or fetch the diff programmatically from rn-diff-purge:

```
https://raw.githubusercontent.com/react-native-community/rn-diff-purge/diffs/diffs/CURRENT..TARGET.diff
```

### Step 3: Update Dependencies

For Expo-based projects:

```bash
# Upgrade Expo SDK (handles most dependency updates)
npx expo install expo@latest

# Fix dependency versions to match new SDK
npx expo install --fix
```

For bare React Native:

```bash
# Update core packages
npm install react-native@TARGET_VERSION

# Update React to matching version
npm install react@MATCHING_VERSION
```

### Step 4: Apply Template Changes

Review the diff from Step 2 and apply changes to:
- `ios/Podfile`
- `android/build.gradle` and `android/app/build.gradle`
- `metro.config.js`
- `babel.config.js`
- Any native configuration files

When applying changes, replace the template app name (`RnDiffApp`) with your actual project name.

### Step 5: Regenerate Native Projects

```bash
# For Expo projects — cleanest approach
npx expo prebuild --clean

# Then install pods
cd ios && pod install && cd ..
```

### Step 6: Check Third-Party Dependencies

After upgrading, verify compatibility of native dependencies:

```bash
# Check for known compatibility issues
npx expo doctor

# Or manually check each native dependency
npm outdated
```

Common packages that need attention during upgrades:
- `react-native-reanimated` — major versions often tied to RN versions
- `react-native-gesture-handler` — check compatibility table
- `react-native-screens` — usually needs matching update
- `@react-navigation/*` — check peer dependencies

### Step 7: Build and Test

```bash
# Clean build
npx expo prebuild --platform ios --clean
cd ios && pod install && cd ..
npx expo run:ios

# Also test Android
npx expo run:android
```

### Step 8: Post-Upgrade Checklist

- [ ] App launches without crash
- [ ] Navigation works (all screens reachable)
- [ ] Animations are smooth
- [ ] Native modules function correctly
- [ ] In-app purchases work (sandbox)
- [ ] Push notifications received
- [ ] Deep links resolve correctly
- [ ] No new deprecation warnings in console

## Expo SDK Upgrades

Expo SDK upgrades are the most common upgrade path. Each SDK version pins a specific React Native version.

```bash
# Upgrade to latest SDK
npx expo install expo@latest

# Upgrade to specific SDK
npx expo install expo@^54.0.0

# Fix all dependency versions
npx expo install --fix

# Check for issues
npx expo doctor
```

## Troubleshooting

### Build fails after upgrade

```bash
# Nuclear option — regenerate everything
rm -rf node_modules ios android
npm install
npx expo prebuild --clean
cd ios && pod install && cd ..
```

### Pod install fails

```bash
cd ios
rm -rf Pods Podfile.lock
pod install --repo-update
```

### Metro bundler errors

```bash
npx expo start --clear
```

### Type errors after upgrade

```bash
# Update TypeScript types
npm install --save-dev @types/react@latest @types/react-native@latest
```

## Rules

- Always upgrade on a dedicated branch — never on main
- Read release notes before upgrading — check for breaking changes
- Upgrade Expo SDK first, then fix dependencies with `npx expo install --fix`
- Use `npx expo prebuild --clean` to regenerate native projects cleanly
- Test on both platforms after upgrading
- Don't skip major versions — upgrade incrementally if you're far behind
- Run `npx expo doctor` after every upgrade to catch compatibility issues
