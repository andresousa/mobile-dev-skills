---
name: offline-first
description: When implementing offline-first architecture, local databases, or background sync. Use when the user says "offline," "Room," "database," "WorkManager," "sync," "cache," "local first," "background sync," "SQLite," "DAO," "migration," "conflict resolution," "connectivity," "@Upsert," "soft delete," or "SyncStatus."
metadata:
  version: 1.0.0
  platform: android-views
  category: offline-first
---

# Offline-First — Room, WorkManager, Sync Strategies

Write locally first, sync when network is available. Every entity tracks its SyncStatus so WorkManager knows what to push to the server. Use soft deletes so deletions can be synced. Room is the single source of truth — the UI always observes local data.

## Dependencies

```kotlin
dependencies {
    implementation("androidx.room:room-runtime:2.6.1")
    implementation("androidx.room:room-ktx:2.6.1")
    ksp("androidx.room:room-compiler:2.6.1")

    implementation("androidx.work:work-runtime-ktx:2.10.0")
    implementation("androidx.hilt:hilt-work:1.2.0")
    ksp("androidx.hilt:hilt-compiler:1.2.0")
}
```

## Room Entity with SyncStatus Tracking

```kotlin
@Entity(
    tableName = "items",
    indices = [Index(value = ["remote_id"], unique = true)]
)
data class ItemEntity(
    @PrimaryKey(autoGenerate = true) val localId: Long = 0,
    @ColumnInfo(name = "remote_id") val remoteId: String?,
    val title: String,
    val description: String,
    @ColumnInfo(name = "created_at") val createdAt: Long,
    @ColumnInfo(name = "updated_at") val updatedAt: Long,
    @ColumnInfo(name = "sync_status") val syncStatus: SyncStatus = SyncStatus.SYNCED,
    @ColumnInfo(name = "is_deleted") val isDeleted: Boolean = false
)

enum class SyncStatus {
    SYNCED,          // Matches server
    PENDING_CREATE,  // Created locally, not yet on server
    PENDING_UPDATE,  // Modified locally since last sync
    PENDING_DELETE   // Marked for deletion
}
```

## DAO with @Upsert and Soft Deletes

```kotlin
@Dao
interface ItemDao {
    @Query("SELECT * FROM items WHERE is_deleted = 0 ORDER BY updated_at DESC")
    fun observeAll(): Flow<List<ItemEntity>>

    @Query("SELECT * FROM items WHERE local_id = :localId")
    suspend fun getById(localId: Long): ItemEntity?

    @Query("SELECT * FROM items WHERE remote_id = :remoteId")
    suspend fun getByRemoteId(remoteId: String): ItemEntity?

    @Query("SELECT * FROM items WHERE sync_status != 'SYNCED'")
    suspend fun getPendingSync(): List<ItemEntity>

    @Query("SELECT COUNT(*) FROM items WHERE sync_status != 'SYNCED'")
    fun observePendingSyncCount(): Flow<Int>

    @Upsert
    suspend fun upsert(item: ItemEntity): Long

    @Upsert
    suspend fun upsertAll(items: List<ItemEntity>)

    @Query("UPDATE items SET is_deleted = 1, sync_status = 'PENDING_DELETE' WHERE local_id = :localId")
    suspend fun markDeleted(localId: Long)

    @Query("DELETE FROM items WHERE local_id = :localId")
    suspend fun hardDelete(localId: Long)

    @Query("DELETE FROM items WHERE sync_status = 'SYNCED' AND updated_at < :threshold")
    suspend fun pruneOldSynced(threshold: Long)

    @Transaction
    suspend fun syncFromServer(serverItems: List<ItemEntity>) {
        val pendingIds = getPendingSync().mapNotNull { it.remoteId }.toSet()
        val toUpsert = serverItems.filter { it.remoteId !in pendingIds }
        upsertAll(toUpsert)
    }
}
```

## Database with Migrations

```kotlin
@Database(
    entities = [ItemEntity::class],
    version = 2,
    exportSchema = true
)
@TypeConverters(Converters::class)
abstract class AppDatabase : RoomDatabase() {
    abstract fun itemDao(): ItemDao
}

class Converters {
    @TypeConverter
    fun fromSyncStatus(value: SyncStatus): String = value.name
    @TypeConverter
    fun toSyncStatus(value: String): SyncStatus = SyncStatus.valueOf(value)
}

val MIGRATION_1_2 = object : Migration(1, 2) {
    override fun migrate(db: SupportSQLiteDatabase) {
        db.execSQL("ALTER TABLE items ADD COLUMN is_deleted INTEGER NOT NULL DEFAULT 0")
        db.execSQL("CREATE INDEX IF NOT EXISTS index_items_sync_status ON items(sync_status)")
    }
}

@Module
@InstallIn(SingletonComponent::class)
object DatabaseModule {
    @Provides
    @Singleton
    fun provideDatabase(@ApplicationContext context: Context): AppDatabase =
        Room.databaseBuilder(context, AppDatabase::class.java, "app.db")
            .addMigrations(MIGRATION_1_2)
            .build()
}
```

