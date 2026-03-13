---
name: styling
description: When setting up theming, design system, colors, typography, or Material 3. Use when the user says "theme," "Material 3," "styling," "design tokens," "dark mode," "dynamic color," or "typography."
metadata:
  version: 1.0.0
  platform: jetpack-compose
---

# Styling -- Material 3 Theming

Setting up a design system with Material 3, dynamic color, custom tokens, and dark mode support.

## Material 3 Theme Setup

```kotlin
// core/designsystem/theme/Theme.kt
private val LightColorScheme = lightColorScheme(
    primary = Color(0xFF1B6D3D),
    onPrimary = Color.White,
    primaryContainer = Color(0xFFA3F5BA),
    onPrimaryContainer = Color(0xFF00210E),
    secondary = Color(0xFF4F6354),
    onSecondary = Color.White,
    background = Color(0xFFFBFDF7),
    onBackground = Color(0xFF1A1C19),
    surface = Color(0xFFFBFDF7),
    onSurface = Color(0xFF1A1C19),
    error = Color(0xFFBA1A1A),
    onError = Color.White
)

private val DarkColorScheme = darkColorScheme(
    primary = Color(0xFF88D9A0),
    onPrimary = Color(0xFF00391B),
    primaryContainer = Color(0xFF00522B),
    onPrimaryContainer = Color(0xFFA3F5BA),
    secondary = Color(0xFFB7CCB9),
    onSecondary = Color(0xFF233527),
    background = Color(0xFF1A1C19),
    onBackground = Color(0xFFE2E3DD),
    surface = Color(0xFF1A1C19),
    onSurface = Color(0xFFE2E3DD),
    error = Color(0xFFFFB4AB),
    onError = Color(0xFF690005)
)

@Composable
fun MyAppTheme(
    darkTheme: Boolean = isSystemInDarkTheme(),
    dynamicColor: Boolean = true,
    content: @Composable () -> Unit
) {
    val colorScheme = when {
        dynamicColor && Build.VERSION.SDK_INT >= Build.VERSION_CODES.S -> {
            val context = LocalContext.current
            if (darkTheme) dynamicDarkColorScheme(context)
            else dynamicLightColorScheme(context)
        }
        darkTheme -> DarkColorScheme
        else -> LightColorScheme
    }

    MaterialTheme(
        colorScheme = colorScheme,
        typography = AppTypography,
        shapes = AppShapes,
        content = content
    )
}
```

Dynamic color (Material You) uses the wallpaper-extracted palette on Android 12+. The static schemes serve as fallback on older devices.

## Typography

```kotlin
// core/designsystem/theme/Type.kt
val AppTypography = Typography(
    displayLarge = TextStyle(
        fontFamily = FontFamily.Default,
        fontWeight = FontWeight.Normal,
        fontSize = 57.sp,
        lineHeight = 64.sp,
        letterSpacing = (-0.25).sp
    ),
    headlineMedium = TextStyle(
        fontFamily = FontFamily.Default,
        fontWeight = FontWeight.SemiBold,
        fontSize = 28.sp,
        lineHeight = 36.sp
    ),
    titleLarge = TextStyle(
        fontFamily = FontFamily.Default,
        fontWeight = FontWeight.Medium,
        fontSize = 22.sp,
        lineHeight = 28.sp
    ),
    bodyLarge = TextStyle(
        fontFamily = FontFamily.Default,
        fontWeight = FontWeight.Normal,
        fontSize = 16.sp,
        lineHeight = 24.sp,
        letterSpacing = 0.5.sp
    ),
    labelMedium = TextStyle(
        fontFamily = FontFamily.Default,
        fontWeight = FontWeight.Medium,
        fontSize = 12.sp,
        lineHeight = 16.sp,
        letterSpacing = 0.5.sp
    )
)
```

Use custom fonts by loading them with `Font()`:

```kotlin
val InterFontFamily = FontFamily(
    Font(R.font.inter_regular, FontWeight.Normal),
    Font(R.font.inter_medium, FontWeight.Medium),
    Font(R.font.inter_semibold, FontWeight.SemiBold),
    Font(R.font.inter_bold, FontWeight.Bold)
)
```

Then replace `FontFamily.Default` with `InterFontFamily` in the Typography definition.

## Shapes

```kotlin
// core/designsystem/theme/Shape.kt
val AppShapes = Shapes(
    extraSmall = RoundedCornerShape(4.dp),
    small = RoundedCornerShape(8.dp),
    medium = RoundedCornerShape(12.dp),
    large = RoundedCornerShape(16.dp),
    extraLarge = RoundedCornerShape(28.dp)
)
```

