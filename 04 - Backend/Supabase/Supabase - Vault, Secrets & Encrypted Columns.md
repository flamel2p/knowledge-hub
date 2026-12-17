---
title: Supabase - Vault, Secrets & Encrypted Columns
aliases: [Supabase Vault, vault.create_secret, vault.decrypted_secrets, pgsodium deprecation, Transparent Column Encryption, column-level encryption, encrypt PII Postgres, envelope encryption, Edge Function secrets, supabase secrets set, encrypting IC numbers, API key storage per tenant]
type: deep-dive
domain: backend
tags: [domain/backend, type/deep-dive, topic/supabase, topic/encryption, topic/secrets]
status: draft
created: 2026-12-17
updated: 2026-12-17
version_checked: "Supabase Vault (secrets in DB, decrypted view) · pgsodium/TCE deprecated by Supabase (avoid for new work) · Edge Function secrets · pgcrypto — 2026-12"
parent: "[[Supabase]]"
related: ["[[Supabase - Webhooks, pg_net & External Integrations]]", "[[Supabase - Data Retention, PDPA & Account Deletion]]", "[[CI-CD - Secrets Management with SOPS & Infisical]]", "[[Supabase - Row Level Security]]", "[[Supabase - Edge Functions, Cron & Queues]]", "[[LLM Security & Governance - Data Privacy, PII & Provider Data Handling]]"]
---

# Supabase - Vault, Secrets & Encrypted Columns

> [!info] Deep dive of [[Supabase]]

> [!abstract] TL;DR
> Three different needs:
> 1. **Platform secrets** for your code (Stripe keys, Meta tokens): Edge Function secrets (`supabase secrets set`) and server env vars. Never in tables, never in the client.
> 2. **Secrets used inside SQL** (pg_net calls to n8n/Edge Functions, per-tenant API keys used by triggers): **Supabase Vault**. `vault.create_secret()` stores encrypted, and the `vault.decrypted_secrets` view decrypts for privileged roles only.
> 3. **Encrypting sensitive columns** (IC numbers, bank accounts, health notes, tenant-provided API keys): prefer **application-level (envelope) encryption** with keys outside the database, or carefully scoped `pgcrypto`. Supabase has **deprecated pgsodium-based Transparent Column Encryption**, so don't build new features on it.
>
> Encryption at rest (disk) is already provided. Column encryption protects against **database dumps, backups, logs and over-privileged access**, at the cost of searchability.

## Concept
| Need | Tool | Who can read |
|---|---|---|
| Server/Edge Function secrets | `supabase secrets set`, Coolify env vars | Runtime only |
| Secrets used by SQL (pg_net headers) | Vault (`vault.secrets` + `decrypted_secrets`) | `postgres`/service roles, `security definer` functions |
| Per-tenant third-party credentials | Vault (named per tenant) or app-level encrypted column | Backend workers only |
| PII fields (IC, bank no.) | App-level encryption (AES-GCM, KMS/env key) + blind index for lookup | App server with key |
| Passwords | Never store. Supabase Auth hashes user passwords | — |
| Disk/backup encryption | Platform default | Supabase |

**Column encryption options**:

| Option | Pros | Cons | Pick it when… |
|---|---|---|---|
| App-level AES-GCM (key in env/KMS) | Key never in DB, portable | Can't query plaintext in SQL | PII you rarely search |
| `pgcrypto` `pgp_sym_encrypt` with key passed per query | Simple | Key travels to DB (logs/statements risk) | Small internal tools |
| Vault for secrets (not bulk PII) | Managed, simple API | Not designed for millions of rows | Credentials, tokens |
| pgsodium TCE | Transparent | **Deprecated by Supabase** | Avoid for new work |

## How It Works
```mermaid
flowchart LR
  APP["Next.js / worker (has DATA_KEY from env/KMS)"] -->|"encrypt IC → ciphertext + blind index"| DB[("customers: ic_cipher, ic_hash")]
  DB -->|"select by ic_hash"| APP
  TRG["Trigger / pg_cron"] -->|"select from vault.decrypted_secrets"| VAULT[("Vault")]
  TRG -->|"net.http_post with secret header"| N8N["n8n / Edge Function"]
  EF["Edge Functions"] -->|"Deno.env.get('STRIPE_KEY')"| SEC["Function secrets"]
```

