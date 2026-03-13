---
name: offline-first
description: When building offline-first features or local persistence in KMP. Use when the user says "offline," "SQLDelight," "Room," "DataStore," "database," "cache," or "persistence."
metadata:
  version: 1.0.0
  platform: kotlin-multiplatform
---

# Offline First

The offline-first pattern means local-first reads (always show cached data immediately), optimistic writes (save locally then sync), and a sync flag on entities for background retry. KMP has three main persistence options: SQLDelight (SQL-first, generates type-safe APIs from `.sq` files, very mature), Room 2.7+ with KMP support (annotation-based, familiar to Android developers), and DataStore for key-value storage.

## SQLDelight (SQL-First, Mature)

Generates type-safe Kotlin APIs from raw SQL statements. Production-proven at Cash App and Square.

### Setup

```kotlin
// Dependencies
commonMain.dependencies {
    implementation("app.cash.sqldelight:runtime:2.0.2")
    implementation("app.cash.sqldelight:coroutines-extensions:2.0.2")
}
androidMain.dependencies {
    implementation("app.cash.sqldelight:android-driver:2.0.2")
}
iosMain.dependencies {
    implementation("app.cash.sqldelight:native-driver:2.0.2")
}
```

```kotlin
// build.gradle.kts
plugins {
    id("app.cash.sqldelight") version "2.0.2"
}

sqldelight {
    databases {
        create("AppDatabase") {
            packageName.set("com.example.db")
        }
    }
}
```

### SQL Definitions

```sql
-- shared/src/commonMain/sqldelight/com/example/db/Item.sq
CREATE TABLE Item (
    id TEXT NOT NULL PRIMARY KEY,
    name TEXT NOT NULL,
    description TEXT,
    updated_at INTEGER NOT NULL DEFAULT 0,
    synced INTEGER NOT NULL DEFAULT 0
);

selectAll:
SELECT * FROM Item ORDER BY updated_at DESC;

selectById:
SELECT * FROM Item WHERE id = ?;

insert:
INSERT OR REPLACE INTO Item(id, name, description, updated_at, synced)
VALUES (?, ?, ?, ?, ?);

deleteById:
DELETE FROM Item WHERE id = ?;

selectUnsynced:
SELECT * FROM Item WHERE synced = 0;

markSynced:
UPDATE Item SET synced = 1 WHERE id = ?;
```

### Platform Drivers via Expect/Actual

```kotlin
// commonMain
expect class DriverFactory {
    fun createDriver(): SqlDriver
}

// androidMain
actual class DriverFactory(private val context: Context) {
    actual fun createDriver(): SqlDriver {
        return AndroidSqliteDriver(AppDatabase.Schema, context, "app.db")
    }
}

// iosMain
actual class DriverFactory {
    actual fun createDriver(): SqlDriver {
        return NativeSqliteDriver(AppDatabase.Schema, "app.db")
    }
}
```

### Repository with Offline Support

```kotlin
class ItemRepository(
    private val database: AppDatabase,
    private val api: ItemApi
) {
    // Reactive queries with coroutines
    fun observeItems(): Flow<List<Item>> {
        return database.itemQueries.selectAll()
            .asFlow()
            .mapToList(Dispatchers.Default)
    }

    suspend fun refreshItems(): AppResult<Unit> {
        return try {
            val items = api.getItems()
            database.transaction {
                items.forEach { item ->
                    database.itemQueries.insert(
                        id = item.id,
                        name = item.name,
                        description = item.description,
                        updated_at = Clock.System.now().toEpochMilliseconds(),
                        synced = 1
                    )
                }
            }
            AppResult.Success(Unit)
        } catch (e: Exception) {
            AppResult.Error(e.toAppError())
        }
    }

    suspend fun saveItemOffline(item: Item) {
        database.itemQueries.insert(
            id = item.id,
            name = item.name,
            description = item.description,
            updated_at = Clock.System.now().toEpochMilliseconds(),
            synced = 0  // Mark as unsynced
        )
    }

    suspend fun syncPendingChanges() {
        val unsynced = database.itemQueries.selectUnsynced().executeAsList()
        unsynced.forEach { item ->
            try {
                api.updateItem(item)
                database.itemQueries.markSynced(item.id)
            } catch (e: Exception) {
                // Will retry on next sync
            }
        }
    }
}
```

## Room with KMP (Google-Backed, New)

Room 2.7+ supports Kotlin Multiplatform. Annotation-based API familiar to Android developers.

### Setup

```kotlin
// Dependencies
commonMain.dependencies {
    implementation("androidx.room:room-runtime:2.7.1")
    implementation("androidx.sqlite:sqlite-bundled:2.5.0")
}
plugins {
    id("com.google.devtools.ksp") version "2.1.0-1.0.29"
}
```

### Entities and DAOs in commonMain

```kotlin
@Entity
data class ItemEntity(
    @PrimaryKey val id: String,
    val name: String,
    val description: String?,
    val updatedAt: Long,
    val synced: Boolean = false
)

@Dao
interface ItemDao {
    @Query("SELECT * FROM ItemEntity ORDER BY updatedAt DESC")
    fun observeAll(): Flow<List<ItemEntity>>

    @Query("SELECT * FROM ItemEntity WHERE id = :id")
    suspend fun getById(id: String): ItemEntity?

    @Upsert
    suspend fun upsert(item: ItemEntity)

    @Delete
    suspend fun delete(item: ItemEntity)

    @Query("SELECT * FROM ItemEntity WHERE synced = 0")
    suspend fun getUnsynced(): List<ItemEntity>
}

@Database(entities = [ItemEntity::class], version = 1)
abstract class AppDatabase : RoomDatabase() {
    abstract fun itemDao(): ItemDao
}

expect fun getDatabaseBuilder(): RoomDatabase.Builder<AppDatabase>
```

