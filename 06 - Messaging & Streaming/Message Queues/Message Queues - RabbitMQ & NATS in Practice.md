---
title: Message Queues - RabbitMQ & NATS in Practice
aliases: [RabbitMQ, NATS, JetStream, quorum queues, RabbitMQ streams, exchanges and routing keys, dead letter exchange, prefetch, NATS KV, NATS request-reply, AMQP 0-9-1, message broker comparison]
type: deep-dive
domain: messaging
tags: [domain/messaging, type/deep-dive, topic/message-queues, topic/rabbitmq, topic/nats]
status: draft
created: 2026-12-18
updated: 2026-12-18
version_checked: "RabbitMQ 4.x (quorum queues default for durability, streams, Khepri metadata store) · NATS Server 2.11/2.12 with JetStream — 2026-12"
parent: "[[Message Queues]]"
related: ["[[Message Queues - Choosing BullMQ, pgmq, RabbitMQ or NATS]]", "[[Message Queues - BullMQ in Production]]", "[[Kafka - Partitions, Consumer Groups & Delivery Semantics]]", "[[System Design - Event-Driven Architecture & Outbox Pattern]]", "[[Docker - Compose Patterns for Production]]", "[[REST API - Webhooks & Idempotency]]"]
---

# Message Queues - RabbitMQ & NATS in Practice

> [!info] Deep dive of [[Message Queues]]

> [!abstract] TL;DR
> Use these when BullMQ (Redis) or pgmq (Postgres) no longer fit: **polyglot services** (Node + Python + Go), **complex routing**, or **very high fan-out/low latency**.
> - **RabbitMQ**: mature broker with **exchanges → queues** routing (direct/topic/fanout/headers), per-message **acks**, **prefetch**, **dead-letter exchanges**, and **quorum queues** (Raft-replicated, durable). Pick it for task queues and integration buses with complex routing.
> - **NATS**: tiny, very fast messaging (pub/sub, request-reply) plus **JetStream** for persistence (streams, durable consumers, KV, object store). Pick it for service-to-service messaging, IoT/edge, and low-ops event streams.
>
> Both are **at-least-once** in practice for durable work. Consumers must be idempotent. For a solo agency, adopt one only when there's a concrete need. Otherwise stay with BullMQ/pgmq ([[Message Queues - Choosing BullMQ, pgmq, RabbitMQ or NATS]]).

## Concept
| Concept | RabbitMQ | NATS (+ JetStream) |
|---|---|---|
| Model | Exchanges route to queues via bindings | Subjects (`orders.created.t42`), wildcards (`orders.*.t42`) |
| Persistence | Durable queues (quorum), streams | JetStream streams (file/memory) |
| Delivery | Push to consumers, ack/nack, prefetch | Push/pull consumers, ack policies |
| Retry/DLQ | Dead-letter exchange, TTL/delays | Max deliver + advisory/DLQ subject pattern |
| Ordering | Per queue (single consumer) | Per stream/subject |
| Request-reply | RPC pattern via reply-to | Native, simple |
| Extras | Streams (replayable log), federation/shovel | KV store, object store, leaf nodes |
| Ops footprint | Erlang VM, management UI | Single small Go binary |

**When to choose**:

| Situation | Choice |
|---|---|
| Node-only app with Redis already | BullMQ |
| Postgres-centric, transactional enqueue | pgmq/outbox |
| Polyglot workers, routing by type/region/tenant | RabbitMQ |
| Many microservices, request-reply, edge/IoT | NATS |
| High-throughput replayable event log, analytics | Kafka/Redpanda ([[Kafka - Partitions, Consumer Groups & Delivery Semantics]]) |

