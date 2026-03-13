---
name: animations
description: When adding motion, transitions, or interactive animations to SwiftUI views. Use when the user says "animation," "withAnimation," "matchedGeometryEffect," "PhaseAnimator," "KeyframeAnimator," "transition," or "spring."
metadata:
  version: 1.0.0
  platform: swiftui
---

# Animations

Animation APIs for SwiftUI targeting iOS 17+, including phase-based and keyframe-based systems.

## withAnimation

Wrap state mutations in `withAnimation` to animate all views that depend on the changed state.

```swift
Button("Toggle") {
    withAnimation(.spring(duration: 0.4, bounce: 0.3)) {
        isExpanded.toggle()
    }
}
```

## matchedGeometryEffect with @Namespace

Smoothly animates size and position changes between two views that share an ID and namespace.

```swift
@Namespace var animation

// Source
if !isExpanded {
    Image("photo")
        .matchedGeometryEffect(id: "image", in: animation)
}

// Destination
if isExpanded {
    Image("photo")
        .matchedGeometryEffect(id: "image", in: animation)
}
```

Both views must use the same ID string and the same `@Namespace` variable. Wrap the state change in `withAnimation` to see the transition.

## PhaseAnimator (iOS 17+)

Multi-step animations driven by an enum of phases. The animator cycles through each phase in order.

```swift
enum BouncePhase: CaseIterable {
    case initial, up, down

    var scale: Double {
        switch self {
        case .initial: 1.0
        case .up: 1.2
        case .down: 0.9
        }
    }
}

PhaseAnimator(BouncePhase.allCases) { phase in
    Circle()
        .scaleEffect(phase.scale)
} animation: { phase in
    switch phase {
    case .initial: .spring(duration: 0.3)
    case .up: .spring(duration: 0.2, bounce: 0.5)
    case .down: .spring(duration: 0.2)
    }
}
```

## KeyframeAnimator (iOS 17+)

Timeline-based animations with multiple independent tracks. Each track controls a different property along its own timing curve.

```swift
struct AnimationValues {
    var scale: Double = 1.0
    var rotation: Angle = .zero
    var opacity: Double = 1.0
}

KeyframeAnimator(initialValue: AnimationValues(), trigger: trigger) { values in
    Circle()
        .scaleEffect(values.scale)
        .rotationEffect(values.rotation)
        .opacity(values.opacity)
} keyframes: { _ in
    KeyframeTrack(\.scale) {
        SpringKeyframe(1.5, duration: 0.3)
        SpringKeyframe(1.0, duration: 0.3)
    }
    KeyframeTrack(\.rotation) {
        LinearKeyframe(.degrees(360), duration: 0.6)
    }
}
```

## Spring Presets (iOS 17+)

Named presets cover most use cases. Use `.smooth` for general UI, `.snappy` for responsive controls, `.bouncy` for playful elements.

```swift
// Named presets
.animation(.smooth, value: state)
.animation(.snappy, value: state)
.animation(.bouncy, value: state)

// Customized presets
.animation(.bouncy(duration: 0.5, extraBounce: 0.2), value: state)
.animation(.smooth(duration: 0.3), value: state)

// Full control
.animation(.spring(duration: 0.4, bounce: 0.3), value: state)
```

## Transition Modifiers

Control how views enter and leave the hierarchy. Combine transitions for richer effects.

```swift
.transition(.asymmetric(
    insertion: .move(edge: .trailing).combined(with: .opacity),
    removal: .move(edge: .leading).combined(with: .opacity)
))
```

## Respecting Accessibility

Always check `accessibilityReduceMotion` and tone down or disable animations when the user has requested reduced motion.

```swift
@Environment(\.accessibilityReduceMotion) var reduceMotion

withAnimation(reduceMotion ? .none : .spring(duration: 0.4)) {
    isExpanded.toggle()
}
```

## @Animatable Macro (iOS 26+)

The `@Animatable` macro auto-synthesizes `animatableData` on custom `Shape` and `Animatable` types. Use `@AnimatableIgnored` to exclude properties that should not participate in interpolation.

```swift
@Animatable
struct WaveShape: Shape {
    var amplitude: Double
    var frequency: Double
    @AnimatableIgnored var color: Color  // not animated

    func path(in rect: CGRect) -> Path {
        // draw wave using amplitude + frequency
        var path = Path()
        // ...
        return path
    }
}

// SwiftUI interpolates amplitude and frequency automatically
WaveShape(amplitude: isExpanded ? 40 : 10, frequency: 2, color: .blue)
    .animation(.spring(duration: 0.5), value: isExpanded)
```

Without `@Animatable`, you'd need to manually implement `animatableData` as an `AnimatablePair` — which becomes verbose for more than two properties.

## Spring Parameters — iOS 13 vs iOS 17+

The two spring APIs use different parameter sets and must not be mixed:

```swift
// iOS 13 style — response / dampingFraction (still valid, just verbose)
.animation(.spring(response: 0.35, dampingFraction: 0.8), value: state)

// iOS 17+ style — duration / bounce (preferred)
.animation(.spring(duration: 0.35, bounce: 0.2), value: state)
// bounce: 0 = critically damped, 0.5 = moderate bounce, 1.0 = max bounce
```

Typical values that feel right in practice:
- Snappy UI response: `duration: 0.3, bounce: 0`
- Natural reveal: `duration: 0.4, bounce: 0.15`
- Playful button: `duration: 0.5, bounce: 0.35`

## Keep Animations Under 400ms

Animations longer than 400ms feel sluggish for taps and mode switches. Reserve slower durations for intentional, decorative motion (hero images, splash transitions).

```swift
// ✓ Snappy interactive response
.animation(.spring(duration: 0.25, bounce: 0.1), value: isSelected)

// ✓ Acceptable for sheet / navigation
.animation(.spring(duration: 0.38), value: isPresented)

// ✗ Too slow for a button tap response
.animation(.spring(duration: 0.8), value: isTapped)
```

## ViewThatFits vs AnyLayout

`ViewThatFits` tries each child in order and uses the first one that fits the available space. It replaces the pattern of checking `geometry.size` in `GeometryReader`.

```swift
ViewThatFits {
    HStack { content }   // preferred if it fits
    VStack { content }   // fallback if HStack overflows
}
```

`AnyLayout` lets you switch layout types dynamically based on state, with animation:

```swift
let layout = isHorizontal ? AnyLayout(HStackLayout()) : AnyLayout(VStackLayout())

layout {
    ForEach(items) { item in ItemView(item: item) }
}
```

Use `ViewThatFits` when you want automatic fitting. Use `AnyLayout` when you want to animate between layout modes in response to state.

## Rules

- Use `.spring()` over `.easeInOut` for natural-feeling animations.
- Use PhaseAnimator for multi-step sequential animations.
- Use KeyframeAnimator for complex timeline-based animations.
- matchedGeometryEffect needs matching IDs and a shared @Namespace.
- Never mix iOS 13 spring parameters (response/dampingFraction) with iOS 17 (duration/bounce).
- Respect `accessibilityReduceMotion` -- reduce or disable animations when it is set.
- Keep interactive animations under 400ms; reserve longer durations for decorative motion.
- Use `@Animatable` macro (iOS 26+) to synthesize `animatableData` for custom Shape types.
- Use `ViewThatFits` for size-adaptive layouts; use `AnyLayout` to animate between layout modes.
