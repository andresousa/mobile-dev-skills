---
name: state-management
description: When binding ViewModel state to UIKit views, using Combine publishers, delegation, or NotificationCenter. Use when the user says "state management," "Combine," "@Published," "sink," "assign," "binding," "delegate," "NotificationCenter," "Observable," or "ViewModel binding."
metadata:
  version: 1.0.0
  platform: uikit
  category: state-management
---

# State Management

Combine-driven state management for UIKit apps. ViewModels expose `@Published` properties; ViewControllers subscribe via `sink`.

## ViewModel with @Published (Primary Pattern)

```swift
import Combine

final class SearchViewModel {
    @Published var searchText = ""
    @Published private(set) var results: [SearchResult] = []
    @Published private(set) var isLoading = false
    @Published private(set) var errorMessage: String?

    private let searchService: SearchServiceProtocol
    private var cancellables = Set<AnyCancellable>()

    init(searchService: SearchServiceProtocol) {
        self.searchService = searchService
        setupBindings()
    }

    private func setupBindings() {
        $searchText
            .debounce(for: .milliseconds(300), scheduler: DispatchQueue.main)
            .removeDuplicates()
            .filter { !$0.isEmpty }
            .flatMap { [weak self] query -> AnyPublisher<[SearchResult], Never> in
                guard let self else { return Just([]).eraseToAnyPublisher() }
                self.isLoading = true
                return self.searchService.search(query: query)
                    .catch { _ in Just([]) }
                    .eraseToAnyPublisher()
            }
            .receive(on: DispatchQueue.main)
            .sink { [weak self] results in
                self?.isLoading = false
                self?.results = results
            }
            .store(in: &cancellables)
    }
}
```

## ViewController Binding with sink

```swift
final class SearchViewController: UIViewController {
    private let viewModel: SearchViewModel
    private var cancellables = Set<AnyCancellable>()
    private let searchBar = UISearchBar()
    private let activityIndicator = UIActivityIndicatorView(style: .medium)
    private let tableView = UITableView()

    init(viewModel: SearchViewModel) {
        self.viewModel = viewModel
        super.init(nibName: nil, bundle: nil)
    }

    required init?(coder: NSCoder) { fatalError("Use init(viewModel:)") }

    override func viewDidLoad() {
        super.viewDidLoad()
        setupUI()
        bindViewModel()
    }

    private func bindViewModel() {
        // Search bar text -> ViewModel (using NotificationCenter + Combine bridge)
        NotificationCenter.default.publisher(
            for: UISearchTextField.textDidChangeNotification,
            object: searchBar.searchTextField
        )
        .compactMap { ($0.object as? UISearchTextField)?.text }
        .assign(to: &viewModel.$searchText)

        // ViewModel results -> UI
        viewModel.$results
            .receive(on: DispatchQueue.main)
            .sink { [weak self] _ in self?.applySnapshot() }
            .store(in: &cancellables)

        // Loading state -> activity indicator
        viewModel.$isLoading
            .receive(on: DispatchQueue.main)
            .sink { [weak self] isLoading in
                self?.activityIndicator.isHidden = !isLoading
                isLoading ? self?.activityIndicator.startAnimating()
                          : self?.activityIndicator.stopAnimating()
            }
            .store(in: &cancellables)

        // Error state -> alert
        viewModel.$errorMessage
            .compactMap { $0 }
            .receive(on: DispatchQueue.main)
            .sink { [weak self] message in
                self?.showErrorAlert(message: message)
            }
            .store(in: &cancellables)
    }
}
```

## Delegation Pattern (VC-to-Coordinator)

Use protocol-based delegation for ViewControllers to communicate navigation intent to Coordinators.

```swift
protocol HomeViewControllerDelegate: AnyObject {
    func didSelectItem(_ item: Item)
    func didTapSettings()
}

final class HomeViewController: UIViewController {
    weak var delegate: HomeViewControllerDelegate?

    func collectionView(_ collectionView: UICollectionView,
                        didSelectItemAt indexPath: IndexPath) {
        guard let item = dataSource.itemIdentifier(for: indexPath) else { return }
        delegate?.didSelectItem(item)
    }
}

// Coordinator conforms
extension HomeCoordinator: HomeViewControllerDelegate {
    func didSelectItem(_ item: Item) {
        showDetail(for: item)
    }

    func didTapSettings() {
        showSettings()
    }
}
```

