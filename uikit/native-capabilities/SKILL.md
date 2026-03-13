---
name: native-capabilities
description: When building collection view layouts, configuring data sources, adding context menus, photo pickers, camera access, or location services. Use when the user says "CompositionalLayout," "DiffableDataSource," "UICollectionView," "UIMenu," "context menu," "PHPicker," "photo picker," "AVFoundation," "camera," "CoreLocation," or "cell registration."
metadata:
  version: 1.0.0
  platform: uikit
  category: native-capabilities
---

# Native Capabilities

CompositionalLayout, DiffableDataSource, context menus, photo picker, camera, and location for UIKit apps.

## UICollectionViewCompositionalLayout

### Multi-Section Layout (Featured + Grid)

```swift
func createLayout() -> UICollectionViewCompositionalLayout {
    return UICollectionViewCompositionalLayout { sectionIndex, environment in
        switch sectionIndex {
        case 0:
            return Self.createFeaturedSection()
        default:
            return Self.createGridSection()
        }
    }
}

// Featured: horizontal scroll, paging
static func createFeaturedSection() -> NSCollectionLayoutSection {
    let itemSize = NSCollectionLayoutSize(
        widthDimension: .fractionalWidth(1.0),
        heightDimension: .fractionalHeight(1.0)
    )
    let item = NSCollectionLayoutItem(layoutSize: itemSize)
    item.contentInsets = NSDirectionalEdgeInsets(top: 0, leading: 8, bottom: 0, trailing: 8)

    let groupSize = NSCollectionLayoutSize(
        widthDimension: .fractionalWidth(0.85),
        heightDimension: .absolute(200)
    )
    let group = NSCollectionLayoutGroup.horizontal(layoutSize: groupSize, subitems: [item])

    let section = NSCollectionLayoutSection(group: group)
    section.orthogonalScrollingBehavior = .groupPagingCentered
    section.contentInsets = NSDirectionalEdgeInsets(top: 16, leading: 0, bottom: 16, trailing: 0)

    // Section header
    let headerSize = NSCollectionLayoutSize(
        widthDimension: .fractionalWidth(1.0),
        heightDimension: .estimated(44)
    )
    let header = NSCollectionLayoutBoundarySupplementaryItem(
        layoutSize: headerSize,
        elementKind: UICollectionView.elementKindSectionHeader,
        alignment: .top
    )
    section.boundarySupplementaryItems = [header]

    return section
}

// Grid: 2 columns
static func createGridSection() -> NSCollectionLayoutSection {
    let itemSize = NSCollectionLayoutSize(
        widthDimension: .fractionalWidth(0.5),
        heightDimension: .estimated(200)
    )
    let item = NSCollectionLayoutItem(layoutSize: itemSize)
    item.contentInsets = NSDirectionalEdgeInsets(top: 4, leading: 4, bottom: 4, trailing: 4)

    let groupSize = NSCollectionLayoutSize(
        widthDimension: .fractionalWidth(1.0),
        heightDimension: .estimated(200)
    )
    let group = NSCollectionLayoutGroup.horizontal(layoutSize: groupSize, subitems: [item, item])

    let section = NSCollectionLayoutSection(group: group)
    section.contentInsets = NSDirectionalEdgeInsets(top: 8, leading: 8, bottom: 8, trailing: 8)
    return section
}
```

## DiffableDataSource with Cell Registration

```swift
// Section and item types must be Hashable
enum Section: Hashable {
    case featured
    case grid
}

// Type aliases for readability
typealias DataSource = UICollectionViewDiffableDataSource<Section, Item>
typealias Snapshot = NSDiffableDataSourceSnapshot<Section, Item>

// Configure with cell registration (iOS 14+) -- no register/dequeue boilerplate
private func configureDataSource() {
    let cellRegistration = UICollectionView.CellRegistration<ItemCell, Item> { cell, indexPath, item in
        cell.configure(with: item)
    }

    dataSource = DataSource(collectionView: collectionView) { collectionView, indexPath, item in
        collectionView.dequeueConfiguredReusableCell(using: cellRegistration, for: indexPath, item: item)
    }

    // Header registration
    let headerRegistration = UICollectionView.SupplementaryRegistration<SectionHeaderView>(
        elementKind: UICollectionView.elementKindSectionHeader
    ) { [weak self] headerView, _, indexPath in
        let section = self?.dataSource.snapshot().sectionIdentifiers[indexPath.section]
        headerView.configure(title: section?.title ?? "")
    }

    dataSource.supplementaryViewProvider = { collectionView, kind, indexPath in
        collectionView.dequeueConfiguredReusableSupplementary(using: headerRegistration, for: indexPath)
    }
}

// Apply snapshot -- always animate for smooth updates
private func applySnapshot() {
    var snapshot = Snapshot()
    snapshot.appendSections([.featured, .grid])
    snapshot.appendItems(viewModel.featuredItems, toSection: .featured)
    snapshot.appendItems(viewModel.gridItems, toSection: .grid)
    dataSource.apply(snapshot, animatingDifferences: true)
}
```

### Cell with prepareForReuse

