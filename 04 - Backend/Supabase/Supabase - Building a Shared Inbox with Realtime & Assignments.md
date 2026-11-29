---
title: Supabase - Building a Shared Inbox with Realtime & Assignments
aliases: [shared inbox, Chatwoot alternative, team inbox, WhatsApp inbox, conversation assignment, agent assignment, Supabase Realtime chat, unread counts, typing indicators, human handoff inbox, omnichannel inbox]
type: deep-dive
domain: backend
tags: [domain/backend, type/deep-dive, topic/supabase, topic/realtime, topic/inbox]
status: draft
created: 2026-11-29
updated: 2026-11-29
version_checked: "Supabase Realtime (Postgres Changes, Broadcast, Presence; Broadcast from DB triggers) · WhatsApp Cloud API · Next.js 16.4 — 2026-11"
parent: "[[Supabase]]"
related: ["[[Supabase - Realtime, Presence & Broadcast]]", "[[AI Agents - Customer Support Agents for WhatsApp & Messaging]]", "[[n8n - WhatsApp Cloud API Workflows & Template Messaging]]", "[[Supabase - Row Level Security]]", "[[Supabase - Storage, Uploads & Image Transformations]]", "[[PostgreSQL - Locking, Deadlocks & Concurrency Control]]"]
---

# Supabase - Building a Shared Inbox with Realtime & Assignments

> [!info] Deep dive of [[Supabase]]

> [!abstract] TL;DR
> A team inbox (WhatsApp + web chat + Messenger) lets SME staff reply to customers together, with assignment, internal notes and AI handoff. That's the core of a lean **Chatwoot replacement** on your own stack.
> - **Data model**: `contacts` → `conversations` (status, assignee, channel, last_message_at, unread) → `messages` (direction, body, media, provider message ID). Plus `conversation_events` for audit.
> - **Realtime**: use **Broadcast from database triggers** (or Postgres Changes for small teams) to push new messages and conversation updates per tenant channel. **Presence** shows who's online and viewing a conversation.
> - **Assignment**: atomic claim (`update … where assignee is null`), round-robin or least-busy auto-assign, and an `ai`/`human` mode flag for bot handoff.
> - **Inbound/outbound**: provider webhooks (Meta) → Edge Function/n8n → insert message. Replies → queue → provider API, with delivery status updates.

## Concept
| Entity | Key columns | Notes |
|---|---|---|
| `contacts` | tenant_id, phone_e164, name, channel IDs | Dedupe by phone |
| `conversations` | tenant_id, contact_id, channel, status (open/pending/resolved), assignee_id, mode (ai/human), last_message_at, unread_count | One open conversation per contact+channel |
| `messages` | conversation_id, direction (in/out/note), body, media_path, provider_msg_id (unique), status (sent/delivered/read/failed) | Idempotent by provider ID |
| `conversation_events` | conversation_id, actor, type (assigned/resolved/handoff), at | Audit trail |
| `agent_status` | user_id, online, max_open | For auto-assignment |

**Realtime options**:

| Mechanism | Scale | Pick it when… |
|---|---|---|
| Postgres Changes (`messages` table) | Small teams, low volume | Prototype/MVP |
| Broadcast from DB triggers (`realtime.broadcast_changes`/`realtime.send`) | Better fan-out, RLS on channels | Production inboxes |
| Presence | Who's online/viewing | "Ali is replying…" collision avoidance |

## How It Works
```mermaid
sequenceDiagram
  participant WA as WhatsApp (Meta)
  participant EF as Edge Function / n8n
  participant DB as Postgres
  participant RT as Realtime (tenant channel)
  participant UI as Agents' inbox (Next.js)
  WA->>EF: webhook (message, wamid)
  EF->>DB: upsert contact, conversation; insert message (unique wamid)
  DB->>RT: trigger broadcast 'message.created' to tenant:{id}
  RT-->>UI: new message → update list/unread
  UI->>DB: claim conversation (assignee = me if null)
  UI->>EF: send reply → queue → WhatsApp API
  WA->>EF: status webhook (delivered/read) → update message.status → broadcast
```

