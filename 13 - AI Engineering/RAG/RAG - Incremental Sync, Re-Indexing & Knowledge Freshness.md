---
title: RAG - Incremental Sync, Re-Indexing & Knowledge Freshness
aliases: [incremental indexing, RAG freshness, re-indexing, embedding refresh, stale embeddings, document sync, knowledge freshness]
type: deep-dive
domain: ai-engineering
tags: [domain/ai-engineering, type/deep-dive, topic/rag, topic/indexing, lang/sql, lang/python]
status: draft
created: 2026-12-26
updated: 2026-12-26
version_checked: "Drive API v3 changes · Supabase automatic embeddings (pgmq + pg_cron) · LlamaIndex IngestionPipeline docstore strategies — 2026-12"
parent: "[[RAG]]"
related: ["[[RAG - Document Ingestion & PDF Parsing Pipelines]]", "[[RAG - Multi-Tenant Knowledge Bases & Access Control]]", "[[RAG - Evaluation & Answer Grounding]]", "[[Vector Databases - Embedding Models & Multilingual Retrieval]]", "[[Supabase - Edge Functions, Cron & Queues]]", "[[PostgreSQL - Logical Replication & Change Data Capture]]", "[[n8n - Google Workspace & Sheets Integrations]]"]
---

# RAG - Incremental Sync, Re-Indexing & Knowledge Freshness

> [!info] Deep dive of [[RAG]]

> [!abstract] TL;DR
> A RAG index is a **derived cache** of source systems. Most answer failures after launch are stale caches, not bad retrieval: an updated price list that was never re-embedded, a deleted policy still being cited, a revoked share still answerable.
> - Sync **changes, not corpora**: use source change feeds (Drive `changes.list`, DB triggers or CDC, webhooks), checkpoint a cursor only *after* the batch commits, and run a periodic full reconcile to catch whatever the feed missed.
> - Version every chunk by `content_hash`, `parser_version` and `embedding_model`, so you know exactly what to re-embed and can switch models with no downtime.

## Concept
**Four kinds of drift** take an index away from its sources:

| Drift | Cause | Symptom | Fix |
|---|---|---|---|
| **Content drift** | Source edited, chunks not re-embedded | Old prices or policies cited confidently | Change feed → re-chunk → atomic chunk replace |
| **Existence drift** | Source deleted or moved, chunks remain | "Ghost" citations to files that 404 | Deletes in the feed (`includeRemoved`) + reconcile sweep |
| **Permission drift** | Sharing revoked, ACL not re-synced | Wrong people see answers (PDPA incident) | ACL changes treated as changes; filter at query time |
| **Model drift** | Embedding model or parser upgraded | Mixed vector spaces, recall collapse | Versioned columns + shadow index + cutover |

**Sync strategies**:

| Strategy | Latency | Cost | Catches deletes? | Use when |
|---|---|---|---|---|
| Full re-index (nightly) | ~24 h | O(corpus) embeddings | Yes | < 1k docs, prototype |
| Poll by `modified_time > cursor` | Minutes | O(changed) | **No**, needs a reconcile | Sources without change feeds |
| Change feed / cursor (Drive, Notion, Graph delta) | Seconds–minutes | O(changed) | Yes, if requested | SaaS document sources |
| DB trigger → queue | Seconds | O(changed rows) | Yes (`AFTER DELETE`) | Your own Postgres tables |
| Logical replication / CDC | Sub-second | O(changed rows) | Yes | High-volume DB sources ([[PostgreSQL - Logical Replication & Change Data Capture]]) |
| Webhook push | Seconds | O(changed) | Depends on vendor | CMS, e-commerce, ticketing |

Rule: **feed + reconcile**. Every incremental method eventually misses an event (webhook outage, expired cursor, bug), so pair it with a cheap weekly diff of source IDs and hashes against the index.

