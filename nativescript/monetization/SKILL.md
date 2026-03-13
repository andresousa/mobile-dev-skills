---
name: monetization
description: When implementing in-app purchases, subscriptions, ads, or revenue models in NativeScript. Use when the user says "monetization," "in-app purchase," "IAP," "subscription," "RevenueCat," "AdMob," "ads," "paywall," "premium," "freemium," "rewarded ad," or "banner ad."
metadata:
  version: 1.0.0
  platform: nativescript
  category: monetization
---

# Monetization

NativeScript supports three monetization approaches: direct StoreKit/Play Billing via `nativescript-purchase`, managed subscriptions via RevenueCat, and ads via Firebase AdMob. Most apps should combine subscriptions with ads for non-premium users.

## In-App Purchases — nativescript-purchase

Direct access to StoreKit (iOS) and Play Billing (Android).

```bash
npm install nativescript-purchase
```

```typescript
// services/iap-service.ts
import * as purchase from 'nativescript-purchase';
import { Transaction, TransactionState } from 'nativescript-purchase/transaction';
import { ApplicationSettings } from '@nativescript/core';

class IAPService {
  private products: any[] = [];

  async initialize() {
    // Register product IDs
    purchase.init([
      'com.myapp.premium.monthly',
      'com.myapp.premium.yearly',
      'com.myapp.removeads',
    ]);

    // Listen for transaction updates
    purchase.on(purchase.transactionUpdatedEvent, (args: any) => {
      const transaction: Transaction = args.transaction;
      this.handleTransaction(transaction);
    });
  }

  private handleTransaction(transaction: Transaction) {
    switch (transaction.transactionState) {
      case TransactionState.Purchased:
        console.log('Purchased:', transaction.productIdentifier);
        this.grantEntitlement(transaction.productIdentifier);
        transaction.finish(); // Always finish the transaction
        break;

      case TransactionState.Restored:
        console.log('Restored:', transaction.productIdentifier);
        this.grantEntitlement(transaction.productIdentifier);
        transaction.finish();
        break;

      case TransactionState.Failed:
        console.log('Failed:', transaction.error?.message);
        transaction.finish();
        break;

      case TransactionState.Deferred:
        console.log('Deferred (Ask to Buy)');
        // Do not unlock features — wait for parent approval
        break;
    }
  }

  async getProducts() {
    this.products = await purchase.getProducts();
    return this.products.map((p) => ({
      id: p.productIdentifier,
      title: p.localizedTitle,
      price: p.localizedPrice,
      description: p.localizedDescription,
    }));
  }

  buyProduct(productId: string) {
    const product = this.products.find(
      (p) => p.productIdentifier === productId
    );
    if (product) {
      purchase.buyProduct(product);
    }
  }

  restorePurchases() {
    purchase.restorePurchases();
  }

  canMakePayments(): boolean {
    return purchase.canMakePayments();
  }

  private grantEntitlement(productId: string) {
    ApplicationSettings.setBoolean(`entitlement_${productId}`, true);
    ApplicationSettings.setString('purchaseDate', new Date().toISOString());
  }
}

export const iapService = new IAPService();
```

## RevenueCat — Managed Subscriptions

Handles receipt validation, subscription status, cross-platform entitlements, and analytics.

```bash
npm install @mleleux/nativescript-revenuecat
```

```typescript
// services/subscription-service.ts
import { Purchases, PurchasesOfferings } from '@mleleux/nativescript-revenuecat';
import { ApplicationSettings } from '@nativescript/core';

class SubscriptionService {
  private isPremium = false;

  async initialize() {
    Purchases.configure('your_revenuecat_api_key');
    await this.checkSubscriptionStatus();
  }

  async identifyUser(userId: string) {
    await Purchases.logIn(userId);
    await this.checkSubscriptionStatus();
  }

  async getOfferings() {
    const offerings: PurchasesOfferings = await Purchases.getOfferings();
    if (!offerings.current) return [];

    return offerings.current.availablePackages.map((pkg) => ({
      identifier: pkg.identifier,
      price: pkg.product.priceString,
      title: pkg.product.title,
      description: pkg.product.description,
      period: pkg.packageType, // 'MONTHLY', 'ANNUAL', etc.
    }));
  }

  async purchasePackage(packageIdentifier: string) {
    const offerings = await Purchases.getOfferings();
    if (!offerings.current) throw new Error('No offerings available');

    const pkg = offerings.current.availablePackages.find(
      (p) => p.identifier === packageIdentifier
    );
    if (!pkg) throw new Error(`Package ${packageIdentifier} not found`);

    try {
      const { customerInfo } = await Purchases.purchasePackage(pkg);
      this.isPremium = !!customerInfo.entitlements.active['premium'];
      this.cacheStatus();
      return this.isPremium;
    } catch (error: any) {
      if (error.userCancelled) {
        return false; // User cancelled — not an error
      }
      throw error;
    }
  }

  async checkSubscriptionStatus(): Promise<boolean> {
    try {
      const customerInfo = await Purchases.getCustomerInfo();
      this.isPremium = !!customerInfo.entitlements.active['premium'];
      this.cacheStatus();
    } catch {
      // Offline — fall back to cached status
      this.isPremium = ApplicationSettings.getBoolean('isPremium', false);
    }
    return this.isPremium;
  }

  async restorePurchases(): Promise<boolean> {
    const { customerInfo } = await Purchases.restorePurchases();
    this.isPremium = !!customerInfo.entitlements.active['premium'];
    this.cacheStatus();
    return this.isPremium;
  }

  get hasPremium(): boolean {
    return this.isPremium;
  }

  private cacheStatus() {
    ApplicationSettings.setBoolean('isPremium', this.isPremium);
  }
}

export const subscriptionService = new SubscriptionService();
```

