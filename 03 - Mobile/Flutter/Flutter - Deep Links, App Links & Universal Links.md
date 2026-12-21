---
title: Flutter - Deep Links, App Links & Universal Links
aliases: [Flutter deep linking, Android App Links, iOS Universal Links, assetlinks.json, apple-app-site-association, AASA, app_links Flutter, deferred deep links, Firebase Dynamic Links replacement, flutter_deeplinking_enabled]
type: deep-dive
domain: mobile
tags: [domain/mobile, type/deep-dive, topic/flutter, topic/deep-links, topic/navigation, lang/dart]
status: draft
created: 2026-12-21
updated: 2026-12-21
version_checked: "Flutter 3.50.1 · deep-linking flag on by default since 3.27 · Firebase Dynamic Links shut down 2025-08-25 — 2026-12"
parent: "[[Flutter]]"
related: ["[[Flutter - Navigation & Routing]]", "[[Flutter - Supabase Integration, Auth & Realtime]]", "[[Flutter - Push Notifications & Background Work]]", "[[Next.js]]", "[[Cloudflare]]", "[[Flutter - Payments, In-App Purchases & Store Rules]]"]
---

# Flutter - Deep Links, App Links & Universal Links

> [!info] Deep dive of [[Flutter]]. Routing basics (go_router, redirects) live in [[Flutter - Navigation & Routing]]. This note covers the OS-level link plumbing.

> [!abstract] TL;DR
> - Use **verified `https` links**: **Android App Links** (`assetlinks.json`) and **iOS Universal Links** (`apple-app-site-association`). Use custom schemes (`myapp://`) only for OAuth callbacks and internal redirects.
> - Verification lives on **your web domain**. Most failures come from a wrong SHA-256 fingerprint, a redirect or a [[Cloudflare]] challenge in front of `/.well-known/`, or the wrong content type.
> - Since **Flutter 3.27** the engine passes incoming links to the router by default. If you also use `app_links`, Branch or AppsFlyer, **turn the Flutter flag off**, or the link is handled twice.
> - **Firebase Dynamic Links has been dead since 2025-08-25.** Deferred deep links (install first, then land on the right screen) now need a vendor (Branch, AppsFlyer, Adjust) or your own small link service.

## Concept
| Link type | Example | Verified? | Opens app when installed | Not installed | Use for |
|---|---|---|---|---|---|
| Custom scheme | `myapp://orders/42` | No: any app can claim it | Yes (Android may show a chooser) | Error / nothing | OAuth callbacks, payment-gateway returns |
| Android App Link | `https://app.example.my/orders/42` | Yes (`autoVerify` + `assetlinks.json`) | Yes, no chooser | Opens website | Shared links, emails, WhatsApp, QR |
| iOS Universal Link | same URL | Yes (Associated Domains + AASA) | Yes | Opens website in Safari | Same |
| Deferred deep link | `https://go.example.my/r/abc` | Vendor or own service | Yes | Store → install → **first launch routes to target** | Referral, marketing, invite flows |

**Launch states** you must handle:
- **Cold start**: the app wasn't running. The link arrives as the *initial* route or initial link.
- **Warm start**: the app is in the background. The link arrives as a *new* route or a stream event.
- **Logged out**: the target needs auth. Store the target, log in, then continue there (a router `redirect` with a `from` param).

## How It Works
```mermaid
sequenceDiagram
  participant U as User taps link
  participant OS as Android / iOS
  participant W as app.example.my/.well-known
  participant E as Flutter engine
  participant R as Router (go_router)
  Note over OS,W: At install/update: OS (Android) or Apple CDN (iOS) fetches the association file
  W-->>OS: assetlinks.json / AASA (200, JSON, no redirect)
  U->>OS: https://app.example.my/orders/42
  OS->>E: Intent / NSUserActivity (path matched)
  E->>R: route "/orders/42" (flag on) or app_links stream (flag off)
  R->>R: redirect: logged in? else /login?from=/orders/42
  R-->>U: OrderPage(id: 42)
```
- **Android 12+**: an `https` intent filter that fails verification **opens in the browser**. There's no app chooser anymore. Check the state with `pm get-app-links`.
- **iOS 14+**: the device doesn't fetch the AASA from your server. **Apple's CDN** does, and caches it, so changes can take hours to reach devices. Developer mode (`applinks:app.example.my?mode=developer`) skips the CDN on debug builds.
- Universal Links don't fire when the user **types or pastes** the URL into Safari, or taps a link to the same domain from that domain's own page. That's by design, not a bug.

