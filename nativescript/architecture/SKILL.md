---
name: architecture
description: When setting up a new NativeScript app, choosing between vanilla TS/Angular/Vue/Svelte flavors, defining folder structure, configuring nativescript.config.ts, using MVVM with Observable, or organizing plugins. Use when the user says "create new app," "project structure," "scaffold," "nativescript config," "MVVM," "Observable pattern," "platform splitting," or "CLI commands."
metadata:
  version: 1.0.0
  platform: nativescript
  category: architecture
---

# Architecture

Patterns for structuring NativeScript 8.x+ apps across all supported flavors.

## Project Structure — Vanilla TypeScript

```
my-app/
  nativescript.config.ts         # Central config — app ID, runtime flags
  package.json
  tsconfig.json
  webpack.config.js              # Webpack 5 config (NS 8+)
  src/                           # Main source directory
    main.ts                      # App entry point
    app.ts                       # Application lifecycle hooks
    app.css                      # Global styles
    views/                       # Pages/screens
      home/
        home-page.ts
        home-page.xml            # NativeScript XML markup
        home-page.css
      settings/
        settings-page.ts
        settings-page.xml
        settings-page.css
    viewmodels/                  # MVVM view models
    components/                  # Reusable components
    models/                      # Data models / interfaces
    services/                    # Business logic, API calls
    utils/                       # Utility functions
  App_Resources/                 # Platform-specific resources
    Android/
      src/main/
        AndroidManifest.xml
        res/                     # Drawables, values, etc.
    iOS/
      Info.plist
      Assets.xcassets/
  platforms/                     # Generated native projects (gitignored)
  node_modules/
```

## Framework-Specific Structures

**Angular flavor:**
```
src/
  main.ts                        # platformNativeScriptDynamic().bootstrapModule()
  app.module.ts                  # Root NgModule
  app.component.ts               # Root component
  app-routing.module.ts          # Angular router config
  features/
    home/
      home.module.ts
      home.component.ts
      home.component.html        # Angular template (NativeScript XML)
```

**Vue flavor:**
```
src/
  main.ts                        # createApp(Home)
  components/
    Home.vue                     # Single-file components with <template>, <script>, <style>
    Settings.vue
  store/                         # Pinia stores
```

**Svelte flavor:**
```
src/
  main.ts                        # svelteNative(App, {})
  App.svelte                     # Root component
  components/
    Home.svelte
    Settings.svelte
```

## nativescript.config.ts

```typescript
import { NativeScriptConfig } from '@nativescript/core';

export default {
  id: 'com.mycompany.myapp',
  appPath: 'src',
  appResourcesPath: 'App_Resources',
  android: {
    v8Flags: '--expose_gc',
    markingMode: 'none',      // Recommended for performance
  },
  ios: {
    discardUncaughtJsExceptions: true,
  },
} as NativeScriptConfig;
```

## CLI Commands

```bash
# Create new project
ns create myApp --ts              # Vanilla TypeScript
ns create myApp --angular         # Angular (or --ng)
ns create myApp --vue             # Vue
ns create myApp --vue --ts        # Vue + TypeScript
ns create myApp --svelte          # Svelte

# Run and build
ns run ios                        # Build + deploy to iOS simulator/device
ns run android                    # Build + deploy to Android emulator/device
ns build ios --release            # Release build for iOS
ns build android --release        # Release build for Android
ns clean                          # Remove platforms, node_modules, hooks
ns doctor                         # Check environment setup

# Debug
ns debug ios                      # Start debugger for iOS
ns debug android                  # Start debugger for Android
```

## App Lifecycle

```typescript
// app.ts
import { Application } from '@nativescript/core';

Application.on(Application.launchEvent, (args) => {
  // App launched — initialize services, analytics
});

Application.on(Application.suspendEvent, (args) => {
  // App going to background
});

Application.on(Application.resumeEvent, (args) => {
  // App returning to foreground
});

Application.on(Application.exitEvent, (args) => {
  // App exiting
});

Application.on(Application.lowMemoryEvent, (args) => {
  // Low memory warning — free caches
});

Application.run({ moduleName: 'app-root' });
```

## MVVM Pattern with Observable

```typescript
// models/user.ts
export interface User {
  id: string;
  name: string;
  email: string;
}

// viewmodels/home-view-model.ts
import { Observable } from '@nativescript/core';
import { User } from '../models/user';

export class HomeViewModel extends Observable {
  private _users: User[] = [];

  get users(): User[] {
    return this._users;
  }

  set users(value: User[]) {
    if (this._users !== value) {
      this._users = value;
      this.notifyPropertyChange('users', value);
    }
  }

  async loadUsers() {
    const response = await fetch('https://api.example.com/users');
    this.users = await response.json();
  }
}

// views/home/home-page.ts
import { NavigatedData, Page } from '@nativescript/core';
import { HomeViewModel } from '../../viewmodels/home-view-model';

export function onNavigatingTo(args: NavigatedData) {
  const page = <Page>args.object;
  page.bindingContext = new HomeViewModel();
}
```

## Platform File Splitting

When you have more than ~10 lines of platform-specific code, split into separate files. NativeScript automatically resolves `.ios` or `.android` files at build time:

```
services/
  camera.ios.ts                  # iOS-specific implementation
  camera.android.ts              # Android-specific implementation
  camera.d.ts                    # Shared type declarations
```

```typescript
// camera.d.ts
export declare function takePicture(): Promise<string>;

// camera.ios.ts
export function takePicture(): Promise<string> {
  // Use UIImagePickerController
}

// camera.android.ts
export function takePicture(): Promise<string> {
  // Use android.provider.MediaStore
}
```

## Plugin Organization

```
node_modules/
  @nativescript/                  # Official plugins
    core/
    angular/
    firebase-messaging/
  @nativescript-community/        # Community org plugins (modern naming)
    ui-material-*/
    sentry/
    universal-links/
  nativescript-*/                 # Legacy community plugins
```

## Rules

- DO use `nativescript.config.ts` as the single source for app ID, paths, and runtime flags
- DO set `markingMode: 'none'` on Android for better garbage collection performance
- DO use the MVVM pattern with Observable for vanilla TS — it is the recommended approach
- DO split platform-specific code into `.ios.ts` / `.android.ts` files when it exceeds ~10 lines
- DO keep `platforms/` in `.gitignore` — it is a generated build artifact
- DO run `ns doctor` after environment setup to verify all tooling is installed
- DON'T put business logic in page code-behind files — delegate to view models and services
- DON'T mix framework flavors in one project (e.g., Angular components in a Vue project)
- DON'T edit files under `platforms/` directly — they are regenerated on each build
- DON'T forget the shared type declaration file (`.d.ts`) when using platform file splitting
