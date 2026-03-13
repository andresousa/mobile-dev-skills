---
name: styling
description: When implementing UI styling, theming, safe areas, responsive design, or choosing between Ionic components and custom CSS in a Capacitor app. Use when the user says "styling," "CSS," "safe area," "theme," "dark mode," "responsive," or "Ionic components."
metadata:
  version: 1.0.0
  platform: capacitor
---

# Styling

Capacitor apps are web apps — use standard CSS, CSS frameworks, or component libraries. The key mobile considerations are safe areas, platform-adaptive design, and WebView-specific behavior.

## UI Framework Options

### Option 1: Ionic Framework (Platform-Adaptive Components)

Ionic provides ~100 mobile-optimized components that automatically adapt to iOS and Android design patterns.

```bash
npm install @ionic/react    # or @ionic/vue, @ionic/angular
```

```typescript
import { IonPage, IonHeader, IonToolbar, IonTitle, IonContent, IonButton } from '@ionic/react';

function Home() {
  return (
    <IonPage>
      <IonHeader>
        <IonToolbar>
          <IonTitle>Home</IonTitle>
        </IonToolbar>
      </IonHeader>
      <IonContent className="ion-padding">
        <IonButton expand="block">Get Started</IonButton>
      </IonContent>
    </IonPage>
  );
}
```

Ionic automatically handles safe areas in structural components (IonHeader, IonContent, IonFooter, IonToolbar).

### Option 2: Tailwind CSS (Custom Design)

For custom designs without Ionic's opinionated components:

```bash
npm install tailwindcss @tailwindcss/vite    # Vite
```

```typescript
function Home() {
  return (
    <div className="flex flex-col min-h-screen bg-white dark:bg-gray-900
                    pt-[env(safe-area-inset-top)] pb-[env(safe-area-inset-bottom)]">
      <header className="px-4 py-3 border-b">
        <h1 className="text-xl font-bold">Home</h1>
      </header>
      <main className="flex-1 p-4">
        <button className="w-full py-3 bg-blue-600 text-white rounded-xl">
          Get Started
        </button>
      </main>
    </div>
  );
}
```

### Option 3: Ionic + Tailwind (Hybrid)

Use Ionic for structural components (navigation, tabs, modals) and Tailwind for page content:

```typescript
<IonPage>
  <IonHeader>
    <IonToolbar>
      <IonTitle>Profile</IonTitle>
    </IonToolbar>
  </IonHeader>
  <IonContent>
    {/* Tailwind for custom content layout */}
    <div className="p-4 space-y-4">
      <div className="bg-white dark:bg-gray-800 rounded-2xl p-6 shadow-sm">
        <h2 className="text-lg font-semibold">Account</h2>
      </div>
    </div>
  </IonContent>
</IonPage>
```

### Option 4: Konsta UI (Tailwind-Based Mobile Components)

Lightweight alternative to Ionic (~30KB gzipped, 40 mobile-optimized components). Built on Tailwind, designed for Capacitor/Ionic. Good choice when you want native-feeling components without Ionic's full weight.

```bash
npm install konsta
```

## Safe Areas

Safe areas account for device notches, status bars, and home indicators. Critical for all Capacitor apps.

### HTML Viewport Meta Tag (Mandatory)

The `viewport-fit=cover` value is mandatory for safe area insets to work. Without it, `env(safe-area-inset-*)` values will all be zero.

```html
<meta name="viewport"
  content="width=device-width, initial-scale=1.0, viewport-fit=cover,
           maximum-scale=1.0, user-scalable=no">
```

### CSS Environment Variables

```css
/* Use env() for safe area insets */
.app-container {
  padding-top: env(safe-area-inset-top);
  padding-bottom: env(safe-area-inset-bottom);
  padding-left: env(safe-area-inset-left);
  padding-right: env(safe-area-inset-right);
}
```

### Tailwind Safe Area Spacing Extension

Extend Tailwind's spacing scale to use safe area values directly in utility classes:

```javascript
// tailwind.config.js
module.exports = {
  theme: {
    extend: {
      spacing: {
        'safe-top': 'env(safe-area-inset-top)',
        'safe-bottom': 'env(safe-area-inset-bottom)',
        'safe-left': 'env(safe-area-inset-left)',
        'safe-right': 'env(safe-area-inset-right)',
      },
    },
  },
};
```

Usage: `pt-safe-top`, `pb-safe-bottom`, `pl-safe-left`, `pr-safe-right`.

### Full-Bleed Background with Safe Content

When you want a background color to extend edge-to-edge (behind the status bar and home indicator) while keeping content within safe bounds:

```css
/* Background fills the entire screen */
body {
  background-color: var(--background);
}

/* Content stays within safe areas */
.app-shell {
  padding-top: env(safe-area-inset-top);
  padding-bottom: env(safe-area-inset-bottom);
  padding-left: env(safe-area-inset-left);
  padding-right: env(safe-area-inset-right);
}
```

### Edge-to-Edge on Android (API 30+)

On Android 11+, enable edge-to-edge rendering so the app draws behind system bars:

```java
// android/app/src/main/java/.../MainActivity.java
import androidx.core.view.WindowCompat;

@Override
protected void onCreate(Bundle savedInstanceState) {
    super.onCreate(savedInstanceState);
    WindowCompat.setDecorFitsSystemWindows(getWindow(), false);
}
```

