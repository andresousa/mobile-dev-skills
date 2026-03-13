---
name: monetization
description: When implementing in-app purchases, subscriptions, or Google Play Billing. Use when the user says "monetization," "billing," "in-app purchase," "subscription," "Play Billing," or "IAP."
metadata:
  version: 1.0.0
  platform: jetpack-compose
---

# Monetization

Google Play Billing Library 7+ is the only way to sell digital goods on Android. Every purchase must be acknowledged within 3 days or Google automatically refunds it. Use license testers for development.

## Dependencies

Add the Play Billing KTX library for coroutine-friendly APIs:

```kotlin
// build.gradle.kts
dependencies {
    implementation("com.android.billingclient:billing-ktx:7.1.1")
}
```

## BillingClient Setup

Create a single BillingClient instance and maintain the connection throughout the app's lifecycle. The connection can drop at any time, so always check and reconnect before making calls.

```kotlin
class BillingManager(private val context: Context) {

    private var billingClient: BillingClient = BillingClient.newBuilder(context)
        .setListener(::onPurchasesUpdated)
        .enablePendingPurchases(
            PendingPurchasesParams.newBuilder()
                .enableOneTimeProducts()
                .enablePrepaidPlans()
                .build()
        )
        .build()

    suspend fun connect(): Boolean {
        return suspendCoroutine { continuation ->
            billingClient.startConnection(object : BillingClientStateListener {
                override fun onBillingSetupFinished(result: BillingResult) {
                    continuation.resume(result.responseCode == BillingClient.BillingResponseCode.OK)
                }

                override fun onBillingServiceDisconnected() {
                    Timber.w("Billing service disconnected")
                }
            })
        }
    }

    private fun onPurchasesUpdated(result: BillingResult, purchases: List<Purchase>?) {
        when (result.responseCode) {
            BillingClient.BillingResponseCode.OK -> {
                purchases?.forEach { purchase ->
                    CoroutineScope(Dispatchers.IO).launch {
                        handlePurchase(purchase)
                    }
                }
            }
            BillingClient.BillingResponseCode.USER_CANCELED -> {
                Timber.d("User cancelled purchase")
            }
            else -> {
                Timber.e("Purchase failed: ${result.debugMessage}")
            }
        }
    }
}
```

## Query ProductDetails

Query product details to get current pricing, descriptions, and subscription offer tokens. Products must be configured in the Google Play Console first.

```kotlin
suspend fun queryProducts(): List<ProductDetails> {
    val params = QueryProductDetailsParams.newBuilder()
        .setProductList(
            listOf(
                QueryProductDetailsParams.Product.newBuilder()
                    .setProductId("premium_monthly")
                    .setProductType(BillingClient.ProductType.SUBS)
                    .build(),
                QueryProductDetailsParams.Product.newBuilder()
                    .setProductId("premium_yearly")
                    .setProductType(BillingClient.ProductType.SUBS)
                    .build(),
                QueryProductDetailsParams.Product.newBuilder()
                    .setProductId("remove_ads")
                    .setProductType(BillingClient.ProductType.INAPP)
                    .build()
            )
        )
        .build()

    val result = billingClient.queryProductDetails(params)
    return if (result.billingResult.responseCode == BillingClient.BillingResponseCode.OK) {
        result.productDetailsList.orEmpty()
    } else {
        Timber.e("Query failed: ${result.billingResult.debugMessage}")
        emptyList()
    }
}
```

## Launch Purchase Flow

The purchase flow requires an Activity context and an offer token for subscriptions.

```kotlin
fun launchPurchase(activity: Activity, productDetails: ProductDetails) {
    val offerToken = productDetails.subscriptionOfferDetails
        ?.firstOrNull()?.offerToken

    val productDetailsParams = BillingFlowParams.ProductDetailsParams.newBuilder()
        .setProductDetails(productDetails)
        .apply {
            offerToken?.let { setOfferToken(it) }
        }
        .build()

    val flowParams = BillingFlowParams.newBuilder()
        .setProductDetailsParamsList(listOf(productDetailsParams))
        .build()

    billingClient.launchBillingFlow(activity, flowParams)
}
```

