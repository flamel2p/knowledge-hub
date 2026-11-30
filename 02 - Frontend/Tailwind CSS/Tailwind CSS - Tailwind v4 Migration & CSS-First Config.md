---
title: Tailwind CSS - Tailwind v4 Migration & CSS-First Config
aliases: [Tailwind v4, Tailwind 4 migration, CSS-first config, @theme, @tailwindcss/upgrade, Oxide engine, @tailwindcss/postcss, @tailwindcss/vite, tailwind.config.js removal, @config legacy, Tailwind browser support]
type: deep-dive
domain: frontend
tags: [domain/frontend, type/deep-dive, topic/tailwind, topic/css, topic/upgrades]
status: draft
created: 2026-11-30
updated: 2026-11-30
version_checked: "Tailwind CSS 4.x (4.0 GA 2025-01, 4.1 text-shadow/mask utilities) · shadcn/ui v4-compatible · Next.js 16.4 — 2026-11"
parent: "[[Tailwind CSS]]"
related: ["[[Tailwind CSS - Theming & Component Architecture]]", "[[Tailwind CSS - Design Token Pipeline for Web & Flutter]]", "[[Next.js]]", "[[Astro]]", "[[Next.js - Performance Profiling & Bundle Optimization]]", "[[Browser & Web Fundamentals - Core Web Vitals Optimization]]"]
---

# Tailwind CSS - Tailwind v4 Migration & CSS-First Config

> [!info] Deep dive of [[Tailwind CSS]]

> [!abstract] TL;DR
> **Tailwind v4** rewrote the engine (Oxide, much faster builds) and moved configuration into CSS:
> - `@import "tailwindcss";`;
> - design tokens in **`@theme { --color-brand-500: …; }`** (exposed as CSS variables);
> - **automatic content detection** (no `content` array);
> - first-party **`@tailwindcss/postcss`** / **`@tailwindcss/vite`** plugins.
>
> **Migration**: run **`npx @tailwindcss/upgrade`** on a clean branch, then review renamed utilities (`shadow-sm` → `shadow-xs`, `rounded-sm` → `rounded-xs`, default `ring` width 3px → 1px, default border colour now `currentColor`), plugin compatibility, and custom config moved to `@theme`.
> **Browser floor**: modern browsers only (Safari 16.4+, Chrome 111+, Firefox 128+). Fine for most SME audiences, but check old in-store POS devices or embedded webviews.

## Concept
| Area | v3 | v4 |
|---|---|---|
| Entry | `@tailwind base; @tailwind components; @tailwind utilities;` | `@import "tailwindcss";` |
| Config | `tailwind.config.js` (JS) | CSS `@theme`, `@utility`, `@variant`, `@plugin` (JS config via `@config` for legacy) |
| Content paths | `content: [...]` | Auto-detected (`@source` to add/exclude) |
| Tokens | JS theme object | CSS variables (`--color-*`, `--font-*`, `--spacing`) |
| Build | PostCSS + JIT | Oxide engine, Lightning CSS, dedicated Vite/PostCSS plugins |
| Colors | RGB palette | OKLCH palette, `color-mix()` for opacity |
| Dark mode | `darkMode: 'class'` | `@custom-variant dark (&:where(.dark, .dark *));` |

**Notable renames/behaviour changes** (verify with the upgrade tool output):

| v3 | v4 |
|---|---|
| `shadow-sm` / `shadow` | `shadow-xs` / `shadow-sm` |
| `rounded-sm` / `rounded` | `rounded-xs` / `rounded-sm` |
| `ring` (3px) | `ring-3` (`ring` = 1px) |
| `outline-none` | `outline-hidden` (new `outline-none` sets `outline-style: none`) |
| Default border color gray-200 | `currentColor` (set a base style if relied upon) |
| `bg-opacity-50` | `bg-black/50` |

## How It Works
```mermaid
flowchart LR
  CSS["app.css: @import 'tailwindcss'; @theme {...}; @source"] --> ENG["Oxide engine (scan sources automatically)"]
  ENG --> OUT["Generated CSS with cascade layers + CSS variables"]
  OUT --> APP["Next.js / Astro / Vite app"]
  TOK["Design tokens JSON (shared with Flutter)"] -->|"build step"| CSS
```

