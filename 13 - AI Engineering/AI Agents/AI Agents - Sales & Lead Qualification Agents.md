---
title: AI Agents - Sales & Lead Qualification Agents
aliases: [lead qualification agent, AI SDR, sales agent WhatsApp, BANT qualification, lead scoring AI, appointment setting AI, follow-up automation, speed to lead, sales handoff, AI sales assistant property agents]
type: deep-dive
domain: ai-engineering
tags: [domain/ai-engineering, type/deep-dive, topic/ai-agents, topic/sales, topic/lead-qualification]
status: draft
created: 2026-12-18
updated: 2026-12-18
version_checked: "WhatsApp Business Platform policies (no general-purpose bots; opt-in for marketing) · CRM APIs (HubSpot/Zoho/Pipedrive) · structured outputs for scoring — 2026-12"
parent: "[[AI Agents]]"
related: ["[[AI Agents - Customer Support Agents for WhatsApp & Messaging]]", "[[n8n - CRM Integrations with HubSpot, Zoho & Pipedrive]]", "[[n8n - WhatsApp Flows & Interactive Messages]]", "[[AI Agents - Voice Agents & Phone Automation]]", "[[AI Agents - Human-in-the-Loop & Approval Workflows]]", "[[AI Evals & Observability - Cost Tracking & Budgets per Tenant]]"]
---

# AI Agents - Sales & Lead Qualification Agents

> [!info] Deep dive of [[AI Agents]]

> [!abstract] TL;DR
> SMEs lose leads to **slow replies** (hours, not minutes) and inconsistent qualification. A lead-qualification agent:
> - **responds in seconds** on WhatsApp/web;
> - **asks a few qualifying questions** (need, budget range, timeline, location, decision-maker);
> - **scores** the lead with structured output;
> - **books a call/viewing** or hands off to the right salesperson;
> - **logs everything to the CRM**.
>
> Rules that keep it effective and safe:
> - **narrow script per business** (property, renovation, tuition, clinics), not open chat;
> - **deterministic scoring rules** with the LLM only extracting fields;
> - **fast human handoff** for hot leads;
> - **opt-in and frequency limits** for follow-ups;
> - **no invented prices, availability or promises**.

## Concept
| Stage | Agent role | Output |
|---|---|---|
| First response | Greet, identify intent in < 10 s | Conversation started, source captured |
| Qualification | Ask 3–5 questions conversationally or via a WhatsApp Flow | Structured fields |
| Scoring | Extract fields (LLM) → rules compute score | `hot` / `warm` / `cold` |
| Routing | Assign to salesperson by area/product/availability | CRM owner + notification |
| Booking | Offer slots, confirm | Calendar event + confirmation |
| Follow-up | Reminders/nurture within policy | Template messages with opt-out |
| Learning | Win/loss feedback from CRM | Adjusted rules/prompts |

**Qualification schema example** (property agent):

| Field | Type | Scoring use |
|---|---|---|
| intent | buy / rent / sell / invest | Route to team |
| budget_range_myr | enum ranges | Fit |
| timeline | now / 1–3 m / 3–6 m / > 6 m | Urgency |
| location | area list | Routing |
| financing | cash / loan approved / not yet | Readiness |
| decision_maker | yes / no / joint | Fit |

## How It Works
```mermaid
flowchart LR
  L["Lead: ad click-to-WhatsApp / web form / call"] --> A["Agent: greet + qualify (narrow script)"]
  A --> X["LLM extraction → JSON schema"]
  X --> R{"Rules score"}
  R -->|"hot"| H["Immediate handoff: notify salesperson + book slot"]
  R -->|"warm"| B["Offer booking + scheduled follow-up"]
  R -->|"cold / unqualified"| N["Polite close + nurture (opt-in only)"]
  H & B & N --> CRM[("CRM: contact, deal, score, transcript summary")]
```

## Practical Usage
**Extraction prompt + schema** (LLM extracts, code scores):
```ts
const LeadFields = z.object({
  intent: z.enum(["buy", "rent", "sell", "invest", "unknown"]),
  budget_range_myr: z.enum(["<300k", "300-600k", "600k-1m", ">1m", "unknown"]),
  timeline: z.enum(["now", "1-3m", "3-6m", ">6m", "unknown"]),
  location: z.string().nullable(),
  financing: z.enum(["cash", "loan_approved", "not_yet", "unknown"]),
  decision_maker: z.enum(["yes", "no", "joint", "unknown"]),
});
// system prompt: "Extract only what the customer stated. Use 'unknown' if not stated. Never guess."
```
```ts
export function score(f: z.infer<typeof LeadFields>) {
  let s = 0;
  if (f.timeline === "now") s += 3; else if (f.timeline === "1-3m") s += 2;
  if (f.financing === "cash" || f.financing === "loan_approved") s += 2;
  if (f.decision_maker !== "no") s += 1;
  if (f.budget_range_myr !== "unknown") s += 1;
  return s >= 5 ? "hot" : s >= 3 ? "warm" : "cold";
}
```
**Conversation guardrails** (system prompt excerpt):
```text
You qualify leads for {{business}} ({{vertical}}, {{areas}}). Ask at most one question per message, max 5 questions.
Do not quote prices, availability, discounts or loan approvals; say a consultant will confirm.
If the customer asks for a human, or is upset, call handoff(). If out of scope, politely decline.
Language: match the customer (BM/EN/中文). Keep messages under 60 words.
```
**Routing + CRM** (n8n after scoring):
```text
hot  → assign by area round-robin → Telegram ping to salesperson with summary → CRM deal stage "Qualified"
warm → send booking WhatsApp Flow → CRM stage "Nurture" → follow-up template in 2 days if no booking
cold → CRM stage "Unqualified" (reason) → no further messages unless opted into newsletter
```
**Wrong way**:
```text
❌ LLM decides "hot/cold" with no rules              → inconsistent, unexplainable routing
❌ Agent quotes prices/loan eligibility               → legal/commercial liability, angry customers
❌ Daily follow-up blasts to every lead               → WhatsApp quality rating drops, number restricted
❌ Salesperson notified with no context               → re-asks the same questions; lead annoyed
```

