---
name: native-modules
description: When creating custom Capacitor plugins, using official @capacitor/ plugins, or bridging native iOS/Android code to JavaScript. Use when the user says "plugin," "native module," "native code," "bridge," "Swift plugin," "Kotlin plugin," or asks about @capacitor/ APIs.
metadata:
  version: 1.0.0
  platform: capacitor
---

# Native Modules

Capacitor's plugin system bridges JavaScript and native code (Swift/Kotlin). Official @capacitor/ plugins cover common needs; custom plugins handle app-specific native features.

## Official @capacitor/ Plugins

Install any official plugin with:

```bash
npm install @capacitor/[plugin-name]
npx cap sync
```

| Plugin | Package | Purpose |
|--------|---------|---------|
| Action Sheet | `@capacitor/action-sheet` | Native action sheets |
| App | `@capacitor/app` | App state, deep links, back button |
| App Launcher | `@capacitor/app-launcher` | Open other apps |
| Browser | `@capacitor/browser` | In-app browser (Safari/Chrome tabs) |
| Camera | `@capacitor/camera` | Take photos, pick from gallery |
| Clipboard | `@capacitor/clipboard` | Copy/paste |
| Device | `@capacitor/device` | Device info (model, OS, battery) |
| Dialog | `@capacitor/dialog` | Native alerts, confirms, prompts |
| Filesystem | `@capacitor/filesystem` | Read/write files |
| Geolocation | `@capacitor/geolocation` | GPS location |
| Google Maps | `@capacitor/google-maps` | Native Google Maps |
| Haptics | `@capacitor/haptics` | Vibration, impact feedback |
| Http | `@capacitor/http` | Native HTTP (bypasses CORS) |
| Keyboard | `@capacitor/keyboard` | Keyboard show/hide, resize |
| Local Notifications | `@capacitor/local-notifications` | Schedule local notifications |
| Motion | `@capacitor/motion` | Accelerometer, gyroscope |
| Network | `@capacitor/network` | Connection status |
| Preferences | `@capacitor/preferences` | Key-value storage |
| Push Notifications | `@capacitor/push-notifications` | Remote push notifications |
| Screen Orientation | `@capacitor/screen-orientation` | Lock/detect orientation |
| Screen Reader | `@capacitor/screen-reader` | Accessibility screen reader |
| Share | `@capacitor/share` | Native share sheet |
| Splash Screen | `@capacitor/splash-screen` | Control splash screen |
| Status Bar | `@capacitor/status-bar` | Style the status bar |
| Toast | `@capacitor/toast` | Native toast messages |

## Using Official Plugins

```typescript
import { Camera, CameraResultType, CameraSource } from '@capacitor/camera';
import { Filesystem, Directory, Encoding } from '@capacitor/filesystem';
import { Share } from '@capacitor/share';
import { Haptics, ImpactStyle } from '@capacitor/haptics';

// Camera
const photo = await Camera.getPhoto({
  resultType: CameraResultType.Uri,
  source: CameraSource.Camera,
  quality: 90,
});

// Filesystem
await Filesystem.writeFile({
  path: 'data.json',
  data: JSON.stringify({ key: 'value' }),
  directory: Directory.Data,
  encoding: Encoding.UTF8,
});

// Share
await Share.share({
  title: 'Check this out',
  text: 'Amazing content',
  url: 'https://example.com',
});

// Haptics
await Haptics.impact({ style: ImpactStyle.Medium });
```

## Notable Community Plugins

| Plugin | Package | Purpose |
|--------|---------|---------|
| SQLite | `@capacitor-community/sqlite` | SQLite database |
| Firebase Messaging | `@capacitor-firebase/messaging` | FCM push notifications |
| Firebase Analytics | `@capacitor-firebase/analytics` | Firebase analytics |
| In-App Browser | `@nicegram/nicegram-iab` | In-app browser alternative |
| Barcode Scanner | `@capacitor-mlkit/barcode-scanning` | ML Kit barcode scanning |
| Live Updates | `@capgo/capacitor-updater` | OTA updates |
| Biometrics | `@aparajita/capacitor-biometric-auth` | Face ID / fingerprint |
| RevenueCat | `@revenuecat/purchases-capacitor` | In-app purchases |
| Screen Recorder | `@nicegram/nicegram-screen-recorder` | Screen recording |

## Creating a Local Plugin (App-Specific)

Local plugins live inside your app's native projects. No npm package needed.

### Step 1: Define the JavaScript Interface

```typescript
// src/plugins/EchoPlugin.ts
import { registerPlugin } from '@capacitor/core';

export interface EchoPlugin {
  echo(options: { value: string }): Promise<{ value: string }>;
  getDeviceToken(): Promise<{ token: string }>;
}

const Echo = registerPlugin<EchoPlugin>('Echo');
export default Echo;
```

### Step 2: Implement iOS (Swift)

