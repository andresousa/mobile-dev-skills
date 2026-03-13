---
name: architecture
description: When setting up a new UIKit app, defining folder structure, choosing architecture patterns (MVVM-C), removing storyboards, configuring SceneDelegate, or setting up dependency injection. Use when the user says "project structure," "architecture," "MVVM," "Coordinator," "dependency injection," "Swinject," "SceneDelegate," "no storyboards," or "UIKit setup."
metadata:
  version: 1.0.0
  platform: uikit
  category: architecture
---

# Architecture

Patterns for structuring UIKit apps targeting iOS 15+ with MVVM-C, programmatic UI (no storyboards), and Combine.

## Project Structure

```
MyApp/
  AppDelegate.swift              # App lifecycle, global setup
  SceneDelegate.swift            # Window setup, root coordinator
  Coordinators/                  # Navigation flow coordinators
    AppCoordinator.swift
    AuthCoordinator.swift
    MainTabCoordinator.swift
  Screens/                       # Feature-based screen grouping
    Home/
      HomeViewController.swift
      HomeViewModel.swift
      HomeView.swift             # Optional: extracted programmatic view
    Settings/
      SettingsViewController.swift
      SettingsViewModel.swift
  Views/                         # Reusable UI components
    Cells/
    Components/
  Models/                        # Data models, DTOs
  Services/                      # Network, persistence, analytics
    NetworkService.swift
    PersistenceService.swift
  Extensions/                    # Swift/UIKit extensions
  Resources/                     # Assets, Localizable.xcstrings
  DI/                            # Dependency injection container
    Container.swift
```

## Removing Storyboards

1. Delete `Main.storyboard`
2. Remove "Main" from Info.plist > `UIMainStoryboardFile`
3. Remove storyboard reference from target > General > Main Interface
4. Set up window in SceneDelegate:

```swift
class SceneDelegate: UIResponder, UIWindowSceneDelegate {
    var window: UIWindow?
    var appCoordinator: AppCoordinator?

    func scene(_ scene: UIScene, willConnectTo session: UISceneSession,
               options connectionOptions: UIScene.ConnectionOptions) {
        guard let windowScene = scene as? UIWindowScene else { return }
        let window = UIWindow(windowScene: windowScene)
        let navigationController = UINavigationController()
        appCoordinator = AppCoordinator(navigationController: navigationController)
        appCoordinator?.start()
        window.rootViewController = navigationController
        window.makeKeyAndVisible()
        self.window = window
    }
}
```

## MVVM-C Pattern

Model-View-ViewModel-Coordinator separates concerns cleanly:

- **Model**: Data and business logic
- **View**: UIViewController + UIView (thin -- only UI rendering)
- **ViewModel**: Business logic, data transformation, Combine publishers
- **Coordinator**: Navigation flow, screen creation, dependency injection

### Coordinator Protocol

```swift
protocol Coordinator: AnyObject {
    var childCoordinators: [Coordinator] { get set }
    var navigationController: UINavigationController { get set }
    func start()
}

extension Coordinator {
    func addChild(_ coordinator: Coordinator) {
        childCoordinators.append(coordinator)
    }

    func removeChild(_ coordinator: Coordinator) {
        childCoordinators.removeAll { $0 === coordinator }
    }
}
```

### AppCoordinator

```swift
final class AppCoordinator: Coordinator {
    var childCoordinators: [Coordinator] = []
    var navigationController: UINavigationController

    init(navigationController: UINavigationController) {
        self.navigationController = navigationController
    }

    func start() {
        let viewModel = HomeViewModel(networkService: NetworkService())
        let viewController = HomeViewController(viewModel: viewModel)
        viewController.coordinator = self
        navigationController.pushViewController(viewController, animated: false)
    }

    func showDetail(for item: Item) {
        let detailVM = DetailViewModel(item: item)
        let detailVC = DetailViewController(viewModel: detailVM)
        navigationController.pushViewController(detailVC, animated: true)
    }
}
```

### ViewModel

