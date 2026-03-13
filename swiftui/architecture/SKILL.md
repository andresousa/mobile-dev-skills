---
name: architecture
description: When setting up a new SwiftUI app, defining folder structure, choosing architecture patterns, or configuring the project. Use when the user says "project structure," "architecture," "MVVM," "@Observable," "ViewModel," or "SwiftUI setup."
metadata:
  version: 1.0.0
  platform: swiftui
---

# Architecture

Patterns for structuring SwiftUI apps targeting iOS 17+ with the Observation framework.

## Project Structure

```
MyApp/
  MyApp.swift                    # @main entry point, App protocol
  ContentView.swift              # Root view
  Models/                        # @Observable classes, SwiftData @Model types
  Views/                         # SwiftUI views, organized by feature
    Home/
    Settings/
    Onboarding/
  ViewModels/                    # @Observable classes with @MainActor
  Services/                      # Network, persistence, analytics
  Extensions/                    # Swift extensions
  Resources/                     # Assets, Localizable.xcstrings
  Packages/                      # Local SPM packages for modularization
```

## App Entry Point

```swift
@main
struct MyApp: App {
    var body: some Scene {
        WindowGroup {
            ContentView()
        }
        .modelContainer(for: [Item.self])  // SwiftData
    }
}
```

## MVVM with @Observable (iOS 17+)

The Observation framework replaces Combine-based ObservableObject. Key migration:

- `@Observable` replaces `ObservableObject` + `@Published`
- `@State` replaces `@StateObject` for view-owned instances
- Plain `let`/`var` replaces `@ObservedObject` for passed-in instances
- `@Bindable` replaces `@ObservedObject` when creating bindings
- `@Environment` replaces `@EnvironmentObject`

```swift
@Observable
@MainActor
class HomeViewModel {
    var items: [Item] = []
    var isLoading = false
    var errorMessage: String?

    private let service: ItemService

    init(service: ItemService = ItemService()) {
        self.service = service
    }

    func loadItems() async {
        isLoading = true
        defer { isLoading = false }
        do {
            items = try await service.fetchItems()
        } catch {
            errorMessage = error.localizedDescription
        }
    }
}
```

```swift
struct HomeView: View {
    @State private var viewModel = HomeViewModel()

    var body: some View {
        List(viewModel.items) { item in
            ItemRow(item: item)
        }
        .task { await viewModel.loadItems() }
    }
}
```

## Property-Level Tracking

`@Observable` uses property-level tracking. SwiftUI only re-renders when properties a view actually reads change. This is a significant performance improvement over ObservableObject, which triggers re-renders on any `@Published` change regardless of whether the view uses that property.

## Modular Target Organization with SPM

Break the app into local Swift packages for build speed and testability:

```
Packages/
  DesignSystem/     # Shared UI components, styles, colors
  Networking/       # API client, models, endpoints
  Features/
    Home/           # Home feature module
    Settings/       # Settings feature module
  SharedModels/     # Shared data models
```

- Start with modules that have fewer dependencies (Models, Networking, DesignSystem)
- Each feature can be its own package with its own tests
- SwiftUI previews work per-module without building the full app
- Use `Package.swift` to declare dependencies between local packages

## Scene Lifecycle

```swift
@main
struct MyApp: App {
    @Environment(\.scenePhase) var scenePhase

    var body: some Scene {
        WindowGroup {
            ContentView()
        }
        .onChange(of: scenePhase) { _, newPhase in
            switch newPhase {
            case .active: break     // App is in foreground
            case .inactive: break   // App is transitioning
            case .background: break // App is in background
            @unknown default: break
            }
        }
    }
}
```

## Layering Pattern

```
NetworkService -> Repository -> ViewModel -> View
```

Services handle raw API/database calls. Repositories transform data into domain models. ViewModels hold screen state and call repositories. Views render state from the ViewModel.

## MV Pattern — When to Skip the ViewModel

For many screens, `@Observable` view models add ceremony without value. Prefer the MV (Model-View) pattern: put state directly on an `@Observable` model and read it from `@State` or `@Environment`. Only introduce a separate ViewModel when:

- The screen has complex async coordination (multiple concurrent fetches, cancellation)
- The screen needs to be independently unit-tested
- Business rules exist that must not live in a View

```swift
// MV — appropriate for most screens
@Observable
class AppModel {
    var todos: [Todo] = []
    var selectedFilter: Filter = .all

    var filteredTodos: [Todo] {
        todos.filter { selectedFilter.matches($0) }
    }
}

struct TodoListView: View {
    @Environment(AppModel.self) var app

    var body: some View {
        List(app.filteredTodos) { todo in
            TodoRow(todo: todo)
        }
    }
}
```

When you do use a ViewModel, keep it `@Observable` + `@MainActor` as shown in the MVVM section above.

## NavigationPath-Based Router

For apps with programmatic navigation (deep links, push from non-view code), centralize the navigation stack in a Router model injected via `@Environment`:

```swift
@Observable
@MainActor
class Router {
    var path = NavigationPath()

    func push<D: Hashable>(_ destination: D) {
        path.append(destination)
    }

    func popToRoot() {
        path.removeLast(path.count)
    }
}

@main
struct MyApp: App {
    @State private var router = Router()

    var body: some Scene {
        WindowGroup {
            NavigationStack(path: $router.path) {
                HomeView()
                    .navigationDestination(for: Item.self) { item in
                        ItemDetailView(item: item)
                    }
            }
            .environment(router)
        }
    }
}

// Any view can navigate without needing a callback closure
struct HomeView: View {
    @Environment(Router.self) var router
    var items: [Item] = []

    var body: some View {
        List(items) { item in
            Button(item.name) { router.push(item) }
        }
    }
}
```

## Rules

- ViewModels are `@Observable` classes with `@MainActor` isolation.
- Views own their ViewModel with `@State`; children receive it as a plain property.
- Keep initializers light; move heavy setup to `.task` or `.onAppear`.
- Use structured concurrency (async/await) over Combine for new code.
- Layer: NetworkService -> Repository -> ViewModel -> View.
- One ViewModel per screen; shared state goes in `@Environment`.
- Prefer the MV pattern (model + view, no separate ViewModel) for simple screens.
- Use a Router model with NavigationPath for programmatic navigation and deep link handling.
