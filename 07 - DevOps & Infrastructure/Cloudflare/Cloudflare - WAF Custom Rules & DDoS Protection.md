---
title: Cloudflare - WAF Custom Rules & DDoS Protection
aliases: [Cloudflare WAF custom rules, Rulesets engine, Cloudflare DDoS, HTTP DDoS managed ruleset, Under Attack mode, Authenticated Origin Pulls, origin lockdown, cloudflare_ruleset]
type: deep-dive
domain: devops
tags: [domain/devops, type/deep-dive, topic/cloudflare, topic/waf, topic/ddos, topic/security, lang/hcl]
status: draft
created: 2026-12-24
updated: 2026-12-24
version_checked: "Cloudflare WAF / Rulesets engine (SaaS), Terraform provider cloudflare v5.x, DDoS Threat Report H1 2026 — 2026-12"
parent: "[[Cloudflare]]"
related: ["[[Network Security - Cloudflare WAF & Rate Limiting Rules]]", "[[Cloudflare - Zero Trust Tunnel & Access]]", "[[Cloudflare - Turnstile & Bot Protection for Forms]]", "[[Cloudflare - Logs, Analytics & Security Events]]", "[[Traefik]]", "[[n8n]]", "[[Coolify]]", "[[Supabase]]"]
---

# Cloudflare - WAF Custom Rules & DDoS Protection

> [!info] Deep dive of [[Cloudflare]]

> [!abstract] TL;DR
> Every Cloudflare security feature is now a **ruleset bound to a phase** in the Rulesets engine. DDoS mitigation (L3/4 and `ddos_l7`) runs first, is unmetered and can't be skipped. Then come custom rules → rate limiting → managed rules → bot rules.
> - **Free** gives you 5 custom rules, 1 rate limiting rule, the Free Managed Ruleset and full DDoS protection. That's enough for most SME zones if you manage the rules as code.
> - **The one thing to remember**: none of it matters if the origin answers direct traffic. Lock the origin with Tunnel, an IP allowlist or Authenticated Origin Pulls.
>
> Policy design (which paths to skip, challenge or rate-limit) lives in [[Network Security - Cloudflare WAF & Rate Limiting Rules]]. This note covers the engine, DDoS, origin lockdown and IaC.

## Concept
**Phases a proxied HTTP request passes through** (simplified, security-relevant subset):

| # | Phase / feature | Ruleset kind | Configurable on Free? | Skippable by a custom `skip`? |
|---|---|---|---|---|
| 1 | Network-layer DDoS (L3/4) | Cloudflare managed | No (always on) | No |
| 2 | `ddos_l7`: HTTP DDoS Attack Protection | Managed + overrides | Sensitivity/action override (1 zone-wide rule) | No |
| 3 | URL normalization, redirects, transforms, configuration rules, origin rules | Zone entrypoints | Yes | — (they run before the WAF) |
| 4 | IP Access rules, User Agent blocking, Zone Lockdown (legacy products) | Legacy | Yes | Yes (`products`) |
| 5 | `http_request_firewall_custom`: **custom rules** | Zone entrypoint | 5 rules | Yes (`ruleset: current`) |
| 6 | `http_ratelimit`: rate limiting rules | Zone entrypoint | 1 rule | Yes (`phases`) |
| 7 | `http_request_firewall_managed`: managed rules | Execute rules | Free Managed Ruleset only | Yes (`phases`) |
| 8 | `http_request_sbfm`: Super Bot Fight Mode | Managed | Bot Fight Mode only (**not skippable**) | SBFM yes (Pro+), BFM **no** |

**Custom rule actions**: `block`, `managed_challenge`, `js_challenge`, `challenge` (interactive), `skip`, and `log` (Enterprise only). There is no `allow`. Use `skip` to exempt traffic from later rules or phases.

**Expression fields used most** (Wireshark-like language):

