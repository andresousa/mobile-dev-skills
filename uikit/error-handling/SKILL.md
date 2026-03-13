---
name: error-handling
description: When implementing error types, displaying user-facing errors, handling network failures, adding retry logic, or integrating structured logging. Use when the user says "error," "LocalizedError," "Result type," "UIAlertController," "OSLog," "crash reporting," "retry," or "error handling."
metadata:
  version: 1.0.0
  platform: uikit
  category: error-handling
---

# Error Handling

Every error in a UIKit app falls into one of two categories: errors the user needs to see (network down, session expired) and errors only developers need to see (decoding failures, unexpected state). Handle both explicitly.

## LocalizedError Enum

Define a single `AppError` enum that conforms to `LocalizedError`. Every case provides a user-readable description via `errorDescription`. Use `NSLocalizedString` so error messages are translatable.

```swift
enum AppError: LocalizedError {
    case networkUnavailable
    case serverError(statusCode: Int)
    case decodingFailed
    case unauthorized
    case notFound
    case rateLimited(retryAfter: TimeInterval)
    case custom(String)

    var errorDescription: String? {
        switch self {
        case .networkUnavailable:
            return NSLocalizedString("error.network",
                comment: "No internet connection")
        case .serverError(let code):
            return String(format: NSLocalizedString("error.server",
                comment: "Server error"), code)
        case .decodingFailed:
            return NSLocalizedString("error.decoding",
                comment: "Data format error")
        case .unauthorized:
            return NSLocalizedString("error.unauthorized",
                comment: "Session expired")
        case .notFound:
            return NSLocalizedString("error.notFound",
                comment: "Resource not found")
        case .rateLimited:
            return NSLocalizedString("error.rateLimited",
                comment: "Too many requests")
        case .custom(let message):
            return message
        }
    }

    /// Whether the user can meaningfully retry this operation
    var isRetryable: Bool {
        switch self {
        case .networkUnavailable, .serverError, .rateLimited:
            return true
        case .decodingFailed, .unauthorized, .notFound, .custom:
            return false
        }
    }
}
```

The `isRetryable` property drives UI decisions: retryable errors show a Retry button, non-retryable ones show only Dismiss.

## Result Type + async/await Error Handling

Use `Result<T, AppError>` as the return type from service methods. This makes error handling explicit at every call site and avoids untyped throws.

```swift
final class NetworkService {
    func fetchUser(id: String) async -> Result<User, AppError> {
        do {
            let url = baseURL.appendingPathComponent("users/\(id)")
            let (data, response) = try await URLSession.shared.data(from: url)

            guard let http = response as? HTTPURLResponse else {
                return .failure(.serverError(statusCode: 0))
            }

            switch http.statusCode {
            case 200:
                let user = try JSONDecoder().decode(User.self, from: data)
                return .success(user)
            case 401:
                return .failure(.unauthorized)
            case 404:
                return .failure(.notFound)
            case 429:
                let retry = TimeInterval(http.value(forHTTPHeaderField: "Retry-After") ?? "60") ?? 60
                return .failure(.rateLimited(retryAfter: retry))
            default:
                return .failure(.serverError(statusCode: http.statusCode))
            }
        } catch is DecodingError {
            return .failure(.decodingFailed)
        } catch is URLError {
            return .failure(.networkUnavailable)
        } catch {
            return .failure(.custom(error.localizedDescription))
        }
    }
}
```

For pure async/await without Result, use typed throws (Swift 5.9+):

```swift
func fetchItems() async throws(AppError) -> [Item] {
    do {
        let (data, _) = try await URLSession.shared.data(from: itemsURL)
        return try JSONDecoder().decode([Item].self, from: data)
    } catch is DecodingError {
        throw .decodingFailed
    } catch {
        throw .networkUnavailable
    }
}
```

## ViewModel Error Handling Pattern

ViewModels expose errors via `@Published` properties. The ViewController observes and presents alerts.

```swift
final class ProfileViewModel {
    @Published private(set) var user: User?
    @Published private(set) var error: AppError?
    @Published private(set) var isLoading = false

    private let networkService: NetworkService

    init(networkService: NetworkService) {
        self.networkService = networkService
    }

    func loadUser(id: String) async {
        isLoading = true
        error = nil

        let result = await networkService.fetchUser(id: id)
        isLoading = false

        switch result {
        case .success(let user):
            self.user = user
        case .failure(let appError):
            self.error = appError
            Logger.network.error("Failed to load user \(id): \(appError.localizedDescription)")
        }
    }
}
```

## UIAlertController Extension with Retry

A reusable extension on `UIViewController` that shows error alerts. If the error is retryable, a Retry button appears automatically.

