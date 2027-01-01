---
title: PostgreSQL - Money, Timestamps & Time Zones
aliases: [numeric vs float, minor units, sen, timestamptz, Asia/Kuching, UTC storage, rounding, Temporal, date bucketing]
type: deep-dive
domain: databases
tags: [domain/databases, type/deep-dive, topic/postgresql, topic/data-modeling, lang/sql, lang/typescript]
status: draft
created: 2027-01-01
updated: 2027-01-01
version_checked: "PostgreSQL 19.0 / 18.7 (per parent note check, 2026-11) · Node.js 26 ships Temporal — 2027-01"
parent: "[[PostgreSQL]]"
related: ["[[PostgreSQL - Reporting Queries, Window Functions & Materialized Views]]", "[[PostgreSQL - Primary Keys, UUIDv7 & Sequences]]", "[[Supabase - PostgREST Data API, Embedding & Pagination]]", "[[Dart]]"]
---

# PostgreSQL - Money, Timestamps & Time Zones

> [!info] Deep dive of [[PostgreSQL]]

> [!abstract] TL;DR
> Store money as `bigint` minor units (or `numeric` for sub-sen precision) with a currency code, never as float.
> Store instants as `timestamptz`, calendar dates as `date`, and name the time zone every time you bucket or display.

## Concept
**Money types**:

| Type | Exact | Use |
|---|---|---|
| `bigint` minor units | Yes | Default for prices, payments, ledgers |
| `numeric(19,4)` | Yes | Unit prices, FX rates, tax before rounding |
| `money` | Fixed point, locale-dependent format, no currency | Avoid |
| `real` / `double precision` | No | Never for money |

**Time types**:

| Type | Meaning | Example |
|---|---|---|
| `timestamptz` | An instant. Stored as UTC, shown in session `TimeZone` | `paid_at` |
| `timestamp` | Wall-clock reading with no zone | Almost never; "09:00 local" rules |
| `date` | Calendar day | Invoice date, birthday, holiday |
| `time` + zone name | Recurring local time | Outlet opening hours |

`timestamptz` does **not** remember the original zone. If you need it, store an IANA name in its own column.

## How It Works
```mermaid
flowchart LR
  I["Input 2027-01-01T00:30+08:00"] --> S["Stored 2026-12-31 16:30 UTC"]
  S --> K["AT TIME ZONE 'Asia/Kuching' → 2027-01-01 00:30"]
  S --> U["UTC day → 2026-12-31"]
```
The same row belongs to different days, months and years depending on the zone. Malaysia is UTC+8 with no daylight saving, which hides bugs until a server or a client runs elsewhere.

`AT TIME ZONE` flips types:

| Input | Result |
|---|---|
| `timestamptz AT TIME ZONE 'Asia/Kuching'` | `timestamp` (local wall clock) |
| `timestamp AT TIME ZONE 'Asia/Kuching'` | `timestamptz` (interprets it as local) |

## Practical Usage
**Schema**:
```sql
create table payments (
  id           bigint generated always as identity primary key,
  amount_sen   bigint not null check (amount_sen >= 0),
  currency     char(3) not null default 'MYR' check (currency ~ '^[A-Z]{3}$'),
  paid_at      timestamptz not null default now(),
  business_date date not null
);
create index on payments (paid_at);
```

**Daily totals in local time, index-friendly**:
```sql
select (paid_at at time zone 'Asia/Kuching')::date as day, currency, sum(amount_sen)
from payments
where paid_at >= timestamp '2026-12-01' at time zone 'Asia/Kuching'
  and paid_at <  timestamp '2027-01-01' at time zone 'Asia/Kuching'
group by 1, 2
order by 1;
```

**Wrong way**:
```sql
where paid_at::date = '2027-01-01'   -- depends on session TimeZone, skips a plain index
where paid_at between '2026-12-01' and '2026-12-31'  -- drops almost all of 31 Dec
```

