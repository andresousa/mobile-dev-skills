---
name: monetization
description: When implementing in-app purchases, subscriptions, paywalls, or RevenueCat integration in Flutter. Use when the user says "paywall," "subscription," "in-app purchase," "monetization," or "RevenueCat."
metadata:
  version: 1.0.0
  platform: flutter
---

# Monetization — RevenueCat

RevenueCat via `purchases_flutter`. Handles subscriptions, purchases, receipt validation, and entitlement checks across iOS and Android.

## Setup

```yaml
dependencies:
  purchases_flutter: ^8.0.0
```

### iOS

Add In-App Purchase capability in Xcode.

### Android

Add billing permission in `AndroidManifest.xml`:

```xml
<uses-permission android:name="com.android.vending.BILLING" />
```

## Initialize

Configure once at app startup:

```dart
import 'package:purchases_flutter/purchases_flutter.dart';
import 'dart:io';

Future<void> initRevenueCat() async {
  final config = PurchasesConfiguration(
    Platform.isIOS
        ? const String.fromEnvironment('REVENUECAT_IOS_KEY')
        : const String.fromEnvironment('REVENUECAT_ANDROID_KEY'),
  );

  await Purchases.configure(config);
}
```

```dart
// main.dart
void main() async {
  WidgetsFlutterBinding.ensureInitialized();
  await initRevenueCat();
  runApp(const MyApp());
}
```

## Loading Offerings

```dart
Future<List<Package>> loadOfferings() async {
  final offerings = await Purchases.getOfferings();
  return offerings.current?.availablePackages ?? [];
}
```

## Purchasing

```dart
Future<bool> purchase(Package package) async {
  try {
    final result = await Purchases.purchasePackage(package);
    return result.customerInfo.entitlements.active
        .containsKey('your_entitlement');
  } on PurchasesErrorCode catch (e) {
    if (e == PurchasesErrorCode.purchaseCancelledError) return false;
    rethrow;
  }
}
```

## Restoring Purchases

```dart
Future<bool> restore() async {
  final info = await Purchases.restorePurchases();
  return info.entitlements.active.containsKey('your_entitlement');
}
```

## Checking Entitlements

```dart
Future<bool> isPremium() async {
  final info = await Purchases.getCustomerInfo();
  return info.entitlements.active.containsKey('your_entitlement');
}
```

## Listening to Changes

```dart
Purchases.addCustomerInfoUpdateListener((info) {
  final isPremium = info.entitlements.active.containsKey('your_entitlement');
  // Update app state
});
```

## Paywall Pattern

```dart
class PaywallScreen extends StatefulWidget {
  @override
  State<PaywallScreen> createState() => _PaywallScreenState();
}

class _PaywallScreenState extends State<PaywallScreen> {
  List<Package> _packages = [];
  Package? _selectedPackage;
  bool _isPurchasing = false;

  @override
  void initState() {
    super.initState();
    _loadOfferings();
  }

  Future<void> _loadOfferings() async {
    final packages = await loadOfferings();
    setState(() {
      _packages = packages;
      _selectedPackage = packages.firstOrNull;
    });
  }

  Future<void> _purchase() async {
    if (_selectedPackage == null || _isPurchasing) return;
    setState(() => _isPurchasing = true);

    final success = await purchase(_selectedPackage!);
    if (success && mounted) {
      Navigator.of(context).pop(true);
    }

    if (mounted) setState(() => _isPurchasing = false);
  }

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      body: Column(
        children: [
          // Feature highlights
          const FeatureList(),

          // Plan selector
          for (final pkg in _packages)
            PlanCard(
              package: pkg,
              isSelected: pkg == _selectedPackage,
              onTap: () => setState(() => _selectedPackage = pkg),
            ),

          // CTA
          ElevatedButton(
            onPressed: _isPurchasing ? null : _purchase,
            child: Text(_selectedPackage?.storeProduct.introductoryPrice != null
                ? 'Start Free Trial'
                : 'Subscribe Now'),
          ),

          // Restore
          TextButton(
            onPressed: () async {
              final restored = await restore();
              if (restored && mounted) Navigator.of(context).pop(true);
            },
            child: const Text('Restore Purchases'),
          ),
        ],
      ),
    );
  }
}
```

## Rules

- Initialize RevenueCat once at app startup — before any purchase-related calls
- Store API keys in `--dart-define` or environment config — never hardcode
- Always offer restore purchases — App Store requires it
- Handle cancellation silently — don't show error when user cancels
- Use `addCustomerInfoUpdateListener` for real-time entitlement updates
- Load offerings dynamically — don't hardcode product IDs or prices
- Test with sandbox accounts on both platforms before going live
- Entitlement names are configured in the RevenueCat dashboard — keep code generic
