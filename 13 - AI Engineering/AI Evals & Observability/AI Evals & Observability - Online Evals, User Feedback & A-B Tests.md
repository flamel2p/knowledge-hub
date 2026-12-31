---
title: "AI Evals & Observability - Online Evals, User Feedback & A-B Tests"
aliases: [online evals, production evals, LLM A-B testing, user feedback scores]
type: deep-dive
domain: ai-engineering
tags: [domain/ai-engineering, type/deep-dive, topic/evals, topic/ab-testing]
status: draft
created: 2026-12-31
updated: 2026-12-31
version_checked: "Langfuse scores SDK + observation-level evals — 2026-12"
parent: "[[AI Evals & Observability]]"
related: ["[[AI Evals & Observability - Eval Datasets & LLM-as-Judge]]", "[[AI Evals & Observability - Tracing & Production Monitoring with Langfuse]]", "[[AI Evals & Observability - Cost Tracking & Budgets per Tenant]]"]
---

# AI Evals & Observability - Online Evals, User Feedback & A-B Tests

> [!info] Deep dive of [[AI Evals & Observability]]

> [!abstract] TL;DR
> Offline evals tell you a change is safe to ship. **Online signals** tell you it actually helps real users.
> Remember: attach every score to a trace and a variant, sample judges, and decide the metric and sample size **before** you look.

## Concept
Three layers of production evidence:

| Layer | Source | Coverage | Delay |
|---|---|---|---|
| Guard checks | Code: schema, PII, banned promises | 100% | None |
| Sampled judges | LLM-as-judge on live observations | 1–20% | Seconds to minutes |
| User outcomes | Thumbs, edits, escalation, resolution, repeat contact | Varies | Minutes to days |

- **Explicit feedback** (thumbs, ratings) is rare and skewed to unhappy users.
- **Implicit feedback** (user rephrases, agent takes over, draft edited before sending) is plentiful and usually more useful.
- An **A-B test** splits real traffic between variants (prompt, model, retrieval) and compares outcomes.

## How It Works
```mermaid
flowchart LR
  R[Request] --> B[Assign variant by stable hash]
  B --> L[LLM pipeline, trace tagged with variant + prompt version]
  L --> U[User]
  L --> J[Sampled judge]
  U --> F[Feedback / outcome events]
  J --> S[(Scores on trace)]
  F --> S
  S --> C[Compare variants, add failures to dataset]
```
1. Return the `traceId` with each answer so later events can attach to it.
2. Record scores against that ID, hours later if needed.
3. Compare per variant on one primary metric plus guardrails.
4. Promote failures into the offline dataset.

## Practical Usage
Server-side feedback with an idempotency key, so a thumb changed the same day updates one score:
```ts
import { LangfuseClient } from '@langfuse/client';
const langfuse = new LangfuseClient();

export async function recordFeedback(traceId: string, up: boolean, comment?: string) {
  langfuse.score.create({
    id: `user-feedback-${traceId}`,
    traceId,
    name: 'user-feedback',
    value: up ? 1 : 0,
    dataType: 'BOOLEAN',
    comment,                        // redact PII first
  });
  await langfuse.flush();           // needed in serverless / short-lived runtimes
}
```
- In the browser, `@langfuse/browser` sends scores directly with a **public key limited to score ingestion**. Never ship the secret key.
- Langfuse replaces a score only when `id`, `name` and date match, so keep the name stable. A thumb changed on a later day creates a second score: deduplicate by `id` and keep the latest.
- If you expose your own endpoint, check that the caller owns the trace. Otherwise anyone can poison your metrics.

Stable variant assignment:
```ts
import { createHash } from 'node:crypto';

export function variant(tenantId: string, userId: string, experiment: string): 'A' | 'B' {
  const h = createHash('sha256').update(`${experiment}:${tenantId}:${userId}`).digest();
  return h.readUInt32BE(0) % 100 < 50 ? 'A' : 'B';
}
```
```ts
// Wrong: re-rolls per request, so one conversation mixes prompts and nothing can be attributed
const bad = Math.random() < 0.5 ? 'A' : 'B';
```

Outcome view for a support bot, if you also store events in [[PostgreSQL]]:
```sql
select variant,
       count(*)                                        as conversations,
       avg((resolved and not reopened_48h)::int)::numeric(5,3) as true_resolution,
       avg(escalated::int)::numeric(5,3)               as escalation_rate,
       percentile_cont(0.95) within group (order by latency_ms) as p95_ms,
       avg(cost_usd)::numeric(10,5)                    as cost_per_conv
from conversations
where experiment = 'prompt-v7' and started_at >= now() - interval '14 days'
group by variant;
```

