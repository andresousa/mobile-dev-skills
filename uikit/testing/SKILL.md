---
name: testing
description: When writing unit tests, UI tests, or setting up mocks for UIKit apps. Use when the user says "test," "XCTest," "unit test," "UI test," "XCUITest," "mock," "snapshot test," "Combine test," "expectation," or "test ViewModel."
metadata:
  version: 1.0.0
  platform: uikit
  category: testing
---

# Testing

XCTest unit tests with Combine, protocol-based mocking, XCUITest for UI, and ViewController loading tests.

## ViewModel Unit Testing with Combine

```swift
import XCTest
import Combine
@testable import MyApp

final class HomeViewModelTests: XCTestCase {
    var sut: HomeViewModel!
    var mockService: MockNetworkService!
    var cancellables: Set<AnyCancellable>!

    override func setUp() {
        super.setUp()
        mockService = MockNetworkService()
        sut = HomeViewModel(networkService: mockService)
        cancellables = []
    }

    override func tearDown() {
        sut = nil
        mockService = nil
        cancellables = nil
        super.tearDown()
    }

    func testFetchItemsSuccess() {
        let expectedItems = [Item(id: "1", name: "Test")]
        mockService.fetchItemsResult = .success(expectedItems)

        let expectation = expectation(description: "Items loaded")
        sut.$items
            .dropFirst()  // Skip initial empty value
            .sink { items in
                XCTAssertEqual(items.count, 1)
                XCTAssertEqual(items.first?.name, "Test")
                expectation.fulfill()
            }
            .store(in: &cancellables)

        sut.fetchItems()
        wait(for: [expectation], timeout: 1.0)
    }

    func testFetchItemsFailure() {
        mockService.fetchItemsResult = .failure(URLError(.notConnectedToInternet))

        let expectation = expectation(description: "Error received")
        sut.$errorMessage
            .dropFirst()
            .sink { message in
                XCTAssertNotNil(message)
                expectation.fulfill()
            }
            .store(in: &cancellables)

        sut.fetchItems()
        wait(for: [expectation], timeout: 1.0)
    }

    func testIsLoadingTransitions() {
        mockService.fetchItemsResult = .success([])

        var loadingStates: [Bool] = []
        let expectation = expectation(description: "Loading states captured")

        sut.$isLoading
            .dropFirst()  // Skip initial false
            .collect(2)   // Collect true then false
            .sink { states in
                loadingStates = states
                expectation.fulfill()
            }
            .store(in: &cancellables)

        sut.fetchItems()
        wait(for: [expectation], timeout: 1.0)

        XCTAssertEqual(loadingStates, [true, false])
    }
}
```

## Protocol-Based Mocking

Define protocols for all services. Create mock implementations that record calls and return configurable results.

```swift
// Protocol
protocol NetworkServiceProtocol {
    func fetchItems() -> AnyPublisher<[Item], Error>
    func fetchItem(id: String) -> AnyPublisher<Item, Error>
}

// Mock
final class MockNetworkService: NetworkServiceProtocol {
    var fetchItemsResult: Result<[Item], Error> = .success([])
    var fetchItemsCallCount = 0

    var fetchItemResult: Result<Item, Error>?
    var fetchItemReceivedId: String?

    func fetchItems() -> AnyPublisher<[Item], Error> {
        fetchItemsCallCount += 1
        return fetchItemsResult.publisher.eraseToAnyPublisher()
    }

    func fetchItem(id: String) -> AnyPublisher<Item, Error> {
        fetchItemReceivedId = id
        return (fetchItemResult ?? .failure(URLError(.badURL)))
            .publisher.eraseToAnyPublisher()
    }
}
```

### Mock with Async/Await

```swift
protocol UserServiceProtocol {
    func fetchUser(id: String) async throws -> User
}

final class MockUserService: UserServiceProtocol {
    var fetchUserResult: Result<User, Error> = .failure(URLError(.badURL))
    var fetchUserCallCount = 0

    func fetchUser(id: String) async throws -> User {
        fetchUserCallCount += 1
        return try fetchUserResult.get()
    }
}
```

## Async/Await ViewModel Tests

```swift
final class UserViewModelTests: XCTestCase {
    func testFetchUserSuccess() async {
        let mockService = MockUserService()
        let expectedUser = User(id: "1", name: "Test User")
        mockService.fetchUserResult = .success(expectedUser)

        let sut = UserViewModel(userService: mockService)
        await sut.fetchUser(id: "1")

        XCTAssertEqual(sut.user?.name, "Test User")
        XCTAssertEqual(mockService.fetchUserCallCount, 1)
        XCTAssertFalse(sut.isLoading)
    }

    func testFetchUserFailure() async {
        let mockService = MockUserService()
        mockService.fetchUserResult = .failure(URLError(.notConnectedToInternet))

        let sut = UserViewModel(userService: mockService)
        await sut.fetchUser(id: "1")

        XCTAssertNil(sut.user)
        XCTAssertNotNil(sut.errorMessage)
    }
}
```

## ViewController Loading Tests

Verify that ViewControllers set up their view hierarchy correctly without needing a running app.

```swift
final class HomeViewControllerTests: XCTestCase {
    func testViewControllerLoadsView() {
        let mockService = MockNetworkService()
        let viewModel = HomeViewModel(networkService: mockService)
        let sut = HomeViewController(viewModel: viewModel)

        // Trigger viewDidLoad
        sut.loadViewIfNeeded()

        XCTAssertNotNil(sut.view)
        XCTAssertNotNil(sut.view.subviews.first(where: { $0 is UICollectionView }))
    }

    func testViewControllerSetsTitle() {
        let viewModel = HomeViewModel(networkService: MockNetworkService())
        let sut = HomeViewController(viewModel: viewModel)
        sut.loadViewIfNeeded()

        XCTAssertEqual(sut.title, "Home")
    }

    func testViewControllerTriggersDataFetch() {
        let mockService = MockNetworkService()
        mockService.fetchItemsResult = .success([])
        let viewModel = HomeViewModel(networkService: mockService)
        let sut = HomeViewController(viewModel: viewModel)

        sut.loadViewIfNeeded()

        XCTAssertEqual(mockService.fetchItemsCallCount, 1)
    }
}
```

