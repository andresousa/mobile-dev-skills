---
name: error-handling
description: When implementing error boundaries, API error handling, crash reporting, or retry logic. Use when the user says "error handling," "error boundary," "crash," "retry," "fallback UI," or "Sentry."
metadata:
  version: 1.0.0
  platform: react-native
---

# Error Handling

Patterns for handling errors gracefully in React Native apps.

## Error Boundaries

Catch rendering errors and show a fallback UI instead of a white screen:

```typescript
// components/ErrorBoundary.tsx
import React, { Component, ReactNode } from 'react';
import { View, Text, Pressable } from 'react-native';

interface Props {
  children: ReactNode;
  fallback?: ReactNode;
}

interface State {
  hasError: boolean;
  error: Error | null;
}

export class ErrorBoundary extends Component<Props, State> {
  state: State = { hasError: false, error: null };

  static getDerivedStateFromError(error: Error): State {
    return { hasError: true, error };
  }

  componentDidCatch(error: Error, info: React.ErrorInfo) {
    // Log to crash reporting service
    console.error('ErrorBoundary caught:', error, info);
  }

  reset = () => {
    this.setState({ hasError: false, error: null });
  };

  render() {
    if (this.state.hasError) {
      return this.props.fallback ?? (
        <View style={{ flex: 1, justifyContent: 'center', alignItems: 'center', padding: 20 }}>
          <Text style={{ fontSize: 18, fontWeight: 'bold', marginBottom: 8 }}>
            Something went wrong
          </Text>
          <Text style={{ color: '#666', marginBottom: 16, textAlign: 'center' }}>
            {this.state.error?.message}
          </Text>
          <Pressable onPress={this.reset} style={{ padding: 12 }}>
            <Text style={{ color: '#007AFF' }}>Try Again</Text>
          </Pressable>
        </View>
      );
    }

    return this.props.children;
  }
}
```

### Usage

Wrap at the root and around risky sections:

```typescript
// app/_layout.tsx
export default function RootLayout() {
  return (
    <ErrorBoundary>
      <Stack screenOptions={{ headerShown: false }}>
        {/* screens */}
      </Stack>
    </ErrorBoundary>
  );
}

// Per-screen or per-feature
<ErrorBoundary fallback={<FeatureUnavailable />}>
  <RiskyFeature />
</ErrorBoundary>
```

## API Error Handling

### Centralized Error Handler

```typescript
// utils/api.ts

class ApiError extends Error {
  status: number;
  constructor(message: string, status: number) {
    super(message);
    this.status = status;
  }
}

async function request<T>(url: string, options?: RequestInit): Promise<T> {
  const response = await fetch(url, {
    ...options,
    headers: {
      'Content-Type': 'application/json',
      ...options?.headers,
    },
  });

  if (!response.ok) {
    throw new ApiError(
      `API Error: ${response.statusText}`,
      response.status
    );
  }

  return response.json();
}
```

### Retry with Exponential Backoff

```typescript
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

      // Don't retry client errors (4xx)
      if (error instanceof ApiError && error.status >= 400 && error.status < 500) {
        throw error;
      }

      if (attempt < maxRetries - 1) {
        const delay = baseDelay * Math.pow(2, attempt);
        await new Promise((r) => setTimeout(r, delay));
      }
    }
  }

  throw lastError!;
}
```

### Error State in Stores

```typescript
class DataStore {
  data: Item[] = [];
  isLoading = false;
  error: string | null = null;

  constructor() {
    makeAutoObservable(this);
  }

  async fetchData() {
    this.isLoading = true;
    this.error = null;
    try {
      const result = await withRetry(() => api.getItems());
      runInAction(() => {
        this.data = result;
        this.isLoading = false;
      });
    } catch (error) {
      runInAction(() => {
        this.error = error instanceof Error ? error.message : 'Something went wrong';
        this.isLoading = false;
      });
    }
  }
}
```

## Crash Reporting

### Sentry (Recommended)

```bash
npx expo install @sentry/react-native
```

```typescript
// app/_layout.tsx
import * as Sentry from '@sentry/react-native';

Sentry.init({
  dsn: process.env.EXPO_PUBLIC_SENTRY_DSN,
  tracesSampleRate: 0.2,
  environment: __DEV__ ? 'development' : 'production',
});

export default Sentry.wrap(function RootLayout() {
  return <Stack>{/* ... */}</Stack>;
});
```

### Manual Error Reporting

```typescript
try {
  await riskyOperation();
} catch (error) {
  Sentry.captureException(error, {
    tags: { feature: 'upload' },
    extra: { userId, fileSize },
  });
}
```

## Offline Error Handling

Show appropriate UI when the network is unavailable:

```typescript
import NetInfo from '@react-native-community/netinfo';

function useNetworkStatus() {
  const [isConnected, setIsConnected] = useState(true);

  useEffect(() => {
    const unsubscribe = NetInfo.addEventListener((state) => {
      setIsConnected(state.isConnected ?? true);
    });
    return unsubscribe;
  }, []);

  return isConnected;
}
```

## Rules

- Wrap the root layout in an ErrorBoundary — never show a white screen
- Add per-feature error boundaries around risky or third-party components
- Don't retry client errors (4xx) — only retry server errors (5xx) and network failures
- Use exponential backoff for retries — don't hammer failing endpoints
- Always clear the error state before retrying an operation
- Log errors to a crash reporting service in production — console.error is not enough
- Show user-friendly error messages — never expose raw error strings or stack traces
- Handle offline state gracefully — queue operations or show a clear message
