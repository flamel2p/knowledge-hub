---
title: n8n - Marketplace Integrations with Shopee, Lazada & TikTok Shop
aliases: [n8n Shopee, n8n Lazada, n8n TikTok Shop, Shopee Open Platform v2, Lazada Open Platform, TikTok Shop Partner API, marketplace order sync, multi-channel inventory sync, stock sync Shopee Lazada, marketplace API signing, e-commerce marketplace automation Malaysia]
type: deep-dive
domain: automation
tags: [domain/automation, type/deep-dive, topic/n8n, topic/e-commerce, topic/integrations, topic/marketplaces, lang/javascript]
status: draft
created: 2026-12-24
updated: 2026-12-24
version_checked: "n8n 2.4x (HTTP Request + Code/Crypto nodes, no official marketplace nodes) · Shopee Open Platform API v2 · Lazada Open Platform (REST, sha256 sign) · TikTok Shop Partner API 202309+ versioned endpoints — 2026-12"
parent: "[[n8n]]"
related: ["[[n8n - MyInvois e-Invoicing Integration]]", "[[n8n - Accounting Integrations with Xero, QuickBooks & SQL Accounting]]", "[[n8n - WhatsApp Commerce with Catalogs, Orders & Payments]]", "[[n8n - Code Node, Sub-workflows & Custom Nodes]]", "[[n8n - Error Handling & Workflow Patterns]]", "[[REST API - Webhooks & Idempotency]]", "[[Redis]]", "[[PostgreSQL]]"]
---

# n8n - Marketplace Integrations with Shopee, Lazada & TikTok Shop

> [!info] Deep dive of [[n8n]]

> [!abstract] TL;DR
> n8n has **no official nodes** for Shopee, Lazada or TikTok Shop. You build the integration from the **HTTP Request node** plus a **signing sub-workflow** (a Code node using `crypto`, or the Crypto node). Each platform uses HMAC-SHA256 signing with a different string-to-sign, short-lived access tokens and a push/webhook channel.
> - **Design for three hard problems:** token refresh races, idempotent order ingestion, and **cross-channel stock sync without overselling**.
> - **Source of truth:** keep it in [[PostgreSQL]] and treat marketplaces as replicas. Push stock deltas through a debounced, locked queue.
> - **Malaysia:** marketplace B2C sales usually flow into **consolidated e-invoices** ([[n8n - MyInvois e-Invoicing Integration]]).

## Concept
| Aspect | Shopee Open Platform v2 | Lazada Open Platform | TikTok Shop Partner API |
|---|---|---|---|
| Base URL (live) | `https://partner.shopeemobile.com` (test: `partner.test-stable.shopeemobile.com`) | Regional: `https://api.lazada.com.my/rest` (MY), auth at `https://auth.lazada.com/rest` | `https://open-api.tiktokglobalshop.com` (auth: `auth.tiktok-shops.com`) |
| App identity | `partner_id` + `partner_key` | `app_key` + `app_secret` | `app_key` + `app_secret` |
| Shop identity | `shop_id` (per authorization) | Seller bound to the token, per country | `shop_cipher` (from `/authorization/202309/shops`) |
| Signature | HMAC-SHA256(partner_key, `partner_id+path+timestamp+access_token+shop_id`), lowercase hex | HMAC-SHA256(app_secret, `path + sorted(k+v)`), **UPPERCASE** hex, `sign_method=sha256` | HMAC-SHA256(app_secret, `secret + path + sorted(k+v) + body + secret`), hex |
| Timestamp | Unix **seconds** | Unix **milliseconds** | Unix **seconds** |
| Access token | ~4 h (`expire_in` 14400) | Returned as `expires_in` (days, not hours) | Returned as `access_token_expire_in` (absolute epoch) |
| Refresh token | ~30 days. A **new one is returned on each refresh** | `refresh_expires_in` (30 days testing / ~180 days live, reported) | `refresh_token_expire_in` |
| Token passed as | Query `access_token` (part of the signature) | Query `access_token` (signed like any param) | Header `x-tts-access-token` (excluded from the signature) |
| Push | Push Mechanism (console), `Authorization` = HMAC over URL + pipe + body | Push mechanism (console), HMAC over `app_key + body` | Webhooks (`/event/202309/webhooks`), `Authorization` = HMAC-SHA256(secret, `app_key + raw_body`) |
| API versioning | `/api/v2/...` (single major version) | Unversioned paths (`/orders/get`) | Date-versioned paths: `/order/202309/orders/search` |

