---
name: swiftui-interop
description: When embedding SwiftUI views in a UIKit app, wrapping UIKit controllers for SwiftUI, sharing state between UIKit and SwiftUI, or planning an incremental migration. Use when the user says "SwiftUI interop," "UIHostingController," "UIViewControllerRepresentable," "UIViewRepresentable," "hosting controller," "migration," "embed SwiftUI," or "SwiftUI in UIKit."
metadata:
  version: 1.0.0
  platform: uikit
  category: swiftui-interop
---

# SwiftUI Interop

UIKit and SwiftUI coexist cleanly. Use `UIHostingController` to embed SwiftUI views in UIKit navigation stacks, and `UIViewControllerRepresentable` to wrap UIKit controllers for SwiftUI. Share state via `@Observable` objects that both sides read and write.

## UIHostingController: Push

Push a SwiftUI view onto an existing `UINavigationController` stack. This is the simplest interop pattern.

```swift
import SwiftUI

// In your Coordinator or ViewController
func showSwiftUISettings() {
    let settingsView = SettingsView(appState: appState)
    let hostingController = UIHostingController(rootView: settingsView)
    hostingController.title = String(localized: "settings.title")
    navigationController.pushViewController(hostingController, animated: true)
}
```

The SwiftUI view inherits the UIKit navigation bar, back button, and swipe-to-go-back gesture automatically. No extra configuration needed.

## UIHostingController: Modal

Present a SwiftUI view as a modal sheet with UIKit sheet presentation.

```swift
func showSwiftUIPaywall() {
    let paywallView = PaywallView(
        storeService: storeService,
        onDismiss: { [weak self] in
            self?.dismiss(animated: true)
        },
        onPurchase: { [weak self] in
            self?.dismiss(animated: true)
            self?.handlePurchaseComplete()
        }
    )

    let hostingController = UIHostingController(rootView: paywallView)
    hostingController.modalPresentationStyle = .pageSheet

    if let sheet = hostingController.sheetPresentationController {
        sheet.detents = [.medium(), .large()]
        sheet.prefersGrabberVisible = true
        sheet.prefersScrollingExpandsWhenScrolledToEdge = false
    }

    present(hostingController, animated: true)
}
```

Pass closures for dismiss and completion actions. The SwiftUI view calls them; the UIKit coordinator handles navigation.

## UIHostingController: Embedded as Child

Embed a SwiftUI view as a child view controller inside a UIKit layout. This is useful for banners, headers, or widget-like components within a larger UIKit screen.

```swift
func embedSwiftUIBanner() {
    let bannerView = PromoBannerView(promotion: currentPromo)
    let hostingController = UIHostingController(rootView: bannerView)

    // Add as child VC (required for proper lifecycle)
    addChild(hostingController)
    hostingController.view.translatesAutoresizingMaskIntoConstraints = false
    view.addSubview(hostingController.view)

    NSLayoutConstraint.activate([
        hostingController.view.topAnchor.constraint(
            equalTo: headerView.bottomAnchor),
        hostingController.view.leadingAnchor.constraint(
            equalTo: view.leadingAnchor),
        hostingController.view.trailingAnchor.constraint(
            equalTo: view.trailingAnchor),
    ])

    hostingController.didMove(toParent: self)
}
```

Always call `addChild` before adding the view, and `didMove(toParent:)` after. Skipping these breaks the view controller lifecycle (appearance callbacks, trait propagation).

## sizingOptions (iOS 16+)

By default, `UIHostingController` has an intrinsic content size of zero. Use `sizingOptions` to make it size itself based on the SwiftUI content.

```swift
let hostingController = UIHostingController(rootView: bannerView)

// Auto-size based on SwiftUI content
hostingController.sizingOptions = [.intrinsicContentSize]

// For collection view cells or self-sizing table view cells:
hostingController.sizingOptions = [.preferredContentSize]
```

Without `.intrinsicContentSize`, the hosting controller's view reports a zero size to Auto Layout, and you must set explicit height constraints.