**Splitting an amount without losing a sen** (largest remainder):
```typescript
export function allocate(totalSen: number, weights: number[]): number[] {
  const sum = weights.reduce((a, b) => a + b, 0);
  if (!Number.isSafeInteger(totalSen) || totalSen < 0 || sum <= 0 || weights.some((w) => w < 0)) {
    throw new RangeError("invalid allocation");
  }
  const raw = weights.map((w) => (totalSen * w) / sum);
  const out = raw.map(Math.floor);
  let left = totalSen - out.reduce((a, b) => a + b, 0);
  raw
    .map((r, i) => [r - out[i], i] as const)
    .sort((a, b) => b[0] - a[0])
    .forEach(([, i]) => {
      if (left > 0) { out[i] += 1; left -= 1; }
    });
  return out;
}
```

**Formatting**:
```typescript
const amount = new Intl.NumberFormat("en-MY", { style: "currency", currency: "MYR" })
  .format(amountSen / 100); // display only
const when = new Intl.DateTimeFormat("en-MY", {
  dateStyle: "medium", timeStyle: "short", timeZone: "Asia/Kuching",
}).format(new Date(paidAt));
```

**Large values over the API**: JSON numbers lose integer precision above 2^53 − 1. Cast to text when a column can get that large:
```sql
select id::text, amount_sen::text from payments;
```

**[[Dart]]**: keep `int` sen, send and parse ISO-8601 with an offset, and call `.toUtc()` before comparing or serialising. `DateTime` only knows UTC and the device zone, so use the `timezone` package for a named zone.

## Patterns & Anti-patterns
| Pattern | When | Anti-pattern to avoid |
|---|---|---|
| Integer minor units + currency | All money | `float`, or an amount with no currency |
| One rounding point, documented | Tax and discounts | Rounding per step in different layers |
| Stored `business_date` | Outlets that close after midnight | Deriving the sales day in every report |
| IANA zone names | Multi-country tenants | Hard-coded `+08:00` for future events |
| Half-open ranges `>= start and < end` | Any period filter | `BETWEEN` on timestamps |

## Performance & Trade-offs
- `bigint` arithmetic and indexes are smaller and faster than `numeric`.
- `numeric` is exact but variable-width. Fine for rates and line calculations.
- Filtering on a converted expression cannot use a plain index. Filter with range bounds, or index the exact expression `((paid_at at time zone 'Asia/Kuching')::date)`.
- Currencies differ in minor units: JPY has 0, KWD has 3. Do not hard-code `/ 100` in a multi-currency product.

## Tips & Reminders
> [!tip]
> - Set server, container and CI to UTC. Run one test suite with `TZ=America/New_York` to expose implicit local time.
> - Suffix columns with the unit: `amount_sen`, `duration_ms`.
> - Malaysian cash totals round to the nearest 5 sen. Card and online payments keep exact sen. Store the rounding adjustment as its own line.

## Version Notes
- Node.js 26 exposes `Temporal` without a flag. Browser and older-runtime support varies, so check targets and polyfill where needed.
- PostgreSQL time zone rules come from the tzdata shipped with or configured for the server. Keep minor versions current.

## Critical Issues & Gotchas
> [!danger]
> - `new Date("2027-01-01")` is UTC midnight, while `new Date("2027-01-01T00:00")` is local midnight.
> - `0.1 + 0.2 !== 0.3`. Float totals drift and fail reconciliation.
> - `Math.round` rounds negative halves toward positive infinity, while `numeric` `round()` rounds them away from zero. Refunds can differ by 1 sen between app and database.
> - Future local events stored only as UTC move if a government changes its zone rules. Store local time plus zone name for schedules.

## Related
- [[PostgreSQL]]
- [[PostgreSQL - Reporting Queries, Window Functions & Materialized Views]] — local-time bucketing and gap filling
- [[PostgreSQL - Primary Keys, UUIDv7 & Sequences]] — gapless invoice numbers
- [[Supabase - PostgREST Data API, Embedding & Pagination]] — how values reach clients
- [[Dart]] — client-side types

## References
- https://www.postgresql.org/docs/current/datatype-datetime.html
- https://www.postgresql.org/docs/current/datatype-numeric.html
- https://www.postgresql.org/docs/current/functions-datetime.html
- https://nodejs.org/en/blog/release/v26.0.0
- https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Temporal
