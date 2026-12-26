---
title: Traefik - Load Balancing, Sticky Sessions & Canary Releases
aliases: [Traefik load balancing, Traefik sticky sessions, Traefik canary, weighted round robin, Traefik mirroring, Traefik failover, blue-green with Traefik]
type: deep-dive
domain: devops
tags: [domain/devops, type/deep-dive, topic/traefik, topic/load-balancing, topic/canary]
status: draft
created: 2026-12-26
updated: 2026-12-26
version_checked: "v3.7.x GA (v3.8 docs live) · strategies wrr (default), p2c since 3.4, hrw + leasttime GA in 3.6 — 2026-12"
parent: "[[Traefik]]"
related: ["[[Traefik - Middlewares, TLS & Routing]]", "[[Traefik - Observability & Troubleshooting]]", "[[Docker - Healthchecks, Restart Policies & Zero-Downtime Deploys]]", "[[Coolify]]", "[[CI-CD - Deploy Pipelines for Coolify & Flutter Releases]]", "[[System Design - Reliability Patterns]]"]
---

# Traefik - Load Balancing, Sticky Sessions & Canary Releases

> [!info] Deep dive of [[Traefik]]

> [!abstract] TL;DR
> Traefik has four HTTP service types: **loadBalancer** (servers + strategy + sticky + healthCheck), **weighted** (split traffic between services, used for canary and blue-green), **mirroring** (shadow a % of traffic) and **failover** (main → fallback on health).
> - Docker labels only define `loadBalancer` services. Weighted, mirroring and failover live in the **file provider** and reference `name@docker` services.
> - Canary = two Docker services + one file-provider weighted service, with `healthCheck` on children and `healthCheck: {}` on the parent so unhealthy canaries drop out automatically.

## Concept
| Service type | What it does | Defined via | Typical use |
|---|---|---|---|
| `loadBalancer` | Spreads requests across servers (containers) | Docker labels, file, CRD | Scaling one app to N replicas |
| `weighted` | Splits requests across *services* by weight | File, CRD (`TraefikService`) | Canary 95/5, blue-green 100/0 → 0/100 |
| `mirroring` | Sends a copy of N% of requests to mirror services, discards their responses | File, CRD | Shadow-testing a rewrite against real traffic |
| `failover` | Routes to `fallback` only when `service` is unhealthy | File, CRD | DR site, maintenance page, cold standby |

**Load-balancing strategies** (`loadBalancer.strategy`):

| Strategy | Since | Behaviour | Pick it when |
|---|---|---|---|
| `wrr` (default) | v1 | Weighted round robin (EDF scheduling), per-server `weight` | Homogeneous replicas, the default for almost everything |
| `p2c` | 3.4 | Power of two choices: picks 2 random servers, sends to the one with fewer in-flight requests | Uneven request cost (LLM calls, reports, uploads) |
| `hrw` | 3.6 GA | Highest random weight (rendezvous hashing) on client IP, giving implicit stickiness without cookies | Cache locality per client; non-browser clients |
| `leasttime` | 3.6 GA | Prefers the server with the lowest response time + in-flight count | Mixed-hardware backends, multi-region pools |

**Stickiness**: `sticky.cookie` sets a cookie (default name is a hash of the service) that pins a browser to one server. If that server leaves the pool, Traefik re-picks and rewrites the cookie. Stickiness is a crutch for in-memory session state. Prefer external session stores ([[Redis]]) so any replica can serve any request.

