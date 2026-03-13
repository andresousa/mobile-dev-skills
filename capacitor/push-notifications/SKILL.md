---
name: push-notifications
description: When implementing push notifications, local notifications, or Firebase Cloud Messaging in a Capacitor app. Use when the user says "push notifications," "FCM," "Firebase messaging," "local notifications," "remote notifications," or "notification."
metadata:
  version: 1.0.0
  platform: capacitor
---

# Push Notifications

Capacitor supports remote push notifications (via APNs/FCM) and local notifications (scheduled from device). Two plugin options exist: the official @capacitor/push-notifications and the community @capacitor-firebase/messaging.

## Plugin Comparison

| Feature | @capacitor/push-notifications | @capacitor-firebase/messaging |
|---------|-------------------------------|-------------------------------|
| Platform | iOS (APNs), Android (FCM) | iOS + Android (unified FCM) |
| Token type | APNs token (iOS), FCM token (Android) | FCM token (both platforms) |
| Topics | No | Yes |
| Foreground handling | Yes | Yes |
| Data-only messages | Limited | Full support |
| Maintenance | Ionic team | Community (capawesome) |

**Recommendation:** Use `@capacitor-firebase/messaging` for production apps. It provides a unified FCM token across platforms and supports advanced features like topics.

## Option A: Official @capacitor/push-notifications

```bash
npm install @capacitor/push-notifications
npx cap sync
```

### Request Permission and Register

```typescript
import { PushNotifications } from '@capacitor/push-notifications';

async function initPushNotifications() {
  // Request permission
  const permission = await PushNotifications.requestPermissions();
  if (permission.receive !== 'granted') {
    console.log('Push notification permission denied');
    return;
  }

  // Register with APNs/FCM
  await PushNotifications.register();

  // --- Four distinct listener types ---

  // 1. registration: device token received successfully
  PushNotifications.addListener('registration', (token) => {
    console.log('Push token:', token.value);
    // Send token to your backend
    sendTokenToServer(token.value);
  });

  // 2. registrationError: token registration failed
  PushNotifications.addListener('registrationError', (error) => {
    console.error('Registration error:', error);
    // Common causes: missing entitlements (iOS), missing google-services.json (Android)
  });

  // 3. pushNotificationReceived: notification arrived while app is in foreground
  PushNotifications.addListener('pushNotificationReceived', (notification) => {
    console.log('Foreground notification:', notification);
    // The system does NOT show a banner — handle display yourself
    showInAppNotification(notification);
  });

  // 4. pushNotificationActionPerformed: user tapped a notification (app was in background or killed)
  PushNotifications.addListener('pushNotificationActionPerformed', (action) => {
    const data = action.notification.data;
    console.log('Notification tapped:', data);
    // Navigate based on notification data
    handleNotificationNavigation(data);
  });
}
```

### Capacitor Config

```typescript
// capacitor.config.ts
plugins: {
  PushNotifications: {
    presentationOptions: ['badge', 'sound', 'alert'],
    // iOS: present notification even when app is in foreground
  },
}
```

## Option B: @capacitor-firebase/messaging (Recommended)

```bash
npm install @capacitor-firebase/messaging firebase
npx cap sync
```

### Firebase Setup

Both platforms require Firebase configuration files downloaded from the Firebase Console:

**Android:**
1. Download `google-services.json` from Firebase Console > Project Settings > Your Android app
2. Place it at `android/app/google-services.json`
3. The `@capacitor-firebase/messaging` plugin auto-applies the Google Services Gradle plugin

**iOS:**
1. Download `GoogleService-Info.plist` from Firebase Console > Project Settings > Your iOS app
2. Add it to the Xcode project at `ios/App/App/GoogleService-Info.plist` (drag into Xcode, check "Copy items if needed")
3. Ensure it is included in the App target's Build Phases > Copy Bundle Resources

### Implementation

```typescript
import { FirebaseMessaging } from '@capacitor-firebase/messaging';

async function initFirebaseMessaging() {
  // Request permission
  const { receive } = await FirebaseMessaging.requestPermissions();
  if (receive !== 'granted') return;

  // Get FCM token (unified across iOS and Android)
  const { token } = await FirebaseMessaging.getToken();
  console.log('FCM token:', token);
  await sendTokenToServer(token);

  // Token refresh
  FirebaseMessaging.addListener('tokenReceived', ({ token }) => {
    sendTokenToServer(token);
  });

  // Foreground message
  FirebaseMessaging.addListener('notificationReceived', (notification) => {
    console.log('Foreground:', notification);
    // Show in-app notification or local notification
  });

  // Notification tapped
  FirebaseMessaging.addListener('notificationActionPerformed', (event) => {
    const data = event.notification.data;
    handleNotificationNavigation(data);
  });

  // Subscribe to topics
  await FirebaseMessaging.subscribeToTopic({ topic: 'news' });
  await FirebaseMessaging.subscribeToTopic({ topic: 'deals' });
}

// Unsubscribe
await FirebaseMessaging.unsubscribeFromTopic({ topic: 'deals' });

// Delete token (e.g., on logout)
await FirebaseMessaging.deleteToken();
```

