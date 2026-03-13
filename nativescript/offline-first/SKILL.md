---
name: offline-first
description: When implementing offline storage, local databases, sync queues, or network monitoring in NativeScript. Use when the user says "offline," "storage," "SQLite," "Couchbase," "ApplicationSettings," "file system," "connectivity," "sync," "secure storage," "Keychain," or "cache."
metadata:
  version: 1.0.0
  platform: nativescript
  category: offline-first
---

# Offline First

NativeScript provides multiple storage tiers — from simple key-value to full SQL databases. Choose based on data complexity and query needs.

## Storage Tier Decision

| Tier | Tool | Use Case |
|------|------|----------|
| Key-value | `ApplicationSettings` | Preferences, flags, small config (built-in) |
| Secure | `nativescript-secure-storage` | Tokens, passwords (iOS Keychain, Android encrypted) |
| SQL | `@nativescript-community/sqlite` | Structured data with relations, complex queries |
| NoSQL | `@triniwiz/nativescript-couchbase` | Document data, flexible schema |
| Files | `File` / `Folder` from core | Binary data, cached images, large JSON blobs |

## ApplicationSettings — Key-Value (Built-In)

No plugin needed. Backed by `NSUserDefaults` (iOS) and `SharedPreferences` (Android).

```typescript
import { ApplicationSettings } from '@nativescript/core';

// Primitives
ApplicationSettings.setString('username', 'john');
ApplicationSettings.setBoolean('darkMode', true);
ApplicationSettings.setNumber('launchCount', 5);

// Read with defaults
const username = ApplicationSettings.getString('username', 'guest');
const darkMode = ApplicationSettings.getBoolean('darkMode', false);
const launchCount = ApplicationSettings.getNumber('launchCount', 0);

// Objects — serialize to JSON
const settings = { theme: 'dark', fontSize: 16, language: 'en' };
ApplicationSettings.setString('appSettings', JSON.stringify(settings));
const parsed = JSON.parse(ApplicationSettings.getString('appSettings', '{}'));

// Existence check and removal
const hasKey = ApplicationSettings.hasKey('username');
ApplicationSettings.remove('username');
ApplicationSettings.clear(); // Remove all keys
```

## SQLite — Structured Data

```bash
npm install @nativescript-community/sqlite
```

```typescript
// services/database-service.ts
import { openOrCreate } from '@nativescript-community/sqlite';

class DatabaseService {
  private db: any;

  async initialize() {
    this.db = await openOrCreate('myapp.db');

    await this.db.execute(`
      CREATE TABLE IF NOT EXISTS items (
        id INTEGER PRIMARY KEY AUTOINCREMENT,
        name TEXT NOT NULL,
        description TEXT,
        synced INTEGER DEFAULT 0,
        created_at TEXT DEFAULT CURRENT_TIMESTAMP,
        updated_at TEXT DEFAULT CURRENT_TIMESTAMP
      )
    `);

    await this.db.execute(`
      CREATE TABLE IF NOT EXISTS sync_queue (
        id INTEGER PRIMARY KEY AUTOINCREMENT,
        action TEXT NOT NULL,
        table_name TEXT NOT NULL,
        record_id INTEGER NOT NULL,
        payload TEXT NOT NULL,
        created_at TEXT DEFAULT CURRENT_TIMESTAMP
      )
    `);
  }

  async insertItem(name: string, description: string): Promise<number> {
    await this.db.execute(
      'INSERT INTO items (name, description) VALUES (?, ?)',
      [name, description]
    );
    const result = await this.db.select('SELECT last_insert_rowid() as id');
    const id = result[0].id;

    // Add to sync queue
    await this.addToSyncQueue('INSERT', 'items', id, { name, description });
    return id;
  }

  async getItems(): Promise<any[]> {
    return await this.db.select('SELECT * FROM items ORDER BY updated_at DESC');
  }

  async getUnsyncedItems(): Promise<any[]> {
    return await this.db.select('SELECT * FROM items WHERE synced = 0');
  }

  async markSynced(id: number) {
    await this.db.execute('UPDATE items SET synced = 1 WHERE id = ?', [id]);
  }

  async deleteItem(id: number) {
    await this.db.execute('DELETE FROM items WHERE id = ?', [id]);
  }

  private async addToSyncQueue(
    action: string,
    tableName: string,
    recordId: number,
    payload: any
  ) {
    await this.db.execute(
      'INSERT INTO sync_queue (action, table_name, record_id, payload) VALUES (?, ?, ?, ?)',
      [action, tableName, recordId, JSON.stringify(payload)]
    );
  }

  async getPendingSyncOperations(): Promise<any[]> {
    return await this.db.select(
      'SELECT * FROM sync_queue ORDER BY created_at ASC'
    );
  }

  async removeSyncOperation(id: number) {
    await this.db.execute('DELETE FROM sync_queue WHERE id = ?', [id]);
  }
}

export const dbService = new DatabaseService();
```

## Couchbase Lite — NoSQL Documents

```bash
npm install @triniwiz/nativescript-couchbase
```

```typescript
// services/nosql-service.ts
import { Couchbase } from '@triniwiz/nativescript-couchbase';

class NoSQLService {
  private db: Couchbase;

  constructor() {
    this.db = new Couchbase('my-database');
  }

  createItem(data: Record<string, any>): string {
    return this.db.createDocument({
      type: 'item',
      ...data,
      synced: false,
      createdAt: new Date().toISOString(),
    });
  }

  getItem(docId: string): any {
    return this.db.getDocument(docId);
  }

  updateItem(docId: string, updates: Record<string, any>) {
    const doc = this.db.getDocument(docId);
    this.db.updateDocument(docId, { ...doc, ...updates });
  }

  queryByType(type: string): any[] {
    return this.db.query({
      select: [],
      where: [{ property: 'type', comparison: 'equalTo', value: type }],
      order: [{ property: 'createdAt', direction: 'desc' }],
    });
  }

  getUnsynced(): any[] {
    return this.db.query({
      select: [],
      where: [{ property: 'synced', comparison: 'equalTo', value: false }],
    });
  }

  deleteItem(docId: string) {
    this.db.deleteDocument(docId);
  }
}

export const nosqlService = new NoSQLService();
```

