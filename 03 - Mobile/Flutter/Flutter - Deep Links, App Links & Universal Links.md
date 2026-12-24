---
title: Flutter - Deep Links, App Links & Universal Links
aliases: [Flutter deep linking, Android App Links, iOS Universal Links, assetlinks.json, apple-app-site-association, AASA, app_links, deferred deep links]
type: deep-dive
domain: mobile
tags: [domain/mobile, type/deep-dive, topic/flutter, topic/deep-links, topic/navigation, lang/dart]
status: draft
created: 2026-12-24
updated: 2026-12-24
version_checked: "app_links 7.0.0 · Flutter 3.50 · go_router 18.x · Android 15 dynamic App Links · Firebase Dynamic Links sunset 2027-01-11 — 2026-12"
parent: "[[Flutter]]"
related: ["[[Flutter - Navigation & Routing]]", "[[Flutter - Supabase Integration, Auth & Realtime]]", "[[Flutter - App Security, Obfuscation & Secure Storage]]", "[[Next.js]]", "[[Cloudflare]]", "[[Supabase]]"]
---

# Flutter - Deep Links, App Links & Universal Links

> [!info] Deep dive of [[Flutter]]

> [!abstract] TL;DR
> A deep link is a URL that the OS hands to your app instead of the browser. Use **verified https links**: Android App Links (`assetlinks.json` + `autoVerify`) and iOS Universal Links (`apple-app-site-association` + `applinks:` entitlement). Avoid custom schemes, because any app can claim them. Since Flutter 3.27, Flutter routes incoming links into the [[Flutter - Navigation & Routing|Router]] (go_router) by default. If you use `app_links` or a vendor SDK instead, turn that flag **off**. Most broken links trace back to the hosted files: wrong signing fingerprint, redirects, the wrong content-type, a bot challenge, or Apple's CDN cache. **Firebase Dynamic Links shuts down on 2027-01-11**, so migrate now.

## Concept

| Link type | Example | Verified ownership | Fallback if app missing | Use for |
|---|---|---|---|---|
| Custom scheme | `myapp://orders/42` | No: any app can register it | Error / nothing | OAuth callbacks (with PKCE), dev only |
| Android App Link | `https://app.example.my/orders/42` | Yes, via `/.well-known/assetlinks.json` | Opens website | Production links on Android 6+ |
| iOS Universal Link | same URL | Yes, via `/.well-known/apple-app-site-association` | Opens website in Safari | Production links on iOS 9+ |
| Deferred deep link | Link → store → install → lands on `/orders/42` | Vendor or referrer based | Store page | Invites, referral campaigns |

- **Verified links** prove domain ownership both ways: the app declares the domain, and the domain declares the app (by package plus cert fingerprint, or Team ID plus bundle ID).
- **Android 12+ (API 31)**: an unverified `https` intent filter **no longer shows the chooser**. The link opens in the browser. Each host is verified separately, while before Android 12, one failing host failed them all.
- **iOS**: Universal Links are not triggered by typing the URL in Safari, or by tapping a same-domain link inside Safari. They are triggered by taps from other apps (Mail, WhatsApp, Notes, Messages).

## How It Works
- **Android**: at install and update, the verifier fetches `https://<host>/.well-known/assetlinks.json` for every host in an `autoVerify="true"` filter. Since Android 15, devices with Google services also re-fetch it periodically to apply **dynamic rules**.
- **iOS 14+**: devices never hit your server. They ask `app-site-association.cdn-apple.com`, which caches your AASA file. Updates can take hours or days to reach devices.
- **Flutter engine**: with the deep-linking flag on, the embedder forwards the initial route and later links (`pushRouteInformation`) to `Router`. go_router parses the path and query, then runs `redirect`. Scheme and host are ignored for matching.

## Practical Usage

### 1. Android manifest
```xml
<!-- android/app/src/main/AndroidManifest.xml, inside the MainActivity <activity> -->
<meta-data android:name="flutter_deeplinking_enabled" android:value="true" /> <!-- false if using app_links/Branch -->

<intent-filter android:autoVerify="true">
  <action android:name="android.intent.action.VIEW" />
  <category android:name="android.intent.category.DEFAULT" />
  <category android:name="android.intent.category.BROWSABLE" />
  <data android:scheme="https" />
  <data android:host="app.example.my" />
  <data android:pathPrefix="/orders" />
  <data android:pathPrefix="/invite" />
</intent-filter>

<!-- Custom scheme in a SEPARATE filter: <data> elements merge (scheme × host × path) inside one filter -->
<intent-filter>
  <action android:name="android.intent.action.VIEW" />
  <category android:name="android.intent.category.DEFAULT" />
  <category android:name="android.intent.category.BROWSABLE" />
  <data android:scheme="io.supabase.exampleapp" android:host="login-callback" />
</intent-filter>
```