```swift
extension UIViewController {
    func showError(_ error: Error, retryAction: (() -> Void)? = nil) {
        let alert = UIAlertController(
            title: NSLocalizedString("error.title", comment: "Error"),
            message: error.localizedDescription,
            preferredStyle: .alert
        )

        alert.addAction(UIAlertAction(
            title: NSLocalizedString("action.dismiss", comment: "OK"),
            style: .default
        ))

        // Show retry only for retryable errors
        let isRetryable = (error as? AppError)?.isRetryable ?? false
        if isRetryable, let retryAction {
            alert.addAction(UIAlertAction(
                title: NSLocalizedString("action.retry", comment: "Retry"),
                style: .default
            ) { _ in retryAction() })
        }

        present(alert, animated: true)
    }
}

// Usage in ViewController
final class ProfileViewController: UIViewController {
    private let viewModel: ProfileViewModel
    private var cancellables = Set<AnyCancellable>()

    private func bindViewModel() {
        viewModel.$error
            .compactMap { $0 }
            .receive(on: DispatchQueue.main)
            .sink { [weak self] error in
                self?.showError(error) { [weak self] in
                    Task { await self?.viewModel.loadUser(id: self?.userId ?? "") }
                }
            }
            .store(in: &cancellables)
    }
}
```

## Inline Error States

For non-blocking errors (empty states, load failures in a section), use an inline error view instead of an alert.

```swift
final class ErrorStateView: UIView {
    private let iconView = UIImageView()
    private let messageLabel = UILabel()
    private let retryButton = UIButton(configuration: .filled())
    var onRetry: (() -> Void)?

    func configure(message: String, retryable: Bool) {
        iconView.image = UIImage(systemName: "exclamationmark.triangle")
        iconView.tintColor = .secondaryLabel
        messageLabel.text = message
        retryButton.isHidden = !retryable
    }

    private func setupActions() {
        retryButton.addAction(UIAction { [weak self] _ in
            self?.onRetry?()
        }, for: .touchUpInside)
    }
}
```

## OSLog Structured Logging

Use `OSLog` via the `Logger` API for all diagnostic logging. Define one logger per subsystem category. Logs are viewable in Console.app and via `log stream`.

```swift
import OSLog

extension Logger {
    private static let subsystem = Bundle.main.bundleIdentifier!

    static let network = Logger(subsystem: subsystem, category: "Network")
    static let persistence = Logger(subsystem: subsystem, category: "Persistence")
    static let ui = Logger(subsystem: subsystem, category: "UI")
    static let store = Logger(subsystem: subsystem, category: "Store")
    static let auth = Logger(subsystem: subsystem, category: "Auth")
}

// Usage with privacy levels
Logger.network.info("Fetching user \(userID, privacy: .public)")
Logger.network.error("Request failed: \(error.localizedDescription, privacy: .public)")
Logger.auth.debug("Token refreshed, expires: \(expiry, privacy: .private)")
Logger.persistence.debug("Saved \(count) items to Core Data")

// View logs:
// Console.app: filter by subsystem or category
// Terminal: log stream --predicate 'subsystem == "com.yourapp"'
```

Use `.public` privacy for values safe to log in production. Default privacy is `.private`, which redacts values in release builds.

## Crash Reporting Integration

Capture non-fatal errors for crash reporting services. Wrap the reporting call so your code is not coupled to a specific vendor.

```swift
protocol CrashReporter {
    func recordNonFatal(_ error: Error, metadata: [String: String])
}

final class CrashReportingService: CrashReporter {
    func recordNonFatal(_ error: Error, metadata: [String: String]) {
        // Firebase Crashlytics example:
        // Crashlytics.crashlytics().record(error: error, userInfo: metadata)

        // Sentry example:
        // SentrySDK.capture(error: error) { scope in
        //     metadata.forEach { scope.setTag(value: $0.value, key: $0.key) }
        // }

        Logger.network.error("Non-fatal: \(error.localizedDescription)")
    }
}

// Usage in ViewModel
func handleError(_ error: AppError, context: String) {
    crashReporter.recordNonFatal(error, metadata: [
        "context": context,
        "retryable": "\(error.isRetryable)",
    ])
}
```

## Rules

- DO define a single `AppError` enum conforming to `LocalizedError` for all app errors
- DO use `NSLocalizedString` in `errorDescription` so error messages are translatable
- DO add an `isRetryable` property to your error type to drive retry UI decisions
- DO use `Result<T, AppError>` or typed throws for service method return types
- DO log errors with `OSLog` Logger at the point of failure, not at the presentation layer
- DO use `.public` privacy for non-sensitive log values; default privacy redacts in release builds
- DO show inline error views for non-blocking failures (section load errors, empty states)
- DO use UIAlertController only for blocking errors that require user acknowledgment
- DO wrap crash reporting behind a protocol so you can swap vendors without changing app code
- DON'T use `print()` or `debugPrint()` for logging -- they are not filterable and do not appear in Console.app
- DON'T show raw error messages to users -- always map to localized, human-readable strings
- DON'T catch errors silently -- at minimum log them with OSLog at the appropriate level
- DON'T use `try!` or `fatalError` for recoverable errors -- reserve them for programmer errors only
- DON'T put error presentation logic in the ViewModel -- it should expose the error, the ViewController presents it
- DON'T use untyped `Error` in your API contracts -- use `AppError` or a domain-specific error type