This makes the Android status bar and navigation bar transparent, matching iOS behavior. Combine with `env(safe-area-inset-*)` in CSS for correct content padding.

### Safe Area Plugin (Programmatic Access)

```bash
npm install capacitor-plugin-safe-area
npx cap sync
```

```typescript
import { SafeArea } from 'capacitor-plugin-safe-area';

const { insets } = await SafeArea.getSafeAreaInsets();
// insets.top, insets.bottom, insets.left, insets.right (in pixels)
```

## Status Bar Styling

```typescript
import { StatusBar, Style } from '@capacitor/status-bar';

// Light content (white text) for dark backgrounds
await StatusBar.setStyle({ style: Style.Dark });

// Dark content (black text) for light backgrounds
await StatusBar.setStyle({ style: Style.Light });

// Transparent status bar (content flows under it)
await StatusBar.setOverlaysWebView({ overlay: true });

// Change background color (Android only)
await StatusBar.setBackgroundColor({ color: '#ffffff' });
```

## Dark Mode

### CSS Media Query

```css
/* Auto-detect system preference */
@media (prefers-color-scheme: dark) {
  :root {
    --background: #1a1a1a;
    --text: #ffffff;
  }
}
```

### Manual Toggle with CSS Variables

```css
:root {
  --background: #ffffff;
  --text: #000000;
  --card-bg: #f5f5f5;
}

[data-theme="dark"] {
  --background: #1a1a1a;
  --text: #ffffff;
  --card-bg: #2a2a2a;
}

body {
  background-color: var(--background);
  color: var(--text);
}
```

```typescript
// Toggle
function setTheme(theme: 'light' | 'dark') {
  document.documentElement.setAttribute('data-theme', theme);
  Preferences.set({ key: 'theme', value: theme });

  // Update status bar to match
  StatusBar.setStyle({
    style: theme === 'dark' ? Style.Light : Style.Dark,
  });
}
```

### Ionic Theming

Ionic uses CSS variables for theming. Override them in your global CSS:

```css
:root {
  --ion-color-primary: #3880ff;
  --ion-color-primary-rgb: 56, 128, 255;
  --ion-color-primary-contrast: #ffffff;
  --ion-background-color: #ffffff;
  --ion-text-color: #000000;
}

body.dark {
  --ion-background-color: #1a1a1a;
  --ion-text-color: #ffffff;
}
```

## Mobile-First CSS Patterns

### Critical CSS Base Styles for Mobile WebView

Apply these styles globally to make the WebView behave like a native app shell rather than a browser page:

```css
* {
  -webkit-user-select: none;
  user-select: none;
  -webkit-tap-highlight-color: transparent;
  -webkit-touch-callout: none;   /* Disable long-press context menu on links/images */
}

/* Re-enable for inputs */
input, textarea {
  -webkit-user-select: text;
  user-select: text;
}

html, body {
  overscroll-behavior: none;     /* Prevent pull-to-refresh and scroll bounce */
  position: fixed;               /* Prevent scroll bounce on iOS WebView */
  width: 100%;
  height: 100%;
  overflow: hidden;
}

#root, #app {
  width: 100%;
  height: 100%;
  overflow-y: auto;              /* Scrollable content container */
  -webkit-overflow-scrolling: touch;
}
```

The `position: fixed` on `body` is a well-known workaround for iOS WebView scroll bounce. The actual scrolling container becomes your app root element.

### Touch-Friendly Sizing

```css
button, a, [role="button"] {
  min-height: 44px;     /* Apple HIG minimum */
  min-width: 44px;
}
```

### Smooth Scrolling Containers

```css
.scroll-container {
  overflow-y: auto;
  -webkit-overflow-scrolling: touch;
  overscroll-behavior-y: contain;
}
```

## Responsive Design

Since Capacitor apps also run on web (PWA), consider responsive breakpoints:

```css
/* Mobile-first (default) */
.container { padding: 16px; }

/* Tablet */
@media (min-width: 768px) {
  .container {
    max-width: 600px;
    margin: 0 auto;
    padding: 24px;
  }
}

/* Desktop (PWA) */
@media (min-width: 1024px) {
  .container {
    max-width: 800px;
  }
}
```

## Splash Screen

```typescript
import { SplashScreen } from '@capacitor/splash-screen';

// Configuration in capacitor.config.ts
plugins: {
  SplashScreen: {
    launchAutoHide: false,            // Control when to hide
    backgroundColor: '#ffffff',
    showSpinner: false,
    launchFadeOutDuration: 300,
    // iOS: use LaunchScreen.storyboard (native)
    // Android: use splash screen resources (native)
  },
}

// Hide after initialization
await SplashScreen.hide({ fadeOutDuration: 300 });
```

## Rules

- Always include `viewport-fit=cover` in the viewport meta tag for safe areas
- Use `env(safe-area-inset-*)` in CSS; do not hardcode inset values
- Disable user-select and tap-highlight for a native feel
- Minimum touch target size: 44x44 points (Apple HIG)
- Test on devices with notches (iPhone) and gesture navigation (Android)
- Match StatusBar style to your app's header background color
- Use CSS variables for theming to support dark mode toggle
- Prefer Ionic structural components (IonPage, IonContent) for safe area management; use Tailwind/custom CSS for content
