---
title: PostgreSQL - Zero-Downtime Schema Changes & Safe DDL
aliases: [safe migrations, online DDL, expand and contract, NOT VALID, VALIDATE CONSTRAINT, CREATE INDEX CONCURRENTLY, zero downtime migration, backfill]
type: deep-dive
domain: databases
tags: [domain/databases, type/deep-dive, topic/postgresql, topic/migrations, lang/sql]
status: draft
created: 2027-01-01
updated: 2027-01-01
version_checked: "PostgreSQL 19.0 / 18.7 (per parent note check) — 2026-11"
parent: "[[PostgreSQL]]"
related: ["[[PostgreSQL - Locking, Deadlocks & Concurrency Control]]", "[[PostgreSQL - Partitioning & Large Table Maintenance]]", "[[Supabase - Migrations, Branching & Local Development]]", "[[Docker - Healthchecks, Restart Policies & Zero-Downtime Deploys]]"]
---

# PostgreSQL - Zero-Downtime Schema Changes & Safe DDL

> [!info] Deep dive of [[PostgreSQL]]

> [!abstract] TL;DR
> A schema change is safe when it holds a strong lock only for milliseconds **and** both the old and new app versions work against it.
> Set `lock_timeout`, split scans into `NOT VALID` + `VALIDATE`, build indexes `CONCURRENTLY`, and ship renames and type changes as **expand → backfill → contract**.

## Concept
Two independent failure modes:

| Failure | Cause | Fix |
|---|---|---|
| Lock stall | DDL waits for (or holds) `ACCESS EXCLUSIVE`; all new queries queue behind it | `lock_timeout` + retry, metadata-only forms |
| Version skew | Old containers still run while the schema already changed | Expand/contract across two or more deploys |

Lock queue mechanics are in [[PostgreSQL - Locking, Deadlocks & Concurrency Control|locking]].

| Operation | Rewrites or scans? | Safe form |
|---|---|---|
| `ADD COLUMN` (no default or constant default) | No (PG11+) | As is, with `lock_timeout` |
| `ADD COLUMN … DEFAULT gen_random_uuid()` | Full rewrite (volatile default) | Add nullable, set default, backfill |
| `ADD COLUMN … GENERATED … STORED` | Full rewrite | Virtual column (PG18+) or trigger + backfill |
| `SET NOT NULL` | Full scan under `ACCESS EXCLUSIVE` | Validated constraint first |
| `ADD FOREIGN KEY` | Scan, blocks writes on both tables | `NOT VALID`, then `VALIDATE` |
| `ADD CHECK` | Full scan | `NOT VALID`, then `VALIDATE` |
| `CREATE INDEX` | Blocks writes | `CREATE INDEX CONCURRENTLY` |
| `ADD UNIQUE` | Builds index under strong lock | Unique index concurrently, then `USING INDEX` |
| `ALTER COLUMN TYPE int → bigint` | Full rewrite | New column + backfill + swap |
| `varchar(50) → varchar(100)` or `text` | No | As is |
| `DROP COLUMN` | No | After no code reads it |
| `RENAME COLUMN` | No, but breaks old code | Expand/contract or a compatibility view |

## How It Works
`NOT VALID` enforces the constraint for **new** writes immediately and skips checking old rows. `VALIDATE CONSTRAINT` checks old rows later under `SHARE UPDATE EXCLUSIVE`, which allows reads and writes.

```mermaid
flowchart LR
  E[Expand: add new, nullable] --> D[Deploy: write both]
  D --> B[Backfill in batches]
  B --> R[Deploy: read new]
  R --> C[Contract: drop old]
```

## Practical Usage
**Session guard for every migration**:
```sql
set lock_timeout = '3s';          -- give up instead of stalling the queue
set statement_timeout = '15min';  -- bound long validation and index builds
```

**Foreign key without blocking writes** (run the two statements in separate transactions):
```sql
alter table orders
  add constraint orders_customer_fk
  foreign key (customer_id) references customers (id) not valid;

alter table orders validate constraint orders_customer_fk;
```

Deploy the code that writes `outlet_id` first: `NOT VALID` already rejects new inserts without it, and updates to old `NULL` rows.

**NOT NULL, PostgreSQL 18+**:
```sql
alter table orders add constraint orders_outlet_nn not null outlet_id not valid;
-- backfill here
alter table orders validate constraint orders_outlet_nn;
```

**NOT NULL, PostgreSQL 12–17**:
```sql
alter table orders add constraint orders_outlet_chk
  check (outlet_id is not null) not valid;
-- backfill here
alter table orders validate constraint orders_outlet_chk;
alter table orders alter column outlet_id set not null;  -- uses the CHECK, no scan
alter table orders drop constraint orders_outlet_chk;
```

