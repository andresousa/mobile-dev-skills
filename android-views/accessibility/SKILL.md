---
name: Accessibility
description: >
  Use when implementing TalkBack support, content descriptions, dynamic type, focus management,
  live regions, or accessibility testing in Android Views apps. Triggers: accessibility,
  talkback, content description, a11y, screen reader, focus, live region, touch target,
  dynamic font size, high contrast, accessibility audit.
metadata:
  version: "1.0"
  platform: android-views
  category: accessibility
---

# Accessibility — Android Views

## Content Descriptions

```xml
<!-- Static description -->
<ImageView
    android:contentDescription="@string/profile_photo_description"
    android:importantForAccessibility="yes" />

<!-- Decorative image — hide from TalkBack -->
<ImageView
    android:contentDescription="@null"
    android:importantForAccessibility="no" />

<!-- Button with icon + no visible text -->
<ImageButton
    android:src="@drawable/ic_delete"
    android:contentDescription="@string/delete_item" />
```

```kotlin
// Dynamic content descriptions
binding.statusIcon.contentDescription = when (status) {
    Status.ACTIVE -> getString(R.string.status_active)
    Status.INACTIVE -> getString(R.string.status_inactive)
    Status.PENDING -> getString(R.string.status_pending)
}
```

## Touch Target Sizing (48dp minimum)

```xml
<!-- Small icon — extend touch target with padding -->
<ImageButton
    android:layout_width="24dp"
    android:layout_height="24dp"
    android:padding="12dp"
    android:minWidth="48dp"
    android:minHeight="48dp" />

<!-- Or use TouchDelegate for non-button views -->
```

```kotlin
fun View.expandTouchArea(extraDp: Int) {
    val parent = parent as? View ?: return
    parent.post {
        val extra = (extraDp * resources.displayMetrics.density).toInt()
        val rect = Rect()
        getHitRect(rect)
        rect.inset(-extra, -extra)
        parent.touchDelegate = TouchDelegate(rect, this)
    }
}
```

## Live Regions — Dynamic Content Announcements

```xml
<!-- Automatically announces changes to TalkBack -->
<TextView
    android:id="@+id/statusText"
    android:accessibilityLiveRegion="polite" />  <!-- or "assertive" for urgent -->
```

```kotlin
// Programmatic announcement
ViewCompat.announceForAccessibility(binding.statusText, "Download complete")

// Or via AccessibilityManager
val am = getSystemService(Context.ACCESSIBILITY_SERVICE) as AccessibilityManager
if (am.isEnabled) {
    val event = AccessibilityEvent.obtain(AccessibilityEvent.TYPE_ANNOUNCEMENT)
    event.text.add("5 new messages")
    am.sendAccessibilityEvent(event)
}
```

## Custom Accessibility Actions for RecyclerView

```kotlin
class UserViewHolder(private val binding: ItemUserBinding) : RecyclerView.ViewHolder(binding.root) {

    fun bind(user: User, onDelete: (User) -> Unit, onShare: (User) -> Unit) {
        binding.nameText.text = user.name

        // Custom swipe action accessible via TalkBack menu
        ViewCompat.addAccessibilityAction(
            itemView,
            itemView.context.getString(R.string.action_delete)
        ) { _, _ ->
            onDelete(user)
            true
        }

        ViewCompat.addAccessibilityAction(
            itemView,
            itemView.context.getString(R.string.action_share)
        ) { _, _ ->
            onShare(user)
            true
        }
    }
}
```

## Grouping Elements

```kotlin
// Group related views so TalkBack reads them together
binding.userCard.apply {
    importantForAccessibility = View.IMPORTANT_FOR_ACCESSIBILITY_YES
    contentDescription = "${binding.nameText.text}, ${binding.roleText.text}"

    // Children don't need individual descriptions
    binding.nameText.importantForAccessibility = View.IMPORTANT_FOR_ACCESSIBILITY_NO
    binding.roleText.importantForAccessibility = View.IMPORTANT_FOR_ACCESSIBILITY_NO
}
```

## Heading Structure

