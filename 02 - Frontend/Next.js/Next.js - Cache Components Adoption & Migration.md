---
title: Next.js - Cache Components Adoption & Migration
aliases: [Cache Components, use cache, cacheLife, cacheTag, updateTag, revalidateTag profile, Partial Prerendering, PPR, dynamic holes, Suspense boundaries, cacheComponents config, Next.js 16 caching migration, remote cache handler]
type: deep-dive
domain: frontend
tags: [domain/frontend, type/deep-dive, topic/nextjs, topic/caching, lang/typescript]
status: draft
created: 2026-11-29
updated: 2026-11-29
version_checked: "Next.js 16.4.x (Cache Components recommended for every app; use cache, cacheLife, cacheTag, updateTag) · React 19.3 — 2026-11"
parent: "[[Next.js]]"
related: ["[[Next.js - Caching]]", "[[Next.js - App Router & Rendering Strategies]]", "[[Next.js - Self-Hosting, Standalone Builds & ISR on Coolify]]", "[[Next.js - Content Security Policy, Nonces & Security Headers]]", "[[Next.js - Performance Profiling & Bundle Optimization]]", "[[React - Server Components]]"]
---

# Next.js - Cache Components Adoption & Migration

> [!info] Deep dive of [[Next.js]]

> [!abstract] TL;DR
> **Cache Components** (Next.js 16, recommended for every app from 16.4) replace the old implicit `fetch` caching and route segment config with an **explicit, opt-in model**:
> - everything is **dynamic by default**;
> - you mark cacheable work with **`"use cache"`** (on functions, components or files), set lifetimes with **`cacheLife()`**, and tag with **`cacheTag()`**;
> - invalidate with **`updateTag()`** (read-your-writes in Server Actions) or **`revalidateTag(tag, profile)`**.
>
> Pages become **static shells with dynamic holes** (Partial Prerendering). Anything reading `cookies()`, `headers()` or `searchParams` must sit inside a **`<Suspense>`** boundary.
> **Migration**: enable `cacheComponents: true`, fix build errors about uncached data outside Suspense, then add `"use cache"` where data is shared and tolerates staleness. Never cache per-user data in shared cache.

## Concept
| API | Purpose | Notes |
|---|---|---|
| `cacheComponents: true` | Enable the model | `next.config.ts` |
| `"use cache"` | Cache a function/component/file result | Arguments become part of the cache key |
| `cacheLife('hours' \| profile)` | Stale/revalidate/expire times | Built-in profiles or custom ones in config |
| `cacheTag('products', 'tenant:42')` | Label cached entries | For targeted invalidation |
| `updateTag(tag)` | Expire + refresh immediately (Server Actions) | User sees own write |
| `revalidateTag(tag, profile)` | Mark stale, refresh in background (SWR) | Profile argument required in 16 |
| `<Suspense>` | Boundary for dynamic content | Required around request-time APIs |
| `"use cache: private"` / remote handlers | Per-user or shared external cache | Check availability/version |

**Old → new mapping**:

| Before (≤ 15 habits) | With Cache Components |
|---|---|
| `fetch(url, { next: { revalidate: 3600 } })` | `"use cache"` + `cacheLife('hours')` in the data function |
| `export const revalidate = 60` | `cacheLife` on cached functions/components |
| `export const dynamic = 'force-dynamic'` | Default behaviour. Remove |
| `unstable_cache(fn, keys, { tags })` | `"use cache"` + `cacheTag()` |
| `revalidateTag('x')` | `updateTag('x')` in actions, or `revalidateTag('x', 'max')` |

## How It Works
```mermaid
flowchart LR
  REQ["Request /shop/[slug]"] --> SHELL["Static shell (prerendered: layout, cached product list)"]
  SHELL -->|"streamed holes"| D1["<Suspense> cart badge (cookies)"]
  SHELL --> D2["<Suspense> personalized prices (session)"]
  ACT["Server Action: updateProduct()"] -->|"updateTag('products:tenant42')"| CACHE[("Cache entries tagged")]
  CACHE --> SHELL
```

## Practical Usage
**Enable**:
```ts
// next.config.ts
export default {
  cacheComponents: true,
  cacheLife: {
    catalog: { stale: 300, revalidate: 900, expire: 86400 },   // custom profile (seconds)
  },
};
```
**Cached data function with tags** (shared, non-personal data):
```ts
import { cacheLife, cacheTag } from "next/cache";

export async function getCatalog(tenantId: string) {
  "use cache";
  cacheLife("catalog");
  cacheTag(`products:${tenantId}`);
  const sb = createAnonServerClient();                     // no user cookies inside cached scope
  const { data } = await sb.from("products").select("id,name,price_cents,image_url")
    .eq("tenant_id", tenantId).eq("active", true).order("name");
  return data ?? [];
}
```
**Page with a static shell and dynamic holes**:
```tsx
import { Suspense } from "react";
export default async function ShopPage({ params }: { params: Promise<{ tenant: string }> }) {
  const { tenant } = await params;
  const products = await getCatalog(tenant);               // cached → part of the shell
  return (
    <>
      <ProductGrid products={products} />
      <Suspense fallback={<CartBadgeSkeleton />}>
        <CartBadge />                                       {/* reads cookies() → dynamic hole */}
      </Suspense>
    </>
  );
}
```
**Invalidate after a write** (read-your-writes):
```ts
"use server";
import { updateTag } from "next/cache";
export async function updatePrice(id: string, priceCents: number) {
  const { tenantId } = await requireStaff();
  await db.products.update(id, { price_cents: priceCents }, tenantId);
  updateTag(`products:${tenantId}`);
}
```
**Webhook-driven background refresh** (e.g. Supabase change → route handler):
```ts
import { revalidateTag } from "next/cache";
export async function POST(req: Request) {
  const { tenant_id } = await verifySignedWebhook(req);
  revalidateTag(`products:${tenant_id}`, "max");           // stale-while-revalidate
  return Response.json({ ok: true });
}
```
**Wrong way**:
```ts
// ❌ cookies()/user session inside "use cache" → cached per-user data shared across users (or build error)
async function myOrders() { "use cache"; const s = await createClient(); return s.from("orders").select(); }

// ❌ revalidateTag('products') without profile in Next.js 16 → type error / old semantics
// ❌ Removing Suspense boundaries to "fix" errors by making the whole page dynamic → loses the static shell
```

