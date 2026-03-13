---
name: android-views-architecture
description: |
  MVVM architecture with ViewBinding, Clean Architecture layers, Hilt dependency injection,
  and multi-module project organization for Android Views apps.
  Trigger: architecture, MVVM, clean architecture, ViewBinding, Hilt, DI, dependency injection,
  module structure, project structure, repository pattern, use case, BaseFragment
metadata:
  version: 1.0.0
  platform: android-views
  category: architecture
---

# Architecture — MVVM, Clean Architecture, Hilt DI

## Project Structure

```
app/
  src/main/java/com/example/app/
    di/                     # Hilt modules
    ui/                     # Activities, Fragments, Adapters
      home/
        HomeFragment.kt
        HomeViewModel.kt
      detail/
        DetailFragment.kt
        DetailViewModel.kt
    data/
      local/                # Room DAOs, entities
      remote/               # Retrofit services, DTOs
      repository/           # Repository implementations
    domain/
      model/                # Domain models
      repository/           # Repository interfaces
      usecase/              # Use cases
    util/                   # Extensions, helpers
    App.kt                  # @HiltAndroidApp
```

## ViewBinding Setup

### build.gradle.kts (app module)

```kotlin
android {
    buildFeatures {
        viewBinding = true
    }
}
```

### BaseFragment with ViewBinding

```kotlin
// Eliminates binding boilerplate across all Fragments
abstract class BaseFragment<VB : ViewBinding>(
    private val bindingInflater: (LayoutInflater, ViewGroup?, Boolean) -> VB
) : Fragment() {

    private var _binding: VB? = null
    protected val binding get() = _binding!!

    override fun onCreateView(
        inflater: LayoutInflater,
        container: ViewGroup?,
        savedInstanceState: Bundle?
    ): View {
        _binding = bindingInflater(inflater, container, false)
        return binding.root
    }

    override fun onDestroyView() {
        super.onDestroyView()
        _binding = null  // Prevent memory leaks
    }
}
```

### Concrete Fragment usage

```kotlin
@AndroidEntryPoint
class HomeFragment : BaseFragment<FragmentHomeBinding>(FragmentHomeBinding::inflate) {

    private val viewModel: HomeViewModel by viewModels()

    override fun onViewCreated(view: View, savedInstanceState: Bundle?) {
        super.onViewCreated(view, savedInstanceState)
        setupRecyclerView()
        observeState()
    }

    private fun setupRecyclerView() {
        binding.recyclerView.apply {
            layoutManager = LinearLayoutManager(requireContext())
            adapter = itemAdapter
        }
    }

    private fun observeState() {
        viewLifecycleOwner.lifecycleScope.launch {
            viewLifecycleOwner.repeatOnLifecycle(Lifecycle.State.STARTED) {
                viewModel.uiState.collect { state ->
                    renderState(state)
                }
            }
        }
    }
}
```

### Activity with ViewBinding

```kotlin
@AndroidEntryPoint
class MainActivity : AppCompatActivity() {

    private lateinit var binding: ActivityMainBinding

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        binding = ActivityMainBinding.inflate(layoutInflater)
        setContentView(binding.root)

        val navController = binding.navHostFragment.getFragment<NavHostFragment>().navController
        binding.bottomNav.setupWithNavController(navController)
    }
}
```

## MVVM with ViewModel

```kotlin
@HiltViewModel
class HomeViewModel @Inject constructor(
    private val getItemsUseCase: GetItemsUseCase,
    private val savedStateHandle: SavedStateHandle
) : ViewModel() {

    private val _uiState = MutableStateFlow<HomeUiState>(HomeUiState.Loading)
    val uiState: StateFlow<HomeUiState> = _uiState.asStateFlow()

    init {
        loadItems()
    }

    fun loadItems() {
        viewModelScope.launch {
            _uiState.value = HomeUiState.Loading
            getItemsUseCase()
                .catch { e -> _uiState.value = HomeUiState.Error(e.message ?: "Unknown error") }
                .collect { items -> _uiState.value = HomeUiState.Success(items) }
        }
    }

    fun onItemClicked(itemId: String) {
        savedStateHandle["lastClickedId"] = itemId
    }
}

// Sealed interface for UI state — exhaustive when expressions
sealed interface HomeUiState {
    data object Loading : HomeUiState
    data class Success(val items: List<Item>) : HomeUiState
    data class Error(val message: String) : HomeUiState
}
```

## Clean Architecture Layers

### Domain Layer (pure Kotlin, no Android dependencies)

```kotlin
// Domain model
data class Item(
    val id: String,
    val title: String,
    val description: String,
    val createdAt: Instant
)

// Repository interface (domain defines the contract)
interface ItemRepository {
    fun getItems(): Flow<List<Item>>
    suspend fun getItemById(id: String): Item?
    suspend fun saveItem(item: Item)
    suspend fun deleteItem(id: String)
}

// Use case — single responsibility
class GetItemsUseCase @Inject constructor(
    private val repository: ItemRepository
) {
    operator fun invoke(): Flow<List<Item>> = repository.getItems()
}
```

### Data Layer

