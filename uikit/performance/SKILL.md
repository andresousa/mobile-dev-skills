---
name: performance
description: When optimizing UIKit collection/table view scrolling, caching images, prefetching data, profiling with Instruments, or managing memory. Use when the user says "performance," "prepareForReuse," "NSCache," "prefetch," "Instruments," "memory leak," "[weak self]," "smooth scrolling," or "off-main-thread."
metadata:
  version: 1.0.0
  platform: uikit
  category: performance
---

# Performance

The goal is smooth 60fps scrolling with minimal memory overhead. Always profile with Instruments before optimizing -- do not guess at bottlenecks.

## Cell Reuse with prepareForReuse

Every reusable cell must reset its state in `prepareForReuse`. Stale images, cancelled tasks, and leftover text are the top causes of visual glitches during fast scrolling.

```swift
final class ItemCell: UICollectionViewCell {
    private let imageView = UIImageView()
    private let titleLabel = UILabel()
    private var imageTask: Task<Void, Never>?

    override func prepareForReuse() {
        super.prepareForReuse()
        imageView.image = nil           // Clear stale image
        imageTask?.cancel()             // Cancel in-flight download
        titleLabel.text = nil
    }

    func configure(with item: Item) {
        titleLabel.text = item.name
        imageTask = Task {
            let image = await ImageCache.shared.load(url: item.imageURL)
            guard !Task.isCancelled else { return }
            imageView.image = image
        }
    }
}
```

Always cancel async work in `prepareForReuse`. If a download completes after the cell is reused for a different item, you get the wrong image in the wrong row.

## NSCache Image Caching

Use `NSCache` for in-memory image caching. It automatically evicts entries under memory pressure, unlike a plain dictionary.

```swift
actor ImageCache {
    static let shared = ImageCache()

    private let cache = NSCache<NSString, UIImage>()
    private var inFlightRequests: [URL: Task<UIImage?, Never>] = [:]

    init() {
        cache.countLimit = 100          // Max 100 images
        cache.totalCostLimit = 50 * 1024 * 1024  // 50 MB
    }

    func load(url: URL) async -> UIImage? {
        let key = url.absoluteString as NSString

        // Check memory cache first
        if let cached = cache.object(forKey: key) {
            return cached
        }

        // Deduplicate in-flight requests for the same URL
        if let existing = inFlightRequests[url] {
            return await existing.value
        }

        let task = Task<UIImage?, Never> {
            guard let (data, _) = try? await URLSession.shared.data(from: url),
                  let image = UIImage(data: data) else { return nil }

            // Decode off main thread (iOS 15+)
            let prepared = await image.preparingForDisplay()
            if let prepared {
                cache.setObject(prepared, forKey: key,
                                cost: data.count)
            }
            return prepared
        }

        inFlightRequests[url] = task
        let result = await task.value
        inFlightRequests[url] = nil
        return result
    }

    func clearCache() {
        cache.removeAllObjects()
    }
}
```

Key details: the actor serializes access, `inFlightRequests` prevents duplicate downloads for the same URL, and `preparingForDisplay()` decodes the image off the main thread.

## Prefetching with UICollectionViewDataSourcePrefetching

Start loading images and data before cells scroll into view. Assign the `prefetchDataSource` on your collection view.

```swift
final class ItemListViewController: UIViewController {
    private var collectionView: UICollectionView!
    private var dataSource: UICollectionViewDiffableDataSource<Section, Item>!

    override func viewDidLoad() {
        super.viewDidLoad()
        collectionView.prefetchDataSource = self
    }
}

extension ItemListViewController: UICollectionViewDataSourcePrefetching {
    func collectionView(_ collectionView: UICollectionView,
                        prefetchItemsAt indexPaths: [IndexPath]) {
        for indexPath in indexPaths {
            guard let item = dataSource.itemIdentifier(for: indexPath) else { continue }
            // Warm the cache -- result is stored for when the cell appears
            Task { await ImageCache.shared.load(url: item.imageURL) }
        }
    }

    func collectionView(_ collectionView: UICollectionView,
                        cancelPrefetchingForItemsAt indexPaths: [IndexPath]) {
        // Optionally cancel prefetch tasks when scroll direction reverses
    }
}
```

Prefetching works for both `UICollectionView` and `UITableView`. It fires for rows that are about to become visible based on scroll velocity.

## Off-Main-Thread Image Decoding

UIImage is lazily decoded on first render by default, which blocks the main thread and causes scroll jank. Force decoding off-main using `preparingForDisplay()` (iOS 15+).

