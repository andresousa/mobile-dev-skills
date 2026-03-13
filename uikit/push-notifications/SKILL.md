---
name: push-notifications
description: When implementing push notification permissions, handling foreground notifications, adding notification actions, creating rich media notifications, or registering device tokens. Use when the user says "push notification," "UNUserNotificationCenter," "APNs," "notification action," "rich notification," "notification service extension," or "device token."
metadata:
  version: 1.0.0
  platform: uikit
  category: push-notifications
---

# Push Notifications

Push notifications in UIKit use the `UserNotifications` framework. The flow is: request permission, register for remote notifications, handle incoming notifications in both foreground and background, and optionally enrich content with a Notification Service Extension.

## Permission Flow

Request permission early but at a contextually appropriate moment (after onboarding, not on first launch). Use async/await with `UNUserNotificationCenter`.

```swift
import UserNotifications
import OSLog

final class NotificationManager {
    static let shared = NotificationManager()
    private let center = UNUserNotificationCenter.current()

    func requestPermission() async -> Bool {
        do {
            let granted = try await center.requestAuthorization(
                options: [.alert, .badge, .sound]
            )
            if granted {
                await MainActor.run {
                    UIApplication.shared.registerForRemoteNotifications()
                }
                Logger.notifications.info("Push permission granted")
            } else {
                Logger.notifications.info("Push permission denied")
            }
            return granted
        } catch {
            Logger.notifications.error("Permission request failed: \(error)")
            return false
        }
    }

    func checkCurrentStatus() async -> UNAuthorizationStatus {
        let settings = await center.notificationSettings()
        return settings.authorizationStatus
    }

    /// Guide user to Settings if they previously denied permission
    @MainActor
    func openNotificationSettings() {
        guard let url = URL(string: UIApplication.openSettingsURLString) else { return }
        UIApplication.shared.open(url)
    }
}
```

Call `requestPermission()` from a coordinator or onboarding flow, not from `AppDelegate`. The system only shows the prompt once -- subsequent calls return the cached decision.

## Token Registration

Handle device token registration in `AppDelegate`. Convert the raw `Data` token to a hex string and send it to your backend.

```swift
// AppDelegate.swift
import OSLog

extension Logger {
    static let notifications = Logger(
        subsystem: Bundle.main.bundleIdentifier!,
        category: "Notifications"
    )
}

class AppDelegate: UIResponder, UIApplicationDelegate {
    func application(_ application: UIApplication,
                     didRegisterForRemoteNotificationsWithDeviceToken deviceToken: Data) {
        let token = deviceToken.map { String(format: "%02.2hhx", $0) }.joined()
        Logger.notifications.info("APNs token: \(token, privacy: .private)")

        // Send token to your backend
        Task {
            await APIService.shared.registerDeviceToken(token)
        }
    }

    func application(_ application: UIApplication,
                     didFailToRegisterForRemoteNotificationsWithError error: Error) {
        Logger.notifications.error("APNs registration failed: \(error)")
    }
}
```

Token registration can fail on simulators. Always handle the failure case gracefully.

## Categories and Actions

Categories define groups of actions that appear with a notification. Register categories at app launch before any notifications arrive.

```swift
final class NotificationManager {
    func registerCategories() {
        let replyAction = UNNotificationAction(
            identifier: "REPLY",
            title: NSLocalizedString("notification.reply", comment: "Reply"),
            options: [.foreground]  // Opens app
        )

        let archiveAction = UNNotificationAction(
            identifier: "ARCHIVE",
            title: NSLocalizedString("notification.archive", comment: "Archive"),
            options: [.destructive]
        )

        let muteAction = UNNotificationAction(
            identifier: "MUTE",
            title: NSLocalizedString("notification.mute", comment: "Mute"),
            options: []  // Runs in background
        )

        let messageCategory = UNNotificationCategory(
            identifier: "MESSAGE",
            actions: [replyAction, archiveAction, muteAction],
            intentIdentifiers: [],
            options: [.customDismissAction]
        )

        let promoCategory = UNNotificationCategory(
            identifier: "PROMO",
            actions: [],
            intentIdentifiers: [],
            options: []
        )

        center.setNotificationCategories([messageCategory, promoCategory])
    }
}
```

The server payload must include `"category": "MESSAGE"` in the `aps` dictionary for actions to appear.

## Foreground Handling Delegate

Set the `UNUserNotificationCenter` delegate in `AppDelegate.didFinishLaunching` to handle notifications when the app is in the foreground.

