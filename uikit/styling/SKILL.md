---
name: styling
description: When building programmatic UI with Auto Layout, configuring appearance proxies, supporting dark mode, Dynamic Type, or creating custom UIView subclasses. Use when the user says "Auto Layout," "constraints," "NSLayoutConstraint," "anchors," "UIAppearance," "dark mode," "Dynamic Type," "UIFontMetrics," "traitCollection," "custom view," or "programmatic UI."
metadata:
  version: 1.0.0
  platform: uikit
  category: styling
---

# Styling

Programmatic Auto Layout, appearance configuration, dark mode, and Dynamic Type for UIKit apps.

## Programmatic Auto Layout with Anchors

Always use `NSLayoutConstraint.activate` to batch constraints. Set `translatesAutoresizingMaskIntoConstraints = false` on every programmatic view.

```swift
final class ProfileView: UIView {
    private let avatarImageView = UIImageView()
    private let nameLabel = UILabel()
    private let bioLabel = UILabel()

    override init(frame: CGRect) {
        super.init(frame: frame)
        setupViews()
        setupConstraints()
    }

    required init?(coder: NSCoder) { fatalError() }

    private func setupViews() {
        [avatarImageView, nameLabel, bioLabel].forEach {
            $0.translatesAutoresizingMaskIntoConstraints = false
            addSubview($0)
        }

        avatarImageView.contentMode = .scaleAspectFill
        avatarImageView.clipsToBounds = true
        avatarImageView.layer.cornerRadius = 40

        nameLabel.font = .preferredFont(forTextStyle: .headline)
        nameLabel.adjustsFontForContentSizeCategory = true

        bioLabel.font = .preferredFont(forTextStyle: .body)
        bioLabel.adjustsFontForContentSizeCategory = true
        bioLabel.numberOfLines = 0
    }

    private func setupConstraints() {
        NSLayoutConstraint.activate([
            avatarImageView.topAnchor.constraint(equalTo: safeAreaLayoutGuide.topAnchor, constant: 16),
            avatarImageView.centerXAnchor.constraint(equalTo: centerXAnchor),
            avatarImageView.widthAnchor.constraint(equalToConstant: 80),
            avatarImageView.heightAnchor.constraint(equalToConstant: 80),

            nameLabel.topAnchor.constraint(equalTo: avatarImageView.bottomAnchor, constant: 12),
            nameLabel.centerXAnchor.constraint(equalTo: centerXAnchor),

            bioLabel.topAnchor.constraint(equalTo: nameLabel.bottomAnchor, constant: 8),
            bioLabel.leadingAnchor.constraint(equalTo: leadingAnchor, constant: 16),
            bioLabel.trailingAnchor.constraint(equalTo: trailingAnchor, constant: -16),
        ])
    }
}
```

## Helper Extension for Constraint Boilerplate

```swift
extension UIView {
    func pinToEdges(of superview: UIView, insets: UIEdgeInsets = .zero) {
        translatesAutoresizingMaskIntoConstraints = false
        NSLayoutConstraint.activate([
            topAnchor.constraint(equalTo: superview.topAnchor, constant: insets.top),
            leadingAnchor.constraint(equalTo: superview.leadingAnchor, constant: insets.left),
            trailingAnchor.constraint(equalTo: superview.trailingAnchor, constant: -insets.right),
            bottomAnchor.constraint(equalTo: superview.bottomAnchor, constant: -insets.bottom),
        ])
    }

    func pinToSafeArea(of superview: UIView, insets: UIEdgeInsets = .zero) {
        translatesAutoresizingMaskIntoConstraints = false
        NSLayoutConstraint.activate([
            topAnchor.constraint(equalTo: superview.safeAreaLayoutGuide.topAnchor, constant: insets.top),
            leadingAnchor.constraint(equalTo: superview.safeAreaLayoutGuide.leadingAnchor, constant: insets.left),
            trailingAnchor.constraint(equalTo: superview.safeAreaLayoutGuide.trailingAnchor, constant: -insets.right),
            bottomAnchor.constraint(equalTo: superview.safeAreaLayoutGuide.bottomAnchor, constant: -insets.bottom),
        ])
    }

    func centerIn(_ superview: UIView) {
        translatesAutoresizingMaskIntoConstraints = false
        NSLayoutConstraint.activate([
            centerXAnchor.constraint(equalTo: superview.centerXAnchor),
            centerYAnchor.constraint(equalTo: superview.centerYAnchor),
        ])
    }
}
```

## UIAppearance Proxy for Global Styling

Configure once at launch in SceneDelegate or AppDelegate.

```swift
func configureAppearance() {
    // Navigation bar
    let navAppearance = UINavigationBarAppearance()
    navAppearance.configureWithOpaqueBackground()
    navAppearance.backgroundColor = .systemBackground
    navAppearance.titleTextAttributes = [.foregroundColor: UIColor.label]
    navAppearance.largeTitleTextAttributes = [.foregroundColor: UIColor.label]
    UINavigationBar.appearance().standardAppearance = navAppearance
    UINavigationBar.appearance().scrollEdgeAppearance = navAppearance
    UINavigationBar.appearance().compactAppearance = navAppearance

    // Tab bar
    let tabAppearance = UITabBarAppearance()
    tabAppearance.configureWithOpaqueBackground()
    UITabBar.appearance().standardAppearance = tabAppearance
    UITabBar.appearance().scrollEdgeAppearance = tabAppearance

    // Global tint
    UIView.appearance().tintColor = .systemBlue
}
```

