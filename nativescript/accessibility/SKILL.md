---
name: accessibility
description: When implementing accessibility features, screen reader support, VoiceOver, TalkBack, Dynamic Type, or semantic markup in NativeScript. Use when the user says "accessibility," "a11y," "screen reader," "VoiceOver," "TalkBack," "accessibilityLabel," "accessibilityRole," "Dynamic Type," "font scaling," "reduce motion," or "WCAG."
metadata:
  version: 1.0.0
  platform: nativescript
  category: accessibility
---

# Accessibility

NativeScript 8+ has accessibility built into core — no extra plugins needed. Properties map directly to iOS `UIAccessibility` and Android `AccessibilityNodeInfo`, giving native screen reader behavior.

## Core Accessibility Properties

```xml
<!-- Button with full accessibility markup -->
<Button
  text="Submit"
  accessibilityLabel="Submit form"
  accessibilityHint="Double tap to submit your registration"
  accessibilityRole="button"
  accessible="true"
/>

<!-- Image with description -->
<Image
  src="~/assets/logo.png"
  accessibilityLabel="Company logo"
  accessibilityRole="image"
/>

<!-- Decorative element hidden from screen readers -->
<Label text="---" accessibilityHidden="true" />

<!-- Live region — screen reader announces changes automatically -->
<Label
  text="{{ statusMessage }}"
  accessibilityLiveRegion="polite"
  accessibilityRole="none"
/>
```

### Property Reference

| Property | Type | Description |
|----------|------|-------------|
| `accessible` | boolean | Makes element focusable by screen reader |
| `accessibilityLabel` | string | Text read by screen reader (overrides visual text) |
| `accessibilityHint` | string | Additional context (read after label and role) |
| `accessibilityRole` | enum | Semantic role (button, header, image, etc.) |
| `accessibilityState` | enum | Current state (selected, checked, unchecked, disabled) |
| `accessibilityHidden` | boolean | Hides element from screen reader |
| `accessibilityLiveRegion` | string | Announces changes (polite, assertive, none) |

## automationText vs accessibilityLabel

These serve different purposes. Do not confuse them.

```xml
<!-- automationText — for test automation only -->
<!-- On iOS it sets BOTH accessibilityIdentifier AND accessibilityLabel -->
<!-- This means it OVERRIDES the screen reader label, which is usually wrong -->
<Button automationText="submit-btn" text="Submit" />

<!-- accessibilityLabel — for screen readers -->
<Button accessibilityLabel="Submit registration form" text="Submit" />

<!-- If you need both, set them separately -->
<!-- But note: on iOS, automationText will override accessibilityLabel -->
<!-- So avoid automationText on elements that need custom screen reader labels -->
```

## Accessibility Roles

```xml
<!-- Semantic roles tell the screen reader what kind of element this is -->
<View accessibilityRole="button" />
<View accessibilityRole="header" />
<View accessibilityRole="image" />
<View accessibilityRole="imageButton" />
<View accessibilityRole="link" />
<View accessibilityRole="search" />
<View accessibilityRole="staticText" />
<View accessibilityRole="summary" />
<View accessibilityRole="switch" />
<View accessibilityRole="checkbox" />
<View accessibilityRole="radioButton" />
<View accessibilityRole="adjustable" />
<View accessibilityRole="progressBar" />
<View accessibilityRole="none" />
```

## Accessibility State

```xml
<!-- Toggle state for switches and checkboxes -->
<Switch
  checked="{{ isEnabled }}"
  accessibilityLabel="Enable notifications"
  accessibilityState="{{ isEnabled ? 'checked' : 'unchecked' }}"
/>

<!-- Selected state for tab-like elements -->
<Label
  text="Home"
  accessibilityRole="button"
  accessibilityState="{{ selectedTab === 'home' ? 'selected' : '' }}"
  tap="onTabTap"
/>

<!-- Disabled state -->
<Button
  text="Purchase"
  isEnabled="{{ canPurchase }}"
  accessibilityState="{{ canPurchase ? '' : 'disabled' }}"
  accessibilityLabel="Purchase item"
/>
```

## Screen Reader Detection

```typescript
import { AccessibilityServiceEnabledObservable } from '@nativescript/core';

// Monitor whether a screen reader is active
const a11yObservable = new AccessibilityServiceEnabledObservable();

a11yObservable.on('accessibilityServiceEnabledChanged', (args: any) => {
  if (args.value) {
    // Screen reader is active
    // Show more descriptive labels
    // Reduce or disable animations
    // Ensure all interactive elements are focusable
    console.log('Screen reader enabled');
  } else {
    console.log('Screen reader disabled');
  }
});
```

## Programmatic Announcements

Announce dynamic content changes to the screen reader without requiring focus change.

```typescript
// iOS — UIAccessibility announcement
function announceForScreenReader(message: string) {
  if (global.isIOS) {
    UIAccessibilityPostNotification(
      UIAccessibilityAnnouncementNotification,
      message
    );
  }

  if (global.isAndroid) {
    // Android — announceForAccessibility on any visible view
    const activity = Application.android.foregroundActivity;
    if (activity) {
      const rootView = activity.getWindow().getDecorView();
      rootView.announceForAccessibility(message);
    }
  }
}

// Usage
announceForScreenReader('Item added to cart');
announceForScreenReader('3 search results found');
announceForScreenReader('Form submitted successfully');
```

## Dynamic Type / Font Scaling

Respect the user's preferred text size from system settings.

