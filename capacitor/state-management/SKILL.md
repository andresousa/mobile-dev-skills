---
name: state-management
description: When choosing or implementing state management in a Capacitor app. Use when the user says "state management," "global state," "store," "persistence," "app state," or discusses data flow patterns.
metadata:
  version: 1.0.0
  platform: capacitor
---

# State Management

State management in Capacitor apps uses standard web framework patterns. Since Capacitor runs your web app in a WebView, use whatever state management works best for your chosen framework.

## Framework-Specific Recommendations

| Framework | Recommended | Alternative |
|-----------|-------------|-------------|
| React | Zustand | TanStack Query, Jotai, Redux Toolkit |
| Vue | Pinia | Vuex (legacy) |
| Angular | NgRx Signals | NgRx Store, RxJS services |
| Svelte | Svelte stores | — |

## React: Zustand (Recommended)

Lightweight, hook-based, no boilerplate. Works well with Capacitor's lifecycle.

```typescript
// stores/authStore.ts
import { create } from 'zustand';
import { persist, createJSONStorage } from 'zustand/middleware';
import { Preferences } from '@capacitor/preferences';

// Custom storage adapter using Capacitor Preferences
const capacitorStorage = {
  getItem: async (name: string) => {
    const { value } = await Preferences.get({ key: name });
    return value;
  },
  setItem: async (name: string, value: string) => {
    await Preferences.set({ key: name, value });
  },
  removeItem: async (name: string) => {
    await Preferences.remove({ key: name });
  },
};

interface AuthState {
  token: string | null;
  user: User | null;
  isAuthenticated: boolean;
  login: (token: string, user: User) => void;
  logout: () => void;
}

export const useAuthStore = create<AuthState>()(
  persist(
    (set) => ({
      token: null,
      user: null,
      isAuthenticated: false,
      login: (token, user) => set({ token, user, isAuthenticated: true }),
      logout: () => set({ token: null, user: null, isAuthenticated: false }),
    }),
    {
      name: 'auth-storage',
      storage: createJSONStorage(() => capacitorStorage),
    }
  )
);
```

## React: TanStack Query (Server State)

For server-state (API data), use TanStack Query alongside your client-state solution:

```typescript
// hooks/useProfile.ts
import { useQuery, useMutation, useQueryClient } from '@tanstack/react-query';

export function useProfile(userId: string) {
  return useQuery({
    queryKey: ['profile', userId],
    queryFn: () => api.getProfile(userId),
    staleTime: 5 * 60 * 1000,      // 5 minutes
    gcTime: 30 * 60 * 1000,         // 30 minutes in cache
  });
}

export function useUpdateProfile() {
  const queryClient = useQueryClient();
  return useMutation({
    mutationFn: (data: ProfileUpdate) => api.updateProfile(data),
    onSuccess: (_, variables) => {
      queryClient.invalidateQueries({ queryKey: ['profile'] });
    },
  });
}
```

## Vue: Pinia

```typescript
// stores/auth.ts
import { defineStore } from 'pinia';
import { Preferences } from '@capacitor/preferences';

export const useAuthStore = defineStore('auth', {
  state: () => ({
    token: null as string | null,
    user: null as User | null,
  }),
  getters: {
    isAuthenticated: (state) => !!state.token,
  },
  actions: {
    async login(token: string, user: User) {
      this.token = token;
      this.user = user;
      await Preferences.set({ key: 'auth_token', value: token });
    },
    async logout() {
      this.token = null;
      this.user = null;
      await Preferences.remove({ key: 'auth_token' });
    },
    async hydrate() {
      const { value } = await Preferences.get({ key: 'auth_token' });
      if (value) {
        this.token = value;
        // Fetch user from API...
      }
    },
  },
});
```

## Capacitor App State Events

Capacitor-specific state events that affect your state management:

```typescript
import { App } from '@capacitor/app';

// Handle app pause/resume
App.addListener('appStateChange', async ({ isActive }) => {
  if (isActive) {
    // App resumed — refresh stale data
    queryClient.invalidateQueries();
    // Or rehydrate stores
    await useAuthStore.getState().hydrate?.();
  } else {
    // App backgrounded — persist critical state
    await persistCriticalState();
  }
});

// Handle app restoration (Android may kill backgrounded WebView)
App.addListener('appRestoredResult', (data) => {
  // Restore any plugin call results that were pending
  // when the app was killed
});
```

## Persistence with @capacitor/preferences

`@capacitor/preferences` is a native key-value store. Use it for small amounts of data (tokens, settings, flags). Do NOT use it for large datasets — use SQLite instead.

```typescript
import { Preferences } from '@capacitor/preferences';

// Set
await Preferences.set({ key: 'theme', value: 'dark' });

// Get
const { value } = await Preferences.get({ key: 'theme' });

// Remove
await Preferences.remove({ key: 'theme' });

// Clear all
await Preferences.clear();

// List keys
const { keys } = await Preferences.keys();
```

## Pattern: State Hydration on App Start

```typescript
// App.tsx or main.ts
import { SplashScreen } from '@capacitor/splash-screen';

async function initializeApp() {
  // Rehydrate persisted state before showing UI
  const { value: token } = await Preferences.get({ key: 'auth_token' });
  if (token) {
    useAuthStore.getState().login(token, await fetchUser(token));
  }

  const { value: theme } = await Preferences.get({ key: 'theme' });
  if (theme) {
    document.documentElement.setAttribute('data-theme', theme);
  }

  // All state loaded — hide splash screen
  await SplashScreen.hide();
}
```

## Rules

- Use your web framework's standard state management — Capacitor does not impose patterns
- Separate client state (Zustand/Pinia) from server state (TanStack Query)
- Use `@capacitor/preferences` for lightweight persistence (tokens, settings)
- Use SQLite for structured or large data (see offline-first skill)
- Always handle `appStateChange` events to refresh stale data on resume
- Keep global state minimal — only app-wide concerns (auth, theme, language)
- Persist critical state before the app backgrounds; Android may kill the WebView
- Hydrate persisted state before hiding the splash screen
