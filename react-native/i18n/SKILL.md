---
name: i18n
description: When implementing internationalization, localization, RTL support, or multi-language features. Use when the user says "i18n," "localization," "translation," "multi-language," "RTL," or "internationalization."
metadata:
  version: 1.0.0
  platform: react-native
---

# Internationalization (i18n)

Multi-language support using `i18next` + `react-i18next` with Expo.

## Setup

```bash
npm install i18next react-i18next expo-localization
```

## Configuration

```typescript
// i18n/index.ts
import i18n from 'i18next';
import { initReactI18next } from 'react-i18next';
import { getLocales } from 'expo-localization';

import en from './locales/en.json';
import es from './locales/es.json';
import fr from './locales/fr.json';

const deviceLanguage = getLocales()[0]?.languageCode ?? 'en';

i18n.use(initReactI18next).init({
  resources: {
    en: { translation: en },
    es: { translation: es },
    fr: { translation: fr },
  },
  lng: deviceLanguage,
  fallbackLng: 'en',
  interpolation: { escapeValue: false },
});

export default i18n;
```

### Translation Files

```json
// i18n/locales/en.json
{
  "common": {
    "save": "Save",
    "cancel": "Cancel",
    "delete": "Delete",
    "loading": "Loading..."
  },
  "home": {
    "title": "Welcome",
    "subtitle": "Get started with your app"
  },
  "settings": {
    "title": "Settings",
    "language": "Language",
    "notifications": "Notifications"
  }
}
```

```json
// i18n/locales/es.json
{
  "common": {
    "save": "Guardar",
    "cancel": "Cancelar",
    "delete": "Eliminar",
    "loading": "Cargando..."
  },
  "home": {
    "title": "Bienvenido",
    "subtitle": "Comienza con tu aplicación"
  }
}
```

### Initialize in Root Layout

```typescript
// app/_layout.tsx
import '../i18n';  // Initialize i18n before anything else

export default function RootLayout() {
  return <Stack>{/* ... */}</Stack>;
}
```

## Usage in Components

```typescript
import { useTranslation } from 'react-i18next';

export default function HomeScreen() {
  const { t } = useTranslation();

  return (
    <View>
      <Text>{t('home.title')}</Text>
      <Text>{t('home.subtitle')}</Text>
      <Pressable>
        <Text>{t('common.save')}</Text>
      </Pressable>
    </View>
  );
}
```

### With Interpolation

```json
{ "greeting": "Hello, {{name}}!" }
```

```typescript
<Text>{t('greeting', { name: 'André' })}</Text>
// Output: "Hello, André!"
```

### Plurals

```json
{
  "items_one": "{{count}} item",
  "items_other": "{{count}} items"
}
```

```typescript
<Text>{t('items', { count: 3 })}</Text>
// Output: "3 items"
```

## Language Switching

```typescript
import { useTranslation } from 'react-i18next';

function LanguagePicker() {
  const { i18n } = useTranslation();

  const languages = [
    { code: 'en', label: 'English' },
    { code: 'es', label: 'Español' },
    { code: 'fr', label: 'Français' },
  ];

  return (
    <View>
      {languages.map((lang) => (
        <Pressable
          key={lang.code}
          onPress={() => i18n.changeLanguage(lang.code)}
        >
          <Text>{lang.label}</Text>
        </Pressable>
      ))}
    </View>
  );
}
```

Persist the user's language choice:

```typescript
import AsyncStorage from '@react-native-async-storage/async-storage';

// On language change
i18n.on('languageChanged', (lng) => {
  AsyncStorage.setItem('user_language', lng);
});

// On app startup (before i18n.init)
const savedLang = await AsyncStorage.getItem('user_language');
const lng = savedLang ?? deviceLanguage;
```

## RTL Support

React Native handles RTL layout automatically when the language is RTL:

```typescript
import { I18nManager } from 'react-native';
import { getLocales } from 'expo-localization';

// Check if current locale is RTL
const isRTL = getLocales()[0]?.textDirection === 'rtl';

// Force RTL (requires app restart)
I18nManager.forceRTL(true);
I18nManager.allowRTL(true);
```

### RTL-Safe Styling

```tsx
// Use start/end instead of left/right
<View style={{ paddingStart: 16, marginEnd: 8 }}>
  <Text style={{ textAlign: 'left' }}>
    {/* 'left' auto-flips to 'right' in RTL */}
  </Text>
</View>
```

With NativeWind:

```tsx
<View className="ps-4 me-2">  {/* start/end are RTL-aware */}
  <Text>Content</Text>
</View>
```

## Number & Date Formatting

Use `Intl` APIs (built into Hermes):

```typescript
// Hoist formatter creation to module level for performance
const currencyFormatter = new Intl.NumberFormat('en-US', {
  style: 'currency',
  currency: 'USD',
});

const dateFormatter = new Intl.DateTimeFormat('en-US', {
  year: 'numeric',
  month: 'long',
  day: 'numeric',
});

// Usage
currencyFormatter.format(19.99);    // "$19.99"
dateFormatter.format(new Date());   // "March 12, 2026"
```

For dynamic locale:

```typescript
const { i18n } = useTranslation();

const formatter = useMemo(
  () => new Intl.NumberFormat(i18n.language, { style: 'currency', currency: 'USD' }),
  [i18n.language]
);
```

## Rules

- Initialize i18n before the app renders — import in `_layout.tsx`
- Use nested keys for organization: `screen.element.property`
- Default to the device language, fall back to English
- Persist the user's language choice — don't ask every launch
- Use `start`/`end` instead of `left`/`right` for RTL compatibility
- Hoist `Intl` formatter creation to module level — don't create formatters in render
- Keep translation files small — split by feature if they grow large
- Test with a long language (German) and an RTL language (Arabic) to catch layout issues
