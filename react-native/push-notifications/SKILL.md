---
name: push-notifications
description: When implementing push notifications, local notifications, or notification handling. Use when the user says "push notification," "notification," "Firebase," "FCM," "APNs," or "expo-notifications."
metadata:
  version: 1.0.0
  platform: react-native
---

# Push Notifications

Push and local notifications using `expo-notifications` with Firebase Cloud Messaging (Android) and APNs (iOS).

## Setup

```bash
npx expo install expo-notifications expo-device expo-constants
```

### iOS Configuration

Add to `app.json`:

```json
{
  "expo": {
    "ios": {
      "infoPlist": {
        "UIBackgroundModes": ["remote-notification"]
      }
    }
  }
}
```

### Android Configuration (Firebase)

1. Create a Firebase project and download `google-services.json`
2. Place it in the project root
3. Add to `app.json`:

```json
{
  "expo": {
    "android": {
      "googleServicesFile": "./google-services.json"
    }
  }
}
```

## Permission & Token Registration

```typescript
import * as Notifications from 'expo-notifications';
import * as Device from 'expo-device';
import { Platform } from 'react-native';

async function registerForPushNotifications(): Promise<string | null> {
  if (!Device.isDevice) {
    console.warn('Push notifications require a physical device');
    return null;
  }

  const { status: existingStatus } = await Notifications.getPermissionsAsync();
  let finalStatus = existingStatus;

  if (existingStatus !== 'granted') {
    const { status } = await Notifications.requestPermissionsAsync();
    finalStatus = status;
  }

  if (finalStatus !== 'granted') {
    return null;
  }

  // Get the Expo push token (works with Expo's push service)
  const token = await Notifications.getExpoPushTokenAsync({
    projectId: Constants.expoConfig?.extra?.eas?.projectId,
  });

  // Android needs a notification channel
  if (Platform.OS === 'android') {
    await Notifications.setNotificationChannelAsync('default', {
      name: 'Default',
      importance: Notifications.AndroidImportance.MAX,
      vibrationPattern: [0, 250, 250, 250],
    });
  }

  return token.data;
}
```

## Handling Notifications

```typescript
import * as Notifications from 'expo-notifications';
import { useEffect, useRef } from 'react';
import { router } from 'expo-router';

// Configure how notifications appear when app is in foreground
Notifications.setNotificationHandler({
  handleNotification: async () => ({
    shouldShowAlert: true,
    shouldPlaySound: true,
    shouldSetBadge: true,
  }),
});

export function useNotificationListeners() {
  const notificationListener = useRef<Notifications.Subscription>();
  const responseListener = useRef<Notifications.Subscription>();

  useEffect(() => {
    // Notification received while app is in foreground
    notificationListener.current = Notifications.addNotificationReceivedListener(
      (notification) => {
        const data = notification.request.content.data;
        console.log('Notification received:', data);
      }
    );

    // User tapped on a notification
    responseListener.current = Notifications.addNotificationResponseReceivedListener(
      (response) => {
        const data = response.notification.request.content.data;
        // Navigate based on notification data
        if (data.screen) {
          router.push(data.screen as string);
        }
      }
    );

    return () => {
      notificationListener.current?.remove();
      responseListener.current?.remove();
    };
  }, []);
}
```

## Local Notifications

Schedule notifications locally without a server:

```typescript
import * as Notifications from 'expo-notifications';

// Schedule a notification
async function scheduleReminder(title: string, body: string, seconds: number) {
  await Notifications.scheduleNotificationAsync({
    content: { title, body, sound: true },
    trigger: { seconds },
  });
}

// Schedule a daily notification
async function scheduleDailyReminder(title: string, body: string, hour: number, minute: number) {
  await Notifications.scheduleNotificationAsync({
    content: { title, body, sound: true },
    trigger: { hour, minute, repeats: true },
  });
}

// Cancel all scheduled notifications
async function cancelAll() {
  await Notifications.cancelAllScheduledNotificationsAsync();
}
```

## Sending Push Notifications (Server Side)

Using Expo's push service:

```typescript
// Server-side (Node.js)
async function sendPushNotification(expoPushToken: string, title: string, body: string, data?: object) {
  await fetch('https://exp.host/--/api/v2/push/send', {
    method: 'POST',
    headers: { 'Content-Type': 'application/json' },
    body: JSON.stringify({
      to: expoPushToken,
      title,
      body,
      data,
      sound: 'default',
    }),
  });
}
```

## Badge Management

```typescript
// Set badge count
await Notifications.setBadgeCountAsync(5);

// Clear badge
await Notifications.setBadgeCountAsync(0);

// Get current badge count
const count = await Notifications.getBadgeCountAsync();
```

## Rules

- Always check `Device.isDevice` — push notifications don't work on simulators
- Request permission at the right moment — not on app launch, but when the user sees value
- Handle all three states: foreground, background, and killed (cold start)
- Set up Android notification channels — required for Android 8+
- Store the push token on your server — it can change between app installs
- Always handle the case where permission is denied — don't break the app
- Use local notifications for reminders and timers — no server needed
- Deep link from notifications using the `data` field — map to routes in your app