| Field | Meaning | Plan |
|---|---|---|
| `http.host`, `http.request.uri.path`, `http.request.uri.query`, `http.request.method` | Request basics | All |
| `ip.src`, `ip.src.country`, `ip.src.asnum`, `ip.src.continent` | Client IP and geo/ASN (old names: `ip.geoip.*`) | All |
| `http.request.headers["x-signature"]`, `http.user_agent`, `http.referer` | Headers | All |
| `cf.client.bot` | Known good (verified) bots: Googlebot, Bingbot… | All |
| `cf.verified_bot_category` | e.g. `"Search Engine Crawler"`, `"Monitoring & Analytics"` | All |
| `ip.src in $office_ips` | Custom IP list | All (list count varies by plan) |
| `matches` (regex operator) | Regex on strings | Business+ |
| `cf.bot_management.score`, `cf.waf.score` (attack score), `cf.waf.score.sqli` | ML scores 1–99 | Enterprise / add-ons |
| `cf.threat_score` | IP reputation score | **Deprecated**. Don't build new rules on it |

> [!warning] Unverified — check before relying on this
> Per-plan counts (Free 5 / Pro 20 / Business 100 custom rules; Free 1 rate limiting rule, with 10 s period and timeout), the `matches` plan gate and `cf.threat_score` deprecation status weren't confirmed from a primary source this run. Check https://developers.cloudflare.com/waf/custom-rules/ and the fields reference.

## How It Works
```mermaid
flowchart LR
  A[Packet] --> L34[L3/4 DDoS<br/>always on] --> TLS[TLS + HTTP] --> L7[ddos_l7<br/>HTTP DDoS ruleset]
  L7 --> CFG[transform / config / origin rules]
  CFG --> CR[custom rules] --> RL[rate limiting] --> MR[managed rules] --> BOT[bot rules] --> C[cache] --> O[origin]
  CR -. skip .-> MR
```
- **Entrypoint rulesets**: each zone has at most one entrypoint ruleset per phase. The dashboard edits it implicitly, while the API and Terraform address it explicitly (`/rulesets/phases/<phase>/entrypoint`). Account-level entrypoints (Enterprise) run **before** the zone ones.
- **Evaluation**: rules run in order. Terminating actions (`block`, the challenges) stop evaluation. `skip` jumps over the rest of the current ruleset, over named phases, or over legacy products. Challenge cookies (`cf_clearance`) exempt solved clients for the zone's Challenge Passage TTL.
- **DDoS managed rulesets** are fingerprints maintained by Cloudflare and deployed automatically. Overrides change their **sensitivity** (High (default) / Medium / Low / Essentially Off) and **action** (block, managed challenge…). They don't change detection logic. Free/Pro/Business get one zone-wide override. Scoped overrides by expression, Adaptive DDoS and L3/4 overrides are Enterprise / Advanced DDoS.
- **Under Attack mode** is the "I'm Under Attack!" Security Level. Every visitor gets a JS interstitial for ~5 s. Apply it per path with a **configuration rule** (`security_level: under_attack`) instead of zone-wide.

