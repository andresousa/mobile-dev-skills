---
name: testing
description: When writing unit tests, integration tests, or end-to-end tests for NativeScript apps — Karma with Jasmine/Mocha, Jest for non-UI logic, Appium E2E, Detox, or Maestro flows. Use when the user says "test," "unit test," "E2E," "end-to-end," "Karma," "Jasmine," "Mocha," "Jest," "Appium," "Detox," "Maestro," "test runner," "mock," or "spec."
metadata:
  version: 1.0.0
  platform: nativescript
  category: testing
---

# Testing

Unit testing with Karma or Jest, E2E testing with Appium, Detox, or Maestro for NativeScript apps.

## Karma Unit Testing (On-Device)

NativeScript's built-in test runner uses Karma to execute tests on a real device or simulator:

```bash
# Initialize testing framework
ns test init --framework jasmine   # or mocha, qunit

# Run tests on device/simulator
ns test ios
ns test android
```

### Jasmine Tests

```typescript
// tests/example.spec.ts
import { HomeViewModel } from '../src/viewmodels/home-view-model';

describe('HomeViewModel', () => {
  let viewModel: HomeViewModel;

  beforeEach(() => {
    viewModel = new HomeViewModel();
  });

  it('should initialize with count 0', () => {
    expect(viewModel.count).toBe(0);
  });

  it('should increment count', () => {
    viewModel.increment();
    expect(viewModel.count).toBe(1);
  });

  it('should notify on property change', (done) => {
    viewModel.on('propertyChange', (args) => {
      if (args.propertyName === 'count') {
        expect(args.value).toBe(1);
        done();
      }
    });
    viewModel.increment();
  });

  it('should load users', async () => {
    await viewModel.loadUsers();
    expect(viewModel.users.length).toBeGreaterThan(0);
  });
});
```

### Mocha Tests

```typescript
// tests/auth.spec.ts
import { expect } from 'chai';
import { authService } from '../src/services/auth-service';

describe('AuthService', () => {
  beforeEach(() => {
    authService.logout();
  });

  it('should start unauthenticated', () => {
    expect(authService.isAuthenticated).to.be.false;
  });

  it('should authenticate after login', () => {
    authService.login('test-token-123');
    expect(authService.isAuthenticated).to.be.true;
    expect(authService.token).to.equal('test-token-123');
  });

  it('should clear token on logout', () => {
    authService.login('test-token-123');
    authService.logout();
    expect(authService.token).to.be.null;
  });
});
```

## Jest for Non-UI Logic

Jest runs in Node.js — faster iteration but requires mocking NativeScript core:

```bash
npm install --save-dev jest ts-jest @types/jest
```

### Jest Configuration

```javascript
// jest.config.js
module.exports = {
  preset: 'ts-jest',
  testEnvironment: 'node',
  testMatch: ['**/tests/unit/**/*.spec.ts'],
  moduleNameMapper: {
    '@nativescript/core': '<rootDir>/tests/mocks/nativescript-core.ts',
  },
};
```

### NativeScript Core Mock

```typescript
// tests/mocks/nativescript-core.ts
export class Observable {
  private _listeners: Map<string, Function[]> = new Map();

  notifyPropertyChange(name: string, value: any) {}

  on(event: string, callback: Function) {
    if (!this._listeners.has(event)) {
      this._listeners.set(event, []);
    }
    this._listeners.get(event)!.push(callback);
  }
}

export class ObservableArray<T> extends Array<T> {
  constructor(...args: any[]) {
    super(...args);
  }
}

export const ApplicationSettings = {
  getString: jest.fn(),
  setString: jest.fn(),
  getBoolean: jest.fn(),
  setBoolean: jest.fn(),
  getNumber: jest.fn(),
  setNumber: jest.fn(),
  remove: jest.fn(),
  hasKey: jest.fn(),
};
```

### Jest Unit Test

