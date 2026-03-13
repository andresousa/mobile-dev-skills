---
name: offline-first
description: When implementing offline-first functionality, local data persistence, caching, or sync strategies in a Capacitor app. Use when the user says "offline," "cache," "SQLite," "persistence," "sync," "service worker," or "local storage."
metadata:
  version: 1.0.0
  platform: capacitor
---

# Offline-First

Capacitor apps can operate offline by treating local storage as the source of truth and syncing with the server when connectivity returns. Storage options range from simple key-value stores to full SQLite databases.

## Storage Options Comparison

| Solution | Best For | Capacity | Query Support |
|----------|----------|----------|---------------|
| `@capacitor/preferences` | Settings, tokens, flags | Small (< 1 MB) | Key access only |
| IndexedDB | Structured data, PWA compat | Large (50 MB+) | Limited queries |
| `@capacitor-community/sqlite` | Complex data, relationships | Unlimited | Full SQL |
| File system (`@capacitor/filesystem`) | Files, images, documents | Unlimited | None (file-based) |

## @capacitor/preferences (Key-Value)

For lightweight persistence (user settings, auth tokens, feature flags):

```typescript
import { Preferences } from '@capacitor/preferences';

// Store
await Preferences.set({ key: 'user_theme', value: 'dark' });
await Preferences.set({ key: 'cart', value: JSON.stringify(cartItems) });

// Retrieve
const { value } = await Preferences.get({ key: 'user_theme' });

// Remove
await Preferences.remove({ key: 'cart' });
```

## SQLite (Complex Data)

For structured data with relationships and query needs:

```bash
npm install @capacitor-community/sqlite
npx cap sync
```

```typescript
import { CapacitorSQLite, SQLiteConnection, SQLiteDBConnection } from '@capacitor-community/sqlite';

const sqlite = new SQLiteConnection(CapacitorSQLite);

async function initDatabase(): Promise<SQLiteDBConnection> {
  const db = await sqlite.createConnection('myapp', false, 'no-encryption', 1, false);
  await db.open();

  // Create tables
  await db.execute(`
    CREATE TABLE IF NOT EXISTS tasks (
      id INTEGER PRIMARY KEY AUTOINCREMENT,
      title TEXT NOT NULL,
      completed INTEGER DEFAULT 0,
      created_at TEXT DEFAULT (datetime('now')),
      synced INTEGER DEFAULT 0,
      server_id TEXT
    );
  `);

  return db;
}

// Insert
async function addTask(db: SQLiteDBConnection, title: string) {
  await db.run(
    'INSERT INTO tasks (title, synced) VALUES (?, 0)',
    [title]
  );
}

// Query
async function getTasks(db: SQLiteDBConnection) {
  const result = await db.query('SELECT * FROM tasks ORDER BY created_at DESC');
  return result.values || [];
}

// Update
async function toggleTask(db: SQLiteDBConnection, id: number, completed: boolean) {
  await db.run(
    'UPDATE tasks SET completed = ?, synced = 0 WHERE id = ?',
    [completed ? 1 : 0, id]
  );
}

// Delete
async function deleteTask(db: SQLiteDBConnection, id: number) {
  await db.run('DELETE FROM tasks WHERE id = ?', [id]);
}
```

### SQLite with Encryption

```typescript
// @capacitor-community/sqlite uses SQLCipher for encryption
const db = await sqlite.createConnection(
  'myapp',
  true,                    // encrypted
  'encryption',            // mode: 'encryption' | 'secret' | 'newsecret'
  1,                       // version
  false                    // readonly
);
```

## RxDB (Reactive Database)

RxDB provides a reactive document database with built-in replication. Works with SQLite storage on Capacitor:

```bash
npm install rxdb rxdb-premium   # Premium needed for SQLite adapter
```

