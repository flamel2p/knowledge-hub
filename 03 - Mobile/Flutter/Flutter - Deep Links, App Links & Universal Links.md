---
title: Flutter - Deep Links, App Links & Universal Links
aliases: [Flutter deep linking, Android App Links, iOS Universal Links, assetlinks.json, apple-app-site-association, AASA, deferred deep links, app_links]
type: deep-dive
domain: mobile
tags: [domain/mobile, type/deep-dive, topic/flutter, topic/deep-links, topic/navigation, topic/auth, lang/dart]
status: draft
created: 2026-12-23
updated: 2026-12-23
version_checked: "Flutter 3.50 (deep-link flag default true since 3.27) · go_router 18.x · app_links 7.0.0 (date unverified) · FDL shut down — 2026-12"
parent: "[[Flutter]]"
related: ["[[Flutter - Navigation & Routing]]", "[[Flutter - Supabase Integration, Auth & Realtime]]", "[[Next.js]]", "[[Cloudflare]]", "[[OAuth 2.0 & OIDC]]", "[[Flutter - App Security, Obfuscation & Secure Storage]]"]
---

# Flutter - Deep Links, App Links & Universal Links

> [!info] Deep dive of [[Flutter]]

> [!abstract] TL;DR
> Use **verified https links**: Android App Links via `assetlinks.json` and iOS Universal Links via `apple-app-site-association`. Both files sit on your own domain under `/.well-known/`. Flutter routes incoming links into go_router by default (on since Flutter 3.27). Most failures happen on the server side: a redirect, a wrong content type, a WAF challenge, or the upload-key fingerprint instead of the Play signing key. Custom schemes are hijackable, so only use them for PKCE auth callbacks. Firebase Dynamic Links is gone, so you now build deferred deep links yourself or pay a vendor.

## Concept
| Kind | Example | Verified ownership | Fallback if app missing | Hijack risk |
|---|---|---|---|---|
| Custom scheme | `my.rarticle.app://login-callback` | None. Any app can claim it | Error / nothing | **High** |
| Android App Link | `https://app.example.my/orders/42` + `autoVerify` | `assetlinks.json` (SHA-256 of signing cert) | Opens in browser | Low |
| iOS Universal Link | same URL + Associated Domains | AASA (Team ID + bundle ID) | Opens in Safari | Low |
| Deferred deep link | Link → store → install → first launch lands on `/invite/abc` | Vendor SDK or Play Install Referrer | n/a | Medium (param tampering) |

- One https URL serves three audiences: app installed → app opens; not installed → [[Next.js]] page renders (with a store badge); crawlers → SEO page.
- Flutter's built-in handling hands the URL path to the `Router`, which matters for [[Flutter - Navigation & Routing]]. Plugins like `app_links` give you a raw `Stream<Uri>` for custom handling.

## How It Works
```mermaid
sequenceDiagram
  participant OS as Android / iOS
  participant Web as app.example.my (Cloudflare → Traefik → Next.js)
  participant App as Flutter app
  OS->>Web: install / update: GET /.well-known/assetlinks.json | AASA (Apple via its CDN)
  Web-->>OS: 200 application/json (no redirect)
  Note over OS: domain verified, stored per app
  OS->>App: user taps https://app.example.my/orders/42
  App->>App: engine → RouteInformation → GoRouter redirect → /orders/42
```
- **Android**: verification runs at install/update for every `autoVerify` host. On Android 12+, an unverified host opens in the **browser**, with no chooser dialog. Check the state with `pm get-app-links`.
- **iOS 14+**: devices fetch AASA from **Apple's CDN** (`app-site-association.cdn-apple.com`), not from your server. The CDN caches the file, so a fix can take hours to propagate. You can bypass it only with `applinks:host?mode=developer` on dev devices with Developer Mode on.
- **Flutter**: `flutter_deeplinking_enabled` (Android meta-data) and `FlutterDeepLinkingEnabled` (Info.plist) both default to **true** since 3.27. The engine forwards both cold-start and warm links to the `Router`. Set them to `false` when a third-party SDK or `app_links` owns routing, so links aren't handled twice.

