---
title: Supabase - PostgREST Data API, Embedding & Pagination
aliases: [PostgREST, Supabase Data API, supabase-js select, resource embedding, "!inner join", PostgREST spread, keyset pagination Supabase, count exact planned estimated, db-max-rows, NOTIFY pgrst, Prefer header, supabase upsert onConflict]
type: deep-dive
domain: backend
tags: [domain/backend, type/deep-dive, topic/supabase, topic/postgrest, topic/rest-api, topic/pagination, lang/typescript, lang/sql]
status: draft
created: 2026-12-28
updated: 2026-12-28
version_checked: "PostgREST 14.x (Supabase Data API rollout 2025-12-11, no breaking changes for Supabase users) · supabase-js 2.x — 2026-12"
parent: "[[Supabase]]"
related: ["[[PostgreSQL]]", "[[Supabase - Row Level Security]]", "[[Supabase - Performance Tuning & Advisors]]", "[[Supabase - Database Functions, Triggers & RPC]]", "[[REST API]]", "[[TypeScript - Supabase Generated Types & Typed Queries]]", "[[REST API - Versioning, Pagination & Error Design]]"]
---

# Supabase - PostgREST Data API, Embedding & Pagination

> [!info] Deep dive of [[Supabase]]

> [!abstract] TL;DR
> Every `supabase.from()` call is a **PostgREST HTTP request**. The `select` string, filters, `Prefer` headers and the `Range`/`limit`/`offset` params compile into **one SQL statement**, which runs as `anon`/`authenticated` under RLS. Embedding works by following **foreign keys from the schema cache**. Use `!inner` to filter parents by children, FK hints when two FKs point at the same table, and `...` spread to flatten.
> Three things to remember: **`db-max-rows` (1000) silently truncates**, **`count: 'exact'` is a full scan**, and **offset pagination degrades linearly**. Use keyset pagination with estimated counts.

## Concept
- **PostgREST** (Haskell) introspects exposed schemas into a **schema cache**: tables, views, columns, FKs and functions. It serves `/<relation>` for tables and views and `/rpc/<fn>` for functions. Supabase mounts it at `/rest/v1/` behind the API gateway.
- **One request = one transaction = one main SQL statement** (after `SET LOCAL ROLE` + JWT claim setup). PostgREST builds a CTE with `json_agg` and correlated `LATERAL` subqueries for embeds. Postgres does the joins, so there are no N+1 round trips.
- **Auth model**: the gateway validates the `apikey`. PostgREST verifies the JWT (`Authorization: Bearer`), runs `SET LOCAL ROLE authenticated` and sets `request.jwt.claims`. [[Supabase - Row Level Security|RLS]] then filters **every** relation in the query, including embedded ones.
- **supabase-js** = `postgrest-js` (query builder) + auth headers. `supabase_flutter` (Dart `postgrest`) is the same API with Dart syntax.

| supabase-js | HTTP it produces |
|---|---|
| `.from('orders').select('id,total')` | `GET /rest/v1/orders?select=id,total` |
| `.eq('status','paid')` / `.in('id',[1,2])` | `status=eq.paid` / `id=in.(1,2)` |
| `.order('created_at',{ascending:false})` | `order=created_at.desc` |
| `.range(0,19)` / `.limit(20)` | `offset=0&limit=20` / `limit=20` |
| `{ count: 'exact', head: true }` | `HEAD` + `Prefer: count=exact` → `Content-Range: */1234` |
| `.single()` | `Accept: application/vnd.pgrst.object+json` (error `PGRST116` if not exactly 1 row) |
| `.schema('api')` | `Accept-Profile: api` (GET) / `Content-Profile: api` (writes) |
| `.insert(rows).select()` | `POST` + `Prefer: return=representation` |
| `.upsert(rows,{onConflict:'tenant_id,sku'})` | `POST ?on_conflict=tenant_id,sku` + `Prefer: resolution=merge-duplicates` |
| `.rpc('fn', args)` | `POST /rest/v1/rpc/fn` (see [[Supabase - Database Functions, Triggers & RPC]]) |

## How It Works
```mermaid
sequenceDiagram
  participant C as supabase-js / supabase_flutter
  participant G as API gateway
  participant P as PostgREST
  participant DB as Postgres
  C->>G: GET /rest/v1/orders?select=id,customer:customers!inner(name)&customers.country=eq.MY<br/>apikey + Bearer JWT + Prefer: count=estimated
  G->>P: forward (key validated)
  P->>P: verify JWT (JWT cache, v14) · resolve FKs from schema cache
  P->>DB: BEGIN · SET LOCAL ROLE authenticated · set_config('request.jwt.claims', …)
  P->>DB: WITH pgrst_source AS (SELECT … LEFT JOIN LATERAL … LIMIT 1000) SELECT json_agg(…)
  DB-->>P: one JSON body (RLS applied per relation)
  P-->>C: 200 + Content-Range: 0-19/≈48210
```