## XCUITest (UI Testing)

```swift
import XCTest

final class HomeUITests: XCTestCase {
    let app = XCUIApplication()

    override func setUpWithError() throws {
        continueAfterFailure = false
        app.launchArguments = ["--uitesting"]  // Flag to swap in mock data
        app.launch()
    }

    func testItemListDisplaysItems() {
        let collectionView = app.collectionViews.firstMatch
        XCTAssertTrue(collectionView.waitForExistence(timeout: 5))
        XCTAssertGreaterThan(collectionView.cells.count, 0)
    }

    func testTapItemNavigatesToDetail() {
        let firstCell = app.collectionViews.cells.firstMatch
        XCTAssertTrue(firstCell.waitForExistence(timeout: 5))
        firstCell.tap()

        let detailTitle = app.navigationBars["Item Detail"]
        XCTAssertTrue(detailTitle.waitForExistence(timeout: 3))
    }

    func testPullToRefreshUpdatesContent() {
        let collectionView = app.collectionViews.firstMatch
        XCTAssertTrue(collectionView.waitForExistence(timeout: 5))

        let start = collectionView.coordinate(withNormalizedOffset: CGVector(dx: 0.5, dy: 0.3))
        let end = collectionView.coordinate(withNormalizedOffset: CGVector(dx: 0.5, dy: 0.8))
        start.press(forDuration: 0, thenDragTo: end)

        // Verify refresh indicator appeared and content updates
        XCTAssertTrue(collectionView.cells.firstMatch.waitForExistence(timeout: 5))
    }

    func testSearchFiltersResults() {
        let searchField = app.searchFields.firstMatch
        XCTAssertTrue(searchField.waitForExistence(timeout: 5))
        searchField.tap()
        searchField.typeText("test query")

        // Wait for filtered results
        let filteredCell = app.collectionViews.cells.firstMatch
        XCTAssertTrue(filteredCell.waitForExistence(timeout: 5))
    }
}
```

### Mock Data for UI Tests

```swift
// In AppDelegate or SceneDelegate
if CommandLine.arguments.contains("--uitesting") {
    // Swap real services for mocks
    let container = MockDIContainer()
    appCoordinator = AppCoordinator(
        navigationController: navigationController,
        container: container
    )
}
```

## Snapshot Testing Pattern

Using the `swift-snapshot-testing` library for visual regression tests.

```swift
import XCTest
import SnapshotTesting
@testable import MyApp

final class CardViewSnapshotTests: XCTestCase {
    func testCardViewLight() {
        let view = CardView()
        view.configure(title: "Test Card", subtitle: "Description", icon: UIImage(systemName: "star"))
        view.frame = CGRect(x: 0, y: 0, width: 320, height: 120)

        assertSnapshot(of: view, as: .image)
    }

    func testCardViewDark() {
        let view = CardView()
        view.configure(title: "Test Card", subtitle: "Description", icon: UIImage(systemName: "star"))
        view.frame = CGRect(x: 0, y: 0, width: 320, height: 120)
        view.overrideUserInterfaceStyle = .dark

        assertSnapshot(of: view, as: .image)
    }

    func testCardViewDynamicType() {
        let view = CardView()
        view.configure(title: "Test Card", subtitle: "Description", icon: nil)
        view.frame = CGRect(x: 0, y: 0, width: 320, height: 200)

        let traits = UITraitCollection(preferredContentSizeCategory: .accessibilityLarge)
        assertSnapshot(of: view, as: .image(traits: traits))
    }
}
```

## Combine Test Helpers

```swift
extension XCTestCase {
    /// Collect published values into an array for assertions
    func collectOutput<T>(
        from publisher: Published<T>.Publisher,
        dropFirst count: Int = 1,
        during action: () -> Void
    ) -> [T] {
        var values: [T] = []
        let expectation = expectation(description: "Collect values")
        var cancellable: AnyCancellable?

        cancellable = publisher
            .dropFirst(count)
            .sink { value in
                values.append(value)
                // Fulfill after a short delay to collect rapid updates
                DispatchQueue.main.asyncAfter(deadline: .now() + 0.1) {
                    expectation.fulfill()
                    cancellable?.cancel()
                }
            }

        action()
        wait(for: [expectation], timeout: 2.0)
        return values
    }
}
```

## Rules

- DO use `setUp`/`tearDown` to create and nil out the system under test -- prevents state leaks between tests
- DO use `dropFirst()` when testing `@Published` properties -- the initial value fires immediately on subscription
- DO use `loadViewIfNeeded()` to trigger `viewDidLoad` in ViewController tests without a window
- DO use `waitForExistence(timeout:)` in UI tests instead of fixed `sleep` delays
- DO add `--uitesting` launch argument to swap in mock data for UI tests
- DO record call counts in mocks (`fetchItemsCallCount`) to verify interactions
- DON'T test private methods directly -- test public behavior through the public API
- DON'T use singletons in testable code -- inject dependencies so mocks can replace real services
- DON'T put assertions in `sink` closures without an `expectation` -- the test may pass even if sink never fires
- DON'T share mutable mock state between test methods -- create fresh instances in `setUp`
- DON'T use `continueAfterFailure = true` in UI tests -- one failure usually cascades
