---
name: push-notifications
description: When implementing push notifications with Firebase Cloud Messaging, local notifications, or notification handling. Use when the user says "push notification," "notification," "Firebase," "FCM," or "local notification."
metadata:
  version: 1.0.0
  platform: flutter
---

# Push Notifications — Firebase Cloud Messaging

Push and local notifications using `firebase_messaging` and `flutter_local_notifications`.

## Setup

```yaml
dependencies:
  firebase_core: ^3.0.0
  firebase_messaging: ^15.0.0
  flutter_local_notifications: ^17.0.0
```

### iOS Configuration

1. Enable Push Notifications capability in Xcode
2. Enable Background Modes → Remote notifications
3. Upload APNs key to Firebase Console

### Android Configuration

Add `google-services.json` to `android/app/`.

## Initialization

```dart
// services/notification_service.dart
import 'package:firebase_messaging/firebase_messaging.dart';

class NotificationService {
  final FirebaseMessaging _messaging = FirebaseMessaging.instance;

  Future<void> initialize() async {
    // Request permission (iOS)
    final settings = await _messaging.requestPermission(
      alert: true,
      badge: true,
      sound: true,
    );

    if (settings.authorizationStatus == AuthorizationStatus.authorized) {
      // Get FCM token
      final token = await _messaging.getToken();
      // Send token to your server
      await _sendTokenToServer(token);
    }

    // Listen for token refresh
    _messaging.onTokenRefresh.listen(_sendTokenToServer);

    // Handle foreground messages
    FirebaseMessaging.onMessage.listen(_handleForegroundMessage);

    // Handle background message tap (app was in background)
    FirebaseMessaging.onMessageOpenedApp.listen(_handleMessageTap);

    // Handle terminated state tap (app was killed)
    final initialMessage = await _messaging.getInitialMessage();
    if (initialMessage != null) {
      _handleMessageTap(initialMessage);
    }
  }

  void _handleForegroundMessage(RemoteMessage message) {
    // Show a local notification (FCM doesn't show UI when app is in foreground)
    _showLocalNotification(
      title: message.notification?.title ?? '',
      body: message.notification?.body ?? '',
      data: message.data,
    );
  }

  void _handleMessageTap(RemoteMessage message) {
    // Navigate based on notification data
    final screen = message.data['screen'];
    if (screen != null) {
      router.go(screen);
    }
  }
}
```

## Background Message Handler

Must be a top-level function (not a class method):

```dart
// main.dart
@pragma('vm:entry-point')
Future<void> _firebaseMessagingBackgroundHandler(RemoteMessage message) async {
  await Firebase.initializeApp();
  // Handle background message (don't update UI here)
}

void main() async {
  WidgetsFlutterBinding.ensureInitialized();
  await Firebase.initializeApp();
  FirebaseMessaging.onBackgroundMessage(_firebaseMessagingBackgroundHandler);

  runApp(const MyApp());
}
```

## Local Notifications

For foreground display and scheduled notifications:

```dart
import 'package:flutter_local_notifications/flutter_local_notifications.dart';

class LocalNotificationService {
  final _plugin = FlutterLocalNotificationsPlugin();

  Future<void> initialize() async {
    const androidSettings = AndroidInitializationSettings('@mipmap/ic_launcher');
    const iosSettings = DarwinInitializationSettings(
      requestAlertPermission: false, // Already requested via FCM
      requestBadgePermission: false,
      requestSoundPermission: false,
    );

    await _plugin.initialize(
      const InitializationSettings(android: androidSettings, iOS: iosSettings),
      onDidReceiveNotificationResponse: _onTap,
    );
  }

  Future<void> show({
    required String title,
    required String body,
    Map<String, dynamic>? data,
  }) async {
    const details = NotificationDetails(
      android: AndroidNotificationDetails(
        'default',
        'Default Channel',
        importance: Importance.high,
        priority: Priority.high,
      ),
      iOS: DarwinNotificationDetails(),
    );

    await _plugin.show(
      DateTime.now().millisecondsSinceEpoch ~/ 1000, // unique ID
      title,
      body,
      details,
      payload: data != null ? jsonEncode(data) : null,
    );
  }

  void _onTap(NotificationResponse response) {
    if (response.payload != null) {
      final data = jsonDecode(response.payload!);
      // Navigate based on data
    }
  }
}
```

## Topic Subscriptions

Subscribe users to topics for targeted messaging:

```dart
// Subscribe
await FirebaseMessaging.instance.subscribeToTopic('news');

// Unsubscribe
await FirebaseMessaging.instance.unsubscribeFromTopic('news');
```

## Sending from Server

```dart
// Server-side (Dart/Node.js)
await http.post(
  Uri.parse('https://fcm.googleapis.com/fcm/send'),
  headers: {
    'Authorization': 'key=$serverKey',
    'Content-Type': 'application/json',
  },
  body: jsonEncode({
    'to': fcmToken,
    'notification': {'title': 'Hello', 'body': 'World'},
    'data': {'screen': '/details/123'},
  }),
);
```

## Rules

- Request permission at the right moment — not on app launch, but after showing value
- Handle all three app states: foreground, background, terminated
- Background handler must be a top-level function annotated with `@pragma('vm:entry-point')`
- Use `flutter_local_notifications` for foreground display — FCM doesn't show notifications when app is active
- Store the FCM token on your server — it changes across app reinstalls
- Use topic subscriptions for broadcast-style notifications — simpler than managing token lists
- Always handle the case where permission is denied — don't break the app
- Test on real devices — push notifications don't work on simulators/emulators
