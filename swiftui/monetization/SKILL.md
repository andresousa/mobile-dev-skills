---
name: monetization
description: When implementing in-app purchases, subscriptions, paywalls, or product management. Use when the user says "monetization," "StoreKit," "in-app purchase," "subscription," "paywall," or "IAP."
metadata:
  version: 1.0.0
  platform: swiftui
---

# Monetization

StoreKit 2 is the only API to use for new in-app purchase code. It is fully Swift-native with async/await support. Do not use the original StoreKit framework.

## Product Types

| Type | Use Case |
|------|----------|
| Consumable | Credits, gems, one-time boosts |
| Non-consumable | Permanent unlock, remove ads |
| Auto-renewable subscription | Premium tier, ongoing access |
| Non-renewing subscription | Seasonal pass |

## StoreManager with @Observable

A centralized manager that handles product loading, purchasing, and verification.

```swift
@Observable
class StoreManager {
    var products: [Product] = []
    var purchasedProductIDs: Set<String> = []

    func loadProducts() async {
        do {
            products = try await Product.products(for: [
                "com.app.premium.monthly",
                "com.app.premium.yearly",
                "com.app.removeads"
            ])
        } catch {
            Logger.data.error("Failed to load products: \(error.localizedDescription)")
        }
    }

    func purchase(_ product: Product) async throws -> Transaction? {
        let result = try await product.purchase()
        switch result {
        case .success(let verification):
            let transaction = try checkVerified(verification)
            await transaction.finish()
            purchasedProductIDs.insert(product.id)
            return transaction
        case .userCancelled, .pending:
            return nil
        @unknown default:
            return nil
        }
    }

    func checkVerified<T>(_ result: VerificationResult<T>) throws -> T {
        switch result {
        case .unverified:
            throw StoreError.failedVerification
        case .verified(let safe):
            return safe
        }
    }
}
```

Always verify transactions through `VerificationResult`. The `.unverified` case means the transaction signature could not be validated -- treat it as a failed purchase.

## SubscriptionStoreView

A single SwiftUI view that renders a complete subscription UI with plan selection, pricing, and purchase flow. Available from iOS 17.

```swift
SubscriptionStoreView(groupID: "premium") {
    VStack {
        Image(systemName: "star.fill")
        Text("Unlock Premium Features")
    }
}
.subscriptionStoreControlStyle(.prominentPicker)
.storeButton(.visible, for: .restorePurchases)
.onInAppPurchaseCompletion { product, result in
    // Handle completion
}
```

This handles plan display, pricing formatting, purchase confirmation, and error presentation automatically. Use it as your default subscription paywall unless you need a fully custom design.

## SubscriptionOfferView (WWDC25)

A new merchandising view introduced at WWDC25 for presenting subscription offers.

```swift
SubscriptionOfferView(groupID: "premium")
```

Use it alongside or instead of `SubscriptionStoreView` when promoting offers.

## Transaction.updates Listener

Start a transaction listener at app launch to handle purchases that complete outside the normal flow -- family sharing, subscription renewals, offer code redemptions, and interrupted purchases.

```swift
func listenForTransactions() -> Task<Void, Error> {
    Task.detached {
        for await result in Transaction.updates {
            let transaction = try self.checkVerified(result)
            await self.updatePurchaseState(transaction)
            await transaction.finish()
        }
    }
}
```

Call this in your App's `init()` or in a `.task` modifier on your root view. Every transaction must be finished to prevent re-delivery.

## Subscription Status Checking

Check whether the user has an active subscription by querying the subscription group status.

```swift
func checkSubscriptionStatus() async {
    guard let statuses = try? await Product.SubscriptionInfo.status(for: "premium") else { return }
    for status in statuses {
        if case .verified(let renewalInfo) = status.renewalInfo,
           case .verified(let transaction) = status.transaction {
            if status.state == .subscribed || status.state == .inGracePeriod {
                // User has active subscription
            }
        }
    }
}
```

Check status at app launch and whenever the app returns to the foreground to catch changes that happened while the app was inactive.

## Offer Codes

As of 2025, offer codes are available for all product types -- consumables, non-consumables, and non-renewing subscriptions, not just auto-renewable subscriptions.

Present the offer code redemption sheet with:

```swift
.offerCodeRedemption(isPresented: $showOfferCode) { result in
    // Handle redemption result
}
```

## StoreKit Testing in Xcode

Create a `.storekit` configuration file in Xcode to test purchases without sandbox accounts. Configure products, subscriptions, and pricing directly in the file. Use the StoreKit transaction manager in the Debug menu to simulate renewals, refunds, and failed transactions.

This eliminates the need for App Store Connect configuration during early development.

## Rules

- Use StoreKit 2 for all new IAP code -- do not use original StoreKit
- Always verify transactions through `VerificationResult`
- Start `Transaction.updates` listener at app launch
- Use `SubscriptionStoreView` for quick, built-in subscription UI
- Always include a restore purchases option
- Test with a StoreKit configuration file in Xcode during development
- Finish every transaction to avoid re-delivery
- Check subscription status at launch and on foreground return
