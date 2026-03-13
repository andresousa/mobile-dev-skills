---
name: monetization
description: When implementing in-app purchases, subscriptions, paywalls, or monetization in a Capacitor app. Use when the user says "monetization," "in-app purchase," "subscription," "paywall," "RevenueCat," "IAP," or "billing."
metadata:
  version: 1.0.0
  platform: capacitor
---

# Monetization

RevenueCat is the recommended solution for in-app purchases and subscriptions in Capacitor apps. It provides a unified API across iOS (StoreKit) and Android (Google Play Billing), receipt validation, analytics, and a paywall UI SDK.

## RevenueCat Setup

```bash
npm install @revenuecat/purchases-capacitor
npx cap sync
```

### Initialize

```typescript
// services/purchases.ts
import { Purchases, LOG_LEVEL } from '@revenuecat/purchases-capacitor';
import { Capacitor } from '@capacitor/core';

async function initPurchases() {
  const apiKey = Capacitor.getPlatform() === 'ios'
    ? 'appl_YOUR_IOS_API_KEY'
    : 'goog_YOUR_ANDROID_API_KEY';

  await Purchases.configure({
    apiKey,
    appUserID: null,    // null = anonymous, RevenueCat generates ID
  });

  // Optional: enable debug logs during development
  if (process.env.NODE_ENV === 'development') {
    await Purchases.setLogLevel({ level: LOG_LEVEL.DEBUG });
  }
}
```

### Identify Users

```typescript
// After user signs in
async function identifyUser(userId: string) {
  await Purchases.logIn({ appUserID: userId });
}

// On sign out
async function signOut() {
  await Purchases.logOut();
}
```

### Fetch Offerings (Products)

```typescript
async function getOfferings() {
  try {
    const { offerings } = await Purchases.getOfferings();

    if (!offerings.current) {
      console.log('No offerings configured');
      return null;
    }

    // Current offering contains packages
    const current = offerings.current;
    console.log('Offering:', current.identifier);

    // Available packages
    current.availablePackages.forEach((pkg) => {
      console.log(
        pkg.identifier,                          // "$rc_monthly", "$rc_annual", "custom_id"
        pkg.product.title,                       // "Pro Monthly"
        pkg.product.priceString,                 // "$9.99"
        pkg.product.price,                       // 9.99
        pkg.product.currencyCode,                // "USD"
      );
    });

    return current;
  } catch (error) {
    console.error('Failed to fetch offerings:', error);
    return null;
  }
}
```

### Make a Purchase

```typescript
async function purchasePackage(packageToPurchase: any) {
  try {
    const { customerInfo } = await Purchases.purchasePackage({
      aPackage: packageToPurchase,
    });

    // Check if the user now has the entitlement
    if (customerInfo.entitlements.active['pro']) {
      // Unlock premium features
      unlockPremium();
      return true;
    }
    return false;
  } catch (error: any) {
    if (error.userCancelled) {
      // User cancelled — not an error
      return false;
    }
    console.error('Purchase failed:', error);
    throw error;
  }
}
```

### Check Subscription Status

```typescript
async function checkSubscriptionStatus(): Promise<boolean> {
  try {
    const { customerInfo } = await Purchases.getCustomerInfo();

    // Check specific entitlement
    const isPro = customerInfo.entitlements.active['pro'] !== undefined;

    // Get active subscription details
    if (isPro) {
      const entitlement = customerInfo.entitlements.active['pro'];
      console.log('Expires:', entitlement.expirationDate);
      console.log('Will renew:', !entitlement.willRenew ? 'No' : 'Yes');
      console.log('Product:', entitlement.productIdentifier);
    }

    return isPro;
  } catch (error) {
    console.error('Failed to check status:', error);
    return false;
  }
}
```

### Listen for Subscription Changes

```typescript
// Listen for real-time changes (e.g., subscription renewed, cancelled, billing issue)
await Purchases.addCustomerInfoUpdateListener((customerInfo) => {
  const isPro = customerInfo.entitlements.active['pro'] !== undefined;
  useSubscriptionStore.getState().setIsPro(isPro);
});
```

### Restore Purchases

```typescript
async function restorePurchases() {
  try {
    const { customerInfo } = await Purchases.restorePurchases();
    const isPro = customerInfo.entitlements.active['pro'] !== undefined;

    if (isPro) {
      showToast('Purchases restored successfully');
      unlockPremium();
    } else {
      showToast('No previous purchases found');
    }

    return isPro;
  } catch (error) {
    console.error('Restore failed:', error);
    showToast('Failed to restore purchases');
    return false;
  }
}
```

## RevenueCat Paywall UI

RevenueCat provides pre-built paywall UI components:

```bash
npm install @revenuecat/purchases-capacitor-ui
npx cap sync
```

