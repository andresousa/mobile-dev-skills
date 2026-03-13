---
name: monetization
description: When implementing in-app purchases, subscriptions, paywalls, or integrating StoreKit 2 or RevenueCat. Use when the user says "monetization," "StoreKit," "in-app purchase," "subscription," "paywall," "entitlement," "receipt validation," "RevenueCat," "purchase flow," or "restore purchases."
metadata:
  version: 1.0.0
  platform: uikit
  category: monetization
---

# Monetization

StoreKit 2 (iOS 15+) is the primary framework for in-app purchases and subscriptions. It replaces the original StoreKit with a modern async/await API, automatic receipt verification via JWS, and transaction history via `Transaction.currentEntitlements`.

## StoreKit 2 Store Service

Build the store as an actor to serialize access. It handles product loading, purchasing, entitlement checking, and transaction listening.

```swift
import StoreKit
import OSLog

actor StoreService {
    static let shared = StoreService()

    private var products: [Product] = []
    private var purchasedProductIDs: Set<String> = []
    private var transactionListener: Task<Void, Error>?

    static let productIDs = [
        "com.yourapp.weekly",
        "com.yourapp.monthly",
        "com.yourapp.yearly",
        "com.yourapp.lifetime",
    ]

    // Start listening at app launch
    func start() {
        transactionListener = listenForTransactions()
        Task { await updatePurchasedProducts() }
    }

    // MARK: - Fetch Products

    func fetchProducts() async throws -> [Product] {
        products = try await Product.products(for: Self.productIDs)
        return products.sorted { $0.price < $1.price }
    }

    // MARK: - Purchase

    func purchase(_ product: Product) async throws -> Transaction? {
        let result = try await product.purchase()

        switch result {
        case .success(let verification):
            let transaction = try checkVerification(verification)
            await updatePurchasedProducts()
            await transaction.finish()
            Logger.store.info("Purchase succeeded: \(product.id)")
            return transaction

        case .userCancelled:
            Logger.store.debug("User cancelled purchase")
            return nil

        case .pending:
            Logger.store.info("Purchase pending (Ask to Buy)")
            return nil

        @unknown default:
            return nil
        }
    }

    // MARK: - Entitlements

    func updatePurchasedProducts() async {
        var purchased = Set<String>()
        for await result in Transaction.currentEntitlements {
            if case .verified(let transaction) = result {
                if transaction.revocationDate == nil {
                    purchased.insert(transaction.productID)
                }
            }
        }
        purchasedProductIDs = purchased
        Logger.store.debug("Active entitlements: \(purchased)")
    }

    func isPurchased(_ productID: String) -> Bool {
        purchasedProductIDs.contains(productID)
    }

    var hasActiveSubscription: Bool {
        !purchasedProductIDs.isEmpty
    }

    // MARK: - Restore

    func restorePurchases() async throws {
        try await AppStore.sync()
        await updatePurchasedProducts()
    }

    // MARK: - Transaction Listener

    private func listenForTransactions() -> Task<Void, Error> {
        Task.detached {
            for await result in Transaction.updates {
                if case .verified(let transaction) = result {
                    await self.updatePurchasedProducts()
                    await transaction.finish()
                    Logger.store.info("Transaction update: \(transaction.productID)")
                }
            }
        }
    }

    // MARK: - Verification

    private func checkVerification<T>(_ result: VerificationResult<T>) throws -> T {
        switch result {
        case .unverified(_, let error):
            Logger.store.error("Verification failed: \(error)")
            throw StoreError.verificationFailed
        case .verified(let safe):
            return safe
        }
    }
}

enum StoreError: LocalizedError {
    case verificationFailed
    case productNotFound

    var errorDescription: String? {
        switch self {
        case .verificationFailed:
            return NSLocalizedString("store.error.verification",
                comment: "Purchase verification failed")
        case .productNotFound:
            return NSLocalizedString("store.error.notFound",
                comment: "Product not available")
        }
    }
}
```

Start the transaction listener in `AppDelegate.didFinishLaunching` so you catch transactions from interrupted purchases, Ask to Buy approvals, and subscription renewals.

## PaywallViewController Pattern

The paywall displays products, handles selection, and triggers purchase. Keep it independent of navigation so it can be presented modally or pushed.

