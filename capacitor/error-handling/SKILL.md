---
name: error-handling
description: When implementing error handling, crash reporting, or error boundaries in a Capacitor app. Use when the user says "error handling," "crash reporting," "Sentry," "error boundary," "crash," or "debugging."
metadata:
  version: 1.0.0
  platform: capacitor
---

# Error Handling

Capacitor hybrid apps have two error domains: JavaScript errors (in the WebView) and native crashes (iOS/Android). A complete strategy must cover both layers.

## Error Types in Capacitor Apps

| Type | Where | Example |
|------|-------|---------|
| JS Runtime Error | WebView | Uncaught TypeError, Promise rejection |
| React/Vue Error | Component tree | Render error crashing component |
| Plugin Error | JS-to-native bridge | Camera permission denied, file not found |
| Native Crash | iOS/Android runtime | Segfault, OOM, native plugin bug |
| Network Error | Fetch/XHR | Timeout, offline, 5xx response |

## React Error Boundaries

Catch rendering errors and prevent the entire app from crashing:

```typescript
// components/ErrorBoundary.tsx
import React, { Component, ErrorInfo, ReactNode } from 'react';

interface Props {
  children: ReactNode;
  fallback?: ReactNode;
  onError?: (error: Error, errorInfo: ErrorInfo) => void;
}

interface State {
  hasError: boolean;
  error: Error | null;
}

class ErrorBoundary extends Component<Props, State> {
  state: State = { hasError: false, error: null };

  static getDerivedStateFromError(error: Error): State {
    return { hasError: true, error };
  }

  componentDidCatch(error: Error, errorInfo: ErrorInfo) {
    this.props.onError?.(error, errorInfo);
    // Report to Sentry or other service
    reportError(error, errorInfo);
  }

  render() {
    if (this.state.hasError) {
      return this.props.fallback || <ErrorFallback error={this.state.error} />;
    }
    return this.props.children;
  }
}

// Fallback UI
function ErrorFallback({ error }: { error: Error | null }) {
  return (
    <div className="flex flex-col items-center justify-center h-full p-8">
      <h2 className="text-xl font-bold mb-2">Something went wrong</h2>
      <p className="text-gray-500 mb-4">{error?.message}</p>
      <button onClick={() => window.location.reload()}>
        Restart App
      </button>
    </div>
  );
}
```

```typescript
// Usage — wrap at multiple levels
function App() {
  return (
    <ErrorBoundary fallback={<AppCrashScreen />}>
      <IonApp>
        <ErrorBoundary fallback={<PageErrorScreen />}>
          <IonRouterOutlet>
            <Route path="/home" component={Home} />
          </IonRouterOutlet>
        </ErrorBoundary>
      </IonApp>
    </ErrorBoundary>
  );
}
```

## Global Error Handlers

Catch unhandled errors and promise rejections:

```typescript
// Initialize early in app startup
function setupGlobalErrorHandlers() {
  // Unhandled JS errors
  window.onerror = (message, source, lineno, colno, error) => {
    reportError(error || new Error(String(message)), {
      source, lineno, colno,
    });
    return false; // Let default handling continue
  };

  // Unhandled promise rejections
  window.onunhandledrejection = (event) => {
    reportError(
      event.reason instanceof Error
        ? event.reason
        : new Error(String(event.reason)),
      { type: 'unhandledrejection' }
    );
  };
}
```

## Plugin Availability Check

Always verify a plugin is available before calling it, especially for optional features. This prevents crashes on web and when a native plugin is not installed.

```typescript
import { Capacitor } from '@capacitor/core';

async function authenticateWithBiometrics() {
  // Check plugin availability first
  if (!Capacitor.isPluginAvailable('NativeBiometric')) {
    // Fallback: use PIN or password authentication
    return authenticateWithPIN();
  }

  const { NativeBiometric } = await import('capacitor-native-biometric');

  // Check hardware capability
  const { isAvailable } = await NativeBiometric.isAvailable();
  if (!isAvailable) {
    return authenticateWithPIN();
  }

  // Safe to call — plugin exists and hardware supports it
  await NativeBiometric.verifyIdentity({
    reason: 'Verify your identity',
    title: 'Authentication',
  });
}
```

This two-step check (plugin available, then hardware capable) is the recommended pattern for all optional native features.

## Capacitor Plugin Error Handling

Plugin calls return Promises that can reject. Always handle errors.

### Common Capacitor Error Messages

These are error message strings that Capacitor plugins throw. Catch them explicitly to distinguish user actions from real errors:

- `'User cancelled photos app'` -- Camera plugin, user backed out of the photo picker
- `'User cancelled'` -- generic cancellation across several plugins
- `'Permission denied'` / message containing `'permission'` -- plugin needs a permission grant
- `'Activity does not exist'` -- Android, target activity not found
- `'Unable to process asset'` -- Camera plugin, image processing failure

```typescript
import { Camera, CameraResultType } from '@capacitor/camera';

async function takePhoto() {
  try {
    const photo = await Camera.getPhoto({
      resultType: CameraResultType.Uri,
      quality: 90,
    });
    return photo;
  } catch (error: any) {
    if (error.message === 'User cancelled photos app') {
      // User cancelled — not an error, just return null
      return null;
    }
    if (error.message?.includes('permission')) {
      // Permission denied — show settings prompt
      showPermissionDialog();
      return null;
    }
    // Unexpected error — report
    reportError(error, { plugin: 'Camera', method: 'getPhoto' });
    throw error;
  }
}
```

