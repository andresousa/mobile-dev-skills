---
name: testing
description: When setting up testing, writing unit tests, integration tests, or E2E tests for a Capacitor app. Use when the user says "testing," "test," "unit test," "E2E," "Cypress," "Vitest," "Jest," or "mock plugin."
metadata:
  version: 1.0.0
  platform: capacitor
---

# Testing

Testing Capacitor apps follows a layered approach: unit tests for logic, component tests for UI, and E2E tests for full user flows. The web layer uses standard web testing tools; native testing requires device or simulator access.

## Testing Pyramid

```
       /  E2E  \          Few — real device, full flows
      /  Integ  \         Some — component + plugin integration
     /   Unit    \        Many — pure logic, stores, utils
    /______________\
```

## Unit Testing with Vitest (Recommended)

```bash
npm install -D vitest @vitest/coverage-v8 @testing-library/react @testing-library/jest-dom jsdom
```

```typescript
// vitest.config.ts
import { defineConfig } from 'vitest/config';

export default defineConfig({
  test: {
    globals: true,
    environment: 'jsdom',
    setupFiles: ['./tests/setup.ts'],
    coverage: {
      provider: 'v8',
      reporter: ['text', 'lcov'],
    },
  },
});
```

```typescript
// tests/setup.ts
import '@testing-library/jest-dom';
```

### Testing Pure Logic

```typescript
// utils/formatPrice.test.ts
import { describe, it, expect } from 'vitest';
import { formatPrice } from './formatPrice';

describe('formatPrice', () => {
  it('formats dollars', () => {
    expect(formatPrice(9.99, 'USD')).toBe('$9.99');
  });

  it('handles zero', () => {
    expect(formatPrice(0, 'USD')).toBe('$0.00');
  });
});
```

### Testing Stores (Zustand)

```typescript
// stores/authStore.test.ts
import { describe, it, expect, beforeEach } from 'vitest';
import { useAuthStore } from './authStore';

describe('authStore', () => {
  beforeEach(() => {
    useAuthStore.setState({ token: null, user: null, isAuthenticated: false });
  });

  it('logs in', () => {
    useAuthStore.getState().login('abc123', { id: 1, name: 'Test' });
    expect(useAuthStore.getState().isAuthenticated).toBe(true);
    expect(useAuthStore.getState().token).toBe('abc123');
  });

  it('logs out', () => {
    useAuthStore.getState().login('abc123', { id: 1, name: 'Test' });
    useAuthStore.getState().logout();
    expect(useAuthStore.getState().isAuthenticated).toBe(false);
  });
});
```

## Mocking Capacitor Plugins

Capacitor plugins are JavaScript Proxies, which means standard `jest.spyOn` or `vi.spyOn` will not work on them -- you cannot create a proxy of a proxy. You must mock at the module level using `vi.mock()` or file-based mock aliases. This is the most common testing pitfall in Capacitor projects.

### Vitest Module Mocking

```typescript
// tests/__mocks__/@capacitor/camera.ts
export const CameraResultType = { Uri: 'uri', Base64: 'base64' };
export const CameraSource = { Camera: 'CAMERA', Photos: 'PHOTOS' };

export const Camera = {
  getPhoto: vi.fn().mockResolvedValue({
    webPath: 'blob:http://localhost/fake-photo',
    format: 'jpeg',
  }),
  checkPermissions: vi.fn().mockResolvedValue({ camera: 'granted', photos: 'granted' }),
  requestPermissions: vi.fn().mockResolvedValue({ camera: 'granted', photos: 'granted' }),
};
```

```typescript
// vitest.config.ts — auto-resolve mocks
export default defineConfig({
  test: {
    alias: {
      '@capacitor/camera': './tests/__mocks__/@capacitor/camera.ts',
      '@capacitor/preferences': './tests/__mocks__/@capacitor/preferences.ts',
    },
  },
});
```

### Inline vi.mock() (Quick Mocking)

The simplest approach for one-off tests. Also works for Preferences and other plugins:

```typescript
import { vi, describe, it, expect } from 'vitest';

vi.mock('@capacitor/camera', () => ({
  Camera: {
    getPhoto: vi.fn().mockResolvedValue({
      webPath: 'blob:http://localhost/photo',
    }),
  },
  CameraResultType: { Uri: 'uri' },
  CameraSource: { Camera: 'CAMERA' },
}));

vi.mock('@capacitor/preferences', () => ({
  Preferences: {
    get: vi.fn().mockResolvedValue({ value: null }),
    set: vi.fn().mockResolvedValue(undefined),
    remove: vi.fn().mockResolvedValue(undefined),
  },
}));

// Now import the module that uses Camera
import { takePhoto } from './photoService';

describe('photoService', () => {
  it('takes a photo', async () => {
    const result = await takePhoto();
    expect(result).toBeDefined();
  });
});
```

### Mocking @capacitor/preferences

