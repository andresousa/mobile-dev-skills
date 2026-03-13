---
name: monetization
description: When implementing in-app purchases, subscriptions, paywalls, or RevenueCat integration. Use when the user says "paywall," "subscription," "RevenueCat," "in-app purchase," or "monetization."
metadata:
  version: 2.0.0
  platform: react-native
---

# Monetization — RevenueCat

RevenueCat via `react-native-purchases`. Handles subscriptions, purchases, receipt validation, and entitlement checks across iOS and Android.

## Setup

### Install

```bash
npm install react-native-purchases
```

### Initialize

Configure once at app startup, before any purchase-related calls:

```typescript
// app/_layout.tsx
import Purchases from 'react-native-purchases';
import { Platform } from 'react-native';
import { useEffect } from 'react';

export default function RootLayout() {
  useEffect(() => {
    Purchases.configure({
      apiKey: Platform.select({
        ios: process.env.EXPO_PUBLIC_REVENUECAT_IOS_KEY!,
        android: process.env.EXPO_PUBLIC_REVENUECAT_ANDROID_KEY!,
      })!,
    });
  }, []);

  return <Stack>{/* ... */}</Stack>;
}
```

## Loading Offerings

Offerings are configured in the RevenueCat dashboard. Load them dynamically:

```typescript
import Purchases from 'react-native-purchases';

async function loadOfferings() {
  const offerings = await Purchases.getOfferings();
  const packages = offerings.current?.availablePackages ?? [];
  return packages;
}
```

## Purchasing

```typescript
import Purchases, { PurchasesPackage } from 'react-native-purchases';

async function purchase(pkg: PurchasesPackage): Promise<boolean> {
  try {
    const { customerInfo } = await Purchases.purchasePackage(pkg);
    // Check if the expected entitlement is now active
    return !!customerInfo.entitlements.active['your_entitlement'];
  } catch (e: any) {
    if (e.userCancelled) return false;
    throw e;
  }
}
```

## Restoring Purchases

Required by the App Store — always expose a "Restore Purchases" option:

```typescript
async function restore(): Promise<boolean> {
  const info = await Purchases.restorePurchases();
  return !!info.entitlements.active['your_entitlement'];
}
```

## Checking Entitlements

```typescript
async function checkPremium(): Promise<boolean> {
  const info = await Purchases.getCustomerInfo();
  return !!info.entitlements.active['your_entitlement'];
}
```

## Paywall Pattern

```typescript
import { observer } from 'mobx-react-lite';
import { paywallStore } from '@/stores/paywallStore';

export default observer(function PaywallScreen() {
  return (
    <View className="flex-1">
      {/* Feature highlights */}
      <FeatureList />

      {/* Plan selector — render offerings dynamically */}
      {paywallStore.offerings.map((pkg) => (
        <PlanCard
          key={pkg.identifier}
          pkg={pkg}
          selected={paywallStore.selectedPlan === pkg}
          onSelect={() => paywallStore.selectPlan(pkg)}
        />
      ))}

      {/* CTA */}
      <Pressable onPress={() => paywallStore.purchase()}>
        <Text>
          {paywallStore.selectedPlan?.product.introPrice
            ? 'Start Free Trial'
            : 'Subscribe Now'}
        </Text>
      </Pressable>

      {/* Restore */}
      <Pressable onPress={() => paywallStore.restore()}>
        <Text>Restore Purchases</Text>
      </Pressable>
    </View>
  );
});
```

## Rules

- Initialize RevenueCat once at app startup — never in individual screens
- Store API keys in environment variables, not in code
- Always offer restore purchases — App Store requires it
- Handle purchase cancellation silently — don't show error for user-initiated cancel
- Never block UI while loading offerings — show a loading state or skeleton
- Use platform-specific API keys if your iOS and Android apps are separate RevenueCat projects
- Test with sandbox accounts before going live
- Offerings and entitlement names are configured in the RevenueCat dashboard — keep your code generic and load them dynamically
