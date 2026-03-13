---
name: android-views-styling
description: |
  XML themes and styles with Material Design 3, M3 color roles, DayNight theme, custom widget
  styles, ThemeOverlay, dynamic colors (Material You), and night mode programmatic control.
  Trigger: theme, style, Material Design, dark mode, night mode, dynamic colors, typography,
  color scheme, shape, MDC, Material 3, XML theme, ThemeOverlay, Material You
metadata:
  version: 1.0.0
  platform: android-views
  category: styling
---

# Styling -- Material Design 3, Themes, Night Mode, Dynamic Colors

## Dependencies

```kotlin
// build.gradle.kts
dependencies {
    implementation("com.google.android.material:material:1.12.0")
}
```

## Theme Setup

### res/values/themes.xml (Light)

```xml
<resources>
    <style name="Theme.MyApp" parent="Theme.Material3.DayNight.NoActionBar">
        <!-- Color scheme -->
        <item name="colorPrimary">@color/md_theme_light_primary</item>
        <item name="colorOnPrimary">@color/md_theme_light_onPrimary</item>
        <item name="colorPrimaryContainer">@color/md_theme_light_primaryContainer</item>
        <item name="colorOnPrimaryContainer">@color/md_theme_light_onPrimaryContainer</item>
        <item name="colorSecondary">@color/md_theme_light_secondary</item>
        <item name="colorOnSecondary">@color/md_theme_light_onSecondary</item>
        <item name="colorSecondaryContainer">@color/md_theme_light_secondaryContainer</item>
        <item name="colorOnSecondaryContainer">@color/md_theme_light_onSecondaryContainer</item>
        <item name="colorTertiary">@color/md_theme_light_tertiary</item>
        <item name="colorOnTertiary">@color/md_theme_light_onTertiary</item>
        <item name="colorError">@color/md_theme_light_error</item>
        <item name="colorOnError">@color/md_theme_light_onError</item>
        <item name="colorSurface">@color/md_theme_light_surface</item>
        <item name="colorOnSurface">@color/md_theme_light_onSurface</item>
        <item name="colorSurfaceVariant">@color/md_theme_light_surfaceVariant</item>
        <item name="colorOnSurfaceVariant">@color/md_theme_light_onSurfaceVariant</item>
        <item name="colorOutline">@color/md_theme_light_outline</item>
        <item name="android:colorBackground">@color/md_theme_light_background</item>
        <item name="colorOnBackground">@color/md_theme_light_onBackground</item>

        <!-- Status bar / navigation bar -->
        <item name="android:statusBarColor">@android:color/transparent</item>
        <item name="android:navigationBarColor">@android:color/transparent</item>
        <item name="android:windowLightStatusBar">true</item>

        <!-- Default widget styles -->
        <item name="materialButtonStyle">@style/Widget.MyApp.Button</item>
        <item name="textInputStyle">@style/Widget.MyApp.TextInput</item>
        <item name="materialCardViewStyle">@style/Widget.MyApp.Card</item>

        <!-- Typography -->
        <item name="textAppearanceDisplayLarge">@style/TextAppearance.MyApp.DisplayLarge</item>
        <item name="textAppearanceHeadlineMedium">@style/TextAppearance.MyApp.HeadlineMedium</item>
        <item name="textAppearanceBodyLarge">@style/TextAppearance.MyApp.BodyLarge</item>
    </style>
</resources>
```

### res/values-night/themes.xml (Dark)

```xml
<resources>
    <style name="Theme.MyApp" parent="Theme.Material3.DayNight.NoActionBar">
        <item name="colorPrimary">@color/md_theme_dark_primary</item>
        <item name="colorOnPrimary">@color/md_theme_dark_onPrimary</item>
        <!-- ... mirror all color attributes with dark values ... -->
        <item name="android:statusBarColor">@android:color/transparent</item>
        <item name="android:navigationBarColor">@android:color/transparent</item>
        <item name="android:windowLightStatusBar">false</item>
    </style>
</resources>
```

## Color Resources with Material Theme Builder

Use the Material Theme Builder (m3.material.io/theme-builder) to generate color XML files from a seed color.