> [!warning] Unverified — check before relying on this
> Token lifetimes, timestamp tolerance (sources disagree: 5 vs 15 min for Shopee), Lazada/TikTok push signature formats and the TikTok query-param ordering rule come from third-party SDKs and guides, not official docs read this run. Confirm in each partner console (open.shopee.com, open.lazada.com, partner.tiktokshop.com) before going live. Always trust the `expires_in` fields in the token response over hard-coded numbers.

## How It Works
```mermaid
flowchart LR
  MP["Shopee / Lazada / TikTok push"] -->|"raw body + Authorization"| WH["n8n Webhook (verify HMAC, 200 fast)"]
  WH --> INB[("Postgres: marketplace_events (unique event key)")]
  CRON["Schedule: 10-min reconcile poll"] --> PULL["get_order_list / orders/get / orders/search"]
  INB --> SYNC["Order sync sub-workflow: fetch detail, upsert orders"]
  PULL --> SYNC
  SYNC --> STOCK[("stock ledger: on_hand, reserved")]
  STOCK -->|"debounced per SKU"| PUSH["Stock push sub-workflow (lock per SKU+channel)"]
  PUSH --> MP2["update_stock / price_quantity/update / inventory/update"]
  TOK["Token refresher (every 15 min)"] --> TT[("marketplace_tokens")]
  SYNC -.reads.-> TT
  PUSH -.reads.-> TT
```
1. **Authorize**: the seller opens your auth URL (Shopee `/api/v2/shop/auth_partner`, Lazada `auth.lazada.com/oauth/authorize`, TikTok service-market auth link). A redirect Webhook in n8n receives `code` (+ `shop_id` on Shopee), exchanges it, and stores the tokens.
2. **Push events are hints, not truth**: on any push, refetch order detail by ID. Pushes can arrive out of order, be duplicated, or carry a partial payload.
3. **Poll to reconcile**: a scheduled pull over `update_time` windows catches missed pushes (Shopee `time_range_field=update_time`, max **15-day** window, `page_size` ≤ 100).
4. **Stock fan-out**: any stock change (marketplace sale, POS sale, restock) writes a ledger row. A debounced job computes `available` per SKU and pushes it to each channel.

