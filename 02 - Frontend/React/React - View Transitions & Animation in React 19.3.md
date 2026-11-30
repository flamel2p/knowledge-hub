---
title: React - View Transitions & Animation in React 19.3
aliases: [ViewTransition, React ViewTransition, View Transitions API, startViewTransition, addTransitionType, shared element transition, page transitions Next.js, Fragment refs, React 19.3 animations, view-transition-name, prefers-reduced-motion]
type: deep-dive
domain: frontend
tags: [domain/frontend, type/deep-dive, topic/react, topic/animation, lang/typescript]
status: draft
created: 2026-11-30
updated: 2026-11-30
version_checked: "React 19.3 (2026-09-09: <ViewTransition> and Fragment Refs stable, per coverage) · Next.js 16.4 · browser View Transitions API (same-document) — 2026-11"
parent: "[[React]]"
related: ["[[React - Forms, Actions & Optimistic UI]]", "[[React - Server Components]]", "[[Next.js - App Router & Rendering Strategies]]", "[[Browser & Web Fundamentals - Core Web Vitals Optimization]]", "[[Flutter - Animations & Motion]]", "[[Flutter - Accessibility & Semantics]]"]
---

# React - View Transitions & Animation in React 19.3

> [!info] Deep dive of [[React]]

> [!abstract] TL;DR
> React 19.3 made **`<ViewTransition>`** stable (per release coverage). It's a declarative wrapper around the browser **View Transitions API** that animates elements when React commits updates inside **Transitions** (`startTransition`, Suspense reveals, `useDeferredValue`, router navigations).
> - **Use it for**: route changes, list ↔ detail **shared-element** transitions (`name` prop), enter/exit of items, and Suspense fallback → content crossfades.
> - **Styling** is plain CSS on `::view-transition-old/new(...)` pseudo-elements, or class props per transition type (`addTransitionType`).
> - **Rules**: animations only run for updates in Transitions (not plain `setState`). Unsupported browsers just skip the animation (progressive enhancement). Always honour **`prefers-reduced-motion`**.
> - Prefer it over heavy JS animation libraries for page-level motion. Keep Framer Motion/CSS for micro-interactions.

## Concept
| Trigger | Animates? | Example |
|---|---|---|
| `startTransition(() => setState())` | Yes | Tab switch, filter change |
| Router navigation (Next.js with view transitions enabled) | Yes | Page → page |
| Suspense boundary reveal | Yes (fallback → content) | Skeleton → loaded list |
| `useDeferredValue` updates | Yes | Search results |
| Plain `setState` (urgent update) | No | Typing in an input |

**`<ViewTransition>` props** (concept):

| Prop | Purpose |
|---|---|
| `name` | Shared element identity across views (list thumbnail ↔ detail hero) |
| `enter` / `exit` | Class/animation when the element mounts/unmounts in a transition |
| `update` | Class when content inside changes |
| `share` | Class for shared-element morph |
| `default` | Fallback class (`"none"` to opt out) |

## How It Works
```mermaid
sequenceDiagram
  participant U as User
  participant R as React
  participant B as Browser (View Transitions API)
  U->>R: click product (startTransition / router.push)
  R->>B: document.startViewTransition(callback)
  B->>B: snapshot old state (named elements)
  R->>R: commit new UI inside callback
  B->>B: snapshot new state → animate ::view-transition-old/new
  B-->>U: smooth morph (or instant swap if unsupported / reduced motion)
```

## Practical Usage
**Shared element: list thumbnail → detail hero**:
```tsx
import { ViewTransition } from "react";

export function ProductCard({ p }: { p: Product }) {
  return (
    <Link href={`/products/${p.id}`}>
      <ViewTransition name={`product-image-${p.id}`}>
        <img src={p.thumb} alt={p.name} width={160} height={160} />
      </ViewTransition>
      <span>{p.name}</span>
    </Link>
  );
}

export function ProductHero({ p }: { p: Product }) {
  return (
    <ViewTransition name={`product-image-${p.id}`}>
      <img src={p.image} alt={p.name} width={640} height={640} />
    </ViewTransition>
  );
}
```
**Enable in Next.js** (App Router):
```ts
// next.config.ts
export default { experimental: { viewTransition: true } };   // verify flag name/status for 16.4
```
**Enter/exit animations for a filtered list**:
```tsx
"use client";
import { ViewTransition, startTransition, useState } from "react";

export function OrderList({ orders }: { orders: Order[] }) {
  const [status, setStatus] = useState<"all" | "paid">("all");
  const visible = status === "all" ? orders : orders.filter((o) => o.status === "paid");
  return (
    <>
      <button onClick={() => startTransition(() => setStatus(status === "all" ? "paid" : "all"))}>Toggle</button>
      {visible.map((o) => (
        <ViewTransition key={o.id} enter="slide-in" exit="fade-out">
          <OrderRow order={o} />
        </ViewTransition>
      ))}
    </>
  );
}
```
**CSS** (respect reduced motion):
```css
::view-transition-old(.fade-out) { animation: 150ms ease-out both fade-out; }
::view-transition-new(.slide-in)  { animation: 200ms ease-out both slide-up; }
@keyframes fade-out { to { opacity: 0; } }
@keyframes slide-up { from { opacity: 0; transform: translateY(8px); } }

@media (prefers-reduced-motion: reduce) {
  ::view-transition-group(*), ::view-transition-old(*), ::view-transition-new(*) { animation: none !important; }
}
```
**Suspense crossfade**:
```tsx
<ViewTransition>
  <Suspense fallback={<OrdersSkeleton />}>
    <Orders />
  </Suspense>
</ViewTransition>
```
**Wrong way**:
```text
❌ Wrapping the whole app in one <ViewTransition>            → everything animates; janky, confusing
❌ Expecting animations from plain setState                  → nothing happens; wrap in startTransition
❌ Duplicate `name` values on the same screen                 → transition errors / skipped animations
❌ Long 600 ms page transitions on every navigation           → app feels slower; hurts INP perception
```

