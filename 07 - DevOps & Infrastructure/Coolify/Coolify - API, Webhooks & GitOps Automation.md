---
title: Coolify - API, Webhooks & GitOps Automation
aliases: [Coolify API, Coolify REST API, Coolify deploy webhook, Coolify API token, Coolify GitOps, Coolify automation, Coolify MCP, manual git webhooks]
type: deep-dive
domain: devops
tags: [domain/devops, type/deep-dive, topic/coolify, topic/gitops, topic/ci-cd, topic/webhooks, topic/rest-api]
status: draft
created: 2026-12-23
updated: 2026-12-23
version_checked: "Coolify 4.7.0 stable (4.8.0-rc.1 preview) — /api/v1, scoped tokens read/read:sensitive/write/delete/deploy/root, POST-only state changes since 4.2.0, instance MCP since 4.1.0 — 2026-12"
parent: "[[Coolify]]"
related: ["[[Coolify - Preview Deployments, Environments & Secrets]]", "[[Coolify - Operations, Backups & Hardening]]", "[[CI-CD - Deploy Pipelines for Coolify & Flutter Releases]]", "[[n8n]]", "[[Traefik]]", "[[Cloudflare - Zero Trust Tunnel & Access]]", "[[Git - Branching, Releases & Recovery]]"]
---

# Coolify - API, Webhooks & GitOps Automation

> [!info] Deep dive of [[Coolify]]

> [!abstract] TL;DR
> Coolify has three automation surfaces: the **REST API** (`/api/v1`, Bearer token scoped to one team), **deploy webhooks** (`POST /api/v1/deploy?uuid=…|tag=…`), and **Git push webhooks** (GitHub App or manual GitLab/Gitea/Bitbucket webhooks with a ≥16-char secret).
> - Use the **GitHub App auto-deploy** for git push deploys and a **deploy-only token** for scripts and [[n8n]]. That needs no hosted CI.
> - Since **4.2.0**, state-changing calls must be `POST`. `GET` now returns 405.
> - A `root`/`write` token comes close to root on every server. Scope it, add an IP allowlist, rotate it.

## Concept
| Surface | Trigger | Auth | Use for |
|---|---|---|---|
| GitHub App source | Push / PR events signed by GitHub | App private key + webhook secret (Coolify-managed) | Default auto-deploy and PR previews |
| Manual Git webhooks | Push from GitLab, Gitea/Forgejo, Bitbucket, GitHub (deploy-key or public repos) | Per-provider secret, ≥16 chars, signature/token check | Non-GitHub-App repos |
| Deploy webhook | `POST /api/v1/deploy?uuid=<uuid>` | Bearer token with `deploy` | Scripts, n8n, an optional CI step |
| REST API | Any `/api/v1/*` call | Bearer token (team-bound, scoped) | Inventory, env sync, creating resources, restarts |
| Instance MCP | LLM client (since 4.1.0) | API token | Read-only ops questions from Claude and similar clients |
| Notifications | Coolify → Email/Discord/Telegram/Slack/Pushover/webhook | Channel credentials | Deploy/backup/status events → n8n → chat |

