---
title: PostgreSQL - Vacuum, Bloat & Autovacuum Tuning
aliases: [Autovacuum tuning, Postgres bloat, VACUUM, pg_repack, pgstattuple, XID freezing, vacuum_failsafe_age, autovacuum_vacuum_max_threshold, REPACK CONCURRENTLY]
type: deep-dive
domain: databases
tags: [domain/databases, type/deep-dive, topic/postgresql, topic/vacuum, topic/performance]
status: draft
created: 2026-12-28
updated: 2026-12-28
version_checked: "19.0 (2026-11-19) · 18.7 (2026-11-12) — 2026-12"
parent: "[[PostgreSQL]]"
related: ["[[PostgreSQL - Transactions & MVCC]]", "[[PostgreSQL - Partitioning & Large Table Maintenance]]", "[[PostgreSQL - Version 19 New Features & Upgrade Planning]]", "[[Supabase - Performance Tuning & Advisors]]", "[[PostgreSQL - Logical Replication & Change Data Capture]]"]
---

# PostgreSQL - Vacuum, Bloat & Autovacuum Tuning

> [!info] Deep dive of [[PostgreSQL]]

> [!abstract] TL;DR
> The defaults (20% dead rows to trigger a vacuum, a 200-unit cost budget shared by 3 workers) suit a 2010 laptop, not a 50 M-row hot table. Tune **per table** first, then raise the global cost limit. Watch **`n_dead_tup`, `age(relfrozenxid)` and the xmin horizon**. Most "vacuum doesn't work" cases are really a long transaction, an abandoned slot or a replica with `hot_standby_feedback` holding the horizon back. To reclaim bloat online, use `pg_repack`, or `REPACK (CONCURRENTLY)` on 19. Never run `VACUUM FULL` on a live table.

## Concept
MVCC basics (xmin/xmax, snapshots, why dead tuples exist) are in [[PostgreSQL - Transactions & MVCC]]. This note covers the operational side.

- **What a plain `VACUUM` does**: it removes dead tuples older than the **xmin horizon**, frees their line pointers for reuse, updates the **free space map (FSM)** and **visibility map (VM)**, and freezes old xids. It **doesn't shrink the file**, except to truncate empty pages at the end. It takes `SHARE UPDATE EXCLUSIVE`, so DML continues.
- **Visibility map**: 2 bits per heap page. `all-visible` lets index-only scans skip the heap and lets vacuum skip the page. `all-frozen` lets aggressive (anti-wraparound) vacuums skip it. In 18, `pg_class.relallfrozen` tracks the frozen page count.
- **Bloat** is space the table or index holds but doesn't use. Some free space is healthy, because UPDATEs reuse it via the FSM and HOT. Bloat becomes a problem when it is persistent and keeps growing, e.g. a 40 GB table holding 6 GB of live data. Indexes bloat separately: B-tree pages only merge when they are completely empty.
- **Freezing**: xids are 32-bit, so there are about 2.1 B usable ages. Vacuum rewrites old `xmin`s as frozen. MultiXacts (shared row locks) need freezing too, on their own counter.

| Vacuum type | Trigger | Skips all-visible pages? | Cancellable by DDL? |
|---|---|---|---|
| Normal autovacuum | dead or inserted tuples over threshold | Yes (18: eagerly freezes some) | Yes, auto-cancels on lock conflict |
| Aggressive | `age(relfrozenxid) > vacuum_freeze_table_age` (150 M) | Skips only all-frozen | Yes |
| Anti-wraparound autovacuum | `age > autovacuum_freeze_max_age` (200 M) | Skips only all-frozen | **No**: it blocks your DDL instead |
| Failsafe | `age > vacuum_failsafe_age` (1.6 B) | — | Drops cost delay and skips index vacuuming to finish fast |

## How It Works

