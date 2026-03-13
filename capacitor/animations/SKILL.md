---
name: animations
description: When implementing animations, transitions, or gesture-driven interactions in a Capacitor app. Use when the user says "animation," "transition," "gesture," "motion," "page transition," or "animate."
metadata:
  version: 1.0.0
  platform: capacitor
---

# Animations

Animations in Capacitor apps use web-standard APIs. Since everything runs in a WebView, use CSS transitions, the Web Animations API, or the Ionic Animations utility. GPU-accelerated properties are key to native-feeling motion.

## CSS Transitions (Simple State Changes)

Best for hover states, toggles, and simple property changes:

```css
.card {
  transform: translateY(0);
  opacity: 1;
  transition: transform 0.3s ease-out, opacity 0.3s ease-out;
}

.card.hidden {
  transform: translateY(20px);
  opacity: 0;
}
```

## CSS Keyframe Animations

For multi-step or looping animations:

```css
@keyframes slideInUp {
  from {
    transform: translateY(100%);
    opacity: 0;
  }
  to {
    transform: translateY(0);
    opacity: 1;
  }
}

.modal-enter {
  animation: slideInUp 0.35s cubic-bezier(0.32, 0.72, 0, 1);
}

/* iOS-style spring curve */
@keyframes springIn {
  0% { transform: scale(0.8); opacity: 0; }
  60% { transform: scale(1.03); }
  100% { transform: scale(1); opacity: 1; }
}
```

## Web Animations API (Programmatic Control)

The Web Animations API lets you control animations from JavaScript with better performance than JS-driven frame updates:

```typescript
function animateIn(element: HTMLElement) {
  return element.animate(
    [
      { transform: 'translateY(40px)', opacity: 0 },
      { transform: 'translateY(0)', opacity: 1 },
    ],
    {
      duration: 350,
      easing: 'cubic-bezier(0.32, 0.72, 0, 1)',
      fill: 'forwards',
    }
  );
}

// Usage
const card = document.querySelector('.card');
const animation = animateIn(card);
animation.onfinish = () => console.log('Done');
```

## Ionic Animations API

Ionic provides a wrapper around the Web Animations API with chainable syntax:

```typescript
import { createAnimation } from '@ionic/react';
// or: import { createAnimation } from '@ionic/core';

// Basic animation
const animation = createAnimation()
  .addElement(document.querySelector('.card')!)
  .duration(300)
  .easing('ease-out')
  .fromTo('transform', 'translateY(40px)', 'translateY(0)')
  .fromTo('opacity', '0', '1');

await animation.play();

// Chained animations
const parent = createAnimation()
  .duration(400)
  .addAnimation([headerAnimation, contentAnimation]);

await parent.play();
```

### Grouped and Sequenced Animations

```typescript
const fadeIn = createAnimation()
  .addElement(backdrop)
  .fromTo('opacity', '0', '0.5')
  .duration(200);

const slideUp = createAnimation()
  .addElement(sheet)
  .fromTo('transform', 'translateY(100%)', 'translateY(0)')
  .easing('cubic-bezier(0.32, 0.72, 0, 1)')
  .duration(350);

// Play together
const group = createAnimation()
  .addAnimation([fadeIn, slideUp]);

await group.play();
```

## Ionic Gesture API

For gesture-driven animations (swipe to dismiss, pull to refresh):

```typescript
import { createGesture } from '@ionic/react';

const gesture = createGesture({
  el: sheetElement,
  direction: 'y',
  gestureName: 'sheet-drag',
  onStart: () => {
    sheetElement.style.transition = 'none';
  },
  onMove: (detail) => {
    if (detail.deltaY > 0) {
      sheetElement.style.transform = `translateY(${detail.deltaY}px)`;
    }
  },
  onEnd: (detail) => {
    sheetElement.style.transition = 'transform 0.3s ease-out';
    if (detail.deltaY > 150 || detail.velocityY > 0.5) {
      // Dismiss
      sheetElement.style.transform = 'translateY(100%)';
    } else {
      // Snap back
      sheetElement.style.transform = 'translateY(0)';
    }
  },
});

gesture.enable(true);
```

