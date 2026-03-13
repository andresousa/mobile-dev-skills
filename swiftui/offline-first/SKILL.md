---
name: offline-first
description: When implementing local persistence, iCloud sync, or choosing between storage options. Use when the user says "offline," "SwiftData," "CloudKit," "Core Data," "Keychain," "persistence," or "local storage."
metadata:
  version: 1.0.0
  platform: swiftui
---

# Offline First

Local storage is the source of truth. Write immediately, sync later. The user should never see a spinner for data that already exists on their device.

## SwiftData with CloudKit Sync

SwiftData provides automatic iCloud sync when you add the CloudKit capability. No additional sync code is needed -- the framework handles conflict resolution and background synchronization.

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

### CloudKit Requirements

CloudKit sync imposes constraints on your data model:

- All properties must be optional or have default values
- All relationships must be optional
- Unique constraints are not supported
- Only the private CloudKit database is supported (not public or shared)
- Enable the CloudKit capability and create an iCloud container in Xcode

```swift
@Model
class Item {
    var name: String = ""
    var detail: String?
    var createdAt: Date = Date.now
    var category: Category?  // Relationships must be optional for CloudKit

    init(name: String, detail: String? = nil) {
        self.name = name
        self.detail = detail
    }
}
```

### Querying in Views

Use `@Query` to fetch SwiftData models directly in views. It updates automatically when the underlying data changes.

```swift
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

## Core Data with NSPersistentCloudKitContainer

For existing apps already using Core Data, `NSPersistentCloudKitContainer` provides CloudKit sync without migrating to SwiftData. It has a more mature sync engine and supports features like shared databases that SwiftData does not yet offer.

Use this path for legacy codebases. For new projects, prefer SwiftData.

## @AppStorage and UserDefaults

For simple key-value settings like user preferences, feature flags, or onboarding state.

```swift
@AppStorage("hasCompletedOnboarding") var hasCompletedOnboarding = false
@AppStorage("selectedTheme") var selectedTheme: String = "system"
@AppStorage("lastSyncDate") var lastSyncDate: Double = 0
```

Not suitable for large data, collections, or anything structured. Limited to property list types (String, Int, Double, Bool, Data, URL).

## Keychain for Secrets

Use the Keychain for sensitive data: authentication tokens, passwords, API keys. Never store secrets in UserDefaults -- it is an unencrypted plist file.

```swift
import Security

func save(key: String, data: Data) -> Bool {
    let query: [String: Any] = [
        kSecClass as String: kSecClassGenericPassword,
        kSecAttrAccount as String: key,
        kSecValueData as String: data
    ]
    SecItemDelete(query as CFDictionary)
    return SecItemAdd(query as CFDictionary, nil) == errSecSuccess
}

func load(key: String) -> Data? {
    let query: [String: Any] = [
        kSecClass as String: kSecClassGenericPassword,
        kSecAttrAccount as String: key,
        kSecReturnData as String: true,
        kSecMatchLimit as String: kSecMatchLimitOne
    ]
    var result: AnyObject?
    SecItemCopyMatching(query as CFDictionary, &result)
    return result as? Data
}
```

Consider using a lightweight wrapper or library to reduce the boilerplate of the Security framework API.

## FileManager for Documents and Media

For binary files, images, exported documents, or cached data that does not fit a database model.

```swift
let documentsURL = FileManager.default.urls(for: .documentDirectory, in: .userDomainMask).first!
let fileURL = documentsURL.appendingPathComponent("data.json")

// Write
try data.write(to: fileURL)

// Read
let loaded = try Data(contentsOf: fileURL)
```

## Storage Decision Tree

| Data Type | Solution |
|-----------|----------|
| Simple settings and flags | `@AppStorage` / UserDefaults |
| Secrets and tokens | Keychain |
| Structured records | SwiftData or Core Data |
| Files, images, exports | FileManager |
| Cloud-synced structured data | SwiftData + CloudKit |

## Rules

- Local storage is the source of truth -- write immediately, sync later
- SwiftData + CloudKit for new apps that need iCloud sync
- All CloudKit-synced properties need defaults or be optional
- Use Keychain for sensitive data, never UserDefaults
- FileManager for binary and file data, not databases
- Test offline scenarios explicitly -- disable network in Simulator
- Use `@AppStorage` only for simple, small key-value preferences
