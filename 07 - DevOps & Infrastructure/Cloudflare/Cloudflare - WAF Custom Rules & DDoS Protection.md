---
title: Cloudflare - WAF Custom Rules & DDoS Protection
aliases: [Cloudflare WAF custom rules, Cloudflare DDoS protection, HTTP DDoS managed ruleset, Under Attack mode, Authenticated Origin Pulls, cloudflare_ruleset, Rules language, Error 1020]
type: deep-dive
domain: devops
tags: [domain/devops, type/deep-dive, topic/cloudflare, topic/waf, topic/ddos, topic/security, lang/hcl]
status: draft
created: 2026-12-25
updated: 2026-12-25
version_checked: "Free/Pro plan limits (custom rules 5/20/100/1000, Free = 1 rate limiting rule) + DDoS reports — 2026-12"
parent: "[[Cloudflare]]"
related: ["[[Network Security - Cloudflare WAF & Rate Limiting Rules]]", "[[Cloudflare - Turnstile & Bot Protection for Forms]]", "[[Cloudflare - Logs, Analytics & Security Events]]", "[[Cloudflare - Zero Trust Tunnel & Access]]", "[[Traefik - Middlewares, TLS & Routing]]", "[[Traefik - Plugins, Geo-Blocking & Bot Filtering]]", "[[n8n - Security, Credentials & Self-Hosting Hardening]]", "[[Coolify - Operations, Backups & Hardening]]", "[[OWASP Top 10]]"]
---

# Cloudflare - WAF Custom Rules & DDoS Protection

> [!info] Deep dive of [[Cloudflare]]

> [!abstract] TL;DR
> Every proxied request passes through ordered **ruleset phases**: L7 DDoS → custom rules → rate limiting → managed rules → bot features → cache → origin. You write expressions in the Rules language and pick an action. **`skip` is the most dangerous action**, because it can quietly switch off everything after it.
> - **DDoS mitigation is automatic and unmetered on every plan**. You only tune sensitivity, or set overrides when false positives appear.
> - **The WAF only covers traffic that goes through Cloudflare.** Lock the origin (Tunnel, Cloudflare-only firewall, Authenticated Origin Pulls), or a leaked IP bypasses all of it.
>
> Policy-level basics (per-hostname strategy, the Free rate-limit rule) live in [[Network Security - Cloudflare WAF & Rate Limiting Rules]]. This note covers the engine, DDoS and origin side.

## Concept
| Layer | Phase / product | Plans | Notes |
|---|---|---|---|
| L3/4 DDoS | Network-layer DDoS managed ruleset | All, unmetered | Automatic. You can't tune it on Free |
| L7 DDoS | `ddos_l7`: HTTP DDoS Attack Protection managed ruleset | All | Runs **before** custom rules. Ruleset-wide sensitivity/action override on all plans |
| Custom rules | `http_request_firewall_custom` | 5 / 20 / 100 / 1,000 rules (Free/Pro/Biz/Ent) | Expression → action. Regex (`matches`) needs Business+ |
| Rate limiting | `http_ratelimit` | Free: 1 rule. More on paid plans | Free: 10 s period and timeout, IP-based counting only |
| Managed rules | `http_request_firewall_managed` | Free Managed Ruleset (subset) on Free. Full Cloudflare + OWASP Core on Pro+ | CVE virtual patches ship here |
| Bots | Bot Fight Mode (Free), Super Bot Fight Mode (`http_request_sbfm`, Pro+) | Varies | Free BFM **can't be skipped** by WAF rules |

**Actions**:

| Action | Terminates? | Machine clients OK? | Use |
|---|---|---|---|
| `block` | Yes (403 / Error 1020, or a custom response on Pro+) | Yes | Scanners, bad methods, known bad sources |
| `managed_challenge` | Until solved | **No** | Human-only HTML surfaces. Prefer it over JS/interactive |
| `js_challenge` | Until solved | No | Legacy. Managed is usually better |
| `challenge` (interactive) | Until solved | No | Last resort, high UX cost |
| `skip` | No (jumps ahead) | Yes | Trusted senders: webhooks, uptime checks, office IPs |
| `log` | No | Yes | Dry-run a rule (Enterprise only. On lower plans, test with a narrow expression first) |

