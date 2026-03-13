---
name: navigation
description: When implementing navigation flows, tab bars, sidebars, deep linking, or programmatic routing. Use when the user says "navigation," "NavigationStack," "routing," "TabView," "deep link," or "NavigationSplitView."
metadata:
  version: 1.0.0
  platform: swiftui
---

# Navigation

Value-driven navigation patterns for SwiftUI targeting iOS 16+ with NavigationStack.

## NavigationStack with Value-Driven Routing

Push values, not views. NavigationStack replaced NavigationView in iOS 16.

```swift
struct ContentView: View {
    @State private var path = NavigationPath()

    var body: some View {
        NavigationStack(path: $path) {
            List(items) { item in
                NavigationLink(value: item) {
                    Text(item.name)
                }
            }
            .navigationDestination(for: Item.self) { item in
                DetailView(item: item)
            }
            .navigationDestination(for: Route.self) { route in
                route.destination
            }
        }
    }
}
```

## Enum-Based Route

Define all screens as an enum for type safety and centralized destination mapping.

```swift
enum Route: Hashable {
    case detail(id: UUID)
    case settings
    case profile(userId: String)

    @ViewBuilder
    var destination: some View {
        switch self {
        case .detail(let id): DetailView(itemId: id)
        case .settings: SettingsView()
        case .profile(let userId): ProfileView(userId: userId)
        }
    }
}
```

## Centralized @Observable Router

An observable router injected via `.environment()` gives any view the ability to push, pop, or reset the navigation stack.

```swift
@Observable
class Router {
    var path = NavigationPath()

    func push(_ route: Route) {
        path.append(route)
    }

    func pop() {
        path.removeLast()
    }

    func popToRoot() {
        path.removeLast(path.count)
    }
}
```

Inject at the app level:

```swift
@main
struct MyApp: App {
    @State private var router = Router()

    var body: some Scene {
        WindowGroup {
            ContentView()
                .environment(router)
        }
    }
}
```

## NavigationSplitView (iPad/Mac)

Two-column or three-column layout that adapts to screen size. On iPhone it collapses to a single stack.

```swift
NavigationSplitView {
    // Sidebar
    List(categories, selection: $selectedCategory) { category in
        Text(category.name)
    }
} detail: {
    // Detail
    if let category = selectedCategory {
        CategoryDetailView(category: category)
    } else {
        Text("Select a category")
    }
}
```

- `.automatic` display style renders as `prominentDetail` on iPhone, `.balanced` on iPad.
- Supports two-column and three-column layouts.

## iOS 18 TabView with Tab Struct

iOS 18 introduced a type-safe `Tab` struct. On regular size class, TabView renders as a sidebar; on compact, as a bottom tab bar.

```swift
TabView {
    Tab("Home", systemImage: "house") {
        HomeView()
    }
    Tab("Search", systemImage: "magnifyingglass") {
        SearchView()
    }
    Tab("Profile", systemImage: "person") {
        ProfileView()
    }
}
```

## Deep Linking via .onOpenURL

Parse incoming URLs and push the corresponding route onto the navigation stack.

```swift
.onOpenURL { url in
    if let route = Route(from: url) {
        router.push(route)
    }
}
```

## Programmatic Navigation with NavigationPath

`NavigationPath` is a type-erased stack that accepts any `Hashable` value. Useful for complex flows where multiple route types need to coexist in a single stack.

## Rules

- Use NavigationStack for stack-based flows, NavigationSplitView for sidebar/detail.
- Define routes as enums for type safety.
- Never mutate the path during view updates -- trigger from actions, `.task`, or `.onAppear`.
- Use `.navigationDestination(for:)` for dynamic destinations.
- Centralize routing with an @Observable Router injected via `.environment()`.
- Use programmatic navigation (NavigationPath) for complex flows and deep linking.
