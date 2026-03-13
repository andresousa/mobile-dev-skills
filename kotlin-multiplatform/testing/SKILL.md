---
name: testing
description: When writing tests for shared KMP code. Use when the user says "test," "kotlin.test," "Turbine," "runTest," "commonTest," or "shared test."
metadata:
  version: 1.0.0
  platform: kotlin-multiplatform
---

# Testing

Write tests once in `commonTest` and they run on all platforms. Use kotlin.test as the framework, Turbine for Flow assertions, and runTest for coroutine testing with virtual time.

## Setup

```kotlin
// shared/build.gradle.kts
kotlin {
    sourceSets {
        commonTest.dependencies {
            implementation(kotlin("test"))
            implementation("org.jetbrains.kotlinx:kotlinx-coroutines-test:1.9.0")
            implementation("app.cash.turbine:turbine:1.2.0")
            implementation("io.insert-koin:koin-test:4.0.2")
        }
    }
}
```

## Basic Shared Tests with kotlin.test

```kotlin
// commonTest/kotlin/domain/GetItemsUseCaseTest.kt
class GetItemsUseCaseTest {

    @Test
    fun `returns items when repository succeeds`() = runTest {
        val fakeRepo = FakeItemRepository(
            items = listOf(Item("1", "Item 1"), Item("2", "Item 2"))
        )
        val useCase = GetItemsUseCase(fakeRepo)

        val result = useCase()

        assertTrue(result.isSuccess)
        assertEquals(2, result.getOrNull()?.size)
    }

    @Test
    fun `returns failure when repository throws`() = runTest {
        val fakeRepo = FakeItemRepository(error = RuntimeException("Network error"))
        val useCase = GetItemsUseCase(fakeRepo)

        val result = useCase()

        assertTrue(result.isFailure)
        assertEquals("Network error", result.exceptionOrNull()?.message)
    }
}
```

## Coroutine Testing with runTest

`runTest` provides virtual time advancement, so tests complete instantly even when the code under test uses delays.

```kotlin
class UserViewModelTest {

    @Test
    fun `loadUser updates state correctly`() = runTest {
        val fakeRepo = FakeUserRepository(user = User("1", "John"))
        val viewModel = UserViewModel(fakeRepo)

        viewModel.loadUser("1")
        advanceUntilIdle()

        val state = viewModel.uiState.value
        assertFalse(state.isLoading)
        assertEquals("John", state.user?.name)
        assertNull(state.error)
    }

    @Test
    fun `loadUser handles error`() = runTest {
        val fakeRepo = FakeUserRepository(error = Exception("Not found"))
        val viewModel = UserViewModel(fakeRepo)

        viewModel.loadUser("1")
        advanceUntilIdle()

        val state = viewModel.uiState.value
        assertFalse(state.isLoading)
        assertNull(state.user)
        assertEquals("Not found", state.error)
    }
}
```

## Flow Testing with Turbine

Turbine is the standard library for testing Kotlin Flows. It handles timing, cancellation, and assertion ordering correctly.

```kotlin
class ItemListViewModelTest {

    @Test
    fun `state flow emits loading then success`() = runTest {
        val fakeRepo = FakeItemRepository(
            items = listOf(Item("1", "Test")),
            delay = 100
        )
        val viewModel = ItemListViewModel(fakeRepo)

        viewModel.uiState.test {
            // Initial state
            assertEquals(ItemListState(), awaitItem())

            // Trigger loading
            viewModel.loadItems()

            // Loading state
            val loading = awaitItem()
            assertTrue(loading.isLoading)

            // Success state
            val success = awaitItem()
            assertFalse(success.isLoading)
            assertEquals(1, success.items.size)

            cancelAndIgnoreRemainingEvents()
        }
    }

    @Test
    fun `events flow emits navigation event`() = runTest {
        val viewModel = ItemListViewModel(FakeItemRepository())

        viewModel.events.test {
            viewModel.onItemClick("123")

            val event = awaitItem()
            assertIs<ItemListEvent.NavigateToDetail>(event)
            assertEquals("123", event.id)

            cancelAndIgnoreRemainingEvents()
        }
    }

    @Test
    fun `shared flow emits no extra events`() = runTest {
        val viewModel = ItemListViewModel(FakeItemRepository())

        viewModel.events.test {
            viewModel.triggerEvent()
            assertIs<ItemListEvent.ShowToast>(awaitItem())
            expectNoEvents()  // Verify no unexpected emissions
        }
    }
}
```