## How It Works
```mermaid
flowchart LR
  R["request at PoP"] --> D["ddos_l7: HTTP DDoS rules"]
  D --> C["custom rules: first terminating match wins"]
  C -->|"skip phases"| M
  C --> RL["rate limiting rules"]
  RL --> M["managed rules: Cloudflare + OWASP"]
  M --> B["bot features: BFM / SBFM"]
  B --> CA["cache"] --> O["origin: Traefik / Tunnel"]
```
- **Within a phase**, rules run top to bottom. The first terminating action (`block` or a challenge) stops evaluation. `skip` and `log` let evaluation continue.
- **`skip` targets**: `ruleset: "current"` (the rest of the custom rules), `phases: [...]` (whole later phases), `products: [...]` (legacy products such as `uaBlock`, `zoneLockdown`, `securityLevel`, `bic`, `hot`).
- **Challenge clearance** sets a `cf_clearance` cookie (lifetime set by Challenge Passage, 30 min by default). A later match on the same clearance level passes without a new challenge.
- **L7 DDoS** fingerprints request floods per PoP in seconds, then mitigates with a block or challenge. Sensitivity sets how far traffic must deviate from baseline before a rule fires.
- **Rules propagate globally in seconds**. A bad rule breaks production just as fast (see the 2025-12-05 outage below).

## Practical Usage
**Rules language** (`ip.src.*` fields replaced the legacy `ip.geoip.*` fields; lists use `$name`):
```text
# 1. Block admin paths except office/VPN IPs (account IP list "office_ips")
(starts_with(http.request.uri.path, "/admin") or http.host eq "n8n.client.my") and not ip.src in $office_ips

# 2. Managed challenge for high-abuse countries on auth only (never site-wide)
ip.src.country in {"RU" "KP" "IR"} and http.request.uri.path in {"/login" "/signup" "/api/auth/otp"}

# 3. Block hosting ASNs from posting to forms (DigitalOcean, OVH; tune with Security Events data)
ip.src.asnum in {14061 16276} and http.request.method eq "POST" and starts_with(http.request.uri.path, "/contact")

# 4. Let known good bots through challenge rules (Free/Pro field; Bot Management uses cf.bot_management.verified_bot)
cf.client.bot and http.request.method in {"GET" "HEAD"}

# 5. Path + method: WordPress probes on a Next.js site
http.request.uri.path in {"/wp-login.php" "/xmlrpc.php"} or (http.request.method eq "POST" and ends_with(http.request.uri.path, ".php"))
```
**Rules as code**: Terraform provider v5 (`rules` is a list attribute in v5. v4 used `rules {}` blocks):
```hcl
resource "cloudflare_ruleset" "custom" {
  zone_id = var.zone_id
  name    = "zone custom rules"
  kind    = "zone"
  phase   = "http_request_firewall_custom"
  rules = [
    {
      description = "skip: n8n production webhooks (signature verified in workflow)"
      expression  = "starts_with(http.request.uri.path, \"/webhook/\") and http.request.method eq \"POST\""
      action      = "skip"
      action_parameters = { ruleset = "current", phases = ["http_ratelimit", "http_request_sbfm"] }
      logging     = { enabled = true }   # keep skipped requests visible in Security Events
    },
    {
      description = "block: scanner paths"
      expression  = "http.request.uri.path contains \"/.env\" or http.request.uri.path contains \"/.git/\" or http.request.uri.path in {\"/wp-login.php\" \"/xmlrpc.php\"}"
      action      = "block"
    },
  ]
}
```
**HTTP DDoS override**: lower sensitivity for a noisy but legitimate API. Do this only after confirming false positives:
```bash
curl -sS -X PUT "https://api.cloudflare.com/client/v4/zones/$ZONE_ID/rulesets/phases/ddos_l7/entrypoint" \
  -H "Authorization: Bearer $CF_API_TOKEN" -H "Content-Type: application/json" --data '{
  "rules": [{ "description": "api: medium sensitivity",
    "expression": "http.host eq \"api.client.my\"", "action": "execute",
    "action_parameters": { "id": "4d21379b4f9f4bb088e0729962c8b3cf",
      "overrides": { "sensitivity_level": "medium" } } }] }'
```
**Origin lockdown with Authenticated Origin Pulls (mTLS) on [[Traefik]]**:
```yaml
# dynamic/tls.yml: only Cloudflare's client cert can complete the TLS handshake
tls:
  options:
    cf-aop:
      minVersion: VersionTLS12
      clientAuth:
        caFiles: [/certs/authenticated_origin_pull_ca.pem]
        clientAuthType: RequireAndVerifyClientCert
# router label: traefik.http.routers.app.tls.options=cf-aop@file
```
**Wrong way**:
```text
❌ skip with phases=[http_request_firewall_managed] on /api/*   → SQLi/RCE signatures off for your whole API
❌ Under Attack mode zone-wide during an incident               → Flutter app, Stripe and Meta webhooks all get HTML challenges
❌ UFW allowing only Cloudflare IPs, while Docker publishes 0.0.0.0:3000 → Docker's iptables rules bypass UFW
❌ Zone-level AOP with Cloudflare's shared cert                 → any Cloudflare customer can proxy to your origin. Use a per-zone or per-hostname cert
```