```typescript
// tests/unit/api-service.spec.ts
import { ApiService } from '../../src/services/api-service';

describe('ApiService', () => {
  let service: ApiService;

  beforeEach(() => {
    service = new ApiService();
    global.fetch = jest.fn();
  });

  it('should return data on success', async () => {
    (global.fetch as jest.Mock).mockResolvedValue({
      ok: true,
      json: () => Promise.resolve([{ id: 1, name: 'Test' }]),
    });

    const result = await service.fetchData('/items');
    expect(result.data).toHaveLength(1);
    expect(result.error).toBeNull();
  });

  it('should return error on failure', async () => {
    (global.fetch as jest.Mock).mockResolvedValue({
      ok: false,
      status: 404,
      statusText: 'Not Found',
    });

    const result = await service.fetchData('/items');
    expect(result.data).toBeNull();
    expect(result.error).toContain('404');
  });
});
```

## E2E Testing with Appium

```bash
npm install --save-dev nativescript-dev-appium
```

```typescript
// e2e/home.e2e.ts
import { AppiumDriver, createDriver } from 'nativescript-dev-appium';

describe('Home Screen', () => {
  let driver: AppiumDriver;

  before(async () => {
    driver = await createDriver();
  });

  after(async () => {
    await driver.quit();
  });

  afterEach(async () => {
    await driver.navBack();
  });

  it('should display welcome message', async () => {
    const label = await driver.findElementByText('Welcome');
    expect(label).to.exist;
  });

  it('should navigate to details on tap', async () => {
    const button = await driver.findElementByText('View Details');
    await button.tap();
    const detailsTitle = await driver.findElementByText('Details');
    expect(detailsTitle).to.exist;
  });

  it('should show items in list', async () => {
    const items = await driver.findElementsByClassName('ListView');
    expect(items.length).to.be.greaterThan(0);
  });
});
```

## E2E Testing with Detox

```bash
npm install --save-dev @nativescript/detox detox
```

```javascript
// e2e/home.test.js
describe('Home Screen', () => {
  beforeAll(async () => {
    await device.launchApp();
  });

  beforeEach(async () => {
    await device.reloadReactNative(); // reloads the app
  });

  it('should show welcome screen', async () => {
    await expect(element(by.text('Welcome'))).toBeVisible();
  });

  it('should navigate on button tap', async () => {
    await element(by.text('Go to Settings')).tap();
    await expect(element(by.text('Settings'))).toBeVisible();
  });

  it('should enter text in search field', async () => {
    await element(by.id('searchField')).typeText('test query');
    await expect(element(by.text('Results for: test query'))).toBeVisible();
  });
});
```

## Maestro E2E Testing (YAML-Based)

The simplest E2E approach — no code, just YAML flow definitions:

```bash
# Install Maestro CLI
curl -Ls "https://get.maestro.mobile.dev" | bash
```

```yaml
# .maestro/home-flow.yaml
appId: com.mycompany.myapp
---
- launchApp
- assertVisible: "Welcome"
- tapOn: "View Details"
- assertVisible: "Details"
- back
- assertVisible: "Welcome"
```

```yaml
# .maestro/login-flow.yaml
appId: com.mycompany.myapp
---
- launchApp
- tapOn:
    id: "emailField"
- inputText: "user@example.com"
- tapOn:
    id: "passwordField"
- inputText: "password123"
- tapOn: "Sign In"
- assertVisible: "Dashboard"
```

```bash
# Run Maestro tests
maestro test .maestro/home-flow.yaml
maestro test .maestro/                   # Run all flows in directory
```

## Rules

- DO use Karma (`ns test`) for tests that need access to NativeScript core APIs or native platform features
- DO use Jest for pure business logic, data transformations, and service tests — it is 10x faster than on-device tests
- DO mock `@nativescript/core` imports in Jest since it cannot run NativeScript runtime
- DO use Maestro for quick smoke tests and QA flows — it requires zero code and works with any framework
- DO add `automationText` or `testID` attributes to views for reliable E2E element selection
- DO run `ns test init` before writing Karma tests — it generates the required karma.conf.js and test runner setup
- DON'T test UI rendering logic in Jest — it runs in Node.js and cannot instantiate native views
- DON'T rely on text-based selectors in E2E tests for localized apps — use `automationText` IDs instead
- DON'T run Appium and Detox tests in parallel on the same simulator — they will conflict
- DON'T skip the `afterEach` cleanup in E2E tests — leftover state causes flaky test runs