Sampled judge, done outside the request path:
```text
filter   : observation name = "answer", environment = "production"
sampling : 10% of live traffic
backfill : scheduled run over 100% of thumbs-down and escalations (they arrive after live sampling)
rubric   : binary PASS/FAIL per criterion (grounded, no invented promises, right language)
output   : one score per matching observation, linked to prompt version
```

## Patterns & Anti-patterns
| Pattern | When | Anti-pattern to avoid |
|---|---|---|
| Shadow run (answer not shown) | New model on risky flows | A-B testing an unverified model on refunds |
| Canary 5% → 50% → 100% | Most prompt and model changes | Big-bang swap |
| One primary metric, a few guardrails | Every experiment | Picking the winning metric afterwards |
| Randomise by user or conversation | Chat | Randomise by message |
| Oversample failures for judging | Debugging | Reporting the oversampled rate as the true rate |
| A/A test first | New pipeline | Trusting assignment that was never checked |

## Performance & Trade-offs
- **Sample size** per arm for a proportion, at 95% confidence and 80% power: `n ≈ 16 · p(1−p) / δ²`.

| Baseline p | Detectable change δ | n per arm |
|---|---|---|
| 0.80 | 0.10 | 256 |
| 0.80 | 0.05 | 1,024 |
| 0.80 | 0.03 | ~2,850 |

- A small SME bot with 50 conversations a day split two ways needs about **6 weeks** to detect a 5-point change. Use paired offline evals when traffic is that low.
- **Peeking**: checking daily and stopping at the first "significant" result inflates false positives. Fix the duration, or use a sequential method.
- **Sample ratio mismatch**: test the split of randomised units with chi-square. At p < 0.001 (for example 55/45 on 2,000 users), assignment or logging is broken, so discard the result. 55/45 on 100 users is ordinary chance.
- With user-level assignment, one user's conversations are correlated. Count users as `n`, or the test is over-confident.
- Run whole weeks, so weekday and weekend behaviour both count.
- Judge cost is roughly `traffic × sample rate × criteria × tokens`. Use a small model once it agrees with your labels.

## Tips & Reminders
> [!tip]
> - Read the thumbs-down traces weekly. That beats any dashboard.
> - Tag every trace with prompt version, model ID, variant and tenant.
> - Keep guardrail metrics (latency, cost, escalation, complaints) able to veto a "winner".
> - **In ZP's stack**: in [[n8n]] WhatsApp flows, store `traceId` with the message ID, then map reactions or staff takeover back to a score.

## Version Notes
| Change | Date |
|---|---|
| Langfuse observation-level LLM-as-a-judge evaluators | 2026-02 |
| Langfuse splits evaluators (how) from rules (which observations) | 2026-08 |
| Evaluator backfills over past observations | 2026-09 |
| Langfuse Cloud stops trace-level LLM judges at the v4 cutover | 2026-11-16 |

> [!warning] Unverified — check before relying on this
> The trace-level evaluator cutover comes from a third-party post. Self-hosted timelines differ. Check the Langfuse changelog before planning a migration.

## Critical Issues & Gotchas
> [!danger] Feedback is user data
> Comments often contain names, phone numbers and complaints. Redact before storage, set retention, and do not reuse conversations for training without a PDPA basis.

> [!danger] Optimising thumbs rewards flattery
> Users upvote confident, agreeable answers. A variant can raise ratings while promising refunds you do not offer. Keep policy checks as hard guardrails.

> [!warning] Gotchas
> - Provider-side model changes can move both arms mid-test. Pin model IDs.
> - Cached responses can leak variant A's answer into variant B. Include the variant in the cache key.
> - Judges drift when the judge model changes. Re-check agreement with human labels.

## Related
- [[AI Evals & Observability]]
- [[AI Evals & Observability - Eval Datasets & LLM-as-Judge]]
- [[AI Evals & Observability - Tracing & Production Monitoring with Langfuse]]
- [[AI Evals & Observability - Cost Tracking & Budgets per Tenant]]

## References
- https://langfuse.com/docs/evaluation/evaluation-methods/scores-via-sdk
- https://langfuse.com/changelog/2026-02-13-observation-level-evals
- https://langfuse.com/changelog/2026-08-22-reusable-evaluators-and-rules
- https://exp-platform.com/hippo/
