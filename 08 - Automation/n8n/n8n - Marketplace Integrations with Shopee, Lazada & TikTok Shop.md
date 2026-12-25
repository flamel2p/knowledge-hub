---
title: n8n - Marketplace Integrations with Shopee, Lazada & TikTok Shop
aliases: [n8n Shopee, n8n Lazada, n8n TikTok Shop, Shopee Open Platform, Lazada Open Platform, TikTok Shop Partner API, marketplace order sync, multi-channel inventory sync, oversell prevention, marketplace settlement reconciliation]
type: deep-dive
domain: automation
tags: [domain/automation, type/deep-dive, topic/n8n, topic/e-commerce, topic/integrations]
status: draft
created: 2026-12-25
updated: 2026-12-25
version_checked: "n8n 2.4x · Shopee Open Platform API v2 · Lazada Open Platform (REST, sha256) · TikTok Shop Partner API 202309+ — 2026-12"
parent: "[[n8n]]"
related: ["[[n8n - Accounting Integrations with Xero, QuickBooks & SQL Accounting]]", "[[n8n - MyInvois e-Invoicing Integration]]", "[[n8n - Error Handling & Workflow Patterns]]", "[[n8n - Queue Mode & Scaling]]", "[[REST API - Webhooks & Idempotency]]", "[[Redis - Rate Limiting & Distributed Locks]]", "[[PostgreSQL]]"]
---

# n8n - Marketplace Integrations with Shopee, Lazada & TikTok Shop

> [!info] Deep dive of [[n8n]]

> [!abstract] TL;DR
> n8n has no first-party nodes for Shopee, Lazada or TikTok Shop, so you build each integration from **HTTP Request + Code nodes** (HMAC-SHA256 signing) and a **Postgres-backed token store**.
> - **Orders**: webhooks give low latency, and a polling sweep is the safety net. Upsert by `(channel, shop_id, order_id)` and drop stale updates.
> - **Inventory**: **Postgres is the single source of truth**. Reserve stock atomically, then push `available` to every channel through a debounced, rate-paced queue.
> - **Money**: reconcile **escrow/settlement fees** into accounting. Never book gross order value as cash received.

## Concept
| | Shopee Open Platform v2 | Lazada Open Platform | TikTok Shop Partner API (202309+) |
|---|---|---|---|
| Auth model | Shop authorizes the partner app (OAuth-like redirect with `code`) → `/api/v2/auth/token/get` | OAuth via `auth.lazada.com` → `/auth/token/create` | OAuth via `auth.tiktok-shops.com` → `/api/v2/token/get` |
| Access token | ~4 h (`expire_in: 14400`) | Live app ~30 d; Testing app ~7 d | ~7 d (expiry is an **absolute Unix ts**) |
| Refresh token | ~30 d, **rotates on every refresh (single-use)** | Live ~180 d; Testing ~30 d | Longer-lived. Returned with an absolute expiry |
| Re-auth | Shop authorization expires (~365 d). Seller must re-authorize | When the refresh token expires | When the refresh token expires or the seller revokes |
| Signing | HMAC-SHA256(partner_key, `partner_id+path+timestamp[+access_token+shop_id]`), lowercase hex | HMAC-SHA256(app_secret, `api_path + sorted(k+v)`), **UPPERCASE** hex, ms timestamp | HMAC-SHA256(app_secret, `secret + path + sorted(k+v) + body + secret`), lowercase hex |
| Token transport | `access_token` query param | `access_token` query param | `x-tts-access-token` header. Shop APIs also need `shop_cipher` |
| Region routing | `partner.shopeemobile.com` (live) / test-stable host | Per-country host: `api.lazada.com.my/rest` | Global `open-api.tiktokglobalshop.com` |
| Push | Push Mechanism. `Authorization` = HMAC(partner_key, `url\|body`) | LPM (Lazada Push Mechanism) | Webhooks per event type. `Authorization` = HMAC(app_secret, `app_key+body`) |
| Rate limits | Per partner/shop/API, error `error_too_many_request`-style | Per app/seller/API (`ApiCallLimit`-style) | Per app/shop/API QPS. HTTP 429 |

