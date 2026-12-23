---
title: n8n - Marketplace Integrations with Shopee, Lazada & TikTok Shop
aliases: [n8n Shopee, n8n Lazada, n8n TikTok Shop, Shopee Open Platform, Lazada Open Platform, TikTok Shop Partner API, marketplace order sync, multi-channel inventory sync, omnichannel stock sync, marketplace AWB automation]
type: deep-dive
domain: automation
tags: [domain/automation, type/deep-dive, topic/n8n, topic/ecommerce, topic/marketplaces, topic/integrations, topic/inventory]
status: draft
created: 2026-12-23
updated: 2026-12-23
version_checked: "Shopee Open Platform API v2 (HMAC-SHA256, 4h access / 30d refresh) · Lazada Open Platform REST (sign_method=sha256) · TikTok Shop Partner API versioned paths (202309+) — token lifetimes partly unverified — 2026-12"
parent: "[[n8n]]"
related: ["[[n8n - Error Handling & Workflow Patterns]]", "[[n8n - Queue Mode & Scaling]]", "[[n8n - MyInvois e-Invoicing Integration]]", "[[n8n - Accounting Integrations with Xero, QuickBooks & SQL Accounting]]", "[[n8n - WhatsApp Commerce with Catalogs, Orders & Payments]]", "[[PostgreSQL - Locking, Deadlocks & Concurrency Control]]", "[[Redis - Rate Limiting & Distributed Locks]]", "[[Supabase - Data Retention, PDPA & Account Deletion]]"]
---

# n8n - Marketplace Integrations with Shopee, Lazada & TikTok Shop

> [!info] Deep dive of [[n8n]]

> [!abstract] TL;DR
> Malaysian SMEs sell the same stock on Shopee, Lazada and TikTok Shop. n8n is the glue: **push/poll orders → central Postgres → reserve stock → push available qty to every channel → arrange shipment/AWB → hand off to accounting and e-invoicing**.
> - All three use **HMAC-SHA256-signed requests** plus **OAuth-style seller tokens that expire and rotate**. A token-refresh store with a lock is the first thing to build.
> - **One source of truth for stock** (your DB, never a marketplace). Idempotency key = `(channel, shop_id, order_sn)`.

## Concept
| Aspect | Shopee Open Platform v2 | Lazada Open Platform | TikTok Shop Partner API |
|---|---|---|---|
| Base URL (MY) | `partner.shopeemobile.com/api/v2/...` | `api.lazada.com.my/rest` (token: `auth.lazada.com/rest`) | `open-api.tiktokglobalshop.com/<module>/202309/...` |
| Seller auth | Shop authorises via `/api/v2/shop/auth_partner` → `code` → `/auth/token/get` | Seller login → `code` → `/auth/token/create` | Seller authorises → `auth_code` → `auth.tiktok-shops.com/api/v2/token/get` |
| Access token | ~4 h | ~30 d live (7 d test) ⚠️ | ~7 d ⚠️ |
| Refresh token | ~30 d, **rotates on every refresh** | ~180 d live (30 d test) ⚠️ | longer-lived, rotates ⚠️ |
| Signing | HMAC-SHA256(partner_key, `partner_id+path+timestamp+access_token+shop_id`), hex | HMAC-SHA256(app_secret, `path + sorted k+v pairs`), **UPPER** hex | HMAC-SHA256(app_secret, `secret + path + sorted k+v + body + secret`), hex |
| Shop scoping | `shop_id` query param | token is per seller+country | `shop_cipher` param + `x-tts-access-token` header |
| Push / webhooks | Live Push; `Authorization` = HMAC(partner_key, `url + "|" + body`) | Push mechanism (order/product status) ⚠️ | Webhooks; `Authorization` = HMAC(app_secret, `app_key + body`), 200 within ~3 s |
| Order key | `order_sn` | `order_id` (+ `order_item_id`s) | `order_id` (+ line items) |
| Rate limits | Per-partner/per-API QPS ⚠️ | Per-app/per-API QPS ⚠️ | Per-app/per-shop QPS ⚠️ |

