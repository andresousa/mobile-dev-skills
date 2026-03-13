---
name: android-views-animations
description: |
  Animations with MotionLayout and MotionScene, ViewPropertyAnimator, ObjectAnimator/AnimatorSet,
  shared element transitions with MaterialContainerTransform, Material Motion patterns,
  RecyclerView item animations, and Lottie for Android Views apps.
  Trigger: animation, MotionLayout, transition, shared element, ObjectAnimator, animate,
  motion scene, item animator, lottie, ViewPropertyAnimator, FadeThrough, SharedAxis
metadata:
  version: 1.0.0
  platform: android-views
  category: animations
---

# Animations -- MotionLayout, Transitions, Property Animators

## Dependencies

```kotlin
dependencies {
    implementation("androidx.constraintlayout:constraintlayout:2.2.0")
    implementation("androidx.transition:transition-ktx:1.5.1")
    implementation("com.airbnb.android:lottie:6.4.0") // Optional: Lottie
}
```

## MotionLayout

### Layout with MotionLayout root

```xml
<!-- res/layout/fragment_collapsing_header.xml -->
<androidx.constraintlayout.motion.widget.MotionLayout
    xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:app="http://schemas.android.com/apk/res-auto"
    android:id="@+id/motionLayout"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    app:layoutDescription="@xml/scene_collapsing_header">

    <ImageView
        android:id="@+id/headerImage"
        android:layout_width="match_parent"
        android:layout_height="250dp"
        android:scaleType="centerCrop" />

    <TextView
        android:id="@+id/titleText"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:textAppearance="?attr/textAppearanceHeadlineMedium" />

    <androidx.recyclerview.widget.RecyclerView
        android:id="@+id/recyclerView"
        android:layout_width="match_parent"
        android:layout_height="0dp" />

</androidx.constraintlayout.motion.widget.MotionLayout>
```

### MotionScene

```xml
<!-- res/xml/scene_collapsing_header.xml -->
<MotionScene xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:app="http://schemas.android.com/apk/res-auto">

    <Transition
        app:constraintSetStart="@id/expanded"
        app:constraintSetEnd="@id/collapsed"
        app:duration="300">

        <OnSwipe
            app:dragDirection="dragUp"
            app:touchAnchorId="@id/recyclerView"
            app:touchAnchorSide="top" />

        <KeyFrameSet>
            <KeyAttribute
                app:motionTarget="@id/headerImage"
                app:framePosition="50"
                android:alpha="0.5" />
        </KeyFrameSet>
    </Transition>

    <ConstraintSet android:id="@+id/expanded">
        <Constraint android:id="@id/headerImage"
            android:layout_width="match_parent"
            android:layout_height="250dp"
            app:layout_constraintTop_toTopOf="parent" />

        <Constraint android:id="@id/titleText"
            android:layout_width="wrap_content"
            android:layout_height="wrap_content"
            android:layout_marginStart="16dp"
            android:layout_marginBottom="16dp"
            app:layout_constraintStart_toStartOf="parent"
            app:layout_constraintBottom_toBottomOf="@id/headerImage"
            android:textSize="28sp" />

        <Constraint android:id="@id/recyclerView"
            android:layout_width="match_parent"
            android:layout_height="0dp"
            app:layout_constraintTop_toBottomOf="@id/headerImage"
            app:layout_constraintBottom_toBottomOf="parent" />
    </ConstraintSet>

    <ConstraintSet android:id="@+id/collapsed">
        <Constraint android:id="@id/headerImage"
            android:layout_width="match_parent"
            android:layout_height="56dp"
            app:layout_constraintTop_toTopOf="parent"
            android:alpha="0" />

        <Constraint android:id="@id/titleText"
            android:layout_width="wrap_content"
            android:layout_height="wrap_content"
            android:layout_marginStart="72dp"
            app:layout_constraintStart_toStartOf="parent"
            app:layout_constraintTop_toTopOf="parent"
            app:layout_constraintBottom_toBottomOf="@id/headerImage"
            android:textSize="20sp" />

        <Constraint android:id="@id/recyclerView"
            android:layout_width="match_parent"
            android:layout_height="0dp"
            app:layout_constraintTop_toBottomOf="@id/headerImage"
            app:layout_constraintBottom_toBottomOf="parent" />
    </ConstraintSet>
</MotionScene>
```

