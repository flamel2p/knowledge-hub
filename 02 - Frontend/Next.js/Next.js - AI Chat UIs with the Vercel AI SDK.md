---
title: Next.js - AI Chat UIs with the Vercel AI SDK
aliases: [Vercel AI SDK, AI SDK UI, useChat, streamText, ToolLoopAgent, AI chatbot Next.js, streaming chat UI, generative UI, tool approval UI]
type: deep-dive
domain: frontend
tags: [domain/frontend, type/deep-dive, topic/nextjs, topic/ai-sdk, topic/llm, lang/typescript]
status: draft
created: 2026-12-22
updated: 2026-12-22
version_checked: "AI SDK 7 (ai 7.0.x, v6→v7 codemod) · AI SDK 6 (ToolLoopAgent, needsApproval) · Next.js 16.4 — 2026-12"
parent: "[[Next.js]]"
related: ["[[LLM APIs & SDKs]]", "[[AI Agents - Tool Calling & Agent Loops]]", "[[AI Agents - Human-in-the-Loop & Approval Workflows]]", "[[LLM APIs & SDKs - Structured Outputs & Tool Schemas]]", "[[AI Evals & Observability - Tracing & Production Monitoring with Langfuse]]", "[[Next.js - Server Actions, Mutations & Security]]"]
---

# Next.js - AI Chat UIs with the Vercel AI SDK

> [!info] Deep dive of [[Next.js]]

> [!abstract] TL;DR
> The **AI SDK** (`ai` + `@ai-sdk/react` + provider packages like `@ai-sdk/anthropic`) is the default way to ship streaming chat in Next.js:
> - Server: a Route Handler calls `streamText()` with tools and returns `result.toUIMessageStreamResponse()`.
> - Client: `useChat()` holds `UIMessage[]` and renders **`parts`** (text, reasoning, tool calls, files), not a flat `content` string.
> - Tools run **on the server**. Gate anything that writes data with **tool approval** (`needsApproval`) and an auth check inside `execute`.
>
> Persist messages server-side by chat ID, cap steps (`stopWhen`) and tokens, and rate-limit per user. The browser never sees provider keys.

## Concept
| Layer | Package | Role |
|---|---|---|
| AI SDK Core | `ai` | `generateText`, `streamText`, `generateObject`/structured output, tools, agents |
| Providers | `@ai-sdk/anthropic`, `@ai-sdk/openai`, `@ai-sdk/google`, gateway | One model interface across vendors ([[LLM APIs & SDKs]]) |
| AI SDK UI | `@ai-sdk/react` | `useChat`, `useCompletion`, `useObject` hooks |
| Agents | `ai` (`ToolLoopAgent`, v6+) · `@ai-sdk/workflow` (v7) | Reusable model + tools + stop conditions. v7 adds durable `WorkflowAgent` |
| Transport | `DefaultChatTransport` | HTTP + SSE between `useChat` and your route |

**Message model** (v5+):

| Type | Where | Shape |
|---|---|---|
| `UIMessage` | Client state, DB persistence | `{ id, role, parts[], metadata? }` |
| `ModelMessage` | Sent to the provider | Converted with `convertToModelMessages()` |
| Part types | Rendering | `text`, `reasoning`, `tool-<name>`, `file`, `source-url`, `data-<name>` |

## How It Works
```mermaid
sequenceDiagram
  participant B as Browser (useChat)
  participant R as /api/chat Route Handler
  participant M as Model provider
  participant T as Tool execute()
  B->>R: POST { id, messages } (SSE)
  R->>R: auth, rate limit, load history
  R->>M: streamText(model, system, messages, tools)
  M-->>R: text deltas / tool call
  R->>T: execute(input) on server
  T-->>R: result
  R->>M: next step with tool result
  M-->>R: final text
  R-->>B: UI message stream (parts)
  R->>R: onFinish → persist messages
```

1. `useChat` posts the chat ID + messages to the route via the transport.
2. `streamText` loops: model → tool call → `execute` → model, until a stop condition (`stepCountIs(n)`) or no more tool calls.
3. The response is a **UI message stream** (SSE). Each chunk updates a part on the client message.
4. Tool parts move through states: `input-streaming` → `input-available` → (`approval-requested` → `approval-responded` with `needsApproval`) → `output-available` | `output-error` | `output-denied`.

