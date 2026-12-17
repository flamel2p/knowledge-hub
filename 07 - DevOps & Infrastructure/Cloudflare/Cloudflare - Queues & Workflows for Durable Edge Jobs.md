---
title: Cloudflare - Queues & Workflows for Durable Edge Jobs
aliases: [Cloudflare Queues, Cloudflare Workflows, Workers queue consumer, dead letter queue Cloudflare, step.do, step.sleep, waitForEvent, durable execution edge, webhook buffering, background jobs Workers]
type: deep-dive
domain: devops
tags: [domain/devops, type/deep-dive, topic/cloudflare, topic/queues, topic/durable-execution]
status: draft
created: 2026-12-17
updated: 2026-12-17
version_checked: "Cloudflare Queues (batching, retries, DLQ, delays, pull consumers) · Cloudflare Workflows (GA 2025: step.do/sleep/waitForEvent) — 2026-12"
parent: "[[Cloudflare]]"
related: ["[[Cloudflare - Workers for Webhooks & Edge APIs]]", "[[Cloudflare - KV, D1 & Durable Objects for Edge State]]", "[[Message Queues - Choosing BullMQ, pgmq, RabbitMQ or NATS]]", "[[REST API - Webhooks & Idempotency]]", "[[Cloudflare - Hyperdrive & Connecting Workers to Postgres]]", "[[Next.js - Background Jobs, Cron & Long-Running Tasks]]"]
---

# Cloudflare - Queues & Workflows for Durable Edge Jobs

> [!info] Deep dive of [[Cloudflare]]

> [!abstract] TL;DR
> Workers must answer quickly and can't run long. For background work at the edge:
> - **Queues**: durable message queues between Workers.
>   - Producers `send()`; consumers receive **batches** with **retries**, **delays** and a **dead-letter queue**.
>   - Ideal for **buffering webhooks** (WhatsApp, Stripe, payment gateways) and fan-out to slower systems (n8n, Postgres via Hyperdrive, email).
> - **Workflows**: **durable multi-step execution**. Each `step.do()` is checkpointed and retried. `step.sleep()` waits minutes to days, and `step.waitForEvent()` pauses for an external signal (approval, payment). Ideal for onboarding sequences, reminders, multi-API sagas.
> - **Use when** your entry point is already on Workers and you want no extra infrastructure. **Otherwise** BullMQ (Redis) or pgmq on your Coolify stack remains simpler to operate alongside your app ([[Message Queues - Choosing BullMQ, pgmq, RabbitMQ or NATS]]).

## Concept
| Feature | Queues | Workflows |
|---|---|---|
| Model | Messages → consumer batches | Instance of a multi-step program |
| Durability | At-least-once delivery | Step results persisted. Resume after failure |
| Retries | Per message/batch, configurable | Per step with backoff config |
| Long waits | Delay up to a limit | `sleep` for days, `waitForEvent` |
| Ordering | Not guaranteed | Sequential within an instance |
| Best for | Buffering, fan-out, smoothing load | Orchestrations, sagas, timed sequences |

**Choosing a background mechanism**:

| Situation | Choice |
|---|---|
| Webhook on Workers → process later | Queues |
| Multi-step with sleeps/approvals, on Cloudflare | Workflows |
| App on Coolify (Next.js/Node) with Redis | BullMQ ([[Next.js - Background Jobs, Cron & Long-Running Tasks]]) |
| Postgres-centric, transactional enqueue | pgmq / outbox |
| Client-editable business flows | n8n |

## How It Works
```mermaid
flowchart LR
  WH["Meta/Stripe webhook"] --> W["Worker: verify signature → queue.send() → 200 OK"]
  W --> Q[("Queue: inbound-events")]
  Q -->|"batch of 10, retries 5"| C["Consumer Worker"]
  C -->|"Hyperdrive"| PG[("Postgres")]
  C -->|"signed POST"| N8N["n8n"]
  Q -->|"after max retries"| DLQ[("dead-letter queue")]
  C -->|"start instance"| WF["Workflow: onboarding (step.do / sleep 1d / waitForEvent)"]
```

