---
name: testing
description: When writing tests, setting up test infrastructure, or debugging test failures. Use when the user says "test," "Jest," "Detox," "Maestro," "unit test," "e2e test," or "test coverage."
metadata:
  version: 2.0.0
  platform: react-native
---

# Testing

Jest for unit/component tests. Detox or Maestro for end-to-end.

## Unit & Component Tests — Jest

### Setup

```bash
npm install --save-dev @testing-library/react-native @testing-library/jest-native
```

### Store/ViewModel Tests (Highest Value)

Stores are plain classes/objects — test them directly without React:

```typescript
// __tests__/stores/settingsStore.test.ts

describe('SettingsStore', () => {
  beforeEach(() => {
    settingsStore.setUnit('metric');
  });

  it('defaults to metric', () => {
    expect(settingsStore.unit).toBe('metric');
  });

  it('derives unit label', () => {
    settingsStore.setUnit('imperial');
    expect(settingsStore.unitLabel).toBe('mi');
  });
});
```

### Component Tests

```typescript
import { render, screen, fireEvent } from '@testing-library/react-native';
import { FeatureCard } from '@/components/FeatureCard';

describe('FeatureCard', () => {
  it('renders title and description', () => {
    render(<FeatureCard title="Speed" description="Goes fast" />);
    expect(screen.getByText('Speed')).toBeTruthy();
    expect(screen.getByText('Goes fast')).toBeTruthy();
  });

  it('calls onPress when tapped', () => {
    const onPress = jest.fn();
    render(<FeatureCard title="Speed" description="Goes fast" onPress={onPress} />);
    fireEvent.press(screen.getByText('Speed'));
    expect(onPress).toHaveBeenCalled();
  });
});
```

### Testing with Providers

Create a render helper for components that need providers:

```typescript
// test/utils.tsx
import { render } from '@testing-library/react-native';
import { NavigationContainer } from '@react-navigation/native';

export function renderWithProviders(ui: React.ReactElement) {
  return render(
    <NavigationContainer>{ui}</NavigationContainer>
  );
}
```

### Mock Factories

```typescript
// test/factories.ts
export function createMockUser(overrides = {}) {
  return {
    id: '1',
    name: 'Test User',
    email: 'test@example.com',
    ...overrides,
  };
}
```

### Hook Tests

```typescript
import { renderHook, act } from '@testing-library/react-native';
import { useCounter } from '@/hooks/useCounter';

describe('useCounter', () => {
  it('increments', () => {
    const { result } = renderHook(() => useCounter());
    act(() => result.current.increment());
    expect(result.current.count).toBe(1);
  });
});
```

### Running Tests

```bash
npm test                                     # Run all
npm test -- --watch                          # Watch mode
npm test -- --coverage                       # With coverage
npm test -- --testPathPattern=stores         # Specific tests
```

## E2E Tests — Detox

For critical user flows. Set up with:

```bash
npm install --save-dev detox
npx detox init
```

```typescript
// e2e/onboarding.test.ts
describe('Onboarding', () => {
  beforeAll(async () => {
    await device.launchApp();
  });

  it('completes onboarding flow', async () => {
    await element(by.text('Get Started')).tap();
    await element(by.text('Next')).tap();
    await element(by.text('Finish')).tap();
    await expect(element(by.text('Home'))).toBeVisible();
  });
});
```

## E2E Tests — Maestro

Simpler alternative to Detox. Uses YAML flows:

```yaml
# .maestro/onboarding.yaml
appId: com.yourapp
---
- tapOn: "Get Started"
- tapOn: "Next"
- tapOn: "Finish"
- assertVisible: "Home"
```

```bash
maestro test .maestro/onboarding.yaml
```

## What to Test

| Priority | What | Why |
|----------|------|-----|
| High | Stores/ViewModels | Core business logic, easy to test |
| High | Utility functions | Pure functions, no setup needed |
| Medium | Components with logic | Conditional rendering, user interactions |
| Low | Pure display components | Low risk, often tested via E2E |
| Per need | E2E flows | Onboarding, purchase, auth — critical paths |

## Rules

- Test stores/viewmodels first — highest value, easiest to write
- Test behavior, not implementation — "what happens when" not "which method was called"
- Mock AsyncStorage, network calls, and native modules
- Don't aim for coverage numbers — test what matters
- Use test factories for consistent mock data
- Keep test files next to source: `__tests__/` mirrors project structure
- E2E tests are for critical paths only — don't E2E test everything
