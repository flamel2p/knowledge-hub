---
title: "Cloudflare - Workers AI & AI Gateway"
aliases: [Workers AI, AI Gateway, Cloudflare AI Gateway]
type: deep-dive
domain: devops
tags: [domain/devops, type/deep-dive, topic/cloudflare, topic/llm]
status: draft
created: 2026-12-31
updated: 2026-12-31
version_checked: "Workers AI pricing + AI Gateway changelog/REST API — 2026-12"
parent: "[[Cloudflare]]"
related: ["[[Cloudflare - Workers for Webhooks & Edge APIs]]", "[[LLM APIs & SDKs - Rate Limits, Retries & Provider Fallbacks]]", "[[LLM Security & Governance - LLM Gateway, API Keys & Call Hardening]]", "[[AI Evals & Observability - Cost Tracking & Budgets per Tenant]]"]
---

# Cloudflare - Workers AI & AI Gateway

> [!info] Deep dive of [[Cloudflare]]

> [!abstract] TL;DR
> Two different products. **Workers AI** runs open-weight models on Cloudflare GPUs, billed in Neurons. **AI Gateway** is a proxy in front of any provider (OpenAI, Anthropic, Google, Workers AI) that adds logs, caching, retries, routing and spend controls.
> Remember: the gateway is a control point, not a security boundary for your app. Tenant authorization stays in your code.

## Concept
- **Workers AI**: serverless inference. Model IDs look like `@cf/meta/llama-3.1-8b-instruct`. LLMs, embeddings, speech, image and reranking models.
- **AI Gateway**: one hop between your app and a model provider. You get request logs, token and cost analytics, response caching, retries, fallbacks, guardrails and policies.
- They compose: a Workers AI call can go through a gateway, and a gateway can front third-party models with no Workers code at all.
- Billing paths for third-party models:

| Path | Who holds the provider key | Who bills you |
|---|---|---|
| Unified Billing | Cloudflare | Cloudflare credits/invoice |
| BYOK | You (header or stored secret) | The provider |

## How It Works
```mermaid
flowchart LR
  APP[App: Next.js / n8n / Worker] --> GW[AI Gateway]
  GW --> C{Cache hit?}
  C -->|yes| APP
  C -->|no| P[Policies, guardrails, routing]
  P --> W[Workers AI]
  P --> EXT[OpenAI / Anthropic / Google]
```
1. The request names a gateway (`cf-aig-gateway-id` on the REST API, or `gateway.id` on the binding). Third-party requests without one use the `default` gateway, created on first use.
2. The gateway authenticates the caller. **New gateways require authentication by default** (2026-11-03), and once on it cannot be turned off.
3. Exact-match cache lookup, then policy checks.
4. Upstream call with retries or fallbacks, then the log entry with tokens, cost and latency.

### Endpoints
| Endpoint | Use |
|---|---|
| `api.cloudflare.com/client/v4/accounts/{id}/ai/v1/chat/completions` | Current OpenAI-compatible REST API |
| `.../ai/v1/responses`, `.../ai/v1/messages` | OpenAI Responses and Anthropic Messages shapes |
| `.../ai/run` | Universal run endpoint, including Workers AI models |
| `gateway.ai.cloudflare.com/v1/{account}/{gateway}/compat/...` | **Deprecated** for single-model chat. Still works for existing integrations and `dynamic/{route}` |
| `env.AI.run(...)` binding | From inside a Worker |

## Practical Usage
REST call from any server. Model names are `provider/model`:
```bash
curl "https://api.cloudflare.com/client/v4/accounts/$CF_ACCOUNT_ID/ai/v1/chat/completions" \
  -H "Authorization: Bearer $CF_API_TOKEN" \
  -H "cf-aig-gateway-id: prod-support-bot" \
  -H "cf-aig-metadata: {\"tenant\":\"acme\",\"feature\":\"faq\"}" \
  -H "Content-Type: application/json" \
  -d '{"model":"anthropic/claude-sonnet-5.6","messages":[{"role":"user","content":"Waktu operasi?"}]}'
```
- Token permissions: **Workers AI Read**, or **AI Gateway Run** when the request names a gateway. An AI Gateway-only token without a gateway header returns `401` / code `10000`.
- Check exact model names per endpoint. Cloudflare's own examples spell some differently between pages.

Worker binding with Workers AI and a gateway:
```ts
export default {
  async fetch(req: Request, env: Env): Promise<Response> {
    const { text } = await req.json<{ text: string }>();
    const out = await env.AI.run(
      '@cf/baai/bge-m3',                                   // multilingual embeddings (BM/EN/ZH)
      { text: [text] },
      { gateway: { id: 'prod-support-bot', cacheTtl: 3600 } },
    );
    return Response.json(out);
  },
} satisfies ExportedHandler<Env>;
```

Caching, the wrong way and the right way:
```text
Wrong:  cache a gateway that serves per-customer answers, keyed only on the request body.
        If context is added server-side (outside the gateway request or cache key), two tenants can share an answer.
Right:  skip cache for personalised or tool-using calls (cf-aig-skip-cache: true);
        cache only deterministic public prompts. cf-aig-cache-key replaces the default key, so if you set it,
        use hash(tenantId + model + full request body), never the tenant ID alone.
```

Useful headers:

| Header | Effect |
|---|---|
| `cf-aig-skip-cache` | Bypass the cache for this request |
| `cf-aig-cache-ttl` | TTL in seconds |
| `cf-aig-cache-key` | Custom cache key. **Overrides** the default request-based key |
| `cf-aig-metadata` | JSON tags on the log (up to 10 entries) |
| `cf-aig-collect-log-payload` | `false` logs metadata without storing prompts and responses |
| `cf-aig-provider-order`, `cf-aig-provider-sort` | Steer multi-provider routing |

## Patterns & Anti-patterns
| Pattern | When | Anti-pattern to avoid |
|---|---|---|
| One gateway per app and environment | Separate logs, limits, tokens | One `default` gateway for every client |
| `byok_only` | Contract requires your own provider terms | Silent fallback to Unified Billing |
| Metadata tags for tenant and feature | Cost attribution | Parsing prompts later to guess the tenant |
| Payload logging off for PII routes | WhatsApp, documents, HR | Storing customer messages by default |
| Policies for hard caps | Agent loops, public endpoints | Relying on a monthly invoice to notice |
| App-side fallback plus gateway fallback tested | Critical flows | Assuming the gateway cannot itself be down |

## Performance & Trade-offs
### Workers AI pricing
- **10,000 Neurons/day free** on Free and Paid. Above that: **USD 0.011 per 1,000 Neurons** (Workers Paid). Resets 00:00 UTC. On the Free plan, exceeding it makes further calls fail.

| Model | Input $/M tokens | Output $/M tokens |
|---|---|---|
| `@cf/meta/llama-3.1-8b-instruct` | 0.282 | 0.827 |
| `@cf/meta/llama-3.3-70b-instruct-fp8-fast` | 0.293 | 2.253 |
| `@cf/openai/gpt-oss-20b` | 0.200 | 0.300 |
| `@cf/openai/gpt-oss-120b` | 0.350 | 0.750 |
| `@cf/baai/bge-m3` (embeddings) | 0.012 | — |

- Some frontier open models (for example Kimi, GLM and DeepSeek V4 Pro) need Workers Paid or prepaid credits.
- Free allocation maths: the 8B Llama costs about 25.6k Neurons per million input tokens and 75k per million output. A call with 1k input and 300 output tokens is about 48 Neurons, so roughly **200 calls/day** fit in the free tier.

### Trade-offs
- The gateway adds one network hop and one more dependency. Cloudflare's 2025 outages show the edge can fail globally.
- Caching is **exact match**, so hit rates on chat traffic are usually low. It does not replace provider prompt caching.
- Open models on Workers AI are cheaper to try but weaker than frontier models on tool use and Malay/Manglish nuance. Evaluate before switching.

## Tips & Reminders
> [!tip]
> - Start with the gateway in front of your existing provider. It gives cost and latency data with almost no code change.
> - Use a separate token per app with the narrowest gateway permission, and rotate it like any API key.
> - **In ZP's stack**: point [[n8n]] HTTP nodes and Next.js route handlers at one gateway per client. Tag `tenant` metadata, and turn payload logging off for anything containing customer messages (PDPA).
> - Keep the provider base URL configurable so you can bypass the gateway during an incident.

## Version Notes
| Change | Date |
|---|---|
| New REST API on `api.cloudflare.com` | 2026-05-21 |
| Spend limits launched | 2026-06-05 |
| Access identity in gateway logs, routing, spend controls | 2026-08-05 |
| Workers AI payable with AI Gateway credits | 2026-08-07 |
| `createAI` (Agents SDK) replaces `workers-ai-provider` and `ai-gateway-provider` | 2026-10-21 |
| New gateways authenticated by default | 2026-11-03 |
| Named model pools with ordered fallback or smart routing | 2026-11-04 |
| Multi-provider routing, default-on for new gateways from 2026-12-09 | 2026-12-02 |
| **Policies replace spend limits** (old limits still work) | 2026-12-04 |
| Gateway-scoped API tokens | 2026-12-18 |

## Critical Issues & Gotchas
> [!danger] Prompts and responses are logged
> Gateway logs can hold IC numbers, phone numbers and pasted secrets. Decide retention and payload collection before production, and limit who can open the dashboard.

> [!danger] Multi-provider routing can change where data goes
> On new gateways it is default-on: a request for a model may be served by a different provider that hosts it. For contractual or PDPA residency promises, pin the provider or disable it, and verify in the logs.

> [!warning] Gotchas
> - Old blog code uses the `/compat` URL and `workers-ai-provider`. Both are on the way out.
> - A pooled or fallback alias can answer with a weaker model. Log the model that actually served the request.
> - Spend caps count only models with known pricing. Custom or unlisted models may slip past.
> - Cached responses hide provider behaviour changes during testing. Skip the cache in evals.

## Related
- [[Cloudflare]]
- [[Cloudflare - Workers for Webhooks & Edge APIs]]
- [[LLM APIs & SDKs - Rate Limits, Retries & Provider Fallbacks]]
- [[LLM Security & Governance - LLM Gateway, API Keys & Call Hardening]]
- [[AI Evals & Observability - Cost Tracking & Budgets per Tenant]]

## References
- https://developers.cloudflare.com/workers-ai/platform/pricing/
- https://developers.cloudflare.com/ai-gateway/usage/rest-api/
- https://developers.cloudflare.com/ai-gateway/usage/chat-completion/
- https://developers.cloudflare.com/ai-gateway/changelog/
