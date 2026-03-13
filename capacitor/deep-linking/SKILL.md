---
name: deep-linking
description: When implementing deep links, universal links, app links, or custom URL schemes. Use when the user says "deep link," "universal link," "app link," "URL scheme," "appUrlOpen," or "deferred deep link."
metadata:
  version: 1.0.0
  platform: capacitor
---

# Deep Linking

Capacitor apps support three types of deep links: custom URL schemes (e.g., `myapp://`), iOS Universal Links (https domain-verified links), and Android App Links (https domain-verified links). Each has different setup requirements and trust levels.

## Link Type Comparison

| Type | Format | Verified | Fallback |
|------|--------|----------|----------|
| Custom URL Scheme | `myapp://path` | No | None (fails silently) |
| Universal Links (iOS) | `https://example.com/path` | Yes (Apple) | Opens in Safari |
| App Links (Android) | `https://example.com/path` | Yes (Google) | Opens in browser |

**Recommendation:** Use Universal Links and App Links for production. They provide domain verification, work with standard https URLs, and fall back gracefully to the browser when the app is not installed. Reserve custom URL schemes for development and OAuth callbacks.

## Plugin Setup

```bash
npm install @capacitor/app
npx cap sync
```

## Custom URL Schemes

Custom URL schemes are the simplest to set up but offer no domain verification, meaning any app could claim the same scheme.

### iOS Configuration

Add a URL Type in `ios/App/App/Info.plist`:

```xml
<key>CFBundleURLTypes</key>
<array>
  <dict>
    <key>CFBundleURLSchemes</key>
    <array>
      <string>myapp</string>
    </array>
    <key>CFBundleURLName</key>
    <string>com.example.myapp</string>
  </dict>
</array>
```

### Android Configuration

Add an intent filter in `android/app/src/main/AndroidManifest.xml` inside the main `<activity>`:

```xml
<intent-filter>
  <action android:name="android.intent.action.VIEW" />
  <category android:name="android.intent.category.DEFAULT" />
  <category android:name="android.intent.category.BROWSABLE" />
  <data android:scheme="myapp" />
</intent-filter>
```

## Universal Links (iOS)

Universal Links let iOS open your app when users tap an https link to your domain. They require a server-side configuration file and an entitlement in Xcode.

### 1. Host the Association File

Create `apple-app-site-association` (no file extension) and host it at `https://example.com/.well-known/apple-app-site-association`. Serve it with `Content-Type: application/json`.

```json
{
  "applinks": {
    "apps": [],
    "details": [
      {
        "appID": "TEAM_ID.com.example.myapp",
        "paths": [
          "/products/*",
          "/invite/*",
          "/share/*"
        ]
      }
    ]
  }
}
```

`TEAM_ID` is your Apple Developer Team ID. The `appID` format is `TEAM_ID.BUNDLE_ID`.

### 2. Add Associated Domains in Xcode

Open the project in Xcode. Go to Signing & Capabilities, add the Associated Domains capability, and add:

```
applinks:example.com
```

### 3. Capacitor Config

No additional Capacitor config is needed for Universal Links. The native iOS layer handles the association automatically.

## App Links (Android)

App Links are the Android equivalent of Universal Links. They use a Digital Asset Links file hosted on your domain to verify ownership.

### 1. Generate SHA256 Fingerprint

```bash
# From your release keystore
keytool -list -v -keystore my-release-key.keystore -alias my-alias | grep SHA256

# From debug keystore
keytool -list -v -keystore ~/.android/debug.keystore -alias androiddebugkey -storepass android | grep SHA256
```

### 2. Host the Asset Links File

Create `assetlinks.json` and host it at `https://example.com/.well-known/assetlinks.json`. Serve it with `Content-Type: application/json`.

```json
[
  {
    "relation": ["delegate_permission/common.handle_all_urls"],
    "target": {
      "namespace": "android_app",
      "package_name": "com.example.myapp",
      "sha256_cert_fingerprints": [
        "AB:CD:EF:12:34:56:78:90:AB:CD:EF:12:34:56:78:90:AB:CD:EF:12:34:56:78:90:AB:CD:EF:12:34:56:78:90"
      ]
    }
  }
]
```

