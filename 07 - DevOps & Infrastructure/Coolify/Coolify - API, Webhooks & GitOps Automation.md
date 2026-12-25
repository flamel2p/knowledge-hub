---
title: Coolify - API, Webhooks & GitOps Automation
aliases: [Coolify API, Coolify REST API, Coolify deploy webhook, Coolify API token permissions, Coolify GitOps, Coolify auto deploy, Coolify n8n automation]
type: deep-dive
domain: devops
tags: [domain/devops, type/deep-dive, topic/coolify, topic/api, topic/gitops, topic/webhooks]
status: draft
created: 2026-12-25
updated: 2026-12-25
version_checked: "4.7.0 latest listed stable, 4.8.0-rc.1 on preview (changelog); API v1 permissions read / read:sensitive / write / delete / deploy / root — 2026-12"
parent: "[[Coolify]]"
related: ["[[Coolify - Preview Deployments, Environments & Secrets]]", "[[Coolify - Operations, Backups & Hardening]]", "[[CI-CD - Deploy Pipelines for Coolify & Flutter Releases]]", "[[n8n]]", "[[Git]]", "[[Docker - Compose Patterns for Production]]", "[[Cloudflare - Zero Trust Tunnel & Access]]"]
---

# Coolify - API, Webhooks & GitOps Automation

> [!info] Deep dive of [[Coolify]]

> [!abstract] TL;DR
> Coolify has three automation entry points:
> - **Git source webhooks** (GitHub App or manual webhook with a secret) for auto-deploy on push.
> - The **deploy endpoint** `POST /api/v1/deploy?uuid=…|tag=…`, called by CI, scripts or [[n8n]].
> - The full **REST API v1** for envs, restarts and inventory.
>
> Tokens are **team-scoped, immutable, and permission-based**. Give automation `deploy`-only tokens. A `write` token can repoint a resource at any repo or image, which means code execution on your servers. A `200` from the deploy endpoint only means **queued**, so poll the deployment to know the outcome.

## Concept
| Entry point | Auth | Who calls it | Good for |
|---|---|---|---|
| GitHub App source | App installation and webhook signature | GitHub on push/PR | Default auto-deploy and PR previews, with zero CI |
| Manual Git webhook (`/webhooks/source/{github,gitlab,bitbucket,gitea}/events/manual`) | Shared webhook secret | Git host | Repos without the App (Gitea, self-hosted GitLab) |
| Deploy webhook `/api/v1/deploy` | Bearer token with `deploy` | CI job, local script, n8n, cron | Deploy **after** checks pass, image-tag deploys, batch by tag |
| REST API v1 (`/api/v1/*`) | Bearer token with per-verb permission | Scripts, n8n, MCP server, Coolify CLI | Env updates, restarts, inventory, drift checks |