```typescript
import { createRxDatabase } from 'rxdb';
import { getRxStorageSQLite } from 'rxdb-premium/plugins/storage-sqlite';

const db = await createRxDatabase({
  name: 'myapp',
  storage: getRxStorageSQLite({ sqliteBasics: CapacitorSQLite }),
});

await db.addCollections({
  tasks: {
    schema: {
      version: 0,
      primaryKey: 'id',
      type: 'object',
      properties: {
        id: { type: 'string', maxLength: 100 },
        title: { type: 'string' },
        completed: { type: 'boolean' },
        updatedAt: { type: 'number' },
      },
      required: ['id', 'title'],
    },
  },
});

// Reactive queries — UI auto-updates
db.tasks.find().$.subscribe((tasks) => {
  setTasks(tasks);
});
```

## API Response Caching

### Simple Cache Pattern

```typescript
import { Preferences } from '@capacitor/preferences';
import { Network } from '@capacitor/network';

interface CacheEntry<T> {
  data: T;
  timestamp: number;
  maxAge: number;
}

async function cachedFetch<T>(
  key: string,
  fetchFn: () => Promise<T>,
  maxAge = 5 * 60 * 1000  // 5 minutes
): Promise<T> {
  // Try cache first
  const { value } = await Preferences.get({ key: `cache_${key}` });
  if (value) {
    const entry: CacheEntry<T> = JSON.parse(value);
    const isStale = Date.now() - entry.timestamp > entry.maxAge;

    if (!isStale) return entry.data;

    // Check connectivity before fetching
    const { connected } = await Network.getStatus();
    if (!connected) return entry.data;  // Stale cache beats no data
  }

  // Fetch fresh data
  try {
    const data = await fetchFn();
    await Preferences.set({
      key: `cache_${key}`,
      value: JSON.stringify({ data, timestamp: Date.now(), maxAge }),
    });
    return data;
  } catch (error) {
    // Network failed — return stale cache if available
    if (value) {
      const entry: CacheEntry<T> = JSON.parse(value);
      return entry.data;
    }
    throw error;
  }
}

// Usage
const feed = await cachedFetch('feed', () => api.getFeed(), 10 * 60 * 1000);
```

### TanStack Query with Offline Support

```typescript
import { QueryClient } from '@tanstack/react-query';
import { persistQueryClient } from '@tanstack/react-query-persist-client';
import { Preferences } from '@capacitor/preferences';

// Capacitor-based persister
const capacitorPersister = {
  persistClient: async (client: any) => {
    await Preferences.set({
      key: 'react-query-cache',
      value: JSON.stringify(client),
    });
  },
  restoreClient: async () => {
    const { value } = await Preferences.get({ key: 'react-query-cache' });
    return value ? JSON.parse(value) : undefined;
  },
  removeClient: async () => {
    await Preferences.remove({ key: 'react-query-cache' });
  },
};

const queryClient = new QueryClient({
  defaultOptions: {
    queries: {
      staleTime: 5 * 60 * 1000,
      gcTime: 24 * 60 * 60 * 1000,       // Keep cached data for 24h
      networkMode: 'offlineFirst',         // Serve from cache when offline
      retry: (failureCount, error) => {
        if (error instanceof ApiError && error.status === 404) return false;
        return failureCount < 3;
      },
    },
  },
});

persistQueryClient({ queryClient, persister: capacitorPersister });
```

## Service Workers (PWA Layer)

Service workers provide caching for the web/PWA deployment. They run inside the Capacitor WebView too.

```typescript
// vite.config.ts — using vite-plugin-pwa
import { VitePWA } from 'vite-plugin-pwa';

export default defineConfig({
  plugins: [
    VitePWA({
      registerType: 'autoUpdate',
      workbox: {
        globPatterns: ['**/*.{js,css,html,ico,png,svg,woff2}'],
        runtimeCaching: [
          {
            urlPattern: /^https:\/\/api\.example\.com/,
            handler: 'NetworkFirst',
            options: {
              cacheName: 'api-cache',
              expiration: { maxEntries: 50, maxAgeSeconds: 86400 },
              networkTimeoutSeconds: 5,
            },
          },
          {
            urlPattern: /\.(?:png|jpg|jpeg|svg|gif|webp)$/,
            handler: 'CacheFirst',
            options: {
              cacheName: 'image-cache',
              expiration: { maxEntries: 100, maxAgeSeconds: 604800 },
            },
          },
        ],
      },
    }),
  ],
});
```