```typescript
// tests/__mocks__/@capacitor/preferences.ts
const store = new Map<string, string>();

export const Preferences = {
  get: vi.fn(async ({ key }: { key: string }) => ({
    value: store.get(key) ?? null,
  })),
  set: vi.fn(async ({ key, value }: { key: string; value: string }) => {
    store.set(key, value);
  }),
  remove: vi.fn(async ({ key }: { key: string }) => {
    store.delete(key);
  }),
  clear: vi.fn(async () => {
    store.clear();
  }),
  keys: vi.fn(async () => ({
    keys: Array.from(store.keys()),
  })),
};
```

## Component Testing

### React Testing Library

```typescript
// components/ProfileCard.test.tsx
import { render, screen, fireEvent } from '@testing-library/react';
import { describe, it, expect } from 'vitest';
import ProfileCard from './ProfileCard';

describe('ProfileCard', () => {
  it('displays user name', () => {
    render(<ProfileCard user={{ name: 'John', email: 'john@test.com' }} />);
    expect(screen.getByText('John')).toBeInTheDocument();
  });

  it('calls onEdit when edit button pressed', () => {
    const onEdit = vi.fn();
    render(<ProfileCard user={{ name: 'John', email: 'john@test.com' }} onEdit={onEdit} />);
    fireEvent.click(screen.getByRole('button', { name: /edit/i }));
    expect(onEdit).toHaveBeenCalled();
  });
});
```

## E2E Testing with Cypress

Cypress tests the web layer in a browser. Good for testing UI flows but cannot access native APIs.

```bash
npm install -D cypress
```

```typescript
// cypress/e2e/login.cy.ts
describe('Login Flow', () => {
  beforeEach(() => {
    cy.visit('/');
  });

  it('logs in with valid credentials', () => {
    cy.get('[data-testid="email-input"]').type('user@test.com');
    cy.get('[data-testid="password-input"]').type('password123');
    cy.get('[data-testid="login-button"]').click();
    cy.url().should('include', '/home');
    cy.get('[data-testid="welcome-text"]').should('contain', 'Welcome');
  });

  it('shows error for invalid credentials', () => {
    cy.get('[data-testid="email-input"]').type('bad@test.com');
    cy.get('[data-testid="password-input"]').type('wrong');
    cy.get('[data-testid="login-button"]').click();
    cy.get('[data-testid="error-message"]').should('be.visible');
  });
});
```

## E2E Testing on Native Devices with Appium

For testing actual native builds (camera, push notifications, biometrics), use Appium:

```bash
npm install -D webdriverio @wdio/cli @wdio/appium-service
```

```typescript
// wdio.conf.ts (simplified)
export const config = {
  runner: 'local',
  framework: 'mocha',
  services: ['appium'],
  capabilities: [{
    platformName: 'iOS',
    'appium:deviceName': 'iPhone 15',
    'appium:app': './build/App.ipa',
    'appium:automationName': 'XCUITest',
  }],
};
```

```typescript
// tests/e2e/native-login.test.ts
describe('Native Login', () => {
  it('should login and see home screen', async () => {
    const emailInput = await $('~email-input');     // accessibility ID
    await emailInput.setValue('user@test.com');

    const passwordInput = await $('~password-input');
    await passwordInput.setValue('password123');

    const loginButton = await $('~login-button');
    await loginButton.click();

    const welcome = await $('~welcome-text');
    await expect(welcome).toHaveText('Welcome');
  });
});
```

## Platform Detection in Tests

Use `Capacitor.isNativePlatform()` to check if running on a device, and `Capacitor.getPlatform()` to distinguish between `'ios'`, `'android'`, and `'web'`. In unit tests, mock these to simulate any platform:

```typescript
import { Capacitor } from '@capacitor/core';

// Utility for platform-conditional tests
function isNative(): boolean {
  return Capacitor.isNativePlatform();
}

// In tests, mock the platform
vi.mock('@capacitor/core', () => ({
  Capacitor: {
    isNativePlatform: vi.fn().mockReturnValue(false),
    getPlatform: vi.fn().mockReturnValue('web'),
  },
  registerPlugin: vi.fn((name) => new Proxy({}, {
    get: (_, prop) => vi.fn(),
  })),
}));

// To simulate iOS in a specific test:
import { Capacitor } from '@capacitor/core';
(Capacitor.getPlatform as ReturnType<typeof vi.fn>).mockReturnValue('ios');
(Capacitor.isNativePlatform as ReturnType<typeof vi.fn>).mockReturnValue(true);
```

## Test Scripts

```json
{
  "scripts": {
    "test": "vitest",
    "test:watch": "vitest --watch",
    "test:coverage": "vitest --coverage",
    "test:e2e": "cypress run",
    "test:e2e:open": "cypress open"
  }
}
```

## Rules

- Mock Capacitor plugins at the module level, not with jest.spyOn (proxies cannot wrap proxies)
- Use Vitest for unit and component tests; Cypress for web E2E; Appium for native E2E
- Keep unit tests fast — do not import Capacitor plugins in pure logic tests
- Use `data-testid` attributes for E2E selectors, not CSS classes or text content
- Test stores and services independently from components
- For native-specific features (camera, push), test on real devices with Appium
- Maintain separate test configs for unit vs E2E to avoid slow test suites
- Web E2E tests (Cypress) cover most user flows; native E2E (Appium) only for native-dependent flows
