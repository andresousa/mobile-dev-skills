---
name: performance
description: When optimizing NativeScript app performance, fixing slow startup, reducing GC pauses, improving list scrolling, or profiling. Use when the user says "performance," "slow," "startup," "markingMode," "tree shaking," "lazy loading," "ListView," "memory," "profiling," or "GC."
metadata:
  version: 1.0.0
  platform: nativescript
  category: performance
---

# Performance

Target 60fps on mid-range Android devices. NativeScript renders native views, so performance bottlenecks differ from web — focus on GC pressure, startup time, and list virtualization.

## Garbage Collection — markingMode: 'none'

The single most impactful Android performance setting. Disables the legacy marking mode that causes GC pauses during frame rendering.

```typescript
// nativescript.config.ts
import { NativeScriptConfig } from '@nativescript/core';

export default {
  id: 'com.mycompany.myapp',
  appPath: 'src',
  appResourcesPath: 'App_Resources',
  android: {
    markingMode: 'none',
    v8Flags: '--expose_gc',
    suppressCallJSMethodExceptions: true,
  },
} as NativeScriptConfig;
```

Manual GC triggering when transitioning between heavy screens:

```typescript
import { Utils } from '@nativescript/core';

export function onNavigatedFrom(args: NavigatedData) {
  // Trigger GC after leaving a memory-heavy screen
  if (global.isAndroid) {
    Utils.GC();
  }
}
```

## Startup Optimization — Webpack 5 Tree Shaking

NativeScript 8+ uses Webpack 5 by default. Tree shaking removes unused code automatically in production builds.

```javascript
// webpack.config.js — customize for further optimization
const webpack = require('@nativescript/webpack');

module.exports = (env) => {
  webpack.init(env);

  webpack.chainWebpack((config) => {
    // Enable aggressive tree shaking
    config.optimization.usedExports(true);
    config.optimization.sideEffects(true);

    // Split vendor chunks for better caching
    config.optimization.splitChunks({
      chunks: 'all',
      cacheGroups: {
        vendor: {
          test: /[\\/]node_modules[\\/]/,
          name: 'vendor',
          chunks: 'all',
        },
      },
    });
  });

  return webpack.resolveConfig();
};
```

## Lazy Loading Modules (Angular) — Up to 5x Startup Improvement

Only load the home screen module at startup. Defer everything else.

```typescript
// app-routing.module.ts
const routes: Routes = [
  { path: '', component: HomeComponent },
  {
    path: 'settings',
    loadChildren: () =>
      import('./settings/settings.module').then((m) => m.SettingsModule),
  },
  {
    path: 'profile',
    loadChildren: () =>
      import('./profile/profile.module').then((m) => m.ProfileModule),
  },
  {
    path: 'analytics',
    loadChildren: () =>
      import('./analytics/analytics.module').then((m) => m.AnalyticsModule),
  },
];

@NgModule({
  imports: [NativeScriptRouterModule.forRoot(routes)],
  exports: [NativeScriptRouterModule],
})
export class AppRoutingModule {}
```

## AOT Compilation (Angular)

AOT compiles templates at build time instead of runtime. Always use for release builds.

```bash
# AOT is default in production builds
ns build ios --release --env.aot

# Combined with snapshot for best Android performance
ns build android --release --env.aot --env.snapshot
```

## ListView Virtualization and View Recycling

ListView automatically recycles views. Use itemTemplateSelector for heterogeneous lists to maximize recycling efficiency.

```xml
<!-- Use ListView for any list over ~10 items -->
<ListView
  items="{{ items }}"
  itemTemplateSelector="{{ templateSelector }}"
  loadMoreItems="onLoadMore"
>
  <ListView.itemTemplates>
    <template key="header">
      <GridLayout columns="*, auto" class="p-4 bg-gray-100">
        <Label col="0" text="{{ title }}" class="font-bold text-lg" />
        <Label col="1" text="{{ count }}" />
      </GridLayout>
    </template>
    <template key="item">
      <StackLayout class="p-2">
        <Label text="{{ name }}" />
        <Label text="{{ description }}" class="text-sm text-gray-500" />
      </StackLayout>
    </template>
  </ListView.itemTemplates>
</ListView>
```

