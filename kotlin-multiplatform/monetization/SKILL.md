---
name: monetization
description: When implementing in-app purchases or subscriptions in KMP. Use when the user says "monetization," "RevenueCat," "in-app purchase," "subscription," "billing," or "StoreKit."
metadata:
  version: 1.0.0
  platform: kotlin-multiplatform
---

# Monetization

RevenueCat offers an official KMP SDK that wraps Google Play BillingClient on Android and StoreKit on iOS. It includes Compose Multiplatform paywall composables (`Paywall()` and `PaywallFooter()`) and shared entitlement checking. For apps that want to avoid a third-party service, an expect/actual interface pattern works for direct Play Billing and StoreKit 2 integration.

## RevenueCat KMP SDK

### Setup

```kotlin
// Dependencies
commonMain.dependencies {
    implementation("com.revenuecat.purchases:purchases-kmp-core:1.3.5+15.10.1")
    implementation("com.revenuecat.purchases:purchases-kmp-ui:1.3.5+15.10.1")      // Paywalls
    implementation("com.revenuecat.purchases:purchases-kmp-datetime:1.3.5+15.10.1")
    implementation("com.revenuecat.purchases:purchases-kmp-result:1.3.5+15.10.1")
}
```

### Initialization

```kotlin
// commonMain
object PurchaseManager {
    fun configure(apiKey: String) {
        Purchases.configure(apiKey) {
            appUserId = null  // Anonymous by default
        }
    }
}

// androidMain
class AndroidApp : Application() {
    override fun onCreate() {
        super.onCreate()
        PurchaseManager.configure("goog_your_api_key")
    }
}

// iosMain (called from Swift AppDelegate)
fun initializePurchases() {
    PurchaseManager.configure("appl_your_api_key")
}
```

### Shared Purchase Service

```kotlin
// commonMain
class PurchaseService {

    suspend fun getOfferings(): AppResult<Offerings> {
        return try {
            val offerings = Purchases.sharedInstance.awaitOfferings()
            AppResult.Success(offerings)
        } catch (e: PurchasesException) {
            AppResult.Error(e.toAppError())
        }
    }

    suspend fun purchase(packageToPurchase: Package): AppResult<PurchaseResult> {
        return try {
            val result = Purchases.sharedInstance.awaitPurchase(packageToPurchase)
            AppResult.Success(result)
        } catch (e: PurchasesException) {
            when (e.error.code) {
                PurchasesErrorCode.PurchaseCancelledError ->
                    AppResult.Error(AppError.PurchaseCancelled)
                else ->
                    AppResult.Error(e.toAppError())
            }
        }
    }

    suspend fun restorePurchases(): AppResult<CustomerInfo> {
        return try {
            val info = Purchases.sharedInstance.awaitRestore()
            AppResult.Success(info)
        } catch (e: PurchasesException) {
            AppResult.Error(e.toAppError())
        }
    }

    fun observeCustomerInfo(): Flow<CustomerInfo> {
        return Purchases.sharedInstance.customerInfoFlow
    }
}
```

### Shared Entitlement Checking

```kotlin
// commonMain
class EntitlementChecker(private val purchaseService: PurchaseService) {

    fun observeIsPremium(): Flow<Boolean> {
        return purchaseService.observeCustomerInfo().map { info ->
            info.entitlements["premium"]?.isActive == true
        }
    }

    suspend fun isPremium(): Boolean {
        return try {
            val info = Purchases.sharedInstance.awaitCustomerInfo()
            info.entitlements["premium"]?.isActive == true
        } catch (e: Exception) {
            false
        }
    }

    suspend fun hasEntitlement(id: String): Boolean {
        return try {
            val info = Purchases.sharedInstance.awaitCustomerInfo()
            info.entitlements[id]?.isActive == true
        } catch (e: Exception) {
            false
        }
    }
}
```

### Paywall Composables (Compose Multiplatform)

RevenueCat provides cross-platform paywall UI components.

```kotlin
// Full-screen paywall
@Composable
fun PaywallScreen(
    onDismiss: () -> Unit,
    onPurchaseComplete: () -> Unit
) {
    Paywall(
        options = PaywallOptions.Builder(
            dismissRequest = onDismiss
        ).setListener(
            object : PaywallListener {
                override fun onPurchaseCompleted(
                    customerInfo: CustomerInfo,
                    storeTransaction: StoreTransaction
                ) {
                    onPurchaseComplete()
                }
                override fun onRestoreCompleted(customerInfo: CustomerInfo) {
                    if (customerInfo.entitlements["premium"]?.isActive == true) {
                        onPurchaseComplete()
                    }
                }
            }
        ).build()
    )
}

// Paywall footer overlaid on custom content
@Composable
fun CustomPaywallScreen() {
    PaywallFooter(
        options = PaywallOptions.Builder(dismissRequest = {}).build()
    ) { footerPadding ->
        Column(modifier = Modifier.padding(bottom = footerPadding)) {
            Text("Premium Features", style = MaterialTheme.typography.headlineMedium)
            FeatureList()
        }
    }
}
```

### ViewModel Integration

