---
name: accessibility
description: When implementing VoiceOver support, Dynamic Type, accessibility actions, or motion/contrast accommodations. Use when the user says "accessibility," "VoiceOver," "Dynamic Type," "UIFontMetrics," "accessibilityLabel," "accessibilityElements," "reduce motion," "high contrast," "a11y," or "screen reader."
metadata:
  version: 1.0.0
  platform: uikit
  category: accessibility
---

# Accessibility

Accessibility is not optional. VoiceOver users, users with low vision, and users with motor impairments need your app to work correctly. UIKit provides strong built-in support -- most of the work is labeling elements correctly and using system APIs.

## VoiceOver Labels, Hints, and Traits

Every interactive element needs an `accessibilityLabel`. Hints describe what happens when the element is activated. Traits tell VoiceOver the element's type.

```swift
// Basic labeling
let likeButton = UIButton()
likeButton.accessibilityLabel = NSLocalizedString(
    "a11y.like", comment: "Like this item")
likeButton.accessibilityHint = NSLocalizedString(
    "a11y.like.hint", comment: "Double tap to add to favorites")

// Traits describe the element type
likeButton.accessibilityTraits = .button

// Image that conveys meaning
let statusIcon = UIImageView(image: UIImage(systemName: "checkmark.circle.fill"))
statusIcon.isAccessibilityElement = true
statusIcon.accessibilityLabel = NSLocalizedString(
    "a11y.status.complete", comment: "Completed")
statusIcon.accessibilityTraits = .image

// Decorative image -- hide from VoiceOver
let backgroundImage = UIImageView(image: UIImage(named: "pattern"))
backgroundImage.isAccessibilityElement = false

// Dynamic label based on state
func updateLikeButton(isLiked: Bool) {
    if isLiked {
        likeButton.accessibilityLabel = NSLocalizedString(
            "a11y.unlike", comment: "Remove from favorites")
        likeButton.accessibilityTraits = [.button, .selected]
    } else {
        likeButton.accessibilityLabel = NSLocalizedString(
            "a11y.like", comment: "Add to favorites")
        likeButton.accessibilityTraits = .button
    }
}
```

Labels should be concise and describe what the element is, not how to interact with it. Hints describe the action. VoiceOver reads: "Like this item, button. Double tap to add to favorites."

## Dynamic Type with UIFontMetrics

Support Dynamic Type so text scales with the user's preferred text size. Use `preferredFont(forTextStyle:)` for system fonts and `UIFontMetrics` for custom fonts.

```swift
// System font with Dynamic Type (preferred)
let titleLabel = UILabel()
titleLabel.font = .preferredFont(forTextStyle: .headline)
titleLabel.adjustsFontForContentSizeCategory = true  // Auto-update on change

let bodyLabel = UILabel()
bodyLabel.font = .preferredFont(forTextStyle: .body)
bodyLabel.adjustsFontForContentSizeCategory = true
bodyLabel.numberOfLines = 0  // Allow wrapping at large sizes

// Custom font with Dynamic Type scaling
let customLabel = UILabel()
customLabel.font = UIFontMetrics(forTextStyle: .body).scaledFont(
    for: UIFont(name: "Avenir-Medium", size: 16)!
)
customLabel.adjustsFontForContentSizeCategory = true

// Scaled value for spacing and sizing
let metrics = UIFontMetrics(forTextStyle: .body)
let scaledPadding = metrics.scaledValue(for: 16)
let scaledIconSize = metrics.scaledValue(for: 24)
```

Always set `adjustsFontForContentSizeCategory = true` so the label updates live when the user changes text size in Settings without restarting the app.

## Scaling Constraints for Dynamic Type

Layout must adapt when text scales to Accessibility sizes (AX1 through AX5). Stack views that are horizontal at normal sizes should become vertical at large sizes.

```swift
final class ProfileHeaderView: UIView {
    private let avatarView = UIImageView()
    private let nameLabel = UILabel()
    private let stackView = UIStackView()

    private func setupLayout() {
        stackView.axis = .horizontal
        stackView.alignment = .center
        stackView.spacing = 12

        // Switch to vertical layout at Accessibility sizes
        registerForTraitChanges([UITraitPreferredContentSizeCategory.self]) {
            (self: Self, _) in
            let isAccessibilityCategory = self.traitCollection
                .preferredContentSizeCategory.isAccessibilityCategory
            self.stackView.axis = isAccessibilityCategory ? .vertical : .horizontal
            self.stackView.alignment = isAccessibilityCategory ? .leading : .center
        }
    }
}
```

## Accessibility Elements Grouping

Group related elements so VoiceOver reads them as a single unit instead of individual pieces.

```swift
final class ItemCell: UICollectionViewCell {
    private let titleLabel = UILabel()
    private let priceLabel = UILabel()
    private let ratingLabel = UILabel()

    private func configureAccessibility() {
        // Make the cell itself the accessibility element
        isAccessibilityElement = true

        // Combine child labels into a single VoiceOver description
        accessibilityLabel = [
            titleLabel.text,
            priceLabel.text,
            ratingLabel.text
        ]
        .compactMap { $0 }
        .joined(separator: ", ")
        // VoiceOver reads: "Running Shoes, $129.99, 4.5 stars"

        accessibilityTraits = .button
        accessibilityHint = NSLocalizedString(
            "a11y.item.hint", comment: "Double tap to view details")
    }

    func configure(with item: Item) {
        titleLabel.text = item.name
        priceLabel.text = item.formattedPrice
        ratingLabel.text = "\(item.rating) stars"
        configureAccessibility()
    }
}
```

For containers with many elements, control the reading order explicitly:

```swift
final class DashboardView: UIView {
    override var accessibilityElements: [Any]? {
        get {
            // Control VoiceOver reading order
            return [headerLabel, balanceCard, actionButton, transactionList]
        }
        set { }
    }
}
```

