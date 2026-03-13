---
name: navigation
description: When implementing screen navigation, tabs, modals, dialogs, deep linking, or bottom sheets in NativeScript. Use when the user says "navigate," "routing," "Frame," "Page," "tabs," "TabView," "modal," "dialog," "deep link," "universal links," "bottom sheet," "page-router-outlet," or "$navigateTo."
metadata:
  version: 1.0.0
  platform: nativescript
  category: navigation
---

# Navigation

NativeScript navigation patterns across all flavors — Frame-based core navigation, Angular Router, Vue manual routing, modals, dialogs, and deep linking.

## Frame-Based Navigation (Core / Vanilla TS)

The `Frame` and `Page` are the core navigation elements. A Frame hosts pages and manages a navigation stack.

```xml
<!-- app-root.xml -->
<Frame defaultPage="views/home/home-page" />
```

```typescript
import { Frame, NavigatedData, Page } from '@nativescript/core';

// Navigate forward with context and transition
Frame.topmost().navigate({
  moduleName: 'views/details/details-page',
  context: { itemId: 42 },
  animated: true,
  transition: {
    name: 'slide',        // slide, fade, flipRight, flipLeft, slideLeft, slideRight, slideTop, slideBottom
    duration: 300,
    curve: 'easeIn',
  },
});

// Navigate back
Frame.topmost().goBack();

// Clear the navigation stack (e.g., after login)
Frame.topmost().navigate({
  moduleName: 'views/home/home-page',
  clearHistory: true,
});

// Receive context on destination page
export function onNavigatingTo(args: NavigatedData) {
  const page = <Page>args.object;
  const context = page.navigationContext;
  console.log(context.itemId); // 42
}
```

## Multi-Frame Navigation (Tabs)

Each tab gets its own Frame with independent navigation stacks:

```xml
<!-- app-root.xml -->
<TabView>
  <TabViewItem title="Home">
    <Frame defaultPage="views/home/home-page" />
  </TabViewItem>
  <TabViewItem title="Search">
    <Frame defaultPage="views/search/search-page" />
  </TabViewItem>
  <TabViewItem title="Settings">
    <Frame defaultPage="views/settings/settings-page" />
  </TabViewItem>
</TabView>
```

## Angular Router with page-router-outlet

```typescript
// app-routing.module.ts
import { NgModule } from '@angular/core';
import { Routes } from '@angular/router';
import { NativeScriptRouterModule } from '@nativescript/angular';

const routes: Routes = [
  { path: '', redirectTo: '/home', pathMatch: 'full' },
  { path: 'home', component: HomeComponent },
  { path: 'details/:id', component: DetailsComponent },
  {
    path: 'settings',
    loadChildren: () => import('./settings/settings.module').then(m => m.SettingsModule),
  },
];

@NgModule({
  imports: [NativeScriptRouterModule.forRoot(routes)],
  exports: [NativeScriptRouterModule],
})
export class AppRoutingModule {}
```

```html
<!-- app.component.html — use page-router-outlet, NOT router-outlet -->
<page-router-outlet></page-router-outlet>
```

```typescript
// Navigate programmatically in Angular
import { RouterExtensions } from '@nativescript/angular';

@Component({ /* ... */ })
export class HomeComponent {
  constructor(private router: RouterExtensions) {}

  goToDetails(id: number) {
    this.router.navigate(['/details', id], {
      transition: { name: 'slide', duration: 300 },
    });
  }

  goBack() {
    this.router.back();
  }
}
```

## Vue Manual Routing ($navigateTo)

Vue Router is NOT supported in NativeScript-Vue. Use `$navigateTo` instead:

```vue
<template>
  <Page>
    <ActionBar title="Home" />
    <StackLayout>
      <Button text="Go to Details" @tap="goToDetails" />
    </StackLayout>
  </Page>
</template>

<script>
import Details from './Details.vue';

export default {
  methods: {
    goToDetails() {
      this.$navigateTo(Details, {
        props: { itemId: 42 },
        transition: {
          name: 'slide',
          duration: 300,
        },
      });
    },
    goBack() {
      this.$navigateBack();
    },
  },
};
</script>
```

