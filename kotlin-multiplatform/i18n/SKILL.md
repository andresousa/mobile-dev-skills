---
name: i18n
description: When implementing internationalization in KMP. Use when the user says "i18n," "localization," "translation," "moko-resources," "string resources," or "locale."
metadata:
  version: 1.0.0
  platform: kotlin-multiplatform
---

# Internationalization

KMP has three viable i18n approaches. Compose Multiplatform Resources (official since CMP 1.6+) uses XML strings in `composeResources/values-{locale}/` directories. Moko-resources is a mature community library that works with both Compose and native UI and supports dynamic locale switching. Lyricist takes a type-safe approach using Kotlin data classes instead of XML.

## Compose Multiplatform Resources (Official, Recommended)

Built into Compose Multiplatform since 1.6. Shared resources (strings, images, fonts) live in the shared module.

### File Structure

```
shared/
  src/
    commonMain/
      composeResources/
        values/
          strings.xml          # Default language (English)
        values-pt/
          strings.xml          # Portuguese
        values-es/
          strings.xml          # Spanish
        values-fr/
          strings.xml          # French
```

### String Resource Files

```xml
<!-- composeResources/values/strings.xml (default) -->
<resources>
    <string name="app_name">My App</string>
    <string name="welcome_message">Welcome, %s!</string>
    <string name="item_count">%d items found</string>
    <string name="settings">Settings</string>
    <string name="subscribe_title">Go Premium</string>
    <string name="subscribe_body">Unlock all features for %s/month</string>
</resources>

<!-- composeResources/values-pt/strings.xml -->
<resources>
    <string name="app_name">Meu App</string>
    <string name="welcome_message">Bem-vindo, %s!</string>
    <string name="item_count">%d itens encontrados</string>
    <string name="settings">Definicoes</string>
    <string name="subscribe_title">Seja Premium</string>
    <string name="subscribe_body">Desbloqueie tudo por %s/mes</string>
</resources>
```

### Usage in Compose

```kotlin
// Auto-generated Res class
@Composable
fun HomeScreen(userName: String) {
    Column {
        Text(stringResource(Res.string.welcome_message, userName))
        Text(stringResource(Res.string.settings))
    }
}

// Plurals
@Composable
fun ItemCount(count: Int) {
    Text(pluralStringResource(Res.plurals.items, count, count))
}
```

### Non-Composable Context

```kotlin
// For ViewModels or non-Compose code
suspend fun getFormattedTitle(): String {
    return getString(Res.string.subscribe_title)
}
```

## Moko-Resources (Mature Community Library)

Well-established KMP resource library by IceRock. Works with both Compose and platform-native UI (SwiftUI, UIKit). Supports dynamic locale switching at runtime.

### Setup

```kotlin
// Dependencies
commonMain.dependencies {
    implementation("dev.icerock.moko:resources:0.24.4")
    implementation("dev.icerock.moko:resources-compose:0.24.4")
}

// build.gradle.kts
plugins {
    id("dev.icerock.mobile.multiplatform-resources") version "0.24.4"
}

multiplatformResources {
    resourcesPackage.set("com.example.app")
}
```

### File Structure

```
shared/
  src/
    commonMain/
      moko-resources/
        base/
          strings.xml       # Default (English)
        pt/
          strings.xml       # Portuguese
        es/
          strings.xml       # Spanish
```

### String Definitions

```xml
<!-- moko-resources/base/strings.xml -->
<resources>
    <string name="welcome">Welcome</string>
    <string name="greeting">Hello, %s!</string>
    <plural name="items_count">
        <item quantity="one">%d item</item>
        <item quantity="other">%d items</item>
    </plural>
</resources>
```

### Usage

```kotlin
// In Compose -- generated MR class
@Composable
fun Greeting(name: String) {
    Text(stringResource(MR.strings.greeting, name))
}

// In non-Compose shared code (ViewModel)
val welcomeText: StringDesc = StringDesc.Resource(MR.strings.welcome)
val itemsText: StringDesc = StringDesc.PluralFormatted(MR.plurals.items_count, count, count)

// StringDesc resolves to platform string:
// Android: stringDesc.toString(context)
// iOS: stringDesc.localized()
```

### Dynamic Locale Switching

```kotlin
// Switch locale at runtime
StringDesc.localeType = StringDesc.LocaleType.Custom("pt")

// Compose integration
@Composable
fun LocaleAwareApp() {
    val locale = remember { mutableStateOf("en") }

    LaunchedEffect(locale.value) {
        StringDesc.localeType = StringDesc.LocaleType.Custom(locale.value)
    }
    // Recomposes when locale changes
}
```

## Lyricist (Type-Safe Kotlin Data Classes)

No XML at all. Strings are Kotlin objects with compile-time type safety and lambda-based formatting.

### Setup

```kotlin
commonMain.dependencies {
    implementation("cafe.adriel.lyricist:lyricist:1.7.0")
}
```

### Define Strings as Kotlin Objects

```kotlin
data class Strings(
    val appName: String,
    val welcome: (name: String) -> String,
    val itemCount: (count: Int) -> String,
    val settings: String
)

val EnStrings = Strings(
    appName = "My App",
    welcome = { name -> "Welcome, $name!" },
    itemCount = { count -> "$count items" },
    settings = "Settings"
)

val PtStrings = Strings(
    appName = "Meu App",
    welcome = { name -> "Bem-vindo, $name!" },
    itemCount = { count -> "$count itens" },
    settings = "Definicoes"
)

// CompositionLocal provider
val LocalStrings = staticCompositionLocalOf { EnStrings }

@Composable
fun ProvideStrings(
    locale: String = "en",
    content: @Composable () -> Unit
) {
    val strings = when (locale) {
        "pt" -> PtStrings
        "es" -> EsStrings
        else -> EnStrings
    }
    CompositionLocalProvider(LocalStrings provides strings) {
        content()
    }
}

// Usage
@Composable
fun HomeScreen(userName: String) {
    val strings = LocalStrings.current
    Text(strings.welcome(userName))
    Text(strings.settings)
}
```

## Locale Detection (Shared)

```kotlin
// commonMain
expect fun getDeviceLocale(): String

// androidMain
actual fun getDeviceLocale(): String {
    return Locale.getDefault().language
}

// iosMain
actual fun getDeviceLocale(): String {
    return NSLocale.currentLocale.languageCode
}
```

## Comparison

| Feature | CMP Resources (Official) | Moko-Resources | Lyricist |
|---------|------------------------|----------------|----------|
| Maintainer | JetBrains | IceRock | Community |
| String format | XML (Android-style) | XML (Android-style) | Kotlin objects |
| Type safety | Generated Res class | Generated MR class | Full (compile-time) |
| Plurals | Yes | Yes | Manual |
| Non-Compose support | getString() | StringDesc | Manual |
| Images/Fonts | Yes | Yes | No (strings only) |
| Dynamic locale | System-driven | StringDesc.localeType | CompositionLocal |
| Maturity | Growing (2024+) | Very mature | Moderate |

## Rules

- Use Compose Multiplatform Resources for new projects -- it is official and well-integrated with CMP 1.6+
- Use moko-resources when you need native UI support (SwiftUI, UIKit) or dynamic locale switching at runtime
- Use Lyricist when you want full compile-time type safety and no XML files
- Always externalize strings -- even for single-language apps, so localization can be added later
- Use plural resources -- never manually concatenate a count with a string
- Keep keys consistent -- use snake_case and group by feature
- Test with RTL languages (Arabic, Hebrew) to catch layout issues early
- Use expect/actual for locale detection so each platform resolves its own system locale
