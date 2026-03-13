# Mobile Dev Skills

A curated library of **141 production-ready skill modules** covering 9 mobile platforms. Each skill is a self-contained reference with real code examples and opinionated rules — designed to be loaded as context into AI coding agents or used as a team reference.

## Platforms

| Platform | Skills | Description |
|----------|--------|-------------|
| [React Native](./react-native/) | 15 | TypeScript + native components, Expo-compatible |
| [Flutter](./flutter/) | 14 | Dart, Riverpod, custom rendering |
| [Capacitor](./capacitor/) | 20 | Web apps (React/Vue/Angular) shipped to app stores |
| [SwiftUI](./swiftui/) | 15 | Modern declarative iOS/macOS, iOS 17+ Observation, iOS 26 Liquid Glass |
| [UIKit](./uikit/) | 16 | Programmatic Auto Layout, MVVM + Coordinator, legacy/interop |
| [Jetpack Compose](./jetpack-compose/) | 15 | Kotlin, Material 3, Android-first |
| [Android Views](./android-views/) | 16 | XML layouts, ViewBinding, Navigation Component, Compose interop |
| [Kotlin Multiplatform](./kotlin-multiplatform/) | 15 | Shared logic + UI, KMP + Compose Multiplatform |
| [NativeScript](./nativescript/) | 15 | Direct native API access from TypeScript |

## Skill Categories

Every platform covers the same 14–16 topics:

`architecture` · `navigation` · `state-management` · `styling` · `animations` · `performance` · `testing` · `ci-cd` · `native-capabilities` · `push-notifications` · `offline-first` · `monetization` · `accessibility` · `error-handling` · `i18n` · plus platform-specific extras (e.g. `swiftui-interop`, `compose-interop`)

## Skill Format

Each skill lives at `<platform>/<topic>/SKILL.md` with:

- **YAML frontmatter** — name, description with trigger keywords, version, platform
- **Concept sections** — concise explanations of the what and why
- **Code examples** — copy-paste ready, targeting current stable APIs
- **## Rules** — opinionated, non-negotiable defaults

```
swiftui/
  animations/
    SKILL.md
  architecture/
    SKILL.md
  ...
```

## Usage with AI Agents

Load a skill as context before asking your agent to implement a feature:

```
Read swiftui/state-management/SKILL.md before writing any @Observable code.
```

Or configure your agent system to auto-load relevant skills based on trigger keywords in the user's request (the `description` field in each skill's frontmatter lists the keywords).

## Philosophy

- **Opinionated by default** — one recommended approach per topic, not a survey of all options
- **Current APIs only** — targets the latest stable SDK; deprecated patterns are excluded
- **Rules over explanations** — the `## Rules` section tells you what to do, not just what exists
- **No boilerplate** — skills are reference material, not project templates
