---
title: Traefik - Load Balancing, Sticky Sessions & Canary Releases
aliases: [Traefik load balancing, Traefik sticky sessions, Traefik canary, Traefik weighted round robin, Traefik WRR, Traefik blue-green, Traefik health checks, Traefik mirroring, Traefik failover, p2c load balancing]
type: deep-dive
domain: devops
tags: [domain/devops, type/deep-dive, topic/traefik, topic/load-balancing, topic/deployment]
status: draft
created: 2026-12-27
updated: 2026-12-27
version_checked: "Traefik v3.8.0 GA 2026-11-23 (secondary tracker) · strategies wrr | p2c | hrw | leasttime per v3.6+ docs — 2026-12"
parent: "[[Traefik]]"
related: ["[[Traefik - Middlewares, TLS & Routing]]", "[[Traefik - Observability & Troubleshooting]]", "[[Coolify]]", "[[Docker]]", "[[CI-CD]]", "[[Kubernetes]]"]
---

# Traefik - Load Balancing, Sticky Sessions & Canary Releases

> [!info] Deep dive of [[Traefik]]

> [!abstract] TL;DR
> Traefik has two layers of balancing. A **`loadBalancer` service** spreads requests across *servers* (container replicas), with health checks and sticky cookies. **`weighted`, `mirroring` and `failover` services** spread requests across *other services*, which is how canary, blue-green and shadow traffic work.
> - Docker labels can only define `loadBalancer` services. **Weighted, mirroring and failover need the File provider** (or Kubernetes CRDs). On [[Coolify]], that is a file in the proxy's dynamic folder pointing at `name@docker` services.
> - Sticky sessions are a workaround for server-side state. Prefer moving sessions to [[Redis]] or JWTs.

## Concept
| Service type | Balances across | Defined via | Use for |
|---|---|---|---|
| `loadBalancer` | Servers (URLs / container IPs) | Labels, File, CRD | Replicas of one version |
| `weighted` | Services, by weight | File, CRD | Canary, blue-green |
| `mirroring` | Main service + copies to mirrors | File, CRD | Shadow traffic, load tests on prod data |
| `failover` | Main service, fallback when main is unhealthy | File, CRD | Static "maintenance" or DR backend |

**Server strategies** (`loadBalancer.strategy`):

| Strategy | How it picks | Pick it when… |
|---|---|---|
| `wrr` (default) | Weighted round robin (EDF scheduling), respects per-server `weight` | Homogeneous replicas, the default |
| `p2c` | Power of two choices: picks 2 random servers, sends to the one with fewer in-flight requests | Uneven request cost (AI calls, reports, PDF generation) |
| `hrw` | Highest random weight (rendezvous hashing) on client IP | Cache affinity without cookies |
| `leasttime` | Favors servers with the lowest response time | Mixed hardware, latency-sensitive APIs |

`RoundRobin` (old value) is deprecated but still accepted.

## How It Works
```mermaid
flowchart LR
  R["Router: Host(`app.example.com`)"] --> W["weighted service: app-canary@file"]
  W -->|"weight 95"| S1["app-stable@docker (loadBalancer)"]
  W -->|"weight 5"| S2["app-next@docker (loadBalancer)"]
  S1 --> A1["replica 1"] & A2["replica 2"]
  S2 --> B1["replica 1"]
  HC["healthCheck per loadBalancer"] -.->|"removes unhealthy servers"| S1
  HC -.-> S2
```
- Each request goes through the router, then the service tree. Weighted picks a child service, and the child `loadBalancer` picks a server.
- **Active health checks** (`healthCheck.path`, `interval`, `timeout`) take failed servers out of rotation and put them back when they pass.
- Docker provider: containers whose Docker `HEALTHCHECK` reports `starting` or `unhealthy` are not routed. A good container healthcheck already gives zero-downtime rollouts.
- **Sticky cookie**: Traefik sets a cookie that encodes the chosen server. If that server becomes unhealthy, Traefik picks a new one and rewrites the cookie.