## Custom Design Tokens via CompositionLocal

For brand-specific tokens that go beyond Material 3's color scheme, define custom colors with CompositionLocal:

```kotlin
// core/designsystem/theme/ExtendedColors.kt
data class ExtendedColors(
    val success: Color = Color(0xFF2E7D32),
    val onSuccess: Color = Color.White,
    val warning: Color = Color(0xFFED6C02),
    val onWarning: Color = Color.White,
    val info: Color = Color(0xFF0288D1),
    val onInfo: Color = Color.White,
    val caution: Color = Color(0xFFF9A825),
    val onCaution: Color = Color(0xFF1A1C19)
)

val LocalExtendedColors = staticCompositionLocalOf { ExtendedColors() }
```

Provide them in the theme:

```kotlin
@Composable
fun MyAppTheme(
    darkTheme: Boolean = isSystemInDarkTheme(),
    content: @Composable () -> Unit
) {
    val extendedColors = if (darkTheme) {
        ExtendedColors(
            success = Color(0xFF66BB6A),
            onSuccess = Color(0xFF003910),
            warning = Color(0xFFFFB74D),
            onWarning = Color(0xFF3E2600)
        )
    } else {
        ExtendedColors()
    }

    CompositionLocalProvider(LocalExtendedColors provides extendedColors) {
        MaterialTheme(
            colorScheme = if (darkTheme) DarkColorScheme else LightColorScheme,
            typography = AppTypography,
            shapes = AppShapes,
            content = content
        )
    }
}

// Access anywhere in the Compose tree
object ExtendedTheme {
    val colors: ExtendedColors
        @Composable get() = LocalExtendedColors.current
}
```

Usage:

```kotlin
@Composable
fun SuccessBanner(message: String) {
    Surface(
        color = ExtendedTheme.colors.success,
        contentColor = ExtendedTheme.colors.onSuccess,
        shape = MaterialTheme.shapes.medium
    ) {
        Text(
            text = message,
            modifier = Modifier.padding(16.dp),
            style = MaterialTheme.typography.bodyLarge
        )
    }
}
```

## Dark Mode

`isSystemInDarkTheme()` reads the system setting. To let users override, store a preference and pass it to the theme:

```kotlin
enum class ThemeMode { LIGHT, DARK, SYSTEM }

@Composable
fun MyAppTheme(
    themeMode: ThemeMode = ThemeMode.SYSTEM,
    content: @Composable () -> Unit
) {
    val darkTheme = when (themeMode) {
        ThemeMode.LIGHT -> false
        ThemeMode.DARK -> true
        ThemeMode.SYSTEM -> isSystemInDarkTheme()
    }
    // ... rest of theme setup
}
```

## Using Theme Values in Composables

Always reference theme tokens, never hardcode colors or text styles:

```kotlin
@Composable
fun ItemCard(title: String, subtitle: String) {
    Card(
        colors = CardDefaults.cardColors(
            containerColor = MaterialTheme.colorScheme.surfaceVariant
        ),
        shape = MaterialTheme.shapes.medium
    ) {
        Column(modifier = Modifier.padding(16.dp)) {
            Text(
                text = title,
                style = MaterialTheme.typography.titleMedium,
                color = MaterialTheme.colorScheme.onSurfaceVariant
            )
            Text(
                text = subtitle,
                style = MaterialTheme.typography.bodyMedium,
                color = MaterialTheme.colorScheme.onSurfaceVariant.copy(alpha = 0.7f)
            )
        }
    }
}
```

## Rules

- Always define both light and dark color schemes -- do not ship a light-only app
- Use `dynamicColorScheme` on Android 12+ for Material You, with static schemes as fallback
- Reference `MaterialTheme.colorScheme`, `MaterialTheme.typography`, and `MaterialTheme.shapes` -- never hardcode color hex values or font sizes in composables
- Wrap the entire app in a single `MyAppTheme {}` at the root -- do not re-apply the theme in child composables
- Use CompositionLocal for custom design tokens that extend Material 3, not for replacing it
- Use `staticCompositionLocalOf` for values that rarely change (design tokens) and `compositionLocalOf` for values that change frequently
- Keep theme files in a shared `core/designsystem` module so all features reference the same tokens
- Generate Material 3 color schemes using the Material Theme Builder tool rather than picking colors manually