> [!warning] Unverified — check before relying on this
> Searches confirmed Shopee's 4 h access token, HMAC-SHA256 on all three platforms, Lazada's 30/180 d Live and 7/30 d Testing lifetimes, TikTok's `x-tts-access-token` header and the 202309 version floor. They came from **third-party SDKs and guides, not official docs**. Not verified: Shopee's 30 d refresh and 365 d authorization, the exact push-signature base strings, error codes and numeric rate limits. Check each partner console before going live.

**Status vocabulary** (normalize into your own enum):

| Normalized | Shopee | Lazada | TikTok Shop |
|---|---|---|---|
| `pending_payment` | `UNPAID` | `unpaid` | `UNPAID`, `ON_HOLD` |
| `to_ship` | `READY_TO_SHIP`, `PROCESSED` | `pending`, `packed`, `ready_to_ship` | `AWAITING_SHIPMENT`, `AWAITING_COLLECTION` |
| `shipped` | `SHIPPED` | `shipped` | `IN_TRANSIT` |
| `completed` | `COMPLETED` | `delivered` | `DELIVERED`, `COMPLETED` |
| `cancelled` | `CANCELLED`, `IN_CANCEL` | `canceled` | `CANCELLED` |
| `returned` | `TO_RETURN` | `returned` | return/refund APIs (separate resource) |

## How It Works
```mermaid
flowchart LR
  P["Push: Shopee / Lazada LPM / TikTok webhook"] --> WH["n8n webhook: verify HMAC, insert event, 200 fast"]
  POLL["Schedule: poll by update_time (overlap 10 min)"] --> EV
  WH --> EV[("marketplace_events (unique event key)")]
  EV --> SYNC["Worker: fetch order detail, upsert orders"]
  SYNC --> INV[("Postgres inventory: on_hand, reserved")]
  INV -->|"dirty SKUs → Redis set"| PUSH["Stock pusher: paced per channel/shop"]
  PUSH --> MKT["update_stock APIs ×3"]
  SYNC --> FIN["Settlement sync → accounting + MyInvois"]
```

1. **Ingress**: verify the signature on the **raw body**, insert into `marketplace_events` with `ON CONFLICT DO NOTHING`, and respond 200. Pushes only carry IDs and statuses, so always re-fetch order detail.
2. **Polling sweep** (every 5–15 min): list orders by `update_time` from a saved cursor, minus an overlap window. Pushes get dropped, reordered and duplicated.
3. **Order upsert**: apply only if the incoming `update_time` is newer. Status transitions then drive reservation changes.
4. **Stock push**: a debounced sweep (30–60 s) sends `available` per SKU per channel.
5. **Finance**: when an order completes, or on the payout schedule, pull escrow/statement detail. Post the net payout and fees ([[n8n - Accounting Integrations with Xero, QuickBooks & SQL Accounting]]).

## Practical Usage
**Signing in a Code node** (n8n 2.x task runners need `NODE_FUNCTION_ALLOW_BUILTIN=crypto` on the runner container):
```js
// Code node — Run Once for All Items. Input: { channel, path, query, body, secrets... }
const crypto = require('crypto');
const hmac = (key, msg) => crypto.createHmac('sha256', key).update(msg, 'utf8').digest('hex');

function signShopee({ partnerId, partnerKey, path, accessToken = '', shopId = '' }) {
  const timestamp = Math.floor(Date.now() / 1000);               // seconds
  const sign = hmac(partnerKey, `${partnerId}${path}${timestamp}${accessToken}${shopId}`);
  return { partner_id: partnerId, timestamp, sign, ...(accessToken && { access_token: accessToken, shop_id: shopId }) };
}

function signLazada({ appKey, appSecret, apiPath, params }) {
  const q = { ...params, app_key: appKey, timestamp: Date.now(), sign_method: 'sha256' }; // ms
  const base = apiPath + Object.keys(q).sort().map(k => k + q[k]).join('');
  return { ...q, sign: hmac(appSecret, base).toUpperCase() };
}

function signTikTok({ appKey, appSecret, path, query, bodyString = '' }) {
  const q = { ...query, app_key: appKey, timestamp: Math.floor(Date.now() / 1000) };
  const base = Object.keys(q).filter(k => k !== 'sign' && k !== 'access_token').sort()
    .map(k => k + q[k]).join('');
  return { ...q, sign: hmac(appSecret, appSecret + path + base + bodyString + appSecret) };
}

const signers = { shopee: signShopee, lazada: signLazada, tiktok: signTikTok };
return $input.all().map(item => ({
  json: { channel: item.json.channel, query: signers[item.json.channel](item.json.signInput) },
  pairedItem: item.pairedItem,
}));
```
- **TikTok `bodyString`** must be the byte-identical string you send. In HTTP Request, set Body Content Type to **Raw / JSON string** so n8n doesn't re-serialize it.
- **Webhook verify**: use the same `hmac()` plus `crypto.timingSafeEqual`. The Webhook node needs **Raw Body** enabled, because `JSON.stringify($json.body)` won't round-trip.

