---
title: Flutter - Deep Links, App Links & Universal Links
aliases: [Flutter deep linking, Android App Links, iOS Universal Links, assetlinks.json, apple-app-site-association, AASA, app_links, custom URL scheme]
type: deep-dive
domain: mobile
tags: [domain/mobile, type/deep-dive, topic/flutter, topic/deep-links, topic/navigation, lang/dart]
status: draft
created: 2026-12-25
updated: 2026-12-25
version_checked: "Flutter 3.50 · go_router 18.x · app_links 7.0.0 · Android 15+ Dynamic App Links — 2026-12"
parent: "[[Flutter]]"
related: ["[[Flutter - Navigation & Routing]]", "[[Flutter - Supabase Integration, Auth & Realtime]]", "[[Flutter - Push Notifications & Background Work]]", "[[Next.js]]", "[[Cloudflare]]", "[[Supabase]]"]
---

# Flutter - Deep Links, App Links & Universal Links

> [!info] Deep dive of [[Flutter]]

> [!abstract] TL;DR
> A deep link is a URI the OS hands to your app. **Custom schemes** (`myapp://`) work without a server, but any app can claim them. **Verified https links** (Android App Links, iOS Universal Links) need a domain-ownership file under `/.well-known/` and fall back to the website.
> Since Flutter 3.27 the engine passes incoming links to the `Router` by default, so [[Flutter - Navigation & Routing|go_router]] gets them with no plugin.
> Remember this: most "broken deep link" bugs are **server bugs**. Common causes are the wrong signing fingerprint, a redirect, a CDN challenge, or the wrong `Content-Type` on the `.well-known` files.

## Concept

| | Custom scheme | Android App Links | iOS Universal Links |
|---|---|---|---|
| Form | `myapp://orders/42` | `https://app.example.my/orders/42` | `https://app.example.my/orders/42` |
| Ownership proof | None. Any app can register the scheme | `/.well-known/assetlinks.json` + `autoVerify` | `/.well-known/apple-app-site-association` + Associated Domains entitlement |
| App not installed | Error, or nothing happens | Opens the website | Opens the website |
| Disambiguation dialog | Possible (Android) | None once verified | None |
| Hijack risk | High. Don't put secrets in these URLs | Low | Low |
| Use for | OAuth callbacks (PKCE), dev builds, internal tools | Shared links, emails, WhatsApp, QR codes | Same |

- **Deferred deep links** (install first, then open the matching screen) are **not** an OS feature. You need Branch, AppsFlyer or Adjust, or your own approach (Play Install Referrer, or a clipboard/server token on iOS). Firebase Dynamic Links used to do this and shut down on **2025-08-25**.
- Android 12+ changed one thing: **unverified** https links now open in the default browser instead of showing a chooser. So `autoVerify` passing is required, not just nice to have.

## How It Works

```mermaid
sequenceDiagram
  participant U as User taps link
  participant OS as Android / iOS
  participant CDN as Domain (.well-known)
  participant E as Flutter engine
  participant R as Router (go_router)
  OS->>CDN: At install/update: fetch assetlinks.json / AASA (Apple via its CDN)
  CDN-->>OS: App ID + fingerprint / paths → domain verified
  U->>OS: https://app.example.my/orders/42
  OS->>E: Intent (Android) / NSUserActivity (iOS)
  E->>R: didPushRouteInformation(uri) — cold start = initial route
  R->>R: redirect (auth guard) → match route → build stack
```

- **Verification happens at install or update time, not when the link is tapped.** Android's verifier fetches `https://<host>/.well-known/assetlinks.json` for each host that has `autoVerify="true"`. On Android 12+ each host is verified on its own. iOS gets the AASA from **Apple's CDN** (`app-site-association.cdn-apple.com`), not from your server. Apple's CDN caches it for up to about 24–48 h.
- **Cold start**: the URI becomes the initial route, and your `initialLocation` is ignored. **Warm start**: the engine calls `didPushRouteInformation` and go_router runs `go()` to the new URI. That replaces the stack.
- **Flag**: `flutter_deeplinking_enabled` (Android meta-data) / `FlutterDeepLinkingEnabled` (iOS Info.plist) defaults to **true since Flutter 3.27**. Set it to `false` when a plugin (app_links, Branch, AppsFlyer) handles links. Otherwise both handle the same link.
- **Android 15+ Dynamic App Links**: path, query and fragment rules (including exclusions) can live in `assetlinks.json` under `dynamic_app_link_components`. You can change them without a new release, but they can **never widen** what the manifest's intent filter declares.