## Page Transitions

### Ionic Built-In Transitions

Ionic's `IonRouterOutlet` provides native-quality page transitions automatically:

```typescript
<IonRouterOutlet>
  {/* Pages get iOS push/pop or Material fade transitions */}
  <Route exact path="/home" component={Home} />
  <Route path="/detail/:id" component={Detail} />
</IonRouterOutlet>
```

### Custom Page Transitions (React)

For non-Ionic apps, use libraries or manual CSS:

```typescript
// Using framer-motion
import { motion, AnimatePresence } from 'framer-motion';

function AnimatedRoutes() {
  const location = useLocation();
  return (
    <AnimatePresence mode="wait">
      <motion.div
        key={location.pathname}
        initial={{ opacity: 0, x: 50 }}
        animate={{ opacity: 1, x: 0 }}
        exit={{ opacity: 0, x: -50 }}
        transition={{ duration: 0.25, ease: [0.32, 0.72, 0, 1] }}
      >
        <Routes location={location}>
          <Route path="/home" element={<Home />} />
          <Route path="/detail/:id" element={<Detail />} />
        </Routes>
      </motion.div>
    </AnimatePresence>
  );
}
```

### View Transitions API (Modern Browsers)

```typescript
// Works in Chrome-based WebViews (Android)
if (document.startViewTransition) {
  document.startViewTransition(() => {
    router.push('/detail');
  });
}
```

```css
::view-transition-old(root) {
  animation: slideOutLeft 0.3s ease-in-out;
}
::view-transition-new(root) {
  animation: slideInRight 0.3s ease-in-out;
}
```

## Performance: GPU-Accelerated Properties

Only animate these properties for smooth 60fps on mobile WebViews:

| Property | GPU-Accelerated | Use For |
|----------|----------------|---------|
| `transform` | Yes | Movement, scale, rotation |
| `opacity` | Yes | Fade in/out |
| `filter` | Yes | Blur, brightness |
| `clip-path` | Partial | Reveal effects |
| `width/height` | No — avoid | Layout changes |
| `top/left` | No — avoid | Position changes |
| `margin/padding` | No — avoid | Spacing changes |

```css
/* Good: GPU-composited, no layout recalculation */
.animate-good {
  transform: translateX(100px);
  opacity: 0.5;
  will-change: transform, opacity;
}

/* Bad: triggers layout + paint */
.animate-bad {
  left: 100px;
  width: 200px;
}
```

## Easing Functions for Native Feel

```css
/* iOS spring-like curve */
--ease-spring: cubic-bezier(0.32, 0.72, 0, 1);

/* iOS modal presentation */
--ease-modal: cubic-bezier(0.2, 0.9, 0.3, 1);

/* Quick deceleration (for snapping) */
--ease-out-quart: cubic-bezier(0.25, 1, 0.5, 1);

/* Material motion standard */
--ease-material: cubic-bezier(0.2, 0, 0, 1);
```

## Reduce Motion Accessibility

```css
@media (prefers-reduced-motion: reduce) {
  *, *::before, *::after {
    animation-duration: 0.01ms !important;
    animation-iteration-count: 1 !important;
    transition-duration: 0.01ms !important;
  }
}
```

```typescript
// Check programmatically
const prefersReducedMotion = window.matchMedia('(prefers-reduced-motion: reduce)').matches;
if (!prefersReducedMotion) {
  playAnimation();
}
```

## Rules

- Only animate `transform`, `opacity`, and `filter` for 60fps performance
- Use `will-change` sparingly — only on elements that will animate imminently
- Prefer CSS transitions for simple state changes; use Web Animations API for complex sequences
- Use Ionic Animations + Gestures for interactive, gesture-driven animations
- Use iOS-style easing curves (`cubic-bezier(0.32, 0.72, 0, 1)`) for native feel
- Always respect `prefers-reduced-motion` for accessibility
- Avoid JavaScript-driven frame-by-frame animations (requestAnimationFrame loops)
- Test animation smoothness on low-end Android devices, not just iOS simulators
- Keep animations under 400ms for perceived responsiveness