## Practical Usage
**Store and use a Vault secret in SQL**:
```sql
select vault.create_secret('s3cr3t-n8n-token', 'n8n_webhook_token', 'Token for n8n webhook auth');

create or replace function public.notify_n8n(p_payload jsonb) returns bigint
language plpgsql security definer set search_path = '' as $$
declare v_token text;
begin
  select decrypted_secret into v_token from vault.decrypted_secrets where name = 'n8n_webhook_token';
  return net.http_post(url := 'https://n8n.client.my/webhook/orders',
                       headers := jsonb_build_object('x-api-key', v_token, 'content-type', 'application/json'),
                       body := p_payload);
end $$;
revoke all on function public.notify_n8n(jsonb) from public, anon, authenticated;
```
**Edge Function secrets**:
```bash
supabase secrets set STRIPE_SECRET_KEY=sk_live_... META_APP_SECRET=...
supabase secrets list
```
```ts
const stripeKey = Deno.env.get("STRIPE_SECRET_KEY")!;
```
**App-level envelope encryption for PII** (Node, AES-256-GCM + blind index):
```ts
import { createCipheriv, createDecipheriv, createHmac, randomBytes } from "node:crypto";
const KEY = Buffer.from(process.env.PII_DATA_KEY!, "base64");          // 32 bytes, from secret manager
const HKEY = Buffer.from(process.env.PII_HASH_KEY!, "base64");         // separate key for blind index

export function encrypt(plain: string) {
  const iv = randomBytes(12);
  const c = createCipheriv("aes-256-gcm", KEY, iv);
  const ct = Buffer.concat([c.update(plain, "utf8"), c.final()]);
  return Buffer.concat([iv, c.getAuthTag(), ct]).toString("base64");     // store in ic_cipher
}
export function decrypt(b64: string) {
  const buf = Buffer.from(b64, "base64");
  const d = createDecipheriv("aes-256-gcm", KEY, buf.subarray(0, 12));
  d.setAuthTag(buf.subarray(12, 28));
  return Buffer.concat([d.update(buf.subarray(28)), d.final()]).toString("utf8");
}
export const blindIndex = (v: string) => createHmac("sha256", HKEY).update(v.replace(/\D/g, "")).digest("hex");
```
```sql
alter table public.customers add column ic_cipher text, add column ic_hash text;
create index on public.customers (tenant_id, ic_hash);          -- exact-match lookup without plaintext
```
**Wrong way**:
```text
❌ Tenant API keys stored in a plain text column readable via RLS → any tenant admin bug leaks third-party credentials
❌ pgp_sym_encrypt(col, 'hard-coded-key') in migrations        → key in git and pg_stat_statements
❌ Selecting from vault.decrypted_secrets in client-facing RPCs  → secrets exposed through the Data API
❌ Building new features on pgsodium TCE                        → deprecated path, migration pain later
```

## Patterns & Anti-patterns
| Pattern | When | Anti-pattern to avoid |
|---|---|---|
| Vault for SQL-side secrets, revoked from client roles | pg_net/cron integrations | Secrets inline in trigger code |
| App-level encryption + blind index for PII lookup | IC/bank numbers | Plaintext PII "because RLS protects it" |
| Separate keys for encryption and hashing | Blind indexes | Reusing one key everywhere |
| Key rotation plan (key IDs stored with ciphertext) | Long-lived data | No way to rotate |
| Minimize stored PII (store last 4 digits when enough) | Data design | Encrypting what you shouldn't keep at all |
| Secrets in a manager (Infisical/SOPS) synced to env | Multi-project | Secrets in chat/notes ([[CI-CD - Secrets Management with SOPS & Infisical]]) |