```kotlin
// Mark section headers for TalkBack navigation
ViewCompat.setAccessibilityHeading(binding.sectionTitle, true)
```

## Focus Management

```kotlin
// Move focus after async content loads
binding.contentContainer.post {
    ViewCompat.performAccessibilityAction(
        binding.firstContentView,
        ViewCompat.ACTION_ACCESSIBILITY_FOCUS,
        null
    )
}

// Request focus after navigation
binding.mainContent.sendAccessibilityEvent(AccessibilityEvent.TYPE_VIEW_FOCUSED)
```

## State Descriptions

```kotlin
// Describe current toggle state beyond just checked/unchecked
ViewCompat.setStateDescription(
    binding.favoriteButton,
    if (isFavorited) "Favorited" else "Not favorited"
)
```

## Dynamic Type Support

```xml
<!-- Use sp for text sizes — respects user font scaling -->
<TextView
    android:textSize="16sp"
    android:maxLines="3"
    android:ellipsize="end" />

<!-- Avoid fixed heights that clip scaled text -->
<LinearLayout
    android:layout_height="wrap_content"   <!-- NOT a fixed dp value -->
    android:minHeight="48dp" />
```

```kotlin
// Adjust layout at large font sizes
fun isLargeFontSize(): Boolean {
    val config = resources.configuration
    return config.fontScale >= 1.3f
}

override fun onConfigurationChanged(newConfig: Configuration) {
    super.onConfigurationChanged(newConfig)
    if (newConfig.fontScale >= 1.3f) {
        // Switch to vertical layout
        (binding.controlsLayout as LinearLayout).orientation = LinearLayout.VERTICAL
    }
}
```

## AccessibilityDelegate for Custom Views

```kotlin
class RatingView @JvmOverloads constructor(
    context: Context,
    attrs: AttributeSet? = null,
) : View(context, attrs) {

    var rating = 0
        set(value) {
            field = value
            contentDescription = context.getString(R.string.rating_of, value, 5)
            invalidate()
        }

    init {
        ViewCompat.setAccessibilityDelegate(this, object : AccessibilityDelegateCompat() {
            override fun onInitializeAccessibilityNodeInfo(
                host: View,
                info: AccessibilityNodeInfoCompat,
            ) {
                super.onInitializeAccessibilityNodeInfo(host, info)
                info.className = "android.widget.SeekBar"
                info.isScrollable = true

                info.addAction(
                    AccessibilityNodeInfoCompat.AccessibilityActionCompat(
                        AccessibilityNodeInfoCompat.ACTION_SCROLL_FORWARD,
                        context.getString(R.string.increase_rating)
                    )
                )
            }

            override fun performAccessibilityAction(
                host: View,
                action: Int,
                args: Bundle?,
            ): Boolean {
                if (action == AccessibilityNodeInfoCompat.ACTION_SCROLL_FORWARD) {
                    rating = (rating + 1).coerceAtMost(5)
                    return true
                }
                return super.performAccessibilityAction(host, action, args)
            }
        })
    }
}
```

## Espresso Accessibility Checks

```kotlin
@Before
fun enableAccessibilityChecks() {
    AccessibilityChecks.enable().setRunChecksFromRootView(true)
}

// Checks run automatically on every Espresso action
@Test
fun homeScreenPassesAccessibilityCheck() {
    onView(withId(R.id.homeRoot)).check(matches(isDisplayed()))
    // Accessibility checks run implicitly on every interaction
}
```

## Rules

- **DO** use `sp` for all text sizes — `dp` ignores user font scale preference
- **DO** provide `contentDescription` for all `ImageView` and `ImageButton` elements
- **DO** set `importantForAccessibility="no"` for decorative images
- **DO** ensure all interactive targets are at least 48×48dp
- **DO** add custom accessibility actions for swipe/long-press gestures
- **DO** test with TalkBack enabled on a real device — emulator behavior differs
- **DON'T** use fixed heights on containers — text may wrap at large font sizes
- **DON'T** convey information through color alone — use icons or text labels too
- **DON'T** suppress accessibility events with `importantForAccessibility="no"` on interactive views