```kotlin
// Room entity (data layer detail)
@Entity(tableName = "items")
data class ItemEntity(
    @PrimaryKey val id: String,
    val title: String,
    val description: String,
    @ColumnInfo(name = "created_at") val createdAt: Long
)

// Mapper
fun ItemEntity.toDomain() = Item(
    id = id,
    title = title,
    description = description,
    createdAt = Instant.ofEpochMilli(createdAt)
)

fun Item.toEntity() = ItemEntity(
    id = id,
    title = title,
    description = description,
    createdAt = createdAt.toEpochMilli()
)

// Repository implementation
class ItemRepositoryImpl @Inject constructor(
    private val dao: ItemDao,
    private val api: ItemApiService,
    @IoDispatcher private val ioDispatcher: CoroutineDispatcher
) : ItemRepository {

    override fun getItems(): Flow<List<Item>> =
        dao.observeAll().map { entities -> entities.map { it.toDomain() } }
            .flowOn(ioDispatcher)

    override suspend fun getItemById(id: String): Item? =
        withContext(ioDispatcher) { dao.getById(id)?.toDomain() }

    override suspend fun saveItem(item: Item) =
        withContext(ioDispatcher) { dao.upsert(item.toEntity()) }

    override suspend fun deleteItem(id: String) =
        withContext(ioDispatcher) { dao.deleteById(id) }
}
```

## Hilt Dependency Injection

### Application class

```kotlin
@HiltAndroidApp
class App : Application()
```

### Hilt modules

```kotlin
@Module
@InstallIn(SingletonComponent::class)
abstract class RepositoryModule {

    @Binds
    @Singleton
    abstract fun bindItemRepository(impl: ItemRepositoryImpl): ItemRepository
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

    @Provides
    fun provideItemDao(db: AppDatabase): ItemDao = db.itemDao()
}

@Module
@InstallIn(SingletonComponent::class)
object NetworkModule {

    @Provides
    @Singleton
    fun provideOkHttpClient(): OkHttpClient =
        OkHttpClient.Builder()
            .addInterceptor(HttpLoggingInterceptor().apply {
                level = if (BuildConfig.DEBUG) HttpLoggingInterceptor.Level.BODY
                        else HttpLoggingInterceptor.Level.NONE
            })
            .connectTimeout(30, TimeUnit.SECONDS)
            .build()

    @Provides
    @Singleton
    fun provideRetrofit(client: OkHttpClient): Retrofit =
        Retrofit.Builder()
            .baseUrl(BuildConfig.API_BASE_URL)
            .client(client)
            .addConverterFactory(MoshiConverterFactory.create())
            .build()

    @Provides
    @Singleton
    fun provideItemApiService(retrofit: Retrofit): ItemApiService =
        retrofit.create(ItemApiService::class.java)
}

// Dispatcher qualifiers
@Qualifier @Retention(AnnotationRetention.BINARY) annotation class IoDispatcher
@Qualifier @Retention(AnnotationRetention.BINARY) annotation class MainDispatcher
@Qualifier @Retention(AnnotationRetention.BINARY) annotation class DefaultDispatcher

@Module
@InstallIn(SingletonComponent::class)
object DispatcherModule {
    @Provides @IoDispatcher fun provideIoDispatcher(): CoroutineDispatcher = Dispatchers.IO
    @Provides @MainDispatcher fun provideMainDispatcher(): CoroutineDispatcher = Dispatchers.Main
    @Provides @DefaultDispatcher fun provideDefaultDispatcher(): CoroutineDispatcher = Dispatchers.Default
}
```

## Multi-Module Organization

```
:app              -> Android application module (UI, DI wiring)
:core:data        -> Repositories, data sources
:core:domain      -> Models, use cases, repository interfaces
:core:network     -> Retrofit, OkHttp, API services
:core:database    -> Room database, DAOs, entities
:core:common      -> Shared utilities, extensions
:core:ui          -> Common Views, custom widgets, base classes
:feature:home     -> Home screen feature
:feature:detail   -> Detail screen feature
:feature:settings -> Settings feature
```

### Feature module build.gradle.kts

```kotlin
plugins {
    id("com.android.library")
    id("org.jetbrains.kotlin.android")
    id("com.google.devtools.ksp")
    id("com.google.dagger.hilt.android")
}

android {
    namespace = "com.example.feature.home"
    buildFeatures { viewBinding = true }
}

dependencies {
    implementation(project(":core:domain"))
    implementation(project(":core:ui"))
    implementation(libs.hilt.android)
    ksp(libs.hilt.compiler)
    implementation(libs.navigation.fragment)
    implementation(libs.navigation.ui)
}
```

## Rules

- DO use ViewBinding for all view access. Never use `findViewById` or Kotlin synthetics.
- DO null out `_binding` in `onDestroyView()` to prevent memory leaks in Fragments.
- DO use `sealed interface` (not `sealed class`) for UI state -- it allows data objects.
- DO keep the domain layer free of Android framework dependencies.
- DO use `@Binds` for interface-to-implementation bindings; use `@Provides` only when construction logic is needed.
- DO use dispatcher qualifiers (`@IoDispatcher`) instead of hardcoding `Dispatchers.IO` -- enables testing.
- DON'T put business logic in Fragments or Activities -- they are UI controllers only.
- DON'T expose `MutableStateFlow` or `MutableLiveData` from ViewModels -- expose read-only types.
- DON'T create God ViewModels. Each screen gets its own ViewModel.
- DON'T use `GlobalScope` -- always use `viewModelScope` or a lifecycle-aware scope.
- DON'T reference Views or Context in ViewModels -- it causes memory leaks.
