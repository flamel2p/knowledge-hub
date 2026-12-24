---
title: AI Agents - Browser & Computer-Use Agents
aliases: [Computer use, Browser agents, Computer-use agents, CUA, Web agents, GUI agents, Browser automation agents]
type: deep-dive
domain: ai-engineering
tags: [domain/ai-engineering, type/deep-dive, topic/agents, topic/computer-use, topic/browser-automation]
status: draft
created: 2026-12-24
updated: 2026-12-24
version_checked: "Claude computer_toolset_20260801 / browser_toolset_20260801, Playwright MCP 0.0.8x, Stagehand v3–v4 — 2026-12"
parent: "[[AI Agents]]"
related: ["[[AI Agents - Tool Calling & Agent Loops]]", "[[Model Context Protocol]]", "[[AI Agents - Human-in-the-Loop & Approval Workflows]]", "[[LLM Security & Governance - Prompt Injection & Jailbreak Defense]]", "[[AI Evals & Observability]]", "[[n8n - AI Agent Nodes & LLM Workflows]]"]
---

# AI Agents - Browser & Computer-Use Agents

> [!info] Deep dive of [[AI Agents]]

> [!abstract] TL;DR
> Browser/computer-use agents run the normal tool loop, but the tools are **observe** (screenshot, accessibility tree, DOM) and **act** (click, type, navigate). There are two families: **structured** agents read the DOM or accessibility tree and act on element refs. They're cheaper, faster and more reliable. **Pixel** agents read screenshots and click coordinates. They work on anything, including desktop apps, canvas and remote VMs, but cost more per step and fail more often.
> Rule of thumb: **API > deterministic Playwright script > structured LLM agent > pixel agent.** Every page the agent reads is untrusted input. Run it in a sandboxed browser with no real credentials and put human confirmation on any irreversible action.

## Concept
| Family | Observation | Action target | Examples | Best for |
|---|---|---|---|---|
| DOM / accessibility-tree | Pruned a11y snapshot (role, name, ref) or simplified DOM | Element ref / selector | Playwright MCP (snapshot mode), browser-use, Stagehand `act/observe`, Claude `browser_toolset_20260801` | Web apps, forms, data extraction |
| Screenshot / pixel ("computer use") | Screenshot (+ optional zoom) | `(x, y)` coordinates, keystrokes | Claude `computer_toolset_20260801`, OpenAI computer tool / CUA, UI-TARS-style open models | Desktop apps, canvas/WebGL, legacy UIs, remote desktops |
| Hybrid | a11y tree first, screenshot when the tree is useless | Ref, falling back to coordinates | Stagehand agent, browser-use with vision, Playwright MCP `--caps vision` | Real-world sites with messy markup |
| Deterministic + LLM fallback | None (script), LLM only on failure | Selectors | Playwright script + `act("…")` self-heal | Known, repeated flows (90% of production) |

- **Lineage**:
  - Anthropic computer use beta, Oct 2024 (`computer_20241022`).
  - OpenAI Operator / CUA model, Jan 2025. Responses API `computer-use-preview` followed in Mar 2025.
  - Claude for Chrome preview and ChatGPT agent (Operator merged into it), mid-2025.
  - Agentic browsers (Comet, Atlas), 2025.
  - GA toolsets with batch actions, 2026.
- **Hosted browsers** remove the infra burden: Browserbase, Steel, Hyperbrowser, Browserless, Anchor, and Cloudflare Browser Rendering (Playwright GA Sep 2025, Stagehand beta). They provide CDP endpoints, session recording, proxies, stealth/CAPTCHA add-ons and per-minute billing.

## How It Works

```mermaid
flowchart LR
  G[Goal + constraints] --> O[Observe: a11y snapshot / screenshot]
  O --> M[Model picks action batch]
  M --> P{Policy gate: domain allowlist, risky action?}
  P -- blocked --> H[Human confirm / abort]
  P -- ok --> A[Executor: Playwright / xdotool / CDP]
  A --> V[Verify: new snapshot, URL, DOM assert]
  V -->|not done| O
  V -->|done| R[Structured result + trace]
  H --> A
```