## Practical Usage
### 1. Association files, served by Next.js
```ts
// app/.well-known/assetlinks.json/route.ts  (Next.js App Router)
export const dynamic = 'force-static';
export function GET() {
  return Response.json([{
    relation: ['delegate_permission/common.handle_all_urls'],
    target: {
      namespace: 'android_app',
      package_name: 'my.example.app',
      // Play Console → App integrity → App signing key SHA-256. Add the debug key only on staging domains
      sha256_cert_fingerprints: [process.env.ANDROID_SHA256_RELEASE!, process.env.ANDROID_SHA256_STAGING].filter(Boolean),
    },
  }]);
}
```
```ts
// app/.well-known/apple-app-site-association/route.ts  (no file extension)
export const dynamic = 'force-static';
export function GET() {
  return Response.json({
    applinks: { details: [{
      appIDs: ['ABCDE12345.my.example.app'],
      components: [
        { '/': '/orders/*' }, { '/': '/invite/*' },
        { '/': '/admin/*', exclude: true },        // keep web-only paths in the browser
      ],
    }] },
  });
}
```
[[Next.js]] on Coolify serves both with `Content-Type: application/json` at HTTP 200. Don't add middleware redirects (locale prefixes, `www` canonicalisation) on `/.well-known/*`.

### 2. Native config
```xml
<!-- android/app/src/main/AndroidManifest.xml, inside the MainActivity <activity> -->
<intent-filter android:autoVerify="true">
  <action android:name="android.intent.action.VIEW" />
  <category android:name="android.intent.category.DEFAULT" />
  <category android:name="android.intent.category.BROWSABLE" />
  <data android:scheme="https" android:host="app.example.my" android:pathPrefix="/orders" />
  <data android:scheme="https" android:host="app.example.my" android:pathPrefix="/invite" />
</intent-filter>
<!-- only when a plugin (app_links, Branch, AppsFlyer) owns link handling: -->
<meta-data android:name="flutter_deeplinking_enabled" android:value="false" />
```
```xml
<!-- ios/Runner/Runner.entitlements -->
<key>com.apple.developer.associated-domains</key>
<array><string>applinks:app.example.my</string></array>
<!-- ios/Runner/Info.plist, only when a plugin owns link handling -->
<key>FlutterDeepLinkingEnabled</key><false/>
```

### 3. Option A: let the router handle it (default, simplest)
```dart
final router = GoRouter(
  refreshListenable: authNotifier,
  redirect: (context, state) {
    final loggedIn = authNotifier.isLoggedIn;
    final goingToLogin = state.matchedLocation == '/login';
    if (!loggedIn && !goingToLogin) {
      return '/login?from=${Uri.encodeComponent(state.uri.toString())}';
    }
    return null;
  },
  routes: [
    GoRoute(path: '/orders/:id', builder: (_, s) => OrderPage(id: s.pathParameters['id']!)),
    GoRoute(path: '/invite/:code', builder: (_, s) => InvitePage(code: s.pathParameters['code']!)),
  ],
  errorBuilder: (_, s) => NotFoundPage(uri: s.uri), // unknown links must not crash
);
```

