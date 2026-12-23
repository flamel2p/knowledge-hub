---
title: Cloudflare - WAF Custom Rules & DDoS Protection
aliases: [WAF custom rules, Cloudflare DDoS, HTTP DDoS Attack Protection, ddos_l7, Rulesets engine, Cloudflare skip rule, Cloudflare Managed Ruleset, Under Attack Mode]
type: deep-dive
domain: devops
tags: [domain/devops, type/deep-dive, topic/cloudflare, topic/waf, topic/ddos, topic/security, topic/edge]
status: draft
created: 2026-12-23
updated: 2026-12-23
version_checked: "Custom rules 5/20/100/1000 per Free/Pro/Business/Ent; Free = Free Managed Ruleset only; 2025-12-05 WAF body-buffer outage; 22.2 Tbps record (2025) — 2026-12"
parent: "[[Cloudflare]]"
related: ["[[Network Security - Cloudflare WAF & Rate Limiting Rules]]", "[[Cloudflare - Turnstile & Bot Protection for Forms]]", "[[Cloudflare - Logs, Analytics & Security Events]]", "[[Cloudflare - Zero Trust Tunnel & Access]]", "[[Traefik]]", "[[OWASP Top 10]]", "[[REST API - Webhooks & Idempotency]]"]
---

# Cloudflare - WAF Custom Rules & DDoS Protection

> [!info] Deep dive of [[Cloudflare]]

> [!abstract] TL;DR
> Every proxied request passes **DDoS mitigation (L3/4, then L7) → WAF custom rules → rate limiting rules → managed rules → bot rules**, all running as phases of the Rulesets engine.
> - DDoS protection is **unmetered and on by default on every plan**. You tune it with overrides. You don't switch it on.
> - Custom rules are your code: **block scanners, skip webhooks, challenge humans only**. Free = 5 rules. Free also gets just the *Free* Managed Ruleset.
> - The WAF only protects traffic that goes through Cloudflare. **Lock the origin**, or attackers skip all of it.

This note covers the platform mechanics: phases, fields, DDoS tuning, plans and IaC. For a rule cookbook (webhook skip, scanner block, OTP rate limit), see [[Network Security - Cloudflare WAF & Rate Limiting Rules]]. Forms and CAPTCHA are covered in [[Cloudflare - Turnstile & Bot Protection for Forms]].

## Concept
| Layer | Product | Phase / ruleset | Who controls it |
|---|---|---|---|
| L3/4 floods (UDP, SYN, amplification) | Network-layer DDoS protection | `ddos_l4` | Cloudflare (autonomous). Overrides mainly for Magic Transit/Spectrum |
| L7 floods (HTTP request storms) | **HTTP DDoS Attack Protection** managed ruleset | `ddos_l7` | Always on. You override sensitivity and action |
| Your logic | **WAF custom rules** | `http_request_firewall_custom` | You |
| Volume per key | **Rate limiting rules** | `http_ratelimit` | You |
| Signatures / CVEs | Cloudflare Managed Ruleset, OWASP Core Ruleset | `http_request_firewall_managed` | Cloudflare rules + your exceptions |
| Automation | Bot Fight Mode (Free), Super Bot Fight Mode (Pro+) | `http_request_sbfm` | Toggles. Only SBFM is skippable |

**Actions** (custom rules):

| Action | Effect | Terminating? | Use on |
|---|---|---|---|
| `block` | 403 (custom response body on Pro+) | Yes | Scanners, bad methods, abusive ASNs |
| `managed_challenge` | Cloudflare chooses invisible check, JS or interactive | Yes (until it passes) | **Browser-only** HTML paths |
| `js_challenge` / `challenge` | Legacy forced challenges | Yes | Avoid. Prefer managed challenge |
| `skip` | Skip the rest of the custom rules, or whole phases/products | No | Verified webhooks, health checks |
| `log` | Record only | No | Enterprise only. On lower plans, test with a narrow scope instead |

