---
title: PostgreSQL - Money, Numeric Precision & Ledger Tables
aliases: [Postgres money type, numeric vs float money, storing currency Postgres, double-entry ledger SQL, ledger table design, wallet balance Postgres, minor units sen, rounding SST]
type: deep-dive
domain: databases
tags: [domain/databases, type/deep-dive, topic/postgresql, topic/money, topic/ledger, lang/sql]
status: draft
created: 2026-12-21
updated: 2026-12-21
version_checked: "PostgreSQL 19.0 / 18.x (numeric + money semantics unchanged) · Malaysia service tax 8% std, 6% F&B and rental/leasing (from 2026-01-01) — 2026-12"
parent: "[[PostgreSQL]]"
related: ["[[PostgreSQL - Transactions & MVCC]]", "[[PostgreSQL - Locking, Deadlocks & Concurrency Control]]", "[[PostgreSQL - Audit Logging & Change History]]", "[[Supabase - Database Functions, Triggers & RPC]]", "[[Next.js - Payments with Stripe & Malaysian Gateways]]", "[[Next.js - PDF Generation, Invoices & Report Exports]]"]
---

# PostgreSQL - Money, Numeric Precision & Ledger Tables

> [!info] Deep dive of [[PostgreSQL]]

> [!abstract] TL;DR
> - Store money as **`bigint` minor units** (sen) or **`numeric(19,4)`**, always with a **`currency char(3)`** column. Never use `float8`/`real`. Avoid the `money` type.
> - Any balance (wallet, credit, points, payable) belongs in an **append-only double-entry ledger**: every entry's postings sum to zero, corrections are reversal entries, and balances are derived.
> - **Rounding is a business rule.** Decide the mode (half-up vs half-even), the level (line vs invoice) and the scale once, put it in one SQL function, and store the rounded results.
> - Concurrency: lock the balance row (`FOR UPDATE`) or use a conditional `UPDATE`. Make every money-moving call **idempotent** with a unique key.

## Concept
| Type | Exact? | Currency-aware | Speed | Verdict |
|---|---|---|---|---|
| `real` / `double precision` | **No** (`0.1 + 0.2 = 0.30000000000000004`) | No | Fast | Never for money |
| `money` | Yes (fixed 2 decimals via `lc_monetary`) | **Locale-dependent output**, one currency per DB | Fast | Avoid: restores into a different locale misprint values, there's no currency column, and casts are awkward |
| `numeric(p,s)` | Yes, arbitrary precision | No (add a column) | ~2–5× slower than `bigint` in aggregates | Good default when you need fractional sen (FX, unit prices, tax rates) |
| `bigint` minor units | Yes (integers) | No (add a column) | Fastest, 8 bytes | Best for ledgers/wallets in a single exponent currency |

**Currency exponents (ISO 4217)**: MYR/SGD/USD = 2, JPY/KRW = 0, KWD/BHD = 3. Tokens/crypto amounts need `numeric(78,0)` in wei-like units ([[Ethereum & EVM]]). Store the exponent in a `currencies` table. Never assume 2.

**Ledger vocabulary**
- **Account**: a bucket with a normal side, e.g. `customer:123:wallet` (liability), `cash:stripe` (asset), `revenue:subscriptions`.
- **Journal entry**: one business event (top-up, purchase, refund). It's atomic.
- **Posting**: one line in an entry. A signed amount on one account. **Σ postings per entry per currency = 0.**
- **Balance**: Σ postings for an account. It's cached, never the source of truth.

## How It Works
```mermaid
flowchart LR
  E["Event: top-up RM50 (idempotency key)"] --> J[journal_entries row]
  J --> P1["posting: cash:stripe +5000"]
  J --> P2["posting: wallet:cust_123 −5000"]
  P1 & P2 --> B["account_balances updated<br/>same transaction"]
  B --> C{"COMMIT: deferred trigger<br/>Σ = 0 per currency?"}
  C -- no --> X[ROLLBACK]
```
(Sign convention: debits positive, credits negative. A customer wallet is a liability, so its balance is shown to users as `-balance`. Pick one convention and document it.)