```mermaid
flowchart TD
  L[Launcher wakes every autovacuum_naptime=1min per DB] --> S{Per table: stats from pg_stat_*}
  S -->|age relfrozenxid > 200M| W[Anti-wraparound vacuum]
  S -->|"n_dead_tup > min(max_threshold, 50 + 0.2 × reltuples)"| V[Vacuum]
  S -->|"n_ins_since_vacuum > 1000 + 0.2 × unfrozen share"| V
  S -->|"n_mod_since_analyze > 50 + 0.1 × reltuples"| A[Analyze]
  W & V & A --> Q["Queue → up to autovacuum_max_workers=3 (19: priority scoring)"]
  Q --> P[Heap scan → index vacuum → heap vacuum → truncate → FSM/VM update]
```

**Trigger formulas** (global GUC defaults, overridable per table):

| Action | Formula | Defaults |
|---|---|---|
| Vacuum (dead) | `min(autovacuum_vacuum_max_threshold, autovacuum_vacuum_threshold + scale_factor × reltuples)` | 50 + 0.2, cap **100 M** (cap added in 18) |
| Vacuum (insert, 13+) | `autovacuum_vacuum_insert_threshold + insert_scale_factor × reltuples` (18: × **unfrozen** pages share) | 1000 + 0.2 |
| Analyze | `autovacuum_analyze_threshold + analyze_scale_factor × reltuples` | 50 + 0.1 |
| Anti-wraparound | `age(relfrozenxid) > autovacuum_freeze_max_age` | 200 M (MultiXact: 400 M) |

**Cost-based throttling**: each page costs `vacuum_cost_page_hit=1`, `page_miss=2` (since 14) or `page_dirty=20`. After spending `autovacuum_vacuum_cost_limit` units (-1 means use `vacuum_cost_limit=200`), a worker sleeps `autovacuum_vacuum_cost_delay=2ms`. The limit is **shared and balanced across all running workers**, so adding workers without raising the limit doesn't speed anything up. Rough ceiling at the defaults: ~100 k units/s, which works out to ~5 k dirtied pages/s (~39 MB/s) or ~50 k read pages/s.

**Phases** (in `pg_stat_progress_vacuum.phase`): scanning heap → vacuuming indexes → vacuuming heap → cleaning up indexes → truncating heap → final cleanup. Dead TIDs are kept in `autovacuum_work_mem` (-1 means `maintenance_work_mem`, default 64 MB). Before 17 this was capped at 1 GB, about 179 M TIDs. When it filled, vacuum did **another full pass over every index**. In 17 the TidStore radix tree removes the cap and uses up to ~20× less memory.

**Horizon blockers**: the oldest of these sets how far cleanup can go: `backend_xmin` of any session (including `idle in transaction`), replication slot `xmin`/`catalog_xmin`, `pg_prepared_xacts`, and standbys with `hot_standby_feedback=on`.

## Practical Usage

### 1. Find what is holding back the horizon (run this first)
```sql
SELECT 'backend' AS src, pid::text AS id, state, age(backend_xmin) AS xmin_age, now() - xact_start AS xact_age
FROM pg_stat_activity WHERE backend_xmin IS NOT NULL
UNION ALL SELECT 'slot', slot_name, active::text, greatest(age(xmin), age(catalog_xmin)), NULL FROM pg_replication_slots
UNION ALL SELECT 'prepared', gid, NULL, age(transaction), now() - prepared FROM pg_prepared_xacts
UNION ALL SELECT 'standby', application_name, state, age(backend_xmin), NULL FROM pg_stat_replication WHERE backend_xmin IS NOT NULL
ORDER BY xmin_age DESC NULLS LAST LIMIT 10;
```

