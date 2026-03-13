---
name: testing
description: When writing tests for Compose UI, ViewModels, or Flows. Use when the user says "test," "ComposeTestRule," "Roborazzi," "screenshot test," "Turbine," "Flow test," or "UI test."
metadata:
  version: 1.0.0
  platform: jetpack-compose
---

# Testing

Compose UI testing, ViewModel testing with Turbine, screenshot testing with Roborazzi, and Hilt test setup.

## Compose UI Testing

### Setup

```kotlin
// Add dependencies:
// testImplementation("junit:junit:4.13.2")
// androidTestImplementation("androidx.compose.ui:ui-test-junit4")
// debugImplementation("androidx.compose.ui:ui-test-manifest")
```

### Basic Test Structure

```kotlin
class LoginScreenTest {

    @get:Rule
    val composeTestRule = createComposeRule()

    @Test
    fun loginButton_disabledWhenFieldsEmpty() {
        composeTestRule.setContent {
            MyAppTheme {
                LoginContent(
                    uiState = LoginViewModel.UiState(),
                    onEvent = {}
                )
            }
        }

        composeTestRule
            .onNodeWithText("Log In")
            .assertIsDisplayed()
            .assertIsNotEnabled()
    }

    @Test
    fun loginButton_enabledWhenFieldsFilled() {
        composeTestRule.setContent {
            MyAppTheme {
                LoginContent(
                    uiState = LoginViewModel.UiState(
                        email = "user@example.com",
                        password = "password123"
                    ),
                    onEvent = {}
                )
            }
        }

        composeTestRule
            .onNodeWithText("Log In")
            .assertIsEnabled()
    }

    @Test
    fun emailField_updatesOnInput() {
        var lastEvent: LoginViewModel.UiEvent? = null

        composeTestRule.setContent {
            MyAppTheme {
                LoginContent(
                    uiState = LoginViewModel.UiState(),
                    onEvent = { lastEvent = it }
                )
            }
        }

        composeTestRule
            .onNodeWithText("Email")
            .performTextInput("test@example.com")

        assert(lastEvent is LoginViewModel.UiEvent.EmailChanged)
    }
}
```

### Key Finders

| Finder | Usage |
|--------|-------|
| `onNodeWithText("Submit")` | Find by visible text |
| `onNodeWithTag("email_field")` | Find by `Modifier.testTag()` |
| `onNodeWithContentDescription("Close")` | Find by accessibility label |
| `onAllNodesWithText("Item")` | Find all matching nodes |
| `onNode(hasText("A") and hasClickAction())` | Combine matchers |

### Key Assertions

| Assertion | What it checks |
|-----------|---------------|
| `assertIsDisplayed()` | Node is visible on screen |
| `assertIsNotDisplayed()` | Node exists but is not visible |
| `assertDoesNotExist()` | Node is not in the tree at all |
| `assertIsEnabled()` | Node is interactive |
| `assertIsNotEnabled()` | Node is disabled |
| `assertTextEquals("Hello")` | Exact text match |
| `assertTextContains("Hel")` | Partial text match |
| `assertIsOn()` / `assertIsOff()` | Toggle state (switches, checkboxes) |

### Key Actions

| Action | What it does |
|--------|-------------|
| `performClick()` | Tap the node |
| `performTextInput("text")` | Type into a text field |
| `performTextClearance()` | Clear text field |
| `performScrollTo()` | Scroll until node is visible |
| `performTouchInput { swipeLeft() }` | Gesture input |

### Testing Lists

```kotlin
@Test
fun itemList_displaysAllItems() {
    val items = listOf(Item("1", "First"), Item("2", "Second"), Item("3", "Third"))

    composeTestRule.setContent {
        MyAppTheme {
            ItemList(items = items)
        }
    }

    composeTestRule.onNodeWithText("First").assertIsDisplayed()
    composeTestRule.onNodeWithText("Second").assertIsDisplayed()
    composeTestRule.onNodeWithText("Third").assertIsDisplayed()
}
```

### Waiting for Async State

