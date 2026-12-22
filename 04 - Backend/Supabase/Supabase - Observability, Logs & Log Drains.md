---
title: Supabase - Observability, Logs & Log Drains
aliases: [Supabase Logs Explorer, Supabase log drains, Supabase metrics endpoint, Supabase Prometheus, Supabase monitoring, Logflare, Supabase Grafana, Supabase alerting]
type: deep-dive
domain: backend
tags: [domain/backend, type/deep-dive, topic/supabase, topic/observability, topic/logging, lang/sql]
status: draft
created: 2026-12-22
updated: 2026-12-22
version_checked: "Log Drains on Pro since 2026-03 ($60/drain/month add-on) · destinations Datadog, Loki, Sentry, Axiom, S3, OTLP, HTTP — 2026-12"
parent: "[[Supabase]]"
related: ["[[Supabase - Performance Tuning & Advisors]]", "[[Supabase - Usage, Cost Control & Plan Limits]]", "[[Supabase - Self-Hosting with Docker & Coolify]]", "[[PostgreSQL - Audit Logging & Change History]]", "[[Next.js - Error Handling, Logging & Observability]]", "[[n8n - Monitoring, Metrics & Alerting]]"]
---

# Supabase - Observability, Logs & Log Drains

> [!info] Deep dive of [[Supabase]]

> [!abstract] TL;DR
> Supabase gives you three signals, each with a different home:
> - **Logs** for every service (API gateway, Postgres, Auth, Storage, Realtime, Edge Functions) in the dashboard **Logs Explorer**, with short retention per plan.
> - **Metrics**: a Prometheus-compatible **metrics endpoint** per project (~200 Postgres/host series) to scrape into Grafana.
> - **Log Drains** (Pro+ add-on since 2026-03) ship logs to Datadog, Loki, Sentry, Axiom, S3, OTLP or HTTP for long retention and alerting.
>
> Dashboard logs are for debugging today. Alerts and anything you need next month must live outside Supabase.

## Concept
| Source | What you see | Typical question |
|---|---|---|
| API gateway (edge logs) | Every REST/Auth/Storage/Functions request: path, status, latency, IP, user agent | "Which client is getting 401/429?" |
| Postgres | Errors, slow statements (`log_min_duration_statement`), connections, pgaudit lines | "Why did this RPC fail?" |
| Auth (GoTrue) | Sign-ins, OTP sends, token refresh errors, rate-limit hits | "Why can't this user log in?" |
| Storage | Uploads, transformations, policy denials | "Why is the upload 403?" |
| Realtime | Channel joins, RLS authorization failures, disconnects | "Why no change events?" |
| Edge Functions | `console.*` output, boot/shutdown, invocation status | "Did the webhook handler crash?" |
| Supavisor / pooler | Pool errors, client limits | "Max client connections reached" |
| pg_cron | `cron.job_run_details` table (not a log stream) | "Did last night's job run?" |

| Signal | Tool | Retention / cost |
|---|---|---|
| Logs (dashboard) | Logs Explorer (SQL over log tables) | Plan-limited (short — days, not months) |
| Metrics | `/customer/v1/privileged/metrics` endpoint | Free to scrape. Your Prometheus stores it |
| Reports | Dashboard charts (API, DB, Auth, Storage) | Built-in, coarse |
| Log Drains | Push to external sink | $60/drain/month + per-event + egress fees |

## How It Works
```mermaid
flowchart LR
  subgraph Supabase project
    GW[API gateway] --> L[(Log store / Logflare)]
    PG[(Postgres)] --> L
    AU[Auth] --> L
    EF[Edge Functions] --> L
    PG --> M[Metrics endpoint]
  end
  L --> X[Logs Explorer]
  L -->|Log Drain, batched ≤250 / 1 s| D[Datadog · Loki · Sentry · Axiom · S3 · OTLP]
  M -->|scrape 60 s| P[Prometheus / Grafana Alloy]
  P --> G[Grafana + alerts]
  D --> G
```

