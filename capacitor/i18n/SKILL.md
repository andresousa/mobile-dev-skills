---
name: i18n
description: When implementing internationalization, localization, translations, RTL support, or locale handling in a Capacitor app. Use when the user says "i18n," "internationalization," "localization," "translation," "language," "RTL," or "locale."
metadata:
  version: 1.0.0
  platform: capacitor
---

# Internationalization (i18n)

Internationalization in Capacitor apps happens in the web layer using standard i18n libraries for your framework. Capacitor adds device locale detection. The web layer handles all translations, formatting, and RTL layout.

## Framework-Specific Libraries

| Framework | Recommended Library | Package |
|-----------|-------------------|---------|
| React | react-i18next | `react-i18next` + `i18next` |
| Vue | vue-i18n | `vue-i18n` |
| Angular | @angular/localize or ngx-translate | `@ngx-translate/core` |
| Svelte | svelte-i18n | `svelte-i18n` |

## React: i18next Setup

```bash
npm install i18next react-i18next i18next-browser-languagedetector
```

```typescript
// i18n/index.ts
import i18n from 'i18next';
import { initReactI18next } from 'react-i18next';
import LanguageDetector from 'i18next-browser-languagedetector';
import { Device } from '@capacitor/device';

import en from './locales/en.json';
import es from './locales/es.json';
import pt from './locales/pt.json';
import ar from './locales/ar.json';

// Detect device language on native platforms
async function getDeviceLanguage(): Promise<string> {
  try {
    const { value } = await Device.getLanguageCode();
    return value || 'en';   // e.g., "en", "es", "pt"
  } catch {
    return navigator.language.split('-')[0] || 'en';
  }
}

i18n
  .use(LanguageDetector)
  .use(initReactI18next)
  .init({
    resources: {
      en: { translation: en },
      es: { translation: es },
      pt: { translation: pt },
      ar: { translation: ar },
    },
    fallbackLng: 'en',
    interpolation: {
      escapeValue: false,   // React already escapes
    },
    detection: {
      order: ['localStorage', 'navigator'],
    },
  });

// Override with device language on native
getDeviceLanguage().then((lang) => {
  const stored = localStorage.getItem('i18nextLng');
  if (!stored) {
    i18n.changeLanguage(lang);
  }
});

export default i18n;
```

### Translation Files

```json
// i18n/locales/en.json
{
  "welcome": "Welcome back, {{name}}!",
  "tabs": {
    "home": "Home",
    "settings": "Settings",
    "profile": "Profile"
  },
  "settings": {
    "language": "Language",
    "theme": "Theme",
    "notifications": "Notifications"
  },
  "errors": {
    "network": "No internet connection",
    "generic": "Something went wrong"
  }
}
```

```json
// i18n/locales/es.json
{
  "welcome": "Bienvenido de nuevo, {{name}}!",
  "tabs": {
    "home": "Inicio",
    "settings": "Ajustes",
    "profile": "Perfil"
  },
  "settings": {
    "language": "Idioma",
    "theme": "Tema",
    "notifications": "Notificaciones"
  },
  "errors": {
    "network": "Sin conexion a internet",
    "generic": "Algo salio mal"
  }
}
```

### Using Translations in Components

```typescript
import { useTranslation } from 'react-i18next';

function HomeScreen() {
  const { t } = useTranslation();
  const { user } = useAuthStore();

  return (
    <IonPage>
      <IonHeader>
        <IonToolbar>
          <IonTitle>{t('tabs.home')}</IonTitle>
        </IonToolbar>
      </IonHeader>
      <IonContent>
        <h1>{t('welcome', { name: user?.name })}</h1>
      </IonContent>
    </IonPage>
  );
}
```

### Language Switcher

```typescript
import { useTranslation } from 'react-i18next';
import { Preferences } from '@capacitor/preferences';

function LanguageSwitcher() {
  const { i18n, t } = useTranslation();

  const languages = [
    { code: 'en', label: 'English' },
    { code: 'es', label: 'Espanol' },
    { code: 'pt', label: 'Portugues' },
    { code: 'ar', label: 'العربية' },
  ];

  async function changeLanguage(code: string) {
    await i18n.changeLanguage(code);
    await Preferences.set({ key: 'app_language', value: code });

    // Update document direction for RTL
    document.documentElement.dir = isRTL(code) ? 'rtl' : 'ltr';
    document.documentElement.lang = code;
  }

  return (
    <div>
      <h3>{t('settings.language')}</h3>
      {languages.map((lang) => (
        <button
          key={lang.code}
          onClick={() => changeLanguage(lang.code)}
          className={i18n.language === lang.code ? 'active' : ''}
        >
          {lang.label}
        </button>
      ))}
    </div>
  );
}
```

## Vue: vue-i18n Setup

```bash
npm install vue-i18n
```