```kotlin
@Test
fun loadingIndicator_showsDuringFetch() {
    composeTestRule.setContent {
        MyAppTheme {
            HomeContent(uiState = HomeViewModel.UiState(isLoading = true))
        }
    }

    composeTestRule
        .onNodeWithTag("loading_indicator")
        .assertIsDisplayed()
}

// For animations or delayed content
composeTestRule.waitUntil(timeoutMillis = 5000) {
    composeTestRule.onAllNodesWithText("Loaded").fetchSemanticsNodes().isNotEmpty()
}
```

## Robolectric for JVM Tests

Run Compose UI tests on the JVM without an emulator using Robolectric:

```kotlin
// testImplementation("org.robolectric:robolectric:4.14.1")
// testImplementation("androidx.compose.ui:ui-test-junit4")

@RunWith(RobolectricTestRunner::class)
@Config(sdk = [34])
class HomeScreenRobolectricTest {

    @get:Rule
    val composeTestRule = createComposeRule()

    @Test
    fun homeScreen_displaysTitle() {
        composeTestRule.setContent {
            MyAppTheme {
                HomeContent(uiState = HomeViewModel.UiState(title = "Welcome"))
            }
        }

        composeTestRule.onNodeWithText("Welcome").assertIsDisplayed()
    }
}
```

Robolectric tests run in the `test` source set (not `androidTest`), so they execute as part of `./gradlew test` and run in CI without an emulator.

## Roborazzi -- Screenshot Testing

Capture and compare screenshots to catch visual regressions:

```kotlin
// testImplementation("io.github.takahirom.roborazzi:roborazzi:1.32.2")
// testImplementation("io.github.takahirom.roborazzi:roborazzi-compose:1.32.2")

@RunWith(RobolectricTestRunner::class)
@GraphicsMode(GraphicsMode.Mode.NATIVE)
@Config(sdk = [34], qualifiers = "w400dp-h800dp-xxhdpi")
class HomeScreenScreenshotTest {

    @get:Rule
    val composeTestRule = createComposeRule()

    @Test
    fun homeScreen_defaultState() {
        composeTestRule.setContent {
            MyAppTheme {
                HomeContent(uiState = HomeViewModel.UiState(title = "Welcome"))
            }
        }

        composeTestRule
            .onRoot()
            .captureRoboImage("src/test/snapshots/HomeScreen_default.png")
    }

    @Test
    fun homeScreen_loadingState() {
        composeTestRule.setContent {
            MyAppTheme {
                HomeContent(uiState = HomeViewModel.UiState(isLoading = true))
            }
        }

        composeTestRule
            .onRoot()
            .captureRoboImage("src/test/snapshots/HomeScreen_loading.png")
    }
}
```

Gradle commands for Roborazzi:

```bash
# Record new baseline screenshots
./gradlew recordRoborazziDebug

# Compare against baselines (fails on diff)
./gradlew verifyRoborazziDebug

# Compare and generate diff images without failing
./gradlew compareRoborazziDebug
```

## Turbine -- Flow Testing

Test StateFlow emissions from ViewModels:

```kotlin
// testImplementation("app.cash.turbine:turbine:1.2.0")
// testImplementation("org.jetbrains.kotlinx:kotlinx-coroutines-test:1.9.0")

@OptIn(ExperimentalCoroutinesApi::class)
class SearchViewModelTest {

    @get:Rule
    val mainDispatcherRule = MainDispatcherRule()

    private lateinit var viewModel: SearchViewModel
    private val fakeSearchUseCase = FakeSearchUseCase()

    @Before
    fun setup() {
        viewModel = SearchViewModel(fakeSearchUseCase)
    }

    @Test
    fun `search emits loading then results`() = runTest {
        fakeSearchUseCase.result = Result.success(listOf(Item("1", "Kotlin")))

        viewModel.uiState.test {
            // Initial state
            val initial = awaitItem()
            assertEquals(false, initial.isLoading)
            assertEquals(emptyList<Item>(), initial.results)

            // Trigger search
            viewModel.onQueryChange("Kotlin")
            viewModel.search()

            // Loading state
            val loading = awaitItem()  // query update
            val loading2 = awaitItem() // isLoading = true
            assertEquals(true, loading2.isLoading)

            // Results
            val result = awaitItem()
            assertEquals(false, result.isLoading)
            assertEquals(1, result.results.size)
            assertEquals("Kotlin", result.results.first().name)

            cancelAndIgnoreRemainingEvents()
        }
    }

    @Test
    fun `search emits error on failure`() = runTest {
        fakeSearchUseCase.result = Result.failure(Exception("Network error"))

        viewModel.uiState.test {
            awaitItem() // initial

            viewModel.onQueryChange("test")
            viewModel.search()

            awaitItem() // query update
            awaitItem() // loading

            val errorState = awaitItem()
            assertEquals("Network error", errorState.error)
            assertEquals(false, errorState.isLoading)

            cancelAndIgnoreRemainingEvents()
        }
    }
}
```