## Patterns & Anti-patterns
| Pattern | When | Anti-pattern to avoid |
|---|---|---|
| Order: narrow `skip` → `block` → challenge | Every zone | Broad skip at the top that swallows the blocks below it |
| Skip by path + method + (ASN/IP list) | Webhook senders with published ranges | Skipping by `User-Agent` (trivially spoofed) |
| Separate `hooks.` / `api.` hostnames | Machine traffic | Carving challenge exceptions into a single hostname |
| Tunnel-only origin, no public 80/443 | VPS behind Coolify | Relying only on obscurity of the origin IP |
| Location/host-scoped Under Attack via Configuration Rules | Active L7 attack on one surface | Zone-wide Under Attack mode |
| Rulesets in Terraform/JSON, applied per client zone | More than 2 zones | Click-ops drift, no review of rule order |
| Managed-rule exceptions for specific rule IDs + paths | False positives on rich-text/JSON APIs | Disabling the whole managed ruleset |

## Performance & Trade-offs
- **Latency**: rule evaluation adds negligible time at the edge. Challenges cost a round trip plus JS, and that only happens on challenged requests.
- **Free plan ceilings**: 5 custom rules forces you to combine conditions with `or`. One 10 s rate limiting rule means longer-window limits must live in the app ([[Redis - Rate Limiting & Distributed Locks]]).
- **Pro (~USD 20–25/zone/month)**: 20 custom rules, full managed rulesets, Super Bot Fight Mode, custom block responses. Worth it for revenue sites and anything exposed to CVE waves.
- **DDoS sensitivity**: High (the default) catches more attacks but can flag flash-sale spikes or webhook bursts. Medium or Low trades that for fewer false positives. "Essentially Off" leaves only the most blatant attacks mitigated.
- **Origin lockdown options**: Tunnel (no inbound ports, simplest) > firewall to Cloudflare IPs (needs list refresh, Docker caveat) > AOP (mTLS, strongest with a custom cert, more TLS ops).

## Tips & Reminders
> [!tip] In ZP's stack (Next.js / Supabase / n8n behind Cloudflare → Traefik → Coolify)
> - **n8n**: put `skip` on `POST /webhook/*` (never `/webhook-test/*` in production), and verify HMAC/signatures in the workflow. The editor hostname goes behind Access, not WAF rules ([[Cloudflare - Zero Trust Tunnel & Access]], [[n8n - Security, Credentials & Self-Hosting Hardening]]).
> - **Next.js**: Server Actions POST to page URLs with a `Next-Action` header. A "block POST outside /api" rule breaks them. Exempt them with `any(http.request.headers.names[*] eq "next-action")`.
> - **Scanner noise**: block `/wp-*`, `/xmlrpc.php`, `/.env`, `/.git/` and `*.php` on every non-WordPress client zone. That typically removes most 404 noise from Traefik logs.
> - **Supabase**: hosted Supabase isn't behind your zone. Protect its endpoints with Supabase Auth captcha and rate limits, not Cloudflare rules ([[Cloudflare - Turnstile & Bot Protection for Forms]]).

- **Triage an Error 1020 or a "my webhook stopped" report**: get the `cf-ray` from the response → Security → Analytics/Events → filter by Ray ID → read the rule ID, action and service → fix the expression or add a narrow skip ([[Cloudflare - Logs, Analytics & Security Events]]).
- Enable `logging` on skip rules, or skipped traffic is invisible in Security Events.
- Refresh the Cloudflare IP list (`https://www.cloudflare.com/ips-v4`, `ips-v6`) through automation. Don't paste it once and forget it.
- Set Traefik `forwardedHeaders.trustedIPs` to the Cloudflare ranges and read `CF-Connecting-IP`, so app logs and limits see real clients.
- Map rules to [[OWASP Top 10]] risks: managed rules cover injection signatures, but access control (A01) stays in app code and RLS.