## Fakes Over Mocks

Build explicit fakes rather than relying on mocking libraries. Fakes work across all KMP platforms and make test behavior transparent.

```kotlin
// commonTest/kotlin/fakes/FakeUserRepository.kt
class FakeUserRepository(
    private val user: User? = null,
    private val users: List<User> = emptyList(),
    private val error: Exception? = null,
    private val delay: Long = 0
) : UserRepository {

    var getUserCallCount = 0
        private set
    var lastRequestedId: String? = null
        private set

    override suspend fun getUser(id: String): Result<User> {
        getUserCallCount++
        lastRequestedId = id
        if (delay > 0) delay(delay)
        return if (error != null) {
            Result.failure(error)
        } else {
            Result.success(user ?: throw IllegalStateException("No user configured"))
        }
    }

    override suspend fun getUsers(): Result<List<User>> {
        if (delay > 0) delay(delay)
        return if (error != null) {
            Result.failure(error)
        } else {
            Result.success(users)
        }
    }
}
```

## Platform-Specific Test Utilities via Expect/Actual

```kotlin
// commonTest -- test the shared interface
class PlatformFileTest {
    @Test
    fun `write and read text roundtrips`() {
        val file = createPlatformFile(getTestFilePath())
        file.writeText("Hello KMP")
        assertEquals("Hello KMP", file.readText())
    }
}

// commonTest
expect fun getTestFilePath(): String

// androidTest
actual fun getTestFilePath(): String =
    InstrumentationRegistry.getInstrumentation().targetContext.cacheDir.path + "/test.txt"

// iosTest
actual fun getTestFilePath(): String =
    NSTemporaryDirectory() + "test.txt"
```

## Koin DI Verification Tests

```kotlin
class DiModuleTest : KoinTest {

    @Test
    fun `verify all DI modules`() {
        koinApplication {
            modules(appModule, platformModule)
            checkModules()
        }
    }

    @Test
    fun `repository is injectable`() {
        startKoin {
            modules(appModule, testModule)
        }
        val repo: UserRepository by inject()
        assertNotNull(repo)
        stopKoin()
    }
}
```

## Test Runner Commands

| Platform | Command | Speed |
|----------|---------|-------|
| JVM (fast feedback) | `./gradlew shared:jvmTest` | Fastest |
| Android Unit | `./gradlew androidApp:testDebugUnitTest` | Fast |
| Android Instrumented | `./gradlew androidApp:connectedDebugAndroidTest` | Slow |
| iOS Simulator | `./gradlew shared:iosSimulatorArm64Test` | Slow |
| iOS Device | `./gradlew shared:iosArm64Test` | Slow |
| All platforms | `./gradlew shared:allTests` | Slowest |

## Rules

- Run JVM tests first during development. They are roughly 10x faster than iOS simulator tests and catch most logic errors.
- Use Turbine for all Flow and StateFlow testing. Never manually collect Flows in tests -- Turbine handles timing, cancellation, and assertion ordering.
- Use `runTest` for all coroutine tests. It provides virtual time advancement so tests with delays complete instantly.
- Build fakes, not mocks. Fakes are explicit Kotlin classes that implement the same interface. They work on all platforms without a mocking library, and their behavior is transparent in the test code.
- Write shared tests in `commonTest`. They automatically run on all configured platforms (JVM, Android, iOS).
- Use expect/actual for test utilities that need platform APIs (temporary file paths, test contexts). Keep the test logic itself in commonTest.
- Test ViewModels in isolation by injecting fakes for all dependencies. Call `advanceUntilIdle()` after actions that launch coroutines to let them complete.
- Use `cancelAndIgnoreRemainingEvents()` at the end of Turbine test blocks to avoid test failures from unconsumed emissions.
- In CI, run shared JVM tests and Android tests on Ubuntu (cheap, fast). Run iOS simulator tests on macOS Apple Silicon runners only.
