---
title: Testing Strategy - Load Testing with k6
aliases: [k6, load testing, performance testing, stress test, soak test, spike test, k6 thresholds, k6 scenarios, capacity planning, flash sale testing, webhook load test, Grafana k6]
type: deep-dive
domain: backend
tags: [domain/backend, type/deep-dive, topic/testing, topic/performance, topic/k6]
status: draft
created: 2026-12-17
updated: 2026-12-17
version_checked: "Grafana k6 1.x (JS/TS scripts, scenarios, thresholds, browser module) · xk6 extensions — 2026-12"
parent: "[[Testing Strategy]]"
related: ["[[Testing Strategy - E2E Testing with Playwright]]", "[[Supabase - Performance Tuning & Advisors]]", "[[PostgreSQL - Connection Pooling with Supavisor & PgBouncer]]", "[[Linux Essentials - Performance Troubleshooting with top, vmstat & iostat]]", "[[n8n - Queue Mode & Scaling]]", "[[Network Security - Cloudflare WAF & Rate Limiting Rules]]"]
---

# Testing Strategy - Load Testing with k6

> [!info] Deep dive of [[Testing Strategy]]

> [!abstract] TL;DR
> Before a client's promo launch, flash sale, Raya campaign or big WhatsApp broadcast, answer: **how many concurrent users/requests can this stack handle, and what breaks first?**
> - **k6** scripts (JavaScript/TypeScript) define **scenarios** (ramping VUs, constant arrival rate), **thresholds** (p95 < 800 ms, errors < 1%) and checks. They run from CI or a separate VPS.
> - **Test types**: smoke (sanity), **load** (expected peak), **stress** (beyond peak), **spike** (sudden burst, e.g. broadcast), **soak** (hours, leaks).
> - **Test realistic flows** (browse → cart → checkout, webhook bursts) against **staging with production-like data**, never against production without agreement and safeguards.
> - Watch the **server side** during tests (DB connections, CPU steal, Redis, n8n queue), since the bottleneck is usually there, not in the client.

## Concept
| Test type | Shape | Question answered |
|---|---|---|
| Smoke | 1–5 VUs, 1 min | Does the script/system work at all? |
| Load | Ramp to expected peak, hold 10–30 min | Meets SLOs at normal peak? |
| Stress | Ramp beyond peak until failure | Where's the breaking point and how does it fail? |
| Spike | Sudden jump (e.g. 10× in 10 s) | Survives broadcasts/flash sales? |
| Soak | Moderate load for hours | Memory leaks, connection exhaustion, disk growth? |

**Key k6 concepts**:

