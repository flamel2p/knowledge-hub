---
title: "LLM Fundamentals - Reasoning Models & Thinking Budgets"
aliases: [reasoning models, extended thinking, thinking budget, reasoning effort]
type: deep-dive
domain: ai-engineering
tags: [domain/ai-engineering, type/deep-dive, topic/llm, topic/reasoning]
status: draft
created: 2026-12-31
updated: 2026-12-31
version_checked: "Claude thinking/effort API (cached reference 2026-12-10); OpenAI/Gemini via secondary sources — 2026-12"
parent: "[[LLM Fundamentals]]"
related: ["[[LLM Fundamentals - Model Selection & Routing]]", "[[LLM Fundamentals - Tokens, Context & Sampling]]", "[[Prompt Engineering - Long-Context & Structured Reasoning Prompts]]", "[[AI Agents - Tool Calling & Agent Loops]]"]
---

# LLM Fundamentals - Reasoning Models & Thinking Budgets

> [!info] Deep dive of [[LLM Fundamentals]]

> [!abstract] TL;DR
> A reasoning model spends extra output tokens working through a problem before it answers. You steer that with an **effort level**, not a precise token budget.
> Remember: thinking is billed as output, counts against your output cap, and more effort is only worth it when your evals show it.

## Concept
- **Test-time compute**: quality on multi-step tasks (math, code, planning, ambiguous extraction) improves when the model generates intermediate reasoning before committing.
- **Training**: mostly RL on tasks with checkable outcomes, so the model learns to decompose, check and backtrack.
- **Visibility**: APIs hide the raw chain of thought. You get nothing, a summary, or a token count. Do not build logic that depends on reading it.
- **Control has moved**: fixed budgets (`budget_tokens`) gave way to **adaptive thinking** plus **effort** on current Claude models. The model decides how much to think inside the effort you allow.

## How It Works
```mermaid
sequenceDiagram
  participant A as App
  participant M as Model
  A->>M: request (effort, max output)
  M->>M: thinking tokens (hidden or summarized)
  M->>A: tool_use (optional)
  A->>M: tool_result + previous blocks unchanged
  M->>M: more thinking
  M->>A: final answer + usage
```
- The output cap covers **thinking plus visible answer**. A low cap can be consumed entirely by thinking, leaving an empty or cut-off reply.
- **Interleaved thinking**: with tools, the model can think between calls, so each loop iteration has its own thinking cost.
- **Latency**: thinking happens before the first visible token. Users see a long pause unless you stream progress or summaries.

### Controls by provider
| Provider | Control | Where thinking tokens show up |
|---|---|---|
| Claude (current) | `thinking: {type: "adaptive"}` + `output_config.effort` | Billed as output |
| Claude Haiku 4.5 and older | `thinking: {type: "enabled", budget_tokens: N}` | Billed as output |
| OpenAI | `reasoning.effort` | `output_tokens_details.reasoning_tokens` |
| Gemini 2.5 | `thinkingBudget` (token count) | Separate thought-token count |
| Gemini newer | `thinking_level` | Separate thought-token count |

> [!warning] Unverified — check before relying on this
> The OpenAI and Gemini rows come from third-party summaries, not the vendors' docs. Level names and defaults differ by model and change often.

### Claude specifics
From a cached Anthropic API reference dated 2026-12-10, not re-checked on the web.

| Topic | Behaviour |
|---|---|
| Effort values | `low`, `medium`, `high`, `xhigh`, `max` (availability varies by model) |
| Default effort | `medium` on Opus 5.6/5.5, Sonnet 5.6 and Haiku 5.5. `high` on most others |
| `budget_tokens` | 400 error on current Opus, Sonnet 5.x, Haiku 5.5 and Fable. Deprecated on 4.6 |
| Turning thinking off | Not possible on Opus 5.6/5.5, Sonnet 5.6 or Fable. Lower effort instead |
| `display` | Defaults to `omitted` (empty thinking text) on current models. `summarized` returns a summary |
| Sampling params | `temperature`, `top_p`, `top_k` are removed or restricted |
| Forced tool choice | `any` / `tool` return 400 on the newest models. Use `auto` with `strict: true` |

## Practical Usage
Set effort per route and give the cap headroom:
```ts
import Anthropic from '@anthropic-ai/sdk';
const client = new Anthropic();

const stream = client.messages.stream({
  model: 'claude-opus-5-6',
  max_tokens: 64000,                                      // thinking + answer
  thinking: { type: 'adaptive', display: 'summarized' },  // summary for a progress UI
  output_config: { effort: 'medium' },
  messages: [{ role: 'user', content: 'Reconcile these two invoice ledgers: ...' }],
});
const msg = await stream.finalMessage();
if (msg.stop_reason !== 'end_turn') handleStop(msg.stop_reason);  // max_tokens, refusal, ...
console.log(msg.usage.output_tokens);                            // includes thinking
```

