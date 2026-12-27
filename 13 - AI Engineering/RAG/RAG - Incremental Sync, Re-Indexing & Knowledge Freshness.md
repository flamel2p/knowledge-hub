---
title: RAG - Incremental Sync, Re-Indexing & Knowledge Freshness
aliases: [RAG freshness, incremental indexing, RAG re-indexing, embedding re-index, stale embeddings, knowledge base sync, content hashing RAG, blue-green re-index, embedding model migration, automatic embeddings]
type: deep-dive
domain: ai-engineering
tags: [domain/ai-engineering, type/deep-dive, topic/rag, topic/indexing, topic/data-freshness]
status: draft
created: 2026-12-27
updated: 2026-12-27
version_checked: "pgvector 0.8.7 (1.0.0 tagged 2026-12-08, not reviewed) · langchain-core indexing API (scoped_full since 0.3.25) · Supabase automatic embeddings (pgmq + pg_net + pg_cron) — 2026-12"
parent: "[[RAG]]"
related: ["[[RAG - Document Ingestion & PDF Parsing Pipelines]]", "[[RAG - Multi-Tenant Knowledge Bases & Access Control]]", "[[Vector Databases - pgvector Tuning & Hybrid Search]]", "[[Vector Databases - Embedding Models & Multilingual Retrieval]]", "[[Supabase - Edge Functions, Cron & Queues]]", "[[PostgreSQL - Logical Replication & Change Data Capture]]"]
---

# RAG - Incremental Sync, Re-Indexing & Knowledge Freshness

> [!info] Deep dive of [[RAG]]

> [!abstract] TL;DR
> A RAG index is a **derived copy** of source data, and it goes stale the moment the source changes. Freshness is a sync problem, not a model problem.
> - **Hash everything**: store a `content_hash` per document and a `chunk_hash` per chunk. Re-embed only chunks whose hash changed. Unchanged content costs nothing.
> - **Deletes are the hard part**: webhooks miss events, so pair event-driven sync with a periodic **full reconciliation** that removes chunks whose source no longer exists.
> - **Never mix embedding models in one index**. A model or chunker change means a **blue-green re-index**: build the new index next to the old one, evaluate it, then switch.

## Concept
**What goes stale, and what it costs:**

| Change | Symptom if not synced | Fix |
|---|---|---|
| Source doc edited | Old price or policy quoted with confidence | Hash diff → re-chunk → re-embed changed chunks |
| Source doc deleted | Deleted or retracted content still answers | Tombstone + cascade delete + reconciliation sweep |
| Access revoked | Leak to users who lost access | ACL lives on `documents`, joined at query time (see [[RAG - Multi-Tenant Knowledge Bases & Access Control]]) |
| Chunker or parser changed | Mixed chunk shapes, uneven recall | Bump `index_version`, re-index all |
| Embedding model changed | Similarity scores are meaningless across models | Blue-green re-index into a new column or table |
| Time-sensitive facts | "Current promo" from 2025 | `valid_from`/`valid_to` metadata + filter + as-of date in prompt |

**Change detection options:**

| Method | Latency | Catches deletes? | Pick it when… |
|---|---|---|---|
| DB trigger → queue (pgmq) | Seconds | Yes (`AFTER DELETE`) | Source lives in the same Postgres/[[Supabase]] |
| CDC ([[PostgreSQL - Logical Replication & Change Data Capture\|logical replication]], Debezium) | Seconds | Yes | Source is another Postgres or MySQL you control |
| Vendor webhook (Drive, Notion, Shopify) | Seconds–minutes | Sometimes | SaaS source with push events |
| Cursor polling (`updated_at > :cursor`) | Minutes | **No** | Simple APIs without webhooks |
| Full scan + hash diff | Hours | Yes | Nightly safety net for all of the above |

