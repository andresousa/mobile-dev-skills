---
name: state-management
description: When managing app state, choosing property wrappers, persisting data, or migrating from ObservableObject. Use when the user says "state management," "@State," "@Observable," "@Binding," "@Environment," "SwiftData," or "property wrapper."
metadata:
  version: 1.0.0
  platform: swiftui
---

# State Management

Property wrappers, Observation framework, and SwiftData patterns for iOS 17+.

## Property Wrapper Cheat Sheet (iOS 17+)

| Wrapper | Use Case | Replaces |
|---------|----------|----------|
| `@State` | View-owned value types or @Observable class instances | `@StateObject` |
| `@Binding` | Child view mutating parent-owned value | Same |
| `@Bindable` | Creating bindings to @Observable class properties | `@ObservedObject` for bindings |
| `@Environment` | Reading @Observable from environment or system values | `@EnvironmentObject` |
| `@AppStorage` | UserDefaults-backed state | Same |
| `@SceneStorage` | Scene-specific state restoration | Same |

## @Observable Class Pattern

Every stored property is automatically observed. No `@Published` needed. SwiftUI tracks which properties each view reads and only re-renders when those specific properties change.

```swift
@Observable
class UserSettings {
    var username: String = ""
    var notificationsEnabled: Bool = true
    var theme: Theme = .system
}
```

## @Bindable Usage

Use `@Bindable` when a view needs to create two-way bindings to an @Observable object it receives (but does not own).

```swift
struct SettingsView: View {
    @Bindable var settings: UserSettings

    var body: some View {
        Toggle("Notifications", isOn: $settings.notificationsEnabled)
        TextField("Username", text: $settings.username)
    }
}
```

## @Environment Injection

Inject an @Observable instance at a high level and read it in any descendant without passing through intermediate views.

```swift
// Inject at app level
ContentView()
    .environment(userSettings)

// Read in any descendant view
struct ProfileView: View {
    @Environment(UserSettings.self) var settings
    // ...
}
```

## SwiftData with @Model and @Query

SwiftData replaces Core Data for new projects. `@Model` defines persistent types. `@Query` fetches data reactively inside views.

```swift
@Model
class Item {
    var name: String
    var createdAt: Date
    var category: Category?

    init(name: String, createdAt: Date = .now) {
        self.name = name
        self.createdAt = createdAt
    }
}

struct ItemListView: View {
    @Query(sort: \Item.createdAt, order: .reverse) var items: [Item]
    @Environment(\.modelContext) var modelContext

    var body: some View {
        List(items) { item in
            Text(item.name)
        }
    }

    func addItem() {
        let item = Item(name: "New")
        modelContext.insert(item)
    }
}
```

Attach the model container at the app level:

```swift
@main
struct MyApp: App {
    var body: some Scene {
        WindowGroup {
            ContentView()
        }
        .modelContainer(for: [Item.self])
    }
}
```

## AppStorage

Simple key-value persistence backed by UserDefaults.

```swift
@AppStorage("hasCompletedOnboarding") var hasCompletedOnboarding = false
@AppStorage("selectedTheme") var selectedTheme: String = "system"
```

## Migration from ObservableObject

| Before (iOS 16) | After (iOS 17+) |
|------------------|------------------|
| `class VM: ObservableObject` | `@Observable class VM` |
| `@Published var x` | `var x` (automatic) |
| `@StateObject var vm` | `@State var vm` |
| `@ObservedObject var vm` | `var vm` (plain property) |
| `@EnvironmentObject var vm` | `@Environment(VM.self) var vm` |

## @Observable Ownership Rules (Swift 6 / iOS 17+)

The three ownership rules for `@Observable` objects — own, receive, or bind — determine which property wrapper to use:

| Relationship | Wrapper | Example |
|--------------|---------|---------|
| **Own** — this view creates and owns the object | `@State` | `@State private var model = MyModel()` |
| **Receive** — passed in, read-only | `let` or `var` (plain) | `let model: MyModel` |
| **Bind** — passed in, need `$` bindings to mutate | `@Bindable` | `@Bindable var model: MyModel` |

@Observable classes must be `@MainActor` when their properties are read or mutated from the UI:

```swift
@Observable
@MainActor
class CartModel {
    var items: [CartItem] = []
    var total: Decimal = 0

    func addItem(_ item: CartItem) {
        items.append(item)
        total += item.price
    }
}
```

Swift 6 enforces that any stored property of an `@Observable` class that is accessed from a view body is `Sendable` or isolated to `@MainActor`. Mark the class `@MainActor` to satisfy this without making every individual property `Sendable`.

## Sheet Patterns

Prefer `.sheet(item:)` over `.sheet(isPresented:)`. It ties the sheet lifecycle directly to optional state — when the item is `nil`, the sheet dismisses; when non-nil, it presents.

```swift
// Good -- sheet owns its own dismiss action
struct ContentView: View {
    @State private var selectedItem: Item?

    var body: some View {
        List(items) { item in
            Button(item.name) { selectedItem = item }
        }
        .sheet(item: $selectedItem) { item in
            ItemDetailView(item: item)
        }
    }
}

// Inside the sheet -- sheet manages its own dismiss
struct ItemDetailView: View {
    let item: Item
    @Environment(\.dismiss) private var dismiss

    var body: some View {
        Button("Done") { dismiss() }
    }
}
```

Sheets own their dismiss action via `@Environment(\.dismiss)`. Do not pass a dismiss callback down from the parent — the sheet is responsible for dismissing itself.

## Writing Tools (iOS 18+)

Enable or restrict the system Writing Tools (AI text refinement in text editors) with `.writingToolsBehavior`:

```swift
// Default -- system decides based on context
TextField("Notes", text: $notes)
    .writingToolsBehavior(.automatic)

// Full Writing Tools panel (rewrites, suggestions)
TextEditor(text: $longText)
    .writingToolsBehavior(.complete)

// Inline suggestions only, no full panel
TextField("Subject", text: $subject)
    .writingToolsBehavior(.limited)

// Disable for sensitive fields (passwords, codes)
SecureField("Password", text: $password)
    .writingToolsBehavior(.disabled)
```

## Rules

- Use @Observable for all new model/ViewModel classes (iOS 17+).
- Own with @State, receive as plain property, bind with @Bindable.
- Mark @Observable classes @MainActor to satisfy Swift 6 concurrency rules.
- Prefer @Environment over passing models through every view init.
- Use SwiftData @Model for persistent data; @Query for fetching in views.
- @AppStorage for simple key-value persistence.
- Avoid Combine publishers in new code; use async/await and Observation.
- Use `.sheet(item:)` over `.sheet(isPresented:)` — sheets own their dismiss via `@Environment(\.dismiss)`.
- Apply `.writingToolsBehavior(.disabled)` to sensitive fields (passwords, PINs).
