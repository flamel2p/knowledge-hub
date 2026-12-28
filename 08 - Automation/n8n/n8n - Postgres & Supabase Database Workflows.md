---
title: n8n - Postgres & Supabase Database Workflows
aliases: [n8n Postgres node, n8n Supabase node, n8n Postgres Trigger, n8n PostgREST, n8n SQL injection, n8n upsert ON CONFLICT, n8n Supabase pooler, n8n Query Parameters, n8n pgmq polling]
type: deep-dive
domain: automation
tags: [domain/automation, type/deep-dive, topic/n8n, topic/postgresql, topic/supabase, lang/sql]
status: draft
created: 2026-12-28
updated: 2026-12-28
version_checked: "n8n 2.4x (Postgres node v2.x, Postgres Trigger v1) · Supavisor 5432/6543 — 2026-12"
parent: "[[n8n]]"
related: ["[[Supabase]]", "[[PostgreSQL]]", "[[PostgreSQL - Connection Pooling with Supavisor & PgBouncer]]", "[[Supabase - Webhooks, pg_net & External Integrations]]", "[[n8n - Error Handling & Workflow Patterns]]", "[[n8n - Security, Credentials & Self-Hosting Hardening]]", "[[PostgreSQL - Roles, Privileges & Least-Privilege Access]]", "[[Supabase - Database Functions, Triggers & RPC]]"]
---

# n8n - Postgres & Supabase Database Workflows

> [!info] Deep dive of [[n8n]]

> [!abstract] TL;DR
> - Use the **Postgres node** with a **dedicated least-privilege role** for real work. Always pass values through **`$1…$n` + Query Parameters**, never `'{{ $json.x }}'` pasted into SQL.
> - Keep the **Supabase node** (`service_role`, bypasses RLS) for simple row CRUD only. Push multi-step writes into **RPC functions**, so one call is one transaction.
> - Make every write idempotent with `ON CONFLICT`. Page large reads with keyset cursors.
> - For change events, prefer **outbox/pgmq polling** over LISTEN/NOTIFY, which is lossy. Keep n8n's own DB separate from the business DB.

## Concept
Four ways to reach a database from a workflow:

| Path | Transport / auth | Strengths | Limits | Pick it when… |
|---|---|---|---|---|
| **Postgres node** | Wire protocol (pg-promise). DB user + password | Full SQL, CTEs, `ON CONFLICT`, transactions per node, `jsonb_to_recordset` bulk writes | Needs network reach to 5432/6543. Credential is a DB role | Default for anything non-trivial |
| **Supabase node** | HTTPS to PostgREST (`/rest/v1`). Host + **service_role / secret key** | No DB networking, row CRUD with filters, custom schema option | Key **bypasses RLS**. No joins or transactions. Filters are limited | Quick CRUD on one table in a trusted internal workflow |
| **HTTP Request → PostgREST** | Same API, hand-built | `Prefer:` headers (upsert, `return=minimal`), `Range` paging, user JWT → **RLS applies** | You build URLs and filters yourself | Acting **as an end user** (forward their JWT) or using upsert headers the node lacks |
| **HTTP / Postgres → RPC function** | `POST /rest/v1/rpc/<fn>` or `SELECT fn($1::jsonb)` | Atomic multi-statement logic, server-side validation, versioned in migrations | Logic lives in SQL ([[Supabase - Database Functions, Triggers & RPC]]) | Multi-table writes, stock reservation, anything needing all-or-nothing |

Triggers (DB → n8n), from best to worst for reliable delivery:
1. **Outbox table / pgmq + Schedule polling**: durable, retryable, and enqueued in the same transaction as the data ([[Supabase - Edge Functions, Cron & Queues]]).
2. **Supabase Database Webhooks (pg_net) → Webhook node**: instant, but lossy if n8n is down ([[Supabase - Webhooks, pg_net & External Integrations]]).
3. **Postgres Trigger node (LISTEN/NOTIFY)**: instant, holds a long-lived session, and drops notifications sent while it's disconnected.

