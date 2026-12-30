---
title: "Supabase - PostgREST Data API, Embedding & Pagination"
aliases: [PostgREST, Supabase Data API, resource embedding, keyset pagination]
type: deep-dive
domain: backend
tags: [domain/backend, type/deep-dive, topic/supabase, topic/postgrest, topic/pagination]
status: draft
created: 2026-12-29
updated: 2026-12-30
version_checked: "PostgREST 18.0 upstream (2026-12-25) · Supabase hosted announced on v14.x (check your project) · self-hosted compose ships v14.18 · checked 2026-12-30"
parent: "[[Supabase]]"
related: ["[[Supabase - Row Level Security]]", "[[Supabase - Performance Tuning & Advisors]]", "[[PostgreSQL - Indexing]]"]
---

# Supabase - PostgREST Data API, Embedding & Pagination

> [!info] Deep dive of [[Supabase]]

> [!abstract] TL;DR
> PostgREST turns each request into one SQL statement run as `anon`/`authenticated`, so grants and RLS are the API's security model. Embed with foreign keys, paginate by keyset, and never assume a query returned every row.

## Concept
- `supabase-js` is a query builder over `/rest/v1/<table|view>` and `/rest/v1/rpc/<function>`.
- The schema is the API: tables, views, functions and foreign keys in exposed schemas.
- Two independent permission layers:

| Layer | Controls | Failure looks like |
|---|---|---|
| `GRANT` | Whether the role can touch the object | `42501 permission denied` |
| RLS policy | Which rows the role sees or writes | Empty result, or `42501` on insert |

## How It Works
1. Gateway checks the API key; PostgREST verifies the user JWT.
2. In a transaction it sets the role and `request.jwt.claims`.
3. It compiles the URL into a single SQL statement using a cached schema (embeds become lateral joins with JSON aggregation).
4. Postgres applies grants, RLS and `statement_timeout`.

After DDL that PostgREST has not noticed, reload its cache:

```sql
notify pgrst, 'reload schema';
```

## Practical Usage
New `public` tables need explicit grants (default on new projects from 2026-05-30, announced for all existing projects on 2026-10-30; existing tables keep theirs):

```sql
create table public.orders (
  id uuid primary key default gen_random_uuid(),
  customer_id uuid not null references public.customers(id),
  total_sen int not null,
  created_at timestamptz not null default now()
);
alter table public.orders enable row level security;
-- add RLS policies here: with none, authenticated sees and writes no rows
grant select, insert, update on public.orders to authenticated;
grant select, insert, update, delete on public.orders to service_role;
create index on public.orders (created_at desc, id desc);
create index on public.orders (customer_id);
```

Embedding follows foreign keys:

```ts
const { data, error } = await supabase
  .from('orders')
  .select('id, total_sen, customer:customers!inner(name), order_items(qty, sku)')
  .eq('customer.name', 'Aina') // filter by the embed alias
  .order('created_at', { ascending: false })
  .limit(20);
```

| Syntax | Effect |
|---|---|
| `customers(name)` | Left join; parent kept even without a match |
| `customers!inner(name)` | Inner join; filters on the embed also filter parents |
| `profiles!orders_created_by_fkey(name)` | Disambiguates two FKs to one table (otherwise `PGRST201`) |
| `...customers(name)` | Spread: flattens to-one columns into the parent |
| `order_items(count)` | Legacy count, works by default (may be deprecated); `count()` and other aggregates need `db-aggregates-enabled` |

**Offset pagination** (small, admin-style lists):

```ts
const { data, count } = await supabase
  .from('orders')
  .select('id, total_sen', { count: 'exact' }) // the only mode enabled by default on v18
  .order('id')
  .range(0, 49);
```

**Keyset pagination** (feeds, large tables, mobile infinite scroll):

```ts
let q = supabase.from('orders')
  .select('id, created_at, total_sen')
  .order('created_at', { ascending: false })
  .order('id', { ascending: false })
  .limit(50);
if (cursor) {
  q = q.or(`created_at.lt.${cursor.createdAt},and(created_at.eq.${cursor.createdAt},id.lt.${cursor.id})`);
}
```

Only interpolate cursor values you have validated (ISO timestamp, UUID): `.or()` takes raw filter syntax. Pass `created_at` back as the returned string; a JS `Date` round trip drops microseconds and can skip rows. For a true row comparison with an index range scan, move it into an RPC:

```sql
create function public.orders_page(p_at timestamptz, p_id uuid, p_limit int default 50)
returns setof public.orders language plpgsql stable security invoker set search_path = '' as $$
begin
  if p_at is null then  -- first page
    return query select * from public.orders o
      order by o.created_at desc, o.id desc limit least(p_limit, 100);
  else
    return query select * from public.orders o
      where (o.created_at, o.id) < (p_at, p_id)
      order by o.created_at desc, o.id desc limit least(p_limit, 100);
  end if;
end $$;
```