```swift
final class ItemCell: UICollectionViewCell {
    private let imageView = UIImageView()
    private let titleLabel = UILabel()
    private var imageTask: Task<Void, Never>?

    override func prepareForReuse() {
        super.prepareForReuse()
        imageView.image = nil
        imageTask?.cancel()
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

## UIMenu and UIAction (Context Menus)

### Bar Button with Pull-Down Menu

```swift
let sortButton = UIBarButtonItem(title: "Sort", menu: UIMenu(children: [
    UIAction(title: "Name", image: UIImage(systemName: "textformat")) { [weak self] _ in
        self?.viewModel.sort(by: .name)
    },
    UIAction(title: "Date", image: UIImage(systemName: "calendar")) { [weak self] _ in
        self?.viewModel.sort(by: .date)
    },
    UIAction(title: "Delete All", image: UIImage(systemName: "trash"),
             attributes: .destructive) { [weak self] _ in
        self?.viewModel.deleteAll()
    },
]))
navigationItem.rightBarButtonItem = sortButton
```

### Context Menu on Collection View Cell

```swift
func collectionView(_ collectionView: UICollectionView,
                    contextMenuConfigurationForItemAt indexPath: IndexPath,
                    point: CGPoint) -> UIContextMenuConfiguration? {
    guard let item = dataSource.itemIdentifier(for: indexPath) else { return nil }

    return UIContextMenuConfiguration(identifier: nil, previewProvider: nil) { _ in
        UIMenu(children: [
            UIAction(title: "Share", image: UIImage(systemName: "square.and.arrow.up")) { [weak self] _ in
                self?.shareItem(item)
            },
            UIAction(title: "Favorite", image: UIImage(systemName: "heart")) { [weak self] _ in
                self?.viewModel.toggleFavorite(item)
            },
            UIAction(title: "Delete", image: UIImage(systemName: "trash"),
                     attributes: .destructive) { [weak self] _ in
                self?.viewModel.delete(item)
            },
        ])
    }
}
```

## PHPickerViewController (Photo Picker)

No permissions prompt required -- PHPicker runs out-of-process.

```swift
import PhotosUI

func showPhotoPicker() {
    var config = PHPickerConfiguration(photoLibrary: .shared())
    config.selectionLimit = 5
    config.filter = .images
    config.preferredAssetRepresentationMode = .current

    let picker = PHPickerViewController(configuration: config)
    picker.delegate = self
    present(picker, animated: true)
}

extension HomeViewController: PHPickerViewControllerDelegate {
    func picker(_ picker: PHPickerViewController,
                didFinishPicking results: [PHPickerResult]) {
        picker.dismiss(animated: true)

        for result in results {
            result.itemProvider.loadObject(ofClass: UIImage.self) { [weak self] object, error in
                guard let image = object as? UIImage else { return }
                DispatchQueue.main.async {
                    self?.handleSelectedImage(image)
                }
            }
        }
    }
}
```

## AVFoundation Camera (Basic Capture)

```swift
import AVFoundation

final class CameraManager: NSObject {
    let session = AVCaptureSession()
    private let output = AVCapturePhotoOutput()
    private var completion: ((UIImage?) -> Void)?

    func setup() {
        session.beginConfiguration()
        session.sessionPreset = .photo

        guard let device = AVCaptureDevice.default(.builtInWideAngleCamera,
                                                    for: .video, position: .back),
              let input = try? AVCaptureDeviceInput(device: device) else { return }

        if session.canAddInput(input) { session.addInput(input) }
        if session.canAddOutput(output) { session.addOutput(output) }

        session.commitConfiguration()
    }

    func capturePhoto(completion: @escaping (UIImage?) -> Void) {
        self.completion = completion
        let settings = AVCapturePhotoSettings()
        output.capturePhoto(with: settings, delegate: self)
    }
}

extension CameraManager: AVCapturePhotoCaptureDelegate {
    func photoOutput(_ output: AVCapturePhotoOutput,
                     didFinishProcessingPhoto photo: AVCapturePhoto, error: Error?) {
        guard let data = photo.fileDataRepresentation(),
              let image = UIImage(data: data) else {
            completion?(nil)
            return
        }
        completion?(image)
    }
}
```

## CoreLocation

```swift
import CoreLocation

final class LocationManager: NSObject, CLLocationManagerDelegate {
    private let manager = CLLocationManager()
    var onLocation: ((CLLocation) -> Void)?

    func requestLocation() {
        manager.delegate = self
        manager.desiredAccuracy = kCLLocationAccuracyBest
        manager.requestWhenInUseAuthorization()
    }

    func locationManagerDidChangeAuthorization(_ manager: CLLocationManager) {
        if manager.authorizationStatus == .authorizedWhenInUse {
            manager.requestLocation()
        }
    }

    func locationManager(_ manager: CLLocationManager,
                         didUpdateLocations locations: [CLLocation]) {
        guard let location = locations.last else { return }
        onLocation?(location)
    }

    func locationManager(_ manager: CLLocationManager, didFailWithError error: Error) {
        print("Location error: \(error.localizedDescription)")
    }
}
```

## Rules

- DO use `CellRegistration` and `SupplementaryRegistration` (iOS 14+) instead of `register`/`dequeueReusableCell`
- DO make DiffableDataSource item types `Hashable` -- hash by unique ID, not mutable properties
- DO call `prepareForReuse` to cancel async tasks and clear stale content in cells
- DO use `PHPickerViewController` instead of `UIImagePickerController` -- it requires no permissions
- DO check `AVCaptureDevice.authorizationStatus` before accessing the camera
- DO use `[weak self]` in UIAction closures to avoid retaining the ViewController
- DON'T use `UICollectionViewFlowLayout` for new code -- CompositionalLayout handles all cases
- DON'T call `reloadData()` with DiffableDataSource -- always apply snapshots
- DON'T force-unwrap `dataSource.itemIdentifier(for:)` -- the index path may be stale
- DON'T start AVCaptureSession on the main thread -- use a background `DispatchQueue`
- DON'T request `requestAlwaysAuthorization` for location unless the app genuinely needs background location