## How It Works
```mermaid
flowchart LR
  subgraph RabbitMQ
    P1["producer"] -->|"routing key order.paid.t42"| X["topic exchange 'events'"]
    X -->|"order.paid.*"| Q1["quorum queue 'invoicing'"]
    X -->|"order.#"| Q2["queue 'analytics'"]
    Q1 -->|"nack/expired"| DLX["dead-letter exchange → 'invoicing.dlq'"]
  end
  subgraph NATS
    P2["publisher"] -->|"orders.paid.t42"| S[("JetStream stream ORDERS (orders.>)")]
    S --> C1["durable consumer 'invoicing' (pull, ack explicit)"]
    S --> C2["consumer 'notifier'"]
  end
```

## Practical Usage
**RabbitMQ in Compose** (quorum queues, management UI internal only):
```yaml
services:
  rabbitmq:
    image: rabbitmq:4-management
    environment:
      RABBITMQ_DEFAULT_USER: app
      RABBITMQ_DEFAULT_PASS: ${RABBIT_PASS}
    volumes: [rabbit:/var/lib/rabbitmq]
    expose: ["5672", "15672"]          # no public ports; UI via tunnel/Access
volumes: { rabbit: {} }
```
**RabbitMQ consumer with prefetch, DLX and idempotency** (Node, amqplib):
```ts
const ch = await conn.createChannel();
await ch.assertExchange("events", "topic", { durable: true });
await ch.assertExchange("events.dlx", "fanout", { durable: true });
await ch.assertQueue("invoicing", { durable: true, arguments: {
  "x-queue-type": "quorum", "x-dead-letter-exchange": "events.dlx", "x-delivery-limit": 5 } });
await ch.bindQueue("invoicing", "events", "order.paid.*");
await ch.prefetch(10);

ch.consume("invoicing", async (msg) => {
  if (!msg) return;
  const evt = JSON.parse(msg.content.toString());
  try {
    await issueInvoiceOnce(evt.orderId);          // idempotent by orderId
    ch.ack(msg);
  } catch {
    ch.nack(msg, false, true);                    // requeue; quorum queue delivery-limit then dead-letters
  }
});
```
**NATS JetStream stream + durable pull consumer** (Node, nats.js):
```ts
import { connect, AckPolicy } from "nats";
const nc = await connect({ servers: "nats://nats:4222", token: process.env.NATS_TOKEN });
const jsm = await nc.jetstreamManager();
await jsm.streams.add({ name: "ORDERS", subjects: ["orders.>"], max_age: 7 * 24 * 3600 * 1e9 });   // ns
await jsm.consumers.add("ORDERS", { durable_name: "invoicing", ack_policy: AckPolicy.Explicit, max_deliver: 5,
                                    filter_subject: "orders.paid.>" });

const js = nc.jetstream();
await js.publish("orders.paid.t42", JSON.stringify({ orderId: "A123" }), { msgID: "A123" });   // dedupe window
const c = await js.consumers.get("ORDERS", "invoicing");
for await (const m of await c.consume()) {
  try { await issueInvoiceOnce(m.json<{ orderId: string }>().orderId); m.ack(); }
  catch { m.nak(5000); }                                                                        // redeliver after 5 s
}
```
**Wrong way**:
```text
❌ Classic non-durable queues for business events       → lost on broker restart
❌ prefetch unlimited (0) with slow consumers            → one worker hoards messages, memory spikes
❌ NATS core pub/sub (no JetStream) for orders            → messages lost if no subscriber is connected
❌ Management UI / monitoring port published publicly     → broker takeover
```

## Patterns & Anti-patterns
| Pattern | When | Anti-pattern to avoid |
|---|---|---|
| Quorum queues / JetStream for durable work | Business events | Transient queues/core NATS |
| Idempotent consumers keyed by business ID | Always | Assuming exactly-once |
| Dead-lettering with alerts and replay | Failures | Infinite requeue loops |
| Prefetch tuned to processing time | Throughput | Unlimited prefetch |
| Subject/routing-key conventions (`domain.event.tenant`) | Multi-tenant | Ad-hoc names |
| Outbox → broker for DB-consistent events | Event publishing | Publishing before DB commit ([[System Design - Event-Driven Architecture & Outbox Pattern]]) |
| One broker per environment | Staging/prod | Shared broker across clients without isolation |