## Practical Usage
**Signing sub-workflow** (Code node, "Run Once for Each Item"). Needs `NODE_FUNCTION_ALLOW_BUILTIN=crypto` set on the **task runner** container in 2.x external-runner mode:
```js
const crypto = require('crypto');
const { channel, path, params = {}, body = null, creds } = $json;   // creds from Postgres, not hard-coded
const hmac = (key, s) => crypto.createHmac('sha256', key).update(s, 'utf8').digest('hex');
const ts = Math.floor(Date.now() / 1000);

if (channel === 'shopee') {
  const base = `${creds.partner_id}${path}${ts}${creds.access_token ?? ''}${creds.shop_id ?? ''}`;
  const q = { ...params, partner_id: creds.partner_id, timestamp: ts, sign: hmac(creds.partner_key, base) };
  if (creds.access_token) Object.assign(q, { access_token: creds.access_token, shop_id: creds.shop_id });
  return { json: { url: `https://partner.shopeemobile.com${path}`, query: q, body } };
}
if (channel === 'lazada') {
  const q = { ...params, app_key: creds.app_key, timestamp: Date.now(), sign_method: 'sha256', access_token: creds.access_token };
  const s = path + Object.keys(q).sort().map(k => `${k}${q[k]}`).join('');
  q.sign = hmac(creds.app_secret, s).toUpperCase();
  return { json: { url: `https://api.lazada.com.my/rest${path}`, query: q, body } };
}
if (channel === 'tiktok') {
  const q = { ...params, app_key: creds.app_key, timestamp: ts, shop_cipher: creds.shop_cipher };
  const s = path + Object.keys(q).sort().map(k => `${k}${q[k]}`).join('') + (body ? JSON.stringify(body) : '');
  q.sign = hmac(creds.app_secret, `${creds.app_secret}${s}${creds.app_secret}`);
  return { json: { url: `https://open-api.tiktokglobalshop.com${path}`, query: q, body,
                   headers: { 'x-tts-access-token': creds.access_token, 'content-type': 'application/json' } } };
}
throw new Error(`unknown channel ${channel}`);
```
- Send the **exact same serialized body** you signed. On TikTok, re-serializing in the HTTP Request node (key order, spaces) breaks the signature. Pass the body as a raw JSON string.
- Prefer one shared `lib.marketplace.call` sub-workflow (sign → HTTP Request → normalize errors). See [[n8n - Code Node, Sub-workflows & Custom Nodes]].

**Webhook verification**: enable the Webhook node's **Raw Body** option, compute the HMAC over the bytes, and compare with `crypto.timingSafeEqual`. If verification fails, return 401 and stop.

**Token store + race-safe refresh**:
```sql
create table public.marketplace_tokens (
  tenant_id uuid not null, channel text not null, shop_ref text not null,   -- shop_id / seller_id / shop_cipher
  access_token text not null, refresh_token text not null,                  -- encrypt at rest (pgcrypto or app-level)
  expires_at timestamptz not null, refresh_expires_at timestamptz,
  refreshing_until timestamptz,                                             -- lease to stop concurrent refreshes
  primary key (tenant_id, channel, shop_ref)
);
-- refresher claims rows atomically (safe across queue-mode workers)
update marketplace_tokens set refreshing_until = now() + interval '2 minutes'
where expires_at < now() + interval '60 minutes'
  and (refreshing_until is null or refreshing_until < now())
returning tenant_id, channel, shop_ref, refresh_token;
```
- Shopee refresh: `POST /api/v2/auth/access_token/get` with `{refresh_token, partner_id, shop_id}`, signed as a **public** call (no token in the base string). **Persist the new refresh_token in the same transaction.**
- Alert at `refresh_expires_at - 7 days`: the seller has to re-authorize, and no automation can fix that.

**Idempotent order ingestion**:
```sql
create table public.marketplace_orders (
  tenant_id uuid, channel text, order_ref text,           -- order_sn / order_id
  status text, update_time bigint, payload jsonb,
  primary key (tenant_id, channel, order_ref)
);
insert into marketplace_orders values ($1,$2,$3,$4,$5,$6)
on conflict (tenant_id, channel, order_ref) do update
  set status = excluded.status, update_time = excluded.update_time, payload = excluded.payload
  where marketplace_orders.update_time < excluded.update_time;   -- ignore stale/out-of-order events
