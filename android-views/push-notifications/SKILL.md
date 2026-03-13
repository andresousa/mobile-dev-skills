---
name: push-notifications
description: When implementing push notifications, FCM, or foreground services. Use when the user says "push notification," "FCM," "Firebase Cloud Messaging," "notification channel," "foreground service," "notification," "token," "topic," "data message," "heads-up," "POST_NOTIFICATIONS," or "notification action."
metadata:
  version: 1.0.0
  platform: android-views
  category: push-notifications
---

# Push Notifications — FCM, Channels, Foreground Services

Notification channels are required on Android 8+ and must be created before posting any notification. Use data messages for full control over display behavior across all app states. Always request POST_NOTIFICATIONS on Android 13+.

## Dependencies

```kotlin
// build.gradle.kts
plugins {
    id("com.google.gms.google-services")
}
dependencies {
    implementation(platform("com.google.firebase:firebase-bom:33.7.0"))
    implementation("com.google.firebase:firebase-messaging-ktx")
}
```

## Notification Channels (Android 8+, Required)

```kotlin
object NotificationChannels {
    const val CHANNEL_GENERAL = "general"
    const val CHANNEL_UPDATES = "updates"
    const val CHANNEL_CHAT = "chat"

    fun createAll(context: Context) {
        val manager = context.getSystemService(Context.NOTIFICATION_SERVICE) as NotificationManager

        val channels = listOf(
            NotificationChannel(
                CHANNEL_GENERAL, "General", NotificationManager.IMPORTANCE_DEFAULT
            ).apply {
                description = "General app notifications"
            },
            NotificationChannel(
                CHANNEL_UPDATES, "Updates", NotificationManager.IMPORTANCE_LOW
            ).apply {
                description = "App updates and new features"
                setShowBadge(false)
            },
            NotificationChannel(
                CHANNEL_CHAT, "Messages", NotificationManager.IMPORTANCE_HIGH
            ).apply {
                description = "New messages and replies"
                enableLights(true)
                lightColor = Color.BLUE
                enableVibration(true)
                vibrationPattern = longArrayOf(0, 250, 250, 250)
            }
        )
        manager.createNotificationChannels(channels)
    }
}

@HiltAndroidApp
class App : Application() {
    override fun onCreate() {
        super.onCreate()
        NotificationChannels.createAll(this)
    }
}
```

## Firebase Messaging Service

```kotlin
@AndroidEntryPoint
class AppFirebaseMessagingService : FirebaseMessagingService() {

    @Inject lateinit var tokenRepository: TokenRepository
    @Inject lateinit var notificationHelper: NotificationHelper

    override fun onNewToken(token: String) {
        CoroutineScope(Dispatchers.IO + SupervisorJob()).launch {
            tokenRepository.registerToken(token)
        }
    }

    override fun onMessageReceived(message: RemoteMessage) {
        val data = message.data
        if (data.isNotEmpty()) {
            handleDataMessage(data)
        }

        // Notification messages auto-display in background, handled here in foreground
        message.notification?.let { notification ->
            notificationHelper.showNotification(
                title = notification.title ?: return,
                body = notification.body ?: return,
                channelId = data["channel"] ?: NotificationChannels.CHANNEL_GENERAL,
                data = data
            )
        }
    }

    private fun handleDataMessage(data: Map<String, String>) {
        when (data["type"]) {
            "chat_message" -> notificationHelper.showChatNotification(
                senderId = data["senderId"] ?: return,
                senderName = data["senderName"] ?: "Someone",
                message = data["message"] ?: return
            )
            "sync_required" -> SyncWorker.enqueue(applicationContext)
        }
    }
}
```

### AndroidManifest.xml Registration