## Performance & Trade-offs
- **RabbitMQ** handles tens of thousands of msgs/s on modest hardware. Quorum queues trade some throughput for safety. Erlang memory tuning matters on small VPSs.
- **NATS** core is extremely fast and light (tens of MB RAM). JetStream adds disk I/O and replication (3 nodes for HA).
- **Single-node deployments** are common for SMEs, but a broker restart = downtime. Use persistence + clients with reconnect logic, and accept the risk explicitly or cluster.
- **Ops cost**: another stateful service to back up, monitor and upgrade on Coolify. Justify with a real need ([[Docker - Compose Patterns for Production]]).

## Tips & Reminders
> [!tip] In ZP's stack
> - **Default stays BullMQ/pgmq.** Consider RabbitMQ when a client has Python/Go services plus Node needing shared queues with routing (e.g. document processing workers in Python), or NATS for IoT/edge telemetry (agri/aquaculture sensors) and lightweight service messaging.
> - **n8n** has RabbitMQ trigger/nodes and can consume or publish events for client-editable flows.
> - **Monitoring**: queue depth, consumer count, unacked messages, DLQ size, with alerts to Telegram.

- Use TLS + per-service credentials, and vhosts (RabbitMQ) or accounts (NATS) per tenant/environment.
- Set message TTL/max length to protect disks.
- Version message payloads (`v` field). Consumers tolerate unknown fields.
- Test broker restarts and consumer crash recovery in staging.

## Version Notes
| Date | Version | Change |
|---|---|---|
| 2021–22 | RabbitMQ 3.9–3.10 | Streams, quorum queue improvements |
| 2024–25 | RabbitMQ 4.0/4.1 | Khepri metadata store, AMQP 1.0 native, classic mirrored queues removed (use quorum) |
| 2023–25 | NATS 2.10–2.11 | JetStream improvements, consumer/stream features |
| 2026 | RabbitMQ 4.x / NATS 2.12 | Current lines (verify) |

> [!warning] Unverified — check before relying on this
> Current RabbitMQ 4.x and NATS minor versions, `x-delivery-limit` default behaviour on quorum queues, and nats.js API details weren't verified this run. Check the official docs before deploying.

## Critical Issues & Gotchas
> [!danger] Message loss from wrong durability settings
> Non-durable queues, non-persistent messages, auto-ack consumers, or NATS core subjects without JetStream silently lose messages on restarts or crashes. For orders, payments and invoices that means real business loss. Use quorum queues/JetStream streams, persistent messages, manual acks, and test failure scenarios.

> [!danger] Poison messages and requeue storms
> A message that always fails, if requeued indefinitely, consumes CPU, blocks ordering, and floods logs. Set delivery limits (`x-delivery-limit`, `max_deliver`), dead-letter failed messages, alert on DLQ growth, and provide a reviewed replay path.

- **Classic mirrored queues** are removed in RabbitMQ 4. Migrate to quorum queues before upgrading.
- **Clock/TTL units**: NATS uses nanoseconds in many configs. Double-check durations.
- **Large messages** belong in object storage (R2/S3). Send references.
- **Connection churn** from serverless functions overwhelms brokers. Use long-lived workers.

## Related
- [[Message Queues]]
- [[Message Queues - Choosing BullMQ, pgmq, RabbitMQ or NATS]] — decision guide
- [[Message Queues - BullMQ in Production]] — Redis-based default
- [[Kafka - Partitions, Consumer Groups & Delivery Semantics]] — log-based alternative
- [[System Design - Event-Driven Architecture & Outbox Pattern]] — reliable publishing
- [[REST API - Webhooks & Idempotency]] — idempotent consumers

## References
- https://www.rabbitmq.com/docs/quorum-queues
- https://www.rabbitmq.com/docs/dlx
- https://docs.nats.io/nats-concepts/jetstream
- https://docs.nats.io/using-nats/developer/develop_jetstream
- https://www.rabbitmq.com/release-information
