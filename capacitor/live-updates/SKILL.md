---
name: live-updates
description: When implementing over-the-air updates, live deployments, or instant app updates without app store review. Use when the user says "live update," "OTA," "hot update," "Capgo," "code push," or "instant deploy."
metadata:
  version: 1.0.0
  platform: capacitor
---

# Live Updates

Patterns for shipping over-the-air (OTA) updates to Capacitor apps. OTA updates let you push web layer changes (HTML, CSS, JS) directly to users without going through App Store or Play Store review. Native code changes still require a store submission.

## Why OTA Updates Matter

- Fix critical bugs in minutes instead of waiting days for store review
- A/B test UI changes on a subset of users
- Deploy on your own schedule, not the store's
- Roll back instantly if something breaks

Note: Ionic Appflow is shutting down in 2026. Capgo is the recommended replacement for Capacitor live updates.

## Capgo Setup

### Installation

```bash
npm install @capgo/capacitor-updater
npx cap sync
```

### Critical: notifyAppReady

You must call `notifyAppReady()` within 10 seconds of app startup. If the plugin does not receive this signal, it assumes the update is broken and triggers an automatic rollback to the previous working version.

```typescript
import { CapacitorUpdater } from '@capgo/capacitor-updater';

// Call this as early as possible in your app initialization
// Typically in your root component's mount/init lifecycle
CapacitorUpdater.notifyAppReady();
```

Place this call at the top level of your app entry point. Do not gate it behind async operations, network calls, or conditional logic. If it does not fire within 10 seconds, the user gets rolled back and your update is marked as failed.

### Capgo Cloud Setup

```bash
# Install the CLI
npm install -g @capgo/cli

# Authenticate with your Capgo account
npx @capgo/cli login

# Register your app (uses appId from capacitor.config.ts)
npx @capgo/cli app add

# Upload your first bundle
npm run build
npx @capgo/cli upload
```

## Update Strategies

### Automatic Updates (Recommended for Most Apps)

The plugin handles everything -- downloading, verifying, and applying updates. The user gets the new version on their next app launch.

```typescript
// capacitor.config.ts
const config: CapacitorConfig = {
  plugins: {
    CapacitorUpdater: {
      autoUpdate: true,  // Plugin manages the full lifecycle
    },
  },
};
```

With `autoUpdate: true`:

1. App launches and loads the current bundle
2. Plugin checks for updates in the background
3. If an update exists, it downloads silently
4. On the next app launch, the new bundle is applied
5. `notifyAppReady()` confirms the update works
6. If the app crashes or `notifyAppReady()` is not called, the plugin rolls back

### Manual Updates (Full Control)

Use manual mode when you need to control exactly when updates are downloaded and applied -- for example, showing a custom UI or requiring user confirmation.

```typescript
// capacitor.config.ts
const config: CapacitorConfig = {
  plugins: {
    CapacitorUpdater: {
      autoUpdate: false,
    },
  },
};
```

```typescript
import { CapacitorUpdater } from '@capgo/capacitor-updater';

async function checkForUpdate() {
  // Download the update bundle
  const update = await CapacitorUpdater.download({
    url: 'https://your-server.com/updates/latest.zip',
    version: '1.2.0',
  });

  // Apply it whenever you choose (e.g., after user confirms)
  await CapacitorUpdater.set(update);

  // The app reloads with the new bundle
  // notifyAppReady() must still be called after reload
}
```

## Channel-Based Deployment

Channels let you target different update streams to different user groups:

```bash
# Upload to a specific channel
npx @capgo/cli upload --channel production
npx @capgo/cli upload --channel staging
npx @capgo/cli upload --channel beta
```

Configure which channel a device pulls from:

```typescript
// capacitor.config.ts
const config: CapacitorConfig = {
  plugins: {
    CapacitorUpdater: {
      autoUpdate: true,
      defaultChannel: 'production',
    },
  },
};
```

You can also switch channels at runtime for beta testers:

```typescript
await CapacitorUpdater.setChannel({ channel: 'beta' });
```

Typical channel setup:

- **production**: Stable releases for all users
- **staging**: Pre-release testing with internal team
- **beta**: Early access for opted-in users

## Staged Rollouts

Deploy updates to a percentage of users before going to everyone:

```bash
# Roll out to 10% of users on the production channel
npx @capgo/cli upload --channel production --rollout 10

# If metrics look good, increase to 50%
npx @capgo/cli channel set production --rollout 50

# Then full rollout
npx @capgo/cli channel set production --rollout 100
```

