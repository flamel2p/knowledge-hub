---
title: n8n - Telegram Bots & Internal Notifications
aliases: [n8n Telegram, Telegram bot, Telegram Trigger, BotFather, inline keyboard, callback_query, Telegram group topics, ops alerts Telegram, staff notifications, Telegram rate limits, parse_mode HTML]
type: deep-dive
domain: automation
tags: [domain/automation, type/deep-dive, topic/n8n, topic/telegram, topic/notifications]
status: draft
created: 2026-11-30
updated: 2026-11-30
version_checked: "Telegram Bot API (9.x line) · n8n 2.4x Telegram node + Telegram Trigger (Send and Wait) — 2026-11"
parent: "[[n8n]]"
related: ["[[n8n - Monitoring, Metrics & Alerting]]", "[[n8n - Forms, Approvals & Human-in-the-Loop Workflows]]", "[[n8n - Error Handling & Workflow Patterns]]", "[[n8n - Security, Credentials & Self-Hosting Hardening]]", "[[Supabase - Building a Shared Inbox with Realtime & Assignments]]", "[[n8n - WhatsApp Cloud API Workflows & Template Messaging]]"]
---

# n8n - Telegram Bots & Internal Notifications

> [!info] Deep dive of [[n8n]]

> [!abstract] TL;DR
> For **internal** messaging (ops alerts, staff notifications, approvals, daily reports), Telegram is the cheapest, most reliable channel for Malaysian SMEs. It's free, there are no template approvals, it has rich formatting and inline buttons, groups with **topics**, and solid APIs.
> - **Setup**: create a bot via **@BotFather**, add it to a staff group (with topics per area: Orders, Alerts, Approvals), then use n8n's **Telegram** node to send and the **Telegram Trigger** (webhook) to receive messages and button clicks.
> - **Use it for**: error/uptime alerts, new-order pings, approval buttons, daily sales summaries, and AI-agent handoff notifications.
> - **Don't use it for** customer messaging in Malaysia (customers are on WhatsApp). Bots can't message users who haven't started a chat.
> - **Rules**: respect rate limits (≈1 msg/s per chat, ~20/min per group), escape HTML in `parse_mode`, keep the bot token secret, and verify the chat ID before acting on button clicks.

## Concept
| Feature | Use |
|---|---|
| Bot token (BotFather) | Auth for Bot API. Treat as a secret |
| Chat ID / group ID | Destination (negative IDs for groups) |
| Topics (`message_thread_id`) | Separate streams in one group (Alerts, Orders) |
| Inline keyboard + `callback_query` | Approve/Reject buttons, quick actions |
| Telegram Trigger (webhook) | Receive messages, commands, button clicks |
| Send and Wait (n8n) | Built-in approval pattern ([[n8n - Forms, Approvals & Human-in-the-Loop Workflows]]) |
| Files/photos | Daily report PDFs, receipt images |

**Notification design**:

| Type | Destination | Format |
|---|---|---|
| Critical (site down, payment failures) | Alerts topic + mention on-call | Short, link to dashboard |
| Operational (new order, booking) | Orders topic | Key fields + deep link |
| Approvals | Approvals topic | Inline buttons |
| Daily/weekly summaries | Reports topic | Formatted summary + PDF |

## How It Works
```mermaid
flowchart LR
  EV["Events: errors, orders, approvals, cron reports"] --> N["n8n workflows"]
  N -->|"sendMessage (topic, HTML, buttons)"| TG["Telegram staff group (topics)"]
  TG -->|"button click (callback_query)"| TR["n8n Telegram Trigger"]
  TR --> CHK{"chat_id + user allowed?"}
  CHK -->|"yes"| ACT["Approve/assign/acknowledge in DB"]
  ACT -->|"editMessageText: ✅ Approved by Ali"| TG
```

## Practical Usage
**Send an alert to a group topic** (Telegram node or HTTP Request):
```http
POST https://api.telegram.org/bot{{TOKEN}}/sendMessage
Content-Type: application/json

{
  "chat_id": -1001234567890,
  "message_thread_id": 12,
  "parse_mode": "HTML",
  "text": "🚨 <b>Payment webhook failing</b>\nClient: Kedai ABC\nErrors (15 min): 23\n<a href=\"https://grafana.rarticle.my/d/pay\">Dashboard</a>",
  "disable_web_page_preview": true
}
```
**Escape dynamic text for HTML mode** (Code node):
```js
const esc = (s) => String(s ?? '').replace(/&/g, '&amp;').replace(/</g, '&lt;').replace(/>/g, '&gt;');
return [{ json: { text: `🛒 <b>New order</b> #${esc($json.code)}\n${esc($json.customer_name)} · RM ${($json.total_cents/100).toFixed(2)}` } }];
```
**Approval with inline buttons**:
```json
{
  "chat_id": -1001234567890, "message_thread_id": 15, "parse_mode": "HTML",
  "text": "Refund request RM 120 for order #A123",
  "reply_markup": { "inline_keyboard": [[
    { "text": "✅ Approve", "callback_data": "refund:approve:A123" },
    { "text": "❌ Reject",  "callback_data": "refund:reject:A123" }
  ]] }
}
```
**Handle the click** (Telegram Trigger on `callback_query`):
```text
Trigger (updates: callback_query)
  → IF chat.id == -1001234567890 AND from.id in allowed_approvers (Data Table)
  → Switch on callback_data prefix → Postgres update (idempotent: where status='pending')
  → answerCallbackQuery (toast "Done") → editMessageText ("✅ Approved by {{from.first_name}} at 14:32")
