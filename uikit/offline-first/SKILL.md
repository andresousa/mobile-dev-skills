---
name: offline-first
description: When setting up Core Data persistence, integrating NSFetchedResultsController with DiffableDataSource, storing secrets in Keychain, configuring URLCache, or choosing between storage options. Use when the user says "offline," "Core Data," "NSPersistentContainer," "Keychain," "UserDefaults," "cache," "persistence," "NSFetchedResultsController," or "storage."
metadata:
  version: 1.0.0
  platform: uikit
  category: offline-first
---

# Offline First

Offline-first means the app always has data to display, even without network. Core Data is the primary local store for structured data, Keychain for secrets, UserDefaults for small preferences, and URLCache for HTTP responses.

## NSPersistentContainer (Core Data) Setup

Set up the Core Data stack as a singleton service. Enable lightweight migration so schema changes do not crash the app.

```swift
import CoreData
import OSLog

final class PersistenceService {
    static let shared = PersistenceService()

    lazy var container: NSPersistentContainer = {
        let container = NSPersistentContainer(name: "MyApp")

        // Enable lightweight migration
        let description = container.persistentStoreDescriptions.first
        description?.shouldMigrateStoreAutomatically = true
        description?.shouldInferMappingModelAutomatically = true

        container.loadPersistentStores { storeDescription, error in
            if let error {
                Logger.persistence.fault("Core Data failed to load: \(error)")
                // In production, degrade gracefully instead of crashing
            }
        }

        // Background saves automatically merge into viewContext
        container.viewContext.automaticallyMergesChangesFromParent = true
        container.viewContext.mergePolicy = NSMergeByPropertyObjectTrumpMergePolicy
        return container
    }()

    var viewContext: NSManagedObjectContext {
        container.viewContext
    }

    func newBackgroundContext() -> NSManagedObjectContext {
        let context = container.newBackgroundContext()
        context.mergePolicy = NSMergeByPropertyObjectTrumpMergePolicy
        return context
    }

    func save() {
        let context = viewContext
        guard context.hasChanges else { return }
        do {
            try context.save()
        } catch {
            Logger.persistence.error("Save failed: \(error)")
        }
    }

    /// Perform writes on a background context to avoid blocking UI
    func performBackgroundTask(_ block: @escaping (NSManagedObjectContext) -> Void) {
        container.performBackgroundTask { context in
            context.mergePolicy = NSMergeByPropertyObjectTrumpMergePolicy
            block(context)
            guard context.hasChanges else { return }
            do {
                try context.save()
            } catch {
                Logger.persistence.error("Background save failed: \(error)")
            }
        }
    }
}
```

Use `NSMergeByPropertyObjectTrumpMergePolicy` so in-memory changes win over stale store data during conflicts. Always write on a background context to keep the UI responsive.

## NSFetchedResultsController + DiffableDataSource

`NSFetchedResultsController` watches Core Data for changes and feeds them directly into a `DiffableDataSource` snapshot. This gives you automatic, animated UI updates when data changes.