## Practical Usage

### Android: `AndroidManifest.xml`
```xml
<activity android:name=".MainActivity" android:launchMode="singleTop" ...>
  <meta-data android:name="flutter_deeplinking_enabled" android:value="true" />
  <!-- Verified https App Links: one filter per verified host group -->
  <intent-filter android:autoVerify="true">
    <action android:name="android.intent.action.VIEW" />
    <category android:name="android.intent.category.DEFAULT" />
    <category android:name="android.intent.category.BROWSABLE" />
    <data android:scheme="https" android:host="app.example.my" />
    <data android:pathPrefix="/orders" />
    <data android:pathPrefix="/invite" />
  </intent-filter>
  <!-- Custom scheme for OAuth/magic-link callbacks; keep it in a SEPARATE filter -->
  <intent-filter>
    <action android:name="android.intent.action.VIEW" />
    <category android:name="android.intent.category.DEFAULT" />
    <category android:name="android.intent.category.BROWSABLE" />
    <data android:scheme="io.supabase.myapp" android:host="login-callback" />
  </intent-filter>
</activity>
```
- Don't mix `http(s)` and a custom scheme in one `autoVerify` filter. `<data>` tags inside a filter combine as a cross-product, so you'd end up verifying hosts you never meant to.

### `/.well-known/assetlinks.json`
```json
[{
  "relation": ["delegate_permission/common.handle_all_urls"],
  "target": {
    "namespace": "android_app",
    "package_name": "my.example.app",
    "sha256_cert_fingerprints": [
      "AA:BB:...:PLAY_APP_SIGNING_KEY",
      "CC:DD:...:UPLOAD_OR_DEBUG_KEY_FOR_INTERNAL_BUILDS"
    ]
  }
}]
```

### iOS: entitlement + AASA
```xml
<!-- ios/Runner/Runner.entitlements (Xcode → Signing & Capabilities → Associated Domains) -->
<key>com.apple.developer.associated-domains</key>
<array>
  <string>applinks:app.example.my</string>
  <!-- dev only: <string>applinks:staging.example.my?mode=developer</string> -->
</array>
```
```jsonc
// https://app.example.my/.well-known/apple-app-site-association  (no extension, application/json, no redirect)
{
  "applinks": {
    "details": [{
      "appIDs": ["ABCDE12345.my.example.app"],
      "components": [
        { "/": "/auth/*", "exclude": true, "comment": "web-only auth pages" },
        { "/": "/orders/*" },
        { "/": "/invite/*", "?": { "code": "?*" } }
      ]
    }]
  }
}
```
- Components are checked **in order** and the first match wins, so put `exclude` rules first. If you also register a custom scheme, add `CFBundleURLTypes` to `Info.plist`.

### Routing the link (go_router, no plugin)
```dart
GoRouter(
  refreshListenable: auth,
  redirect: (context, state) {
    final uri = state.uri;                                  // full incoming deep link
    if (uri.path == '/login-callback') return null;         // let supabase_flutter finish
    if (auth.session == null && uri.path != '/login') {
      return '/login?from=${Uri.encodeComponent(uri.toString())}';
    }
    return null;
  },
  routes: [/* /orders/:id, /invite/:code … */],
  errorBuilder: (_, s) => NotFoundPage(uri: s.uri),         // unknown paths: never a blank screen
);
```

### Plugin route (app_links) when you need the raw URI
```dart
// Set flutter_deeplinking_enabled=false / FlutterDeepLinkingEnabled=false first.
final appLinks = AppLinks();
final initial = await appLinks.getInitialLink();             // cold start
final sub = appLinks.uriLinkStream.listen(_handle);          // warm start; cancel in dispose
```