**Index and unique constraint**:
```sql
create unique index concurrently orders_ref_key on orders (tenant_id, ref);
alter table orders add constraint orders_ref_key unique using index orders_ref_key;
```

**Find leftovers from a failed concurrent build**:
```sql
select indexrelid::regclass from pg_index where not indisvalid;
-- then: drop index concurrently <name>;  and retry
```

**Batched backfill** (one transaction per batch):
```sql
with batch as (
  select id from orders
  where total_sen is null and total is not null
  order by id
  limit 5000
  for update skip locked
)
update orders o set total_sen = round(o.total * 100)
from batch b where o.id = b.id;
```
Loop from the app or a script until it reports 0 rows. Sleep between batches if replica lag or WAL volume grows. A run with `SKIP LOCKED` can return 0 while locked rows remain, so finish with a `count(*)` of unfilled rows.

**Wrong way**:
```sql
begin;
alter table orders add column total_sen bigint;
update orders set total_sen = round(total * 100);  -- holds ACCESS EXCLUSIVE for the whole update
commit;
```

**Retry on lock timeout** (`55P03`):
```bash
ok=0
for i in 1 2 3 4 5; do
  psql "$DATABASE_URL" -v ON_ERROR_STOP=1 -f migration.sql && { ok=1; break; }
  sleep $((i * 5))
done
[ "$ok" = 1 ] || exit 1
```
Make the file re-runnable (`if not exists`, guarded blocks), and fail the deploy if every attempt fails. Drop any `INVALID` index before retrying, because `if not exists` would skip over it.

## Patterns & Anti-patterns
| Pattern | When | Anti-pattern to avoid |
|---|---|---|
| Expand/contract | Rename, retype, split column | `RENAME` in the same deploy as the code change |
| `NOT VALID` → `VALIDATE` | FK, CHECK, NOT NULL | Validating inside the same transaction as the `ADD` |
| One strong-lock statement per transaction | Any multi-table change | One giant migration locking ten tables |
| Concurrent index in its own step | Tables with live writes | `CONCURRENTLY` inside `begin … commit` (errors) |
| Backfill outside the migration | More than about 100k rows | Single `UPDATE` of the whole table |

## Performance & Trade-offs
- `CONCURRENTLY` scans the table twice and waits for older transactions, so it is slower and can hang behind one idle-in-transaction session.
- Every updated row creates a dead tuple. Watch bloat and autovacuum during large backfills.
- `VALIDATE` still reads the whole table. Schedule it off-peak for I/O reasons, not for locks.
- Expand/contract costs two or three deploys. For a small internal table, a short maintenance window can be cheaper.

## Tips & Reminders
> [!tip]
> - Rehearse on a restored production-size copy and time each statement.
> - Check for long transactions in `pg_stat_activity` before running DDL.
> - In ZP's stack: [[Supabase]] migration files go through the CLI. Confirm how your CLI version wraps transactions before putting `CONCURRENTLY` in a file; otherwise run it as a separate step with `psql` on the direct connection.
> - Use a direct or session-mode connection for migrations. Session `SET` values do not persist through transaction-mode pooling.

## Version Notes
| Version | Change |
|---|---|
| 11 | Constant-default `ADD COLUMN` is metadata-only |
| 12 | `SET NOT NULL` can use a validated `CHECK`; `REINDEX CONCURRENTLY` |
| 17 | `transaction_timeout` |
| 18 | `NOT NULL … NOT VALID`; virtual generated columns |
| 19 | `REPACK CONCURRENTLY` for online table rewrites |

## Critical Issues & Gotchas
> [!danger]
> - A `lock_timeout` of 0 (the default) lets one idle transaction turn a 10 ms `ALTER` into a full table outage.
> - A failed `CREATE INDEX CONCURRENTLY` leaves an `INVALID` index that still costs writes. `IF NOT EXISTS` then skips the rebuild silently.
> - Dropping a column while old containers or cached `select *` shapes still reference it breaks requests. Contract only after the old version is gone.
> - Rolling back app code does not roll back the schema. Keep every expand step backward compatible.

## Related
- [[PostgreSQL]]
- [[PostgreSQL - Locking, Deadlocks & Concurrency Control]] — lock modes and queues
- [[PostgreSQL - Partitioning & Large Table Maintenance]] — DDL on partitioned tables
- [[Supabase - Migrations, Branching & Local Development]] — migration workflow
- [[Docker - Healthchecks, Restart Policies & Zero-Downtime Deploys]] — the app side of a rolling deploy

## References
- https://www.postgresql.org/docs/current/sql-altertable.html
- https://www.postgresql.org/docs/current/sql-createindex.html
- https://www.postgresql.org/docs/current/explicit-locking.html
- https://www.enterprisedb.com/blog/changes-not-null-postgres-18