### 2. Which tables are due, overdue or never vacuumed
```sql
SELECT s.relname, s.n_live_tup, s.n_dead_tup,
       round(50 + 0.2 * c.reltuples) AS default_trigger,
       s.n_ins_since_vacuum, s.last_autovacuum, s.autovacuum_count,
       age(c.relfrozenxid) AS xid_age,
       pg_size_pretty(pg_total_relation_size(c.oid)) AS size,
       c.reloptions
FROM pg_stat_user_tables s JOIN pg_class c ON c.oid = s.relid
ORDER BY s.n_dead_tup DESC LIMIT 20;
```

### 3. Per-table tuning (the idiomatic fix)
```sql
-- Hot 50M-row table: vacuum at ~0.5% churn (≈250k dead) instead of 20% (10M dead)
ALTER TABLE messages SET (
  autovacuum_vacuum_scale_factor = 0.005,
  autovacuum_vacuum_threshold    = 10000,
  autovacuum_analyze_scale_factor = 0.01,
  autovacuum_vacuum_cost_limit   = 2000,   -- this table gets its own budget, excluded from balancing
  fillfactor = 85                          -- room for HOT updates (applies to new pages; rewrite to apply fully)
);
-- Append-only event/audit log: freeze early so a later anti-wraparound pass is cheap
ALTER TABLE events SET (autovacuum_vacuum_insert_scale_factor = 0.01, autovacuum_freeze_min_age = 0);
-- Queue table with constant insert/delete churn: tiny fixed threshold
ALTER TABLE jobs SET (autovacuum_vacuum_scale_factor = 0, autovacuum_vacuum_threshold = 5000);
```

### 4. Global baseline for a 4–8 vCPU NVMe box
```ini
autovacuum_max_workers = 5              # 18: reloadable up to autovacuum_worker_slots (default 16)
autovacuum_vacuum_cost_limit = 2000     # 10× default, shared across workers
autovacuum_vacuum_cost_delay = 2ms
autovacuum_work_mem = 1GB               # 17+: rarely fills; pre-17 hard cap 1GB
autovacuum_vacuum_scale_factor = 0.05
autovacuum_vacuum_insert_scale_factor = 0.05
log_autovacuum_min_duration = 10s       # 19: analyze logging moved to log_autoanalyze_min_duration
track_cost_delay_timing = on            # 18: shows time spent sleeping in progress view + logs
idle_in_transaction_session_timeout = 60s
```

### 5. Measure bloat
```sql
CREATE EXTENSION IF NOT EXISTS pgstattuple;
SELECT * FROM pgstattuple_approx('public.messages');   -- uses VM to skip all-visible pages; cheap-ish
SELECT tuple_percent, dead_tuple_percent, free_percent FROM pgstattuple('public.messages');  -- full scan, exact
SELECT avg_leaf_density, leaf_fragmentation FROM pgstatindex('messages_tenant_created_idx'); -- <50% density ⇒ REINDEX
```
Catalog-based estimate queries (ioguix `pgsql-bloat-estimation`) cost nothing to run, but they are only accurate to about ±20% and wrong for wide or TOASTed rows. Use them to triage, then confirm with `pgstattuple`.

### 6. Reclaim space
```sql
-- ❌ Takes ACCESS EXCLUSIVE for the whole rewrite: reads and writes blocked for minutes to hours
VACUUM FULL messages;
-- ✅ Indexes only, online (12+)
REINDEX INDEX CONCURRENTLY messages_tenant_created_idx;
-- ✅ PG19: online table rewrite (also replaces CLUSTER with USING INDEX)
REPACK (CONCURRENTLY) public.messages;
```
```bash
# ✅ ≤18: pg_repack extension (needs a PK or a unique NOT NULL index; ~2× table size free disk)
pg_repack -h db -U postgres -d app -t public.messages --no-order -j 4 --wait-timeout=30
```

### 7. Watch a running vacuum
```sql
SELECT p.pid, p.relid::regclass, p.phase, p.heap_blks_scanned * 100 / nullif(p.heap_blks_total, 0) AS pct,
       p.index_vacuum_count, p.dead_tuple_bytes, p.indexes_processed, p.indexes_total
FROM pg_stat_progress_vacuum p;   -- 18: + delay_time; 19: + started_by, mode
```