```swift
final class ItemListViewController: UIViewController {
    private var collectionView: UICollectionView!
    private var dataSource: UICollectionViewDiffableDataSource<String, NSManagedObjectID>!
    private var fetchedResultsController: NSFetchedResultsController<ItemEntity>!

    override func viewDidLoad() {
        super.viewDidLoad()
        setupCollectionView()
        configureDataSource()
        configureFRC()
    }

    private func configureDataSource() {
        let cellRegistration = UICollectionView.CellRegistration<UICollectionViewListCell, NSManagedObjectID> {
            [weak self] cell, indexPath, objectID in
            guard let item = self?.fetchedResultsController.managedObjectContext
                .object(with: objectID) as? ItemEntity else { return }

            var content = cell.defaultContentConfiguration()
            content.text = item.name
            content.secondaryText = item.subtitle
            content.image = UIImage(systemName: item.iconName ?? "doc")
            cell.contentConfiguration = content
        }

        dataSource = UICollectionViewDiffableDataSource(collectionView: collectionView) {
            collectionView, indexPath, objectID in
            collectionView.dequeueConfiguredReusableCell(
                using: cellRegistration, for: indexPath, item: objectID)
        }
    }

    private func configureFRC() {
        let request: NSFetchRequest<ItemEntity> = ItemEntity.fetchRequest()
        request.sortDescriptors = [
            NSSortDescriptor(keyPath: \ItemEntity.createdAt, ascending: false)
        ]
        request.fetchBatchSize = 20

        fetchedResultsController = NSFetchedResultsController(
            fetchRequest: request,
            managedObjectContext: PersistenceService.shared.viewContext,
            sectionNameKeyPath: nil,
            cacheName: nil
        )
        fetchedResultsController.delegate = self

        do {
            try fetchedResultsController.performFetch()
        } catch {
            Logger.persistence.error("FRC fetch failed: \(error)")
        }
    }
}

extension ItemListViewController: NSFetchedResultsControllerDelegate {
    func controller(_ controller: NSFetchedResultsController<any NSFetchRequestResult>,
                    didChangeContentWith snapshot: NSDiffableDataSourceSnapshotReference) {
        let snapshot = snapshot as NSDiffableDataSourceSnapshot<String, NSManagedObjectID>
        dataSource.apply(snapshot, animatingDifferences: true)
    }
}
```

Set `fetchBatchSize` to roughly the number of visible rows. This prevents Core Data from faulting all objects at once.

## Sync Pattern: Network + Core Data

Fetch from network, save to Core Data, and let `NSFetchedResultsController` update the UI. The UI always reads from Core Data, never directly from the network response.

```swift
final class ItemSyncService {
    private let networkService: NetworkService
    private let persistence: PersistenceService

    init(networkService: NetworkService, persistence: PersistenceService = .shared) {
        self.networkService = networkService
        self.persistence = persistence
    }

    func sync() async {
        let result = await networkService.fetchItems()

        switch result {
        case .success(let remoteItems):
            persistence.performBackgroundTask { context in
                // Upsert: update existing, insert new
                for dto in remoteItems {
                    let request: NSFetchRequest<ItemEntity> = ItemEntity.fetchRequest()
                    request.predicate = NSPredicate(format: "id == %@", dto.id)

                    let existing = try? context.fetch(request).first
                    let entity = existing ?? ItemEntity(context: context)
                    entity.id = dto.id
                    entity.name = dto.name
                    entity.updatedAt = dto.updatedAt
                }
            }
        case .failure(let error):
            Logger.network.error("Sync failed: \(error.localizedDescription)")
            // UI still shows cached data from Core Data
        }
    }
}
```

## Keychain Wrapper for Secure Storage

Use the Keychain for tokens, passwords, and API keys. Never store secrets in UserDefaults.

```swift
import Security

enum KeychainError: Error {
    case saveFailed(OSStatus)
    case readFailed
    case deleteFailed(OSStatus)
}

struct KeychainService {
    static func save(key: String, data: Data) throws {
        let query: [String: Any] = [
            kSecClass as String: kSecClassGenericPassword,
            kSecAttrAccount as String: key,
            kSecValueData as String: data,
            kSecAttrAccessible as String: kSecAttrAccessibleAfterFirstUnlock,
        ]
        // Delete existing before saving (SecItemAdd fails on duplicate)
        SecItemDelete(query as CFDictionary)
        let status = SecItemAdd(query as CFDictionary, nil)
        guard status == errSecSuccess else {
            throw KeychainError.saveFailed(status)
        }
    }

    static func load(key: String) throws -> Data {
        let query: [String: Any] = [
            kSecClass as String: kSecClassGenericPassword,
            kSecAttrAccount as String: key,
            kSecReturnData as String: true,
            kSecMatchLimit as String: kSecMatchLimitOne,
        ]
        var result: AnyObject?
        let status = SecItemCopyMatching(query as CFDictionary, &result)
        guard status == errSecSuccess, let data = result as? Data else {
            throw KeychainError.readFailed
        }
        return data
    }

    static func delete(key: String) throws {
        let query: [String: Any] = [
            kSecClass as String: kSecClassGenericPassword,
            kSecAttrAccount as String: key,
        ]
        let status = SecItemDelete(query as CFDictionary)
        guard status == errSecSuccess || status == errSecItemNotFound else {
            throw KeychainError.deleteFailed(status)
        }
    }

    // Convenience for string values
    static func saveString(_ value: String, forKey key: String) throws {
        guard let data = value.data(using: .utf8) else { return }
        try save(key: key, data: data)
    }

    static func loadString(forKey key: String) throws -> String {
        let data = try load(key: key)
        guard let string = String(data: data, encoding: .utf8) else {
            throw KeychainError.readFailed
        }
        return string
    }
}
```