## How It Works
```mermaid
flowchart LR
  C["client"] --> R["router: Host(app.example.com)"]
  R --> W["weighted service app-canary@file<br/>sticky cookie + healthCheck {}"]
  W -->|"weight 95"| S["app-stable@docker<br/>loadBalancer: 3 replicas"]
  W -->|"weight 5"| N["app-next@docker<br/>loadBalancer: 1 replica"]
  S --> HC1["healthCheck /healthz"]
  N --> HC2["healthCheck /healthz"]
```
1. **Discovery**: the Docker provider groups every running container with the same `traefik.http.services.<name>` into one `loadBalancer`. `docker compose up --scale app=3` gives 3 servers with no extra config.
2. **Health**: Traefik's active `healthCheck` probes each server and removes failing ones from rotation. Separately, the Docker provider ignores containers whose Docker `HEALTHCHECK` status isn't `healthy`, which is what makes rolling deploys safe ([[Docker - Healthchecks, Restart Policies & Zero-Downtime Deploys]]).
3. **Weighted parent**: picks a child service by weight. With `healthCheck: {}` on the parent, a child with zero healthy servers is skipped instead of returning 503 for its 5% share.
4. **Stickiness, two levels**: a cookie on the weighted service pins the user to *stable or canary*. A cookie on the child pins them to *one replica*. Without the parent cookie, a user flips between versions on every request.

## Practical Usage
**Scale one service** (Docker labels; Coolify generates similar ones):
```yaml
services:
  app:
    image: ghcr.io/zp/app:1.42.0
    deploy: { replicas: 3 }
    healthcheck:
      test: ["CMD", "wget", "-qO-", "http://localhost:3000/healthz"]
      interval: 10s
      timeout: 3s
      retries: 3
      start_period: 20s
    labels:
      - traefik.enable=true
      - traefik.http.routers.app.rule=Host(`app.example.com`)
      - traefik.http.routers.app.entrypoints=websecure
      - traefik.http.routers.app.tls.certresolver=le
      - traefik.http.services.app.loadbalancer.server.port=3000
      - traefik.http.services.app.loadbalancer.strategy=p2c
      - traefik.http.services.app.loadbalancer.healthcheck.path=/healthz
      - traefik.http.services.app.loadbalancer.healthcheck.interval=10s
      - traefik.http.services.app.loadbalancer.healthcheck.timeout=3s
      - traefik.http.services.app.loadbalancer.sticky.cookie=true
      - traefik.http.services.app.loadbalancer.sticky.cookie.name=app_lb
      - traefik.http.services.app.loadbalancer.sticky.cookie.secure=true
      - traefik.http.services.app.loadbalancer.sticky.cookie.httponly=true
      - traefik.http.services.app.loadbalancer.sticky.cookie.samesite=lax
```

**Canary**: two Docker services (no routers on them) plus a file-provider weighted service and router:
```yaml
# docker-compose labels on each version — services only, no public routers
# (Traefik auto-creates a router from providers.docker.defaultRule for every enabled container:
#  give each one an explicit internal rule, e.g. Host(`next.internal.example.com`), or a defaultRule that never matches)
#   app-stable: traefik.http.services.app-stable.loadbalancer.server.port=3000
#   app-next:   traefik.http.services.app-next.loadbalancer.server.port=3000
# + healthcheck labels on both, as above

# /data/coolify/proxy/dynamic/app-canary.yaml  (or any watched file-provider dir)
http:
  routers:
    app:
      rule: Host(`app.example.com`)
      entryPoints: [websecure]
      tls: { certResolver: le }
      service: app-canary
    app-canary-optin:                       # internal testers force the new version
      rule: Host(`app.example.com`) && HeaderRegexp(`Cookie`, `(^|;\s*)canary=1(;|$)`)
      priority: 1000
      entryPoints: [websecure]
      tls: { certResolver: le }
      service: app-next@docker
  services:
    app-canary:
      weighted:
        healthCheck: {}                     # propagate child health; skip dead children
        sticky:
          cookie: { name: app_ver, secure: true, httpOnly: true, sameSite: lax, maxAge: 86400 }
        services:
          - name: app-stable@docker
            weight: 95
          - name: app-next@docker
            weight: 5
```
Rollout: edit the weights 95/5 → 75/25 → 50/50 → 0/100. The file provider hot-reloads, with no restart. Watch the canary's error rate and p95 per service in metrics ([[Traefik - Observability & Troubleshooting]]) between steps.