## How It Works
```mermaid
flowchart LR
  APP["Next.js / Flutter writes"] --> TX[("Business DB (Supabase)<br/>orders + outbox/pgmq in one tx")]
  TX -->|"pgmq.read / SELECT … FOR UPDATE SKIP LOCKED"| POLL["n8n Schedule (30–60 s)<br/>role n8n_worker via 6543"]
  TX -.->|"pg_net webhook (lossy)"| WH["n8n Webhook node"]
  TX -.->|"NOTIFY (lossy, needs 5432 session)"| PT["Postgres Trigger node (main only)"]
  POLL --> SUB["Sub-workflow: side effects<br/>(WhatsApp, CRM, MyInvois)"]
  SUB -->|"ack: pgmq.archive / status='done'"| TX
  N8NDB[("n8n's own Postgres<br/>workflows, creds, executions")] --- POLL
```

**Postgres node internals**
- Operations: Execute Query, Select, Insert, **Insert or Update** (upsert on "columns to match on", so a unique index must exist), Update, Delete.
- **Query Batching** option:
  - `Single Query`: one statement for all items (default).
  - `Independently`: one statement per item. A failure only affects that item.
  - `Transaction`: all items in one `BEGIN…COMMIT`, so one failure rolls back the whole node.
- **Query Parameters**: values bind to `$1…$n`. pg-promise escapes and formats them on the client, which is why they normally work through a transaction pooler. If you hit "prepared statement … does not exist", use session mode 5432.
- **Postgres Trigger node**:
  - Mode "Listen and Create Trigger Rule" creates a trigger function on the table when the workflow is published and drops it on unpublish, so the role needs owner-level rights.
  - Mode "Listen to Channel" only runs `LISTEN <channel>`. The listener lives on the **main** process, not on workers, in [[n8n - Queue Mode & Scaling|queue mode]].

## Practical Usage
**Least-privilege role** (one per client/purpose, never `postgres` or `service_role`; see [[PostgreSQL - Roles, Privileges & Least-Privilege Access]]):
```sql
create role n8n_worker login password '<from-password-manager>' connection limit 10;
grant usage on schema app to n8n_worker;
grant select, insert, update on app.orders, app.order_events to n8n_worker;
grant usage, select on all sequences in schema app to n8n_worker;
grant execute on function app.create_order(jsonb) to n8n_worker;
alter role n8n_worker set statement_timeout = '15s';
alter role n8n_worker set idle_in_transaction_session_timeout = '30s';
-- RLS still applies unless the role has BYPASSRLS. Add explicit policies for n8n_worker, or call SECURITY DEFINER RPCs.
```

**Credential** (Supabase Cloud, Supavisor):

| Field | Transaction pooler (most workflows) | Session pooler (Postgres Trigger, long txns) |
|---|---|---|
| Host | `aws-0-ap-southeast-1.pooler.supabase.com` | same |
| Port | `6543` | `5432` |
| User | `n8n_worker.<project-ref>` | `n8n_worker.<project-ref>` |
| SSL | `require` (pin Supabase CA where supported). Avoid "Ignore SSL issues" in prod | same |

**SQL injection: the wrong way vs the right way**
```sql
-- ❌ Expression pasted into SQL: a phone value like  x'; drop table orders; --  runs as SQL
SELECT * FROM app.customers WHERE phone = '{{ $json.phone }}';

-- ✅ Placeholders; Query Parameters (expression): {{ [ $json.tenantId, $json.phone ] }}
SELECT id, name FROM app.customers WHERE tenant_id = $1 AND phone = $2;
```
- Pass parameters as an **array expression**. The comma-separated text form splits values that contain commas (addresses, notes).
- Identifiers (table/column names) can't be bound as parameters. Whitelist them in a Code node, or use `format('%I', …)` inside an RPC.

**Bulk idempotent upsert in one round trip** (aggregate items first, then send a single JSON parameter):
```js
// Code node — Run Once for All Items
return [{ json: { rows: JSON.stringify($input.all().map(i => i.json)) } }];
```
```sql
-- Postgres node, Execute Query, Query Parameters: {{ [ $json.rows ] }}
INSERT INTO app.orders (tenant_id, channel, external_id, status, total_sen, source_updated_at)
SELECT DISTINCT ON (tenant_id, channel, external_id)   -- same key twice in one batch = error
       tenant_id, channel, external_id, status, total_sen, source_updated_at
FROM jsonb_to_recordset($1::jsonb) AS r(tenant_id uuid, channel text, external_id text,
                                        status text, total_sen bigint, source_updated_at timestamptz)
ORDER BY tenant_id, channel, external_id, source_updated_at DESC   -- newest wins; stable lock order
ON CONFLICT (tenant_id, channel, external_id) DO UPDATE
SET status = excluded.status, total_sen = excluded.total_sen,
    source_updated_at = excluded.source_updated_at, updated_at = now()
WHERE app.orders.source_updated_at < excluded.source_updated_at   -- drop stale/out-of-order updates
RETURNING id, (xmax = 0) AS inserted;
```

