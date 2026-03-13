---
name: native-capabilities
description: When integrating native Android capabilities like camera, background work, biometrics, or sensors. Use when the user says "CameraX," "WorkManager," "biometric," "DataStore," "Room," "Bluetooth," or "sensor."
metadata:
  version: 1.0.0
  platform: jetpack-compose
---

# Native Capabilities

Integrating platform APIs with Jetpack Compose -- camera, background work, biometrics, local storage, Bluetooth, and sensors.

## CameraX with Compose

Use the `camera-compose` artifact for a Compose-native camera viewfinder:

```kotlin
// Add dependencies:
// androidx.camera:camera-compose:1.4.1
// androidx.camera:camera-core:1.4.1
// androidx.camera:camera-lifecycle:1.4.1
// androidx.camera:camera-camera2:1.4.1

@Composable
fun CameraPreview(
    onImageCaptured: (Uri) -> Unit
) {
    val context = LocalContext.current
    val lifecycleOwner = LocalLifecycleOwner.current
    val cameraProviderFuture = remember { ProcessCameraProvider.getInstance(context) }

    var imageCapture by remember { mutableStateOf<ImageCapture?>(null) }

    CameraXViewfinder(
        modifier = Modifier.fillMaxSize(),
        surfaceRequest = rememberSurfaceRequest()
    )

    // Alternative: use AndroidView with PreviewView for broader compatibility
    AndroidView(
        factory = { ctx ->
            PreviewView(ctx).apply {
                implementationMode = PreviewView.ImplementationMode.COMPATIBLE
            }
        },
        modifier = Modifier.fillMaxSize(),
        update = { previewView ->
            val cameraProvider = cameraProviderFuture.get()
            val preview = Preview.Builder().build().also {
                it.surfaceProvider = previewView.surfaceProvider
            }
            imageCapture = ImageCapture.Builder()
                .setCaptureMode(ImageCapture.CAPTURE_MODE_MINIMIZE_LATENCY)
                .build()

            cameraProvider.unbindAll()
            cameraProvider.bindToLifecycle(
                lifecycleOwner,
                CameraSelector.DEFAULT_BACK_CAMERA,
                preview,
                imageCapture
            )
        }
    )
}
```

Taking a photo:

```kotlin
fun capturePhoto(imageCapture: ImageCapture, context: Context, onCaptured: (Uri) -> Unit) {
    val outputOptions = ImageCapture.OutputFileOptions.Builder(
        File(context.cacheDir, "photo_${System.currentTimeMillis()}.jpg")
    ).build()

    imageCapture.takePicture(
        outputOptions,
        ContextCompat.getMainExecutor(context),
        object : ImageCapture.OnImageSavedCallback {
            override fun onImageSaved(output: ImageCapture.OutputFileResults) {
                output.savedUri?.let { onCaptured(it) }
            }
            override fun onError(exc: ImageCaptureException) {
                Log.e("Camera", "Capture failed", exc)
            }
        }
    )
}
```

## WorkManager

For reliable background work that survives process death and respects system constraints:

```kotlin
// Define the worker
class SyncWorker(
    appContext: Context,
    workerParams: WorkerParameters
) : CoroutineWorker(appContext, workerParams) {

    override suspend fun doWork(): Result {
        return try {
            val dataToSync = inputData.getString("data_key") ?: return Result.failure()
            // Perform sync
            api.sync(dataToSync)
            Result.success()
        } catch (e: Exception) {
            if (runAttemptCount < 3) Result.retry() else Result.failure()
        }
    }
}

// Enqueue the work
fun scheduleSyncWork(context: Context, data: String) {
    val constraints = Constraints.Builder()
        .setRequiredNetworkType(NetworkType.CONNECTED)
        .setRequiresBatteryNotLow(true)
        .build()

    val workRequest = OneTimeWorkRequestBuilder<SyncWorker>()
        .setConstraints(constraints)
        .setInputData(workDataOf("data_key" to data))
        .setBackoffCriteria(BackoffPolicy.EXPONENTIAL, 30, TimeUnit.SECONDS)
        .build()

    WorkManager.getInstance(context)
        .enqueueUniqueWork("sync", ExistingWorkPolicy.REPLACE, workRequest)
}
```