For subscriptions, the offer token identifies which base plan and offer to apply. A single subscription product can have multiple base plans (monthly, yearly) and multiple offers (free trial, introductory price).

## Purchase Acknowledgment

Every purchase must be acknowledged within 3 days. Consumable purchases use `consumeAsync` instead of `acknowledgePurchase` -- consuming both acknowledges and makes the item available for repurchase.

```kotlin
private suspend fun handlePurchase(purchase: Purchase) {
    if (purchase.purchaseState != Purchase.PurchaseState.PURCHASED) return

    // Verify the purchase with your backend here

    if (!purchase.isAcknowledged) {
        val isSubscription = purchase.products.any { it.startsWith("premium") }

        if (isSubscription) {
            val params = AcknowledgePurchaseParams.newBuilder()
                .setPurchaseToken(purchase.purchaseToken)
                .build()
            val result = billingClient.acknowledgePurchase(params)
            if (result.responseCode == BillingClient.BillingResponseCode.OK) {
                Timber.d("Purchase acknowledged: ${purchase.products}")
            }
        } else {
            val params = ConsumeParams.newBuilder()
                .setPurchaseToken(purchase.purchaseToken)
                .build()
            val result = billingClient.consumePurchase(params)
            if (result.billingResult.responseCode == BillingClient.BillingResponseCode.OK) {
                Timber.d("Purchase consumed: ${purchase.products}")
            }
        }
    }
}
```

Failure to acknowledge results in an automatic refund after 3 days. This is the most common billing bug in production.

## Subscription Management

Query existing purchases on app launch to restore entitlements. This handles reinstalls, device switches, and purchases made on other devices.

```kotlin
suspend fun restorePurchases(): List<Purchase> {
    val subsParams = QueryPurchasesParams.newBuilder()
        .setProductType(BillingClient.ProductType.SUBS)
        .build()
    val inappParams = QueryPurchasesParams.newBuilder()
        .setProductType(BillingClient.ProductType.INAPP)
        .build()

    val subs = billingClient.queryPurchasesAsync(subsParams).purchasesList
    val inapp = billingClient.queryPurchasesAsync(inappParams).purchasesList

    return subs + inapp
}
```

Call this on every app launch and when the app returns to the foreground.

## PBL 7 Changes

Play Billing Library 7 introduced installment plans for subscriptions, allowing users to commit to an annual plan but pay monthly. It also requires `PendingPurchasesParams` to be set with explicit flags for which pending purchase types you support.

The `enablePendingPurchases()` call without parameters is deprecated. Use the builder pattern shown in the setup section above.

## Testing with License Testers

Add Google accounts as license testers in the Google Play Console under Setup > License Testing. License testers can:

- Make purchases without being charged
- Get shortened subscription renewal periods (5 minutes instead of a month)
- Test cancellation, renewal, and grace period flows

The app must be uploaded to at least the internal testing track for license testing to work. You cannot test billing with a locally installed debug APK alone -- the app must exist on Google Play.

## Play Billing Lab App

Google provides the Play Billing Lab app for testing billing integration on device. Install it from the Play Store on a test device to simulate purchase flows, verify configurations, and debug billing responses without needing a published app listing.

## Rules

- Always acknowledge purchases within 3 days -- unacknowledged purchases are automatically refunded
- Use `consumeAsync` for consumables, `acknowledgePurchase` for subscriptions and non-consumables
- Query purchases on every app launch and foreground return to restore entitlements
- Always check `billingClient.isReady` before making calls, and reconnect if needed
- Use license testers in Google Play Console for development testing
- Use offer tokens when launching subscription purchase flows
- Enable pending purchases with explicit type flags in PBL 7+
- Upload to at least internal testing track before testing billing flows
- Verify purchases server-side before granting entitlements in production
- Never cache purchase state locally as the sole source of truth -- always verify with the billing client
