---
name: animations
description: When implementing animations in shared KMP code. Use when the user says "animation," "AnimatedVisibility," "transition," "Orbital," or "shared animation."
metadata:
  version: 1.0.0
  platform: kotlin-multiplatform
---

# Animations

All Compose animation APIs work in shared `commonMain` code across Android, iOS, Desktop, and Web. No platform-specific code needed for the vast majority of animations.

## AnimatedVisibility

Controls enter and exit transitions for composables. Handles mounting and unmounting automatically.

```kotlin
@Composable
fun AnimatedCard(visible: Boolean) {
    AnimatedVisibility(
        visible = visible,
        enter = fadeIn(animationSpec = tween(300)) +
                expandVertically(animationSpec = tween(300)),
        exit = fadeOut(animationSpec = tween(200)) +
               shrinkVertically(animationSpec = tween(200))
    ) {
        Card(
            modifier = Modifier.fillMaxWidth().padding(16.dp)
        ) {
            Text("Animated content", modifier = Modifier.padding(16.dp))
        }
    }
}
```

## animate*AsState

Animates a single value when the target changes. Available for Dp, Color, Float, Int, Offset, Size, and more.

```kotlin
@Composable
fun AnimatedButton(isExpanded: Boolean) {
    val width by animateDpAsState(
        targetValue = if (isExpanded) 200.dp else 100.dp,
        animationSpec = spring(dampingRatio = Spring.DampingRatioMediumBouncy)
    )
    val backgroundColor by animateColorAsState(
        targetValue = if (isExpanded) MaterialTheme.colorScheme.primary
                      else MaterialTheme.colorScheme.secondary,
        animationSpec = tween(durationMillis = 500)
    )

    Box(
        modifier = Modifier
            .width(width)
            .height(48.dp)
            .background(backgroundColor, RoundedCornerShape(24.dp))
    )
}
```

## Transition API (Multi-Property Animations)

When multiple properties need to animate together based on the same state change:

```kotlin
enum class CardState { Collapsed, Expanded }

@Composable
fun ExpandableCard(state: CardState) {
    val transition = updateTransition(targetState = state, label = "card")

    val height by transition.animateDp(
        transitionSpec = { spring(stiffness = Spring.StiffnessLow) },
        label = "height"
    ) { if (it == CardState.Expanded) 200.dp else 80.dp }

    val cornerRadius by transition.animateDp(
        transitionSpec = { tween(300) },
        label = "corner"
    ) { if (it == CardState.Expanded) 8.dp else 16.dp }

    val alpha by transition.animateFloat(
        transitionSpec = { tween(300) },
        label = "alpha"
    ) { if (it == CardState.Expanded) 1f else 0.7f }

    Card(
        modifier = Modifier
            .fillMaxWidth()
            .height(height)
            .alpha(alpha),
        shape = RoundedCornerShape(cornerRadius)
    ) {
        // Content
    }
}
```

## AnimatedContent (Content Transitions)

Animates between different content based on a state value:

```kotlin
@Composable
fun CounterDisplay(count: Int) {
    AnimatedContent(
        targetState = count,
        transitionSpec = {
            if (targetState > initialState) {
                slideInVertically { -it } + fadeIn() togetherWith
                slideOutVertically { it } + fadeOut()
            } else {
                slideInVertically { it } + fadeIn() togetherWith
                slideOutVertically { -it } + fadeOut()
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

## Infinite Animations

For looping effects like pulsing indicators or loading states:

```kotlin
@Composable
fun PulsingIndicator() {
    val infiniteTransition = rememberInfiniteTransition(label = "pulse")

    val scale by infiniteTransition.animateFloat(
        initialValue = 1f,
        targetValue = 1.2f,
        animationSpec = infiniteRepeatable(
            animation = tween(1000, easing = FastOutSlowInEasing),
            repeatMode = RepeatMode.Reverse
        ),
        label = "scale"
    )

    val alpha by infiniteTransition.animateFloat(
        initialValue = 0.5f,
        targetValue = 1f,
        animationSpec = infiniteRepeatable(
            animation = tween(1000),
            repeatMode = RepeatMode.Reverse
        ),
        label = "alpha"
    )

    Box(
        modifier = Modifier
            .size(48.dp)
            .graphicsLayer {
                scaleX = scale
                scaleY = scale
                this.alpha = alpha
            }
            .background(MaterialTheme.colorScheme.primary, CircleShape)
    )
}
```

## Animatable (Coroutine-Based, Imperative)

For complex animation sequences driven by coroutines:

```kotlin
@Composable
fun ShakeAnimation() {
    val offsetX = remember { Animatable(0f) }

    LaunchedEffect(Unit) {
        offsetX.animateTo(
            targetValue = 0f,
            animationSpec = keyframes {
                durationMillis = 400
                0f at 0
                -10f at 50
                10f at 100
                -10f at 150
                10f at 200
                -5f at 250
                5f at 300
                0f at 400
            }
        )
    }

    Box(modifier = Modifier.offset(x = offsetX.value.dp)) {
        // Content to shake
    }
}
```

## Orbital Library (Shared Element Transitions)

For shared element transitions between composables:

```kotlin
// Dependencies
commonMain.dependencies {
    implementation("com.github.skydoves:orbital:0.4.0")
}

// Usage
@Composable
fun SharedElementExample() {
    Orbital {
        AnimatedContent(targetState = isExpanded) { expanded ->
            if (expanded) {
                ExpandedView(
                    modifier = Modifier.animateBounds(
                        sizeAnimationSpec = spring(stiffness = Spring.StiffnessLow)
                    )
                )
            } else {
                CollapsedView(
                    modifier = Modifier.animateBounds(
                        sizeAnimationSpec = spring(stiffness = Spring.StiffnessLow)
                    )
                )
            }
        }
    }
}
```

## Expect/Actual for Platform-Specific Effects

Only needed for truly platform-specific effects like haptics or platform transitions:

```kotlin
// commonMain
@Composable
expect fun PlatformTransitionEffect(
    content: @Composable () -> Unit
)

// androidMain -- e.g., predictive back animation
@Composable
actual fun PlatformTransitionEffect(
    content: @Composable () -> Unit
) {
    content()
}

// iosMain -- e.g., UIKit-based transition
@Composable
actual fun PlatformTransitionEffect(
    content: @Composable () -> Unit
) {
    content()
}
```

## Animation Specs Reference

| Spec | Use Case |
|------|----------|
| `tween()` | Duration-based with easing curve |
| `spring()` | Physics-based, natural feel |
| `keyframes {}` | Multi-step custom timing |
| `snap()` | Instant, no animation |
| `infiniteRepeatable()` | Looping animations |
| `repeatable()` | Fixed repeat count |

## Rules

- Use shared Compose animations for 95% of cases. They work identically across all platforms with no platform-specific code.
- Prefer `spring()` over `tween()` as the default animation spec for interactive elements. Springs feel more natural and do not need a fixed duration.
- Always label animations with the `label` parameter. This helps with debugging and Compose tooling inspection.
- Use `graphicsLayer` for scale, alpha, and rotation transforms. These modify the render layer directly and do not trigger recomposition.
- Prefer `AnimatedVisibility` over manually animating alpha to 0. `AnimatedVisibility` properly removes the composable from the tree when hidden.
- Use expect/actual for animations only when dealing with platform-specific effects like haptic feedback or system-level transitions. Shared Compose animations cover everything else.
- For shared element transitions, use the Orbital library. It provides `animateBounds` which coordinates size and position changes across composables.
- Keep animation durations consistent across the app. Define them as constants in a shared object alongside your design tokens.