**Token store and race-safe refresh** ([[PostgreSQL]] / [[Supabase]]):
```sql
create table marketplace_credentials (
  tenant_id uuid not null, channel text not null, shop_id text not null,
  access_token_enc bytea not null, refresh_token_enc bytea not null,   -- pgcrypto / Vault-encrypted
  access_expires_at timestamptz not null, refresh_expires_at timestamptz,
  shop_cipher text, region text, status text not null default 'active', -- active|reauth_required
  version int not null default 0, refresh_lease_until timestamptz, updated_at timestamptz default now(),
  primary key (tenant_id, channel, shop_id)
);
-- Scheduled every 15 min: atomically lease rows expiring within 60 min (n8n autocommits each query,
-- so SELECT ... FOR UPDATE would release its lock before the HTTP refresh call)
update marketplace_credentials
   set refresh_lease_until = now() + interval '2 min'
 where status = 'active' and access_expires_at < now() + interval '60 min'
   and (refresh_lease_until is null or refresh_lease_until < now())
returning *;
-- After a successful refresh, write BOTH new tokens in the same transaction:
update marketplace_credentials
   set access_token_enc = $1, refresh_token_enc = $2, access_expires_at = $3,
       refresh_expires_at = $4, version = version + 1, refresh_lease_until = null, updated_at = now()
 where tenant_id = $5 and channel = $6 and shop_id = $7 and version = $8;
```
- Only the scheduled refresher refreshes. Request paths read the token and, on an auth error, enqueue a refresh instead of refreshing inline.
- A failed refresh (invalid/expired refresh token) sets `status='reauth_required'` and sends the seller a re-auth link (Telegram/WhatsApp). Don't retry blindly.

**Order upsert with stale-update guard**:
```sql
insert into mp_orders (channel, shop_id, order_id, status, update_time, payload)
values ($1, $2, $3, $4, $5, $6)
on conflict (channel, shop_id, order_id) do update
   set status = excluded.status, update_time = excluded.update_time, payload = excluded.payload
 where mp_orders.update_time < excluded.update_time
returning (xmax = 0) as inserted, status;        -- no row returned = stale/duplicate → skip side effects
```

**Atomic reservation (oversell prevention)**:
```sql
-- available = on_hand - reserved - safety_buffer; one row per SKU (master), not per channel
update inventory set reserved = reserved + $qty
 where sku = $sku and on_hand - reserved - safety_buffer >= $qty
returning on_hand - reserved - safety_buffer as available;   -- 0 rows → oversold: alert + cancel flow
-- shipped:   on_hand -= qty, reserved -= qty      cancelled/unpaid timeout: reserved -= qty
```
- Reserve on **first sight in any open status**, including `UNPAID`, because the marketplaces already hold stock there. Release on cancel.
- Record every movement in `inventory_ledger(order_ref, sku, delta, reason)` with a unique `(order_ref, sku, reason)`. Replays become no-ops.

