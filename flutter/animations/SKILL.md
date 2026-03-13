---
name: animations
description: When adding animations, transitions, or physics-based interactions. Use when the user says "animation," "transition," "AnimatedContainer," "AnimationController," "Hero," or "page transition."
metadata:
  version: 1.0.0
  platform: flutter
---

# Animations

Flutter animations run at 60fps by default. Choose the simplest approach that achieves the effect.

## Decision Tree

1. **Does the widget already rebuild when the value changes?** → Implicit animation
2. **Need to coordinate multiple animations or loop?** → Explicit animation
3. **Need physics-based motion?** → Physics simulation
4. **Transitioning between screens?** → Hero or page transition

## Implicit Animations (Simplest)

Animated versions of standard widgets. Just change the value and specify a duration:

```dart
AnimatedContainer(
  duration: const Duration(milliseconds: 300),
  curve: Curves.easeInOut,
  width: isExpanded ? 200 : 100,
  height: isExpanded ? 200 : 100,
  decoration: BoxDecoration(
    color: isActive ? Colors.blue : Colors.grey,
    borderRadius: BorderRadius.circular(isExpanded ? 16 : 8),
  ),
  child: child,
)
```

Common implicit animation widgets:
- `AnimatedContainer` — size, color, padding, decoration
- `AnimatedOpacity` — fade in/out
- `AnimatedAlign` — alignment changes
- `AnimatedPadding` — padding changes
- `AnimatedSlide` — offset changes
- `AnimatedScale` — scale changes
- `AnimatedRotation` — rotation changes
- `AnimatedCrossFade` — cross-fade between two widgets
- `AnimatedSwitcher` — animate widget replacement

### TweenAnimationBuilder (Custom Implicit)

For values not covered by built-in animated widgets:

```dart
TweenAnimationBuilder<double>(
  tween: Tween(begin: 0, end: isVisible ? 1.0 : 0.0),
  duration: const Duration(milliseconds: 300),
  builder: (context, value, child) {
    return Transform.scale(
      scale: value,
      child: Opacity(opacity: value, child: child),
    );
  },
  child: const Icon(Icons.check, size: 48),
)
```

## Explicit Animations

For looping, sequencing, or fine-grained control:

```dart
class PulseWidget extends StatefulWidget {
  @override
  State<PulseWidget> createState() => _PulseWidgetState();
}

class _PulseWidgetState extends State<PulseWidget>
    with SingleTickerProviderStateMixin {
  late final AnimationController _controller;
  late final Animation<double> _scale;

  @override
  void initState() {
    super.initState();
    _controller = AnimationController(
      duration: const Duration(seconds: 1),
      vsync: this,
    )..repeat(reverse: true);

    _scale = Tween<double>(begin: 0.8, end: 1.0).animate(
      CurvedAnimation(parent: _controller, curve: Curves.easeInOut),
    );
  }

  @override
  void dispose() {
    _controller.dispose();
    super.dispose();
  }

  @override
  Widget build(BuildContext context) {
    return ScaleTransition(
      scale: _scale,
      child: const FlutterLogo(size: 100),
    );
  }
}
```

### Staggered Animations

Use `Interval` to sequence multiple animations on a single controller:

```dart
final slide = Tween<Offset>(begin: const Offset(0, 0.3), end: Offset.zero)
    .animate(CurvedAnimation(
      parent: _controller,
      curve: const Interval(0.0, 0.6, curve: Curves.easeOut),
    ));

final fade = Tween<double>(begin: 0.0, end: 1.0)
    .animate(CurvedAnimation(
      parent: _controller,
      curve: const Interval(0.2, 0.8, curve: Curves.easeIn),
    ));
```

## Hero Transitions

Shared element transitions between screens:

```dart
// Source screen
Hero(
  tag: 'item-${item.id}',
  child: Image.network(item.imageUrl, width: 80, height: 80),
)

// Destination screen
Hero(
  tag: 'item-${item.id}',
  child: Image.network(item.imageUrl, width: double.infinity, height: 300),
)
```

The tag must match. Flutter handles the transition automatically.

## Page Route Transitions

```dart
GoRoute(
  path: '/details',
  pageBuilder: (context, state) {
    return CustomTransitionPage(
      child: const DetailsScreen(),
      transitionsBuilder: (context, animation, secondaryAnimation, child) {
        return FadeTransition(
          opacity: CurveTween(curve: Curves.easeInOut).animate(animation),
          child: child,
        );
      },
    );
  },
)
```

## Physics-Based Animations

Natural-feeling motion using spring and friction simulations:

```dart
class DraggableCard extends StatefulWidget {
  @override
  State<DraggableCard> createState() => _DraggableCardState();
}

class _DraggableCardState extends State<DraggableCard>
    with SingleTickerProviderStateMixin {
  late AnimationController _controller;
  Alignment _dragAlignment = Alignment.center;
  late Animation<Alignment> _animation;

  @override
  void initState() {
    super.initState();
    _controller = AnimationController(vsync: this);
    _controller.addListener(() {
      setState(() {
        _dragAlignment = _animation.value;
      });
    });
  }

  void _runSpringAnimation(Offset velocity) {
    _animation = _controller.drive(
      AlignmentTween(begin: _dragAlignment, end: Alignment.center),
    );

    final spring = SpringDescription(mass: 30, stiffness: 1, damping: 1);
    final simulation = SpringSimulation(spring, 0, 1, -velocity.distance);
    _controller.animateWith(simulation);
  }

  @override
  void dispose() {
    _controller.dispose();
    super.dispose();
  }

  @override
  Widget build(BuildContext context) {
    return GestureDetector(
      onPanUpdate: (details) {
        setState(() {
          _dragAlignment += Alignment(
            details.delta.dx / 150,
            details.delta.dy / 150,
          );
        });
      },
      onPanEnd: (details) {
        _runSpringAnimation(details.velocity.pixelsPerSecond);
      },
      child: Align(alignment: _dragAlignment, child: const Card()),
    );
  }
}
```

## Rules

- Start with implicit animations — they cover 80% of use cases with minimal code
- Use `TweenAnimationBuilder` for custom implicit animations before reaching for `AnimationController`
- Always dispose `AnimationController` in `dispose()` — prevents memory leaks
- Use `const` duration values — `const Duration(milliseconds: 300)`
- Prefer spring-based motion over linear — feels more natural
- Keep Hero tags unique and consistent between source and destination
- Use `Interval` for staggered animations — don't create multiple controllers
- Avoid animating layout properties (width/height) on large widgets — use `Transform` for GPU-accelerated animation