```typescript
// iOS — Listen for Dynamic Type changes
if (global.isIOS) {
  NSNotificationCenter.defaultCenter.addObserverForNameObjectQueueUsingBlock(
    UIContentSizeCategoryDidChangeNotification,
    null,
    null,
    (notification: NSNotification) => {
      // Font size category changed — rebuild layout
      updateFontSizes();
    }
  );
}

function updateFontSizes() {
  if (global.isIOS) {
    // Get the current preferred content size category
    const category = UIApplication.sharedApplication.preferredContentSizeCategory;
    // Map categories to scale factors
    const scaleMap: Record<string, number> = {
      [UIContentSizeCategoryExtraSmall]: 0.8,
      [UIContentSizeCategorySmall]: 0.9,
      [UIContentSizeCategoryMedium]: 1.0,
      [UIContentSizeCategoryLarge]: 1.0,        // Default
      [UIContentSizeCategoryExtraLarge]: 1.1,
      [UIContentSizeCategoryExtraExtraLarge]: 1.2,
      [UIContentSizeCategoryExtraExtraExtraLarge]: 1.3,
      [UIContentSizeCategoryAccessibilityMedium]: 1.5,
      [UIContentSizeCategoryAccessibilityLarge]: 1.7,
      [UIContentSizeCategoryAccessibilityExtraLarge]: 2.0,
    };
    // Apply scale factor to your base font sizes
  }
}
```

```css
/* Use relative-friendly font sizes */
/* NativeScript does not support rem/em, so use a ViewModel-driven approach */
/* or the @nota/nativescript-accessibility-ext plugin for CSS classes */

/* These CSS classes are added by @nota/nativescript-accessibility-ext */
.a11y-fontscale-150 .body-text {
  font-size: 24;  /* 16 * 1.5 */
}

.a11y-fontscale-200 .body-text {
  font-size: 32;  /* 16 * 2.0 */
}
```

## Reduce Motion

Check the user's reduce-motion preference and simplify or disable animations.

```typescript
function shouldReduceMotion(): boolean {
  if (global.isIOS) {
    return UIAccessibilityIsReduceMotionEnabled();
  }

  if (global.isAndroid) {
    const context = Utils.android.getApplicationContext();
    const resolver = context.getContentResolver();
    const scale = android.provider.Settings.Global.getFloat(
      resolver,
      android.provider.Settings.Global.ANIMATOR_DURATION_SCALE,
      1.0
    );
    return scale === 0; // 0 means animations are disabled
  }

  return false;
}

// Usage in animation code
async function animateTransition(view: View) {
  if (shouldReduceMotion()) {
    // Instant transition — no animation
    view.opacity = 1;
    return;
  }

  // Full animation
  await view.animate({
    opacity: 1,
    translate: { x: 0, y: 0 },
    duration: 300,
    curve: AnimationCurve.easeOut,
  });
}
```

## Element Grouping

Group related elements so the screen reader treats them as a single focusable unit.

```xml
<!-- Group product info into one screen reader element -->
<StackLayout
  accessible="true"
  accessibilityLabel="Blue T-Shirt, $29.99, In Stock"
>
  <Image src="~/assets/tshirt.png" accessibilityHidden="true" />
  <Label text="Blue T-Shirt" accessibilityHidden="true" />
  <Label text="$29.99" accessibilityHidden="true" />
  <Label text="In Stock" accessibilityHidden="true" />
</StackLayout>

<!-- Group form fields with their labels -->
<StackLayout>
  <Label text="Email" accessibilityHidden="true" />
  <TextField
    hint="Enter your email"
    accessibilityLabel="Email address"
    keyboardType="email"
  />
</StackLayout>

<!-- Meaningful close button -->
<Button
  text="X"
  accessibilityLabel="Close dialog"
  accessibilityHint="Dismisses the current dialog and returns to the previous screen"
  accessibilityRole="button"
/>
```

## Focus Management

```typescript
// Move screen reader focus to a specific element after a state change
function moveFocusTo(view: View) {
  if (global.isIOS) {
    UIAccessibilityPostNotification(
      UIAccessibilityLayoutChangedNotification,
      view.nativeViewProtected
    );
  }

  if (global.isAndroid) {
    view.nativeViewProtected.sendAccessibilityEvent(
      android.view.accessibility.AccessibilityEvent.TYPE_VIEW_FOCUSED
    );
  }
}

// Usage: after showing an error, move focus to the error message
const errorLabel = page.getViewById('errorLabel');
moveFocusTo(errorLabel);
```

## Rules

- DO set `accessibilityLabel` on all interactive elements that have non-descriptive visual text (icons, "X" buttons, etc.).
- DO set `accessibilityRole` to match the element's semantic purpose — screen readers announce the role after the label.
- DO set `accessibilityHidden="true"` on decorative elements (dividers, background images, decorative icons).
- DO group related content with `accessible="true"` on a parent container — prevents screen reader from reading each child separately.
- DO use `accessibilityLiveRegion="polite"` on elements whose text changes dynamically (status messages, counters).
- DO check `shouldReduceMotion()` before running animations and provide instant alternatives.
- DO announce important state changes programmatically with `UIAccessibilityPostNotification` (iOS) or `announceForAccessibility` (Android).
- DO use `accessibilityLabel` for screen readers, NOT `automationText` — `automationText` is for test automation only.
- DO move screen reader focus to newly visible content (error messages, modal content) using `UIAccessibilityLayoutChangedNotification`.
- DON'T use `automationText` and `accessibilityLabel` on the same element — on iOS, `automationText` overrides the label.
- DON'T rely on color alone to convey meaning — add text labels or icons for colorblind users.
- DON'T set `accessibilityHidden="true"` on interactive elements — they become invisible to screen readers.
- DON'T use `accessibilityState="disabled"` without also setting `isEnabled="false"` — both must agree.
- DON'T ignore Dynamic Type — test your app at the largest accessibility text sizes.