**Wrong way**:
```text
❌ Each channel's stock as truth, syncing channel→channel      → ping-pong loops, oversell during flash sales
❌ Pushing absolute stock per order event, unpaced             → 429s and stale overwrites (last-writer-wins)
❌ Two n8n workers refreshing the same Shopee token            → rotated refresh token lost → seller re-auth
❌ Trusting webhooks only                                      → silently missing orders after an outage
❌ Booking order total as revenue/cash                         → books never match payouts (fees, vouchers, shipping)
```

## Patterns & Anti-patterns
| Pattern | When | Anti-pattern to avoid |
|---|---|---|
| Webhook ingest table + async processing | All push events | Business logic inside the webhook execution |
| Webhook + polling sweep by `update_time` cursor | Order sync | Webhook-only or full re-list every run |
| Master SKU ↔ channel item/model/SKU mapping table | Multi-channel catalogs | Matching by product title |
| Per-channel allocation % + safety buffer | Campaigns (11.11, 12.12, payday) | Publishing 100% of stock to every channel |
| Dirty-SKU set in [[Redis]] + debounced pusher | Inventory push | Per-order stock calls |
| Token bucket per `(channel, shop, api)` | Every outbound call | Fixed `Wait` nodes guessed by hand |
| Single scheduled refresher with row lock | Token lifecycle | Inline refresh on 401 by any worker |

## Performance & Trade-offs
- **Pacing**: implement a Redis token bucket ([[Redis - Rate Limiting & Distributed Locks]]) in a reusable sub-workflow. Back off exponentially on rate-limit errors and respect `Retry-After` where present. Batch endpoints, such as multi-SKU stock updates and order-detail lists of up to ~50 IDs, cut call volume 10–50×.
- **Latency vs safety**: a 30–60 s debounce on stock pushes is the sweet spot. Shorter wastes quota, longer widens the oversell window in flash sales. Raise `safety_buffer` for hot SKUs during campaigns.
- **Throughput**: one SME shop does roughly hundreds to low thousands of orders a day, and even 3 channels × 5 shops fit easily in [[n8n - Queue Mode & Scaling|queue mode]] with 2 workers. The bottleneck is the platform quota, not n8n.
- **Execution data**: polling sweeps produce lots of executions. Keep `EXECUTIONS_DATA_SAVE_ON_SUCCESS=none` and store the raw payload in your own tables.
- **Build vs buy**: middleware such as SiteGiant or BigSeller covers basic multi-channel stock. Custom n8n pays off when clients need their own POS/ERP as the source of truth, custom fee reconciliation or MyInvois linkage.

## Tips & Reminders
> [!tip] In ZP's stack
> - Self-hosted n8n in **queue mode**. Put the webhook processors (`/webhook/*` only, via [[Traefik]]) in front, and keep the Shopee, Lazada and TikTok webhooks as thin ingest workflows.
> - Use **Supabase/PostgreSQL** for the credential store, orders, inventory and ledger. Keep secrets in [[Supabase - Vault, Secrets & Encrypted Columns|Vault]] or pgcrypto, and use a DB role that only n8n can use.
> - Use **Redis** for dirty-SKU sets, token buckets and short-lived locks. It's the same instance as the Bull queue, with a separate key prefix such as `mp:`.
> - A Code node can't read n8n credentials, so secrets pulled from Postgres show up in that execution's data. For production, wrap signing in a **custom node with a credential type** ([[n8n - Code Node, Sub-workflows & Custom Nodes]]), or call a small signing sidecar.

> [!tip] Malaysian specifics
> - **SST**: platform commission, transaction and service fees are services, and the platform charges **8% service tax** on them. The seller's own SST on goods (5/10% sales tax) applies only if the seller is registered. The accountant decides the tax codes.
> - **Settlement**: Shopee pays from escrow after the buyer confirms receipt or auto-completion (`get_escrow_detail`). Lazada uses finance transaction details, and TikTok Shop uses `finance/202309/statements`. Post each payout to a **Marketplace Clearing** account with separate commission, fee, voucher, shipping and adjustment lines. The clearing balance should net to zero per payout.
> - **MyInvois**: most marketplace buyers are B2C, so use **monthly consolidated e-invoices** unless a buyer asks for an individual one. Platform fee invoices come from the platform to the seller ([[n8n - MyInvois e-Invoicing Integration]]). Check the current exemption threshold for small sellers.
> - Campaign spikes (11.11, 12.12, payday 25th) need a throttle plan and higher buffers. Test with sandbox shops before the campaign, not during it.

