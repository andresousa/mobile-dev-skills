---
name: performance
description: When optimizing app performance, fixing lag, reducing bundle size, profiling, or improving list rendering. Use when the user says "performance," "slow," "lag," "re-render," "bundle size," "memory leak," "FlatList," "FlashList," or "profiling."
metadata:
  version: 2.0.0
  platform: react-native
---

# Performance

The goal is 60fps on mid-range devices. Always measure before optimizing.

## Lists — The #1 Performance Bottleneck

### Use Virtualized Lists

Never use ScrollView for dynamic data. Use FlashList or LegendList — even for short lists:

```typescript
import { FlashList } from '@shopify/flash-list';

<FlashList
  data={items}
  renderItem={({ item }) => <ItemCard item={item} />}
  estimatedItemSize={80}
  keyExtractor={(item) => item.id}
/>
```

### Pass Primitives to List Items

Passing objects forces deep comparison. Pass primitives to enable shallow `memo()`:

```typescript
// Bad — new object reference every render
const renderItem = ({ item }) => <ItemCard item={item} />;

// Good — primitives enable memo
const renderItem = ({ item }) => (
  <ItemCard id={item.id} title={item.title} imageUrl={item.imageUrl} />
);

const ItemCard = React.memo(({ id, title, imageUrl }) => (
  <View><Text>{title}</Text></View>
));
```

### Stabilize Callbacks

Use a single callback at the list root, not inline functions per item:

```typescript
// Bad — new function per item per render
renderItem={({ item }) => <Item onPress={() => handlePress(item.id)} />}

// Good — stable callback, item calls with ID
const handlePress = useCallback((id: string) => { /* ... */ }, []);
renderItem={({ item }) => <Item id={item.id} onPress={handlePress} />}
```

### Never Transform Data in Render

```typescript
// Bad — .filter() creates new array every render, breaks FlashList
<FlashList data={items.filter(i => i.active)} ... />

// Good — derive in store or useMemo
const activeItems = useMemo(() => items.filter(i => i.active), [items]);
<FlashList data={activeItems} ... />
```

### FlatList Tuning (when not using FlashList)

```typescript
<FlatList
  data={items}
  renderItem={renderItem}
  keyExtractor={(item) => item.id}
  getItemLayout={(_, index) => ({          // Skip measurement for fixed-height items
    length: ITEM_HEIGHT,
    offset: ITEM_HEIGHT * index,
    index,
  })}
  maxToRenderPerBatch={10}
  windowSize={5}                            // Render 5 screens (default 21)
  removeClippedSubviews={true}              // Unmount off-screen items (Android)
  initialNumToRender={10}
/>
```

### Heterogeneous Lists

Use `getItemType` for lists with different item layouts:

```typescript
<FlashList
  data={items}
  renderItem={({ item }) => item.type === 'header' ? <Header /> : <Card />}
  getItemType={(item) => item.type}
  estimatedItemSize={80}
/>
```

## Re-render Prevention

### Observer Granularity (MobX)

Wrap the smallest component, not the parent:

```typescript
// Bad — entire list re-renders
const ItemList = observer(() => (
  <FlashList data={store.items} renderItem={({ item }) => <ItemCard item={item} />} />
));

// Good — only changed items re-render
const ItemCard = observer(({ item }: { item: Item }) => (
  <View><Text>{item.name}</Text></View>
));
```

### Avoid Inline Objects in Render

```typescript
// Bad — new object every render
<View style={{ margin: 10 }} />

// Good — stable reference
const styles = { margin: 10 };  // module-level
<View style={styles} />
```

### Never Track Scroll Position in State

```typescript
// Bad — 60 setState calls per second
const [scrollY, setScrollY] = useState(0);
onScroll={(e) => setScrollY(e.nativeEvent.contentOffset.y)}

// Good — shared value on UI thread
const scrollY = useSharedValue(0);
onScroll={useAnimatedScrollHandler({ onScroll: (e) => { scrollY.value = e.contentOffset.y; } })}
```

## Images

Use `expo-image` instead of React Native's Image:

```typescript
import { Image } from 'expo-image';

<Image
  source={{ uri: imageUrl }}
  style={{ width: 200, height: 200 }}
  contentFit="cover"
  transition={200}
  placeholder={blurhash}
  recyclingKey={item.id}       // Proper recycling in lists
  priority="high"              // For above-the-fold images
/>
```

In lists, request images at 2x display size from your CDN — not the full resolution original.

## Animations

Only animate `transform` and `opacity` — these run on the GPU. Animating `width`, `height`, `margin`, or `padding` triggers layout recalculation every frame.

## Bundle Size

### Analyze

```bash
# JS bundle
npx source-map-explorer ios/main.jsbundle ios/main.jsbundle.map

# Or use the visualizer
npx react-native-bundle-visualizer
```

### Common Wins

- Avoid barrel imports — import directly: `import { debounce } from 'lodash/debounce'`
- Enable tree shaking (Expo SDK 52+): set `experiments.treeShaking: true` in metro config
- Replace heavy libraries: `moment` → `date-fns`, `lodash` → individual imports
- Lazy-load heavy screens with `React.lazy()` + `Suspense`
- Use `expo-font` config plugin for build-time font loading instead of runtime `useFonts`

### Hermes Optimization (Android)

Disable bundle compression to enable Hermes memory-mapped loading (~16% TTI improvement):

```groovy
// android/app/build.gradle
android {
    aaptOptions {
        noCompress += ["bundle"]
    }
}
```

Default in RN 0.79+.

## TTI (Time to Interactive) Measurement

```typescript
import performance from 'react-native-performance';

// Mark when app is interactive
performance.mark('app_interactive');

// Measure cold start
const tti = performance.measure('tti', 'nativeLaunchStart', 'app_interactive');
console.log(`TTI: ${tti.duration}ms`);
```

Target metrics:
- Cold start: < 1.5s
- Warm start: < 500ms
- Screen transition: < 300ms

## Profiling

### JS Thread

```bash
npx expo start --dev-client
# Enable Performance Monitor in dev menu — JS FPS should be 60
```

### React DevTools

```bash
npx react-devtools
```

Record an interaction, look for:
- Components rendering when they shouldn't
- Render durations > 16ms

### Native Profiling

- **iOS**: Xcode Instruments → Time Profiler
- **Android**: Android Studio → CPU Profiler

## React Compiler Compatibility

If using React Compiler (React 19+):

- Use `.get()` / `.set()` instead of `.value` for Reanimated shared values
- Destructure hook returns early — dotting into objects breaks compiler memoization

```typescript
// Bad — breaks React Compiler
const result = useQuery();
return <Text>{result.data.name}</Text>;

// Good
const { data } = useQuery();
return <Text>{data.name}</Text>;
```

## Rules

- Measure first, optimize second — don't guess at bottlenecks
- Use FlashList or LegendList over FlatList for better performance out of the box
- Pass primitives to list items, stabilize callbacks
- Use `expo-image` instead of React Native's `Image`
- Animate only `transform` and `opacity` — never layout properties
- Never track scroll position in `useState` — use Reanimated shared values
- Avoid barrel exports in large codebases — they prevent tree-shaking
- Keep list items lightweight — no hooks, no queries, no context consumers