```kotlin
class PaywallViewModel(
    private val purchaseService: PurchaseService,
    private val entitlementChecker: EntitlementChecker
) : ViewModel() {

    private val _uiState = MutableStateFlow(PaywallState())
    val uiState: StateFlow<PaywallState> = _uiState.asStateFlow()

    init {
        viewModelScope.launch {
            entitlementChecker.observeIsPremium().collect { isPremium ->
                _uiState.update { it.copy(isPremium = isPremium) }
            }
        }
    }

    fun loadOfferings() {
        viewModelScope.launch {
            _uiState.update { it.copy(isLoading = true) }
            purchaseService.getOfferings()
                .onSuccess { offerings ->
                    _uiState.update { it.copy(offerings = offerings, isLoading = false) }
                }
                .onError { error ->
                    _uiState.update { it.copy(error = error.message, isLoading = false) }
                }
        }
    }

    fun purchase(pkg: Package) {
        viewModelScope.launch {
            _uiState.update { it.copy(isPurchasing = true) }
            purchaseService.purchase(pkg)
                .onSuccess { _uiState.update { it.copy(isPurchasing = false) } }
                .onError { error ->
                    _uiState.update { it.copy(isPurchasing = false, error = error.message) }
                }
        }
    }
}

data class PaywallState(
    val isPremium: Boolean = false,
    val offerings: Offerings? = null,
    val isLoading: Boolean = false,
    val isPurchasing: Boolean = false,
    val error: String? = null
)
```

## Feature Gating in Common Code

```kotlin
// commonMain
class FeatureGate(private val entitlementChecker: EntitlementChecker) {
    suspend fun canAccess(feature: Feature): Boolean {
        return when (feature) {
            Feature.BASIC_SCAN -> true
            Feature.UNLIMITED_SCANS -> entitlementChecker.isPremium()
            Feature.EXPORT -> entitlementChecker.isPremium()
            Feature.HISTORY -> entitlementChecker.hasEntitlement("history")
            Feature.AD_FREE -> entitlementChecker.isPremium()
        }
    }

    fun observeAccess(feature: Feature): Flow<Boolean> {
        return when (feature) {
            Feature.BASIC_SCAN -> flowOf(true)
            else -> entitlementChecker.observeIsPremium()
        }
    }
}

enum class Feature {
    BASIC_SCAN, UNLIMITED_SCANS, EXPORT, HISTORY, AD_FREE
}
```

### Usage Limits for Free Tier

```kotlin
class UsageLimiter(
    private val featureGate: FeatureGate,
    private val usageStore: DataStore<Preferences>
) {
    suspend fun canUseFeature(feature: Feature): Boolean {
        if (featureGate.canAccess(feature)) return true

        val usageCount = usageStore.data.first()[intPreferencesKey("${feature.name}_count")] ?: 0
        return usageCount < getFreeLimit(feature)
    }

    suspend fun recordUsage(feature: Feature) {
        usageStore.edit { prefs ->
            val key = intPreferencesKey("${feature.name}_count")
            prefs[key] = (prefs[key] ?: 0) + 1
        }
    }

    private fun getFreeLimit(feature: Feature): Int = when (feature) {
        Feature.BASIC_SCAN -> Int.MAX_VALUE
        Feature.UNLIMITED_SCANS -> 3
        Feature.EXPORT -> 1
        Feature.HISTORY -> 5
        Feature.AD_FREE -> 0
    }
}
```

## Direct Platform Billing (Without RevenueCat)

For apps that want to avoid a third-party dependency, use an expect/actual interface:

```kotlin
// commonMain
interface BillingService {
    suspend fun getProducts(productIds: List<String>): List<Product>
    suspend fun purchase(product: Product): PurchaseResult
    suspend fun restorePurchases(): List<Purchase>
    fun observePurchases(): Flow<List<Purchase>>
}

data class Product(
    val id: String,
    val title: String,
    val description: String,
    val price: String,
    val priceAmountMicros: Long,
    val currencyCode: String,
    val type: ProductType
)

enum class ProductType { SUBSCRIPTION, ONE_TIME }

// androidMain -- Google Play Billing
class AndroidBillingService(private val context: Context) : BillingService {
    private val billingClient = BillingClient.newBuilder(context)
        .setListener { billingResult, purchases -> /* handle */ }
        .enablePendingPurchases()
        .build()

    override suspend fun getProducts(productIds: List<String>): List<Product> {
        val params = QueryProductDetailsParams.newBuilder()
            .setProductList(productIds.map {
                QueryProductDetailsParams.Product.newBuilder()
                    .setProductId(it)
                    .setProductType(BillingClient.ProductType.SUBS)
                    .build()
            })
            .build()
        val result = billingClient.queryProductDetails(params)
        return result.productDetailsList?.map { it.toProduct() } ?: emptyList()
    }
    // ... purchase, restore implementations
}

// iosMain -- StoreKit 2
class IOSBillingService : BillingService {
    override suspend fun getProducts(productIds: List<String>): List<Product> {
        // Use StoreKit 2 via Kotlin/Native bridging
    }
    // ... purchase, restore implementations
}
```

## Rules

- Use RevenueCat for most apps -- it handles receipt validation, entitlements, and analytics across both stores
- Share entitlement checking in common code -- one source of truth for premium status
- Share feature gating logic in common code -- consistent behavior across platforms
- Use Compose Multiplatform paywalls (`Paywall()` / `PaywallFooter()`) for a single paywall UI on both platforms
- Always implement restore purchases -- this is an App Store requirement
- Test with sandbox accounts on both platforms before releasing
- Track paywall impressions and conversion rates -- A/B test paywall designs via RevenueCat's dashboard
- Use the expect/actual BillingService pattern only when you have a strong reason to avoid RevenueCat
