---
name: testing
description: When writing tests, setting up test infrastructure, or debugging test failures. Use when the user says "test," "unit test," "widget test," "integration test," "mocktail," or "test coverage."
metadata:
  version: 1.0.0
  platform: flutter
---

# Testing

Unit tests for logic, widget tests for UI, integration tests for end-to-end flows.

## Unit Tests

Test business logic in isolation — ViewModels, repositories, services:

```dart
// test/services/calculator_test.dart
import 'package:test/test.dart';

void main() {
  group('Calculator', () {
    late Calculator calculator;

    setUp(() {
      calculator = Calculator();
    });

    test('adds two numbers', () {
      expect(calculator.add(2, 3), equals(5));
    });

    test('throws on division by zero', () {
      expect(() => calculator.divide(10, 0), throwsArgumentError);
    });
  });
}
```

### Mocking with Mocktail

```dart
import 'package:mocktail/mocktail.dart';

class MockAuthRepository extends Mock implements AuthRepository {}

void main() {
  late MockAuthRepository mockRepo;
  late AuthViewModel viewModel;

  setUp(() {
    mockRepo = MockAuthRepository();
    viewModel = AuthViewModel(mockRepo);
  });

  test('login success updates state', () async {
    final user = User(id: '1', name: 'John');
    when(() => mockRepo.login(any(), any())).thenAnswer((_) async => user);

    await viewModel.login('john@example.com', 'password');

    expect(viewModel.user, equals(user));
    expect(viewModel.isAuthenticated, isTrue);
    verify(() => mockRepo.login('john@example.com', 'password')).called(1);
  });

  test('login failure sets error', () async {
    when(() => mockRepo.login(any(), any())).thenThrow(Exception('Invalid'));

    await viewModel.login('bad@email.com', 'wrong');

    expect(viewModel.error, isNotNull);
    expect(viewModel.isAuthenticated, isFalse);
  });
}
```

### Testing BLoC

```dart
import 'package:bloc_test/bloc_test.dart';

void main() {
  blocTest<CounterCubit, int>(
    'emits [1] when increment is called',
    build: () => CounterCubit(),
    act: (cubit) => cubit.increment(),
    expect: () => [1],
  );

  blocTest<AuthBloc, AuthState>(
    'emits [loading, authenticated] on successful login',
    setUp: () {
      when(() => mockRepo.login(any(), any()))
          .thenAnswer((_) async => testUser);
    },
    build: () => AuthBloc(mockRepo),
    act: (bloc) => bloc.add(AuthLoginRequested(email: 'a', password: 'b')),
    expect: () => [
      isA<AuthLoading>(),
      isA<AuthAuthenticated>(),
    ],
  );
}
```

### Testing Riverpod

```dart
import 'package:flutter_riverpod/flutter_riverpod.dart';

void main() {
  test('counter increments', () {
    final container = ProviderContainer(
      overrides: [
        // Override dependencies if needed
        repositoryProvider.overrideWithValue(MockRepository()),
      ],
    );

    expect(container.read(counterProvider), 0);
    container.read(counterProvider.notifier).increment();
    expect(container.read(counterProvider), 1);

    container.dispose();
  });
}
```

## Widget Tests

Test UI rendering and interactions:

```dart
import 'package:flutter_test/flutter_test.dart';

void main() {
  testWidgets('displays title and handles tap', (tester) async {
    var tapped = false;

    await tester.pumpWidget(
      MaterialApp(
        home: ItemCard(
          title: 'Test Item',
          onTap: () => tapped = true,
        ),
      ),
    );

    expect(find.text('Test Item'), findsOneWidget);

    await tester.tap(find.text('Test Item'));
    await tester.pump();

    expect(tapped, isTrue);
  });
}
```

### Widget Test with Providers

```dart
testWidgets('shows user name from provider', (tester) async {
  await tester.pumpWidget(
    ProviderScope(
      overrides: [
        userProvider.overrideWith((_) => User(name: 'John')),
      ],
      child: const MaterialApp(home: ProfileScreen()),
    ),
  );

  expect(find.text('John'), findsOneWidget);
});
```

### Finding Widgets

```dart
find.text('Hello');                          // By text
find.byType(ElevatedButton);                // By type
find.byKey(const Key('submit_button'));      // By key
find.byIcon(Icons.add);                     // By icon
find.widgetWithText(ElevatedButton, 'Save'); // By type + text
```

### Interactions

```dart
await tester.tap(find.byType(ElevatedButton));
await tester.enterText(find.byType(TextField), 'hello');
await tester.drag(find.byType(ListView), const Offset(0, -300));
await tester.longPress(find.text('Item'));
await tester.pump();                         // Process one frame
await tester.pumpAndSettle();                // Wait for all animations
```

## Integration Tests

End-to-end tests on a real device/emulator:

```dart
// integration_test/app_test.dart
import 'package:flutter_test/flutter_test.dart';
import 'package:integration_test/integration_test.dart';

void main() {
  IntegrationTestWidgetsFlutterBinding.ensureInitialized();

  testWidgets('full onboarding flow', (tester) async {
    await tester.pumpWidget(const MyApp());
    await tester.pumpAndSettle();

    await tester.tap(find.text('Get Started'));
    await tester.pumpAndSettle();

    await tester.tap(find.text('Next'));
    await tester.pumpAndSettle();

    expect(find.text('Home'), findsOneWidget);
  });
}
```

```bash
flutter test integration_test/
```

## What to Test

| Priority | What | Why |
|----------|------|-----|
| High | ViewModels / BLoCs / Cubits | Core business logic |
| High | Repository methods | Data layer correctness |
| Medium | Widgets with conditional logic | Ensure correct rendering |
| Medium | Navigation flows | Verify routing logic |
| Low | Pure display widgets | Low risk, covered by integration |
| Per need | Integration tests | Critical user journeys |

## Running Tests

```bash
flutter test                              # All tests
flutter test test/services/               # Specific directory
flutter test --coverage                   # With coverage
flutter test --coverage && genhtml coverage/lcov.info -o coverage/html  # HTML report
```

## Rules

- Use `mocktail` over `mockito` — no code generation needed, better Dart 3 support
- Test behavior, not implementation — "what happens" not "which method was called"
- Use `setUp` / `tearDown` for consistent test setup
- Use `pumpAndSettle()` after actions that trigger animations
- Use `Key('feature_action')` for widgets that are hard to find by type/text
- Structure test files to mirror `lib/` — `lib/features/auth/` → `test/features/auth/`
- Prefer fakes over mocks for simple dependencies — less setup, clearer intent
- Don't aim for coverage percentages — test what matters for correctness
