---
name: i18n
description: When implementing internationalization, localization, multi-language support, or RTL layouts in NativeScript. Use when the user says "i18n," "localization," "localize," "translate," "language," "RTL," "right-to-left," "Localizable.strings," "strings.xml," or "locale."
metadata:
  version: 1.0.0
  platform: nativescript
  category: i18n
---

# Internationalization (i18n)

NativeScript uses `@nativescript/localize` which leverages native localization systems — `Localizable.strings` on iOS and `strings.xml` on Android. This means translations are resolved by the OS, and the app participates in the system language picker.

## Setup

```bash
npm install @nativescript/localize
```

## Translation File Structure

Place translation files in `App_Resources` using native conventions:

```
App_Resources/
  iOS/
    en.lproj/
      Localizable.strings       # English
      InfoPlist.strings          # App Store metadata
    es.lproj/
      Localizable.strings       # Spanish
      InfoPlist.strings
    ar.lproj/
      Localizable.strings       # Arabic (RTL)
      InfoPlist.strings
  Android/
    src/main/res/
      values/
        strings.xml              # English (default)
      values-es/
        strings.xml              # Spanish
      values-ar/
        strings.xml              # Arabic (RTL)
```

### iOS — Localizable.strings

```
/* en.lproj/Localizable.strings */
"app.name" = "My App";
"home.welcome" = "Welcome, %s!";
"items.count" = "%d items found";
"settings.title" = "Settings";
"settings.language" = "Language";
"settings.darkMode" = "Dark Mode";
"error.network" = "No internet connection. Please try again.";
```

```
/* es.lproj/Localizable.strings */
"app.name" = "Mi App";
"home.welcome" = "Bienvenido, %s!";
"items.count" = "%d elementos encontrados";
"settings.title" = "Configuración";
"settings.language" = "Idioma";
"settings.darkMode" = "Modo Oscuro";
"error.network" = "Sin conexión a internet. Por favor, inténtalo de nuevo.";
```

### Android — strings.xml

```xml
<!-- values/strings.xml (English — default) -->
<resources>
  <string name="app.name">My App</string>
  <string name="home.welcome">Welcome, %s!</string>
  <string name="items.count">%d items found</string>
  <string name="settings.title">Settings</string>
  <string name="settings.language">Language</string>
  <string name="settings.darkMode">Dark Mode</string>
  <string name="error.network">No internet connection. Please try again.</string>
</resources>
```

```xml
<!-- values-es/strings.xml (Spanish) -->
<resources>
  <string name="app.name">Mi App</string>
  <string name="home.welcome">Bienvenido, %s!</string>
  <string name="items.count">%d elementos encontrados</string>
  <string name="settings.title">Configuración</string>
  <string name="settings.language">Idioma</string>
  <string name="settings.darkMode">Modo Oscuro</string>
  <string name="error.network">Sin conexión a internet. Por favor, inténtalo de nuevo.</string>
</resources>
```

## Usage — Vanilla TypeScript

```typescript
// In TypeScript code
import { localize } from '@nativescript/localize';

const welcome = localize('home.welcome', 'John');
// → "Welcome, John!" (en) or "Bienvenido, John!" (es)

const count = localize('items.count', 42);
// → "42 items found" (en) or "42 elementos encontrados" (es)
```

```xml
<!-- In XML templates — use the L() function -->
<Page xmlns="http://schemas.nativescript.org/tns.xsd">
  <ActionBar title="{{ L('settings.title') }}" />
  <StackLayout class="p-4">
    <Label text="{{ L('home.welcome', userName) }}" class="text-xl" />
    <Label text="{{ L('items.count', itemCount) }}" class="text-sm" />
  </StackLayout>
</Page>
```

## Usage — Angular (Pipe)

```typescript
// app.module.ts
import { NativeScriptLocalizeModule } from '@nativescript/localize/angular';

@NgModule({
  imports: [
    NativeScriptModule,
    NativeScriptLocalizeModule,
  ],
})
export class AppModule {}
```

```html
<!-- Angular template — use the L pipe -->
<ActionBar [title]="'settings.title' | L"></ActionBar>
<StackLayout class="p-4">
  <Label [text]="'home.welcome' | L:userName"></Label>
  <Label [text]="'items.count' | L:itemCount"></Label>
</StackLayout>
```

```typescript
// In component code
import { localize } from '@nativescript/localize';

@Component({ /* ... */ })
export class HomeComponent {
  getWelcome(name: string): string {
    return localize('home.welcome', name);
  }
}
```

## Usage — Vue (Filter)

```typescript
// main.ts
import { localize } from '@nativescript/localize';

Vue.filter('L', localize);
```

