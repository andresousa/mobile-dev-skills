---
name: splash-screen
description: When configuring splash screens, launch screens, or app loading screens. Use when the user says "splash screen," "launch screen," "loading screen," or "app startup."
metadata:
  version: 1.0.0
  platform: capacitor
---

# Splash Screen

Capacitor provides the `@capacitor/splash-screen` plugin for controlling splash screen display, timing, and animations. Both iOS and Android have platform-specific requirements for launch images, and the `@capacitor/assets` CLI tool can generate all required sizes from a single source image.

## Plugin Setup

```bash
npm install @capacitor/splash-screen
npx cap sync
```

## Configuration

All splash screen options are set in `capacitor.config.ts`:

```typescript
import { CapacitorConfig } from '@capacitor/cli';

const config: CapacitorConfig = {
  plugins: {
    SplashScreen: {
      launchShowDuration: 2000,          // How long to show (ms), 0 = indefinite
      launchAutoHide: true,              // Auto-hide after launchShowDuration
      launchFadeOutDuration: 300,        // Fade-out animation duration (ms)
      backgroundColor: '#FFFFFF',        // Background color (hex)
      androidSplashResourceName: 'splash', // Android drawable resource name
      androidScaleType: 'CENTER_CROP',   // Android image scaling
      showSpinner: false,                // Show a loading spinner
      spinnerColor: '#999999',           // Spinner color (hex)
      splashFullScreen: false,           // Hide status bar during splash (Android)
      splashImmersiveMode: false,        // Immersive mode during splash (Android)
      layoutName: 'launch_screen',       // Custom Android layout (optional)
      useDialog: true,                   // Use Dialog instead of Activity (Android)
    },
  },
};

export default config;
```

### Config Options Reference

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| `launchShowDuration` | number | 500 | Duration in ms; set to 0 for manual control |
| `launchAutoHide` | boolean | true | Auto-hide after duration |
| `launchFadeOutDuration` | number | 200 | Fade-out animation in ms |
| `backgroundColor` | string | '#FFFFFF' | Background color behind the splash image |
| `androidSplashResourceName` | string | 'splash' | Drawable resource name for Android |
| `androidScaleType` | string | 'FIT_XY' | Image scaling: CENTER_CROP, FIT_CENTER, etc. |
| `showSpinner` | boolean | false | Display a spinner overlay |
| `spinnerColor` | string | -- | Hex color for the spinner |
| `splashFullScreen` | boolean | false | Hide status bar on Android |
| `splashImmersiveMode` | boolean | false | Immersive mode on Android |

## Asset Generation

The `@capacitor/assets` CLI generates all platform-specific splash screen sizes from a single source image. This is the recommended approach to avoid manually creating dozens of image variants.

```bash
npm install -D @capacitor/assets
```

### Source Files

Place your source assets in the project root:

```
assets/
  splash.png          # 2732x2732px, centered content in safe zone
  splash-dark.png     # Dark mode variant (optional)
  icon.png            # 1024x1024px app icon (also handled by this tool)
```

### Generate

```bash
# Generate all splash screen and icon assets
npx capacitor-assets generate

# Generate splash screens only
npx capacitor-assets generate --splash-only

# Specify input directory
npx capacitor-assets generate --assetPath assets
```

This produces all required sizes for iOS (LaunchScreen.storyboard image set) and Android (drawable-* folders).

## Programmatic Control

For apps that need to load data before showing the UI, disable auto-hide and control the splash screen manually.

### Manual Hide

```typescript
import { SplashScreen } from '@capacitor/splash-screen';

// In capacitor.config.ts, set:
// launchAutoHide: false
// launchShowDuration: 0

async function initializeApp() {
  try {
    // Load critical data before showing the app
    await loadUserSession();
    await fetchInitialData();
    await prepareUI();
  } finally {
    // Always hide the splash screen, even if initialization fails
    await SplashScreen.hide();
  }
}
```

### Show and Hide

```typescript
import { SplashScreen } from '@capacitor/splash-screen';

// Show the splash screen again (e.g., during a major state transition)
await SplashScreen.show({
  showDuration: 2000,
  autoHide: true,
  fadeInDuration: 300,
  fadeOutDuration: 300,
});

// Or show indefinitely and hide manually
await SplashScreen.show({
  autoHide: false,
});

// ... do work ...

await SplashScreen.hide({
  fadeOutDuration: 500,
});
```

### Fade Animation

Control the fade-out to create a smoother transition from splash to app:

```typescript
// capacitor.config.ts
SplashScreen: {
  launchAutoHide: false,
  launchFadeOutDuration: 500,  // Half-second fade
}
```

```typescript
// When ready
await SplashScreen.hide({
  fadeOutDuration: 500,
});
```

