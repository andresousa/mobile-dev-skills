---
name: styling
description: When styling NativeScript apps with CSS, layouts, dark mode, SASS, or Tailwind. Use when the user says "CSS," "style," "layout," "FlexboxLayout," "GridLayout," "StackLayout," "dark mode," "theme," "ns-light," "ns-dark," "SASS," "Tailwind," "platform CSS," or "responsive design."
metadata:
  version: 1.0.0
  platform: nativescript
  category: styling
---

# Styling

NativeScript supports a CSS subset that maps to native view properties. All CSS is compiled to native styling at runtime.

## Supported CSS Properties

```css
/* Text */
color, font-family, font-size, font-style, font-weight
text-align, text-decoration, text-transform
letter-spacing, line-height

/* Box model */
width, height, min-width, min-height, max-width, max-height
margin, margin-top, margin-right, margin-bottom, margin-left
padding, padding-top, padding-right, padding-bottom, padding-left
border-color, border-width, border-radius

/* Visual */
background-color, background-image
opacity, visibility

/* Alignment */
horizontal-align, vertical-align

/* NativeScript-specific */
placeholder-color
tab-text-color, selected-tab-text-color
android-elevation, android-dynamic-elevation-offset
separator-color          /* ListView */
off-background-color     /* Switch */
```

## Platform-Specific CSS

NativeScript automatically adds `.ios` or `.android` as a root CSS class:

```css
/* Apply only on iOS */
.ios .my-button {
  font-size: 17;
  padding: 12;
}

/* Apply only on Android */
.android .my-button {
  font-size: 14;
  padding: 8;
}
```

Or use separate files that auto-load per platform:
```
styles.ios.css           # Auto-loaded on iOS only
styles.android.css       # Auto-loaded on Android only
```

## Layouts

### FlexboxLayout

```xml
<FlexboxLayout flexDirection="row" flexWrap="wrap"
  justifyContent="space-between" alignItems="center">
  <Label text="Item 1" flexGrow="1" />
  <Label text="Item 2" flexShrink="0" />
  <Label text="Item 3" alignSelf="flex-end" order="1" />
</FlexboxLayout>
```

### GridLayout

```xml
<GridLayout rows="auto, *, auto" columns="*, 2*">
  <!-- Row 0, spans both columns: Header -->
  <Label text="Header" row="0" colSpan="2" class="header" />

  <!-- Row 1, Col 0: Sidebar -->
  <StackLayout row="1" col="0" class="sidebar">
    <Label text="Menu Item 1" />
    <Label text="Menu Item 2" />
  </StackLayout>

  <!-- Row 1, Col 1: Main content (2x width) -->
  <ScrollView row="1" col="1">
    <StackLayout class="content">
      <Label text="Main content here" textWrap="true" />
    </StackLayout>
  </ScrollView>

  <!-- Row 2, spans both columns: Footer -->
  <Label text="Footer" row="2" colSpan="2" class="footer" />
</GridLayout>
```

Row/column sizing:
- `auto` — sizes to content
- `*` — takes remaining space (proportional with `2*`, `3*`)
- `100` — fixed size in device-independent pixels

### StackLayout

```xml
<!-- Vertical stack (default) -->
<StackLayout orientation="vertical">
  <Label text="First" />
  <Label text="Second" />
  <Label text="Third" />
</StackLayout>

<!-- Horizontal stack -->
<StackLayout orientation="horizontal">
  <Label text="Left" />
  <Label text="Center" />
  <Label text="Right" />
</StackLayout>
```

### WrapLayout

```xml
<WrapLayout orientation="horizontal" itemWidth="100" itemHeight="100">
  <Label text="1" class="tile" />
  <Label text="2" class="tile" />
  <Label text="3" class="tile" />
  <Label text="4" class="tile" />
</WrapLayout>
```

## Dark Mode

NativeScript automatically adds `.ns-light` or `.ns-dark` based on the device system theme:

```css
/* Light theme (default) */
.ns-light .page {
  background-color: #ffffff;
  color: #333333;
}

.ns-light .card {
  background-color: #f5f5f5;
  border-color: #e0e0e0;
}

/* Dark theme */
.ns-dark .page {
  background-color: #1a1a1a;
  color: #f0f0f0;
}

.ns-dark .card {
  background-color: #2d2d2d;
  border-color: #404040;
}
```

## SASS Support

```bash
npm install --save-dev sass
```

```scss
// app.scss
$primary-color: #3498db;
$spacing: 16;

.btn-primary {
  background-color: $primary-color;
  color: white;
  padding: $spacing;
  border-radius: 8;
  font-size: 16;
  font-weight: bold;

  &:highlighted {
    background-color: darken($primary-color, 10%);
  }
}

.card {
  background-color: white;
  border-radius: 12;
  padding: $spacing;
  margin: $spacing / 2;

  &__title {
    font-size: 18;
    font-weight: bold;
    margin-bottom: $spacing / 2;
  }

  &__body {
    font-size: 14;
    color: #666;
  }
}
```

## Custom Component Styling

```css
/* Style native components by type selector */
ActionBar {
  background-color: #3498db;
  color: white;
}

ListView {
  separator-color: transparent;
}

TextField {
  placeholder-color: #999;
  border-bottom-color: #3498db;
  border-bottom-width: 2;
  padding: 8;
}

Switch {
  off-background-color: #cccccc;
  /* iOS-specific — tint when on */
  background-color: #3498db;
}
```

## Tailwind CSS

```bash
npm install --save-dev nativescript-tailwind
```

```xml
<StackLayout class="p-4 bg-white dark:bg-gray-900">
  <Label text="Hello" class="text-2xl font-bold text-gray-800 dark:text-white" />
  <Button text="Click Me" class="bg-blue-500 text-white rounded-lg p-3 mt-4" />
</StackLayout>
```

Tailwind dark mode classes (`dark:`) map to NativeScript's `.ns-dark` theme detection.

## Rules

- DO use CSS units as plain numbers — NativeScript interprets them as device-independent pixels (no `px`, `em`, `rem`)
- DO use `.ns-light` / `.ns-dark` for theme-aware styling — NativeScript sets these automatically based on system preference
- DO use `.ios` / `.android` root classes for platform-specific styling in shared CSS files
- DO prefer GridLayout for complex layouts and StackLayout for simple linear arrangements
- DO use `textWrap="true"` on Labels that may contain long text — text is single-line by default
- DON'T use `display: flex` — use `<FlexboxLayout>` as the XML element instead
- DON'T use CSS `position: absolute` — use `<AbsoluteLayout>` with `left` and `top` attributes
- DON'T use `%` units for font sizes — only pixel numbers are supported
- DON'T apply `box-shadow` — it is not supported; use `android-elevation` on Android and native layer shadows on iOS
- DON'T forget that CSS selectors are limited — pseudo-classes like `:hover` are not supported; use `:highlighted` for press state