```xml
<service
    android:name=".notification.AppFirebaseMessagingService"
    android:exported="false">
    <intent-filter>
        <action android:name="com.google.firebase.MESSAGING_EVENT" />
    </intent-filter>
</service>

<meta-data
    android:name="com.google.firebase.messaging.default_notification_icon"
    android:resource="@drawable/ic_notification" />
<meta-data
    android:name="com.google.firebase.messaging.default_notification_color"
    android:resource="@color/md_theme_light_primary" />
<meta-data
    android:name="com.google.firebase.messaging.default_notification_channel_id"
    android:value="general" />
```

## NotificationHelper with Actions and Deep Links

```kotlin
class NotificationHelper @Inject constructor(
    @ApplicationContext private val context: Context
) {
    private val manager = NotificationManagerCompat.from(context)
    private var notificationId = AtomicInteger(1000)

    fun showNotification(
        title: String,
        body: String,
        channelId: String = NotificationChannels.CHANNEL_GENERAL,
        data: Map<String, String> = emptyMap()
    ) {
        if (ActivityCompat.checkSelfPermission(context, Manifest.permission.POST_NOTIFICATIONS)
            != PackageManager.PERMISSION_GRANTED) return

        val pendingIntent = NavDeepLinkBuilder(context)
            .setGraph(R.navigation.nav_graph)
            .setDestination(R.id.detailFragment)
            .setArguments(bundleOf("itemId" to data["itemId"]))
            .createPendingIntent()

        val notification = NotificationCompat.Builder(context, channelId)
            .setSmallIcon(R.drawable.ic_notification)
            .setContentTitle(title)
            .setContentText(body)
            .setPriority(NotificationCompat.PRIORITY_DEFAULT)
            .setContentIntent(pendingIntent)
            .setAutoCancel(true)
            .setCategory(NotificationCompat.CATEGORY_MESSAGE)
            .build()

        manager.notify(notificationId.getAndIncrement(), notification)
    }

    fun showChatNotification(senderId: String, senderName: String, message: String) {
        if (ActivityCompat.checkSelfPermission(context, Manifest.permission.POST_NOTIFICATIONS)
            != PackageManager.PERMISSION_GRANTED) return

        // Reply action with RemoteInput
        val remoteInput = RemoteInput.Builder("reply_text").setLabel("Reply").build()
        val replyIntent = PendingIntent.getBroadcast(
            context, senderId.hashCode(),
            Intent(context, ReplyReceiver::class.java).apply {
                putExtra("senderId", senderId)
            },
            PendingIntent.FLAG_UPDATE_CURRENT or PendingIntent.FLAG_MUTABLE
        )
        val replyAction = NotificationCompat.Action.Builder(
            R.drawable.ic_reply, "Reply", replyIntent
        ).addRemoteInput(remoteInput).build()

        // Mark as read action
        val readIntent = PendingIntent.getBroadcast(
            context, senderId.hashCode() + 1,
            Intent(context, MarkReadReceiver::class.java).apply {
                putExtra("senderId", senderId)
            },
            PendingIntent.FLAG_UPDATE_CURRENT or PendingIntent.FLAG_IMMUTABLE
        )
        val readAction = NotificationCompat.Action.Builder(
            R.drawable.ic_check, "Mark as read", readIntent
        ).build()

        val notification = NotificationCompat.Builder(context, NotificationChannels.CHANNEL_CHAT)
            .setSmallIcon(R.drawable.ic_notification)
            .setContentTitle(senderName)
            .setContentText(message)
            .setStyle(NotificationCompat.BigTextStyle().bigText(message))
            .setPriority(NotificationCompat.PRIORITY_HIGH)
            .addAction(replyAction)
            .addAction(readAction)
            .setAutoCancel(true)
            .setGroup("chat_messages")
            .build()

        manager.notify(senderId.hashCode(), notification)
    }
}
```

## POST_NOTIFICATIONS Permission (Android 13+)

```kotlin
class MainActivity : AppCompatActivity() {

    private val notificationPermission = registerForActivityResult(
        ActivityResultContracts.RequestPermission()
    ) { granted ->
        if (!granted) {
            // Show rationale or settings prompt
        }
    }

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.TIRAMISU) {
            if (ContextCompat.checkSelfPermission(this, Manifest.permission.POST_NOTIFICATIONS)
                != PackageManager.PERMISSION_GRANTED
            ) {
                notificationPermission.launch(Manifest.permission.POST_NOTIFICATIONS)
            }
        }
    }
}
```