## Patterns & Anti-patterns
| Pattern | When | Anti-pattern to avoid |
|---|---|---|
| Cache shared reads (catalogs, settings, CMS content) | Public/tenant-wide data | Caching per-user data in shared cache |
| Tags per tenant/entity (`products:${tenant}`) | Multi-tenant | Global tags that flush every tenant |
| `updateTag` in Server Actions after writes | Admin edits | Waiting for time-based expiry |
| Small Suspense boundaries around request-time UI | Personalization | One Suspense around the whole page |
| Custom `cacheLife` profiles documented | Teams | Magic numbers per function |
| Incremental migration route by route | Existing apps | Big-bang rewrite |

## Performance & Trade-offs
- **Wins**: instant static shells (good LCP), fewer DB queries for shared data, and explicit control over what's cached.
- **Self-hosting**: the default cache is in-process/filesystem. With multiple Coolify replicas, each instance has its own cache unless you configure a shared cache handler (e.g. Redis). Invalidation must reach all instances ([[Next.js - Self-Hosting, Standalone Builds & ISR on Coolify]]).
- **Nonce-based CSP** forces dynamic rendering and conflicts with static shells. Scope CSP nonces to authenticated routes ([[Next.js - Content Security Policy, Nonces & Security Headers]]).
- **Debugging**: cache keys include serialized arguments. Passing large objects bloats keys, so pass IDs.

## Tips & Reminders
> [!tip] In ZP's stack
> - **Good targets**: tenant catalogs, menus, outlet info, CMS/marketing content, price lists. Invalidate via `updateTag` from admin actions, or Supabase webhooks → route handler ([[Supabase - Webhooks, pg_net & External Integrations]]).
> - **Never cache**: carts, orders, dashboards with personal data, anything RLS-scoped per user.
> - **Single-instance Coolify apps** work out of the box. For multi-replica, add a Redis-backed cache handler before scaling out ([[Redis - Caching Patterns & Invalidation]]).

- Use an anon (cookie-less) Supabase client inside cached functions.
- Name tags consistently (`entity:tenantId[:id]`).
- Verify with the build output (static shell vs dynamic markers) after migration.
- Add an E2E test that edits data and asserts the page shows the update (catches missing invalidation).

## Version Notes
| Version | Change relevant here |
|---|---|
| Next.js 14–15 | `unstable_cache`, fetch caching defaults changing, PPR experimental |
| 15 (2024-10) | fetch no longer cached by default. `dynamicIO`/`use cache` experimental |
| 16 (2025-10) | Cache Components (`cacheComponents`), `updateTag`, `revalidateTag(tag, profile)` |
| 16.4 (2026-10) | Cache Components recommended for every app. Tooling improvements ([[Next.js]]) |

> [!warning] Unverified — check before relying on this
> Exact availability of `"use cache: private"`/`"use cache: remote"`, custom cache handler config keys for self-hosting, and built-in `cacheLife` profile names weren't verified this run. Check the Next.js Cache Components docs for 16.4.

## Critical Issues & Gotchas
> [!danger] Serving one user's data to another
> Putting session-dependent reads (cookies, user-scoped Supabase client, RLS) inside `"use cache"` can store personal data under a shared key. The next visitor then sees someone else's orders or prices. Keep cached functions free of request-time inputs, pass only explicit public parameters (tenant ID), and review every `"use cache"` in code review.

> [!danger] Missing invalidation shows stale business data
> Cached prices, stock or opening hours that aren't invalidated after edits lead to wrong orders and support issues. Tag every cached entity, call `updateTag` in the same Server Action that writes, wire webhooks for out-of-band changes (n8n, admin tools), and set conservative `cacheLife` for sensitive data.

- **Build errors after enabling** are expected: they point to uncached data outside Suspense. Fix them, don't disable the feature.
- **`searchParams`/`params`** are request-time. Pages using them need Suspense or `generateStaticParams`.
- **Multi-instance caches** diverge without a shared handler.
- **Third-party libraries** reading headers/cookies internally can make components dynamic unexpectedly.

## Related
- [[Next.js]]
- [[Next.js - Caching]] — caching layers overview
- [[Next.js - App Router & Rendering Strategies]] — static/dynamic rendering
- [[Next.js - Self-Hosting, Standalone Builds & ISR on Coolify]] — cache storage when self-hosting
- [[Next.js - Content Security Policy, Nonces & Security Headers]] — CSP vs static shells
- [[React - Server Components]] — server/client boundaries

## References
- https://nextjs.org/docs/app/getting-started/cache-components
- https://nextjs.org/docs/app/api-reference/directives/use-cache
- https://nextjs.org/docs/app/api-reference/functions/cacheLife
- https://nextjs.org/docs/app/api-reference/functions/updateTag
- https://nextjs.org/blog/next-16-4