`numeric` rounding facts:
- `round(numeric, n)` rounds **ties away from zero** (`round(2.345, 2) = 2.35`, `round(-2.345, 2) = -2.35`).
- `round(double precision)` rounds ties to even and inherits binary errors (`round(2.675::float8 * 100) / 100 = 2.67`).
- Division widens scale: `10::numeric / 3` → `3.3333333333333333`. Always `round()` explicitly before storing.

## Practical Usage
### 1. Schema
```sql
create table currencies (code char(3) primary key, exponent smallint not null check (exponent between 0 and 18));

create table ledger_accounts (
  id          bigint generated always as identity primary key,
  tenant_id   uuid not null,
  code        text not null,                       -- 'wallet:cust_123', 'revenue:sales'
  currency    char(3) not null references currencies,
  kind        text not null check (kind in ('asset','liability','revenue','expense','equity')),
  unique (tenant_id, code, currency)
);

create table journal_entries (
  id              bigint generated always as identity primary key,
  tenant_id       uuid not null,
  idempotency_key text not null,
  kind            text not null,                   -- 'topup','purchase','refund','reversal'
  reverses_id     bigint references journal_entries,
  occurred_at     timestamptz not null default now(),
  meta            jsonb not null default '{}',
  unique (tenant_id, idempotency_key)              -- retries return the same entry
);

create table postings (
  id         bigint generated always as identity primary key,
  entry_id   bigint not null references journal_entries,
  account_id bigint not null references ledger_accounts,
  amount     bigint not null check (amount <> 0),  -- minor units, signed
  currency   char(3) not null
);
create index on postings (account_id, id);
create index on postings (entry_id);           -- the balance trigger looks up by entry

create table account_balances (
  account_id bigint primary key references ledger_accounts,
  balance    bigint not null default 0,
  version    bigint not null default 0
);
```