1. **Observe**: snapshot the page. A typical a11y snapshot of a pruned page is 1–5K tokens. A screenshot is ~1–2.5K image tokens depending on resolution.
2. **Decide**: the model emits one or more member tool calls. Current Claude toolsets batch several actions per turn, for example `left_click` + `type` + `key`.
3. **Gate**: your harness checks each action against the policy (domain allowlist, purchase/submit/delete patterns) **before** executing.
4. **Act**: the executor runs actions in order. On the first failure it returns `is_error` and skips the rest.
5. **Verify**: take a fresh observation, and assert on state (URL, element text, network response). Never trust the model's "Done".
6. **Budget**: cap steps, wall-clock time and cost. Detect loops (same action + same observation hash ×3 → abort).

**Claude toolset protocol (2026)**:
- Declare `{"type": "computer_toolset_20260801"}` or `{"type": "browser_toolset_20260801"}`. The entry has no `name` and no beta header.
- Each call is a `tool_use` whose `name` is the member (`screenshot`, `left_click`, `navigate`, `read_page`, `zoom` …) and which carries `toolset_name`.
- Every `tool_result` must echo `toolset_name`. Only `screenshot`/`zoom` results need an image. `"OK"` is enough for the rest.

## Practical Usage

### Claude computer toolset loop (Python, self-hosted VM/container)
```python
import anthropic
client = anthropic.Anthropic()
TOOLS = [{"type": "computer_toolset_20260801", "configs": {"zoom": {"enabled": True}}}]

def run(goal: str, max_steps: int = 40):
    messages = [{"role": "user", "content": goal}]
    for _ in range(max_steps):
        res = client.messages.create(model="claude-opus-5-6", max_tokens=16000,
                                     tools=TOOLS, messages=messages)
        messages.append({"role": "assistant", "content": res.content})   # keep all blocks
        if res.stop_reason != "tool_use":
            return res
        results, failed = [], False
        for b in (x for x in res.content if x.type == "tool_use"):
            if failed:   # answer every call, even skipped ones
                results.append({"type": "tool_result", "tool_use_id": b.id,
                                "toolset_name": "computer", "is_error": True,
                                "content": "Skipped: earlier action failed."})
                continue
            if not policy_allows(b.name, b.input):           # allowlist / risky-action gate
                failed = True
                results.append({"type": "tool_result", "tool_use_id": b.id,
                                "toolset_name": "computer", "is_error": True,
                                "content": "Blocked by policy. Ask the user."})
                continue
            out = execute(b.name, b.input)                    # xdotool / Playwright in the sandbox
            results.append({"type": "tool_result", "tool_use_id": b.id,
                            "toolset_name": "computer", "content": out})  # image block or "OK"
        messages.append({"role": "user", "content": results})
    raise RuntimeError("step budget exceeded")
```
- Before toolset launch, the shape was a single `{"type": "computer_20251124", "name": "computer", "display_width_px": …}` tool with beta `computer-use-2025-11-24` and actions in `input.action`. That shape now returns a 400 on newer models (see Version Notes).
- Python/TS SDKs ship beta computer/browser toolset helper classes that parse actions and build results. Prefer them over hand-rolled parsing.
- Send screenshots already resized to the model's limits (1080p is the documented sweet spot, 720p/1366×768 to save cost). Toolsets **reject** oversized images rather than downscaling, so scale coordinates back yourself.

### Playwright MCP (structured, works with any MCP client)
```bash
# Claude Code / any MCP client — a11y-snapshot mode by default
claude mcp add playwright npx @playwright/mcp@latest
# Server mode for n8n or remote clients, isolated profile, origin allowlist
npx @playwright/mcp@latest --headless --isolated --port 8931 \
  --allowed-origins "https://portal.example.com;https://sso.example.com"
```
> [!warning] Unverified — check before relying on this
> Flag names (`--isolated`, `--allowed-origins`, `--caps vision`) change between 0.0.x releases. Run `npx @playwright/mcp@latest --help`. A Dec 2026 release (0.0.87, single source) reportedly added per-action change summaries and needs Playwright Extension ≥ 0.7.0.

