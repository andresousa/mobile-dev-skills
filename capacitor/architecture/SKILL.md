---
name: architecture
description: When setting up a new Capacitor app, defining folder structure, choosing web framework integration, or organizing plugins. Use when the user says "create new app," "scaffold app," "project structure," "architecture," or "Capacitor setup."
metadata:
  version: 1.0.0
  platform: capacitor
---

# Architecture

Patterns for structuring Capacitor apps. Capacitor follows a "web-first" philosophy: build your app with standard web technologies (HTML, CSS, JS), then add native capabilities through plugins.

## Core Philosophy: Web-First

Capacitor wraps a web app in a native WebView shell. Unlike React Native (which renders native components), Capacitor runs your actual web code. This means:

- Any web framework works (React, Vue, Angular, Svelte, vanilla JS)
- Your app can also ship as a PWA with zero changes
- Native features are accessed through a plugin bridge, not custom renderers
- You manage real Xcode and Android Studio projects (not abstracted away)

## Capacitor vs Cordova vs React Native

| Aspect | Capacitor | Cordova | React Native |
|--------|-----------|---------|--------------|
| Rendering | WebView | WebView | Native components |
| Native projects | Checked into source | Generated, disposable | Generated, managed |
| Plugin system | Modern ES imports | Global callbacks | Native modules + bridge |
| Web support | First-class (PWA) | Limited | react-native-web |
| Framework lock-in | None | None | React only |
| Maintenance | Active (Ionic team) | Deprecated | Active (Meta) |

## Project Structure

```
my-app/
  capacitor.config.ts          # Capacitor configuration (appId, webDir, plugins)
  package.json                 # Web dependencies + Capacitor CLI
  tsconfig.json                # TypeScript config (if using TS)
  src/                         # Web app source (framework-dependent)
    main.ts                    # Entry point
    App.tsx                    # Root component (React example)
    pages/                     # Route-based pages
    components/                # Reusable UI components
    services/                  # API calls, business logic
    plugins/                   # Custom local Capacitor plugins (JS side)
    theme/                     # CSS variables, global styles
  public/                      # Static assets
  dist/ or build/ or www/      # Built web assets (webDir target)
  ios/                         # Native iOS project (Xcode)
    App/                       # Main iOS app target
      public/                  # Copied web assets (managed by cap sync)
  android/                     # Native Android project (Android Studio)
    app/
      src/main/assets/public/  # Copied web assets (managed by cap sync)
  tests/                       # Unit and integration tests
```

## Configuration File

```typescript
// capacitor.config.ts
import type { CapacitorConfig } from '@capacitor/cli';

const config: CapacitorConfig = {
  appId: 'com.example.myapp',
  appName: 'My App',
  webDir: 'dist',              // Output directory of your web build
  server: {
    // For dev: proxy to your dev server
    // url: 'http://192.168.1.100:5173',
    // cleartext: true,
    androidScheme: 'https',    // Default in Cap 6+ (enables Autofill)
  },
  plugins: {
    SplashScreen: {
      launchAutoHide: false,
      backgroundColor: '#ffffff',
    },
    PushNotifications: {
      presentationOptions: ['badge', 'sound', 'alert'],
    },
  },
  ios: {
    // path: 'ios',            // Custom iOS project path
    scheme: 'My App',
  },
  android: {
    // path: 'android',        // Custom Android project path
  },
};

export default config;
```

## Framework Integration Examples

### React (Vite)

```bash
npm create vite@latest my-app -- --template react-ts
cd my-app
npm install @capacitor/core @capacitor/cli
npx cap init "My App" "com.example.myapp" --web-dir dist
npm install @capacitor/ios @capacitor/android
npx cap add ios
npx cap add android
```

### Vue (Vite)

```bash
npm create vite@latest my-app -- --template vue-ts
cd my-app
npm install @capacitor/core @capacitor/cli
npx cap init "My App" "com.example.myapp" --web-dir dist
npx cap add ios && npx cap add android
```

### Angular

```bash
ng new my-app
cd my-app
npm install @capacitor/core @capacitor/cli
npx cap init "My App" "com.example.myapp" --web-dir dist/my-app
npx cap add ios && npx cap add android
```

### Ionic Framework (Optional UI Layer)

Ionic is not required to use Capacitor. But Ionic provides ~100 mobile-optimized UI components with platform-adaptive styling (iOS/Material). If you want that:

```bash
npm install @ionic/react          # or @ionic/vue, @ionic/angular
npm install @ionic/react-router   # if using React
```

## Build and Sync Workflow

```bash
# 1. Build the web app
npm run build

# 2. Sync web assets + plugin configs to native projects
npx cap sync

# 3. Open in native IDE
npx cap open ios       # Opens Xcode
npx cap open android   # Opens Android Studio

# Or run directly
npx cap run ios        # Build + run on simulator/device
npx cap run android
```

`npx cap sync` = `npx cap copy` (copies web assets) + `npx cap update` (updates native plugins). Run it after every web build or plugin install.

## Plugin Organization

Plugins are npm packages imported like any JS dependency:

```typescript
import { Camera, CameraResultType } from '@capacitor/camera';
import { Filesystem, Directory } from '@capacitor/filesystem';

// Use directly — no linking, no native setup beyond cap sync
const photo = await Camera.getPhoto({
  resultType: CameraResultType.Uri,
  quality: 90,
});
```

## Environment-Specific Configuration

```typescript
// capacitor.config.ts
import type { CapacitorConfig } from '@capacitor/cli';

const config: CapacitorConfig = {
  appId: 'com.example.myapp',
  appName: 'My App',
  webDir: 'dist',
};

// Override for development
if (process.env.NODE_ENV === 'development') {
  config.server = {
    url: 'http://192.168.1.100:5173',
    cleartext: true,
  };
}

export default config;
```

## Version Requirements (Capacitor 6)

- Node.js 18+
- Xcode 15.0+
- Android Studio Hedgehog 2023.1.1+
- iOS 16+ / Android 14 (API 34) support
- Gradle 8.2+

Note: Capacitor 7 and 8 have since been released. Cap 8 requires Node 22+ and defaults to Swift Package Manager over CocoaPods for new iOS projects.

## Rules

- Always check native projects into source control (unlike Cordova, they are not disposable)
- Run `npx cap sync` after every `npm install` of a Capacitor plugin
- Use `capacitor.config.ts` (TypeScript) over `.json` for conditional configuration
- Keep native code changes minimal — prefer plugins over direct native modifications
- Structure your web app using your framework's best practices; Capacitor does not impose structure
- One web build serves all platforms — avoid platform-specific code in the web layer when possible
- Use the `@capacitor/` official plugins before reaching for community alternatives