## Practical Usage
**Terraform (provider v5: `rules` is a list attribute, not repeated blocks)**:
```hcl
resource "cloudflare_ruleset" "waf_custom" {
  zone_id = var.zone_id
  name    = "default"
  kind    = "zone"
  phase   = "http_request_firewall_custom"
  rules = [
    {
      ref         = "skip_webhooks"
      description = "skip: n8n + payment webhooks (signatures verified in app)"
      expression  = "(http.host eq \"hooks.client.my\" and http.request.method eq \"POST\")"
      action      = "skip"
      action_parameters = {
        ruleset = "current"                       # skip remaining custom rules
        phases  = ["http_ratelimit", "http_request_sbfm"] # sbfm skip needs Pro+ SBFM; drop on Free
      }
      logging = { enabled = true }                # keep skips visible in Security Events
    },
    {
      ref         = "block_admin_direct"
      description = "block: Coolify/n8n editor paths on public hostnames"
      expression  = "(http.host in {\"app.client.my\" \"hooks.client.my\"} and (starts_with(http.request.uri.path, \"/webhook-test/\") or starts_with(http.request.uri.path, \"/rest/\")))"
      action      = "block"
    },
    {
      ref         = "challenge_geo_login"
      description = "managed challenge: auth pages from outside MY/SG, except verified bots"
      expression  = "(http.request.uri.path in {\"/login\" \"/signup\"} and not ip.src.country in {\"MY\" \"SG\"} and not cf.client.bot)"
      action      = "managed_challenge"
    },
  ]
}
```
**HTTP DDoS override** (all plans: one rule, zone-wide):
```hcl
resource "cloudflare_ruleset" "ddos_l7" {
  zone_id = var.zone_id
  name    = "ddos overrides"
  kind    = "zone"
  phase   = "ddos_l7"
  rules = [{
    expression = "true"
    action     = "execute"
    action_parameters = {
      id        = "4d21379b4f9f4bb088e0729962c8b3cf"   # HTTP DDoS Attack Protection managed ruleset ID (verify in API)
      overrides = { sensitivity_level = "medium" }     # lower only if legit bursts trip it (Security Events show rule IDs)
    }
  }]
}
```
**Origin lockdown option A: firewall to Cloudflare ranges** (and mind the Docker bypass):
```bash
for ip in $(curl -s https://www.cloudflare.com/ips-v4) $(curl -s https://www.cloudflare.com/ips-v6); do
  ufw allow proto tcp from "$ip" to any port 443
done
ufw deny 443/tcp; ufw deny 80/tcp
# Docker-published ports skip UFW's INPUT chain. Filter in DOCKER-USER, or rely on the Hostinger VPS firewall
iptables -I DOCKER-USER -p tcp --dport 443 -j DROP          # then insert ACCEPT rules for CF ranges above it
```
**Option B: Authenticated Origin Pulls (mTLS)** on [[Traefik]]:
```yaml
# dynamic config: require Cloudflare's client cert at the origin
tls:
  options:
    cf-aop:
      clientAuth:
        caFiles: [/certs/cloudflare-origin-pull-ca.pem]   # zone-level AOP CA (shared by ALL CF customers)
        clientAuthType: RequireAndVerifyClientCert
```
Then turn on SSL/TLS → Origin Server → Authenticated Origin Pulls. Zone-level AOP proves "via Cloudflare", not "via **my** zone". Use **per-hostname AOP with your own cert** to stop attackers proxying through their own Cloudflare account.

**Option C: [[Cloudflare - Zero Trust Tunnel & Access|Tunnel]]**: no inbound ports at all. This is the strongest option and the default for admin UIs.

**Wrong way**:
```text
❌ skip rule with expression `http.request.uri.path contains "/api"` placed first → disables every later block for /api, /api-docs, /wp/api…
❌ Zone-wide Under Attack during an incident     → Flutter/n8n/Stripe clients receive HTML interstitials, webhooks retry-storm
❌ Firewalling with UFW only on a Docker host    → published container ports still reachable from anywhere
❌ Rules edited in dashboard AND Terraform       → drift; next apply silently deletes the dashboard hotfix
```

## Patterns & Anti-patterns
| Pattern | When | Anti-pattern to avoid |
|---|---|---|
| Split hostnames: `app.` (humans), `api.` (apps), `hooks.` (machines) | Any product with webhooks/mobile | One host, a forest of path exceptions |
| `skip` scoped by host + method (+ source ASN/list), with logging | Webhook receivers | `skip` matching broad substrings |
| Order: skips → blocks → challenges, reviewed on each change | Custom rules | Appending rules wherever the dashboard puts them |
| Admin UIs (Coolify `:8000`, n8n editor, Supabase Studio) behind Tunnel + Access | Always | Exposing them and "protecting" with a geo rule |
| One rate limit rule (Free) on OTP/login, app-level limits for the rest | Free plan | Spending the single rate limit rule on `/` |
| Rules in git (Terraform/JSON), `terraform import` existing entrypoints first | >1 zone | Click-ops per client zone |
| Lower DDoS sensitivity only for the false-positive rule, after reading Security Events | Legit traffic spikes | Setting the whole ruleset to "Essentially Off" |

