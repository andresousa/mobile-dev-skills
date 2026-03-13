---
name: navigation
description: When implementing routing, navigation, deep linking, or handling the Android back button in a Capacitor app. Use when the user says "routing," "navigation," "deep link," "universal link," "back button," or "app links."
metadata:
  version: 1.0.0
  platform: capacitor
---

# Navigation

Navigation in Capacitor apps happens entirely in the web layer using your framework's router. Capacitor adds native deep linking, back button handling, and app-level lifecycle events.

## Web-Layer Routing

Routing is handled by your web framework. Capacitor does not provide or enforce a router.

### React (React Router)

```typescript
// App.tsx
import { BrowserRouter, Routes, Route } from 'react-router-dom';

function App() {
  return (
    <BrowserRouter>
      <Routes>
        <Route path="/" element={<Home />} />
        <Route path="/profile/:id" element={<Profile />} />
        <Route path="/settings" element={<Settings />} />
      </Routes>
    </BrowserRouter>
  );
}
```

### Ionic React (IonReactRouter)

```typescript
import { IonApp, IonRouterOutlet } from '@ionic/react';
import { IonReactRouter } from '@ionic/react-router';

function App() {
  return (
    <IonApp>
      <IonReactRouter>
        <IonRouterOutlet>
          <Route exact path="/" component={Home} />
          <Route path="/profile/:id" component={Profile} />
        </IonRouterOutlet>
      </IonReactRouter>
    </IonApp>
  );
}
```

IonRouterOutlet provides native-quality page transitions (push/pop animations) that plain React Router does not.

### Vue Router

```typescript
import { createRouter, createWebHistory } from 'vue-router';

const router = createRouter({
  history: createWebHistory(),
  routes: [
    { path: '/', component: Home },
    { path: '/profile/:id', component: Profile },
  ],
});
```

### Angular Router

```typescript
const routes: Routes = [
  { path: '', component: HomePage },
  { path: 'profile/:id', component: ProfilePage },
  { path: 'settings', loadChildren: () => import('./settings/settings.module').then(m => m.SettingsModule) },
];
```

## Deep Linking

Deep links allow external URLs to open specific screens in your app. Capacitor uses the `@capacitor/app` plugin to receive deep link events.

### Step 1: Configure Native Deep Links

**iOS (Universal Links)** — Host an `apple-app-site-association` file on your domain:

```json
{
  "applinks": {
    "apps": [],
    "details": [
      {
        "appID": "TEAM_ID.com.example.myapp",
        "paths": ["/profile/*", "/settings"]
      }
    ]
  }
}
```

Host at: `https://yourdomain.com/.well-known/apple-app-site-association`

In Xcode, add the Associated Domains capability: `applinks:yourdomain.com`

**Android (App Links)** — Host an `assetlinks.json` file:

```json
[{
  "relation": ["delegate_permission/common.handle_all_urls"],
  "target": {
    "namespace": "android_app",
    "package_name": "com.example.myapp",
    "sha256_cert_fingerprints": ["YOUR_SHA256_FINGERPRINT"]
  }
}]
```

Host at: `https://yourdomain.com/.well-known/assetlinks.json`

Add intent filters in `android/app/src/main/AndroidManifest.xml`:

```xml
<intent-filter android:autoVerify="true">
  <action android:name="android.intent.action.VIEW" />
  <category android:name="android.intent.category.DEFAULT" />
  <category android:name="android.intent.category.BROWSABLE" />
  <data android:scheme="https" android:host="yourdomain.com" android:pathPrefix="/profile" />
</intent-filter>
```

### Step 2: Handle Deep Links in JavaScript

There are two scenarios: the app is already running (warm start) and the app was terminated (cold start). Both must be handled.

```typescript
import { App } from '@capacitor/app';

// Warm start: app is already running when the deep link arrives
App.addListener('appUrlOpen', (event) => {
  // event.url = "https://yourdomain.com/profile/123"
  const url = new URL(event.url);
  const path = url.pathname;   // "/profile/123"

  // Hand off to your router
  router.push(path);
});

// Cold start: app was terminated, launched via deep link
// Call this once during app initialization
async function handleColdStartDeepLink() {
  const launchUrl = await App.getLaunchUrl();
  if (launchUrl?.url) {
    const url = new URL(launchUrl.url);
    router.push(url.pathname);
  }
}
```

