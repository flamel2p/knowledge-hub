---
title: n8n - WhatsApp Commerce with Catalogs, Orders & Payments
aliases: [WhatsApp commerce, WhatsApp catalog, Commerce Manager, single product message, multi-product message, catalog message, WhatsApp cart order webhook, conversational commerce, payment link WhatsApp, FPX link WhatsApp, WhatsApp order flow]
type: deep-dive
domain: automation
tags: [domain/automation, type/deep-dive, topic/n8n, topic/whatsapp, topic/commerce]
status: draft
created: 2026-11-30
updated: 2026-11-30
version_checked: "WhatsApp Cloud API commerce (catalogs via Commerce Manager, product/multi-product/catalog messages, order webhooks) · native WhatsApp payments not generally available in Malaysia (verify) — 2026-11"
parent: "[[n8n]]"
related: ["[[n8n - WhatsApp Flows & Interactive Messages]]", "[[n8n - WhatsApp Cloud API Workflows & Template Messaging]]", "[[Next.js - Payments with Stripe & Malaysian Gateways]]", "[[AI Agents - Customer Support Agents for WhatsApp & Messaging]]", "[[n8n - MyInvois e-Invoicing Integration]]", "[[REST API - Webhooks & Idempotency]]"]
---

# n8n - WhatsApp Commerce with Catalogs, Orders & Payments

> [!info] Deep dive of [[n8n]]

> [!abstract] TL;DR
> Many Malaysian SMEs already sell on WhatsApp manually. Structured **conversational commerce** turns it into a flow:
> 1. **Catalog**: products in a Meta catalog (Commerce Manager), linked to the WhatsApp Business account and synced from your database.
> 2. **Discovery**: send **single-product**, **multi-product** (sections, up to ~30 items) or **catalog** messages.
> 3. **Cart**: the customer builds a cart in WhatsApp and sends it, and you receive an **`order` webhook** with product IDs, quantities and prices.
> 4. **Checkout**: validate stock/prices server-side, create the order, send a **payment link** (FPX/DuitNow/card via Billplz/Stripe) in a CTA URL button. Native in-WhatsApp payments aren't generally available for Malaysian businesses.
> 5. **Post-purchase**: payment webhook → confirmation template, fulfilment updates, e-invoice if in scope.

## Concept
| Element | What it is | Notes |
|---|---|---|
| Catalog | Products in Meta Commerce Manager | Sync via Catalog API/feeds from your DB |
| `retailer_id` | Your SKU in the catalog | Map back to your products table |
| Single product message | One product card with "View" | Inside 24 h window |
| Multi-product message | Up to ~30 products in sections | Curated lists (menus, bestsellers) |
| Catalog message | Opens full catalog | Template variant for outside window |
| Order webhook | Customer-submitted cart | `messages[].type = "order"` with `product_items` |
| Payment | Link to gateway (CTA URL) | Webhook confirms payment |
| Order status | Your DB + template updates | "Preparing", "Out for delivery" |

**Where data lives**:

| Data | Source of truth | Synced to |
|---|---|---|
| Products, prices, stock | Postgres (Supabase) | Meta catalog (periodic/feed) |
| Carts submitted | WhatsApp → webhook | `orders` table |
| Payments | Gateway | `orders.payment_status` |
| Conversations | `messages` table | Inbox UI |

## How It Works
```mermaid
sequenceDiagram
  participant C as Customer
  participant M as WhatsApp (Meta)
  participant N as n8n / Edge Function
  participant DB as Postgres
  participant G as Payment gateway
  N->>M: multi-product message (bestsellers)
  C->>M: adds items, sends cart
  M->>N: webhook type=order {catalog_id, product_items[retailer_id, qty, price]}
  N->>DB: validate SKUs, current price, stock → create order (idempotent by wamid)
  N->>G: create payment (FPX/DuitNow/card) → link
  N->>M: CTA URL "Pay RM 86.00"
  G->>N: payment webhook (paid)
  N->>DB: order paid → reserve stock
  N->>M: confirmation template + pickup/delivery details
```