### Deterministic first, LLM fallback (TypeScript, Stagehand-style)
```ts
// Known flow: plain Playwright selectors. LLM only when a step breaks.
async function clickOrHeal(page: Page, selector: string, intent: string) {
  try {
    await page.locator(selector).click({ timeout: 5_000 });
  } catch (e) {
    console.warn("[rpa:heal]", (e as Error).name, (e as Error).message);
    await stagehand.act(intent);            // e.g. "click the 'Download invoice' button"
    metrics.increment("selector_healed", { selector }); // alert → fix the script, don't live on heals
  }
}
await page.goto("https://portal.example.com/invoices");
await clickOrHeal(page, "button[data-test=download]", "click the Download invoice button");
const rows = await stagehand.extract({ instruction: "invoice rows", schema: InvoiceRows }); // Zod schema
```
> [!warning] Unverified — check before relying on this
> Stagehand v3 exposes `act/extract/observe/agent` on the instance (CDP-native, no hard Playwright dependency). A v4 ("SDK for browser agents": context management, self-healing, iframes) is announced, but its API diff and date weren't verified. browser-use (Python) changes its `Agent`/LLM wrapper imports often, so pin the version.

## Patterns & Anti-patterns
| Pattern | When | Anti-pattern to avoid |
|---|---|---|
| Use the site's API / export / webhook | Always check first | Agent clicking through a UI that has a REST API |
| Record once → Playwright script, LLM heals | Repeated flows (daily portal downloads) | Full LLM agent re-planning the same 12 clicks every run |
| a11y tree first, screenshot for canvas/visual checks | Web tasks | Screenshot-only on a normal HTML form (3–5× tokens, coordinate misses) |
| Fresh, isolated browser profile per task | Untrusted sites | Agent running in your daily Chrome with all sessions logged in |
| Scoped test accounts / short-lived tokens via the harness | Auth needed | Passwords in the prompt or typed by the model from memory |
| Domain allowlist enforced in the executor/proxy | Every agent | "Only visit example.com" in the system prompt alone |
| Human confirm on submit/pay/send/delete | Irreversible actions | Auto-checkout "because the eval passed" |
| Structured output schema for the final answer | Extraction | Parsing the agent's prose |
| Context editing: drop old screenshots | Runs > 15 steps | Keeping 40 screenshots in history |

## Performance & Trade-offs
| Metric | Structured (a11y) agent | Pixel computer-use agent | Deterministic script |
|---|---|---|---|
| Latency / step | ~2–6 s | ~3–10 s (bigger inputs, thinking) | ~50–500 ms |
| Tokens / step (obs) | 1–5K text | 1–2.5K per screenshot + history | 0 |
| Typical task cost (20–40 steps, frontier model) | ~$0.05–0.50 | ~$0.20–3 without context editing | ~$0 |
| Reliability on known flow | High | Medium | Highest (until the UI changes) |
| Works on desktop/canvas | No | Yes | Partly (no canvas semantics) |

> [!warning] Unverified — check before relying on this
> Cost and latency ranges are order-of-magnitude estimates (Opus 5.6 at $4/$20 per MTok, no caching). Measure on your own traces.

- History re-send makes cost ~quadratic in steps. Mitigate with prompt caching, clearing old tool results (`clear_tool_uses_20250919`), smaller screenshots, and a cheaper model for routine steps.
- Batch actions (several per turn) cut round-trips 2–4× on form-filling.
- Hosted browsers bill per browser-minute plus proxy GB. Long "thinking" turns keep the session (and the meter) open.
- **Benchmarks**:
  - **WebArena**: 812 tasks on self-hosted clones (shop, GitLab, Reddit, CMS, maps).
  - **VisualWebArena**: visual web tasks.
  - **OSWorld / OSWorld-Verified**: 369 real desktop tasks across Ubuntu/Windows apps. The human baseline is ~72%.
  - **WebVoyager / Mind2Web**: live websites.
  - **BrowseComp**: hard web research.
  - Frontier scores moved from ~15% (2024) to the high-60s/70s+% on OSWorld-Verified by 2026. Leaderboards change monthly.
  > [!warning] Unverified — check before relying on this
  > Current SOTA figures weren't verified this run. Check os-world.github.io and each vendor's model card.