**Keyset pagination for large reads** (Loop until there are no rows; never `Return All` on a big table):
```sql
SELECT id, updated_at, payload FROM app.orders
WHERE (updated_at, id) > ($1::timestamptz, $2::uuid)
ORDER BY updated_at, id
LIMIT 500;
-- Save the last (updated_at, id) to app.sync_cursors at the END of each page, in the same workflow.
```

**pgmq consumer** (Schedule trigger, every 30 s):
```sql
SELECT msg_id, read_ct, message FROM pgmq.read('wa_outbound', 120, 25);  -- vt 120 s, batch 25
-- after a successful side effect:   SELECT pgmq.archive('wa_outbound', $1::bigint);
-- read_ct > 5 → move to a dead-letter table and alert instead of retrying forever
```

**Transaction via RPC** (Supabase REST, HTTP Request node; `app` must be in Exposed schemas):
```http
POST https://<ref>.supabase.co/rest/v1/rpc/create_order
apikey: <secret key>
Authorization: Bearer <secret key or end-user JWT>
Content-Type: application/json
Content-Profile: app
Prefer: return=representation

{"payload": {"tenant_id": "…", "items": [{"sku": "A1", "qty": 2}]}}
```

## Patterns & Anti-patterns
| Pattern | When | Anti-pattern to avoid |
|---|---|---|
| `$1…$n` + array Query Parameters | Every query with external input | `'{{ $json.x }}'` string-built SQL ([[OWASP Top 10]] A05:2025 Injection) |
| Dedicated role per client/workflow group + `statement_timeout` | All production credentials | Supabase `postgres` user or `service_role` key everywhere |
| `ON CONFLICT … DO UPDATE … WHERE newer` | Webhook/poll ingestion, retries | Plain INSERT, so a retry creates duplicates |
| `INSERT … ON CONFLICT DO NOTHING RETURNING id` as a dedupe gate | Inbound events (Meta, Stripe) | Check-then-insert in two nodes (race under concurrency) |
| RPC function for multi-table writes | Orders + stock + ledger | 3 Postgres nodes in a row with no transaction, which leaves partial writes on failure |
| Aggregate → `jsonb_to_recordset` | > 50 rows per run | `Independently` with 5,000 items = 5,000 round trips |
| Keyset cursor + Loop | Syncs, exports, backfills | `SELECT *` with Return All → worker OOM, huge execution data |
| Outbox/pgmq polling with ack | Billable or customer-facing side effects | Postgres Trigger / DB webhook as the only path for paid orders |
| HTTP Request + user JWT | Acting on behalf of an app user | Supabase node with service_role in a user-facing flow (RLS bypassed) |

## Performance & Trade-offs
- **Connections**: each n8n worker keeps its own pool per credential. Budget `workers × concurrency × credentials` against Supavisor and `max_connections`. Transaction mode 6543 multiplexes, while session mode 5432 pins a server connection per client ([[PostgreSQL - Connection Pooling with Supavisor & PgBouncer]]).
- **Round trips beat everything**: Supabase Cloud from a Hostinger KVM is ~5–40 ms RTT. 1,000 single-row inserts cost 5–40 s, but one `jsonb_to_recordset` insert takes about 100 ms.
- **Payload size**: keep JSON params under a few MB per query. Chunk with Loop Over Items (500–2,000 rows) for imports, or use COPY outside n8n ([[PostgreSQL - Bulk Imports, COPY & Legacy Data Migration]]).
- **Execution data**: every row returned is saved with the execution. Use `RETURNING id` or `Output Columns`, not `RETURNING *`, on high-volume workflows.
- **PostgREST caps**: Supabase's API defaults to max 1,000 rows per request. Page with `Range`/`offset` or move bulk reads to the Postgres node.
- **NOTIFY**: payload ≤ 8,000 bytes, not durable, and one long-lived session per listening workflow. Send IDs only, then re-read the row.
- **Polling cost**: a 30 s poll is 2,880 queries/day per workflow. That's trivial with an index on `(status, created_at)` or a pgmq queue, and wasteful as an unindexed scan.

