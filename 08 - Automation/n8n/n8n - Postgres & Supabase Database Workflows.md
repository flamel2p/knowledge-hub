---
title: "n8n - Postgres & Supabase Database Workflows"
aliases: [n8n Postgres node, n8n Supabase node, Postgres Trigger]
type: deep-dive
domain: automation
tags: [domain/automation, type/deep-dive, topic/n8n, topic/postgresql, topic/supabase]
status: draft
created: 2026-12-29
updated: 2026-12-30
version_checked: "n8n 3.7.6 stable (Docker Hub, GitHub), 2.x in maintenance (2.50.21) · 2026 Supabase/Postgres node injection fix floor on 2.x: 2.40.1 (also 2.39.6, 1.123.80) — checked 2026-12-30"
parent: "[[n8n]]"
related: ["[[PostgreSQL - Connection Pooling with Supavisor & PgBouncer]]", "[[Supabase]]", "[[n8n - Error Handling & Workflow Patterns]]"]
---

# n8n - Postgres & Supabase Database Workflows

> [!info] Deep dive of [[n8n]]

> [!abstract] TL;DR
> Use the Postgres node with a least-privilege role and query parameters; use the Supabase node only for simple REST CRUD. Every write must be safe to run twice, because retries and re-executions happen.

## Concept
Applies to self-hosted or cloud n8n against plain Postgres or [[Supabase]].

| Path | Talks to | RLS | Best for |
|---|---|---|---|
| Postgres node | SQL over TCP | Applies unless the role owns the table or has `BYPASSRLS` | Joins, upserts, transactions |
| Supabase node | PostgREST with the secret/service key | **Bypassed** | Simple get/create/update |
| HTTP Request → RPC | PostgREST function | Depends on key | Atomic business operations |
| Postgres Trigger node | `LISTEN/NOTIFY` | n/a | Low-volume, loss-tolerant events |

## How It Works
- A node runs once per execution over all input items; **Query Batching** decides how SQL is sent:

| Mode | Behaviour | Use |
|---|---|---|
| Single Query | One query for all items | Fast bulk work |
| Independent | One query per item | Isolate bad rows |
| Transaction | All in one transaction | All-or-nothing |

- Webhooks do not equal database events: for reliable delivery, poll an outbox table.

```mermaid
flowchart LR
  App --> T[(table + outbox, one tx)]
  S[n8n schedule] -->|claim SKIP LOCKED| T
  S --> X[external API]
  X --> D[mark done]
```

## Practical Usage
Dedicated role (run once as admin):

```sql
create role n8n_app login password '<generate-a-strong-one>';  -- do not commit it
grant usage on schema app to n8n_app;
grant select, insert, update on app.orders, app.outbox to n8n_app;
-- if RLS is enabled, add policies for n8n_app or it sees no rows
alter role n8n_app set statement_timeout = '30s';
alter role n8n_app set idle_in_transaction_session_timeout = '30s';
```

Supabase connection: n8n is a long-running backend, so use a direct connection (IPv6 or the IPv4 add-on) or the **session-mode** pooler (port 5432, IPv4). Transaction mode (6543) drops session state and breaks `LISTEN`. Username on the shared pooler is `n8n_app.<project-ref>`. Set SSL to **Require** and keep "Ignore SSL Issues" off. Supabase certificates chain to its own root CA, which Node does not trust by default: download the CA certificate from the dashboard (Database settings → SSL Configuration) and paste it into the credential's **CA Certificate** field, or, on versions without that field, point `NODE_EXTRA_CA_CERTS` at the file.

Parameterized query:

```sql
select id, total_sen from app.orders
where customer_id = $1 and status = $2;
```

Query Parameters (expression returning an array, so commas inside values do not split them):

```text
={{ [ $json.customerId, $json.status ] }}
```

Do not quote placeholders: `WHERE email = $1`, not `'$1'`. Never build SQL with `{{ $json.x }}` inside the query text.

Idempotent upsert:

```sql
insert into app.orders (external_id, total_sen, status)
values ($1, $2, $3)
on conflict (external_id) do update
  set total_sen = excluded.total_sen, status = excluded.status, updated_at = now()
returning id, (xmax = 0) as inserted;
```

`xmax = 0` is a common heuristic, not a documented contract.

Claim outbox rows so concurrent workers never take the same one (delivery is still at-least-once, since stale claims are retried):

```sql
update app.outbox set claimed_at = now(), attempts = attempts + 1
where id in (
  select id from app.outbox
  where done_at is null and attempts < 5
    and (claimed_at is null or claimed_at < now() - interval '10 minutes')
  order by id
  limit 50
  for update skip locked
)
returning id, payload;
```