```swift
// ios/App/App/Plugins/EchoPlugin.swift
import Capacitor

@objc(EchoPlugin)
public class EchoPlugin: CAPPlugin, CAPBridgedPlugin {
    public let identifier = "EchoPlugin"
    public let jsName = "Echo"
    public let pluginMethods: [CAPPluginMethod] = [
        CAPPluginMethod(name: "echo", returnType: CAPPluginReturnPromise),
        CAPPluginMethod(name: "getDeviceToken", returnType: CAPPluginReturnPromise),
    ]

    @objc func echo(_ call: CAPPluginCall) {
        let value = call.getString("value") ?? ""
        call.resolve(["value": "Echo: \(value)"])
    }

    @objc func getDeviceToken(_ call: CAPPluginCall) {
        // Access native APIs
        let token = "native-token-here"
        call.resolve(["token": token])
    }
}
```

### Step 3: Register iOS Plugin

```swift
// ios/App/App/AppDelegate.swift (or in capacitorDidLoad)
import Capacitor

@UIApplicationMain
class AppDelegate: UIResponder, UIApplicationDelegate {
    // ...
    override func capacitorDidLoad() {
        bridge?.registerPluginInstance(EchoPlugin())
    }
}
```

### Step 4: Implement Android (Kotlin)

```kotlin
// android/app/src/main/java/com/example/myapp/plugins/EchoPlugin.kt
package com.example.myapp.plugins

import com.getcapacitor.Plugin
import com.getcapacitor.PluginCall
import com.getcapacitor.PluginMethod
import com.getcapacitor.annotation.CapacitorPlugin

@CapacitorPlugin(name = "Echo")
class EchoPlugin : Plugin() {

    @PluginMethod
    fun echo(call: PluginCall) {
        val value = call.getString("value") ?: ""
        val ret = com.getcapacitor.JSObject()
        ret.put("value", "Echo: $value")
        call.resolve(ret)
    }

    @PluginMethod
    fun getDeviceToken(call: PluginCall) {
        val ret = com.getcapacitor.JSObject()
        ret.put("token", "native-token-here")
        call.resolve(ret)
    }
}
```

### Step 5: Register Android Plugin

```java
// android/app/src/main/java/com/example/myapp/MainActivity.java
import com.example.myapp.plugins.EchoPlugin;

public class MainActivity extends BridgeActivity {
    @Override
    protected void onCreate(Bundle savedInstanceState) {
        registerPlugin(EchoPlugin.class);
        super.onCreate(savedInstanceState);
    }
}
```

### Step 6: Use in JavaScript

```typescript
import Echo from '@/plugins/EchoPlugin';

const result = await Echo.echo({ value: 'Hello' });
console.log(result.value); // "Echo: Hello"
```

## Creating a Shareable Plugin (npm Package)

```bash
# Scaffold a new plugin
npm init @capacitor/plugin@latest my-plugin

# This generates:
# my-plugin/
#   src/              # TypeScript definitions and web implementation
#   ios/              # Swift implementation
#   android/          # Kotlin/Java implementation
#   package.json      # Plugin metadata
```

The generated plugin includes:

```typescript
// src/definitions.ts — Plugin interface
export interface MyPlugin {
  doSomething(options: { value: string }): Promise<{ result: string }>;
}

// src/web.ts — Web/PWA fallback implementation
import { WebPlugin } from '@capacitor/core';
import type { MyPlugin } from './definitions';

export class MyPluginWeb extends WebPlugin implements MyPlugin {
  async doSomething(options: { value: string }): Promise<{ result: string }> {
    // Web fallback implementation
    return { result: options.value };
  }
}
```

## Plugin Events (Emitting from Native to JS)

```swift
// iOS: Emit event from native
self.notifyListeners("locationChanged", data: [
    "latitude": location.coordinate.latitude,
    "longitude": location.coordinate.longitude,
])
```

```kotlin
// Android: Emit event from native
val ret = JSObject()
ret.put("latitude", location.latitude)
ret.put("longitude", location.longitude)
notifyListeners("locationChanged", ret)
```

```typescript
// JavaScript: Listen for events
Echo.addListener('locationChanged', (data) => {
  console.log(data.latitude, data.longitude);
});

// Remove listener
const listener = await Echo.addListener('locationChanged', handler);
listener.remove();

// Remove all listeners
Echo.removeAllListeners();
```

Note: In Capacitor 6+, `addListener` returns a `Promise<PluginListenerHandle>` on all platforms.

## Web Fallbacks

Every Capacitor plugin can provide a web implementation for PWA support:

```typescript
// When running in browser (not native), the web implementation is used
import { Capacitor } from '@capacitor/core';

if (Capacitor.isNativePlatform()) {
  // Running on iOS or Android
} else {
  // Running on web — plugin uses web fallback
}

// Check platform
const platform = Capacitor.getPlatform(); // 'ios' | 'android' | 'web'
```

## Rules

- Use official @capacitor/ plugins first; check community plugins second; build custom only when needed
- Always run `npx cap sync` after installing any plugin
- Every custom plugin needs implementations for all target platforms (iOS + Android + optional web)
- Use `registerPlugin()` to register local plugins; match the JS name exactly
- Plugin methods must accept a single object parameter and return a Promise
- In Capacitor 6+, `addListener` is async (returns Promise) on all platforms
- Provide web fallbacks for PWA compatibility
- Keep native code minimal — prefer platform APIs over third-party native SDKs when possible
- Test plugins on real devices; simulators may not support all native APIs
