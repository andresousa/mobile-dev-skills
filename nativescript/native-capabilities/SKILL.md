---
name: native-capabilities
description: When accessing iOS/Android native APIs directly from TypeScript, extending native classes, implementing delegates/interfaces, creating custom native views, or working with type declarations. Use when the user says "native API," "UIKit," "Android SDK," "native class," "@NativeClass," "marshalling," "native view," "Objective-C," "Java," "types-ios," "types-android," "platform API," or "bridge."
metadata:
  version: 1.0.0
  platform: nativescript
  category: native-capabilities
---

# Native Capabilities

NativeScript's defining feature: direct access to 100% of iOS and Android native APIs from JavaScript/TypeScript with zero bridging overhead.

## iOS Native API Access

All UIKit, Foundation, CoreLocation, AVFoundation, and other iOS framework APIs are available directly:

```typescript
// UIKit — create and configure native views
const label = new UILabel();
label.text = 'Hello from UIKit';
label.textColor = UIColor.systemBlueColor;
label.font = UIFont.boldSystemFontOfSize(24);

// Device info
const device = UIDevice.currentDevice;
console.log(device.name);            // "iPhone 15 Pro"
console.log(device.systemVersion);   // "18.0"
console.log(device.model);           // "iPhone"

// Foundation — NSDateFormatter
const dateFormatter = NSDateFormatter.alloc().init();
dateFormatter.dateFormat = 'yyyy-MM-dd HH:mm:ss';
const dateString = dateFormatter.stringFromDate(NSDate.date());

// NSUserDefaults
const defaults = NSUserDefaults.standardUserDefaults;
defaults.setObjectForKey('value', 'myKey');
const value = defaults.stringForKey('myKey');

// CoreLocation
const locationManager = CLLocationManager.alloc().init();
locationManager.requestWhenInUseAuthorization();
```

## Android Native API Access

All Android SDK, AndroidX, and Java standard library APIs are available:

```typescript
import { Utils } from '@nativescript/core';

const context = Utils.android.getApplicationContext();

// Toast
android.widget.Toast.makeText(
  context,
  'Hello from Android!',
  android.widget.Toast.LENGTH_SHORT,
).show();

// SharedPreferences
const prefs = context.getSharedPreferences('myPrefs', android.content.Context.MODE_PRIVATE);
const editor = prefs.edit();
editor.putString('key', 'value');
editor.apply();

// PackageManager — app version
const packageManager = context.getPackageManager();
const packageInfo = packageManager.getPackageInfo(context.getPackageName(), 0);
console.log('Version:', packageInfo.versionName);

// Vibration
const vibrator = context.getSystemService(android.content.Context.VIBRATOR_SERVICE) as android.os.Vibrator;
vibrator.vibrate(100);
```

## @NativeClass() Decorator

Required when extending native classes in TypeScript/ES module builds:

### iOS — Extend UIViewController

```typescript
@NativeClass()
class MyViewController extends UIViewController {
  viewDidLoad() {
    super.viewDidLoad();
    console.log('View loaded');
  }

  viewWillAppear(animated: boolean) {
    super.viewWillAppear(animated);
    console.log('View will appear');
  }
}
```

### iOS — Implement Delegate Protocols

```typescript
@NativeClass()
class MyTableViewDelegate extends NSObject implements UITableViewDelegate {
  static ObjCProtocols = [UITableViewDelegate];

  tableViewDidSelectRowAtIndexPath(tableView: UITableView, indexPath: NSIndexPath) {
    console.log('Selected row:', indexPath.row);
  }

  tableViewHeightForRowAtIndexPath(tableView: UITableView, indexPath: NSIndexPath): number {
    return 60;
  }
}
```

### Android — Extend Activity

```typescript
@NativeClass()
class MyActivity extends androidx.appcompat.app.AppCompatActivity {
  onCreate(savedInstanceState: android.os.Bundle) {
    super.onCreate(savedInstanceState);
    console.log('Activity created');
  }
}
```

### Android — Implement Interfaces

```typescript
@NativeClass()
class MyClickListener extends java.lang.Object implements android.view.View.OnClickListener {
  onClick(view: android.view.View) {
    console.log('Button clicked');
  }
}
```

## Marshalling Rules

### iOS Marshalling