```swift
// Decode off main thread before assigning to imageView
Task.detached {
    guard let data = try? Data(contentsOf: localFileURL) else { return }
    let image = UIImage(data: data)
    let prepared = await image?.preparingForDisplay()

    await MainActor.run {
        self.imageView.image = prepared
    }
}

// For thumbnails, use preparingThumbnail(of:)
Task.detached {
    let thumbnail = await originalImage.preparingThumbnail(
        of: CGSize(width: 80, height: 80)
    )
    await MainActor.run {
        self.thumbnailView.image = thumbnail
    }
}
```

Never decode large images synchronously on the main thread. A 12MP photo can block the main thread for 50-100ms.

## Instruments Profiling

Use Instruments to find real bottlenecks. Do not optimize based on assumptions.

```
# Time Profiler -- find main thread hotspots
Product > Profile > Time Profiler
- Filter to Main Thread only
- Look for functions > 16ms (one frame at 60fps)
- Sort by "Self Weight" to find leaf functions doing the most work

# Core Animation -- detect dropped frames
Product > Profile > Core Animation
- Watch "Frames Per Second" graph
- Enable "Color Blended Layers" to find overdraw
- Enable "Color Offscreen-Rendered" to find expensive layer effects

# Allocations -- track memory growth
Product > Profile > Allocations
- Filter by your app's module name
- Look for "Persistent Bytes" growing without bound
- Mark generations to find leaks across interactions

# Leaks -- detect retain cycles
Product > Profile > Leaks
- Leaks appear as red bubbles on the timeline
- Inspect the backtrace to find the retain cycle source
```

## Memory Management and [weak self]

Retain cycles are the most common memory leak in UIKit. Use `[weak self]` in closures that are stored or have delayed execution.

```swift
// CORRECT: weak self in stored closure
viewModel.$items
    .receive(on: DispatchQueue.main)
    .sink { [weak self] items in
        self?.applySnapshot(with: items)
    }
    .store(in: &cancellables)

// CORRECT: weak self in escaping closure
networkService.fetchData { [weak self] result in
    guard let self else { return }
    self.handleResult(result)
}

// CORRECT: weak self + weak coordinator to avoid child coordinator retain cycle
authCoordinator.onFinish = { [weak self, weak authCoordinator] in
    guard let authCoordinator else { return }
    self?.removeChild(authCoordinator)
}

// OK: No weak self needed in non-escaping closures
UIView.animate(withDuration: 0.3) {
    self.view.alpha = 1.0  // Non-escaping, no retain cycle risk
}
```

Use `guard let self else { return }` after `[weak self]` to unwrap once and avoid repeated optional chaining.

## Batch Snapshot Updates

When applying DiffableDataSource snapshots, batch related changes into a single snapshot application to avoid multiple layout passes.

```swift
// WRONG: Multiple separate snapshot applications
func updateData(featured: [Item], grid: [Item]) {
    var snapshot1 = Snapshot()
    snapshot1.appendSections([.featured])
    snapshot1.appendItems(featured, toSection: .featured)
    dataSource.apply(snapshot1)  // Layout pass 1

    var snapshot2 = Snapshot()
    snapshot2.appendSections([.grid])
    snapshot2.appendItems(grid, toSection: .grid)
    dataSource.apply(snapshot2)  // Layout pass 2
}

// CORRECT: Single snapshot with all changes
func updateData(featured: [Item], grid: [Item]) {
    var snapshot = Snapshot()
    snapshot.appendSections([.featured, .grid])
    snapshot.appendItems(featured, toSection: .featured)
    snapshot.appendItems(grid, toSection: .grid)
    dataSource.apply(snapshot, animatingDifferences: true)  // One layout pass
}
```

## Rules

- DO reset all visual state in `prepareForReuse` -- images, text, background color, progress bars
- DO cancel in-flight tasks in `prepareForReuse` to prevent stale data appearing in reused cells
- DO use `NSCache` (not `Dictionary`) for image caching -- it auto-evicts under memory pressure
- DO use `preparingForDisplay()` to decode images off the main thread before assigning to `UIImageView`
- DO set `prefetchDataSource` on collection views that load remote images
- DO use `[weak self]` in all stored closures, Combine sinks, and escaping closures
- DO use `guard let self else { return }` after `[weak self]` for clean unwrapping
- DO profile with Instruments Time Profiler before optimizing -- measure, do not guess
- DON'T store images in a plain `Dictionary` -- it has no eviction policy and causes memory pressure crashes
- DON'T decode large images on the main thread -- use `Task.detached` + `preparingForDisplay()`
- DON'T apply multiple DiffableDataSource snapshots in rapid succession -- batch into one snapshot
- DON'T use `[weak self]` in `UIView.animate` blocks -- they are non-escaping and do not cause retain cycles
- DON'T ignore `cancelPrefetchingForItemsAt` -- cancel prefetch work when the user reverses scroll direction
- DON'T use `DispatchQueue.main.async` when `await MainActor.run` is available (Swift concurrency is preferred)