## Offline-First Repository

```kotlin
class ItemRepositoryImpl @Inject constructor(
    private val dao: ItemDao,
    private val api: ItemApiService,
    private val syncScheduler: SyncScheduler,
    @IoDispatcher private val ioDispatcher: CoroutineDispatcher
) : ItemRepository {

    // Always return local data, refresh from network in background
    override fun observeItems(): Flow<List<Item>> =
        dao.observeAll()
            .map { entities -> entities.map { it.toDomain() } }
            .flowOn(ioDispatcher)

    override suspend fun refreshItems(): AppResult<Unit> = withContext(ioDispatcher) {
        safeApiCall {
            val serverItems = api.getItems().map {
                it.toEntity().copy(syncStatus = SyncStatus.SYNCED)
            }
            dao.syncFromServer(serverItems)
        }
    }

    // Write locally first, then schedule sync
    override suspend fun createItem(item: Item): AppResult<Item> = withContext(ioDispatcher) {
        val entity = item.toEntity().copy(
            syncStatus = SyncStatus.PENDING_CREATE,
            updatedAt = System.currentTimeMillis()
        )
        val localId = dao.upsert(entity)
        syncScheduler.scheduleSyncNow()
        AppResult.Success(item.copy(id = localId.toString()))
    }

    override suspend fun updateItem(item: Item): AppResult<Item> = withContext(ioDispatcher) {
        val existing = dao.getById(item.id.toLong())
        val newStatus = if (existing?.syncStatus == SyncStatus.PENDING_CREATE) {
            SyncStatus.PENDING_CREATE  // Keep create status if never synced
        } else {
            SyncStatus.PENDING_UPDATE
        }
        dao.upsert(item.toEntity().copy(
            syncStatus = newStatus,
            updatedAt = System.currentTimeMillis()
        ))
        syncScheduler.scheduleSyncNow()
        AppResult.Success(item)
    }

    override suspend fun deleteItem(id: String): AppResult<Unit> = withContext(ioDispatcher) {
        dao.markDeleted(id.toLong())
        syncScheduler.scheduleSyncNow()
        AppResult.Success(Unit)
    }
}
```

## WorkManager with @HiltWorker for Background Sync

```kotlin
@HiltWorker
class SyncWorker @AssistedInject constructor(
    @Assisted context: Context,
    @Assisted workerParams: WorkerParameters,
    private val dao: ItemDao,
    private val api: ItemApiService,
    private val crashReporter: CrashReporter
) : CoroutineWorker(context, workerParams) {

    override suspend fun doWork(): Result {
        return try {
            val pendingItems = dao.getPendingSync()
            var hasErrors = false

            for (item in pendingItems) {
                try {
                    when (item.syncStatus) {
                        SyncStatus.PENDING_CREATE -> {
                            val response = api.createItem(item.toDto())
                            dao.upsert(item.copy(
                                remoteId = response.id,
                                syncStatus = SyncStatus.SYNCED
                            ))
                        }
                        SyncStatus.PENDING_UPDATE -> {
                            val remoteId = item.remoteId ?: continue
                            api.updateItem(remoteId, item.toDto())
                            dao.upsert(item.copy(syncStatus = SyncStatus.SYNCED))
                        }
                        SyncStatus.PENDING_DELETE -> {
                            item.remoteId?.let { api.deleteItem(it) }
                            dao.hardDelete(item.localId)
                        }
                        SyncStatus.SYNCED -> { /* Nothing to do */ }
                    }
                } catch (e: HttpException) {
                    if (e.code() == 409) handleConflict(item) else {
                        hasErrors = true
                        crashReporter.recordException(e)
                    }
                }
            }

            val serverItems = api.getItems().map {
                it.toEntity().copy(syncStatus = SyncStatus.SYNCED)
            }
            dao.syncFromServer(serverItems)

            if (hasErrors) Result.retry() else Result.success()
        } catch (e: Exception) {
            crashReporter.recordException(e)
            Result.retry()
        }
    }

    // Last-write-wins conflict resolution — server wins
    private suspend fun handleConflict(localItem: ItemEntity) {
        val remoteId = localItem.remoteId ?: return
        try {
            val serverVersion = api.getItem(remoteId)
            dao.upsert(serverVersion.toEntity().copy(
                localId = localItem.localId,
                syncStatus = SyncStatus.SYNCED
            ))
        } catch (e: Exception) {
            crashReporter.recordException(e)
        }
    }

    companion object {
        const val WORK_NAME = "item_sync"
    }
}
```