## How It Works
```mermaid
flowchart LR
  SRC["Source change (trigger / webhook / poll)"] --> Q[("Queue: pgmq / BullMQ")]
  Q --> W["Worker: fetch + parse"]
  W --> H{"content_hash changed?"}
  H -->|no| SKIP["Skip (touch last_seen_at)"]
  H -->|yes| CH["Chunk → chunk_hash per chunk"]
  CH --> D{"Diff vs stored chunks"}
  D -->|"new / changed"| E["Embed (batch)"]
  D -->|"gone"| DEL["Delete stale chunks"]
  E --> TX["Upsert chunks + document row in ONE transaction"]
  DEL --> TX
  TX --> INV["Invalidate answer cache for doc_id"]
  NIGHT["Nightly reconciliation: list all source IDs"] -->|"missing in source"| DEL
```

Key rules:
1. **Idempotent by key**: `(tenant_id, source, source_id)` identifies a document, `(document_id, chunk_index)` or `chunk_hash` identifies a chunk. Re-running a job must produce the same rows.
2. **Atomic swap per document**: readers see either the old chunks or the new chunks, never half of each.
3. **Last-write-wins with versions**: store `source_updated_at` and drop out-of-order jobs whose version is older than the stored one.

## Practical Usage
**Sync bookkeeping schema** (Supabase + pgvector):
```sql
create table public.documents (
  id uuid primary key default gen_random_uuid(),
  tenant_id uuid not null,
  source text not null,                 -- 'gdrive', 'notion', 'products'
  source_id text not null,
  content_hash text not null,           -- sha256 of normalized text
  source_updated_at timestamptz not null,
  last_seen_at timestamptz not null default now(),
  index_version int not null default 1, -- bump when chunker/parser changes
  deleted_at timestamptz,
  unique (tenant_id, source, source_id)
);
create table public.chunks (
  id bigint generated always as identity primary key,
  document_id uuid not null references public.documents on delete cascade,
  chunk_index int not null,
  chunk_hash text not null,
  content text not null,
  embedding_model text not null,        -- 'text-embedding-3-small@1536'
  embedding extensions.vector(1536) not null,
  unique (document_id, chunk_index)
);
create index on public.chunks (document_id, chunk_hash);
```

**Trigger → queue** (pattern from Supabase "automatic embeddings": trigger enqueues to pgmq, pg_cron drains it via pg_net → Edge Function):
```sql
select pgmq.create('embedding_jobs');

create or replace function public.enqueue_reindex() returns trigger
language plpgsql security definer set search_path = '' as $$
begin
  perform pgmq.send('embedding_jobs', jsonb_build_object(
    'op', tg_op, 'table', tg_table_name,
    'id', coalesce(new.id, old.id)));
  return null;
end $$;

create trigger products_reindex
after insert or update of name, description or delete on public.products
for each row execute function public.enqueue_reindex();
```
`update of <columns>` matters: without it, every `stock_qty` change re-embeds the product.

**Worker: re-embed only changed chunks** (TypeScript):
```ts
const newChunks = chunk(text).map((c, i) => ({ i, c, h: sha256(c) }));
const { data: old } = await db.from("chunks")
  .select("chunk_index, chunk_hash").eq("document_id", docId);
const oldByHash = new Set(old!.map((r) => r.chunk_hash));

const toEmbed = newChunks.filter((n) => !oldByHash.has(n.h));
const embedded = await embedBatch(toEmbed.map((n) => n.c)); // 1 API call per ≤100 chunks, same order
const vectors = new Map(toEmbed.map((n, k) => [n.h, embedded[k]]));

await db.rpc("replace_document_chunks", {   // single transaction in SQL
  p_document_id: docId,
  p_content_hash: sha256(text),
  p_chunks: newChunks.map((n) => ({
    chunk_index: n.i, chunk_hash: n.h, content: n.c, embedding_model: EMBEDDING_MODEL,
    embedding: vectors.get(n.h) ?? null, // null = reuse existing vector by hash
  })),
});
```
Inside `replace_document_chunks`, copy reused vectors from rows with matching `chunk_hash`, delete rows whose `chunk_index` is above the new count, and upsert the rest.