## NotificationCenter + Combine Bridge

Convert UIKit notifications into Combine streams for clean binding.

```swift
// Typed notification names
extension Notification.Name {
    static let userDidLogout = Notification.Name("userDidLogout")
    static let purchaseCompleted = Notification.Name("purchaseCompleted")
}

// Subscribe via Combine
NotificationCenter.default.publisher(for: .userDidLogout)
    .sink { [weak self] _ in
        self?.handleLogout()
    }
    .store(in: &cancellables)

// Keyboard tracking
NotificationCenter.default.publisher(for: UIResponder.keyboardWillShowNotification)
    .compactMap { notification -> CGFloat? in
        let frame = notification.userInfo?[UIResponder.keyboardFrameEndUserInfoKey] as? CGRect
        return frame?.height
    }
    .sink { [weak self] height in
        self?.bottomConstraint.constant = -height
        UIView.animate(withDuration: 0.25) {
            self?.view.layoutIfNeeded()
        }
    }
    .store(in: &cancellables)
```

## Combine Subjects for User Actions

Use `PassthroughSubject` for one-shot events that don't need a stored value.

```swift
final class SettingsViewModel {
    // Events (no stored state)
    let didTapLogout = PassthroughSubject<Void, Never>()
    let didTapDeleteAccount = PassthroughSubject<Void, Never>()

    // State
    @Published private(set) var user: User?
    @Published var notificationsEnabled = true

    private var cancellables = Set<AnyCancellable>()

    init(userService: UserServiceProtocol) {
        // React to toggle changes
        $notificationsEnabled
            .dropFirst()
            .sink { enabled in
                userService.updateNotificationPreference(enabled)
            }
            .store(in: &cancellables)
    }
}

// ViewController binds to subjects
viewModel.didTapLogout
    .sink { [weak self] in
        self?.coordinator?.handleLogout()
    }
    .store(in: &cancellables)
```

## @Observable (iOS 17+)

For iOS 17+ projects, `@Observable` simplifies ViewModel state. UIKit does not auto-track `@Observable` like SwiftUI does, so you still use Combine or KVO for binding, but the macro reduces boilerplate in shared ViewModels.

```swift
import Observation

@Observable
class CounterModel {
    var count = 0

    func increment() {
        count += 1
    }
}

// In ViewController -- use withObservationTracking for manual observation
func observeModel() {
    withObservationTracking {
        label.text = "\(model.count)"
    } onChange: { [weak self] in
        DispatchQueue.main.async {
            self?.observeModel()  // Re-register on each change
        }
    }
}
```

## Combine Operator Quick Reference

| Operator | Use Case |
|----------|----------|
| `sink` | Subscribe and handle values -- primary binding method |
| `assign(to:)` | Assign directly to `@Published` property |
| `receive(on: DispatchQueue.main)` | Ensure UI updates on main thread |
| `debounce(for:scheduler:)` | Delay rapid input (search fields) |
| `removeDuplicates()` | Skip repeated identical values |
| `compactMap` | Filter nil values from stream |
| `combineLatest` | Merge multiple publishers into tuple |
| `dropFirst()` | Skip initial value on subscription |

## Rules

- DO always call `.receive(on: DispatchQueue.main)` before UI-updating sinks
- DO use `[weak self]` in every `sink` closure to prevent retain cycles
- DO store all subscriptions in `Set<AnyCancellable>` -- they cancel on dealloc
- DO use `@Published private(set)` for ViewModel output -- only the ViewModel mutates its own state
- DO use `dropFirst()` when you only care about changes, not the initial value
- DON'T use `assign(to: \.property, on: self)` in ViewControllers -- it creates a strong reference cycle. Use `sink` with `[weak self]` instead
- DON'T use `@Published` for one-shot events -- use `PassthroughSubject` for actions like taps
- DON'T put Combine pipeline logic in ViewControllers -- keep transformations in the ViewModel
- DON'T forget `.store(in: &cancellables)` -- unretained subscriptions cancel immediately
- DON'T use `DispatchQueue.main.async` for UI updates when Combine's `.receive(on:)` handles it
