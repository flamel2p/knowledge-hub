---
title: PostgreSQL - Time-Series Data with Partitioning & BRIN
aliases: [Postgres time-series, BRIN index, range partitioning by time, pg_partman, events table, IoT readings, rollups, downsampling, retention by partition, TimescaleDB alternative, append-only logs]
type: deep-dive
domain: databases
tags: [domain/databases, type/deep-dive, topic/postgresql, topic/time-series, topic/partitioning, lang/sql]
status: draft
created: 2026-12-17
updated: 2026-12-17
version_checked: "PostgreSQL 18.x / 19.0 (2026-11-19) · pg_partman 5.x · pg_cron · TimescaleDB 2.x (license-dependent on platforms) — 2026-12"
parent: "[[PostgreSQL]]"
related: ["[[PostgreSQL - Partitioning & Large Table Maintenance]]", "[[PostgreSQL - Indexing]]", "[[PostgreSQL - Reporting Queries, Window Functions & Materialized Views]]", "[[PostgreSQL - Audit Logging & Change History]]", "[[Supabase - Data Retention, PDPA & Account Deletion]]", "[[PostgreSQL - Version 19 New Features & Upgrade Planning]]"]
---

# PostgreSQL - Time-Series Data with Partitioning & BRIN

> [!info] Deep dive of [[PostgreSQL]]

> [!abstract] TL;DR
> Append-mostly, time-ordered data (events, webhook logs, IoT/sensor readings, GPS pings, message logs, metrics) grows fast and is queried by time range. Plain Postgres handles tens to hundreds of millions of rows with three tools:
> 1. **Range partitioning by time** (daily/monthly) to keep indexes small, make retention a `DROP TABLE`, and enable partition pruning.
> 2. **BRIN indexes** on the timestamp: tiny (KBs vs GBs for B-tree), and ideal when rows arrive in time order.
> 3. **Rollup tables** (hourly/daily aggregates) maintained incrementally, so dashboards never scan raw data.
>
> Automate partition creation (pg_partman or pg_cron), and set retention per data class (PDPA). Reach for TimescaleDB only if you need continuous aggregates/compression at scale and your platform licenses it.

## Concept
| Tool | Purpose | Notes |
|---|---|---|
| `partition by range (ts)` | Split by time | Partition key must be in PK/unique constraints |
| BRIN on `ts` | Block-range summaries | Great for append-only, poor for random inserts |
| B-tree on (device_id, ts) | Per-entity lookups | Per partition, smaller indexes |
| Partition pruning | Skip irrelevant partitions | Needs predicates on the partition key |
| `DROP`/`DETACH PARTITION` | Retention | Instant, no vacuum debt |
| Rollup tables | Pre-aggregated hourly/daily | Upsert from recent raw data |
| pg_partman | Automates partition creation/retention | Background worker or pg_cron |

**Index choice for time-series**:

| Query | Index |
|---|---|
| Range scans by time (last 24 h, month) | BRIN on `ts` (with partitioning) |
| Latest N per device/tenant | B-tree `(device_id, ts desc)` |
| Filter by tenant + time | B-tree `(tenant_id, ts)` or partition by tenant if few large tenants |
| Point lookups by ID | PK (includes `ts` for partitioned tables) |

## How It Works
```mermaid
flowchart LR
  ING["Ingest: webhooks / devices / app events"] --> P[("events (partitioned by month)")]
  P --> P1["events_2026_11 (BRIN ts, btree tenant,ts)"]
  P --> P2["events_2026_12 (current)"]
  CRON["pg_cron / pg_partman"] -->|"create next partitions, drop > 12 months"| P
  P2 -->|"every 5 min upsert"| R[("events_hourly rollup")]
  R --> DASH["Dashboards / reports"]
```