### 2. assetlinks.json (with Android 15 dynamic rules)
```json
[{
  "relation": ["delegate_permission/common.handle_all_urls"],
  "target": {
    "namespace": "android_app",
    "package_name": "my.example.app",
    "sha256_cert_fingerprints": ["<Play App Signing SHA-256>", "<upload/debug SHA-256 for internal builds>"]
  },
  "relation_extensions": {
    "delegate_permission/common.handle_all_urls": {
      "dynamic_app_link_components": [
        { "/": "/orders/*" },
        { "/": "/orders/export*", "exclude": true }
      ]
    }
  }
}]
```
- Copy the fingerprint from Play Console → Release → Setup → **App signing**, or from `keytool -list -v -keystore upload.jks`.
- Dynamic rules can only **narrow** what the manifest declares. They never widen scope.

> [!warning] Unverified — check before relying on this
> The `relation_extensions` / `dynamic_app_link_components` key names follow the Android "Configure website associations and dynamic rules" page as summarized in search results. Confirm the exact syntax there before shipping.

### 3. iOS entitlement + AASA
```xml
<!-- ios/Runner/Runner.entitlements (Xcode → Signing & Capabilities → Associated Domains) -->
<key>com.apple.developer.associated-domains</key>
<array>
  <string>applinks:app.example.my</string>
  <string>applinks:app.example.my?mode=developer</string> <!-- bypasses Apple CDN on dev devices -->
  <string>webcredentials:app.example.my</string>
</array>
<!-- ios/Runner/Info.plist -->
<key>FlutterDeepLinkingEnabled</key><true/>
```
```json
{
  "applinks": {
    "details": [{
      "appIDs": ["ABCDE12345.my.example.app"],
      "components": [
        { "/": "/orders/export*", "exclude": true },
        { "/": "/orders/*" },
        { "/": "/invite/*", "?": { "code": "?*" } }
      ]
    }]
  }
}
```
- Components are matched **top to bottom**, and the first match wins, so put `exclude` rules first.
- `?mode=developer` only works on devices with Settings → Developer → **Associated Domains Development** enabled. Strip it from release entitlements.

### 4. Hosting the files on Next.js / Cloudflare
```ts
// app/.well-known/apple-app-site-association/route.ts  (no file extension → must set the content-type yourself)
export const dynamic = 'force-static';
export function GET() {
  return Response.json(
    { applinks: { details: [{ appIDs: ['ABCDE12345.my.example.app'], components: [{ '/': '/orders/*' }] }] } },
    { headers: { 'Cache-Control': 'public, max-age=3600' } },
  );
}
// assetlinks.json can live in public/.well-known/ (served as application/json)
// middleware.ts matcher must exclude: '/((?!_next|\\.well-known).*)'
```
| Requirement | Android | iOS |
|---|---|---|
| Path | `/.well-known/assetlinks.json` | `/.well-known/apple-app-site-association` (no `.json`) |
| Transport | HTTPS, valid cert, **HTTP 200, no redirects** | HTTPS, **no redirects** |
| Content-Type | `application/json` | `application/json` |
| Per host | Every host in the filter (`www` + apex are separate) | Every `applinks:` entry |

### 5. go_router vs `app_links`
```dart
// Default: built-in flag on → go_router receives '/orders/42?tab=items' automatically.
// Alternative: flag OFF, handle links yourself (needed with Branch/AppsFlyer SDKs or custom parsing).
final _appLinks = AppLinks(); // app_links ^7.0.0 (min Flutter 3.38.1, iOS 13)
late final StreamSubscription<Uri> _sub;

void initDeepLinks(GoRouter router) {
  _sub = _appLinks.uriLinkStream.listen((uri) {      // v6+: emits the initial link as well
    if (uri.host == 'login-callback') return;        // let supabase_flutter consume auth callbacks
    router.go(Uri(path: uri.path, query: uri.hasQuery ? uri.query : null).toString());
  }, onError: (Object e) => debugPrint('[app:deeplink] ${e.runtimeType}'));
}
```
- **Wrong**: leaving the flag **on** and also listening with `app_links`. The link gets handled twice, causing double navigation or a race against the cold-start `initialLocation`.

