---
title: Coolify - API, Webhooks & GitOps Automation
aliases: [Coolify API, Coolify REST API, Coolify deploy webhook, Coolify API tokens, coolify-cli, Coolify GitHub App, Coolify manual webhooks, Coolify Terraform, Coolify n8n automation]
type: deep-dive
domain: devops
tags: [domain/devops, type/deep-dive, topic/coolify, topic/api, topic/webhooks, topic/gitops]
status: draft
created: 2026-12-24
updated: 2026-12-24
version_checked: "Coolify 4.7.x (4.7.3 reported) · coolify-cli 1.11 (reported) · token scopes read/read:sensitive/write/deploy/root per docs — 2026-12"
parent: "[[Coolify]]"
related: ["[[Coolify - Preview Deployments, Environments & Secrets]]", "[[Coolify - Operations, Backups & Hardening]]", "[[CI-CD - Deploy Pipelines for Coolify & Flutter Releases]]", "[[n8n]]", "[[Cloudflare - Zero Trust Tunnel & Access]]", "[[REST]]"]
---

# Coolify - API, Webhooks & GitOps Automation

> [!info] Deep dive of [[Coolify]]

> [!abstract] TL;DR
> Coolify has three ways in from outside:
> - **Git source webhooks**: GitHub App, or manual webhooks with a secret for GitHub/GitLab/Bitbucket/Gitea. These auto-deploy on push.
> - **REST API** at `/api/v1`: bearer tokens, with scopes fixed when the token is created.
> - **Deploy endpoint** `/api/v1/deploy?uuid=…`: what scripts, the CLI and [[n8n]] call.
>
> Give each token the smallest scope and an expiry, and keep the API off the open internet. Under ZP's zero-paid policy, **deploys come from Coolify's own webhooks or a local verify-then-deploy script, not hosted GitHub Actions**.

## Concept
| Entry point | Trigger | Auth | Typical use |
|---|---|---|---|
| GitHub App source | Push / PR events from GitHub | App installation token (short-lived) + webhook HMAC | Private repos, auto-deploy, PR previews, commit statuses |
| Deploy key source | None by itself | Read-only SSH key per repo | Private repo without the App. Add a manual webhook for auto-deploy |
| Manual Git webhook | Push event to `/webhooks/source/<provider>/events/manual` | Per-provider secret on the resource | GitLab, Bitbucket, Gitea, or GitHub without the App |
| Deploy webhook / API | `GET\|POST /api/v1/deploy` | `Authorization: Bearer <token>` | Local scripts, CLI, n8n, chat-ops |
| REST API | `/api/v1/*` | Bearer token, scoped | Provisioning, env vars, status, IaC |
| Notifications (outbound) | Deploy/backup/server events | Channel credentials | Discord/Telegram/Slack/email/webhook alerts |