Staged rollouts let you catch issues early. If crash rates spike for the 10% cohort, you can halt the rollout and push a fix before it reaches everyone.

## Automatic Rollback

Capgo has built-in crash detection. If an update causes the app to crash on startup (or `notifyAppReady()` is never called), the plugin automatically reverts to the last known good bundle.

The rollback flow:

1. New bundle is applied on app launch
2. App starts with the new code
3. If it crashes or `notifyAppReady()` is not called within 10 seconds, the plugin marks the bundle as failed
4. On next launch, the previous working bundle is loaded
5. The failed bundle is reported to Capgo so you see it in the dashboard

You do not need to write rollback logic yourself. Just make sure `notifyAppReady()` is called reliably.

## Encrypted and Signed Updates

Capgo supports end-to-end encryption and code signing to prevent tampering:

```bash
# Generate a key pair for your app
npx @capgo/cli key create

# Upload with encryption enabled
npx @capgo/cli upload --channel production
```

The public key is embedded in your app binary. Each update bundle is signed with your private key and verified before being applied. This ensures:

- Updates cannot be modified in transit (even if someone intercepts the download)
- Only bundles signed by your key are accepted
- The plugin rejects any bundle that fails signature verification

## CI/CD Integration

### GitHub Actions Example

```yaml
name: Deploy Live Update

on:
  push:
    branches: [main]

jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - uses: actions/setup-node@v4
        with:
          node-version: 20

      - run: npm ci

      - run: npm run build

      - name: Upload to Capgo
        run: bunx @capgo/cli upload --channel production
        env:
          CAPGO_TOKEN: ${{ secrets.CAPGO_TOKEN }}
```

Store your `CAPGO_TOKEN` in GitHub repository secrets. The `bunx @capgo/cli upload` command packages your `webDir` contents and pushes them to Capgo.

For staged rollouts in CI:

```yaml
      - name: Upload with staged rollout
        run: bunx @capgo/cli upload --channel production --rollout 10
        env:
          CAPGO_TOKEN: ${{ secrets.CAPGO_TOKEN }}
```

## Self-Hosted Option

If you need to keep update bundles on your own infrastructure, Capgo offers a self-hosted backend via Docker:

```bash
docker pull capgo/capgo
docker run -d -p 8080:8080 \
  -e DATABASE_URL=postgres://user:pass@db:5432/capgo \
  capgo/capgo
```

Then point your app to your self-hosted instance:

```typescript
// capacitor.config.ts
const config: CapacitorConfig = {
  plugins: {
    CapacitorUpdater: {
      autoUpdate: true,
      statsUrl: 'https://your-server.com',
      channelUrl: 'https://your-server.com',
      updateUrl: 'https://your-server.com',
    },
  },
};
```

Self-hosting gives you full control over update distribution, which may be required for regulatory compliance or air-gapped environments.

## Download Progress Listeners

Show users a progress indicator while an update downloads:

```typescript
import { CapacitorUpdater } from '@capgo/capacitor-updater';

CapacitorUpdater.addListener('download', (event) => {
  const percent = event.percent;  // 0 to 100
  console.log(`Download progress: ${percent}%`);
  // Update your UI progress bar here
});

CapacitorUpdater.addListener('downloadComplete', (event) => {
  console.log(`Download complete: ${event.bundle.version}`);
});

CapacitorUpdater.addListener('downloadFailed', (event) => {
  console.error(`Download failed: ${event.version}`);
});
```

These listeners work in both automatic and manual mode. In automatic mode, you can use them to show a subtle indicator. In manual mode, they are essential for providing feedback during the download step.

## Rules

- Always call `CapacitorUpdater.notifyAppReady()` at the top of your app initialization, before any async work
- Do not gate `notifyAppReady()` behind network calls, authentication, or feature flags -- it must fire within 10 seconds
- Use channels to separate production, staging, and beta deployments
- Start staged rollouts at 10% and increase gradually after monitoring crash rates
- Enable update encryption and signing for any app that handles sensitive data
- Store `CAPGO_TOKEN` in CI secrets, never in source code
- OTA updates only apply to web layer changes -- native plugin additions or native code changes require a store submission
- Test the rollback path by intentionally deploying a broken update to a test channel and verifying the app recovers
- Remove `server.url` from capacitor.config.ts before uploading an OTA bundle -- live reload and OTA updates are mutually exclusive
- Pin your `@capgo/capacitor-updater` version to avoid unexpected behavior from automatic major version bumps