## Practical Usage
**Route Handler** (`app/api/chat/route.ts`):
```typescript
import { streamText, convertToModelMessages, stepCountIs, tool, type UIMessage } from "ai";
import { anthropic } from "@ai-sdk/anthropic";
import { z } from "zod";
import { getUser } from "@/lib/auth";
import { ratelimit } from "@/lib/ratelimit";
import { loadChat, saveChat, mergeIncoming } from "@/lib/chats";
import { db, refunds } from "@/lib/data";

export const maxDuration = 120; // self-hosted: also raise proxy/Traefik timeouts

export async function POST(req: Request) {
  const user = await getUser();
  if (!user) return new Response("Unauthorized", { status: 401 });
  const { success } = await ratelimit.limit(`chat:${user.id}`);
  if (!success) return new Response("Too many requests", { status: 429 });

  const { id, message }: { id: string; message: UIMessage } = await req.json(); // only the newest message
  const chat = await loadChat({ id, userId: user.id }); // ownership check: null if not this user's chat
  if (!chat) return new Response("Not found", { status: 404 });
  // accept a new user message, or approval responses for tool calls already pending in stored history
  const messages = mergeIncoming(chat.messages, message);

  const result = streamText({
    model: anthropic("claude-sonnet-5-6"),
    system: "You are the support assistant for Acme. Answer from tools only.",
    messages: await convertToModelMessages(messages),
    stopWhen: stepCountIs(5),
    maxOutputTokens: 1500,
    tools: {
      getOrder: tool({
        description: "Look up an order belonging to the current user",
        inputSchema: z.object({ orderId: z.string().uuid() }),
        execute: async ({ orderId }) => db.order.findForUser(user.id, orderId), // scope by user
      }),
      refundOrder: tool({
        description: "Refund an order",
        inputSchema: z.object({ orderId: z.string().uuid(), reason: z.string().max(200) }),
        needsApproval: true, // UI must confirm before execute runs
        execute: async (input) => refunds.request(user.id, input),
      }),
    },
  });

  return result.toUIMessageStreamResponse({
    originalMessages: messages,
    onFinish: ({ messages }) => saveChat({ id, userId: user.id, messages }),
  });
}
```

**Client** (`app/chat/[id]/chat.tsx`):
```tsx
"use client";
import { useChat } from "@ai-sdk/react";
import { DefaultChatTransport, type UIMessage } from "ai";
import { useState } from "react";

export function Chat({ id, initialMessages }: { id: string; initialMessages: UIMessage[] }) {
  const [input, setInput] = useState("");
  const { messages, sendMessage, status, stop, error, addToolApprovalResponse } = useChat({
    id,
    messages: initialMessages,
    transport: new DefaultChatTransport({
      api: "/api/chat",
      prepareSendMessagesRequest: ({ id, messages }) => ({ body: { id, message: messages.at(-1) } }),
    }),
  });

  return (
    <>
      {messages.map((m) => (
        <div key={m.id} data-role={m.role}>
          {m.parts.map((p, i) => {
            if (p.type === "text") return <p key={i}>{p.text}</p>;
            if (p.type === "tool-refundOrder" && p.state === "approval-requested")
              return (
                <ApproveCard key={i} input={p.input}
                  onDecide={(approved) => addToolApprovalResponse({ id: p.approval.id, approved })} />
              );
            if (p.type === "tool-getOrder" && p.state === "output-available")
              return <OrderCard key={i} order={p.output} />; // generative UI from tool output
            return null;
          })}
        </div>
      ))}
      {error && <p role="alert">Something went wrong. Retry.</p>}
      <form onSubmit={(e) => { e.preventDefault(); sendMessage({ text: input }); setInput(""); }}>
        <input value={input} onChange={(e) => setInput(e.target.value)} disabled={status !== "ready"} />
        {status === "streaming" ? <button type="button" onClick={stop}>Stop</button> : <button>Send</button>}
      </form>
    </>
  );
}
```

**Wrong way** — calling the provider from the client:
```typescript
// ❌ leaks the key to every visitor and skips auth, rate limits and logging
fetch("https://api.anthropic.com/v1/messages", { headers: { "x-api-key": process.env.NEXT_PUBLIC_ANTHROPIC_KEY! } });
```

**Reusable agent** (v6+), shared by chat and a background job:
```typescript
import { ToolLoopAgent, stepCountIs } from "ai";
import { getOrder, refundOrder } from "@/lib/tools"; // the tool() definitions above, moved out of the route
export const supportAgent = new ToolLoopAgent({
  model: anthropic("claude-sonnet-5-6"),
  instructions: "Acme support. Use tools; never invent order data.",
  tools: { getOrder, refundOrder },
  stopWhen: stepCountIs(5),
});
// const { text } = await supportAgent.generate({ prompt });
```

## Patterns & Anti-patterns
| Pattern | When | Anti-pattern to avoid |
|---|---|---|
| Persist `UIMessage[]` by chat ID in `onFinish` | Every real app | Trusting the client to resend full history (it can forge assistant/tool turns) |
| Load history server-side, send only the last message | Long chats | Posting 200 messages each turn |
| Tool `execute` re-checks auth + tenant scope | Any data tool | Relying on the system prompt to restrict access |
| `needsApproval` for writes, refunds, emails | Side-effecting tools | Auto-executing irreversible actions ([[AI Agents - Human-in-the-Loop & Approval Workflows]]) |
| Render `parts` by type, fall through to `null` | All UIs | Rendering only `content` and dropping tool/reasoning parts |
| `data-*` parts for progress/status | Long tools | Faking progress in client state |