## Performance & Trade-offs
- **Latency**: rule evaluation is in-process at the PoP, with no measurable per-request cost for tens of rules. Challenges add a round trip plus a JS execution for first-time visitors.
- **Cost**: DDoS mitigation is unmetered on every plan (no surge billing). WAF value scales by plan: Pro (~USD 20–25/zone/month) adds the full Cloudflare Managed Ruleset and the **OWASP Core Ruleset** (paranoia levels plus an anomaly score threshold, noisy on JSON APIs). Business adds regex and more rules.
- **Limits**: request body inspection by managed rules has a size limit, so large bodies are only partially scanned. Free/Pro uploads are capped at 100 MB per request.
- **False-positive budget**: OWASP at PL1 / threshold "medium" is the sane start. Add per-path exceptions (`skip` specific managed rule IDs) rather than lowering the threshold globally.
- **Lock-in**: the expression language is Cloudflare-only. Migrating to Traefik/CrowdSec means rewriting rules, so keep the *intent* documented beside the code.

## Tips & Reminders
> [!tip] In ZP's stack
> - **n8n queue mode**: `hooks.` hostname → skip rate limits and SBFM for `POST /webhook/*`, block `/webhook-test/*` and `/rest/*` publicly. The editor runs on a separate hostname behind Access ([[n8n]]).
> - **Coolify**: dashboard, terminal (`6001/6002` realtime) and `:8000` only through Tunnel + Access. Close them on the Hostinger firewall ([[Coolify]]).
> - **Self-hosted [[Supabase]]**: never challenge `/rest/v1`, `/auth/v1`, `/realtime/v1` (mobile clients, websockets). Spend the Free rate limit rule on `POST /auth/v1/otp`. Studio goes behind Access. Supabase Cloud projects sit on Supabase's own edge, so your zone's WAF doesn't protect `*.supabase.co`.
> - **Traefik**: trust `CF-Connecting-IP` only from Cloudflare ranges (`forwardedHeaders.trustedIPs`), or app rate limits key on CF egress IPs.

- Every blocked request has a Ray ID. Search it in Security Events to see the matching rule and phase ([[Cloudflare - Logs, Analytics & Security Events]]).
- New rules: deploy as `managed_challenge` on a narrow host, watch for 24–72 h, then promote to `block` (`log` is Enterprise only).
- Keep a list (`$partner_ips`) for payment gateway/Meta ranges, but still verify HMAC signatures in code.
- Free plan now includes detections like leaked-credential checks on login. Turn them on and route matches to a challenge, not a block.

## Version Notes
| Date | Change |
|---|---|
| 2022–2023 | Firewall Rules → WAF custom rules. Legacy rate limiting → rate limiting rules (Rulesets engine) |
| 2023-10 | HTTP/2 Rapid Reset (CVE-2023-44487), 201M rps peak, mitigated via `ddos_l7` + proxy changes |
| 2025-06-15 | Firewall Rules API and Filters API no longer supported. Use the Rulesets API |
| 2025 | Terraform provider **v5** (generated, ground-up rewrite): attribute syntax (`rules = [ {…} ]`), `tf-migrate` CLI for v4→v5. Early v5 releases had `cloudflare_ruleset` drift bugs (removing a rule recreated later ones), fixed by ~v5.9 |
| 2025-12 | WAF rule rollout for React2Shell (CVE-2025-55182) protected proxied Next.js apps on all plans. The related config change caused the 2025-12-05 outage |
| 2026-02 | Q4 2025 report: record **31.4 Tbps** attack (Aisuru/Kimwolf botnet, 2025-12) |
| 2026 H1 | 935 network-layer attacks >1 Tbps. DNS/CLDAP reflection = 34.3% of L3/4 attacks |