**Token permissions** (Keys & Tokens → API tokens; shown once, can't be edited afterwards):

| Permission | Grants | Notes |
|---|---|---|
| `read` | List/inspect resources | Sensitive values redacted |
| `read:sensitive` | Env values, logs, Compose content, private keys | **Locked** env values are never returned, even to root |
| `write` | Create/update resources, envs | No DELETE |
| `delete` | DELETE requests | Rarely needed by automation |
| `deploy` | Deploy, restart, stop, cancel, `/api/v1/deploy` | The right scope for CI/n8n |
| `root` | Bypasses the verb checks | IP allowlist, instance API toggle and resource access still apply |

- Prerequisites: enable API access instance-wide (Settings → Advanced) and set the **allowed IPs** list. Tokens belong to the **current team**, so a token from team A can't see team B.
- Members can mint only `read` tokens. `write`/`deploy`/`root` need an Admin or Owner. To change scopes, create a new token and revoke the old one.

## How It Works
```mermaid
flowchart LR
  PUSH["git push main"] -->|"GitHub App webhook (signed)"| CQ
  CI["CI job / local script"] -->|"POST /api/v1/deploy (deploy token)"| CQ
  N8N["n8n runbook"] -->|"REST v1 (deploy / write token)"| CQ
  CQ["Coolify queue (Redis + Laravel jobs)"] -->|"concurrent builds per server"| SRV["Build server → docker build/pull"]
  SRV --> RUN["Health check → swap container → Traefik"]
  RUN -->|"status"| CQ
  CQ -->|"notifications (Telegram/Discord/email)"| OPS["Ops channel"]
```
1. The trigger arrives. Git webhooks are matched to resources by repo + branch (and **watch paths**, if set). API calls are matched by `uuid` or resource `tag`.
2. Coolify creates an `application_deployment_queue` row and returns a `deployment_uuid`.
3. The job runs on the build server, within that server's **concurrent builds** limit. Deploys of the **same resource** are serialized: a newer one waits, or you cancel the old one.
4. Health check passes → old container stopped. Fail → the old one keeps serving (single-host rolling).

## Practical Usage
**Deploy and wait for the result** (the idiomatic CI/local pattern):
```bash
#!/usr/bin/env bash
set -euo pipefail
: "${COOLIFY_URL:?}" "${COOLIFY_TOKEN:?}" "${APP_UUID:?}"
H=(-H "Authorization: Bearer $COOLIFY_TOKEN" -H "Accept: application/json")

dep=$(curl -fsS -X POST "${H[@]}" "$COOLIFY_URL/api/v1/deploy?uuid=$APP_UUID&force=false" \
      | jq -r '.deployments[0].deployment_uuid')
echo "queued $dep"

for _ in $(seq 1 90); do                       # ~15 min at 10 s
  st=$(curl -fsS "${H[@]}" "$COOLIFY_URL/api/v1/deployments/$dep" | jq -r '.status')
  case "$st" in
    finished) echo "✅ deployed"; exit 0 ;;
    failed|cancelled*) echo "❌ $st"; exit 1 ;;
  esac
  sleep 10
done
echo "⏱ timeout"; exit 1
```
**Batch deploy by resource tag** (Coolify tags, not image tags):
```bash
curl -fsS -X POST -H "Authorization: Bearer $COOLIFY_TOKEN" \
  "$COOLIFY_URL/api/v1/deploy?tag=client-acme"     # uuid OR tag, never both; comma-separate many
```
**Restart / stop** (deploy permission):
```bash
curl -fsS -X POST -H "Authorization: Bearer $COOLIFY_TOKEN" "$COOLIFY_URL/api/v1/applications/$APP_UUID/restart"
curl -fsS -X POST -H "Authorization: Bearer $COOLIFY_TOKEN" "$COOLIFY_URL/api/v1/services/$SVC_UUID/restart"
```
**Update an env var, then redeploy** (needs `write` + `deploy`; envs apply only on the next deploy):
```bash
curl -fsS -X PATCH -H "Authorization: Bearer $COOLIFY_WRITE_TOKEN" -H "Content-Type: application/json" \
  "$COOLIFY_URL/api/v1/applications/$APP_UUID/envs" \
  -d '{"key":"FEATURE_FLAGS","value":"checkout_v2","is_preview":false,"is_literal":true}'
# bulk: PATCH /api/v1/applications/{uuid}/envs/bulk  {"data":[{...},{...}]}
curl -fsS -X POST -H "Authorization: Bearer $COOLIFY_TOKEN" "$COOLIFY_URL/api/v1/deploy?uuid=$APP_UUID"
```
**Image-tag deploy** (build elsewhere, Coolify only pulls):
```bash
curl -fsS -X PATCH -H "Authorization: Bearer $COOLIFY_WRITE_TOKEN" -H "Content-Type: application/json" \
  "$COOLIFY_URL/api/v1/applications/$APP_UUID" -d "{\"docker_registry_image_tag\":\"$GIT_SHA\"}"
```
**Useful read endpoints**: `GET /api/v1/version`, `/health`, `/resources`, `/applications`, `/deployments` (currently running), `/deployments/applications/{uuid}`, `POST /deployments/{uuid}/cancel`. The Coolify CLI (`coolify deploy uuid <uuid>`) and the official MCP server wrap the same API.

**Wrong way**:
```text
❌ GET /api/v1/deploy?uuid=… from old snippets → newer docs say GET returns 405, so use POST
❌ root token in CI "because deploy failed with 403" → fix the scope, don't escalate
❌ Treating the 200 from /deploy as success → it's "queued"; the build can still fail 4 min later
❌ GitHub App auto-deploy ON *and* a CI deploy call → every push builds twice and the second waits in the queue
❌ PATCHing envs and expecting the running container to change → it doesn't until redeploy
```

## Patterns & Anti-patterns
| Pattern | When | Anti-pattern to avoid |
|---|---|---|
| **Compose/Dockerfile in repo = source of truth** (Docker Compose build pack reads `compose.yaml` from the branch) | All stacks | Editing the compose in the Coolify UI ("raw compose") so it drifts from Git |
| Auto-deploy via GitHub App + **watch paths** (`apps/web/**`) | Monorepos ([[Git - Monorepo Workflows with pnpm & Turborepo]]) | Every commit redeploying every app |
| Auto-deploy **off**, deploy called after local/CI checks pass | Client production | Untested `main` going straight live |
| `.env.example` keys vs `GET …/envs` keys **drift check** (nightly, `read` token) | Many envs/resources | Discovering a missing var at 2 am via a crash loop |
| One token per consumer (`ci-acme-deploy`, `n8n-ops-deploy`), labelled with owner + expiry | Always | One shared root token pasted everywhere |
| Resource tags (`client-acme`, `tier-prod`) for batch deploys/restarts | Base-image or CVE rebuilds | Shell loops over hard-coded UUID lists |
| Export inventory (`/resources`, keys only) to a private repo as JSON | Audit/DR ([[Coolify - Server Migration & Disaster Recovery]]) | Assuming the Coolify DB is reconstructable from memory |

**Drift check sketch** (keys only, so no `read:sensitive` needed):
```bash
comm -3 <(grep -oE '^[A-Z0-9_]+' .env.example | sort -u) \
        <(curl -fsS -H "Authorization: Bearer $COOLIFY_READ_TOKEN" \
            "$COOLIFY_URL/api/v1/applications/$APP_UUID/envs" | jq -r '.[] | select(.is_preview==false) | .key' | sort -u)
# column 1 = missing in Coolify, column 2 = in Coolify but undocumented
```

**n8n ops runbook** ([[n8n - Error Handling & Workflow Patterns]]): Uptime Kuma or Telegram `/restart web` → **Webhook** node → IF (allowlisted chat ID) → **HTTP Request** (Header Auth credential `Authorization: Bearer …`, `POST /applications/{uuid}/restart`) → **Wait** 30 s → `GET /deployments/applications/{uuid}` → Telegram summary ([[n8n - Telegram Bots & Internal Notifications]]). Keep the token in n8n credentials, never in node parameters or an exported workflow JSON.

## Performance & Trade-offs
- **Deploy queue**: each server has a *concurrent builds* setting (Server → Advanced) and a deployment timeout. On a 4–8 GB KVM, keep **1–2** concurrent builds. Two parallel Next.js builds plus production can OOM ([[Coolify - Multi-Server, Build Servers & Scaling]]).
- **Batch by tag** queues N deployments at once, and they drain at the concurrency limit. A 10-app CVE rebuild at 2 concurrent × ~4 min ≈ 20 min of build load. Run it off-peak (MYT night).
- **Polling**: 10 s intervals are plenty. Avoid tight loops against the API: the control plane is a small Laravel app sharing a VPS.
- **GitHub App vs deploy webhook**: the App means zero config and previews included, but it deploys whatever lands on the branch. The deploy webhook adds a gate (tests, approvals) at the cost of running something that calls it.
- **Image deploys** move build CPU off the server but need a registry and a builder. Git deploys are simpler but build on (or near) production.

> [!warning] Unverified — check before relying on this
> The default *concurrent builds* value (believed to be 2), the API rate limit (an `API_RATE_LIMIT` env var in `/data/coolify/source/.env` is reported) and the exact deployment `status` strings weren't confirmed in docs. Check `GET /api/v1/deployments/{uuid}` on your instance and https://coolify.io/docs/core/automation/deploy-webhooks.

## Tips & Reminders
> [!tip] In ZP's stack (zero-paid GitHub policy)
> - Prefer triggers that cost no GitHub minutes: **git push → GitHub App webhook** (Coolify builds), **n8n** runbooks, or a local `make deploy` that runs checks and then the deploy-and-wait script above.
> - Don't add hosted GitHub Actions jobs just to `curl` the deploy endpoint. Avoid `gh workflow run`. If image builds are needed, use a dedicated build server rather than Actions → GHCR.
> - Put the dashboard behind [[Cloudflare - Zero Trust Tunnel & Access]], and add an Access **bypass only for `/webhooks/*`** so GitHub can still reach it. Call `/api/v1/*` from inside the tunnel or Tailscale, plus the IP allowlist.

- Store `COOLIFY_TOKEN` in the local secret store or n8n credentials. Rotate quarterly and on staff/contractor exit. Record token name → consumer → scope → expiry in the client runbook.
- Set explicit **resource access** on tokens where your version supports it (4.6+ scoped access), so one client's CI token can't touch another client.
- Turn on Coolify deployment notifications (Telegram), so webhook-triggered deploys aren't silent.
- Use `force=true` only for cache-poisoning or base-image refreshes. It throws away layer cache and multiplies build time.
- Treat the official/community **MCP server** like a root shell. Give agents `read` tokens unless a human approves deploys.

## Version Notes
| Version | Change relevant here |
|---|---|
| v4 beta | `/api/v1` introduced; single "all/read-only" token model; GET deploy webhook common in docs |
| 4.2.0 (2026) | Expanded API and audit logging. **Breaking changes to team permissions and API endpoints**. Fixed an env-var-key command injection (advisory ID not verified) |
| 4.6.0 (2026-11, reported) | Scoped access for team members/API tokens, DNS management via API/MCP, update channels |
| Current docs (2026-12) | Permissions `read`, `read:sensitive`, `write`, `delete`, `deploy`, `root`; immutable tokens; deploy via **POST** (GET → 405) |
| 4.8.0-rc.1 | Preview channel only. Don't point production automation at it |

> [!warning] Unverified — check before relying on this
> Some docs mirrors and older OpenAPI chunks still show `GET /deploy`, and restart/stop as GET. Which verbs your instance accepts depends on the version, so check `/docs/api` on your own instance before hard-coding.

## Critical Issues & Gotchas
> [!danger] A `write` token is remote code execution
> `write` can change a resource's Git repo, branch, Dockerfile, image or Compose content, and `deploy` runs it on your server with Coolify's root-capable access. A leaked write+deploy token is equivalent to a leaked SSH root key for that server. CI and n8n get `deploy` only. Env-editing jobs run locally with a short-lived write token.

> [!danger] Env-var API and injection CVEs
> An env-var key → command injection over SSH (fixed in 4.2.0; check Coolify's GitHub security advisories for the ID) was reachable through env updates. Two CVSS 9.9 cross-tenant host-takeover bugs were also fixed in 4.2.0. Run ≥ 4.2.0, validate keys (`^[A-Z_][A-Z0-9_]*$`) in your own automation, and never pass user input into env names.

- **Webhook endpoint exposure**: the GitHub App and manual webhooks must be publicly reachable. If you put Access in front of everything, auto-deploy silently stops. If you expose everything, the API is internet-facing. Path-scoped bypass solves this.
- **Locked env values** are unreadable via the API (by design). Drift checks must compare keys or hashes, not values.
- **Duplicate builds**: auto-deploy + CI call + n8n schedule on the same resource → queued duplicates eating RAM. Pick one trigger per resource and document it.
- **Team scoping**: "resource not found" with a valid token usually means the token belongs to another team.
- **Preview leakage**: `/deploy?pr=…` with a deploy token builds PR code. Combined with public-fork PRs, that means a stranger's code runs with preview secrets ([[Coolify - Preview Deployments, Environments & Secrets]]).

## Related
- [[Coolify]]
- [[Coolify - Preview Deployments, Environments & Secrets]] — preview groups, `pr=` deploys
- [[Coolify - Operations, Backups & Hardening]] — token hygiene, `APP_KEY`, dashboard isolation
- [[Coolify - One-Click Services & Compose Deployments]] — compose build pack as GitOps source
- [[CI-CD - Deploy Pipelines for Coolify & Flutter Releases]] — pipeline shapes calling `/api/v1/deploy`
- [[n8n - Security, Credentials & Self-Hosting Hardening]] — storing Coolify tokens in n8n
- [[Docker - Compose Patterns for Production]] · [[Traefik]] · [[Git]]

## References
- https://coolify.io/docs/api/permissions
- https://coolify.io/docs/core/security/credentials/api-tokens
- https://coolify.io/docs/api/authorization
- https://coolify.io/docs/core/automation/deploy-webhooks
- https://coolify.io/docs/api/endpoints/deployments/deploy-by-tag-or-uuid
- https://coolify.io/docs/cli/command-reference/commands/deploy/uuid
- https://coolify.io/changelog
- https://dailysecurityreview.com/resources/coolify-4-2-0-fixes-two-cvss-9-9-cross-tenant-host-takeover-bugs/
