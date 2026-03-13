---
name: offline-first
description: When building apps that work without internet, implementing local databases, sync engines, or data caching. Use when the user says "offline," "offline-first," "sync," "local database," "WatermelonDB," "SQLite," or "cache."
metadata:
  version: 1.0.0
  platform: react-native
---

# Offline-First

Patterns for apps that work without internet and sync when connectivity returns.

## When to Go Offline-First

- User creates or edits data that must persist (notes, forms, lists)
- App is used in areas with unreliable connectivity
- Data needs to be available instantly without loading spinners
- Multi-device sync is a requirement

When NOT needed: read-only content apps, simple settings (use AsyncStorage), apps that always require a live connection.

## Storage Options

| Solution | Best For | Capacity |
|----------|----------|----------|
| AsyncStorage | Key-value settings, small data | ~6MB |
| expo-sqlite | Relational data, queries, larger datasets | Unlimited |
| WatermelonDB | Large datasets with sync, reactive queries | Unlimited |
| MMKV | High-frequency reads/writes, performance-critical | ~unlimited |

## AsyncStorage (Simple)

Good for settings, user preferences, small caches:

```typescript
import AsyncStorage from '@react-native-async-storage/async-storage';

// Store
await AsyncStorage.setItem('user_prefs', JSON.stringify(prefs));

// Retrieve
const data = await AsyncStorage.getItem('user_prefs');
const prefs = data ? JSON.parse(data) : defaults;
```

## SQLite (Medium Complexity)

For relational data with queries:

```bash
npx expo install expo-sqlite
```

```typescript
import * as SQLite from 'expo-sqlite';

const db = await SQLite.openDatabaseAsync('myapp.db');

// Create table
await db.execAsync(`
  CREATE TABLE IF NOT EXISTS items (
    id TEXT PRIMARY KEY,
    title TEXT NOT NULL,
    completed INTEGER DEFAULT 0,
    updated_at INTEGER NOT NULL
  )
`);

// Insert
await db.runAsync(
  'INSERT INTO items (id, title, updated_at) VALUES (?, ?, ?)',
  [id, title, Date.now()]
);

// Query
const items = await db.getAllAsync('SELECT * FROM items WHERE completed = 0');
```

## WatermelonDB (Complex Sync)

For apps with large datasets and server sync:

```bash
npm install @nozbe/watermelondb
```

### Schema

```typescript
// model/schema.ts
import { appSchema, tableSchema } from '@nozbe/watermelondb';

export const schema = appSchema({
  version: 1,
  tables: [
    tableSchema({
      name: 'tasks',
      columns: [
        { name: 'title', type: 'string' },
        { name: 'is_completed', type: 'boolean' },
        { name: 'created_at', type: 'number' },
        { name: 'updated_at', type: 'number' },
      ],
    }),
  ],
});
```

### Model

```typescript
// model/Task.ts
import { Model } from '@nozbe/watermelondb';
import { field, date, readonly } from '@nozbe/watermelondb/decorators';

export class Task extends Model {
  static table = 'tasks';

  @field('title') title!: string;
  @field('is_completed') isCompleted!: boolean;
  @readonly @date('created_at') createdAt!: Date;
  @date('updated_at') updatedAt!: Date;
}
```

### Sync Engine

```typescript
import { synchronize } from '@nozbe/watermelondb/sync';

async function sync(database: Database) {
  await synchronize({
    database,
    pullChanges: async ({ lastPulledAt }) => {
      const response = await fetch(
        `${API_URL}/sync?last_pulled_at=${lastPulledAt}`
      );
      const { changes, timestamp } = await response.json();
      return { changes, timestamp };
    },
    pushChanges: async ({ changes }) => {
      await fetch(`${API_URL}/sync`, {
        method: 'POST',
        body: JSON.stringify(changes),
      });
    },
  });
}
```

## MMKV (High Performance)

For performance-critical storage (faster than AsyncStorage):

```bash
npm install react-native-mmkv
```

```typescript
import { MMKV } from 'react-native-mmkv';

const storage = new MMKV();

// Synchronous — no async/await needed
storage.set('user.name', 'John');
const name = storage.getString('user.name');

storage.set('user.age', 30);
const age = storage.getNumber('user.age');

storage.set('onboarded', true);
const onboarded = storage.getBoolean('onboarded');
```

### MMKV as Zustand Storage

```typescript
import { create } from 'zustand';
import { persist, createJSONStorage, StateStorage } from 'zustand/middleware';
import { MMKV } from 'react-native-mmkv';

const storage = new MMKV();

const mmkvStorage: StateStorage = {
  getItem: (name) => storage.getString(name) ?? null,
  setItem: (name, value) => storage.set(name, value),
  removeItem: (name) => storage.delete(name),
};

export const useStore = create(
  persist(storeDefinition, {
    name: 'app-store',
    storage: createJSONStorage(() => mmkvStorage),
  })
);
```

## Conflict Resolution

When syncing, conflicts happen. Common strategies:

| Strategy | When to Use |
|----------|-------------|
| Last write wins | Simple apps, non-critical data |
| Server wins | Authoritative server, multiple clients |
| Client wins | Offline-heavy, user edits are sacred |
| Merge | Collaborative editing (complex) |

## Network-Aware Data Fetching

```typescript
import NetInfo from '@react-native-community/netinfo';

async function fetchWithFallback<T>(url: string, cacheKey: string): Promise<T> {
  const netState = await NetInfo.fetch();

  if (netState.isConnected) {
    try {
      const data = await fetch(url).then((r) => r.json());
      // Cache for offline use
      await AsyncStorage.setItem(cacheKey, JSON.stringify(data));
      return data;
    } catch {
      // Network error — fall through to cache
    }
  }

  // Return cached data
  const cached = await AsyncStorage.getItem(cacheKey);
  if (cached) return JSON.parse(cached);

  throw new Error('No data available offline');
}
```

## Rules

- Start with AsyncStorage — only add SQLite/WatermelonDB when you need queries or sync
- Use MMKV over AsyncStorage when you need synchronous access or high-frequency reads/writes
- Design data models with sync in mind — include `updated_at`, `deleted_at`, and UUIDs
- Use optimistic UI — update the local store immediately, sync in the background
- Handle conflict resolution explicitly — "last write wins" is fine for most apps
- Queue mutations when offline — replay them when connectivity returns
- Show clear UI indicators for sync status (synced, pending, error)
- Test offline behavior explicitly — disable network in simulator and verify
