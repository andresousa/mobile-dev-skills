---
name: keyboard
description: When handling keyboard behavior, input focus, keyboard height, or resize modes in a Capacitor app. Use when the user says "keyboard," "input focus," "keyboard height," "resize mode," or "keyboard overlap."
metadata:
  version: 1.0.0
  platform: capacitor
---

# Keyboard

Capacitor provides the `@capacitor/keyboard` plugin for controlling how the on-screen keyboard interacts with your app. This covers resize behavior, visibility events, keyboard height tracking, and platform-specific quirks that affect input handling.

## Plugin Setup

```bash
npm install @capacitor/keyboard
npx cap sync
```

The Keyboard plugin only works on iOS and Android. On the web, keyboard events are handled natively by the browser.

## Resize Modes

The resize mode controls how the app viewport responds when the keyboard opens. Configure this in `capacitor.config.ts`:

```typescript
import { CapacitorConfig } from '@capacitor/cli';

const config: CapacitorConfig = {
  plugins: {
    Keyboard: {
      resize: 'body',          // Resize mode
      style: 'dark',           // Keyboard appearance: 'dark' or 'light'
      resizeOnFullScreen: true, // Resize even in fullscreen mode
    },
  },
};

export default config;
```

### Resize Mode Options

| Mode | Behavior | Best For |
|------|----------|----------|
| `body` | Shrinks the `<body>` element height. Default web behavior. | Standard web apps |
| `ionic` | Adjusts the Ionic framework's scroll container. | Ionic Framework apps |
| `native` | Uses the platform's native resize behavior (`adjustResize` on Android). | Apps needing native-level scroll adjustment |
| `none` | Does not resize the viewport at all. The keyboard overlaps content. | Custom keyboard handling, chat UIs |

**Recommendation:** Use `none` when you want full control over layout adjustments (e.g., chat interfaces where you manually pad the bottom). Use `body` or `native` for form-heavy apps where automatic resizing works well.

## Keyboard Events

Listen for keyboard show/hide events to adjust your layout dynamically:

```typescript
import { Keyboard } from '@capacitor/keyboard';

// Fires before the keyboard starts animating in (iOS only)
Keyboard.addListener('keyboardWillShow', (info) => {
  console.log('Keyboard will show, height:', info.keyboardHeight);
});

// Fires after the keyboard is fully visible
Keyboard.addListener('keyboardDidShow', (info) => {
  console.log('Keyboard shown, height:', info.keyboardHeight);
});

// Fires before the keyboard starts animating out (iOS only)
Keyboard.addListener('keyboardWillHide', () => {
  console.log('Keyboard will hide');
});

// Fires after the keyboard is fully hidden
Keyboard.addListener('keyboardDidHide', () => {
  console.log('Keyboard hidden');
});
```

The `keyboardWillShow` and `keyboardWillHide` events only fire on iOS. On Android, use `keyboardDidShow` and `keyboardDidHide`.

## CSS Custom Property Pattern

Set a CSS custom property with the keyboard height so any element can react to the keyboard without JavaScript per-element logic:

```typescript
import { Keyboard } from '@capacitor/keyboard';
import { Capacitor } from '@capacitor/core';

function initKeyboardCSSProperty() {
  if (!Capacitor.isNativePlatform()) return;

  Keyboard.addListener('keyboardWillShow', (info) => {
    document.documentElement.style.setProperty(
      '--keyboard-height',
      `${info.keyboardHeight}px`
    );
  });

  Keyboard.addListener('keyboardWillHide', () => {
    document.documentElement.style.setProperty('--keyboard-height', '0px');
  });

  // Fallback for Android (no "will" events)
  Keyboard.addListener('keyboardDidShow', (info) => {
    document.documentElement.style.setProperty(
      '--keyboard-height',
      `${info.keyboardHeight}px`
    );
  });

  Keyboard.addListener('keyboardDidHide', () => {
    document.documentElement.style.setProperty('--keyboard-height', '0px');
  });
}
```

Use the property in CSS:

```css
:root {
  --keyboard-height: 0px;
}

.chat-input-bar {
  position: fixed;
  bottom: 0;
  left: 0;
  right: 0;
  padding-bottom: calc(var(--keyboard-height) + env(safe-area-inset-bottom));
  transition: padding-bottom 0.25s ease-out;
}

.message-list {
  padding-bottom: calc(var(--keyboard-height) + 60px); /* 60px = input bar height */
}
```

## Scroll-to-Input Pattern

When the keyboard opens, the focused input may be hidden behind it. This pattern scrolls the input into view:

```typescript
import { Keyboard } from '@capacitor/keyboard';

function initScrollToInput() {
  Keyboard.addListener('keyboardDidShow', (info) => {
    const activeElement = document.activeElement as HTMLElement;
    if (!activeElement) return;

    // Wait a frame for the layout to settle
    requestAnimationFrame(() => {
      const rect = activeElement.getBoundingClientRect();
      const viewportHeight = window.innerHeight - info.keyboardHeight;

      // If the input is below the visible area, scroll it into view
      if (rect.bottom > viewportHeight) {
        activeElement.scrollIntoView({
          behavior: 'smooth',
          block: 'center',
        });
      }
    });
  });
}
```

## iOS Accessory Bar

