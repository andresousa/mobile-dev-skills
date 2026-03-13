---
name: Monetization
description: >
  Use when implementing in-app purchases, subscriptions, one-time products, paywalls,
  or feature gating in Android Views apps. Triggers: billing, in-app purchase, subscription,
  play billing, revenue cat, paywall, premium, entitlement, restore purchase, google play.
metadata:
  version: "1.0"
  platform: android-views
  category: monetization
---

# Monetization — Android Views

## Play Billing Library 7

```kotlin
// build.gradle.kts
implementation("com.android.billingclient:billing-ktx:7.0.0")
```

## BillingRepository

```kotlin
@Singleton
class BillingRepository @Inject constructor(
    @ApplicationContext private val context: Context,
) {
    private val _isPremium = MutableStateFlow(false)
    val isPremium = _isPremium.asStateFlow()

    private var billingClient: BillingClient? = null

    fun initialize(lifecycleOwner: LifecycleOwner) {
        billingClient = BillingClient.newBuilder(context)
            .setListener(purchasesUpdatedListener)
            .enablePendingPurchases(PendingPurchasesParams.newBuilder().enableOneTimeProducts().build())
            .build()

        billingClient?.startConnection(object : BillingClientStateListener {
            override fun onBillingSetupFinished(result: BillingResult) {
                if (result.responseCode == BillingClient.BillingResponseCode.OK) {
                    queryPurchases()
                }
            }
            override fun onBillingServiceDisconnected() {
                // Retry connection
            }
        })
    }

    private val purchasesUpdatedListener = PurchasesUpdatedListener { result, purchases ->
        if (result.responseCode == BillingClient.BillingResponseCode.OK && purchases != null) {
            purchases.forEach { purchase ->
                if (purchase.purchaseState == Purchase.PurchaseState.PURCHASED) {
                    acknowledgePurchase(purchase)
                    _isPremium.value = true
                }
            }
        }
    }

    suspend fun queryProducts(productIds: List<String>): List<ProductDetails> {
        val params = QueryProductDetailsParams.newBuilder()
            .setProductList(productIds.map {
                QueryProductDetailsParams.Product.newBuilder()
                    .setProductId(it)
                    .setProductType(BillingClient.ProductType.SUBS)
                    .build()
            })
            .build()

        val result = billingClient?.queryProductDetails(params)
        return result?.productDetailsList ?: emptyList()
    }

    fun launchPurchaseFlow(activity: Activity, productDetails: ProductDetails) {
        val offerToken = productDetails.subscriptionOfferDetails
            ?.firstOrNull()?.offerToken ?: return

        val billingFlowParams = BillingFlowParams.newBuilder()
            .setProductDetailsParamsList(
                listOf(
                    BillingFlowParams.ProductDetailsParams.newBuilder()
                        .setProductDetails(productDetails)
                        .setOfferToken(offerToken)
                        .build()
                )
            )
            .build()

        billingClient?.launchBillingFlow(activity, billingFlowParams)
    }

    private fun queryPurchases() {
        billingClient?.queryPurchasesAsync(
            QueryPurchasesParams.newBuilder()
                .setProductType(BillingClient.ProductType.SUBS)
                .build()
        ) { _, purchases ->
            _isPremium.value = purchases.any { it.purchaseState == Purchase.PurchaseState.PURCHASED }
        }
    }

    private fun acknowledgePurchase(purchase: Purchase) {
        if (purchase.isAcknowledged) return
        val params = AcknowledgePurchaseParams.newBuilder()
            .setPurchaseToken(purchase.purchaseToken)
            .build()
        billingClient?.acknowledgePurchase(params) {}
    }
}
```

## PaywallFragment

```kotlin
class PaywallFragment : Fragment() {
    private lateinit var binding: FragmentPaywallBinding
    private val viewModel: PaywallViewModel by viewModels()

    override fun onViewCreated(view: View, savedInstanceState: Bundle?) {
        super.onViewCreated(view, savedInstanceState)

        viewLifecycleOwner.lifecycleScope.launch {
            viewLifecycleOwner.repeatOnLifecycle(Lifecycle.State.STARTED) {
                viewModel.uiState.collect { state ->
                    when (state) {
                        is PaywallUiState.Loading -> showLoading()
                        is PaywallUiState.Products -> showProducts(state.products)
                        is PaywallUiState.Purchased -> navigateToHome()
                        is PaywallUiState.Error -> showError(state.message)
                    }
                }
            }
        }

        binding.btnSubscribe.setOnClickListener {
            viewModel.purchase(requireActivity())
        }

        binding.tvRestore.setOnClickListener {
            viewModel.restorePurchases()
        }
    }

    private fun showProducts(products: List<ProductDetails>) {
        binding.tvPrice.text = products.firstOrNull()
            ?.subscriptionOfferDetails
            ?.firstOrNull()
            ?.pricingPhases
            ?.pricingPhaseList
            ?.lastOrNull()
            ?.formattedPrice ?: ""
    }
}
```

## PaywallViewModel

```kotlin
@HiltViewModel
class PaywallViewModel @Inject constructor(
    private val billingRepository: BillingRepository,
) : ViewModel() {
    private val _uiState = MutableStateFlow<PaywallUiState>(PaywallUiState.Loading)
    val uiState = _uiState.asStateFlow()

    private var selectedProduct: ProductDetails? = null

    init {
        loadProducts()
    }

    private fun loadProducts() {
        viewModelScope.launch {
            val products = billingRepository.queryProducts(listOf("premium_monthly", "premium_yearly"))
            selectedProduct = products.firstOrNull()
            _uiState.value = if (products.isEmpty()) {
                PaywallUiState.Error("Products unavailable")
            } else {
                PaywallUiState.Products(products)
            }
        }
    }

    fun purchase(activity: Activity) {
        val product = selectedProduct ?: return
        billingRepository.launchPurchaseFlow(activity, product)
    }

    fun restorePurchases() {
        viewModelScope.launch {
            billingRepository.queryPurchases()
        }
    }
}

sealed class PaywallUiState {
    object Loading : PaywallUiState()
    data class Products(val products: List<ProductDetails>) : PaywallUiState()
    object Purchased : PaywallUiState()
    data class Error(val message: String) : PaywallUiState()
}
```

## Feature Gating

```kotlin
// In any Fragment/Activity
viewLifecycleOwner.lifecycleScope.launch {
    billingRepository.isPremium.collect { isPremium ->
        binding.premiumFeature.isVisible = isPremium
        binding.paywallBanner.isVisible = !isPremium
    }
}
```

## Rules

- **DO** acknowledge purchases immediately — unacknowledged purchases are refunded after 3 days
- **DO** query purchases on every `BillingClient` connection — don't rely on cached state
- **DO** handle `ITEM_ALREADY_OWNED` response — user may have purchased on another device
- **DO** use `queryPurchasesAsync` not the deprecated `queryPurchases` (blocking)
- **DON'T** block the main thread waiting for billing responses — use callbacks/coroutines
- **DON'T** grant premium access before acknowledging — verify purchase state first
- **DON'T** hardcode product IDs in multiple places — use a constants object
