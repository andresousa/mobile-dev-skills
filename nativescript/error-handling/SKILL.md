---
name: error-handling
description: When handling errors, crashes, or exceptions in NativeScript apps, setting up crash reporting, or implementing logging. Use when the user says "error," "crash," "exception," "uncaughtError," "discardedError," "Sentry," "logging," "error handling," or "crash reporting."
metadata:
  version: 1.0.0
  platform: nativescript
  category: error-handling
---

# Error Handling

NativeScript provides two global error events and a config flag that controls whether uncaught JS exceptions crash the app or get silently discarded. Combine these with Sentry for production-grade error tracking.

## Global Error Events

Set up handlers in `app.ts` before `Application.run()`:

```typescript
// app.ts
import {
  Application,
  DiscardedErrorEventData,
  UnhandledErrorEventData,
} from '@nativescript/core';

// Strategy 1: Crash (default) — uncaught errors crash the app
// Good for development, catches problems early
Application.on(
  Application.uncaughtErrorEvent,
  (args: UnhandledErrorEventData) => {
    const error = args.error;
    console.error('FATAL — Uncaught error:', error.message);
    console.error('Stack:', error.stack);
    // Report to crash analytics before the app dies
    crashReporter.reportFatal(error);
  }
);

// Strategy 2/3: Discard — requires discardUncaughtJsExceptions: true in config
// Fires instead of uncaughtErrorEvent when exceptions are discarded
Application.on(
  Application.discardedErrorEvent,
  (args: DiscardedErrorEventData) => {
    const error = args.error as NativeScriptError;
    console.error('Discarded error:', error.message);
    console.error('Native error:', error.nativeError);
    // Report but app keeps running
    crashReporter.reportWarning(error);
  }
);

Application.run({ moduleName: 'app-root' });
```

## discardUncaughtJsExceptions Config

Controls whether uncaught JS exceptions crash the app or get swallowed.

```typescript
// nativescript.config.ts
import { NativeScriptConfig } from '@nativescript/core';

export default {
  id: 'com.mycompany.myapp',
  appPath: 'src',
  appResourcesPath: 'App_Resources',
  ios: {
    discardUncaughtJsExceptions: true, // Don't crash on JS exceptions
  },
  android: {
    discardUncaughtJsExceptions: true,
    markingMode: 'none',
  },
} as NativeScriptConfig;
```

## Three Error Strategies

| Strategy | Config | Event | When to Use |
|----------|--------|-------|-------------|
| **Crash** (default) | `discardUncaughtJsExceptions: false` | `uncaughtErrorEvent` | Development — forces you to fix bugs |
| **Discard + Log** | `discardUncaughtJsExceptions: true` | `discardedErrorEvent` | Internal testing — app stays alive, errors logged |
| **Discard + Report** | `discardUncaughtJsExceptions: true` | `discardedErrorEvent` | Production — app stays alive, errors sent to Sentry |

## Sentry Integration

```bash
npm install @nativescript-community/sentry
```

```typescript
// app.ts — Initialize before Application.run()
import * as Sentry from '@nativescript-community/sentry';

Sentry.init({
  dsn: 'https://examplePublicKey@o0.ingest.sentry.io/0',
  enableNativeCrashHandling: true,
  enableAutoPerformanceTracking: true,
  enableAutoSessionTracking: true,
  tracesSampleRate: 0.2, // 20% of transactions for performance monitoring
});

// Set user context after login
Sentry.setUser({ id: 'user-123', email: 'user@example.com' });

// Add breadcrumbs for debugging context
Sentry.addBreadcrumb({
  category: 'navigation',
  message: 'User navigated to settings',
  level: 'info',
});
```

Wire Sentry into the global error handler:

```typescript
// services/crash-reporter.ts
import * as Sentry from '@nativescript-community/sentry';

class CrashReporter {
  reportFatal(error: Error) {
    Sentry.captureException(error);
    Sentry.addBreadcrumb({
      category: 'crash',
      message: error.message,
      level: 'fatal',
    });
  }

  reportWarning(error: Error) {
    Sentry.captureException(error);
  }

  reportMessage(message: string, level: 'info' | 'warning' | 'error' = 'info') {
    Sentry.captureMessage(message, level);
  }

  setContext(key: string, data: Record<string, any>) {
    Sentry.setExtra(key, data);
  }

  startTransaction(name: string, op: string) {
    return Sentry.startTransaction({ name, op });
  }
}

export const crashReporter = new CrashReporter();
```