### Testing commands
```bash
# Android: fire a link, then inspect verification state
adb shell am start -W -a android.intent.action.VIEW -c android.intent.category.BROWSABLE \
  -d "https://app.example.my/orders/42" my.example.app
adb shell pm verify-app-links --re-verify my.example.app
adb shell pm get-app-links my.example.app        # want: app.example.my: verified
# iOS simulator / device
xcrun simctl openurl booted "https://app.example.my/orders/42"
# Server checks: 200, application/json, no 3xx
curl -sI https://app.example.my/.well-known/assetlinks.json
curl -s  https://app-site-association.cdn-apple.com/a/v1/app.example.my   # what Apple actually serves
```

## Patterns & Anti-patterns
| Pattern | When | Anti-pattern to avoid |
|---|---|---|
| https App/Universal Links for anything shared | Emails, WhatsApp, QR, marketing | Sharing `myapp://` links (dead without the app, hijackable) |
| Website mirrors every linked path (fallback page + store badge) | Every App Link | Linking to paths that 404 on the web |
| Route through `redirect`, re-check auth, load by ID | Every deep-linked screen | Trusting path/query params for authorization |
| One handler: the Router **or** a plugin | All apps | Router default + app_links + Branch all handling the same URI |
| Narrow `pathPrefix` + AASA `exclude` rules | Shared web/app domain | `handle_all_urls` on `/*`, which hijacks web-only pages like `/auth/*` and `/admin` |
| Custom scheme only for OAuth PKCE callbacks | Supabase/Google auth | Magic-link tokens in custom-scheme URLs |

## Performance & Trade-offs
- **Cold-start cost**: a deep link lands on a detail page with no warm caches. Show a skeleton and fetch by ID. Don't block on a full app bootstrap.
- **AASA size limit**: 128 KB uncompressed. Use component wildcards, not one entry per path.
- **Propagation delay**: AASA changes go through Apple's CDN in about 24–48 h. Android re-verifies on install or update, or with the `--re-verify` command. Dynamic App Links rule changes reach Android 15+ devices "on their own schedule".
- **Third-party link SDKs** (Branch, AppsFlyer) add deferred links and attribution, but cost money, add SDK weight, and raise PDPA/ATT consent questions. If you only need direct links, verified links plus your own `/invite/:code` table cover most needs.

## Tips & Reminders
> [!tip]
> - List every signing fingerprint you ship: Play App Signing, upload key, plus debug/CI keys for internal builds.
> - Log every incoming URI (path only, never tokens) as a breadcrumb. Unknown paths go to `errorBuilder` with a `console`/Sentry warning.
> - Universal Links do **not** fire when the user types the URL in Safari, or taps a same-domain link inside Safari. Test from Notes, Messages or Mail.
> - If a user long-presses and picks "Open in Safari", iOS remembers that choice for the domain. They undo it with the banner's "Open" button.
> - Push-notification taps are deep links too. Send a `route` field in the payload and pass it to `router.go()` ([[Flutter - Push Notifications & Background Work]]).

> [!tip] In ZP's stack
> - **[[Next.js]] serves the `.well-known` files.** Put static files in `public/.well-known/`, or use a route handler that sets the headers explicitly:
>   ```ts
>   // app/.well-known/apple-app-site-association/route.ts
>   export const dynamic = "force-static";
>   export function GET() {
>     return Response.json(aasa, { headers: { "Cache-Control": "public, max-age=3600" } });
>   }
>   ```
>   Exclude `/.well-known/*` from i18n/auth middleware `matcher`s and from trailing-slash or `www` redirects.
> - **[[Cloudflare]]**: add a WAF skip rule for `/.well-known/*` (Bot Fight Mode, Under Attack, Turnstile challenges). Apple's and Google's fetchers can't solve challenges, so verification fails quietly. Keep the apex/`www` redirect away from the verified host.
> - **[[Supabase]] auth** ([[Flutter - Supabase Integration, Auth & Realtime]]): add `io.supabase.myapp://login-callback` (and/or `https://app.example.my/login-callback`) to **Auth → URL Configuration → Redirect URLs**. Pass it as `emailRedirectTo` / `redirectTo`. Keep the PKCE flow (the `supabase_flutter` default), so the link carries a one-time `code`, not tokens.