**Mirroring** (shadow 10% of traffic to a rewrite; responses are discarded):
```yaml
http:
  services:
    api-shadow:
      mirroring:
        service: api-v1@docker
        maxBodySize: 1048576                # don't buffer large uploads for mirrors
        mirrors:
          - name: api-v2@docker
            percent: 10
```

**Failover** to a maintenance page or a second server:
```yaml
http:
  services:
    app-ha:
      failover:
        healthCheck: {}
        service: app@docker
        fallback: maintenance@file
    maintenance:
      loadBalancer:
        servers: [{ url: "http://10.0.0.20:8080" }]
```

**Wrong way**:
```yaml
labels:
  - traefik.http.services.app.weighted.services...   # ❌ weighted isn't a Docker-label service type; silently ignored
  - traefik.http.routers.app-next.rule=Host(`app.example.com`)   # ❌ 2 routers, same rule: Traefik picks by priority/length, so no split
```

## Patterns & Anti-patterns
| Pattern | When | Anti-pattern to avoid |
|---|---|---|
| Stateless replicas + `wrr`/`p2c`, sessions in Redis/JWT | Default | Sticky cookies hiding in-memory session state |
| Weighted service with parent + child sticky cookies | Canary of user-facing web apps | No parent cookie, so users bounce between versions mid-session |
| Header/cookie opt-in router at high priority | QA before any public weight | Testing the canary only through a random 5% roll |
| Mirroring for read-only endpoints | Rewrites, new DB layer, perf tests | Mirroring `POST /orders`: the shadow writes duplicate orders and sends emails |
| `healthCheck: {}` on weighted/failover parents | Always | Parent without it returns 503 for a dead child's share |
| Expand-contract DB migrations before canary | Schema changes | Canary that needs a schema stable can't read ([[Supabase - Migrations, Branching & Local Development]]) |
| Weights in Git, applied by CI ([[CI-CD - Deploy Pipelines for Coolify & Flutter Releases]]) | Repeatable rollouts | Hand-edited YAML on the server nobody can audit |

## Performance & Trade-offs
- **Health check cost**: each server is probed every `interval`. 20 services × 3 replicas at 10s is 6 req/s, which is trivial. Keep `/healthz` cheap (no DB query) and use a separate `/readyz` for dependencies.
- **Detection lag**: worst case ≈ `interval + timeout`. 10s/3s means up to 13s of errors to a dead server. Pair it with the `retry` middleware (`attempts: 2`), which retries on connection errors, not on 5xx responses.
- **`p2c` vs `wrr`**: at uniform latencies they're identical. With LLM or report endpoints taking 100 ms–30 s, `p2c` stops one replica piling up long requests while others idle.
- **Sticky + canary skew**: with a 24 h cookie, actual canary share lags the configured weight, because returning users keep their version. Expect it to take a day to converge, and shorten `maxAge` during rollouts.
- **Mirroring overhead**: Traefik buffers request bodies up to `maxBodySize` to replay them, which costs memory per in-flight request. The mirror's latency doesn't affect the client.
- **Single node limit**: all of this balances *within* one Traefik instance. For multi-host, either Coolify multi-server with a Cloudflare LB or DNS in front, or Traefik on each host ([[Coolify - Multi-Server, Build Servers & Scaling]]).

## Tips & Reminders
> [!tip] In ZP's stack
> - **Coolify**: its proxy watches `/data/coolify/proxy/dynamic/`. Drop weighted/failover YAML there, and reference Coolify-generated service names with `@docker` (check exact names in the dashboard: `http://localhost:8080/api/http/services` on the proxy).
> - Coolify's built-in rolling update needs a container healthcheck and no fixed `container_name` or host port mapping. Otherwise it stops the old container before the new one is healthy.
> - **Flutter clients** don't keep browser cookies by default. For canary on mobile APIs, route by an `X-App-Version` header router, not a sticky cookie.

