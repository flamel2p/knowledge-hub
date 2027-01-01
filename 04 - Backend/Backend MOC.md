---
title: "Backend MOC"
aliases: ["Backend"]
type: moc
domain: backend
tags: [domain/backend, type/moc]
status: draft
created: 2026-09-28
updated: 2027-01-01
version_checked: "n/a"
parent: "[[00 - Home]]"
---

# Backend MOC

> [!abstract] Scope
> Server runtimes, backend frameworks, BaaS, testing.

## Notes
- [[Supabase]] — Postgres platform: Auth, PostgREST, Realtime, Storage, Edge Functions; new API keys + JWT signing keys
  - [[Supabase - Row Level Security]]
  - [[Supabase - Edge Functions, Cron & Queues]]
  - [[Supabase - Realtime, Presence & Broadcast]]
  - [[Supabase - Auth Flows, MFA & Custom Claims]]
  - [[Supabase - Storage, Uploads & Image Transformations]]
  - [[Supabase - Migrations, Branching & Local Development]]
  - [[Supabase - Database Functions, Triggers & RPC]]
  - [[Supabase - Performance Tuning & Advisors]]
  - [[Supabase - Self-Hosting with Docker & Coolify]]
  - [[Supabase - Webhooks, pg_net & External Integrations]]
  - [[Supabase - Usage, Cost Control & Plan Limits]]
  - [[Supabase - Database Testing with pgTAP & Policy Tests]]
  - [[Supabase - Data Retention, PDPA & Account Deletion]]
  - [[Supabase - Transactional Email, Auth SMTP & Deliverability]]
  - [[Supabase - Read Replicas, High Availability & Multi-Region]]
  - [[Supabase - Drizzle ORM & Typed SQL]]
  - [[Supabase - Building a Shared Inbox with Realtime & Assignments]]
  - [[Supabase - Vault, Secrets & Encrypted Columns]]
  - [[Supabase - Observability, Logs & Log Drains]]
  - [[Supabase - PostgREST Data API, Embedding & Pagination]]
- [[Node.js]] — V8 + libuv runtime; 24 LTS, 26 → LTS Oct 2026, yearly majors from 27; npm supply-chain risk
  - [[Node.js - Performance & Diagnostics]]
  - [[Node.js - Streams & Backpressure]]
  - [[Node.js - Supply Chain Security & Dependency Hygiene]]
  - [[Node.js - Hono APIs on Node, Bun & Workers]]
  - [[Node.js - Runtime Upgrades & Security Patching Across Projects]]
  - [[Node.js - Graceful Shutdown, Timeouts & Keep-Alive Behind Proxies]]
- [[Spring Boot]] — JVM framework; 4.1 on Spring Framework 7, virtual threads, JSpecify, Jakarta EE 11; actuator exposure risk
  - [[Spring Boot - Interview Questions]] — interview prep reference (DI, singleton vs prototype)
  - [[Spring Boot - Spring Security Resource Server]]
- [[Testing Strategy]] — testing trophy, real-DB integration tests (Testcontainers/Supabase), authZ matrices, Playwright smoke, flaky-test hygiene
  - [[Testing Strategy - Integration Testing with Testcontainers & Supabase]]
  - [[Testing Strategy - E2E Testing with Playwright]]
  - [[Testing Strategy - Unit Testing with Vitest & Mocking Boundaries]]
  - [[Testing Strategy - Load Testing with k6]]
- [[Backend Interview Questions]] — index of every interview-question note, plus general questions (tech stack, debugging)

## Planned
_None — all planned overviews are written; queued deep dives are listed under Notes as (planned)._

## Cross-domain Links
- [[00 - Home]]