### Common Plugin Error Patterns

```typescript
// Wrap plugin calls with consistent error handling
async function safePluginCall<T>(
  pluginName: string,
  method: string,
  fn: () => Promise<T>,
  fallback?: T
): Promise<T | undefined> {
  try {
    return await fn();
  } catch (error: any) {
    // User cancellation — not an error
    if (error.message?.includes('cancel') || error.message?.includes('dismissed')) {
      return fallback;
    }
    console.error(`[${pluginName}.${method}]`, error);
    reportError(error, { plugin: pluginName, method });
    return fallback;
  }
}

// Usage
const photo = await safePluginCall('Camera', 'getPhoto', () =>
  Camera.getPhoto({ resultType: CameraResultType.Uri, quality: 90 })
);
```

## Network Error Handling

```typescript
// services/api.ts
class ApiError extends Error {
  constructor(
    message: string,
    public status: number,
    public data?: any
  ) {
    super(message);
    this.name = 'ApiError';
  }
}

async function apiCall<T>(url: string, options?: RequestInit): Promise<T> {
  try {
    const response = await fetch(url, {
      ...options,
      headers: {
        'Content-Type': 'application/json',
        ...options?.headers,
      },
    });

    if (!response.ok) {
      const data = await response.json().catch(() => null);
      throw new ApiError(
        data?.message || `HTTP ${response.status}`,
        response.status,
        data
      );
    }

    return response.json();
  } catch (error) {
    if (error instanceof ApiError) throw error;

    // Network failure (offline, timeout, DNS)
    if (error instanceof TypeError && error.message === 'Failed to fetch') {
      throw new ApiError('Network unavailable', 0);
    }

    throw error;
  }
}
```

## Crash Reporting with Sentry

Sentry provides a dedicated Capacitor SDK that captures both JS and native crashes.

```bash
npm install @sentry/capacitor @sentry/angular    # or @sentry/react, @sentry/vue
npx cap sync
```

### React Setup

```typescript
// main.tsx
import * as Sentry from '@sentry/capacitor';
import * as SentryReact from '@sentry/react';

Sentry.init(
  {
    dsn: 'https://your-dsn@sentry.io/project-id',
    release: 'my-app@1.0.0',
    dist: '1',
    environment: process.env.NODE_ENV,
    tracesSampleRate: 0.2,              // 20% of transactions
    replaysSessionSampleRate: 0.1,      // 10% session replay
    integrations: [
      SentryReact.browserTracingIntegration(),
      SentryReact.replayIntegration(),
    ],
  },
  SentryReact.init   // Pass the framework-specific init
);
```

### Sentry Error Boundary (React)

```typescript
import * as Sentry from '@sentry/react';

function App() {
  return (
    <Sentry.ErrorBoundary
      fallback={({ error, resetError }) => (
        <ErrorScreen error={error} onRetry={resetError} />
      )}
      beforeCapture={(scope) => {
        scope.setTag('section', 'app-root');
      }}
    >
      <AppContent />
    </Sentry.ErrorBoundary>
  );
}
```

### Manual Error Reporting

```typescript
import * as Sentry from '@sentry/capacitor';

// Capture exception with context
Sentry.captureException(error, {
  tags: { feature: 'photo-upload' },
  extra: { userId, photoSize },
});

// Capture message
Sentry.captureMessage('Payment flow abandoned', 'warning');

// Add breadcrumb (for debugging context)
Sentry.addBreadcrumb({
  category: 'navigation',
  message: 'Navigated to settings',
  level: 'info',
});

// Set user context
Sentry.setUser({ id: userId, email: userEmail });
```

### Native vs JS Error Separation

```typescript
// Sentry Capacitor captures both layers:
// - JS errors: via @sentry/react (or vue/angular)
// - Native crashes: via native Sentry SDK (auto-installed)

// To disable native crash reporting (JS-only):
Sentry.init({
  dsn: '...',
  enableNative: false,   // Only capture JS errors
});
```

## Error Recovery Patterns

```typescript
// Retry with exponential backoff
async function withRetry<T>(
  fn: () => Promise<T>,
  maxRetries = 3,
  baseDelay = 1000
): Promise<T> {
  let lastError: Error;
  for (let attempt = 0; attempt < maxRetries; attempt++) {
    try {
      return await fn();
    } catch (error) {
      lastError = error as Error;
      if (attempt < maxRetries - 1) {
        await new Promise((r) => setTimeout(r, baseDelay * Math.pow(2, attempt)));
      }
    }
  }
  throw lastError!;
}

// Usage
const data = await withRetry(() => apiCall('/api/feed'), 3, 1000);
```

## Rules

- Always wrap Capacitor plugin calls in try/catch — user cancellation is not an error
- Use React Error Boundaries at multiple levels (app root + page level)
- Set up global `onerror` and `onunhandledrejection` handlers early
- Use Sentry Capacitor SDK for unified JS + native crash reporting
- Distinguish between user cancellation, permission denied, and actual errors in plugin calls
- Never silently swallow errors — log or report them even if you show a fallback
- Test error paths explicitly (offline, permission denied, malformed data)
- Include source maps in Sentry releases for readable stack traces
- Use breadcrumbs to provide debugging context around errors