### Caching Strategies

| Strategy | When to Use |
|----------|-------------|
| **Cache First** | Static assets (images, fonts, CSS) |
| **Network First** | API responses (shows fresh data when possible) |
| **Stale While Revalidate** | Semi-dynamic content (show cached, update in background) |
| **Network Only** | Auth endpoints, real-time data |
| **Cache Only** | Fully offline assets |

## Sync Queue Pattern

Queue mutations when offline and sync when connectivity returns:

```typescript
import { Network } from '@capacitor/network';

interface QueueItem {
  id: string;
  method: 'POST' | 'PUT' | 'DELETE';
  url: string;
  body?: any;
  timestamp: number;
}

class SyncQueue {
  private queue: QueueItem[] = [];
  private isSyncing = false;

  constructor() {
    this.loadQueue();
    Network.addListener('networkStatusChange', ({ connected }) => {
      if (connected) this.sync();
    });
  }

  async enqueue(item: Omit<QueueItem, 'id' | 'timestamp'>) {
    const entry: QueueItem = {
      ...item,
      id: crypto.randomUUID(),
      timestamp: Date.now(),
    };
    this.queue.push(entry);
    await this.saveQueue();

    // Try immediate sync
    const { connected } = await Network.getStatus();
    if (connected) this.sync();
  }

  async sync() {
    if (this.isSyncing || this.queue.length === 0) return;
    this.isSyncing = true;

    const pending = [...this.queue];
    for (const item of pending) {
      try {
        await fetch(item.url, {
          method: item.method,
          headers: { 'Content-Type': 'application/json' },
          body: item.body ? JSON.stringify(item.body) : undefined,
        });
        // Remove from queue on success
        this.queue = this.queue.filter((q) => q.id !== item.id);
      } catch {
        break;  // Stop syncing if a request fails
      }
    }

    await this.saveQueue();
    this.isSyncing = false;
  }

  private async loadQueue() {
    const { value } = await Preferences.get({ key: 'sync_queue' });
    this.queue = value ? JSON.parse(value) : [];
  }

  private async saveQueue() {
    await Preferences.set({ key: 'sync_queue', value: JSON.stringify(this.queue) });
  }
}

export const syncQueue = new SyncQueue();

// Usage
await syncQueue.enqueue({
  method: 'POST',
  url: '/api/tasks',
  body: { title: 'New task' },
});
```

## Network Status Monitoring

```typescript
import { Network } from '@capacitor/network';

// Get current status
const status = await Network.getStatus();
console.log(status.connected);       // boolean
console.log(status.connectionType);  // 'wifi' | 'cellular' | 'none' | 'unknown'

// Listen for changes
Network.addListener('networkStatusChange', (status) => {
  if (status.connected) {
    showToast('Back online');
    syncQueue.sync();
  } else {
    showToast('Offline — changes will sync later');
  }
});
```

## Rules

- Use `@capacitor/preferences` for small data (< 1 MB); SQLite for structured data
- Treat local storage as source of truth; sync to server in background
- Always handle the offline case — return cached data when network fails
- Use a sync queue for mutations made while offline
- Monitor network status with `@capacitor/network` and trigger sync on reconnect
- Use TanStack Query's `networkMode: 'offlineFirst'` for automatic offline support
- Use `CacheFirst` for static assets, `NetworkFirst` for API data
- SQLite with SQLCipher encryption for sensitive data stored locally
- Test offline scenarios explicitly — toggle airplane mode during development