## How It Works
```mermaid
flowchart LR
  SRC["Source: Drive / DB / CMS"] -->|"change feed / trigger / webhook"| Q["queue: one job per document id"]
  REC["weekly reconcile: list ids + hashes"] --> Q
  Q --> W["worker: fetch, parse, hash"]
  W --> D{"hash, parser, ACL changed?"}
  D -->|"no change"| SKIP["touch last_synced_at"]
  D -->|"deleted / access lost"| DEL["tombstone document, chunks filtered; hard delete after grace"]
  D -->|"changed"| UP["re-chunk, embed, replace chunks in 1 tx"]
  UP --> CUR["commit cursor after batch"]
  DEL --> CUR
```
1. **Detect**: the change source emits document IDs, not content. Collapse duplicates by enqueueing one job per `(tenant_id, source, source_id)` (a unique key or dedup window).
2. **Fetch + hash**: parse to Markdown, then `sha256(markdown)`. Byte changes such as a re-save or a metadata edit often leave the hash the same, which saves the embedding cost.
3. **Diff at chunk level** (optional): hash each chunk, re-embed only new hashes, and reuse vectors for unchanged chunks. On long manuals where one section changed, this cuts embedding cost by 80–95%.
4. **Replace atomically**: delete the old chunks and insert the new ones in one transaction, so readers never see both versions.
5. **Checkpoint**: persist the cursor (`newStartPageToken`, LSN, `updated_at` high-water mark) only after the batch commits. A crash then replays instead of skipping.

## Practical Usage
**Schema additions** (on top of the ingestion schema in [[RAG - Document Ingestion & PDF Parsing Pipelines]]):
```sql
alter table public.documents
  add column source_modified_at timestamptz,
  add column last_synced_at     timestamptz,
  add column acl_hash           text,                 -- re-sync permissions without re-embedding
  add column deleted_at         timestamptz;          -- tombstone first, hard delete after grace period

alter table public.chunks
  add column embedding_v2 vector(1024),               -- shadow column for model migration
  add column embedding_model_v2 text;

create table public.sync_cursors (
  tenant_id uuid not null,
  source text not null,                               -- 'gdrive', 'notion', 'pg:products'
  cursor text not null,                               -- page token / LSN / ISO timestamp
  updated_at timestamptz not null default now(),
  primary key (tenant_id, source)
);
```

**Drive change feed** (Python, Drive API v3): page tokens don't expire, changes arrive in chronological order, and `newStartPageToken` appears only on the final page.
```python
def sync_drive(tenant_id: str):
    token = db.get_cursor(tenant_id, "gdrive") or drive.changes().getStartPageToken().execute()["startPageToken"]
    while token:
        resp = drive.changes().list(
            pageToken=token, includeRemoved=True, supportsAllDrives=True,
            includeItemsFromAllDrives=True, pageSize=1000,
            fields="nextPageToken,newStartPageToken,changes(fileId,removed,file(id,name,mimeType,trashed,modifiedTime,md5Checksum,permissions(emailAddress,role)))",
        ).execute()
        for ch in resp["changes"]:
            f = ch.get("file") or {}
            if ch["removed"] or f.get("trashed"):
                queue.enqueue("delete_doc", tenant_id, "gdrive", ch["fileId"])
            elif f.get("mimeType") in INDEXABLE_MIME:
                queue.enqueue("upsert_doc", tenant_id, "gdrive", ch["fileId"])   # dedup on (tenant, source, id)
        if "newStartPageToken" in resp:
            queue.flush()                                         # jobs durable before cursor moves
            db.set_cursor(tenant_id, "gdrive", resp["newStartPageToken"])
            return
        token = resp["nextPageToken"]
```

**Own tables → trigger → queue** (Supabase pattern: trigger enqueues to `pgmq`, `pg_cron` drains it via an Edge Function):
```sql
create or replace function public.enqueue_reindex() returns trigger
language plpgsql security definer set search_path = '' as $$
begin
  if tg_op = 'DELETE' then
    perform pgmq.send('rag_sync', jsonb_build_object('op','delete','table',tg_table_name,'id',old.id));
    return old;
  end if;
  -- skip no-op updates: only content columns trigger re-embedding (one function per table: adjust the columns)
  if tg_op = 'UPDATE' and (old.name, old.description, old.price) is not distinct from (new.name, new.description, new.price) then
    return new;
  end if;
  perform pgmq.send('rag_sync', jsonb_build_object('op','upsert','table',tg_table_name,'id',new.id));
  return new;
end $$;

create trigger products_rag_sync
after insert or update or delete on public.products
for each row execute function public.enqueue_reindex();
```

