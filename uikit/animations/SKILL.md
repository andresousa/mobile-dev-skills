---
name: animations
description: When adding animations to UIKit views, creating interruptible or interactive transitions, shimmer loading effects, or custom ViewController transitions. Use when the user says "animation," "UIView.animate," "spring," "UIViewPropertyAnimator," "transition," "CABasicAnimation," "shimmer," "keyframe," "interactive," or "scrubbing."
metadata:
  version: 1.0.0
  platform: uikit
  category: animations
---

# Animations

UIView animations, property animators, custom transitions, and Core Animation for UIKit.

## UIView.animate (Simple Animations)

### Basic Fade and Transform

```swift
// Fade in
UIView.animate(withDuration: 0.3) {
    self.cardView.alpha = 1.0
    self.cardView.transform = .identity
}

// Fade in with completion
UIView.animate(withDuration: 0.3, animations: {
    self.cardView.alpha = 1.0
}) { finished in
    guard finished else { return }
    self.loadContent()
}
```

### Spring Animation

```swift
UIView.animate(
    withDuration: 0.5,
    delay: 0,
    usingSpringWithDamping: 0.7,        // 0 = bouncy, 1 = no bounce
    initialSpringVelocity: 0.5,
    options: []
) {
    self.cardView.transform = .identity
}
```

### Animate Auto Layout Changes

```swift
// Update constraint constant, then animate layoutIfNeeded
self.topConstraint.constant = 100
UIView.animate(withDuration: 0.3) {
    self.view.layoutIfNeeded()
}
```

### Keyframe Animations

```swift
UIView.animateKeyframes(withDuration: 1.0, delay: 0, options: []) {
    // Phase 1: scale up (0% to 30%)
    UIView.addKeyframe(withRelativeStartTime: 0, relativeDuration: 0.3) {
        self.iconView.transform = CGAffineTransform(scaleX: 1.3, y: 1.3)
    }
    // Phase 2: rotate (30% to 60%)
    UIView.addKeyframe(withRelativeStartTime: 0.3, relativeDuration: 0.3) {
        self.iconView.transform = self.iconView.transform.rotated(by: .pi)
    }
    // Phase 3: scale back (60% to 100%)
    UIView.addKeyframe(withRelativeStartTime: 0.6, relativeDuration: 0.4) {
        self.iconView.transform = .identity
    }
}
```

## UIViewPropertyAnimator (Interruptible, Interactive)

The modern animation API. Supports pausing, reversing, and interactive scrubbing.

### Basic Usage

```swift
let animator = UIViewPropertyAnimator(duration: 0.5, dampingRatio: 0.8)

animator.addAnimations {
    self.cardView.transform = CGAffineTransform(translationX: 0, y: -200)
    self.cardView.alpha = 0
}

animator.addCompletion { position in
    if position == .end {
        self.cardView.removeFromSuperview()
    }
}

animator.startAnimation()
```

### Pause, Reverse, and Scrub

```swift
// Pause a running animation
animator.pauseAnimation()

// Reverse direction
animator.isReversed = true
animator.continueAnimation(withTimingParameters: nil, durationFactor: 0)

// Interactive scrubbing (e.g., with pan gesture)
animator.fractionComplete = panProgress  // 0.0 to 1.0
```

### Pan Gesture Driven Animation

```swift
private var animator: UIViewPropertyAnimator?

@objc private func handlePan(_ gesture: UIPanGestureRecognizer) {
    let translation = gesture.translation(in: view)
    let progress = translation.y / view.bounds.height

    switch gesture.state {
    case .began:
        animator = UIViewPropertyAnimator(duration: 0.5, dampingRatio: 0.8) {
            self.cardView.transform = CGAffineTransform(translationX: 0, y: self.view.bounds.height)
            self.cardView.alpha = 0
        }
        animator?.pauseAnimation()

    case .changed:
        animator?.fractionComplete = max(0, min(1, progress))

    case .ended:
        let velocity = gesture.velocity(in: view).y
        if progress > 0.4 || velocity > 500 {
            animator?.continueAnimation(withTimingParameters: nil, durationFactor: 0)
        } else {
            animator?.isReversed = true
            animator?.continueAnimation(withTimingParameters: nil, durationFactor: 0)
        }

    default:
        break
    }
}
```

## Custom ViewController Transitions

### Transition Animator

