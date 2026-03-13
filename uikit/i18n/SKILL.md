---
name: i18n
description: When localizing strings, handling plurals, formatting dates and numbers for different locales, supporting right-to-left layouts, or setting up String Catalogs. Use when the user says "localization," "i18n," "String Catalog," "xcstrings," "NSLocalizedString," "pluralization," "RTL," "right-to-left," "DateFormatter," "NumberFormatter," or "locale."
metadata:
  version: 1.0.0
  platform: uikit
  category: i18n
---

# Internationalization (i18n)

Localization in UIKit uses String Catalogs (`.xcstrings`) for modern projects or `.strings`/`.stringsdict` files for legacy. All user-facing text must go through the localization system, and all formatters must be locale-aware.

## String Catalogs (.xcstrings)

String Catalogs are the modern replacement for `.strings` and `.stringsdict` files. Add one via File > New > String Catalog. Xcode automatically extracts localizable strings from your code.

String Catalogs support:
- Automatic extraction of `NSLocalizedString` and `String(localized:)` calls
- Pluralization rules per language
- Device variations (iPhone vs iPad)
- Visual editor in Xcode with translation progress tracking

```swift
// These are automatically extracted into the String Catalog by Xcode:

// NSLocalizedString (works on iOS 15+)
let title = NSLocalizedString("home.title", comment: "Home screen title")

// String(localized:) (iOS 16+, preferred)
let title = String(localized: "home.title")

// With a specific table (for organizing translations)
let errorMsg = String(localized: "error.network", table: "Errors")

// With default value
let greeting = String(
    localized: "home.greeting",
    defaultValue: "Welcome back!",
    comment: "Greeting on home screen"
)
```

Use `String(localized:)` for iOS 16+ projects. Use `NSLocalizedString` when targeting iOS 15. Both are extracted by String Catalogs.

## Pluralization Rules

String Catalogs handle plurals natively. Use string interpolation with integers, and Xcode shows plural variants in the catalog editor.

```swift
// In code -- use substitution with an integer
let message = String(localized: "\(count) items remaining")

// Xcode String Catalog shows plural variations per language:
// English:
//   one: "%lld item remaining"
//   other: "%lld items remaining"
//
// Arabic (has 6 plural forms):
//   zero: "لا عناصر متبقية"
//   one: "عنصر واحد متبقي"
//   two: "عنصران متبقيان"
//   few: "%lld عناصر متبقية"
//   many: "%lld عنصراً متبقياً"
//   other: "%lld عنصر متبقي"

// Multiple substitutions
let status = String(localized: "\(name) has \(count) photos")
```

For legacy `.stringsdict` plurals (pre-String Catalogs):

```xml
<!-- Localizable.stringsdict -->
<dict>
  <key>items.count</key>
  <dict>
    <key>NSStringLocalizedFormatKey</key>
    <string>%#@items@</string>
    <key>items</key>
    <dict>
      <key>NSStringFormatSpecTypeKey</key>
      <string>NSStringPluralRuleType</string>
      <key>NSStringFormatValueTypeKey</key>
      <string>lld</string>
      <key>one</key>
      <string>%lld item</string>
      <key>other</key>
      <string>%lld items</string>
    </dict>
  </dict>
</dict>
```

## Locale-Aware Formatters

Never format dates, numbers, or currencies manually. Use system formatters -- they adapt to the user's locale automatically.

### DateFormatter

```swift
// Style-based (adapts to locale)
let dateFormatter = DateFormatter()
dateFormatter.dateStyle = .medium   // "Jan 15, 2026" or "15 janv. 2026"
dateFormatter.timeStyle = .short    // "3:30 PM" or "15:30"
let formatted = dateFormatter.string(from: date)

// Relative dates (iOS 15+)
let relativeFormatter = RelativeDateTimeFormatter()
relativeFormatter.unitsStyle = .full
let relative = relativeFormatter.localizedString(for: date, relativeTo: .now)
// "2 hours ago" or "in 3 days"

// Date.FormatStyle (iOS 15+, preferred)
let styled = date.formatted(.dateTime.month().day().year())
// "Jan 15, 2026" respecting locale

// Fixed format for API communication (not user-facing)
let apiFormatter = ISO8601DateFormatter()
apiFormatter.formatOptions = [.withInternetDateTime]
```

### NumberFormatter

```swift
// Currency
let currencyFormatter = NumberFormatter()
currencyFormatter.numberStyle = .currency
currencyFormatter.currencyCode = "USD"
let price = currencyFormatter.string(from: NSNumber(value: 9.99))
// "$9.99" (US) or "9,99 $US" (France)

// Percentage
let percentFormatter = NumberFormatter()
percentFormatter.numberStyle = .percent
percentFormatter.maximumFractionDigits = 1
let pct = percentFormatter.string(from: NSNumber(value: 0.856))
// "85.6%" or "85,6 %"

// Decimal (iOS 15+)
let decimal = 1234567.89.formatted(.number.precision(.fractionLength(2)))
// "1,234,567.89" (US) or "1.234.567,89" (Germany)
```