```typescript
// i18n/index.ts
import { createI18n } from 'vue-i18n';
import en from './locales/en.json';
import es from './locales/es.json';

export const i18n = createI18n({
  legacy: false,
  locale: 'en',
  fallbackLocale: 'en',
  messages: { en, es },
});
```

```vue
<template>
  <h1>{{ $t('welcome', { name: user.name }) }}</h1>
</template>
```

## RTL (Right-to-Left) Support

### Detecting RTL Languages

```typescript
const RTL_LANGUAGES = ['ar', 'he', 'fa', 'ur'];

function isRTL(languageCode: string): boolean {
  return RTL_LANGUAGES.includes(languageCode);
}

// On language change
function setDirection(lang: string) {
  const dir = isRTL(lang) ? 'rtl' : 'ltr';
  document.documentElement.setAttribute('dir', dir);
  document.documentElement.setAttribute('lang', lang);
}
```

### CSS for RTL

Use CSS logical properties instead of physical directions:

```css
/* Good — works in both LTR and RTL */
.card {
  margin-inline-start: 16px;       /* left in LTR, right in RTL */
  margin-inline-end: 8px;          /* right in LTR, left in RTL */
  padding-inline: 16px;            /* left+right padding */
  padding-block: 12px;             /* top+bottom padding */
  text-align: start;               /* left in LTR, right in RTL */
  border-inline-start: 3px solid blue;
}

/* Avoid — breaks in RTL */
.card-bad {
  margin-left: 16px;
  margin-right: 8px;
  text-align: left;
  border-left: 3px solid blue;
}
```

### Tailwind CSS RTL

```html
<!-- Tailwind v3.3+ supports RTL modifiers -->
<div class="ms-4 me-2 ps-4 text-start">
  <!-- ms = margin-inline-start, me = margin-inline-end -->
  <!-- ps = padding-inline-start -->
  <!-- text-start = text-align: start -->
</div>

<!-- Conditional RTL styling -->
<div class="ltr:ml-4 rtl:mr-4">
  Directional override
</div>
```

### Ionic RTL Support

Ionic Framework has built-in RTL support:

```typescript
// Ionic auto-detects dir attribute on <html>
// Just set: document.documentElement.dir = 'rtl';
// Ionic components will mirror automatically
```

## Number, Date, and Currency Formatting

Use the Intl API (built into modern browsers/WebViews):

```typescript
// Number formatting
function formatNumber(value: number, locale: string): string {
  return new Intl.NumberFormat(locale).format(value);
}
formatNumber(1234567.89, 'en');  // "1,234,567.89"
formatNumber(1234567.89, 'de');  // "1.234.567,89"

// Currency formatting
function formatCurrency(amount: number, currency: string, locale: string): string {
  return new Intl.NumberFormat(locale, {
    style: 'currency',
    currency,
  }).format(amount);
}
formatCurrency(9.99, 'USD', 'en');  // "$9.99"
formatCurrency(9.99, 'EUR', 'de');  // "9,99 €"

// Date formatting
function formatDate(date: Date, locale: string): string {
  return new Intl.DateTimeFormat(locale, {
    year: 'numeric',
    month: 'long',
    day: 'numeric',
  }).format(date);
}
formatDate(new Date(), 'en');  // "March 12, 2026"
formatDate(new Date(), 'ja');  // "2026年3月12日"

// Relative time
function formatRelativeTime(date: Date, locale: string): string {
  const rtf = new Intl.RelativeTimeFormat(locale, { numeric: 'auto' });
  const diffMs = date.getTime() - Date.now();
  const diffDays = Math.round(diffMs / (1000 * 60 * 60 * 24));
  return rtf.format(diffDays, 'day');
}
```

## Device Locale Detection

```typescript
import { Device } from '@capacitor/device';

// Get device language code
const { value: languageCode } = await Device.getLanguageCode();
// "en", "es", "pt-BR", etc.

// Get full device language tag
const { value: languageTag } = await Device.getLanguageTag();
// "en-US", "es-ES", "pt-BR", etc.
```

## App Store Localization

For App Store/Play Store metadata (app name, description, screenshots), localization is handled in native projects:

- **iOS:** Use Xcode's localization features (InfoPlist.strings, Localizable.strings)
- **Android:** Use `res/values-es/strings.xml`, `res/values-pt/strings.xml`, etc.

These are separate from your web-layer translations.

## Rules

- Use the device locale as the default; let users override via in-app language picker
- Persist the user's language choice with `@capacitor/preferences`
- Use CSS logical properties (`margin-inline-start`, `text-align: start`) instead of physical (`margin-left`, `text-align: left`) for RTL support
- Set `dir` and `lang` attributes on `<html>` when changing language
- Use the built-in `Intl` API for number, date, and currency formatting
- Keep translation keys flat or max two levels deep for maintainability
- Separate App Store metadata localization from web-layer translations
- Extract all user-facing strings — never hardcode text in components
- Use `@capacitor/device` to detect the native device language
