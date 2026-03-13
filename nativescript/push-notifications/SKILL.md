---
name: push-notifications
description: When implementing push notifications, FCM, local notifications, or handling foreground/background messaging in NativeScript. Use when the user says "push notification," "FCM," "firebase messaging," "local notification," "notification channel," "notification actions," "token," or "badge."
metadata:
  version: 1.0.0
  platform: nativescript
  category: push-notifications
---

# Push Notifications

NativeScript uses `@nativescript/firebase-messaging` for remote push (FCM) and `nativescript-local-notifications` for locally scheduled notifications. Both require permission requests on iOS.

## Firebase Cloud Messaging Setup

```bash
npm install @nativescript/firebase-messaging
```

Platform config files:
1. `App_Resources/Android/google-services.json` — from Firebase Console
2. `App_Resources/iOS/GoogleService-Info.plist` — from Firebase Console

## Push Service Implementation

```typescript
// services/push-service.ts
import { firebase } from '@nativescript/firebase-messaging';
import { Application } from '@nativescript/core';

class PushService {
  private _token: string | null = null;

  async initialize() {
    // Request permission (required on iOS, auto-granted on Android)
    const granted = await firebase().messaging().requestPermission();
    if (!granted) {
      console.log('Push permission denied');
      return;
    }

    // Get FCM token
    this._token = await firebase().messaging().getToken();
    console.log('FCM Token:', this._token);
    await this.registerTokenWithBackend(this._token);

    // Listen for token refresh (happens periodically)
    firebase().messaging().onTokenRefresh((newToken) => {
      this._token = newToken;
      this.registerTokenWithBackend(newToken);
    });
  }

  setupListeners() {
    // Foreground messages — app is open and visible
    firebase().messaging().onMessage((message) => {
      console.log('Foreground message:', JSON.stringify(message));
      // FCM does NOT show a system notification when app is in foreground
      // You must handle display yourself (local notification or in-app UI)
      this.showInAppNotification(message);
    });

    // User tapped a notification — app was in background or killed
    firebase().messaging().onNotificationTap((message) => {
      console.log('Notification tapped:', JSON.stringify(message));
      this.navigateToContent(message.data);
    });
  }

  get token(): string | null {
    return this._token;
  }

  private async registerTokenWithBackend(token: string) {
    try {
      await fetch('https://api.example.com/push/register', {
        method: 'POST',
        headers: { 'Content-Type': 'application/json' },
        body: JSON.stringify({
          token,
          platform: global.isIOS ? 'ios' : 'android',
        }),
      });
    } catch (error) {
      console.error('Failed to register push token:', error);
    }
  }

  private showInAppNotification(message: any) {
    // Option 1: Show a local notification
    // Option 2: Show an in-app banner/toast
    // Option 3: Update a badge count
  }

  private navigateToContent(data: any) {
    if (!data) return;
    const Frame = require('@nativescript/core').Frame;
    if (data.screen === 'details') {
      Frame.topmost().navigate({
        moduleName: 'views/details/details-page',
        context: { id: data.itemId },
      });
    }
  }
}

export const pushService = new PushService();
```

## App Lifecycle Integration

```typescript
// app.ts
import { Application } from '@nativescript/core';
import { pushService } from './services/push-service';

Application.on(Application.launchEvent, (args) => {
  pushService.initialize();
  pushService.setupListeners();

  // Check if app was launched from a notification (Android)
  if (args.android) {
    const intent = args.android;
    const extras = intent.getExtras();
    if (extras) {
      // Handle notification data that launched the app
    }
  }
});

Application.on(Application.resumeEvent, () => {
  // Clear badge count when app comes to foreground
  if (global.isIOS) {
    UIApplication.sharedApplication.applicationIconBadgeNumber = 0;
  }
});

Application.run({ moduleName: 'app-root' });
```

## Local Notifications

```bash
npm install nativescript-local-notifications
```

