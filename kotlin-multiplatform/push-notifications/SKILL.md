---
name: push-notifications
description: When implementing push notifications across platforms in KMP. Use when the user says "push notification," "KMPNotifier," "FCM," "APNs," or "notification."
metadata:
  version: 1.0.0
  platform: kotlin-multiplatform
---

# Push Notifications

Push notifications require platform-specific registration (FCM on Android, APNs on iOS), but notification data models, handling logic, and local notifications can be shared. KMPNotifier is the recommended library, handling both FCM and APNs through a single shared API. Alarmee is an alternative focused on scheduling.

## KMPNotifier Setup

```kotlin
// Dependencies
commonMain.dependencies {
    implementation("io.github.mirzemehdi:kmpnotifier:1.3.0")
}
androidMain.dependencies {
    implementation("io.github.mirzemehdi:kmpnotifier-firebase:1.3.0")
}
iosMain.dependencies {
    implementation("io.github.mirzemehdi:kmpnotifier-firebase:1.3.0")
}
```

### Initialization

```kotlin
// commonMain
object NotificationManager {
    fun initialize() {
        NotifierManager.initialize(
            NotificationPlatformConfiguration.Android(
                notificationIconResId = R.drawable.ic_notification
            ),
            NotificationPlatformConfiguration.Ios(
                showPushNotification = true,
                askNotificationPermissionOnStart = false
            )
        )
    }

    fun onNewToken(token: String) {
        // Send token to your backend
        println("Push token: $token")
    }

    fun onPushNotification(title: String?, body: String?) {
        // Handle incoming notification
    }
}
```

### Local Notifications from Shared Code

```kotlin
// commonMain
fun scheduleReminder(title: String, body: String) {
    NotifierManager.getLocalNotifier().notify {
        id = Random.nextInt()
        this.title = title
        this.body = body
    }
}

// Schedule with delay
fun scheduleDelayedNotification(title: String, body: String, delayMs: Long) {
    NotifierManager.getLocalNotifier().schedule {
        id = Random.nextInt()
        this.title = title
        this.body = body
        this.delay = delayMs
    }
}
```

## Alarmee (Alternative with Scheduling)

Supports both local and push notifications with scheduling built in.

```kotlin
// Dependencies
commonMain.dependencies {
    implementation("io.github.nicosMusic:alarmee-core:1.0.0")
}

// Usage
val alarm = Alarmee(
    title = "Reminder",
    body = "Don't forget to check in",
    scheduledDateTime = Clock.System.now().plus(1.hours)
)
AlarmeeService.schedule(alarm)
```

## Shared Notification Data Models

```kotlin
// commonMain
@Serializable
data class PushNotificationPayload(
    val type: NotificationType,
    val title: String,
    val body: String,
    val data: Map<String, String> = emptyMap(),
    val deepLink: String? = null,
    val imageUrl: String? = null
)

@Serializable
enum class NotificationType {
    MARKETING,
    TRANSACTIONAL,
    SOCIAL,
    REMINDER,
    SYSTEM
}

// Shared notification handler
class NotificationHandler(
    private val navigator: AppNavigator,
    private val analyticsTracker: AnalyticsTracker
) {
    fun handleNotification(payload: PushNotificationPayload) {
        analyticsTracker.trackNotificationReceived(payload.type)
        payload.deepLink?.let { link ->
            navigator.navigate(link)
        }
    }

    fun handleNotificationTap(payload: PushNotificationPayload) {
        analyticsTracker.trackNotificationTapped(payload.type)
        payload.deepLink?.let { link ->
            navigator.navigate(link)
        }
    }
}
```

## Platform-Specific Registration

### Android (FCM)

```kotlin
// androidMain
class AndroidPushService : FirebaseMessagingService() {
    override fun onNewToken(token: String) {
        super.onNewToken(token)
        NotificationManager.onNewToken(token)
    }

    override fun onMessageReceived(message: RemoteMessage) {
        super.onMessageReceived(message)
        val payload = PushNotificationPayload(
            type = NotificationType.valueOf(message.data["type"] ?: "SYSTEM"),
            title = message.notification?.title ?: "",
            body = message.notification?.body ?: "",
            data = message.data,
            deepLink = message.data["deepLink"]
        )
        NotificationManager.onPushNotification(payload)
    }
}
```

### iOS (APNs)

```swift
// AppDelegate.swift
class AppDelegate: NSObject, UIApplicationDelegate, UNUserNotificationCenterDelegate {

    func application(_ application: UIApplication,
                     didRegisterForRemoteNotificationsWithDeviceToken deviceToken: Data) {
        Messaging.messaging().apnsToken = deviceToken
    }

    func application(_ application: UIApplication,
                     didReceiveRemoteNotification userInfo: [AnyHashable: Any]) async -> UIBackgroundFetchResult {
        let payload = NotificationPayloadMapper.map(userInfo: userInfo)
        SharedNotificationManager().onPushNotification(payload: payload)
        return .newData
    }
}
```

## Permission Handling via Expect/Actual

```kotlin
// commonMain
interface NotificationPermissionHandler {
    suspend fun requestPermission(): Boolean
    fun isPermissionGranted(): Boolean
}

// androidMain
class AndroidNotificationPermission(
    private val context: PlatformContext
) : NotificationPermissionHandler {
    override suspend fun requestPermission(): Boolean {
        // Android 13+ requires POST_NOTIFICATIONS permission
        if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.TIRAMISU) {
            // Request via Activity result API
        }
        return true
    }

    override fun isPermissionGranted(): Boolean {
        return NotificationManagerCompat.from(context.context).areNotificationsEnabled()
    }
}

// iosMain
class IOSNotificationPermission : NotificationPermissionHandler {
    override suspend fun requestPermission(): Boolean = suspendCoroutine { cont ->
        UNUserNotificationCenter.currentNotificationCenter().requestAuthorizationWithOptions(
            UNAuthorizationOptionAlert or UNAuthorizationOptionSound or UNAuthorizationOptionBadge
        ) { granted, _ ->
            cont.resume(granted)
        }
    }

    override fun isPermissionGranted(): Boolean {
        var granted = false
        UNUserNotificationCenter.currentNotificationCenter()
            .getNotificationSettingsWithCompletionHandler { settings ->
                granted = settings?.authorizationStatus == UNAuthorizationStatusAuthorized
            }
        return granted
    }
}
```

## Rules

- Share notification data models in commonMain -- parse payloads once in shared code
- Share handling logic (deep link routing, analytics tracking) in shared code
- Keep FCM and APNs registration platform-specific -- the registration APIs are inherently different
- Use KMPNotifier for quick setup when you need both local and push notifications
- Request notification permissions explicitly -- do not ask on first launch
- Map notification payloads to shared types at the platform boundary as early as possible
- Handle background vs foreground delivery differently -- the UX requirements differ per state
- Use expect/actual for the permission handler interface so each platform follows its own permission model
