---
name: debugging
description: When debugging Capacitor apps, inspecting WebView content, reading device logs, or diagnosing common issues. Use when the user says "debug," "inspect," "WebView," "console," "logs," "white screen," or "crash."
metadata:
  version: 1.0.0
  platform: capacitor
---

# Debugging

Patterns for debugging Capacitor apps. Since Capacitor runs web code in a native WebView, you debug at two layers: the web layer (DOM, JS, network) and the native layer (Swift/Kotlin, native plugins, system logs).

## WebView Debugging

### Safari Web Inspector (iOS)

Safari can attach to the WebView running inside your iOS app, giving you a full DOM inspector, JS console, network tab, and profiler.

**Setup:**

1. On your Mac: Safari > Settings > Advanced > enable "Show features for web developers"
2. On your iOS device/simulator: Settings > Safari > Advanced > enable "Web Inspector"
3. For iOS 16.4+, you must also enable debugging in `capacitor.config.ts`:

```typescript
// capacitor.config.ts
const config: CapacitorConfig = {
  ios: {
    webContentsDebuggingEnabled: true,  // Required on iOS 16.4+
  },
};
```

4. Run your app, then in Safari: Develop menu > [Your Device] > [Your App]

Without `webContentsDebuggingEnabled: true`, Safari will not see the WebView on iOS 16.4 and later. Set this for debug builds only -- do not ship it in production.

### Chrome DevTools (Android)

Chrome can inspect any debuggable Android WebView:

1. Run your app on a device or emulator
2. Open Chrome on your desktop and navigate to `chrome://inspect`
3. Your app's WebView appears under "Remote Target"
4. Click "inspect" to open a full DevTools window

The Android app must have `debuggable: true` in its build config (this is the default for debug builds). The DevTools window gives you Elements, Console, Network, Sources, and Performance tabs, identical to debugging a regular web page.

## Native Debugging

### LLDB for iOS (Xcode)

When a native crash or plugin issue occurs, attach the Xcode debugger:

1. Open the iOS project: `npx cap open ios`
2. Set breakpoints in Swift/Objective-C code
3. Run the app from Xcode (Cmd+R)

Useful LLDB commands in the Xcode debug console:

```
po someVariable           # Print object description
bt                        # Print backtrace of current thread
bt all                    # Print backtrace of all threads
continue                  # Resume execution
p (int)someValue          # Print a primitive value
expression someVar = 42   # Modify a variable at runtime
```

### Android Studio Debugger

1. Open the Android project: `npx cap open android`
2. Set breakpoints in Kotlin/Java code
3. Click the "Debug" button (bug icon) instead of "Run"

Android Studio gives you variable inspection, expression evaluation, and conditional breakpoints. For Capacitor plugin issues, set breakpoints in the plugin's native source under `node_modules/@capacitor/*/android/`.

## Device Logs

### iOS Simulator

```bash
# Stream all logs from the booted simulator
xcrun simctl spawn booted log stream --level debug --predicate 'processImagePath contains "App"'
```

Filter by your app's process name to avoid noise from system services.

### iOS Real Device

```bash
# Requires Xcode 15+ and a connected device
xcrun devicectl device log stream --device <device-identifier>
```

Find your device identifier with `xcrun devicectl list devices`.

### Android (adb logcat)

```bash
# Stream logs filtered to your app's process
adb logcat --pid=$(adb shell pidof com.yourapp.id)

# Or filter by tag
adb logcat -s Capacitor:V CapacitorPlugin:V

# Clear the log buffer and start fresh
adb logcat -c && adb logcat --pid=$(adb shell pidof com.yourapp.id)
```

## Fetch/Network Interceptor

When diagnosing API issues, add a global fetch interceptor to log all requests and responses:

```typescript
const originalFetch = window.fetch;

window.fetch = async (...args) => {
  const [url, options] = args;
  const method = options?.method || 'GET';
  console.log(`[fetch] ${method} ${url}`);

  const startTime = performance.now();
  try {
    const response = await originalFetch(...args);
    const duration = (performance.now() - startTime).toFixed(0);
    console.log(`[fetch] ${response.status} ${url} (${duration}ms)`);

    // Clone the response so the caller still gets the body
    if (!response.ok) {
      const body = await response.clone().text();
      console.warn(`[fetch] Error body: ${body.substring(0, 500)}`);
    }
    return response;
  } catch (error) {
    console.error(`[fetch] FAILED ${url}`, error);
    throw error;
  }
};
```

