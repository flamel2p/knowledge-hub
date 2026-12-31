---
title: "Fine-tuning LLMs - Evaluating & Serving Fine-Tuned Models"
aliases: [serving LoRA adapters, fine-tune evaluation, multi-LoRA serving]
type: deep-dive
domain: ai-engineering
tags: [domain/ai-engineering, type/deep-dive, topic/fine-tuning, topic/serving]
status: draft
created: 2026-12-31
updated: 2026-12-31
version_checked: "vLLM v0.36.0 latest (2026-12-25); stable LoRA docs + advisories — 2026-12"
parent: "[[Fine-tuning LLMs]]"
related: ["[[Fine-tuning LLMs - LoRA & QLoRA with Unsloth]]", "[[LLM APIs & SDKs - Local & Open-Weight Models with Ollama & vLLM]]", "[[AI Evals & Observability - Eval Datasets & LLM-as-Judge]]"]
---

# Fine-tuning LLMs - Evaluating & Serving Fine-Tuned Models

> [!info] Deep dive of [[Fine-tuning LLMs]]

> [!abstract] TL;DR
> A fine-tune ships only if it beats the **best prompted baseline** on a held-out set, at acceptable cost and latency, and still behaves safely.
> Remember: evaluate the exact artifact you serve (merged, quantized, templated), not the training checkpoint.

## Concept
- Training loss measures fit to your examples, not task success.
- Compare at least three systems: base model + good prompt, frontier API + good prompt, and the fine-tune.
- Serving changes outputs: merging, quantization (GPTQ, AWQ, GGUF), chat template, stop tokens and engine version all matter.

| Gate | Question | Example threshold |
|---|---|---|
| Task quality | Field accuracy, F1, schema validity | ≥ frontier baseline − 1 point |
| Slices | BM, EN, Manglish, long inputs, rare classes | No slice drops > 3 points |
| Regression | General instructions, refusals | No new unsafe answers |
| Memorisation | Canary and PII extraction probes | Zero leaks |
| Operations | p95 latency, tokens/s, cost per 1k requests | Cheaper than the baseline |

## How It Works
```mermaid
flowchart LR
  A[Adapter] --> M{Merge or keep LoRA}
  M -->|merge| Q[Merged weights, optionally quantized]
  M -->|adapter| S[vLLM]
  Q --> S
  S --> E[Eval the served endpoint]
  E -->|pass| C[Canary traffic]
  E -->|fail| D[Fix data or template]
  C --> P[Promote or roll back]
```

| Serving shape | Best for | Cost |
|---|---|---|
| Adapter on shared base (multi-LoRA) | Many tasks or tenants, one GPU | Small per-token overhead |
| Merged weights | One task, maximum speed | A full model copy per task |
| Merged + quantized | Small GPU or CPU/edge | Possible quality loss, re-evaluate |
| Hosted fine-tune endpoint | No GPU ops | Provider lock-in and deprecation |

## Practical Usage
Serve a base model with adapters:
```bash
vllm serve Qwen/Qwen3-8B \
  --enable-lora \
  --max-lora-rank 32 \
  --max-loras 4 \
  --lora-modules '{"name":"invoice-v3","path":"/adapters/invoice-v3","base_model_name":"Qwen/Qwen3-8B"}' \
  --api-key "$VLLM_API_KEY" \
  --host 127.0.0.1 --port 8000
```
- Select the adapter with the `model` field (`"invoice-v3"`). The base model name serves without it.
- `--max-lora-rank` must be at least the rank you trained with. Keep it as low as that allows, because it reserves memory.

Evaluate the served endpoint, not a notebook:
```python
import json
from openai import OpenAI

client = OpenAI(base_url="http://127.0.0.1:8000/v1", api_key="...")
cases = [json.loads(l) for l in open("data/test.jsonl")]          # never used in training or tuning

def run(model):
    ok = []
    for c in cases:
        r = client.chat.completions.create(model=model, messages=c["messages"], temperature=0, max_tokens=512,
            extra_body={"chat_template_kwargs": {"enable_thinking": False}})   # match training; Qwen3 thinks by default
        try:
            ok.append(json.loads(r.choices[0].message.content) == c["expected"])
        except (json.JSONDecodeError, TypeError):
            ok.append(False)
    return ok

base, tuned = run("Qwen/Qwen3-8B"), run("invoice-v3")
fixed = sum(t and not b for b, t in zip(base, tuned))
broke = sum(b and not t for b, t in zip(base, tuned))
print(f"base {sum(base)/len(cases):.3f} tuned {sum(tuned)/len(cases):.3f} fixed {fixed} broke {broke}")
```
- Read every case in `broke`. An average gain can hide a serious new failure.
- For a paired comparison use McNemar's test on `fixed` against `broke`, not two independent proportions.

