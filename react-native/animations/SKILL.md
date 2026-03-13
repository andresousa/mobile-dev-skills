---
name: animations
description: When adding animations, transitions, or gesture-driven interactions. Use when the user says "animation," "transition," "gesture," "reanimated," "spring," or "pan gesture."
metadata:
  version: 2.0.0
  platform: react-native
---

# Animations — Reanimated + Gesture Handler

`react-native-reanimated` for animations, `react-native-gesture-handler` for touch. Both run on the UI thread — no JS bridge overhead.

## Dependencies

```bash
npm install react-native-reanimated react-native-gesture-handler
```

## Core Patterns

### Entering/Exiting (Simplest)

```typescript
import Animated, { FadeIn, FadeOut } from 'react-native-reanimated';

<Animated.View entering={FadeIn.duration(300)} exiting={FadeOut.duration(200)}>
  <Text>I fade in and out</Text>
</Animated.View>
```

Built-in presets: `FadeIn`, `SlideInRight`, `ZoomIn`, `BounceIn`, `FlipInXUp` (and matching `Out` variants).

Chain modifiers: `FadeIn.delay(200).duration(400).springify()`

### Shared Values + Animated Styles

For interactive or continuous animations:

```typescript
import Animated, { useSharedValue, useAnimatedStyle, withSpring } from 'react-native-reanimated';

function ScaleButton({ children }) {
  const scale = useSharedValue(1);

  const animatedStyle = useAnimatedStyle(() => ({
    transform: [{ scale: scale.value }],
  }));

  return (
    <Animated.View style={animatedStyle}>
      <Pressable
        onPressIn={() => { scale.value = withSpring(0.95); }}
        onPressOut={() => { scale.value = withSpring(1); }}
      >
        {children}
      </Pressable>
    </Animated.View>
  );
}
```

### Animated Press with GestureDetector

For press states that need to run entirely on the UI thread (better in lists):

```typescript
import { Gesture, GestureDetector } from 'react-native-gesture-handler';
import Animated, { useSharedValue, useAnimatedStyle, withTiming, runOnJS } from 'react-native-reanimated';

function AnimatedButton({ onPress, children }) {
  const scale = useSharedValue(1);

  const tap = Gesture.Tap()
    .onBegin(() => { scale.value = withTiming(0.95, { duration: 100 }); })
    .onFinalize(() => { scale.value = withTiming(1, { duration: 100 }); })
    .onEnd(() => { runOnJS(onPress)(); });

  const style = useAnimatedStyle(() => ({
    transform: [{ scale: scale.value }],
  }));

  return (
    <GestureDetector gesture={tap}>
      <Animated.View style={style}>{children}</Animated.View>
    </GestureDetector>
  );
}
```

### Layout Animations

Automatically animate layout changes (add/remove/reorder):

```typescript
import Animated, { LinearTransition, FadeIn, FadeOut } from 'react-native-reanimated';

<Animated.View layout={LinearTransition.springify()}>
  {items.map(item => (
    <Animated.View key={item.id} entering={FadeIn} exiting={FadeOut}>
      <ItemCard item={item} />
    </Animated.View>
  ))}
</Animated.View>
```

### Gesture-Driven Animation

```typescript
import { Gesture, GestureDetector } from 'react-native-gesture-handler';
import Animated, { useSharedValue, useAnimatedStyle, withSpring } from 'react-native-reanimated';

function SwipeCard() {
  const translateX = useSharedValue(0);

  const pan = Gesture.Pan()
    .onUpdate((e) => { translateX.value = e.translationX; })
    .onEnd(() => { translateX.value = withSpring(0); });

  const style = useAnimatedStyle(() => ({
    transform: [{ translateX: translateX.value }],
  }));

  return (
    <GestureDetector gesture={pan}>
      <Animated.View style={style}>
        <Text>Swipe me</Text>
      </Animated.View>
    </GestureDetector>
  );
}
```

## Derived Values

Use `useDerivedValue` instead of `useAnimatedReaction` for values that depend on other shared values:

```typescript
import { useDerivedValue, interpolate } from 'react-native-reanimated';

const opacity = useDerivedValue(() =>
  interpolate(scrollY.value, [0, 100], [1, 0], 'clamp')
);
```

## State as Ground Truth

Store the state, not the visual output. Derive visual properties from state:

```typescript
// Bad — storing visual value
const scale = useSharedValue(1);
// How do I know if it's pressed? Check if scale !== 1? Fragile.

// Good — store state, derive visuals
const pressed = useSharedValue(false);
const style = useAnimatedStyle(() => ({
  transform: [{ scale: withSpring(pressed.value ? 0.95 : 1) }],
  opacity: withTiming(pressed.value ? 0.8 : 1),
}));
```

## React Compiler Compatibility

If using React Compiler, use `.get()` / `.set()` instead of `.value`:

```typescript
// Without React Compiler
scale.value = withSpring(1);

// With React Compiler
scale.set(withSpring(1));
const current = scale.get();
```

## Rules

- Use `entering`/`exiting` props for mount/unmount animations — simplest API
- Use `useSharedValue` + `useAnimatedStyle` for interactive animations
- Use `withSpring` over `withTiming` for natural feel — springs don't need duration
- Use `GestureDetector` (Gesture Handler v2), not the old `PanGestureHandler`
- Use `useDerivedValue` over `useAnimatedReaction` for derived animated values
- Keep animation logic in components — not in stores/viewmodels
- Use `layout={LinearTransition}` for automatic reorder animations
- Only animate `transform` and `opacity` — layout properties kill frame rate
- Use `runOnJS` to call JS functions from UI thread callbacks