## Performance & Trade-offs
- **Encrypted columns** can't be filtered, sorted or searched except via blind indexes (exact match). Design queries accordingly.
- **App-level crypto** costs microseconds per field, which is negligible. Decrypt only when displaying.
- **Key management** is the hard part: env vars are simple, cloud KMS adds rotation/audit but adds a dependency. For SMEs, a secret manager + documented rotation is a reasonable middle ground.
- **Vault** suits tens to thousands of secrets, not millions of rows of PII.

## Tips & Reminders
> [!tip] In ZP's stack
> - **High-value targets to encrypt**: MyKad/IC numbers, bank account numbers, tenant-supplied API keys (their WhatsApp/CRM/accounting tokens), medical notes for clinic clients ([[Supabase - Data Retention, PDPA & Account Deletion]]).
> - **pg_net to n8n**: store the n8n auth token in Vault and read it in `security definer` functions only ([[Supabase - Webhooks, pg_net & External Integrations]]).
> - **Self-hosted Supabase**: Vault depends on the server's root key configuration. Back up keys separately from database backups (and never in the same bucket).

- Revoke `vault` schema access from `anon`/`authenticated` (default, but verify after migrations).
- Never log decrypted values. Mask in admin UIs (show last 4).
- Include key backup/escrow in the client handover pack.
- Test restore: encrypted data is useless without keys ([[Coolify - Server Migration & Disaster Recovery]]).

## Version Notes
| Date | Change relevant here |
|---|---|
| 2022–23 | Supabase Vault and pgsodium-based TCE introduced |
| 2024–25 | Supabase deprecates pgsodium/TCE for new usage. Vault remains for secrets |
| 2025–26 | Edge Function secrets management in CLI/dashboard. New API keys model |

> [!warning] Unverified — check before relying on this
> Vault's internal encryption implementation after the pgsodium deprecation, exact `vault.create_secret` signature, and current deprecation timeline/status of pgsodium on Supabase weren't verified this run. Check https://supabase.com/docs/guides/database/vault.

## Critical Issues & Gotchas
> [!danger] Secrets and PII exposed through the Data API
> Any table, view or `security definer` function reachable by `anon`/`authenticated` that returns decrypted secrets or plaintext PII is one policy mistake away from a leak. Keep secret-reading functions revoked from client roles, keep PII encrypted at rest in columns, and run advisors and pgTAP tests to confirm exposure ([[Supabase - Row Level Security]]).

> [!danger] Losing the keys loses the data
> Encrypted columns become unreadable if the data key is lost (server rebuild, missing env var, rotated without re-encryption). For self-hosted setups, the Vault/root key must be backed up separately. Escrow keys in a password manager/secret manager, document rotation, and test decrypting from a restored backup.

- **Key rotation** requires re-encrypting rows. Store a key version with each ciphertext.
- **Blind indexes leak equality**: identical values produce identical hashes. Acceptable for lookups, but understand the trade-off.
- **Statement logs** (`pg_stat_statements`, slow query logs) may capture literal secrets passed in SQL. Pass via parameters, and avoid literals.
- **LLM pipelines**: don't send decrypted PII to AI providers unless necessary and disclosed ([[LLM Security & Governance - Data Privacy, PII & Provider Data Handling]]).

## Related
- [[Supabase]]
- [[Supabase - Webhooks, pg_net & External Integrations]] — Vault for outbound auth headers
- [[Supabase - Data Retention, PDPA & Account Deletion]] — minimizing and retaining PII
- [[CI-CD - Secrets Management with SOPS & Infisical]] — managing keys outside the DB
- [[Supabase - Row Level Security]] — access boundaries
- [[Supabase - Edge Functions, Cron & Queues]] — function secrets

## References
- https://supabase.com/docs/guides/database/vault
- https://supabase.com/docs/guides/functions/secrets
- https://supabase.com/docs/guides/database/extensions/pgsodium
- https://www.postgresql.org/docs/current/pgcrypto.html
- https://cheatsheetseries.owasp.org/cheatsheets/Cryptographic_Storage_Cheat_Sheet.html
