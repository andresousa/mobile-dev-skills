---
name: offline-first
description: When building offline-first apps, local databases, or sync patterns. Use when the user says "offline," "Room," "DataStore," "WorkManager," "sync," "cache," or "local database."
metadata:
  version: 1.0.0
  platform: jetpack-compose
---

# Offline-First

The architecture is UI -> ViewModel -> Repository -> Room + Remote API, with Room as the single source of truth. The UI always reads from Room. Network responses update Room. Background sync runs through WorkManager.

## Offline-First Architecture

The repository decides whether to fetch from the network and always writes the result to Room. The UI observes Room via Flow, so it gets updates regardless of whether the data came from a network refresh or was already cached.

```kotlin
class ArticleRepository(
    private val articleDao: ArticleDao,
    private val api: ArticleApi,
    private val connectivityObserver: ConnectivityObserver
) {
    fun observeArticles(): Flow<List<Article>> = articleDao.observeAll()

    suspend fun refreshArticles(): Result<Unit> {
        return try {
            val remote = api.fetchArticles()
            articleDao.upsertAll(remote.map { it.toEntity() })
            Result.Success(Unit)
        } catch (e: IOException) {
            Result.Error(AppException.Network())
        }
    }
}
```

The ViewModel calls `refreshArticles()` on launch and surfaces any errors. The UI observes `observeArticles()` and renders whatever is in the database, including stale data when offline.

## Room Database with Flow

Room provides reactive reads via Flow and suspend functions for writes. Use `@Upsert` to insert or update in a single operation.

```kotlin
@Entity(tableName = "articles")
data class ArticleEntity(
    @PrimaryKey val id: String,
    val title: String,
    val body: String,
    val updatedAt: Long,
    val isSynced: Boolean = true
)

@Dao
interface ArticleDao {
    @Query("SELECT * FROM articles ORDER BY updatedAt DESC")
    fun observeAll(): Flow<List<ArticleEntity>>

    @Query("SELECT * FROM articles WHERE id = :id")
    fun observeById(id: String): Flow<ArticleEntity?>

    @Upsert
    suspend fun upsertAll(articles: List<ArticleEntity>)

    @Query("DELETE FROM articles WHERE id IN (:ids)")
    suspend fun deleteByIds(ids: List<String>)

    @Query("SELECT * FROM articles WHERE isSynced = 0")
    suspend fun getUnsynced(): List<ArticleEntity>
}
```

For paginated data, return a `PagingSource` from Room and use it with the Paging library:

```kotlin
@Query("SELECT * FROM articles ORDER BY updatedAt DESC")
fun pagingSource(): PagingSource<Int, ArticleEntity>
```

## DataStore

DataStore replaces SharedPreferences with a coroutine-based API. Use Preferences DataStore for simple key-value pairs and Proto DataStore for typed schemas.

### Preferences DataStore

```kotlin
// Create at the top level of a file, not inside a class
val Context.settingsDataStore by preferencesDataStore(name = "settings")

object PreferenceKeys {
    val DARK_MODE = booleanPreferencesKey("dark_mode")
    val LANGUAGE = stringPreferencesKey("language")
    val ONBOARDING_COMPLETE = booleanPreferencesKey("onboarding_complete")
}

class SettingsRepository(private val dataStore: DataStore<Preferences>) {

    val isDarkMode: Flow<Boolean> = dataStore.data
        .map { prefs -> prefs[PreferenceKeys.DARK_MODE] ?: false }

    suspend fun setDarkMode(enabled: Boolean) {
        dataStore.edit { prefs ->
            prefs[PreferenceKeys.DARK_MODE] = enabled
        }
    }
}
```

### Proto DataStore

Proto DataStore uses Protocol Buffers for a typed, schema-defined store. Define the schema in a `.proto` file and use the generated serializer.

```kotlin
// user_prefs.proto
syntax = "proto3";
option java_package = "com.example.app";
message UserPrefs {
    string auth_token = 1;
    int32 theme_mode = 2;
    bool notifications_enabled = 3;
}

// Serializer
object UserPrefsSerializer : Serializer<UserPrefs> {
    override val defaultValue: UserPrefs = UserPrefs.getDefaultInstance()
    override suspend fun readFrom(input: InputStream): UserPrefs =
        UserPrefs.parseFrom(input)
    override suspend fun writeTo(t: UserPrefs, output: OutputStream) =
        t.writeTo(output)
}

// Usage
val Context.userPrefsStore by dataStore(
    fileName = "user_prefs.pb",
    serializer = UserPrefsSerializer
)
```

## WorkManager for Background Sync

WorkManager handles background work that must complete even if the app is killed. Use it for syncing local changes to the server.

