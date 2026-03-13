---
name: accessibility
description: When implementing accessibility, TalkBack support, or semantic annotations. Use when the user says "accessibility," "TalkBack," "contentDescription," "semantics," "a11y," or "screen reader."
metadata:
  version: 1.0.0
  platform: jetpack-compose
---

# Accessibility

Every interactive element needs a content description. Every decorative element needs to be hidden from TalkBack. Compose provides semantic properties that map directly to what TalkBack reads and how it navigates.

## Semantics Modifiers

Use `contentDescription` to describe what an element is. Use `role` to tell TalkBack what kind of control it is. Use `stateDescription` to communicate the current state.

```kotlin
IconButton(
    onClick = { toggleFavorite() },
    modifier = Modifier.semantics {
        contentDescription = "Favorite"
        role = Role.Checkbox
        stateDescription = if (isFavorite) "Added to favorites" else "Not in favorites"
    }
) {
    Icon(
        imageVector = if (isFavorite) Icons.Filled.Favorite else Icons.Outlined.FavoriteBorder,
        contentDescription = null // Handled by the parent semantics
    )
}
```

Standard Material components set role and state automatically. For custom components, you need to set these manually.

## mergeDescendants for Card-Like Layouts

When multiple elements form a single logical unit (like a list item or card), use `mergeDescendants` so TalkBack reads the entire group as one item instead of focusing on each child separately.

```kotlin
Row(
    modifier = Modifier
        .clickable { onItemClick(item) }
        .semantics(mergeDescendants = true) {}
) {
    AsyncImage(
        model = item.imageUrl,
        contentDescription = null // Merged into parent
    )
    Column {
        Text(item.title)
        Text(item.subtitle)
    }
}
```

TalkBack reads this as a single item: "Item title, Item subtitle, Double tap to activate." Without `mergeDescendants`, the user would have to swipe through the image, title, and subtitle separately.

## Custom Accessibility Actions

For elements with multiple interactions (swipe to delete, long press for options), add custom accessibility actions. TalkBack users access these through the actions menu.

```kotlin
@Composable
fun TaskItem(task: Task, onComplete: () -> Unit, onDelete: () -> Unit) {
    Row(
        modifier = Modifier.semantics {
            customActions = listOf(
                CustomAccessibilityAction("Mark as complete") {
                    onComplete()
                    true
                },
                CustomAccessibilityAction("Delete task") {
                    onDelete()
                    true
                }
            )
        }
    ) {
        Text(task.title)
    }
}
```

Return `true` from the action lambda to indicate the action was handled. TalkBack users open the actions menu by swiping up then right on the element.

## Touch Target Sizes

Interactive elements must have a minimum touch target of 48dp x 48dp. Material 3 components handle this automatically through built-in padding. For custom components, enforce it manually.

```kotlin
// Material 3 IconButton already enforces 48dp minimum
IconButton(onClick = { /* ... */ }) {
    Icon(Icons.Default.Close, contentDescription = "Close")
}

// For custom elements, use Modifier.sizeIn
Box(
    modifier = Modifier
        .sizeIn(minWidth = 48.dp, minHeight = 48.dp)
        .clickable { onTap() },
    contentAlignment = Alignment.Center
) {
    Icon(
        Icons.Default.Close,
        contentDescription = "Close",
        modifier = Modifier.size(24.dp)
    )
}
```

The visual size can be smaller than 48dp as long as the touch target meets the minimum. Use `sizeIn` to set the minimum without forcing a fixed size.

## Heading Semantics

Mark section headers as headings so TalkBack users can navigate between sections using the headings navigation mode (swipe up/down with the heading granularity selected).

```kotlin
Text(
    text = "Recent Activity",
    style = MaterialTheme.typography.headlineSmall,
    modifier = Modifier.semantics { heading() }
)
```

This does not change the visual appearance. It adds a semantic marker that TalkBack uses for navigation.

## clearAndSetSemantics

Use `clearAndSetSemantics` when the default merged semantics produce a confusing TalkBack experience. This removes all child semantics and replaces them with exactly what you specify.

