---
title: PostgreSQL - Primary Keys, UUIDv7 & Sequences
aliases: [uuidv7, UUID v7 Postgres, identity columns, bigserial vs uuid, primary key design, sequences Postgres, ULID, gen_random_uuid, integer overflow primary key, public IDs]
type: deep-dive
domain: databases
tags: [domain/databases, type/deep-dive, topic/postgresql, topic/primary-keys, topic/uuid, lang/sql]
status: draft
created: 2026-12-22
updated: 2026-12-22
version_checked: "PG 18 uuidv7() + uuidv4() alias · uuid_extract_timestamp() for v7 · RFC 9562 · PG 19 sequence replication — 2026-12"
parent: "[[PostgreSQL]]"
related: ["[[PostgreSQL - Indexing]]", "[[Data Structures - Hash Tables & B-Tree Internals]]", "[[PostgreSQL - Bulk Imports, COPY & Legacy Data Migration]]", "[[PostgreSQL - Logical Replication & Change Data Capture]]", "[[Supabase - Row Level Security]]", "[[System Design - Event-Driven Architecture & Outbox Pattern]]"]
---

# PostgreSQL - Primary Keys, UUIDv7 & Sequences

> [!info] Deep dive of [[PostgreSQL]]

> [!abstract] TL;DR
> - Default for new tables: **`uuid` with `uuidv7()`** (PG 18+) or **`bigint generated always as identity`**. Both index well because new keys are roughly increasing.
> - Avoid **random UUIDv4 as the clustered-order PK on hot, large tables**: random inserts scatter across the B-tree, cause page splits, and inflate WAL and cache misses.
> - Never use `int4`/`serial` for tables that can grow. 2,147,483,647 is reachable, and the fix is a table rewrite.
> - Sequences are **not transactional**: gaps are normal. Never use them for invoice numbers that must be gapless.

## Concept
| Key type | Size | Ordered? | Generated where | Pick it when… |
|---|---|---|---|---|
| `bigint generated always as identity` | 8 B | Yes (per sequence) | DB only | Internal tables, joins-heavy schemas, single DB |
| `uuid` v7 (`uuidv7()`) | 16 B | Time-ordered (ms + sub-ms fraction) | DB or app/client | IDs created offline (Flutter), merged across DBs, exposed in URLs |
| `uuid` v4 (`gen_random_uuid()` / `uuidv4()`) | 16 B | No | Anywhere | Small tables, or matching existing schemas (Supabase `auth.users.id`) |
| ULID / KSUID (text or uuid) | 16 B / 26 chars | Time-ordered | App | Legacy systems already using them. Prefer v7 for new work |
| Natural key (email, SKU) | Varies | — | Business | Rarely: values change, and PK changes cascade |
| Composite `(tenant_id, id)` | 16–32 B | Per tenant | — | Partitioned or sharded multi-tenant tables |