## Service-Level Error Handling

```typescript
// services/api-service.ts
class ApiService {
  async fetchData<T>(url: string): Promise<{ data: T | null; error: string | null }> {
    try {
      const response = await fetch(url);
      if (!response.ok) {
        throw new Error(`HTTP ${response.status}: ${response.statusText}`);
      }
      const data = await response.json();
      return { data, error: null };
    } catch (error) {
      logger.error('ApiService', `Failed: ${url}`, error as Error);
      return { data: null, error: (error as Error).message };
    }
  }
}

export const apiService = new ApiService();
```

## ViewModel Error Handling Pattern

```typescript
import { Observable } from '@nativescript/core';

class MyViewModel extends Observable {
  private _errorMessage = '';
  private _isLoading = false;

  get errorMessage(): string {
    return this._errorMessage;
  }
  set errorMessage(value: string) {
    if (this._errorMessage !== value) {
      this._errorMessage = value;
      this.notifyPropertyChange('errorMessage', value);
    }
  }

  get isLoading(): boolean {
    return this._isLoading;
  }
  set isLoading(value: boolean) {
    if (this._isLoading !== value) {
      this._isLoading = value;
      this.notifyPropertyChange('isLoading', value);
    }
  }

  async loadData() {
    try {
      this.isLoading = true;
      this.errorMessage = '';
      const result = await apiService.fetchData<Item[]>('/items');
      if (result.error) {
        this.errorMessage = result.error;
        return;
      }
      this.set('items', result.data);
    } catch (error) {
      this.errorMessage = 'An unexpected error occurred';
      logger.error('MyViewModel', 'loadData failed', error as Error);
    } finally {
      this.isLoading = false;
    }
  }
}
```

## Structured Logging

```typescript
// services/logger.ts
import * as Sentry from '@nativescript-community/sentry';

enum LogLevel {
  DEBUG = 0,
  INFO = 1,
  WARN = 2,
  ERROR = 3,
}

class Logger {
  private level: LogLevel;

  constructor() {
    // __DEV__ is set by Webpack — true in debug builds
    this.level = __DEV__ ? LogLevel.DEBUG : LogLevel.WARN;
  }

  debug(tag: string, message: string, ...args: any[]) {
    if (this.level <= LogLevel.DEBUG) {
      console.log(`[DEBUG][${tag}] ${message}`, ...args);
    }
  }

  info(tag: string, message: string, ...args: any[]) {
    if (this.level <= LogLevel.INFO) {
      console.log(`[INFO][${tag}] ${message}`, ...args);
    }
  }

  warn(tag: string, message: string, ...args: any[]) {
    if (this.level <= LogLevel.WARN) {
      console.warn(`[WARN][${tag}] ${message}`, ...args);
    }
  }

  error(tag: string, message: string, error?: Error) {
    console.error(`[ERROR][${tag}] ${message}`, error?.stack);
    // Always report errors to Sentry in production
    if (!__DEV__ && error) {
      Sentry.captureException(error);
    }
  }
}

export const logger = new Logger();
```

## Rules

- DO set up `uncaughtErrorEvent` and `discardedErrorEvent` handlers before `Application.run()`.
- DO use `discardUncaughtJsExceptions: true` in production — prevents user-facing crashes from non-fatal JS errors.
- DO keep `discardUncaughtJsExceptions: false` in development — forces you to catch and fix errors.
- DO integrate Sentry with `@nativescript-community/sentry` for production crash reporting.
- DO use breadcrumbs to add navigation and action context before errors occur.
- DO return `{ data, error }` tuples from service methods instead of throwing — keeps error handling explicit.
- DO use structured logging with tags and log levels — filter noise in production.
- DO set `tracesSampleRate` to 0.1-0.3 in production — full tracing is too expensive.
- DON'T use `discardUncaughtJsExceptions: true` without a `discardedErrorEvent` handler — errors will silently disappear.
- DON'T catch errors without logging or reporting them — silent failures are worse than crashes.
- DON'T log sensitive data (tokens, passwords, PII) in error messages.
- DON'T forget to call `Sentry.setUser()` after login and clear it on logout.
