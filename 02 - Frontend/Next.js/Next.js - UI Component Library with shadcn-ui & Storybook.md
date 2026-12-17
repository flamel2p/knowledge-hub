---
title: Next.js - UI Component Library with shadcn-ui & Storybook
aliases: [shadcn/ui, shadcn CLI, Radix UI, component library Next.js, Storybook Next.js, design system code, packages/ui monorepo, visual regression testing, component documentation, white-label UI kit]
type: deep-dive
domain: frontend
tags: [domain/frontend, type/deep-dive, topic/nextjs, topic/design-system, topic/storybook, lang/typescript]
status: draft
created: 2026-12-17
updated: 2026-12-17
version_checked: "shadcn/ui CLI (Tailwind v4 + React 19 support) · Radix primitives · Storybook 9 (@storybook/nextjs-vite) · Next.js 16.4 — 2026-12"
parent: "[[Next.js]]"
related: ["[[Tailwind CSS - Theming & Component Architecture]]", "[[Tailwind CSS - Tailwind v4 Migration & CSS-First Config]]", "[[Git - Monorepo Workflows with pnpm & Turborepo]]", "[[Testing Strategy - E2E Testing with Playwright]]", "[[Next.js - Admin Dashboards, Data Tables & Server-Side Filtering]]", "[[Flutter - Accessibility & Semantics]]"]
---

# Next.js - UI Component Library with shadcn-ui & Storybook

> [!info] Deep dive of [[Next.js]]

> [!abstract] TL;DR
> For an agency building many Next.js apps, an **internal UI kit** saves the most time:
> - **shadcn/ui** components are **copied into your repo** (not an npm dependency) and built on Radix primitives + Tailwind. You own and customize the code.
> - Put them in a **`packages/ui`** workspace package with your tokens/themes, and consume it from every client app.
> - **Storybook** documents components and states (loading, error, empty, RTL/long text), runs **interaction tests**, and gives clients a review surface.
> - Add **visual regression** (Playwright screenshots or Chromatic) so Tailwind/shadcn upgrades don't silently change UIs.
>
> Theme per client via **CSS variables** (Tailwind v4 `@theme`), not forks of components.

## Concept
| Piece | Role | Notes |
|---|---|---|
| shadcn/ui CLI | Adds component source files | `components.json` config. Re-run to pull updates |
| Radix primitives | Accessible behaviour (dialogs, menus, popovers) | Keyboard/focus/ARIA handled |
| Tailwind v4 tokens | Visual design | `@theme` variables per brand ([[Tailwind CSS - Tailwind v4 Migration & CSS-First Config]]) |
| `packages/ui` | Shared library in monorepo | Exports components + styles |
| Storybook | Docs, states, interaction tests | Next.js framework integration |
| Visual tests | Screenshot diffs | Playwright or Chromatic |

**Ownership model**:

| Approach | Pros | Cons |
|---|---|---|
| shadcn copy-in (own the code) | Full control, no lock-in, easy customization | You maintain updates/merges |
| Packaged UI library (MUI, Mantine) | Fast, maintained | Heavier, harder deep customization |
| Fully custom | Unique | Slow, accessibility risk |

## How It Works
```mermaid
flowchart LR
  CLI["shadcn CLI add button dialog table"] --> UI["packages/ui/src/components (owned code)"]
  TOK["tokens (brand CSS variables)"] --> UI
  UI --> SB["Storybook: stories, a11y addon, interaction tests"]
  SB --> VR["Visual regression (Playwright/Chromatic) in CI"]
  UI --> APP1["apps/client-a (Next.js)"]
  UI --> APP2["apps/client-b (Next.js)"]
```

## Practical Usage
**Initialize in the UI package**:
```bash
cd packages/ui
npx shadcn@latest init           # writes components.json, utils (cn), CSS variables
npx shadcn@latest add button input dialog dropdown-menu table sonner form
```
**Brand theming via CSS variables** (per app):
```css
/* apps/client-a/app/globals.css */
@import "tailwindcss";
@import "@rarticle/ui/styles.css";
:root {
  --primary: oklch(0.55 0.18 25);           /* client A brand red */
  --primary-foreground: oklch(0.98 0 0);
  --radius: 0.75rem;
}
```
**Extend a component without forking behaviour**:
```tsx
// packages/ui/src/components/status-badge.tsx
import { Badge } from "./badge";
const map = { pending: "secondary", paid: "default", cancelled: "destructive" } as const;
export function StatusBadge({ status }: { status: keyof typeof map }) {
  return <Badge variant={map[status]}>{status}</Badge>;
}
```
**Storybook story with states and interaction test**:
```tsx
// packages/ui/src/components/status-badge.stories.tsx
import type { Meta, StoryObj } from "@storybook/nextjs-vite";
import { expect, within } from "storybook/test";
import { StatusBadge } from "./status-badge";

const meta: Meta<typeof StatusBadge> = { component: StatusBadge, tags: ["autodocs"] };
export default meta;
export const Paid: StoryObj<typeof StatusBadge> = {
  args: { status: "paid" },
  play: async ({ canvasElement }) => { await expect(within(canvasElement).getByText("paid")).toBeVisible(); },
};
export const Cancelled: StoryObj<typeof StatusBadge> = { args: { status: "cancelled" } };
```
**Run Storybook tests in CI**:
```bash
pnpm --filter @rarticle/ui storybook build
pnpm --filter @rarticle/ui test-storybook      # interaction + a11y checks against built Storybook
```
**Wrong way**:
```text
❌ Copying shadcn components separately into every client repo → 10 diverging copies to patch
❌ Hard-coding brand colours in component classes            → theme changes require code edits per client
❌ Replacing Radix primitives with custom div-based dialogs    → keyboard/focus/a11y regressions
❌ Upgrading Tailwind/shadcn without visual checks             → subtle UI changes shipped to clients
```

