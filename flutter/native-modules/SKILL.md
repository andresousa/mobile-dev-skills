---
name: native-modules
description: When working with platform-specific native code, method channels, Pigeon, FFI, or creating Flutter plugins. Use when the user says "native module," "method channel," "platform channel," "Pigeon," "FFI," "plugin," or "native API."
metadata:
  version: 1.0.0
  platform: flutter
---

# Native Modules — Platform Channels & FFI

When Dart/Flutter packages aren't enough, bridge to native platform code.

## Decision Tree

1. **Does a Flutter/pub.dev package exist?** → Use it
2. **Need simple async native calls?** → MethodChannel
3. **Need type-safe bindings?** → Pigeon
4. **Need event streams from native?** → EventChannel
5. **Need to call C/C++ libraries?** → dart:ffi
6. **Building a reusable plugin?** → Federated plugin architecture

## MethodChannel (Simplest)

Async message passing between Dart and native code.

### Dart Side

```dart
import 'package:flutter/services.dart';

class BatteryService {
  static const _channel = MethodChannel('com.example.app/battery');

  Future<int> getBatteryLevel() async {
    try {
      final level = await _channel.invokeMethod<int>('getBatteryLevel');
      return level ?? -1;
    } on PlatformException catch (e) {
      throw Exception('Failed to get battery level: ${e.message}');
    }
  }
}
```

### iOS (Swift)

```swift
// ios/Runner/AppDelegate.swift
import Flutter
import UIKit

@main
@objc class AppDelegate: FlutterAppDelegate {
  override func application(
    _ application: UIApplication,
    didFinishLaunchingWithOptions launchOptions: [UIApplication.LaunchOptionsKey: Any]?
  ) -> Bool {
    let controller = window?.rootViewController as! FlutterViewController
    let channel = FlutterMethodChannel(
      name: "com.example.app/battery",
      binaryMessenger: controller.binaryMessenger
    )

    channel.setMethodCallHandler { (call, result) in
      if call.method == "getBatteryLevel" {
        let device = UIDevice.current
        device.isBatteryMonitoringEnabled = true
        let level = Int(device.batteryLevel * 100)
        result(level)
      } else {
        result(FlutterMethodNotImplemented)
      }
    }

    GeneratedPluginRegistrant.register(with: self)
    return super.application(application, didFinishLaunchingWithOptions: launchOptions)
  }
}
```

### Android (Kotlin)

```kotlin
// android/app/src/main/kotlin/.../MainActivity.kt
import io.flutter.embedding.android.FlutterActivity
import io.flutter.embedding.engine.FlutterEngine
import io.flutter.plugin.common.MethodChannel
import android.os.BatteryManager
import android.content.Context

class MainActivity: FlutterActivity() {
    private val CHANNEL = "com.example.app/battery"

    override fun configureFlutterEngine(flutterEngine: FlutterEngine) {
        super.configureFlutterEngine(flutterEngine)
        MethodChannel(flutterEngine.dartExecutor.binaryMessenger, CHANNEL)
            .setMethodCallHandler { call, result ->
                if (call.method == "getBatteryLevel") {
                    val batteryManager = getSystemService(Context.BATTERY_SERVICE) as BatteryManager
                    val level = batteryManager.getIntProperty(BatteryManager.BATTERY_PROPERTY_CAPACITY)
                    result.success(level)
                } else {
                    result.notImplemented()
                }
            }
    }
}
```

## EventChannel (Streaming)

For continuous data from native (sensors, location, Bluetooth):

### Dart Side

```dart
class AccelerometerService {
  static const _channel = EventChannel('com.example.app/accelerometer');

  Stream<Map<String, double>> get stream {
    return _channel.receiveBroadcastStream().map((event) {
      final data = Map<String, double>.from(event);
      return data;
    });
  }
}

// Usage
StreamBuilder<Map<String, double>>(
  stream: accelerometerService.stream,
  builder: (context, snapshot) {
    if (!snapshot.hasData) return const CircularProgressIndicator();
    return Text('X: ${snapshot.data!['x']?.toStringAsFixed(2)}');
  },
)
```

## Pigeon (Type-Safe)

Code-generated type-safe bindings. No manual serialization:

```bash
dart pub add pigeon --dev
```

```dart
// pigeons/battery.dart
import 'package:pigeon/pigeon.dart';

@HostApi()
abstract class BatteryApi {
  int getBatteryLevel();
  bool isCharging();
}

class BatteryInfo {
  int level;
  bool isCharging;
  BatteryInfo({required this.level, required this.isCharging});
}
```

Generate bindings:

```bash
dart run pigeon --input pigeons/battery.dart
```

This generates Dart, Swift, and Kotlin code with type-safe interfaces. Implement the generated protocol on each platform.

## FFI (dart:ffi)

Call C/C++ libraries directly, synchronously:

```dart
import 'dart:ffi';

typedef NativeAdd = Int32 Function(Int32 a, Int32 b);
typedef DartAdd = int Function(int a, int b);

final dylib = DynamicLibrary.open('libnative.so');
final add = dylib.lookupFunction<NativeAdd, DartAdd>('add');

// Usage — synchronous, no async overhead
final result = add(3, 4); // 7
```

## Plugin Architecture

For reusable, publishable plugins:

```bash
flutter create --template=plugin --platforms=android,ios my_plugin
```

### Federated Plugins

For large plugins, separate the interface from platform implementations:

```
my_plugin/                          # App-facing package
my_plugin_platform_interface/       # Abstract interface
my_plugin_android/                  # Android implementation
my_plugin_ios/                      # iOS implementation
my_plugin_web/                      # Web implementation
```

## Rules

- Prefer existing pub.dev packages over custom native code — always check first
- Use Pigeon over raw MethodChannel for anything beyond simple calls — type safety prevents runtime errors
- Always handle `PlatformException` on the Dart side — native calls can fail
- Use EventChannel for streams, MethodChannel for request/response — don't poll with MethodChannel
- Use `FlutterMethodNotImplemented` for unhandled methods — helps with debugging
- Channel names should be reverse-domain: `com.example.app/feature`
- Test platform channels with `TestDefaultBinaryMessengerBinding` — mock native responses in tests
- Use FFI only for performance-critical C/C++ code — it's powerful but harder to debug