**Relationship detection** (from the schema cache):
| Relationship | Detected from | Embed shape |
|---|---|---|
| Many-to-one | FK on the source table | Object (or `null`) |
| One-to-many | FK on the target table | Array |
| One-to-one | FK + unique/PK on the FK columns | Object |
| Many-to-many | Junction table with FKs to both sides (FK columns part of its PK/unique) | Array, junction skipped |
| Computed | SQL function `fn(source_row) returns setof target` | Array, or object with `rows 1` |
| Views | FKs inferred from base tables when view columns map simply | Same as table |

**Schema cache reload**: Supabase installs event triggers (`pgrst_ddl_watch`, `pgrst_drop_watch`) that run `NOTIFY pgrst, 'reload schema'` after DDL. Run it manually after restores, when changes come through the transaction pooler, or when you see `PGRST200`/`PGRST204`:
```sql
notify pgrst, 'reload schema';  -- re-introspect tables/FKs/functions
notify pgrst, 'reload config';  -- re-read pgrst.* role settings
```

## Practical Usage
**Embedding with aliases, `!inner`, hints and spread:**
```ts
const { data, error, count } = await supabase
  .from('orders')
  .select(`
    id, status, total_cents, created_at,
    customer:customers!inner(id, name, country),
    items:order_items(qty, ...products(sku, name)),
    assignee:profiles!orders_assignee_id_fkey(full_name),
    creator:profiles!orders_created_by_fkey(full_name)
  `, { count: 'estimated' })
  .eq('customer.country', 'MY')                    // filters parents because of !inner
  .order('created_at', { referencedTable: 'items', ascending: false })
  .limit(5, { referencedTable: 'items' })          // items.limit=5 per order
  .order('created_at', { ascending: false })
  .limit(20);
```
- `!inner` turns the embed into an inner join, so orders without a matching MY customer disappear. Without it you get **every order** with `customer: null`.
- `profiles!orders_assignee_id_fkey` is a hint by **FK constraint name**. Without it, two FKs to `profiles` raise `PGRST201` ("more than one relationship was found"). A column hint (`profiles!assignee_id`) also works.
- `...products(sku, name)` is a **spread**: it flattens a to-one embed into the parent object (v11+). Since **v13**, spreading a to-many returns one array per column: `...order_items(sku)` → `"sku": ["A1","B2"]`.
- Null filtering on an embed (`.not('customer', 'is', null)`) is an alternative to `!inner` that keeps the embed's columns optional.

**Computed relationship** (an embed not derivable from FKs, e.g. "latest message"):
```sql
create function public.latest_message(public.conversations)
returns setof public.messages rows 1
language sql stable as $$
  select * from public.messages m
  where m.conversation_id = $1.id
  order by m.created_at desc limit 1
$$;
-- GET /conversations?select=id,latest_message(body,created_at)
```

**JSON paths and casts in `select`/filters:** `select('id, meta->>channel, total_cents::text')` and `.eq('meta->>channel', 'whatsapp')`.

**Keyset pagination** (stable, O(log n) per page). PostgREST has no row-comparison filter, so you express the tuple with `or`:
```ts
// index: create index on orders (tenant_id, created_at desc, id desc);
let q = supabase.from('orders')
  .select('id, status, created_at')
  .eq('tenant_id', tenantId)
  .order('created_at', { ascending: false })
  .order('id', { ascending: false })
  .limit(20);
if (cursor) {
  q = q.or(`created_at.lt."${cursor.created_at}",and(created_at.eq."${cursor.created_at}",id.lt.${cursor.id})`);
}
const { data } = await q;
const next = data?.length === 20 ? data.at(-1) : null;   // { created_at, id }
```
```ts
// ❌ offset + exact count on a large tenant: scans 4,020 rows + full count, every page
await supabase.from('orders').select('*', { count: 'exact' }).range(4000, 4019);
```

**Upsert / insert semantics:**
```ts
await supabase.from('inventory')
  .upsert(rows, { onConflict: 'tenant_id,sku', ignoreDuplicates: false, defaultToNull: false })
  .select('id, sku');   // return=representation → needs a SELECT policy
```
- `onConflict` must match a **unique constraint or index** exactly. Otherwise you get Postgres `42P10`.
- `defaultToNull: false` → `Prefer: missing=default`. In bulk inserts, missing keys get column defaults instead of `NULL`.
- Writes default to `return=minimal`. `.select()` switches to `representation`, which then needs RLS **SELECT** visibility on the new rows.