## How It Works
```mermaid
flowchart LR
  R[Request at PoP] --> L4[ddos_l4] --> L7[ddos_l7 HTTP DDoS ruleset]
  L7 --> C[Custom rules<br/>first match wins for block/challenge]
  C -->|skip| RL
  C --> RL[Rate limiting rules] --> M[Managed rules<br/>Cloudflare + OWASP]
  M --> B[Super Bot Fight Mode] --> CACHE[Cache / Workers] --> O[Origin: Traefik]
```
- **Order inside a phase**: rules run top to bottom. The first terminating action (`block`, challenge) ends evaluation. `skip` jumps ahead and keeps going.
- **DDoS runs before your rules.** You can't skip DDoS mitigation from a custom rule. Tune it with a DDoS override instead.
- **Rule fields** are evaluated on the request **as received at the edge**, after URL normalization (on by default). Matching on the raw path needs `raw.http.request.uri.path`.
- **Managed rules inspect bodies up to a buffer limit**. That buffer was raised from 128 KB to 1 MB in 2025-12 to match Next.js defaults (the change behind the 2025-12-05 outage). Payloads past the buffer are not fully inspected.
- **Propagation is global within seconds**: a bad rule breaks every PoP at once. That speed is the reason to test first.
- **DDoS engine (`dosd`)**: each server samples packets and requests, builds fingerprints in real time, and pushes mitigation rules locally and globally. There's no human in the loop and no per-attack billing.

## Practical Usage
**Expressions (Rules language)**: write each rule as one expression. Prefer `in {}` sets and lists over long `or` chains.
```txt
# 1. block: junk scanners (no WordPress here)
(http.request.uri.path wildcard r"/wp-*") or (http.request.uri.path contains "/.env")
or (http.request.uri.path contains "/.git/") or ends_with(http.request.uri.path, ".php")

# 2. skip: webhooks from known senders (signature still verified at origin)
http.host eq "hooks.client.my" and http.request.method eq "POST"
and starts_with(http.request.uri.path, "/webhook/")

# 3. managed_challenge: humans only, only from outside MY, never on API hosts
http.host eq "app.client.my" and http.request.uri.path in {"/login" "/signup"}
and ip.src.country ne "MY" and not cf.client.bot

# 4. block: hosting ASNs hitting auth (example ASNs; check Security Events first)
ip.src.asnum in {14061 16509 24940} and starts_with(http.request.uri.path, "/api/auth/")

# 5. block: requests to the origin hostname that are not your real hosts
not http.host in {"client.my" "app.client.my" "api.client.my" "hooks.client.my"}
```
- Useful fields: `ip.src`, `ip.src.country`, `ip.src.asnum`, `http.request.headers["x-foo"][0]`, `http.user_agent`, `cf.client.bot` (verified bots, all plans), `cf.verified_bot_category`, `cf.bot_management.score` (Enterprise Bot Management), `cf.waf.score` (WAF attack score, Business/Enterprise).
- **Lists**: put IPs/CIDRs in an account-level IP list and reference it as `ip.src in $stripe_webhooks`. Edit the list, not the rule. Managed lists (`$cf.open_proxies`, `$cf.botnetcc`) are Enterprise only.
- **Regex** (`matches`) is plan-gated (historically Business+). On Free/Pro, use `wildcard`, `starts_with`, `contains` and sets.

**Managed-rule exception** (skip one false-positive rule for one path, instead of turning the ruleset off). The exception must sit **above** the `execute` rule in the managed phase:
```json
{ "description": "exception: rich-text CMS save trips SQLi rule",
  "expression": "http.request.uri.path eq \"/api/posts\" and http.request.method eq \"PUT\"",
  "action": "skip",
  "action_parameters": { "rules": { "efb7b8c949ac4650a09736fc376e9aee": ["<rule_id>"] } } }
```