The common wrong way:
```ts
// 400 on current models, and a tiny cap would truncate anyway
await client.messages.create({
  model: 'claude-sonnet-5-6',
  max_tokens: 1024,
  thinking: { type: 'enabled', budget_tokens: 800 },
  temperature: 0,
  messages,
});
```

Tool loops must replay the assistant turn exactly:
```ts
messages.push({ role: 'assistant', content: msg.content });  // keep thinking blocks, do not filter or edit
messages.push({ role: 'user', content: toolResults });
```
- Editing earlier turns or thinking blocks can trigger a 400 on models that bind thinking to the conversation. Keep history append-only.

Route table to start from:

| Route | Model tier | Effort |
|---|---|---|
| Intent classification, routing | Small | `low` |
| FAQ / RAG answer | Mid | `low`–`medium` |
| Document extraction with cross-checks | Mid | `medium` |
| Agentic coding, debugging | Top | `high`–`xhigh` |
| One-off hard analysis | Top | `max`, only if measured |

## Patterns & Anti-patterns
| Pattern | When | Anti-pattern to avoid |
|---|---|---|
| Sweep effort on an eval set | Before launch and at each model change | Setting `max` everywhere "to be safe" |
| State the goal and constraints, let it plan | Reasoning models | Micromanaging with "think step by step" scripts |
| Stream with a progress indicator | User-facing chat | Silent 60 s wait and client timeouts |
| Lower effort on a strong model first | Cost pressure | Building a multi-model cascade without measuring |
| Check `stop_reason` | Every call | Treating truncated output as an answer |
| Verify with code or tools | Arithmetic, IDs, totals | Trusting long reasoning as proof |

## Performance & Trade-offs
- **Cost**: `cost = input × input_price + (thinking + answer) × output_price`. Output is commonly 5× input price, so thinking dominates many bills.
- Worked example at Sonnet 5.6 prices (USD 2 / 10 per M): 2k input, 300 answer tokens. With no extra thinking it is about USD 0.007. With 4k thinking tokens it is about USD 0.047, nearly **7×**.
- **Latency**: grows with thinking tokens. Keep interactive routes at low effort and move heavy work to a queue or batch job.
- **Caching**: changing model invalidates the prompt cache. Changing top-level effort mid-conversation invalidates the message cache.
- **Judge per completed task**: a higher effort that finishes in fewer agent turns can be cheaper overall.
- **Diminishing returns**: simple lookups and classification often score the same at `low`.

## Tips & Reminders
> [!tip]
> - Log output tokens per route and alert on sudden growth. A prompt change can double thinking.
> - Set the request timeout for long turns, and use streaming for large `max_tokens`.
> - Put the success criteria in the prompt ("totals must match to the sen"). It helps more than asking for more thinking.
> - **In ZP's stack**: in [[n8n]] flows, keep WhatsApp replies on low effort and send reconciliation or report jobs to a queued worker.

## Version Notes
| Period | Change |
|---|---|
| 2024-09 → | Reasoning models appear; hidden reasoning tokens billed as output |
| 2025 | Fixed thinking budgets with visible or summarized thinking |
| Claude 4.6 | Adaptive thinking introduced; `budget_tokens` deprecated |
| Claude 4.7+ | `budget_tokens` and sampling parameters rejected |
| Claude 5.x | Thinking on by default, omitted display, forced tool choice removed on the newest |

## Critical Issues & Gotchas
> [!danger] Silent cost growth on migration
> Moving to a newer model can turn thinking on by default. The same code then returns longer latency and a larger bill, with no error. Re-baseline tokens and latency before switching production traffic.

> [!danger] Truncation looks like a bad answer
> With a low output cap, thinking can use it all. Parsers then see empty or partial JSON. Fail closed on any stop reason you did not expect.

> [!warning] Gotchas
> - A reasoning summary is not an audit trail. Record inputs, tool calls and outputs instead.
> - Longer reasoning does not fix missing facts. Retrieve them ([[RAG]]).
> - Which models can read a thinking block depends on the model that wrote it. Pass blocks back unchanged.

## Related
- [[LLM Fundamentals]]
- [[LLM Fundamentals - Model Selection & Routing]]
- [[LLM Fundamentals - Tokens, Context & Sampling]]
- [[Prompt Engineering - Long-Context & Structured Reasoning Prompts]]
- [[AI Agents - Tool Calling & Agent Loops]]

## References
- https://platform.claude.com/docs/en/build-with-claude/adaptive-thinking
- https://platform.claude.com/docs/en/build-with-claude/effort
- https://platform.openai.com/docs/guides/reasoning
- https://ai.google.dev/gemini-api/docs/thinking