Keep the two branches: a single `p_at is null or (...)` predicate becomes a filter under a generic plan, so cost grows with page depth. Confirm the cursor branch shows `Index Cond` (`auto_explain` with `log_nested_statements`).

## Patterns & Anti-patterns
| Pattern | When | Anti-pattern to avoid |
|---|---|---|
| Name columns in `select` | Always | `select('*')` shipping PII and large JSON |
| `!inner` for filtering by relation | "Orders of customer X" | Filtering an embed and expecting parents to disappear |
| Keyset with unique tiebreaker | Infinite scroll, exports | `order('created_at')` alone (duplicates/skips) |
| RPC for multi-step writes | Atomicity needed | Several client calls with no transaction |
| Views with `security_invoker = true` | Reporting shapes | Default views that bypass the caller's RLS |

## Performance & Trade-offs
| Count mode | Cost | Use |
|---|---|---|
| `exact` | Full count under RLS | Small filtered sets |
| `planned` | Planner estimate, cheap | Rough totals |
| `estimated` | Exact up to `db-max-rows`, then planned | Admin tables |

From PostgREST 18, `planned` and `estimated` return HTTP 400 (`PGRST130`) unless `db-count-allowed` lists them, for example `PGRST_DB_COUNT_ALLOWED="exact, planned, estimated"`. They work by default on v14.

- **Max rows:** Supabase caps responses at 1000 rows by default (`db-max-rows`; upstream PostgREST has no cap). A larger `.limit()` is silently truncated.
- **Offset** cost grows linearly: page 2,000 of 50 reads and discards ~100k rows.
- **Embeds:** index every FK used; RLS policies run on each embedded table too. Wrap `(select auth.uid())` in policies.
- **Debugging:** `.explain()` needs `db-plan-enabled`; keep it off in production and use `EXPLAIN` in SQL with the role set.

## Tips & Reminders
> [!tip]
> - **In ZP's stack:** check the project's PostgREST version before upgrading self-hosted [[Supabase - Self-Hosting with Docker & Coolify|Supabase on Coolify]] to v18.
> - Export all rows with keyset loops, never with one big request.
> - Generate types (`supabase gen types typescript`) so embeds are typed.
> - Always check `error`; supabase-js does not throw unless you call `.throwOnError()`. Log the scope, code and message only.
> - Put grants in the same migration as the table.

## Version Notes
| Version | Change |
|---|---|
| PostgREST 12.2 | `max-affected` preference (only honoured with `handling=strict`; supabase-js `.maxAffected()` sets both) |
| PostgREST 13 | JWT `kid` validation |
| PostgREST 14 | Supabase upgrade announced with no breaking changes; JWT cache, faster schema cache |
| PostgREST 16.0 (2026-08-07) | `jwt-role-claim-key` moves from JSPath to JSON Path; `url-use-legacy-target-names` added, filtering an aliased embed by table name deprecated; PostgreSQL 13 dropped |
| PostgREST 18.0 (2026-12-25) | Project benchmark claims ~2.5× throughput; adds `db-count-allowed`; removes the old JSPath syntax. **Breaking:** `count=planned`/`estimated` off unless in `db-count-allowed`; `url-use-legacy-target-names` off (filter aliased embeds by alias); PostgreSQL 14 dropped. Do not assume hosted Supabase runs it yet |
| Supabase 2026-03/04 | OpenAPI spec no longer served to anon-key requests |
| Supabase 2026-10-30 | Announced date for explicit grants on new `public` tables in all existing projects |

## Critical Issues & Gotchas
> [!danger]
> - **RLS off + grant on = public table.** The publishable key is public by design.
> - **Silent truncation** at max rows corrupts totals computed client-side; aggregate in SQL.
> - **Views and `security definer` functions** in exposed schemas can bypass RLS. On definer functions run `revoke execute on function ... from public, anon, authenticated;` (revoking `public` alone leaves the role grants), then grant only the roles that need it.
> - **Over-broad `update`/`delete` with the secret key:** it bypasses RLS entirely. Supabase preloads `safeupdate` for the API login role, so a write with **no** filter fails (`21000 … requires a WHERE clause`), but a filter that matches too much still runs. Plain PostgREST has no such guard. Add `.maxAffected(n)`.

## Related
- [[Supabase]]
- [[Supabase - Row Level Security]]
- [[Supabase - Performance Tuning & Advisors]]

## References
- https://docs.postgrest.org/en/v14/references/api/resource_embedding.html
- https://docs.postgrest.org/en/v18/references/api/pagination_count.html
- https://github.com/PostgREST/postgrest/releases
- https://github.com/supabase/postgres/tree/develop/migrations/db/migrations
- https://supabase.com/changelog/45329-breaking-change-tables-not-exposed-to-data-and-graphql-api-automatically
- https://supabase.com/changelog/41288-data-api-upgrade-to-postgrest-v14