Merge when you want one set of weights:
```python
from peft import PeftModel
from transformers import AutoModelForCausalLM, AutoTokenizer

base = AutoModelForCausalLM.from_pretrained("Qwen/Qwen3-8B", dtype="auto")
merged = PeftModel.from_pretrained(base, "out/invoice-v3").merge_and_unload()
merged.save_pretrained("out/invoice-v3-merged")
AutoTokenizer.from_pretrained("Qwen/Qwen3-8B").save_pretrained("out/invoice-v3-merged")
```
- Merge into the full-precision base, not the 4-bit training copy, then quantize and re-run the eval.

## Patterns & Anti-patterns
| Pattern | When | Anti-pattern to avoid |
|---|---|---|
| Version base + adapter + template + engine together | Every release | "latest" adapter folder overwritten in place |
| Keep the previous adapter loaded | Rollout | Restart-only rollback |
| Route by config, not code | Canary | Hard-coding the adapter name in ten services |
| Fallback to a frontier API | Parse failure, GPU down | Single GPU with no plan |
| Load adapters at startup | Production | Runtime loading on a reachable port |
| Split test set by customer or document | Evaluation | Near-duplicates across train and test |

## Performance & Trade-offs
- **Break-even**: `monthly GPU cost ÷ (API cost per request − self-hosted marginal cost)` gives the requests per month you need. A USD 0.60/h GPU running 24×7 is about **USD 438/month**, so at USD 0.002 saved per request you need about 220k requests.
- **Batching**: vLLM continuous batching raises throughput sharply, but p95 latency rises under load. Load-test at your real concurrency.
- **Context length**: lower `--max-model-len` frees KV-cache memory and allows more parallel requests.
- **Multi-LoRA**: requests for different adapters can share a batch, with extra overhead as rank and adapter count grow.
- **Cold start**: loading a 7–8B model takes tens of seconds or more. Scale-to-zero suits batch work, not chat.

## Tips & Reminders
> [!tip]
> - Write a model card: base model and revision, data version, eval results, known failures, rollback target.
> - Add 20 canary strings to the training audit, then probe the served model for them.
> - Use structured output constraints for JSON even after fine-tuning.
> - **In ZP's stack**: keep vLLM on a private network, reach it from [[n8n]] or the app over Tailscale (bind to the tailnet address or use `tailscale serve`, not just `127.0.0.1`), and rent GPUs by the hour for tests before committing.

## Version Notes
- Latest vLLM release at time of writing: **v0.36.0** (2026-12-25).
- vLLM accepts `--lora-modules` as `name=path` or as JSON with `base_model_name` (needed for model lineage in `/v1/models`).
- Runtime `/v1/load_lora_adapter` and `/v1/unload_lora_adapter` need `VLLM_ALLOW_RUNTIME_LORA_UPDATING=True`.
- Pin the vLLM version. Re-run the eval on every engine, driver or quantization upgrade.

## Critical Issues & Gotchas
> [!danger] Runtime adapter loading is not for production
> vLLM's docs say not to enable it outside an isolated, fully trusted environment. Anyone who reaches the endpoint could load an adapter of their choosing.

> [!danger] Keep vLLM patched and private
> CVE-2025-71379 (ReDoS, including the LoRA utilities) affects 0.6.3 up to but not including 0.9.0. Later 2026 advisories include a chat-template validation bypass (CVE-2026-145037) reported fixed in 0.34.0. Upgrade to at least that, require an API key and never expose the port publicly.

> [!warning] Unverified — check before relying on this
> The 2026 CVE details come from aggregator sites. Confirm against vLLM's GitHub security advisories.

> [!warning] Gotchas
> - A different chat template at serving time silently lowers accuracy.
> - `temperature=0` is not fully deterministic. Repeat borderline cases.
> - Deleting the base model revision upstream can strand an adapter. Keep your own copy.

## Related
- [[Fine-tuning LLMs]]
- [[Fine-tuning LLMs - LoRA & QLoRA with Unsloth]]
- [[Fine-tuning LLMs - Dataset Curation for SFT & DPO]]
- [[LLM APIs & SDKs - Local & Open-Weight Models with Ollama & vLLM]]
- [[AI Evals & Observability - Eval Datasets & LLM-as-Judge]]

## References
- https://docs.vllm.ai/en/stable/features/lora/
- https://docs.vllm.ai/en/stable/serving/openai_compatible_server/
- https://huggingface.co/docs/peft
- https://nvd.nist.gov/vuln/detail/cve-2025-71379
- https://github.com/vllm-project/vllm/security/advisories