> [!warning] Unverified — check before relying on this
> Lazada and TikTok token lifetimes, exact rate limits, and Lazada push signing came from third-party SDKs and guides, not official docs. Confirm the numbers in each developer console before setting refresh schedules or throttles.

## How It Works
```mermaid
flowchart LR
  SP[Shopee Live Push] --> WH["n8n webhook processors (verify sig, 200 fast)"]
  LZ[Lazada Push] --> WH
  TT[TikTok Shop webhook] --> WH
  POLL["Schedule: poll updated orders every 5 min (safety net)"] --> Q
  WH --> Q[(Redis queue)]
  Q --> W["n8n workers: fetch order detail (signed GET)"]
  W --> PG[("Postgres: orders, order_items, stock, reservations, tokens")]
  PG -->|"stock_changed outbox"| SYNC["Stock push workflow (throttled per channel)"]
  SYNC --> SP & LZ & TT
  PG --> SHIP["Arrange shipment → AWB PDF"]
  PG --> ACC["Accounting + MyInvois hand-off"]
```
1. **Ingest**: webhook payloads are thin (IDs + status). Treat them as triggers, then fetch full order detail with a signed call. Webhooks drop, so run a polling sweep using `update_time` windows as a backstop.
2. **Upsert**: one row per `(channel, shop_id, order_sn)`. Status only moves forward (rank map), so out-of-order pushes can't regress an order.
3. **Reserve**: a new paid/unpaid order reserves stock in the same SQL statement as the upsert (a CTE or Postgres function, because separate n8n Postgres nodes don't share a transaction). Cancellation releases it, and shipping converts it into a deduction.
4. **Fan-out**: stock changes write to an outbox. A throttled workflow pushes `available - safety_buffer` to each listing (SKU ↔ channel item/model ID mapping table).
5. **Fulfil**: ship order (pickup/drop-off), fetch the tracking number, generate the shipping label/AWB, and store it via the [[n8n - Binary Data, Files & Data Tables|binary/S3 pattern]].
6. **Hand-off**: completed or settled orders feed accounting via [[n8n - Accounting Integrations with Xero, QuickBooks & SQL Accounting]] and e-invoice candidates feed [[n8n - MyInvois e-Invoicing Integration]].

## Practical Usage
**Signing in a Code node.** On n8n 2.x task runners, allow the builtin first with `NODE_FUNCTION_ALLOW_BUILTIN=crypto`.
```js
// Code node — "Run Once for Each Item". Input: { channel, path, params, body, token, shopId }
const crypto = require('crypto');
const hmac = (key, s) => crypto.createHmac('sha256', key).update(s, 'utf8').digest('hex');
const { channel, path, params = {}, body = '', token, shopId } = $json;
const env = $env; // n8n 2.x blocks $env in Code nodes by default (N8N_BLOCK_ENV_ACCESS_IN_NODE); prefer credentials, never hard-code secrets
let query = {}, sign;

if (channel === 'shopee') {
  const ts = Math.floor(Date.now() / 1000);                       // seconds
  sign = hmac(env.SHOPEE_PARTNER_KEY, `${env.SHOPEE_PARTNER_ID}${path}${ts}${token}${shopId}`);
  query = { ...params, partner_id: env.SHOPEE_PARTNER_ID, timestamp: ts, access_token: token, shop_id: shopId, sign };
}
if (channel === 'lazada') {
  const base = { ...params, app_key: env.LAZADA_APP_KEY, timestamp: Date.now(), sign_method: 'sha256', access_token: token };
  const str = path + Object.keys(base).sort().map(k => k + base[k]).join('');
  query = { ...base, sign: hmac(env.LAZADA_APP_SECRET, str).toUpperCase() };
}
if (channel === 'tiktok') {
  const base = { ...params, app_key: env.TTS_APP_KEY, timestamp: Math.floor(Date.now() / 1000), shop_cipher: shopId };
  const str = path + Object.keys(base).sort().map(k => k + base[k]).join('') + (body ? JSON.stringify(body) : '');
  query = { ...base, sign: hmac(env.TTS_APP_SECRET, env.TTS_APP_SECRET + str + env.TTS_APP_SECRET) };
}
return { json: { query, headers: channel === 'tiktok' ? { 'x-tts-access-token': token } : {} } };
```
**Token store + race-safe refresh** in [[PostgreSQL]]. Shopee refresh tokens are single-use, so two workers refreshing at once leaves one holding a dead token.
```sql
create table marketplace_tokens (
  channel text not null, shop_id text not null,
  access_token text not null, refresh_token text not null,
  access_expires_at timestamptz not null, refresh_expires_at timestamptz not null,
  refresh_lease_until timestamptz,     -- n8n Postgres nodes don't share a txn → lease, not FOR UPDATE
  updated_at timestamptz not null default now(),
  primary key (channel, shop_id)
);
-- Step 1 (cron every 30 min): atomically claim due rows; a second worker gets nothing
update marketplace_tokens t set refresh_lease_until = now() + interval '2 minutes'
 where (t.channel, t.shop_id) in (
   select channel, shop_id from marketplace_tokens
    where access_expires_at < now() + interval '45 minutes'
      and (refresh_lease_until is null or refresh_lease_until < now())
    for update skip locked)
returning t.channel, t.shop_id, t.refresh_token;
-- Step 2: HTTP refresh call. Step 3: persist the NEW pair immediately (old refresh token is dead)
update marketplace_tokens
   set access_token = $3, refresh_token = $4, refresh_lease_until = null,
       access_expires_at = now() + make_interval(secs => $5),
       refresh_expires_at = now() + make_interval(secs => $6), updated_at = now()
 where channel = $1 and shop_id = $2;
```
Encrypt token columns (pgsodium/Vault or app-side) and alert when `refresh_expires_at < now() + 7 days`, because the seller must then re-authorise.

**Idempotent order upsert** (its `inserted` flag gates the reservation; in production, put both in one CTE or Postgres function):
```sql
insert into orders (channel, shop_id, order_sn, status, status_rank, payload, updated_at)
values ($1, $2, $3, $4, $5, $6, now())
on conflict (channel, shop_id, order_sn) do update
  set status = excluded.status, status_rank = excluded.status_rank,
      payload = excluded.payload, updated_at = now()
  where orders.status_rank < excluded.status_rank      -- never regress
returning (xmax = 0) as inserted;                      -- true → first sighting → reserve stock
```
**Webhook verification** (Shopee shown; TikTok uses `app_key + rawBody`). Enable raw body on the Webhook node; Code node in "Run Once for All Items" mode.
```js
const crypto = require('crypto');
// Raw bytes via the helper: in filesystem/S3 binary mode (queue mode) $binary.data.data is a storage ID, not base64
if (!$input.first().binary?.data) throw new Error('raw body missing: enable Raw Body on the Webhook node');
const raw = (await this.helpers.getBinaryDataBuffer(0, 'data')).toString('utf8'); // never JSON.stringify($json.body)
const expected = crypto.createHmac('sha256', $env.SHOPEE_PARTNER_KEY)
  .update(`${$env.SHOPEE_PUSH_URL}|${raw}`).digest('hex');
const got = Buffer.from(String($input.first().json.headers.authorization || ''));
const ok = got.length === expected.length && crypto.timingSafeEqual(got, Buffer.from(expected));
if (!ok) throw new Error('marketplace push signature mismatch');
return [{ json: { ...JSON.parse(raw), verified: true } }];
```
**Wrong way**:
```text
❌ Re-serialising parsed JSON before HMAC        → whitespace/key-order differs → random sig failures
❌ Each workflow refreshes its own token          → rotating refresh token burnt → shop disconnected
❌ Stock = "whatever Shopee says"                 → three channels, three truths → oversell
❌ Inserting orders without unique key            → retry/poll + push both insert → double reservation
❌ Pushing stock on every single order event      → QPS ban during 11.11 / 12.12 campaigns
```

## Patterns & Anti-patterns
| Pattern | When | Anti-pattern to avoid |
|---|---|---|
| Webhook = trigger, fetch detail with signed GET | All three channels | Trusting thin/partial push payloads as the order record |
| Push + periodic `update_time` poll sweep | Always | Push-only (silent drops) or poll-only (slow, QPS-hungry) |
| Unique `(channel, shop_id, order_sn)` + forward-only status rank | Order upserts | Relying on n8n execution history for dedupe |
| Central reservation ledger, `available = on_hand - reserved - buffer` | Multi-channel stock | Letting each marketplace decrement its own copy |
| Outbox + debounced, per-channel throttled stock push | Stock fan-out | Synchronous push inside the order workflow |
| Single token-refresh workflow with row lock | Token management | Refresh-on-401 scattered across workflows |
| SKU ↔ item_id/model_id/sku_id mapping table | Listings with variants | Matching by product name |
| Per-shop error workflow + Telegram alert ([[n8n - Error Handling & Workflow Patterns]]) | Production | Failures discovered by angry buyers |

## Performance & Trade-offs
- **Volume**: a typical SME does 50–2,000 orders/day, but campaign days (9.9, 11.11, 12.12, payday sales) spike 10–30×. Size workers for the spike ([[n8n - Queue Mode & Scaling]]).
- **Stock push cost**: N SKUs × 3 channels × each change. Debounce per SKU (e.g. 30–60 s window) and batch update endpoints where they exist.
- **Safety buffer**: hold 1–2 units (or %) back per channel for fast movers. That trades a little sell-through for fewer oversells during sync lag.
- **Latency budget**: push → DB in < 10 s, DB → all channels in < 60 s is realistic. Polling every 5 min caps the worst case for dropped pushes.
- **Build vs buy**: aggregators (e.g. SiteGiant, BigSeller, Ginee) already hold app approvals. n8n custom wins when the client needs their own DB/ERP as truth, custom rules, or WhatsApp/accounting glue.

## Tips & Reminders
> [!tip] In ZP's stack
> - Self-hosted n8n in **queue mode** on [[Coolify]]. Put marketplace webhooks on dedicated **webhook processors** so a slow worker never breaches TikTok's ~3 s ack window.
> - **Supabase/Postgres is the source of truth** for orders, stock, reservations and tokens. n8n is stateless glue, and the outbox is a table drained by a schedule or `pg_net`.
> - **[[Redis]] locks** (`SET lock:stock:{sku} <owner-token> NX PX 5000`, release only if the value still matches) serialise per-SKU fan-out across workers ([[Redis - Rate Limiting & Distributed Locks]]). Use Redis token buckets per `(channel, api)` for QPS.
> - One credential per channel app, with tokens in DB rows (not n8n credentials), because per-shop tokens rotate every few hours (Shopee ~4 h).

- Use each platform's sandbox/test shop. Shopee has `partner.test-stable.shopeemobile.com`.
- Timestamps: Shopee/TikTok use **seconds**, Lazada uses **milliseconds**. Clock skew beyond a few minutes means signature errors, so run NTP on the host.
- Keep money in sen. Store marketplace fee/commission/voucher breakdowns per order for settlement reconciliation.
- Store raw payloads (JSONB) for 30–90 days for disputes, then prune.

## Version Notes
| Date | Change relevant here |
|---|---|
| 2021–22 | Shopee v1 API retired. v2 (`/api/v2/`, HMAC-SHA256, token-based shop auth) mandatory |
| 2023 | TikTok Shop moves to versioned Partner API paths (`/202309/`), `shop_cipher` and new signing. Legacy endpoints deprecated |
| 2024–26 | Ongoing buyer-PII masking on all three. Address/phone increasingly withheld outside platform logistics ⚠️ |
| 2025–26 | Malaysian MyInvois phases reach smaller taxpayers, so marketplace sellers need consolidated/individual e-invoice handling ⚠️ |

> [!warning] Unverified — check before relying on this
> Exact deprecation dates for legacy TikTok Shop endpoints and the current Lazada fulfilment API set (`/order/pack`, `/order/rts` vs newer fulfil APIs) weren't verified this run. The buyer-PII masking scope per platform and the MyInvois phase dates for marketplace sellers are also unverified.

## Critical Issues & Gotchas
> [!danger] Token expiry cascades
> A failed refresh (network blip, concurrent refresh burning Shopee's rotating token, or a lapsed refresh token) silently stops ingest for that shop. Orders keep coming in on the marketplace while your stock stays stale, which leads to oversells and missed ship-by SLAs. Centralise refresh with a row lock, alert on any `error: invalid_access_token` / `refresh_token expired`, and send a re-authorisation link to the seller ≥ 7 days before refresh expiry.

> [!danger] Inventory oversell across channels
> Sync lag plus campaign bursts means the last unit sells on two channels. Late cancellations hurt seller ratings and can bring penalty points (Shopee) or account restrictions. Use reservation-on-order in one SQL statement with the upsert, per-channel safety buffers, per-SKU locks, and a reconciliation job comparing channel stock to DB stock hourly.

> [!danger] Rate limits and campaign-day throttling
> Exceeding QPS returns errors or temporary bans exactly when volume peaks. Use token-bucket throttles per `(channel, api)`, batch endpoints, exponential backoff with jitter, and never make retries unbounded ([[n8n - Error Handling & Workflow Patterns]]).

> [!danger] App review and permission scopes
> Each platform requires a developer/partner account, an app category (seller in-house vs ISV), and approved API scopes. Approval can take weeks, and order/logistics/finance scopes may be gated. Missing scopes surface as 403/permission errors only in production. Start registration on day 1 of the project, and confirm whether the client's own seller-app category suffices.

> [!danger] PDPA and buyer data masking
> Platforms mask buyer name/phone/address (often visible only until shipment, or only via platform logistics). Don't scrape or persist unmasked PII beyond what fulfilment needs, and never reuse marketplace buyer contacts for WhatsApp marketing, which breaches platform terms and PDPA purpose limits. Set retention and deletion rules ([[Supabase - Data Retention, PDPA & Account Deletion]]) and encrypt address columns.

- **Variants**: Shopee `model_id`, Lazada `SkuId`/`SellerSku`, TikTok `sku_id`. Map at variant level, not product level.
- **Partial cancellations/returns** (Lazada per-item status, TikTok line-level) need item-level reservation release, not order-level.
- **AWB timing**: shipping documents are often only available after `ship_order` and tracking assignment. Poll with backoff instead of failing immediately.
- **MyInvois**: B2C marketplace sales usually go into a consolidated monthly e-invoice, while a buyer requesting an individual invoice needs a separate flow. Platform commission invoices are inbound documents. Confirm treatment with the client's accountant.

## Related
- [[n8n]]
- [[n8n - Error Handling & Workflow Patterns]] — retries, DLQ, error workflows per shop
- [[n8n - Queue Mode & Scaling]] — webhook processors and workers for campaign spikes
- [[n8n - MyInvois e-Invoicing Integration]] — consolidated vs individual e-invoices for marketplace sales
- [[n8n - Accounting Integrations with Xero, QuickBooks & SQL Accounting]] — settlements, fees and commissions into the books
- [[n8n - WhatsApp Commerce with Catalogs, Orders & Payments]] — a fourth channel on the same stock ledger
- [[PostgreSQL - Locking, Deadlocks & Concurrency Control]] — `FOR UPDATE SKIP LOCKED`, reservation transactions
- [[Redis - Rate Limiting & Distributed Locks]] — per-SKU locks and QPS buckets

## References
- https://open.shopee.com/developer-guide
- https://open.lazada.com/apps/doc/doc
- https://lazada-sellercenter.readme.io/docs/signing-requests
- https://partner.tiktokshop.com/docv2
- https://hookdeck.com/webhooks/tiktok-shop/verify
- https://docs.n8n.io/hosting/configuration/environment-variables/nodes/
- https://sdk.myinvois.hasil.gov.my/
