---
name: security
description: When implementing security measures, vulnerability scanning, secure storage, or hardening a Capacitor app. Use when the user says "security," "capsec," "vulnerability," "root detection," "jailbreak," "certificate pinning," or "CSP."
metadata:
  version: 1.0.0
  platform: capacitor
---

# Security

Patterns for securing Capacitor apps. Because Capacitor apps run web code inside a native WebView, you need to address both web-layer vulnerabilities and native-layer attack surfaces.

## Security Scanning with capsec

capsec is a static analysis tool purpose-built for Capacitor projects. It scans your web code, native projects, and configuration files for security issues.

### Quick Start

```bash
# Run a one-off scan (no install needed)
bunx capsec scan

# Or install globally
npm install -g capsec
capsec scan
```

### Configuration

Create `capsec.config.json` at your project root to control which rules run:

```json
{
  "rules": {
    "SEC001": "error",
    "STO001": "warn",
    "NET001": "error",
    "LOG001": "off"
  },
  "exclude": [
    "node_modules",
    "dist",
    "test/**"
  ]
}
```

Set any rule to `"error"` (fails the scan), `"warn"` (reports but passes), or `"off"` (skipped).

### CI/CD Integration

```bash
# Use --ci flag for machine-readable output and non-zero exit on errors
bunx capsec scan --ci
```

In a GitHub Actions workflow:

```yaml
- name: Security scan
  run: bunx capsec scan --ci
```

### Rule Categories

capsec organizes rules into 10 categories:

| Prefix | Category | What It Catches |
|--------|----------|-----------------|
| SEC | Secrets | Hardcoded API keys, tokens, passwords in source or config |
| STO | Storage | Sensitive data in localStorage, unencrypted SharedPreferences |
| NET | Network | HTTP cleartext traffic, missing certificate pinning config |
| CAP | Capacitor-specific | Insecure plugin configs, overly permissive capacitor.config.ts |
| AND | Android | Exported activities, debuggable flag left on, missing ProGuard |
| IOS | iOS | Missing ATS exceptions, insecure keychain access groups |
| AUTH | Authentication | Weak token storage, missing biometric fallback handling |
| WEB | WebView | File access enabled, JavaScript injection vectors, missing CSP |
| CRY | Cryptography | Weak hashing algorithms, insecure random number generation |
| LOG | Logging | Console.log leaking sensitive data, verbose native logging in release |

## Content Security Policy

Capacitor apps run inside a WebView, which means Content Security Policy headers work just like they do on the web. Set a strict CSP in your `index.html`:

```html
<meta http-equiv="Content-Security-Policy"
  content="
    default-src 'self';
    script-src 'self';
    style-src 'self' 'unsafe-inline';
    img-src 'self' data: https:;
    connect-src 'self' https://api.yourbackend.com;
    font-src 'self';
  "
>
```

Key points:

- `default-src 'self'` blocks all external resources unless explicitly allowed
- Avoid `'unsafe-eval'` -- it opens the door to code injection attacks
- `'unsafe-inline'` for styles is often necessary for framework-generated styles, but avoid it for scripts
- Scope `connect-src` to your actual API domains rather than using wildcards
- On Capacitor 6+, the default scheme is `https` (via `androidScheme: 'https'`), which means `'self'` covers your local app assets served over the capacitor scheme

## Root and Jailbreak Detection

Detect compromised devices using the `@capgo/capacitor-is-root` plugin:

```bash
npm install @capgo/capacitor-is-root
npx cap sync
```

```typescript
import { CapacitorIsRoot } from '@capgo/capacitor-is-root';

async function checkDeviceIntegrity(): Promise<boolean> {
  const result = await CapacitorIsRoot.isRooted();
  return result.isRooted;
}

// Call during app initialization
const rooted = await checkDeviceIntegrity();
if (rooted) {
  // Decide your policy: warn the user, disable sensitive features,
  // or block access entirely depending on your threat model
}
```

Root/jailbreak detection is not foolproof -- determined attackers can bypass it. Treat it as one layer in a defense-in-depth approach, not the sole protection.

## Secure Storage

### Encrypted Preferences

The default `@capacitor/preferences` plugin stores data in plaintext SharedPreferences (Android) and UserDefaults (iOS). For sensitive values, use an encrypted storage plugin:

```bash
npm install @capgo/capacitor-secure-storage
npx cap sync
```

```typescript
import { SecureStorage } from '@capgo/capacitor-secure-storage';

// Store a secret
await SecureStorage.set({ key: 'auth_token', value: token });

// Retrieve it
const { value } = await SecureStorage.get({ key: 'auth_token' });

// Remove it
await SecureStorage.remove({ key: 'auth_token' });
```

This stores values in:

- **iOS**: Keychain Services (hardware-backed encryption on devices with Secure Enclave)
- **Android**: Android Keystore-backed EncryptedSharedPreferences

### What Goes Where

| Data Type | Storage Method |
|-----------|---------------|
| Auth tokens, session keys | Secure storage (Keychain / Keystore) |
| User preferences, theme | @capacitor/preferences (plaintext is fine) |
| Cached API responses | @capacitor/filesystem with app-scoped directory |
| Passwords | Never store locally -- use OAuth tokens instead |

