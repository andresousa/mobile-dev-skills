---
name: native-modules
description: When working with native code, Turbo Modules, native bridges, or platform-specific APIs. Use when the user says "native module," "bridge," "turbo module," "Swift integration," "Kotlin integration," or "native API."
metadata:
  version: 2.0.0
  platform: react-native
---

# Native Modules

When JavaScript isn't enough, bridge to native. Choose the right approach based on your needs.

## Decision Tree

1. **Does an Expo or community package exist?** → Use it
2. **Need simple native functionality?** → Expo Modules API
3. **Need high-performance, synchronous access?** → Turbo Modules (New Architecture)
4. **Need to wrap an existing native SDK?** → Expo Modules API or Turbo Module

## Expo Modules API

The simplest way to create native modules. Handles both platforms with a unified API.

### Create a Local Module

```bash
npx create-expo-module@latest --local my-module
```

Generates:

```
modules/my-module/
  src/MyModule.ts               # TypeScript API
  ios/MyModule.swift             # iOS implementation
  android/src/main/java/...      # Android implementation
  expo-module.config.json
```

### Example: Native Haptics

```swift
// modules/haptics/ios/HapticsModule.swift
import ExpoModulesCore

public class HapticsModule: Module {
  public func definition() -> ModuleDefinition {
    Name("Haptics")

    Function("impact") { (style: String) in
      let generator: UIImpactFeedbackGenerator
      switch style {
      case "heavy": generator = UIImpactFeedbackGenerator(style: .heavy)
      case "medium": generator = UIImpactFeedbackGenerator(style: .medium)
      default: generator = UIImpactFeedbackGenerator(style: .light)
      }
      generator.impactOccurred()
    }
  }
}
```

```typescript
// modules/haptics/src/HapticsModule.ts
import { requireNativeModule } from 'expo-modules-core';
const HapticsModule = requireNativeModule('Haptics');

export function impact(style: 'light' | 'medium' | 'heavy' = 'light') {
  HapticsModule.impact(style);
}
```

## Turbo Modules (New Architecture)

For high-performance, synchronous access. Use when you need to call native code frequently without async overhead.

### Scaffolding with Builder Bob

```bash
npx create-react-native-library@latest my-turbo-module
# Select "Turbo Module" when prompted
```

### Threading

| Thread | Use For |
|--------|---------|
| JS Thread | Default for Turbo Module calls |
| UI Thread | View updates, animations |
| Background Thread | Heavy computation, file I/O |

### Async Native Work (iOS)

```swift
// Dispatch heavy work off the JS thread
DispatchQueue.global(qos: .userInitiated).async {
    let result = self.heavyComputation()
    DispatchQueue.main.async {
        resolve(result)
    }
}
```

### Async Native Work (Android)

```kotlin
// Use coroutines for async native work
scope.launch(Dispatchers.Default) {
    val result = heavyComputation()
    withContext(Dispatchers.Main) {
        promise.resolve(result)
    }
}
```

### C++ Turbo Modules

For truly cross-platform native code shared between iOS and Android:

```cpp
// shared/NativeMath.h
#include <jsi/jsi.h>

class NativeMath : public facebook::jsi::HostObject {
public:
    facebook::jsi::Value get(facebook::jsi::Runtime& rt, const facebook::jsi::PropNameID& name) override;
};
```

Use C++ when you need identical behavior on both platforms without maintaining two implementations.

## Prefer Native SDKs Over JS Polyfills

When a platform provides a native API, use it:

| Need | Native (Preferred) | JS Polyfill (Avoid) |
|------|-------------------|-------------------|
| Crypto | `expo-crypto` | `crypto-js` |
| Haptics | `expo-haptics` | JS vibration wrapper |
| Biometrics | `expo-local-authentication` | — |
| Keychain | `expo-secure-store` | AsyncStorage for secrets |

Native SDKs are faster, more reliable, and have smaller bundle impact.

## View Flattening

React Native automatically flattens unnecessary views in the native hierarchy. Be aware that `collapsable={false}` prevents flattening — only use it when the native component expects a specific children count.

## Rules

- Prefer existing packages over custom native code — always check first
- Use Expo Modules API for new bridges — simpler than raw Turbo Modules
- Keep native modules in `modules/` directory at project root
- Test on both platforms after any native code change
- After adding/changing native modules: `npx expo prebuild && cd ios && pod install`
- Use native SDKs over JS polyfills for platform APIs
- Dispatch heavy native work to background threads — never block the JS thread
- For shared native logic, consider C++ Turbo Modules over duplicate Swift/Kotlin implementations