**Exposed schema / `api` schema pattern:**
```sql
create schema api;
grant usage on schema api to anon, authenticated;
create view api.orders with (security_invoker = true) as
  select id, tenant_id, status, total_cents, created_at from private.orders;
grant select on api.orders to authenticated;
grant usage on schema private to authenticated;   -- security_invoker: caller needs base-table rights
grant select on private.orders to authenticated;  -- RLS on private.orders does the row filtering
-- Dashboard → Settings → Data API → Exposed schemas: api (remove public if unused)
```

## Patterns & Anti-patterns
| Pattern | When | Anti-pattern to avoid |
|---|---|---|
| Explicit column lists + aliases | Every screen query | `select('*')` with deep `*` embeds |
| `!inner` embed + filter on the embed | "Orders where customer is in MY" | Filtering on the embed without `!inner`, then dropping nulls client-side |
| FK-name hints (`!orders_assignee_id_fkey`) | Two FKs to the same table | Renaming FKs casually, which breaks hints at runtime (`PGRST200`) |
| Keyset cursor `(created_at, id)` + matching index | Feeds, inboxes, infinite scroll | `.range()` deep offsets on growing tables |
| `count: 'estimated'` or `planned`, or none | Large lists, "~48k results" UI | `count: 'exact'` on every page load |
| Computed relationship / view | Derived embeds (latest row, filtered set) | Two client round trips plus a JS join |
| RPC for multi-statement writes | Atomic order + stock + outbox | Chaining 3 PostgREST writes with no transaction |
| Private tables + `api` schema views (`security_invoker`) | Multi-tenant SaaS, public clients | Exposing `public` with internal tables and relying only on "nobody knows the name" |

## Performance & Trade-offs
| Knob | Default (Supabase) | Effect |
|---|---|---|
| `db-max-rows` ("Max rows" in Data API settings) | **1000** | Hard `LIMIT` on every response, including service-role. Truncation is silent |
| `Prefer: count=exact` | off | `count(*)` over the filtered set. O(n), with RLS evaluated on every row |
| `count=planned` | — | Planner estimate (`EXPLAIN` rows). Cheap, can be very wrong after big churn |
| `count=estimated` | — | Exact up to `db-max-rows`, planned above it. Best default for paged UIs |
| `statement_timeout` (per role) | `anon` 3 s, `authenticated` 8 s | Kills runaway PostgREST queries (`57014`) |
| `pgrst.db_aggregates_enabled` | off | Enables `amount.sum()`, `count()` in `select`. Leave off for public roles unless indexed |
| `pgrst.db_plan_enabled` | off | Enables `.explain()`. Dev only |
| JWT cache (v14) | on | ~20% more GET RPS (Supabase benchmark) |

- Each embed is a correlated subquery. Cost ≈ parents × (index lookup per child relation), so **index every FK column** (the advisor flags `unindexed_foreign_keys`; see [[Supabase - Performance Tuning & Advisors]]).
- RLS policies run per relation per row. An embed into a table whose policy calls a membership subquery multiplies cost. Wrap `auth.uid()` in `(select …)` and index the policy columns.
- Offset cost is O(offset + limit). Keyset is O(log n + limit) but loses "jump to page 37". Hybrid: keyset plus an estimated total.
- Payload is JSON built in Postgres (`json_agg`). Wide `text`/`jsonb` columns in lists cost CPU and egress. Project only what the UI shows.

## Tips & Reminders
> [!tip] Defaults worth setting per project
> - Decide on `db-max-rows` deliberately (e.g. 500) and **always send an explicit `.limit()`** so truncation never surprises you.
> - For exports or bulk reads, use an RPC with an explicit cap, or the direct/pooler connection, instead of paginating 1000-row pages through REST.
> - Regenerate types after every migration (`supabase gen types typescript`). postgrest-js infers embed shapes from the select string; see [[TypeScript - Supabase Generated Types & Typed Queries]].

> [!tip] In ZP's stack
> - [[Next.js]]: run list queries in Server Components with the per-request server client, and pass the `(created_at,id)` cursor as a `searchParams` string (base64 JSON). That gives shareable URLs and no client state.
> - [[Flutter]]: `supabase.from('orders').select('id, customer:customers!inner(name)').eq('customer.country','MY').order('created_at').limit(20).count(CountOption.estimated)`. It's the same PostgREST semantics, so the same truncation and count rules apply.
> - [[n8n]]: HTTP calls with a secret key bypass RLS but **not** `db-max-rows`. Loop with keyset pagination or call an RPC.
> - Singapore region + mobile 4G: one embedded query (~1 RTT) beats 3–4 chained calls (~4 × 40–80 ms).