## Practical Usage
**Android** (`android/app/src/main/AndroidManifest.xml`, main activity):
```xml
<meta-data android:name="flutter_deeplinking_enabled" android:value="true" />
<intent-filter android:autoVerify="true">
  <action android:name="android.intent.action.VIEW" />
  <category android:name="android.intent.category.DEFAULT" />
  <category android:name="android.intent.category.BROWSABLE" />
  <data android:scheme="https" android:host="app.example.my" android:pathPrefix="/orders" />
  <data android:scheme="https" android:host="app.example.my" android:pathPrefix="/invite" />
</intent-filter>
```
**iOS** (`Runner.entitlements` + `Info.plist`):
```xml
<key>com.apple.developer.associated-domains</key>
<array>
  <string>applinks:app.example.my</string>
  <!-- dev only: <string>applinks:staging.example.my?mode=developer</string> -->
</array>
<!-- Info.plist -->
<key>FlutterDeepLinkingEnabled</key>
<true/>
```
**Server files** (one per host: apex, `www` and `staging` each need their own):
```json
[{ "relation": ["delegate_permission/common.handle_all_urls"],
   "target": { "namespace": "android_app", "package_name": "my.rarticle.app",
     "sha256_cert_fingerprints": ["<Play App Signing SHA-256>", "<debug/upload SHA-256 for internal builds>"] } }]
```
```json
{ "applinks": { "details": [{
    "appIDs": ["ABCDE12345.my.rarticle.app"],
    "components": [
      { "/": "/orders/*", "comment": "order detail" },
      { "/": "/invite/*" },
      { "/": "/admin/*", "exclude": true }
    ] }] } }
```
**Hosting on Next.js** (App Router route handlers beat `public/`, because AASA has no extension and would be served as `application/octet-stream`):
```ts
// app/.well-known/apple-app-site-association/route.ts
export const dynamic = "force-static";
export function GET() {
  return Response.json(aasa, { headers: { "Cache-Control": "public, max-age=3600" } });
}
// middleware.ts — never auth/locale-redirect these paths
export const config = { matcher: ["/((?!\\.well-known|_next|favicon.ico).*)"] };
```
**go_router handling** (validate before you navigate):
```dart
final router = GoRouter(
  refreshListenable: authListenable,
  redirect: (context, state) {
    final uri = state.uri;
    if (uri.host == 'login-callback' || uri.path.startsWith('/login-callback')) return '/'; // host if the full custom-scheme URI arrives, path if the engine strips it; supabase_flutter consumes ?code=
    if (!_allowedRoots.contains(uri.pathSegments.firstOrNull ?? '')) return '/'; // first segment allow-listed, e.g. {'', 'order', 'invite'}; unknown → home, log it
    if (!auth.isSignedIn && uri.path != '/login') {
      return '/login?from=${Uri.encodeComponent(uri.path)}';      // resume after login
    }
    return null;
  },
  onException: (_, state, router) => router.go('/'),               // never a blank screen
  routes: [/* ... */],
);
```
- **Wrong way**: reading `Uri.base` or an `app_links` stream in some widget, then calling `Navigator.push` from it. That races cold start and duplicates the router's work.
- **Supabase auth redirect** ([[Flutter - Supabase Integration, Auth & Realtime]]): `signInWithOtp(email:, emailRedirectTo: 'my.rarticle.app://login-callback')`. Add the exact URL to Auth → URL Configuration → Redirect URLs. `supabase_flutter` listens for the link itself (PKCE `?code=` exchange). The router only has to get out of the way.

**Testing**:
```bash
adb shell am start -W -a android.intent.action.VIEW -c android.intent.category.BROWSABLE -d "https://app.example.my/orders/42" my.rarticle.app
adb shell pm get-app-links my.rarticle.app            # expect "verified" per host
adb shell pm verify-app-links --re-verify my.rarticle.app
xcrun simctl openurl booted "https://app.example.my/orders/42"
curl -sI https://app.example.my/.well-known/assetlinks.json         # 200, application/json, no Location
curl -s https://app-site-association.cdn-apple.com/a/v1/app.example.my  # what iOS actually sees
```
- Google's validator: `https://digitalassetlinks.googleapis.com/v1/statements:list?source.web.site=https://app.example.my&relation=delegate_permission/common.handle_all_urls`.
- Test from a real tap (Notes, Messages, Gmail), not by pasting into the address bar. Typing a URL in Safari never opens the app.