## Critical Issues & Gotchas
> [!danger] Origin IP exposure bypasses everything
> WAF, rate limits and DDoS absorption only apply to traffic that goes through Cloudflare. Origin IPs leak through historical DNS, `mail.`/`ftp.` records, Censys TLS scans (default cert on `:443` for the raw IP), and outbound webhooks/emails from the same VPS. A 31 Tbps-class botnet then hits a Hostinger KVM directly. Lock the origin (Tunnel > per-hostname AOP > IP allowlist), and serve a dummy cert or drop traffic on raw-IP `:443`.

> [!danger] Bot Fight Mode can't be skipped
> Free **Bot Fight Mode** ignores custom `skip` rules, and it's a common cause of silently failing webhooks (Meta, payment gateways, n8n callers on cloud IPs). Disable it on zones that receive webhooks, or move to Pro + Super Bot Fight Mode, which supports `skip` on `http_request_sbfm`.

> [!danger] Global config blast radius
> On 2025-12-05 a WAF body-parsing change (buffer raised for React2Shell detection) crashed the older FL proxy for ~25 min across ~28% of HTTP traffic. Your WAF is Cloudflare's code. Keep a documented grey-cloud + origin-firewall break-glass path.

- **Skip order**: `skip` only affects rules *after* it. A skip placed below a block never helps the blocked request, and a broad skip placed first neuters later blocks.
- **Skipping custom rules ≠ skipping managed rules**: `ruleset: current` leaves managed rules active, so you need `phases: ["http_request_firewall_managed"]` as well. Prefer skipping individual managed rule IDs.
- **Terraform vs dashboard**: an existing entrypoint created in the dashboard makes `terraform apply` fail with a "maximum number of rulesets for phase" error. Run `terraform import` first, then stop editing that phase in the UI.
- **Webhook false positives**: OWASP/managed rules flag JSON payloads with HTML/SQL-like text (CMS content, AI prompts). Exception by host + path + rule ID, never by disabling the ruleset.
- **Geo-blocking** by `ip.src.country` locks out travelling customers and some payment callbacks hosted abroad, and VPNs bypass it anyway. Challenge rather than block.
- **CGNAT/IPv6**: Malaysian mobile carriers put many users behind one IPv4. Per-IP limits must be generous outside auth endpoints. IPv6 attackers rotate within a /64.

## Related
- [[Cloudflare]]
- [[Network Security - Cloudflare WAF & Rate Limiting Rules]] — policy design: which paths to skip, block, challenge, rate-limit
- [[Cloudflare - Zero Trust Tunnel & Access]] — strongest origin lockdown and admin UI protection
- [[Cloudflare - Turnstile & Bot Protection for Forms]] — form-level bot defense layered on top of WAF rules
- [[Cloudflare - Logs, Analytics & Security Events]] — tuning rules with Security Events and Ray IDs
- [[Traefik]] — AOP mTLS, trusted forwarded headers
- [[Docker]] — published ports bypass UFW

## References
- https://developers.cloudflare.com/ruleset-engine/about/phases/
- https://developers.cloudflare.com/waf/custom-rules/
- https://developers.cloudflare.com/ruleset-engine/rules-language/fields/reference/
- https://developers.cloudflare.com/ddos-protection/managed-rulesets/http/override-parameters/
- https://developers.cloudflare.com/ssl/origin-configuration/authenticated-origin-pull/
- https://developers.cloudflare.com/waf/reference/legacy/firewall-rules-upgrade/
- https://registry.terraform.io/providers/cloudflare/cloudflare/latest/docs/guides/version-5-upgrade
- https://blog.cloudflare.com/ddos-threat-report-2025-q4/
- https://blog.cloudflare.com/ddos-threat-report-2026-h1/
- https://www.cloudflare.com/ips/