```typescript
// services/local-notification-service.ts
import { LocalNotifications } from 'nativescript-local-notifications';

class LocalNotificationService {
  async requestPermission(): Promise<boolean> {
    return await LocalNotifications.requestPermission();
  }

  async scheduleReminder(id: number, title: string, body: string, delayMinutes: number) {
    await LocalNotifications.schedule([
      {
        id,
        title,
        body,
        badge: 1,
        at: new Date(Date.now() + delayMinutes * 60 * 1000),
        sound: 'default',
        channel: 'reminders', // Android notification channel
        actions: [
          { id: 'open', title: 'Open', launch: true },
          { id: 'dismiss', title: 'Dismiss' },
        ],
      },
    ]);
  }

  async scheduleDailyReminder(id: number, title: string, body: string, hour: number, minute: number) {
    const now = new Date();
    const scheduledTime = new Date();
    scheduledTime.setHours(hour, minute, 0, 0);

    // If time has passed today, schedule for tomorrow
    if (scheduledTime <= now) {
      scheduledTime.setDate(scheduledTime.getDate() + 1);
    }

    await LocalNotifications.schedule([
      {
        id,
        title,
        body,
        at: scheduledTime,
        interval: 'day', // Repeat daily
        sound: 'default',
        channel: 'daily-reminders',
      },
    ]);
  }

  setupActionHandler() {
    LocalNotifications.addOnMessageReceivedCallback((notification) => {
      console.log('Local notification received:', JSON.stringify(notification));
      if (notification.response === 'open') {
        // Navigate to relevant screen
      }
    });
  }

  async cancel(id: number) {
    await LocalNotifications.cancel(id);
  }

  async cancelAll() {
    await LocalNotifications.cancelAll();
  }
}

export const localNotificationService = new LocalNotificationService();
```

## Android Notification Channels

Android 8+ requires notification channels. Define them in the Android manifest or create them programmatically:

```typescript
// Create notification channel on Android
if (global.isAndroid && parseInt(android.os.Build.VERSION.SDK) >= 26) {
  const context = Utils.android.getApplicationContext();
  const notificationManager = context.getSystemService(
    android.content.Context.NOTIFICATION_SERVICE
  ) as android.app.NotificationManager;

  const channel = new android.app.NotificationChannel(
    'reminders',
    'Reminders',
    android.app.NotificationManager.IMPORTANCE_DEFAULT
  );
  channel.setDescription('Daily reminders and scheduled notifications');
  channel.enableVibration(true);

  notificationManager.createNotificationChannel(channel);
}
```

## Topic Subscriptions (FCM)

```typescript
// Subscribe to topics for segmented push
async function subscribeToTopic(topic: string) {
  await firebase().messaging().subscribeToTopic(topic);
}

async function unsubscribeFromTopic(topic: string) {
  await firebase().messaging().unsubscribeFromTopic(topic);
}

// Usage
await subscribeToTopic('news');
await subscribeToTopic('premium-users');
await unsubscribeFromTopic('promotions');
```

## Rules

- DO request push permissions early but with context — explain why notifications help before the iOS system prompt.
- DO handle token refresh via `onTokenRefresh` — tokens can change at any time.
- DO send the token to your backend immediately after obtaining it and on every refresh.
- DO handle all three notification states: foreground (`onMessage`), background tap (`onNotificationTap`), and cold launch.
- DO clear the badge count in `resumeEvent` on iOS.
- DO create Android notification channels for different notification types (reminders, messages, promotions).
- DO use the `channel` property in local notifications to group them by type on Android.
- DO place `google-services.json` in `App_Resources/Android/` and `GoogleService-Info.plist` in `App_Resources/iOS/`.
- DON'T assume foreground messages will show a system notification — FCM only shows system notifications when the app is in background.
- DON'T forget to handle the case where the user denies push permissions — degrade gracefully.
- DON'T schedule local notifications without first calling `requestPermission()`.
- DON'T store the FCM token only in memory — persist it in case the app restarts before a refresh event.
- DON'T use notification IDs randomly — use deterministic IDs so you can cancel specific notifications later.