Observe work status in Compose:

```kotlin
@Composable
fun SyncStatus() {
    val context = LocalContext.current
    val workInfo by WorkManager.getInstance(context)
        .getWorkInfosForUniqueWorkLiveData("sync")
        .observeAsState()

    val status = workInfo?.firstOrNull()?.state
    Text("Sync status: ${status?.name ?: "idle"}")
}
```

## Biometric Authentication

```kotlin
// Add dependency: androidx.biometric:biometric:1.2.0-alpha05

class BiometricAuthManager(private val activity: FragmentActivity) {

    fun authenticate(
        onSuccess: () -> Unit,
        onError: (String) -> Unit
    ) {
        val biometricManager = BiometricManager.from(activity)
        when (biometricManager.canAuthenticate(BiometricManager.Authenticators.BIOMETRIC_STRONG)) {
            BiometricManager.BIOMETRIC_SUCCESS -> { /* proceed */ }
            else -> {
                onError("Biometric authentication not available")
                return
            }
        }

        val promptInfo = BiometricPrompt.PromptInfo.Builder()
            .setTitle("Authenticate")
            .setSubtitle("Verify your identity")
            .setNegativeButtonText("Cancel")
            .setAllowedAuthenticators(BiometricManager.Authenticators.BIOMETRIC_STRONG)
            .build()

        val biometricPrompt = BiometricPrompt(
            activity,
            ContextCompat.getMainExecutor(activity),
            object : BiometricPrompt.AuthenticationCallback() {
                override fun onAuthenticationSucceeded(result: BiometricPrompt.AuthenticationResult) {
                    onSuccess()
                }
                override fun onAuthenticationError(errorCode: Int, errString: CharSequence) {
                    onError(errString.toString())
                }
                override fun onAuthenticationFailed() {
                    // Individual attempt failed, prompt stays open
                }
            }
        )

        biometricPrompt.authenticate(promptInfo)
    }
}
```

Use from Compose:

```kotlin
@Composable
fun BiometricButton(onAuthenticated: () -> Unit) {
    val activity = LocalContext.current as FragmentActivity
    val authManager = remember { BiometricAuthManager(activity) }

    Button(onClick = {
        authManager.authenticate(
            onSuccess = onAuthenticated,
            onError = { /* show error */ }
        )
    }) {
        Text("Unlock with Biometrics")
    }
}
```

## DataStore

### Preferences DataStore

For simple key-value storage replacing SharedPreferences:

```kotlin
// Create the DataStore
val Context.settingsDataStore by preferencesDataStore(name = "settings")

// Define keys
object PreferencesKeys {
    val DARK_MODE = booleanPreferencesKey("dark_mode")
    val USERNAME = stringPreferencesKey("username")
    val NOTIFICATION_ENABLED = booleanPreferencesKey("notification_enabled")
}

// Repository
class SettingsRepository(private val dataStore: DataStore<Preferences>) {

    val darkModeFlow: Flow<Boolean> = dataStore.data.map { prefs ->
        prefs[PreferencesKeys.DARK_MODE] ?: false
    }

    suspend fun setDarkMode(enabled: Boolean) {
        dataStore.edit { prefs ->
            prefs[PreferencesKeys.DARK_MODE] = enabled
        }
    }
}
```

Collect in Compose:

```kotlin
@Composable
fun SettingsScreen(viewModel: SettingsViewModel = hiltViewModel()) {
    val isDarkMode by viewModel.darkMode.collectAsStateWithLifecycle()

    Switch(
        checked = isDarkMode,
        onCheckedChange = { viewModel.toggleDarkMode() }
    )
}
```

### Proto DataStore

For typed, structured data with Protocol Buffers:

```kotlin
// Define proto schema in app/src/main/proto/user_prefs.proto
// Then use the generated UserPrefs class

val Context.userPrefsDataStore by dataStore(
    fileName = "user_prefs.pb",
    serializer = UserPrefsSerializer
)
```

## Room with Compose

DAO methods returning `Flow` integrate naturally with Compose:

```kotlin
@Dao
interface ItemDao {
    @Query("SELECT * FROM items ORDER BY created_at DESC")
    fun getAllItems(): Flow<List<ItemEntity>>

    @Query("SELECT * FROM items ORDER BY created_at DESC")
    fun getAllItemsPaged(): PagingSource<Int, ItemEntity>

    @Insert(onConflict = OnConflictStrategy.REPLACE)
    suspend fun insertAll(items: List<ItemEntity>)

    @Delete
    suspend fun delete(item: ItemEntity)
}
```

Collect in ViewModel:

```kotlin
@HiltViewModel
class ItemsViewModel @Inject constructor(
    private val itemDao: ItemDao
) : ViewModel() {

    val items: StateFlow<List<Item>> = itemDao.getAllItems()
        .map { entities -> entities.map { it.toDomain() } }
        .stateIn(viewModelScope, SharingStarted.WhileSubscribed(5000), emptyList())

    // For paged data
    val pagedItems: Flow<PagingData<Item>> = Pager(
        config = PagingConfig(pageSize = 20, prefetchDistance = 5)
    ) {
        itemDao.getAllItemsPaged()
    }.flow.map { pagingData ->
        pagingData.map { it.toDomain() }
    }.cachedIn(viewModelScope)
}
```

## Bluetooth -- CompanionDeviceManager

For discovering and pairing Bluetooth devices without location permission:

```kotlin
class BluetoothPairingManager(private val activity: ComponentActivity) {

    private val deviceManager: CompanionDeviceManager by lazy {
        activity.getSystemService(Context.COMPANION_DEVICE_SERVICE) as CompanionDeviceManager
    }

    fun startPairing(onDeviceFound: (BluetoothDevice) -> Unit) {
        val deviceFilter = BluetoothDeviceFilter.Builder()
            .setNamePattern(Pattern.compile("MyDevice.*"))
            .build()

        val pairingRequest = AssociationRequest.Builder()
            .addDeviceFilter(deviceFilter)
            .setSingleDevice(false)
            .build()

        deviceManager.associate(
            pairingRequest,
            object : CompanionDeviceManager.Callback() {
                override fun onDeviceFound(chooserLauncher: IntentSender) {
                    activity.startIntentSenderForResult(chooserLauncher, REQUEST_CODE, null, 0, 0, 0)
                }
                override fun onFailure(error: CharSequence?) {
                    Log.e("BT", "Pairing failed: $error")
                }
            },
            null
        )
    }
}
```

## Sensors with DisposableEffect

Read sensor data in Compose using DisposableEffect for proper lifecycle management:

```kotlin
@Composable
fun AccelerometerReader(onAcceleration: (Float, Float, Float) -> Unit) {
    val context = LocalContext.current

    DisposableEffect(Unit) {
        val sensorManager = context.getSystemService(Context.SENSOR_SERVICE) as SensorManager
        val accelerometer = sensorManager.getDefaultSensor(Sensor.TYPE_ACCELEROMETER)

        val listener = object : SensorEventListener {
            override fun onSensorChanged(event: SensorEvent) {
                onAcceleration(event.values[0], event.values[1], event.values[2])
            }
            override fun onAccuracyChanged(sensor: Sensor?, accuracy: Int) {}
        }

        sensorManager.registerListener(listener, accelerometer, SensorManager.SENSOR_DELAY_UI)

        onDispose {
            sensorManager.unregisterListener(listener)
        }
    }
}
```

## Rules

- Always wrap sensor listeners, broadcast receivers, and location callbacks in `DisposableEffect` with proper `onDispose` cleanup
- Use `CompanionDeviceManager` for Bluetooth pairing to avoid requesting location permissions
- Prefer `Preferences DataStore` over `SharedPreferences` -- DataStore is coroutine-safe and provides Flow-based reads
- Use `WorkManager` for tasks that must complete even if the app is killed -- do not use coroutines or services for reliable background work
- Return `Flow` from Room DAOs for reactive UI updates -- never poll the database
- Use `SharingStarted.WhileSubscribed(5000)` when converting Flow to StateFlow in ViewModels -- the 5-second timeout prevents restarting on quick config changes
- Use `CameraSelector.DEFAULT_BACK_CAMERA` as default and let users switch -- never assume a device has both cameras
- Request permissions at the point of use, not at app startup -- use Accompanist Permissions or the Activity Result API