## Tips & Reminders
> [!tip]
> - Build an eval suite of 20–50 of *your* tasks against a staging site. Score the final state (DB row, file downloaded), not the transcript. Public benchmarks won't predict your portal.
> - Log every step: action, target, URL, screenshot hash, latency, tokens. Store session recordings (Browserbase/Playwright trace) for post-mortems.
> - Set viewport and locale explicitly (`1280×800`, `en-MY`, `Asia/Kuala_Lumpur`) for reproducible coordinates and date formats.
> - Prefer `read_page`/snapshot for reading and screenshots only to *verify* visual state.
> - Respect ToS and robots. Many sites forbid automated access. CAPTCHA-solving services and "stealth" fingerprinting can breach ToS and anti-circumvention law. Escalate to a human or use an official API instead.
> - **In ZP's stack**:
>   - Run Playwright MCP (or a browser-use worker) as a separate Coolify service on an internal Docker network. Only n8n can reach it. Egress goes through a proxy with a domain allowlist.
>   - In n8n, use AI Agent node → **MCP Client Tool** node → `http://playwright-mcp:8931` (MCP over SSE/streamable HTTP).
>   - Use a Wait/approval step (Telegram/WhatsApp button) before any submit. Write results to Supabase.
>   - For recurring portal scrapes, write a plain Playwright script in an n8n Execute Command/Code worker and call the LLM only on failure.

## Version Notes
| Change | When | Impact |
|---|---|---|
| `computer_20241022` + beta `computer-use-2024-10-22` (Claude 3.5 Sonnet) | 2024-10 | First vendor computer-use API. Bundled `bash`/`text_editor` tools |
| OpenAI Operator (CUA model); Responses API `computer_use_preview` tool | 2025-01 / 2025-03 | Pixel agent in ChatGPT and API |
| `computer_20250124` (beta `computer-use-2025-01-24`) | 2025-01 | More actions (scroll, hold_key, triple_click, wait). Not accepted on 5.5+ models anywhere |
| ChatGPT agent (Operator merged); Claude for Chrome preview; agentic browsers (Comet, Atlas) | 2025-07 → 10 | Consumer browser agents. Injection becomes mainstream risk |
| `computer_20251124` (beta `computer-use-2025-11-24`) | 2025-11 | Adds `zoom`. Still used on Bedrock and older models (Opus 5, Sonnet 5, Sonnet 4.6) |
| `computer_toolset_20260801` and `browser_toolset_20260801` (GA, no beta) | 2026-08 | 17 member tools, batch actions, `toolset_name` echo, no display dims, oversized screenshots rejected. Browser toolset on Opus 4.8+, Sonnet 5+, Haiku 5.5, Fable. Not in Managed Agents |
| Claude Opus 5.5/5.6, Sonnet 5.5/5.6, Fable 5.2: `computer_20251124` → 400 | 2026 | Must migrate to toolset (Opus 5.6/Sonnet 5.6 even on Bedrock) |
| OpenAI computer tool on GPT-5.x models; SDK browser/desktop drivers | 2026 | `computer-use-preview` model naming being superseded |

> [!warning] Unverified — check before relying on this
> OpenAI's current computer-use model IDs (docs examples show `gpt-5.6`) and the status of Operator/ChatGPT agent weren't confirmed. Check the model's "Tools" section in OpenAI's docs.