```kotlin
Row(
    modifier = Modifier
        .clickable { onToggle() }
        .clearAndSetSemantics {
            contentDescription = "Dark mode"
            role = Role.Switch
            stateDescription = if (isDarkMode) "On" else "Off"
        }
) {
    Text("Dark Mode")
    Spacer(Modifier.weight(1f))
    Switch(checked = isDarkMode, onCheckedChange = null)
}
```

Without `clearAndSetSemantics`, TalkBack would read the Text and Switch as separate elements or merge them into a confusing combined reading. With it, TalkBack reads exactly: "Dark mode, Switch, On, Double tap to toggle."

## Decorative Images

Images that add no informational value should have `contentDescription = null`. This hides them from TalkBack entirely.

```kotlin
// Decorative -- hidden from TalkBack
Image(
    painter = painterResource(R.drawable.background_pattern),
    contentDescription = null
)

// Informational -- needs a description
Image(
    painter = painterResource(R.drawable.product_photo),
    contentDescription = "Red running shoes, side view"
)
```

Never set `contentDescription` to empty string. Use `null` to properly hide decorative images. An empty string is read as "Unlabeled image" by some screen readers.

## TalkBack Testing

Test accessibility directly on a device or emulator with TalkBack enabled:

1. Enable TalkBack in Settings > Accessibility > TalkBack
2. Navigate through every screen by swiping right to move between elements
3. Verify every interactive element has a meaningful description
4. Verify decorative elements are not focused
5. Verify the reading order is logical (top to bottom, start to end)
6. Verify custom actions are discoverable through the actions menu
7. Test with the headings navigation mode to check heading semantics

Use the Accessibility Scanner app from Google Play for automated auditing. It captures screenshots and flags issues like missing labels, small touch targets, and low contrast.

## Color Contrast Requirements

Text and interactive elements must meet WCAG contrast ratios:

- **Normal text** (below 18sp, or below 14sp bold): 4.5:1 contrast ratio minimum
- **Large text** (18sp and above, or 14sp bold and above): 3:1 contrast ratio minimum
- **Non-text UI components** (icons, borders, focus indicators): 3:1 contrast ratio minimum

```kotlin
// Check contrast programmatically during development
val backgroundColor = Color(0xFFFFFFFF) // White
val textColor = Color(0xFF757575)       // Grey 600

// Grey 600 on white = 4.6:1 ratio -- passes for normal text
// Grey 400 on white = 2.8:1 ratio -- fails for normal text
```

Use the Material Theme Builder or Accessibility Scanner to verify contrast ratios. Do not rely on visual inspection alone.

## European Accessibility Act 2025

The European Accessibility Act (EAA) took effect on June 28, 2025. It requires digital products and services sold in the EU to meet accessibility standards. Apps that are not accessible may face regulatory action in EU member states.

Key requirements for mobile apps:
- Perceivable content (text alternatives, sufficient contrast, resizable text)
- Operable interfaces (keyboard/switch accessible, no timing traps, navigable structure)
- Understandable text and predictable operation
- Robust markup compatible with assistive technologies

If your app is distributed in the EU through Google Play, accessibility is a legal requirement, not just a best practice. Prioritize the WCAG 2.1 AA standard as the baseline for compliance.

## Rules

- Every interactive element needs a `contentDescription` or semantic label
- Decorative images get `contentDescription = null` -- never empty string
- Use `mergeDescendants` to group card-like layouts into a single TalkBack focus
- Add `CustomAccessibilityAction` for swipe actions, long press menus, and multi-action elements
- Enforce 48dp minimum touch targets on all interactive elements
- Mark section headers with `Modifier.semantics { heading() }` for heading navigation
- Use `clearAndSetSemantics` when merged defaults produce confusing readings
- Meet 4.5:1 contrast for normal text and 3:1 for large text and UI components
- Test with TalkBack enabled on a real device or emulator
- Apps distributed in the EU must comply with the European Accessibility Act