```swift
import Combine

final class HomeViewModel {
    @Published private(set) var items: [Item] = []
    @Published private(set) var isLoading = false
    @Published private(set) var errorMessage: String?

    private let networkService: NetworkServiceProtocol
    private var cancellables = Set<AnyCancellable>()

    init(networkService: NetworkServiceProtocol) {
        self.networkService = networkService
    }

    func fetchItems() {
        isLoading = true
        networkService.fetchItems()
            .receive(on: DispatchQueue.main)
            .sink(
                receiveCompletion: { [weak self] completion in
                    self?.isLoading = false
                    if case .failure(let error) = completion {
                        self?.errorMessage = error.localizedDescription
                    }
                },
                receiveValue: { [weak self] items in
                    self?.items = items
                }
            )
            .store(in: &cancellables)
    }
}
```

### ViewController (Thin)

```swift
final class HomeViewController: UIViewController {
    weak var coordinator: AppCoordinator?
    private let viewModel: HomeViewModel
    private var cancellables = Set<AnyCancellable>()

    private lazy var collectionView: UICollectionView = {
        let layout = createLayout()
        let cv = UICollectionView(frame: .zero, collectionViewLayout: layout)
        cv.translatesAutoresizingMaskIntoConstraints = false
        return cv
    }()

    init(viewModel: HomeViewModel) {
        self.viewModel = viewModel
        super.init(nibName: nil, bundle: nil)
    }

    required init?(coder: NSCoder) { fatalError("Use init(viewModel:)") }

    override func viewDidLoad() {
        super.viewDidLoad()
        setupUI()
        bindViewModel()
        viewModel.fetchItems()
    }

    private func setupUI() {
        view.backgroundColor = .systemBackground
        view.addSubview(collectionView)
        NSLayoutConstraint.activate([
            collectionView.topAnchor.constraint(equalTo: view.safeAreaLayoutGuide.topAnchor),
            collectionView.leadingAnchor.constraint(equalTo: view.leadingAnchor),
            collectionView.trailingAnchor.constraint(equalTo: view.trailingAnchor),
            collectionView.bottomAnchor.constraint(equalTo: view.bottomAnchor),
        ])
    }

    private func bindViewModel() {
        viewModel.$items
            .receive(on: DispatchQueue.main)
            .sink { [weak self] _ in self?.applySnapshot() }
            .store(in: &cancellables)
    }
}
```

## Dependency Injection

### Protocol-Based (Manual DI)

Preferred for small-medium apps. Define protocols for all services and inject via initializer.

```swift
protocol NetworkServiceProtocol {
    func fetchItems() -> AnyPublisher<[Item], Error>
}

final class NetworkService: NetworkServiceProtocol {
    func fetchItems() -> AnyPublisher<[Item], Error> {
        // URLSession implementation
    }
}

// Inject via initializer in coordinator
let viewModel = HomeViewModel(networkService: NetworkService())
```

### Swinject (Larger Apps)

```swift
import Swinject

let container = Container()

container.register(NetworkServiceProtocol.self) { _ in NetworkService() }
container.register(HomeViewModel.self) { r in
    HomeViewModel(networkService: r.resolve(NetworkServiceProtocol.self)!)
}
container.register(HomeViewController.self) { r in
    HomeViewController(viewModel: r.resolve(HomeViewModel.self)!)
}

// Resolve in coordinator
let homeVC = container.resolve(HomeViewController.self)!
```

## Module Organization

For larger apps, use local Swift Packages to enforce boundaries:

```
Packages/
  Core/           # Models, protocols, extensions (no UIKit)
  Networking/     # API client, DTOs
  DesignSystem/   # Reusable UIView subclasses, colors, fonts
  Features/       # Feature modules (Home, Settings, etc.)
```

Each package declares explicit dependencies, preventing accidental coupling.

## Rules

- DO use programmatic UI exclusively -- delete Main.storyboard on new projects
- DO keep ViewControllers thin -- they render UI and forward events, nothing more
- DO expose ViewModel state via `@Published` properties -- never expose Combine internals
- DO use `required init?(coder:)` with `fatalError` for programmatic-only controllers
- DO inject dependencies via initializer parameters, never via singletons
- DON'T import UIKit in ViewModels -- they expose Combine publishers only
- DON'T let ViewControllers create other ViewControllers -- that is the Coordinator's job
- DON'T use mega-ViewModels -- one ViewModel per screen, extract shared logic into services
- DON'T use `NotificationCenter` for ViewModel-to-ViewController communication -- use Combine bindings
- DON'T store strong references from ViewController to Coordinator -- use `weak var coordinator`