**Wrong way**: `delete from chunks where document_id = $1;` then embed and insert outside a transaction. For the length of the embedding call, the document has no chunks and returns "I don't know".

**Nightly reconciliation for deletes:**
```sql
-- worker writes the full list of live source IDs into a temp table first
update public.documents d set deleted_at = now()
where d.tenant_id = :tenant and d.source = 'gdrive' and d.deleted_at is null
  and not exists (select 1 from live_ids l where l.source_id = d.source_id);
delete from public.documents where deleted_at < now() - interval '1 day';
```
Retrieval must filter `documents.deleted_at is null` (join or RLS), so soft-deleted docs stop answering at once, not after the 1-day purge. Only run this when the listing **completed successfully**. A failed or paginated-but-truncated listing must abort, or it deletes the whole knowledge base.

**LangChain indexing API** (if the pipeline is already LangChain): `index(docs, record_manager, vector_store, cleanup=..., source_id_key="source")` hashes documents and skips unchanged ones.

| `cleanup` | Deletes stale chunks of changed docs | Deletes docs gone from source | Loader must return |
|---|---|---|---|
| `None` | No | No | Anything |
| `incremental` | Yes | No | Changed docs only |
| `scoped_full` | Yes | Only for source IDs seen this run | Full set per source ID |
| `full` | Yes | Yes | **Entire dataset**, or it wipes the rest |

**Blue-green re-index (model or chunker change):**
1. Add `embedding_v2 extensions.vector(1024)` (or a `chunks_v2` table) and backfill in batches of 500–1,000 with a rate-limited worker.
2. `create index concurrently ... on chunks using hnsw (embedding_v2 vector_cosine_ops);`
3. Run the golden set from [[RAG - Evaluation & Answer Grounding]] against both indexes. Switch only if recall@k and faithfulness hold.
4. Flip a config flag (`RETRIEVAL_INDEX=v2`), keep v1 for one rollback window, then drop it.

## Patterns & Anti-patterns
| Pattern | When | Anti-pattern to avoid |
|---|---|---|
| Content + chunk hashes | Every pipeline | Re-embedding everything on every sync |
| Event sync + nightly reconciliation | Any external source | Trusting webhooks to deliver every delete |
| Per-document transactional swap | Updates to live docs | Delete-then-insert with a gap |
| `embedding_model` column on every chunk | Always | One unlabeled vector column, model changed silently |
| Column-scoped triggers | Tables with hot non-text columns | Re-embedding on stock or view-count updates |
| `valid_to` + date filter | Promos, prices, rosters | Relying on the LLM to notice old dates |
| Freshness SLO metric (`now() - source_updated_at` lag) | Production bots | No visibility until a customer complains |

