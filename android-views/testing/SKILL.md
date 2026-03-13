---
name: Testing
description: >
  Use when writing unit tests, integration tests, UI tests, or setting up test infrastructure
  for Android Views apps. Triggers: unit test, junit, espresso, ui test, mockk, hilt testing,
  turbine, flow testing, fragment testing, robolectric, idling resources, test rule.
metadata:
  version: "1.0"
  platform: android-views
  category: testing
---

# Testing — Android Views

## ViewModel Unit Tests (Coroutines + Flow)

```kotlin
// MainDispatcherRule — replaces Dispatchers.Main with test dispatcher
@OptIn(ExperimentalCoroutinesApi::class)
class MainDispatcherRule(
    private val dispatcher: TestCoroutineDispatcher = TestCoroutineDispatcher()
) : TestWatcher() {
    override fun starting(description: Description) {
        Dispatchers.setMain(dispatcher)
    }
    override fun finished(description: Description) {
        Dispatchers.resetMain()
        dispatcher.cleanupTestCoroutines()
    }
}

// ViewModel test
@OptIn(ExperimentalCoroutinesApi::class)
class HomeViewModelTest {
    @get:Rule val mainDispatcherRule = MainDispatcherRule()

    private val userRepository = mockk<UserRepository>()
    private lateinit var viewModel: HomeViewModel

    @Before
    fun setup() {
        viewModel = HomeViewModel(userRepository)
    }

    @Test
    fun `loads users successfully`() = runTest {
        val users = listOf(User(id = "1", name = "Alice"))
        coEvery { userRepository.getUsers() } returns Result.success(users)

        viewModel.loadUsers()

        val state = viewModel.uiState.value
        assertIs<HomeUiState.Success>(state)
        assertEquals(users, state.users)
    }

    @Test
    fun `emits error state on failure`() = runTest {
        coEvery { userRepository.getUsers() } returns Result.failure(IOException("Network error"))

        viewModel.loadUsers()

        assertIs<HomeUiState.Error>(viewModel.uiState.value)
    }
}
```

## Turbine — Testing Flows

```kotlin
@Test
fun `state updates sequentially`() = runTest {
    coEvery { userRepository.getUsers() } returns Result.success(emptyList())

    viewModel.uiState.test {
        assertEquals(HomeUiState.Loading, awaitItem())
        viewModel.loadUsers()
        assertIs<HomeUiState.Success>(awaitItem())
        cancelAndIgnoreRemainingEvents()
    }
}
```

## MockK Patterns

```kotlin
// Basic mock
val repo = mockk<UserRepository>()
coEvery { repo.getUser(any()) } returns User(id = "1", name = "Alice")

// Verify interactions
coVerify(exactly = 1) { repo.getUser("1") }
coVerify { repo wasNot Called }  // check nothing called

// Slot capture
val slot = slot<String>()
coEvery { repo.getUser(capture(slot)) } returns mockUser
viewModel.loadUser("42")
assertEquals("42", slot.captured)

// Spy on real object
val realRepo = UserRepositoryImpl(db)
val spy = spyk(realRepo)
coEvery { spy.getUser("invalid") } throws IllegalArgumentException()
```

## Hilt Testing

```kotlin
@HiltAndroidTest
@RunWith(AndroidJUnit4::class)
class HomeFragmentTest {
    @get:Rule(order = 0) val hiltRule = HiltAndroidRule(this)
    @get:Rule(order = 1) val activityScenarioRule = ActivityScenarioRule(MainActivity::class.java)

    @BindValue @JvmField
    val userRepository: UserRepository = mockk()

    @Before
    fun setup() {
        hiltRule.inject()
        coEvery { userRepository.getUsers() } returns Result.success(fakeUsers)
    }

    @Test
    fun displaysUserList() {
        onView(withId(R.id.recyclerView))
            .check(matches(isDisplayed()))
        onView(withText("Alice"))
            .check(matches(isDisplayed()))
    }
}

// HiltTestApplication needed in androidTest/
@CustomTestApplication(BaseApplication::class)
interface HiltTestApplication
```

