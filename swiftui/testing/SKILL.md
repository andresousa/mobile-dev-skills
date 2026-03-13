---
name: testing
description: When writing unit tests, UI tests, snapshot tests, or setting up test infrastructure. Use when the user says "testing," "unit test," "@Test," "#expect," "XCUITest," "snapshot," or "Swift Testing."
metadata:
  version: 1.0.0
  platform: swiftui
---

# Testing

Swift Testing framework, XCUITest, and snapshot testing patterns for SwiftUI apps.

## Swift Testing Framework (@Test, #expect)

Swift Testing replaces XCTest for unit tests starting with iOS 17 / Xcode 16. Tests are free functions decorated with `@Test` instead of methods on a class.

```swift
import Testing

@Test("Item creation sets correct defaults")
func itemCreation() {
    let item = Item(name: "Test")
    #expect(item.name == "Test")
    #expect(item.createdAt != nil)
}

@Test("Fetching items returns non-empty list")
func fetchItems() async throws {
    let service = MockItemService()
    let items = try await service.fetchItems()
    #expect(!items.isEmpty)
}
```

## @Suite for Grouping Tests

Group related tests into a struct decorated with `@Suite`.

```swift
@Suite("Authentication Tests")
struct AuthTests {
    @Test func loginSuccess() async { ... }
    @Test func loginFailure() async { ... }
}
```

## Parameterized Tests

Run the same test logic against multiple inputs without duplicating code.

```swift
@Test(arguments: ["", " ", "   "])
func invalidNames(name: String) {
    #expect(throws: ValidationError.self) {
        try Item.validate(name: name)
    }
}
```

## Key Differences: XCTest vs Swift Testing

| Feature | XCTest | Swift Testing |
|---------|--------|---------------|
| Test function | `func testX()` | `@Test func x()` |
| Assertion | `XCTAssertEqual` | `#expect(a == b)` |
| Suite | `class: XCTestCase` | `@Suite struct` |
| Parallelism | Multiple processes | Built-in, per test |
| Async support | Limited | First-class |

## XCUITest for UI Tests

Swift Testing does not cover UI testing or performance testing. Continue using XCUITest for end-to-end flows.

```swift
class MyAppUITests: XCTestCase {
    func testOnboardingFlow() {
        let app = XCUIApplication()
        app.launch()
        app.buttons["Get Started"].tap()
        XCTAssertTrue(app.staticTexts["Welcome"].exists)
    }
}
```

## Snapshot Testing with SnapshotTesting Library

The Point-Free SnapshotTesting library (v1.17.0+) supports Swift Testing. Capture reference images of views and fail when the rendered output changes.

```swift
import SnapshotTesting
import Testing

@Test func homeViewSnapshot() {
    let view = HomeView()
    assertSnapshot(of: view, as: .image(layout: .device(config: .iPhone13)))
}
```

## #Preview for Development

Use the `#Preview` macro for rapid iteration on individual views during development. Combine with mock data for realistic previews.

```swift
#Preview {
    HomeView()
        .environment(MockUserSettings())
        .modelContainer(previewContainer)
}
```

Each SPM module can have its own previews without building the full app.

## Rules

- Use Swift Testing (`@Test`, `#expect`) for all new unit tests.
- Use XCUITest for UI testing (Swift Testing does not support it yet).
- Tests run in parallel by default in Swift Testing.
- Use `@Suite` to group related tests.
- Use parameterized tests to reduce duplication.
- Snapshot test key screens and components to catch visual regressions.