### 4. Option B: `app_links` (you need the raw URI: analytics, custom hosts, vendor params)
```dart
final _appLinks = AppLinks();
StreamSubscription<Uri>? _sub;

Future<void> initLinks(GoRouter router) async {
  // Cold start and warm start both arrive on uriLinkStream in recent versions. Check your version's docs.
  _sub = _appLinks.uriLinkStream.listen((uri) {
    if (uri.host != 'app.example.my') return;           // allowlist hosts
    analytics.log('deep_link_open', {'path': uri.path});
    router.go(uri.path + (uri.hasQuery ? '?${uri.query}' : ''));
  });
}
// dispose: _sub?.cancel();
```

### 5. Supabase auth callbacks
- Add `io.supabase.app://login-callback` (or the verified `https` callback) to **Auth → URL Configuration → Redirect URLs**. A link that isn't on the list falls back to the Site URL, which is the web app.
- `supabase_flutter` picks up auth callback links itself. Don't also push the callback path into the router, or you get a "no route" error page. See [[Flutter - Supabase Integration, Auth & Realtime]].

### 6. Test and verify
```bash
# Android: trigger, then inspect verification state
adb shell am start -a android.intent.action.VIEW -d "https://app.example.my/orders/42"
adb shell pm get-app-links my.example.app            # expect: app.example.my: verified
adb shell pm verify-app-links --re-verify my.example.app
# iOS simulator
xcrun simctl openurl booted "https://app.example.my/orders/42"
# What Apple's CDN actually cached for your domain
curl -s https://app-site-association.cdn-apple.com/a/v1/app.example.my | jq .
# Your origin: must be 200, application/json, no redirect
curl -sI https://app.example.my/.well-known/assetlinks.json
```
Google's Statement List tester (`digitalassetlinks.googleapis.com/v1/statements:list?source.web.site=...`) confirms what Google sees.

## Patterns & Anti-patterns
| Pattern | When | Anti-pattern to avoid |
|---|---|---|
| One URL shape for web and app (`/orders/42` works in both) | Every shared link | App-only paths that 404 on the website when the app isn't installed |
| IDs in the path, fetch data on the page | Detail screens | Passing objects or tokens in the link |
| `exclude: true` / narrow `pathPrefix` | Admin or web-only areas | Claiming `/*`, which hijacks password reset and Stripe pages into the app |
| `?from=` redirect after login | Auth-gated targets | Dropping the link after login (user lands on home and gives up) |
| One owner: Flutter flag **or** a plugin | Always | Flag on **and** `app_links`/Branch → double navigation |
| Short links via your own `/r/:code` table | Campaigns, QR codes | Hard-coding long query strings into printed QR codes |

## Performance & Trade-offs
- **Native verified links**: free, no SDK, no deferred linking, no click analytics. Enough for most client apps.
- **Vendor SDK (Branch / AppsFlyer / Adjust)**: deferred linking, attribution and dashboards. Costs money, adds an SDK with privacy and consent work (PDPA disclosure, iOS ATT for attribution), and is a single point of failure, as FDL showed.
- **DIY deferred linking**: a `/r/:code` page logs the click and sends the user to the store. On first launch the app asks your API for "pending invite for this device" (clipboard token, or Play Install Referrer on Android). It's reliable on Android and best-effort on iOS. Budget about 2–3 days.
- The AASA can be at most **128 KB**. Use `components` wildcards instead of listing paths.
- Cold-start cost: route-driven deep links skip the home screen. Make sure the target page can load its own data and doesn't depend on providers that home initialised.

## Tips & Reminders
> [!tip] In ZP's stack
> - Serve `/.well-known/*` from the Next.js app on the **same host** as shared links. Put a **Cloudflare WAF skip rule** on `/.well-known/` so Bot Fight Mode and challenges never hit Apple's CDN or Google's verifier.
> - WhatsApp, Telegram and email in-app browsers often **don't trigger** Universal Links. Add a visible "Open in app" button on the web page that links to the same URL.
> - For payment gateway returns (Billplz, iPay88, Stripe Checkout), return to a verified `https` page that both shows the status on the web and opens the app. Never rely only on `myapp://` returns.