## UIViewControllerRepresentable with Coordinator Delegate

Wrap a UIKit view controller for use in SwiftUI. The `Coordinator` bridges UIKit delegate callbacks to SwiftUI bindings.

```swift
import SwiftUI
import PhotosUI

struct PhotoPickerRepresentable: UIViewControllerRepresentable {
    @Binding var selectedImages: [UIImage]
    @Environment(\.dismiss) var dismiss

    func makeUIViewController(context: Context) -> PHPickerViewController {
        var config = PHPickerConfiguration(photoLibrary: .shared())
        config.selectionLimit = 5
        config.filter = .images

        let picker = PHPickerViewController(configuration: config)
        picker.delegate = context.coordinator
        return picker
    }

    func updateUIViewController(_ uiViewController: PHPickerViewController,
                                 context: Context) {
        // No updates needed -- picker manages its own state
    }

    func makeCoordinator() -> Coordinator {
        Coordinator(self)
    }

    class Coordinator: NSObject, PHPickerViewControllerDelegate {
        let parent: PhotoPickerRepresentable

        init(_ parent: PhotoPickerRepresentable) {
            self.parent = parent
        }

        func picker(_ picker: PHPickerViewController,
                     didFinishPicking results: [PHPickerResult]) {
            parent.dismiss()

            Task {
                var images: [UIImage] = []
                for result in results {
                    if let image = try? await loadImage(from: result) {
                        images.append(image)
                    }
                }
                await MainActor.run {
                    parent.selectedImages = images
                }
            }
        }

        private func loadImage(from result: PHPickerResult) async throws -> UIImage? {
            try await withCheckedThrowingContinuation { continuation in
                result.itemProvider.loadObject(ofClass: UIImage.self) { object, error in
                    if let error { continuation.resume(throwing: error) }
                    else { continuation.resume(returning: object as? UIImage) }
                }
            }
        }
    }
}

// Usage in SwiftUI
struct PhotoGalleryView: View {
    @State private var images: [UIImage] = []
    @State private var showPicker = false

    var body: some View {
        Button("Select Photos") { showPicker = true }
            .sheet(isPresented: $showPicker) {
                PhotoPickerRepresentable(selectedImages: $images)
            }
    }
}
```

The Coordinator pattern lets you handle UIKit delegate protocols (which require class conformance) while keeping SwiftUI views as structs.

## @Observable Shared State Between UIKit and SwiftUI

Use `@Observable` (iOS 17+) for state shared between UIKit and SwiftUI. Both sides read and write the same object.

```swift
import Observation

@Observable
class AppState {
    var isLoggedIn = false
    var user: User?
    var isPremium = false
    var theme: AppTheme = .system
}

// UIKit side -- read and write directly
final class HomeViewController: UIViewController {
    private let appState: AppState

    init(appState: AppState) {
        self.appState = appState
        super.init(nibName: nil, bundle: nil)
    }

    required init?(coder: NSCoder) { fatalError() }

    func handleLogout() {
        appState.isLoggedIn = false
        appState.user = nil
    }

    func handlePurchase() {
        appState.isPremium = true
    }
}

// SwiftUI side -- automatic observation
struct ProfileView: View {
    var appState: AppState  // @Observable handles tracking automatically

    var body: some View {
        VStack {
            if appState.isLoggedIn {
                Text("Welcome, \(appState.user?.name ?? "")")
            } else {
                Text("Please sign in")
            }

            if appState.isPremium {
                Label("Premium", systemImage: "crown.fill")
            }
        }
    }
}

// Pass the same instance to both sides
let appState = AppState()

// UIKit
let homeVC = HomeViewController(appState: appState)

// SwiftUI (via UIHostingController)
let profileView = ProfileView(appState: appState)
let hostingVC = UIHostingController(rootView: profileView)
```

For iOS 15-16 support, use `ObservableObject` + `@Published` + Combine:

```swift
class LegacyAppState: ObservableObject {
    @Published var isLoggedIn = false
    @Published var user: User?
}

// SwiftUI uses @ObservedObject or @EnvironmentObject
struct ProfileView: View {
    @ObservedObject var appState: LegacyAppState

    var body: some View {
        Text(appState.isLoggedIn ? "Logged in" : "Logged out")
    }
}

// UIKit subscribes via Combine
appState.$isLoggedIn
    .sink { [weak self] isLoggedIn in
        self?.updateLoginUI(isLoggedIn)
    }
    .store(in: &cancellables)
```

## Incremental Migration Strategy

Migrate from UIKit to SwiftUI gradually. Do not rewrite the entire app at once.

**Order of migration:**

1. **Leaf screens first** -- Self-contained screens with no child navigation (Settings, About, Profile). Wrap in `UIHostingController` and push onto existing UIKit nav stacks.

2. **Components and cells** -- Replace individual UIKit views with SwiftUI views embedded via `UIHostingController` as child view controllers.

3. **New features in SwiftUI** -- Write all new screens in SwiftUI from the start. Embed via `UIHostingController`.

4. **Share state via @Observable** -- Both UIKit and SwiftUI read from the same model objects. No data duplication.

5. **Keep coordinators in UIKit** -- Navigation remains in UIKit coordinators. SwiftUI views are "dumb" -- they call closures to request navigation, and the coordinator handles it.

6. **Migrate navigation last** -- Only move to `NavigationStack` when most screens are SwiftUI.

```swift
// Example: Coordinator presents a mix of UIKit and SwiftUI screens
final class AppCoordinator: Coordinator {
    private let appState = AppState()

    func showHome() {
        // UIKit screen
        let homeVC = HomeViewController(appState: appState)
        homeVC.coordinator = self
        navigationController.pushViewController(homeVC, animated: false)
    }

    func showSettings() {
        // SwiftUI screen -- pushed onto UIKit nav stack
        let settingsView = SettingsView(appState: appState, onDone: { [weak self] in
            self?.navigationController.popViewController(animated: true)
        })
        let hostingVC = UIHostingController(rootView: settingsView)
        navigationController.pushViewController(hostingVC, animated: true)
    }

    func showPaywall() {
        // SwiftUI screen -- presented modally
        let paywallView = PaywallView(appState: appState, onDismiss: { [weak self] in
            self?.navigationController.dismiss(animated: true)
        })
        let hostingVC = UIHostingController(rootView: paywallView)
        hostingVC.modalPresentationStyle = .pageSheet
        navigationController.present(hostingVC, animated: true)
    }
}
```

Performance note: `UIHostingController` adds negligible overhead (under 1%). It is safe for production use in performance-critical paths.

## Rules

- DO use `UIHostingController` to push or present SwiftUI views in UIKit navigation flows
- DO call `addChild` / `didMove(toParent:)` when embedding `UIHostingController` as a child VC
- DO set `sizingOptions = [.intrinsicContentSize]` (iOS 16+) for self-sizing hosted views
- DO use `@Observable` (iOS 17+) for shared state between UIKit and SwiftUI
- DO use `ObservableObject` + `@Published` for iOS 15-16 shared state
- DO pass closures from UIKit coordinators into SwiftUI views for navigation actions
- DO start migration with leaf screens (Settings, About, Profile) -- lowest risk, highest learning
- DO keep coordinators in UIKit until the majority of the app is SwiftUI
- DO use `UIViewControllerRepresentable` with a Coordinator to bridge UIKit delegates to SwiftUI
- DON'T create navigation logic inside SwiftUI views when the app uses UIKit coordinators
- DON'T skip `addChild` / `didMove(toParent:)` when embedding -- it breaks lifecycle callbacks
- DON'T attempt to migrate navigation and screens simultaneously -- migrate screens first
- DON'T create `UIHostingController` subclasses to work around sizing -- use `sizingOptions` instead
- DON'T duplicate state between UIKit and SwiftUI -- share a single `@Observable` model
- DON'T use `@EnvironmentObject` across the UIKit/SwiftUI boundary -- pass the model directly via initializer