**Token scopes** (from the official permissions doc; fixed at creation, can't be edited later):

| Scope | Grants | Notes |
|---|---|---|
| `read` | List and inspect resources | Secrets redacted |
| `read:sensitive` | Unredacted env values, passwords, private keys, Compose content, container logs | Treat as secret-equivalent |
| `write` | Create and update | **No DELETE**. Check the permissions doc for which scope allows deletes before scripting them |
| `deploy` | Deploy, restart, stop, cancel, `/api/v1/deploy` | Docs say deploy webhooks also need `write` |
| `root` | Bypasses scope checks | Still bound to its team, the instance API toggle and the IP allowlist |

- Team **Members** can only mint `read` tokens. Owners/Admins can mint the rest.
- Tokens are Laravel Sanctum personal access tokens, scoped to the **team that was active** when you created them.

## How It Works
```mermaid
flowchart LR
  DEV["Local: pnpm verify"] -->|"git push"| GH["GitHub"]
  GH -->|"App webhook (HMAC)"| WH["Coolify /webhooks/source/github/events"]
  DEV -->|"deploy.sh: Bearer deploy token"| API["Coolify /api/v1/deploy?uuid="]
  N8N["n8n workflow"] -->|"Bearer token"| API
  WH --> Q["Deployment queue (Redis/Horizon)"]
  API --> Q
  Q -->|"SSH"| SRV["Server / build server"]
  SRV --> NOTIF["Notifications → Discord/Telegram/webhook"]
  Q -->|"commit status / PR comment"| GH
```
1. **Enable the API**: Settings → Advanced → *API Access* on, plus an optional **IP allowlist** (CIDRs). Off means every `/api/v1/*` call except `/health` returns 403.
2. **Create a token**: Keys & Tokens → API Tokens → name, scopes, expiry. The value is shown once.
3. **Deploy request**: Coolify validates the token, scope, team and allowlist, then queues one deployment per matching resource, and returns `deployment_uuid`s right away (async).
4. **Git webhook**: Coolify checks the signature/secret, matches repo + branch (and *watch paths* if set) to resources with **Auto Deploy** on, then queues deployments. PR events create or destroy previews ([[Coolify - Preview Deployments, Environments & Secrets]]).

## Practical Usage
**Deploy endpoint parameters**:

| Param | Effect |
|---|---|
| `uuid=a,b,c` | Deploy one or more resources (comma-separated) |
| `tag=prod-web` | Deploy every resource with that tag |
| `force=true` | Rebuild without cache (`--no-cache`) |
| `pr=42` | Deploy the preview for PR 42 |

**Local verify-then-deploy** (zero-paid replacement for an Actions deploy job):
```bash
#!/usr/bin/env bash
# deploy.sh: run from a clean, pushed main branch
set -euo pipefail
COOLIFY_URL="https://coolify.example.my"
WEB_UUID="${WEB_UUID:?set the Coolify app UUID}"
TOKEN="$(security find-generic-password -s coolify-deploy -w)"   # macOS Keychain, never .env in repo
git diff --quiet && git fetch -q && [ "$(git rev-parse HEAD)" = "$(git rev-parse @{u})" ] \
  || { echo "commit + push first"; exit 1; }
pnpm lint && pnpm typecheck && pnpm test && pnpm build
DEP=$(curl -fsS -H "Authorization: Bearer $TOKEN" \
  "$COOLIFY_URL/api/v1/deploy?uuid=$WEB_UUID&force=false" | jq -r '.deployments[0].deployment_uuid')
until s=$(curl -fsS -H "Authorization: Bearer $TOKEN" "$COOLIFY_URL/api/v1/deployments/$DEP" | jq -r .status); \
  [[ "$s" =~ ^(finished|failed|cancelled) ]]; do sleep 5; done
echo "deployment $DEP → $s (sha $(git rev-parse --short HEAD))"; [ "$s" = finished ]
```
Turn **Auto Deploy off** on resources deployed this way. Otherwise the push and the script both deploy.

**Env vars via API** (sync from a local `.env.production`, never committed):
```bash
# Bulk upsert — idempotent
jq -Rn '[inputs | select(test("^[A-Z_]+=")) | capture("(?<key>[^=]+)=(?<value>.*)")
  | . + {is_preview:false, is_literal:true}] | {data: .}' < .env.production \
| curl -fsS -X PATCH -H "Authorization: Bearer $WRITE_TOKEN" -H "Content-Type: application/json" \
  --data @- "$COOLIFY_URL/api/v1/applications/$WEB_UUID/envs/bulk"
# Then redeploy: env changes don't apply to running containers
```
> [!warning] Unverified — check before relying on this
> The build/runtime flag field names in the env API (`is_build_time` vs newer split flags) changed across 4.x. Check the OpenAPI spec of your instance (`/docs/api-reference`) before scripting.

**Manual webhook (Gitea/GitLab/Bitbucket)**: resource → Webhooks → set the provider secret → in the Git host, add:
```text
URL:     https://coolify.example.my/webhooks/source/gitea/events/manual   # gitlab|bitbucket|github likewise
Secret:  <same secret>                 # GitHub/Gitea: HMAC-SHA256 signature; GitLab: X-Gitlab-Token compare
Events:  push (+ pull_request for previews)
```

**CLI** ([[Go]] binary, `coollabsio/coolify-cli`):
```bash
curl -fsSL https://raw.githubusercontent.com/coollabsio/coolify-cli/main/scripts/install.sh | bash
coolify context add prod https://coolify.example.my "$TOKEN" && coolify context use prod
coolify server list
coolify app list
coolify deploy uuid "$WEB_UUID" --force
coolify app env list "$WEB_UUID"
coolify update
```

**n8n** (HTTP Request node, Header Auth credential `Authorization: Bearer …`):
```json
{ "method": "GET", "url": "https://coolify.example.my/api/v1/deploy",
  "qs": { "tag": "client-acme-prod" }, "authentication": "genericCredentialType",
  "genericAuthType": "httpHeaderAuth" }
```
Pattern: Telegram `/deploy acme` → n8n checks the sender's ID against an allowlist → deploy → poll `/deployments/{uuid}` → reply with status. Send Coolify's **webhook notification channel** back into n8n to route failures to the right client channel.

**Wrong way**:
```text
❌ One root token in every repo/workflow → a leaked token can stop and reconfigure every resource
❌ Deploy webhook URL with ?token= in query string logs → tokens end up in proxy/CF logs (use the header)
❌ Hosted GitHub Actions job that curls /deploy on every push → billable minutes + duplicate deploys with Auto Deploy
❌ Exposing /api/v1 publicly "because the webhook needs it" → only /webhooks/* must be reachable by Git hosts
```

## Patterns & Anti-patterns
| Pattern | When | Anti-pattern to avoid |
|---|---|---|
| GitHub App + Auto Deploy on `main`, previews on PRs | Default for GitHub repos | Actions workflow re-implementing the same deploy |
| Local `deploy.sh` with a `deploy`-scoped token | Need verify-before-deploy without hosted CI | Auto Deploy **and** scripted deploy both on |
| One token per consumer (laptop, n8n, CLI), with expiry | Always | Shared long-lived `root` token |
| Tags (`client-acme-prod`) for multi-resource deploys | Web + worker + cron deployed together | Hard-coding 5 UUIDs in scripts |
| Watch paths (`apps/web/**`) per resource | Monorepo | Every push rebuilding every app |
| `/webhooks/*` publicly reachable, `/api/*` behind Tailscale/Access + IP allowlist | Dashboard hardened | Whole dashboard bypassing Access |
| Env vars from a local source of truth via bulk API | Many environments | Hand-editing 30 vars in the UI per client |

## Performance & Trade-offs
- **Deploys are async**: `/deploy` returns in about 100 ms. Real duration is build time (Next.js on a 4 vCPU KVM: 2–6 min). Poll every 5–10 s and don't block on HTTP.
- **Queue concurrency**: deployments per server are limited by the server's *concurrent builds* setting (default 2). Tag deploys of 6 resources queue up. Raise it only with RAM to spare, or use a build server ([[Coolify - Multi-Server, Build Servers & Scaling]]).
- **`force=true`** discards the layer cache. That's 3–10× slower, so use it only for cache corruption or base-image refresh.
- **GitHub App vs deploy key**: the App gives auto webhooks, previews, statuses and 1 h installation tokens, but one App reaches every repo it's installed on. Deploy keys are per-repo read-only (least privilege) but need manual webhooks and don't support previews/statuses.
- **IaC**: there's no official Terraform provider. Community providers (e.g. `SierraJC/coolify`) and scripts on the API exist, but API breaking changes (4.2.0) make them brittle. For ZP's scale, a versioned `coolify/` folder of `curl`/CLI scripts plus env files is enough.

> [!warning] Unverified — check before relying on this
> The default concurrent-builds value, the Terraform provider's maintenance status, and the exact CLI subcommands weren't confirmed against current releases. Run `coolify --help` and check the provider's last release date.

## Tips & Reminders
> [!tip] In ZP's stack
> - **Zero-paid policy**: prefer the **Coolify GitHub App + Auto Deploy** (Coolify does the work, so no Actions minutes are used), or `deploy.sh` after local `pnpm verify`. Heavy Next.js builds go to a **Coolify build server**, not GHCR images built in Actions. That supersedes the parent note's "build in GitHub Actions" tip unless ZP authorizes it case by case.
> - Store tokens in macOS Keychain / 1Password CLI, and in n8n credentials (encrypted with `N8N_ENCRYPTION_KEY`). Never put them in repo `.env` files or workflow JSON exports.
> - Cloudflare Access: add a **bypass policy for `/webhooks/*` only**, keep `/api/*` behind Access with a service token (`CF-Access-Client-Id` / `CF-Access-Client-Secret` headers in n8n/scripts) ([[Cloudflare - Zero Trust Tunnel & Access]]).
> - Record the deployed SHA and `deployment_uuid` in the PR comment as deploy evidence.

- `GET /api/v1/version` and `/api/v1/health` are cheap smoke tests for a token/URL pair.
- Rotate tokens when a laptop or n8n instance changes hands. Deleting the token revokes it immediately.
- Notifications: enable **deployment failed**, **backup failed**, **server unreachable** and **disk usage** at minimum, and send them to a channel humans read.
- The API is team-scoped. Agency setups with one team per client need one token per team.

## Version Notes
| Version | Change relevant here |
|---|---|
| 4.0.0-beta.464 | Fixed cross-team deployment read (CVE-2026-27881) and API domain enumeration (CVE-2026-27956) |
| 4.0.0-beta.466 | Read-scoped tokens could mutate via validation endpoints (CVE-2026-32718), fixed |
| 4.0.0-beta.474 | **Token expiry** added. Earlier tokens never expire (CVE-2026-42172) |
| 4.2.0 (2026-07) | Expanded API, **breaking API endpoint/permission changes**, audit logging |
| 4.6.0 (2026-11, reported) | Scoped access for team members/API tokens, DNS via API/MCP |
| 4.7.x (2026-11/12, reported) | Current line. coolify-cli 1.11 reported as paired |

> [!warning] Unverified — check before relying on this
> CVE fix versions come from aggregator summaries (NVD/INCIBE/SentinelOne), not the GHSA pages. 4.7.3 / CLI 1.11 come from a secondary source. Verify at https://github.com/coollabsio/coolify/security/advisories and the releases pages.

## Critical Issues & Gotchas
> [!danger] Tokens issued before beta.474 never expire
> CVE-2026-42172: pre-expiry Sanctum tokens stay valid until revoked. After upgrading, **revoke every old token and reissue it with an expiry**. Audit read-only tokens too: CVE-2026-32718 let `read` tokens make changes.

> [!danger] `root` / `read:sensitive` tokens = control-plane compromise
> `read:sensitive` returns DB passwords, private keys and every env value. `root` can reconfigure and deploy arbitrary images or compose to servers Coolify holds root SSH to. Never put these in n8n, chat bots or shared scripts. Use `deploy` (+`write` only if the webhook requires it).

> [!danger] Env-var injection paths
> Coolify passes env-var keys and values into shell commands over SSH, and past advisories have covered command injection through these paths. Any automation that writes env vars from user input (n8n forms, bots) must allowlist `^[A-Z][A-Z0-9_]*$` keys even on patched versions.

- **Dashboard behind Access/Tailscale breaks GitHub webhooks** silently: GitHub shows 302/403 in *Recent Deliveries*. Bypass `/webhooks/*` only.
- **Duplicate deploys**: GitHub App Auto Deploy + manual webhook + script on the same resource = 2–3 builds per push and OOM on small KVMs.
- **Webhook secret mismatch** returns 200 with no deploy on some providers. Check the Coolify deployment list, not only the Git host's delivery status.
- **Tokens are team-bound**: a token from the wrong active team gets 404 "resource not found", not 403.
- **GitHub App permission drift**: when Coolify updates require new App permissions, GitHub needs the owner to approve. Until then, previews/statuses fail.

## Related
- [[Coolify]]
- [[Coolify - Preview Deployments, Environments & Secrets]] — `pr=` deploys, preview variable groups
- [[Coolify - Operations, Backups & Hardening]] — dashboard exposure, 2FA, `APP_KEY`
- [[Coolify - Multi-Server, Build Servers & Scaling]] — build servers instead of hosted CI builds
- [[CI-CD - Deploy Pipelines for Coolify & Flutter Releases]] — pipeline shapes around the deploy endpoint
- [[n8n]] — chat-ops and alert routing on the API
- [[Cloudflare - Zero Trust Tunnel & Access]] — path bypass for webhooks, service tokens

## References
- https://coolify.io/docs/api/authorization
- https://coolify.io/docs/api/permissions
- https://coolify.io/docs/core/security/credentials/api-tokens
- https://coolify.io/docs/core/automation/deploy-webhooks
- https://coolify.io/docs/api-reference/api/
- https://coolify.io/docs/cli/what-is-the-coolify-cli
- https://github.com/coollabsio/coolify-cli
- https://nvd.nist.gov/vuln/detail/cve-2026-32718
- https://www.incibe.es/en/incibe-cert/early-warning/vulnerabilities/cve-2026-42172
- https://www.sentinelone.com/vulnerability-database/cve-2026-27956/
