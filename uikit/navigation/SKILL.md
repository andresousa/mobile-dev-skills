---
name: navigation
description: When implementing navigation flows, tab bars, modal presentation, deep linking, or coordinator lifecycle in UIKit. Use when the user says "navigation," "coordinator," "UINavigationController," "UITabBarController," "modal," "sheet," "deep link," "push," "present," or "child coordinator."
metadata:
  version: 1.0.0
  platform: uikit
  category: navigation
---

# Navigation

Coordinator-based navigation for UIKit apps using UINavigationController and UITabBarController. No storyboard segues.

## Coordinator Protocol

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

## Tab-Based App with MainTabCoordinator

```swift
final class MainTabCoordinator: Coordinator {
    var childCoordinators: [Coordinator] = []
    var navigationController: UINavigationController
    private let tabBarController = UITabBarController()

    init(navigationController: UINavigationController) {
        self.navigationController = navigationController
    }

    func start() {
        let homeNav = UINavigationController()
        let homeCoordinator = HomeCoordinator(navigationController: homeNav)
        homeCoordinator.start()

        let settingsNav = UINavigationController()
        let settingsCoordinator = SettingsCoordinator(navigationController: settingsNav)
        settingsCoordinator.start()

        homeNav.tabBarItem = UITabBarItem(
            title: "Home",
            image: UIImage(systemName: "house"),
            tag: 0
        )
        settingsNav.tabBarItem = UITabBarItem(
            title: "Settings",
            image: UIImage(systemName: "gear"),
            tag: 1
        )

        tabBarController.viewControllers = [homeNav, settingsNav]
        addChild(homeCoordinator)
        addChild(settingsCoordinator)

        navigationController.setViewControllers([tabBarController], animated: false)
        navigationController.setNavigationBarHidden(true, animated: false)
    }
}
```

## Modal Presentation with Sheet

```swift
func showPaywall() {
    let paywallVM = PaywallViewModel(storeService: storeService)
    let paywallVC = PaywallViewController(viewModel: paywallVM)
    paywallVC.modalPresentationStyle = .pageSheet

    if let sheet = paywallVC.sheetPresentationController {
        sheet.detents = [.medium(), .large()]
        sheet.prefersGrabberVisible = true
        sheet.prefersScrollingExpandsWhenScrolledToEdge = false
    }

    paywallVC.onDismiss = { [weak self] in
        self?.navigationController.dismiss(animated: true)
    }

    navigationController.present(paywallVC, animated: true)
}
```

### Custom Sheet Detents (iOS 16+)

```swift
if let sheet = viewController.sheetPresentationController {
    let customDetent = UISheetPresentationController.Detent.custom { context in
        return context.maximumDetentValue * 0.4  // 40% of screen
    }
    sheet.detents = [customDetent, .large()]
    sheet.prefersGrabberVisible = true
}
```

## Child Coordinator Lifecycle

Parent coordinators hold strong references to children. Children report completion via closures.

```swift
func showAuth() {
    let authCoordinator = AuthCoordinator(navigationController: navigationController)
    addChild(authCoordinator)

    // Child reports completion -- captured weakly to avoid retain cycles
    authCoordinator.onFinish = { [weak self, weak authCoordinator] in
        guard let authCoordinator else { return }
        self?.removeChild(authCoordinator)
        self?.showMainApp()
    }

    authCoordinator.start()
}
```

### ViewController-to-Coordinator Communication

Use delegate protocols so ViewControllers never know about Coordinators directly:

```swift
protocol HomeViewControllerDelegate: AnyObject {
    func didSelectItem(_ item: Item)
    func didTapSettings()
}

final class HomeViewController: UIViewController {
    weak var delegate: HomeViewControllerDelegate?

    private func handleItemTap(_ item: Item) {
        delegate?.didSelectItem(item)
    }
}

// Coordinator conforms to delegate
extension HomeCoordinator: HomeViewControllerDelegate {
    func didSelectItem(_ item: Item) {
        let detailVM = DetailViewModel(item: item)
        let detailVC = DetailViewController(viewModel: detailVM)
        navigationController.pushViewController(detailVC, animated: true)
    }

    func didTapSettings() {
        let settingsCoordinator = SettingsCoordinator(navigationController: navigationController)
        addChild(settingsCoordinator)
        settingsCoordinator.start()
    }
}
```

## Deep Linking via UISceneDelegate

```swift
// SceneDelegate.swift
func scene(_ scene: UIScene, openURLContexts URLContexts: Set<UIOpenURLContext>) {
    guard let url = URLContexts.first?.url else { return }
    appCoordinator?.handleDeepLink(url)
}

func scene(_ scene: UIScene, continue userActivity: NSUserActivity) {
    guard let url = userActivity.webpageURL else { return }
    appCoordinator?.handleDeepLink(url)
}
```

### Deep Link Routing in AppCoordinator

```swift
func handleDeepLink(_ url: URL) {
    guard let components = URLComponents(url: url, resolvingAgainstBaseURL: true),
          let host = components.host else { return }

    switch host {
    case "item":
        if let id = components.queryItems?.first(where: { $0.name == "id" })?.value {
            showItemDetail(id: id)
        }
    case "settings":
        showSettings()
    case "premium":
        showPaywall()
    default:
        break
    }
}
```

## Programmatic Navigation Bar Configuration

```swift
override func viewDidLoad() {
    super.viewDidLoad()
    title = "Home"
    navigationItem.largeTitleDisplayMode = .always
    navigationController?.navigationBar.prefersLargeTitles = true

    navigationItem.rightBarButtonItem = UIBarButtonItem(
        image: UIImage(systemName: "plus"),
        style: .plain,
        target: self,
        action: #selector(addTapped)
    )

    // Search controller
    let searchController = UISearchController(searchResultsController: nil)
    searchController.searchResultsUpdater = self
    searchController.obscuresBackgroundDuringPresentation = false
    navigationItem.searchController = searchController
}
```

## Full-Screen Modal with Custom Dismiss

```swift
func showOnboarding() {
    let onboardingNav = UINavigationController()
    let onboardingCoordinator = OnboardingCoordinator(navigationController: onboardingNav)
    addChild(onboardingCoordinator)

    onboardingCoordinator.onFinish = { [weak self, weak onboardingCoordinator] in
        guard let onboardingCoordinator else { return }
        self?.removeChild(onboardingCoordinator)
        self?.navigationController.dismiss(animated: true)
    }

    onboardingNav.modalPresentationStyle = .fullScreen
    navigationController.present(onboardingNav, animated: true)
    onboardingCoordinator.start()
}
```

## Rules

- DO use one Coordinator per navigation flow -- avoid a single mega-coordinator
- DO give each tab its own UINavigationController and child Coordinator
- DO remove child coordinators when their flow completes -- prevents memory leaks
- DO use `weak var delegate` for ViewController-to-Coordinator communication
- DO use `[weak self, weak authCoordinator]` in completion closures
- DON'T let ViewControllers push or present other ViewControllers directly
- DON'T use storyboard segues -- all navigation goes through Coordinators
- DON'T forget to call `removeChild` -- leaked coordinators accumulate silently
- DON'T use `.automatic` modal style when you need guaranteed full-screen -- set `.fullScreen` explicitly
- DON'T put deep link routing logic in SceneDelegate -- forward to AppCoordinator immediately
