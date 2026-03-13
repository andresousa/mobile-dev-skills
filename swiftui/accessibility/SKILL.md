---
name: accessibility
description: When implementing VoiceOver support, Dynamic Type scaling, or motion sensitivity. Use when the user says "accessibility," "VoiceOver," "Dynamic Type," "reduce motion," "a11y," or "screen reader."
metadata:
  version: 1.0.0
  platform: swiftui
---

# Accessibility

Every interactive element needs a label. Every decorative element needs to be hidden. SwiftUI provides strong accessibility defaults, but custom components require manual annotation.

## VoiceOver Labels and Hints

Use `.accessibilityLabel` to describe what an element is, and `.accessibilityHint` to describe what happens when the user interacts with it.

```swift
Image("profile")
    .accessibilityLabel("Profile photo")
    .accessibilityHint("Double tap to change photo")

Button(action: deleteItem) {
    Image(systemName: "trash")
}
.accessibilityLabel("Delete item")
.accessibilityHint("Removes this item permanently")
```

Labels should be concise and describe the element, not the action. Hints describe the result of the interaction.

## Combining Child Elements

When multiple elements form a single logical unit, combine them so VoiceOver reads them as one item instead of stepping through each child.

```swift
HStack {
    Image(systemName: "star.fill")
    Text("4.5 rating")
}
.accessibilityElement(children: .combine)
```

VoiceOver reads this as "star.fill, 4.5 rating" in a single focus. Without `.combine`, the user would have to swipe through each element separately.

## Hiding Decorative Elements

Decorative images, dividers, and background elements that add no meaning should be hidden from VoiceOver.

```swift
Image("decorative-wave")
    .accessibilityHidden(true)

Divider()
    .accessibilityHidden(true)
```

## Custom Accessibility Actions

For complex interactions like swipe actions or long press menus, add custom accessibility actions so VoiceOver users can access the same functionality.

```swift
Text(item.name)
    .accessibilityAction(named: "Mark as favorite") {
        toggleFavorite(item)
    }
    .accessibilityAction(named: "Delete") {
        deleteItem(item)
    }
```

These appear in the VoiceOver actions rotor, giving users access to functionality that would otherwise require gestures they cannot perform.

## Dynamic Type Scaling

System fonts scale automatically with the user's Dynamic Type setting. Always use system text styles or scale custom fonts relative to a system style.

```swift
// System fonts -- scale automatically
Text("Title").font(.title)
Text("Body text").font(.body)

// Custom fonts -- scale relative to a system style
Text("Custom").font(.custom("Avenir", size: 17, relativeTo: .body))
```

If a view breaks at very large sizes, you can set an upper limit. Only do this when the layout genuinely cannot accommodate larger text.

```swift
Text("Constrained").dynamicTypeSize(...DynamicTypeSize.accessibility3)
```

To detect the current type size for conditional layout:

```swift
@Environment(\.dynamicTypeSize) var typeSize

var body: some View {
    if typeSize >= .accessibility1 {
        // Stack vertically for very large text
        VStack { content }
    } else {
        HStack { content }
    }
}
```

## Reduce Motion

Some users are sensitive to motion. Respect the system preference by disabling or simplifying animations when reduce motion is enabled.

```swift
@Environment(\.accessibilityReduceMotion) var reduceMotion

var body: some View {
    Circle()
        .animation(reduceMotion ? nil : .spring(), value: isExpanded)
}
```

For imperative animations:

```swift
withAnimation(reduceMotion ? nil : .spring()) {
    isExpanded.toggle()
}
```

Passing `nil` as the animation disables it entirely. For cases where you want a subtler animation rather than none at all, use a simple fade or a short linear transition.

## Accessibility Traits and Values

Traits tell VoiceOver what kind of element it is. Standard controls like Button and Toggle set traits automatically. For custom components, add traits manually.

```swift
CustomControl()
    .accessibilityAddTraits(.isButton)
    .accessibilityValue(isSelected ? "Selected" : "Not selected")

// Remove incorrect traits
Image("photo")
    .accessibilityRemoveTraits(.isImage)
    .accessibilityAddTraits(.isButton)
```

For controls with a range, provide a value string:

```swift
Slider(value: $brightness, in: 0...100)
    .accessibilityValue("\(Int(brightness)) percent")
```

## Testing with VoiceOver

Test accessibility in the Simulator:

1. Enable VoiceOver in Settings > Accessibility > VoiceOver
2. Navigate through every screen using swipe gestures
3. Verify that every interactive element has a meaningful label
4. Verify that navigation order is logical (top to bottom, leading to trailing)
5. Verify that custom actions are discoverable through the actions rotor

Use the Accessibility Inspector (Xcode > Open Developer Tool > Accessibility Inspector) for quick auditing without enabling VoiceOver.

## Rules

- Every interactive element needs an `accessibilityLabel`
- Decorative images get `.accessibilityHidden(true)`
- Use `.accessibilityElement(children: .combine)` to group related elements
- Always support Dynamic Type -- use system fonts or `.relativeTo` for custom fonts
- Respect `accessibilityReduceMotion` -- disable or simplify animations when set
- Test with VoiceOver enabled in the Simulator
- Ensure navigation order is logical
- Add custom accessibility actions for complex interactions like swipe actions