```typescript
// Template selector for view recycling
export function templateSelector(
  item: any,
  index: number,
  items: any[]
): string {
  return item.type === 'header' ? 'header' : 'item';
}

// Pagination with loadMoreItems
export function onLoadMore(args: EventData) {
  const listView = args.object as ListView;
  const vm = listView.bindingContext as MyViewModel;
  vm.loadNextPage();
}
```

For very complex cells, use the `@nativescript-community/ui-collectionview` plugin which provides more control over recycling.

## Image Optimization

```typescript
import { ImageSource } from '@nativescript/core';

// Use platform-specific density images
// App_Resources/Android/src/main/res/drawable-mdpi/logo.png    (1x)
// App_Resources/Android/src/main/res/drawable-hdpi/logo.png    (1.5x)
// App_Resources/Android/src/main/res/drawable-xhdpi/logo.png   (2x)
// App_Resources/Android/src/main/res/drawable-xxhdpi/logo.png  (3x)

// App_Resources/iOS/logo.png       (1x)
// App_Resources/iOS/logo@2x.png    (2x)
// App_Resources/iOS/logo@3x.png    (3x)

// Resize large images before displaying in lists
async function loadThumbnail(url: string, size: number): Promise<ImageSource> {
  const source = await ImageSource.fromUrl(url);
  return source.resize(size, size);
}

// Clear image caches on low memory
import { Application, ImageCache } from '@nativescript/core';

Application.on(Application.lowMemoryEvent, () => {
  ImageCache.prototype.clear();
});
```

## Chrome DevTools Profiling

```bash
# Start debugging with Chrome DevTools
ns debug ios --chrome
ns debug android --chrome

# Timeline profiling for startup analysis
ns run ios --env.timeline
ns run android --env.profile
```

In Chrome DevTools:
1. Open `chrome://inspect` in Chrome
2. Connect to the NativeScript runtime
3. Use the Performance tab to record frames
4. Look for long tasks (>16ms) in the flame chart

## Memory Management

```typescript
import { Page, EventData, Application } from '@nativescript/core';

// Clean up on page unload to prevent leaks
export function onUnloaded(args: EventData) {
  const page = args.object as Page;
  const vm = page.bindingContext as MyViewModel;
  vm.dispose();
}

// ViewModel with proper cleanup
class MyViewModel extends Observable {
  private subscriptions: Array<() => void> = [];
  private timers: number[] = [];

  addCleanup(fn: () => void) {
    this.subscriptions.push(fn);
  }

  startTimer(callback: () => void, interval: number) {
    const id = setInterval(callback, interval) as unknown as number;
    this.timers.push(id);
    return id;
  }

  dispose() {
    this.subscriptions.forEach((unsub) => unsub());
    this.subscriptions = [];
    this.timers.forEach((id) => clearInterval(id));
    this.timers = [];
  }
}

// Avoid closure leaks in list event handlers
// Bad — creates new closure per item, holds reference to item
items.forEach((item) => {
  item.on('tap', () => this.handleTap(item));
});

// Good — bind once, no extra closure
items.forEach((item) => {
  item.on('tap', this.handleTap.bind(this, item));
});
```

## Rules

- DO set `markingMode: 'none'` in `nativescript.config.ts` for all Android apps — it is the single biggest performance win.
- DO use lazy loading for Angular modules beyond the home screen — can improve startup by up to 5x.
- DO use `--env.aot` and `--env.snapshot` flags for release builds.
- DO use ListView (not ScrollView) for any dynamic list — it provides built-in view recycling.
- DO use `itemTemplateSelector` when your list has different item types to maximize view recycling.
- DO call `dispose()` on ViewModels in `onUnloaded` to clear subscriptions, timers, and native references.
- DO use `Utils.GC()` after navigating away from memory-heavy screens on Android.
- DO profile with Chrome DevTools before optimizing — measure first, optimize second.
- DO place density-specific images in the correct `drawable-*` (Android) or `@2x/@3x` (iOS) folders.
- DON'T use ScrollView with StackLayout for dynamic data lists — no view recycling occurs.
- DON'T create closures inside loops for event handlers — use `.bind()` instead.
- DON'T skip `--env.aot` in production Angular builds — JIT compilation adds seconds to startup.
- DON'T load large images directly into list items — resize to thumbnail dimensions first.
- DON'T ignore `lowMemoryEvent` — use it to clear caches and free resources.