1. Every service writes structured events into the project's log store. Logs Explorer queries them with SQL (`edge_logs`, `postgres_logs`, `auth_logs`, `function_logs`, …) and `metadata` unnesting.
2. The metrics endpoint exposes Prometheus text format, authenticated with HTTP Basic (`service_role` / the service-role key, or a scoped secret key on newer API keys).
3. A Log Drain subscribes to the same stream and pushes batches (up to 250 events or every 1 s, optional gzip) to your destination.

## Practical Usage
**Logs Explorer** — 5xx on the REST API in the last hour:
```sql
select
  timestamp,
  request.method,
  request.path,
  response.status_code,
  headers.x_real_ip as ip
from edge_logs
  cross join unnest(metadata) as m
  cross join unnest(m.request) as request
  cross join unnest(m.response) as response
  cross join unnest(request.headers) as headers
where response.status_code >= 500
  and timestamp > timestamp_sub(current_timestamp(), interval 1 hour)
order by timestamp desc
limit 100;
```

**Slow statements** — log anything over 500 ms (role-scoped to avoid noise from migrations):
```sql
alter role authenticator set log_min_duration_statement = '500ms';
-- then search postgres_logs for "duration:" lines, and pair with pg_stat_statements
```

**Scrape metrics** with Prometheus (or Grafana Alloy on the same VPS as [[Coolify]]):
```yaml
scrape_configs:
  - job_name: supabase-prod
    scheme: https
    metrics_path: /customer/v1/privileged/metrics
    scrape_interval: 60s
    basic_auth:
      username: service_role
      password_file: /etc/prometheus/secrets/supabase_prod_key   # never inline the key
    static_configs:
      - targets: ["<project-ref>.supabase.co:443"]
```

**Alert rules** worth having from day one:
```yaml
groups:
  - name: supabase
    rules:
      - alert: SupabaseDiskAlmostFull
        expr: (1 - node_filesystem_avail_bytes / node_filesystem_size_bytes) > 0.85
        for: 15m
      - alert: SupabaseConnectionsHigh
        expr: sum(pg_stat_activity_count) / max(pg_settings_max_connections) > 0.8
        for: 10m
      - alert: SupabaseCPUHigh
        expr: 1 - avg(rate(node_cpu_seconds_total{mode="idle"}[5m])) > 0.9
        for: 15m
```

**Edge Functions** — structured logs, not prose:
```typescript
console.log(JSON.stringify({ evt: "webhook.processed", provider: "billplz", orderId, ms: Date.now() - t0 }));
// ❌ console.log("got webhook", req.body)  — leaks PII/tokens into logs and drains
```

**Log Drain**: Dashboard → Project Settings → Log Drains → add destination (Loki needs structured metadata enabled and a raised field limit. Sentry receives them in its Logs product, not as errors).

## Patterns & Anti-patterns
| Pattern | When | Anti-pattern to avoid |
|---|---|---|
| Metrics endpoint → self-hosted Grafana | Every paid project | Discovering a full disk from user complaints |
| One Log Drain per prod project to Loki/Axiom/S3 | Need >plan retention or alerts on logs | Paying for drains on dev/preview projects |
| JSON logs with event names + IDs | Edge Functions, RPC `raise log` | Free-text logs you can't filter |
| Correlate with a request ID from the app | Next.js → Supabase calls | Guessing which API call matched which UI error |
| `cron.job_run_details` check + alert | pg_cron jobs | Assuming cron ran because nothing errored |
| Error-tracking in the app (Sentry/GlitchTip) | Client and server errors | Using Supabase logs as the app's error tracker |

## Performance & Trade-offs
| Option | Cost | Pros | Cons |
|---|---|---|---|
| Dashboard only | Included | Zero setup | Short retention, no alerting on log patterns |
| Metrics scrape + Grafana | VPS resources | Alerts on CPU, disk, connections, replication | No request-level detail |
| Log Drain → Loki/S3 | $60/drain/mo + events + $0.09/GB egress | Long retention, LogQL alerts | Cost scales with traffic. Chatty logs get expensive |
| Log Drain → Datadog | Drain fees + Datadog ingest | Full APM correlation | Datadog bills dominate quickly |
| Self-hosted Supabase | Vector + analytics container | Full control, no drain fees | You run Logflare/Vector and storage ([[Supabase - Self-Hosting with Docker & Coolify]]) |