```vue
<template>
  <Page>
    <ActionBar :title="'settings.title' | L" />
    <StackLayout class="p-4">
      <Label :text="'home.welcome' | L" />
      <!-- For parameters, call localize directly -->
      <Label :text="localize('home.welcome', userName)" />
    </StackLayout>
  </Page>
</template>

<script>
import { localize } from '@nativescript/localize';

export default {
  data() {
    return { userName: 'John' };
  },
  methods: { localize },
};
</script>
```

## Runtime Language Switching

Override the device locale at runtime. Requires an app restart or view reload to take effect.

```typescript
import { overrideLocale } from '@nativescript/localize';
import { ApplicationSettings } from '@nativescript/core';

function changeLanguage(lang: string) {
  const success = overrideLocale(lang);
  if (success) {
    // Persist the choice
    ApplicationSettings.setString('appLanguage', lang);
    // User must restart the app for full effect
    // Show a dialog prompting restart
  }
}

// Restore saved language on app start (in app.ts, before Application.run)
const savedLang = ApplicationSettings.getString('appLanguage', '');
if (savedLang) {
  overrideLocale(savedLang);
}
```

## Language Selection UI

```typescript
import { Dialogs, ApplicationSettings } from '@nativescript/core';
import { overrideLocale, localize } from '@nativescript/localize';

async function showLanguagePicker() {
  const languages = [
    { code: 'en', name: 'English' },
    { code: 'es', name: 'Español' },
    { code: 'fr', name: 'Français' },
    { code: 'ar', name: 'العربية' },
    { code: 'ja', name: '日本語' },
  ];

  const result = await Dialogs.action({
    message: localize('settings.language'),
    cancelButtonText: localize('common.cancel'),
    actions: languages.map((l) => l.name),
  });

  const selected = languages.find((l) => l.name === result);
  if (selected) {
    changeLanguage(selected.code);
  }
}
```

## RTL Support

NativeScript supports the CSS `direction` property for RTL languages like Arabic, Hebrew, Farsi, and Urdu.

```css
/* Global RTL for the entire page */
Page {
  direction: rtl;
}

/* Or scope to specific containers */
.rtl-container {
  direction: rtl;
}

/* Flip margins/paddings for RTL */
.card {
  margin-left: 16;
  margin-right: 0;
}

.rtl .card {
  margin-left: 0;
  margin-right: 16;
}
```

```typescript
// Detect RTL language and apply direction
import { Application, Device } from '@nativescript/core';

const rtlLanguages = ['ar', 'he', 'fa', 'ur'];

Application.on(Application.launchEvent, () => {
  const currentLang = Device.language.substring(0, 2);
  if (rtlLanguages.includes(currentLang)) {
    const rootView = Application.getRootView();
    if (rootView) {
      rootView.style.direction = 'rtl';
    }
  }
});
```

## App Store Metadata Localization

### iOS — InfoPlist.strings

```
/* en.lproj/InfoPlist.strings */
"CFBundleDisplayName" = "My App";
"NSCameraUsageDescription" = "We need camera access to scan items";
"NSPhotoLibraryUsageDescription" = "We need photo access to save results";
```

```
/* es.lproj/InfoPlist.strings */
"CFBundleDisplayName" = "Mi App";
"NSCameraUsageDescription" = "Necesitamos acceso a la cámara para escanear elementos";
"NSPhotoLibraryUsageDescription" = "Necesitamos acceso a fotos para guardar resultados";
```

## Rules

- DO use `@nativescript/localize` for all user-facing strings — it uses native localization systems for OS integration.
- DO keep translation keys namespaced (`home.welcome`, `settings.title`) to avoid collisions and aid maintainability.
- DO provide a default language in `values/strings.xml` (Android) and `en.lproj/Localizable.strings` (iOS) as fallback.
- DO localize iOS permission descriptions in `InfoPlist.strings` — Apple requires this for localized apps.
- DO persist the user's language choice with `ApplicationSettings` and restore it with `overrideLocale` before `Application.run()`.
- DO apply `direction: rtl` to the root view for RTL languages — NativeScript does not auto-detect this.
- DO test with pseudo-localization (long strings) to catch layout overflow issues.
- DON'T hardcode user-facing strings in TypeScript or XML — always use `localize()` or `L()`.
- DON'T forget to add new translation keys to ALL language files — missing keys silently fall back to the key name.
- DON'T use `overrideLocale` without informing the user that a restart is needed for full effect.
- DON'T mix iOS and Android string formats — `%s` works on both, but `%1$s` (positional) is Android-only.
- DON'T assume left-to-right layout — always test with an RTL language before shipping.