## Fragment Testing in Isolation

```kotlin
@Test
fun fragmentDisplaysContent() {
    val scenario = launchFragmentInHiltContainer<HomeFragment> {
        // configure fragment before launch
    }

    onView(withId(R.id.titleTextView))
        .check(matches(withText("Hello")))

    scenario.onFragment { fragment ->
        assertNotNull(fragment.view)
    }
}

// Helper for Hilt + Fragment scenario
inline fun <reified T : Fragment> launchFragmentInHiltContainer(
    fragmentArgs: Bundle? = null,
    crossinline action: T.() -> Unit = {},
): FragmentScenario<T> {
    return launchFragmentInContainer(fragmentArgs, R.style.Theme_App) {
        (this as T).apply { action() }
    }
}
```

## Espresso — RecyclerView

```kotlin
@Test
fun clickingItemNavigatesToDetail() {
    onView(withId(R.id.recyclerView))
        .perform(
            RecyclerViewActions.actionOnItemAtPosition<RecyclerView.ViewHolder>(0, click())
        )

    onView(withId(R.id.detailLayout))
        .check(matches(isDisplayed()))
}

@Test
fun recyclerViewHasExpectedItemCount() {
    onView(withId(R.id.recyclerView))
        .check(matches(hasChildCount(3)))
}

// Custom matcher for item content
fun withItemText(text: String): Matcher<View> = object : TypeSafeMatcher<View>() {
    override fun describeTo(description: Description) {
        description.appendText("has item with text $text")
    }
    override fun matchesSafely(view: View): Boolean {
        val rv = view as? RecyclerView ?: return false
        return (0 until rv.adapter!!.itemCount).any { i ->
            val vh = rv.findViewHolderForAdapterPosition(i)
            vh?.itemView?.findViewById<TextView>(R.id.itemTitle)?.text == text
        }
    }
}
```

## Idling Resources

```kotlin
// Register in test setup to wait for async operations
class NetworkIdlingResource : IdlingResource {
    private var callback: IdlingResource.ResourceCallback? = null
    private var isIdle = true

    override fun getName() = "NetworkIdlingResource"
    override fun isIdleNow() = isIdle
    override fun registerIdleTransitionCallback(callback: IdlingResource.ResourceCallback) {
        this.callback = callback
    }

    fun setIdle(idle: Boolean) {
        isIdle = idle
        if (idle) callback?.onTransitionToIdle()
    }
}

// In test
@Before
fun registerIdlingResource() {
    IdlingRegistry.getInstance().register(networkIdlingResource)
}

@After
fun unregisterIdlingResource() {
    IdlingRegistry.getInstance().unregister(networkIdlingResource)
}
```

## Robolectric — Fast Unit Tests Without Device

```kotlin
@RunWith(RobolectricTestRunner::class)
@Config(sdk = [33])
class UserAdapterTest {
    @Test
    fun `adapter displays correct item count`() {
        val context = ApplicationProvider.getApplicationContext<Context>()
        val adapter = UserAdapter(emptyList())

        assertEquals(0, adapter.itemCount)

        adapter.submitList(listOf(fakeUser))
        assertEquals(1, adapter.itemCount)
    }
}
```

## Rules

- **DO** use `MainDispatcherRule` in every ViewModel test that uses coroutines
- **DO** use Turbine for testing Flows — `awaitItem()` is far cleaner than `collect` in tests
- **DO** use `@BindValue` in Hilt tests to replace real dependencies with mocks
- **DO** use `launchFragmentInContainer` for fragment tests — avoids full activity setup
- **DO** unregister `IdlingResource` in `@After` — leaked resources cause flaky tests
- **DON'T** use `Thread.sleep()` to wait for async operations — use IdlingResource or Turbine
- **DON'T** test implementation details — test state and observable behavior
- **DON'T** call `viewModel.someMethod()` without `runTest` when it launches coroutines