## Practical Usage
**Partitioned table with BRIN**:
```sql
create table public.events (
  id bigint generated always as identity,
  tenant_id uuid not null,
  ts timestamptz not null default now(),
  kind text not null,
  payload jsonb,
  primary key (id, ts)
) partition by range (ts);

create table public.events_2026_12 partition of public.events
  for values from ('2026-12-01') to ('2027-01-01');

create index on public.events using brin (ts) with (pages_per_range = 32);   -- propagates to partitions
create index on public.events (tenant_id, ts desc);
```
**Automate partitions with pg_cron** (no extension dependency):
```sql
create or replace function public.ensure_event_partitions() returns void language plpgsql as $$
declare m date := date_trunc('month', now())::date; i int;
begin
  for i in 0..2 loop
    execute format('create table if not exists public.events_%s partition of public.events for values from (%L) to (%L)',
                   to_char(m + (i || ' month')::interval, 'YYYY_MM'),
                   m + (i || ' month')::interval, m + ((i + 1) || ' month')::interval);
  end loop;
end $$;
select cron.schedule('event-partitions', '0 2 * * *', 'select public.ensure_event_partitions()');
```
**Retention by dropping old partitions**:
```sql
-- keep 12 months
do $$ declare r record; begin
  for r in select c.relname from pg_inherits i join pg_class c on c.oid = i.inhrelid
           where i.inhparent = 'public.events'::regclass
             and c.relname ~ '^events_\d{4}_\d{2}$'                        -- skip the default partition
             and c.relname < 'events_' || to_char(now() - interval '12 months', 'YYYY_MM') loop
    execute format('drop table public.%I', r.relname);              -- compare bare names, not regclass text
  end loop;
end $$;
```
**Hourly rollup, incrementally**:
```sql
create table public.events_hourly (
  tenant_id uuid, hour timestamptz, kind text, n int,
  primary key (tenant_id, hour, kind)
);
insert into public.events_hourly (tenant_id, hour, kind, n)
select tenant_id, date_trunc('hour', ts), kind, count(*)
from public.events
where ts >= date_trunc('hour', now()) - interval '2 hours'      -- recompute recent window only
group by 1, 2, 3
on conflict (tenant_id, hour, kind) do update set n = excluded.n;
```
**Verify pruning and BRIN use**:
```sql
explain (analyze, buffers)
select count(*) from public.events where ts >= now() - interval '1 day' and tenant_id = $1;
-- expect: only current partition(s) scanned; Bitmap Index Scan on BRIN or btree
```
**Wrong way**:
```text
❌ One unpartitioned 300M-row table with a B-tree on ts → huge indexes, slow vacuum, painful deletes
❌ DELETE FROM events WHERE ts < now() - '1 year'        → bloat, long locks, WAL spike
❌ BRIN on a column with random order (e.g. uuid)        → useless index
❌ Forgetting to create next month's partition            → inserts fail at midnight on the 1st
```

## Patterns & Anti-patterns
| Pattern | When | Anti-pattern to avoid |
|---|---|---|
| Monthly partitions (daily if > ~50M rows/month) | Event/log tables | Thousands of tiny partitions |
| BRIN on ts + B-tree on (entity, ts) | Mixed queries | B-tree on every column |
| Rollups for dashboards | Reporting | Dashboards scanning raw events |
| Retention via `DROP PARTITION` | PDPA/storage | Mass deletes |
| Default partition as safety net + alert | Ingestion | Silent insert failures |
| Store bulky payloads compactly (jsonb with needed fields) | Webhook logs | Whole raw payloads forever |

## Performance & Trade-offs
- **BRIN** is tiny and cheap to maintain, but less precise. It works best with naturally ordered inserts. Out-of-order backfills degrade it (re-summarize with `brin_summarize_new_values`).
- **Partition count**: planning overhead grows with partitions. Hundreds are fine, thousands hurt. Prefer monthly unless volume demands daily ([[PostgreSQL - Partitioning & Large Table Maintenance]]).
- **TimescaleDB** adds hypertables, compression and continuous aggregates. Strong for heavy IoT/metrics, but licensing (TSL features) and managed-platform availability vary (e.g. availability on Supabase/Postgres versions).
- **Write throughput**: batched inserts/`COPY` ingest far faster than row-by-row inserts ([[PostgreSQL - Bulk Imports, COPY & Legacy Data Migration]]).