## File System API

```typescript
import { File, Folder, knownFolders, path } from '@nativescript/core';

// Known folders
const documents = knownFolders.documents();
const temp = knownFolders.temp();
const currentApp = knownFolders.currentApp();

// Write and read JSON files
const filePath = path.join(documents.path, 'cache', 'data.json');
const file = File.fromPath(filePath);
await file.writeText(JSON.stringify({ items: [], lastSync: Date.now() }));

const content = await file.readText();
const data = JSON.parse(content);

// Binary data (images, etc.)
const imagePath = path.join(documents.path, 'cache', 'photo.png');
const imageFile = File.fromPath(imagePath);
await imageFile.write(binaryData);

// List files in a folder
const cacheFolder = Folder.fromPath(path.join(documents.path, 'cache'));
const entities = await cacheFolder.getEntities();
entities.forEach((entity) => {
  console.log(entity.name, entity instanceof File ? 'file' : 'folder');
});

// Delete file
if (File.exists(filePath)) {
  File.fromPath(filePath).removeSync();
}
```

## Connectivity Monitoring

```typescript
import { Connectivity } from '@nativescript/core';

// Check current connection
function isOnline(): boolean {
  return Connectivity.getConnectionType() !== Connectivity.connectionType.none;
}

function isOnWifi(): boolean {
  return Connectivity.getConnectionType() === Connectivity.connectionType.wifi;
}

// Monitor changes and trigger sync
Connectivity.startMonitoring((newConnectionType: number) => {
  switch (newConnectionType) {
    case Connectivity.connectionType.none:
      console.log('Connection lost — queuing operations');
      break;
    case Connectivity.connectionType.wifi:
    case Connectivity.connectionType.mobile:
      console.log('Connection restored — syncing');
      syncService.syncPendingChanges();
      break;
  }
});

// Stop monitoring when no longer needed
// Connectivity.stopMonitoring();
```

## Sync Queue Pattern

```typescript
// services/sync-service.ts
import { Connectivity } from '@nativescript/core';
import { dbService } from './database-service';

class SyncService {
  private isSyncing = false;

  async syncPendingChanges() {
    if (this.isSyncing) return;
    if (!this.isOnline()) return;

    this.isSyncing = true;
    try {
      const operations = await dbService.getPendingSyncOperations();

      for (const op of operations) {
        try {
          const payload = JSON.parse(op.payload);
          const response = await fetch(`https://api.example.com/${op.table_name}`, {
            method: op.action === 'INSERT' ? 'POST' : 'PUT',
            headers: { 'Content-Type': 'application/json' },
            body: JSON.stringify(payload),
          });

          if (response.ok) {
            await dbService.removeSyncOperation(op.id);
            await dbService.markSynced(op.record_id);
          } else {
            console.error(`Sync failed for op ${op.id}: HTTP ${response.status}`);
            break; // Stop on failure, retry later
          }
        } catch (error) {
          console.error(`Sync error for op ${op.id}:`, error);
          break;
        }
      }
    } finally {
      this.isSyncing = false;
    }
  }

  private isOnline(): boolean {
    return Connectivity.getConnectionType() !== Connectivity.connectionType.none;
  }
}

export const syncService = new SyncService();
```

## Secure Storage — Keychain / Encrypted

```bash
npm install nativescript-secure-storage
```

```typescript
import { SecureStorage } from 'nativescript-secure-storage';

const secureStorage = new SecureStorage();

// Store tokens and secrets (iOS: Keychain, Android: encrypted SharedPreferences)
secureStorage.setSync({ key: 'authToken', value: 'bearer-xyz-123' });
secureStorage.setSync({ key: 'refreshToken', value: 'refresh-abc-456' });

// Retrieve
const token = secureStorage.getSync({ key: 'authToken' });

// Remove
secureStorage.removeSync({ key: 'authToken' });
```

## Rules

- DO use `ApplicationSettings` for simple preferences and flags — it is built-in and requires no plugin.
- DO use `nativescript-secure-storage` for auth tokens, API keys, and any sensitive data — never store secrets in ApplicationSettings.
- DO use SQLite for structured data that needs relations, indexes, or complex queries.
- DO use Couchbase for flexible document data that does not need SQL joins.
- DO implement a sync queue table alongside your data tables — track what needs to sync.
- DO start `Connectivity.startMonitoring()` at app launch and trigger sync when connection returns.
- DO stop syncing on first failure and retry later — partial sync with retry is more reliable than skipping errors.
- DO serialize objects to JSON before storing in ApplicationSettings.
- DO use `knownFolders.documents()` for persistent files and `knownFolders.temp()` for cache files.
- DON'T store large data blobs in ApplicationSettings — it blocks the main thread on read/write.
- DON'T store auth tokens or passwords in ApplicationSettings — use secure storage.
- DON'T forget to call `Connectivity.stopMonitoring()` when the monitoring component is destroyed.
- DON'T sync while already syncing — use a guard flag to prevent concurrent sync runs.
- DON'T assume the connection type won't change mid-sync — handle network errors in each sync operation.