## Patterns & Anti-patterns
| Pattern | When | Anti-pattern to avoid |
|---|---|---|
| LLM extracts, rules score | All qualification | Opaque LLM judgments |
| WhatsApp Flow for structured questions | Multi-field qualification | 10-message interrogations ([[n8n - WhatsApp Flows & Interactive Messages]]) |
| Instant handoff for hot leads with summary | High-value deals | Bot nurturing hot leads for days |
| Opt-in, capped follow-ups (templates) | Nurture | Spammy sequences |
| CRM as system of record | Sales teams | Leads living only in chat |
| Weekly win/loss review → adjust rules | Improvement | Static scoring forever |

## Performance & Trade-offs
- **Speed-to-lead** is the main value: replying in seconds vs hours often matters more than sophisticated AI. Even a simple qualifier beats a perfect agent that answers slowly.
- **Conversational vs form-based**: natural chat feels personal but costs tokens and varies. WhatsApp Flows are fast and structured. Combine: chat to open, Flow to capture.
- **Cost**: small/fast models for extraction, with short context. Track cost per qualified lead ([[AI Evals & Observability - Cost Tracking & Budgets per Tenant]]).
- **Voice**: for call-heavy verticals, the same qualification runs on a voice agent, with WhatsApp confirmation ([[AI Agents - Voice Agents & Phone Automation]]).

## Tips & Reminders
> [!tip] In ZP's stack
> - **Best-fit verticals**: property agents/developers, renovation/interior design, car dealers, tuition centres, aesthetic clinics. High lead volume from Facebook/Instagram click-to-WhatsApp ads, and slow manual follow-up.
> - **Measure**: response time, qualification rate, booking rate, show-up rate, cost per qualified lead. Report monthly to justify the retainer.
> - **Stack**: WhatsApp Cloud API → n8n/agent service → CRM (HubSpot/Zoho/Pipedrive) → Telegram/inbox for salespeople ([[n8n - CRM Integrations with HubSpot, Zoho & Pipedrive]]).

- Capture ad source/UTM (click-to-WhatsApp referral data) for ROI attribution.
- Respect quiet hours (e.g. no follow-ups 10 pm–8 am MYT).
- Let salespeople override scores, and feed overrides back into rules.
- Keep transcripts summarized in CRM, with full logs retained per policy.

## Version Notes
| Date | Change relevant here |
|---|---|
| 2024–25 | Click-to-WhatsApp ads + Cloud API make instant AI replies common |
| 2025-07 | WhatsApp per-message pricing (marketing vs utility templates matter for follow-ups) |
| 2026-01 | WhatsApp bars general-purpose AI assistants. Business-specific sales/support bots allowed ([[AI Agents - Customer Support Agents for WhatsApp & Messaging]]) |

> [!warning] Unverified — check before relying on this
> Current WhatsApp template category pricing in Malaysia, click-to-WhatsApp referral payload fields, and marketing-message frequency limits weren't verified this run.

## Critical Issues & Gotchas
> [!danger] Promises the business can't keep
> An agent stating prices, unit availability, loan eligibility, guaranteed returns (property investment) or medical outcomes (aesthetics) creates legal exposure and misleading-advertising risk. Ground answers in approved content, forbid commitments in the prompt and output checks, and hand off anything financial or medical to licensed staff ([[AI Agents - Human-in-the-Loop & Approval Workflows]]).

> [!danger] Over-messaging gets the number restricted
> Aggressive follow-up sequences, messaging without opt-in, or many users blocking/reporting the number lower WhatsApp quality ratings and can restrict sending. That can shut down the client's sales channel. Get explicit opt-in for marketing, cap follow-ups (e.g. 2), honour opt-outs instantly, and monitor quality rating.

- **Duplicate leads** across ads, forms and calls. Dedupe by normalized phone in the CRM.
- **Language switching** mid-conversation. Keep extraction robust to BM/EN/ZH mixes.
- **PDPA**: consent and purpose notices for storing lead data and using it for follow-ups.
- **Agent loops** on unclear answers. Cap questions and hand off.

## Related
- [[AI Agents]]
- [[AI Agents - Customer Support Agents for WhatsApp & Messaging]] — shared channel and guardrails
- [[n8n - CRM Integrations with HubSpot, Zoho & Pipedrive]] — CRM sync
- [[n8n - WhatsApp Flows & Interactive Messages]] — structured qualification forms
- [[AI Agents - Voice Agents & Phone Automation]] — phone-based qualification
- [[AI Agents - Human-in-the-Loop & Approval Workflows]] — handoff design

## References
- https://developers.facebook.com/docs/whatsapp/cloud-api
- https://business.whatsapp.com/policy
- https://developers.hubspot.com/docs/api/crm/deals
- https://www.zoho.com/crm/developer/docs/api/v6/
- https://developers.facebook.com/docs/whatsapp/pricing