```swift
final class PaywallViewController: UIViewController {
    private let viewModel: PaywallViewModel
    var onDismiss: (() -> Void)?
    var onPurchaseComplete: (() -> Void)?

    private var cancellables = Set<AnyCancellable>()

    private lazy var tableView: UITableView = {
        let tv = UITableView(frame: .zero, style: .insetGrouped)
        tv.translatesAutoresizingMaskIntoConstraints = false
        tv.register(ProductCell.self, forCellReuseIdentifier: ProductCell.reuseID)
        tv.delegate = self
        tv.dataSource = self
        return tv
    }()

    private let purchaseButton: UIButton = {
        var config = UIButton.Configuration.filled()
        config.title = NSLocalizedString("paywall.subscribe", comment: "Subscribe")
        config.cornerStyle = .capsule
        config.buttonSize = .large
        let button = UIButton(configuration: config)
        button.translatesAutoresizingMaskIntoConstraints = false
        return button
    }()

    private let restoreButton: UIButton = {
        var config = UIButton.Configuration.plain()
        config.title = NSLocalizedString("paywall.restore", comment: "Restore Purchases")
        let button = UIButton(configuration: config)
        button.translatesAutoresizingMaskIntoConstraints = false
        return button
    }()

    init(viewModel: PaywallViewModel) {
        self.viewModel = viewModel
        super.init(nibName: nil, bundle: nil)
    }

    required init?(coder: NSCoder) { fatalError("Use init(viewModel:)") }

    override func viewDidLoad() {
        super.viewDidLoad()
        setupUI()
        bindViewModel()
        Task { await viewModel.loadProducts() }
    }

    private func setupUI() {
        view.backgroundColor = .systemBackground
        title = NSLocalizedString("paywall.title", comment: "Premium")

        navigationItem.leftBarButtonItem = UIBarButtonItem(
            systemItem: .close,
            primaryAction: UIAction { [weak self] _ in self?.onDismiss?() }
        )

        view.addSubview(tableView)
        view.addSubview(purchaseButton)
        view.addSubview(restoreButton)

        NSLayoutConstraint.activate([
            tableView.topAnchor.constraint(equalTo: view.safeAreaLayoutGuide.topAnchor),
            tableView.leadingAnchor.constraint(equalTo: view.leadingAnchor),
            tableView.trailingAnchor.constraint(equalTo: view.trailingAnchor),
            tableView.bottomAnchor.constraint(equalTo: purchaseButton.topAnchor, constant: -16),

            purchaseButton.leadingAnchor.constraint(equalTo: view.leadingAnchor, constant: 20),
            purchaseButton.trailingAnchor.constraint(equalTo: view.trailingAnchor, constant: -20),
            purchaseButton.heightAnchor.constraint(equalToConstant: 50),

            restoreButton.topAnchor.constraint(equalTo: purchaseButton.bottomAnchor, constant: 8),
            restoreButton.centerXAnchor.constraint(equalTo: view.centerXAnchor),
            restoreButton.bottomAnchor.constraint(
                equalTo: view.safeAreaLayoutGuide.bottomAnchor, constant: -8),
        ])
    }

    private func bindViewModel() {
        viewModel.$products
            .receive(on: DispatchQueue.main)
            .sink { [weak self] _ in self?.tableView.reloadData() }
            .store(in: &cancellables)

        viewModel.$isPurchasing
            .receive(on: DispatchQueue.main)
            .sink { [weak self] isPurchasing in
                self?.purchaseButton.isEnabled = !isPurchasing
                self?.purchaseButton.configuration?.showsActivityIndicator = isPurchasing
            }
            .store(in: &cancellables)

        purchaseButton.addAction(UIAction { [weak self] _ in
            guard let self else { return }
            Task {
                let success = await self.viewModel.purchaseSelected()
                if success { self.onPurchaseComplete?() }
            }
        }, for: .touchUpInside)

        restoreButton.addAction(UIAction { [weak self] _ in
            Task { await self?.viewModel.restore() }
        }, for: .touchUpInside)
    }
}
```

## PaywallViewModel

