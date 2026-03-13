---
name: performance
description: When optimizing Capacitor app performance, reducing bundle size, improving WebView load times, or diagnosing sluggish behavior. Use when the user says "performance," "slow," "bundle size," "lazy loading," "optimize," or "WebView."
metadata:
  version: 1.0.0
  platform: capacitor
---

# Performance

Capacitor apps run web code in a native WebView. Performance optimization focuses on: small bundle sizes, fast initial load, efficient native bridge calls, and GPU-accelerated rendering.

## Target Metrics

| Metric | Target | Why |
|--------|--------|-----|
| Initial JS bundle (compressed) | < 170 KB | Fast first paint |
| Time to Interactive | < 2s | Feels instant after splash |
| Largest Contentful Paint | < 1.5s | Content visible quickly |
| Frame rate | 60 fps | Smooth scrolling/animations |
| Native bridge calls | Batched | Each call has overhead |

## Bundle Size Optimization

### Code Splitting and Lazy Loading

Lazy loading is the single most impactful optimization. Load only the code needed for the current route.

```typescript
// React — lazy routes
import { lazy, Suspense } from 'react';

const Settings = lazy(() => import('./pages/Settings'));
const Profile = lazy(() => import('./pages/Profile'));

function App() {
  return (
    <Suspense fallback={<LoadingSpinner />}>
      <Routes>
        <Route path="/" element={<Home />} />         {/* Eager — initial route */}
        <Route path="/settings" element={<Settings />} /> {/* Lazy */}
        <Route path="/profile" element={<Profile />} />   {/* Lazy */}
      </Routes>
    </Suspense>
  );
}
```

```typescript
// Vue — lazy routes
const routes = [
  { path: '/', component: Home },
  { path: '/settings', component: () => import('./pages/Settings.vue') },
  { path: '/profile', component: () => import('./pages/Profile.vue') },
];
```

### Tree Shaking

```typescript
// Good — import only what you need
import { Camera } from '@capacitor/camera';
import { format } from 'date-fns';

// Bad — imports entire library
import * as dateFns from 'date-fns';
import * as CapacitorPlugins from '@capacitor/core';
```

### Bundle Analysis

```bash
# Vite
npx vite-bundle-visualizer

# Webpack
npx webpack-bundle-analyzer dist/stats.json
```

### Compression

```typescript
// vite.config.ts
import viteCompression from 'vite-plugin-compression';

export default defineConfig({
  plugins: [
    viteCompression({ algorithm: 'gzip' }),
    viteCompression({ algorithm: 'brotliCompress' }),
  ],
  build: {
    target: 'es2020',
    minify: 'terser',
    rollupOptions: {
      output: {
        manualChunks: {
          vendor: ['react', 'react-dom'],
          ionic: ['@ionic/react'],
        },
      },
    },
  },
});
```

## Image Optimization

Images often account for the majority of bundle and load time.

```typescript
// Use WebP — 25-35% smaller than JPEG, supported by iOS and Android WebViews
// Convert at build time or use a CDN with auto-format

// Lazy load images
<img src={photo} loading="lazy" decoding="async" alt="..." />

// Responsive images
<img
  srcSet="photo-320w.webp 320w, photo-640w.webp 640w, photo-1280w.webp 1280w"
  sizes="(max-width: 640px) 100vw, 640px"
  src="photo-640w.webp"
  loading="lazy"
  alt="..."
/>
```

## Native Bridge Call Optimization

Every call across the JS-to-native bridge has overhead (~1-5ms per call). Batch operations when possible.

```typescript
// Bad — multiple individual calls
for (const key of keys) {
  await Preferences.set({ key, value: data[key] });
}

// Better — batch into a single native call or reduce calls
await Preferences.set({
  key: 'appState',
  value: JSON.stringify(data),   // Single call, serialized
});
```

### Camera: Use URI Instead of Base64

For large images, `CameraResultType.Base64` forces the entire image to be serialized across the bridge as a string. Use `CameraResultType.Uri` instead and load the image via its file path.

```typescript
// Bad — large base64 string crosses the bridge (~4MB for a 12MP photo)
const photo = await Camera.getPhoto({ resultType: CameraResultType.Base64, quality: 90 });

// Better — only a short URI string crosses the bridge
const photo = await Camera.getPhoto({ resultType: CameraResultType.Uri, quality: 90 });
// Access via photo.webPath for display, or read the file only when needed
```

### Plugin Availability Check

Before calling a native plugin API, verify the plugin is available on the current platform. This prevents crashes on web and provides a clean fallback path.

```typescript
import { Capacitor } from '@capacitor/core';

async function scanBarcode() {
  if (!Capacitor.isPluginAvailable('BarcodeScanner')) {
    // Fallback for web or missing plugin
    return promptManualEntry();
  }
  const { BarcodeScanner } = await import('@example/barcode-scanner');
  return BarcodeScanner.scan();
}
```

```typescript
// Bad — checking network on every API call
async function fetchData() {
  const status = await Network.getStatus();        // Bridge call
  if (!status.connected) return cached;
  return fetch('/api/data');
}

// Better — listen once, cache the status
let isOnline = true;
Network.addListener('networkStatusChange', (status) => {
  isOnline = status.connected;
});

async function fetchData() {
  if (!isOnline) return cached;      // No bridge call
  return fetch('/api/data');
}
```

