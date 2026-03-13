---
name: styling
description: When setting up shared theming, design tokens, or Material 3 in KMP. Use when the user says "theme," "Material 3," "styling," "design tokens," "MaterialKolor," or "colors."
metadata:
  version: 1.0.0
  platform: kotlin-multiplatform
---

# Styling

Shared theming and design tokens for Kotlin Multiplatform apps using Material 3 and Compose Multiplatform.

## Basic Material 3 Theme Setup

The `MaterialTheme` composable works identically in shared code across all platforms.

```kotlin
// commonMain -- shared theme
@Composable
fun AppTheme(
    darkTheme: Boolean = isSystemInDarkTheme(),
    content: @Composable () -> Unit
) {
    val colorScheme = if (darkTheme) DarkColors else LightColors

    MaterialTheme(
        colorScheme = colorScheme,
        typography = AppTypography,
        shapes = AppShapes,
        content = content
    )
}

private val LightColors = lightColorScheme(
    primary = Color(0xFF6200EE),
    onPrimary = Color.White,
    secondary = Color(0xFF03DAC6),
    onSecondary = Color.Black,
    surface = Color.White,
    onSurface = Color.Black,
    background = Color(0xFFF5F5F5),
    error = Color(0xFFB00020),
)

private val DarkColors = darkColorScheme(
    primary = Color(0xFFBB86FC),
    onPrimary = Color.Black,
    secondary = Color(0xFF03DAC6),
    onSecondary = Color.Black,
    surface = Color(0xFF121212),
    onSurface = Color.White,
    background = Color(0xFF121212),
    error = Color(0xFFCF6679),
)
```

## MaterialKolor -- Dynamic Theming from Seed Color

Generates a full Material 3 color scheme from a single seed color. Works entirely in shared code.

```kotlin
// Dependencies
commonMain.dependencies {
    implementation("com.materialkolor:material-kolor:2.0.0")
}

// Usage -- generates full M3 scheme from a seed color
@Composable
fun AppTheme(content: @Composable () -> Unit) {
    val seedColor = Color(0xFF6200EE)
    val colorScheme = dynamicColorScheme(
        seedColor = seedColor,
        isDark = isSystemInDarkTheme(),
        style = PaletteStyle.TonalSpot
    )
    MaterialTheme(colorScheme = colorScheme, content = content)
}
```

This is the recommended approach when you want a cohesive color system without manually defining every color role. Change the seed color and the entire scheme updates.

## Dynamic Color with Expect/Actual

When you want Android's dynamic color (Material You) while falling back to a static scheme on iOS:

```kotlin
// commonMain
@Composable
expect fun AppTheme(
    darkTheme: Boolean = isSystemInDarkTheme(),
    dynamicColor: Boolean = true,
    content: @Composable () -> Unit
)

// androidMain
@Composable
actual fun AppTheme(
    darkTheme: Boolean,
    dynamicColor: Boolean,
    content: @Composable () -> Unit
) {
    val colorScheme = when {
        dynamicColor && Build.VERSION.SDK_INT >= Build.VERSION_CODES.S -> {
            val context = LocalContext.current
            if (darkTheme) dynamicDarkColorScheme(context)
            else dynamicLightColorScheme(context)
        }
        darkTheme -> DarkColors
        else -> LightColors
    }
    MaterialTheme(colorScheme = colorScheme, content = content)
}

// iosMain
@Composable
actual fun AppTheme(
    darkTheme: Boolean,
    dynamicColor: Boolean,  // ignored on iOS
    content: @Composable () -> Unit
) {
    val colorScheme = if (darkTheme) DarkColors else LightColors
    MaterialTheme(colorScheme = colorScheme, content = content)
}
```

## Custom Design Tokens

Define spacing, radius, and elevation as Kotlin objects so they are consistent across all screens.