## Practical Usage
**Multi-product message** (HTTP Request node → `/{PHONE_NUMBER_ID}/messages`):
```json
{
  "messaging_product": "whatsapp", "to": "60123456789", "type": "interactive",
  "interactive": {
    "type": "product_list",
    "header": { "type": "text", "text": "Menu hari ini" },
    "body": { "text": "Pilih item dan hantar troli anda" },
    "action": {
      "catalog_id": "1234567890",
      "sections": [
        { "title": "Nasi", "product_items": [ { "product_retailer_id": "NL-001" }, { "product_retailer_id": "NL-002" } ] },
        { "title": "Minuman", "product_items": [ { "product_retailer_id": "TH-010" } ] }
      ]
    }
  }
}
```
**Handle the order webhook** (Code node after webhook):
```js
const msg = $json.entry[0].changes[0].value.messages[0];
if (msg.type !== 'order') return [];
return [{ json: {
  wamid: msg.id, from: msg.from,
  catalogId: msg.order.catalog_id,
  items: msg.order.product_items.map(i => ({ sku: i.product_retailer_id, qty: i.quantity, waPrice: i.item_price, currency: i.currency })),
} }];
```
**Validate and create the order** (Postgres function, server-side prices win):
```sql
create or replace function public.create_wa_order(p_tenant uuid, p_wamid text, p_phone text, p_items jsonb)
returns uuid language plpgsql security definer set search_path = '' as $$
declare v_order uuid; v_total int := 0; r record;
begin
  select id into v_order from public.orders where tenant_id = p_tenant and source_ref = p_wamid;
  if found then return v_order; end if;                        -- idempotent on Meta retries
  insert into public.orders (tenant_id, customer_phone, source, source_ref, status)
  values (p_tenant, p_phone, 'whatsapp', p_wamid, 'awaiting_payment') returning id into v_order;
  for r in select (i->>'sku') sku, (i->>'qty')::int qty from jsonb_array_elements(p_items) i loop
    insert into public.order_items (order_id, product_id, qty, unit_price_cents)
    select v_order, p.id, r.qty, p.price_cents from public.products p
    where p.tenant_id = p_tenant and p.sku = r.sku and p.active and p.stock >= r.qty;
    if not found then raise exception 'unavailable:%', r.sku; end if;
  end loop;
  select sum(qty * unit_price_cents) into v_total from public.order_items where order_id = v_order;
  update public.orders set total_cents = v_total where id = v_order;
  return v_order;
end $$;
```
**Send the payment link** (CTA URL button):
```json
{ "type": "interactive", "interactive": { "type": "cta_url",
  "body": { "text": "Jumlah: RM 86.00. Bayar dalam 30 minit untuk sahkan pesanan." },
  "action": { "name": "cta_url", "parameters": { "display_text": "Bayar sekarang", "url": "https://pay.client.my/o/8f3a…" } } } }
```
**Catalog sync** (scheduled n8n workflow): products changed since last sync → Catalog API batch update (price, availability, image URL) → log errors.

**Wrong way**:
```text
❌ Trusting item_price from the order webhook        → stale catalog prices or tampered carts charged
❌ No idempotency on wamid                           → duplicate orders when Meta retries the webhook
❌ Catalog edited manually in Commerce Manager        → drift from DB stock/prices
❌ Payment collected by bank transfer screenshot      → manual verification, fraud, no reconciliation
```

## Patterns & Anti-patterns
| Pattern | When | Anti-pattern to avoid |
|---|---|---|
| DB as truth, catalog synced | Always | Two places to edit products |
| Server-side price/stock validation | Every order | Charging webhook prices |
| Payment link with expiry + webhook confirmation | Checkout | Manual payment confirmation |
| Stock reservation on payment, release on expiry | Limited stock | Overselling |
| Order status templates (utility category) | Post-purchase | Free-form messages outside window |
| AI agent answers questions, catalog handles selection | Mixed flows | LLM parsing orders from free text ([[AI Agents - Customer Support Agents for WhatsApp & Messaging]]) |
| WhatsApp Flows for delivery address/slot | Checkout details | Many back-and-forth messages ([[n8n - WhatsApp Flows & Interactive Messages]]) |