### Controlling MotionLayout from code

```kotlin
binding.motionLayout.setTransitionListener(object : MotionLayout.TransitionListener {
    override fun onTransitionStarted(layout: MotionLayout, startId: Int, endId: Int) {}
    override fun onTransitionChange(layout: MotionLayout, startId: Int, endId: Int, progress: Float) {
        binding.toolbar.alpha = progress
    }
    override fun onTransitionCompleted(layout: MotionLayout, currentId: Int) {
        if (currentId == R.id.collapsed) {
            binding.toolbar.title = viewModel.title
        }
    }
    override fun onTransitionTrigger(layout: MotionLayout, triggerId: Int, positive: Boolean, progress: Float) {}
})
```

## ViewPropertyAnimator (Simple Animations)

```kotlin
// Fade in
binding.card.alpha = 0f
binding.card.animate()
    .alpha(1f)
    .setDuration(300)
    .setInterpolator(FastOutSlowInInterpolator())
    .start()

// Slide up + fade in
binding.bottomSheet.translationY = 200f
binding.bottomSheet.alpha = 0f
binding.bottomSheet.animate()
    .translationY(0f)
    .alpha(1f)
    .setDuration(400)
    .setStartDelay(100)
    .setInterpolator(DecelerateInterpolator())
    .withEndAction {
        // Animation complete callback
    }
    .start()

// Scale pulse effect
fun View.pulse() {
    animate()
        .scaleX(1.1f).scaleY(1.1f)
        .setDuration(150)
        .withEndAction {
            animate().scaleX(1f).scaleY(1f).setDuration(150).start()
        }
        .start()
}
```

## ObjectAnimator and AnimatorSet

```kotlin
// Rotate animation
val rotateAnimator = ObjectAnimator.ofFloat(binding.icon, View.ROTATION, 0f, 360f).apply {
    duration = 600
    interpolator = AccelerateDecelerateInterpolator()
}

// Color animation
val colorAnimator = ValueAnimator.ofArgb(
    ContextCompat.getColor(requireContext(), R.color.md_theme_light_primary),
    ContextCompat.getColor(requireContext(), R.color.md_theme_light_error)
).apply {
    duration = 500
    addUpdateListener { animator ->
        binding.statusDot.setColorFilter(animator.animatedValue as Int)
    }
}

// Chain animations with AnimatorSet
AnimatorSet().apply {
    playSequentially(rotateAnimator, colorAnimator)
    start()
}
```

## Shared Element Transitions (Fragment Navigation)

```kotlin
// Source Fragment -- set transition name on the view
class ListFragment : BaseFragment<FragmentListBinding>(FragmentListBinding::inflate) {

    private fun onItemClicked(item: Item, imageView: ImageView) {
        imageView.transitionName = "item_image_${item.id}"

        val extras = FragmentNavigatorExtras(
            imageView to "shared_image_${item.id}"
        )
        val action = ListFragmentDirections.actionListToDetail(item.id)
        findNavController().navigate(action, extras)
    }
}

// Destination Fragment
class DetailFragment : BaseFragment<FragmentDetailBinding>(FragmentDetailBinding::inflate) {

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        sharedElementEnterTransition = MaterialContainerTransform().apply {
            drawingViewId = R.id.nav_host_fragment
            duration = 400
            scrimColor = Color.TRANSPARENT
            setAllContainerColors(
                MaterialColors.getColor(requireContext(), com.google.android.material.R.attr.colorSurface, Color.WHITE)
            )
        }
    }

    override fun onViewCreated(view: View, savedInstanceState: Bundle?) {
        super.onViewCreated(view, savedInstanceState)
        binding.detailImage.transitionName = "shared_image_${args.itemId}"
    }
}
```

