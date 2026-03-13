---
name: state-management
description: When working with app state, stores, data persistence, or reactive patterns. Use when the user says "state management," "MobX," "Zustand," "store," "observable," "persist data," or "AsyncStorage."
metadata:
  version: 2.0.0
  platform: react-native
---

# State Management

Patterns for managing app state in React Native. Choose the approach that fits your app.

## Options Overview

| Library | Pattern | Best For |
|---------|---------|----------|
| MobX | Observable classes, singletons | Apps with complex domain logic, MVVM architecture |
| Zustand | Hook-based stores | Simpler apps, teams that prefer hooks over classes |
| Jotai | Atomic state | Granular reactivity, many independent pieces of state |

Pick one and stay consistent across the app.

## MobX

Observable classes with `makeAutoObservable`, exported as singletons.

```typescript
import { makeAutoObservable, runInAction } from 'mobx';
import AsyncStorage from '@react-native-async-storage/async-storage';

class SettingsViewModel {
  unit: 'metric' | 'imperial' = 'metric';
  notificationsEnabled = true;

  constructor() {
    makeAutoObservable(this);
    this.hydrate();
  }

  get unitLabel() {
    return this.unit === 'metric' ? 'km' : 'mi';
  }

  setUnit(unit: 'metric' | 'imperial') {
    this.unit = unit;
    this.persist();
  }

  toggleNotifications() {
    this.notificationsEnabled = !this.notificationsEnabled;
    this.persist();
  }

  private async hydrate() {
    const data = await AsyncStorage.getItem('settings');
    if (data) {
      const parsed = JSON.parse(data);
      runInAction(() => {
        this.unit = parsed.unit ?? this.unit;
        this.notificationsEnabled = parsed.notificationsEnabled ?? this.notificationsEnabled;
      });
    }
  }

  private persist() {
    AsyncStorage.setItem('settings', JSON.stringify({
      unit: this.unit,
      notificationsEnabled: this.notificationsEnabled,
    }));
  }
}

export const settingsViewModel = new SettingsViewModel();
```

Consume with `observer()`:

```typescript
import { observer } from 'mobx-react-lite';
import { settingsViewModel } from '@/viewmodels/SettingsViewModel';

export default observer(function SettingsScreen() {
  return (
    <View>
      <Text>Unit: {settingsViewModel.unitLabel}</Text>
      <Switch
        value={settingsViewModel.notificationsEnabled}
        onValueChange={() => settingsViewModel.toggleNotifications()}
      />
    </View>
  );
});
```

## Zustand

Hook-based stores with built-in persistence:

```typescript
import { create } from 'zustand';
import { persist, createJSONStorage } from 'zustand/middleware';
import AsyncStorage from '@react-native-async-storage/async-storage';

interface SettingsState {
  unit: 'metric' | 'imperial';
  notificationsEnabled: boolean;
  setUnit: (unit: 'metric' | 'imperial') => void;
  toggleNotifications: () => void;
}

export const useSettingsStore = create<SettingsState>()(
  persist(
    (set) => ({
      unit: 'metric',
      notificationsEnabled: true,
      setUnit: (unit) => set({ unit }),
      toggleNotifications: () => set((s) => ({
        notificationsEnabled: !s.notificationsEnabled,
      })),
    }),
    {
      name: 'settings-storage',
      storage: createJSONStorage(() => AsyncStorage),
    }
  )
);
```

Consume with hooks:

```typescript
export default function SettingsScreen() {
  const { unit, notificationsEnabled, toggleNotifications } = useSettingsStore();
  return (
    <View>
      <Text>Unit: {unit}</Text>
      <Switch value={notificationsEnabled} onValueChange={toggleNotifications} />
    </View>
  );
}
```

Use selectors in list items to avoid re-rendering the entire list:

```typescript
// Only re-renders when this specific item changes
const item = useSettingsStore((s) => s.items[id]);
```

## Jotai (Atomic)

For fine-grained reactivity with minimal boilerplate:

```typescript
import { atom, useAtom } from 'jotai';
import { atomWithStorage } from 'jotai/utils';
import AsyncStorage from '@react-native-async-storage/async-storage';

const unitAtom = atomWithStorage('unit', 'metric', AsyncStorage);
const notificationsAtom = atomWithStorage('notifications', true, AsyncStorage);

// Derived atom
const unitLabelAtom = atom((get) => get(unitAtom) === 'metric' ? 'km' : 'mi');
```

## Async Operations

### MobX

```typescript
async fetchData() {
  this.isLoading = true;
  try {
    const result = await api.getData();
    runInAction(() => {
      this.data = result;
      this.isLoading = false;
    });
  } catch (error) {
    runInAction(() => {
      this.error = error;
      this.isLoading = false;
    });
  }
}
```

### Zustand

```typescript
fetchData: async () => {
  set({ isLoading: true });
  try {
    const data = await api.getData();
    set({ data, isLoading: false });
  } catch (error) {
    set({ error, isLoading: false });
  }
},
```

## React State Patterns

For local component state, these patterns apply regardless of library:

### Minimize State

Derive values during render instead of storing them:

```typescript
// Bad — redundant state
const [items, setItems] = useState([]);
const [count, setCount] = useState(0); // derived from items.length

// Good — derive it
const [items, setItems] = useState([]);
const count = items.length;
```

### Dispatch Updaters for Dependent State

```typescript
// Bad — stale closure
setCount(count + 1);

// Good — uses latest value
setCount((prev) => prev + 1);
```

### Fallback State

Use `undefined` initial + nullish coalescing for reactive defaults:

```typescript
const [override, setOverride] = useState<string | undefined>();
const displayValue = override ?? props.defaultValue;
```

## Rendering Safety

### Never Use `&&` with Falsy Values

```typescript
// Crashes — renders "0" as text outside <Text>
{count && <ItemList />}

// Safe
{count > 0 && <ItemList />}
// Or
{count ? <ItemList /> : null}
```

### Always Wrap Strings in Text

```typescript
// Crashes — string child of View
<View>{message}</View>

// Safe
<View><Text>{message}</Text></View>
```

## Rules

- One store per domain concern — don't create mega-stores
- Choose one library and stay consistent across the app
- Always `runInAction` after async boundaries (MobX)
- Hydrate state at initialization — data should be ready before first render
- Persist to AsyncStorage — fire-and-forget writes (don't await)
- Use computed/derived values instead of storing redundant state
- Never destructure MobX observables — `vm.value` tracks, `const { value } = vm` doesn't
- Use Zustand selectors in list items to avoid re-rendering the whole list
- Keep stores/viewmodels framework-agnostic — no React imports in store files
