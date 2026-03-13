---
name: animations
description: When implementing animations, transitions, or motion. Use when the user says "animation," "AnimatedVisibility," "AnimatedContent," "transition," "spring," "MotionLayout," or "animate."
metadata:
  version: 1.0.0
  platform: jetpack-compose
---

# Animations

Compose animation APIs, from simple value animations to coordinated transitions and gesture-driven motion.

## animate*AsState -- Single Value Animation

Animates a single value whenever its target changes. The simplest animation API:

```kotlin
@Composable
fun ExpandableCard(isExpanded: Boolean) {
    val height by animateDpAsState(
        targetValue = if (isExpanded) 200.dp else 80.dp,
        animationSpec = spring(
            dampingRatio = Spring.DampingRatioMediumBouncy,
            stiffness = Spring.StiffnessLow
        ),
        label = "card height"
    )

    val alpha by animateFloatAsState(
        targetValue = if (isExpanded) 1f else 0f,
        animationSpec = tween(durationMillis = 300),
        label = "content alpha"
    )

    Card(modifier = Modifier.height(height)) {
        Text("Details", modifier = Modifier.alpha(alpha))
    }
}
```

Available variants: `animateDpAsState`, `animateFloatAsState`, `animateColorAsState`, `animateIntAsState`, `animateOffsetAsState`, `animateSizeAsState`.

## AnimatedVisibility -- Show and Hide

Animate composables entering and leaving the composition:

```kotlin
@Composable
fun NotificationBanner(visible: Boolean, message: String) {
    AnimatedVisibility(
        visible = visible,
        enter = slideInVertically(initialOffsetY = { -it }) + fadeIn(),
        exit = slideOutVertically(targetOffsetY = { -it }) + fadeOut()
    ) {
        Surface(
            color = MaterialTheme.colorScheme.primaryContainer,
            modifier = Modifier.fillMaxWidth()
        ) {
            Text(
                text = message,
                modifier = Modifier.padding(16.dp)
            )
        }
    }
}
```

Enter transitions: `fadeIn`, `slideInVertically`, `slideInHorizontally`, `expandIn`, `expandVertically`, `expandHorizontally`, `scaleIn`.

Exit transitions: `fadeOut`, `slideOutVertically`, `slideOutHorizontally`, `shrinkOut`, `shrinkVertically`, `shrinkHorizontally`, `scaleOut`.

Combine with `+` operator: `fadeIn() + slideInVertically()`.

## AnimatedContent -- Content Switching

Animate between different composable content based on a state value:

```kotlin
@Composable
fun CounterDisplay(count: Int) {
    AnimatedContent(
        targetState = count,
        transitionSpec = {
            if (targetState > initialState) {
                slideInVertically { it } + fadeIn() togetherWith
                    slideOutVertically { -it } + fadeOut()
            } else {
                slideInVertically { -it } + fadeIn() togetherWith
                    slideOutVertically { it } + fadeOut()
            }.using(SizeTransform(clip = false))
        },
        label = "counter"
    ) { targetCount ->
        Text(
            text = "$targetCount",
            style = MaterialTheme.typography.displayLarge
        )
    }
}
```

The `transitionSpec` lambda receives `initialState` and `targetState` so you can customize direction.

## Crossfade

Simple content switch with a crossfade. Good for tab content or screen states:

```kotlin
@Composable
fun ContentSwitcher(currentTab: Tab) {
    Crossfade(
        targetState = currentTab,
        animationSpec = tween(300),
        label = "tab crossfade"
    ) { tab ->
        when (tab) {
            Tab.HOME -> HomeContent()
            Tab.SEARCH -> SearchContent()
            Tab.PROFILE -> ProfileContent()
        }
    }
}
```

## updateTransition -- Coordinated Animations

Animate multiple values together based on a single state change:

```kotlin
@Composable
fun SelectableItem(selected: Boolean) {
    val transition = updateTransition(targetState = selected, label = "selection")

    val backgroundColor by transition.animateColor(label = "bg color") { isSelected ->
        if (isSelected) MaterialTheme.colorScheme.primaryContainer
        else MaterialTheme.colorScheme.surface
    }

    val borderWidth by transition.animateDp(label = "border") { isSelected ->
        if (isSelected) 2.dp else 0.dp
    }

    val elevation by transition.animateDp(label = "elevation") { isSelected ->
        if (isSelected) 8.dp else 1.dp
    }

    Card(
        colors = CardDefaults.cardColors(containerColor = backgroundColor),
        border = BorderStroke(borderWidth, MaterialTheme.colorScheme.primary),
        elevation = CardDefaults.cardElevation(defaultElevation = elevation)
    ) {
        Text("Item", modifier = Modifier.padding(16.dp))
    }
}
```