## Firebase AdMob — Ads

```bash
npm install @nativescript/firebase-admob
```

### Banner Ads

```typescript
// Initialize in main.ts
import { Admob } from '@nativescript/firebase-admob';
Admob.init();
```

```xml
<!-- Banner ad in XML template -->
<Page xmlns:ui="@nativescript/firebase-admob">
  <GridLayout rows="*, auto">
    <!-- Main content -->
    <ScrollView row="0">
      <StackLayout class="p-4">
        <Label text="App content here" />
      </StackLayout>
    </ScrollView>

    <!-- Banner ad at bottom — only for non-premium users -->
    <ui:BannerAd
      row="1"
      height="50"
      unitId="ca-app-pub-xxxxx/yyyyy"
      visibility="{{ showAds ? 'visible' : 'collapsed' }}"
    />
  </GridLayout>
</Page>
```

### Interstitial Ads

```typescript
// services/ad-service.ts
import { InterstitialAd, RewardedAd } from '@nativescript/firebase-admob';

class AdService {
  private interstitial: InterstitialAd | null = null;
  private rewarded: RewardedAd | null = null;
  private actionCount = 0;
  private readonly INTERSTITIAL_INTERVAL = 5; // Show every 5 actions

  loadInterstitial() {
    this.interstitial = InterstitialAd.createForAdRequest(
      'ca-app-pub-xxxxx/yyyyy'
    );

    this.interstitial.onAdEvent((event, error) => {
      if (event === 'loaded') {
        console.log('Interstitial loaded');
      }
      if (event === 'closed') {
        // Pre-load next ad
        this.loadInterstitial();
      }
      if (event === 'failedToLoad') {
        console.error('Interstitial load failed:', error);
      }
    });

    this.interstitial.load();
  }

  showInterstitialIfReady(): boolean {
    this.actionCount++;
    if (this.actionCount % this.INTERSTITIAL_INTERVAL !== 0) return false;
    if (!this.interstitial) return false;

    this.interstitial.show();
    return true;
  }

  loadRewarded() {
    this.rewarded = RewardedAd.createForAdRequest('ca-app-pub-xxxxx/zzzzz');

    this.rewarded.onAdEvent((event, error, data) => {
      if (event === 'loaded') {
        console.log('Rewarded ad loaded');
      }
      if (event === 'rewarded') {
        const reward = data as { type: string; amount: number };
        this.onRewardEarned(reward.amount);
      }
      if (event === 'closed') {
        this.loadRewarded();
      }
    });

    this.rewarded.load();
  }

  showRewardedAd(): boolean {
    if (!this.rewarded) return false;
    this.rewarded.show();
    return true;
  }

  private onRewardEarned(amount: number) {
    // Grant reward to user — extra scans, temporary premium access, etc.
    console.log(`Reward earned: ${amount}`);
  }
}

export const adService = new AdService();
```

## Monetization Service — Combining Subs + Ads

```typescript
// services/monetization-service.ts
import { ApplicationSettings } from '@nativescript/core';
import { subscriptionService } from './subscription-service';
import { adService } from './ad-service';

class MonetizationService {
  async initialize() {
    await subscriptionService.initialize();

    // Only load ads for non-premium users
    if (!subscriptionService.hasPremium) {
      adService.loadInterstitial();
      adService.loadRewarded();
    }
  }

  get shouldShowAds(): boolean {
    return !subscriptionService.hasPremium;
  }

  get isPremium(): boolean {
    return subscriptionService.hasPremium;
  }

  checkFeatureAccess(feature: string): boolean {
    const freeFeatures = ['basic_scan', 'view_results', 'share'];
    if (freeFeatures.includes(feature)) return true;
    return this.isPremium;
  }

  async showPaywall(): Promise<boolean> {
    // Navigate to paywall and return whether user purchased
    const offerings = await subscriptionService.getOfferings();
    // Display offerings in a paywall UI...
    return false;
  }

  onUserAction() {
    if (this.shouldShowAds) {
      adService.showInterstitialIfReady();
    }
  }

  async grantTemporaryAccess() {
    if (adService.showRewardedAd()) {
      // Temporary premium access for watching an ad
      ApplicationSettings.setNumber(
        'tempPremiumExpiry',
        Date.now() + 24 * 60 * 60 * 1000 // 24 hours
      );
    }
  }
}

export const monetizationService = new MonetizationService();
```

## Rules

- DO always call `transaction.finish()` after processing a purchase — unfinished transactions block future purchases.
- DO handle the `Deferred` transaction state for Ask to Buy (child accounts) — do not grant access until approved.
- DO cache subscription status locally with `ApplicationSettings` for offline access.
- DO use RevenueCat for subscription management unless you need full control — it handles receipt validation, cross-platform status, and analytics.
- DO pre-load the next interstitial/rewarded ad immediately after one closes.
- DO check `canMakePayments()` before showing purchase UI — some devices have purchases disabled.
- DO provide a "Restore Purchases" button — Apple requires this for apps with subscriptions.
- DO hide ads completely for premium users — never show ads to paying subscribers.
- DO use rewarded ads as a "try before you buy" mechanism — grant temporary premium access.
- DON'T show interstitial ads too frequently — once every 5-10 user actions is reasonable.
- DON'T forget to handle the `userCancelled` case separately from real purchase errors.
- DON'T validate receipts client-side only — use RevenueCat or your own server for production receipt validation.
- DON'T initialize AdMob for premium users — it wastes resources and network.
- DON'T block the UI during purchase flows — show a loading indicator and handle asynchronously.