Include both your debug and release fingerprints during development.

### 3. Android Manifest

Add an intent filter with `autoVerify="true"` in `android/app/src/main/AndroidManifest.xml` inside the main `<activity>`:

```xml
<intent-filter android:autoVerify="true">
  <action android:name="android.intent.action.VIEW" />
  <category android:name="android.intent.category.DEFAULT" />
  <category android:name="android.intent.category.BROWSABLE" />
  <data android:scheme="https" android:host="example.com" android:pathPrefix="/products" />
  <data android:scheme="https" android:host="example.com" android:pathPrefix="/invite" />
</intent-filter>
```

The `autoVerify="true"` attribute tells Android to check the `assetlinks.json` file at install time and verify domain ownership.

## JavaScript Handling

All deep link types are handled through the `@capacitor/app` plugin. There are two entry points: warm start (app is already running) and cold start (app is launched by the link).

### Warm Start

```typescript
import { App } from '@capacitor/app';

App.addListener('appUrlOpen', (event) => {
  // event.url contains the full URL: "myapp://products/123" or "https://example.com/products/123"
  const url = new URL(event.url);
  const path = url.pathname;

  console.log('Deep link received:', event.url);
  handleDeepLink(path, url.searchParams);
});
```

### Cold Start

```typescript
import { App } from '@capacitor/app';

async function checkLaunchUrl() {
  const launchUrl = await App.getLaunchUrl();
  if (launchUrl?.url) {
    const url = new URL(launchUrl.url);
    handleDeepLink(url.pathname, url.searchParams);
  }
}

// Call this once when your app initializes
checkLaunchUrl();
```

### Combined Initialization

```typescript
import { App } from '@capacitor/app';

function initDeepLinks(navigate: (path: string) => void) {
  // Handle warm start
  App.addListener('appUrlOpen', (event) => {
    const url = new URL(event.url);
    routeDeepLink(url, navigate);
  });

  // Handle cold start
  App.getLaunchUrl().then((result) => {
    if (result?.url) {
      const url = new URL(result.url);
      routeDeepLink(url, navigate);
    }
  });
}

function routeDeepLink(url: URL, navigate: (path: string) => void) {
  const path = url.pathname;
  const params = url.searchParams;

  if (path.startsWith('/products/')) {
    const id = path.split('/products/')[1];
    navigate(`/product/${id}`);
  } else if (path.startsWith('/invite/')) {
    const code = path.split('/invite/')[1];
    navigate(`/join?code=${code}`);
  } else {
    navigate(path);
  }
}
```

## React Router Integration

```typescript
import { useEffect } from 'react';
import { useNavigate } from 'react-router-dom';
import { App } from '@capacitor/app';

function useDeepLinks() {
  const navigate = useNavigate();

  useEffect(() => {
    const listener = App.addListener('appUrlOpen', (event) => {
      const url = new URL(event.url);
      const path = url.pathname;
      navigate(path);
    });

    // Check cold start
    App.getLaunchUrl().then((result) => {
      if (result?.url) {
        const url = new URL(result.url);
        navigate(url.pathname);
      }
    });

    return () => {
      listener.then((l) => l.remove());
    };
  }, [navigate]);
}

// Use in your App component
function AppRoot() {
  useDeepLinks();
  return <RouterProvider router={router} />;
}
```

## Vue Router Integration

```typescript
import { App as CapApp } from '@capacitor/app';
import { useRouter } from 'vue-router';
import { onMounted, onUnmounted } from 'vue';

export function useDeepLinks() {
  const router = useRouter();
  let listenerHandle: any;

  onMounted(async () => {
    listenerHandle = await CapApp.addListener('appUrlOpen', (event) => {
      const url = new URL(event.url);
      router.push(url.pathname);
    });

    const launchUrl = await CapApp.getLaunchUrl();
    if (launchUrl?.url) {
      const url = new URL(launchUrl.url);
      router.push(url.pathname);
    }
  });

  onUnmounted(() => {
    listenerHandle?.remove();
  });
}
```