## Patterns & Anti-patterns
| Pattern | When | Anti-pattern to avoid |
|---|---|---|
| Per-table `scale_factor` 0.005–0.02 + fixed threshold | Tables > ~5 M rows or with heavy churn | Dropping the global `scale_factor` to 0.01 (small tables get vacuumed constantly) |
| Raise `cost_limit` together with workers | Autovacuum is always running but falls behind | `autovacuum_max_workers = 10` with `cost_limit = 200` (each worker crawls) |
| `idle_in_transaction_session_timeout` + `statement_timeout` per role | All app/ORM roles | Vacuum tuning while a 6-hour BI transaction holds the horizon |
| Partition + `DROP`/`DETACH` for retention | Time-series, logs, n8n executions | Nightly `DELETE … WHERE created_at < now() - '90d'` of millions of rows |
| `max_slot_wal_keep_size` + slot lag alerts | Any logical slot (CDC, Supabase Realtime, Debezium) | Inactive slot holding `catalog_xmin` for weeks |
| Manual `VACUUM (FREEZE, VERBOSE)` off-peak on huge append-only tables | Before they hit 200 M age | Letting anti-wraparound start at peak on a 500 GB table |
| `pg_repack` / `REPACK (CONCURRENTLY)` | One-off bloat cleanup | `VACUUM FULL` in business hours; scheduled weekly repacks that hide a tuning problem |
| `autovacuum_enabled = false` only on short-lived staging tables | Bulk-load staging that gets dropped | Disabling autovacuum on a real table (wraparound vacuum still runs, but late and forced) |

## Performance & Trade-offs
- **Faster autovacuum means more I/O and WAL.** Dirtied pages create WAL and full-page images after checkpoints. On a Hostinger KVM with shared NVMe, raising the limit to 2000 can produce 300–400 MB/s write bursts. Raise it in steps and watch `iowait` and replica lag.
- **Index count multiplies the cost.** Every index on the table is scanned in each index pass. Five indexes on a hot table are about 5× the vacuum I/O. Drop unused indexes (`idx_scan = 0` in `pg_stat_user_indexes`).
- **HOT updates avoid both index bloat and index vacuum work.** They need free space on the same page (`fillfactor`) and no change to indexed columns. Check `n_tup_hot_upd / n_tup_upd`. Below ~0.5 on an update-heavy table means a fillfactor or indexing problem.
- **Truncation** at the end of a vacuum takes `ACCESS EXCLUSIVE` briefly and replays on standbys, where it can cancel queries. Set `vacuum_truncate = off` (global GUC in 18, a per-table option before that) on queue tables that grow and shrink.
- **`VACUUM (PARALLEL n)`** only parallelises index vacuuming (13+). In 19 autovacuum can do the same (`autovacuum_max_parallel_workers` + per-table `autovacuum_parallel_workers`). Parallel workers now **share** the cost limit, so a manual parallel VACUUM can run slower on 19 than on 18.
- **Rewrite options compared**:

| Tool | Lock | Extra disk | Notes |
|---|---|---|---|
| `VACUUM FULL` / `CLUSTER` | ACCESS EXCLUSIVE throughout | ~1× table + indexes | Offline only. 19 keeps it as an alias of `REPACK` |
| `pg_repack` | ACCESS EXCLUSIVE briefly at start and swap | ~2× | Trigger-based change capture. Needs a PK or unique NOT NULL index. Breaks on concurrent DDL |
| `REPACK (CONCURRENTLY)` (19) | Brief locks | ~2× + WAL | Built in. Uses logical-decoding slots (`max_repack_replication_slots`). Has a caveat with old snapshots |
| `REINDEX CONCURRENTLY` | SHARE UPDATE EXCLUSIVE | ~1× index | Index bloat only. Leaves an `INVALID` index on failure |