### MainDispatcherRule

Replace `Dispatchers.Main` with a test dispatcher:

```kotlin
@OptIn(ExperimentalCoroutinesApi::class)
class MainDispatcherRule(
    private val testDispatcher: TestDispatcher = UnconfinedTestDispatcher()
) : TestWatcher() {
    override fun starting(description: Description) {
        Dispatchers.setMain(testDispatcher)
    }
    override fun finished(description: Description) {
        Dispatchers.resetMain()
    }
}
```

## Hilt Testing

### Setup

```kotlin
// testImplementation("com.google.dagger:hilt-android-testing:2.53.1")
// kspTest("com.google.dagger:hilt-android-compiler:2.53.1")

@HiltAndroidTest
@RunWith(RobolectricTestRunner::class)
@Config(application = HiltTestApplication::class)
class HomeScreenIntegrationTest {

    @get:Rule(order = 0)
    val hiltRule = HiltAndroidRule(this)

    @get:Rule(order = 1)
    val composeTestRule = createComposeRule()

    @BindValue
    val fakeRepository: ItemRepository = FakeItemRepository()

    @Before
    fun setup() {
        hiltRule.inject()
    }

    @Test
    fun homeScreen_displaysItemsFromRepository() {
        (fakeRepository as FakeItemRepository).items = listOf(
            Item("1", "First Item"),
            Item("2", "Second Item")
        )

        composeTestRule.setContent {
            MyAppTheme {
                HomeScreen()  // Uses hiltViewModel() which gets the fake repository
            }
        }

        composeTestRule.onNodeWithText("First Item").assertIsDisplayed()
        composeTestRule.onNodeWithText("Second Item").assertIsDisplayed()
    }
}
```

### Replacing Modules

Use `@UninstallModules` to remove production modules and `@BindValue` to provide fakes:

```kotlin
@HiltAndroidTest
@UninstallModules(NetworkModule::class)
class OfflineTest {

    @Module
    @InstallIn(SingletonComponent::class)
    object FakeNetworkModule {
        @Provides
        @Singleton
        fun provideApiService(): ApiService = FakeApiService()
    }

    // ...
}
```

## Test Organization

```
app/
  src/
    test/                           # JVM tests (./gradlew test)
      kotlin/
        viewmodel/                  # ViewModel + Turbine tests
        screenshot/                 # Roborazzi tests
        ui/                         # Compose + Robolectric tests
      snapshots/                    # Roborazzi baseline images
    androidTest/                    # Instrumented tests (./gradlew connectedAndroidTest)
      kotlin/
        ui/                         # On-device Compose UI tests
        integration/                # Hilt integration tests
```

## Rules

- Test the stateless composable (the `Content` function), not the stateful wrapper that owns the ViewModel -- this avoids ViewModel setup in UI tests
- Use `Modifier.testTag()` for nodes that have no visible text or content description -- avoid over-tagging
- Use Robolectric for fast JVM-based UI tests; reserve instrumented tests for features that require a real device (camera, sensors, biometrics)
- Use Turbine for testing StateFlow emissions -- do not collect into a list manually
- Always provide `MainDispatcherRule` in ViewModel tests to replace `Dispatchers.Main`
- Use `@BindValue` for simple fakes and `@UninstallModules` when replacing an entire Hilt module
- Run `recordRoborazziDebug` to update baselines and `verifyRoborazziDebug` in CI to catch regressions
- Keep screenshot tests deterministic by pinning SDK version, screen density, and locale in `@Config`
- Use `cancelAndIgnoreRemainingEvents()` at the end of Turbine test blocks to avoid timeout failures from unconsumed emissions