## Version Notes
| Version / date | Change |
|---|---|
| Android 12 (2021) | Unverified web links open in the browser. Per-host verification. `pm get-app-links` / `verify-app-links` |
| iOS 14 (2020) | AASA fetched via Apple CDN. `?mode=developer` for dev domains |
| Flutter 3.27 (2024-12) | `flutter_deeplinking_enabled` / `FlutterDeepLinkingEnabled` default **false → true**. Disable when using a link plugin |
| 2025-08-25 | **Firebase Dynamic Links shut down**. `page.link` URLs are dead |
| Android 15+ | **Dynamic App Links** (`dynamic_app_link_components` in assetlinks.json) |
| app_links 7.0.0 | Supports iOS **UIScene** lifecycle (Flutter 3.38 scene migration). Min Flutter 3.38.1, iOS 13. Backward compatible with v6 setups |
| go_router 17–18 | Case-sensitive path matching (since 16), `onDidRemovePage`. See [[Flutter - Navigation & Routing]] |

> [!warning] Unverified — check before relying on this
> One SDK vendor reports that Flutter 3.35 changed `didPushRouteInformation` so the engine decodes links before third-party SDKs see them. That isn't confirmed in Flutter's own docs. Also not confirmed: whether app_links 7.0.0 is still the latest on pub.dev, any Android 16-specific App Links changes, and a reported Play services fix (2026-09) for Dynamic App Links rules being skipped intermittently.

## Critical Issues & Gotchas
> [!danger] Play App Signing fingerprint missing → links open the browser in production only
> Local and debug builds verify fine, but store installs are signed by Google's key. Copy the SHA-256 from **Play Console → Test and release → App integrity** into `assetlinks.json`. Check it with `pm get-app-links` on a store or internal-testing install.

> [!danger] Email scanners use up one-time magic links
> Outlook Safe Links, Gmail and corporate gateways pre-fetch URLs. A magic link that redeems on GET is burned before the user taps it ("link expired"). Use PKCE, an OTP code entry, or a web landing page that needs a tap before it redeems.

> [!danger] Deep links are untrusted input
> On cold start, `/orders/42?tenant=x` skips every screen that would normally set context first. Re-check auth in `redirect`, enforce RLS on the server, and validate `from=`/`next=` against an allowlist. Otherwise you have an **open redirect** inside the app and on the web fallback. Custom schemes can be registered by malicious apps, so never send tokens through them except PKCE codes.

> [!warning] Gotchas
> - A 3xx redirect, an HTML 404, or `text/plain` on either `.well-known` file breaks verification. So does Cloudflare's "Always Use HTTPS" sending HTTP requests to a different host.
> - Double handling: Router default plus app_links or Branch means two navigations, or a "page not found" from whichever handler loses.
> - Removing a migrated `page.link` domain kills old marketing links. Redirect them on the web to the new App Link paths.
> - Universal Links in in-app browsers (Instagram, Facebook, some WhatsApp versions) often stay in the webview. Add an "Open in app" button on the fallback page.

## Related
- [[Flutter]]
- [[Flutter - Navigation & Routing]] — go_router route tree, `redirect`, `errorBuilder`
- [[Flutter - Supabase Integration, Auth & Realtime]] — OAuth/magic-link callbacks, PKCE
- [[Flutter - Push Notifications & Background Work]] — notification taps as deep links
- [[Next.js]] — hosts the `.well-known` files and web fallbacks
- [[Cloudflare]] — WAF/challenge rules that can break verification

## References
- Flutter deep linking: https://docs.flutter.dev/ui/navigation/deep-linking
- Deep links flag change (3.27): https://docs.flutter.dev/release/breaking-changes/deep-links-flag-change
- Android App Links (incl. Dynamic App Links): https://developer.android.com/training/app-links/about
- Verify / test App Links: https://developer.android.com/training/app-links/verify-android-applinks
- Apple Universal Links: https://developer.apple.com/documentation/xcode/supporting-associated-domains
- app_links changelog: https://pub.dev/packages/app_links/changelog
- Supabase redirect URLs: https://supabase.com/docs/guides/auth/redirect-urls