## Lazy-Load Native Plugins

Do not import all plugins at the top level. Import them when needed:

```typescript
// Bad — loaded at startup even if camera is never used
import { Camera } from '@capacitor/camera';

// Better — dynamic import when feature is accessed
async function takePhoto() {
  const { Camera, CameraResultType } = await import('@capacitor/camera');
  return Camera.getPhoto({ resultType: CameraResultType.Uri, quality: 85 });
}

// Dynamic imports also work well for heavy utility libraries
async function generatePDF() {
  const { jsPDF } = await import('jspdf');
  // ...
}
```

## Rendering Performance

### Virtual Scrolling for Long Lists

```typescript
// React — use @tanstack/react-virtual or react-window
import { useVirtualizer } from '@tanstack/react-virtual';

function VirtualList({ items }: { items: Item[] }) {
  const parentRef = useRef<HTMLDivElement>(null);
  const virtualizer = useVirtualizer({
    count: items.length,
    getScrollElement: () => parentRef.current,
    estimateSize: () => 64,
    overscan: 5,
  });

  return (
    <div ref={parentRef} style={{ height: '100%', overflow: 'auto' }}>
      <div style={{ height: virtualizer.getTotalSize() }}>
        {virtualizer.getVirtualItems().map((row) => (
          <div key={row.key} style={{
            position: 'absolute',
            top: row.start,
            height: row.size,
            width: '100%',
          }}>
            <ListItem item={items[row.index]} />
          </div>
        ))}
      </div>
    </div>
  );
}
```

### Ionic Virtual Scroll

```typescript
// IonContent provides efficient scrolling; for very large lists:
import { IonVirtualScroll, IonItem, IonLabel } from '@ionic/react';

// Note: Ionic's virtual scroll is available in Angular; for React, use @tanstack/react-virtual
```

### GPU-Accelerated CSS

```css
/* Use transform/opacity for animations — composited by GPU */
.card {
  transform: translateZ(0);       /* Force GPU layer */
  will-change: transform;         /* Hint for upcoming animation */
  contain: layout style paint;    /* Limit browser recalculation scope */
}

/* Apply will-change only to elements that will animate.
   Overuse wastes GPU memory. Remove it after animation completes
   for one-off animations via JS (element.style.willChange = 'auto'). */
```

### Debounce Expensive Operations

```typescript
import { useDebouncedCallback } from 'use-debounce';

function SearchInput() {
  const [query, setQuery] = useState('');

  const debouncedSearch = useDebouncedCallback((value: string) => {
    performSearch(value);
  }, 300);

  return (
    <input
      value={query}
      onChange={(e) => {
        setQuery(e.target.value);
        debouncedSearch(e.target.value);
      }}
    />
  );
}
```

## Startup Optimization

```typescript
// 1. Defer non-critical initialization
async function initApp() {
  // Critical: auth state, theme
  await hydrateAuth();
  applyTheme();

  // Hide splash — app is visually ready
  await SplashScreen.hide({ fadeOutDuration: 300 });

  // Non-critical: analytics, crash reporting, prefetch
  setTimeout(() => {
    initAnalytics();
    initCrashReporting();
    prefetchCommonData();
  }, 1000);
}

// 2. Use skeleton screens instead of spinners
function HomeScreen() {
  const { data, isLoading } = useQuery({ queryKey: ['feed'], queryFn: fetchFeed });

  if (isLoading) return <FeedSkeleton />;   // Skeleton, not spinner
  return <FeedList items={data} />;
}
```

## WebView-Specific Considerations

```typescript
// Disable unnecessary WebView features (in capacitor.config.ts)
const config: CapacitorConfig = {
  // ...
  ios: {
    contentInset: 'automatic',
    allowsLinkPreview: false,         // Disable link previews
  },
  android: {
    allowMixedContent: false,
    captureInput: true,               // Better keyboard handling
    webContentsDebuggingEnabled: false, // Disable in production
  },
};
```

## Profiling Tools

| Tool | Platform | Purpose |
|------|----------|---------|
| Chrome DevTools | Android | JS profiling, network, memory |
| Safari Web Inspector | iOS | JS profiling, timeline |
| Xcode Instruments | iOS | Native + WebView performance |
| Android Profiler | Android | Memory, CPU, network |
| Lighthouse | Web/PWA | Performance audit |
| `vite-bundle-visualizer` | Build | Bundle size analysis |

### Remote Debugging

```bash
# Android: Enable in capacitor.config.ts, then chrome://inspect
# iOS: Safari > Develop > [Device] > [App WebView]
```

## Rules

- Keep initial JS bundle under 170 KB compressed
- Lazy-load routes and heavy plugins — do not import everything at startup
- Batch native bridge calls; each call adds ~1-5ms overhead
- Use virtual scrolling for lists over 50-100 items
- Only animate `transform`, `opacity`, `filter` for 60fps
- Use WebP images with lazy loading
- Profile on real low-end Android devices, not just iOS simulators
- Defer non-critical initialization until after splash screen hides
- Use skeleton screens instead of loading spinners for perceived performance
- Analyze bundle size regularly with visualization tools