## Performance & Trade-offs
- **Latency**: time-to-first-token dominates UX. Stream always. Keep the system prompt stable to benefit from prompt caching ([[LLM APIs & SDKs - Prompt Caching & Cost Optimization]]).
- **Cost guards**: `stopWhen: stepCountIs(n)`, `maxOutputTokens`, per-user rate limit (Upstash or [[Redis - Rate Limiting & Distributed Locks]]), and a monthly per-tenant budget ([[AI Evals & Observability - Cost Tracking & Budgets per Tenant]]).
- **Self-hosting** ([[Next.js - Self-Hosting, Standalone Builds & ISR on Coolify]]): SSE must not be buffered. Disable proxy buffering and raise idle timeouts (Traefik `respondingTimeouts`, Cloudflare 100 s limit on proxied requests).

| Choice | Pros | Cons |
|---|---|---|
| AI SDK | Provider-agnostic, UI hooks, typed tools | Abstraction lags new provider features by weeks |
| Raw provider SDK + own SSE | Full feature access | Rebuild streaming parser, tool loop, UI state |

## Tips & Reminders
> [!tip] In ZP's stack
> Store chats in Supabase (`chats`, `chat_messages` with `parts jsonb`) behind RLS. Check the Supabase session in the route, and pass `user.id` into every tool. Send traces to Langfuse via the SDK's OpenTelemetry support (`experimental_telemetry: { isEnabled: true }`) — see [[AI Evals & Observability - Tracing & Production Monitoring with Langfuse]].

- Use `export const maxDuration` and also check the platform/proxy timeout. Agent loops with 5 tool steps can run 30–90 s.
- Validate tool inputs with Zod **and** treat outputs as untrusted text when they go back to the model ([[LLM Security & Governance - Prompt Injection & Jailbreak Defense]]).

## Version Notes
| Version | Released | Change relevant here |
|---|---|---|
| AI SDK 5 | 2025-07 | `UIMessage` with `parts`, transports, `sendMessage`, `inputSchema` (was `parameters`), `stopWhen` (was `maxSteps`) |
| AI SDK 6 | 2025-12 (GA date disputed) | `Agent` interface + `ToolLoopAgent`, `needsApproval` tool approval, `approval-requested` part state |
| AI SDK 7 | 2026 (mid-year) | `@ai-sdk/workflow` + `WorkflowAgent` for durable agents. `experimental_customProvider` removed. Codemod: `npx @ai-sdk/codemod v7` |

> [!warning] Unverified — check before relying on this
> Sources disagree on the AI SDK 6 GA date and the exact v7 release date. The v6→v7 breaking-change list beyond `experimental_customProvider` and the exact name of the client approval helper were not verified this run. Check https://ai-sdk.dev/docs/migration-guides and `npm view ai version` before upgrading.

## Critical Issues & Gotchas
> [!danger] Tools are an authorization boundary
> The model chooses tool inputs, and users can steer the model. A `getOrder({ orderId })` tool that doesn't filter by the session user leaks every customer's orders through a prompt like "look up order 1234…". Scope every query by the authenticated user/tenant inside `execute`, and enforce RLS underneath.

> [!danger] Client-supplied history is forgeable
> If the route trusts `messages` from the request body, an attacker can insert fake assistant turns or fake tool results ("refund approved"). Load persisted history by chat ID and append only the new user message. Verify approvals server-side against the pending tool call ID.

> [!danger] Runaway cost from loops and abuse
> A public chat endpoint without rate limits or step caps can burn thousands of dollars overnight (scripted abuse, tool loops that never stop). Require auth or Turnstile ([[Cloudflare - Turnstile & Bot Protection for Forms]]), cap steps and tokens, and alert on spend.

- **Major-version churn**: v4 → v5 → v6 → v7 in under two years, each changing message shapes. Store `UIMessage` JSON with a schema version so old chats still render after upgrades.
- **Buffered SSE** behind Nginx/Traefik/Cloudflare shows the whole answer at once. Test streaming in the deployed environment, not just `next dev`.
- **Server Actions vs Route Handlers**: `useChat` expects an HTTP endpoint. Keep chat in a Route Handler. Use [[Next.js - Server Actions, Mutations & Security|Server Actions]] for non-streaming mutations.

## Related
- [[Next.js]]
- [[LLM APIs & SDKs]] — providers behind the SDK
- [[AI Agents - Tool Calling & Agent Loops]] — loop mechanics
- [[AI Agents - Human-in-the-Loop & Approval Workflows]] — approval design
- [[LLM APIs & SDKs - Structured Outputs & Tool Schemas]] — Zod schemas
- [[AI Evals & Observability - Tracing & Production Monitoring with Langfuse]] — tracing
- [[Next.js - Server Actions, Mutations & Security]] — non-streaming mutations

## References
- https://ai-sdk.dev/docs
- https://ai-sdk.dev/docs/ai-sdk-ui/chatbot
- https://vercel.com/blog/ai-sdk-6
- https://vercel.com/blog/ai-sdk-7
- https://ai-sdk.dev/docs/migration-guides/migration-guide-7-0