## OAuth Callback Handling

Many OAuth providers redirect back to your app via a deep link after authentication. Use a custom URL scheme for the callback.

```typescript
import { App } from '@capacitor/app';
import { Browser } from '@capacitor/browser';

async function loginWithOAuth() {
  const redirectUri = 'myapp://auth/callback';
  const authUrl = `https://auth.provider.com/authorize?client_id=CLIENT_ID&redirect_uri=${encodeURIComponent(redirectUri)}&response_type=code`;

  // Listen for the callback before opening the browser
  const listener = await App.addListener('appUrlOpen', async (event) => {
    if (event.url.startsWith(redirectUri)) {
      const url = new URL(event.url);
      const code = url.searchParams.get('code');

      if (code) {
        // Exchange the authorization code for tokens
        await exchangeCodeForTokens(code);
      }

      await Browser.close();
      listener.remove();
    }
  });

  // Open the OAuth provider in an in-app browser
  await Browser.open({ url: authUrl });
}
```

Register the callback scheme (`myapp://`) in both iOS Info.plist and Android AndroidManifest.xml as shown in the Custom URL Schemes section above.

## Deferred Deep Links

Deferred deep links handle the case where a user taps a link but does not have the app installed yet. The link data is preserved through the install process and delivered on first launch.

Capacitor does not provide built-in deferred deep linking. Use a third-party service:

- **Firebase Dynamic Links** (deprecated, migrate away)
- **Branch.io** (`branch-cordova-sdk` with Capacitor adapter)
- **AppsFlyer** (`appsflyer-capacitor-plugin`)
- **Adjust** (via their Capacitor SDK)

### Basic Pattern with Branch

```bash
npm install branch-cordova-sdk
npx cap sync
```

```typescript
import branch from 'branch-cordova-sdk';

// Initialize on app start
branch.initSession().then((data) => {
  if (data['+clicked_branch_link']) {
    // User came from a Branch link (including deferred)
    const screen = data.screen;
    const id = data.content_id;
    navigate(`/${screen}/${id}`);
  }
});
```

## Testing Deep Links

### iOS Simulator

```bash
# Custom URL scheme
xcrun simctl openurl booted "myapp://products/123"

# Universal Link
xcrun simctl openurl booted "https://example.com/products/123"
```

### Android Emulator or Device

```bash
# Custom URL scheme
adb shell am start -a android.intent.action.VIEW -d "myapp://products/123" com.example.myapp

# App Link
adb shell am start -a android.intent.action.VIEW -d "https://example.com/products/123" com.example.myapp
```

### Verify App Links (Android)

```bash
# Check verification status
adb shell pm get-app-links com.example.myapp

# Force re-verification
adb shell pm verify-app-links --re-verify com.example.myapp
```

### Verify Universal Links (iOS)

Open the association file directly in a browser to confirm it is accessible:

```
https://example.com/.well-known/apple-app-site-association
```

Apple caches this file via its CDN. Changes can take up to 24 hours to propagate. During development, use the Apple App Search API Validation tool to check your file.

## Rules

- Prefer Universal Links and App Links over custom URL schemes for production use
- Always handle both cold start (`getLaunchUrl`) and warm start (`appUrlOpen`) paths
- Serve the `apple-app-site-association` file without a file extension and with `Content-Type: application/json`
- Include both debug and release SHA256 fingerprints in `assetlinks.json` during development
- Set `autoVerify="true"` on Android intent filters for App Links
- Use custom URL schemes for OAuth callbacks since they are more reliable across providers
- Test deep links on real devices; simulators and emulators may not fully verify domain association
- Remove deep link listeners on component unmount to prevent memory leaks
- Parse URLs defensively; handle malformed or unexpected paths without crashing
- Apple caches the association file aggressively; allow up to 24 hours for changes to propagate