## Tips & Reminders
> [!tip] Defaults
> - Set a `statement_timeout` on the role, plus the node's connection timeout (default 30 s), so a hung query fails fast and triggers retry logic.
> - **Retry On Fail** (3 tries, 2–5 s wait) for transient errors only: `08006`/`57P01` connection loss, `40001` serialization failure, `40P01` deadlock. Route `23505` unique violation (dedupe hit), `23502`/`22P02` data errors to a dead-letter table via the node's error output ([[n8n - Error Handling & Workflow Patterns]]).
> - Cast parameters explicitly (`$1::uuid`, `$2::jsonb`, `$3::timestamptz`). n8n sends many values as text, and implicit casts fail on `jsonb`/arrays.
> - `bigint`/`numeric` come back as **strings** by default. Convert deliberately and store money as integer sen.
> - Name nodes by intent (`Upsert orders`, `Read outbox`) so `$('Upsert orders').item` stays readable.

> [!tip] In ZP's stack
> - **Two databases, always**: n8n's own Postgres (`DB_POSTGRESDB_*`, container on the same Coolify host, direct connection) holds workflows/creds/executions. Client data lives in their Supabase project. Never point n8n's internal DB at a client's Supabase, because pruning, migrations and backups would then collide.
> - Per client: one `n8n_<client>` role, one n8n credential via the **transaction pooler 6543**, and a separate session-mode credential only for the rare Postgres Trigger workflow ([[n8n - Security, Credentials & Self-Hosting Hardening]]).
> - Paid orders → WhatsApp/MyInvois: write the order and `pgmq.send()` inside one RPC from Next.js. An n8n Schedule consumer reads, sends, then archives. A lost webhook can no longer mean a lost invoice.
> - Self-hosted Supabase on Coolify: reach Postgres over the internal Docker network rather than a public 5432 ([[Supabase - Self-Hosting with Docker & Coolify]]).

## Version Notes
| Version / date | Change relevant here |
|---|---|
| n8n 1.x (2023) | Postgres node v2 rewrite: Query Parameters, Query Batching (single/independent/transaction), Insert or Update, output-column selection |
| 2024 | Supabase replaces PgBouncer with Supavisor. Pooler user becomes `<role>.<project-ref>`, with 6543 transaction and 5432 session on the pooler host |
| 2025 | Supabase introduces `sb_publishable_…` / `sb_secret_…` API keys alongside the legacy anon/service_role JWTs. Secret keys are revocable individually |
| n8n 2.0 (2025-12) | Save ≠ Publish: Postgres Trigger creates/drops its DB trigger on **publish/unpublish**, not on save |
| n8n 2.4x (2026) | Weekly minors. Pin node `typeVersion` and re-test DB workflows on staging ([[n8n - Testing, Versioning & Deploying Workflows]]) |

> [!warning] Unverified — check before relying on this
> Not confirmed against official docs: the `Transaction` Query Batching mode (confirmed only by mirrors and the forum), pg-promise's client-side formatting behaviour through Supavisor 6543, whether Insert or Update strictly requires a unique index, the Supabase node's pagination past 1,000 rows, and the legacy-key deprecation timeline. Check https://docs.n8n.io/integrations/builtin/app-nodes/n8n-nodes-base.postgres/ and Supabase's API keys docs.

## Critical Issues & Gotchas
> [!danger] service_role in n8n = god mode on the client's data
> The Supabase node needs the service_role/secret key, which **bypasses every RLS policy** ([[Supabase - Row Level Security]]). Anyone who can edit workflows, or who exploits one of the 2025–26 n8n RCEs, can read and delete every table. Use a scoped DB role through the Postgres node, or forward user JWTs over HTTP. If the key is ever exposed, rotate it (new secret key, revoke the old one).