### 2. Enforce "balanced" at commit time
```sql
create function assert_entry_balanced() returns trigger language plpgsql as $$
begin
  if exists (
    select 1 from postings where entry_id = new.entry_id
    group by currency having sum(amount) <> 0
  ) then
    raise exception 'journal entry % is unbalanced', new.entry_id using errcode = '23514';
  end if;
  return null;
end $$;

create constraint trigger postings_balanced
  after insert on postings
  deferrable initially deferred                     -- checked at COMMIT, after all lines exist
  for each row execute function assert_entry_balanced();

-- Supabase gives anon/authenticated broad grants on new public tables: lock the ledger down
revoke all on currencies, ledger_accounts, journal_entries, postings, account_balances
  from public, anon, authenticated;
alter table postings enable row level security;  -- repeat for the other 4 tables; no policies = no access
-- users read balances via a view/RPC scoped by auth.uid(); all writes go through server-side RPCs
create function forbid_change() returns trigger language plpgsql as $$
begin raise exception 'ledger is append-only: post a reversal'; end $$;
create trigger postings_append_only before update or delete on postings
  for each row execute function forbid_change();  -- same on journal_entries; blocks service_role too
```
(Better still: keep these tables in a `ledger` schema that PostgREST doesn't expose.)

### 3. Post an entry atomically (server-only RPC)
```sql
create function wallet_spend(p_tenant uuid, p_key text, p_wallet bigint, p_revenue bigint, p_amount bigint)
returns bigint language plpgsql security definer set search_path = public as $$
declare v_entry bigint; v_bal bigint;
begin
  if p_amount <= 0 then raise exception 'invalid_amount'; end if;
  perform 1 from ledger_accounts where id in (p_wallet, p_revenue) and tenant_id = p_tenant
    having count(*) = 2;                           -- both accounts belong to this tenant
  if not found then raise exception 'account_not_in_tenant'; end if;

  select -balance into v_bal from account_balances where account_id = p_wallet for update; -- serialize spenders
  if not found then raise exception 'no_balance_row'; end if;   -- NULL would skip the funds check

  -- checked AFTER the lock: a concurrent retry with the same key waits, then sees the committed entry
  select id into v_entry from journal_entries where tenant_id = p_tenant and idempotency_key = p_key;
  if found then return v_entry; end if;
  if v_bal < p_amount then raise exception 'insufficient_funds' using errcode = 'P0001'; end if;

  insert into journal_entries (tenant_id, idempotency_key, kind)
  values (p_tenant, p_key, 'purchase') returning id into v_entry;
  insert into postings (entry_id, account_id, amount, currency) values
    (v_entry, p_wallet,  p_amount, 'MYR'),          -- debit liability (reduces what we owe)
    (v_entry, p_revenue, -p_amount, 'MYR');        -- multi-currency: read currency from ledger_accounts
  update account_balances set balance = balance + p_amount, version = version + 1 where account_id = p_wallet;
  update account_balances set balance = balance - p_amount, version = version + 1 where account_id = p_revenue;
  return v_entry;
end $$;

-- SECURITY DEFINER + caller-supplied account IDs = never callable by end users
revoke execute on function wallet_spend from public, anon, authenticated;
grant execute on function wallet_spend to service_role;
```
Call it only from trusted server code (a Next.js server action or webhook handler using the service role) after resolving the tenant and wallet from the session ([[Supabase - Database Functions, Triggers & RPC]]). Use the payment intent ID / order ID as the key. Two concurrent spends block on `FOR UPDATE`, and the second one sees the reduced balance. Create the `account_balances` row together with each account, or the revenue `UPDATE` silently hits 0 rows. For a client-callable variant, drop the account parameters and derive the wallet from `auth.uid()` inside the function.

### 4. Tax and rounding in one place
```sql
-- Malaysian service tax: 8% standard; 6% for F&B and (from 2026-01-01) rental/leasing
create function line_tax_sen(p_net_sen bigint, p_rate numeric) returns bigint
language sql immutable as $$ select round(p_net_sen * p_rate)::bigint $$;  -- half away from zero

select line_tax_sen(1999, 0.08);   -- 159.92 → 160 sen
```
Decide **per-line vs per-invoice** rounding with the client's accountant, and match what the e-invoice (MyInvois) payload sends. Store `net`, `tax` and `gross` per line. Never recompute issued invoices with a changed rate.

### 5. Reconcile
```sql
-- cached balances must equal ledger truth
select a.id, b.balance as cached, coalesce(sum(p.amount),0) as actual
from ledger_accounts a
join account_balances b on b.account_id = a.id
left join postings p on p.account_id = a.id
group by a.id, b.balance
having b.balance <> coalesce(sum(p.amount),0);
-- and the whole ledger must net to zero per currency
select currency, sum(amount) from postings group by currency having sum(amount) <> 0;
```
Run both nightly (pg_cron or [[n8n]]) and alert on any rows.

## Patterns & Anti-patterns
| Pattern | When | Anti-pattern to avoid |
|---|---|---|
| Append-only postings + reversal entries | Wallets, credits, payouts, loyalty points | `UPDATE wallets SET balance = balance - x` with no history |
| `unique (tenant_id, idempotency_key)` | Webhooks, client retries, queue redelivery | "Check then insert" without a constraint (double credit on retry) |
| `FOR UPDATE` on the balance row, or `UPDATE … WHERE balance >= x RETURNING` | Spending | Reading the balance in app code, then writing (lost update / overspend) |
| Amount + currency together, a CHECK on known codes | Multi-currency | A global "all amounts are MYR" assumption |
| FX rate table with `effective_at`, store the rate used on the entry | Cross-currency | Converting with today's rate when reporting history |
| Rounding in one SQL function, results stored | Tax, discounts, splits | JS `toFixed(2)` in 4 places with different results |

## Performance & Trade-offs
- **Cached balance row = hot row.** A single merchant revenue account written by every sale serialises writes. Fixes: shard it (`revenue:sales:{0..15}`, summed in reports), or don't cache revenue at all and keep caches only for accounts you must check (customer wallets).
- `postings` grows forever. Index `(account_id, id)` for statements, and use monthly **snapshots** (`account_balance_snapshots(account_id, as_of, balance)`) so a balance = snapshot + postings since. Partition by month at around 50M+ rows ([[PostgreSQL - Partitioning & Large Table Maintenance]]).
- The deferred constraint trigger costs one grouped query per inserted row (an index lookup on `postings(entry_id)`; without that index each insert scans the table). For bulk imports, insert postings with a set-based check in the same transaction, then disable/enable the trigger in a controlled migration.
- `numeric` sums over 10M rows are measurably slower than `bigint`. Ledgers in a single exponent currency should prefer `bigint`.

## Tips & Reminders
> [!tip] In ZP's stack
> - **node-postgres** returns `numeric` and `bigint` (int8) as **strings**. Keep them as strings/`bigint` in TS, or use `decimal.js`. Don't `parseFloat`.
> - **PostgREST / supabase-js** serialise `numeric` as a JSON number, which JS parses into a float. For exact values, expose amounts as `bigint` sen (safe up to 2^53 ≈ RM 90 trillion) or cast to `text` in a view/RPC.
> - Payment gateways (Stripe, Billplz) already use minor units (`amount: 5000` = RM50). Matching that in the DB removes a whole class of ×100 bugs ([[Next.js - Payments with Stripe & Malaysian Gateways]]).

## Version Notes
`numeric`, `money` and rounding semantics are stable across PostgreSQL 13–19. Adjacent changes: PostgreSQL 15 allows negative scale in `numeric(p,s)` (rounding to tens/hundreds). PostgreSQL 13+ have `trim_scale()` and `min_scale()` for displaying numerics.

## Critical Issues & Gotchas
> [!danger] Overspend through read-then-write races
> `select balance` → check in Node → `update set balance = $new` lets two concurrent requests both pass the check. That's the classic wallet double-spend and loyalty-point exploit. The check and the write must happen in one transaction with a row lock, or as one conditional `UPDATE`.

> [!danger] Mutable history
> Editing or deleting postings makes reconciliation with the bank/gateway impossible and destroys the audit trail auditors and LHDN may ask for. Revoke `update/delete`, add reversals, and log admin actions ([[PostgreSQL - Audit Logging & Change History]]).

> [!danger] `money` type and locale
> `money` output depends on `lc_monetary`. Restoring a dump into a server with a different locale changes how values parse and print, and casting `money` to `numeric` depends on the locale too. Migrate off it: `alter column amount type numeric(19,2) using amount::numeric`.

> [!warning] Gotchas
> - Summing amounts across currencies silently produces nonsense. Always `group by currency`.
> - Splitting RM100 three ways: `round(100/3, 2) × 3 = 99.99`. Assign the remainder sen to one party (largest-remainder method).
> - Percent discounts and tax applied in a different order give different totals. Document the order (discount → tax).
> - Malaysia's cash rounding to the nearest 5 sen applies to the **total bill for cash payments only**, not to card or e-wallet payments or to line items. Store it as a separate rounding adjustment line.

> [!warning] Unverified — check before relying on this
> The 5-sen cash rounding rule (BNM rounding mechanism) was not verified this run. SST rates come from 2026 PwC/KPMG summaries. Confirm current rates with the client's tax agent or the Customs (JKDM) MySST portal.

## Related
- [[PostgreSQL]]
- [[PostgreSQL - Transactions & MVCC]] — isolation levels behind balance checks
- [[PostgreSQL - Locking, Deadlocks & Concurrency Control]] — `FOR UPDATE`, lock ordering between accounts
- [[PostgreSQL - Audit Logging & Change History]] — who changed what
- [[Supabase - Database Functions, Triggers & RPC]] — exposing `wallet_spend` safely
- [[Next.js - PDF Generation, Invoices & Report Exports]] — rendering amounts on documents
- [[n8n - MyInvois e-Invoicing Integration]] — tax amounts that must match the e-invoice

## References
- https://www.postgresql.org/docs/current/datatype-numeric.html
- https://www.postgresql.org/docs/current/datatype-money.html
- https://www.postgresql.org/docs/current/sql-createtrigger.html
- https://www.pwc.com/my/en/publications/mtb/service-tax.html
- https://kpmg.com/my/en/insights/2026/03/6-percent-service-tax-rate-for-rental-or-leasing-services.html
- https://wiki.postgresql.org/wiki/Don%27t_Do_This#Don.27t_use_money