```kotlin
class SyncWorker(
    context: Context,
    params: WorkerParameters,
    private val repository: ArticleRepository
) : CoroutineWorker(context, params) {

    override suspend fun doWork(): Result {
        return try {
            val unsynced = repository.getUnsyncedArticles()
            if (unsynced.isEmpty()) return Result.success()

            repository.syncToServer(unsynced)
            Result.success()
        } catch (e: IOException) {
            if (runAttemptCount < 3) {
                Result.retry()
            } else {
                Result.failure()
            }
        }
    }
}
```

Enqueue with constraints to avoid wasting battery on a connection that is not available:

```kotlin
fun scheduleSyncWork(context: Context) {
    val constraints = Constraints.Builder()
        .setRequiredNetworkType(NetworkType.CONNECTED)
        .build()

    val syncRequest = OneTimeWorkRequestBuilder<SyncWorker>()
        .setConstraints(constraints)
        .setBackoffCriteria(
            BackoffPolicy.EXPONENTIAL,
            WorkRequest.MIN_BACKOFF_MILLIS,
            TimeUnit.MILLISECONDS
        )
        .build()

    WorkManager.getInstance(context)
        .enqueueUniqueWork("sync_articles", ExistingWorkPolicy.REPLACE, syncRequest)
}
```

For periodic sync, use `PeriodicWorkRequestBuilder` with a minimum interval of 15 minutes.

## ConnectivityObserver with callbackFlow

Monitor network state reactively with a `callbackFlow` wrapper around `ConnectivityManager.NetworkCallback`.

```kotlin
class NetworkConnectivityObserver(
    private val context: Context
) : ConnectivityObserver {

    override fun observe(): Flow<ConnectivityObserver.Status> = callbackFlow {
        val manager = context.getSystemService(ConnectivityManager::class.java)

        val callback = object : ConnectivityManager.NetworkCallback() {
            override fun onAvailable(network: Network) {
                trySend(ConnectivityObserver.Status.Available)
            }

            override fun onLost(network: Network) {
                trySend(ConnectivityObserver.Status.Lost)
            }

            override fun onUnavailable() {
                trySend(ConnectivityObserver.Status.Unavailable)
            }
        }

        val request = NetworkRequest.Builder()
            .addCapability(NetworkCapabilities.NET_CAPABILITY_INTERNET)
            .build()

        manager.registerNetworkCallback(request, callback)

        // Emit initial state
        val isConnected = manager.activeNetwork?.let {
            manager.getNetworkCapabilities(it)
                ?.hasCapability(NetworkCapabilities.NET_CAPABILITY_INTERNET)
        } ?: false
        trySend(
            if (isConnected) ConnectivityObserver.Status.Available
            else ConnectivityObserver.Status.Unavailable
        )

        awaitClose { manager.unregisterNetworkCallback(callback) }
    }
}

interface ConnectivityObserver {
    fun observe(): Flow<Status>
    enum class Status { Available, Unavailable, Lost }
}
```

Collect this flow in the ViewModel to trigger sync when connectivity returns or to show an offline banner in the UI.

## Conflict Resolution Strategies

When both the client and server have modified the same record, you need a conflict resolution strategy.

**Server wins**: simplest approach. On sync, overwrite local data with the server response. Good when the server is the authority and local edits are transient.

**Last write wins**: compare timestamps. The record with the most recent `updatedAt` value survives. Requires synchronized clocks, which is fragile across devices.

**Manual merge**: present both versions to the user and let them choose. Most work, but the safest when data loss is unacceptable.

```kotlin
suspend fun resolveConflict(local: ArticleEntity, remote: ArticleDto): ArticleEntity {
    return when (conflictStrategy) {
        ConflictStrategy.SERVER_WINS -> remote.toEntity()
        ConflictStrategy.LAST_WRITE_WINS -> {
            if (remote.updatedAt > local.updatedAt) remote.toEntity()
            else local
        }
        ConflictStrategy.MANUAL -> {
            local.copy(hasConflict = true, remoteVersion = remote.toEntity())
        }
    }
}
```

For most apps, server-wins is sufficient. Use manual merge only when the user has invested significant effort into local edits.

## Rules

- Room is the single source of truth -- the UI always reads from Room, never directly from the API
- Use Flow from Room DAOs for reactive, real-time UI updates
- Use `@Upsert` instead of separate insert/update logic
- Create DataStore instances at the top level of a file, not inside a class
- Use WorkManager for sync tasks that must survive process death
- Set network constraints on WorkManager requests to avoid wasting battery
- Use exponential backoff on WorkManager retries
- Monitor connectivity with callbackFlow and ConnectivityManager.NetworkCallback
- Mark unsynced local changes with a flag column and sync them when connectivity returns
- Choose a conflict resolution strategy early and apply it consistently