## Local Notifications

For scheduled, recurring, or in-app notifications that do not require a server:

```bash
npm install @capacitor/local-notifications
npx cap sync
```

```typescript
import { LocalNotifications } from '@capacitor/local-notifications';

// Request permission
const { display } = await LocalNotifications.requestPermissions();
if (display !== 'granted') return;

// Schedule a notification
await LocalNotifications.schedule({
  notifications: [
    {
      id: 1,
      title: 'Daily Reminder',
      body: 'Time to check your goals!',
      schedule: {
        at: new Date(Date.now() + 60000),  // 1 minute from now
        // Or recurring:
        // every: 'day',
        // on: { hour: 9, minute: 0 },
      },
      sound: 'default',
      actionTypeId: 'REMINDER',
      extra: { screen: '/goals' },
    },
  ],
});

// Handle notification tap
LocalNotifications.addListener('localNotificationActionPerformed', (action) => {
  const data = action.notification.extra;
  if (data?.screen) {
    router.push(data.screen);
  }
});

// Cancel specific notification
await LocalNotifications.cancel({ notifications: [{ id: 1 }] });

// List pending notifications
const { notifications } = await LocalNotifications.getPending();
```

### Foreground Push as Local Notification

When a push arrives in the foreground, there is no system notification. Use Local Notifications to show one:

```typescript
PushNotifications.addListener('pushNotificationReceived', async (notification) => {
  // App is in foreground — manually show a local notification
  await LocalNotifications.schedule({
    notifications: [{
      id: Date.now(),
      title: notification.title || 'New Message',
      body: notification.body || '',
      extra: notification.data,
    }],
  });
});
```

## iOS-Specific Setup

1. Enable Push Notifications capability in Xcode (Signing & Capabilities)
2. Enable Background Modes > Remote notifications
3. For @capacitor-firebase/messaging: add `GoogleService-Info.plist` to the Xcode project
4. Upload APNs key (.p8) or certificate to Firebase Console

```swift
// ios/App/App/AppDelegate.swift
// Capacitor auto-configures basic push. For Firebase Messaging,
// add FirebaseApp configuration if not already present:

import UIKit
import Capacitor
import FirebaseCore
import FirebaseMessaging

@UIApplicationMain
class AppDelegate: UIResponder, UIApplicationDelegate {

    func application(_ application: UIApplication,
                     didFinishLaunchingWithOptions launchOptions: [UIApplication.LaunchOptionsKey: Any]?) -> Bool {
        FirebaseApp.configure()
        return true
    }

    // Required: forward the APNs token to Firebase
    func application(_ application: UIApplication,
                     didRegisterForRemoteNotificationsWithDeviceToken deviceToken: Data) {
        Messaging.messaging().apnsToken = deviceToken
        NotificationCenter.default.post(
            name: .capacitorDidRegisterForRemoteNotifications,
            object: deviceToken
        )
    }

    func application(_ application: UIApplication,
                     didFailToRegisterForRemoteNotificationsWithError error: Error) {
        NotificationCenter.default.post(
            name: .capacitorDidFailToRegisterForRemoteNotifications,
            object: error
        )
    }
}
```

If you are using `@capacitor/push-notifications` (not Firebase), the AppDelegate above is not needed -- Capacitor handles it automatically. The Firebase-specific setup is only required when using `@capacitor-firebase/messaging`.

## Android-Specific Setup

1. Place `google-services.json` in `android/app/`
2. `@capacitor/push-notifications` automatically includes `firebase-messaging` in build.gradle
3. For custom notification icon and color:

```xml
<!-- android/app/src/main/res/values/strings.xml -->
<string name="default_notification_channel_id">default</string>

<!-- android/app/src/main/AndroidManifest.xml -->
<meta-data
    android:name="com.google.firebase.messaging.default_notification_icon"
    android:resource="@drawable/ic_notification" />
<meta-data
    android:name="com.google.firebase.messaging.default_notification_color"
    android:resource="@color/primary" />
```

## Notification Navigation Pattern

```typescript
// services/notificationRouter.ts
function handleNotificationNavigation(data: Record<string, string>) {
  switch (data.type) {
    case 'message':
      router.push(`/messages/${data.conversationId}`);
      break;
    case 'order':
      router.push(`/orders/${data.orderId}`);
      break;
    case 'promo':
      router.push(`/deals/${data.dealId}`);
      break;
    default:
      router.push('/notifications');
  }
}
```

## Rules

- Use `@capacitor-firebase/messaging` for production; it provides unified FCM tokens
- Always request permission before registering; handle denial gracefully
- Send the device token to your backend after registration and on every refresh
- Handle foreground notifications manually — the system does not show a banner
- Use Local Notifications to display foreground push as a visible notification
- Delete the token on logout to prevent notifications going to the wrong user
- Test on real devices — simulators have limited push notification support
- Store the notification token with the user record on your backend
- Handle notification taps for deep navigation into the app