**Chunk-level diff** (reuse vectors for unchanged chunks):
```python
existing = {c.content_hash: c.embedding for c in db.chunks_for(doc.id) if c.embedding_model == MODEL}
new_chunks = chunk_markdown(md)
to_embed = [c for c in new_chunks if c.content_hash not in existing]
vectors = dict(zip((c.content_hash for c in to_embed), embed([contextualize(doc, c) for c in to_embed])))
rows = [(c, existing[c.content_hash] if c.content_hash in existing else vectors[c.content_hash]) for c in new_chunks]
with db.transaction():
    db.delete_chunks(doc.id)
    db.insert_chunks(doc, rows)
```

**Wrong way**:
```python
for f in drive.files().list(q=f"modifiedTime > '{last_run}'").execute()["files"]:   # ❌ never sees deletes or revoked shares
    db.insert_chunks(chunk(f))                                                       # ❌ appends: old + new versions both retrieved
db.set_last_run(now())                                                               # ❌ cursor = wall clock, so clock skew or a crash skips edits
```

## Patterns & Anti-patterns
| Pattern | When | Anti-pattern to avoid |
|---|---|---|
| Change feed + weekly reconcile sweep | Every SaaS source | Trusting webhooks or feeds to be lossless |
| Cursor committed after jobs are durable | Any cursor-based sync | Saving the cursor first, so a crash silently skips changes |
| One queue job per document id (dedup) | Bursty edits (autosave) | 40 re-embeds of a doc edited 40 times in 5 min; add a 2–5 min debounce |
| Tombstone (`deleted_at`) + filter, hard delete after grace | Accidental deletes, PDPA audit | Instant hard delete with no audit trail, or soft delete never filtered |
| ACL changes re-synced without re-embedding (`acl_hash`) | Shared drives, team folders | Re-embedding the whole doc to change who can read it |
| Shadow column/index + backfill + cutover | Embedding model change | Mixing two models' vectors in one column |
| `last_synced_at` + freshness SLO per source | Production | No idea how stale the index is until a user complains |

## Performance & Trade-offs
- **Embedding cost** scales with *changed tokens*, not corpus size. Example: a 20k-chunk corpus (~10M tokens) re-indexed nightly is ~300M tokens/month. Incremental sync with a 2% daily change rate is ~6M tokens/month, about 50× cheaper.
- **Debounce versus freshness**: a 5-minute debounce absorbs autosave storms. Set it per source: product prices ~1 min, policy docs ~15 min.
- **Chunk replace churn**: delete+insert bloats HNSW/IVFFlat indexes and creates dead tuples. On high-churn tables, tune autovacuum (`autovacuum_vacuum_scale_factor = 0.05`) and schedule `REINDEX INDEX CONCURRENTLY` monthly ([[Vector Databases - pgvector Tuning & Hybrid Search]]).
- **Rate limits**: Drive and Graph throttle per user and project. Use exponential backoff, and cap worker concurrency per tenant so one big client can't starve the others.
- **Model migration cost**: re-embedding everything is one-off O(corpus). Run it as a low-priority backfill into `embedding_v2`, then build the index concurrently, flip reads, and drop the old column after a week.

## Tips & Reminders
> [!tip] In ZP's stack
> - **Supabase tables** (products, FAQs, tickets): trigger → `pgmq` → `pg_cron` → Edge Function embed ([[Supabase - Edge Functions, Cron & Queues]]). This is Supabase's own documented "automatic embeddings" pattern.
> - **Client Google Drive folders**: an n8n Schedule node every 5 min calls the `changes.list` loop. Store the token in `sync_cursors`, not in n8n static data, so it survives workflow re-imports ([[n8n - Google Workspace & Sheets Integrations]]).
> - **Freshness dashboard**: `max(now() - last_synced_at)` per tenant/source in Grafana or Supabase logs. Alert when it exceeds 2× the expected interval.

