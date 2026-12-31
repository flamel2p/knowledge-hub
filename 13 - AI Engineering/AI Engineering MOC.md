---
title: "AI Engineering MOC"
aliases: ["AI Engineering"]
type: moc
domain: ai-engineering
tags: [domain/ai-engineering, type/moc]
status: draft
created: 2026-09-28
updated: 2026-12-31
version_checked: "n/a"
parent: "[[00 - Home]]"
---

# AI Engineering MOC

> [!abstract] Scope
> LLMs, prompting, RAG, agents, MCP, evals, fine-tuning, security & governance.

## Notes
- [[Prompt Engineering]] — context engineering, structure, examples, structured outputs, evals
  - [[Build with AI]] — 11-part prompt playbook series for business tasks
  - [[Prompt Engineering - System Prompts, Few-shot & Prompt Versioning]]
  - [[Prompt Engineering - Long-Context & Structured Reasoning Prompts]]
- [[LLM Fundamentals]] — tokens, context, sampling, reasoning, caching, model landscape
  - [[LLM Fundamentals - Tokens, Context & Sampling]]
  - [[LLM Fundamentals - Model Selection & Routing]]
  - [[LLM Fundamentals - Reasoning Models & Thinking Budgets]]
- [[RAG]] — hybrid retrieval, reranking, contextual retrieval, agentic RAG, tenant isolation
  - [[RAG - Chunking & Retrieval Strategies]]
  - [[RAG - Document Ingestion & PDF Parsing Pipelines]]
  - [[RAG - Evaluation & Answer Grounding]]
  - [[RAG - Multi-Tenant Knowledge Bases & Access Control]]
  - [[RAG - Incremental Sync, Re-Indexing & Knowledge Freshness]]
- [[AI Agents]] — workflows vs agents, tool loops, harness, lethal trifecta
  - [[AI Agents - Tool Calling & Agent Loops]]
  - [[AI Agents - Memory & Context Engineering]]
  - [[AI Agents - Human-in-the-Loop & Approval Workflows]]
  - [[AI Agents - Multi-Agent Orchestration & Subagents]]
  - [[AI Agents - Customer Support Agents for WhatsApp & Messaging]]
  - [[AI Agents - Document Processing & Invoice Extraction]]
  - [[AI Agents - Voice Agents & Phone Automation]]
  - [[AI Agents - Sales & Lead Qualification Agents]]
  - [[AI Agents - Browser & Computer-Use Agents]]
- [[Model Context Protocol]] — MCP 2026-07-28 stateless spec, OAuth 2.1, server security
  - [[Model Context Protocol - Building MCP Servers]]
  - [[Model Context Protocol - Remote Servers, OAuth & Security]]
  - [[Model Context Protocol - MCP Clients & Product Integration]]
  - [[Model Context Protocol - Exposing Client Business Data via MCP]]
- [[LangChain & LangGraph]] — agent framework + stateful graph runtime (1.x)
  - [[LangChain & LangGraph - Graph API, State & Control Flow]]
  - [[LangChain & LangGraph - Agents, Tools & Middleware]]
  - [[LangChain & LangGraph - Persistence, Memory & Human-in-the-Loop]]
  - [[LangChain & LangGraph - Multi-Agent Systems & LangSmith]]
- [[AI Evals & Observability]] — graders (code, LLM-judge, human), RAG/agent metrics, tracing, Langfuse (ClickHouse 2026), PII in traces
  - [[AI Evals & Observability - Eval Datasets & LLM-as-Judge]]
  - [[AI Evals & Observability - Tracing & Production Monitoring with Langfuse]]
  - [[AI Evals & Observability - Cost Tracking & Budgets per Tenant]]
  - [[AI Evals & Observability - Online Evals, User Feedback & A-B Tests]]
- [[Fine-tuning LLMs]] — when (not) to fine-tune, LoRA/QLoRA SFT, DPO, GRPO/RFT, open-weight serving; safety erosion + deprecation risks
  - [[Fine-tuning LLMs - LoRA & QLoRA with Unsloth]]
  - [[Fine-tuning LLMs - Dataset Curation for SFT & DPO]]
  - [[Fine-tuning LLMs - Evaluating & Serving Fine-Tuned Models]]
- [[LLM APIs & SDKs]] — Claude Messages API vs OpenAI vs Gemini: tools, structured outputs, caching, batches; key hygiene + deprecation risk
  - [[LLM APIs & SDKs - Prompt Caching & Cost Optimization]]
  - [[LLM APIs & SDKs - Structured Outputs & Tool Schemas]]
  - [[LLM APIs & SDKs - Batch Processing & Async Workloads]]
  - [[LLM APIs & SDKs - Rate Limits, Retries & Provider Fallbacks]]
  - [[LLM APIs & SDKs - Local & Open-Weight Models with Ollama & vLLM]]
- [[LLM Security & Governance]] — risk tiers T0–T3, trust boundaries, control map, shared responsibility; OWASP LLM Top 10 2026, NIST AI RMF, ISO 42001, EU AI Act delay; EchoLeak + Supabase MCP incidents
  - [[LLM Security & Governance - Prompt Injection & Jailbreak Defense]]
  - [[LLM Security & Governance - Guardrails & Content Moderation]]
  - [[LLM Security & Governance - LLM Gateway, API Keys & Call Hardening]]
  - [[LLM Security & Governance - Verifiable Outputs, Citations & Evidence Chains]]
  - [[LLM Security & Governance - Accuracy Assurance for Critical Workflows]]
  - [[LLM Security & Governance - Audit Trails & Decision Records]]
  - [[LLM Security & Governance - Model Migration, Deprecation & Version Pinning]]
  - [[LLM Security & Governance - Data Privacy, PII & Provider Data Handling]]
  - [[LLM Security & Governance - Regulations, Standards & Platform Policies]]
  - [[LLM Security & Governance - Acceptable Use Policy & Client Contracts]]
  - [[LLM Security & Governance - Red Teaming & Security Testing]]
  - [[LLM Security & Governance - Incident Response & Kill Switches]]

## Planned
_None — all planned overviews are written; queued deep dives are listed under Notes as (planned)._

## Cross-domain Links
- [[00 - Home]]
