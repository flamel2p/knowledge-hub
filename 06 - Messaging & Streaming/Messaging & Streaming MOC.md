---
title: "Messaging & Streaming MOC"
aliases: ["Messaging & Streaming"]
type: moc
domain: messaging
tags: [domain/messaging, type/moc]
status: draft
created: 2026-09-28
updated: 2026-12-18
parent: "[[00 - Home]]"
---

# Messaging & Streaming MOC

> [!abstract] Scope
> Event streaming, message queues, pub/sub.

## Notes
- [[Kafka]] — partitioned replicated log, KRaft-only 4.x, share groups (queues) GA in 4.2
  - [[Kafka - Partitions, Consumer Groups & Delivery Semantics]]
  - [[Kafka - KRaft, Redpanda & Small-Infra Trade-offs]]
  - [[Kafka - Kafka Connect & Debezium Pipelines]]
- [[Message Queues]] — job queues vs brokers vs logs; BullMQ, pgmq, RabbitMQ 4.2, SQS, NATS; idempotency, DLQ, Redis noeviction
  - [[Message Queues - BullMQ in Production]]
  - [[Message Queues - Choosing BullMQ, pgmq, RabbitMQ or NATS]]
  - [[Message Queues - RabbitMQ & NATS in Practice]]

## Planned
_None — all planned overviews are written; queued deep dives are listed under Notes as (planned)._

## Cross-domain Links
- [[00 - Home]]