```xml
<!-- res/values/colors.xml -->
<resources>
    <color name="md_theme_light_primary">#6750A4</color>
    <color name="md_theme_light_onPrimary">#FFFFFF</color>
    <color name="md_theme_light_primaryContainer">#EADDFF</color>
    <!-- ... 20+ color roles ... -->

    <color name="md_theme_dark_primary">#D0BCFF</color>
    <color name="md_theme_dark_onPrimary">#381E72</color>
    <!-- ... dark variants ... -->

    <!-- Custom app colors (semantic, not raw hex in layouts) -->
    <color name="color_success">#2E7D32</color>
    <color name="color_warning">#F57F17</color>
</resources>
```

## Typography

```xml
<!-- res/values/type.xml -->
<resources>
    <style name="TextAppearance.MyApp.DisplayLarge" parent="TextAppearance.Material3.DisplayLarge">
        <item name="fontFamily">@font/inter_bold</item>
        <item name="android:textSize">57sp</item>
        <item name="android:lineHeight">64sp</item>
    </style>

    <style name="TextAppearance.MyApp.HeadlineMedium" parent="TextAppearance.Material3.HeadlineMedium">
        <item name="fontFamily">@font/inter_semibold</item>
    </style>

    <style name="TextAppearance.MyApp.BodyLarge" parent="TextAppearance.Material3.BodyLarge">
        <item name="fontFamily">@font/inter_regular</item>
        <item name="android:textSize">16sp</item>
        <item name="android:lineHeight">24sp</item>
    </style>

    <style name="TextAppearance.MyApp.LabelSmall" parent="TextAppearance.Material3.LabelSmall">
        <item name="fontFamily">@font/inter_medium</item>
        <item name="android:textAllCaps">false</item>
    </style>
</resources>
```

## Custom Widget Styles

```xml
<!-- res/values/styles.xml -->
<resources>
    <!-- Button with rounded corners -->
    <style name="Widget.MyApp.Button" parent="Widget.Material3.Button">
        <item name="cornerRadius">12dp</item>
        <item name="android:paddingStart">24dp</item>
        <item name="android:paddingEnd">24dp</item>
        <item name="android:minHeight">48dp</item>
    </style>

    <style name="Widget.MyApp.Button.Outlined" parent="Widget.Material3.Button.OutlinedButton">
        <item name="cornerRadius">12dp</item>
        <item name="strokeColor">?attr/colorOutline</item>
    </style>

    <!-- TextInputLayout -->
    <style name="Widget.MyApp.TextInput" parent="Widget.Material3.TextInputLayout.OutlinedBox">
        <item name="boxCornerRadiusTopStart">12dp</item>
        <item name="boxCornerRadiusTopEnd">12dp</item>
        <item name="boxCornerRadiusBottomStart">12dp</item>
        <item name="boxCornerRadiusBottomEnd">12dp</item>
        <item name="hintTextAppearance">@style/TextAppearance.MyApp.LabelSmall</item>
    </style>

    <!-- Card -->
    <style name="Widget.MyApp.Card" parent="Widget.Material3.CardView.Elevated">
        <item name="cardCornerRadius">16dp</item>
        <item name="cardElevation">2dp</item>
        <item name="contentPadding">16dp</item>
    </style>

    <!-- Shape for all medium components -->
    <style name="ShapeAppearance.MyApp.Medium" parent="ShapeAppearance.Material3.MediumComponent">
        <item name="cornerFamily">rounded</item>
        <item name="cornerSize">12dp</item>
    </style>
</resources>
```

## Using Styles in Layouts

```xml
<com.google.android.material.button.MaterialButton
    style="@style/Widget.MyApp.Button"
    android:layout_width="match_parent"
    android:layout_height="wrap_content"
    android:text="@string/save" />

<!-- Reference theme attributes with ?attr/ -->
<TextView
    android:layout_width="wrap_content"
    android:layout_height="wrap_content"
    android:textAppearance="?attr/textAppearanceBodyLarge"
    android:textColor="?attr/colorOnSurface" />

<!-- Use ThemeOverlay for one-off color changes -->
<com.google.android.material.button.MaterialButton
    style="@style/Widget.Material3.Button"
    android:layout_width="wrap_content"
    android:layout_height="wrap_content"
    android:theme="@style/ThemeOverlay.MyApp.ErrorButton"
    android:text="@string/delete" />
```

```xml
<style name="ThemeOverlay.MyApp.ErrorButton" parent="">
    <item name="colorPrimary">?attr/colorError</item>
    <item name="colorOnPrimary">?attr/colorOnError</item>
</style>
```