**DDoS override** (lower the sensitivity zone-wide when legitimate traffic trips false positives. Below Enterprise the expression can only be `true`, so you can't scope it to one endpoint). Only do this after you've seen it in Security Events:
```json
{ "expression": "true", "action": "execute",
  "action_parameters": { "id": "4d21379b4f9f4bb088e0729962c8b3cf",
    "overrides": { "sensitivity_level": "medium", "action": "managed_challenge" } } }
```
Sensitivity levels: `default` (High) → `medium` → `low` → `eoff` (essentially off). Don't use `eoff` on a whole zone.

**Terraform** (provider v5 uses attribute lists. v4 used `rules {}` blocks, and migrating means rewriting them):
```hcl
resource "cloudflare_ruleset" "waf_custom" {
  zone_id = var.zone_id
  name    = "custom"
  kind    = "zone"
  phase   = "http_request_firewall_custom"
  rules = [
    { description = "skip webhooks", action = "skip", enabled = true,
      expression  = "http.host eq \"hooks.client.my\" and http.request.method eq \"POST\"",
      action_parameters = { ruleset = "current", phases = ["http_ratelimit", "http_request_sbfm"] },
      logging = { enabled = true } },
    { description = "block scanners", action = "block", enabled = true,
      expression  = "(http.request.uri.path wildcard r\"/wp-*\") or (http.request.uri.path contains \"/.env\")" },
  ]
}
```

**Wrong way**:
```txt
❌ (http.request.uri.path contains "/api") → skip all managed rules   # disables SQLi/RCE protection for the whole API
❌ Security Level "I'm Under Attack" on the zone during an incident  # Flutter app + Meta webhooks break instantly
❌ block ip.src.country ne "MY"                                      # Stripe/Meta/Shopee callbacks come from US/SG IPs
```

## Patterns & Anti-patterns
| Pattern | When | Anti-pattern to avoid |
|---|---|---|
| Split hostnames: `app.` (humans), `api.` (apps), `hooks.` (machines) | Any product with mobile apps or webhooks | One hostname, where every challenge needs path carve-outs |
| Narrow `skip` (host + method + path, ideally a source IP list), skipping **only** rate limiting/SBFM | Webhooks with signature verification | Skipping managed rules, or skipping by path prefix alone |
| Block cheap junk first (scanner paths, unused methods, unknown hosts) | Every zone, rules 1–2 | Spending all 5 Free rules on challenges |
| Exceptions per managed rule ID + path | False positives on JSON/rich text | Disabling the Cloudflare Managed Ruleset |
| Admin tools behind Access, not WAF rules | Coolify, n8n editor, DB UIs | IP allowlists in custom rules for staff on mobile IPs |
| Rules in Terraform/API, reviewed in git | More than 1 client zone | Click-ops drift with no history ([[Cloudflare - Logs, Analytics & Security Events]] for tuning evidence) |
| Lower DDoS sensitivity per ruleset/rule after confirmed FPs | Bursty legit traffic (flash sales, push-notification spikes) | Setting the HTTP DDoS ruleset to `eoff` |

## Performance & Trade-offs
| Plan | Custom rules | Rate limiting rules | Managed rules | Notable extras |
|---|---|---|---|---|
| Free | 5 | 1 | **Free Managed Ruleset** only (high-impact CVEs) | Unmetered DDoS, Bot Fight Mode (not skippable) |
| Pro | 20 | 2 (historical figure) | Cloudflare Managed + OWASP Core | Super Bot Fight Mode, custom block pages |
| Business | 100 | 5 (historical figure) | Same + more fields | Regex, WAF attack score (limited), longer rate-limit periods |
| Enterprise | 1,000 | 100+ / Advanced Rate Limiting add-on | Full + Leaked credentials, Bot Management | `log` action, Adaptive DDoS, managed IP lists |

- **Latency**: rule evaluation adds no meaningful latency (it runs in-proxy). Challenges add a page round trip for humans, and machines fail outright.
- **OWASP Core Ruleset** is anomaly scoring (paranoia level PL1–PL4 + threshold). A higher PL catches more and produces many more false positives on JSON APIs. Start at PL1 with the threshold at Medium.
- **Cost model**: DDoS is never billed per attack on any plan. The real cost is false positives (lost signups, failed webhooks) and the engineering time to tune them.
- **Edge vs origin**: edge rules key on network attributes only. Per-user/tenant/phone limits belong at the app ([[Redis - Rate Limiting & Distributed Locks]]).

## Tips & Reminders
> [!tip] In ZP's stack
> - **Flow**: client domain (orange cloud) → Cloudflare → [[Traefik]] on [[Coolify]] (Hostinger KVM). The VPS firewall allows 80/443 **only from Cloudflare IP ranges**, or the service sits behind a Tunnel with no inbound ports at all.
> - **[[Next.js]] app**: rule 1 blocks `/wp-*`, `/.env`, `/.git` and `*.php`, and rule 5 blocks unknown hosts. Rule 3 adds a managed challenge on `/login` and `/signup` HTML pages only. Server Actions and `/api/*` get blocks and rate limits, never challenges.
> - **[[n8n]] webhooks** (`hooks.` host): skip rate limiting + SBFM for `POST /webhook/*`, and keep the managed rules. Verify the Stripe/WhatsApp/Shopee HMAC signature in the workflow or a Worker ([[REST API - Webhooks & Idempotency]]).
> - **[[Supabase]]** self-hosted Kong/Studio: Studio goes behind Access ([[Cloudflare - Zero Trust Tunnel & Access]]). The public REST/Auth endpoints get rate limits, plus app-side RLS and auth limits.
> - **Bot Fight Mode off** on zones that receive webhooks, because it can't be skipped. Use SBFM (Pro) or custom rules instead.

- Turn on **Authenticated Origin Pulls** (mTLS from Cloudflare to Traefik) as a second origin lock on top of the IP allowlist.
- Pass `CF-Connecting-IP` through and set Traefik `forwardedHeaders.trustedIPs` to Cloudflare ranges, so origin logs and limits see real clients.
- New rule workflow: scope it narrowly → watch Security Events for 24–72 h → widen it. Every block response includes a Ray ID, so ask users for it.
- Keep a pre-written "incident" rule disabled (`enabled = false`): a challenge on `app.` from non-MY countries, which you can flip on in seconds.

## Version Notes
| Date | Change |
|---|---|
| 2022–2023 | Firewall Rules → **WAF custom rules** (Rulesets engine). Legacy rate limiting → rate limiting rules |
| 2024 | Free Managed Ruleset extended to all Free zones. Terraform `cloudflare_ruleset` becomes the standard |
| 2025 | Terraform provider v5 (`rules` as attribute list, breaking). New unified Security dashboard ("security rules"). `cf.threat_score` deprecated in favour of bot/attack scores |
| 2025-12 | WAF body buffer raised 128 KB → 1 MB. Virtual patch rules for React2Shell (CVE-2025-55182) |
| 2025 records | 7.3 Tbps (May) → 11.5 Tbps (Sep) → **22.2 Tbps / 10.6 Bpps** (late Sep), all mitigated autonomously |

> [!warning] Unverified — check before relying on this
> Rate limiting counts for Pro/Business (2/5) come from a 2022 Cloudflare blog post. Regex plan-gating, DDoS override limits on non-Enterprise plans, the `log` action availability, and whether 22.2 Tbps is still the record (Cloudflare's Q3 2025 report may cite a larger ~29.7 Tbps attack) were not re-verified. Check https://developers.cloudflare.com/waf/ and the latest DDoS threat report.

## Critical Issues & Gotchas
> [!danger] Origin IP exposure bypasses the whole WAF
> Old A records, `mail.`/`direct.` hostnames, Censys/Shodan certificate scans and outbound calls from the VPS all reveal the origin IP. Lock the origin to Cloudflare IPs or a Tunnel. **Docker-published ports bypass UFW** (they go through iptables `DOCKER` chains), so enforce the rule in the Hostinger panel firewall or `DOCKER-USER`, not only in `ufw` ([[Nginx - Security Hardening]]).

> [!danger] Blocking your own payment and messaging webhooks
> Stripe, Meta (WhatsApp Cloud API), Shopee and Xendit callbacks arrive from US/SG cloud IPs with non-browser user agents. Geo-blocks, ASN blocks, Bot Fight Mode and challenges silently drop them, and providers retry, then disable the endpoint. Skip narrowly and verify signatures at the origin ([[n8n - WhatsApp Cloud API Workflows & Template Messaging]]).

> [!danger] Challenges on API/mobile clients break them
> A Flutter app or server client receives a 403 HTML challenge page instead of JSON, and the result is parse errors and retry storms. Never use `managed_challenge` or Under Attack Mode on `api.` or `hooks.` hosts. Use block plus rate limits there.

> [!danger] Cloudflare's own WAF/bot config can take you down
> - **2025-11-18 (~6 h)**: an oversized Bot Management feature file (duplicate rows from a ClickHouse permissions change) crashed the core proxy worldwide.
> - **2025-12-05 (25 min, ~28% of HTTP traffic)**: while raising the WAF body buffer for React2Shell, a second change disabling an internal WAF test tool propagated globally in seconds. It hit a latent bug in the FL1 proxy for zones using the Managed Ruleset.
> - Mitigation: a break-glass path (pre-tested DNS-only records + origin firewall that can open temporarily, or Tailscale for admin), uptime checks from outside Cloudflare, and a client comms template.

- **Rule order footgun**: a broad `skip` at position 1 silently neutralises every block below it.
- **Under Attack Mode** also breaks `curl` health checks, Coolify webhooks and uptime monitors.
- **IPv6**: per-IP rules and limits can be evaded by rotating within a /64. Key rate limits on headers/paths too.
- **[[OWASP Top 10]]**: the managed rules mitigate injection classes, but do nothing for broken access control or business-logic flaws.

## Related
- [[Cloudflare]]
- [[Network Security - Cloudflare WAF & Rate Limiting Rules]] — rule cookbook: webhook skip, scanner block, OTP rate limit
- [[Cloudflare - Turnstile & Bot Protection for Forms]] — challenges inside forms instead of zone-wide
- [[Cloudflare - Logs, Analytics & Security Events]] — tuning rules from Security Events and Ray IDs
- [[Cloudflare - Zero Trust Tunnel & Access]] — origin without inbound ports, admin apps behind SSO
- [[Traefik - Plugins, Geo-Blocking & Bot Filtering]] — origin-side filtering behind the edge
- [[Redis - Rate Limiting & Distributed Locks]] — per-user/tenant limits at the app
- [[Network Security - Common Web Attacks]] — what managed rules are trying to catch

## References
- WAF overview & plan availability: https://developers.cloudflare.com/waf/
- Custom rules: https://developers.cloudflare.com/waf/custom-rules/
- Rate limiting rules: https://developers.cloudflare.com/waf/rate-limiting-rules/
- Managed rules & exceptions: https://developers.cloudflare.com/waf/managed-rules/
- HTTP DDoS Attack Protection: https://developers.cloudflare.com/ddos-protection/managed-rulesets/http/
- Rules language fields: https://developers.cloudflare.com/ruleset-engine/rules-language/fields/
- 7.3 Tbps attack writeup: https://blog.cloudflare.com/defending-the-internet-how-cloudflare-blocked-a-monumental-7-3-tbps-ddos/
- 2025-11-18 outage: https://blog.cloudflare.com/18-november-2025-outage/
- 2025-12-05 outage: https://blog.cloudflare.com/5-december-2025-outage/
- Rate limiting plan counts (2022): https://blog.cloudflare.com/unmetered-ratelimiting/
- Cloudflare IP ranges: https://www.cloudflare.com/ips/