## Performance & Trade-offs
- **Catalog vs Flows vs web shop**: catalogs give native product browsing, but limited checkout. Flows collect structured details. A web checkout link (Next.js) gives full control (vouchers, delivery fees, payment methods). Most SMEs combine catalog browsing + web/payment link checkout.
- **Catalog sync latency**: Meta processes updates asynchronously, so recently changed prices may lag. That's why server-side validation is mandatory.
- **Message costs**: product/catalog messages inside the 24 h window are part of service conversations. Templates for order updates are billed per message (utility) ([[n8n - WhatsApp Cloud API Workflows & Template Messaging]]).
- **Volume**: n8n handles SME volumes. Peak promos (flash sales) need queue mode and idempotent handlers.

## Tips & Reminders
> [!tip] In ZP's stack
> - **Target clients**: home-based F&B, bakeries, florists, small retailers who already take orders by WhatsApp chat. A catalog + payment link + order dashboard removes hours of manual work.
> - **Payments**: Billplz/ToyyibPay/Stripe payment links with FPX/DuitNow QR. The gateway webhook marks orders paid ([[Next.js - Payments with Stripe & Malaysian Gateways]]).
> - **Back office**: orders appear in the shared inbox/admin dashboard, and e-invoices are issued where in scope ([[n8n - MyInvois e-Invoicing Integration]]).

- Use BM/EN/ZH product names and descriptions as the client's customers expect.
- Keep images small and square, hosted on a fast CDN (catalog requirements).
- Expire unpaid orders after N minutes and notify the customer.
- Track conversion: catalog views → carts → paid orders.

## Version Notes
| Date | Change relevant here |
|---|---|
| 2021–22 | WhatsApp Business API commerce messages (single/multi-product) |
| 2023–24 | Catalog messages, catalog templates. Cloud API standard |
| 2025 | Per-message pricing. Flows widely used for checkout details |
| 2025–26 | Native payments limited to specific markets (e.g. India, Brazil). Malaysian merchants use payment links |

> [!warning] Unverified — check before relying on this
> Current product list limits (items/sections), the order webhook schema fields, catalog API endpoints, and the availability of native WhatsApp payments in Malaysia weren't verified this run. Check Meta's commerce messaging docs before building.

## Critical Issues & Gotchas
> [!danger] Charging the wrong price or overselling
> Catalog prices and availability lag behind your database, and webhook cart data is client-supplied. Charging `item_price` from the webhook or skipping stock checks leads to undercharging, overselling and refunds. Always recompute totals from your DB, reserve stock on payment, and tell the customer if an item became unavailable.

> [!danger] Commerce policy violations block the catalog
> Meta's Commerce Policies restrict categories (e.g. alcohol, tobacco, supplements, some health products, weapons, digital services). Listing restricted items can get the catalog or account restricted, which stops the client's sales channel. Review the client's product range against Commerce Policies before building.

- **Duplicate webhooks** for the same order are common. Dedupe on `wamid`.
- **Image URLs** must be publicly reachable for catalog sync. Private buckets need signed/CDN URLs.
- **Currency**: keep MYR consistently in catalog and gateway.
- **Order changes after payment**: handle via staff in the inbox and refunds through the gateway, not by editing paid orders silently.

## Related
- [[n8n]]
- [[n8n - WhatsApp Flows & Interactive Messages]] — structured checkout details
- [[n8n - WhatsApp Cloud API Workflows & Template Messaging]] — templates, windows, pricing
- [[Next.js - Payments with Stripe & Malaysian Gateways]] — payment links and webhooks
- [[AI Agents - Customer Support Agents for WhatsApp & Messaging]] — Q&A around ordering
- [[REST API - Webhooks & Idempotency]] — idempotent order creation

## References
- https://developers.facebook.com/docs/whatsapp/cloud-api/guides/sell-products-and-services
- https://developers.facebook.com/docs/whatsapp/cloud-api/guides/sell-products-and-services/receive-orders
- https://developers.facebook.com/docs/marketing-api/catalog
- https://www.facebook.com/policies_center/commerce
- https://developers.facebook.com/docs/whatsapp/cloud-api/messages/interactive-cta-url-messages
