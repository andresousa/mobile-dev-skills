---
name: styling
description: When building a design system, creating custom styles, handling dark mode, or working with typography and icons. Use when the user says "styling," "design system," "ViewModifier," "ButtonStyle," "SF Symbols," "dark mode," or "Dynamic Type."
metadata:
  version: 1.0.0
  platform: swiftui
---

# Styling

Design system patterns, custom styles, color management, and typography for SwiftUI.

## ViewModifiers for Design System

Encapsulate reusable visual treatments in ViewModifiers and expose them as View extensions.

```swift
struct CardStyle: ViewModifier {
    func body(content: Content) -> some View {
        content
            .padding()
            .background(.background)
            .clipShape(RoundedRectangle(cornerRadius: 12))
            .shadow(color: .black.opacity(0.1), radius: 4, y: 2)
    }
}

extension View {
    func cardStyle() -> some View {
        modifier(CardStyle())
    }
}

// Usage
Text("Hello").cardStyle()
```

## Custom ButtonStyle

ButtonStyle gives full control over the button's appearance and press state.

```swift
struct PrimaryButtonStyle: ButtonStyle {
    func makeBody(configuration: Configuration) -> some View {
        configuration.label
            .font(.headline)
            .foregroundStyle(.white)
            .padding(.horizontal, 24)
            .padding(.vertical, 12)
            .background(configuration.isPressed ? Color.accentColor.opacity(0.8) : Color.accentColor)
            .clipShape(RoundedRectangle(cornerRadius: 10))
            .scaleEffect(configuration.isPressed ? 0.97 : 1.0)
            .animation(.spring(duration: 0.2), value: configuration.isPressed)
    }
}

// Usage
Button("Continue") { }
    .buttonStyle(PrimaryButtonStyle())
```

## Custom ToggleStyle

```swift
struct CheckboxToggleStyle: ToggleStyle {
    func makeBody(configuration: Configuration) -> some View {
        HStack {
            configuration.label
            Spacer()
            Image(systemName: configuration.isOn ? "checkmark.square.fill" : "square")
                .foregroundStyle(configuration.isOn ? .accent : .secondary)
                .onTapGesture { configuration.isOn.toggle() }
        }
    }
}
```

## Color Assets with Light/Dark Variants

Define colors in the Asset Catalog with Light, Dark, and Any Appearance variants.

```swift
// Access named colors from the asset catalog
Color("BrandPrimary")
Color.accentColor  // System accent

// Programmatic dark mode detection
@Environment(\.colorScheme) var colorScheme

// Force color scheme on a view hierarchy
ContentView()
    .preferredColorScheme(.dark)
```

## Dynamic Type with System and Custom Fonts

System fonts scale automatically. Custom fonts need `.relativeTo` to participate in Dynamic Type.

```swift
Text("Title")
    .font(.title)          // Scales automatically with Dynamic Type
    .dynamicTypeSize(...DynamicTypeSize.accessibility3)  // Set max size

// Custom font with Dynamic Type scaling
Text("Custom")
    .font(.custom("Avenir", size: 17, relativeTo: .body))
```

## SF Symbols with .symbolEffect()

SF Symbols provide thousands of icons that adapt to text size and weight. iOS 17 added animated symbol effects.

```swift
Image(systemName: "heart.fill")
    .symbolRenderingMode(.multicolor)
    .font(.title)

Label("Favorites", systemImage: "heart.fill")
    .symbolEffect(.bounce, value: isFavorited)  // iOS 17+ symbol effects
```

## Liquid Glass (iOS 26+)

iOS 26 introduces Liquid Glass — a new material that applies a real-time lens distortion effect. Use it for floating panels, custom cards, and control chrome.

```swift
import SwiftUI

// Basic glass card
RoundedRectangle(cornerRadius: 24)
    .glassEffect()
    .frame(height: 120)

// Glass with tint
Circle()
    .glassEffect(.regular.tint(.blue))

// Glass button styles
Button("Save") { }
    .buttonStyle(.glass)           // Standard glass

Button("Confirm") { }
    .buttonStyle(.glassProminent)  // Filled/prominent glass

// GlassEffectContainer — morphs shared glass when views with glassEffectID transition
GlassEffectContainer {
    HStack {
        if isExpanded {
            Text("Expanded")
                .glassEffect()
                .glassEffectID("card", in: animation)
        } else {
            Text("Collapsed")
                .glassEffect()
                .glassEffectID("card", in: animation)
        }
    }
}
```

Availability guard — Liquid Glass is iOS 26+ only:

```swift
if #available(iOS 26, *) {
    card.glassEffect()
} else {
    card.background(.regularMaterial)
}
```

Rules: always wrap in `GlassEffectContainer` when using `glassEffectID` for morphing transitions. Don't stack multiple `glassEffect()` layers — each call adds a new lens pass.

## ContentUnavailableView (iOS 17+)

Use `ContentUnavailableView` for empty states and search-no-results screens instead of ad-hoc placeholder views.

```swift
// Empty list
ContentUnavailableView(
    "No Items",
    systemImage: "tray",
    description: Text("Add an item to get started.")
)

// Search no results
ContentUnavailableView.search(text: searchText)
```

## HIG Spacing and Touch Targets

Follow HIG minimums to ensure usable, App Store-compliant UIs:

- Minimum tappable area: **44×44 pt** — never make interactive elements smaller
- Bottom bar (Tab Bar) items: use system `TabView` to get correct safe-area insets automatically
- Avoid custom hamburger menus — iOS users expect NavigationStack back buttons and tab bars
- Use semantic colors (`Color.primary`, `Color.secondary`, `Color.accentColor`) over hardcoded hex values so the UI adapts to Dark Mode and accessibility tints automatically

## Rules

- Build a design system with ViewModifiers and custom styles early.
- Use Asset Catalogs for colors with Light/Dark variants.
- Use SF Symbols over custom icons when possible.
- Always support Dynamic Type -- use system or relatively-sized custom fonts.
- Apply styles at the root view hierarchy for consistency.
- Use `.symbolEffect()` for animated SF Symbols (iOS 17+).
- Use `ContentUnavailableView` for empty and search-no-results states (iOS 17+).
- Gate Liquid Glass with `#available(iOS 26, *)` and fall back to `.background(.regularMaterial)`.
- Always use `GlassEffectContainer` when morphing glass views with `glassEffectID`.
- Minimum interactive element size is 44×44 pt per HIG.
- Use semantic colors over hardcoded values.