## Tips & Reminders
> [!tip] In ZP's stack
> - **Common candidates**: WhatsApp message logs, webhook event logs, n8n/AI usage ledgers, GPS pings for delivery riders, IoT readings for agri/aquaculture clients in Sarawak. Partition before the table hits tens of millions of rows.
> - **Supabase**: partitioning works (Postgres native). pg_cron is available for automation. Keep partitions in the `public` schema with RLS policies applied to the parent ([[Supabase - Data Retention, PDPA & Account Deletion]]).
> - **Dashboards** read rollups only ([[PostgreSQL - Reporting Queries, Window Functions & Materialized Views]]).

- Include the partition key (`ts`) in primary keys and unique constraints.
- Alert when the default partition receives rows (missing partition).
- Document retention per table (e.g. webhook logs 30 days, usage ledger 24 months).
- Test partition creation/retention jobs in staging before relying on them.

## Version Notes
| Version | Change relevant here |
|---|---|
| 10 | Declarative partitioning |
| 11 | Default partitions, partition-wise joins/aggregates, indexes on parent |
| 13–14 | Logical replication of partitioned tables, `DETACH PARTITION CONCURRENTLY` (14) |
| 17–18 | Planner and vacuum improvements for large tables |
| 19 (2026-11) | `REPACK (CONCURRENTLY)` helps rewrite bloated partitions online ([[PostgreSQL - Version 19 New Features & Upgrade Planning]]) |

> [!warning] Unverified — check before relying on this
> pg_partman 5.x API details, TimescaleDB availability on Supabase for current Postgres versions, and BRIN `pages_per_range` tuning guidance weren't verified this run. Benchmark on your own data.

## Critical Issues & Gotchas
> [!danger] Missing future partitions break ingestion
> If the next period's partition doesn't exist (and there's no default partition), inserts fail at the period boundary, often midnight on the 1st. Webhooks, IoT data and message logs are lost. Automate creation several periods ahead, monitor that partitions exist, and keep a default partition with an alert as a safety net.

> [!danger] Retention that doesn't actually delete personal data
> Logs and events often contain phone numbers, messages and locations. Without enforced retention (dropping partitions), personal data accumulates indefinitely, which raises PDPA exposure and breach impact. Define retention per table, automate partition drops, and include backups in the retention story ([[PostgreSQL - Audit Logging & Change History]]).

- **Unique constraints across partitions** must include the partition key. Global uniqueness on `id` alone isn't enforceable.
- **Foreign keys referencing partitioned tables** are supported in modern versions, but add overhead. Avoid where not needed.
- **Queries without time predicates** scan all partitions. Always filter by time.
- **Timezone boundaries**: partition by UTC ranges, and report in `Asia/Kuala_Lumpur` with conversion.

## Related
- [[PostgreSQL]]
- [[PostgreSQL - Partitioning & Large Table Maintenance]] — partitioning fundamentals
- [[PostgreSQL - Indexing]] — BRIN vs B-tree
- [[PostgreSQL - Reporting Queries, Window Functions & Materialized Views]] — rollups and dashboards
- [[PostgreSQL - Audit Logging & Change History]] — partitioned audit logs
- [[Supabase - Data Retention, PDPA & Account Deletion]] — retention policies

## References
- https://www.postgresql.org/docs/current/ddl-partitioning.html
- https://www.postgresql.org/docs/current/brin.html
- https://github.com/pgpartman/pg_partman
- https://supabase.com/docs/guides/database/partitions
- https://docs.timescale.com/
