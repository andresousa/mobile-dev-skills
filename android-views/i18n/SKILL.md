---
name: i18n
description: When implementing internationalization, localization, or RTL support. Use when the user says "i18n," "internationalization," "localization," "l10n," "string resource," "plurals," "RTL," "right-to-left," "locale," "translation," "language," "per-app language," "format," "locales_config," or "AppCompatDelegate.setApplicationLocales."
metadata:
  version: 1.0.0
  platform: android-views
  category: i18n
---

# Internationalization — Strings, Plurals, RTL, Locale

Use format strings instead of concatenation — word order varies by language. Provide all required plural forms for each target language. Use start/end instead of left/right everywhere. Enable per-app language with locales_config.xml for Android 13+ and AppCompatDelegate for backward compatibility.

## String Resources with Format Args

### res/values/strings.xml (Default / English)

```xml
<resources>
    <string name="app_name">MyApp</string>
    <string name="welcome_message">Welcome, %1$s!</string>
    <string name="item_count">%1$d items</string>
    <string name="price_format">%1$s %2$.2f</string>
    <string name="last_updated">Last updated: %1$s</string>

    <!-- Use format strings, never concatenation -->
    <string name="greeting">Hello, %1$s!</string>

    <!-- HTML formatting -->
    <string name="terms_notice">By continuing, you agree to our &lt;b>Terms&lt;/b> and &lt;b>Privacy Policy&lt;/b>.</string>

    <string-array name="sort_options">
        <item>Name</item>
        <item>Date</item>
        <item>Price</item>
    </string-array>
</resources>
```

### res/values-pt/strings.xml (Portuguese)

```xml
<resources>
    <string name="app_name">MeuApp</string>
    <string name="welcome_message">Bem-vindo, %1$s!</string>
    <string name="item_count">%1$d itens</string>
    <string name="greeting">Ola, %1$s!</string>
</resources>
```

## Plurals with All Quantity Forms

```xml
<!-- res/values/strings.xml -->
<resources>
    <plurals name="items_count">
        <item quantity="zero">No items</item>
        <item quantity="one">%1$d item</item>
        <item quantity="other">%1$d items</item>
    </plurals>

    <plurals name="minutes_ago">
        <item quantity="one">%1$d minute ago</item>
        <item quantity="other">%1$d minutes ago</item>
    </plurals>
</resources>

<!-- res/values-ar/strings.xml (Arabic — needs all six forms) -->
<resources>
    <plurals name="items_count">
        <item quantity="zero">لا عناصر</item>
        <item quantity="one">عنصر واحد</item>
        <item quantity="two">عنصران</item>
        <item quantity="few">%1$d عناصر</item>
        <item quantity="many">%1$d عنصرًا</item>
        <item quantity="other">%1$d عنصر</item>
    </plurals>
</resources>
```

### Using Plurals and Format Strings in Kotlin

```kotlin
// Plurals — pass count twice (once for selection, once for formatting)
val countText = resources.getQuantityString(R.plurals.items_count, count, count)
binding.countLabel.text = countText

// Format strings
binding.welcomeText.text = getString(R.string.welcome_message, userName)
binding.priceText.text = getString(R.string.price_format, currencySymbol, price)
```

## RTL Support — start/end Attributes

### Enable RTL in manifest

```xml
<application
    android:supportsRtl="true"
    ... >
```

### Layout attributes — use start/end instead of left/right

```xml
<!-- BAD -->
<TextView
    android:layout_marginLeft="16dp"
    android:paddingRight="8dp"
    android:drawableLeft="@drawable/icon"
    android:gravity="left" />

<!-- GOOD — automatically mirrors for RTL -->
<TextView
    android:layout_marginStart="16dp"
    android:paddingEnd="8dp"
    app:drawableStartCompat="@drawable/icon"
    android:gravity="start" />
```

### ConstraintLayout RTL

```xml
<TextView
    app:layout_constraintStart_toStartOf="parent"
    app:layout_constraintEnd_toEndOf="parent" />
```

### Drawable autoMirrored

```xml
<!-- res/drawable/ic_arrow_forward.xml -->
<vector xmlns:android="http://schemas.android.com/apk/res/android"
    android:width="24dp"
    android:height="24dp"
    android:viewportWidth="24"
    android:viewportHeight="24"
    android:autoMirrored="true">
    <path
        android:fillColor="@color/icon_color"
        android:pathData="M12,4l-1.41,1.41L16.17,11H4v2h12.17l-5.58,5.59L12,20l8,-8z" />
</vector>
```

### Force LTR for Specific Views

```xml
<!-- Phone numbers, codes should always be LTR -->
<TextView
    android:textDirection="ltr"
    android:layoutDirection="ltr"
    android:text="+1 (555) 123-4567" />
```