## Patterns & Anti-patterns
| Pattern | When | Anti-pattern to avoid |
|---|---|---|
| Shared-element `name` with unique IDs | List → detail | Generic names reused across items |
| Short durations (150–250 ms) | UI feedback | Long cinematic transitions |
| Reduced-motion CSS override | Always | Ignoring accessibility settings |
| Transition types for direction (forward/back) | Navigation | Same animation both ways |
| CSS for page-level motion, libraries for complex gestures | Mixed needs | Heavy JS libs for simple crossfades |
| Progressive enhancement (works without API support) | All browsers | Layout depending on the animation |

## Performance & Trade-offs
- **Cheap when used narrowly**: the browser snapshots named elements. Many named elements or huge images make snapshots expensive, especially on low-end Android.
- **Main-thread blocking** during commit delays the animation start. Keep transitions on reasonably fast renders ([[Browser & Web Fundamentals - Core Web Vitals Optimization]]).
- **Browser support** for same-document view transitions varies, so animations are skipped where unsupported. Cross-document (MPA) transitions are a separate feature.
- **Bundle**: no extra JS library needed versus Framer Motion page transitions.

## Tips & Reminders
> [!tip] In ZP's stack
> - **High-impact, low-effort polish**: product/menu grid → detail hero morph, order status tab switches, skeleton → content crossfades in admin dashboards. Small touches that make client apps feel premium ([[Next.js - App Router & Rendering Strategies]]).
> - **Consistency with Flutter apps**: match durations/curves to your Flutter motion tokens so web and mobile feel like one product ([[Flutter - Animations & Motion]]).
> - **Accessibility**: reduced-motion support is part of your accessibility baseline ([[Flutter - Accessibility & Semantics]]).

- Use `addTransitionType('forward' | 'back')` to vary navigation direction animations.
- Give images explicit width/height to avoid layout shift during morphs.
- Test on a mid-range Android device. Snapshot cost is real.
- Combine with optimistic UI for instant feedback on actions ([[React - Forms, Actions & Optimistic UI]]).

## Version Notes
| Version | Change relevant here |
|---|---|
| Browsers (2023+) | Same-document View Transitions API (Chromium first, others following) |
| React canary (2025) | `unstable_ViewTransition`, `addTransitionType` |
| React 19.2 (2025-10) | Activity, other features. View transitions still experimental |
| **React 19.3 (2026-09-09)** | `<ViewTransition>` and Fragment Refs stable (per release coverage) ([[React]]) |

> [!warning] Unverified — check before relying on this
> The exact stable export name/props in 19.3, the Next.js 16.4 config flag for view transitions, and current Safari/Firefox support for same-document transitions weren't verified against official docs this run. Check react.dev/reference/react/ViewTransition.

## Critical Issues & Gotchas
> [!danger] Motion that harms accessibility
> Large sliding/zooming transitions can trigger vestibular discomfort, and ignoring `prefers-reduced-motion` fails accessibility expectations (WCAG 2.3.3 guidance). Disable or simplify animations under reduced motion, keep them short, and never convey information only through motion.

> [!danger] Animations masking slow navigations
> A smooth transition doesn't fix slow data. Users still wait, now with a longer animation added. Over-animated navigation also hurts perceived INP. Fix server/data latency first (caching, streaming) ([[Next.js - Cache Components Adoption & Migration]]), and use transitions only to smooth already-fast updates.

- **Duplicate names** across simultaneously rendered elements break shared transitions.
- **Scroll position** changes during navigation can make morphs jump. Test scroll restoration.
- **Third-party components** that portal content outside the tree may not animate as expected.
- **Server Components**: transitions happen on the client commit. Wrap client boundaries appropriately ([[React - Server Components]]).

## Related
- [[React]]
- [[React - Forms, Actions & Optimistic UI]] — transitions and actions
- [[React - Server Components]] — client/server boundaries
- [[Next.js - App Router & Rendering Strategies]] — navigation model
- [[Browser & Web Fundamentals - Core Web Vitals Optimization]] — INP and rendering cost
- [[Flutter - Animations & Motion]] — consistent motion across platforms

## References
- https://react.dev/reference/react/ViewTransition
- https://react.dev/blog/2026/09/09/react-19-3
- https://developer.mozilla.org/en-US/docs/Web/API/View_Transition_API
- https://nextjs.org/docs/app/api-reference/config/next-config-js/viewTransition
- https://www.w3.org/WAI/WCAG22/Understanding/animation-from-interactions.html