## Version Notes
| PostgREST | Supabase rollout | Relevant changes |
|---|---|---|
| v11 (2023) | All projects | Spread `...` for to-one embeds, null filtering on embedded resources, `!inner` refinements |
| v12 (2024) | All projects | Aggregate functions (opt-in `db-aggregates-enabled`), `Prefer: max-affected` + `handling=strict`, `.explain()` plans |
| v13 (2025) | New projects, opt-in upgrade for old ones | **Spread on to-many** (flat arrays). JWT `kid` validated against JWKS. Nonexistent schemas in `db-schemas`/`db-extra-search-path` now **fail startup**. Error code exposed in the `Proxy-Status` header (visible in Logs Explorer) |
| v14 (2025) | Worldwide from **2025-12-11**, "no breaking changes expected" | Bounded JWT cache on by default (SIEVE, ~20% GET RPS gain), faster schema-cache loading, PG 12 dropped. **New versioning policy: only even majors are released** (odd = development) |
| postgrest-js 2.x | — | `foreignTable` option renamed to `referencedTable`. Select-string type inference |

> [!warning] Unverified — check before relying on this
> The v11/v12 feature attribution and the per-role `statement_timeout` defaults (3 s/8 s) are from memory, not re-checked this run. Self-hosted stacks pin their own PostgREST image tag, so check `docker compose images rest`. Verify against https://github.com/PostgREST/postgrest/blob/main/CHANGELOG.md.

## Critical Issues & Gotchas
> [!danger] `db-max-rows` silently truncates results
> A request for 5,000 rows returns 1,000 with `200 OK` and no error. Totals computed client-side, CSV exports and n8n syncs become wrong without any sign. Always paginate explicitly, and compare against `Content-Range` when completeness matters.

> [!danger] Filtering an embed without `!inner` does not filter parents
> `.eq('customer.tenant_id', t)` without `!inner` returns **all orders** (only the embedded `customer` becomes `null`). If you rely on that for tenant scoping, you leak rows. Tenant isolation belongs in RLS, never in client filters.

> [!danger] Exposed schema = public API surface
> Supabase grants `anon`/`authenticated` privileges on new `public` tables by default. A new table without RLS is immediately readable via `/rest/v1/` with the publishable key (the CVE-2025-48757 pattern; see [[Supabase]]). Keep internal tables in a non-exposed schema or `revoke all … from anon, authenticated`.

> [!warning] Gotchas
> - **Insert/upsert + `.select()`** fails with `42501` (RLS violation) when the role has INSERT but no SELECT policy. Upsert also needs an **UPDATE** policy for the conflict path.
> - **RLS-hidden UPDATE/DELETE affects 0 rows with 204/200**, not an error. Add `.select()` and check the length, or use `Prefer: max-affected` + `handling=strict`.
> - **Stale schema cache** after a migration (`PGRST200` "could not find a relationship", `PGRST204` "column not found"): run `notify pgrst, 'reload schema'`.
> - **v13 `db-schemas` validation**: a dropped schema still listed in Exposed schemas makes the Data API fail to start, which takes down the whole REST API.
> - **`or()` values with commas, dots or parentheses** must be double-quoted (`name.eq."A, B"`). Interpolating user input unquoted breaks the filter syntax.
> - **Overloaded or ambiguous functions and computed relationships** confuse resolution (`PGRST203`). Use one function per name.
> - **Views lose FK detection** when columns are expressions or aliased in complex ways. Add a computed relationship or hint.

## Related
- [[Supabase]] — parent overview
- [[PostgreSQL]] — the SQL PostgREST generates; [[PostgreSQL - Query Planning & EXPLAIN]] and [[PostgreSQL - Indexing]] for keyset indexes
- [[Supabase - Row Level Security]] — policies applied per embedded relation
- [[Supabase - Performance Tuning & Advisors]] — lean queries, FK indexes, timeouts
- [[Supabase - Database Functions, Triggers & RPC]] — when to switch from REST to `/rpc`
- [[TypeScript - Supabase Generated Types & Typed Queries]] — inferred embed types, `QueryData`
- [[REST API]] and [[REST API - Versioning, Pagination & Error Design]] — cursor vs offset in general

## References
- https://supabase.com/docs/guides/api
- https://supabase.com/docs/reference/javascript/select
- https://docs.postgrest.org/en/v14/references/api/resource_embedding.html
- https://docs.postgrest.org/en/v14/references/api/pagination_count.html
- https://docs.postgrest.org/en/v14/references/api/preferences.html
- https://docs.postgrest.org/en/v14/references/schema_cache.html
- https://supabase.com/blog/postgrest-13-release
- https://supabase.com/changelog/41288-data-api-upgrade-to-postgrest-v14
- https://github.com/PostgREST/postgrest/blob/main/CHANGELOG.md