- Show **"last updated"** dates in citations. Users forgive stale answers they can see are stale.
- Add a **freshness probe** to the golden set: edit a canary doc, wait one sync interval, and assert the new answer ([[RAG - Evaluation & Answer Grounding]]).
- For time-sensitive facts (prices, stock, opening hours), skip RAG and use a **tool call** to the live system. Retrieval is for prose, not volatile values.
- Libraries do this for you if you let them: LlamaIndex `IngestionPipeline` with a docstore + vector store supports `UPSERTS`, `DUPLICATES_ONLY` and `UPSERTS_AND_DELETE` strategies keyed on doc ID + hash.

## Version Notes
| Component | Note |
|---|---|
| Google Drive API v3 | `changes.getStartPageToken` / `changes.list`; tokens don't expire; `includeRemoved` surfaces deletions and lost access; shared drives need `supportsAllDrives` + `includeItemsFromAllDrives` |
| Supabase | Automatic embeddings guide: triggers + `pgmq` + `pg_net` + `pg_cron` + Edge Functions; update triggers null the embedding so stale vectors aren't served |
| LlamaIndex | `DocstoreStrategy.UPSERTS` (default), `DUPLICATES_ONLY`, `UPSERTS_AND_DELETE`; without an attached vector store it degrades to duplicates-only |
| pg_vectorize | Same trigger/interval + pgmq approach as an extension (verify maintenance status before adopting) |

> [!warning] Unverified — check before relying on this
> The cost multipliers and the 80–95% chunk-diff saving are illustrative estimates from typical change rates, not benchmarks. Measure on your own corpus.

## Critical Issues & Gotchas
> [!danger] Revoked access still answerable
> If a permission change isn't treated as a sync event, a file un-shared from a user (or an ex-employee's folder) stays retrievable. In Malaysia this is a PDPA access-control failure. Re-sync ACLs on every change event, filter chunks by ACL at query time (RLS), and test it ([[RAG - Multi-Tenant Knowledge Bases & Access Control]], [[Supabase - Data Retention, PDPA & Account Deletion]]).

> [!danger] Cursor saved before work is durable
> Saving the cursor and then crashing before jobs are enqueued loses those changes forever. The only way to recover them is a full reconcile. Always enqueue durably, then commit the cursor.

> [!danger] Mixed embedding models in one index
> Querying with model B against vectors from model A returns plausible-looking but random neighbours, and nothing errors. Store `embedding_model` per chunk, filter on it, and never write two models into one column.

- **Expired or invalid cursors**: Drive tokens don't expire, but other APIs (e.g. Microsoft Graph delta, Notion) do reset. On an invalid-cursor error, fall back to a full reconcile automatically.
- **Renames and moves** often arrive as metadata-only changes. Update the title and path metadata (used in citations) without re-embedding.
- **Autosave storms** from Google Docs produce dozens of changes per minute. Without dedup and debounce, embedding bills spike.
- **Partial failures** on a big doc (embedding API 429 mid-batch) must roll back the whole replace. Never commit half the chunks.

## Related
- [[RAG]]
- [[RAG - Document Ingestion & PDF Parsing Pipelines]] — parse, hash, idempotent upserts
- [[RAG - Multi-Tenant Knowledge Bases & Access Control]] — ACL inheritance and query-time filters
- [[RAG - Evaluation & Answer Grounding]] — freshness probes in the golden set
- [[Vector Databases - Embedding Models & Multilingual Retrieval]] — model choice and migration
- [[PostgreSQL - Logical Replication & Change Data Capture]] — CDC as a change source
- [[Supabase - Edge Functions, Cron & Queues]] — queue + cron workers

## References
- https://developers.google.com/workspace/drive/api/guides/manage-changes
- https://developers.google.com/workspace/drive/api/v3/reference/changes/list
- https://supabase.com/docs/guides/ai/automatic-embeddings
- https://developers.llamaindex.ai/python/framework/module_guides/loading/ingestion_pipeline/
- https://github.com/tembo-io/pg_vectorize
