---
name: push-notifications
description: When setting up remote notifications, handling device tokens, or configuring notification actions. Use when the user says "push notification," "APNs," "notification," "UNUserNotificationCenter," or "remote notification."
metadata:
  version: 1.0.0
  platform: swiftui
---

# Push Notifications

End-to-end setup for Apple Push Notification service (APNs) in a SwiftUI app, from permission request through response handling.

## APNs Setup

Three steps to get push notifications working:

1. Enable the "Push Notifications" capability in Xcode (Signing and Capabilities tab)
2. Request user authorization
3. Register for remote notifications

```swift
import UserNotifications

func requestNotificationPermission() async -> Bool {
    do {
        return try await UNUserNotificationCenter.current()
            .requestAuthorization(options: [.alert, .badge, .sound])
    } catch {
        return false
    }
}

// After permission is granted
UIApplication.shared.registerForRemoteNotifications()
```

Request permission at a contextually appropriate moment -- not on first launch. Show the request when the user takes an action that benefits from notifications, so they understand why they should allow it.

## Device Token Handling in AppDelegate

SwiftUI apps need `@UIApplicationDelegateAdaptor` to bridge to UIKit's AppDelegate for receiving device tokens.

```swift
class AppDelegate: NSObject, UIApplicationDelegate {
    func application(_ application: UIApplication,
                     didRegisterForRemoteNotificationsWithDeviceToken deviceToken: Data) {
        let token = deviceToken.map { String(format: "%02.2hhx", $0) }.joined()
        // Send token to your server
    }

    func application(_ application: UIApplication,
                     didFailToRegisterForRemoteNotificationsWithError error: Error) {
        Logger.networking.error("Failed to register for remote notifications: \(error.localizedDescription)")
    }
}

@main
struct MyApp: App {
    @UIApplicationDelegateAdaptor(AppDelegate.self) var appDelegate

    var body: some Scene {
        WindowGroup {
            ContentView()
        }
    }
}
```

Send the device token to your server on every registration call. Tokens can change between app installs, OS updates, or device restores.

## Notification Categories and Actions

Categories define groups of actions that appear on a notification. Register them before the app finishes launching.

```swift
let replyAction = UNNotificationAction(
    identifier: "REPLY",
    title: "Reply",
    options: [.foreground]
)

let deleteAction = UNNotificationAction(
    identifier: "DELETE",
    title: "Delete",
    options: [.destructive]
)

let messageCategory = UNNotificationCategory(
    identifier: "MESSAGE",
    actions: [replyAction, deleteAction],
    intentIdentifiers: [],
    options: [.customDismissAction]
)

UNUserNotificationCenter.current().setNotificationCategories([messageCategory])
```

The server payload must include a `category` field matching the identifier for actions to appear.

## UNUserNotificationCenterDelegate

Implement this delegate for two things: displaying notifications when the app is in the foreground, and handling user responses to notification actions.

```swift
class NotificationDelegate: NSObject, UNUserNotificationCenterDelegate {
    // Show notification even when app is in foreground
    func userNotificationCenter(_ center: UNUserNotificationCenter,
                                willPresent notification: UNNotification) async
                                -> UNNotificationPresentationOptions {
        return [.banner, .sound, .badge]
    }

    // Handle user tapping on a notification or selecting an action
    func userNotificationCenter(_ center: UNUserNotificationCenter,
                                didReceive response: UNNotificationResponse) async {
        switch response.actionIdentifier {
        case "REPLY":
            handleReply(response)
        case "DELETE":
            handleDelete(response)
        case UNNotificationDefaultActionIdentifier:
            // User tapped the notification itself
            handleDefault(response)
        default:
            break
        }
    }
}
```

Set the delegate early, typically in the AppDelegate's `application(_:didFinishLaunchingWithOptions:)`:

```swift
func application(_ application: UIApplication,
                 didFinishLaunchingWithOptions launchOptions: [UIApplication.LaunchOptionsKey: Any]?) -> Bool {
    UNUserNotificationCenter.current().delegate = notificationDelegate
    return true
}
```

## Silent / Background Push

A push payload with `content-available: 1` and no alert wakes the app in the background for a data refresh.

```json
{
    "aps": {
        "content-available": 1
    },
    "customKey": "value"
}
```

Requirements and constraints:

- Enable "Background Modes" capability with "Remote notifications" checked
- The system throttles delivery -- aim for 2-3 per hour at most
- Delivery is not guaranteed; the system may defer or drop silent pushes based on battery and usage patterns
- Do not rely on silent push for time-critical updates

## @UIApplicationDelegateAdaptor

SwiftUI does not have native lifecycle hooks for all UIKit delegate methods. Use `@UIApplicationDelegateAdaptor` to bridge the gap for push notification registration, device tokens, and other UIKit-specific callbacks.

```swift
@main
struct MyApp: App {
    @UIApplicationDelegateAdaptor(AppDelegate.self) var appDelegate

    var body: some Scene {
        WindowGroup {
            ContentView()
        }
    }
}
```

Keep the AppDelegate focused on notification-related concerns. Other lifecycle events (scene phase, deep links) should use SwiftUI-native APIs.

## Rules

- Request notification permission at a contextually appropriate time, not on first launch
- Register categories before the app finishes launching
- Use `UNUserNotificationCenterDelegate` for both foreground display and response handling
- Do not rely on silent push for critical updates -- it is throttled and not guaranteed
- Send the device token to your server on every registration (tokens can change)
- Use `@UIApplicationDelegateAdaptor` to bridge UIKit delegate methods into SwiftUI
- Set the notification center delegate in `didFinishLaunchingWithOptions`