## FCM Token Management

```kotlin
class TokenRepository @Inject constructor(
    private val api: ApiService,
    private val prefs: SharedPreferences
) {
    suspend fun registerToken(token: String) {
        val previousToken = prefs.getString("fcm_token", null)
        if (token != previousToken) {
            api.registerDevice(DeviceTokenRequest(token = token, platform = "android"))
            prefs.edit { putString("fcm_token", token) }
        }
    }

    suspend fun getCurrentToken(): String? =
        suspendCancellableCoroutine { cont ->
            FirebaseMessaging.getInstance().token
                .addOnSuccessListener { cont.resume(it) }
                .addOnFailureListener { cont.resumeWithException(it) }
        }

    fun subscribeToTopic(topic: String) {
        FirebaseMessaging.getInstance().subscribeToTopic(topic)
    }
}
```

## Foreground Service with Notification

```kotlin
class UploadForegroundService : Service() {

    companion object {
        private const val NOTIFICATION_ID = 1
        const val ACTION_START = "action_start"
        const val ACTION_STOP = "action_stop"
    }

    override fun onStartCommand(intent: Intent?, flags: Int, startId: Int): Int {
        when (intent?.action) {
            ACTION_START -> startForeground(NOTIFICATION_ID, createNotification(0))
            ACTION_STOP -> {
                stopForeground(STOP_FOREGROUND_REMOVE)
                stopSelf()
            }
        }
        return START_STICKY
    }

    private fun createNotification(progress: Int): Notification =
        NotificationCompat.Builder(this, NotificationChannels.CHANNEL_GENERAL)
            .setSmallIcon(R.drawable.ic_upload)
            .setContentTitle("Uploading...")
            .setProgress(100, progress, progress == 0)
            .setOngoing(true)
            .setForegroundServiceBehavior(NotificationCompat.FOREGROUND_SERVICE_IMMEDIATE)
            .build()

    fun updateProgress(progress: Int) {
        val manager = getSystemService(Context.NOTIFICATION_SERVICE) as NotificationManager
        manager.notify(NOTIFICATION_ID, createNotification(progress))
    }

    override fun onBind(intent: Intent?): IBinder? = null
}
```

```xml
<!-- AndroidManifest.xml -->
<uses-permission android:name="android.permission.FOREGROUND_SERVICE" />
<uses-permission android:name="android.permission.FOREGROUND_SERVICE_DATA_SYNC" />

<service
    android:name=".service.UploadForegroundService"
    android:foregroundServiceType="dataSync"
    android:exported="false" />
```

## Rules

- DO create notification channels in `Application.onCreate()` — they must exist before posting notifications.
- DO request `POST_NOTIFICATIONS` permission on Android 13+ before attempting to show notifications.
- DO use data messages (not notification messages) when you need full control over display behavior in all app states.
- DO use `PendingIntent.FLAG_IMMUTABLE` for all PendingIntents that don't need `RemoteInput` (Android 12+ requirement).
- DO use `NavDeepLinkBuilder` for notification tap intents to properly set up the back stack.
- DO specify `android:foregroundServiceType` in the manifest for Android 14+ (e.g., `dataSync`, `location`).
- DO use `setGroup()` to group related notifications and avoid notification spam.
- DON'T send FCM tokens to your server on every app launch — compare with the stored token first.
- DON'T use notification messages for critical data — they are auto-displayed in the background and the data may be lost.
- DON'T forget to call `stopForeground()` and `stopSelf()` when a foreground service completes its work.
- DON'T use `IMPORTANCE_HIGH` for non-urgent channels — it triggers heads-up notifications which annoy users.
- DON'T hardcode notification IDs — use unique IDs per notification type/sender to allow targeted updates and cancellation.
