---
name: styling
description: When styling widgets, creating themes, building responsive layouts, or working with design tokens. Use when the user says "theme," "styling," "responsive," "dark mode," "design tokens," "layout," "Material," or "adaptive."
metadata:
  version: 1.0.0
  platform: flutter
---

# Styling

Theming, layout, and UI patterns for Flutter apps.

## Theme Configuration

```dart
// core/theme/app_theme.dart
import 'package:flutter/material.dart';

class AppTheme {
  static ThemeData light() {
    return ThemeData(
      useMaterial3: true,
      colorSchemeSeed: Colors.blue,
      brightness: Brightness.light,
      textTheme: _textTheme,
      inputDecorationTheme: _inputTheme,
      elevatedButtonTheme: _buttonTheme,
    );
  }

  static ThemeData dark() {
    return ThemeData(
      useMaterial3: true,
      colorSchemeSeed: Colors.blue,
      brightness: Brightness.dark,
      textTheme: _textTheme,
    );
  }
}

// Apply
MaterialApp(
  theme: AppTheme.light(),
  darkTheme: AppTheme.dark(),
  themeMode: ThemeMode.system,
);
```

## Design Tokens

Centralize values for consistency:

```dart
// core/theme/app_colors.dart
abstract class AppColors {
  static const primary = Color(0xFF1A73E8);
  static const surface = Color(0xFFF8F9FA);
  static const error = Color(0xFFDC3545);
  static const textPrimary = Color(0xFF202124);
  static const textSecondary = Color(0xFF5F6368);
}

// core/theme/app_spacing.dart
abstract class AppSpacing {
  static const xs = 4.0;
  static const sm = 8.0;
  static const md = 16.0;
  static const lg = 24.0;
  static const xl = 32.0;
  static const xxl = 48.0;
}

// core/theme/app_radius.dart
abstract class AppRadius {
  static const sm = BorderRadius.all(Radius.circular(4));
  static const md = BorderRadius.all(Radius.circular(8));
  static const lg = BorderRadius.all(Radius.circular(16));
  static const full = BorderRadius.all(Radius.circular(999));
}

// core/theme/app_typography.dart
abstract class AppTypography {
  static const heading = TextStyle(fontSize: 24, fontWeight: FontWeight.bold);
  static const body = TextStyle(fontSize: 16, fontWeight: FontWeight.normal);
  static const caption = TextStyle(fontSize: 12, color: AppColors.textSecondary);
}
```

## Responsive Layout

Use `LayoutBuilder` for responsive designs:

```dart
class ResponsiveLayout extends StatelessWidget {
  final Widget mobile;
  final Widget? tablet;
  final Widget? desktop;

  const ResponsiveLayout({
    required this.mobile,
    this.tablet,
    this.desktop,
    super.key,
  });

  @override
  Widget build(BuildContext context) {
    return LayoutBuilder(
      builder: (context, constraints) {
        if (constraints.maxWidth >= 1200 && desktop != null) {
          return desktop!;
        }
        if (constraints.maxWidth >= 600 && tablet != null) {
          return tablet!;
        }
        return mobile;
      },
    );
  }
}
```

### Breakpoints

| Size | Width | Category |
|------|-------|----------|
| Compact | < 600dp | Phone |
| Medium | 600-839dp | Tablet portrait, foldable |
| Expanded | ≥ 840dp | Tablet landscape, desktop |

## Adaptive Widgets

Adapt to platform conventions:

```dart
// Platform-specific navigation
Widget buildNavigation(BuildContext context) {
  final isDesktop = MediaQuery.sizeOf(context).width >= 840;

  if (isDesktop) {
    return NavigationRail(
      destinations: [...],
      selectedIndex: _selectedIndex,
      onDestinationSelected: _onSelect,
    );
  }

  return NavigationBar(
    destinations: [...],
    selectedIndex: _selectedIndex,
    onDestinationSelected: _onSelect,
  );
}
```

## Common Widget Patterns

### Card

```dart
Card(
  elevation: 0,
  shape: RoundedRectangleBorder(borderRadius: AppRadius.lg),
  child: Padding(
    padding: const EdgeInsets.all(AppSpacing.md),
    child: Column(
      crossAxisAlignment: CrossAxisAlignment.start,
      children: [
        Text(title, style: AppTypography.heading),
        const SizedBox(height: AppSpacing.xs),
        Text(subtitle, style: AppTypography.caption),
      ],
    ),
  ),
)
```

### Full-Screen Layout

```dart
Scaffold(
  body: SafeArea(
    child: CustomScrollView(
      slivers: [
        SliverAppBar.large(title: const Text('Title')),
        SliverPadding(
          padding: const EdgeInsets.all(AppSpacing.md),
          sliver: SliverList.builder(
            itemCount: items.length,
            itemBuilder: (context, index) => ItemCard(item: items[index]),
          ),
        ),
      ],
    ),
  ),
)
```

### Sliver-Based Scrolling

Prefer `CustomScrollView` + Slivers over `ListView` when mixing different scroll behaviors:

```dart
CustomScrollView(
  slivers: [
    SliverAppBar(floating: true, title: const Text('Title')),
    SliverToBoxAdapter(child: HeaderWidget()),
    SliverList.builder(
      itemCount: items.length,
      itemBuilder: (_, i) => ItemTile(item: items[i]),
    ),
  ],
)
```

### Gap Spacing

Use `gap` package instead of `SizedBox` for spacing:

```dart
Column(
  children: [
    Text('Title'),
    const Gap(8),
    Text('Subtitle'),
    const Gap(16),
    ElevatedButton(onPressed: () {}, child: const Text('Action')),
  ],
)
```

## Rules

- Use Material 3 (`useMaterial3: true`) — it's the current standard
- Define design tokens (colors, spacing, radius, typography) in one place — never hardcode values
- Use `LayoutBuilder` over `MediaQuery` for responsive layouts — LayoutBuilder responds to parent constraints, not screen size
- Prefer `const` constructors — avoids unnecessary rebuilds
- Use Slivers for complex scroll layouts — they're more performant than nested ListViews
- Use `Theme.of(context).colorScheme` for theme-aware colors — don't hardcode light/dark values
- Test with different screen sizes — use Device Preview or resize the simulator
- Use `SliverList.builder` for lists with 10+ items — never use `Column` with `map()` for long lists