### Testing Deep Links

Use these commands to test deep links on simulators and emulators:

```bash
# iOS Simulator
xcrun simctl openurl booted "myapp://profile/123"
xcrun simctl openurl booted "https://yourdomain.com/profile/123"

# Android Emulator / Device
adb shell am start -a android.intent.action.VIEW -d "myapp://profile/123"
adb shell am start -a android.intent.action.VIEW -d "https://yourdomain.com/profile/123"
```

### Custom URL Schemes

For custom schemes (e.g., `myapp://`), configure in native projects:

**iOS:** Add URL type in Xcode > Info > URL Types
**Android:** Add intent filter with custom scheme in AndroidManifest.xml

```typescript
// Same listener handles both universal links and custom schemes
App.addListener('appUrlOpen', (event) => {
  // event.url = "myapp://profile/123"
  const slug = event.url.split('myapp://').pop();
  if (slug) router.push('/' + slug);
});
```

## Android Back Button Handling

The hardware back button on Android requires explicit handling. Use `@capacitor/app`:

```typescript
import { App } from '@capacitor/app';

// Listen for Android back button
App.addListener('backButton', ({ canGoBack }) => {
  if (canGoBack) {
    window.history.back();
  } else {
    // At root — optionally exit or show confirmation
    App.exitApp();
  }
});
```

### Ionic Framework Back Button (Prioritized Handlers)

Ionic provides a more sophisticated back button system with priority levels:

```typescript
import { useIonRouter } from '@ionic/react';

// Ionic automatically handles:
// 1. Close open overlay (highest priority)
// 2. Pop current navigation stack
// 3. Navigate back in history
// 4. Exit app (lowest priority)

// Custom override with priority
document.addEventListener('ionBackButton', (ev: any) => {
  ev.detail.register(10, () => {
    // Priority 10 handler — runs before default handlers
    console.log('Custom back handler');
  });
});
```

## App State and Lifecycle

```typescript
import { App } from '@capacitor/app';

// App moved to foreground
App.addListener('appStateChange', ({ isActive }) => {
  if (isActive) {
    // Refresh data, reconnect sockets
  } else {
    // Save state, pause operations
  }
});

// App restored from recent apps (Android)
App.addListener('appRestoredResult', (data) => {
  // Handle restored plugin data
});
```

## Opening External URLs

```typescript
import { Browser } from '@capacitor/browser';

// In-app browser (Safari/Chrome custom tab)
await Browser.open({ url: 'https://example.com' });

// System browser
await Browser.open({
  url: 'https://example.com',
  windowName: '_system',
});
```

## Tab-Based Navigation

Capacitor does not provide tab navigation — use your framework's components:

```typescript
// Ionic React tabs
import { IonTabs, IonTabBar, IonTabButton, IonIcon, IonLabel } from '@ionic/react';
import { homeOutline, settingsOutline } from 'ionicons/icons';

<IonTabs>
  <IonRouterOutlet>
    <Route exact path="/home" component={Home} />
    <Route exact path="/settings" component={Settings} />
  </IonRouterOutlet>
  <IonTabBar slot="bottom">
    <IonTabButton tab="home" href="/home">
      <IonIcon icon={homeOutline} />
      <IonLabel>Home</IonLabel>
    </IonTabButton>
    <IonTabButton tab="settings" href="/settings">
      <IonIcon icon={settingsOutline} />
      <IonLabel>Settings</IonLabel>
    </IonTabButton>
  </IonTabBar>
</IonTabs>
```

## Rules

- Routing lives in the web layer — Capacitor does not provide a router
- Always handle `appUrlOpen` for deep links; hand the URL path to your framework router
- Always handle `backButton` on Android; default behavior is not automatic
- Use `@capacitor/browser` for external links, not `window.open()`
- For native-quality page transitions, use Ionic's IonRouterOutlet or implement CSS-based transitions
- Test deep links on real devices — simulators may not fully support universal links
- Host site association files on HTTPS with valid SSL certificates
