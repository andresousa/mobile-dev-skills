---
name: i18n
description: When implementing internationalization, localization, RTL support, or multi-language features. Use when the user says "i18n," "localization," "translation," "multi-language," "RTL," "l10n," or "ARB."
metadata:
  version: 1.0.0
  platform: flutter
---

# Internationalization (i18n)

Flutter's built-in `gen-l10n` for type-safe, compile-checked localization.

## Setup

### Enable in pubspec.yaml

```yaml
# pubspec.yaml
flutter:
  generate: true

dependencies:
  flutter_localizations:
    sdk: flutter
  intl: any
```

### Configure l10n.yaml

```yaml
# l10n.yaml
arb-dir: lib/l10n
template-arb-file: app_en.arb
output-localization-file: app_localizations.dart
```

## Translation Files (ARB)

```json
// lib/l10n/app_en.arb
{
  "@@locale": "en",
  "appTitle": "My App",
  "welcome": "Welcome, {name}!",
  "@welcome": {
    "placeholders": {
      "name": { "type": "String" }
    }
  },
  "itemCount": "{count, plural, =0{No items} =1{1 item} other{{count} items}}",
  "@itemCount": {
    "placeholders": {
      "count": { "type": "int" }
    }
  },
  "save": "Save",
  "cancel": "Cancel",
  "settings": "Settings",
  "language": "Language"
}
```

```json
// lib/l10n/app_es.arb
{
  "@@locale": "es",
  "appTitle": "Mi App",
  "welcome": "Bienvenido, {name}!",
  "itemCount": "{count, plural, =0{Sin elementos} =1{1 elemento} other{{count} elementos}}",
  "save": "Guardar",
  "cancel": "Cancelar",
  "settings": "Ajustes",
  "language": "Idioma"
}
```

## Configure MaterialApp

```dart
import 'package:flutter_localizations/flutter_localizations.dart';
import 'package:flutter_gen/gen_l10n/app_localizations.dart';

class MyApp extends StatelessWidget {
  @override
  Widget build(BuildContext context) {
    return MaterialApp(
      localizationsDelegates: AppLocalizations.localizationsDelegates,
      supportedLocales: AppLocalizations.supportedLocales,
      // Optional: force a specific locale
      // locale: const Locale('es'),
      home: const HomeScreen(),
    );
  }
}
```

## Usage in Widgets

```dart
// Access translations
Widget build(BuildContext context) {
  final l10n = AppLocalizations.of(context)!;

  return Scaffold(
    appBar: AppBar(title: Text(l10n.appTitle)),
    body: Column(
      children: [
        Text(l10n.welcome('André')),       // "Welcome, André!"
        Text(l10n.itemCount(3)),            // "3 items"
        ElevatedButton(
          onPressed: () {},
          child: Text(l10n.save),           // "Save"
        ),
      ],
    ),
  );
}
```

### Extension for Cleaner Access

```dart
// extensions/context_extensions.dart
extension ContextExtensions on BuildContext {
  AppLocalizations get l10n => AppLocalizations.of(this)!;
}

// Usage
Text(context.l10n.save)
```

## ICU Message Syntax

### Plurals

```json
{
  "cartItems": "{count, plural, =0{Cart is empty} =1{1 item in cart} other{{count} items in cart}}"
}
```

### Select (Gender, Categories)

```json
{
  "greeting": "{gender, select, male{Mr. {name}} female{Ms. {name}} other{{name}}}"
}
```

## Language Switching

```dart
class LocaleProvider extends ChangeNotifier {
  Locale _locale = const Locale('en');
  Locale get locale => _locale;

  void setLocale(Locale locale) {
    _locale = locale;
    notifyListeners();
  }
}

// In MaterialApp
MaterialApp(
  locale: localeProvider.locale,
  localizationsDelegates: AppLocalizations.localizationsDelegates,
  supportedLocales: AppLocalizations.supportedLocales,
)
```

Persist the choice:

```dart
// Save
await prefs.setString('locale', locale.languageCode);

// Load on startup
final saved = prefs.getString('locale');
if (saved != null) localeProvider.setLocale(Locale(saved));
```

## RTL Support

Flutter handles RTL automatically for RTL locales. Use directional properties:

```dart
// Use start/end instead of left/right
Padding(
  padding: EdgeInsetsDirectional.only(start: 16, end: 8),
  child: child,
)

// Directional alignment
Align(
  alignment: AlignmentDirectional.centerStart,
  child: child,
)

// Text direction
Text(
  'مرحبا',
  textDirection: TextDirection.rtl,
)
```

## Number and Date Formatting

```dart
import 'package:intl/intl.dart';

// Currency
final currency = NumberFormat.currency(locale: 'en_US', symbol: '\$');
currency.format(19.99); // "$19.99"

// Date
final dateFormat = DateFormat.yMMMMd('en_US');
dateFormat.format(DateTime.now()); // "March 12, 2026"

// Percentage
final percent = NumberFormat.percentPattern('en_US');
percent.format(0.42); // "42%"
```

## ARB Key Naming Convention

Use `featureName_context` for organized keys:

```json
{
  "home_title": "Home",
  "home_subtitle": "Welcome back",
  "settings_title": "Settings",
  "settings_language": "Language",
  "auth_loginButton": "Log In",
  "auth_signupButton": "Sign Up",
  "common_save": "Save",
  "common_cancel": "Cancel"
}
```

## Rules

- Use Flutter's built-in `gen-l10n` — it's type-safe and compile-checked
- Run `flutter gen-l10n` (or `flutter pub get`) after modifying ARB files
- Use ICU message syntax for plurals and selects — don't write conditional logic in widgets
- Use `EdgeInsetsDirectional` and `AlignmentDirectional` for RTL support — not `EdgeInsets` with left/right
- Persist the user's language choice — don't ask every launch
- Use the `context.l10n` extension for cleaner access
- Keep ARB keys organized with `feature_context` naming
- Test with a long language (German) and an RTL language (Arabic) to catch layout issues