```swift
import Combine
import StoreKit

final class PaywallViewModel {
    @Published private(set) var products: [Product] = []
    @Published private(set) var selectedProduct: Product?
    @Published private(set) var isPurchasing = false
    @Published private(set) var error: Error?

    private let storeService: StoreService

    init(storeService: StoreService = .shared) {
        self.storeService = storeService
    }

    func loadProducts() async {
        do {
            let fetched = try await storeService.fetchProducts()
            await MainActor.run {
                products = fetched
                // Pre-select best value (yearly or middle option)
                selectedProduct = fetched.first { $0.id.contains("yearly") } ?? fetched.first
            }
        } catch {
            await MainActor.run { self.error = error }
        }
    }

    func select(_ product: Product) {
        selectedProduct = product
    }

    func purchaseSelected() async -> Bool {
        guard let product = selectedProduct else { return false }
        await MainActor.run { isPurchasing = true }
        defer { Task { @MainActor in isPurchasing = false } }

        do {
            let transaction = try await storeService.purchase(product)
            return transaction != nil
        } catch {
            await MainActor.run { self.error = error }
            return false
        }
    }

    func restore() async {
        do {
            try await storeService.restorePurchases()
        } catch {
            await MainActor.run { self.error = error }
        }
    }
}
```

## Displaying Product Prices

Always use the `displayPrice` property from `Product`. Never format prices manually -- Apple provides locale-correct formatting.

```swift
final class ProductCell: UITableViewCell {
    static let reuseID = "ProductCell"

    func configure(with product: Product, isSelected: Bool) {
        var content = defaultContentConfiguration()
        content.text = product.displayName
        content.secondaryText = product.description

        // Use displayPrice -- it is already locale-formatted
        let priceText = product.displayPrice
        if let subscription = product.subscription {
            let period = subscription.subscriptionPeriod
            let periodText = formatPeriod(period)
            content.secondaryText = "\(priceText) / \(periodText)"
        }

        contentConfiguration = content
        accessoryType = isSelected ? .checkmark : .none
    }

    private func formatPeriod(_ period: Product.SubscriptionPeriod) -> String {
        switch period.unit {
        case .week: return String(localized: "period.week")
        case .month: return String(localized: "period.month")
        case .year: return String(localized: "period.year")
        case .day: return String(localized: "period.day")
        @unknown default: return ""
        }
    }
}
```

## RevenueCat as Alternative

RevenueCat handles receipt validation, cross-platform entitlements, and analytics. Use it when you need server-side receipt validation or multi-platform support.

```swift
import RevenueCat

// Configure in AppDelegate
func application(_ application: UIApplication,
                 didFinishLaunchingWithOptions launchOptions: [UIApplication.LaunchOptionsKey: Any]?) -> Bool {
    Purchases.logLevel = .debug
    Purchases.configure(withAPIKey: "your_revenuecat_api_key")
    return true
}

// Fetch offerings
func loadOfferings() async throws -> [Package] {
    let offerings = try await Purchases.shared.offerings()
    guard let current = offerings.current else { return [] }
    return current.availablePackages
}

// Purchase
func purchase(package: Package) async throws -> Bool {
    let result = try await Purchases.shared.purchase(package: package)
    return result.customerInfo.entitlements["premium"]?.isActive == true
}

// Check entitlement
func checkPremiumStatus() async -> Bool {
    let info = try? await Purchases.shared.customerInfo()
    return info?.entitlements["premium"]?.isActive == true
}
```

## Rules

- DO start the transaction listener in `AppDelegate.didFinishLaunching` to catch background transactions
- DO call `transaction.finish()` after processing every verified transaction
- DO use `Product.displayPrice` for user-facing prices -- never format currency manually
- DO call `AppStore.sync()` for restore purchases -- it syncs with the App Store server
- DO check `revocationDate` in `currentEntitlements` -- revoked transactions are not active
- DO pre-select the best-value plan on the paywall (typically yearly)
- DO include a "Restore Purchases" button on the paywall -- App Review requires it
- DO handle the `.pending` case for Ask to Buy (Family Sharing)
- DON'T store purchase state in UserDefaults -- always check `Transaction.currentEntitlements` as source of truth
- DON'T use the original StoreKit (SKProduct, SKPaymentQueue) in new projects -- StoreKit 2 is the replacement
- DON'T format prices with NumberFormatter -- `Product.displayPrice` handles locale, currency symbol, and formatting
- DON'T skip JWS verification -- always use `checkVerification` on `VerificationResult`
- DON'T block the UI during purchase -- show an activity indicator and disable the purchase button
- DON'T forget to test with StoreKit Configuration files in Xcode for sandbox testing
