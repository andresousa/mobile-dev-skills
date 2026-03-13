---
name: styling
description: When styling components, setting up NativeWind, configuring Tailwind, working with themes, or using modern RN styling APIs. Use when the user says "styling," "NativeWind," "Tailwind," "dark mode," "theme," "className," or "StyleSheet."
metadata:
  version: 2.0.0
  platform: react-native
---

# Styling

Styling patterns for React Native. Covers NativeWind (Tailwind for RN) and modern StyleSheet APIs.

## NativeWind v4 Setup

### Dependencies

```bash
npm install nativewind tailwindcss react-native-css-interop react-native-worklets react-native-reanimated
```

Note: `react-native-worklets` is required — NativeWind v4's babel plugin unconditionally loads it.

### Config Files

```javascript
// tailwind.config.js
module.exports = {
  content: ['./app/**/*.{ts,tsx}', './components/**/*.{ts,tsx}'],
  theme: { extend: {} },
  plugins: [],
};
```

```javascript
// babel.config.js
module.exports = function (api) {
  api.cache(true);
  return {
    presets: [['babel-preset-expo', { jsxImportSource: 'nativewind' }]],
    plugins: ['nativewind/babel'],
  };
};
```

```css
/* global.css */
@tailwind base;
@tailwind components;
@tailwind utilities;
```

Import once in `app/_layout.tsx`:

```typescript
import '../global.css';
```

## Usage Patterns

### Basic

```tsx
<View className="flex-1 bg-white px-4 pt-12">
  <Text className="text-2xl font-bold text-gray-900">Title</Text>
  <Text className="text-base text-gray-600 mt-2">Subtitle</Text>
</View>
```

### Platform-Specific

```tsx
<View className="p-4 ios:pb-8 android:pb-4">
  <Text className="text-lg ios:font-semibold android:font-medium">
    Platform aware
  </Text>
</View>
```

### Dark Mode

```tsx
<View className="bg-white dark:bg-gray-900">
  <Text className="text-gray-900 dark:text-white">Adapts to system theme</Text>
</View>
```

### Press States

```tsx
<Pressable className="bg-blue-600 rounded-xl py-3 px-6 active:bg-blue-700">
  <Text className="text-white text-center font-semibold">Continue</Text>
</Pressable>
```

### ScrollView Inner Styling

```tsx
<ScrollView className="flex-1 px-4" contentContainerClassName="pb-8">
  {/* Content */}
</ScrollView>
```

## Modern RN Style APIs

These work with or without NativeWind:

### Continuous Corners

```typescript
// Smooth iOS-style corners instead of circular arcs
<View style={{ borderRadius: 16, borderCurve: 'continuous' }} />
```

### Gap (Flexbox)

```typescript
// Use gap instead of margin between items
<View style={{ flexDirection: 'row', gap: 12 }}>
  <Item /><Item /><Item />
</View>
```

### CSS Box Shadow (RN 0.82+)

```typescript
<View style={{
  boxShadow: '0px 4px 12px rgba(0, 0, 0, 0.1)',
}} />
```

### Gradients Without Libraries (RN 0.82+)

```typescript
<View style={{
  experimental_backgroundImage: 'linear-gradient(180deg, #667eea 0%, #764ba2 100%)',
  height: 200,
}} />
```

## Common Component Patterns

### Card

```tsx
<View className="bg-white rounded-2xl p-4 shadow-sm border border-gray-100">
  <Text className="text-lg font-semibold text-gray-900">{title}</Text>
  <Text className="text-sm text-gray-500 mt-1">{subtitle}</Text>
</View>
```

### Full-Screen Layout

```tsx
<SafeAreaView className="flex-1 bg-white">
  <ScrollView className="flex-1 px-4" contentContainerClassName="pb-8">
    {/* Content */}
  </ScrollView>
</SafeAreaView>
```

Alternatively, use `contentInsetAdjustmentBehavior="automatic"` on ScrollView to handle safe areas without wrapping in SafeAreaView:

```tsx
<ScrollView contentInsetAdjustmentBehavior="automatic">
  {/* Content */}
</ScrollView>
```

## Fonts

Prefer build-time font loading via the `expo-font` config plugin over runtime `useFonts`:

```json
// app.json
{
  "expo": {
    "plugins": [
      ["expo-font", { "fonts": ["./assets/fonts/Inter-Regular.ttf"] }]
    ]
  }
}
```

No loading state needed — fonts are available immediately.

## Rules

- Use `className` with NativeWind or `StyleSheet.create` — avoid inline style objects (new reference every render)
- Import `global.css` once in `_layout.tsx`
- Include all component paths in `tailwind.config.js` content array
- Use `contentContainerClassName` for ScrollView/FlatList inner styling
- Use `gap` over margin for spacing between flex children
- Use `borderCurve: 'continuous'` for iOS-native rounded corners
- Test dark mode explicitly — don't assume colors look right inverted
- Prefer font weight + color variations over many font sizes for visual hierarchy
