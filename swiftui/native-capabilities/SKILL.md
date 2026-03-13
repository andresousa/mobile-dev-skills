---
name: native-capabilities
description: When integrating platform features like purchases, widgets, Siri, Live Activities, or health data. Use when the user says "StoreKit," "WidgetKit," "App Intents," "Live Activities," "Dynamic Island," "HealthKit," "CoreML," or "native capability."
metadata:
  version: 1.0.0
  platform: swiftui
---

# Native Capabilities

Platform integrations available to SwiftUI apps on iOS 17+.

## StoreKit 2 (In-App Purchases)

StoreKit 2 is fully async/await based. Fetch products, handle purchases, and verify transactions without receipt validation boilerplate.

```swift
// Fetch products
let products = try await Product.products(for: ["com.app.premium"])

// Purchase
let result = try await product.purchase()
switch result {
case .success(let verification):
    let transaction = try checkVerified(verification)
    await transaction.finish()
case .userCancelled: break
case .pending: break
@unknown default: break
}

// Listen for transactions (start at app launch)
Task {
    for await result in Transaction.updates {
        let transaction = try checkVerified(result)
        await transaction.finish()
    }
}
```

## SubscriptionStoreView (iOS 17+)

A single SwiftUI view that renders the full subscription purchase UI, including plan picker and restore button.

```swift
SubscriptionStoreView(groupID: "premium_group")
    .subscriptionStoreControlStyle(.prominentPicker)
    .storeButton(.visible, for: .restorePurchases)
```

## WidgetKit

Widgets display glanceable content on the Home Screen. They use a timeline provider to supply entries at scheduled intervals.

```swift
struct MyWidget: Widget {
    var body: some WidgetConfiguration {
        StaticConfiguration(kind: "MyWidget", provider: Provider()) { entry in
            MyWidgetView(entry: entry)
                .containerBackground(.fill.tertiary, for: .widget)
        }
        .configurationDisplayName("My Widget")
        .supportedFamilies([.systemSmall, .systemMedium])
    }
}
```

## App Intents (Siri / Shortcuts / Spotlight)

App Intents expose actions to Siri, Shortcuts, and Spotlight with a pure Swift API. No Intent Definition files needed.

```swift
struct OpenItemIntent: AppIntent {
    static var title: LocalizedStringResource = "Open Item"
    static var description = IntentDescription("Opens a specific item")

    @Parameter(title: "Item")
    var item: ItemEntity

    func perform() async throws -> some IntentResult {
        // Navigate to item
        return .result()
    }
}
```

## Live Activities / Dynamic Island

Live Activities show real-time updates on the Lock Screen and Dynamic Island. Define an `ActivityAttributes` struct and start/update activities from your app.

```swift
struct DeliveryAttributes: ActivityAttributes {
    public struct ContentState: Codable, Hashable {
        var status: String
        var estimatedArrival: Date
    }
    var orderNumber: String
}

// Start activity
let attributes = DeliveryAttributes(orderNumber: "123")
let state = DeliveryAttributes.ContentState(
    status: "On the way",
    estimatedArrival: .now.addingTimeInterval(1800)
)
let activity = try Activity.request(
    attributes: attributes,
    content: .init(state: state, staleDate: nil)
)

// Update
await activity.update(ActivityContent(state: newState, staleDate: nil))
```

## HealthKit

Request authorization and query health data. Always request the minimum set of data types you need.

```swift
let healthStore = HKHealthStore()
let types: Set<HKSampleType> = [HKQuantityType(.stepCount)]
try await healthStore.requestAuthorization(toShare: [], read: types)

let query = HKStatisticsQuery(
    quantityType: HKQuantityType(.stepCount),
    quantitySamplePredicate: predicate
) { _, result, _ in
    let steps = result?.sumQuantity()?.doubleValue(for: .count())
}
healthStore.execute(query)
```

## CoreML

Load a compiled `.mlmodelc` bundle and run predictions. Xcode auto-generates a Swift class from your `.mlmodel` file.

```swift
let model = try MyClassifier(configuration: MLModelConfiguration())
let prediction = try model.prediction(input: MyClassifierInput(image: pixelBuffer))
```

## ShareExtension

Add a Share Extension target in Xcode. Use `NSExtensionContext` to receive shared items. Build the extension UI with SwiftUI by wrapping in a `UIHostingController`.

## Rules

- Start `Transaction.updates` listener at app launch to catch pending or renewed transactions.
- Use `SubscriptionStoreView` for subscription UI unless you need a fully custom design.
- Widgets are read-only SwiftUI views with no interactivity beyond deep links and App Intents.
- App Intents replace SiriKit intents for new integrations.
- Always provide a usage description in Info.plist for HealthKit, camera, location, and other protected resources.
- Test StoreKit flows using the StoreKit Configuration file in Xcode (no App Store Connect setup needed during development).
