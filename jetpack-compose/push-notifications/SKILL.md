---
name: push-notifications
description: When implementing push notifications or Firebase Cloud Messaging. Use when the user says "push notification," "FCM," "Firebase messaging," "notification channel," or "remote notification."
metadata:
  version: 1.0.0
  platform: jetpack-compose
---

# Push Notifications

Firebase Cloud Messaging is the standard for push notifications on Android. The setup involves a service to receive messages, notification channels for user control, and runtime permissions on Android 13+.

## Firebase Cloud Messaging Setup

Add the Firebase BOM and messaging dependency. The BOM manages version alignment across all Firebase libraries.

```kotlin
// build.gradle.kts (app)
dependencies {
    implementation(platform("com.google.firebase:firebase-bom:33.8.0"))
    implementation("com.google.firebase:firebase-messaging-ktx")
}
```

Apply the Google services plugin in both the project-level and app-level build files:

```kotlin
// build.gradle.kts (project)
plugins {
    id("com.google.gms.google-services") version "4.4.2" apply false
}

// build.gradle.kts (app)
plugins {
    id("com.google.gms.google-services")
}
```

Place the `google-services.json` file from the Firebase console in the `app/` directory.

## FirebaseMessagingService

Extend `FirebaseMessagingService` to handle incoming messages and token refresh events.

```kotlin
class AppMessagingService : FirebaseMessagingService() {

    override fun onMessageReceived(remoteMessage: RemoteMessage) {
        super.onMessageReceived(remoteMessage)

        // Data payload -- always delivered to onMessageReceived
        val data = remoteMessage.data
        Timber.d("FCM data: $data")

        // If the app is in the foreground, build and show the notification manually
        remoteMessage.notification?.let { notification ->
            showNotification(
                title = notification.title.orEmpty(),
                body = notification.body.orEmpty(),
                data = data
            )
        }
    }

    override fun onNewToken(token: String) {
        super.onNewToken(token)
        Timber.d("FCM token refreshed")
        // Send the new token to your backend
        CoroutineScope(Dispatchers.IO).launch {
            sendTokenToServer(token)
        }
    }

    private fun showNotification(title: String, body: String, data: Map<String, String>) {
        val intent = Intent(this, MainActivity::class.java).apply {
            flags = Intent.FLAG_ACTIVITY_NEW_TASK or Intent.FLAG_ACTIVITY_CLEAR_TASK
            data.forEach { (key, value) -> putExtra(key, value) }
        }

        val pendingIntent = PendingIntent.getActivity(
            this, 0, intent,
            PendingIntent.FLAG_UPDATE_CURRENT or PendingIntent.FLAG_IMMUTABLE
        )

        val notification = NotificationCompat.Builder(this, CHANNEL_ID)
            .setSmallIcon(R.drawable.ic_notification)
            .setContentTitle(title)
            .setContentText(body)
            .setPriority(NotificationCompat.PRIORITY_HIGH)
            .setContentIntent(pendingIntent)
            .setAutoCancel(true)
            .build()

        val manager = getSystemService(Context.NOTIFICATION_SERVICE) as NotificationManager
        manager.notify(System.currentTimeMillis().toInt(), notification)
    }

    companion object {
        const val CHANNEL_ID = "default_channel"
    }
}
```

## AndroidManifest Service Declaration

Register the service in the manifest so the system knows to route FCM messages to it.

```xml
<service
    android:name=".AppMessagingService"
    android:exported="false">
    <intent-filter>
        <action android:name="com.google.firebase.MESSAGING_EVENT" />
    </intent-filter>
</service>
```

Set `exported="false"` since only the Firebase framework should bind to this service.

## Notification Channels

Android 8.0 (API 26) and above require notification channels. Create them in your Application class so they exist before any notification is posted.

```kotlin
class App : Application() {
    override fun onCreate() {
        super.onCreate()
        createNotificationChannels()
    }

    private fun createNotificationChannels() {
        val defaultChannel = NotificationChannel(
            "default_channel",
            "General",
            NotificationManager.IMPORTANCE_HIGH
        ).apply {
            description = "General notifications"
            enableLights(true)
            enableVibration(true)
        }

        val updatesChannel = NotificationChannel(
            "updates_channel",
            "Updates",
            NotificationManager.IMPORTANCE_DEFAULT
        ).apply {
            description = "App updates and news"
        }

        val manager = getSystemService(NotificationManager::class.java)
        manager.createNotificationChannels(listOf(defaultChannel, updatesChannel))
    }
}
```

Creating a channel that already exists is a no-op, so calling this on every launch is safe. Users can customize channel importance, sound, and vibration in system settings after creation.

## Data vs Notification Messages

FCM messages come in two types with different delivery behavior:

| Message Type | App in Foreground | App in Background |
|---|---|---|
| Notification message | `onMessageReceived` | System tray (auto-displayed) |
| Data message | `onMessageReceived` | `onMessageReceived` |
| Both (notification + data) | `onMessageReceived` | System tray; data in intent extras |

Use data-only messages when you need full control over how and when the notification is displayed. Notification messages with a data payload lose the data to the intent extras when the app is in the background -- you have to extract them from the intent in your activity.

```kotlin
// Extracting data from intent when app was in background
class MainActivity : ComponentActivity() {
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)

        intent.extras?.let { extras ->
            val screenRoute = extras.getString("screen")
            val itemId = extras.getString("item_id")
            // Navigate to the appropriate screen
        }
    }
}
```

## Foreground Notification Display

When the app is in the foreground, notification messages are delivered to `onMessageReceived` but are not displayed automatically. You must build and post the notification yourself, as shown in the service implementation above.

For a quieter foreground experience, consider showing an in-app banner or Snackbar instead of a system notification:

```kotlin
// In your ViewModel, expose a flow of incoming notifications
private val _inAppNotification = MutableSharedFlow<NotificationData>()
val inAppNotification = _inAppNotification.asSharedFlow()

// In your Composable
LaunchedEffect(Unit) {
    viewModel.inAppNotification.collect { notification ->
        snackbarHostState.showSnackbar(
            message = notification.body,
            actionLabel = "View",
            duration = SnackbarDuration.Short
        )
    }
}
```

## POST_NOTIFICATIONS Runtime Permission

Android 13 (API 33) requires the `POST_NOTIFICATIONS` runtime permission. Without it, notifications are silently blocked.

```xml
<!-- AndroidManifest.xml -->
<uses-permission android:name="android.permission.POST_NOTIFICATIONS" />
```

Request the permission at an appropriate moment, not on first launch. Explain the value of notifications before prompting.

```kotlin
@Composable
fun NotificationPermissionRequest() {
    val permissionState = rememberPermissionState(
        android.Manifest.permission.POST_NOTIFICATIONS
    )

    LaunchedEffect(Unit) {
        if (!permissionState.status.isGranted) {
            permissionState.launchPermissionRequest()
        }
    }
}
```

For apps targeting below API 33, the permission is auto-granted. For apps targeting API 33+, request it before posting any notification. If the user denies the permission, notifications will not appear, and the system will not prompt again unless the user resets permissions in settings.

## Rules

- Use the Firebase BOM to manage version alignment across Firebase libraries
- Create notification channels in Application.onCreate before posting any notification
- Use data-only messages when you need consistent handling in both foreground and background
- Request POST_NOTIFICATIONS permission on Android 13+ before posting notifications
- Always set PendingIntent.FLAG_IMMUTABLE on PendingIntents targeting API 31+
- Send the FCM token to your backend in onNewToken and on every app launch
- Handle intent extras in MainActivity for background notification taps
- Set exported="false" on your messaging service
