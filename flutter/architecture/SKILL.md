---
name: architecture
description: When setting up a new Flutter app, defining folder structure, choosing architecture patterns, or working with dependency injection. Use when the user says "create new app," "scaffold app," "project structure," "architecture," "clean architecture," or "MVVM."
metadata:
  version: 1.0.0
  platform: flutter
---

# Architecture

Patterns for structuring Flutter apps. Choose the pattern that fits your app's complexity.

## Project Structure — Feature-First

```
lib/
  main.dart                      # Entry point — DI setup, runApp
  app.dart                       # MaterialApp / GoRouter configuration
  core/
    constants/                   # App-wide constants
    theme/                       # AppColors, AppTypography, AppSpacing
    utils/                       # Pure utility functions
    extensions/                  # Dart extension methods
    errors/                      # Failure types, error handling
  features/
    auth/
      data/
        repositories/            # AuthRepository implementation
        models/                  # API response models (fromJson/toJson)
      domain/
        entities/                # Domain models (plain Dart classes)
        repositories/            # Repository interfaces (abstract)
      presentation/
        screens/                 # Auth screens
        widgets/                 # Auth-specific widgets
        providers/               # Riverpod providers (or BLoC cubits)
    home/
      data/
      domain/
      presentation/
  shared/
    widgets/                     # Reusable UI components
    providers/                   # App-wide providers
```

For simpler apps, flatten to two layers:

```
lib/
  main.dart
  features/
    home/
      home_screen.dart
      home_viewmodel.dart
      widgets/
    settings/
      settings_screen.dart
      settings_viewmodel.dart
  shared/
    widgets/
    services/
    models/
```

## MVVM with ChangeNotifier

Flutter's built-in approach using `provider`:

```dart
// viewmodels/counter_viewmodel.dart
import 'package:flutter/foundation.dart';

class CounterViewModel extends ChangeNotifier {
  int _count = 0;
  int get count => _count;

  bool _isLoading = false;
  bool get isLoading => _isLoading;

  void increment() {
    _count++;
    notifyListeners();
  }

  Future<void> loadData() async {
    _isLoading = true;
    notifyListeners();

    try {
      // await repository.fetchData();
      _isLoading = false;
      notifyListeners();
    } catch (e) {
      _isLoading = false;
      notifyListeners();
      rethrow;
    }
  }

  @override
  void dispose() {
    // Clean up resources
    super.dispose();
  }
}
```

```dart
// main.dart
import 'package:provider/provider.dart';

void main() {
  runApp(
    ChangeNotifierProvider(
      create: (_) => CounterViewModel(),
      child: const MyApp(),
    ),
  );
}
```

```dart
// screens/counter_screen.dart
class CounterScreen extends StatelessWidget {
  const CounterScreen({super.key});

  @override
  Widget build(BuildContext context) {
    final vm = context.watch<CounterViewModel>();

    return Scaffold(
      body: Center(child: Text('${vm.count}')),
      floatingActionButton: FloatingActionButton(
        onPressed: vm.increment,
        child: const Icon(Icons.add),
      ),
    );
  }
}
```

## Data Models — Freezed

Immutable data classes with union types:

```dart
// models/user.dart
import 'package:freezed_annotation/freezed_annotation.dart';

part 'user.freezed.dart';
part 'user.g.dart';

@freezed
class User with _$User {
  const factory User({
    required String id,
    required String name,
    required String email,
    @Default(false) bool isPremium,
  }) = _User;

  factory User.fromJson(Map<String, dynamic> json) => _$UserFromJson(json);
}
```

### Union Types for State

```dart
@freezed
sealed class AuthState with _$AuthState {
  const factory AuthState.initial() = _Initial;
  const factory AuthState.loading() = _Loading;
  const factory AuthState.authenticated(User user) = _Authenticated;
  const factory AuthState.error(String message) = _Error;
}

// Usage with pattern matching (Dart 3)
Widget build(BuildContext context) {
  return switch (authState) {
    AuthState.initial() => const LoginScreen(),
    AuthState.loading() => const CircularProgressIndicator(),
    AuthState.authenticated(:final user) => HomeScreen(user: user),
    AuthState.error(:final message) => ErrorWidget(message),
  };
}
```

## Dependency Injection — get_it + injectable

```dart
// injection.dart
import 'package:get_it/get_it.dart';
import 'package:injectable/injectable.dart';

final getIt = GetIt.instance;

@InjectableInit()
void configureDependencies() => getIt.init();
```

```dart
// Annotate services
@lazySingleton
class AuthRepository {
  final ApiClient _client;

  AuthRepository(this._client);

  Future<User> getCurrentUser() => _client.getUser();
}

@injectable
class AuthViewModel extends ChangeNotifier {
  final AuthRepository _repository;

  AuthViewModel(this._repository);
}
```

## Result Type for Error Handling

```dart
sealed class Result<T> {
  const Result();
}

class Ok<T> extends Result<T> {
  final T value;
  const Ok(this.value);
}

class Err<T> extends Result<T> {
  final Exception error;
  const Err(this.error);
}

// Usage
Future<Result<User>> getUser(String id) async {
  try {
    final user = await _api.fetchUser(id);
    return Ok(user);
  } on Exception catch (e) {
    return Err(e);
  }
}

// Consuming
final result = await repository.getUser(id);
switch (result) {
  case Ok(:final value): showUser(value);
  case Err(:final error): showError(error);
}
```

## Code Generation

Run after modifying Freezed/injectable/json_serializable annotated files:

```bash
dart run build_runner build --delete-conflicting-outputs
```

Watch mode for development:

```bash
dart run build_runner watch --delete-conflicting-outputs
```

## Rules

- Screens are thin — they render UI and delegate logic to ViewModels/providers/BLoCs
- Use feature-first structure for apps with 3+ features; flatten for simpler apps
- Prefer `const` constructors everywhere possible — improves rebuild performance
- Keep data/domain/presentation separation — never import `data/` from `presentation/` directly
- Use Freezed for immutable models and union types — worth the codegen cost
- Use Dart 3 pattern matching (`switch` expressions) for state handling
- Dispose resources in `dispose()` — ChangeNotifiers, StreamSubscriptions, AnimationControllers
- File size guideline: keep files under 300 lines; extract widgets into separate files
