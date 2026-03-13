---
name: i18n
description: When implementing internationalization, localization, or multi-language support. Use when the user says "i18n," "localization," "strings.xml," "translation," "RTL," "locale," or "multilingual."
metadata:
  version: 1.0.0
  platform: jetpack-compose
---

# Internationalization

All user-facing text goes in `strings.xml`. Never hardcode strings in Kotlin or XML layouts. Android handles locale resolution automatically when resources are organized correctly.

## strings.xml Structure

Resource files live in `res/values-<locale>/strings.xml`. The default `res/values/strings.xml` is the fallback when no locale-specific file matches.

```xml
<!-- res/values/strings.xml (default, English) -->
<resources>
    <string name="app_name">MyApp</string>
    <string name="welcome_message">Welcome, %1$s!</string>
    <string name="item_count">%1$d items</string>

    <!-- Plurals for quantity-dependent strings -->
    <plurals name="photos_count">
        <item quantity="one">%1$d photo</item>
        <item quantity="other">%1$d photos</item>
    </plurals>

    <!-- String arrays for fixed lists -->
    <string-array name="sort_options">
        <item>Newest first</item>
        <item>Oldest first</item>
        <item>Most popular</item>
    </string-array>
</resources>
```

```xml
<!-- res/values-pt/strings.xml (Portuguese) -->
<resources>
    <string name="app_name">MeuApp</string>
    <string name="welcome_message">Bem-vindo, %1$s!</string>
    <string name="item_count">%1$d itens</string>

    <plurals name="photos_count">
        <item quantity="one">%1$d foto</item>
        <item quantity="other">%1$d fotos</item>
    </plurals>
</resources>
```

Use positional format specifiers (`%1$s`, `%2$d`) instead of plain `%s` so translators can reorder arguments for languages with different word order.

## Compose Usage

Use `stringResource` and `pluralStringResource` in composables. These resolve the correct string for the current locale automatically.

```kotlin
@Composable
fun WelcomeScreen(userName: String, photoCount: Int) {
    Column {
        Text(stringResource(R.string.welcome_message, userName))

        Text(
            pluralStringResource(
                R.plurals.photos_count,
                photoCount,
                photoCount
            )
        )
    }
}
```

For string arrays:

```kotlin
val sortOptions = stringArrayResource(R.array.sort_options)
```

Never call `context.getString()` inside a composable. Use `stringResource` so the composable recomposes when the locale changes.

## Per-App Language Preferences

Android 13 (API 33) introduced per-app language preferences in system settings. Users can set a different language for each app without changing the system locale.

### locale_config.xml

Declare supported locales so the system knows which languages to show in per-app settings:

```xml
<!-- res/xml/locale_config.xml -->
<locale-config xmlns:android="http://schemas.android.com/apk/res/android">
    <locale android:name="en" />
    <locale android:name="pt" />
    <locale android:name="es" />
    <locale android:name="fr" />
    <locale android:name="de" />
    <locale android:name="ar" />
</locale-config>
```

Reference it in the manifest:

```xml
<application
    android:localeConfig="@xml/locale_config"
    ... >
```

### In-App Language Picker (backward compatible)

For devices below Android 13, use `AppCompatDelegate.setApplicationLocales` to change the language from within the app:

```kotlin
fun changeLanguage(languageTag: String) {
    val locale = LocaleListCompat.forLanguageTags(languageTag)
    AppCompatDelegate.setApplicationLocales(locale)
}

// Usage
changeLanguage("pt")   // Portuguese
changeLanguage("es")   // Spanish
changeLanguage("ar")   // Arabic (RTL)
```

This works on all API levels when using AppCompat 1.6+. On Android 13+, it delegates to the system per-app language setting. On older versions, it handles the locale change internally.

## RTL Support

Enable RTL support in the manifest and use directional attributes instead of left/right throughout the app.

```xml
<application
    android:supportsRtl="true"
    ... >
```

In Compose, use `start` and `end` instead of `left` and `right` for padding and alignment:

```kotlin
// Correct -- adapts to RTL
Modifier.padding(start = 16.dp, end = 8.dp)

// Wrong -- does not adapt to RTL
Modifier.padding(left = 16.dp, right = 8.dp)
```

For conditional layout based on direction:

```kotlin
val layoutDirection = LocalLayoutDirection.current

Row(
    horizontalArrangement = if (layoutDirection == LayoutDirection.Rtl)
        Arrangement.End else Arrangement.Start
) {
    // Content
}
```

Icons that have directional meaning (arrows, progress indicators) need to be mirrored for RTL:

```kotlin
Icon(
    imageVector = Icons.AutoMirrored.Filled.ArrowBack,
    contentDescription = stringResource(R.string.navigate_back)
)
```

Use the `AutoMirrored` icon variants from Material Icons. They flip automatically for RTL locales.

## ICU MessageFormat

For complex messages involving gender, plural categories, and selection logic beyond what Android plurals support, use ICU MessageFormat (available from API 24+).

```kotlin
import android.icu.text.MessageFormat

val pattern = "{0} {0, choice, 0#has no photos|1#has one photo|1<has {0} photos}"
val message = MessageFormat.format(pattern, arrayOf(count))
```

For API levels below 24, use the `com.ibm.icu:icu4j` library as a fallback.

## Testing with Pseudolocales

Android provides two pseudolocales for testing i18n without actual translations:

- **en-XA**: Adds accents and padding to strings (e.g., "[Welcome]" becomes "[Welcooome]"). Reveals hardcoded strings and layout issues with longer text.
- **ar-XB**: Reverses strings and forces RTL layout. Reveals RTL layout issues without needing real Arabic translations.

Enable pseudolocales in build config:

```kotlin
// build.gradle.kts
android {
    buildTypes {
        debug {
            isPseudoLocalesEnabled = true
        }
    }
}
```

Then select the pseudolocale in the device's language settings. Any string that appears without accents or without reversal is hardcoded and needs to be moved to `strings.xml`.

## Rules

- Never hardcode user-facing strings in Kotlin or XML layouts -- always use strings.xml
- Use positional format specifiers (%1$s, %2$d) for all parameterized strings
- Use `stringResource` in composables, never `context.getString()`
- Use `pluralStringResource` for quantity-dependent text -- do not write your own plural logic
- Declare supported locales in locale_config.xml for per-app language settings
- Use `start`/`end` instead of `left`/`right` for all directional padding and alignment
- Set `android:supportsRtl="true"` in the manifest
- Use `AutoMirrored` icon variants for directional icons
- Test with en-XA and ar-XB pseudolocales to catch hardcoded strings and RTL issues
- Keep string keys descriptive and scoped (e.g., `login_button_submit` not `submit`)
