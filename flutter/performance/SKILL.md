---
name: performance
description: When optimizing app performance, fixing jank, reducing app size, or profiling. Use when the user says "performance," "slow," "jank," "frame rate," "app size," "profiling," or "isolate."
metadata:
  version: 1.0.0
  platform: flutter
---

# Performance

The goal is 16ms per frame (60fps). Always profile in release/profile mode — debug mode is not representative.

## The 16ms Frame Budget

Each frame has two phases:
- **UI thread** — builds the widget tree, runs layout
- **Raster thread** — paints pixels to screen

Both must complete within 16ms. Profile each separately.

## const Optimization

The single biggest performance win in Flutter:

```dart
// Bad — rebuilds every time parent rebuilds
Container(
  padding: EdgeInsets.all(16),
  child: Text('Hello'),
)

// Good — skipped during rebuild
const Padding(
  padding: EdgeInsets.all(16),
  child: Text('Hello'),
)
```

Use `const` on every widget and value that doesn't change.

## List Performance

### Use Builder Constructors

```dart
// Bad — builds all items upfront
ListView(
  children: items.map((item) => ItemTile(item: item)).toList(),
)

// Good — lazily builds only visible items
ListView.builder(
  itemCount: items.length,
  itemBuilder: (context, index) => ItemTile(item: items[index]),
)

// Best for complex layouts — Slivers
CustomScrollView(
  slivers: [
    SliverList.builder(
      itemCount: items.length,
      itemBuilder: (context, index) => ItemTile(item: items[index]),
    ),
  ],
)
```

Use `SliverList.builder` for lists with 10+ items.

### Selective Rebuilds

```dart
// Riverpod — only rebuild when specific field changes
final name = ref.watch(userProvider.select((u) => u.name));

// BLoC — only rebuild when condition is met
BlocBuilder<UserBloc, UserState>(
  buildWhen: (previous, current) => previous.name != current.name,
  builder: (context, state) => Text(state.name),
)
```

### RepaintBoundary

Isolate expensive widgets from repaint propagation:

```dart
RepaintBoundary(
  child: ComplexChart(data: chartData),
)
```

## Heavy Computation — Isolates

Move CPU-intensive work off the UI thread:

```dart
// Simple — Isolate.run (Dart 2.19+)
final result = await Isolate.run(() {
  return heavyJsonParsing(rawData);
});

// For shorter tasks
final parsed = await compute(parseJson, rawString);
```

Use isolates for:
- JSON parsing of large responses
- Image processing
- Data transformation
- Cryptographic operations

## App Size Optimization

### Analyze

```bash
# Android
flutter build apk --analyze-size

# iOS
flutter build ios --analyze-size
```

### Reduce Size

```bash
# Split debug info (reduces binary size)
flutter build apk --release --split-debug-info=build/debug-info --obfuscate

# Tree-shake icons
flutter build apk --release --tree-shake-icons
```

Other wins:
- Remove unused packages from `pubspec.yaml`
- Use `flutter_svg` for vector assets instead of PNGs
- Compress images before adding to assets
- Use deferred loading for large features

## Avoid Common Performance Killers

### Opacity Widget

```dart
// Bad — causes saveLayer, expensive
Opacity(opacity: 0.5, child: ExpensiveWidget())

// Good — use color with alpha instead
Container(color: Colors.black.withOpacity(0.5))

// Good — for images
Image.asset('photo.png', color: Colors.white, colorBlendMode: BlendMode.modulate)
```

### Clipping

```dart
// Expensive — avoid when possible
ClipRRect(borderRadius: BorderRadius.circular(16), child: child)

// Cheaper — decoration handles clipping
Container(
  decoration: BoxDecoration(borderRadius: BorderRadius.circular(16)),
  child: child,
)
```

## Shader Compilation Jank

First-time animations may jank due to shader compilation. Pre-warm:

```bash
# Capture shaders during test run
flutter run --profile --cache-sksl --purge-persistent-cache

# Use captured shaders in release build
flutter build apk --bundle-sksl-path=flutter_01.sksl.json
```

## Profiling

### DevTools Performance View

```bash
flutter run --profile
# Open DevTools from terminal link
```

Look for:
- Red frames (exceeded 16ms budget)
- UI thread vs Raster thread bottlenecks
- Unnecessary rebuilds in the widget tree

### Timeline Events

```dart
import 'dart:developer';

Timeline.startSync('heavy_operation');
final result = doHeavyWork();
Timeline.finishSync();
```

### Integration Test Profiling

```dart
testWidgets('scroll performance', (tester) async {
  await tester.pumpWidget(const MyApp());

  final timeline = await tester.traceAction(() async {
    await tester.fling(find.byType(ListView), const Offset(0, -500), 10000);
    await tester.pumpAndSettle();
  });

  final summary = TimelineSummary.summarize(timeline);
  summary.writeSummaryToFile('scroll_perf', pretty: true);
});
```

## Rules

- Always profile in profile/release mode — debug mode has different performance characteristics
- Use `const` everywhere possible — biggest single optimization
- Use `ListView.builder` / `SliverList.builder` — never `Column` with `map()` for lists
- Move heavy computation to `Isolate.run()` — keep the UI thread free
- Avoid `Opacity` widget on large subtrees — use color alpha or `AnimatedOpacity`
- Use `RepaintBoundary` around complex widgets that don't change often
- Use `--analyze-size` to understand what's in your binary
- Use `--split-debug-info` and `--obfuscate` for release builds
- Pre-warm shaders with `--cache-sksl` for animations that jank on first run