> [!danger] Expression-built SQL is injectable
> `{{ }}` expressions are substituted **before** the SQL is sent. WhatsApp text, form fields and LLM output are all attacker-controlled. An AI Agent "SQL tool" with a write-capable role is an injection-to-data-loss path. Give agents read-only roles and fixed parameterized queries ([[n8n - AI Agent Nodes & LLM Workflows]]).

> [!danger] Postgres Trigger misses events silently
> NOTIFY is fire-and-forget. During n8n restarts, deploys, network blips or pooler failovers, events are dropped with no error. Through 6543 (transaction mode) LISTEN doesn't work at all. Treat it as a latency hint and pair it with a polling reconciliation, or use an outbox.

> [!danger] Partial writes without a transaction
> A chain of Postgres nodes isn't atomic. If node 2 fails after node 1 committed, a re-delivery (pgmq visibility timeout, webhook retry, re-running the execution) re-runs node 1 → duplicates or double stock deductions. Put the steps in one RPC, or make every statement idempotent.

> [!warning] Footguns
> - **"Tenant or user not found"**: the pooler username lacks `.<project-ref>`, or the host region is wrong.
> - **"self-signed certificate in certificate chain"**: install the CA instead of toggling Ignore SSL in prod.
> - **Supabase direct host (`db.<ref>.supabase.co`) is IPv6-only** without the IPv4 add-on, and many Docker networks fail to reach it. Use the pooler host.
> - **Recursive loops**: n8n writes back to a table that has a webhook/trigger. Filter on a `source = 'n8n'` column.
> - **Timezones**: `timestamp` (without tz) plus n8n's `GENERIC_TIMEZONE=Asia/Kuching` gives ±8 h bugs. Use `timestamptz` and ISO strings.
> - **Concurrent upserts deadlock** (`40P01`) when batches touch the same keys in different orders. Sort rows by the conflict key ([[PostgreSQL - Locking, Deadlocks & Concurrency Control]]).

## Related
- [[n8n]]
- [[Supabase]] · [[PostgreSQL]]
- [[PostgreSQL - Connection Pooling with Supavisor & PgBouncer]] — 6543 vs 5432, prepared statements
- [[Supabase - Webhooks, pg_net & External Integrations]] — DB → n8n webhooks, outbox relay
- [[Supabase - Edge Functions, Cron & Queues]] — pgmq queues consumed by n8n
- [[Supabase - Database Functions, Triggers & RPC]] — atomic RPC writes
- [[PostgreSQL - Roles, Privileges & Least-Privilege Access]] · [[Supabase - Row Level Security]]
- [[n8n - Error Handling & Workflow Patterns]] · [[n8n - Security, Credentials & Self-Hosting Hardening]] · [[n8n - Queue Mode & Scaling]]
- [[System Design - Event-Driven Architecture & Outbox Pattern]] · [[Message Queues - Choosing BullMQ, pgmq, RabbitMQ or NATS]]
- [[REST API - Webhooks & Idempotency]]

## References
- n8n Postgres node: https://docs.n8n.io/integrations/builtin/app-nodes/n8n-nodes-base.postgres/
- n8n Postgres Trigger node: https://docs.n8n.io/integrations/builtin/trigger-nodes/n8n-nodes-base.postgrestrigger/
- n8n Supabase node: https://docs.n8n.io/integrations/builtin/app-nodes/n8n-nodes-base.supabase/
- Supabase connecting to Postgres (pooler modes): https://supabase.com/docs/guides/database/connecting-to-postgres
- Supabase: disabling prepared statements: https://supabase.com/docs/guides/troubleshooting/disabling-prepared-statements-qL8lEL
- Supabase API keys: https://supabase.com/docs/guides/api/api-keys
- PostgREST upsert / Prefer headers: https://docs.postgrest.org/en/stable/references/api/tables_views.html
- pgmq: https://github.com/pgmq/pgmq
- PostgreSQL NOTIFY: https://www.postgresql.org/docs/current/sql-notify.html
- n8n community, Supabase connection issues: https://community.n8n.io/t/problem-connecting-to-supabase-with-postgres-credentials/75027
- n8n community, transaction failures: https://community.n8n.io/t/safely-handle-postgresql-transaction-failures/308543