## Modal Dialogs

```typescript
import { ShowModalOptions } from '@nativescript/core';

// Show a full-screen modal page
const options: ShowModalOptions = {
  context: { itemId: 42 },
  closeCallback: (result: string) => {
    console.log('Modal closed with:', result);
  },
  fullscreen: true,
  animated: true,
};

mainPage.showModal('views/modal/modal-page', options);

// Close modal from within the modal page
export function onClose(args) {
  args.object.closeModal('result-data');
}
```

## Built-in Dialogs API

NativeScript provides native dialogs out of the box — no plugins needed:

```typescript
import { Dialogs } from '@nativescript/core';

// Action sheet
const result = await Dialogs.action({
  message: 'Choose an option',
  cancelButtonText: 'Cancel',
  actions: ['Option 1', 'Option 2', 'Option 3'],
});

// Alert
await Dialogs.alert({ title: 'Info', message: 'Done!', okButtonText: 'OK' });

// Confirm
const confirmed = await Dialogs.confirm({
  title: 'Delete?',
  message: 'Are you sure?',
  okButtonText: 'Delete',
  cancelButtonText: 'Cancel',
});

// Prompt with text input
const input = await Dialogs.prompt({
  title: 'Name',
  message: 'Enter your name',
  defaultText: '',
  okButtonText: 'OK',
  cancelButtonText: 'Cancel',
});
console.log(input.text); // User's input
```

## Deep Linking with Universal Links

Plugin: `@nativescript-community/universal-links`

```bash
npm install @nativescript-community/universal-links
```

**iOS** — add Associated Domains entitlement and host `apple-app-site-association` on your server:
```json
{
  "applinks": {
    "apps": [],
    "details": [{
      "appID": "TEAMID.com.mycompany.myapp",
      "paths": ["/product/*", "/user/*"]
    }]
  }
}
```

**Android** — add intent filter to `App_Resources/Android/src/main/AndroidManifest.xml`:
```xml
<intent-filter>
  <action android:name="android.intent.action.VIEW" />
  <category android:name="android.intent.category.DEFAULT" />
  <category android:name="android.intent.category.BROWSABLE" />
  <data android:scheme="https" android:host="myapp.com" android:pathPrefix="/product" />
</intent-filter>
```

**Handle incoming links:**
```typescript
import { registerUniversalLinkCallback } from '@nativescript-community/universal-links';

registerUniversalLinkCallback((ul) => {
  console.log('Path:', ul.pathname);   // e.g., /product/123
  console.log('Query:', ul.query);     // e.g., { ref: 'email' }

  if (ul.pathname.startsWith('/product')) {
    const productId = ul.pathname.split('/')[2];
    Frame.topmost().navigate({
      moduleName: 'views/product/product-page',
      context: { productId },
    });
  }
});
```

## Bottom Sheets

Plugin: `@nativescript-community/ui-material-bottomsheet`

```typescript
import { BottomSheetService } from '@nativescript-community/ui-material-bottomsheet';

const result = await bottomSheetService.show(BottomSheetComponent, {
  context: { data: 'some data' },
  closeCallback: (result) => { /* handle close */ },
});
```

## Rules

- DO use `Frame.topmost().navigate()` for core/vanilla TS navigation — it is the primary navigation API
- DO use `page-router-outlet` in Angular, never plain `router-outlet` — it handles native page transitions
- DO use `$navigateTo` in Vue — Vue Router is NOT supported in NativeScript-Vue
- DO pass `clearHistory: true` when navigating after login to prevent back-button returning to login
- DO use the built-in `Dialogs` API for alerts, confirms, and prompts — no plugin needed
- DON'T use Vue Router or React Router in NativeScript — they are web-only routing solutions
- DON'T forget to register the universal links callback before `Application.run()` for cold-start deep links
- DON'T nest Frames inside Frames (except in TabView) — it causes undefined navigation behavior
- DON'T navigate using string paths in Angular — use `RouterExtensions` for type-safe programmatic navigation