## Dark Mode with System Colors

Use semantic colors that automatically adapt to light/dark appearance.

```swift
// System colors -- auto-adapt
view.backgroundColor = .systemBackground       // white / black
label.textColor = .label                         // black / white
secondaryLabel.textColor = .secondaryLabel       // gray variants
separator.backgroundColor = .separator           // translucent gray
card.backgroundColor = .secondarySystemBackground

// Grouped table style
tableView.backgroundColor = .systemGroupedBackground
cell.backgroundColor = .secondarySystemGroupedBackground
```

### Custom Colors via Asset Catalog

Add a color set in Assets.xcassets with "Any Appearance" and "Dark" variants:

```swift
let brandColor = UIColor(named: "BrandPrimary")!
```

### Trait Changes for CGColor

`CGColor` does not auto-update with appearance changes. Re-resolve dynamic colors manually.

```swift
// iOS 17+ -- registerForTraitChanges
registerForTraitChanges([UITraitUserInterfaceStyle.self]) { (self: Self, _) in
    self.updateBorderColors()
}

// Pre-iOS 17
override func traitCollectionDidChange(_ previousTraitCollection: UITraitCollection?) {
    super.traitCollectionDidChange(previousTraitCollection)
    if traitCollection.hasDifferentColorAppearance(comparedTo: previousTraitCollection) {
        updateBorderColors()
    }
}

private func updateBorderColors() {
    cardView.layer.borderColor = UIColor.separator.resolvedColor(
        with: traitCollection
    ).cgColor
}
```

## Dynamic Type with UIFontMetrics

```swift
// System fonts -- use preferredFont (auto-scales)
label.font = .preferredFont(forTextStyle: .headline)
label.adjustsFontForContentSizeCategory = true  // Live-update on category change

// Custom font with Dynamic Type scaling
label.font = UIFontMetrics(forTextStyle: .body).scaledFont(
    for: UIFont(name: "CustomFont-Regular", size: 16)!
)
label.adjustsFontForContentSizeCategory = true
```

### Text Style Reference

| Style | Default Size | Use Case |
|-------|-------------|----------|
| `.largeTitle` | 34pt | Screen titles |
| `.title1` | 28pt | Section headers |
| `.headline` | 17pt semibold | Cell titles |
| `.body` | 17pt | Primary content |
| `.callout` | 16pt | Secondary content |
| `.subheadline` | 15pt | Subtitles |
| `.footnote` | 13pt | Metadata |
| `.caption1` | 12pt | Timestamps |

## Custom UIView Subclass Pattern

```swift
final class CardView: UIView {
    private let titleLabel = UILabel()
    private let subtitleLabel = UILabel()
    private let iconView = UIImageView()

    override init(frame: CGRect) {
        super.init(frame: frame)
        setupViews()
        setupConstraints()
        setupAppearance()
    }

    required init?(coder: NSCoder) { fatalError() }

    private func setupAppearance() {
        backgroundColor = .secondarySystemBackground
        layer.cornerRadius = 12
        layer.cornerCurve = .continuous

        // Shadow
        layer.shadowColor = UIColor.black.cgColor
        layer.shadowOpacity = 0.1
        layer.shadowOffset = CGSize(width: 0, height: 2)
        layer.shadowRadius = 8
    }

    func configure(title: String, subtitle: String, icon: UIImage?) {
        titleLabel.text = title
        subtitleLabel.text = subtitle
        iconView.image = icon
    }
}
```

## UIStackView for Flexible Layouts

```swift
private func createContentStack() -> UIStackView {
    let stack = UIStackView(arrangedSubviews: [titleLabel, subtitleLabel, actionButton])
    stack.axis = .vertical
    stack.spacing = 8
    stack.alignment = .leading
    stack.distribution = .fill
    stack.translatesAutoresizingMaskIntoConstraints = false

    // Insets without extra wrapper view
    stack.isLayoutMarginsRelativeArrangement = true
    stack.layoutMargins = UIEdgeInsets(top: 16, left: 16, bottom: 16, right: 16)

    return stack
}
```

## Rules

- DO always set `translatesAutoresizingMaskIntoConstraints = false` on programmatic views
- DO batch constraints with `NSLayoutConstraint.activate` -- never call `isActive = true` one by one
- DO use `safeAreaLayoutGuide` for top/bottom constraints in ViewControllers
- DO use `leading/trailing` anchors, never `left/right` -- ensures RTL language support
- DO set `adjustsFontForContentSizeCategory = true` on every label with dynamic font
- DO use `.preferredFont(forTextStyle:)` for system fonts and `UIFontMetrics` for custom fonts
- DO use semantic system colors (`.systemBackground`, `.label`, `.separator`) for automatic dark mode
- DON'T hardcode colors with `UIColor(red:green:blue:)` -- use Asset Catalog or system colors
- DON'T set `layer.borderColor` or `layer.shadowColor` once and forget -- CGColors need manual trait updates
- DON'T use `frame`-based layout in production -- Auto Layout handles rotation, Dynamic Type, and multitasking
- DON'T call `layoutIfNeeded()` inside constraint setup -- only use it to force layout before animations
