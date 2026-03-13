---
name: state-management
description: When working with app state, choosing between Riverpod and BLoC, or implementing reactive patterns. Use when the user says "state management," "Riverpod," "BLoC," "Cubit," "provider," "ChangeNotifier," or "state."
metadata:
  version: 1.0.0
  platform: flutter
---

# State Management

Flutter offers multiple state management approaches. Choose based on your app's needs.

## Options Overview

| Library | Pattern | Best For |
|---------|---------|----------|
| provider + ChangeNotifier | MVVM, simple reactive | Small-medium apps, Flutter beginners |
| Riverpod | Declarative providers, code generation | Apps needing testability, dependency injection |
| BLoC/Cubit | Event-driven, streams | Large apps, teams wanting strict separation |

Pick one and stay consistent across the app.

## Riverpod

Compile-safe, testable, no BuildContext required for accessing state.

### Setup

```yaml
dependencies:
  flutter_riverpod: ^2.0.0
  riverpod_annotation: ^2.0.0

dev_dependencies:
  riverpod_generator: ^2.0.0
  build_runner: ^2.0.0
```

### Basic Providers

```dart
// providers/counter_provider.dart
import 'package:riverpod_annotation/riverpod_annotation.dart';

part 'counter_provider.g.dart';

// Simple state
@riverpod
class Counter extends _$Counter {
  @override
  int build() => 0;

  void increment() => state++;
  void decrement() => state--;
}

// Async state (API calls)
@riverpod
Future<List<Item>> items(Ref ref) async {
  final repository = ref.watch(repositoryProvider);
  return repository.getItems();
}

// Derived state
@riverpod
int doubleCount(Ref ref) {
  return ref.watch(counterProvider) * 2;
}
```

### Consuming in Widgets

```dart
// Wrap app in ProviderScope
void main() {
  runApp(const ProviderScope(child: MyApp()));
}

// ConsumerWidget (stateless)
class CounterScreen extends ConsumerWidget {
  const CounterScreen({super.key});

  @override
  Widget build(BuildContext context, WidgetRef ref) {
    final count = ref.watch(counterProvider);

    return Scaffold(
      body: Center(child: Text('$count')),
      floatingActionButton: FloatingActionButton(
        onPressed: () => ref.read(counterProvider.notifier).increment(),
        child: const Icon(Icons.add),
      ),
    );
  }
}
```

### AsyncValue Pattern

```dart
class ItemsScreen extends ConsumerWidget {
  @override
  Widget build(BuildContext context, WidgetRef ref) {
    final asyncItems = ref.watch(itemsProvider);

    return asyncItems.when(
      data: (items) => ListView.builder(
        itemCount: items.length,
        itemBuilder: (_, index) => ItemTile(item: items[index]),
      ),
      loading: () => const CircularProgressIndicator(),
      error: (error, stack) => Text('Error: $error'),
    );
  }
}
```

### Dart 3 Pattern Matching with AsyncValue

```dart
return switch (asyncItems) {
  AsyncData(:final value) => ItemList(items: value),
  AsyncError(:final error) => ErrorWidget(error.toString()),
  _ => const CircularProgressIndicator(),
};
```

### Selective Rebuilds

```dart
// Only rebuild when name changes, not entire user object
final name = ref.watch(userProvider.select((user) => user.name));
```

### ref Methods

| Method | When to Use |
|--------|-------------|
| `ref.watch(provider)` | In `build()` — rebuilds on change |
| `ref.read(provider)` | In callbacks — one-time read, no rebuild |
| `ref.listen(provider, callback)` | Side effects on change (show snackbar, navigate) |
| `ref.invalidate(provider)` | Force re-fetch / reset |

## BLoC / Cubit

Event-driven state management with strict unidirectional data flow.

### Setup

```yaml
dependencies:
  flutter_bloc: ^8.0.0
  bloc: ^8.0.0
```

### Cubit (Simpler)

```dart
// cubits/counter_cubit.dart
import 'package:bloc/bloc.dart';

class CounterCubit extends Cubit<int> {
  CounterCubit() : super(0);

  void increment() => emit(state + 1);
  void decrement() => emit(state - 1);
}
```

### BLoC (Event-Driven)

```dart
// blocs/auth/auth_event.dart
sealed class AuthEvent {}
class AuthLoginRequested extends AuthEvent {
  final String email;
  final String password;
  AuthLoginRequested({required this.email, required this.password});
}
class AuthLogoutRequested extends AuthEvent {}

// blocs/auth/auth_state.dart
sealed class AuthState {}
class AuthInitial extends AuthState {}
class AuthLoading extends AuthState {}
class AuthAuthenticated extends AuthState {
  final User user;
  AuthAuthenticated(this.user);
}
class AuthError extends AuthState {
  final String message;
  AuthError(this.message);
}

// blocs/auth/auth_bloc.dart
class AuthBloc extends Bloc<AuthEvent, AuthState> {
  final AuthRepository _repository;

  AuthBloc(this._repository) : super(AuthInitial()) {
    on<AuthLoginRequested>(_onLogin);
    on<AuthLogoutRequested>(_onLogout);
  }

  Future<void> _onLogin(AuthLoginRequested event, Emitter<AuthState> emit) async {
    emit(AuthLoading());
    try {
      final user = await _repository.login(event.email, event.password);
      emit(AuthAuthenticated(user));
    } catch (e) {
      emit(AuthError(e.toString()));
    }
  }

  Future<void> _onLogout(AuthLogoutRequested event, Emitter<AuthState> emit) async {
    await _repository.logout();
    emit(AuthInitial());
  }
}
```

### Consuming BLoC in Widgets

```dart
// Provide
BlocProvider(
  create: (context) => AuthBloc(getIt<AuthRepository>()),
  child: const LoginScreen(),
);

// Build UI based on state
BlocBuilder<AuthBloc, AuthState>(
  builder: (context, state) {
    return switch (state) {
      AuthInitial() => const LoginForm(),
      AuthLoading() => const CircularProgressIndicator(),
      AuthAuthenticated(:final user) => HomeScreen(user: user),
      AuthError(:final message) => ErrorWidget(message),
    };
  },
);

// Side effects (navigation, snackbars)
BlocListener<AuthBloc, AuthState>(
  listener: (context, state) {
    if (state is AuthError) {
      ScaffoldMessenger.of(context).showSnackBar(
        SnackBar(content: Text(state.message)),
      );
    }
  },
  child: const LoginForm(),
);

// Dispatch events
context.read<AuthBloc>().add(AuthLoginRequested(
  email: emailController.text,
  password: passwordController.text,
));
```

## Ephemeral vs App State

| Ephemeral (local) | App State (shared) |
|---|---|
| Form input, animation state | Auth status, user preferences |
| Currently selected tab | Shopping cart, notifications |
| Use `setState`, hooks | Use Riverpod, BLoC, provider |

## Rules

- Pick one state management approach and stay consistent
- Use `ref.watch()` in `build()`, `ref.read()` in callbacks — never watch in callbacks
- Use sealed classes for BLoC events and states — enables exhaustive pattern matching
- Separate UI from business logic — widgets should not contain business rules
- Use `.select()` (Riverpod) or `buildWhen` (BLoC) to minimize unnecessary rebuilds
- Dispose BLoCs and cancel subscriptions — prevent memory leaks
- Prefer Cubit over full BLoC when you don't need event-driven patterns
- Test state management in isolation — no Flutter/widget dependencies needed