## Patterns & Anti-patterns
| Pattern | When | Anti-pattern to avoid |
|---|---|---|
| Shared `packages/ui` in a monorepo | Multiple apps | Per-app copies ([[Git - Monorepo Workflows with pnpm & Turborepo]]) |
| CSS-variable theming per client | White-label | Forked components per brand |
| Stories for every state (loading/empty/error/long BM text) | Components used in admin UIs | Only "happy path" stories |
| a11y addon + Radix primitives | All interactive components | Custom widgets without ARIA ([[Flutter - Accessibility & Semantics]]) |
| Visual regression on PRs | UI package | Manual eyeballing |
| Changelog for UI package versions | Consumers | Breaking props silently |

## Performance & Trade-offs
- **Copy-in model**: no runtime library overhead beyond Radix and your code, and tree-shaking is natural. Updates need deliberate merges (`shadcn diff`/re-add).
- **Storybook cost**: build time and CI minutes. Worth it once more than one app consumes the kit.
- **Server Components**: most shadcn components are client components (interactivity). Keep layout/data components server-side, and wrap interactive leaves ([[Next.js - Performance Profiling & Bundle Optimization]]).
- **Chromatic vs Playwright screenshots**: Chromatic is turnkey and paid beyond free tier. Playwright is free but you manage baselines ([[Testing Strategy - E2E Testing with Playwright]]).

## Tips & Reminders
> [!tip] In ZP's stack
> - **Agency accelerator**: one `@rarticle/ui` package (tables, forms, dialogs, status badges, empty states, MYR formatting) reused across client dashboards. Each new admin starts at 60–70% done ([[Next.js - Admin Dashboards, Data Tables & Server-Side Filtering]]).
> - **Client reviews**: deploy Storybook to a private URL (Cloudflare Pages + Access) so clients sign off on components before screens are built.
> - **Design tokens** shared with Flutter keep web and mobile visually consistent ([[Tailwind CSS - Theming & Component Architecture]]).

- Include BM/ZH long-text stories. Malay labels are often longer than English.
- Keep `cn()` and variant patterns (cva) consistent across components.
- Pin Radix/shadcn versions, and upgrade in one PR with visual tests.
- Document props and usage rules in Storybook autodocs.

## Version Notes
| Date | Change relevant here |
|---|---|
| 2023 | shadcn/ui CLI popularises copy-in components |
| 2025 | shadcn/ui supports Tailwind v4 and React 19. Storybook 9 (smaller, testing-focused) |
| 2025–26 | Storybook Vite-based Next.js framework recommended. Component registries for distributing custom components |

> [!warning] Unverified — check before relying on this
> The exact Storybook package names for Next.js (`@storybook/nextjs-vite`, `storybook/test`), the test-runner command, and shadcn CLI subcommands (`diff`) weren't verified this run. Check the Storybook and shadcn docs.

## Critical Issues & Gotchas
> [!danger] Drifting forks of the UI kit
> Copying components into each client project and editing them independently creates divergent versions. A bug fix (e.g. dialog focus trap) must then be applied ten times, and some clients never get it. Centralize components in a shared package, theme via variables, and treat client-specific changes as variants or composition.

> [!danger] Accessibility regressions from "custom" components
> Replacing Radix-based dialogs, menus or selects with hand-rolled markup often breaks keyboard navigation, focus management and screen-reader labels. That excludes users and creates compliance risk for some clients. Keep accessible primitives, run the Storybook a11y addon in CI, and test keyboard flows.

- **Client components everywhere**: wrapping whole pages in `"use client"` because components require it bloats bundles. Keep boundaries small.
- **Tailwind class conflicts**: use `cn()` (tailwind-merge) consistently when extending classes.
- **Version skew** between apps consuming different UI package versions. Pin and upgrade intentionally.
- **Storybook env**: stories must not call real APIs. Mock data/providers.

## Related
- [[Next.js]]
- [[Tailwind CSS - Theming & Component Architecture]] — theming approach
- [[Tailwind CSS - Tailwind v4 Migration & CSS-First Config]] — tokens via @theme
- [[Git - Monorepo Workflows with pnpm & Turborepo]] — shared packages
- [[Testing Strategy - E2E Testing with Playwright]] — visual regression
- [[Next.js - Admin Dashboards, Data Tables & Server-Side Filtering]] — main consumer of the kit

## References
- https://ui.shadcn.com/docs
- https://ui.shadcn.com/docs/monorepo
- https://storybook.js.org/docs/get-started/frameworks/nextjs
- https://storybook.js.org/docs/writing-tests
- https://www.radix-ui.com/primitives/docs/overview/introduction
