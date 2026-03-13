---
name: state-management
description: When managing application state in NativeScript across any flavor — Observable for vanilla TS, NgRx for Angular, Pinia for Vue, Svelte stores, or shared singleton services. Use when the user says "state," "Observable," "ObservableArray," "data binding," "NgRx," "Pinia," "Vuex," "Svelte store," "writable," "singleton service," or "ApplicationSettings."
metadata:
  version: 1.0.0
  platform: nativescript
  category: state-management
---

# State Management

State management patterns for each NativeScript flavor plus cross-framework approaches.

## Observable / ObservableArray (Vanilla TypeScript)

The core NativeScript state primitive. ViewModels extend `Observable` and call `notifyPropertyChange` to update the UI.

```typescript
import { Observable, ObservableArray } from '@nativescript/core';

export class AppViewModel extends Observable {
  private _count = 0;
  private _items = new ObservableArray<string>();

  get count(): number {
    return this._count;
  }

  set count(value: number) {
    if (this._count !== value) {
      this._count = value;
      this.notifyPropertyChange('count', value);
    }
  }

  get items(): ObservableArray<string> {
    return this._items;
  }

  increment() {
    this.count++;
  }

  addItem(item: string) {
    this._items.push(item);  // ObservableArray auto-notifies UI
  }

  removeItem(index: number) {
    this._items.splice(index, 1);  // UI updates automatically
  }
}
```

```xml
<!-- home-page.xml — data binding -->
<Page navigatingTo="onNavigatingTo">
  <StackLayout>
    <Label text="{{ 'Count: ' + count }}" />
    <Button text="Increment" tap="{{ increment }}" />
    <ListView items="{{ items }}">
      <ListView.itemTemplate>
        <Label text="{{ $value }}" />
      </ListView.itemTemplate>
    </ListView>
  </StackLayout>
</Page>
```

```typescript
// home-page.ts — bind view model to page
import { NavigatedData, Page } from '@nativescript/core';
import { AppViewModel } from '../../viewmodels/app-view-model';

export function onNavigatingTo(args: NavigatedData) {
  const page = <Page>args.object;
  page.bindingContext = new AppViewModel();
}
```

## NgRx (Angular)

Full Redux-style state management for Angular NativeScript apps:

```typescript
// store/app.state.ts
export interface AppState {
  items: Item[];
  loading: boolean;
  error: string | null;
}

export const initialState: AppState = {
  items: [],
  loading: false,
  error: null,
};

// store/app.actions.ts
import { createAction, props } from '@ngrx/store';

export const loadItems = createAction('[Items] Load');
export const loadItemsSuccess = createAction('[Items] Load Success', props<{ items: Item[] }>());
export const loadItemsFailure = createAction('[Items] Load Failure', props<{ error: string }>());

// store/app.reducer.ts
import { createReducer, on } from '@ngrx/store';

export const appReducer = createReducer(
  initialState,
  on(loadItems, (state) => ({ ...state, loading: true })),
  on(loadItemsSuccess, (state, { items }) => ({ ...state, items, loading: false })),
  on(loadItemsFailure, (state, { error }) => ({ ...state, error, loading: false })),
);

// store/app.effects.ts
import { Injectable } from '@angular/core';
import { Actions, createEffect, ofType } from '@ngrx/effects';
import { catchError, map, mergeMap } from 'rxjs/operators';

@Injectable()
export class AppEffects {
  loadItems$ = createEffect(() =>
    this.actions$.pipe(
      ofType(loadItems),
      mergeMap(() =>
        this.itemService.getAll().pipe(
          map((items) => loadItemsSuccess({ items })),
          catchError((error) => of(loadItemsFailure({ error: error.message }))),
        ),
      ),
    ),
  );

  constructor(private actions$: Actions, private itemService: ItemService) {}
}

// Component usage
@Component({ /* ... */ })
export class ItemListComponent {
  items$ = this.store.select((state) => state.items);

  constructor(private store: Store<{ app: AppState }>) {
    this.store.dispatch(loadItems());
  }
}
```

## Pinia (Vue 3 + NativeScript-Vue)