## Practical Usage
**Replicas + health check + p2c via Docker labels** (compose):
```yaml
services:
  api:
    image: ghcr.io/acme/api:1.42.0
    deploy:
      replicas: 3                       # or: docker compose up --scale api=3
    healthcheck:
      test: ["CMD", "wget", "-qO-", "http://localhost:3000/healthz"]
      interval: 10s
      retries: 3
    labels:
      - traefik.enable=true
      - traefik.http.routers.api.rule=Host(`api.example.com`)
      - traefik.http.routers.api.entrypoints=websecure
      - traefik.http.routers.api.tls.certresolver=letsencrypt
      - traefik.http.services.api.loadbalancer.server.port=3000
      - traefik.http.services.api.loadbalancer.strategy=p2c
      - traefik.http.services.api.loadbalancer.healthcheck.path=/healthz
      - traefik.http.services.api.loadbalancer.healthcheck.interval=10s
      - traefik.http.services.api.loadbalancer.healthcheck.timeout=3s
```
All 3 replicas share the same service name, so Traefik adds them as 3 servers automatically.

**Sticky sessions** (only when the app keeps in-memory state, for example a legacy PHP session or a WebSocket that needs reconnection to the same node):
```yaml
      - traefik.http.services.api.loadbalancer.sticky.cookie=true
      - traefik.http.services.api.loadbalancer.sticky.cookie.name=lb_api
      - traefik.http.services.api.loadbalancer.sticky.cookie.secure=true
      - traefik.http.services.api.loadbalancer.sticky.cookie.httponly=true
      - traefik.http.services.api.loadbalancer.sticky.cookie.samesite=lax
      - traefik.http.services.api.loadbalancer.sticky.cookie.maxage=3600
```

**Canary with a weighted service** (File provider, for example `/data/coolify/proxy/dynamic/api-canary.yaml` on Coolify):
```yaml
http:
  routers:
    api:
      rule: Host(`api.example.com`)
      entryPoints: [websecure]
      tls: { certResolver: letsencrypt }
      service: api-canary
  services:
    api-canary:
      weighted:
        services:
          - name: api-stable@docker   # loadBalancer from labels on v1.42 containers
            weight: 95
          - name: api-next@docker     # labels on v1.43 containers
            weight: 5
        sticky:
          cookie: { name: canary, secure: true, httpOnly: true }
```
Remove the `Host` router labels from both docker services (keep only the `services.*` labels) so the file router is the only one matching. Otherwise router priority decides, not the weights.

**Rollout steps** (each one is a file edit, hot-reloaded by the File provider with `watch: true`):
1. 95/5 for 15–30 min. Watch 5xx rate and p95 latency per service in metrics (see [[Traefik - Observability & Troubleshooting]]).
2. 75/25, then 50/50.
3. 0/100. Keep `api-stable` running for one rollback window.
4. Roll back = set the weights back to 100/0. No redeploy.

**Opt-in canary by header or cookie** (internal testers first, same dynamic file):
```yaml
http:
  routers:
    api-next-testers:
      rule: Host(`api.example.com`) && (Header(`X-Canary`, `1`) || HeaderRegexp(`Cookie`, `canary_opt_in=1`))
      priority: 100
      service: api-next@docker
```

**Blue-green**: the same weighted service with `100/0`, switched to `0/100` in one edit. DB migrations must be backward compatible (expand → migrate → contract), because both versions run against the same schema during the switch.

**Shadow traffic with mirroring**:
```yaml
    api-shadow:
      mirroring:
        service: api-stable@docker
        maxBodySize: 1048576           # bytes. Larger bodies are not mirrored
        mirrors:
          - name: api-next@docker
            percent: 10                # copies; responses from mirrors are discarded
```
Mirrors must not have side effects (payments, emails, WhatsApp sends). Point them at a sandbox DB, or use a "dry run" flag.

**Wrong way**: two Coolify apps with the same domain, hoping Traefik splits traffic. Two routers with the same rule are resolved by priority (rule length by default), so one app gets 100% and the other none.

## Patterns & Anti-patterns
| Pattern | When | Anti-pattern to avoid |
|---|---|---|
| Container `HEALTHCHECK` + Traefik `healthCheck` | Every service with replicas | Health endpoint that checks nothing (always 200) |
| `p2c` for uneven workloads | LLM proxies, report generation | WRR when one request costs 100× another |
| Weighted service in File provider | Canary / blue-green on Docker | Trying to set `weighted` via labels |
| Sticky cookie on the weighted level | Users must stay on one version during canary | Users flipping between v1 and v2 UIs per request |
| Expand/contract migrations | Any canary or blue-green | Breaking schema change deployed with the canary |
| Mirroring to side-effect-free targets | Testing a rewrite on real traffic | Mirroring a webhook handler that sends messages |