Place this early in your app's initialization (before any API calls). Remove it in production builds.

## Memory Debugging

### Chrome DevTools Heap Snapshots

With Chrome DevTools attached to an Android WebView:

1. Go to the Memory tab
2. Select "Heap snapshot" and click "Take snapshot"
3. Look for objects with unexpectedly high retained sizes
4. Take multiple snapshots over time and compare them to find leaks

Common causes of memory leaks in Capacitor apps:

- Event listeners on `window` or `document` that are never removed
- Capacitor plugin listeners not cleaned up with the returned handle
- Intervals and timeouts that outlive their component
- Large arrays or objects held in module-level closures

### LeakCanary for Android

LeakCanary automatically detects memory leaks in your Android app and reports them with a trace:

Add to `android/app/build.gradle`:

```groovy
dependencies {
  debugImplementation 'com.squareup.leakcanary:leakcanary-android:2.14'
}
```

No code changes needed. LeakCanary initializes itself and shows a notification when it detects a leak. It only runs in debug builds -- the `debugImplementation` scope ensures it is excluded from release.

## Common Issues

### White Screen on Launch

The app loads but shows a blank white screen:

1. **Check webDir**: Verify `capacitor.config.ts` has the correct `webDir` pointing to your built web assets (e.g., `dist`, `build`, `www`)
2. **Build first**: Make sure you ran `npm run build` before `npx cap sync`
3. **Check index.html**: Open `ios/App/App/public/index.html` or `android/app/src/main/assets/public/index.html` -- if these files are missing, `cap sync` did not copy them
4. **Check the console**: Attach Safari or Chrome DevTools to see if there are JS errors preventing render

### Plugin Not Found

`Capacitor plugin 'SomePlugin' is not implemented on web`:

1. Run `npx cap sync` -- this copies plugin code to the native projects
2. Verify the plugin is listed in `package.json` dependencies
3. On iOS, check that `pod install` ran successfully (cap sync does this automatically)
4. On Android, verify the plugin appears in the auto-generated `capacitor.settings.gradle`

### App Crashes on Launch

1. Check native logs first (Xcode console for iOS, Logcat for Android)
2. Look for common causes:
   - Missing permissions in AndroidManifest.xml or Info.plist
   - A plugin requiring native setup that was not completed (e.g., Firebase config file)
   - Incompatible plugin version with your Capacitor major version
3. Try removing plugins one at a time to isolate the cause

### Bridge Communication Failures

If plugin calls hang or return undefined:

1. Confirm the plugin is registered by checking `Capacitor.Plugins` in the DevTools console
2. Verify you are calling the plugin on a real device or emulator (some plugins have no web implementation)
3. Check that `npx cap sync` ran after installing the plugin

## Live Reload for Development

Configure Capacitor to load from your dev server instead of static files. This gives you hot module replacement during development:

```typescript
// capacitor.config.ts
const config: CapacitorConfig = {
  appId: 'com.example.myapp',
  appName: 'My App',
  webDir: 'dist',
  server: {
    url: 'http://192.168.1.100:5173',  // Your local dev server IP and port
    cleartext: true,                     // Required for HTTP on Android
  },
};
```

After setting this:

```bash
# Start your dev server
npm run dev

# Sync and run on device
npx cap sync
npx cap run ios    # or android
```

Important details:

- Use your machine's LAN IP, not `localhost` (the device cannot reach your Mac's localhost)
- Set `cleartext: true` so Android allows HTTP connections to your dev server
- Remove the `server.url` before building for production
- Find your IP with `ipconfig getifaddr en0` (macOS) or `hostname -I` (Linux)

## Rules

- Enable `webContentsDebuggingEnabled` only in debug builds -- never ship it to production
- Always check native logs (Xcode console or Logcat) when diagnosing crashes, not just the WebView console
- Run `npx cap sync` after every plugin install before attempting to debug plugin issues
- Remove fetch interceptors and verbose logging before production builds
- Use Chrome DevTools heap snapshots to confirm suspected memory leaks rather than guessing
- LeakCanary goes in `debugImplementation` only -- it must never appear in release builds
- When diagnosing a white screen, verify the web build output exists before investigating JS errors
- For live reload, use your LAN IP and remember to remove `server.url` before release