## Practical Usage
**wrangler config**:
```jsonc
{
  "name": "edge-events",
  "main": "src/index.ts",
  "compatibility_date": "2026-11-01",
  "queues": {
    "producers": [{ "binding": "EVENTS", "queue": "inbound-events" }],
    "consumers": [{ "queue": "inbound-events", "max_batch_size": 10, "max_batch_timeout": 5,
                    "max_retries": 5, "dead_letter_queue": "inbound-events-dlq" }]
  },
  "workflows": [{ "name": "onboarding", "binding": "ONBOARDING", "class_name": "OnboardingWorkflow" }]
}
```
**Producer: acknowledge webhooks fast**:
```ts
export default {
  async fetch(req: Request, env: Env) {
    const raw = await req.text();
    if (!(await verifyMetaSignature(raw, req.headers.get("x-hub-signature-256"), env.META_SECRET)))
      return new Response("bad signature", { status: 401 });
    await env.EVENTS.send({ source: "whatsapp", body: JSON.parse(raw), receivedAt: Date.now() });
    return new Response("ok");
  },

  async queue(batch: MessageBatch<InboundEvent>, env: Env) {
    for (const msg of batch.messages) {
      try {
        await processEvent(msg.body, env);           // idempotent by provider message ID
        msg.ack();
      } catch (e) {
        msg.retry({ delaySeconds: Math.min(300, 2 ** msg.attempts) });   // backoff
      }
    }
  },
};
```
**Workflow: onboarding sequence with wait for payment**:
```ts
import { WorkflowEntrypoint, WorkflowStep, WorkflowEvent } from "cloudflare:workers";

type Params = { tenantId: string; phone: string };

export class OnboardingWorkflow extends WorkflowEntrypoint<Env, Params> {
  async run(event: WorkflowEvent<Params>, step: WorkflowStep) {
    const { tenantId, phone } = event.payload;
    await step.do("send welcome", { retries: { limit: 3, delay: "30 seconds", backoff: "exponential" } },
      () => sendWhatsAppTemplate(this.env, phone, "welcome"));
    const paid = await step.waitForEvent<{ ok: boolean }>("payment", { type: "payment.succeeded", timeout: "3 days" })
      .catch(() => null);
    if (!paid) {
      await step.do("reminder", () => sendWhatsAppTemplate(this.env, phone, "payment_reminder"));
      return;
    }
    await step.sleep("wait a day", "1 day");
    await step.do("tips message", () => sendWhatsAppTemplate(this.env, phone, "getting_started"));
  }
}
// start: await env.ONBOARDING.create({ id: `onb-${tenantId}`, params: { tenantId, phone } });
// signal: await (await env.ONBOARDING.get(`onb-${tenantId}`)).sendEvent({ type: "payment.succeeded", payload: { ok: true } });
```
**Wrong way**:
```text
❌ Processing slow downstream calls inside the webhook fetch handler → timeouts, provider retries, duplicates
❌ Non-idempotent consumers                                         → duplicate orders/messages on redelivery
❌ No DLQ                                                           → poison messages retried forever or dropped
❌ Side effects outside step.do() in Workflows                       → re-executed on replay
```

## Patterns & Anti-patterns
| Pattern | When | Anti-pattern to avoid |
|---|---|---|
| Verify → enqueue → 200 OK | Webhook receivers | Heavy processing before responding |
| Idempotency key per message (provider ID) | All consumers | Assuming exactly-once |
| DLQ + alert + replay tool | Production | Silent failures |
| All side effects inside `step.do` | Workflows | Code between steps with effects |
| Deterministic workflow instance IDs | One flow per entity | Duplicate instances per retry |
| Keep payloads small (IDs + essentials) | Messages | Large blobs (store in R2) |

