---
title: Model Context Protocol - Exposing Client Business Data via MCP
aliases: [MCP for business data, MCP server for SME, MCP Supabase server, read-only MCP tools, owner analytics via AI, ask your data MCP, tenant-scoped MCP, MCP for ERP data, MCP reporting tools]
type: deep-dive
domain: ai-engineering
tags: [domain/ai-engineering, type/deep-dive, topic/mcp, topic/business-data, topic/security]
status: draft
created: 2026-12-18
updated: 2026-12-18
version_checked: "MCP spec 2025-06-18 / 2025-11 revisions (Streamable HTTP, OAuth 2.1 auth) · TypeScript/Python SDKs · Supabase/Postgres backends — 2026-12"
parent: "[[Model Context Protocol]]"
related: ["[[Model Context Protocol - Building MCP Servers]]", "[[Model Context Protocol - Remote Servers, OAuth & Security]]", "[[Model Context Protocol - MCP Clients & Product Integration]]", "[[LLM Security & Governance - Prompt Injection & Jailbreak Defense]]", "[[PostgreSQL - Reporting Queries, Window Functions & Materialized Views]]", "[[Supabase - Row Level Security]]"]
---

# Model Context Protocol - Exposing Client Business Data via MCP

> [!info] Deep dive of [[Model Context Protocol]]

> [!abstract] TL;DR
> An MCP server lets an SME owner or staff ask an AI assistant (desktop chat apps, IDEs, your own agent) questions like "sales this week by outlet?" or "which customers haven't returned in 60 days?" against their own data. Build it as a **product surface**, not a database tunnel:
> - **Curated, typed tools** (`get_sales_summary(period, outlet?)`, `list_overdue_invoices(days)`), **not** a free-form `run_sql` tool.
> - **Read-only first**. Any write tool (create discount, send message) needs confirmation and audit.
> - **Tenant isolation from the authenticated identity** (OAuth token → tenant), never from tool arguments.
> - **Small, aggregated results** with row limits and PII minimization.
> - **Remote server over Streamable HTTP with OAuth 2.1**, hosted next to the database, with every call logged.

## Concept
| Element | Use for business data | Notes |
|---|---|---|
| Tools | Parameterized queries/actions | Typed input schema, clear descriptions |
| Resources | Static/reference docs (price list, outlet list, policies) | Read-only context |
| Prompts | Templates ("weekly business review") | Optional convenience |
| Transport | Streamable HTTP (remote) | stdio only for local dev tools |
| Auth | OAuth 2.1 (authorization server + resource server) | Token audience bound to your server |

**Tool design**:

| Good tool | Why | Bad tool |
|---|---|---|
| `get_sales_summary(from, to, group_by: 'day'\|'outlet')` | Bounded, aggregated, indexed query | `run_sql(query)` |
| `top_products(period, limit ≤ 20)` | Small result | `export_all_orders()` |
| `customer_lookup(phone_last4)` → masked results | Minimizes PII | Full customer table dumps |
| `draft_promo_message(segment)` (returns text) | No side effects | `send_broadcast(...)` without confirmation |

## How It Works
```mermaid
sequenceDiagram
  participant O as Owner (AI client app)
  participant AS as Auth server (OAuth 2.1)
  participant M as MCP server (Hono/Node on Coolify)
  participant DB as Postgres (tenant data, RLS)
  O->>AS: sign in (client's staff account)
  AS-->>O: access token (aud = mcp.rarticle.my, tenant claim)
  O->>M: tools/call get_sales_summary {from, to}
  M->>M: validate token → tenant_id, role; validate args (Zod)
  M->>DB: parameterized RPC as tenant-scoped role (RLS)
  DB-->>M: aggregated rows (≤ 100)
  M-->>O: structured result + short text summary
  M->>M: audit log (user, tool, args, row count)
```

## Practical Usage
**Server with curated tools** (TypeScript SDK, abridged):
```ts
import { McpServer } from "@modelcontextprotocol/sdk/server/mcp.js";
import { z } from "zod";

export function buildServer(ctx: { tenantId: string; userId: string; db: Db }) {
  const server = new McpServer({ name: "kedai-abc-business", version: "1.0.0" });

  server.tool(
    "get_sales_summary",
    "Sales totals for the signed-in business between two dates (Malaysia time). Use for revenue questions.",
    { from: z.string().date(), to: z.string().date(), group_by: z.enum(["day", "outlet"]).default("day") },
    async ({ from, to, group_by }) => {
      const rows = await ctx.db.rpc("mcp_sales_summary", { p_tenant: ctx.tenantId, p_from: from, p_to: to, p_group: group_by });
      await audit(ctx, "get_sales_summary", { from, to, group_by }, rows.length);
      return {
        content: [{ type: "text", text: JSON.stringify(rows.slice(0, 100)) }],
        structuredContent: { rows: rows.slice(0, 100) },
      };
    },
  );
  return server;
}
```
**Database side: tenant-checked, aggregated RPC**:
```sql
create or replace function public.mcp_sales_summary(p_tenant uuid, p_from date, p_to date, p_group text)
returns table (bucket text, orders bigint, revenue_rm numeric)
language sql stable security definer set search_path = '' as $$
  select case when p_group = 'outlet' then o.outlet_name
              else to_char((o.created_at at time zone 'Asia/Kuala_Lumpur')::date, 'YYYY-MM-DD') end,
         count(*), round(sum(o.total_cents) / 100.0, 2)
  from public.orders o
  where o.tenant_id = p_tenant and o.status = 'paid'
    and o.created_at >= p_from::timestamp at time zone 'Asia/Kuala_Lumpur'
    and o.created_at <  (p_to + 1)::timestamp at time zone 'Asia/Kuala_Lumpur'
    and p_to - p_from <= 366                                    -- bound the range
  group by 1 order by 1 limit 100;
$$;
revoke all on function public.mcp_sales_summary from public, anon, authenticated;   -- MCP service role only
```
**Tenant from token, never from args** (middleware):
```ts
app.post("/mcp", async (c) => {
  const claims = await verifyAccessToken(c.req.header("authorization"), { audience: "https://mcp.rarticle.my" });
  const server = buildServer({ tenantId: claims.tenant_id, userId: claims.sub, db });
  return handleStreamableHttp(server, c.req.raw);
});
```
**Wrong way**:
```text
❌ Tool `run_sql(sql)` with a service-role connection   → full DB read/write to anyone who can prompt the client
❌ tenant_id as a tool argument                          → model (or injected text) queries another tenant
❌ Returning 10,000 raw orders with names and phones      → PII exfiltration, token blow-up
❌ Write tools without confirmation/audit                 → prompt-injected "send discount to everyone"
```