The iOS accessory bar is the toolbar above the keyboard with "Previous," "Next," and "Done" buttons. You can show or hide it:

```typescript
import { Keyboard } from '@capacitor/keyboard';

// Hide the accessory bar (common for chat-style inputs)
await Keyboard.setAccessoryBarVisible({ isVisible: false });

// Show it (useful for forms with multiple fields)
await Keyboard.setAccessoryBarVisible({ isVisible: true });
```

## iOS Scroll Behavior

On iOS, Capacitor allows you to control whether the web view scrolls when the keyboard appears:

```typescript
import { Keyboard } from '@capacitor/keyboard';

// Disable automatic scrolling (handle it yourself)
await Keyboard.setScroll({ isDisabled: true });

// Re-enable automatic scrolling
await Keyboard.setScroll({ isDisabled: false });
```

This is useful when you have a fixed-position input and do not want the web view to scroll at all when the keyboard opens.

## Preventing iOS Zoom on Input Focus

iOS Safari (and the Capacitor web view) automatically zooms in on input fields with a font size smaller than 16px. This is not controlled by the Keyboard plugin but is a common keyboard-related issue.

```css
/* Set a minimum of 16px on all inputs to prevent zoom */
input,
textarea,
select {
  font-size: 16px;
}

/* Or use a transform trick for smaller visual size */
.small-input {
  font-size: 16px;
  transform: scale(0.875);  /* Visually appears as 14px */
  transform-origin: left top;
}
```

Alternatively, disable viewport zoom entirely (not recommended for accessibility):

```html
<meta name="viewport" content="width=device-width, initial-scale=1, maximum-scale=1, user-scalable=no">
```

## Android: adjustResize vs adjustPan

Android offers two window soft input modes that affect how the activity responds to the keyboard. These are set in `android/app/src/main/AndroidManifest.xml` on the main `<activity>`:

```xml
<!-- Resizes the viewport to fit above the keyboard (default for Capacitor) -->
<activity
    android:windowSoftInputMode="adjustResize">

<!-- Pans the viewport up so the focused input is visible -->
<activity
    android:windowSoftInputMode="adjustPan">
```

| Mode | Behavior | Trade-off |
|------|----------|-----------|
| `adjustResize` | Shrinks the viewport. The keyboard pushes content up. | Fixed footers move above the keyboard. Can cause layout jumps. |
| `adjustPan` | Scrolls the viewport. Content behind the keyboard is hidden. | Simpler but hides content below the input. |

**Recommendation:** Use `adjustResize` (the Capacitor default) for most apps. Switch to `adjustPan` only if resize causes layout issues with your specific UI.

## React Hook: useKeyboard

A reusable hook that exposes keyboard visibility and height:

```typescript
import { useEffect, useState } from 'react';
import { Keyboard } from '@capacitor/keyboard';
import { Capacitor } from '@capacitor/core';

interface KeyboardState {
  isVisible: boolean;
  keyboardHeight: number;
}

export function useKeyboard(): KeyboardState {
  const [state, setState] = useState<KeyboardState>({
    isVisible: false,
    keyboardHeight: 0,
  });

  useEffect(() => {
    if (!Capacitor.isNativePlatform()) return;

    const showListener = Keyboard.addListener('keyboardDidShow', (info) => {
      setState({ isVisible: true, keyboardHeight: info.keyboardHeight });
    });

    const hideListener = Keyboard.addListener('keyboardDidHide', () => {
      setState({ isVisible: false, keyboardHeight: 0 });
    });

    return () => {
      showListener.then((l) => l.remove());
      hideListener.then((l) => l.remove());
    };
  }, []);

  return state;
}
```

### Usage

```typescript
function ChatInput() {
  const { isVisible, keyboardHeight } = useKeyboard();

  return (
    <div
      style={{
        position: 'fixed',
        bottom: isVisible ? keyboardHeight : 0,
        left: 0,
        right: 0,
        transition: 'bottom 0.25s ease-out',
      }}
    >
      <input type="text" placeholder="Type a message..." />
    </div>
  );
}
```

## Programmatic Control

```typescript
import { Keyboard } from '@capacitor/keyboard';

// Hide the keyboard
await Keyboard.hide();

// Show the keyboard (requires a focused input element)
// Focus the input first, then the keyboard appears automatically
document.getElementById('my-input')?.focus();
```

## Rules

- Set the resize mode in `capacitor.config.ts` before building; changing it later requires a rebuild
- Use `none` resize mode for chat UIs and manually handle padding with the keyboard height
- Listen to `keyboardWillShow` on iOS for smoother animations; fall back to `keyboardDidShow` on Android
- Always clean up keyboard listeners on component unmount to prevent memory leaks
- Set input font size to at least 16px on iOS to prevent automatic zoom on focus
- Use the CSS custom property pattern (`--keyboard-height`) to keep keyboard-aware styles in CSS rather than inline JavaScript
- Prefer `adjustResize` on Android unless it causes layout problems with your specific UI
- Hide the iOS accessory bar only when it interferes with your design; it provides useful navigation for forms
- Test keyboard behavior on both platforms; iOS and Android handle resize, scroll, and animation differently
- Guard keyboard plugin calls with `Capacitor.isNativePlatform()` to avoid errors on web