- Scrape every 60 s. Faster gives little and adds load.
- Reduce volume before draining: lower Postgres log verbosity, drop health-check paths, avoid logging payloads.
- Drains count as egress. Check [[Supabase - Usage, Cost Control & Plan Limits]] before enabling on high-traffic projects.

## Tips & Reminders
> [!tip] In ZP's stack
> Run one Grafana + Prometheus (or Alloy + Loki) stack on the ops VPS via [[Coolify]]. Scrape every client's Supabase project with a label per client, and reuse the same Grafana for [[n8n - Monitoring, Metrics & Alerting|n8n metrics]] and [[Traefik - Observability & Troubleshooting|Traefik]]. Only add a Log Drain for clients whose contracts need longer log retention or audit evidence.

- Start every incident in **Reports → Database**: CPU, disk IO budget, connections. Then Logs Explorer.
- Advisors (security + performance lints) are a separate signal — run them weekly ([[Supabase - Performance Tuning & Advisors]]).
- Auth rate-limit errors appear in `auth_logs`, not `edge_logs`. Search both.
- Realtime "no events" is usually RLS or publication config — check Realtime logs before blaming the client.
- Store the metrics key as a file/secret in Prometheus, rotate it with the project's API keys.
- For audit trails (who changed what), use database-level auditing ([[PostgreSQL - Audit Logging & Change History]]) — service logs are not an audit log.

## Version Notes
| Date | Change relevant here |
|---|---|
| 2023 | Metrics endpoint documented for Prometheus/Grafana scraping |
| 2024–25 | Log Drains for Team/Enterprise (Datadog, HTTP first, later Loki and more) |
| 2026-03 | **Log Drains available on Pro** as an add-on. Destinations include Datadog, Loki, Sentry, Axiom, S3, OTLP, HTTP |

> [!warning] Unverified — check before relying on this
> Per-plan log retention days, the exact metrics endpoint auth for new publishable/secret API keys, and the per-million-event drain price were not verified this run. Check https://supabase.com/docs/guides/telemetry/log-drains and https://supabase.com/docs/guides/platform/manage-your-usage/log-drains.

## Critical Issues & Gotchas
> [!danger] Secrets and PII in logs
> Logging request bodies, headers or JWTs from Edge Functions or `raise log` puts tokens and personal data into Supabase logs — and into every drain destination, with its own retention and access list. Under PDPA that is a second copy of personal data to secure and delete. Log IDs and event names only. Never log `Authorization`, cookies or form values.

> [!danger] No alerting by default
> Supabase does not page you when disk fills, connections max out or the IO budget is exhausted. A full disk makes the database read-only. Set up metrics scraping and alerts before go-live, not after the first outage.

> [!danger] Drain cost surprises
> Each drain is billed per project per month, plus events and egress. Enabling drains on every client and preview project, or draining verbose Postgres logs, can cost more than the projects themselves. Drain production only and filter noise first.

- Logs Explorer queries have time-range and row limits. Narrow by timestamp first.
- Dashboard log retention is short. Export evidence for incidents immediately.
- The metrics endpoint uses a privileged key. Anyone with it has full project access — treat Prometheus config as a secret.

## Related
- [[Supabase]]
- [[Supabase - Performance Tuning & Advisors]] — pg_stat_statements, advisors
- [[Supabase - Usage, Cost Control & Plan Limits]] — drain and egress costs
- [[Supabase - Self-Hosting with Docker & Coolify]] — Vector/analytics containers
- [[Next.js - Error Handling, Logging & Observability]] — app-side half of the picture
- [[n8n - Monitoring, Metrics & Alerting]] — shared Grafana stack

## References
- https://supabase.com/docs/guides/telemetry/logs
- https://supabase.com/docs/guides/telemetry/metrics
- https://supabase.com/docs/guides/telemetry/log-drains
- https://supabase.com/blog/log-drains-now-available-on-pro
- https://supabase.com/docs/guides/platform/manage-your-usage/log-drains