## Practical Usage
**Core tables** (abridged):
```sql
create table public.conversations (
  id uuid primary key default gen_random_uuid(),
  tenant_id uuid not null,
  contact_id uuid not null references public.contacts,
  channel text not null check (channel in ('whatsapp','webchat','messenger')),
  status text not null default 'open' check (status in ('open','pending','resolved')),
  mode text not null default 'ai' check (mode in ('ai','human')),
  assignee_id uuid,
  last_message_at timestamptz not null default now(),
  unread_count int not null default 0
);
create unique index one_open_conv on public.conversations (tenant_id, contact_id, channel) where status <> 'resolved';
create table public.messages (
  id bigint generated always as identity primary key,
  tenant_id uuid not null,
  conversation_id uuid not null references public.conversations on delete cascade,
  direction text not null check (direction in ('in','out','note')),
  body text, media_path text,
  provider_msg_id text unique,
  status text not null default 'received',
  created_at timestamptz not null default now()
);
create index on public.messages (conversation_id, created_at desc);
```
**Atomic claim** (prevents two agents taking the same chat):
```sql
create or replace function public.claim_conversation(p_id uuid) returns boolean
language sql security invoker set search_path = '' as $$
  with c as (
    update public.conversations
    set assignee_id = auth.uid(), mode = 'human'
    where id = p_id and assignee_id is null
    returning id
  ) select exists (select 1 from c);
$$;
```
**Broadcast from a trigger** (tenant-scoped private channel):
```sql
create or replace function public.broadcast_message() returns trigger
language plpgsql security definer set search_path = '' as $$
begin
  perform realtime.send(
    jsonb_build_object('conversation_id', new.conversation_id, 'id', new.id, 'direction', new.direction),
    'message.created', 'tenant:' || new.tenant_id::text, true);   -- private channel (RLS on realtime.messages)
  return null;
end $$;
create trigger messages_broadcast after insert on public.messages for each row execute function public.broadcast_message();
```
**Client subscription + presence** (Next.js):
```ts
const ch = supabase.channel(`tenant:${tenantId}`, { config: { private: true, presence: { key: userId } } })
  .on("broadcast", { event: "message.created" }, ({ payload }) => onNewMessage(payload))
  .on("presence", { event: "sync" }, () => setOnline(ch.presenceState()))
  .subscribe(async (s) => { if (s === "SUBSCRIBED") await ch.track({ viewing: currentConversationId }); });
```
**Auto-assign (least busy online agent)**:
```sql
select a.user_id from public.agent_status a
left join public.conversations c on c.assignee_id = a.user_id and c.status = 'open'
where a.tenant_id = $1 and a.online
group by a.user_id, a.max_open having count(c.id) < a.max_open
order by count(c.id) asc limit 1;
```
**Wrong way**:
```text
❌ Postgres Changes on messages for 50 agents across all tenants → fan-out cost + RLS evaluation per subscriber
❌ "UPDATE set assignee = me" without the is-null check         → two agents reply to the same customer
❌ Inserting webhook messages without unique provider IDs      → duplicates when Meta retries
❌ Sending replies synchronously from the UI to Meta            → failures lost; no retry/status tracking
```

## Patterns & Anti-patterns
| Pattern | When | Anti-pattern to avoid |
|---|---|---|
| Broadcast via DB triggers on private tenant channels | Production | Public channels with tenant IDs guessable |
| Atomic claim + presence "viewing" indicators | Teams > 1 agent | Collisions and double replies |
| `mode = ai/human` with handoff events | AI + human support | Bot replying during human takeover ([[AI Agents - Customer Support Agents for WhatsApp & Messaging]]) |
| Outbound queue with status updates | Sending | Fire-and-forget |
| Internal notes as `direction = 'note'` (never sent) | Collaboration | Separate notes system |
| Pagination by `created_at` + id (keyset) | Long conversations | Loading full history |
| Media in private Storage + signed URLs | Images/voice notes | Public buckets ([[Supabase - Storage, Uploads & Image Transformations]]) |