```typescript
import { RevenueCatUI } from '@revenuecat/purchases-capacitor-ui';

// Present a paywall
async function showPaywall() {
  const result = await RevenueCatUI.presentPaywall();

  if (result.paywallResult === 'purchased' || result.paywallResult === 'restored') {
    unlockPremium();
  }
  // Other results: 'cancelled', 'error'
}

// Present paywall only if user is not already subscribed
async function showPaywallIfNeeded() {
  const result = await RevenueCatUI.presentPaywallIfNeeded({
    requiredEntitlementIdentifier: 'pro',
  });

  if (result.paywallResult === 'purchased') {
    unlockPremium();
  }
}
```

## Subscription Store Pattern

```typescript
// stores/subscriptionStore.ts
import { create } from 'zustand';
import { Purchases } from '@revenuecat/purchases-capacitor';

interface SubscriptionState {
  isPro: boolean;
  isLoading: boolean;
  setIsPro: (isPro: boolean) => void;
  checkStatus: () => Promise<void>;
}

export const useSubscriptionStore = create<SubscriptionState>((set) => ({
  isPro: false,
  isLoading: true,

  setIsPro: (isPro) => set({ isPro }),

  checkStatus: async () => {
    try {
      const { customerInfo } = await Purchases.getCustomerInfo();
      const isPro = customerInfo.entitlements.active['pro'] !== undefined;
      set({ isPro, isLoading: false });
    } catch {
      set({ isLoading: false });
    }
  },
}));
```

### Gating Features

```typescript
function PremiumFeature() {
  const { isPro } = useSubscriptionStore();

  if (!isPro) {
    return (
      <div className="text-center p-8">
        <h2>Premium Feature</h2>
        <p>Upgrade to Pro to unlock this feature</p>
        <button onClick={showPaywall}>Upgrade</button>
      </div>
    );
  }

  return <PremiumContent />;
}
```

## Paywall Design (Custom)

If not using RevenueCat's pre-built UI:

```typescript
function CustomPaywall() {
  const [offerings, setOfferings] = useState(null);
  const [loading, setLoading] = useState(true);
  const [purchasing, setPurchasing] = useState(false);

  useEffect(() => {
    getOfferings().then((o) => {
      setOfferings(o);
      setLoading(false);
    });
  }, []);

  async function handlePurchase(pkg: any) {
    setPurchasing(true);
    try {
      const success = await purchasePackage(pkg);
      if (success) {
        router.push('/home');
      }
    } finally {
      setPurchasing(false);
    }
  }

  if (loading) return <PaywallSkeleton />;

  const monthly = offerings?.availablePackages.find((p) => p.identifier === '$rc_monthly');
  const annual = offerings?.availablePackages.find((p) => p.identifier === '$rc_annual');

  return (
    <div className="flex flex-col h-full p-6">
      <h1 className="text-2xl font-bold">Unlock Pro</h1>

      <div className="flex-1 space-y-3 mt-6">
        {annual && (
          <PriceCard
            title="Annual"
            price={annual.product.priceString}
            subtitle="Best value — save 40%"
            recommended
            onSelect={() => handlePurchase(annual)}
          />
        )}
        {monthly && (
          <PriceCard
            title="Monthly"
            price={monthly.product.priceString}
            onSelect={() => handlePurchase(monthly)}
          />
        )}
      </div>

      <button
        onClick={restorePurchases}
        className="text-sm text-gray-500 mt-4"
      >
        Restore Purchases
      </button>
    </div>
  );
}
```

## App Store Configuration

### RevenueCat Dashboard Setup

1. Create products in App Store Connect and Google Play Console
2. Add products to RevenueCat dashboard
3. Create entitlements (e.g., "pro")
4. Create offerings with packages (monthly, annual, lifetime)
5. Add App Store shared secret and Google Play service credentials

### Product ID Convention

```
com.example.myapp.pro.monthly       # Monthly subscription
com.example.myapp.pro.annual        # Annual subscription
com.example.myapp.pro.lifetime      # One-time purchase
com.example.myapp.credits.100       # Consumable
```

## Testing

```typescript
// RevenueCat sandbox testing
// iOS: Use sandbox Apple ID in Settings > App Store
// Android: Use license testing accounts in Google Play Console

// Check if sandbox
const { customerInfo } = await Purchases.getCustomerInfo();
console.log('Sandbox:', customerInfo.originalAppUserId.startsWith('$RCAnonymousID'));
```

## Rules

- Use RevenueCat for all IAP — never interact with StoreKit/Play Billing directly
- Initialize RevenueCat early in app startup, before any paywall can be shown
- Always provide a "Restore Purchases" button — Apple requires this
- Check entitlements on app launch and on `customerInfoUpdateListener`
- Handle user cancellation gracefully — it is not an error
- Use RevenueCat's pre-built paywall UI for faster iteration
- Configure products in both App Store Connect and Google Play Console first, then mirror in RevenueCat
- Test with sandbox accounts on real devices
- Never cache subscription status locally as the sole source of truth — always verify with RevenueCat
- Show prices from the offerings API, never hardcode prices (they vary by region)
