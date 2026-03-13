---
name: error-handling
description: When implementing error handling, crash reporting, logging, or debugging patterns. Use when the user says "error handling," "crash," "error boundary," "logging," "Crashlytics," or "debugging."
metadata:
  version: 1.0.0
  platform: flutter
---

# Error Handling

Patterns for catching, reporting, and recovering from errors in Flutter apps.

## Global Error Handling

Catch all unhandled errors at the app level:

```dart
// main.dart
void main() {
  // Catch Flutter framework errors (widget build, layout, etc.)
  FlutterError.onError = (details) {
    FlutterError.presentError(details);
    // Send to crash reporting
    CrashReporter.recordFlutterError(details);
  };

  // Catch errors outside Flutter (async, isolate, platform)
  PlatformDispatcher.instance.onError = (error, stack) {
    CrashReporter.recordError(error, stack);
    return true; // Handled
  };

  runApp(const MyApp());
}
```

## Error Widgets

Replace the default red error screen in production:

```dart
void main() {
  // Custom error widget for production
  ErrorWidget.builder = (details) {
    return Scaffold(
      body: Center(
        child: Column(
          mainAxisAlignment: MainAxisAlignment.center,
          children: [
            const Icon(Icons.error_outline, size: 48, color: Colors.red),
            const SizedBox(height: 16),
            const Text('Something went wrong'),
            const SizedBox(height: 8),
            ElevatedButton(
              onPressed: () {
                // Navigate to home or restart
              },
              child: const Text('Go Home'),
            ),
          ],
        ),
      ),
    );
  };

  runApp(const MyApp());
}
```

## Result Type Pattern

Don't throw exceptions for expected failures — use a Result type:

```dart
sealed class Result<T> {
  const Result();
}

class Ok<T> extends Result<T> {
  final T value;
  const Ok(this.value);
}

class Err<T> extends Result<T> {
  final AppError error;
  const Err(this.error);
}

// Define your error types
sealed class AppError {
  final String message;
  const AppError(this.message);
}

class NetworkError extends AppError {
  const NetworkError([super.message = 'Network unavailable']);
}

class ServerError extends AppError {
  final int statusCode;
  const ServerError(this.statusCode, [super.message = 'Server error']);
}

class NotFoundError extends AppError {
  const NotFoundError([super.message = 'Not found']);
}

// Repository returns Result, not throws
Future<Result<User>> getUser(String id) async {
  try {
    final response = await _client.get('/users/$id');
    return switch (response.statusCode) {
      200 => Ok(User.fromJson(response.data)),
      404 => const Err(NotFoundError()),
      _ => Err(ServerError(response.statusCode)),
    };
  } on SocketException {
    return const Err(NetworkError());
  }
}

// Consuming
final result = await repository.getUser(id);
switch (result) {
  case Ok(:final value): showUser(value);
  case Err(error: NetworkError()): showOfflineMessage();
  case Err(error: ServerError(:final statusCode)): showServerError(statusCode);
  case Err(:final error): showGenericError(error.message);
}
```

## Centralized Logging

```dart
// core/logging/app_logger.dart
import 'dart:developer' as developer;

class AppLogger {
  static void debug(String message, {String? tag}) {
    developer.log(message, name: tag ?? 'APP');
  }

  static void error(String message, {Object? error, StackTrace? stackTrace, String? tag}) {
    developer.log(
      message,
      name: tag ?? 'ERROR',
      error: error,
      stackTrace: stackTrace,
    );
  }

  static void info(String message, {String? tag}) {
    developer.log(message, name: tag ?? 'INFO');
  }
}
```

Never use `print()` — it can't be filtered, doesn't show in release, and clutters output.

## Crash Reporting — Firebase Crashlytics

```yaml
dependencies:
  firebase_crashlytics: ^4.0.0
```

```dart
void main() async {
  WidgetsFlutterBinding.ensureInitialized();
  await Firebase.initializeApp();

  FlutterError.onError = FirebaseCrashlytics.instance.recordFlutterFatalError;

  PlatformDispatcher.instance.onError = (error, stack) {
    FirebaseCrashlytics.instance.recordError(error, stack, fatal: true);
    return true;
  };

  runApp(const MyApp());
}
```

### Manual Error Reporting

```dart
try {
  await riskyOperation();
} catch (e, stack) {
  await FirebaseCrashlytics.instance.recordError(
    e,
    stack,
    reason: 'Upload failed',
    fatal: false,
  );
}

// Add context for debugging
FirebaseCrashlytics.instance.setCustomKey('user_id', userId);
FirebaseCrashlytics.instance.log('Starting upload of ${file.name}');
```

## Async Error Handling in BLoC/Cubit

```dart
Future<void> _onFetchData(FetchData event, Emitter<DataState> emit) async {
  emit(DataLoading());
  try {
    final data = await repository.getData();
    emit(DataLoaded(data));
  } on NetworkException {
    emit(const DataError('No internet connection'));
  } on ServerException catch (e) {
    emit(DataError('Server error: ${e.statusCode}'));
  } catch (e) {
    emit(DataError('Unexpected error: $e'));
    CrashReporter.recordError(e);
  }
}
```

## Rules

- Set up `FlutterError.onError` and `PlatformDispatcher.instance.onError` in `main()` — catch everything
- Replace `ErrorWidget.builder` in production — never show the red error screen to users
- Use Result types for expected failures — reserve exceptions for truly unexpected errors
- Use `dart:developer` log instead of `print()` — it's filterable and structured
- Report errors to a crash reporting service (Crashlytics, Sentry) — console logs are lost
- Add context (user ID, feature name) to crash reports — makes debugging faster
- Handle network errors explicitly — show offline UI, not generic error messages
- Never silently swallow errors — always log or report, even if you handle gracefully