Use `kSecAttrAccessibleAfterFirstUnlock` so the Keychain is accessible in the background after the device is unlocked once. This is required for background fetch and push notification handling.

## URLCache Configuration

Configure `URLCache` for automatic HTTP response caching. This works with standard `URLSession` and respects `Cache-Control` headers.

```swift
// Configure in AppDelegate or SceneDelegate at launch
func configureURLCache() {
    let cache = URLCache(
        memoryCapacity: 20 * 1024 * 1024,   // 20 MB memory
        diskCapacity: 100 * 1024 * 1024,     // 100 MB disk
        directory: nil                        // Default cache directory
    )
    URLCache.shared = cache
}

// For custom cache policies per request:
var request = URLRequest(url: apiURL)
request.cachePolicy = .returnCacheDataElseLoad  // Offline-friendly
```

## Storage Decision Guide

| Storage | Best For | Capacity | Survives App Delete | Encrypted |
|---------|----------|----------|---------------------|-----------|
| **UserDefaults** | Flags, preferences, small settings | < 1 MB | No | No |
| **Keychain** | Tokens, passwords, API keys | Small | Yes | Yes |
| **FileManager** | Documents, images, exports | Large | No | No |
| **Core Data** | Structured data, offline cache, relationships | Large | No | No |
| **URLCache** | HTTP response caching | Configurable | No | No |

```swift
// UserDefaults -- simple key-value preferences
UserDefaults.standard.set(true, forKey: "hasCompletedOnboarding")
let isDark = UserDefaults.standard.bool(forKey: "prefersDarkMode")

// NEVER store these in UserDefaults:
// - Auth tokens (use Keychain)
// - Large data blobs (use FileManager or Core Data)
// - User passwords (use Keychain)
```

## Rules

- DO use Core Data for structured offline data and `NSFetchedResultsController` to drive the UI
- DO write to Core Data on a background context via `performBackgroundTask` to avoid blocking the UI
- DO set `fetchBatchSize` on fetch requests to limit memory usage with large datasets
- DO set `automaticallyMergesChangesFromParent = true` on the view context
- DO use Keychain for any secret (tokens, passwords, API keys) -- never UserDefaults
- DO use `kSecAttrAccessibleAfterFirstUnlock` for Keychain items needed in background
- DO configure `URLCache` with appropriate memory and disk limits at app launch
- DO use the sync pattern: fetch from network, save to Core Data, UI reads from Core Data only
- DON'T call `fatalError` when Core Data fails to load -- degrade gracefully in production
- DON'T read/write Core Data on the main thread for bulk operations -- use background contexts
- DON'T store tokens or passwords in UserDefaults -- it is a plaintext plist file
- DON'T skip `SecItemDelete` before `SecItemAdd` -- adding a duplicate key fails silently
- DON'T use `cacheName` in NSFetchedResultsController unless you have a stable, unchanging predicate
- DON'T forget to set `mergePolicy` on background contexts -- default policy throws on conflicts