```typescript
// Numeric types: char, short, int, double, float -> JavaScript number
// NSString <-> JavaScript string (automatic)
// BOOL <-> JavaScript boolean
// NSArray -> JavaScript array-like (indexed access)
// NSDictionary -> JavaScript object-like

// Objective-C method selectors become camelCase concatenation:
// ObjC: [obj doSomethingWithParam:x andOther:y]
// JS:   obj.doSomethingWithParamAndOther(x, y);

// Blocks become JavaScript functions
UIView.animateWithDurationAnimations(0.3, () => {
  myView.nativeViewProtected.alpha = 0;
});

// Struct creation via global C functions
const point = CGPointMake(100, 200);
const rect = CGRectMake(0, 0, 320, 480);
const size = CGSizeMake(100, 100);
```

### Android Marshalling

```typescript
// byte, short, int, long, double, float -> JavaScript number
// java.lang.String <-> JavaScript string
// boolean <-> JavaScript boolean
// Java arrays -> JavaScript array-like

// Java method names are preserved exactly:
// Java: obj.doSomething(param)
// JS:   obj.doSomething(param)

// Creating Java arrays
const intArray = Array.create('int', 5);
intArray[0] = 42;

// Accessing static members
const maxInt = java.lang.Integer.MAX_VALUE;

// Creating Java objects
const hashMap = new java.util.HashMap<string, string>();
hashMap.put('key', 'value');
```

## Creating Custom Native Views

Wrap a native iOS/Android view as a NativeScript component:

```typescript
import { View } from '@nativescript/core';

export class NativeMapView extends View {
  createNativeView() {
    if (global.isIOS) {
      return MKMapView.alloc().init();
    }
    if (global.isAndroid) {
      return new com.google.android.gms.maps.MapView(this._context);
    }
  }

  initNativeView() {
    super.initNativeView();
    // Configure the native view after creation
    if (global.isIOS) {
      const mapView = this.nativeViewProtected as MKMapView;
      mapView.showsUserLocation = true;
    }
  }

  disposeNativeView() {
    // Clean up references, remove listeners
    super.disposeNativeView();
  }

  // Expose a property to XML/binding
  private _zoom = 10;
  get zoom(): number { return this._zoom; }
  set zoom(value: number) {
    this._zoom = value;
    // Apply to native view
  }
}
```

## Type Declarations

NativeScript generates TypeScript declarations for all native APIs:

```bash
# iOS types — generated from SDK headers
npm install --save-dev @nativescript/types-ios

# Android types — generated from Android SDK + AndroidX
npm install --save-dev @nativescript/types-android
```

```json
// tsconfig.json
{
  "compilerOptions": {
    "types": ["@nativescript/types-ios", "@nativescript/types-android"]
  }
}
```

These packages provide full IntelliSense and type checking for every native API call.

## Platform-Specific Implementation Pattern

```typescript
// services/haptics.ios.ts
export function triggerHaptic(style: 'light' | 'medium' | 'heavy') {
  const generator = UIImpactFeedbackGenerator.alloc().initWithStyle(
    style === 'light' ? UIImpactFeedbackStyle.Light
    : style === 'medium' ? UIImpactFeedbackStyle.Medium
    : UIImpactFeedbackStyle.Heavy
  );
  generator.prepare();
  generator.impactOccurred();
}

// services/haptics.android.ts
export function triggerHaptic(style: 'light' | 'medium' | 'heavy') {
  const context = Utils.android.getApplicationContext();
  const vibrator = context.getSystemService(android.content.Context.VIBRATOR_SERVICE) as android.os.Vibrator;
  const duration = style === 'light' ? 20 : style === 'medium' ? 40 : 80;
  vibrator.vibrate(duration);
}

// services/haptics.d.ts
export declare function triggerHaptic(style: 'light' | 'medium' | 'heavy'): void;
```

## Rules

- DO use `@NativeClass()` decorator on every class that extends a native iOS or Android class
- DO declare `static ObjCProtocols = [ProtocolName]` when implementing iOS delegate protocols
- DO install `@nativescript/types-ios` and `@nativescript/types-android` for full IntelliSense
- DO use `global.isIOS` and `global.isAndroid` guards for platform-specific native code
- DO call `super` in lifecycle overrides (viewDidLoad, onCreate) — omitting it causes crashes
- DO use `alloc().init()` pattern for iOS object creation — `new` does not call Objective-C initializers
- DON'T mix iOS and Android native calls without platform guards — it will crash on the wrong platform
- DON'T forget the `.d.ts` type declaration file when using platform file splitting (`.ios.ts` / `.android.ts`)
- DON'T hold strong references to native objects in closures without cleanup — it causes memory leaks
- DON'T call native APIs on background threads without dispatching to the main thread — UI operations must run on the main thread