```kotlin
object AppTokens {
    // Spacing
    val spacingXs = 4.dp
    val spacingSm = 8.dp
    val spacingMd = 16.dp
    val spacingLg = 24.dp
    val spacingXl = 32.dp

    // Border radius
    val radiusSm = 4.dp
    val radiusMd = 8.dp
    val radiusLg = 16.dp
    val radiusFull = 999.dp

    // Elevation
    val elevationNone = 0.dp
    val elevationSm = 2.dp
    val elevationMd = 4.dp
    val elevationLg = 8.dp
}
```

## Typography Tokens

```kotlin
val AppTypography = Typography(
    displayLarge = TextStyle(
        fontFamily = FontFamily.Default,
        fontWeight = FontWeight.Bold,
        fontSize = 32.sp,
        lineHeight = 40.sp,
    ),
    headlineMedium = TextStyle(
        fontFamily = FontFamily.Default,
        fontWeight = FontWeight.SemiBold,
        fontSize = 24.sp,
        lineHeight = 32.sp,
    ),
    bodyLarge = TextStyle(
        fontFamily = FontFamily.Default,
        fontWeight = FontWeight.Normal,
        fontSize = 16.sp,
        lineHeight = 24.sp,
    ),
    bodyMedium = TextStyle(
        fontFamily = FontFamily.Default,
        fontWeight = FontWeight.Normal,
        fontSize = 14.sp,
        lineHeight = 20.sp,
    ),
    labelLarge = TextStyle(
        fontFamily = FontFamily.Default,
        fontWeight = FontWeight.Medium,
        fontSize = 14.sp,
        lineHeight = 20.sp,
    ),
)
```

## Shape Tokens

```kotlin
val AppShapes = Shapes(
    small = RoundedCornerShape(AppTokens.radiusSm),
    medium = RoundedCornerShape(AppTokens.radiusMd),
    large = RoundedCornerShape(AppTokens.radiusLg),
)
```

## Platform-Adaptive Values via Expect/Actual

When a specific design value should differ between platforms:

```kotlin
// commonMain
expect val platformCornerRadius: Dp  // iOS tends toward larger radii

// androidMain
actual val platformCornerRadius = 8.dp

// iosMain
actual val platformCornerRadius = 12.dp
```

## Custom Fonts (Shared Resources)

Place font files in `commonMain/composeResources/font/` and access them via the Compose Multiplatform resource system:

```kotlin
@Composable
fun appFontFamily(): FontFamily {
    return FontFamily(
        Font(Res.font.inter_regular, FontWeight.Normal),
        Font(Res.font.inter_medium, FontWeight.Medium),
        Font(Res.font.inter_semibold, FontWeight.SemiBold),
        Font(Res.font.inter_bold, FontWeight.Bold),
    )
}
```

## Expressive Material 3 (Experimental)

A newer variant of Material 3 with richer motion and shape options. Available in recent Compose Multiplatform releases.

```kotlin
@OptIn(ExperimentalMaterial3ExpressiveApi::class)
@Composable
fun App() {
    MaterialExpressiveTheme(
        colorScheme = colorScheme,
        motionScheme = MotionScheme.expressive(),
        shapes = shapes,
        typography = typography,
    ) {
        // Content
    }
}
```

## Rules

- Define colors, typography, shapes, and spacing as shared Kotlin objects in `commonMain`. Platform-specific values should only use expect/actual when there is a genuine need to differ.
- Use MaterialKolor when you want a full M3 scheme generated from a single seed color. It saves time and produces harmonious palettes.
- Always provide both light and dark color schemes. Use `isSystemInDarkTheme()` to select the appropriate one.
- Keep design tokens in a dedicated file (e.g., `AppTokens.kt`) separate from the theme composable. Components reference tokens, not raw values.
- Access custom fonts through the Compose Multiplatform resource system (`Res.font.*`), not through platform-specific font loading.
- Use expect/actual for platform-adaptive styling only when the design explicitly calls for different values on each platform (e.g., corner radii matching native conventions).
- Expressive Material 3 is experimental. Use the standard `MaterialTheme` for production apps.
