---
name: navigation
description: When setting up navigation, adding screens, configuring deep links, auth flows, or modals. Use when the user says "add a screen," "navigation," "routing," "deep link," "tab bar," "modal," or "auth flow."
metadata:
  version: 2.0.0
  platform: react-native
---

# Navigation — Expo Router

File-based routing via Expo Router. The file system is the route definition.

## Root Layout

```typescript
// app/_layout.tsx
import { Stack } from 'expo-router';
import '../global.css';

export default function RootLayout() {
  return (
    <Stack screenOptions={{ headerShown: false }}>
      <Stack.Screen name="index" />
      <Stack.Screen name="(tabs)" />
      <Stack.Screen name="details" />
      <Stack.Screen name="modal" options={{ presentation: 'modal' }} />
    </Stack>
  );
}
```

## Tab Navigation

```typescript
// app/(tabs)/_layout.tsx
import { Tabs } from 'expo-router';
import { Home, Settings } from 'lucide-react-native';

export default function TabLayout() {
  return (
    <Tabs screenOptions={{ headerShown: false }}>
      <Tabs.Screen
        name="index"
        options={{
          tabBarLabel: 'Home',
          tabBarIcon: ({ color }) => <Home size={24} color={color} />,
        }}
      />
      <Tabs.Screen
        name="settings"
        options={{
          tabBarLabel: 'Settings',
          tabBarIcon: ({ color }) => <Settings size={24} color={color} />,
        }}
      />
    </Tabs>
  );
}
```

## Programmatic Navigation

```typescript
import { router } from 'expo-router';

router.push('/details');                                    // Push onto stack
router.replace('/home');                                    // Replace (no back)
router.navigate('/home');                                   // Reuse if already in stack
router.back();                                              // Go back
router.push({ pathname: '/details', params: { id: '123' } }); // With params
```

## Reading Params

```typescript
import { useLocalSearchParams } from 'expo-router';

export default function DetailsScreen() {
  const { id } = useLocalSearchParams<{ id: string }>();
  // ...
}
```

## Route Groups

Use `(group)` folders to organize without affecting URL structure:

```
app/
  (tabs)/          # Tab navigator
    _layout.tsx
    index.tsx
    settings.tsx
  (auth)/          # Auth flow
    _layout.tsx
    login.tsx
    signup.tsx
```

## Auth Flow Navigation

Protect routes by conditionally rendering layouts based on auth state:

```typescript
// app/_layout.tsx
import { Stack, Redirect } from 'expo-router';

export default function RootLayout() {
  const { isAuthenticated, isLoading } = useAuth();

  if (isLoading) return <SplashScreen />;
  if (!isAuthenticated) return <Redirect href="/login" />;

  return (
    <Stack screenOptions={{ headerShown: false }}>
      <Stack.Screen name="(tabs)" />
    </Stack>
  );
}
```

Use `router.replace()` after login/logout so the user can't navigate back to the previous state.

## Native Modals

Prefer native modal presentation over JS-based bottom sheets for simple modals:

```typescript
// In layout — register as modal
<Stack.Screen name="confirm" options={{ presentation: 'formSheet' }} />

// Navigate normally
router.push('/confirm');
```

`formSheet` gives the native iOS sheet with drag-to-dismiss. Use `modal` for full-screen modals.

## Native Menus

Use `zeego` for native context menus and dropdown menus:

```typescript
import * as DropdownMenu from 'zeego/dropdown-menu';

<DropdownMenu.Root>
  <DropdownMenu.Trigger>
    <Pressable><Text>Options</Text></Pressable>
  </DropdownMenu.Trigger>
  <DropdownMenu.Content>
    <DropdownMenu.Item key="edit" onSelect={handleEdit}>
      <DropdownMenu.ItemTitle>Edit</DropdownMenu.ItemTitle>
    </DropdownMenu.Item>
    <DropdownMenu.Item key="delete" onSelect={handleDelete} destructive>
      <DropdownMenu.ItemTitle>Delete</DropdownMenu.ItemTitle>
    </DropdownMenu.Item>
  </DropdownMenu.Content>
</DropdownMenu.Root>
```

## Deep Linking

Expo Router handles deep links automatically based on file structure. Configure the scheme in `app.json`:

```json
{
  "expo": {
    "scheme": "myapp"
  }
}
```

`myapp://details/123` → `app/details/[id].tsx`

## Rules

- File names are routes — `app/settings.tsx` → `/settings`
- One `_layout.tsx` per navigation group
- Use `router.replace()` for auth transitions (no back to login/logout)
- Use native `formSheet`/`modal` presentation over JS bottom sheets when possible
- Keep route structure flat — avoid nesting beyond 2 levels
- Prefer native navigators (`@react-navigation/native-stack`) over JS-based stacks for performance
- Use native tab bars (`react-native-bottom-tabs`) when possible — they render on the native thread