## SyncScheduler

```kotlin
class SyncScheduler @Inject constructor(
    @ApplicationContext private val context: Context
) {
    private val workManager = WorkManager.getInstance(context)

    fun scheduleSyncNow() {
        val request = OneTimeWorkRequestBuilder<SyncWorker>()
            .setConstraints(
                Constraints.Builder()
                    .setRequiredNetworkType(NetworkType.CONNECTED)
                    .build()
            )
            .setBackoffCriteria(
                BackoffPolicy.EXPONENTIAL,
                WorkRequest.MIN_BACKOFF_MILLIS,
                TimeUnit.MILLISECONDS
            )
            .build()

        workManager.enqueueUniqueWork(
            SyncWorker.WORK_NAME, ExistingWorkPolicy.REPLACE, request
        )
    }

    fun schedulePeriodicSync() {
        val request = PeriodicWorkRequestBuilder<SyncWorker>(15, TimeUnit.MINUTES)
            .setConstraints(
                Constraints.Builder()
                    .setRequiredNetworkType(NetworkType.CONNECTED)
                    .setRequiresBatteryNotLow(true)
                    .build()
            )
            .build()

        workManager.enqueueUniquePeriodicWork(
            "${SyncWorker.WORK_NAME}_periodic", ExistingPeriodicWorkPolicy.KEEP, request
        )
    }

    fun observeSyncStatus(): Flow<WorkInfo.State?> =
        workManager.getWorkInfosForUniqueWorkFlow(SyncWorker.WORK_NAME)
            .map { it.firstOrNull()?.state }
}
```

## ConnectivityObserver via callbackFlow

```kotlin
class ConnectivityObserver @Inject constructor(
    @ApplicationContext private val context: Context
) {
    val isOnline: Flow<Boolean> = callbackFlow {
        val connectivityManager = context.getSystemService(ConnectivityManager::class.java)

        val callback = object : ConnectivityManager.NetworkCallback() {
            override fun onAvailable(network: Network) { trySend(true) }
            override fun onLost(network: Network) { trySend(false) }
            override fun onUnavailable() { trySend(false) }
        }

        val request = NetworkRequest.Builder()
            .addCapability(NetworkCapabilities.NET_CAPABILITY_INTERNET)
            .build()

        connectivityManager.registerNetworkCallback(request, callback)

        val currentNetwork = connectivityManager.activeNetwork
        val capabilities = connectivityManager.getNetworkCapabilities(currentNetwork)
        trySend(capabilities?.hasCapability(NetworkCapabilities.NET_CAPABILITY_INTERNET) == true)

        awaitClose { connectivityManager.unregisterNetworkCallback(callback) }
    }.distinctUntilChanged()
}
```

## Rules

- DO use `@Upsert` (Room 2.5+) instead of `@Insert(onConflict = REPLACE)` — it avoids deleting and re-inserting the row.
- DO use soft deletes (`is_deleted` flag) for offline-first — hard deletes cannot be synced.
- DO track `sync_status` per row so WorkManager knows what to push to the server.
- DO use `ExistingWorkPolicy.REPLACE` for one-time sync to debounce rapid writes.
- DO use `ExistingPeriodicWorkPolicy.KEEP` for periodic sync to avoid resetting the timer.
- DO set `exportSchema = true` on `@Database` and test migrations with `MigrationTestHelper`.
- DO use `distinctUntilChanged()` on connectivity flows to avoid redundant UI updates.
- DO use `@HiltWorker` with `@AssistedInject` for WorkManager workers that need Hilt injection.
- DON'T call `allowMainThreadQueries()` — Room queries on the main thread cause jank.
- DON'T use `REPLACE` conflict strategy on entities with autoGenerate primary keys — it changes the ID.
- DON'T sync all data on every sync — use timestamps or ETags for incremental sync.
- DON'T assume network is available — always write locally first and sync when possible.
- DON'T schedule work with intervals less than 15 minutes — WorkManager enforces this minimum.
- DON'T use `fallbackToDestructiveMigration()` in production — write proper migrations.
