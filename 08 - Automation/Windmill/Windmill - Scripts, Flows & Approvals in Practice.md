---
title: Windmill - Scripts, Flows & Approvals in Practice
aliases: [Windmill scripts, Windmill flows, OpenFlow, Windmill approvals, suspend step, resume URL, Windmill resources, Windmill variables, wmill CLI, Windmill git sync, Windmill webhooks, Windmill schedules, Windmill apps]
type: deep-dive
domain: automation
tags: [domain/automation, type/deep-dive, topic/windmill, topic/workflows, topic/human-in-the-loop]
status: draft
created: 2026-12-17
updated: 2026-12-17
version_checked: "Windmill 1.x (self-hosted CE/EE) · scripts in TS (Bun/Deno), Python, Go, Bash, SQL · flows with suspend/approval · wmill CLI git sync — 2026-12"
parent: "[[Windmill]]"
related: ["[[Windmill - Windmill vs n8n Architecture Decision]]", "[[Windmill - Worker Groups & Sandboxing]]", "[[n8n - Forms, Approvals & Human-in-the-Loop Workflows]]", "[[TypeScript - Runtime Validation with Zod & Type-Safe APIs]]", "[[PostgreSQL]]", "[[CI-CD - Deploy Pipelines for Coolify & Flutter Releases]]"]
---

# Windmill - Scripts, Flows & Approvals in Practice

> [!info] Deep dive of [[Windmill]]

> [!abstract] TL;DR
> Windmill is **code-first automation**: each step is a real script (TypeScript/Bun, Python, Go, Bash, SQL) with a typed `main` function. Windmill generates the input form/API from the signature, runs it on workers, and records every run.
> - **Scripts**: reusable units with typed params; secrets come from **resources/variables**, never hard-coded.
> - **Flows**: chain scripts with branches, loops, retries, error handlers and **suspend/approval steps** (resume via signed URLs, form inputs, approver lists).
> - **Triggers**: schedules, webhooks (sync/async endpoints), email/Kafka/Postgres triggers (edition-dependent).
> - **Apps**: low-code UIs on top of scripts for internal tools.
> - **Git sync** via `wmill` CLI keeps scripts/flows in a repo with code review.
>
> Use it where logic is code-heavy, typed and testable (data processing, back-office jobs, internal tools). Keep n8n for integration-heavy visual workflows that clients edit ([[Windmill - Windmill vs n8n Architecture Decision]]).

## Concept
| Building block | What it is | Notes |
|---|---|---|
| Script | File with `main(...)` + typed params | Auto UI/API. Versioned by hash |
| Resource | Typed connection config (Postgres, S3, API keys) | Permissioned. Pass as typed param |
| Variable / secret | Encrypted value | `wmill.getVariable()` / `$var:` refs |
| Flow | DAG of steps (scripts, inline code, branches, loops) | Step inputs via JS expressions (`results.a.x`) |
| Suspend / approval | Pause until resumed or timed out | Approvers, form fields, resume URLs |
| Schedule | Cron for scripts/flows | Timezone per schedule |
| Webhook | HTTP endpoint per script/flow (sync or async) | Token-authenticated |
| App | Drag-and-drop UI wired to scripts | Internal admin tools |
| Worker group / tag | Where jobs run | Isolation, heavy jobs ([[Windmill - Worker Groups & Sandboxing]]) |

**When to use what**:

| Need | Windmill feature |
|---|---|
| Nightly data sync / report | Script or flow + schedule |
| Multi-step process with human sign-off | Flow with approval step |
| Internal tool for staff (refund, export) | App + scripts |
| Webhook receiver with validation | Script webhook (sync) + Zod/Pydantic |
| Long-running job queue | Async webhook / flow, worker tags |