## Network Security

### Certificate Pinning

Certificate pinning prevents man-in-the-middle attacks by rejecting server certificates that do not match a known fingerprint:

```typescript
// capacitor.config.ts
const config: CapacitorConfig = {
  // ...
  plugins: {
    CapacitorHttp: {
      enabled: true,
    },
  },
  server: {
    androidScheme: 'https',
  },
};
```

For pinning, use a community plugin or configure it at the native layer:

**Android** (`android/app/src/main/res/xml/network_security_config.xml`):

```xml
<?xml version="1.0" encoding="utf-8"?>
<network-security-config>
  <domain-config cleartextTrafficPermitted="false">
    <domain includeSubdomains="true">api.yourbackend.com</domain>
    <pin-set expiration="2025-12-31">
      <pin digest="SHA-256">base64EncodedSHA256OfYourCertPublicKey=</pin>
      <!-- Always include a backup pin -->
      <pin digest="SHA-256">base64EncodedBackupPin=</pin>
    </pin-set>
  </domain-config>
</network-security-config>
```

Reference it in `AndroidManifest.xml`:

```xml
<application
  android:networkSecurityConfig="@xml/network_security_config"
  ...>
```

**iOS** (`ios/App/Info.plist`): Use App Transport Security to enforce HTTPS, then implement pinning in a custom URLSession delegate or via a native plugin.

### Enforce HTTPS Everywhere

Capacitor 6+ defaults to `androidScheme: 'https'`. Confirm you have not overridden this:

```typescript
// capacitor.config.ts
server: {
  androidScheme: 'https',  // Do not change to 'http'
}
```

On Android, set `cleartextTrafficPermitted="false"` in your network security config. On iOS, App Transport Security blocks cleartext by default -- do not add blanket exceptions.

## WebView Security

### Disable File Access on Android

By default, Android WebView allows `file://` access, which can be exploited to read local files:

```typescript
// capacitor.config.ts
const config: CapacitorConfig = {
  android: {
    allowMixedContent: false,  // Block HTTP resources in HTTPS context
  },
};
```

In the native Android code, if you customize the WebView:

```java
webView.getSettings().setAllowFileAccess(false);
webView.getSettings().setAllowFileAccessFromFileURLs(false);
webView.getSettings().setAllowUniversalAccessFromFileURLs(false);
```

### Prevent JavaScript Injection

- Never use `evaluateJavascript()` with user-supplied input on the native side
- Validate all data received through the Capacitor bridge before processing it natively
- If you build a custom plugin that passes data from native to web, sanitize it before injecting it into the DOM

### Restrict Navigation

Prevent the WebView from navigating to arbitrary external URLs:

```swift
// ios/App/App/AppDelegate.swift (or a custom ViewController)
func webView(_ webView: WKWebView,
             decidePolicyFor navigationAction: WKNavigationAction,
             decisionHandler: @escaping (WKNavigationActionPolicy) -> Void) {
  guard let url = navigationAction.request.url else {
    decisionHandler(.cancel)
    return
  }
  let allowedHosts = ["api.yourbackend.com"]
  if url.scheme == "capacitor" || allowedHosts.contains(url.host ?? "") {
    decisionHandler(.allow)
  } else {
    decisionHandler(.cancel)
  }
}
```

## Pre-Release Security Checklist

Run through this before every production release:

- [ ] `bunx capsec scan --ci` passes with zero errors
- [ ] No hardcoded API keys, tokens, or secrets in source code
- [ ] Content Security Policy set in index.html
- [ ] Auth tokens stored in secure storage (Keychain/Keystore), not localStorage
- [ ] HTTPS enforced on all network requests; no cleartext exceptions
- [ ] Certificate pinning configured for your API domain (with backup pin)
- [ ] Android `debuggable` flag set to `false` in release builds
- [ ] iOS ATS enabled with no blanket exceptions
- [ ] ProGuard/R8 enabled for Android release builds to obfuscate code
- [ ] Console.log statements stripped or silenced in production
- [ ] Root/jailbreak detection active if your app handles financial or health data
- [ ] WebView file access disabled on Android
- [ ] Third-party dependencies audited (`npm audit`)
- [ ] Capacitor plugins updated to latest stable versions

## Rules

- Run `bunx capsec scan --ci` in your CI pipeline on every pull request
- Store secrets in secure storage (Keychain on iOS, Keystore on Android), never in localStorage or plaintext preferences
- Set a strict Content Security Policy in index.html -- avoid `unsafe-eval` for scripts
- Always include a backup certificate pin so your app does not brick when the primary cert rotates
- Keep `androidScheme: 'https'` in capacitor.config.ts -- do not downgrade to HTTP
- Strip console.log calls in production builds to avoid leaking sensitive data to device logs
- Treat root/jailbreak detection as one defensive layer, not a complete solution
- Review capsec findings before each release, even if the CI scan passes with warnings
- Do not enable `allowFileAccessFromFileURLs` or `allowUniversalAccessFromFileURLs` on Android
- Audit npm dependencies regularly and pin versions for plugins that handle sensitive data