## Dynamic Colors (Android 12+)

```kotlin
@HiltAndroidApp
class App : Application() {
    override fun onCreate() {
        super.onCreate()
        // Apply user's wallpaper-based color scheme
        DynamicColors.applyToActivitiesIfAvailable(this)
    }
}

// Or per-activity control
class MainActivity : AppCompatActivity() {
    override fun onCreate(savedInstanceState: Bundle?) {
        DynamicColors.applyToActivityIfAvailable(this)
        super.onCreate(savedInstanceState)
    }
}
```

## Night Mode Programmatic Control

```kotlin
object ThemeManager {
    private const val PREF_THEME = "theme_mode"

    fun applyTheme(mode: Int) {
        AppCompatDelegate.setDefaultNightMode(mode)
    }

    fun getThemeMode(prefs: SharedPreferences): Int =
        prefs.getInt(PREF_THEME, AppCompatDelegate.MODE_NIGHT_FOLLOW_SYSTEM)

    fun setThemeMode(prefs: SharedPreferences, mode: Int) {
        prefs.edit { putInt(PREF_THEME, mode) }
        applyTheme(mode)
    }
}

// In settings UI
binding.themeGroup.addOnButtonCheckedListener { _, checkedId, isChecked ->
    if (!isChecked) return@addOnButtonCheckedListener
    val mode = when (checkedId) {
        R.id.btnLight -> AppCompatDelegate.MODE_NIGHT_NO
        R.id.btnDark -> AppCompatDelegate.MODE_NIGHT_YES
        else -> AppCompatDelegate.MODE_NIGHT_FOLLOW_SYSTEM
    }
    ThemeManager.setThemeMode(prefs, mode)
}
```

## Custom Attributes for Reusable Components

```xml
<!-- res/values/attrs.xml -->
<resources>
    <declare-styleable name="StatusBadge">
        <attr name="badgeStatus" format="enum">
            <enum name="active" value="0" />
            <enum name="inactive" value="1" />
            <enum name="pending" value="2" />
        </attr>
        <attr name="badgeText" format="string" />
    </declare-styleable>
</resources>
```

```kotlin
class StatusBadge @JvmOverloads constructor(
    context: Context,
    attrs: AttributeSet? = null,
    defStyleAttr: Int = 0
) : MaterialTextView(context, attrs, defStyleAttr) {

    init {
        context.obtainStyledAttributes(attrs, R.styleable.StatusBadge).use { ta ->
            val status = ta.getInt(R.styleable.StatusBadge_badgeStatus, 0)
            val text = ta.getString(R.styleable.StatusBadge_badgeText)
            applyStatus(status, text)
        }
    }

    private fun applyStatus(status: Int, text: String?) {
        this.text = text
        val (bgColor, textColor) = when (status) {
            0 -> R.color.color_success to android.R.color.white
            1 -> R.color.md_theme_light_error to android.R.color.white
            else -> R.color.color_warning to android.R.color.black
        }
        setBackgroundColor(context.getColor(bgColor))
        setTextColor(context.getColor(textColor))
    }
}
```

## Rules

- DO use `?attr/colorPrimary` (theme attributes) instead of `@color/` in layouts -- this ensures dark mode works automatically.
- DO use Material Theme Builder to generate color palettes -- manual color picking leads to accessibility failures.
- DO use `DayNight` theme parent to get automatic light/dark switching.
- DO define custom widget styles and set them as defaults in the theme -- avoids repeating style attributes in every layout.
- DO use `ThemeOverlay` for one-off color overrides on specific widgets rather than creating new full themes.
- DO use `android:textAppearance` for text styling (not `android:textStyle` + `android:textSize` separately).
- DO apply `DynamicColors.applyToActivitiesIfAvailable()` in `Application.onCreate()` for Material You on Android 12+.
- DON'T hardcode color hex values in layouts -- always reference `@color/` or `?attr/` resources.
- DON'T use `android:theme` on every widget -- it creates new theme wrappers and impacts performance. Use it sparingly.
- DON'T skip the `-night` resource qualifier. If you define a color in `values/`, define its dark variant in `values-night/`.
- DON'T use deprecated `colorAccent` -- use M3 color roles (`colorPrimary`, `colorSecondary`, `colorTertiary`).
- DON'T mix AppCompat theme parents with Material3 theme parents -- stick with `Theme.Material3.DayNight`.