## Tips & Reminders
> [!tip] Alert thresholds
> - `max(age(datfrozenxid)) > 500 M` gives a warning, and `> 1 B` pages someone. Also check `mxid_age(datminmxid)`.
> - Oldest `backend_xmin` age over 30 min, or any inactive replication slot.
> - Tables with `n_dead_tup > 10 × autovacuum trigger`, or `last_autovacuum` NULL or older than 7 days on a write-heavy table.
> - `autovacuum: found … removable, … dead but not yet removable` lines in the log. A non-zero "not yet removable" count means a horizon blocker.

> [!tip] In ZP's stack
> - **[[Supabase]]**: there is no `ALTER SYSTEM`, but the table owner (`postgres`) **can** set per-table autovacuum options in a migration. Triage with `supabase inspect db bloat`, `vacuum-stats`, `long-running-queries` and `replication-slots`. `pg_repack` is available as an extension and runs from your machine with `-k` (no superuser check). Advisor context is in [[Supabase - Performance Tuning & Advisors]]. An unused Realtime or ETL slot will hold the horizon back.
> - **[[n8n]] on Postgres**: `execution_entity`/`execution_data` churn hard. Set `EXECUTIONS_DATA_PRUNE=true`, give `execution_data` a scale factor of 0.01, and repack once after you enable pruning.
> - **Self-hosted on [[Coolify]]/Docker**: autovacuum needs headroom on the volume. A repack needs about 2× the table size free, so check `df -h` first ([[Linux Essentials - Disk, Inodes & Log Rotation Troubleshooting]]).

## Version Notes
| Version | Change |
|---|---|
| 12 | Default `autovacuum_vacuum_cost_delay` 20 ms → **2 ms**. `REINDEX CONCURRENTLY`. `vacuum_truncate`/`vacuum_index_cleanup` table options |
| 13 | Insert-triggered autovacuum (`autovacuum_vacuum_insert_*`). `VACUUM (PARALLEL)` |
| 14 | `vacuum_failsafe_age` (1.6 B). `page_miss` cost 10 → 2. Index vacuuming bypassed when there are few dead tuples. `PROCESS_TOAST` |
| 16 | `BUFFER_USAGE_LIMIT` / `vacuum_buffer_usage_limit`. `PROCESS_MAIN`. `SKIP_DATABASE_STATS` |
| 17 | TidStore dead-TID storage: no 1 GB cap, ~20× less memory, fewer index passes. Progress columns renamed (`dead_tuple_bytes`, `num_dead_item_ids`, `indexes_total`) |
| 18 | `autovacuum_vacuum_max_threshold` (100 M cap). `autovacuum_worker_slots` (change `max_workers` with a reload). **Eager freezing** (`vacuum_max_eager_freeze_failure_rate`). Insert trigger based on unfrozen pages. `vacuum_truncate` GUC. `track_cost_delay_timing`. `total_(auto)vacuum_time` columns. AIO speeds vacuum reads. `VACUUM ONLY` for partitioned parents. VACUUM/ANALYZE now recurse into inheritance children |
| 19 (2026-11-19) | `REPACK [CONCURRENTLY]` + `pg_stat_progress_repack`. Parallel autovacuum. Priority scoring (`autovacuum_*_score_weight`, `pg_stat_autovacuum_scores`). Shared cost limit for parallel workers. Wraparound warnings at 100 M remaining (was 40 M). Seq scans can set all-visible. 64-bit MultiXact members. `log_autoanalyze_min_duration`. `vacuumdb --dry-run` |

> [!warning] Unverified — check before relying on this
> The defaults for 19's `autovacuum_max_parallel_workers` and score weights, and whether `REPACK (CONCURRENTLY)` requires `wal_level = logical`, weren't verified. Check `runtime-config-vacuum.html` and the `REPACK` reference page in the 19 docs before relying on them. Supabase's Postgres major version and the CLI `inspect` subcommand names change over time, so confirm with `supabase inspect db --help`.