## Performance & Trade-offs
- **Batching** reduces per-message overhead. Tune `max_batch_size`/`timeout` for latency vs throughput.
- **At-least-once** delivery means duplicates are normal, so design idempotent handlers ([[REST API - Webhooks & Idempotency]]).
- **Workflows vs Durable Objects**: Workflows handle step persistence and retries for you. DOs give fine-grained custom state machines with more code ([[Cloudflare - KV, D1 & Durable Objects for Edge State]]).
- **Lock-in**: Queues/Workflows are Cloudflare-specific APIs. Keep business logic in plain functions so you can move to BullMQ/Temporal-style systems later.

## Tips & Reminders
> [!tip] In ZP's stack
> - **Webhook buffer in front of n8n**: Meta/Stripe → Worker (verify + enqueue) → consumer → n8n webhook with signature. n8n downtime or restarts no longer lose events ([[Cloudflare - Workers for Webhooks & Edge APIs]]).
> - **Database writes** from consumers via Hyperdrive with a least-privilege role ([[Cloudflare - Hyperdrive & Connecting Workers to Postgres]]).
> - **Workflows for lifecycle messaging**: trial onboarding, payment reminders, re-engagement. Templates must respect WhatsApp policies and opt-outs.

- Monitor queue backlog and DLQ size (Cloudflare dashboard/analytics).
- Build a small replay script/route for DLQ messages after fixes.
- Version message schemas (`{ v: 1, ... }`) for safe deploys.
- Keep secrets in Worker secrets, never in messages.

## Version Notes
| Date | Change relevant here |
|---|---|
| 2022-11 | Queues beta |
| 2023 | Queues GA, pull consumers later |
| 2024-10 | Workflows beta |
| 2025 | Workflows GA. Queues delays, more consumer controls. Broader plan availability (verify) |

> [!warning] Unverified — check before relying on this
> Current limits (message size, retention, max retries, delay maximum), Workflows step/sleep limits, plan availability and pricing weren't verified this run. Check https://developers.cloudflare.com/queues/ and /workflows/.

## Critical Issues & Gotchas
> [!danger] Duplicate side effects from at-least-once delivery
> Retries, consumer crashes and provider redeliveries mean the same event is processed more than once. Without idempotency, customers get duplicate WhatsApp messages, orders are created twice, or payments are recorded twice. Key every side effect by a stable ID (provider message ID, order ID) with unique constraints or KV/DO dedupe.

> [!danger] Poison messages and silent DLQs
> A malformed payload that always throws exhausts retries and lands in the DLQ. If nobody watches it, real customer events (orders, payments) are lost. Alert on DLQ depth, log failure reasons, and provide a reviewed replay path.

- **Workflow code changes** affect running instances on replay. Version workflows for breaking changes.
- **Ordering** isn't guaranteed in Queues. Don't rely on message order for state transitions.
- **Large batches + slow downstream** can exceed consumer CPU/wall limits. Tune batch size.
- **Local dev** (`wrangler dev`) supports Queues/Workflows with differences, so test in a preview environment too.

## Related
- [[Cloudflare]]
- [[Cloudflare - Workers for Webhooks & Edge APIs]] — producer Workers
- [[Cloudflare - KV, D1 & Durable Objects for Edge State]] — dedupe and state
- [[Message Queues - Choosing BullMQ, pgmq, RabbitMQ or NATS]] — non-edge alternatives
- [[REST API - Webhooks & Idempotency]] — idempotent consumers
- [[Cloudflare - Hyperdrive & Connecting Workers to Postgres]] — DB writes from consumers

## References
- https://developers.cloudflare.com/queues/
- https://developers.cloudflare.com/queues/configuration/dead-letter-queues/
- https://developers.cloudflare.com/workflows/
- https://developers.cloudflare.com/workflows/build/workers-api/
- https://developers.cloudflare.com/queues/configuration/batching-retries/