## Practical Usage
**Next.js setup** (PostCSS plugin):
```bash
npm i -D tailwindcss @tailwindcss/postcss
```
```js
// postcss.config.mjs
export default { plugins: { "@tailwindcss/postcss": {} } };
```
**CSS-first config** (`app/globals.css`):
```css
@import "tailwindcss";

@source "../packages/ui/src";               /* include monorepo package outside auto-detection */
@custom-variant dark (&:where(.dark, .dark *));

@theme {
  --font-sans: "Inter", ui-sans-serif, system-ui, sans-serif;
  --color-brand-50: oklch(0.97 0.02 250);
  --color-brand-500: oklch(0.62 0.17 250);
  --color-brand-700: oklch(0.48 0.15 250);
  --radius-card: 0.75rem;
  --breakpoint-3xl: 1920px;
}

@layer base {
  *, ::before, ::after { border-color: var(--color-gray-200, currentColor); }   /* keep v3 border look */
}

@utility card {
  border-radius: var(--radius-card);
  background: var(--color-white);
  box-shadow: var(--shadow-sm);
}
```
**Run the upgrade tool**:
```bash
git checkout -b chore/tailwind-v4
npx @tailwindcss/upgrade            # rewrites config to CSS, updates class names in templates
git diff --stat                     # review changes; run visual checks
```
**Keep a legacy JS config temporarily** (large projects):
```css
@import "tailwindcss";
@config "../../tailwind.config.js";   /* bridge during migration; remove later */
```
**Vite/Astro**:
```bash
npm i -D tailwindcss @tailwindcss/vite     # add tailwindcss() to vite plugins
```
**Wrong way**:
```text
❌ Upgrading without visual regression checks         → subtle shadow/radius/ring/border changes everywhere
❌ Keeping unsupported v3 plugins                     → build errors or missing utilities
❌ Dynamic class names built by string concatenation   → not detected (same as v3): use full class names
❌ Assuming old Android webviews support OKLCH/@layer  → broken styles on legacy devices
```

## Patterns & Anti-patterns
| Pattern | When | Anti-pattern to avoid |
|---|---|---|
| Tokens in `@theme`, generated from a shared token source | Web + Flutter design system | Hard-coded hex values in components ([[Tailwind CSS - Design Token Pipeline for Web & Flutter]]) |
| Upgrade tool + manual review + screenshots | Migration | Blind find/replace |
| `@source` for monorepo packages | Shared UI packages | Missing styles from packages |
| `@utility` for small reusable patterns | Repeated combos | Big `@apply` component layers |
| CSS variables for runtime theming (tenant brand colours) | Multi-tenant SaaS | Rebuilding CSS per tenant |
| Remove `@config` bridge after migration | Long-term | Permanent dual config |

## Performance & Trade-offs
- **Build speed**: full builds several times faster, incremental builds near-instant. A noticeable DX win in large Next.js apps.
- **CSS output** uses cascade layers and modern features. Smaller and cleaner, but requires modern browsers.
- **Runtime theming**: tokens as CSS variables let you set tenant brand colours via a `style` attribute or per-tenant CSS without rebuilding ([[Tailwind CSS - Theming & Component Architecture]]).
- **Ecosystem**: most popular libraries (shadcn/ui, Headless UI) support v4. Niche plugins may lag.

## Tips & Reminders
> [!tip] In ZP's stack
> - **Migrate the starter template first**, then client projects during their next maintenance window. Bundle it with Next.js 16.4 updates ([[Next.js]]).
> - **Multi-tenant branding**: define `--color-brand-*` defaults in `@theme`, and override per tenant with CSS variables loaded from tenant settings. Same build for all tenants.
> - **Shared tokens with Flutter**: generate the `@theme` block and Dart theme constants from one tokens JSON.

- Add Playwright screenshot tests for key pages before upgrading.
- Check `prefers-color-scheme` dark variants after the dark-mode config change.
- Remove `autoprefixer`/`postcss-import`. v4 handles them.
- Document the browser support floor in the project README/SOW.

## Version Notes
| Version | Released | Change |
|---|---|---|
| 3.4 | 2023-12 | Last major v3 line |
| **4.0** | 2025-01 | Oxide engine, CSS-first config, auto content detection, OKLCH palette |
| 4.1 | 2025-04 | Text shadows, masks, more variants |
| 4.x | 2025–26 | Ongoing minors. Current line |

> [!warning] Unverified — check before relying on this
> The exact list of renamed utilities, current 4.x minor, and the browser support floor weren't re-verified this run. Rely on the official upgrade guide and the upgrade tool's diff.

## Critical Issues & Gotchas
> [!danger] Silent visual regressions across the whole UI
> Renamed shadow/radius scales, changed `ring` width, and the default border colour shift alter the look of every page without build errors. Client-facing apps suddenly look "off". Capture screenshots before and after, review with Playwright visual diffs, and fix base styles deliberately.

> [!danger] Breaking legacy devices
> v4 relies on modern CSS (cascade layers, `@property`, `color-mix`, OKLCH). Old iPads, budget Android POS terminals or embedded webviews in client kiosks may render broken layouts. Check the client's device fleet before upgrading, or keep v3 for those apps.

- **Plugins** must be v4-compatible (`@plugin` directive). Some community plugins aren't.
- **`@apply` in CSS modules** needs `@reference` to the main stylesheet in v4.
- **Prettier class sorting** plugin needs updating for v4.
- **Mixed versions** in a monorepo cause duplicate/conflicting CSS. Upgrade all packages together.

## Related
- [[Tailwind CSS]]
- [[Tailwind CSS - Theming & Component Architecture]] — theming patterns
- [[Tailwind CSS - Design Token Pipeline for Web & Flutter]] — shared tokens
- [[Next.js]] — main framework using Tailwind
- [[Astro]] — content sites with Tailwind
- [[Next.js - Performance Profiling & Bundle Optimization]] — CSS size and performance

## References
- https://tailwindcss.com/docs/upgrade-guide
- https://tailwindcss.com/blog/tailwindcss-v4
- https://tailwindcss.com/docs/theme
- https://tailwindcss.com/docs/installation/using-postcss
- https://tailwindcss.com/blog/tailwindcss-v4-1
