---
title: "Databases MOC"
aliases: ["Databases"]
type: moc
domain: databases
tags: [domain/databases, type/moc]
status: draft
created: 2026-09-28
updated: 2027-01-01
version_checked: "n/a"
parent: "[[00 - Home]]"
---

# Databases MOC

> [!abstract] Scope
> Relational, key-value, document and vector data stores.

## Notes
- [[Redis]] — in-memory data structure server: cache, queues, rate limiting, pub/sub
  - [[Redis - Data Structures & Patterns]]
  - [[Redis - Persistence & High Availability]]
  - [[Redis - Interview Questions]] — interview prep reference (deploy, HA, cache failure patterns)
  - [[Redis - Caching Patterns & Invalidation]]
  - [[Redis - Rate Limiting & Distributed Locks]]
  - [[Redis - Streams & Pub-Sub in Practice]]
  - [[Redis - Memory Management & Eviction Tuning]]
  - [[Redis - Observability, Slow Log & Latency Troubleshooting]]
  - [[Redis - Search, JSON & Vector Sets in Redis 8]]
  - [[Redis - Client Connections, Pooling & Failover Handling in Node.js]]
- [[Valkey]] — BSD-3 Linux Foundation fork of Redis 7.2: RESP-compatible, 9.x I/O threading, hash-field TTL, atomic slot migration
  - [[Valkey - Redis to Valkey Migration Runbook]]
- [[PostgreSQL]] — relational system of record: MVCC, indexes, RLS, pgvector, 18 async I/O
  - [[PostgreSQL - Indexing]]
  - [[PostgreSQL - Transactions & MVCC]]
  - [[PostgreSQL - Query Planning & EXPLAIN]]
  - [[PostgreSQL - Backups, PITR & Restore Drills]]
  - [[PostgreSQL - Partitioning & Large Table Maintenance]]
  - [[PostgreSQL - Connection Pooling with Supavisor & PgBouncer]]
  - [[PostgreSQL - JSONB Patterns & Full-Text Search]]
  - [[PostgreSQL - Roles, Privileges & Least-Privilege Access]]
  - [[PostgreSQL - Major Version Upgrades & Migrations]]
  - [[PostgreSQL - Logical Replication & Change Data Capture]]
  - [[PostgreSQL - Audit Logging & Change History]]
  - [[PostgreSQL - Locking, Deadlocks & Concurrency Control]]
  - [[PostgreSQL - Reporting Queries, Window Functions & Materialized Views]]
  - [[PostgreSQL - Bulk Imports, COPY & Legacy Data Migration]]
  - [[PostgreSQL - Version 19 New Features & Upgrade Planning]]
  - [[PostgreSQL - Geospatial with PostGIS for Delivery & Outlets]]
  - [[PostgreSQL - Time-Series Data with Partitioning & BRIN]]
  - [[PostgreSQL - Primary Keys, UUIDv7 & Sequences]]
  - [[PostgreSQL - Vacuum, Bloat & Autovacuum Tuning]]
  - [[PostgreSQL - Zero-Downtime Schema Changes & Safe DDL]]
  - [[PostgreSQL - Money, Timestamps & Time Zones]]
- [[MySQL]] — InnoDB OLTP workhorse; 8.4 & 9.7 LTS, 8.0 EOL 2026-04, Oracle stewardship risk, Vitess sharding
  - [[MySQL - InnoDB Internals & Tuning]]
- [[NoSQL]] — key-value/document/wide-column/graph families, CAP/PACELC, query-first modeling, MongoBleed, relicensing
  - [[NoSQL - Interview Questions]] — interview prep reference (SQL vs NoSQL)
  - [[NoSQL - MongoDB Data Modeling]]
- [[Vector Databases]] — embeddings + ANN (HNSW/IVF/DiskANN), quantization, hybrid RRF, pgvector vs Qdrant/Milvus/Pinecone, tenant leakage
  - [[Vector Databases - pgvector Tuning & Hybrid Search]]
  - [[Vector Databases - Embedding Models & Multilingual Retrieval]]
  - [[Vector Databases - Qdrant & Dedicated Vector DB Operations]]

## Planned
_None — all planned overviews are written; queued deep dives are listed under Notes as (planned)._

## Cross-domain Links
- [[00 - Home]]