## Critical Issues & Gotchas
> [!danger] Indirect prompt injection from web content
> Every page, PDF, email, calendar invite and even pixel-level text in a screenshot is attacker-controllable input.
> - **Brave (2025)** showed Comet obeying hidden page text and "unseeable" instructions in screenshots.
> - **Zenity's PleaseFix (Mar 2026)** hijacked agentic browsers through a calendar invite.
> - **Black Hat USA 2026**: every AI browser analysed (Comet, Atlas, Opera's) was injectable.
>
> Unverified — check before relying on this: the 2026 Zenity and Black Hat items had no first-hand source this run.
>
> There is no model-side fix. Controls must live in the harness: isolated profile, no ambient sessions, executor-enforced allowlist, no data exfil channels, confirmation on side effects (see [[LLM Security & Governance - Prompt Injection & Jailbreak Defense]]).

> [!danger] Logged-in browser = lethal trifecta
> An agent in a browser with your Gmail/bank/Supabase-dashboard sessions combines private data, untrusted content and outbound actions. Use throwaway profiles, scoped test accounts and secrets injected by the harness (never visible to the model). Don't enable `javascript_exec`, `file_upload`, `read_network` or similar powerful members unless needed.

> [!danger] Purchases and irreversible submits
> Agents misclick, double-submit after a timeout, or "complete" checkout with wrong quantities. Require human confirmation via [[AI Agents - Human-in-the-Loop & Approval Workflows|approval workflows]] for pay/send/delete/submit. Use idempotency on your own endpoints and spend-limited virtual cards for any payment.

> [!warning] Gotchas
> - Spoofed UI: malicious extensions or pages can draw fake agent sidebars and dialogs (SquareX vs Comet/Atlas, 2025). Pin the extension set in agent profiles.
> - Coordinates drift if you downscale screenshots and forget to map back, or if the DPI/zoom differs between screenshot and executor.
> - SPA timing: act → observe too fast and you capture the old state. Wait for network idle or a target element, not `sleep(2)`.
> - Shadow DOM, iframes, canvas and virtualised lists are often missing from a11y snapshots. Fall back to screenshot + zoom.
> - Cookie banners, MFA prompts and CAPTCHAs stall agents. Detect them and hand off to a human. Don't solve them.
> - Running computer use outside a VM/container gives the model your whole desktop. Always sandbox (minimal-privilege VM, no host mounts).

## Related
- [[AI Agents]]
- [[AI Agents - Tool Calling & Agent Loops]] — the base loop, tool_result invariants, budgets
- [[AI Agents - Human-in-the-Loop & Approval Workflows]] — confirmation before submit/pay
- [[Model Context Protocol]] — Playwright MCP / Browserbase MCP as tool servers
- [[LLM Security & Governance - Prompt Injection & Jailbreak Defense]] — injection defense for web-reading agents
- [[AI Evals & Observability]] — trajectory/state evals, tracing
- [[n8n - AI Agent Nodes & LLM Workflows]] — MCP Client Tool + approval steps
- [[AI Agents - Document Processing & Invoice Extraction]] — downstream of portal downloads

## References
- Anthropic computer use tool: https://platform.claude.com/docs/en/agents-and-tools/tool-use/computer-use-tool
- Anthropic browser use tool: https://platform.claude.com/docs/en/agents-and-tools/tool-use/browser-use-tool
- OpenAI computer use guide: https://developers.openai.com/api/docs/guides/tools-computer-use
- Playwright MCP: https://github.com/microsoft/playwright-mcp
- Stagehand v4 changelog: https://browserbase.com/changelog/stagehand-v4
- browser-use: https://github.com/browser-use/browser-use
- Cloudflare Browser Rendering (Playwright GA, Stagehand): https://developers.cloudflare.com/changelog/2025-09-25-br-playwright-ga-stagehand-limits
- Brave, Comet prompt injection: https://brave.com/blog/comet-prompt-injection/ · https://brave.com/blog/unseeable-prompt-injections/
- Dark Reading, No perfect fix for AI browser injection: https://www.darkreading.com/application-security/no-perfect-fix-ai-browser-prompt-injection-flaws
- WebArena: https://webarena.dev/ · OSWorld: https://os-world.github.io/
