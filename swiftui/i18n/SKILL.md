---
name: i18n
description: When localizing an app, managing translations, handling plural forms, or supporting RTL layouts. Use when the user says "i18n," "localization," "String Catalog," ".xcstrings," "translation," "RTL," or "l10n."
metadata:
  version: 1.0.0
  platform: swiftui
---

# Internationalization

String Catalogs are the modern approach to localization in Swift. They replace `.strings` and `.stringsdict` files with a single `.xcstrings` file that Xcode manages automatically.

## String Catalogs with Auto-Extraction

Xcode discovers localizable strings after each build and adds them to the String Catalog. No manual key management is needed -- just write natural-language strings in your code and build.

```swift
// All of these are automatically extracted:
Text("Welcome")                           // Key: "Welcome"
Text("Hello, \(name)")                    // Key: "Hello, %@"
Button("Save") { }                        // Key: "Save"
Label("Settings", systemImage: "gear")    // Key: "Settings"
```

Build regularly to keep the catalog in sync. New strings appear as "Needs Review" in the editor, and removed strings are flagged as stale.

## Explicit Keys with String(localized:)

For strings used outside SwiftUI views (in ViewModels, services, or notification payloads), use `String(localized:)`:

```swift
let message = String(localized: "error_message")
let title = String(localized: "welcome_title", table: "Onboarding")
```

You can also use explicit keys in views when you want stable identifiers that do not change with the English copy:

```swift
Text("welcome_title", tableName: "Onboarding")
```

## Pluralization in String Catalog Editor

String Catalogs handle plural forms directly in the Xcode editor. Select a key, click "Vary by Plural," and provide variations:

- `one`: "1 item"
- `other`: "%lld items"

For languages with complex plural rules (Arabic has six forms, Russian has three), the Catalog editor shows all required forms for each locale. You fill in the translations and Xcode handles the runtime selection.

## Positional Specifiers for Reordering

Different languages may need to reorder interpolated values. String Catalogs support positional format specifiers so translators can rearrange without code changes.

English: "Move %1$@ to %2$@"
Japanese: "%2$@ に %1$@ を移動"

The code stays the same -- the translator controls the order in the catalog entry.

## Locale-Aware Formatters

SwiftUI's built-in format styles are locale-aware by default. Use them instead of manual string formatting.

```swift
// Dates
Text(date, format: .dateTime.day().month().year())

// Currency
Text(price, format: .currency(code: "USD"))

// Measurements
Text(distance, format: .measurement(width: .abbreviated))

// Lists
Text(names, format: .list(type: .and))
```

These formatters respect the user's locale settings for number separators, date order, currency symbols, and measurement units. Never format numbers or dates manually with string interpolation.

## RTL Support

SwiftUI automatically mirrors layouts for right-to-left languages like Arabic and Hebrew. Your only responsibility is to use semantic alignment values.

```swift
// Correct -- flips automatically for RTL
.frame(maxWidth: .infinity, alignment: .leading)
.padding(.trailing, 16)

// Wrong -- does not flip for RTL
.frame(maxWidth: .infinity, alignment: .left)
.padding(.right, 16)
```

If you need to detect layout direction for custom behavior:

```swift
@Environment(\.layoutDirection) var layoutDirection
```

Test with Arabic or Hebrew locale in the Simulator to verify your layouts mirror correctly.

## Localizing Swift Packages

Swift packages support String Catalogs as of 2025. Set `defaultLocalization` in your `Package.swift` and include `.xcstrings` files in your package resources.

```swift
let package = Package(
    name: "MyFeature",
    defaultLocalization: "en",
    // ...
)
```

This enables localized strings within reusable modules without depending on the host app's catalogs.

## Rules

- Use String Catalogs (.xcstrings) for all new projects
- Let Xcode auto-extract keys -- build regularly to keep the catalog in sync
- Use `String(localized:)` for strings outside SwiftUI views
- Use built-in formatters for dates, numbers, and currencies -- they handle locale automatically
- Use `.leading` and `.trailing`, never `.left` and `.right`
- Test with pseudolanguages and RTL languages in the Simulator
- Provide translator context in the String Catalog where keys are ambiguous