```swift
class SlideTransition: NSObject, UIViewControllerAnimatedTransitioning {
    let isPresenting: Bool

    init(isPresenting: Bool) {
        self.isPresenting = isPresenting
    }

    func transitionDuration(using context: UIViewControllerContextTransitioning?) -> TimeInterval {
        return 0.3
    }

    func animateTransition(using context: UIViewControllerContextTransitioning) {
        guard let toView = context.view(forKey: .to) else { return }
        let container = context.containerView

        if isPresenting {
            toView.transform = CGAffineTransform(translationX: container.bounds.width, y: 0)
            container.addSubview(toView)
        }

        UIView.animate(
            withDuration: transitionDuration(using: context),
            delay: 0,
            options: .curveEaseInOut
        ) {
            toView.transform = .identity
        } completion: { finished in
            context.completeTransition(!context.transitionWasCancelled)
        }
    }
}
```

### Assign to Navigation Controller

```swift
extension MyCoordinator: UINavigationControllerDelegate {
    func navigationController(
        _ navController: UINavigationController,
        animationControllerFor operation: UINavigationController.Operation,
        from fromVC: UIViewController,
        to toVC: UIViewController
    ) -> UIViewControllerAnimatedTransitioning? {
        return SlideTransition(isPresenting: operation == .push)
    }
}
```

## CABasicAnimation (Shimmer / Loading Effect)

```swift
func addShimmerEffect(to view: UIView) {
    let gradientLayer = CAGradientLayer()
    gradientLayer.frame = view.bounds
    gradientLayer.colors = [
        UIColor.systemGray5.cgColor,
        UIColor.systemGray3.cgColor,
        UIColor.systemGray5.cgColor,
    ]
    gradientLayer.startPoint = CGPoint(x: 0, y: 0.5)
    gradientLayer.endPoint = CGPoint(x: 1, y: 0.5)
    gradientLayer.locations = [0, 0.5, 1]
    view.layer.addSublayer(gradientLayer)

    let animation = CABasicAnimation(keyPath: "locations")
    animation.fromValue = [-1.0, -0.5, 0.0]
    animation.toValue = [1.0, 1.5, 2.0]
    animation.repeatCount = .infinity
    animation.duration = 1.5
    gradientLayer.add(animation, forKey: "shimmer")
}

func removeShimmerEffect(from view: UIView) {
    view.layer.sublayers?
        .filter { $0 is CAGradientLayer }
        .forEach { $0.removeFromSuperlayer() }
}
```

## Pulse Animation (e.g., for Buttons)

```swift
func addPulseAnimation(to view: UIView) {
    let pulse = CABasicAnimation(keyPath: "transform.scale")
    pulse.fromValue = 1.0
    pulse.toValue = 1.05
    pulse.duration = 0.8
    pulse.autoreverses = true
    pulse.repeatCount = .infinity
    pulse.timingFunction = CAMediaTimingFunction(name: .easeInEaseOut)
    view.layer.add(pulse, forKey: "pulse")
}
```

## Transition Between Views (Crossfade)

```swift
UIView.transition(
    with: containerView,
    duration: 0.3,
    options: .transitionCrossDissolve,
    animations: {
        self.placeholderView.isHidden = true
        self.contentView.isHidden = false
    }
)
```

## Staggered Cell Animations

```swift
func collectionView(_ collectionView: UICollectionView,
                    willDisplay cell: UICollectionViewCell,
                    forItemAt indexPath: IndexPath) {
    cell.alpha = 0
    cell.transform = CGAffineTransform(translationX: 0, y: 20)

    UIView.animate(
        withDuration: 0.4,
        delay: Double(indexPath.item) * 0.05,
        usingSpringWithDamping: 0.8,
        initialSpringVelocity: 0,
        options: []
    ) {
        cell.alpha = 1
        cell.transform = .identity
    }
}
```

## Rules

- DO use `UIViewPropertyAnimator` for any animation the user might interrupt (dismiss gestures, pull-to-refresh)
- DO call `context.completeTransition(!context.transitionWasCancelled)` in custom transitions -- forgetting this freezes the UI
- DO use spring damping values between 0.6-0.8 for natural-feeling animations
- DO remove shimmer/loading animations explicitly when content loads
- DO animate constraint changes by updating `.constant` first, then calling `layoutIfNeeded()` inside the animation block
- DON'T nest `UIView.animate` calls -- use keyframe animations or chained completions instead
- DON'T animate `frame` directly when using Auto Layout -- animate constraints instead
- DON'T use animation durations over 0.5s for standard UI transitions -- they feel sluggish
- DON'T forget to handle the `.cancelled` case in `UIViewPropertyAnimator` completions
- DON'T add CALayer animations without a removal strategy -- they persist until explicitly removed