## Performance & Trade-offs
- **Embedding cost** is usually small. 10,000 docs × 2,000 tokens = 20M tokens ≈ **USD 0.40** on `text-embedding-3-small` (USD 0.02 / 1M tokens). The real costs are rate limits and HNSW build time, not tokens.
- **HNSW and churn**: deleted rows leave dead tuples in the graph. `VACUUM` on large HNSW indexes is slow, and pgvector's docs suggest `REINDEX INDEX CONCURRENTLY` first. Schedule a reindex after bulk re-embeds.
- **Build memory**: set `maintenance_work_mem` high enough (for example `2GB` on an 8 GB KVM) for the index to fit, or builds spill and take hours. `max_parallel_maintenance_workers` speeds up builds (patch first, see Version Notes).
- **Queue batching**: drain in batches (Supabase's guide uses pg_cron every 10 s). Embedding APIs accept arrays, so 1 call per 100 chunks cuts latency and 429s.
- **Freshness vs cost**: seconds-level sync costs triggers and workers. For a weekly-edited FAQ, a 15-minute poll plus nightly reconciliation is enough.

## Tips & Reminders
> [!tip] In ZP's stack
> Products and FAQs that live in Supabase: column-scoped trigger → pgmq → Edge Function worker. Google Drive or Notion docs: an [[n8n]] workflow on webhook or schedule calls the same worker endpoint. One worker, many sources.

> [!tip] Normalize before hashing
> Strip timestamps, "last edited by" footers, and whitespace before computing `content_hash`. Otherwise every export looks changed and you re-embed everything.

> [!tip] Show the as-of date
> Pass `source_updated_at` with each retrieved chunk and tell the model to state it for prices, stock, and policies ("as of 3 Dec 2026"). Users accept stale data when it is labeled.

- Track `index_version` and `embedding_model` in every row, and refuse queries that would mix versions.
- Purge the semantic or answer cache for a `document_id` in the same job that re-indexes it.
- Alert when queue depth or sync lag passes a threshold (for example lag > 1 h).

## Version Notes
| Component | Change | Impact on re-indexing |
|---|---|---|
| pgvector 0.8.2 (2026-02) | Fix for CVE-2026-3172: buffer overflow in **parallel HNSW index builds** | Re-index jobs use parallel builds. Patch before bulk rebuilds |
| pgvector 0.8.5 (2026-07) | Lower memory use for small IVFFlat builds | Minor |
| pgvector 1.0.0 (tagged 2026-12-08) | Contents not reviewed in this note | Check changelog before upgrading |
| langchain-core 0.3.25 | Added `cleanup="scoped_full"` | Safer than `full` for per-source syncs |
| Supabase automatic embeddings | Official pattern: triggers + pgmq + pg_net + pg_cron | Docs show 10 s drain, feature page says 5 min. Tune it yourself |

> [!warning] Unverified — check before relying on this
> pgvector 1.0.0 release contents were not verified at the time of writing.

## Critical Issues & Gotchas
> [!danger] Deleted data keeps answering
> Removing a file from Drive does not remove its chunks. For a PDPA erasure request, chunks, cached answers, and LLM trace logs that contain the content must all go. Test it: delete a doc, then ask about it.

> [!danger] Full cleanup with a partial listing wipes the index
> LangChain `cleanup="full"` and home-made reconciliation both delete everything not seen in the run. An API timeout or pagination bug that returns 10% of documents deletes the other 90%. Abort when the listing count drops more than a set percentage.

> [!danger] Mixed embedding models
> Vectors from two models (or two dimensions truncated differently) in one index give random-looking similarity scores, and nothing errors. Enforce `embedding_model` in the query `where` clause.

> [!danger] Out-of-order jobs
> Two quick edits produce two jobs. If job 1 finishes last, it overwrites the newer content. Compare `source_updated_at` and skip older versions.

- Unpatched pgvector < 0.8.2 + parallel HNSW rebuild = possible data leak or crash (CVE-2026-3172).
- Triggers that call external HTTP synchronously block writes. Enqueue only, and do the HTTP in a worker.

## Related
- [[RAG]]
- [[RAG - Document Ingestion & PDF Parsing Pipelines]] — parsing and idempotent upserts upstream of sync
- [[RAG - Multi-Tenant Knowledge Bases & Access Control]] — ACL changes and deletion propagation
- [[RAG - Evaluation & Answer Grounding]] — gate blue-green switches on the golden set
- [[Vector Databases - pgvector Tuning & Hybrid Search]] — HNSW build and vacuum tuning
- [[Vector Databases - Embedding Models & Multilingual Retrieval]] — choosing the next model before a migration
- [[Supabase - Edge Functions, Cron & Queues]] — pgmq + pg_cron workers
- [[PostgreSQL - Logical Replication & Change Data Capture]] — CDC as a change source

## References
- https://supabase.com/docs/guides/ai/automatic-embeddings
- https://supabase.com/blog/automatic-embeddings
- https://python.langchain.com/docs/how_to/indexing
- https://www.postgresql.org/about/news/pgvector-082-released-3245
- https://pgxn.org/dist/vector/CHANGELOG.html
- https://github.com/pgvector/pgvector