```typescript
// stores/items.ts
import { defineStore } from 'pinia';

export const useItemsStore = defineStore('items', {
  state: () => ({
    items: [] as Item[],
    loading: false,
  }),
  getters: {
    itemCount: (state) => state.items.length,
    getById: (state) => (id: string) => state.items.find((i) => i.id === id),
  },
  actions: {
    async fetchItems() {
      this.loading = true;
      try {
        const response = await fetch('https://api.example.com/items');
        this.items = await response.json();
      } finally {
        this.loading = false;
      }
    },
  },
});
```

```vue
<script setup>
import { useItemsStore } from '../stores/items';

const store = useItemsStore();
store.fetchItems();
</script>

<template>
  <Page>
    <ListView :items="store.items">
      <template #default="{ item }">
        <Label :text="item.name" />
      </template>
    </ListView>
  </Page>
</template>
```

## Svelte Stores

```typescript
// stores/items.ts
import { writable, derived } from 'svelte/store';

export const items = writable<Item[]>([]);
export const loading = writable(false);
export const itemCount = derived(items, ($items) => $items.length);

export async function fetchItems() {
  loading.set(true);
  try {
    const response = await fetch('https://api.example.com/items');
    items.set(await response.json());
  } finally {
    loading.set(false);
  }
}
```

```svelte
<script>
  import { items, loading, fetchItems } from '../stores/items';
  import { onMount } from 'svelte';

  onMount(() => fetchItems());
</script>

{#if $loading}
  <activityIndicator busy={true} />
{:else}
  <listView items={$items}>
    <Template let:item>
      <label text={item.name} />
    </Template>
  </listView>
{/if}
```

## Singleton Service Pattern (Framework-Agnostic)

Works across all NativeScript flavors. Uses `ApplicationSettings` for persistence:

```typescript
// services/auth-service.ts
import { ApplicationSettings } from '@nativescript/core';

class AuthService {
  private static instance: AuthService;
  private _token: string | null = null;

  static getInstance(): AuthService {
    if (!AuthService.instance) {
      AuthService.instance = new AuthService();
    }
    return AuthService.instance;
  }

  get isAuthenticated(): boolean {
    return !!this.token;
  }

  get token(): string | null {
    if (!this._token) {
      this._token = ApplicationSettings.getString('auth_token', null);
    }
    return this._token;
  }

  login(token: string) {
    this._token = token;
    ApplicationSettings.setString('auth_token', token);
  }

  logout() {
    this._token = null;
    ApplicationSettings.remove('auth_token');
  }
}

export const authService = AuthService.getInstance();
```

## ApplicationSettings (Key-Value Persistence)

Built-in key-value storage backed by `NSUserDefaults` (iOS) and `SharedPreferences` (Android):

```typescript
import { ApplicationSettings } from '@nativescript/core';

// Store primitives
ApplicationSettings.setString('username', 'john');
ApplicationSettings.setNumber('loginCount', 5);
ApplicationSettings.setBoolean('onboarded', true);

// Retrieve with defaults
const username = ApplicationSettings.getString('username', 'guest');
const count = ApplicationSettings.getNumber('loginCount', 0);
const onboarded = ApplicationSettings.getBoolean('onboarded', false);

// Remove and check
ApplicationSettings.remove('username');
const hasKey = ApplicationSettings.hasKey('username'); // false
```

## Rules

- DO use `notifyPropertyChange` in every setter when extending Observable — the UI will not update without it
- DO use `ObservableArray` instead of plain arrays for list data bound to `ListView` — it handles insert/remove notifications automatically
- DO use `ApplicationSettings` for simple key-value persistence — it maps to native storage on each platform
- DO prefer Pinia over Vuex for new NativeScript-Vue 3 projects — Vuex is legacy
- DO use the singleton service pattern for shared state that needs to work across all flavors
- DON'T mutate ObservableArray items in-place without calling `notifyPropertyChange` — changes to item properties require manual notification
- DON'T store large objects in ApplicationSettings — it is designed for small primitives, not JSON blobs
- DON'T forget to dispose subscriptions in `onUnloaded` — leaked subscriptions cause memory issues
- DON'T use Vuex with NativeScript-Vue 3 — use Pinia instead