When nothing is claimed, Execute Query still emits one `{ "success": true }` item for a non-`SELECT`, so add an IF node that continues only when `id` exists. Then mark each row done only after the external call succeeds, passing `outbox.id` as the idempotency key.

## Patterns & Anti-patterns
| Pattern | When | Anti-pattern to avoid |
|---|---|---|
| Set-based SQL over `jsonb_to_recordset($1::jsonb)` | Thousands of rows | Loop node with one insert per item |
| Outbox + schedule | Must not lose events | Relying on `NOTIFY` while n8n restarts |
| Keyset batches | Large syncs | Selecting a whole table into n8n memory |
| RPC for multi-table writes | Atomicity | Three nodes with no transaction |
| Separate credential per client/env | Agencies | One superuser credential everywhere |

## Performance & Trade-offs
- **Memory:** every row becomes a JSON item held by the execution and may be saved in execution data. Page results and turn off saving successful executions for high-volume flows.
- **Numbers:** `BIGINT`/`NUMERIC` beyond ~16 digits need **Output Large-Format Numbers As → Text**.
- **Connections:** queue-mode workers each open their own; budget `workers × concurrency` against the database limit ([[n8n - Queue Mode & Scaling]]).
- **Trigger vs polling:** the trigger is immediate but has no replay, and `NOTIFY` payloads are under 8000 bytes; send ids only.
- **Empty results:** an empty `SELECT` stops the branch by default (enable *Always Output Data* to continue); an empty write emits `{ "success": true }` and the branch carries on.

## Tips & Reminders
> [!tip]
> - **In ZP's stack:** self-hosted queue-mode n8n on Coolify reaching Supabase should use the session pooler unless the VPS has IPv6.
> - Set *Retry On Fail* only on idempotent nodes.
> - Turn on *Replace Empty Strings with NULL* for spreadsheet imports, deliberately.
> - Keep DDL in migrations, not in workflows.
> - Route failures to an error workflow that reports table and error code, not row data.
> - Redact PII in saved execution data (PDPA).

## Version Notes
| Version | Change |
|---|---|
| 2.4.0 | Identifier escaping fix in Postgres, MySQL and MS SQL nodes |
| 2.25.7 / 2.26.2 | Injection fix in legacy Postgres v1 and TimescaleDB nodes |
| 1.123.67 / 2.31.5 / 2.32.1 | Postgres Trigger channel/function/trigger name escaping |
| 1.123.80 / 2.39.6 / 2.40.1 | Supabase node: PostgREST filter injection in *Filters (String)* mode (`GHSA-xrqg-3xcp-h45x`) and path/query injection via table name (`GHSA-rqch-9jrh-cr8w`), both high |
| 2.x | Code node runs on task runners; database access belongs in DB nodes. Now the maintenance line (security and critical fixes only) |
| 3.0 (stable from 3.4.1, 2026-11-26) | **Breaking:** self-hosting requires Docker (no `npm` / `npx` installs), `latest` and `stable` tags point to 3.x, legacy Supabase vector store Insert/Load nodes removed. Run the Migration Report before upgrading; pin 2.x until it is clean |

## Critical Issues & Gotchas
> [!danger]
> - **SQL injection** through expressions in query text, table names or column names fed by webhook data. Allow-list any dynamic identifier.
> - **Unpatched nodes:** the Postgres advisories above allow SQL injection with the credential's privileges. Upgrade and migrate off legacy v1 nodes.
> - **Supabase node below the floor above:** untrusted input in string filters or table names can read, change or delete rows with the secret key. Upgrade; use built-in filters and fixed table names.
> - **Secret key in the Supabase node** reads every tenant; filter by tenant explicitly or avoid it.
> - **Postgres Trigger** creates database objects, needing extra privileges; prefer your own trigger in a migration.
> - **Never point workflows at n8n's internal database.**

## Related
- [[n8n]]
- [[PostgreSQL - Connection Pooling with Supavisor & PgBouncer]]
- [[n8n - Error Handling & Workflow Patterns]]

## References
- https://docs.n8n.io/changelog/v30-breaking-changes
- https://blog.n8n.io/n8n-v3-is-here/
- https://docs.n8n.io/integrations/builtin/app-nodes/n8n-nodes-base.postgres/
- https://supabase.com/docs/guides/database/connecting-to-postgres
- https://nvd.nist.gov/vuln/detail/CVE-2026-54310
- https://advisories.gitlab.com/npm/n8n/GHSA-f3f2-mcxc-pwjx/
- https://github.com/n8n-io/n8n/security/advisories/GHSA-xrqg-3xcp-h45x
- https://github.com/n8n-io/n8n/security/advisories/GHSA-rqch-9jrh-cr8w