## iOS: LaunchScreen.storyboard

iOS uses a `LaunchScreen.storyboard` file rather than static images. Capacitor projects include one by default at `ios/App/App/LaunchScreen.storyboard`.

### Customizing the Storyboard

Open the storyboard in Xcode to modify it visually. Common changes:

1. **Background color** -- Select the View, open the Attributes Inspector, set the background color
2. **Logo image** -- Add an ImageView centered with Auto Layout constraints, reference an image from the asset catalog
3. **Constraints** -- Center the image horizontally and vertically, set width/height constraints proportional to the screen

### Dark Mode Splash (iOS)

iOS supports different splash appearances for light and dark mode through the asset catalog.

1. Open `ios/App/App/Assets.xcassets` in Xcode
2. Select your splash image set
3. In the Attributes Inspector, set Appearances to "Any, Dark"
4. Drag your dark variant into the Dark appearance slot

The system automatically selects the correct variant based on the user's display mode.

## Android 12+ Splash Screen API

Android 12 introduced a mandatory system-managed splash screen (`SplashScreen` API) that displays before your app's content. This runs before Capacitor's splash screen plugin, so there are two splash phases on Android 12+.

### Theme Configuration

Edit `android/app/src/main/res/values/styles.xml`:

```xml
<style name="AppTheme" parent="Theme.SplashScreen">
    <item name="windowSplashScreenBackground">@color/splash_bg</item>
    <item name="windowSplashScreenAnimatedIcon">@drawable/splash_icon</item>
    <item name="windowSplashScreenAnimationDuration">200</item>
    <item name="postSplashScreenTheme">@style/AppTheme.NoSplash</item>
</style>

<style name="AppTheme.NoSplash" parent="Theme.AppCompat.NoActionBar">
    <!-- Your normal app theme -->
</style>
```

### Backward Compatibility

For Android 11 and below, add the `core-splashscreen` library:

```groovy
// android/app/build.gradle
dependencies {
    implementation 'androidx.core:core-splashscreen:1.0.1'
}
```

```kotlin
// In MainActivity
import androidx.core.splashscreen.SplashScreen.Companion.installSplashScreen

class MainActivity : BridgeActivity() {
    override fun onCreate(savedInstanceState: Bundle?) {
        installSplashScreen()
        super.onCreate(savedInstanceState)
    }
}
```

### Dark Mode Splash (Android)

Create a dark theme variant in `android/app/src/main/res/values-night/styles.xml`:

```xml
<style name="AppTheme" parent="Theme.SplashScreen">
    <item name="windowSplashScreenBackground">@color/splash_bg_dark</item>
    <item name="windowSplashScreenAnimatedIcon">@drawable/splash_icon_dark</item>
    <item name="postSplashScreenTheme">@style/AppTheme.NoSplash</item>
</style>
```

Define colors in `values/colors.xml` and `values-night/colors.xml`:

```xml
<!-- values/colors.xml -->
<color name="splash_bg">#FFFFFF</color>

<!-- values-night/colors.xml -->
<color name="splash_bg_dark">#1A1A1A</color>
```

## Animated Splash with Lottie

For a richer splash experience, use a Lottie animation instead of a static image. This requires a community plugin since the official plugin does not support Lottie natively.

```bash
npm install @nicholasleblanc/capacitor-lottie-splash-screen
npx cap sync
```

```typescript
// capacitor.config.ts
plugins: {
  LottieSplashScreen: {
    animationLocation: 'public/splash.json',  // Lottie JSON file
    autoHide: false,
    backgroundColor: '#FFFFFF',
    width: 200,
    height: 200,
  },
}
```

```typescript
import { LottieSplashScreen } from '@nicholasleblanc/capacitor-lottie-splash-screen';

// Hide after your app is ready
await LottieSplashScreen.hide();
```

Place the Lottie JSON file in your `public/` or `src/assets/` directory so it gets copied to the native project during build.

## Rules

- Always use `@capacitor/assets` to generate splash images instead of creating them manually
- Set `launchAutoHide: false` when your app needs to load data before showing the UI
- Always call `SplashScreen.hide()` in a `finally` block to prevent the splash from getting stuck
- Keep splash content centered within the safe zone (roughly the center 50% of the image) to account for cropping on different screen sizes
- Handle the Android 12+ system splash separately from the Capacitor splash; they are two different phases
- Provide dark mode variants for both platforms to avoid a bright flash in dark mode
- Use `launchFadeOutDuration` for smooth transitions rather than an abrupt cut
- Keep the splash screen visible only as long as needed; long splash times frustrate users
- Test on multiple screen sizes to verify that splash content is not clipped
- For Lottie animations, keep the animation file small to avoid delaying app startup
