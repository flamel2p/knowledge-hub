---
title: "PostgreSQL - Vacuum, Bloat & Autovacuum Tuning"
aliases: [autovacuum, VACUUM, table bloat, XID wraparound]
type: deep-dive
domain: databases
tags: [domain/databases, type/deep-dive, topic/postgresql, topic/autovacuum]
status: draft
created: 2026-12-29
updated: 2026-12-30
version_checked: "PostgreSQL 19 (GA 2026-11-19) · defaults checked against the v19 docs; SQL run on 17 — 2026-12-30"
parent: "[[PostgreSQL]]"
related: ["[[PostgreSQL - Transactions & MVCC]]", "[[PostgreSQL - Partitioning & Large Table Maintenance]]", "[[Supabase - Performance Tuning & Advisors]]"]
---

# PostgreSQL - Vacuum, Bloat & Autovacuum Tuning

> [!info] Deep dive of [[PostgreSQL]]

> [!abstract] TL;DR
> Vacuum frees dead tuples for reuse, freezes old XIDs and keeps the visibility map fresh; it rarely shrinks files. Tune per hot table, and first remove whatever holds back the xmin horizon.

## Concept
- MVCC leaves a dead version behind every `UPDATE` and `DELETE` (see [[PostgreSQL - Transactions & MVCC]]).

| Operation | What it does | Lock |
|---|---|---|
| `VACUUM` | Marks dead space reusable, freezes, updates visibility map | Concurrent with reads/writes |
| `ANALYZE` | Refreshes planner statistics | Concurrent |
| `VACUUM FULL` (PG19: same as plain `REPACK`) | Rewrites the table, returns space to the OS | `ACCESS EXCLUSIVE` |
| `REPACK (CONCURRENTLY)` (PG19) | Online rewrite; needs a primary key or replica identity index; not MVCC-safe (older snapshots see the table as empty) | `SHARE UPDATE EXCLUSIVE`, then a brief `ACCESS EXCLUSIVE` at the swap |

## How It Works
Autovacuum launches a worker when a table crosses a threshold:

```text
vacuum  : dead   > min(max_threshold, threshold + scale_factor * reltuples)
analyze : changed > analyze_threshold + analyze_scale_factor * reltuples
insert  : inserted > insert_threshold + insert_scale_factor * reltuples * unfrozen_fraction
```

`max_threshold` and `unfrozen_fraction` exist from PG18; earlier versions use the plain formula on `reltuples`.

| Setting | Default |
|---|---|
| `autovacuum_vacuum_threshold` | 50 |
| `autovacuum_vacuum_scale_factor` | 0.2 |
| `autovacuum_vacuum_max_threshold` (PG18+) | 100,000,000 |
| `autovacuum_vacuum_insert_threshold` / `_scale_factor` | 1000 / 0.2 |
| `autovacuum_analyze_threshold` / `_scale_factor` | 50 / 0.1 |
| `autovacuum_max_workers` | 3 |
| `autovacuum_worker_slots` (PG18+) | Typically 16 (restart to change) |
| `autovacuum_naptime` | 1 min |
| `autovacuum_vacuum_cost_delay` | 2 ms |
| `vacuum_cost_limit` | 200 |
| `autovacuum_freeze_max_age` | 200 M |
| `autovacuum_max_parallel_workers` (PG19) | 0 (off) |

A vacuum pass: scan heap pages the visibility map does not mark clean → collect dead TIDs → vacuum indexes → mark heap slots free → possibly truncate empty tail pages.

## Practical Usage
Find tables that need attention:

```sql
select relname, n_live_tup, n_dead_tup,
       round(100.0 * n_dead_tup / nullif(n_live_tup + n_dead_tup, 0), 1) as dead_pct,
       last_autovacuum, autovacuum_count,
       pg_size_pretty(pg_total_relation_size(relid)) as size
from pg_stat_user_tables
order by n_dead_tup desc
limit 15;
```

Find what blocks cleanup:

```sql
select pid, state, now() - xact_start as xact_age,
       age(backend_xid) as xid_age, age(backend_xmin) as xmin_age, left(query, 80)
from pg_stat_activity
where backend_xid is not null or backend_xmin is not null
order by greatest(age(backend_xid), age(backend_xmin)) desc;

select slot_name, active, age(xmin), age(catalog_xmin),
       pg_size_pretty(pg_wal_lsn_diff(pg_current_wal_lsn(), restart_lsn)) as retained
from pg_replication_slots;

select gid, prepared from pg_prepared_xacts;
```

Check both columns: a session that wrote a row and then sits `idle in transaction` shows a `backend_xid` but a null `backend_xmin`, and still blocks cleanup.

Tune a hot table (queue, sessions, counters):