## How It Works
```mermaid
flowchart LR
  GIT["Git repo (wmill sync)"] -->|"push / PR"| WM["Windmill server (Postgres queue)"]
  TRG["Schedule / webhook / app button"] --> FLOW["Flow: fetch → transform → suspend(approval) → write"]
  FLOW --> W["Workers (tags: default, heavy, native)"]
  FLOW -->|"approval request (resume/cancel URLs)"| APPR["Approver (email/Slack/Telegram via script)"]
  APPR -->|"resume with form data"| FLOW
  W --> RES[("Resources: Postgres, S3/R2, APIs")]
```

## Practical Usage
**Typed TypeScript script** (Bun runtime) using a Postgres resource:
```ts
// f/billing/monthly_invoice_summary.ts
import * as wmill from "windmill-client";
import postgres from "postgres";

type Postgresql = { host: string; port: number; user: string; password: string; dbname: string; sslmode: string };

export async function main(db: Postgresql, tenant_id: string, month: string /* YYYY-MM */) {
  const sql = postgres({ ...db, database: db.dbname, ssl: db.sslmode === "require" ? "require" : false });
  try {
    const rows = await sql`
      select count(*)::int as invoices, coalesce(sum(total_cents),0)::int as total_cents
      from invoices where tenant_id = ${tenant_id}
        and to_char(issued_at at time zone 'Asia/Kuala_Lumpur', 'YYYY-MM') = ${month}`;
    return rows[0];
  } finally { await sql.end(); }
}
```
**Python script with a secret variable**:
```python
# f/integrations/notify_telegram.py
import wmill, requests

def main(chat_id: int, text: str):
    token = wmill.get_variable("f/secrets/telegram_bot_token")
    r = requests.post(f"https://api.telegram.org/bot{token}/sendMessage",
                      json={"chat_id": chat_id, "text": text, "parse_mode": "HTML"}, timeout=10)
    r.raise_for_status()
    return {"ok": True}
```
**Flow with approval step** (YAML excerpt from git sync, simplified):
```yaml
summary: Refund approval
value:
  modules:
    - id: a
      summary: Load order
      value: { type: script, path: f/orders/get_order, input_transforms: { order_id: { type: javascript, expr: flow_input.order_id } } }
    - id: b
      summary: Ask approver
      value: { type: script, path: f/integrations/notify_telegram,
               input_transforms: { chat_id: { type: static, value: -1001234567890 },
                                   text: { type: javascript, expr: "`Refund RM ${results.a.total/100} for ${results.a.code}? ${resume.approvalPage}`" } } }
      suspend: { required_events: 1, timeout: 86400, user_auth_required: true }   # approver must be logged in
    - id: c
      summary: Execute refund
      value: { type: script, path: f/payments/refund, input_transforms: { order_id: { type: javascript, expr: flow_input.order_id } } }
```
**Git sync workflow**:
```bash
npm i -g windmill-cli
wmill workspace add prod rarticle https://windmill.client.my --token $WM_TOKEN
wmill sync pull          # scripts/flows/resources metadata → repo (secrets excluded)
# edit, review via PR, then:
wmill sync push --yes    # deploy from CI on merge to main
```
**Wrong way**:
```text
❌ API keys pasted as script default values           → visible in UI, logs and git
❌ Approval step without user_auth / approver list    → anyone with the resume URL approves
❌ Editing production scripts directly in the UI      → no review, drift from git
❌ Heavy jobs on default workers next to quick webhooks → webhook latency spikes
```

## Patterns & Anti-patterns
| Pattern | When | Anti-pattern to avoid |
|---|---|---|
| Typed params + resource types | All scripts | Untyped `any` inputs |
| Small reusable scripts composed in flows | Business processes | Giant monolithic scripts |
| Approval steps with authenticated approvers + timeout | Money/data-changing actions | Unauthenticated resume links |
| Git sync + PR review + CI push | Production workspaces | UI-only editing |
| Worker tags for heavy/isolated jobs | PDF, AI, scraping | Everything on default workers |
| Error handler flow → Telegram/Sentry | All flows | Silent failures |
| Idempotent writes (keys, upserts) | Retries | Duplicate side effects on retry |