```
**Daily summary at 9 pm MYT** (Schedule → Postgres RPC → format → send to Reports topic).

**Wrong way**:
```text
❌ Bot token in workflow JSON exported to git      → anyone can impersonate the bot, read group messages
❌ Acting on callback_data without checking chat/user → anyone who finds the bot can approve refunds
❌ Unescaped customer names in HTML mode            → message send fails ("can't parse entities")
❌ One message per row for 500 orders               → rate limited (429), alerts delayed
```

## Patterns & Anti-patterns
| Pattern | When | Anti-pattern to avoid |
|---|---|---|
| One staff group with topics per stream | SME teams | Dozens of separate groups |
| Severity levels + dedupe/aggregation | Alerts | Alert storms ([[n8n - Monitoring, Metrics & Alerting]]) |
| Allow-list chat IDs and user IDs for actions | Buttons/commands | Trusting any sender |
| Edit messages to show final state | Approvals | New messages for every state change |
| Batch summaries instead of per-event spam | High volume | Notification fatigue |
| Separate bot per client (client-owned) | Agencies | One bot for all clients |

## Performance & Trade-offs
- **Rate limits**: roughly 30 messages/s globally per bot, ~1 msg/s per chat, ~20 msg/min per group. Bursts return 429 with `retry_after`, so queue and honour it ([[n8n - Error Handling & Workflow Patterns]]).
- **Telegram vs WhatsApp for staff**: Telegram is free, no templates, better bots, but staff may need to install it. WhatsApp internal groups can't be automated reliably via the Business API.
- **Webhook vs polling**: n8n's trigger registers a webhook. Only one webhook per bot, so use separate bots for prod/staging.
- **Group privacy mode**: bots only see commands/mentions unless privacy mode is disabled (BotFather). Disable only if needed.

## Tips & Reminders
> [!tip] In ZP's stack
> - **Default ops channel per client**: "Kedai ABC – Ops" group with topics Orders / Alerts / Approvals / Reports, and you plus the owner as members. Include it in the handover ([[n8n - Managing Multiple Client Instances]]).
> - **AI agent handoff**: notify the Approvals/Support topic when the WhatsApp bot hands off, with a deep link into the shared inbox ([[Supabase - Building a Shared Inbox with Realtime & Assignments]]).
> - **Your own monitoring**: a private "Rarticle Ops" group receives cross-client critical alerts only.

- Store tokens in n8n credentials, never in node parameters/expressions exported to git ([[n8n - Security, Credentials & Self-Hosting Hardening]]).
- Use `disable_notification: true` for low-priority messages.
- Pin a "how to use this group" message for client staff.
- Rotate the bot token via BotFather if a former staff member had access to workflows.

## Version Notes
| Date | Change relevant here |
|---|---|
| 2022 | Forum topics in groups (`message_thread_id`) |
| 2023–25 | Bot API updates (reactions, business features, mini apps) |
| n8n 1.x–2.x | Telegram node + Trigger. Send and Wait approvals |

> [!warning] Unverified — check before relying on this
> Current Bot API version and exact rate-limit numbers aren't officially fixed and weren't verified this run. Treat limits as approximate and handle 429 `retry_after`.

## Critical Issues & Gotchas
> [!danger] Leaked bot tokens and open bots
> A leaked token lets attackers send messages as the bot, read messages it receives, and trigger your workflows. Bots without chat/user allow-lists accept commands from anyone who finds them. Keep tokens in credentials, rotate on suspicion, and validate `chat.id` and `from.id` before any action.

> [!danger] Sensitive data in chat groups
> Posting full customer phone numbers, IC numbers, addresses or payment details into staff groups spreads personal data to every member's devices, including ex-staff who weren't removed. Send minimal identifiers with links to the authenticated admin, and review group membership regularly (PDPA).

- **Webhook conflicts**: setting a webhook in another tool overrides n8n's. One webhook per bot.
- **Message length limit** (~4,096 chars). Split long reports or send as files.
- **Callback data limit** (~64 bytes). Use short IDs.
- **Time zones** in summaries: format in Asia/Kuala_Lumpur explicitly.

## Related
- [[n8n]]
- [[n8n - Monitoring, Metrics & Alerting]] — what to alert on
- [[n8n - Forms, Approvals & Human-in-the-Loop Workflows]] — approval patterns
- [[n8n - Error Handling & Workflow Patterns]] — retries and rate limits
- [[n8n - Security, Credentials & Self-Hosting Hardening]] — token storage
- [[Supabase - Building a Shared Inbox with Realtime & Assignments]] — handoff destination

## References
- https://core.telegram.org/bots/api
- https://core.telegram.org/bots/faq#my-bot-is-hitting-limits-how-do-i-avoid-this
- https://docs.n8n.io/integrations/builtin/app-nodes/n8n-nodes-base.telegram/
- https://docs.n8n.io/integrations/builtin/trigger-nodes/n8n-nodes-base.telegramtrigger/
- https://core.telegram.org/bots/features#botfather