## Critical Issues & Gotchas
> [!danger] Wraparound shutdown
> At about 3 M xids remaining (≈2.1 B age), Postgres refuses new xids and every write fails. The fix is a plain `VACUUM` of the oldest tables as superuser in normal multi-user mode. Current docs advise against single-user mode, and against `VACUUM FULL`, which doesn't help. Remove the blocker first: kill old sessions, drop dead slots, `ROLLBACK PREPARED`. Sentry (2015) and Mailchimp/Mandrill (2019) were down for hours. 19 warns earlier (at 100 M remaining), but only if someone reads the logs.

> [!danger] Anti-wraparound vacuum blocks DDL and won't yield
> A `(to prevent wraparound)` autovacuum doesn't cancel itself when a lock conflicts. A migration's `ALTER TABLE` then queues behind it, and every query queues behind the `ALTER`. Always set `lock_timeout`, check `pg_stat_progress_vacuum` before deploying, and freeze big tables proactively.

> [!danger] Abandoned replication slots
> An inactive logical slot pins `catalog_xmin`, so catalog bloat grows and WAL fills the disk. This is the most common self-hosted cause of "vacuum runs but nothing is removed" ([[PostgreSQL - Logical Replication & Change Data Capture]]). Set `max_slot_wal_keep_size` and `idle_replication_slot_timeout` (18), and alert on `active = false`.

> [!warning] Gotchas
> - `n_dead_tup`/`n_live_tup` are **estimates** that reset after a crash, failover or `pg_stat_reset()`. Before 18, `pg_upgrade` also dropped planner stats. A stats reset can delay autovacuum by days.
> - Autovacuum **never ANALYZEs partitioned parents**, only their leaf partitions. Run `ANALYZE parent` (or `VACUUM ONLY`/`ANALYZE ONLY` in 18) yourself ([[PostgreSQL - Partitioning & Large Table Maintenance]]).
> - `hot_standby_feedback=on` on a replica that runs 2-hour reports gives the primary 2 hours of unremovable dead tuples.
> - `REPACK (CONCURRENTLY)` reportedly can show an empty table to a transaction holding a very old snapshot ([[PostgreSQL - Version 19 New Features & Upgrade Planning]]). Don't run it alongside long reports.
> - `pg_repack` interrupted with `kill -9` leaves triggers and `repack.*` objects behind. Clean them up with `DROP EXTENSION pg_repack CASCADE; CREATE EXTENSION pg_repack;`.

## Related
- [[PostgreSQL]]
- [[PostgreSQL - Transactions & MVCC]] — snapshots, dead tuples and isolation (the theory behind this note)
- [[PostgreSQL - Partitioning & Large Table Maintenance]] — retention by partition drop, batched deletes
- [[PostgreSQL - Version 19 New Features & Upgrade Planning]] — REPACK, parallel autovacuum
- [[PostgreSQL - Logical Replication & Change Data Capture]] — slot retention risk
- [[PostgreSQL - Indexing]] — HOT updates, index bloat, unused indexes
- [[Supabase - Performance Tuning & Advisors]]

## References
- Routine vacuuming: https://www.postgresql.org/docs/current/routine-vacuuming.html
- Autovacuum / vacuum GUCs: https://www.postgresql.org/docs/current/runtime-config-vacuum.html
- PostgreSQL 18 release notes: https://www.postgresql.org/docs/18/release-18.html
- PostgreSQL 19 release notes: https://www.postgresql.org/docs/19/release-19.html
- pgstattuple: https://www.postgresql.org/docs/current/pgstattuple.html
- pg_repack: https://reorg.github.io/pg_repack/
- Bloat estimation queries: https://github.com/ioguix/pgsql-bloat-estimation
- Supabase CLI inspect: https://supabase.com/docs/reference/cli/supabase-inspect-db