```swift
// AppDelegate.swift
func application(_ application: UIApplication,
                 didFinishLaunchingWithOptions launchOptions: [UIApplication.LaunchOptionsKey: Any]?) -> Bool {
    UNUserNotificationCenter.current().delegate = self
    NotificationManager.shared.registerCategories()
    return true
}

extension AppDelegate: UNUserNotificationCenterDelegate {
    // Called when a notification arrives while app is in foreground
    func userNotificationCenter(_ center: UNUserNotificationCenter,
                                willPresent notification: UNNotification) async
        -> UNNotificationPresentationOptions {
        let userInfo = notification.request.content.userInfo
        Logger.notifications.debug("Foreground notification: \(userInfo)")

        // Show banner even when app is in foreground
        return [.banner, .sound, .badge]
    }

    // Called when user taps notification or selects an action
    func userNotificationCenter(_ center: UNUserNotificationCenter,
                                didReceive response: UNNotificationResponse) async {
        let userInfo = response.notification.request.content.userInfo

        switch response.actionIdentifier {
        case "REPLY":
            handleReply(userInfo: userInfo)
        case "ARCHIVE":
            handleArchive(userInfo: userInfo)
        case "MUTE":
            handleMute(userInfo: userInfo)
        case UNNotificationDefaultActionIdentifier:
            // User tapped the notification itself
            handleNotificationTap(userInfo: userInfo)
        case UNNotificationDismissActionIdentifier:
            // User dismissed (only if .customDismissAction is set)
            Logger.notifications.debug("Notification dismissed")
        default:
            break
        }
    }

    private func handleNotificationTap(userInfo: [AnyHashable: Any]) {
        // Route to the correct screen via coordinator
        guard let deepLink = userInfo["deep_link"] as? String,
              let url = URL(string: deepLink) else { return }

        // Access coordinator through SceneDelegate
        guard let scene = UIApplication.shared.connectedScenes.first as? UIWindowScene,
              let sceneDelegate = scene.delegate as? SceneDelegate else { return }
        sceneDelegate.appCoordinator?.handleDeepLink(url)
    }
}
```

The delegate must be set before the app finishes launching. If set later, you may miss the notification that launched the app.

## Notification Service Extension for Rich Media

Add a Notification Service Extension target to download and attach images, modify content, or add encryption before display.

**Setup:** File > New > Target > Notification Service Extension

```swift
// NotificationService.swift (in extension target)
import UserNotifications

class NotificationService: UNNotificationServiceExtension {
    var contentHandler: ((UNNotificationContent) -> Void)?
    var bestAttemptContent: UNMutableNotificationContent?

    override func didReceive(_ request: UNNotificationRequest,
                             withContentHandler contentHandler: @escaping (UNNotificationContent) -> Void) {
        self.contentHandler = contentHandler
        bestAttemptContent = request.content.mutableCopy() as? UNMutableNotificationContent

        guard let content = bestAttemptContent,
              let imageURLString = content.userInfo["image_url"] as? String,
              let imageURL = URL(string: imageURLString) else {
            contentHandler(request.content)
            return
        }

        // Download and attach image
        Task {
            do {
                let (data, _) = try await URLSession.shared.data(from: imageURL)
                let tempDir = FileManager.default.temporaryDirectory
                let fileURL = tempDir.appendingPathComponent(UUID().uuidString + ".jpg")
                try data.write(to: fileURL)

                let attachment = try UNNotificationAttachment(
                    identifier: "image",
                    url: fileURL,
                    options: [
                        UNNotificationAttachmentOptionsThumbnailClippingRectKey:
                            CGRect(x: 0, y: 0, width: 1, height: 1)
                                .dictionaryRepresentation
                    ]
                )
                content.attachments = [attachment]
                contentHandler(content)
            } catch {
                // Fall back to original content if download fails
                contentHandler(request.content)
            }
        }
    }

    override func serviceExtensionTimeWillExpire() {
        // Called just before the extension is terminated (30 second limit)
        if let content = bestAttemptContent {
            contentHandler?(content)
        }
    }
}
```

The extension has a hard 30-second time limit. If `serviceExtensionTimeWillExpire` fires, deliver whatever you have.

Server payload for rich notifications must include `"mutable-content": 1`:

```json
{
    "aps": {
        "alert": { "title": "New Photo", "body": "You received a photo" },
        "mutable-content": 1,
        "category": "MESSAGE"
    },
    "image_url": "https://example.com/photo.jpg",
    "deep_link": "myapp://messages/123"
}
```

## Badge Management

Reset the badge count when the user opens the app or views notifications.

```swift
// SceneDelegate.swift
func sceneDidBecomeActive(_ scene: UIScene) {
    // Clear badge when app becomes active
    UNUserNotificationCenter.current().setBadgeCount(0) { error in
        if let error {
            Logger.notifications.error("Badge reset failed: \(error)")
        }
    }
}
```

## Rules

- DO set `UNUserNotificationCenter.delegate` in `didFinishLaunchingWithOptions` before the app finishes launching
- DO register notification categories at app launch, before any notifications arrive
- DO request permission at a contextually appropriate moment, not on first launch
- DO handle both `UNNotificationDefaultActionIdentifier` (tap) and custom action identifiers
- DO use `"mutable-content": 1` in APNs payload when using a Notification Service Extension
- DO handle `serviceExtensionTimeWillExpire` -- deliver the best content you have within the 30s limit
- DO convert device tokens to hex strings before sending to your backend
- DO clear badge count in `sceneDidBecomeActive` to keep the badge accurate
- DON'T assume push registration succeeds -- it fails on simulators and when airplane mode is on
- DON'T request notification permission on app launch without context -- users deny permissions they do not understand
- DON'T forget to add the Notification Service Extension target to your app group if it needs shared data
- DON'T put heavy processing in the notification service extension -- you have 30 seconds maximum
- DON'T use `application.applicationIconBadgeNumber` -- it is deprecated; use `UNUserNotificationCenter.setBadgeCount(_:)`
- DON'T assume the delegate callback order -- `willPresent` fires for foreground only, `didReceive` fires on user interaction