All values animate in sync. Compose ensures they start and end together.

## InfiniteTransition -- Looping Animations

For animations that repeat indefinitely (loading indicators, pulsing effects):

```kotlin
@Composable
fun PulsingDot() {
    val infiniteTransition = rememberInfiniteTransition(label = "pulse")

    val alpha by infiniteTransition.animateFloat(
        initialValue = 0.3f,
        targetValue = 1f,
        animationSpec = infiniteRepeatable(
            animation = tween(durationMillis = 800),
            repeatMode = RepeatMode.Reverse
        ),
        label = "alpha"
    )

    val scale by infiniteTransition.animateFloat(
        initialValue = 0.8f,
        targetValue = 1.2f,
        animationSpec = infiniteRepeatable(
            animation = tween(durationMillis = 800, easing = EaseInOut),
            repeatMode = RepeatMode.Reverse
        ),
        label = "scale"
    )

    Box(
        modifier = Modifier
            .size(16.dp)
            .graphicsLayer(alpha = alpha, scaleX = scale, scaleY = scale)
            .background(MaterialTheme.colorScheme.primary, CircleShape)
    )
}
```

## Animation Specs

| Spec | When to use |
|------|------------|
| `spring()` | Natural, physics-based motion. Default for most animations. |
| `tween()` | Fixed duration with easing. Good for fades and simple moves. |
| `snap()` | Instant change. Use for final state or zero-duration. |
| `keyframes {}` | Multi-step animation with specific values at specific times. |

Spring parameters:

```kotlin
spring(
    dampingRatio = Spring.DampingRatioMediumBouncy,  // 0f = no damping, 1f = no bounce
    stiffness = Spring.StiffnessLow                   // lower = slower
)
```

Keyframes example:

```kotlin
keyframes {
    durationMillis = 500
    0f at 0 using LinearEasing
    0.4f at 150
    0.8f at 300 using FastOutSlowInEasing
    1f at 500
}
```

## Modifier.animateContentSize

Automatically animate size changes when content inside a composable changes:

```kotlin
@Composable
fun ExpandableText(text: String) {
    var expanded by remember { mutableStateOf(false) }

    Text(
        text = text,
        maxLines = if (expanded) Int.MAX_VALUE else 3,
        overflow = TextOverflow.Ellipsis,
        modifier = Modifier
            .animateContentSize(animationSpec = spring())
            .clickable { expanded = !expanded }
    )
}
```

## graphicsLayer for GPU-Backed Transforms

Use `Modifier.graphicsLayer` for transforms that run on the GPU without triggering relayout:

```kotlin
Modifier.graphicsLayer {
    translationX = offsetX
    translationY = offsetY
    rotationZ = rotation
    scaleX = scale
    scaleY = scale
    alpha = alphaValue
    shadowElevation = 8f
    shape = RoundedCornerShape(16.dp)
    clip = true
}
```

`graphicsLayer` only affects rendering, not measurement or layout. This makes it the most performant way to animate visual transforms.

## MotionLayout Overview

For complex choreographed animations between two layout states, use `MotionLayout` from the ConstraintLayout Compose library:

```kotlin
// Add dependency: androidx.constraintlayout:constraintlayout-compose
@OptIn(ExperimentalMotionApi::class)
@Composable
fun CollapsibleHeader(progress: Float) {
    MotionLayout(
        motionScene = MotionScene(/* JSON or DSL definition */),
        progress = progress,
        modifier = Modifier.fillMaxWidth()
    ) {
        // Children reference layoutId assigned in the motion scene
        Image(
            painter = painterResource(R.drawable.avatar),
            contentDescription = null,
            modifier = Modifier.layoutId("avatar")
        )
        Text(
            text = "Title",
            modifier = Modifier.layoutId("title")
        )
    }
}
```

MotionLayout is best for toolbar collapse/expand patterns and complex multi-element choreography. For simpler cases, prefer `updateTransition` or individual `animate*AsState` calls.

## Rules

- Always provide a `label` parameter to animation APIs -- it shows up in the Animation Preview inspector and helps with debugging
- Prefer `spring()` over `tween()` for interactive UI elements -- springs feel more natural and do not need a fixed duration
- Use `graphicsLayer` for transform and opacity animations -- it avoids relayout and runs on the GPU
- Use `AnimatedVisibility` for show/hide, `AnimatedContent` for content switching, `Crossfade` for simple crossfades
- Use `updateTransition` when multiple values must animate together in response to the same state change
- Do not use `InfiniteTransition` for anything the user is waiting on -- it is for ambient background motion only
- Use `Modifier.animateContentSize()` instead of manually animating height/width for content-driven size changes
- Keep animation durations under 400ms for interactive elements -- anything longer feels sluggish
