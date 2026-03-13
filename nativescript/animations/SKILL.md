---
name: animations
description: When implementing animations in NativeScript — view animations, parallel animation sets, CSS keyframes, spring curves, Lottie, or direct native UIView/Android animations. Use when the user says "animate," "transition," "translate," "scale," "rotate," "opacity," "spring," "bounce," "keyframe," "Lottie," "animation curve," or "animation set."
metadata:
  version: 1.0.0
  platform: nativescript
  category: animations
---

# Animations

NativeScript animation API, CSS keyframes, animation sets, Lottie integration, and direct native platform animations.

## View Animation API

Every NativeScript `View` has an `animate()` method that returns a Promise:

```typescript
import { View, AnimationCurve } from '@nativescript/core';

const view = page.getViewById<View>('myView');

// Single property animation
await view.animate({
  opacity: 0,
  duration: 300,
  curve: AnimationCurve.easeOut,
});

// Multiple properties at once
await view.animate({
  translate: { x: 100, y: 0 },
  scale: { x: 1.2, y: 1.2 },
  rotate: 45,
  opacity: 0.5,
  duration: 500,
  curve: AnimationCurve.spring,
});

// Chained sequential animations
await view.animate({ opacity: 0, duration: 200 });
await view.animate({ translate: { x: 100, y: 0 }, duration: 300 });
await view.animate({ opacity: 1, duration: 200 });
```

## Animation Sets (Parallel Animations)

Animate multiple views simultaneously with staggered delays:

```typescript
import { Animation, AnimationDefinition } from '@nativescript/core';

const view1 = page.getViewById<View>('card1');
const view2 = page.getViewById<View>('card2');
const view3 = page.getViewById<View>('card3');

const definitions: AnimationDefinition[] = [
  {
    target: view1,
    translate: { x: 0, y: 0 },
    opacity: 1,
    duration: 300,
    delay: 0,
  },
  {
    target: view2,
    translate: { x: 0, y: 0 },
    opacity: 1,
    duration: 300,
    delay: 100,    // Stagger by 100ms
  },
  {
    target: view3,
    translate: { x: 0, y: 0 },
    opacity: 1,
    duration: 300,
    delay: 200,    // Stagger by 200ms
  },
];

const animationSet = new Animation(definitions);
await animationSet.play();

// Cancel a running animation set
animationSet.cancel();
```

## Animation Curves

```typescript
import { AnimationCurve } from '@nativescript/core/ui/enums';

// Built-in curves
AnimationCurve.ease          // Default — slow start and end
AnimationCurve.easeIn        // Slow start
AnimationCurve.easeOut       // Slow end
AnimationCurve.easeInOut     // Slow start and end
AnimationCurve.linear        // Constant speed
AnimationCurve.spring        // Bounce / overshoot effect

// Custom cubic bezier
AnimationCurve.cubicBezier(0.1, 0.1, 0.1, 1);
```

## CSS @keyframes

```css
@keyframes fadeIn {
  from { opacity: 0; }
  to { opacity: 1; }
}

@keyframes slideInFromRight {
  0% {
    transform: translateX(300);
    opacity: 0;
  }
  100% {
    transform: translateX(0);
    opacity: 1;
  }
}

@keyframes pulse {
  0% { transform: scale(1, 1); }
  50% { transform: scale(1.1, 1.1); }
  100% { transform: scale(1, 1); }
}

/* Apply animations */
.animated-element {
  animation-name: fadeIn;
  animation-duration: 0.5s;
  animation-timing-function: ease-in;
  animation-fill-mode: forwards;
}

.pulse-button {
  animation-name: pulse;
  animation-duration: 1s;
  animation-iteration-count: infinite;
}
```

## Programmatic Access to CSS Keyframes

```typescript
import { KeyframeAnimation } from '@nativescript/core/ui/animation/keyframe-animation';

// Access a @keyframes animation defined in CSS
const animationInfo = page.getKeyframeAnimationWithName('fadeIn');
animationInfo.duration = 500;
animationInfo.iterations = 1;

const animation = KeyframeAnimation.keyframeAnimationFromInfo(animationInfo);
animation.play(targetView);
```

## Lottie Animations

Plugin: `@nickvdv/nativescript-lottie`

```bash
npm install @nickvdv/nativescript-lottie
```

```xml
<ui:LottieView
  xmlns:ui="@nickvdv/nativescript-lottie"
  src="~/assets/animation.json"
  height="200"
  width="200"
  autoPlay="true"
  loop="true"
/>
```

```typescript
import { LottieView } from '@nickvdv/nativescript-lottie';

const lottieView = page.getViewById<LottieView>('myLottie');
lottieView.playAnimation();
lottieView.cancelAnimation();
lottieView.progress = 0.5;       // Seek to 50%
lottieView.speed = 2;            // 2x playback speed
```

## Native Spring Animations

Access platform-native spring physics for premium-feeling animations:

### iOS — UIView Spring Animation

```typescript
if (global.isIOS) {
  UIView.animateWithDurationDelayUsingSpringWithDampingInitialSpringVelocityOptionsAnimationsCompletion(
    0.6,     // duration
    0,       // delay
    0.6,     // damping ratio (0-1, lower = more bounce)
    0.8,     // initial velocity
    UIViewAnimationOptions.CurveEaseOut,
    () => {
      view.nativeViewProtected.transform = CGAffineTransformMakeScale(1.2, 1.2);
    },
    (completed) => {
      // Reset after animation
      UIView.animateWithDurationAnimations(0.3, () => {
        view.nativeViewProtected.transform = CGAffineTransformIdentity;
      });
    },
  );
}
```

### Android — SpringAnimation

```typescript
if (global.isAndroid) {
  const springAnimation = new android.support.animation.SpringAnimation(
    view.nativeViewProtected,
    android.support.animation.DynamicAnimation.TRANSLATION_X,
    0,  // final position
  );
  springAnimation.getSpring().setStiffness(200);
  springAnimation.getSpring().setDampingRatio(0.5);
  springAnimation.start();
}
```

## Practical Example: Card Entrance Animation

```typescript
export function onNavigatingTo(args: NavigatedData) {
  const page = <Page>args.object;

  // Set initial state — cards start off-screen and invisible
  const cards = ['card1', 'card2', 'card3'].map((id) => {
    const view = page.getViewById<View>(id);
    view.opacity = 0;
    view.translateY = 50;
    return view;
  });

  // Stagger entrance after page loads
  setTimeout(() => {
    const defs: AnimationDefinition[] = cards.map((card, i) => ({
      target: card,
      opacity: 1,
      translate: { x: 0, y: 0 },
      duration: 400,
      delay: i * 100,
      curve: AnimationCurve.easeOut,
    }));
    new Animation(defs).play();
  }, 100);
}
```

## Rules

- DO use the `View.animate()` API for simple single-view animations — it is the easiest approach
- DO use `Animation` sets for coordinating multiple views with stagger delays
- DO use `AnimationCurve.spring` for interactive, physical-feeling UI responses
- DO cancel running animations before starting new ones on the same view to avoid conflicts
- DO use CSS `@keyframes` for looping or declarative animations that do not need programmatic control
- DON'T use `setTimeout` loops for animation — use the animation API or CSS keyframes instead
- DON'T animate layout properties (width, height, margin) — they trigger expensive layout recalculations; animate transform properties instead
- DON'T forget `animation-fill-mode: forwards` in CSS animations if you want the final state to persist
- DON'T use native spring animations unless the built-in `AnimationCurve.spring` is insufficient — the cross-platform API covers most cases