| Concept | Meaning |
|---|---|
| VU | Virtual user running the script loop |
| Scenario + executor | `ramping-vus`, `constant-arrival-rate`, `ramping-arrival-rate` |
| Threshold | Pass/fail criteria (CI exit code) |
| Check | Per-response assertion (doesn't fail the run alone) |
| Tags/groups | Break down metrics by endpoint/flow |

## How It Works
```mermaid
flowchart LR
  K6["k6 runner (separate VPS / CI)"] -->|"scenarios: browse, checkout, webhooks"| CF["Cloudflare (allowlist test IPs / bypass WAF rules)"]
  CF --> APP["Staging: Next.js + API (Coolify)"]
  APP --> DB[("Postgres / Supabase pooler")]
  APP --> RD[("Redis / BullMQ / n8n queue")]
  MON["Grafana / docker stats / pg_stat_activity"] -.-> APP & DB & RD
  K6 --> RES["Thresholds pass/fail + metrics summary"]
```

## Practical Usage
**Checkout flow with arrival-rate scenario and thresholds**:
```js
// tests/load/checkout.js
import http from "k6/http";
import { check, group, sleep } from "k6";

export const options = {
  scenarios: {
    peak: {
      executor: "ramping-arrival-rate",
      startRate: 5, timeUnit: "1s", preAllocatedVUs: 50, maxVUs: 300,
      stages: [{ target: 20, duration: "2m" }, { target: 50, duration: "5m" }, { target: 0, duration: "1m" }],
    },
  },
  thresholds: {
    "http_req_failed": ["rate<0.01"],
    "http_req_duration{flow:browse}": ["p(95)<600"],
    "http_req_duration{flow:checkout}": ["p(95)<1200"],
  },
};

const BASE = __ENV.BASE_URL;
export default function () {
  group("browse", () => {
    const r = http.get(`${BASE}/api/products?tenant=t42`, { tags: { flow: "browse" } });
    check(r, { "200": (x) => x.status === 200 });
  });
  group("checkout", () => {
    const r = http.post(`${BASE}/api/orders`, JSON.stringify({ items: [{ sku: "NL-001", qty: 1 }] }),
      { headers: { "Content-Type": "application/json", Authorization: `Bearer ${__ENV.TEST_TOKEN}` }, tags: { flow: "checkout" } });
    check(r, { "created": (x) => x.status === 201 });
  });
  sleep(1);
}
```
**Webhook spike** (simulate a WhatsApp broadcast reply burst):
```js
export const options = {
  scenarios: { burst: { executor: "constant-arrival-rate", rate: 200, timeUnit: "1s", duration: "60s", preAllocatedVUs: 200 } },
  thresholds: { http_req_failed: ["rate<0.001"], http_req_duration: ["p(99)<500"] },   // ack fast, process async
};
```
**Run and watch the server**:
```bash
k6 run -e BASE_URL=https://staging.client.my -e TEST_TOKEN=$TOKEN tests/load/checkout.js
# meanwhile on the server:
docker stats; vmstat 1
psql -c "select count(*), state from pg_stat_activity group by state;"
```
**Wrong way**:
```text
❌ Load testing production without telling anyone   → real customers affected, WAF bans, provider alerts
❌ Running k6 from the same VPS as the app            → the load generator competes for CPU; results meaningless
❌ Testing only GET /                                 → misses checkout, DB writes, webhooks — the real bottlenecks
❌ Using production payment gateways/WhatsApp in tests → real charges and messages
```

## Patterns & Anti-patterns
| Pattern | When | Anti-pattern to avoid |
|---|---|---|
| Arrival-rate executors for request targets | APIs/webhooks | Only VU counts (load drops when latency rises) |
| Thresholds as SLOs in CI | Pre-release gates | Eyeballing summary output |
| Production-like data volume in staging | Realistic results | Empty databases |
| Mock/sandbox external services | Payments, WhatsApp, LLMs | Hitting real third parties |
| Monitor DB/Redis/queues during tests | Finding bottlenecks | Only client-side metrics |
| Re-test after fixes, record baselines | Capacity planning | One-off tests |

## Performance & Trade-offs
- **Typical SME bottlenecks found**:
  - DB connection limits (use a pooler) ([[PostgreSQL - Connection Pooling with Supavisor & PgBouncer]]);
  - slow unindexed queries;
  - Next.js SSR CPU on small VPSs;
  - n8n main-process webhooks without queue mode ([[n8n - Queue Mode & Scaling]]);
  - CPU steal on shared hosts.
- **Where to run**: a separate VPS in the same region (Singapore) gives realistic latency. k6 cloud or distributed runners for large tests cost money.
- **Edge caching** changes results dramatically. Test both cached and uncached paths.
- **Rate limits/WAF** will block load generators. Allowlist test IPs or use staging hostnames with relaxed rules ([[Network Security - Cloudflare WAF & Rate Limiting Rules]]).

## Tips & Reminders
> [!tip] In ZP's stack
> - **Sell it as a pre-campaign service**: "load test + tuning before your flash sale/Raya promo". Deliver a short report: max throughput, p95 latency, bottleneck, fixes applied, recommended VPS size.
> - **Supabase**: watch connection counts and plan limits during tests, and check pooler mode and slow queries via advisors ([[Supabase - Performance Tuning & Advisors]]).
> - **WhatsApp broadcasts**: the realistic spike is inbound replies hitting webhooks. Ensure webhooks ack fast and queue work.

- Start with a smoke test, then step up. Stop at first clear degradation and investigate.
- Use separate test tenants/users. Clean test data afterwards.
- Store k6 scripts in the repo next to the app (`tests/load`).
- Compare results against [[Linux Essentials - Performance Troubleshooting with top, vmstat & iostat]] findings to pinpoint the resource.

## Version Notes
| Date | Change relevant here |
|---|---|
| 2021 | Grafana acquires k6 |
| 2023–24 | k6 browser module GA, TypeScript support improvements |
| 2025 | k6 1.0 released (stable APIs, native TS) |
| 2025–26 | Extensions ecosystem (xk6), Grafana Cloud k6 integration |

> [!warning] Unverified — check before relying on this
> k6 1.x release date and API stability claims, and TypeScript support details weren't verified this run. Check https://grafana.com/docs/k6/latest/.

## Critical Issues & Gotchas
> [!danger] Load tests that hit real customers or real money
> Testing production or using live payment/WhatsApp/LLM credentials can slow the client's real site, trigger real charges, send thousands of messages (and get the WhatsApp number flagged), or exhaust API quotas. Use staging with sandbox credentials and mocks, coordinate any production test window in writing, and cap test duration.

> [!danger] False confidence from unrealistic tests
> Hitting one cached endpoint with empty data says nothing about checkout under load. Clients then launch campaigns believing the system is ready. Model real user flows and data volumes, include write paths and webhooks, and state the test assumptions in the report.

- **Client-side limits** (one k6 machine's CPU/network) can cap results. Check the generator's resource usage.
- **TLS handshakes** dominate if connections aren't reused. Configure realistic keep-alive.
- **Caches warm up**: the first minutes differ from steady state. Report both.
- **Autoscaling doesn't exist on a single VPS**: results map directly to the plan size.

## Related
- [[Testing Strategy]]
- [[Testing Strategy - E2E Testing with Playwright]] — functional browser flows
- [[Supabase - Performance Tuning & Advisors]] — DB-side tuning
- [[PostgreSQL - Connection Pooling with Supavisor & PgBouncer]] — connection limits under load
- [[Linux Essentials - Performance Troubleshooting with top, vmstat & iostat]] — server-side diagnosis
- [[n8n - Queue Mode & Scaling]] — webhook throughput

## References
- https://grafana.com/docs/k6/latest/
- https://grafana.com/docs/k6/latest/using-k6/scenarios/executors/
- https://grafana.com/docs/k6/latest/using-k6/thresholds/
- https://grafana.com/docs/k6/latest/testing-guides/test-types/
- https://github.com/grafana/k6