> [!tip] Checklist before release
> 1. Release SHA-256 from **Play App Signing**, not the upload key.
> 2. Team ID + bundle ID in `appIDs` match the build's entitlements.
> 3. `curl -I` shows 200 + `application/json`, no 301/302.
> 4. `pm get-app-links` shows verified on a release build.
> 5. Cold-start, warm-start and logged-out paths each tested on a real device.

## Version Notes
| Version / date | Change |
|---|---|
| Android 12 (API 31) | Unverified `https` links open in the browser. No disambiguation dialog. `pm verify-app-links` / `get-app-links` tooling |
| iOS 14 | AASA fetched via Apple's CDN, not the device. `?mode=developer` for debug builds |
| Flutter 3.27 (2024-12) | Deep-linking flag **default on** (`flutter_deeplinking_enabled` / `FlutterDeepLinkingEnabled`). Apps using third-party link plugins must set it to `false` |
| Firebase Dynamic Links | **Shut down 2025-08-25.** Existing `page.link` URLs no longer resolve. Google points to App Links / Universal Links |
| Flutter 3.35 | Vendor docs (Singular) report changes to how links are processed. Re-test plugin-based handling when upgrading |
| Flutter 3.50 (2026-11) | No deep-link API changes reported |

> [!warning] Unverified — check before relying on this
> The 3.35 link-processing change comes from vendor documentation, and the iOS `FlutterDeepLinkingEnabled` key from Branch/AppsFlyer guides. Check the Flutter breaking-changes index before upgrading an app that uses link plugins.

## Critical Issues & Gotchas
> [!danger] Wrong fingerprint = silent failure in production
> Debug builds verify (debug key in `assetlinks.json`), but the Play Store build is signed with **Google's app signing key**. Without that SHA-256, every shared link opens the browser for all users and nothing errors. Always copy it from Play Console.

> [!danger] Deep links are untrusted input
> Anyone can craft `https://app.example.my/invite/<anything>` or `myapp://pay?amount=1`. Validate every parameter. Never auto-run actions (pay, accept invite, delete) from a link without a confirmation screen. Never accept a `redirect=` param pointing off-domain, which is an open redirect. Custom schemes can be **claimed by another app**, so never put OAuth codes on them without PKCE.

> [!danger] Dead link infrastructure
> Printed QR codes and old emails that still point to `*.page.link` (FDL) are dead for good. If a client had FDL, replace the links with your own domain (`/r/:code`) and keep that domain for as long as the printed material exists.

> [!warning] Gotchas
> - Cloudflare "Under Attack" mode, Bot Fight Mode or a login wall on `/.well-known/` breaks verification only for the verifiers. Browsers still look fine.
> - The Flutter flag plus FlutterFlow (or another generator) can produce a **duplicate manifest entry** and a merge error. Keep exactly one.
> - Apple's CDN cache means AASA fixes aren't instant. Plan link changes a day before launch.
> - Android path matching is case-sensitive, and `pathPrefix="/orders"` also matches `/ordersXYZ`. Use `pathPattern` or route-level validation.

## Related
- [[Flutter]]
- [[Flutter - Navigation & Routing]] — go_router redirects, route params
- [[Flutter - Supabase Integration, Auth & Realtime]] — auth callback links
- [[Flutter - Push Notifications & Background Work]] — notification taps that open deep links
- [[Flutter - Payments, In-App Purchases & Store Rules]] — gateway returns via links
- [[Next.js]] — serving association files and web fallbacks
- [[Cloudflare - DNS, Email Authentication & Domain Ops]] — domain and WAF rules in front of `/.well-known`

## References
- https://docs.flutter.dev/ui/navigation/deep-linking
- https://docs.flutter.dev/release/breaking-changes/deep-links-flag-change
- https://developer.android.com/training/app-links/verify-android-applinks
- https://developer.apple.com/documentation/xcode/supporting-associated-domains
- https://firebase.google.com/support/dynamic-links-faq
- https://pub.dev/packages/app_links