```

**Stock push with a per-SKU lock** ([[Redis]] node: `SET lock:stock:{channel}:{sku} <execution-id> NX PX 30000`, atomic so the lock always expires; only the caller that gets `OK` proceeds):
```text
compute available = on_hand - reserved - safety_buffer(channel)
→ skip if equal to last_pushed[channel][sku]
→ Shopee POST /api/v2/product/update_stock {item_id, stock_list:[{model_id, seller_stock:[{stock}]}]}
→ Lazada  POST /product/price_quantity/update (SellableQuantity per SellerSku)
→ TikTok  POST /product/202309/products/{product_id}/inventory/update {skus:[{id, inventory:[{quantity}]}]}
→ record last_pushed, release lock (DEL only if value = execution-id)
```

**Wrong way**:
```text
❌ Refreshing tokens inline in every workflow       → parallel workers burn the single-use refresh token, shop disconnects
❌ Trusting webhook payload status as final          → out-of-order pushes regress SHIPPED back to READY_TO_SHIP
❌ Pushing "stock = 50" from 3 workflows at once     → last writer wins, oversell during flash sales
❌ Storing partner_key / tokens in n8n Data Tables   → plaintext, readable by anyone with project access
❌ Polling every minute across all shops             → rate-limit bans during 11.11 / 12.12
```

## Patterns & Anti-patterns
| Pattern | When | Anti-pattern to avoid |
|---|---|---|
| Push → refetch detail → upsert with `update_time` guard | All order events | Applying push payloads directly |
| Scheduled reconcile poll over `update_time` | Always, alongside push | Push-only (silent gaps) |
| Central ledger, channels as replicas | Multi-channel stock | Each marketplace as its own truth |
| Per-channel safety buffer (e.g. 1–2 units, or 10% on hot SKUs) | Flash sales, slow channels | Pushing 100% of stock everywhere |
| Debounce stock pushes (coalesce 5–30 s per SKU) | High-velocity SKUs | One API call per ledger row |
| Leased token refresher in a single workflow | Every channel | Refresh-on-401 in every caller |
| SKU mapping table (`internal_sku ↔ item_id/model_id/SellerSku/sku_id`) | Variants | Matching on product names |

## Performance & Trade-offs
- **Rate limits** are per app + per shop + per endpoint and change without notice. Throttle with `Loop Over Items` + `Wait` at a conservative ~5 req/s per shop, back off on HTTP 429 or platform error codes, and batch where possible (Shopee `get_order_detail` takes ≤ 50 `order_sn`, TikTok order detail ≤ 50 IDs).
- **Mega-sale load** (9.9, 11.11, 12.12, Raya): order volume can jump 10–50×. Run the stock-push path on dedicated queue-mode workers ([[n8n - Queue Mode & Scaling]]) so backlogged order sync doesn't delay stock updates.
- **Push vs poll**: push gives seconds of latency, but delivery isn't guaranteed. A 10-minute poll bounds worst-case drift. Polling alone costs about 3 channels × N shops × 144 calls/day, which is fine for SMEs.
- **Execution data**: thousands of small executions per day. Set `EXECUTIONS_DATA_SAVE_ON_SUCCESS=none` and log to your own tables instead.
- **Buy vs build**: an aggregator (e.g. a Malaysian/SEA OMS such as SiteGiant, or a commercial multi-channel tool) already handles partner approval, signing and stock sync. Build in n8n only when the client needs custom flows such as ERP, MyInvois or WhatsApp.

## Tips & Reminders
> [!tip] In ZP's stack
> - Supabase/Postgres holds `marketplace_tokens`, `marketplace_orders`, `sku_map` and the `stock_ledger`. n8n does transport only, and Next.js admin screens edit the mappings and buffers.
> - Expose only `/webhook/marketplace/*` through [[Traefik]]/Cloudflare. Allow Cloudflare WAF bypass for the platform push IPs if challenges block them.
> - One partner app per platform for ZP, with each client shop authorized into it. Partner approval (business docs, use-case review) takes days to weeks, so start it in week 1 of the project.
> - Feed paid/completed orders into [[n8n - Accounting Integrations with Xero, QuickBooks & SQL Accounting]] using **net settlement** (marketplace fees, shipping subsidies, vouchers), not gross.

- Store money as integer sen. Platforms return strings/decimals in different currencies per region.
- Test with sandbox shops (Shopee test-stable, Lazada test seller, TikTok test shop) and keep sandbox and live credentials in separate rows.
- Map statuses to one internal enum (`pending|to_ship|shipped|delivered|cancelled|returned`) in one place.
- Set `GENERIC_TIMEZONE=Asia/Kuching`, but sign with UTC epoch. Clock skew on the VPS breaks signatures, so run `chrony`.
- **MyInvois**: marketplace buyers rarely give a TIN, so most sales go into the monthly **consolidated e-invoice** (submit within 7 days after month end). Buyers who ask for an individual e-invoice need a request flow. The platform's fee/commission e-invoices to the seller arrive separately and belong on the purchase side.

## Version Notes
| Date | Change relevant here |
|---|---|
| 2021–22 | Shopee moves to Open Platform **v2**. v1 retired, and shop authorization now issues tokens (v1 used static keys) |
| 2023-09 | TikTok Shop introduces **date-versioned APIs (`202309`)**, `shop_cipher` and the `x-tts-access-token` header. Legacy `/api/...` endpoints deprecated |
| 2024–26 | TikTok adds newer versions per module (e.g. `202312`, `202407`), so pin the version per endpoint and track deprecations in the partner center |
| 2025-12 | n8n 2.0: Code node runs in task runners, so `NODE_FUNCTION_ALLOW_BUILTIN` must be set on the runner, and `$env` is blocked (keep secrets in credentials/DB) |
| 2026 | Malaysia e-invoicing Phase 4 covers smaller sellers, so marketplace sellers increasingly need consolidated e-invoices (see sibling note caveats) |

> [!warning] Unverified — check before relying on this
> TikTok module version numbers beyond `202309` and the v1 retirement dates weren't verified this run.

## Critical Issues & Gotchas
> [!danger] Refresh-token race disconnects shops
> On Shopee each refresh returns a new refresh token. If two queue-mode workers refresh at once, one stores a token the platform has already rotated, and the next refresh fails. The seller must then re-authorize, and orders stop syncing silently. Use **one** leased refresher, persist atomically, and alert on any auth error code immediately.

> [!danger] Overselling is a seller-penalty event
> Cancelling for out-of-stock counts against seller metrics on all three platforms (penalty points, lower search ranking, possible listing restrictions). Use central reservation at order creation (even `UNPAID`), safety buffers, per-SKU locks and a reconcile job that compares channel stock with the ledger every hour.

> [!danger] Platform dependency
> Partner apps can be suspended for policy breaches, inactivity or data misuse (buyer PII must be masked or minimised, and PDPA applies — [[Supabase - Data Retention, PDPA & Account Deletion]]). API versions and fields get deprecated on short notice. Subscribe to partner-center announcements and keep a manual CSV export/import fallback.

- **Signature mismatches**: wrong timestamp unit (s vs ms), uppercase vs lowercase hex, signing `access_token` on TikTok (it's excluded), or a URL-encoded value in the string-to-sign.
- **Variants**: Shopee `model_id`, Lazada `SellerSku`, TikTok `sku_id`. Updating stock at item level on a variant product fails or zeroes other variants.
- **Shopee window limits**: `get_order_list` rejects ranges > 15 days, so backfill in chunks.
- **Webhook 200 timing**: respond quickly (< 3–5 s) or the platform retries and may disable pushes after repeated failures.
- **Multi-country Lazada/TikTok**: tokens and endpoints are per region. Never reuse an MY token against the SG host.

## Related
- [[n8n]]
- [[n8n - MyInvois e-Invoicing Integration]] — consolidated e-invoices for marketplace B2C sales
- [[n8n - Accounting Integrations with Xero, QuickBooks & SQL Accounting]] — net settlements into the books
- [[n8n - WhatsApp Commerce with Catalogs, Orders & Payments]] — another sales channel on the same stock ledger
- [[n8n - Code Node, Sub-workflows & Custom Nodes]] — signing library sub-workflow
- [[n8n - Error Handling & Workflow Patterns]] — retries, failure queues
- [[REST API - Webhooks & Idempotency]] — push verification and dedupe
- [[Redis]] — per-SKU locks · [[PostgreSQL]] — ledger and token store

## References
- Shopee Open Platform: https://open.shopee.com/developer-guide/16
- Lazada Open Platform: https://open.lazada.com/apps/doc/doc?nodeId=10450&docId=108068
- TikTok Shop Partner Center: https://partner.tiktokshop.com/docv2/page/sign-your-api-request
- TikTok Shop webhook verification (Hookdeck): https://hookdeck.com/webhooks/tiktok-shop/verify
- Lazada signing (seller center docs): https://lazada-sellercenter.readme.io/docs/signing-requests
- Shopee v2 token/refresh walkthrough: https://ithelp.ithome.com.tw/articles/10285190
- n8n Code node built-in modules: https://docs.n8n.io/hosting/configuration/environment-variables/nodes/