**Token scopes** (choose them at creation time; you can't change them later, so to change scope you create a new token and revoke the old one):

| Scope | Grants | Typical holder |
|---|---|---|
| `read` | List/get resources (sensitive values hidden) | Monitoring, inventory, MCP |
| `read:sensitive` | Also returns env values, DB passwords, keys | Backup/export scripts only |
| `write` | Create/update resources and envs (no delete) | Infra-as-script bootstrap |
| `delete` | `DELETE` endpoints | Almost nobody. Use a short-lived token |
| `deploy` | Deploy, restart, stop, cancel, `/api/v1/deploy` | Deploy scripts, n8n, CI. Pair with `read` to poll `/deployments` |
| `root` | Bypasses scope checks (still team-bound, IP allowlist and role checks still apply) | Break-glass only |

- **Enable the API** first. On self-hosted instances API access is off by default: **Settings → Advanced → API Access** plus "Allowed IPs". A 403 with a valid token usually means the API is disabled or your IP isn't on the allowlist.
- Members (read-only since 4.3.0) can only mint `read` tokens. Only admins and owners can grant `write`, `deploy`, `read:sensitive` or `root`.

## How It Works
```mermaid
flowchart LR
  PUSH["git push main"] -->|"GitHub App webhook (signed)"| CO["Coolify /webhooks/source/github/events"]
  GL["GitLab / Gitea / Bitbucket push"] -->|"manual webhook + secret"| CO
  SCRIPT["local deploy.sh / n8n"] -->|"POST /api/v1/deploy (Bearer deploy token)"| CO
  CO --> Q["Deployment queue (per app; older queued webhook deploys cancelled ≥4.7.0)"]
  Q --> B["Build + rolling container swap behind Traefik"]
  B --> N["Notifications → Telegram / Discord / webhook → n8n"]
```
1. Coolify matches incoming events by repo and branch to every application watching that branch.
2. It queues a deployment job (one active per app; extras queue). The API returns `deployment_uuid`s immediately and doesn't wait for the build.
3. Poll `GET /api/v1/deployments/{uuid}` (needs `read`) for `status` (`queued`, `in_progress`, `finished`, `failed`, `cancelled-by-user`).
4. When it finishes, notifications fire to the configured channels.

## Practical Usage
**Smoke test + inventory** (token in env, never in shell history):
```bash
export COOLIFY_URL=https://coolify.example.my COOLIFY_TOKEN="$(op read op://ops/coolify/read-deploy-token)"
api() { curl -fsS -H "Authorization: Bearer $COOLIFY_TOKEN" -H "Accept: application/json" "$@"; }
api "$COOLIFY_URL/api/v1/version"
api "$COOLIFY_URL/api/v1/applications" | jq -r '.[] | [.uuid, .name, .git_branch, .status] | @tsv'
api "$COOLIFY_URL/api/v1/services"  | jq -r '.[] | [.uuid, .name] | @tsv'
api "$COOLIFY_URL/api/v1/databases" | jq -r '.[] | [.uuid, .name, .status] | @tsv'
```

| Endpoint (prefix `/api/v1`) | Method | Scope |
|---|---|---|
| `/applications`, `/applications/{uuid}` | GET / PATCH | read / write |
| `/applications/private-github-app`, `/private-deploy-key`, `/public`, `/dockerfile`, `/dockerimage` | POST | write |
| `/applications/{uuid}/envs`, `/envs/bulk` | GET / POST / PATCH | read(:sensitive) / write |
| `/applications/{uuid}/start\|stop\|restart` | POST (≥4.2.0) | deploy |
| `/deploy?uuid=a,b&force=false` · `?tag=prod` · `&pr=42` | POST (≥4.2.0) | deploy |
| `/deployments`, `/deployments/{uuid}`, `/deployments/applications/{uuid}` | GET | read |
| `/services`, `/databases`, `/servers`, `/projects`, `/resources` | GET / POST / PATCH | read / write |

**Deploy and wait** (local script; replaces a hosted CI job):
```bash
#!/usr/bin/env bash
set -euo pipefail
: "${COOLIFY_URL:?}" "${COOLIFY_TOKEN:?}" "${APP_UUID:?}"
dep=$(curl -fsS -X POST -H "Authorization: Bearer $COOLIFY_TOKEN" \
  "$COOLIFY_URL/api/v1/deploy?uuid=$APP_UUID&force=false" | jq -r '.deployments[0].deployment_uuid')
for _ in $(seq 1 90); do   # 15 min max
  s=$(curl -fsS -H "Authorization: Bearer $COOLIFY_TOKEN" "$COOLIFY_URL/api/v1/deployments/$dep" | jq -r .status)
  case "$s" in finished) echo "✅ $dep"; exit 0;; failed|cancelled*) echo "❌ $dep $s"; exit 1;; esac
  sleep 10
done; echo "⏱ timeout $dep"; exit 2
```
Run it after local checks (`pnpm lint && pnpm test && pnpm build && ./deploy.sh`). Use `?tag=prod` to deploy every resource carrying the Coolify tag `prod` in one call (for example after a shared-variable change).

**Env-var sync from a git-ignored file** (idempotent upsert; values never committed):
```bash
jq -Rn '[inputs | select(test("^[A-Z_][A-Z0-9_]*=")) | capture("^(?<key>[^=]+)=(?<value>.*)$")
        | . + {is_preview:false}] | {data: .}' < .env.production \
| curl -fsS -X PATCH -H "Authorization: Bearer $COOLIFY_WRITE_TOKEN" -H "Content-Type: application/json" \
    --data @- "$COOLIFY_URL/api/v1/applications/$APP_UUID/envs/bulk" >/dev/null
```
**Idempotent infra-as-script**: look up the resource by name first and create it only if it's missing. Re-running the script then converges instead of duplicating:
```bash
uuid=$(api "$COOLIFY_URL/api/v1/applications" | jq -r --arg n "acme-web" '.[] | select(.name==$n) | .uuid')
if [ -z "$uuid" ]; then
  uuid=$(curl -fsS -X POST -H "Authorization: Bearer $COOLIFY_WRITE_TOKEN" -H "Content-Type: application/json" \
    "$COOLIFY_URL/api/v1/applications/private-github-app" -d @- <<JSON | jq -r .uuid
{"name":"acme-web","project_uuid":"$PROJECT_UUID","environment_name":"production","server_uuid":"$SERVER_UUID",
 "github_app_uuid":"$GH_APP_UUID","git_repository":"zp/acme-web","git_branch":"main",
 "build_pack":"dockerfile","ports_exposes":"3000","domains":"https://acme.example.my","instant_deploy":false}
JSON
)
fi
echo "acme-web=$uuid"   # then env sync → deploy
```
**Manual Git webhook** (GitLab/Gitea/Bitbucket): app → *Webhooks → Manual Git Webhooks*. Enter a ≥16-char secret (`openssl rand -hex 32`), save, copy the provider-specific URL into the provider (GitLab *Settings → Webhooks*, "Push events", same secret token), push to the configured branch, and confirm a webhook deployment appears in *Deployment Logs*.

**Deploy by branch or git tag**: each application tracks **one branch**. For release-tag deploys, point production at a `release` branch you fast-forward from a tag ([[Git - Branching, Releases & Recovery]]), or PATCH the app's pinned commit before calling `/deploy`.

**Wrong way**:
```text
❌ curl "$URL/api/v1/deploy?uuid=…&token=…"  → token in URL/access logs. Use the Authorization header
❌ GET /api/v1/deploy on ≥4.2.0               → 405. Old scripts silently stop deploying
❌ One root token shared by n8n, laptop and CI → one leak = every server
❌ GitHub App auto-deploy AND a script deploying on the same push → double builds and racing migrations
```

## Patterns & Anti-patterns
| Pattern | When | Anti-pattern to avoid |
|---|---|---|
| GitHub App auto-deploy on `main`, previews on PRs | Default for GitHub repos | Hosted CI job whose only step is `curl /deploy` |
| Auto-deploy **off** in prod + `deploy.sh` after local verify | Client production needing a gate | Auto-deploying every push to prod with no checks |
| One token per caller, minimal scope, named `n8n-deploy-acme` | Always | A single shared `root` token |
| Resource tags (`prod`, `client-acme`) + `/deploy?tag=` | Fleet redeploys after shared-var or base-image changes | Looping over hard-coded UUIDs in five scripts |
| Lookup-then-create scripts kept in git (no secrets) | Rebuilding an instance, onboarding clients | Click-ops that nobody can reproduce in DR |
| Notifications → n8n webhook → Telegram + audit log | Ops visibility | Watching the dashboard manually |

## Performance & Trade-offs
- **Push vs pull**: webhooks deploy within seconds, but they need Coolify reachable from GitHub/GitLab. Behind a Cloudflare Tunnel, expose only the webhook paths ([[Cloudflare - Zero Trust Tunnel & Access]]).
- **Queueing**: one build per app at a time. Since 4.7.0, older *queued* webhook deploys are cancelled by default, so bursty pushes build only the latest commit. API-triggered deploys still queue.
- **Builds on the KVM**: each deploy is a full image build (Next.js uses 1–3 GB RAM). Deploying by tag across 10 apps builds all 10, so stagger them or use a build server ([[Coolify - Multi-Server, Build Servers & Scaling]]).
- **API is plain Laravel REST**: no pagination guarantees on list endpoints, and there's no rate limiting you control. Cache inventory and don't poll faster than every 5–10 s.
- **Hosted CI (GitHub Actions)** can build and push images to GHCR, then deploy the image. It saves KVM RAM but costs Actions minutes. **Not allowed under ZP's zero-paid hosted CI policy** without explicit approval ([[CI-CD]]).

## Tips & Reminders
> [!tip] In ZP's stack
> - Coolify on Hostinger KVM behind [[Traefik]]. Put the dashboard behind Cloudflare Access, with a **bypass policy only for `/webhooks/*` and `/api/v1/deploy`** (or a service token for n8n).
> - Next.js apps use the GitHub App auto-deploy on `main` (staging) and auto-deploy off plus `deploy.sh` for production. **No GitHub Actions.**
> - Self-hosted [[n8n]] does ops automation through an HTTP Request node with Header Auth `Authorization: Bearer {{read+deploy token}}`. Typical flows: nightly `GET /applications` health report, a "redeploy client X" Telegram command, a rollback by redeploying the previous commit.
> - Coolify notifications (webhook channel) post to an n8n Webhook node, which fans out to Telegram and appends to a Google Sheet deploy log. That log is your client change record.
> - Keep tokens in the n8n credential store ([[n8n - Security, Credentials & Self-Hosting Hardening]]). Never paste them into workflow JSON that gets exported to git.

- Store resource UUIDs (not secrets) in the repo, e.g. `ops/coolify.json`, so scripts and n8n share one map.
- Give tokens a calendar rotation (every 90 days) and revoke them immediately when a laptop or n8n instance is compromised.
- The **instance MCP** (4.1.0+) is read-only. Pair it with a `read` token, never `root`, for AI-assisted ops ([[Coolify - Operations, Backups & Hardening]]).

## Version Notes
| Version | Change relevant here |
|---|---|
| v4 beta | `/api/v1` with team tokens, `GET /deploy?uuid=`, manual Git webhooks |
| 4.1.0 | Instance-level MCP (read-only tools). Deprecated Docker Compose application endpoint removed |
| 4.2.0 | **Breaking**: start/stop/restart/deploy/enable/disable require `POST` (`GET` → 405). Expanded API, tags, audit log |
| 4.3.0 | Member role read-only. Members can only create `read` tokens |
| 4.5.0 | MCP token creation works when the REST API is disabled |
| 4.6.0 | Scoped access for members/API tokens, DNS management via API/MCP (reported) |
| 4.7.0 | Older queued webhook deploys cancelled by default. Deploy permission checked before preview/image-tag changes |
| 4.8.0-rc.1 | Backup-schedule API endpoints changed (preview channel only) |

> [!warning] Unverified — check before relying on this
> - The docs conflict on whether `/api/v1/deploy` needs `write` in addition to `deploy`. Test your token.
> - Exact bulk-env payload field names, the pinned-commit PATCH field, notification webhook payload shape, and the status of an official `coolify` CLI weren't confirmed.
> - Check https://coolify.io/docs/api-reference/api/ against your instance version.

## Critical Issues & Gotchas
> [!danger] Token blast radius ≈ root on your servers
> `write` can change a build command, Dockerfile path or env var, and the next deploy runs that code on the host via Docker. `read:sensitive` dumps every secret. Treat any `write`/`root` token as SSH root to every server in the team. Use per-caller tokens with minimal scope, an IP allowlist, and 2FA on the minting accounts.

> [!danger] Exposed API / dashboard
> The Jan 2026 critical CVE wave (auth bypass, command injection) and **CVE-2026-84694** (env-var key → SSH command injection, fixed in 4.2.0) are reachable through the dashboard and API surface. Run the latest 4.x stable, keep the API **disabled unless used**, and never expose `:8000` publicly. Allowlist n8n's egress IP.

> [!warning] Unverified — check before relying on this
> The CVE ID, the Jan 2026 dates, the 4.2.0 fix version and the 4.6.0 "(reported)" row weren't verified this run. Check Coolify's GitHub security advisories and release notes.

> [!danger] Webhook secret validation
> An empty or short manual-webhook secret lets anyone POST a forged push and trigger builds (DoS on a small KVM, or deploying an attacker-chosen ref on public repos). Use 32+ random bytes, one secret per provider, and rotate on staff changes. Never enable "public PR deployments" on public repos.

> [!danger] Deploy races
> GitHub App push + script `/deploy` + `?tag=` fleet deploys can overlap. Two containers then run `prisma migrate deploy` / Supabase migrations concurrently, or an older commit finishes last. Pick **one trigger per environment**, use `force=false`, and run migrations as a single locked step (Postgres advisory lock) rather than at every container start.

- Deleting via API (`DELETE … ?delete_volumes=true`) is irreversible. Keep the `delete` scope out of automation.
- UUIDs change when a resource is recreated, e.g. after a DR restore ([[Coolify - Server Migration & Disaster Recovery]]). Re-resolve them by name, not hard-coded.

## Related
- [[Coolify]]
- [[Coolify - Preview Deployments, Environments & Secrets]] — PR previews, `&pr=` deploys, env scoping
- [[Coolify - Operations, Backups & Hardening]] — API exposure, 2FA, patching
- [[CI-CD - Deploy Pipelines for Coolify & Flutter Releases]] — pipeline shapes around `/deploy`
- [[n8n]] — ops automation calling the Coolify API
- [[Cloudflare - Zero Trust Tunnel & Access]] — gating dashboard while allowing webhooks
- [[Git - Branching, Releases & Recovery]] — release branches/tags feeding deploys

## References
- https://coolify.io/docs/api-reference/api/
- https://coolify.io/docs/api/authorization
- https://coolify.io/docs/api/permissions
- https://coolify.io/docs/core/security/credentials/api-tokens
- https://coolify.io/docs/core/automation/deploy-webhooks
- https://coolify.io/docs/applications/deployments/manual-webhooks
- https://coolify.io/docs/mcp/setup
- https://github.com/coollabsio/coolify/releases
- https://newreleases.io/project/github/coollabsio/coolify/release/v4.2.0
- https://newreleases.io/project/github/coollabsio/coolify/release/v4.7.0