## Version Notes
| Date | Change |
|---|---|
| 2022–23 | Firewall Rules and legacy rate limiting migrated to WAF custom rules / rate limiting rules on the Rulesets engine |
| 2023–24 | HTTP DDoS managed ruleset overrides exposed in dashboard + API for all plans. Free Managed Ruleset for all zones |
| 2024–25 | `ip.src.country` / `ip.src.asnum` fields replace `ip.geoip.*`. `cf.threat_score` deprecated, so don't build rules on it |
| 2025 | Terraform provider v5 (`cloudflare_ruleset` rules become list attributes). Migration from v4 is breaking |
| 2025-Q4 | Record 31.4 Tbps / 200 M rps attack (Aisuru-Kimwolf botnet) auto-mitigated |
| 2026-Q1/Q2 | 805 network-layer attacks >1 Tbps in Q2 2026 (130 in Q1). DNS floods 40% of L3/4 attacks |

> [!warning] Unverified — check before relying on this
> Rate limiting rule counts above Free, the number of DDoS override rules per plan, `log` action availability, the exact `cf.threat_score` deprecation date, and the 2026 Q1/Q2 >1 Tbps attack counts weren't confirmed against current docs. Check https://developers.cloudflare.com/waf/ and https://developers.cloudflare.com/ddos-protection/.

## Critical Issues & Gotchas
> [!danger] Origin IP leak = WAF and DDoS bypass
> Historical DNS (SecurityTrails), `mail.`/`direct.` records, Censys/Shodan certificate scans and outbound webhook calls all reveal VPS IPs. Once attackers know the IP, they hit Traefik directly and none of your rules apply. Use Tunnel or Cloudflare-only ingress. On Coolify hosts, remember that **Docker-published ports bypass UFW**: filter in the `DOCKER-USER` chain or don't publish ports ([[Coolify - Operations, Backups & Hardening]]).

> [!danger] Your WAF rule can become an outage, and so can Cloudflare's
> - **2025-12-05 (~25 min)**: a Cloudflare WAF change rolled out to mitigate the React Server Components RCE took down a large share of proxied sites.
> - Locally, the same applies: a mistyped `block` or a broad `skip` goes global in seconds. Review rule diffs in git, deploy small changes, and have a rollback path ready (`terraform apply` of the previous commit).

> [!danger] Under Attack mode and challenges break machine clients
> Mobile apps, payment callbacks, WhatsApp/Meta and n8n webhooks can't solve JS or managed challenges. They receive HTML (a JSON parse error, then silent retries). Scope Under Attack mode to human hostnames or paths.

- **Free Bot Fight Mode can't be bypassed** with skip rules. If it breaks API clients, turn it off or move to Pro and Super Bot Fight Mode (which is skippable).
- **Rule limits push you to merge conditions** into long `or` chains. One misplaced `not` or missing parenthesis changes the meaning silently, so test with `curl -I` from inside and outside the expected sources.
- **Country/ASN blocks** hit travelling customers, VPN users and some payment gateways' callback infrastructure. Prefer challenges on auth paths.
- **CGNAT on Malaysian mobile carriers**: aggressive per-IP limits or L7 DDoS sensitivity can throttle many real users behind one IP.

## Related
- [[Cloudflare]]
- [[Network Security - Cloudflare WAF & Rate Limiting Rules]] — hostname strategy, Free rate-limit rule, app-level limits
- [[Cloudflare - Turnstile & Bot Protection for Forms]] — form-level bot defense
- [[Cloudflare - Logs, Analytics & Security Events]] — Ray ID triage, Logpush
- [[Cloudflare - Zero Trust Tunnel & Access]] — Tunnel-only origins, Access for admin tools
- [[Traefik - Middlewares, TLS & Routing]] — mTLS options, trusted IPs
- [[Traefik - Plugins, Geo-Blocking & Bot Filtering]] — origin-side fallback filtering
- [[OWASP Top 10]] — what the WAF can and can't cover

## References
- https://developers.cloudflare.com/waf/custom-rules/
- https://developers.cloudflare.com/waf/rate-limiting-rules/
- https://developers.cloudflare.com/ddos-protection/managed-rulesets/http/http-overrides/
- https://developers.cloudflare.com/ssl/origin-configuration/authenticated-origin-pull/
- https://developers.cloudflare.com/terraform/additional-configurations/ddos-managed-rulesets/
- https://blog.cloudflare.com/ddos-threat-report-2025-q4/
- https://blog.cloudflare.com/tag/ddos-reports/
