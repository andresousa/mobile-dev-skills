---
name: performance
description: When optimizing SwiftUI rendering, fixing scroll jank, profiling with Instruments, or reducing unnecessary view updates. Use when the user says "performance," "LazyVStack," "Instruments," "profiling," "re-render," or "optimization."
metadata:
  version: 1.0.0
  platform: swiftui
---

# Performance

The goal is smooth 60fps scrolling and fast view updates. Always profile with Instruments before optimizing -- do not guess at bottlenecks.

## Lazy Containers

Use `LazyVStack` and `LazyHStack` for scrollable content. They only create views as they appear on screen, which cuts memory and improves scroll performance for large datasets.

```swift
ScrollView {
    LazyVStack {
        ForEach(items) { item in
            ItemRow(item: item)
        }
    }
}
```

Use lazy containers when your collection exceeds roughly 20 items. For short, fixed lists, regular `VStack` is fine since the overhead of lazy loading is not worth it.

## .task Over .onAppear

Prefer `.task` over `.onAppear` for async work. It supports async/await natively and automatically cancels the task when the view is removed from the hierarchy.

```swift
struct ItemListView: View {
    @State var items: [Item] = []

    var body: some View {
        List(items) { item in
            Text(item.name)
        }
        .task {
            items = await fetchItems()
        }
    }
}
```

## .task(id:) for Dependency Tracking

When async work depends on a value, use `.task(id:)`. SwiftUI cancels the previous task and starts a new one whenever the tracked value changes.

```swift
.task(id: selectedCategory) {
    items = await fetchItems(for: selectedCategory)
}
```

This replaces the common pattern of `.onChange` combined with a manual Task.

## Instruments SwiftUI Template

Xcode Instruments includes a SwiftUI-specific template for profiling view updates.

Key tracks to watch:

- **Update Groups**: shows when SwiftUI is doing work
- **View Body Updates**: identifies which views are being re-evaluated and how often
- **Cause and Effect Graph** (WWDC25): visualizes the chain from user interaction to state change to view body update, making it straightforward to trace why a specific view re-rendered

Open Instruments, select the SwiftUI template, record an interaction, and look for views with unexpectedly high body evaluation counts.

## Reducing View Body Complexity

Keep the `body` property fast. Never perform network calls, heavy computation, or complex filtering inline.

```swift
// Bad -- expensive computation runs on every body evaluation
var body: some View {
    let filtered = items.filter { $0.isActive }.sorted(by: { $0.date > $1.date })
    List(filtered) { item in
        ItemRow(item: item)
    }
}

// Good -- computed property, or cache in the ViewModel
var filteredItems: [Item] {
    items.filter { $0.isActive }.sorted(by: { $0.date > $1.date })
}

var body: some View {
    List(filteredItems) { item in
        ItemRow(item: item)
    }
}
```

## Identifiable Conformance with Stable IDs

Always conform collection items to `Identifiable` with stable, unique IDs. Never use array indices as identifiers -- SwiftUI uses IDs to diff the view tree, and unstable IDs cause unnecessary teardown and recreation.

```swift
struct Item: Identifiable {
    let id = UUID()
    var name: String
}
```

## Break Large Views into Subviews

SwiftUI re-evaluates the entire `body` of a view when any of its observed state changes. Extracting sections into smaller subviews limits the blast radius of re-renders. Each subview only re-evaluates when its own inputs change.

```swift
// Instead of one massive body with 200 lines,
// break it into focused components:
var body: some View {
    ScrollView {
        HeaderSection(title: title)
        StatsGrid(stats: stats)
        ItemList(items: items)
    }
}
```

## @Observable Property-Level Tracking

`@Observable` (iOS 17+) tracks which specific properties each view reads. SwiftUI only re-renders a view when a property it actually accesses changes. This is a significant improvement over `ObservableObject`, which re-renders all observing views when any `@Published` property changes.

```swift
@Observable
class ProfileViewModel {
    var name: String = ""       // Only views reading `name` re-render when it changes
    var avatarURL: URL?         // Only views reading `avatarURL` re-render when it changes
    var isLoading: Bool = false // Only views reading `isLoading` re-render when it changes
}
```

This means you can safely put multiple properties in a single `@Observable` class without worrying about unrelated views re-rendering.

## Anti-Pattern: Top-Level if/else Swaps Root View Identity

Wrapping your entire view in a top-level `if/else` forces SwiftUI to tear down and recreate the full view tree on every toggle. This kills transition animations and is expensive.

```swift
// Bad -- SwiftUI sees two completely different root views
var body: some View {
    if isLoggedIn {
        HomeView()
    } else {
        LoginView()
    }
}

// Good -- use a container that maintains identity, or .opacity/.hidden for conditional visibility
var body: some View {
    Group {
        if isLoggedIn {
            HomeView()
        } else {
            LoginView()
        }
    }
    // Or better: NavigationStack + .navigationDestination for flow transitions
}
```

For root app-level switching (logged in / logged out), put the `if/else` inside a `WindowGroup` body, not in a `ContentView` body property.

## Anti-Pattern: Expensive Formatters Created in body

`DateFormatter`, `NumberFormatter`, and `MeasurementFormatter` are expensive to allocate. Creating one on every `body` call causes constant, silent performance drain.

```swift
// Bad -- new formatter allocated on every render
var body: some View {
    Text(DateFormatter.localizedString(from: date, dateStyle: .medium, timeStyle: .none))
}

// Good -- create once as a static or stored property
private static let dateFormatter: DateFormatter = {
    let f = DateFormatter()
    f.dateStyle = .medium
    return f
}()

var body: some View {
    Text(Self.dateFormatter.string(from: date))
}
```

Prefer `Text(date, style: .date)` or `Text(date, format: .dateTime)` — SwiftUI's built-in date Text initializers format efficiently without a custom formatter.

## Self._printChanges() for Re-render Debugging

When a view is re-rendering more than expected, add `Self._printChanges()` to the body temporarily to see exactly which property triggered the update.

```swift
var body: some View {
    let _ = Self._printChanges()  // prints "MyView: _items changed" to console
    List(items) { item in
        ItemRow(item: item)
    }
}
```

Remove before committing. This is a debug-only tool — it prints on every body call.

## Image Decoding Off the Main Thread

Large images decoded on the main thread cause visible frame drops. Use `AsyncImage` for remote images (it handles background decoding automatically). For local images, wrap decoding in a background task:

```swift
.task {
    let img = await Task.detached(priority: .userInitiated) {
        UIImage(named: "largeBanner")
    }.value
    heroImage = img
}
```

## Rules

- Default to lazy containers for lists and grids
- Keep view body fast -- no network calls, no heavy computation
- Use `.task` over `.onAppear` for async work; use `.task(id:)` to re-trigger when dependencies change
- Profile with Instruments before optimizing -- measure, do not guess
- Stable, unique IDs on all list items via Identifiable conformance
- Break large views into small, focused subviews to limit re-render scope
- Use `@Observable` over `ObservableObject` for property-level tracking
- Never create formatters (DateFormatter, NumberFormatter) inside `body` -- cache them as static properties
- Avoid top-level `if/else` that swaps the entire root view -- it destroys view identity and animations
- Use `Self._printChanges()` to diagnose unexpected re-renders; remove before committing
- Prefer `Text(date, format:)` over manual DateFormatter for date display