**UUIDv7 layout** (RFC 9562): 48-bit Unix ms timestamp → version bits → 12-bit sub-millisecond fraction (PostgreSQL's implementation) → random bits. New values sort after older ones, so inserts append to the right edge of the index.

## How It Works
```mermaid
flowchart LR
  A[INSERT new row] --> B{Key type}
  B -->|identity / uuidv7| C[Rightmost leaf page<br/>hot in cache]
  B -->|uuidv4| D[Random leaf page<br/>likely not cached]
  D --> E[Read page from disk<br/>page split ~50% full]
  E --> F[Full-page image in WAL<br/>after each checkpoint]
  C --> G[Append, pages fill ~90%+]
```

- **B-tree locality**: with increasing keys, only the rightmost leaf pages are hot. With v4, every insert touches a random page. Once the index exceeds `shared_buffers`, inserts become random reads ([[Data Structures - Hash Tables & B-Tree Internals]]).
- **WAL amplification**: the first change to a page after a checkpoint writes a full-page image (8 KB). Random keys touch many more distinct pages per checkpoint, multiplying WAL volume, replica lag and backup size.
- **Sequences**: `nextval()` is non-transactional. Rolled-back inserts burn values. Sequences pre-log 32 values to WAL, so a crash can skip up to 32. `CACHE n` per session makes gaps and out-of-order values across connections.
- **Identity vs serial**: `serial` creates a loosely attached sequence plus a default. `identity` (PG 10+) is SQL standard, ties the sequence to the column, and `GENERATED ALWAYS` blocks accidental manual inserts.

## Practical Usage
**New tables (PG 18+)**:
```sql
create table orders (
  id          uuid primary key default uuidv7(),
  tenant_id   uuid not null references tenants(id),
  created_at  timestamptz not null default now(),
  total_sen   bigint not null
);

-- creation time is recoverable from the key
select id, uuid_extract_timestamp(id) as created_from_id from orders limit 5;
```

**Internal, join-heavy tables**:
```sql
create table order_items (
  id        bigint generated always as identity primary key,
  order_id  uuid not null references orders(id) on delete cascade,
  sku       text not null,
  qty       int  not null check (qty > 0)
);
create index on order_items (order_id);   -- FKs are not indexed automatically
```

**PG 17 and older (incl. projects not yet on 18)**: generate v7 in the app, or keep `gen_random_uuid()` on small tables.
```typescript
import { v7 as uuidv7 } from "uuid";       // uuid ≥ 10
await db.insert(orders).values({ id: uuidv7(), tenantId, totalSen });
```
```dart
import 'package:uuid/uuid.dart';
final id = const Uuid().v7();              // created offline in Flutter, synced later
```

**After bulk imports** — reset the sequence or the next insert collides:
```sql
-- identity column
select setval(pg_get_serial_sequence('order_items', 'id'),
              coalesce(max(id), 1), max(id) is not null) from order_items;  -- safe on empty tables
-- or: alter table order_items alter column id restart with 500001;
```

**Wrong way** — `int4` PK and manual ID inserts:
```sql
create table events (id serial primary key, payload jsonb);   -- ❌ int4, overflows at 2.1 B
insert into events (id, payload) values (1001, '{}');          -- ❌ sequence now behind max(id)
```

**Check how close identity columns are to overflow**:
```sql
select seq.schemaname, seq.sequencename, seq.data_type, seq.last_value,
       round(100.0 * seq.last_value / seq.max_value, 2) as pct_used
from pg_sequences seq
order by pct_used desc nulls last
limit 10;
```

**Gapless numbers** (invoices, receipts) need a counter row locked in the same transaction:
```sql
update invoice_counters set next_no = next_no + 1
where tenant_id = $1 and year = $2
returning next_no - 1 as invoice_no;    -- row lock serializes issuers per tenant/year
```

## Patterns & Anti-patterns
| Pattern | When | Anti-pattern to avoid |
|---|---|---|
| `uuidv7()` default on PG 18+ | New tables exposed via API | v4 PK on a 100 M-row insert-heavy table |
| `bigint identity` | Internal or high-volume join tables | `serial` (int4) anywhere growth is possible |
| Client-generated v7 | Offline-first mobile ([[Flutter - Offline Storage & Sync]]) | Temporary client IDs remapped after sync |
| Separate public ID or slug | Bigint internal PKs in URLs | Exposing sequential IDs (`/orders/1042` → enumeration, volume leaks) |
| Dedicated counter table | Legal gapless numbering (e-invoice, receipts) | Using a sequence and promising "no gaps" |
| `tenant_id` first in composite indexes | Multi-tenant RLS queries ([[Supabase - Row Level Security]]) | PK only on `id`, scanning all tenants |

## Performance & Trade-offs
| Factor | bigint identity | uuidv7 | uuidv4 |
|---|---|---|---|
| PK + each FK index size | 1× | ~2× | ~2× (plus bloat from splits) |
| Insert locality | Best | Near best | Poor once index > RAM |
| WAL per insert | Low | Low | High after checkpoints |
| Generate outside DB | No | Yes | Yes |
| Leaks creation time | No (but leaks count) | **Yes** | No |
| Merge data across DBs/tenants | Collisions | Safe | Safe |

- 16 vs 8 bytes matters most in **FK-heavy** schemas: every referencing column and index doubles too.
- Store UUIDs as `uuid`, never `text` (36+ bytes, slower comparisons, case issues).
- Benchmark on your own data: below a few million rows, all three behave the same.

## Tips & Reminders
> [!tip] In ZP's stack
> Supabase's `auth.users.id` is a v4 UUID — reference it as-is from `profiles`, but use `uuidv7()` (or app-generated v7 where the project is still below PG 18) for high-insert tables like messages, events and order lines. Flutter apps creating records offline should generate v7 on the device so sync is a plain upsert.

- Prefer `generated always as identity`. Use `overriding system value` explicitly for migrations.
- Do not rely on v7 ordering for **exact** event order across app servers — clocks drift. Order by a `created_at` column or a sequence when order matters.
- Do not parse business meaning from IDs. If you need the timestamp, store `created_at`.
- Logical replication before PG 19 does not replicate sequence values. Set sequences after cutover ([[PostgreSQL - Logical Replication & Change Data Capture]]).
- `pg_dump` restores sequences correctly. Hand-written `COPY` imports do not ([[PostgreSQL - Bulk Imports, COPY & Legacy Data Migration]]).

## Version Notes
| Version | Released | Change relevant here |
|---|---|---|
| 10 | 2017-10 | Identity columns (`generated always / by default as identity`) |
| 13 | 2020-09 | `gen_random_uuid()` in core (no `pgcrypto` needed) |
| 17 | 2024-09 | `uuid_extract_timestamp()` / `uuid_extract_version()` |
| **18** | 2025-09-25 | **`uuidv7()`** (optional interval shift argument), `uuidv4()` alias. Extract timestamp from v7 |
| 19 | 2026-11-19 | Sequence replication for logical replication ([[PostgreSQL - Version 19 New Features & Upgrade Planning]]) |

> [!warning] Unverified — check before relying on this
> The per-backend monotonicity guarantee of `uuidv7()`, the exact semantics of its interval argument, and when `uuid_extract_timestamp()` first shipped were taken from secondary sources this run. Check https://www.postgresql.org/docs/18/functions-uuid.html.

## Critical Issues & Gotchas
> [!danger] int4 primary key overflow
> `serial`/`int` keys stop at 2,147,483,647. When an events or logs table hits it, every insert fails until the column is widened — the Basecamp 2018 outage (on MySQL) is the well-known example, and Postgres fails the same way. In Postgres, `alter column type bigint` rewrites the table under an `ACCESS EXCLUSIVE` lock. On large tables use add-column + batched backfill + swap instead. Monitor `pct_used` and default to `bigint`.

> [!danger] UUIDv7 leaks creation time
> Anyone holding a v7 ID can read the creation timestamp to the millisecond. For user IDs, password-reset tokens or document links, that reveals signup or upload times. Never use any UUID as a secret token, and use v4 (or a separate random token) where timing is sensitive.

> [!danger] Sequence gaps treated as missing data
> Rollbacks, crashes and caching create gaps. Auditors or MyInvois-style numbering rules may require gapless sequences. Using `nextval()` for invoice numbers produces holes that look like deleted invoices. Use a locked counter row per tenant and period.

- `setval` forgotten after imports → `duplicate key value violates unique constraint "…_pkey"` on the next insert.
- ORMs that default to `serial` (older Prisma/Drizzle schemas) — check generated DDL.
- Changing a PK type later cascades to every FK, index, API contract and client cache. Decide up front.

## Related
- [[PostgreSQL]]
- [[PostgreSQL - Indexing]] — B-tree behaviour and FK indexes
- [[Data Structures - Hash Tables & B-Tree Internals]] — why random keys split pages
- [[PostgreSQL - Bulk Imports, COPY & Legacy Data Migration]] — resetting sequences
- [[PostgreSQL - Logical Replication & Change Data Capture]] — sequences during cutover
- [[System Design - Event-Driven Architecture & Outbox Pattern]] — ordered event IDs

## References
- https://www.postgresql.org/docs/18/functions-uuid.html
- https://www.postgresql.org/docs/current/sql-createsequence.html
- https://www.postgresql.org/docs/current/ddl-identity-columns.html
- https://www.rfc-editor.org/rfc/rfc9562
- https://www.thenile.dev/blog/uuidv7
