---
name: offline-first
description: When building apps that work without internet, implementing local databases, sync engines, or caching. Use when the user says "offline," "offline-first," "cache," "local database," "Drift," "Isar," "Hive," or "SQLite."
metadata:
  version: 1.0.0
  platform: flutter
---

# Offline-First

Patterns for apps that work without internet and sync when connectivity returns.

## Storage Options

| Solution | Best For | Async? |
|----------|----------|--------|
| SharedPreferences | Key-value settings | Yes |
| Hive | Lightweight local storage, fast reads | Yes |
| Drift (SQLite) | Relational data, complex queries | Yes |
| Isar | Large datasets, full-text search | Yes |

## SharedPreferences (Simple Settings)

```dart
import 'package:shared_preferences/shared_preferences.dart';

final prefs = await SharedPreferences.getInstance();

// Write
await prefs.setString('theme', 'dark');
await prefs.setBool('onboarded', true);

// Read
final theme = prefs.getString('theme') ?? 'light';
final onboarded = prefs.getBool('onboarded') ?? false;
```

## Hive (Lightweight)

Fast, no-SQL local storage:

```yaml
dependencies:
  hive_ce: ^2.0.0
  hive_ce_flutter: ^2.0.0
dev_dependencies:
  hive_ce_generator: ^1.0.0
  build_runner: ^2.0.0
```

```dart
// models/settings.dart
import 'package:hive_ce/hive.dart';

part 'settings.g.dart';

@HiveType(typeId: 0)
class Settings extends HiveObject {
  @HiveField(0)
  String theme;

  @HiveField(1)
  bool notificationsEnabled;

  Settings({this.theme = 'light', this.notificationsEnabled = true});
}
```

```dart
// Initialize
await Hive.initFlutter();
Hive.registerAdapter(SettingsAdapter());
final box = await Hive.openBox<Settings>('settings');

// Write
box.put('user_settings', Settings(theme: 'dark'));

// Read
final settings = box.get('user_settings') ?? Settings();

// Reactive — listen to changes
box.listenable().addListener(() {
  // Rebuild UI
});
```

## Drift (SQLite ORM)

For relational data with queries, migrations, and reactive streams:

```yaml
dependencies:
  drift: ^2.0.0
  sqlite3_flutter_libs: ^0.5.0
dev_dependencies:
  drift_dev: ^2.0.0
  build_runner: ^2.0.0
```

### Table Definitions

```dart
// database/tables.dart
import 'package:drift/drift.dart';

class Tasks extends Table {
  IntColumn get id => integer().autoIncrement()();
  TextColumn get title => text().withLength(min: 1, max: 200)();
  BoolColumn get completed => boolean().withDefault(const Constant(false))();
  DateTimeColumn get createdAt => dateTime().withDefault(currentDateAndTime)();
  DateTimeColumn get updatedAt => dateTime().nullable()();
}
```

### Database Class

```dart
// database/app_database.dart
import 'package:drift/drift.dart';
import 'package:drift/native.dart';

part 'app_database.g.dart';

@DriftDatabase(tables: [Tasks])
class AppDatabase extends _$AppDatabase {
  AppDatabase() : super(NativeDatabase.memory()); // or file-based

  @override
  int get schemaVersion => 1;

  // Queries
  Future<List<Task>> getAllTasks() => select(tasks).get();

  Stream<List<Task>> watchActiveTasks() {
    return (select(tasks)..where((t) => t.completed.equals(false))).watch();
  }

  Future<int> insertTask(TasksCompanion task) => into(tasks).insert(task);

  Future<bool> updateTask(Task task) => update(tasks).replace(task);

  Future<int> deleteTask(int id) =>
      (delete(tasks)..where((t) => t.id.equals(id))).go();
}
```

### Reactive UI with Drift

```dart
StreamBuilder<List<Task>>(
  stream: database.watchActiveTasks(),
  builder: (context, snapshot) {
    if (!snapshot.hasData) return const CircularProgressIndicator();
    final tasks = snapshot.data!;
    return ListView.builder(
      itemCount: tasks.length,
      itemBuilder: (_, i) => TaskTile(task: tasks[i]),
    );
  },
)
```

### Schema Migrations

```dart
@override
MigrationStrategy get migration {
  return MigrationStrategy(
    onCreate: (m) => m.createAll(),
    onUpgrade: (m, from, to) async {
      if (from < 2) {
        await m.addColumn(tasks, tasks.updatedAt);
      }
    },
  );
}
```

## Caching Strategy

### Cache-First Pattern

```dart
class ItemRepository {
  final ApiClient _api;
  final AppDatabase _db;

  Future<List<Item>> getItems() async {
    // 1. Return cached data immediately
    final cached = await _db.getAllItems();
    if (cached.isNotEmpty) {
      // 2. Refresh in background
      _refreshFromServer();
      return cached;
    }

    // 3. No cache — fetch from server
    try {
      final items = await _api.getItems();
      await _db.insertItems(items);
      return items;
    } catch (e) {
      return []; // Offline and no cache
    }
  }

  Future<void> _refreshFromServer() async {
    try {
      final items = await _api.getItems();
      await _db.replaceAllItems(items);
    } catch (_) {
      // Silently fail — cached data is still valid
    }
  }
}
```

### Stream-Based Repository

```dart
class ItemRepository {
  Stream<List<Item>> watchItems() async* {
    // Emit cached data first
    yield* _db.watchItems();

    // Then trigger a background refresh
    _refreshFromServer();
  }
}
```

## Network Awareness

```dart
import 'package:connectivity_plus/connectivity_plus.dart';

class ConnectivityService {
  final _connectivity = Connectivity();

  Stream<bool> get isOnline {
    return _connectivity.onConnectivityChanged.map((results) {
      return results.any((r) => r != ConnectivityResult.none);
    });
  }
}
```

## Rules

- Use SharedPreferences for simple key-value settings — not for structured data
- Use Hive for simple local storage without queries — fastest option
- Use Drift for relational data that needs queries, joins, and migrations
- Design with offline-first: show cached data immediately, refresh in background
- Use streams (Drift's `.watch()`, Hive's `listenable()`) for reactive UI updates
- Include `updatedAt` and soft-delete fields for sync compatibility
- Handle the "no cache, no network" state gracefully — show empty state, not errors
- Test offline behavior explicitly — disable network and verify the app still works