## Patterns & Anti-patterns
| Pattern | When | Anti-pattern to avoid |
|---|---|---|
| Curated tools mapped to business questions | Always | Generic SQL/database tools |
| Identity-derived tenant + role checks | Multi-tenant | Trusting arguments |
| Aggregates and masked PII by default | Reporting | Raw personal data |
| Row/date-range limits in SQL | Every tool | Unbounded queries |
| Audit log per tool call | Compliance | No trace of what AI accessed |
| Separate read and write servers/scopes | Actions | One token for everything |
| Tool descriptions written for the model | Accuracy | Vague names ("query1") |

## Performance & Trade-offs
- **Pre-aggregated data** (rollups, materialized views) keeps tool calls fast and cheap ([[PostgreSQL - Reporting Queries, Window Functions & Materialized Views]]).
- **Remote vs local servers**: remote (HTTP + OAuth) suits client staff on any device and centralizes security. Local stdio servers need credentials on each laptop, so avoid them for client data.
- **Model accuracy**: AI clients may misread numbers or overgeneralize. Return structured data plus a concise summary, and keep tools deterministic.
- **Cost**: tool results consume context tokens. Return summaries, not raw dumps.

## Tips & Reminders
> [!tip] In ZP's stack
> - **Productized "ask your business" add-on**: an MCP server per client (or multi-tenant) exposing 10–15 curated tools over their Supabase data. Owners use it from their AI chat app, and it pairs with the monthly report automation.
> - **Hosting**: Hono/Node service on Coolify behind Traefik, OAuth via Supabase Auth or a dedicated authorization server ([[Model Context Protocol - Remote Servers, OAuth & Security]]).
> - **Governance**: document which data is exposed, to which AI clients, and under whose account, in the client's DPA ([[LLM Security & Governance - Prompt Injection & Jailbreak Defense]]).

- Start with read-only tools. Add writes only with explicit confirmation flows.
- Write tool descriptions with units and timezone ("RM", "Malaysia time").
- Version tools (`get_sales_summary_v2`) instead of silently changing semantics.
- Test tools with an eval set of real owner questions ([[AI Evals & Observability - Eval Datasets & LLM-as-Judge]]).

## Version Notes
| Date | Change relevant here |
|---|---|
| 2024-11 | MCP introduced (stdio, SSE) |
| 2025-03 / 2025-06 | Streamable HTTP transport, OAuth-based authorization, structured tool output |
| 2025-11 | Further spec revision (verify features: auth/registration improvements, async tasks) |
| 2026 | Broad client support across AI apps and IDEs. Remote MCP common for SaaS data |

> [!warning] Unverified — check before relying on this
> Exact spec revision features, current SDK method names (`server.tool` vs `registerTool`, `structuredContent`), and which AI clients support remote OAuth MCP servers weren't verified this run. Check https://modelcontextprotocol.io/specification.

## Critical Issues & Gotchas
> [!danger] Confused deputy and cross-tenant exposure
> If the MCP server uses a privileged DB connection and takes `tenant_id` or filters from tool arguments, a prompt (or injected content from an email/document the model read) can make it fetch another client's data. Derive tenant and permissions from the verified token, enforce them in SQL (RLS or checked RPCs), and test with two tenants ([[Supabase - Row Level Security]]).

> [!danger] Prompt injection triggering write actions
> Content the AI reads (customer messages, documents, web pages) can instruct it to call write tools: send broadcasts, change prices, issue refunds. Keep write tools out of the server or behind explicit human confirmation, scope tokens narrowly, rate-limit, and audit every call.

- **Token audience/scopes** must be checked. Accept only tokens issued for this server.
- **Session/statefulness**: Streamable HTTP sessions need sticky routing or stateless design behind load balancers.
- **Error messages** shouldn't leak SQL or schema details.
- **Data residency**: tool results flow to the AI provider. Minimize personal data and disclose it.

## Related
- [[Model Context Protocol]]
- [[Model Context Protocol - Building MCP Servers]] — server implementation basics
- [[Model Context Protocol - Remote Servers, OAuth & Security]] — auth and transport security
- [[Model Context Protocol - MCP Clients & Product Integration]] — client-side integration
- [[LLM Security & Governance - Prompt Injection & Jailbreak Defense]] — injection defenses
- [[PostgreSQL - Reporting Queries, Window Functions & Materialized Views]] — fast aggregated queries

## References
- https://modelcontextprotocol.io/specification
- https://modelcontextprotocol.io/docs/concepts/tools
- https://modelcontextprotocol.io/specification/2025-06-18/basic/authorization
- https://github.com/modelcontextprotocol/typescript-sdk
- https://owasp.org/www-project-top-10-for-large-language-model-applications/