### SQLDelight vs Room

| Feature | SQLDelight | Room (KMP) |
|---------|-----------|------------|
| KMP maturity | Very mature | New (2024+) |
| API style | SQL-first (.sq files) | Annotation-based (DAO) |
| Code generation | From SQL | From annotations (KSP) |
| Migration | SQL-based | Auto + manual |
| Reactive queries | Flow via extensions | Flow native |
| Android familiarity | Lower | High |
| Paging support | Manual | Room Paging KMP |

## DataStore for Key-Value Storage

Multiplatform replacement for SharedPreferences and NSUserDefaults.

```kotlin
// Dependencies
commonMain.dependencies {
    implementation("androidx.datastore:datastore-preferences-core:1.1.2")
}
```

```kotlin
// commonMain
expect fun createDataStore(): DataStore<Preferences>

object PreferencesKeys {
    val THEME_MODE = stringPreferencesKey("theme_mode")
    val ONBOARDING_COMPLETE = booleanPreferencesKey("onboarding_complete")
    val LAST_SYNC = longPreferencesKey("last_sync")
}

class SettingsRepository(private val dataStore: DataStore<Preferences>) {
    val themeMode: Flow<String> = dataStore.data.map { prefs ->
        prefs[PreferencesKeys.THEME_MODE] ?: "system"
    }

    suspend fun setThemeMode(mode: String) {
        dataStore.edit { prefs ->
            prefs[PreferencesKeys.THEME_MODE] = mode
        }
    }

    val isOnboardingComplete: Flow<Boolean> = dataStore.data.map { prefs ->
        prefs[PreferencesKeys.ONBOARDING_COMPLETE] ?: false
    }

    suspend fun setOnboardingComplete() {
        dataStore.edit { prefs ->
            prefs[PreferencesKeys.ONBOARDING_COMPLETE] = true
        }
    }
}

// androidMain
actual fun createDataStore(): DataStore<Preferences> {
    return PreferenceDataStoreFactory.createWithPath {
        context.filesDir.resolve("settings.preferences_pb").absolutePath.toPath()
    }
}

// iosMain
actual fun createDataStore(): DataStore<Preferences> {
    return PreferenceDataStoreFactory.createWithPath {
        val dir = NSSearchPathForDirectoriesInDomains(
            NSDocumentDirectory, NSUserDomainMask, true
        ).first() as String
        "$dir/settings.preferences_pb".toPath()
    }
}
```

## Complete Offline-First Repository Pattern

```kotlin
class OfflineFirstItemRepository(
    private val localDataSource: ItemLocalDataSource,
    private val remoteDataSource: ItemRemoteDataSource,
    private val connectivityMonitor: ConnectivityMonitor
) : ItemRepository {

    override fun observeItems(): Flow<List<Item>> {
        return localDataSource.observeAll()
            .onStart {
                if (connectivityMonitor.isOnline()) {
                    try {
                        val remote = remoteDataSource.getItems()
                        localDataSource.insertAll(remote)
                    } catch (e: Exception) {
                        // Offline -- serve from cache
                    }
                }
            }
    }

    override suspend fun getItem(id: String): AppResult<Item> {
        // Local first
        localDataSource.getById(id)?.let {
            return AppResult.Success(it)
        }
        // Try remote
        return if (connectivityMonitor.isOnline()) {
            try {
                val item = remoteDataSource.getItem(id)
                localDataSource.insert(item)
                AppResult.Success(item)
            } catch (e: Exception) {
                AppResult.Error(e.toAppError())
            }
        } else {
            AppResult.Error(AppError.Network.NoConnection)
        }
    }

    override suspend fun createItem(item: Item): AppResult<Item> {
        // Save locally immediately (optimistic write)
        localDataSource.insert(item.copy(synced = false))

        return if (connectivityMonitor.isOnline()) {
            try {
                val created = remoteDataSource.createItem(item)
                localDataSource.insert(created.copy(synced = true))
                AppResult.Success(created)
            } catch (e: Exception) {
                AppResult.Success(item)  // Saved locally, will sync later
            }
        } else {
            AppResult.Success(item)
        }
    }

    override suspend fun syncAll() {
        val unsynced = localDataSource.getUnsynced()
        unsynced.forEach { item ->
            try {
                remoteDataSource.createItem(item)
                localDataSource.markSynced(item.id)
            } catch (_: Exception) {
                // Will retry next sync
            }
        }
    }
}

// Connectivity monitor (expect/actual)
expect class ConnectivityMonitor {
    fun isOnline(): Boolean
    fun observeConnectivity(): Flow<Boolean>
}
```

## Rules

- Use SQLDelight for SQL-heavy apps where you want full control over queries -- it is the most mature KMP database
- Use Room for teams already familiar with the Android Room API -- it is KMP-ready since 2.7+
- Use DataStore for key-value preferences -- not SQLite, cleaner API than SharedPreferences
- Always read from local first -- show cached data immediately, then refresh from network
- Use optimistic writes -- save locally and sync in the background
- Track sync status with a `synced` flag on every entity for reliable retry logic
- Use Flow for reactive data -- both SQLDelight and Room support it natively
- Use expect/actual for platform-specific file system access (driver creation, DataStore paths)
- Wrap sync operations in try/catch individually -- one failed sync should not block others