## Version Notes
| Date | Change relevant here |
|---|---|
| 2022 | Shopee API v1 shut down. v2 brings partner/shop signing and rotating refresh tokens |
| 2023-09+ | TikTok Shop versioned APIs (`/order/202309/...`). Pre-202309 calls are legacy. `shop_cipher` is required for shop-scoped calls |
| 2024-03 | Malaysia service tax rises 6% → 8% (affects platform fee lines) |
| 2025-12 | n8n 2.0: task runners on by default. The `crypto` builtin must be allow-listed, and `$env` is blocked, so secrets can't come from env in Code nodes |
| 2026 | All three platforms ship frequent minor API versions. Pin a version per endpoint and watch partner announcements |

## Critical Issues & Gotchas
> [!danger] Overselling during campaigns
> If each channel's stock is the truth, or stock pushes are unpaced or last-writer-wins, flash sales oversell. Seller-cancelled orders then hurt shop metrics: Shopee penalty points, Lazada and TikTok cancellation-rate limits, possible listing restrictions. Keep one master `inventory` row per SKU, reserve atomically, keep a safety buffer and alert on any reservation failure.

> [!danger] Lost refresh tokens → every shop goes dark
> Shopee rotates the refresh token on each use. Two queue-mode workers refreshing at once, or writing the new access token without the new refresh token, burns the chain and the seller must re-authorize. Serialize refreshes with an atomic lease (`UPDATE … SET refresh_lease_until … RETURNING`) or a Redis lock held across the HTTP call and write both tokens in one transaction. Alert at `refresh_expires_at - 7d` and on Shopee's yearly authorization expiry.

> [!danger] Signature and timestamp drift
> All three platforms reject requests whose timestamp is off by more than a few minutes. Run NTP on the host. Lazada wants **milliseconds** and uppercase hex. Shopee and TikTok want seconds and lowercase hex. A re-serialized JSON body breaks TikTok signatures and webhook verification.

- **Shopee shop vs merchant**: main/sub-account (CNSC/merchant) shops use `merchant_id` signing variants. Confirm the account type up front.
- **Lazada regions**: tokens and hosts are country-specific. A `.my` token against `.sg` fails with misleading errors.
- **Model/variation IDs**: Shopee `item_id+model_id`, Lazada `SkuId`/`SellerSku` and TikTok `product_id+sku_id` all need a mapping table. Deleted or re-listed products get new IDs.
- **Partial refunds/returns** arrive after completion and change settlement. Reprocess finance when the payout is released, not when the order completes.

## Related
- [[n8n]]
- [[n8n - Accounting Integrations with Xero, QuickBooks & SQL Accounting]] — clearing account, fee posting
- [[n8n - MyInvois e-Invoicing Integration]] — consolidated B2C e-invoices
- [[n8n - Error Handling & Workflow Patterns]] — retries, failure queues, error workflows
- [[n8n - Queue Mode & Scaling]] — workers, webhook processors
- [[REST API - Webhooks & Idempotency]] — dedupe and replay-safe handlers
- [[Redis - Rate Limiting & Distributed Locks]] — token buckets, refresh locks
- [[n8n - WhatsApp Commerce with Catalogs, Orders & Payments]] — another sales channel on the same inventory

## References
- https://open.shopee.com/developer-guide/4
- https://open.lazada.com/apps/doc/doc?nodeId=10450&docId=108068
- https://partner.tiktokshop.com/docv2/page/64f199619495ef0281851fd0
- https://lazada-sellercenter.readme.io/docs/signing-requests
- https://hookdeck.com/webhooks/tiktok-shop/verify.md
- https://developer.inlinex.com.sg/blog/shopee-api-integration-guide-sellers
- https://anythingmcp.com/guides/lazada-to-mcp