## Material Motion Patterns

```kotlin
// Fade through (for unrelated screens)
class HomeFragment : Fragment() {
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        exitTransition = MaterialFadeThrough()
        reenterTransition = MaterialFadeThrough()
    }
}

// Shared axis (for related screens in a sequence)
class SettingsFragment : Fragment() {
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        enterTransition = MaterialSharedAxis(MaterialSharedAxis.X, /* forward= */ true)
        returnTransition = MaterialSharedAxis(MaterialSharedAxis.X, /* forward= */ false)
    }
}

// Elevation scale (for dialogs/menus overlaying content)
class ExpandableCardFragment : Fragment() {
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        enterTransition = MaterialElevationScale(/* growing= */ true)
        exitTransition = MaterialElevationScale(/* growing= */ false)
    }
}
```

## RecyclerView Item Animations

### Staggered item entry using LayoutAnimation

```xml
<!-- res/anim/layout_slide_from_bottom.xml -->
<layoutAnimation xmlns:android="http://schemas.android.com/apk/res/android"
    android:animation="@anim/item_slide_up"
    android:delay="15%"
    android:animationOrder="normal" />

<!-- res/anim/item_slide_up.xml -->
<set xmlns:android="http://schemas.android.com/apk/res/android"
    android:interpolator="@android:anim/decelerate_interpolator">
    <translate
        android:fromYDelta="20%p"
        android:toYDelta="0"
        android:duration="300" />
    <alpha
        android:fromAlpha="0"
        android:toAlpha="1"
        android:duration="300" />
</set>
```

```kotlin
// Apply staggered animation when list loads
binding.recyclerView.layoutAnimation =
    AnimationUtils.loadLayoutAnimation(requireContext(), R.anim.layout_slide_from_bottom)
binding.recyclerView.scheduleLayoutAnimation()
```

## Lottie Animations

```xml
<com.airbnb.lottie.LottieAnimationView
    android:id="@+id/loadingAnimation"
    android:layout_width="200dp"
    android:layout_height="200dp"
    app:lottie_rawRes="@raw/loading_spinner"
    app:lottie_autoPlay="true"
    app:lottie_loop="true"
    app:lottie_speed="1.5" />
```

```kotlin
// Control programmatically
binding.loadingAnimation.apply {
    setAnimation(R.raw.success_checkmark)
    repeatCount = 0
    playAnimation()
    addAnimatorListener(object : AnimatorListenerAdapter() {
        override fun onAnimationEnd(animation: Animator) {
            isVisible = false
        }
    })
}
```

## Rules

- DO use `MotionLayout` for complex coordinated animations instead of chaining multiple animators.
- DO use `MaterialContainerTransform` for shared element transitions -- it handles shape, color, and elevation morphing.
- DO use Material Motion patterns (`FadeThrough`, `SharedAxis`, `ElevationScale`) for navigation transitions.
- DO set `android:transitionName` on Views before navigating -- shared elements require matching names.
- DO use `FastOutSlowInInterpolator` (material standard) as the default interpolator.
- DO cancel animations in `onDestroyView()` to prevent leaks and crashes.
- DON'T animate `layout_width` or `layout_height` directly -- it triggers expensive layout passes. Animate `scaleX`/`scaleY` or use `ConstraintSet` transitions instead.
- DON'T use `android:animateLayoutChanges="true"` on complex layouts -- it causes unpredictable behavior. Use `TransitionManager` explicitly.
- DON'T set animation durations over 500ms for UI transitions -- they feel sluggish.
- DON'T use `LayoutAnimation` on RecyclerViews that update frequently -- it replays the entire animation on every data change.
- DON'T forget to call `postponeEnterTransition()` and `startPostponedEnterTransition()` when shared elements load images asynchronously (e.g., with Glide/Coil).