### Check Layout Direction Programmatically

```kotlin
val isRtl = ViewCompat.getLayoutDirection(view) == ViewCompat.LAYOUT_DIRECTION_RTL
```

## Per-App Language with locales_config.xml

### AndroidManifest.xml

```xml
<application
    android:localeConfig="@xml/locales_config"
    ... >
```

### res/xml/locales_config.xml

```xml
<?xml version="1.0" encoding="utf-8"?>
<locale-config xmlns:android="http://schemas.android.com/apk/res/android">
    <locale android:name="en" />
    <locale android:name="pt-BR" />
    <locale android:name="es" />
    <locale android:name="ja" />
    <locale android:name="ar" />
    <locale android:name="de" />
</locale-config>
```

### AppCompatDelegate.setApplicationLocales

```kotlin
object LocaleHelper {
    fun setAppLocale(context: Context, languageTag: String) {
        val appLocale = LocaleListCompat.forLanguageTags(languageTag)
        AppCompatDelegate.setApplicationLocales(appLocale)
    }

    fun getCurrentLocale(): Locale {
        val locales = AppCompatDelegate.getApplicationLocales()
        return if (locales.isEmpty) Locale.getDefault()
               else locales[0] ?: Locale.getDefault()
    }
}

class LanguageSettingsFragment : Fragment() {
    private val languages = mapOf(
        "en" to "English",
        "pt-BR" to "Portugues (Brasil)",
        "es" to "Espanol",
        "ja" to "Japanese",
        "ar" to "Arabic"
    )

    private fun onLanguageSelected(languageTag: String) {
        LocaleHelper.setAppLocale(requireContext(), languageTag)
        // Activity recreates automatically
    }
}
```

## Locale-Aware Formatting

```kotlin
object FormatUtils {
    fun formatDate(instant: Instant, context: Context): String {
        val formatter = DateTimeFormatter
            .ofLocalizedDate(FormatStyle.MEDIUM)
            .withLocale(LocaleHelper.getCurrentLocale())
        return instant.atZone(ZoneId.systemDefault()).format(formatter)
    }

    fun formatRelativeTime(instant: Instant): CharSequence =
        DateUtils.getRelativeTimeSpanString(
            instant.toEpochMilli(),
            System.currentTimeMillis(),
            DateUtils.MINUTE_IN_MILLIS,
            DateUtils.FORMAT_ABBREV_RELATIVE
        )

    fun formatNumber(value: Double, locale: Locale = LocaleHelper.getCurrentLocale()): String =
        NumberFormat.getNumberInstance(locale).apply {
            maximumFractionDigits = 2
        }.format(value)

    fun formatCurrency(amount: Double, currencyCode: String): String {
        val format = NumberFormat.getCurrencyInstance(LocaleHelper.getCurrentLocale())
        format.currency = Currency.getInstance(currencyCode)
        return format.format(amount)
    }

    fun formatPercent(value: Double): String =
        NumberFormat.getPercentInstance(LocaleHelper.getCurrentLocale()).format(value)
}
```

## Lint Checks for i18n

```kotlin
// build.gradle.kts
android {
    lint {
        enable += setOf(
            "MissingTranslation",
            "ExtraTranslation",
            "RtlHardcoded",
            "RtlCompat",
            "RtlEnabled"
        )
    }
}
```

### Exclude Strings from Translation

```xml
<string name="app_email" translatable="false">support@example.com</string>
<string name="api_key" translatable="false">abc123</string>
```

## Rules

- DO use `start`/`end` instead of `left`/`right` for all layout attributes — this is the single most important RTL fix.
- DO use format strings (`%1$s`) instead of string concatenation — word order varies by language.
- DO provide all six plural quantity forms for languages that need them (Arabic, Polish, etc.).
- DO use `android:autoMirrored="true"` on directional icons (arrows, navigation) so they flip in RTL.
- DO use `locales_config.xml` for Android 13+ per-app language support.
- DO use `DateTimeFormatter.ofLocalizedDate()` and `NumberFormat` for locale-aware formatting — never hardcode formats.
- DO mark brand names, API keys, and technical strings as `translatable="false"`.
- DO enable `MissingTranslation` and `RtlHardcoded` lint checks.
- DON'T hardcode date formats like `"MM/dd/yyyy"` — this is US-only. Use `FormatStyle.MEDIUM`.
- DON'T assume text length — German text is often 30% longer than English. Use `wrap_content` or flexible layouts.
- DON'T use `textDirection="ltr"` globally — only for genuinely non-directional content like phone numbers.
- DON'T use string resources for plural logic (`if count == 1` in code) — use `<plurals>`. Languages have different plural rules.
- DON'T forget to test with pseudo-locales: enable "Pseudo Locales" in Developer Options to catch hardcoded strings and layout clipping.