## Patterns & Anti-patterns
| Pattern | When | Anti-pattern to avoid |
|---|---|---|
| Verified https links on a dedicated subdomain (`app.`) | All shareable links | Custom schemes in emails/WhatsApp (hijackable, dead if app missing) |
| Custom scheme **only** for PKCE auth callbacks | Supabase/OAuth return | Passing tokens/implicit-flow fragments via a custom scheme |
| Allow-list path prefixes in `redirect` | Every app | Navigating to whatever path arrives |
| IDs in the path, load and authorize server-side | Detail routes | Trusting `?role=`, `?tenant=`, `?amount=` from the link |
| Links trigger *navigation*, user confirms *actions* | Payments, deletes, invites | `/pay?amount=…` auto-executing on open |
| Exclude `/.well-known/*` from auth, i18n and WAF | Next.js + Cloudflare | `/.well-known/…` → 307 → `/en/.well-known/…` |
| Server-side invite codes for deferred flows | No-budget deferred linking | Fingerprinting IP+UA (unreliable, privacy risk) |

## Performance & Trade-offs
- **Cold start**: the initial link arrives before first frame. Keep `redirect` synchronous by reading cached auth. A network call in `redirect` delays the first screen.
- **AASA limits**: 128 KB uncompressed max. Use `components` wildcards, not one entry per path.
- **Deferred deep links after FDL**:
  - **Vendors** (Branch, AppsFlyer, Adjust, Airbridge): full deferred links plus attribution. They cost money, add an SDK and raise privacy disclosure duties.
  - **DIY Android**: the Play Install Referrer API (`&referrer=invite%3Dabc` on the Play URL, read once on first launch). Reliable and free.
  - **DIY iOS**: no equivalent. Options are a clipboard handoff (triggers the paste prompt), asking the user to re-tap the link, or a typed code. Simplest: **invite code stored server-side**, claimed after sign-up.
- **Cache**: 1 h TTL on the `.well-known` files is a good trade. Apple's CDN adds its own delay, so plan file changes before a release.

## Tips & Reminders
> [!tip]
> - Pull the release SHA-256 from **Play Console → App integrity → App signing**. Keep the upload/debug fingerprints in the same array for internal testing.
> - Changing `appIDs` (Team ID or bundle ID) or adding a host needs a **new app build**: entitlements and manifests ship in the binary.
> - Log every received link (`[app:deeplink]`, path only, never query tokens) to spot broken campaigns.
> - Each host is verified separately: `example.my` ≠ `www.example.my`. Serve the files on every host listed, with no apex↔www redirect on these paths.

> [!tip] In ZP's stack
> - Serve both files from the **Next.js** app on [[Coolify]] via route handlers. Exclude `/.well-known` from [[Next.js - Middleware, Auth & Multi-Tenant Routing|middleware]] auth and locale redirects.
> - In [[Cloudflare]], add a WAF skip rule for `/.well-known/*` so Managed Challenge and Under Attack (Security Level) don't block Apple and Google fetchers. Bot Fight Mode **can't be skipped**: turn it off on that zone, or use Super Bot Fight Mode (Pro+) and skip it. See [[Cloudflare - WAF Custom Rules & DDoS Protection]]. Use a cache rule with a short TTL, and keep "Always Use HTTPS" on.
> - The custom scheme needs its own registration: an Android `<intent-filter>` with `<data android:scheme="my.rarticle.app" android:host="login-callback"/>` (no `autoVerify`), and an iOS `CFBundleURLTypes` entry with `CFBundleURLSchemes = [my.rarticle.app]`.
> - [[Traefik]] should only redirect http→https, never rewrite these paths.
> - Supabase magic links and OAuth return to `my.rarticle.app://login-callback` (PKCE). go_router's `redirect` bounces the callback (seen as host `login-callback` or path `/login-callback`, depending on how the link arrives) to `/`, and auth state then drives the real route.
> - Keep the `?from=` resume path relative and allow-listed.