## Performance & Trade-offs
- Health check traffic: 3 replicas × 1 check per 10 s is negligible. Keep `timeout` below `interval`, and the health endpoint cheap (no full DB scans).
- Sticky sessions make load uneven. A heavy customer stays pinned to one replica, and scale-down breaks their session.
- Weighted splits are per request, not per user, unless a sticky cookie is set on the weighted service.
- Mirroring doubles backend load for the mirrored percentage and buffers bodies up to `maxBodySize` in memory.
- Single-node limits: on one Hostinger KVM, replicas protect against crashes and enable rolling deploys, but not against host failure. For that, put [[Cloudflare]] Load Balancing or DNS failover in front of two hosts.

## Tips & Reminders
> [!tip] In ZP's stack
> Coolify apps get labels generated per app. Do canaries by deploying `next` as a second app on the same server with **no domain**, adding `traefik.http.services.api-next.loadbalancer.server.port` as a custom label, then writing one dynamic file in the proxy's dynamic folder for the weighted router. Delete the file after promotion.

> [!tip] Version-tag your responses
> Add an `X-App-Version` response header so testers, logs and the access log show which side of the canary served each request.

- WebSockets and SSE (AI chat streaming) stay on the server chosen at connect time. A weight change affects only new connections.
- [[n8n]] editor and webhooks must not be split across versions. Use one worker pool per version in queue mode instead.
- Check the service tree in the dashboard (`/dashboard/#/http/services`) after every edit. A typo in `name@docker` shows the service as errored.

## Version Notes
| Version | Change |
|---|---|
| v2.x | `weighted`, `mirroring` services (File/CRD only) |
| v3.0 | Rule syntax v3; `ruleSyntax: v2` per router for migration. Sticky and health check keys unchanged |
| ≤ v3.4 | `strategy: p2c` documented next to `wrr` |
| ≤ v3.6 | `hrw` and `leasttime` strategies documented. `RoundRobin` value deprecated |
| v3.8 (GA 2026-11-23) | Yaegi v2 plugin engine, Gateway API v1.7, `tap` middleware. Mirroring gains `streamBody` (per the RC notes) |

> [!warning] Unverified — check before relying on this
> Exact minor versions that introduced `hrw` and `leasttime`, and the v3.8 GA date, come from docs pages and a secondary tracker, not release notes.

## Critical Issues & Gotchas
> [!danger] Health checks on weighted services
> Older v3 docs state that a health check on a weighted service can only be defined with the File provider, and that if a parent enables health checks while any child does not, **service creation fails**. Enable `healthCheck` on every child `loadBalancer` when the parent uses it.

> [!danger] Sticky cookie ignored on nested services
> Users report sticky sessions on a weighted service being ignored until the `sticky` block was set on the right level. Sticky on `weighted` pins the *version*; sticky on the child `loadBalancer` pins the *replica*. Set both if you need both.

> [!danger] Canary plus non-reversible side effects
> A canary that writes a new data format can't be rolled back by weights alone. Ship schema changes and data writes behind feature flags first, then canary the code.

- Router priority beats weights: duplicate routers for the same host silently send all traffic to one side.
- Removing the stable service from the weighted list while it still has sticky users sends them to the new version on their next request. This is expected, but tell support before the switch.

## Related
- [[Traefik]]
- [[Traefik - Middlewares, TLS & Routing]] — routers, priorities and middleware chains
- [[Traefik - Observability & Troubleshooting]] — per-service metrics to judge a canary
- [[Traefik - Rate Limiting, ForwardAuth & Multi-Tenant Routing]] — rate limits per service
- [[Coolify]] — generated labels and the dynamic config folder
- [[Docker]] — healthchecks and replicas
- [[CI-CD]] — automating weight changes after deploy
- [[Kubernetes]] — `TraefikService` CRD for weighted and mirroring services

## References
- https://doc.traefik.io/traefik/reference/routing-configuration/http/load-balancing/service/
- https://doc.traefik.io/traefik/v3.4/routing/services/
- https://traefik.io/blog/choose-the-right-load-balancing-strategy
- https://community.traefik.io/t/sticky-session-not-working-with-traefik-v3/29703
- https://community.traefik.io/t/traefik-proxy-v3-8-salers-rc1-is-out-gateway-api-v1-7-listenerset-tap-middleware-double-wildcard-hosts-and-more/30341
- https://endoflife.ai/traefik/3.8