```sql
alter table public.jobs set (
  autovacuum_vacuum_scale_factor = 0.01,
  autovacuum_vacuum_threshold = 1000,
  autovacuum_analyze_scale_factor = 0.02,
  autovacuum_vacuum_cost_limit = 1000,
  fillfactor = 85
);
```

Watch a running vacuum:

```sql
select p.pid, c.relname, p.phase, p.heap_blks_scanned, p.heap_blks_total, p.index_vacuum_count
from pg_stat_progress_vacuum p join pg_class c on c.oid = p.relid;
```

Server baseline for a small self-managed VPS (measure, then adjust):

```ini
log_autovacuum_min_duration = 1s
autovacuum_work_mem = 256MB
autovacuum_vacuum_cost_limit = 1000
idle_in_transaction_session_timeout = 60s
```

Memory is per worker: 3 × 256 MB must fit the host.

## Patterns & Anti-patterns
| Pattern | When | Anti-pattern to avoid |
|---|---|---|
| Per-table scale factor | Tables over ~1 M rows with churn | Lowering the global scale factor blindly |
| `fillfactor` 80–90 | Frequently updated, unindexed columns (HOT updates) | Indexing columns such as `updated_at` without need |
| Drop/detach partitions | Time-based retention | Huge `DELETE` then waiting for vacuum |
| Raise cost limit | Vacuum cannot keep up | Disabling autovacuum "to reduce load" |
| `REPACK (CONCURRENTLY)`/`pg_repack` | Real, persistent bloat | `VACUUM FULL` or plain `REPACK` in business hours |

## Performance & Trade-offs
- **Throttling:** `cost_limit / cost_delay` caps I/O. The global limit is shared across active workers, so adding workers without raising it makes each slower. Tables with per-table `autovacuum_vacuum_cost_delay` / `_limit` are left out of that balancing.
- **Index count** dominates vacuum time on wide-indexed tables; remove unused indexes ([[PostgreSQL - Indexing]]).
- **Work memory:** PG17 replaced the dead-TID array with a compact store and lifted the 1 GB cap, so fewer repeated index passes. `index_vacuum_count > 1` means raise it.
- **Measuring bloat:** `pgstattuple_approx('public.jobs')` is far cheaper than a full `pgstattuple` scan.
- **HOT ratio:** compare `n_tup_hot_upd` to `n_tup_upd`.

## Tips & Reminders
> [!tip]
> - **In ZP's stack:** check n8n's `execution_entity` and any [[Supabase]] outbox or queue tables first; they churn most.
> - Alert on `age(datfrozenxid)` above 1 billion and on inactive replication slots.
> - Run `ANALYZE` after bulk loads; do not wait for autovacuum.
> - Autovacuum never analyzes partitioned parents: schedule `ANALYZE parent`.
> - On [[Supabase]], per-table settings work; server parameters are limited to what the platform exposes.

## Version Notes
| Version | Change |
|---|---|
| 13 | Insert-triggered autovacuum; parallel index phase for manual `VACUUM` |
| 14 | Wraparound failsafe (`vacuum_failsafe_age`) |
| 17 | New TID store, lower vacuum memory use |
| 18 | `autovacuum_vacuum_max_threshold`, `autovacuum_worker_slots` (max workers changeable with reload) |
| 19 | `REPACK [CONCURRENTLY]` (`VACUUM FULL` and `CLUSTER` kept for compatibility), parallel autovacuum of indexes, priority scoring; parallel vacuum workers now share one cost limit, so throttled parallel `VACUUM` may run slower |

## Critical Issues & Gotchas
> [!danger]
> - **XID wraparound:** if freezing falls ~2 billion transactions behind, Postgres refuses new XIDs (from 3 million before the limit). Do not kill an anti-wraparound vacuum repeatedly.
> - **Abandoned replication slot** retains WAL until the disk fills (unless `max_slot_wal_keep_size` caps it). A logical slot also holds back `catalog_xmin`, so catalog bloat grows.
> - **`idle in transaction`** sessions stop cleanup database-wide once they have written something or hold a `REPEATABLE READ` snapshot. After only reads in `READ COMMITTED` they do not, but they still hold table locks.
> - **`VACUUM FULL` / `REPACK`** build a full copy: plan free disk at least equal to the current table plus its indexes. `USING INDEX` may add a sort file up to the table size, and `CONCURRENTLY` also stores the changes made meanwhile.
> - **DDL cancels autovacuum** repeatedly on busy migration schedules (except anti-wraparound runs, which block DDL instead).

## Related
- [[PostgreSQL]]
- [[PostgreSQL - Transactions & MVCC]]
- [[PostgreSQL - Partitioning & Large Table Maintenance]]

## References
- https://www.postgresql.org/docs/19/runtime-config-vacuum.html
- https://www.postgresql.org/docs/19/routine-vacuuming.html
- https://www.postgresql.org/docs/19/sql-repack.html
- https://www.postgresql.org/docs/19/release-19.html