- Version-tag responses (`X-App-Version` header) so logs, Sentry and support tickets show which side of the split served a request.
- Keep the canary at ≥ 2 replicas once its weight is above 25%, or one restart takes out a quarter of traffic.
- Rollback = set weight to `0` (instant, file reload), *then* investigate. Don't redeploy as a rollback.

## Version Notes
| Version | Change |
|---|---|
| v2.x | `weighted`, `mirroring` and (later 2.x) `failover` services introduced (file/CRD only); sticky cookies on services |
| v3.0 | Label and option renames (see [[Traefik]] migration notes) |
| v3.4 | `p2c` (power of two choices) strategy |
| v3.6 | `hrw` and `leasttime` strategies moved to GA |
| v3.7 | Retry middleware improvements, Ingress-NGINX annotation compatibility; current supported minor (3.6 active support ended May 2026) |

> [!warning] Unverified — check before relying on this
> Exact `strategy` value names and the retry-middleware changes in 3.7/3.8 should be checked against the version-specific "HTTP services" reference before production use. Option names have shifted between minors.

## Critical Issues & Gotchas
> [!danger] Canary + destructive schema change
> A canary that runs `DROP COLUMN` or renames a column breaks the 95% stable traffic immediately. Use expand-contract migrations: new code tolerates old and new schema, and contract only after 100%.

> [!danger] Mirroring non-idempotent endpoints
> Mirrored requests execute fully on the mirror: payments, emails, WhatsApp sends and webhooks all fire twice. Mirror only `GET`/read paths, or point mirrors at an environment with side effects stubbed.

- **Sticky cookie on the wrong level**: community reports show stickiness "not working" when the cookie is on the child but the split happens at the weighted parent. Put a cookie on the parent too.
- **Auto-created routers**: a container with `traefik.enable=true` and no router label still gets one from `defaultRule` (``Host(`{{ normalize .Name }}`)`` by default). That's harmless unless the name collides with a public host, but it can expose the canary directly.
- **`@docker` name typos** make the weighted service reference nothing. Traefik logs an error and the router returns 404/503. Check the dashboard after every edit.
- **Unhealthy canary without parent healthCheck** → users in that 5% get 503 instead of falling back to stable.
- **WebSockets and SSE** stay on the replica they connected to regardless of weights. A weight change only affects *new* connections, so long-lived AI-streaming or realtime connections drain slowly.
- **`hrw` behind Cloudflare** hashes Cloudflare's edge IPs unless real client IPs are restored via `forwardedHeaders.trustedIPs` ([[Traefik - Rate Limiting, ForwardAuth & Multi-Tenant Routing]]).

## Related
- [[Traefik]]
- [[Traefik - Middlewares, TLS & Routing]] — routers, priorities, retry middleware
- [[Traefik - Observability & Troubleshooting]] — per-service metrics during rollouts
- [[Docker - Healthchecks, Restart Policies & Zero-Downtime Deploys]] — container health gating
- [[Flutter - Feature Flags, Remote Config & Forced Updates]] — app-level alternative to traffic splitting
- [[System Design - Reliability Patterns]] — retries, timeouts, graceful degradation
- [[Coolify - Multi-Server, Build Servers & Scaling]] — multi-host balancing

## References
- https://doc.traefik.io/traefik/v3.7/reference/routing-configuration/http/load-balancing/service/
- https://doc.traefik.io/traefik/v3.8/reference/routing-configuration/other-providers/docker/
- https://traefik.io/blog/traefik-proxy-3-6-ramequin
- https://traefik.io/blog/traefik-proxy-3-7-is-available
- https://iximiuz.com/en/posts/traefik-canary-deployments-with-weighted-load-balancing/
- https://community.traefik.io/t/sticky-session-not-working-with-traefik-v3/29703