## Custom Accessibility Actions

Add custom actions for elements that support multiple gestures (swipe actions, long press menus). VoiceOver users cannot perform these gestures, so custom actions provide equivalent functionality.

```swift
final class MessageCell: UICollectionViewCell {
    var onReply: (() -> Void)?
    var onDelete: (() -> Void)?
    var onArchive: (() -> Void)?

    private func configureAccessibility() {
        isAccessibilityElement = true
        accessibilityTraits = .button

        // Custom actions replace swipe-to-delete, long-press menu, etc.
        accessibilityCustomActions = [
            UIAccessibilityCustomAction(
                name: NSLocalizedString("a11y.action.reply", comment: "Reply"),
                actionHandler: { [weak self] _ in
                    self?.onReply?()
                    return true
                }
            ),
            UIAccessibilityCustomAction(
                name: NSLocalizedString("a11y.action.delete", comment: "Delete"),
                actionHandler: { [weak self] _ in
                    self?.onDelete?()
                    return true
                }
            ),
            UIAccessibilityCustomAction(
                name: NSLocalizedString("a11y.action.archive", comment: "Archive"),
                actionHandler: { [weak self] _ in
                    self?.onArchive?()
                    return true
                }
            ),
        ]
    }
}
```

VoiceOver users swipe up/down to cycle through custom actions and double-tap to activate.

## UIAccessibility Notifications

Post notifications to inform VoiceOver about dynamic content changes.

```swift
// Announce a change (e.g., item added, error occurred)
UIAccessibility.post(
    notification: .announcement,
    argument: NSLocalizedString("a11y.announce.itemAdded",
        comment: "Item added to cart")
)

// Move VoiceOver focus to a specific element after layout change
UIAccessibility.post(
    notification: .layoutChanged,
    argument: errorLabel  // VoiceOver focuses on this element
)

// Screen changed significantly (e.g., modal appeared, new screen loaded)
UIAccessibility.post(
    notification: .screenChanged,
    argument: newViewController.view
)
```

Use `.announcement` for transient feedback. Use `.layoutChanged` when elements appear/disappear. Use `.screenChanged` when the entire screen changes.

## Reduce Motion Detection

Respect the user's Reduce Motion preference. Replace animations with crossfades or skip them entirely.

```swift
func animateCardAppearance() {
    if UIAccessibility.isReduceMotionEnabled {
        // Simple crossfade instead of spring animation
        UIView.animate(withDuration: 0.2) {
            self.cardView.alpha = 1.0
        }
    } else {
        // Full spring animation
        cardView.transform = CGAffineTransform(scaleX: 0.8, y: 0.8)
        UIView.animate(withDuration: 0.5, delay: 0,
                       usingSpringWithDamping: 0.7,
                       initialSpringVelocity: 0.5) {
            self.cardView.transform = .identity
            self.cardView.alpha = 1.0
        }
    }
}

// DiffableDataSource: disable animation when Reduce Motion is on
func applySnapshot() {
    var snapshot = Snapshot()
    snapshot.appendSections([.main])
    snapshot.appendItems(viewModel.items, toSection: .main)
    dataSource.apply(snapshot,
                     animatingDifferences: !UIAccessibility.isReduceMotionEnabled)
}

// Listen for changes
NotificationCenter.default.publisher(for: UIAccessibility.reduceMotionStatusDidChangeNotification)
    .sink { [weak self] _ in
        self?.updateAnimationPreferences()
    }
    .store(in: &cancellables)
```

## High Contrast Support

Detect and support the Increase Contrast accessibility setting.

```swift
// Check current setting
let isHighContrast = traitCollection.accessibilityContrast == .high

// React to changes (iOS 17+)
registerForTraitChanges([UITraitAccessibilityContrast.self]) { (self: Self, _) in
    self.updateColors()
}

func updateColors() {
    if traitCollection.accessibilityContrast == .high {
        // Use higher contrast colors
        cardView.backgroundColor = .systemBackground
        cardView.layer.borderWidth = 1
        cardView.layer.borderColor = UIColor.label.cgColor
    } else {
        cardView.backgroundColor = .secondarySystemBackground
        cardView.layer.borderWidth = 0
    }
}
```

Use Asset Catalog color sets with High Contrast variants for automatic switching without code.

## Rules

- DO add `accessibilityLabel` to every interactive element and every image that conveys meaning
- DO set `adjustsFontForContentSizeCategory = true` on every label and text view
- DO use `UIFontMetrics` to scale custom fonts with Dynamic Type
- DO group related elements in cells using `isAccessibilityElement = true` on the container
- DO provide custom accessibility actions for swipe actions, long-press menus, and multi-gesture interactions
- DO post `UIAccessibility.announcement` for transient state changes (item added, error occurred)
- DO respect `UIAccessibility.isReduceMotionEnabled` -- use crossfades instead of spring animations
- DO use `leading`/`trailing` anchors (not `left`/`right`) for layout that adapts to RTL and VoiceOver
- DO test with VoiceOver on a real device -- the simulator approximation misses timing and gesture issues
- DO switch horizontal stack views to vertical at Accessibility content size categories
- DON'T set `isAccessibilityElement = true` on decorative images -- it clutters VoiceOver navigation
- DON'T use color alone to convey information -- add labels, icons, or patterns for color-blind users
- DON'T hardcode font sizes -- always use `preferredFont(forTextStyle:)` or `UIFontMetrics`
- DON'T forget `numberOfLines = 0` on labels that may grow with Dynamic Type
- DON'T use `.layoutChanged` notification for simple text updates -- use `.announcement` instead
- DON'T ignore the high contrast setting -- some users need stronger visual boundaries to perceive UI elements
