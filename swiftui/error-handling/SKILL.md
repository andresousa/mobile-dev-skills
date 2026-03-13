---
name: error-handling
description: When implementing error types, alert presentation, loading states, or structured logging. Use when the user says "error handling," "error," "alert," "Logger," "OSLog," "crash," or "Loadable."
metadata:
  version: 1.0.0
  platform: swiftui
---

# Error Handling

Patterns for surfacing errors to users, managing loading states, and logging diagnostics in SwiftUI apps.

## AppError Enum with LocalizedError

Define domain-specific errors as enums conforming to `LocalizedError`. This gives you `errorDescription` for alert titles and `recoverySuggestion` for actionable messages.

```swift
enum AppError: LocalizedError {
    case networkFailure(underlying: Error)
    case invalidData
    case unauthorized

    var errorDescription: String? {
        switch self {
        case .networkFailure: return "Network Error"
        case .invalidData: return "Invalid Data"
        case .unauthorized: return "Unauthorized"
        }
    }

    var recoverySuggestion: String? {
        switch self {
        case .networkFailure: return "Check your internet connection and try again."
        case .invalidData: return "The data received was invalid. Please try again."
        case .unauthorized: return "Please log in again."
        }
    }
}
```

Each case maps to a user-facing string. The `underlying` associated value on `networkFailure` preserves the original error for logging while presenting a clean message to the user.

## Alert Presentation with .alert(error:)

SwiftUI can present alerts directly from `LocalizedError` values. Bind the error to an optional state property and use the error-based alert modifier.

```swift
struct ContentView: View {
    @State private var error: AppError?

    var body: some View {
        ContentBody()
            .alert(isPresented: Binding(
                get: { error != nil },
                set: { if !$0 { error = nil } }
            ), error: error) { _ in
                Button("OK") { error = nil }
            } message: { error in
                Text(error.recoverySuggestion ?? "")
            }
    }
}
```

The alert title comes from `errorDescription` and the message body from `recoverySuggestion`. Dismissing the alert sets the error back to `nil`.

## Loadable Pattern

A generic enum that represents the lifecycle of an async operation. Use it to drive view state without scattered boolean flags.

```swift
enum Loadable<Value> {
    case idle
    case loading
    case success(Value)
    case failure(Error)
}
```

Wire it into a ViewModel:

```swift
@Observable
class ItemViewModel {
    var state: Loadable<[Item]> = .idle

    func load() async {
        state = .loading
        do {
            let items = try await service.fetch()
            state = .success(items)
        } catch {
            state = .failure(error)
        }
    }
}
```

In the view, switch on the state to show the right UI:

```swift
var body: some View {
    switch viewModel.state {
    case .idle:
        Color.clear.task { await viewModel.load() }
    case .loading:
        ProgressView()
    case .success(let items):
        List(items) { item in Text(item.name) }
    case .failure(let error):
        ContentUnavailableView("Something went wrong",
            systemImage: "exclamationmark.triangle",
            description: Text(error.localizedDescription))
    }
}
```

## Logger and OSLog

Use Apple's `Logger` (built on OSLog) instead of `print()`. It supports structured logging with subsystem and category filtering, and logs are viewable in Console.app.

```swift
import OSLog

extension Logger {
    static let networking = Logger(subsystem: Bundle.main.bundleIdentifier!, category: "Networking")
    static let ui = Logger(subsystem: Bundle.main.bundleIdentifier!, category: "UI")
    static let data = Logger(subsystem: Bundle.main.bundleIdentifier!, category: "Data")
}

// Usage
Logger.networking.debug("Fetching items from \(url)")
Logger.networking.error("Request failed: \(error.localizedDescription)")
Logger.data.info("Saved \(count) items")
```

Log levels and their behavior:

| Level | Persisted | Use Case |
|-------|-----------|----------|
| `.debug` | No | Development-only detail |
| `.info` | No (until collected) | General information |
| `.notice` | Yes | Default level, noteworthy events |
| `.error` | Yes | Recoverable issues |
| `.fault` | Yes | Critical bugs that need immediate attention |

Filter by subsystem and category in Console.app to isolate specific areas of the app.

## Result Type Pattern

When a function can fail but you want to handle the error at the call site rather than throwing, return a `Result`:

```swift
func fetchItem(id: UUID) async -> Result<Item, AppError> {
    do {
        let item = try await service.fetch(id: id)
        return .success(item)
    } catch {
        return .failure(.networkFailure(underlying: error))
    }
}
```

This is useful when you need to pass errors through callbacks or store them for later processing. For most SwiftUI flows, `async throws` with do/catch is simpler.

## Rules

- Define domain-specific errors as enums conforming to `LocalizedError`
- Use `errorDescription` for alert titles and `recoverySuggestion` for messages
- Use `Logger` (OSLog) instead of `print()` for all logging
- Organize loggers by subsystem and category for filtering in Console.app
- Use the Loadable pattern for views with loading/error/success states
- Handle errors at the view level with `.alert(error:)`
- Reserve `Result` for cases where throwing is impractical; prefer async throws for standard flows