## Performance & Trade-offs
- **Execution speed**: Windmill's Rust core + Bun/Python workers start jobs fast. Good for many small jobs and webhook APIs. Cold dependency installs are cached per script hash.
- **Code-first vs visual**: typed scripts are testable and reviewable, but clients can't edit them easily. Fine for back-office logic you own, less so for client self-service ([[n8n - Forms, Approvals & Human-in-the-Loop Workflows]]).
- **Postgres as queue**: one dependency to run and back up. Heavy throughput needs Postgres sizing ([[PostgreSQL]]).
- **Licensing**: CE is AGPL. Some features (SSO, audit logs, some triggers, git sync options) are Enterprise. Check the feature matrix against client needs.

## Tips & Reminders
> [!tip] In ZP's stack
> - **Sweet spot**: internal tools and data jobs for retainer clients (monthly reports, data cleanups, reconciliation, admin "buttons" via Apps) where you want TypeScript with types and tests. Keep n8n for WhatsApp/CRM/marketing integrations.
> - **Self-host on Coolify** with its own Postgres, worker groups sized to the VPS, and the UI behind Cloudflare Access ([[Windmill - Worker Groups & Sandboxing]]).
> - **Shared code**: put validation/helpers in a common script folder (`f/lib`), or import from npm/PyPI with pinned versions.

- Set schedule timezones to `Asia/Kuala_Lumpur`.
- Use folders and groups for permissions per client/team.
- Keep secrets in variables/resources, and restrict who can read them.
- Test scripts locally with the CLI before pushing.

## Version Notes
| Date | Change relevant here |
|---|---|
| 2022–23 | Windmill open-sourced. Scripts, flows, apps, Postgres queue |
| 2024 | Bun runtime default for TS, worker groups, git sync improvements |
| 2025–26 | More triggers (Kafka, Postgres, email, websocket), AI features, approval UX improvements. Weekly releases |

> [!warning] Unverified — check before relying on this
> Exact flow YAML keys (`suspend` options, `resume.approvalPage`), CLI command names, and which triggers/features are CE vs EE weren't verified this run. Check https://www.windmill.dev/docs for your version.

## Critical Issues & Gotchas
> [!danger] Approval links that anyone can use
> Suspend steps generate resume/cancel URLs. If they're sent to group chats without requiring authenticated approvers, anyone who sees or forwards the link can approve refunds or data changes. Require logged-in approvers (or specific groups), set timeouts with a safe default (cancel), and log who approved ([[n8n - Forms, Approvals & Human-in-the-Loop Workflows]]).

> [!danger] Workers executing untrusted code with broad access
> Scripts run with whatever network and resource access the worker has. A compromised script or dependency can reach databases, secrets and internal services. Isolate workers (sandboxing, worker groups), limit resource permissions per folder, pin dependencies, and review script changes via git ([[Windmill - Worker Groups & Sandboxing]]).

- **Script versions are immutable by hash**: flows referencing old versions won't pick up fixes unless updated to the latest path version.
- **Large results** stored in Postgres bloat the DB. Return summaries, and store files in S3/R2.
- **Retries + side effects**: retries re-run the whole step. Make writes idempotent.
- **Long-running suspended flows** keep state in Postgres. Prune old completed jobs.

## Related
- [[Windmill]]
- [[Windmill - Windmill vs n8n Architecture Decision]] — when to choose Windmill
- [[Windmill - Worker Groups & Sandboxing]] — isolation and worker sizing
- [[n8n - Forms, Approvals & Human-in-the-Loop Workflows]] — approval patterns in n8n
- [[TypeScript - Runtime Validation with Zod & Type-Safe APIs]] — validating inputs
- [[CI-CD - Deploy Pipelines for Coolify & Flutter Releases]] — CI deploying from git

## References
- https://www.windmill.dev/docs/intro
- https://www.windmill.dev/docs/flows/flow_approval
- https://www.windmill.dev/docs/core_concepts/resources_and_types
- https://www.windmill.dev/docs/advanced/cli
- https://www.windmill.dev/docs/advanced/git_sync