## Version Notes
| Version / date | Change |
|---|---|
| iOS 14 (2020) | AASA fetched via Apple CDN; `components` syntax replaces `paths`; `?mode=developer` |
| Android 12 (2021) | Unverified web links open in browser by default. Per-host verification. `pm verify-app-links` |
| Flutter 3.27 (2024-12) | `flutter_deeplinking_enabled` / `FlutterDeepLinkingEnabled` default **false → true**. Set `false` if a plugin (app_links, Branch, AppsFlyer) handles links |
| 2025-08-25 | **Firebase Dynamic Links shut down**. `*.page.link` URLs stop resolving |
| go_router 15.0+ | Case-sensitive path matching. Normalise generated links |
| app_links 7.0.0 | Current major on pub.dev (Android/iOS/desktop/web, Apache-2.0) |

> [!warning] Unverified — check before relying on this
> - app_links 7.0.0's release date and breaking changes weren't confirmed.
> - A vendor (Singular) claims Flutter 3.35 changed link interception order versus third-party SDKs. Official docs don't mention it.
> - Firebase's FAQ also mentions a **2027-01-11** sunset heading, possibly for residual FDL-dependent features such as Auth email links. Read the Firebase FAQ before relying on any FDL-related path.
> - Android 15+ "dynamic App Links" (server-side exclusions and query matching in `assetlinks.json`) weren't verified this run.

## Critical Issues & Gotchas
> [!danger] Custom-scheme hijacking
> Any app can register `my.rarticle.app://`. On Android, a malicious app with the same intent filter can win the chooser or be picked silently. Never put tokens, OTPs or implicit-flow fragments in custom-scheme URLs. Use PKCE, so a stolen `code` is useless without the on-device verifier ([[OAuth 2.0 & OIDC - Flows, PKCE & Token Lifecycle]]).

> [!danger] Upload-key fingerprint = links work in QA, break in production
> Debug and sideloaded builds verify fine. Play-installed builds are re-signed with the **Play App Signing** key and silently fall back to the browser. Always include the Play signing SHA-256.

> [!danger] Redirects or challenges on `/.well-known/*` kill verification
> Apple and Google don't follow redirects or solve JS challenges. Common breakers:
> - Next.js locale middleware
> - auth middleware
> - a Cloudflare challenge
> - a trailing-slash rule
> - apex→www redirects
>
> Any of these makes links open in the browser with no error anywhere. `curl -I` every host after every infra change.

> [!danger] Magic links consumed by email scanners and cross-device PKCE
> - Outlook Safe Links and corporate gateways pre-fetch URLs, which can burn single-use magic links.
> - PKCE links opened on another device (link on the desktop, app on the phone) fail because the code verifier lives on the phone.
> - Offer a **6-digit OTP code** fallback (`verifyOTP`) alongside the link.

> [!warning] Gotchas
> - Deep-link params are untrusted input. Validate the type, length and allow-list, and authorize with RLS ([[OWASP Top 10]]). Open-redirect via `?from=https://evil` must be impossible.
> - With the Flutter flag on **and** `app_links` or a vendor SDK, links can be handled twice (double push). Pick one owner.
> - In-app browsers (Instagram, Facebook, some WhatsApp flows) often don't trigger Universal Links. Show an "Open in app" button on the web fallback page.
> - A same-domain tap in Safari stays in Safari by design. Link to the app from a different subdomain (`www.` → `app.`).

## Related
- [[Flutter]]
- [[Flutter - Navigation & Routing]] — go_router `redirect`, route design deep links land on
- [[Flutter - Supabase Integration, Auth & Realtime]] — magic-link/OAuth callback config
- [[OAuth 2.0 & OIDC]] — PKCE, redirect URI validation
- [[Next.js]] — hosts `.well-known` files and web fallbacks
- [[Cloudflare]] — WAF/cache rules for verification fetchers
- [[Flutter - App Security, Obfuscation & Secure Storage]] — broader app hardening

## References
- Flutter deep linking: https://docs.flutter.dev/ui/navigation/deep-linking
- Deep links flag change (3.27): https://docs.flutter.dev/release/breaking-changes/deep-links-flag-change
- Android App Links: https://developer.android.com/training/app-links
- Apple Supporting associated domains: https://developer.apple.com/documentation/xcode/supporting-associated-domains
- app_links: https://pub.dev/packages/app_links
- go_router: https://pub.dev/packages/go_router
- Firebase Dynamic Links FAQ: https://firebase.google.com/support/dynamic-links-faq
- Supabase redirect URLs: https://supabase.com/docs/guides/auth/redirect-urls
- Play Install Referrer: https://developer.android.com/google/play/installreferrer