## Performance & Trade-offs
- **Build vs buy**: Chatwoot gives a full feature set but costs ops (Rails, Sidekiq, Redis, Postgres) and customization limits. A focused Supabase inbox fits your stack and AI agent tightly, but you own every feature (search, SLA timers, reports, mobile app).
- **Realtime scale**: Broadcast from DB scales better than Postgres Changes. Check per-plan connection and message limits ([[Supabase - Realtime, Presence & Broadcast]]).
- **Unread counts**: maintaining counters in triggers is cheap but contention-prone at high volume. Compute per agent/view lazily if needed.
- **Search**: Postgres FTS on messages is fine for SME volumes. Add a trigram/FTS index on `body`.

## Tips & Reminders
> [!tip] In ZP's stack
> - **MVP scope** for an SME inbox: WhatsApp channel, conversation list with filters (mine/unassigned/all), claim/assign/resolve, internal notes, AI handoff, templates for out-of-window replies, and basic reports (first response time). Skip omnichannel until a client pays for it.
> - **Reuse**: the same `messages` table feeds the AI agent's memory and analytics. One source of truth ([[n8n - WhatsApp Cloud API Workflows & Template Messaging]]).
> - **Productizable**: it pairs with the WhatsApp AI agent as a single offer: bot first, team inbox for handoff.

- Enforce RLS: agents see only their tenant's conversations, and optionally only assigned ones for junior staff ([[Supabase - Row Level Security]]).
- Track SLA metrics: first response time, resolution time, reopened rate.
- Respect the WhatsApp 24-hour window in the reply UI (template picker outside the window).
- Retention policy for conversations and media (PDPA) ([[Supabase - Data Retention, PDPA & Account Deletion]]).

## Version Notes
| Date | Change relevant here |
|---|---|
| 2024 | Supabase Realtime Broadcast + Presence improvements. Authorization for private channels |
| 2025 | Broadcast from database (`realtime.send`, `broadcast_changes`) for scalable DB-driven events |
| 2025–26 | WhatsApp per-message pricing and Flows. Inbox UIs increasingly AI-first |

> [!warning] Unverified — check before relying on this
> Exact signatures of `realtime.send`/`realtime.broadcast_changes`, private channel RLS policy setup on `realtime.messages`, and per-plan Realtime limits weren't verified this run. Check Supabase Realtime docs before implementation.

## Critical Issues & Gotchas
> [!danger] Cross-tenant message leakage through channels
> Public Realtime channels named `tenant:<id>` can be subscribed to by anyone who guesses or sees the ID, exposing customer conversations. Use private channels with Realtime authorization policies, validate membership in policies, and never put message bodies in channels without authorization.

> [!danger] Double replies and lost messages
> Without atomic assignment, two agents (or the bot and an agent) reply simultaneously. Without idempotent inserts and an outbound queue, retries duplicate messages or failures vanish. That damages customer trust on the client's main sales channel. Use conditional updates for claims, unique provider IDs, a queue with retries, and visible delivery status.

- **Out-of-order webhooks**: status updates can arrive before the message insert completes. Upsert by provider ID.
- **Media expiry**: WhatsApp media URLs expire. Download to Storage immediately on receipt.
- **Unread drift** when multiple tabs mark read. Make "mark read" idempotent per user.
- **Notification fatigue**: push/desktop notifications only for assigned or unassigned-new conversations.

## Related
- [[Supabase]]
- [[Supabase - Realtime, Presence & Broadcast]] — channel types and limits
- [[AI Agents - Customer Support Agents for WhatsApp & Messaging]] — bot side and handoff
- [[n8n - WhatsApp Cloud API Workflows & Template Messaging]] — channel integration
- [[Supabase - Row Level Security]] — tenant/agent isolation
- [[PostgreSQL - Locking, Deadlocks & Concurrency Control]] — atomic claims

## References
- https://supabase.com/docs/guides/realtime/broadcast
- https://supabase.com/docs/guides/realtime/authorization
- https://supabase.com/docs/guides/realtime/presence
- https://developers.facebook.com/docs/whatsapp/cloud-api/webhooks/components
- https://www.chatwoot.com/docs/self-hosted