### Measurement Formatter

```swift
// Automatically converts units based on locale
let measurement = Measurement(value: 72, unit: UnitTemperature.fahrenheit)
let formatted = measurement.formatted()
// "72°F" (US) or "22°C" (metric locales)

let distance = Measurement(value: 5, unit: UnitLength.miles)
let distanceStr = distance.formatted(.measurement(width: .wide))
// "5 miles" (US) or "8 kilometers" (metric)
```

## RTL (Right-to-Left) Support

UIKit Auto Layout handles RTL automatically when you use `leading`/`trailing` anchors instead of `left`/`right`.

```swift
// CORRECT: Leading/trailing adapt to RTL
label.leadingAnchor.constraint(equalTo: view.leadingAnchor, constant: 16)
label.trailingAnchor.constraint(equalTo: view.trailingAnchor, constant: -16)

// WRONG: Left/right do not flip in RTL
label.leftAnchor.constraint(equalTo: view.leftAnchor, constant: 16)  // Never use

// NSDirectionalEdgeInsets adapt to RTL
section.contentInsets = NSDirectionalEdgeInsets(
    top: 8, leading: 16, bottom: 8, trailing: 16
)

// UIEdgeInsets do NOT adapt -- avoid for text-adjacent layout
// Only use UIEdgeInsets for truly physical-direction layout (e.g., scroll indicators)

// Text alignment -- use .natural instead of .left
label.textAlignment = .natural  // Left in LTR, right in RTL

// Images that should flip in RTL
let arrow = UIImage(systemName: "arrow.forward")?
    .imageFlippedForRightToLeftLayoutDirection()
imageView.image = arrow

// Stack view semantic content attribute
stackView.semanticContentAttribute = .unspecified  // Follows system
// Use .forceLeftToRight only for non-localizable content (e.g., playback controls)
```

### Testing RTL

Test RTL without adding a language: Scheme > Run > Options > Application Language > Right-to-Left Pseudolanguage. This flips the entire interface so you can spot hardcoded `left`/`right` constraints.

## Localizing UIKit Components

Some UIKit elements need explicit localization beyond string translation.

```swift
// Navigation bar title
navigationItem.title = String(localized: "settings.title")

// Bar button items
navigationItem.rightBarButtonItem = UIBarButtonItem(
    title: String(localized: "action.save"),
    style: .done,
    target: self,
    action: #selector(saveTapped)
)

// UIButton with configuration
var config = UIButton.Configuration.filled()
config.title = String(localized: "button.subscribe")
let button = UIButton(configuration: config)

// UIAlertController
let alert = UIAlertController(
    title: String(localized: "alert.delete.title"),
    message: String(localized: "alert.delete.message"),
    preferredStyle: .alert
)
alert.addAction(UIAlertAction(
    title: String(localized: "action.cancel"),
    style: .cancel
))
alert.addAction(UIAlertAction(
    title: String(localized: "action.delete"),
    style: .destructive
) { _ in self.deleteItem() })
```

## Localization Workflow

1. Add supported languages in Project > Info > Localizations
2. Create a String Catalog (File > New > String Catalog)
3. Use `String(localized:)` or `NSLocalizedString` in all user-facing code
4. Build the project -- Xcode extracts strings into the catalog
5. Translate in the String Catalog editor or export via Product > Export Localizations
6. Test with pseudolanguages and actual target languages

## Rules

- DO use `String(localized:)` for iOS 16+ projects; use `NSLocalizedString` for iOS 15 support
- DO use String Catalogs (`.xcstrings`) for all new projects -- they replace `.strings` and `.stringsdict`
- DO use `leading`/`trailing` anchors, never `left`/`right`, for all text-adjacent layout
- DO use `NSDirectionalEdgeInsets` instead of `UIEdgeInsets` for content insets
- DO use `.natural` text alignment instead of `.left` -- it follows locale direction
- DO use system formatters (`DateFormatter`, `NumberFormatter`, `MeasurementFormatter`) for all locale-sensitive data
- DO use `ISO8601DateFormatter` for API dates -- never locale-aware formatters for machine communication
- DO test with RTL pseudolanguage to catch hardcoded directional layout
- DO add `comment` parameters to `NSLocalizedString` -- translators need context
- DON'T hardcode date formats like `"MM/dd/yyyy"` -- use `.dateStyle` or `Date.FormatStyle`
- DON'T concatenate translated strings -- word order varies by language; use string substitution
- DON'T use `leftAnchor`/`rightAnchor` for text-adjacent layout -- they do not flip in RTL
- DON'T assume English plural rules (one/other) -- Arabic has 6 forms, some languages have 4
- DON'T create `NumberFormatter` or `DateFormatter` instances inside tight loops -- they are expensive to create; cache and reuse them