### 6. Testing commands
```bash
# Android: open a link, inspect and force verification
adb shell am start -W -a android.intent.action.VIEW -c android.intent.category.BROWSABLE \
  -d "https://app.example.my/orders/42" my.example.app
adb shell pm get-app-links my.example.app                 # per-host state: verified / 1024 (failed) / none
adb shell pm verify-app-links --re-verify my.example.app  # re-fetch assetlinks.json now
adb shell pm set-app-links --package my.example.app 0 all # reset state
curl "https://digitalassetlinks.googleapis.com/v1/statements:list?source.web.site=https://app.example.my&relation=delegate_permission/common.handle_all_urls"

# iOS
xcrun simctl openurl booted "https://app.example.my/orders/42"
curl -sI https://app.example.my/.well-known/apple-app-site-association   # 200, application/json, no Location
curl -s https://app-site-association.cdn-apple.com/a/v1/app.example.my   # what devices actually see
```

## Patterns & Anti-patterns
| Pattern | When | Anti-pattern to avoid |
|---|---|---|
| Verified https links on a dedicated subdomain (`app.example.my`) | All production links | Custom schemes in emails/WhatsApp (hijackable, dead if not installed) |
| Website serves a real page at every linked path | Users without the app | Linked paths that 404 on the web |
| IDs in path, page loads by ID, server enforces access | Every deep-linkable screen | Trusting route params for authorization |
| Allow-list `?next=`/`?from=` values to internal paths | Post-login redirects | Open redirect via `?next=https://evil.tld` |
| One owner of link handling (flag **or** `app_links`) | Every app | Both enabled, causing double navigation |
| Server-side invite/claim codes after sign-in | "Deferred" flows on a budget | Clipboard sniffing on iOS (paste prompt, App Review risk) |

## Performance & Trade-offs
- **Cold start**: the link is parsed before the first frame, so the first frame shows the deep page, but `redirect` may bounce to `/login`. Keep `redirect` synchronous and read the cached session.
- **Deferred deep links**: App Links and Universal Links do **not** survive an install. Options, cheapest first:
  - Account-based resume: an invite code stored server-side and claimed after sign-up.
  - Android Play **Install Referrer** (`&referrer=` on the Play URL).
  - Vendors: Branch, AppsFlyer OneLink, Adjust, Airbridge. These are paid at scale, add an SDK, and bring privacy disclosures.
- **Apple CDN latency**: an AASA change isn't instant, so plan route additions a release ahead. Android 15 dynamic rules can change scope without a release, but older Android can't.
- **Path scoping**: broad `"/": "*"` rules steal every web URL, including `/privacy` and `/reset-password`. Scope to the paths you actually render in-app.

