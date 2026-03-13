---
name: navigation
description: When setting up navigation, adding screens, configuring deep links, auth guards, or working with GoRouter. Use when the user says "navigation," "routing," "GoRouter," "deep link," "tab bar," "modal," or "auth flow."
metadata:
  version: 1.0.0
  platform: flutter
---

# Navigation — GoRouter

Declarative routing with `go_router`. Type-safe, supports deep links, auth redirects, and nested navigation.

## Setup

```yaml
# pubspec.yaml
dependencies:
  go_router: ^14.0.0
```

## Basic Configuration

```dart
// router.dart
import 'package:go_router/go_router.dart';

final router = GoRouter(
  initialLocation: '/',
  routes: [
    GoRoute(
      path: '/',
      builder: (context, state) => const HomeScreen(),
    ),
    GoRoute(
      path: '/details/:id',
      builder: (context, state) {
        final id = state.pathParameters['id']!;
        return DetailsScreen(id: id);
      },
    ),
    GoRoute(
      path: '/settings',
      builder: (context, state) => const SettingsScreen(),
    ),
  ],
);

// main.dart
class MyApp extends StatelessWidget {
  @override
  Widget build(BuildContext context) {
    return MaterialApp.router(
      routerConfig: router,
    );
  }
}
```

## Programmatic Navigation

```dart
// Navigate (replaces current route stack entry)
context.go('/details/123');

// Push onto stack (adds to history)
context.push('/details/123');

// Pop
context.pop();

// Replace current route
context.pushReplacement('/home');

// Go with query parameters
context.go(Uri(path: '/search', queryParameters: {'q': 'flutter'}).toString());
```

## Shell Routes (Persistent UI)

For tab bars and other persistent navigation shells:

```dart
final router = GoRouter(
  routes: [
    ShellRoute(
      builder: (context, state, child) {
        return ScaffoldWithNavBar(child: child);
      },
      routes: [
        GoRoute(
          path: '/',
          builder: (context, state) => const HomeScreen(),
        ),
        GoRoute(
          path: '/search',
          builder: (context, state) => const SearchScreen(),
        ),
        GoRoute(
          path: '/profile',
          builder: (context, state) => const ProfileScreen(),
        ),
      ],
    ),
  ],
);

class ScaffoldWithNavBar extends StatelessWidget {
  final Widget child;
  const ScaffoldWithNavBar({required this.child, super.key});

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      body: child,
      bottomNavigationBar: NavigationBar(
        selectedIndex: _selectedIndex(context),
        onDestinationSelected: (index) => _onTap(context, index),
        destinations: const [
          NavigationDestination(icon: Icon(Icons.home), label: 'Home'),
          NavigationDestination(icon: Icon(Icons.search), label: 'Search'),
          NavigationDestination(icon: Icon(Icons.person), label: 'Profile'),
        ],
      ),
    );
  }

  int _selectedIndex(BuildContext context) {
    final location = GoRouterState.of(context).uri.path;
    if (location.startsWith('/search')) return 1;
    if (location.startsWith('/profile')) return 2;
    return 0;
  }

  void _onTap(BuildContext context, int index) {
    switch (index) {
      case 0: context.go('/');
      case 1: context.go('/search');
      case 2: context.go('/profile');
    }
  }
}
```

## Auth Redirect

```dart
final router = GoRouter(
  redirect: (context, state) {
    final isAuthenticated = authProvider.isAuthenticated;
    final isLoginRoute = state.uri.path == '/login';

    if (!isAuthenticated && !isLoginRoute) return '/login';
    if (isAuthenticated && isLoginRoute) return '/';
    return null; // no redirect
  },
  refreshListenable: authProvider, // re-evaluate on auth changes
  routes: [
    GoRoute(path: '/login', builder: (_, __) => const LoginScreen()),
    GoRoute(path: '/', builder: (_, __) => const HomeScreen()),
  ],
);
```

## Nested Routes

```dart
GoRoute(
  path: '/settings',
  builder: (context, state) => const SettingsScreen(),
  routes: [
    GoRoute(
      path: 'profile',  // resolves to /settings/profile
      builder: (context, state) => const ProfileSettingsScreen(),
    ),
    GoRoute(
      path: 'notifications',  // resolves to /settings/notifications
      builder: (context, state) => const NotificationSettingsScreen(),
    ),
  ],
),
```

## Deep Linking

GoRouter handles deep links automatically. Configure the scheme:

**iOS** — `ios/Runner/Info.plist`:
```xml
<key>CFBundleURLTypes</key>
<array>
  <dict>
    <key>CFBundleURLSchemes</key>
    <array>
      <string>myapp</string>
    </array>
  </dict>
</array>
```

**Android** — `android/app/src/main/AndroidManifest.xml`:
```xml
<intent-filter>
  <action android:name="android.intent.action.VIEW" />
  <category android:name="android.intent.category.DEFAULT" />
  <category android:name="android.intent.category.BROWSABLE" />
  <data android:scheme="myapp" />
</intent-filter>
```

`myapp://details/123` → automatically routes to `/details/123`.

## Passing Data

Pass data via path parameters, query parameters, or the `extra` field:

```dart
// Path parameters
context.go('/details/${item.id}');

// Query parameters
context.go(Uri(path: '/search', queryParameters: {'q': query}).toString());

// Extra (for complex objects — not persisted in URL)
context.go('/details', extra: item);

// Reading extra
final item = GoRouterState.of(context).extra as Item;
```

## Rules

- Use `context.go()` for navigation that replaces history (tab switches, auth transitions)
- Use `context.push()` for navigation that adds to the stack (detail screens)
- Use ShellRoute for persistent UI like bottom navigation bars
- Implement `redirect` for auth guards — don't check auth in every screen
- Use `refreshListenable` to re-evaluate redirects when auth state changes
- Keep routes flat — avoid nesting beyond 2 levels
- Prefer path parameters over `extra` — path params survive app restarts, `extra` doesn't
- Use `context.pop()` result for returning data from screens