## Tips & Reminders
> [!tip]
> - Add both the **Play App Signing** and **upload/debug** fingerprints to `assetlinks.json`. Internal builds and Play builds are signed differently.
> - Cover `www` and the apex separately, or link only one host that never redirects.
> - Re-test after every new host, path or signing change: `pm get-app-links` on Android, a tap from Notes/Messages on iOS (not Safari's address bar).
> - Log unknown deep-link paths through `errorBuilder` with a tagged warning. Never log full URLs that contain tokens or codes.
> - Handle links in widget tests by building `GoRouter(initialLocation: '/orders/42')` with fake auth ([[Flutter - Testing]]).

> [!tip] In ZP's stack
> - Serve the well-known files from the [[Next.js]] app behind [[Cloudflare]]. For `/.well-known/*`, add a WAF **skip** rule for custom rules and managed challenges, lower the security level with a configuration rule (Under Attack is not skippable), and turn free Bot Fight Mode off on that zone, since it ignores skip rules (see [[Cloudflare - WAF Custom Rules & DDoS Protection]]). On [[Coolify]]/[[Traefik]], make sure no apex→www or http→https redirect hits the verified host path.
> - [[Supabase]] auth: `supabase_flutter` uses `app_links` internally and the PKCE flow. Add `io.supabase.exampleapp://login-callback/` (or the https App Link) to Auth → URL Configuration → Redirect URLs, and keep wildcards narrow. See [[Flutter - Supabase Integration, Auth & Realtime]].
> - [[n8n]]-sent WhatsApp/email links: generate lowercase https paths (go_router route matching is case-sensitive by default).

## Version Notes
| Version / date | Change |
|---|---|
| Android 6 (API 23) | App Links + `autoVerify` introduced |
| Android 12 (API 31) | Unverified https links open in the browser (no chooser). Per-host verification. `pm verify-app-links` / `get-app-links` |
| Android 15 (API 35) | Dynamic App Links: server-side rules in `assetlinks.json`, periodic re-fetch. A Play services bug that blocked dynamic rules was fixed in Sept 2026 (per Android docs) |
| iOS 9 / iOS 13 / iOS 14 | Universal Links. `components` AASA syntax (iOS 13). Apple CDN fetch + `?mode=developer` (iOS 14) |
| Flutter 3.27 | `flutter_deeplinking_enabled` / `FlutterDeepLinkingEnabled` **defaults to true**. Apps using `app_links`/`uni_links`/vendor SDKs must set it to false |
| Flutter 3.38 + app_links 7.0.0 | iOS UIScene lifecycle migration. app_links 7 requires Flutter ≥ 3.38.1 and iOS ≥ 13, and is backward compatible with v6 setups |
| Firebase Dynamic Links | Deprecated 2023. Original shutdown date 2025-08-25, now **2027-01-11** per the Firebase FAQ, with errors ramping up to 100% 404s |

## Critical Issues & Gotchas
> [!danger] Firebase Dynamic Links stops working on 2027-01-11
> Per the official FAQ, all FDL links, both `*.page.link` and custom domains, will start returning **HTTP 404** gradually from 2027-01-11 until 100% fail. `.page.link` domains are not transferable. Find every FDL URL in printed QR codes, emails, push payloads and [[n8n]] templates, and replace them with App Links / Universal Links on your own domain (plus a vendor if you need deferred linking). Export link metadata before the cutoff.

> [!danger] Wrong fingerprint or one redirect silently breaks verification
> If `assetlinks.json` is missing the Play App Signing SHA-256, or the host redirects (apex→www, http→https, i18n middleware `/` → `/en`), Android 12+ quietly opens links in the browser. Debug builds still look fine. Check with `pm get-app-links` on a **Play-installed** build.

> [!danger] Custom schemes can be hijacked
> Any app can register `myapp://`. A malicious app can intercept OAuth callbacks or password-reset links. Use PKCE (Supabase default) so a stolen code is useless, prefer https App Links for callbacks, and never put tokens in custom-scheme URLs.

> [!warning] Gotchas
> - **Apple CDN cache**: a broken AASA can stay cached for a while after you fix it. Verify with the `cdn-apple.com` URL, not your origin.
> - **Cloudflare/WAF challenges** return 403 or HTML to Google's and Apple's fetchers, causing verification to fail with no visible error.
> - The AASA file without an extension served as `application/octet-stream` or `text/html` is rejected. Next.js `public/` files with no extension don't get a JSON type.
> - Users can disable links per app (Android Settings → Open by default, iOS long-press → "Open in Safari"), and that choice persists. Keep the web fallback usable.
> - A Supabase callback reaching go_router as `/` with an unknown host can trigger `errorBuilder`. Ignore auth-callback URIs in `redirect` or the `app_links` listener.

## Related
- [[Flutter]]
- [[Flutter - Navigation & Routing]] — go_router `redirect`, path design, typed routes
- [[Flutter - Supabase Integration, Auth & Realtime]] — auth callback deep links, PKCE
- [[Flutter - App Security, Obfuscation & Secure Storage]] — link hijacking, token handling
- [[Next.js]] — hosting well-known files and web fallbacks

## References
- Flutter deep linking: https://docs.flutter.dev/ui/navigation/deep-linking
- Flutter 3.27 deep-link flag change: https://docs.flutter.dev/release/breaking-changes
- Android App Links: https://developer.android.com/training/app-links
- Dynamic rules / assetlinks: https://developer.android.com/training/app-links/configure-assetlinks
- Verify & troubleshoot App Links: https://developer.android.com/training/app-links/troubleshoot
- Apple Supporting associated domains: https://developer.apple.com/documentation/xcode/supporting-associated-domains
- app_links changelog: https://pub.dev/packages/app_links/changelog
- Firebase Dynamic Links FAQ: https://firebase.google.com/support/dynamic-links-faq
