# Task Queue

Last run: 2027-01-02 (T461)

> Loop rules live in CLAUDE.md §8. Each run takes the **first** unchecked `- [ ] T###` line (skip lines containing ⚠️), completes it, ticks it with ` | ✅ YYYY-MM-DD`, commits, pushes to main, and stops. No wikilinks in this file.
> Line format: `- [ ] T### | type | Topic | path` · types: overview, deep-dive, moc, maint, replenish
> ZP can reorder, insert or delete lines anytime; new tasks take the next free T### number.

## Queue

### Priority — Requested 2026-09-29 (LangChain before LCAE exam 2026-10-05, then auth)

- [x] T056 | overview | LangChain & LangGraph | 13 - AI Engineering/LangChain & LangGraph/LangChain & LangGraph.md | ✅ 2026-10-01
- [x] T105 | deep-dive | LangChain & LangGraph - Graph API, State & Control Flow | 13 - AI Engineering/LangChain & LangGraph/LangChain & LangGraph - Graph API, State & Control Flow.md | ✅ 2026-10-02
- [x] T106 | deep-dive | LangChain & LangGraph - Agents, Tools & Middleware | 13 - AI Engineering/LangChain & LangGraph/LangChain & LangGraph - Agents, Tools & Middleware.md | ✅ 2026-10-02
- [x] T107 | deep-dive | LangChain & LangGraph - Persistence, Memory & Human-in-the-Loop | 13 - AI Engineering/LangChain & LangGraph/LangChain & LangGraph - Persistence, Memory & Human-in-the-Loop.md | ✅ 2026-10-02
- [x] T108 | deep-dive | LangChain & LangGraph - Multi-Agent Systems & LangSmith | 13 - AI Engineering/LangChain & LangGraph/LangChain & LangGraph - Multi-Agent Systems & LangSmith.md | ✅ 2026-10-02
- [x] T109 | overview | JWT | 10 - Security/JWT/JWT.md | ✅ 2026-10-02
- [x] T110 | overview | OAuth 2.0 & OIDC | 10 - Security/OAuth 2.0 & OIDC/OAuth 2.0 & OIDC.md | ✅ 2026-10-02

### Priority — Requested 2026-10-07 (Flutter / Dart, from interview question bank)

- [x] T111 | deep-dive | Dart - Async, Streams & Isolates | 01 - Languages/Dart/Dart - Async, Streams & Isolates.md | ✅ 2026-10-07
- [x] T112 | reference | Flutter - Interview Questions | 03 - Mobile/Flutter/Flutter - Interview Questions.md | ✅ 2026-10-07
- [x] T094 | deep-dive | Flutter - Rendering & Widget Lifecycle | 03 - Mobile/Flutter/Flutter - Rendering & Widget Lifecycle.md | ✅ 2026-10-08
- [x] T093 | deep-dive | Flutter - State Management | 03 - Mobile/Flutter/Flutter - State Management.md | ✅ 2026-10-08
- [x] T113 | deep-dive | Dart - Type System, Null Safety & Mixins | 01 - Languages/Dart/Dart - Type System, Null Safety & Mixins.md | ✅ 2026-10-08
- [x] T114 | deep-dive | Dart - VM, Compilation & Garbage Collection | 01 - Languages/Dart/Dart - VM, Compilation & Garbage Collection.md | ✅ 2026-10-08
- [x] T115 | deep-dive | Flutter - Performance & DevTools | 03 - Mobile/Flutter/Flutter - Performance & DevTools.md | ✅ 2026-10-08
- [x] T116 | deep-dive | Flutter - Build, Release & Store Compliance | 03 - Mobile/Flutter/Flutter - Build, Release & Store Compliance.md | ✅ 2026-10-08
- [x] T117 | deep-dive | Flutter - Platform Channels & FFI | 03 - Mobile/Flutter/Flutter - Platform Channels & FFI.md | ✅ 2026-10-08
- [x] T118 | deep-dive | Flutter - Testing | 03 - Mobile/Flutter/Flutter - Testing.md | ✅ 2026-10-08
- [x] T119 | deep-dive | Flutter - Navigation & Routing | 03 - Mobile/Flutter/Flutter - Navigation & Routing.md | ✅ 2026-10-08
- [x] T120 | deep-dive | Flutter - Offline Storage & Sync | 03 - Mobile/Flutter/Flutter - Offline Storage & Sync.md | ✅ 2026-10-08

### Priority — Requested 2026-10-13 (backend interview question bank)

- [x] T121 | reference | Backend Interview Questions | 04 - Backend/Backend Interview Questions/Backend Interview Questions.md | ✅ 2026-10-13
- [x] T122 | reference | Spring Boot - Interview Questions | 04 - Backend/Spring Boot/Spring Boot - Interview Questions.md | ✅ 2026-10-14
- [x] T123 | reference | Redis - Interview Questions | 05 - Databases/Redis/Redis - Interview Questions.md | ✅ 2026-10-14
- [x] T124 | reference | NoSQL - Interview Questions | 05 - Databases/NoSQL/NoSQL - Interview Questions.md | ✅ 2026-10-14
- [x] T125 | reference | Authentication & Authorization - Interview Questions | 10 - Security/Authentication & Authorization/Authentication & Authorization - Interview Questions.md | ✅ 2026-10-14
- [x] T126 | reference | Design Patterns - Interview Questions | 11 - CS Fundamentals/Design Patterns/Design Patterns - Interview Questions.md | ✅ 2026-10-14
- [x] T127 | reference | System Design - Interview Questions | 11 - CS Fundamentals/System Design/System Design - Interview Questions.md | ✅ 2026-10-14

### Priority — Requested 2026-11-27 (LLM security & governance series: attacks, guardrails, call hardening, verifiable evidence, model migration, compliance)

- [x] T392 | overview | LLM Security & Governance | 13 - AI Engineering/LLM Security & Governance/LLM Security & Governance.md | ✅ 2026-11-28
- [x] T393 | deep-dive | LLM Security & Governance - Prompt Injection & Jailbreak Defense | 13 - AI Engineering/LLM Security & Governance/LLM Security & Governance - Prompt Injection & Jailbreak Defense.md | ✅ 2026-11-28
- [x] T394 | deep-dive | LLM Security & Governance - Guardrails & Content Moderation | 13 - AI Engineering/LLM Security & Governance/LLM Security & Governance - Guardrails & Content Moderation.md | ✅ 2026-11-28
- [x] T395 | deep-dive | LLM Security & Governance - LLM Gateway, API Keys & Call Hardening | 13 - AI Engineering/LLM Security & Governance/LLM Security & Governance - LLM Gateway, API Keys & Call Hardening.md | ✅ 2026-11-28
- [x] T396 | deep-dive | LLM Security & Governance - Verifiable Outputs, Citations & Evidence Chains | 13 - AI Engineering/LLM Security & Governance/LLM Security & Governance - Verifiable Outputs, Citations & Evidence Chains.md | ✅ 2026-11-28
- [x] T397 | deep-dive | LLM Security & Governance - Accuracy Assurance for Critical Workflows | 13 - AI Engineering/LLM Security & Governance/LLM Security & Governance - Accuracy Assurance for Critical Workflows.md | ✅ 2026-11-28
- [x] T398 | deep-dive | LLM Security & Governance - Audit Trails & Decision Records | 13 - AI Engineering/LLM Security & Governance/LLM Security & Governance - Audit Trails & Decision Records.md | ✅ 2026-11-28
- [x] T399 | deep-dive | LLM Security & Governance - Model Migration, Deprecation & Version Pinning | 13 - AI Engineering/LLM Security & Governance/LLM Security & Governance - Model Migration, Deprecation & Version Pinning.md | ✅ 2026-11-28
- [x] T400 | deep-dive | LLM Security & Governance - Data Privacy, PII & Provider Data Handling | 13 - AI Engineering/LLM Security & Governance/LLM Security & Governance - Data Privacy, PII & Provider Data Handling.md | ✅ 2026-11-28
- [x] T401 | deep-dive | LLM Security & Governance - Regulations, Standards & Platform Policies | 13 - AI Engineering/LLM Security & Governance/LLM Security & Governance - Regulations, Standards & Platform Policies.md | ✅ 2026-11-28
- [x] T402 | deep-dive | LLM Security & Governance - Acceptable Use Policy & Client Contracts | 13 - AI Engineering/LLM Security & Governance/LLM Security & Governance - Acceptable Use Policy & Client Contracts.md | ✅ 2026-11-28
- [x] T403 | deep-dive | LLM Security & Governance - Red Teaming & Security Testing | 13 - AI Engineering/LLM Security & Governance/LLM Security & Governance - Red Teaming & Security Testing.md | ✅ 2026-11-28
- [x] T404 | deep-dive | LLM Security & Governance - Incident Response & Kill Switches | 13 - AI Engineering/LLM Security & Governance/LLM Security & Governance - Incident Response & Kill Switches.md | ✅ 2026-11-28

### Wave 1 — Core stack overviews

- [x] T001 | overview | Redis | 05 - Databases/Redis/Redis.md | ✅ 2026-09-28
- [x] T002 | overview | TypeScript | 01 - Languages/TypeScript/TypeScript.md | ✅ 2026-10-02
- [x] T003 | overview | JavaScript | 01 - Languages/JavaScript/JavaScript.md | ✅ 2026-10-02
- [x] T004 | overview | React | 02 - Frontend/React/React.md | ✅ 2026-10-02
- [x] T005 | overview | Next.js | 02 - Frontend/Next.js/Next.js.md | ✅ 2026-10-02
- [x] T006 | overview | PostgreSQL | 05 - Databases/PostgreSQL/PostgreSQL.md | ✅ 2026-10-03
- [x] T007 | overview | Docker | 07 - DevOps & Infrastructure/Docker/Docker.md | ✅ 2026-10-03
- [x] T008 | overview | n8n | 08 - Automation/n8n/n8n.md | ✅ 2026-10-03
- [x] T009 | overview | Coolify | 07 - DevOps & Infrastructure/Coolify/Coolify.md | ✅ 2026-10-03
- [x] T010 | overview | LLM Fundamentals | 13 - AI Engineering/LLM Fundamentals/LLM Fundamentals.md | ✅ 2026-10-03
- [x] T011 | overview | Prompt Engineering | 13 - AI Engineering/Prompt Engineering/Prompt Engineering.md | ✅ 2026-10-04
- [x] T012 | overview | RAG | 13 - AI Engineering/RAG/RAG.md | ✅ 2026-10-04
- [x] T013 | overview | AI Agents | 13 - AI Engineering/AI Agents/AI Agents.md | ✅ 2026-10-04
- [x] T014 | overview | Model Context Protocol | 13 - AI Engineering/Model Context Protocol/Model Context Protocol.md | ✅ 2026-10-04
- [x] T015 | overview | HTTP & HTTPS | 09 - Networking & APIs/HTTP & HTTPS/HTTP & HTTPS.md | ✅ 2026-10-04
- [x] T016 | overview | REST API | 09 - Networking & APIs/REST API/REST API.md | ✅ 2026-10-05
- [x] T017 | overview | WebSocket | 09 - Networking & APIs/WebSocket/WebSocket.md | ✅ 2026-10-05
- [x] T018 | overview | Big O Notation | 11 - CS Fundamentals/Big O Notation/Big O Notation.md | ✅ 2026-10-05
- [x] T019 | maint | Link audit + MOC sync (all domains touched so far) | - | ✅ 2026-10-05

### Wave 2 — Core stack deep dives

- [x] T020 | deep-dive | JavaScript - Event Loop & Async | 01 - Languages/JavaScript/JavaScript - Event Loop & Async.md | ✅ 2026-10-05
- [x] T021 | deep-dive | TypeScript - Advanced Types | 01 - Languages/TypeScript/TypeScript - Advanced Types.md | ✅ 2026-10-05
- [x] T022 | deep-dive | React - Hooks | 02 - Frontend/React/React - Hooks.md | ✅ 2026-10-05
- [x] T023 | deep-dive | React - Server Components | 02 - Frontend/React/React - Server Components.md | ✅ 2026-10-05
- [x] T024 | deep-dive | Next.js - App Router & Rendering Strategies | 02 - Frontend/Next.js/Next.js - App Router & Rendering Strategies.md | ✅ 2026-10-05
- [x] T025 | deep-dive | Next.js - Caching | 02 - Frontend/Next.js/Next.js - Caching.md | ✅ 2026-10-05
- [x] T026 | deep-dive | PostgreSQL - Indexing | 05 - Databases/PostgreSQL/PostgreSQL - Indexing.md | ✅ 2026-10-05
- [x] T027 | deep-dive | PostgreSQL - Transactions & MVCC | 05 - Databases/PostgreSQL/PostgreSQL - Transactions & MVCC.md | ✅ 2026-10-05
- [x] T028 | deep-dive | Redis - Data Structures & Patterns | 05 - Databases/Redis/Redis - Data Structures & Patterns.md | ✅ 2026-10-05
- [x] T029 | deep-dive | Redis - Persistence & High Availability | 05 - Databases/Redis/Redis - Persistence & High Availability.md | ✅ 2026-10-05
- [x] T030 | deep-dive | Docker - Dockerfile & Image Best Practices | 07 - DevOps & Infrastructure/Docker/Docker - Dockerfile & Image Best Practices.md | ✅ 2026-10-05
- [x] T031 | deep-dive | Docker - Networking & Volumes | 07 - DevOps & Infrastructure/Docker/Docker - Networking & Volumes.md | ✅ 2026-10-05
- [x] T032 | deep-dive | n8n - Queue Mode & Scaling | 08 - Automation/n8n/n8n - Queue Mode & Scaling.md | ✅ 2026-10-05
- [x] T033 | deep-dive | n8n - Error Handling & Workflow Patterns | 08 - Automation/n8n/n8n - Error Handling & Workflow Patterns.md | ✅ 2026-10-05
- [x] T034 | deep-dive | LLM Fundamentals - Tokens, Context & Sampling | 13 - AI Engineering/LLM Fundamentals/LLM Fundamentals - Tokens, Context & Sampling.md | ✅ 2026-10-05
- [x] T035 | deep-dive | RAG - Chunking & Retrieval Strategies | 13 - AI Engineering/RAG/RAG - Chunking & Retrieval Strategies.md | ✅ 2026-10-05
- [x] T036 | deep-dive | AI Agents - Tool Calling & Agent Loops | 13 - AI Engineering/AI Agents/AI Agents - Tool Calling & Agent Loops.md | ✅ 2026-10-05
- [x] T037 | deep-dive | HTTP & HTTPS - TLS Handshake & Certificates | 09 - Networking & APIs/HTTP & HTTPS/HTTP & HTTPS - TLS Handshake & Certificates.md | ✅ 2026-10-05
- [x] T038 | maint | Link audit + refresh version_checked on 3 oldest notes | - | ✅ 2026-10-05

### Wave 3 — Stack expansion overviews

- [x] T039 | overview | Python | 01 - Languages/Python/Python.md | ✅ 2026-10-05
- [x] T040 | overview | Go | 01 - Languages/Go/Go.md | ✅ 2026-10-05
- [x] T041 | overview | Kafka | 06 - Messaging & Streaming/Kafka/Kafka.md | ✅ 2026-10-06
- [x] T042 | overview | Supabase | 04 - Backend/Supabase/Supabase.md | ✅ 2026-10-06
- [x] T043 | overview | Flutter | 03 - Mobile/Flutter/Flutter.md | ✅ 2026-10-06
- [x] T044 | overview | Dart | 01 - Languages/Dart/Dart.md | ✅ 2026-10-06
- [x] T045 | overview | React Native | 03 - Mobile/React Native/React Native.md | ✅ 2026-10-06
- [x] T046 | overview | Node.js | 04 - Backend/Node.js/Node.js.md | ✅ 2026-10-08
- [x] T047 | overview | Kubernetes | 07 - DevOps & Infrastructure/Kubernetes/Kubernetes.md | ✅ 2026-10-08
- [x] T048 | overview | Network Security | 10 - Security/Network Security/Network Security.md | ✅ 2026-10-08
- [x] T049 | overview | Blockchain Fundamentals | 12 - Web3/Blockchain Fundamentals/Blockchain Fundamentals.md | ✅ 2026-10-08
- [x] T050 | overview | Ethereum & EVM | 12 - Web3/Ethereum & EVM/Ethereum & EVM.md | ✅ 2026-10-08
- [x] T051 | overview | Solidity | 12 - Web3/Solidity/Solidity.md | ✅ 2026-10-10
- [x] T052 | overview | Web3 Wallets | 12 - Web3/Web3 Wallets/Web3 Wallets.md | ✅ 2026-10-10
- [x] T053 | overview | MySQL | 05 - Databases/MySQL/MySQL.md | ✅ 2026-10-10
- [x] T054 | overview | NoSQL | 05 - Databases/NoSQL/NoSQL.md | ✅ 2026-10-10
- [x] T055 | overview | Vector Databases | 05 - Databases/Vector Databases/Vector Databases.md | ✅ 2026-10-10
- [x] T057 | overview | Traefik | 07 - DevOps & Infrastructure/Traefik/Traefik.md | ✅ 2026-10-11
- [x] T058 | overview | Cloudflare | 07 - DevOps & Infrastructure/Cloudflare/Cloudflare.md | ✅ 2026-10-11
- [x] T059 | overview | Windmill | 08 - Automation/Windmill/Windmill.md | ✅ 2026-10-11
- [x] T060 | maint | Link audit + MOC sync + orphan check | - | ✅ 2026-10-11

### Wave 4 — Breadth overviews

- [x] T061 | overview | Astro | 02 - Frontend/Astro/Astro.md | ✅ 2026-10-11
- [x] T062 | overview | WebGL | 02 - Frontend/WebGL/WebGL.md | ✅ 2026-10-11
- [x] T063 | overview | Rust | 01 - Languages/Rust/Rust.md | ✅ 2026-10-11
- [x] T064 | overview | Java | 01 - Languages/Java/Java.md | ✅ 2026-10-11
- [x] T065 | overview | Spring Boot | 04 - Backend/Spring Boot/Spring Boot.md | ✅ 2026-10-11
- [x] T066 | overview | Kotlin | 01 - Languages/Kotlin/Kotlin.md | ✅ 2026-10-11
- [x] T067 | overview | Swift | 01 - Languages/Swift/Swift.md | ✅ 2026-10-11
- [x] T068 | overview | PHP | 01 - Languages/PHP/PHP.md | ✅ 2026-10-11
- [x] T069 | overview | Git | 07 - DevOps & Infrastructure/Git/Git.md | ✅ 2026-10-11
- [x] T070 | overview | Linux Essentials | 07 - DevOps & Infrastructure/Linux Essentials/Linux Essentials.md | ✅ 2026-10-11
- [x] T071 | overview | CI-CD | 07 - DevOps & Infrastructure/CI-CD/CI-CD.md | ✅ 2026-10-11
- [x] T072 | overview | Nginx | 07 - DevOps & Infrastructure/Nginx/Nginx.md | ✅ 2026-10-12
- [x] T073 | overview | GraphQL | 09 - Networking & APIs/GraphQL/GraphQL.md | ✅ 2026-10-12
- [x] T074 | overview | gRPC | 09 - Networking & APIs/gRPC/gRPC.md | ✅ 2026-10-12
- [x] T075 | overview | Authentication & Authorization | 10 - Security/Authentication & Authorization/Authentication & Authorization.md | ✅ 2026-10-12
- [x] T076 | overview | OWASP Top 10 | 10 - Security/OWASP Top 10/OWASP Top 10.md | ✅ 2026-10-12
- [x] T077 | overview | Data Structures | 11 - CS Fundamentals/Data Structures/Data Structures.md | ✅ 2026-10-13
- [x] T078 | overview | Algorithms | 11 - CS Fundamentals/Algorithms/Algorithms.md | ✅ 2026-10-13
- [x] T079 | overview | System Design | 11 - CS Fundamentals/System Design/System Design.md | ✅ 2026-10-13
- [x] T080 | overview | Design Patterns | 11 - CS Fundamentals/Design Patterns/Design Patterns.md | ✅ 2026-10-13
- [x] T081 | maint | Link audit + refresh version_checked on 3 oldest notes | - | ✅ 2026-10-13
- [x] T082 | overview | Tailwind CSS | 02 - Frontend/Tailwind CSS/Tailwind CSS.md | ✅ 2026-10-13
- [x] T083 | overview | Browser & Web Fundamentals | 02 - Frontend/Browser & Web Fundamentals/Browser & Web Fundamentals.md | ✅ 2026-10-13
- [x] T084 | overview | Testing Strategy | 04 - Backend/Testing Strategy/Testing Strategy.md | ✅ 2026-10-13
- [x] T085 | overview | AI Evals & Observability | 13 - AI Engineering/AI Evals & Observability/AI Evals & Observability.md | ✅ 2026-10-13
- [x] T086 | overview | Fine-tuning LLMs | 13 - AI Engineering/Fine-tuning LLMs/Fine-tuning LLMs.md | ✅ 2026-10-13
- [x] T087 | overview | LLM APIs & SDKs | 13 - AI Engineering/LLM APIs & SDKs/LLM APIs & SDKs.md | ✅ 2026-10-14
- [x] T088 | overview | Message Queues | 06 - Messaging & Streaming/Message Queues/Message Queues.md | ✅ 2026-10-14

### Wave 5 — Expansion deep dives

- [x] T089 | deep-dive | Kafka - Partitions, Consumer Groups & Delivery Semantics | 06 - Messaging & Streaming/Kafka/Kafka - Partitions, Consumer Groups & Delivery Semantics.md | ✅ 2026-10-14
- [x] T090 | deep-dive | Go - Concurrency | 01 - Languages/Go/Go - Concurrency.md | ✅ 2026-10-14
- [x] T091 | deep-dive | Rust - Ownership & Borrowing | 01 - Languages/Rust/Rust - Ownership & Borrowing.md | ✅ 2026-10-14
- [x] T092 | deep-dive | Python - Async & Concurrency | 01 - Languages/Python/Python - Async & Concurrency.md | ✅ 2026-10-14
- [x] T095 | deep-dive | React Native - New Architecture | 03 - Mobile/React Native/React Native - New Architecture.md | ✅ 2026-10-14
- [x] T096 | deep-dive | Kubernetes - Core Objects | 07 - DevOps & Infrastructure/Kubernetes/Kubernetes - Core Objects.md | ✅ 2026-10-14
- [x] T097 | deep-dive | Network Security - Common Web Attacks | 10 - Security/Network Security/Network Security - Common Web Attacks.md | ✅ 2026-10-14
- [x] T098 | deep-dive | Solidity - Smart Contract Security | 12 - Web3/Solidity/Solidity - Smart Contract Security.md | ✅ 2026-10-14
- [x] T099 | deep-dive | Web3 Wallets - Key Management & Account Abstraction | 12 - Web3/Web3 Wallets/Web3 Wallets - Key Management & Account Abstraction.md | ✅ 2026-10-15
- [x] T100 | deep-dive | WebSocket - Scaling & Reliability | 09 - Networking & APIs/WebSocket/WebSocket - Scaling & Reliability.md | ✅ 2026-10-15
- [x] T101 | deep-dive | Supabase - Row Level Security | 04 - Backend/Supabase/Supabase - Row Level Security.md | ✅ 2026-10-15
- [x] T102 | deep-dive | PostgreSQL - Query Planning & EXPLAIN | 05 - Databases/PostgreSQL/PostgreSQL - Query Planning & EXPLAIN.md | ✅ 2026-10-15
- [x] T103 | maint | Link audit + MOC sync + orphan check | - | ✅ 2026-10-15
- [x] T104 | replenish | Next 12 tasks per CLAUDE.md §9 | - | ✅ 2026-10-16

### Wave 6 — Stack deep dives (ZP's production stack first)

- [x] T128 | deep-dive | Coolify - Operations, Backups & Hardening | 07 - DevOps & Infrastructure/Coolify/Coolify - Operations, Backups & Hardening.md | ✅ 2026-10-16
- [x] T129 | deep-dive | Traefik - Middlewares, TLS & Routing | 07 - DevOps & Infrastructure/Traefik/Traefik - Middlewares, TLS & Routing.md | ✅ 2026-10-16
- [x] T130 | deep-dive | Cloudflare - Zero Trust Tunnel & Access | 07 - DevOps & Infrastructure/Cloudflare/Cloudflare - Zero Trust Tunnel & Access.md | ✅ 2026-10-16
- [x] T131 | deep-dive | Node.js - Performance & Diagnostics | 04 - Backend/Node.js/Node.js - Performance & Diagnostics.md | ✅ 2026-10-16
- [x] T132 | deep-dive | REST API - Webhooks & Idempotency | 09 - Networking & APIs/REST API/REST API - Webhooks & Idempotency.md | ✅ 2026-10-16
- [x] T133 | deep-dive | LLM APIs & SDKs - Prompt Caching & Cost Optimization | 13 - AI Engineering/LLM APIs & SDKs/LLM APIs & SDKs - Prompt Caching & Cost Optimization.md | ✅ 2026-10-16
- [x] T134 | deep-dive | Model Context Protocol - Building MCP Servers | 13 - AI Engineering/Model Context Protocol/Model Context Protocol - Building MCP Servers.md | ✅ 2026-10-16
- [x] T135 | deep-dive | Vector Databases - pgvector Tuning & Hybrid Search | 05 - Databases/Vector Databases/Vector Databases - pgvector Tuning & Hybrid Search.md | ✅ 2026-10-16
- [x] T136 | deep-dive | Authentication & Authorization - Passkeys & WebAuthn | 10 - Security/Authentication & Authorization/Authentication & Authorization - Passkeys & WebAuthn.md | ✅ 2026-10-17
- [x] T137 | deep-dive | CI-CD - GitHub Actions Security Hardening | 07 - DevOps & Infrastructure/CI-CD/CI-CD - GitHub Actions Security Hardening.md | ✅ 2026-10-17
- [x] T138 | maint | Link audit + refresh version_checked on 3 oldest notes | - | ✅ 2026-10-17
- [x] T139 | replenish | Next 12 tasks per CLAUDE.md §9 | - | ✅ 2026-10-17

### Wave 7 — Ops, auth & quality deep dives

- [x] T140 | deep-dive | Message Queues - BullMQ in Production | 06 - Messaging & Streaming/Message Queues/Message Queues - BullMQ in Production.md | ✅ 2026-10-17
- [x] T141 | deep-dive | Linux Essentials - VPS Hardening Runbook | 07 - DevOps & Infrastructure/Linux Essentials/Linux Essentials - VPS Hardening Runbook.md | ✅ 2026-10-18
- [x] T142 | deep-dive | Testing Strategy - Integration Testing with Testcontainers & Supabase | 04 - Backend/Testing Strategy/Testing Strategy - Integration Testing with Testcontainers & Supabase.md | ✅ 2026-10-18
- [x] T143 | deep-dive | JWT - Signing Algorithms, Keys & Rotation | 10 - Security/JWT/JWT - Signing Algorithms, Keys & Rotation.md | ✅ 2026-10-18
- [x] T144 | deep-dive | OAuth 2.0 & OIDC - Flows, PKCE & Token Lifecycle | 10 - Security/OAuth 2.0 & OIDC/OAuth 2.0 & OIDC - Flows, PKCE & Token Lifecycle.md | ✅ 2026-10-18
- [x] T145 | deep-dive | Browser & Web Fundamentals - Core Web Vitals Optimization | 02 - Frontend/Browser & Web Fundamentals/Browser & Web Fundamentals - Core Web Vitals Optimization.md | ✅ 2026-10-18
- [x] T146 | deep-dive | AI Evals & Observability - Eval Datasets & LLM-as-Judge | 13 - AI Engineering/AI Evals & Observability/AI Evals & Observability - Eval Datasets & LLM-as-Judge.md | ✅ 2026-10-18
- [x] T147 | deep-dive | OWASP Top 10 - LLM & Agent Security | 10 - Security/OWASP Top 10/OWASP Top 10 - LLM & Agent Security.md | ✅ 2026-10-18
- [x] T148 | deep-dive | Git - Branching, Releases & Recovery | 07 - DevOps & Infrastructure/Git/Git - Branching, Releases & Recovery.md | ✅ 2026-10-18
- [x] T149 | overview | Valkey | 05 - Databases/Valkey/Valkey.md | ✅ 2026-10-18
- [x] T150 | maint | Link audit + MOC sync + refresh version_checked on 3 oldest notes | - | ✅ 2026-10-18
- [x] T151 | replenish | Next 12 tasks per CLAUDE.md §9 | - | ✅ 2026-10-19

### Wave 8 — SaaS architecture, client ops & breadth deep dives

- [x] T152 | deep-dive | System Design - Multi-Tenant SaaS Architecture | 11 - CS Fundamentals/System Design/System Design - Multi-Tenant SaaS Architecture.md | ✅ 2026-10-19
- [x] T153 | deep-dive | Valkey - Redis to Valkey Migration Runbook | 05 - Databases/Valkey/Valkey - Redis to Valkey Migration Runbook.md | ✅ 2026-10-19
- [x] T154 | deep-dive | PHP - WordPress Hardening & Maintenance SOP | 01 - Languages/PHP/PHP - WordPress Hardening & Maintenance SOP.md | ✅ 2026-10-19
- [x] T155 | deep-dive | JWT - Refresh Tokens, Revocation & Storage | 10 - Security/JWT/JWT - Refresh Tokens, Revocation & Storage.md | ✅ 2026-10-19
- [x] T156 | deep-dive | Tailwind CSS - Theming & Component Architecture | 02 - Frontend/Tailwind CSS/Tailwind CSS - Theming & Component Architecture.md | ✅ 2026-10-19
- [x] T157 | deep-dive | Windmill - Windmill vs n8n Architecture Decision | 08 - Automation/Windmill/Windmill - Windmill vs n8n Architecture Decision.md | ✅ 2026-10-19
- [x] T158 | deep-dive | Design Patterns - State Machines for Business Workflows | 11 - CS Fundamentals/Design Patterns/Design Patterns - State Machines for Business Workflows.md | ✅ 2026-10-19
- [x] T159 | deep-dive | Astro - Islands & Content Layer | 02 - Frontend/Astro/Astro - Islands & Content Layer.md | ✅ 2026-10-19
- [x] T160 | deep-dive | GraphQL - Security Hardening | 09 - Networking & APIs/GraphQL/GraphQL - Security Hardening.md | ✅ 2026-10-19
- [x] T161 | deep-dive | Ethereum & EVM - Gas Optimization & EVM Internals | 12 - Web3/Ethereum & EVM/Ethereum & EVM - Gas Optimization & EVM Internals.md | ✅ 2026-10-19
- [x] T162 | maint | Link audit + MOC sync + refresh version_checked on 3 oldest notes | - | ✅ 2026-10-19
- [x] T163 | replenish | Next 12 tasks per CLAUDE.md §9 | - | ✅ 2026-10-19

### Wave 9 — Client-hosting ops, AI depth & remaining breadth

- [x] T164 | deep-dive | MySQL - InnoDB Internals & Tuning | 05 - Databases/MySQL/MySQL - InnoDB Internals & Tuning.md | ✅ 2026-10-19
- [x] T165 | deep-dive | Nginx - Caching & Performance Tuning | 07 - DevOps & Infrastructure/Nginx/Nginx - Caching & Performance Tuning.md | ✅ 2026-10-19
- [x] T166 | deep-dive | Fine-tuning LLMs - LoRA & QLoRA with Unsloth | 13 - AI Engineering/Fine-tuning LLMs/Fine-tuning LLMs - LoRA & QLoRA with Unsloth.md | ✅ 2026-10-20
- [x] T167 | deep-dive | OAuth 2.0 & OIDC - Attacks & Hardening | 10 - Security/OAuth 2.0 & OIDC/OAuth 2.0 & OIDC - Attacks & Hardening.md | ✅ 2026-10-20
- [x] T168 | deep-dive | Data Structures - Probabilistic Data Structures | 11 - CS Fundamentals/Data Structures/Data Structures - Probabilistic Data Structures.md | ✅ 2026-10-20
- [x] T169 | deep-dive | NoSQL - MongoDB Data Modeling | 05 - Databases/NoSQL/NoSQL - MongoDB Data Modeling.md | ✅ 2026-10-20
- [x] T170 | deep-dive | gRPC - Protobuf Schema Evolution | 09 - Networking & APIs/gRPC/gRPC - Protobuf Schema Evolution.md | ✅ 2026-10-20
- [x] T171 | deep-dive | Spring Boot - Spring Security Resource Server | 04 - Backend/Spring Boot/Spring Boot - Spring Security Resource Server.md | ✅ 2026-10-20
- [x] T172 | deep-dive | Blockchain Fundamentals - L2 Rollups & Bridges | 12 - Web3/Blockchain Fundamentals/Blockchain Fundamentals - L2 Rollups & Bridges.md | ✅ 2026-10-20
- [x] T173 | deep-dive | Kotlin - Coroutines & Flow | 01 - Languages/Kotlin/Kotlin - Coroutines & Flow.md | ✅ 2026-10-20
- [x] T174 | maint | Link audit + MOC sync + refresh version_checked on 3 oldest notes | - | ✅ 2026-10-20
- [x] T175 | replenish | Next 12 tasks per CLAUDE.md §9 | - | ✅ 2026-10-20

### Wave 10 — Remaining overviews + reliability & authorization depth

- [x] T176 | deep-dive | Java - Virtual Threads & Structured Concurrency | 01 - Languages/Java/Java - Virtual Threads & Structured Concurrency.md | ✅ 2026-10-21
- [x] T177 | deep-dive | Swift - Concurrency, Actors & Sendable | 01 - Languages/Swift/Swift - Concurrency, Actors & Sendable.md | ✅ 2026-10-21
- [x] T178 | deep-dive | WebGL - three.js & React Three Fiber Performance | 02 - Frontend/WebGL/WebGL - three.js & React Three Fiber Performance.md | ✅ 2026-10-21
- [x] T179 | deep-dive | Algorithms - Graph Algorithms in Practice | 11 - CS Fundamentals/Algorithms/Algorithms - Graph Algorithms in Practice.md | ✅ 2026-10-21
- [x] T180 | deep-dive | System Design - Reliability Patterns | 11 - CS Fundamentals/System Design/System Design - Reliability Patterns.md | ✅ 2026-10-21
- [x] T181 | deep-dive | Authentication & Authorization - Multi-Tenant Authorization with RLS | 10 - Security/Authentication & Authorization/Authentication & Authorization - Multi-Tenant Authorization with RLS.md | ✅ 2026-10-21
- [x] T182 | deep-dive | Nginx - Security Hardening | 07 - DevOps & Infrastructure/Nginx/Nginx - Security Hardening.md | ✅ 2026-10-21
- [x] T183 | deep-dive | Design Patterns - Hexagonal Architecture in TypeScript & Dart | 11 - CS Fundamentals/Design Patterns/Design Patterns - Hexagonal Architecture in TypeScript & Dart.md | ✅ 2026-10-21
- [x] T184 | deep-dive | Fine-tuning LLMs - Dataset Curation for SFT & DPO | 13 - AI Engineering/Fine-tuning LLMs/Fine-tuning LLMs - Dataset Curation for SFT & DPO.md | ✅ 2026-10-21
- [x] T185 | deep-dive | Tailwind CSS - Design Token Pipeline for Web & Flutter | 02 - Frontend/Tailwind CSS/Tailwind CSS - Design Token Pipeline for Web & Flutter.md | ✅ 2026-10-21
- [x] T186 | maint | Link audit + MOC sync + refresh version_checked on 3 oldest notes | - | ✅ 2026-10-22
- [x] T187 | replenish | Next 12 tasks per CLAUDE.md §9 | - | ✅ 2026-10-22

### Wave 11 — Zero-deep-dive overviews + stack operations depth

- [x] T188 | deep-dive | Big O Notation - Amortized Analysis & Practical Complexity | 11 - CS Fundamentals/Big O Notation/Big O Notation - Amortized Analysis & Practical Complexity.md | ✅ 2026-10-22
- [x] T189 | deep-dive | Supabase - Edge Functions, Cron & Queues | 04 - Backend/Supabase/Supabase - Edge Functions, Cron & Queues.md | ✅ 2026-10-22
- [x] T190 | deep-dive | Cloudflare - R2 Storage & Presigned Uploads | 07 - DevOps & Infrastructure/Cloudflare/Cloudflare - R2 Storage & Presigned Uploads.md | ✅ 2026-10-22
- [x] T191 | deep-dive | Docker - Compose Patterns for Production | 07 - DevOps & Infrastructure/Docker/Docker - Compose Patterns for Production.md | ✅ 2026-10-23
- [x] T192 | deep-dive | Model Context Protocol - Remote Servers, OAuth & Security | 13 - AI Engineering/Model Context Protocol/Model Context Protocol - Remote Servers, OAuth & Security.md | ✅ 2026-10-23
- [x] T193 | deep-dive | AI Agents - Memory & Context Engineering | 13 - AI Engineering/AI Agents/AI Agents - Memory & Context Engineering.md | ✅ 2026-10-23
- [x] T194 | deep-dive | Node.js - Streams & Backpressure | 04 - Backend/Node.js/Node.js - Streams & Backpressure.md | ✅ 2026-10-23
- [x] T195 | deep-dive | Testing Strategy - E2E Testing with Playwright | 04 - Backend/Testing Strategy/Testing Strategy - E2E Testing with Playwright.md | ✅ 2026-10-23
- [x] T196 | deep-dive | CI-CD - Deploy Pipelines for Coolify & Flutter Releases | 07 - DevOps & Infrastructure/CI-CD/CI-CD - Deploy Pipelines for Coolify & Flutter Releases.md | ✅ 2026-10-23
- [x] T197 | deep-dive | Linux Essentials - systemd, Logs & Troubleshooting | 07 - DevOps & Infrastructure/Linux Essentials/Linux Essentials - systemd, Logs & Troubleshooting.md | ✅ 2026-10-23
- [x] T198 | maint | Link audit + MOC sync + refresh version_checked on 3 oldest notes | - | ✅ 2026-10-23
- [x] T199 | replenish | Next 12 tasks per CLAUDE.md §9 | - | ✅ 2026-10-23

### Wave 12 — Platform depth: deploy infra, typed APIs, LLM I/O

- [x] T200 | deep-dive | Coolify - Multi-Server, Build Servers & Scaling | 07 - DevOps & Infrastructure/Coolify/Coolify - Multi-Server, Build Servers & Scaling.md | ✅ 2026-10-23
- [x] T201 | deep-dive | Traefik - Observability & Troubleshooting | 07 - DevOps & Infrastructure/Traefik/Traefik - Observability & Troubleshooting.md | ✅ 2026-10-24
- [x] T202 | deep-dive | TypeScript - Runtime Validation with Zod & Type-Safe APIs | 01 - Languages/TypeScript/TypeScript - Runtime Validation with Zod & Type-Safe APIs.md | ✅ 2026-10-24
- [x] T203 | deep-dive | LLM APIs & SDKs - Structured Outputs & Tool Schemas | 13 - AI Engineering/LLM APIs & SDKs/LLM APIs & SDKs - Structured Outputs & Tool Schemas.md | ✅ 2026-10-24
- [x] T204 | deep-dive | RAG - Document Ingestion & PDF Parsing Pipelines | 13 - AI Engineering/RAG/RAG - Document Ingestion & PDF Parsing Pipelines.md | ✅ 2026-10-24
- [x] T205 | deep-dive | REST API - Versioning, Pagination & Error Design | 09 - Networking & APIs/REST API/REST API - Versioning, Pagination & Error Design.md | ✅ 2026-10-24
- [x] T206 | deep-dive | HTTP & HTTPS - HTTP-2, HTTP-3 & Connection Management | 09 - Networking & APIs/HTTP & HTTPS/HTTP & HTTPS - HTTP-2, HTTP-3 & Connection Management.md | ✅ 2026-10-25
- [x] T207 | deep-dive | OWASP Top 10 - API Security Top 10 in Practice | 10 - Security/OWASP Top 10/OWASP Top 10 - API Security Top 10 in Practice.md | ✅ 2026-10-25
- [x] T208 | deep-dive | JavaScript - Modules, ESM-CJS Interop & Bundling | 01 - Languages/JavaScript/JavaScript - Modules, ESM-CJS Interop & Bundling.md | ✅ 2026-10-25
- [x] T209 | deep-dive | Python - Packaging & Tooling with uv | 01 - Languages/Python/Python - Packaging & Tooling with uv.md | ✅ 2026-10-25
- [x] T210 | maint | Link audit + MOC sync + refresh version_checked on 3 oldest notes | - | ✅ 2026-10-25
- [x] T211 | replenish | Next 12 tasks per CLAUDE.md §9 | - | ✅ 2026-10-26

### Wave 13 — Workflow, LLM ops and web platform depth

- [x] T212 | deep-dive | Git - Monorepo Workflows with pnpm & Turborepo | 07 - DevOps & Infrastructure/Git/Git - Monorepo Workflows with pnpm & Turborepo.md | ✅ 2026-10-26
- [x] T213 | deep-dive | AI Evals & Observability - Tracing & Production Monitoring with Langfuse | 13 - AI Engineering/AI Evals & Observability/AI Evals & Observability - Tracing & Production Monitoring with Langfuse.md | ✅ 2026-10-26
- [x] T214 | deep-dive | LLM Fundamentals - Model Selection & Routing | 13 - AI Engineering/LLM Fundamentals/LLM Fundamentals - Model Selection & Routing.md | ✅ 2026-10-26
- [x] T215 | deep-dive | Prompt Engineering - System Prompts, Few-shot & Prompt Versioning | 13 - AI Engineering/Prompt Engineering/Prompt Engineering - System Prompts, Few-shot & Prompt Versioning.md | ✅ 2026-10-26
- [x] T216 | deep-dive | Vector Databases - Embedding Models & Multilingual Retrieval | 05 - Databases/Vector Databases/Vector Databases - Embedding Models & Multilingual Retrieval.md | ✅ 2026-10-27
- [x] T217 | deep-dive | Message Queues - Choosing BullMQ, pgmq, RabbitMQ or NATS | 06 - Messaging & Streaming/Message Queues/Message Queues - Choosing BullMQ, pgmq, RabbitMQ or NATS.md | ✅ 2026-10-27
- [x] T218 | deep-dive | Network Security - Cloudflare WAF & Rate Limiting Rules | 10 - Security/Network Security/Network Security - Cloudflare WAF & Rate Limiting Rules.md | ✅ 2026-10-27
- [x] T219 | deep-dive | Browser & Web Fundamentals - Storage, Cookies & Service Workers | 02 - Frontend/Browser & Web Fundamentals/Browser & Web Fundamentals - Storage, Cookies & Service Workers.md | ✅ 2026-10-27
- [x] T220 | deep-dive | Astro - Content Sites, SEO & Cloudflare Deployment | 02 - Frontend/Astro/Astro - Content Sites, SEO & Cloudflare Deployment.md | ✅ 2026-10-27
- [x] T221 | deep-dive | Data Structures - Hash Tables & B-Tree Internals | 11 - CS Fundamentals/Data Structures/Data Structures - Hash Tables & B-Tree Internals.md | ✅ 2026-10-28
- [x] T222 | maint | Link audit + MOC sync + refresh version_checked on 3 oldest notes | - | ✅ 2026-10-28
- [x] T223 | replenish | Next 12 tasks per CLAUDE.md §9 | - | ✅ 2026-10-28

### Wave 14 — Core stack second deep dives (Next.js, Supabase, Postgres, Flutter, n8n, Redis, Cloudflare)

- [x] T224 | deep-dive | Next.js - Middleware, Auth & Multi-Tenant Routing | 02 - Frontend/Next.js/Next.js - Middleware, Auth & Multi-Tenant Routing.md | ✅ 2026-10-28
- [x] T225 | deep-dive | Supabase - Realtime, Presence & Broadcast | 04 - Backend/Supabase/Supabase - Realtime, Presence & Broadcast.md | ✅ 2026-10-28
- [x] T226 | deep-dive | PostgreSQL - Backups, PITR & Restore Drills | 05 - Databases/PostgreSQL/PostgreSQL - Backups, PITR & Restore Drills.md | ✅ 2026-10-28
- [x] T227 | deep-dive | Flutter - Push Notifications & Background Work | 03 - Mobile/Flutter/Flutter - Push Notifications & Background Work.md | ✅ 2026-10-28
- [x] T228 | deep-dive | n8n - Security, Credentials & Self-Hosting Hardening | 08 - Automation/n8n/n8n - Security, Credentials & Self-Hosting Hardening.md | ✅ 2026-10-28
- [x] T229 | deep-dive | Redis - Caching Patterns & Invalidation | 05 - Databases/Redis/Redis - Caching Patterns & Invalidation.md | ✅ 2026-10-28
- [x] T230 | deep-dive | Cloudflare - Workers for Webhooks & Edge APIs | 07 - DevOps & Infrastructure/Cloudflare/Cloudflare - Workers for Webhooks & Edge APIs.md | ✅ 2026-10-28
- [x] T231 | deep-dive | Windmill - Worker Groups & Sandboxing | 08 - Automation/Windmill/Windmill - Worker Groups & Sandboxing.md | ✅ 2026-10-29
- [x] T232 | deep-dive | Algorithms - Dynamic Programming Patterns | 11 - CS Fundamentals/Algorithms/Algorithms - Dynamic Programming Patterns.md | ✅ 2026-10-29
- [x] T233 | deep-dive | Go - HTTP Services & Ops Tooling | 01 - Languages/Go/Go - HTTP Services & Ops Tooling.md | ✅ 2026-10-29
- [x] T234 | maint | Link audit + MOC sync + refresh version_checked on 3 oldest notes | - | ✅ 2026-10-29
- [x] T235 | replenish | Next 12 tasks per CLAUDE.md §9 | - | ✅ 2026-10-29

### Wave 15 — Auth, payments, supply chain, streaming and domain ops

- [x] T236 | deep-dive | Supabase - Auth Flows, MFA & Custom Claims | 04 - Backend/Supabase/Supabase - Auth Flows, MFA & Custom Claims.md | ✅ 2026-10-30
- [x] T237 | deep-dive | React - Forms, Actions & Optimistic UI | 02 - Frontend/React/React - Forms, Actions & Optimistic UI.md | ✅ 2026-10-30
- [x] T238 | deep-dive | Flutter - Payments, In-App Purchases & Store Rules | 03 - Mobile/Flutter/Flutter - Payments, In-App Purchases & Store Rules.md | ✅ 2026-10-30
- [x] T239 | deep-dive | Node.js - Supply Chain Security & Dependency Hygiene | 04 - Backend/Node.js/Node.js - Supply Chain Security & Dependency Hygiene.md | ✅ 2026-10-30
- [x] T240 | deep-dive | Testing Strategy - Unit Testing with Vitest & Mocking Boundaries | 04 - Backend/Testing Strategy/Testing Strategy - Unit Testing with Vitest & Mocking Boundaries.md | ✅ 2026-10-30
- [x] T241 | deep-dive | WebSocket - SSE & Streaming LLM Responses | 09 - Networking & APIs/WebSocket/WebSocket - SSE & Streaming LLM Responses.md | ✅ 2026-10-31
- [x] T242 | deep-dive | LLM APIs & SDKs - Batch Processing & Async Workloads | 13 - AI Engineering/LLM APIs & SDKs/LLM APIs & SDKs - Batch Processing & Async Workloads.md | ✅ 2026-10-31
- [x] T243 | deep-dive | Cloudflare - DNS, Email Authentication & Domain Ops | 07 - DevOps & Infrastructure/Cloudflare/Cloudflare - DNS, Email Authentication & Domain Ops.md | ✅ 2026-10-31
- [x] T244 | deep-dive | TypeScript - Error Handling & Result Types | 01 - Languages/TypeScript/TypeScript - Error Handling & Result Types.md | ✅ 2026-10-31
- [x] T245 | deep-dive | Kubernetes - k3s vs Coolify for Small Teams | 07 - DevOps & Infrastructure/Kubernetes/Kubernetes - k3s vs Coolify for Small Teams.md | ✅ 2026-10-31
- [x] T246 | maint | Link audit + MOC sync + refresh version_checked on 3 oldest notes | - | ✅ 2026-11-01
- [x] T247 | replenish | Next 12 tasks per CLAUDE.md §9 | - | ✅ 2026-11-01

### Wave 16 — Core stack third deep dives (mutations, storage, scale, ops, i18n)

- [x] T248 | deep-dive | Next.js - Server Actions, Mutations & Security | 02 - Frontend/Next.js/Next.js - Server Actions, Mutations & Security.md | ✅ 2026-11-01
- [x] T249 | deep-dive | Supabase - Storage, Uploads & Image Transformations | 04 - Backend/Supabase/Supabase - Storage, Uploads & Image Transformations.md | ✅ 2026-11-01
- [x] T250 | deep-dive | PostgreSQL - Partitioning & Large Table Maintenance | 05 - Databases/PostgreSQL/PostgreSQL - Partitioning & Large Table Maintenance.md | ✅ 2026-11-01
- [x] T251 | deep-dive | n8n - AI Agent Nodes & LLM Workflows | 08 - Automation/n8n/n8n - AI Agent Nodes & LLM Workflows.md | ✅ 2026-11-01
- [x] T252 | deep-dive | Redis - Rate Limiting & Distributed Locks | 05 - Databases/Redis/Redis - Rate Limiting & Distributed Locks.md | ✅ 2026-11-01
- [x] T253 | deep-dive | Docker - Logging, Metrics & Resource Limits on a VPS | 07 - DevOps & Infrastructure/Docker/Docker - Logging, Metrics & Resource Limits on a VPS.md | ✅ 2026-11-01
- [x] T254 | deep-dive | Flutter - Internationalization & Localization | 03 - Mobile/Flutter/Flutter - Internationalization & Localization.md | ✅ 2026-11-01
- [x] T255 | deep-dive | Prompt Engineering - Long-Context & Structured Reasoning Prompts | 13 - AI Engineering/Prompt Engineering/Prompt Engineering - Long-Context & Structured Reasoning Prompts.md | ✅ 2026-11-02
- [x] T256 | deep-dive | Kafka - KRaft, Redpanda & Small-Infra Trade-offs | 06 - Messaging & Streaming/Kafka/Kafka - KRaft, Redpanda & Small-Infra Trade-offs.md | ✅ 2026-11-02
- [x] T257 | deep-dive | Coolify - Preview Deployments, Environments & Secrets | 07 - DevOps & Infrastructure/Coolify/Coolify - Preview Deployments, Environments & Secrets.md | ✅ 2026-11-02
- [x] T258 | maint | Link audit + MOC sync + refresh version_checked on 3 oldest notes | - | ✅ 2026-11-02
- [x] T259 | replenish | Next 12 tasks per CLAUDE.md §9 | - | ✅ 2026-11-02

### Wave 17 — WhatsApp, pooling, local dev, self-hosting, agent safety

- [x] T260 | deep-dive | n8n - WhatsApp Cloud API Workflows & Template Messaging | 08 - Automation/n8n/n8n - WhatsApp Cloud API Workflows & Template Messaging.md | ✅ 2026-11-02
- [x] T261 | deep-dive | PostgreSQL - Connection Pooling with Supavisor & PgBouncer | 05 - Databases/PostgreSQL/PostgreSQL - Connection Pooling with Supavisor & PgBouncer.md | ✅ 2026-11-02
- [x] T262 | deep-dive | Supabase - Migrations, Branching & Local Development | 04 - Backend/Supabase/Supabase - Migrations, Branching & Local Development.md | ✅ 2026-11-02
- [x] T263 | deep-dive | Next.js - Self-Hosting, Standalone Builds & ISR on Coolify | 02 - Frontend/Next.js/Next.js - Self-Hosting, Standalone Builds & ISR on Coolify.md | ✅ 2026-11-02
- [x] T264 | deep-dive | Flutter - App Security, Obfuscation & Secure Storage | 03 - Mobile/Flutter/Flutter - App Security, Obfuscation & Secure Storage.md | ✅ 2026-11-02
- [x] T265 | deep-dive | LLM APIs & SDKs - Rate Limits, Retries & Provider Fallbacks | 13 - AI Engineering/LLM APIs & SDKs/LLM APIs & SDKs - Rate Limits, Retries & Provider Fallbacks.md | ✅ 2026-11-03
- [x] T266 | deep-dive | AI Agents - Human-in-the-Loop & Approval Workflows | 13 - AI Engineering/AI Agents/AI Agents - Human-in-the-Loop & Approval Workflows.md | ✅ 2026-11-03
- [x] T267 | deep-dive | Linux Essentials - Networking, Firewalls & Tailscale | 07 - DevOps & Infrastructure/Linux Essentials/Linux Essentials - Networking, Firewalls & Tailscale.md | ✅ 2026-11-03
- [x] T268 | deep-dive | RAG - Evaluation & Answer Grounding | 13 - AI Engineering/RAG/RAG - Evaluation & Answer Grounding.md | ✅ 2026-11-03
- [x] T269 | deep-dive | System Design - Event-Driven Architecture & Outbox Pattern | 11 - CS Fundamentals/System Design/System Design - Event-Driven Architecture & Outbox Pattern.md | ✅ 2026-11-03
- [x] T270 | maint | Link audit + MOC sync + refresh version_checked on 3 oldest notes | - | ✅ 2026-11-04
- [x] T271 | replenish | Next 12 tasks per CLAUDE.md §9 | - | ✅ 2026-11-04

### Wave 18 — DB logic, edge caching, codegen, MCP clients, secrets, social login

- [x] T272 | deep-dive | Supabase - Database Functions, Triggers & RPC | 04 - Backend/Supabase/Supabase - Database Functions, Triggers & RPC.md | ✅ 2026-11-04
- [x] T273 | deep-dive | Cloudflare - Caching Rules, CDN & Cache Purging | 07 - DevOps & Infrastructure/Cloudflare/Cloudflare - Caching Rules, CDN & Cache Purging.md | ✅ 2026-11-04
- [x] T274 | deep-dive | PostgreSQL - JSONB Patterns & Full-Text Search | 05 - Databases/PostgreSQL/PostgreSQL - JSONB Patterns & Full-Text Search.md | ✅ 2026-11-04
- [x] T275 | deep-dive | n8n - Code Node, Sub-workflows & Custom Nodes | 08 - Automation/n8n/n8n - Code Node, Sub-workflows & Custom Nodes.md | ✅ 2026-11-05
- [x] T276 | deep-dive | Next.js - Metadata, SEO & Image Optimization | 02 - Frontend/Next.js/Next.js - Metadata, SEO & Image Optimization.md | ✅ 2026-11-05
- [x] T277 | deep-dive | Dart - Code Generation with build_runner, freezed & json_serializable | 01 - Languages/Dart/Dart - Code Generation with build_runner, freezed & json_serializable.md | ✅ 2026-11-05
- [x] T278 | deep-dive | Model Context Protocol - MCP Clients & Product Integration | 13 - AI Engineering/Model Context Protocol/Model Context Protocol - MCP Clients & Product Integration.md | ✅ 2026-11-05
- [x] T279 | deep-dive | CI-CD - Secrets Management with SOPS & Infisical | 07 - DevOps & Infrastructure/CI-CD/CI-CD - Secrets Management with SOPS & Infisical.md | ✅ 2026-11-05
- [x] T280 | deep-dive | Traefik - Rate Limiting, ForwardAuth & Multi-Tenant Routing | 07 - DevOps & Infrastructure/Traefik/Traefik - Rate Limiting, ForwardAuth & Multi-Tenant Routing.md | ✅ 2026-11-05
- [x] T281 | deep-dive | OAuth 2.0 & OIDC - Social Login with Google, Apple & Meta | 10 - Security/OAuth 2.0 & OIDC/OAuth 2.0 & OIDC - Social Login with Google, Apple & Meta.md | ✅ 2026-11-05
- [x] T282 | maint | Link audit + MOC sync + refresh version_checked on 3 oldest notes | - | ✅ 2026-11-05
- [x] T283 | replenish | Next 12 tasks per CLAUDE.md §9 | - | ✅ 2026-11-05

### Wave 19 — Observability, forms, DB access, streams, supply chain, bots, multi-agent, stablecoins

- [x] T284 | deep-dive | Next.js - Error Handling, Logging & Observability | 02 - Frontend/Next.js/Next.js - Error Handling, Logging & Observability.md | ✅ 2026-11-05
- [x] T285 | deep-dive | Flutter - Forms, Validation & Input UX | 03 - Mobile/Flutter/Flutter - Forms, Validation & Input UX.md | ✅ 2026-11-06
- [x] T286 | deep-dive | Supabase - Performance Tuning & Advisors | 04 - Backend/Supabase/Supabase - Performance Tuning & Advisors.md | ✅ 2026-11-06
- [x] T287 | deep-dive | PostgreSQL - Roles, Privileges & Least-Privilege Access | 05 - Databases/PostgreSQL/PostgreSQL - Roles, Privileges & Least-Privilege Access.md | ✅ 2026-11-06
- [x] T288 | deep-dive | Redis - Streams & Pub-Sub in Practice | 05 - Databases/Redis/Redis - Streams & Pub-Sub in Practice.md | ✅ 2026-11-06
- [x] T289 | deep-dive | n8n - Testing, Versioning & Deploying Workflows | 08 - Automation/n8n/n8n - Testing, Versioning & Deploying Workflows.md | ✅ 2026-11-06
- [x] T290 | deep-dive | Docker - Image Scanning, SBOMs & Signing | 07 - DevOps & Infrastructure/Docker/Docker - Image Scanning, SBOMs & Signing.md | ✅ 2026-11-07
- [x] T291 | deep-dive | Cloudflare - Turnstile & Bot Protection for Forms | 07 - DevOps & Infrastructure/Cloudflare/Cloudflare - Turnstile & Bot Protection for Forms.md | ✅ 2026-11-07
- [x] T292 | deep-dive | AI Agents - Multi-Agent Orchestration & Subagents | 13 - AI Engineering/AI Agents/AI Agents - Multi-Agent Orchestration & Subagents.md | ✅ 2026-11-07
- [x] T293 | deep-dive | Ethereum & EVM - Stablecoin Payments & On-Chain Settlement | 12 - Web3/Ethereum & EVM/Ethereum & EVM - Stablecoin Payments & On-Chain Settlement.md | ✅ 2026-11-07
- [x] T294 | maint | Link audit + MOC sync + refresh version_checked on 3 oldest notes | - | ✅ 2026-11-07
- [x] T295 | replenish | Next 12 tasks per CLAUDE.md §9 | - | ✅ 2026-11-09

### Wave 20 — Self-hosting, upgrades, i18n, location, services, memory, files, Expo, GraphQL, iOS native

- [x] T296 | deep-dive | Supabase - Self-Hosting with Docker & Coolify | 04 - Backend/Supabase/Supabase - Self-Hosting with Docker & Coolify.md | ✅ 2026-11-09
- [x] T297 | deep-dive | PostgreSQL - Major Version Upgrades & Migrations | 05 - Databases/PostgreSQL/PostgreSQL - Major Version Upgrades & Migrations.md | ✅ 2026-11-09
- [x] T298 | deep-dive | Next.js - Internationalization & Multi-Language Routing | 02 - Frontend/Next.js/Next.js - Internationalization & Multi-Language Routing.md | ✅ 2026-11-09
- [x] T299 | deep-dive | Flutter - Maps, Location & Geofencing | 03 - Mobile/Flutter/Flutter - Maps, Location & Geofencing.md | ✅ 2026-11-09
- [x] T300 | deep-dive | Coolify - One-Click Services & Compose Deployments | 07 - DevOps & Infrastructure/Coolify/Coolify - One-Click Services & Compose Deployments.md | ✅ 2026-11-10
- [x] T301 | deep-dive | Redis - Memory Management & Eviction Tuning | 05 - Databases/Redis/Redis - Memory Management & Eviction Tuning.md | ✅ 2026-11-10
- [x] T302 | deep-dive | n8n - Binary Data, Files & Data Tables | 08 - Automation/n8n/n8n - Binary Data, Files & Data Tables.md | ✅ 2026-11-10
- [x] T303 | deep-dive | React Native - Expo Router & EAS Builds | 03 - Mobile/React Native/React Native - Expo Router & EAS Builds.md | ✅ 2026-11-10
- [x] T304 | deep-dive | GraphQL - Schema Design & Pagination | 09 - Networking & APIs/GraphQL/GraphQL - Schema Design & Pagination.md | ✅ 2026-11-10
- [x] T305 | deep-dive | Swift - iOS Native Integration for Flutter Apps | 01 - Languages/Swift/Swift - iOS Native Integration for Flutter Apps.md | ✅ 2026-11-12
- [x] T306 | maint | Link audit + MOC sync + refresh version_checked on 3 oldest notes | - | ✅ 2026-11-12
- [x] T307 | replenish | Next 12 tasks per CLAUDE.md §9 | - | ✅ 2026-11-12

### Wave 21 — Payments, CDC, monitoring, a11y, motion, multi-arch, edge state, OWASP 2025, vector ops, integrations

- [x] T308 | deep-dive | Next.js - Payments with Stripe & Malaysian Gateways | 02 - Frontend/Next.js/Next.js - Payments with Stripe & Malaysian Gateways.md | ✅ 2026-11-12
- [x] T309 | deep-dive | PostgreSQL - Logical Replication & Change Data Capture | 05 - Databases/PostgreSQL/PostgreSQL - Logical Replication & Change Data Capture.md | ✅ 2026-11-12
- [x] T310 | deep-dive | n8n - Monitoring, Metrics & Alerting | 08 - Automation/n8n/n8n - Monitoring, Metrics & Alerting.md | ✅ 2026-11-13
- [x] T311 | deep-dive | Flutter - Accessibility & Semantics | 03 - Mobile/Flutter/Flutter - Accessibility & Semantics.md | ✅ 2026-11-13
- [x] T312 | deep-dive | Flutter - Animations & Motion | 03 - Mobile/Flutter/Flutter - Animations & Motion.md | ✅ 2026-11-13
- [x] T313 | deep-dive | Docker - Multi-Architecture Builds for ARM & x86 | 07 - DevOps & Infrastructure/Docker/Docker - Multi-Architecture Builds for ARM & x86.md | ✅ 2026-11-13
- [x] T314 | deep-dive | Cloudflare - KV, D1 & Durable Objects for Edge State | 07 - DevOps & Infrastructure/Cloudflare/Cloudflare - KV, D1 & Durable Objects for Edge State.md | ✅ 2026-11-13
- [x] T315 | deep-dive | OWASP Top 10 - Web Application Top 10 2025 in Practice | 10 - Security/OWASP Top 10/OWASP Top 10 - Web Application Top 10 2025 in Practice.md | ✅ 2026-11-14
- [x] T316 | deep-dive | Vector Databases - Qdrant & Dedicated Vector DB Operations | 05 - Databases/Vector Databases/Vector Databases - Qdrant & Dedicated Vector DB Operations.md | ✅ 2026-11-14
- [x] T317 | deep-dive | Supabase - Webhooks, pg_net & External Integrations | 04 - Backend/Supabase/Supabase - Webhooks, pg_net & External Integrations.md | ✅ 2026-11-14
- [x] T318 | maint | Link audit + MOC sync + refresh version_checked on 3 oldest notes | - | ✅ 2026-11-14
- [x] T319 | replenish | Next 12 tasks per CLAUDE.md §9 | - | ✅ 2026-11-14

### Wave 22 — Flutter+Supabase, cost control, audit trails, multi-instance n8n, custom domains, jobs, backups, Redis ops, support agents, edge logs

- [x] T320 | deep-dive | Flutter - Supabase Integration, Auth & Realtime | 03 - Mobile/Flutter/Flutter - Supabase Integration, Auth & Realtime.md | ✅ 2026-11-16
- [x] T321 | deep-dive | Supabase - Usage, Cost Control & Plan Limits | 04 - Backend/Supabase/Supabase - Usage, Cost Control & Plan Limits.md | ✅ 2026-11-16
- [x] T322 | deep-dive | PostgreSQL - Audit Logging & Change History | 05 - Databases/PostgreSQL/PostgreSQL - Audit Logging & Change History.md | ✅ 2026-11-16
- [x] T323 | deep-dive | n8n - Managing Multiple Client Instances | 08 - Automation/n8n/n8n - Managing Multiple Client Instances.md | ✅ 2026-11-16
- [x] T324 | deep-dive | Traefik - Custom Domains, ACME DNS-01 & Wildcard Certificates | 07 - DevOps & Infrastructure/Traefik/Traefik - Custom Domains, ACME DNS-01 & Wildcard Certificates.md | ✅ 2026-11-16
- [x] T325 | deep-dive | Next.js - Background Jobs, Cron & Long-Running Tasks | 02 - Frontend/Next.js/Next.js - Background Jobs, Cron & Long-Running Tasks.md | ✅ 2026-11-16
- [x] T326 | deep-dive | Linux Essentials - Backups with restic & Off-Site Storage | 07 - DevOps & Infrastructure/Linux Essentials/Linux Essentials - Backups with restic & Off-Site Storage.md | ✅ 2026-11-16
- [x] T327 | deep-dive | Redis - Observability, Slow Log & Latency Troubleshooting | 05 - Databases/Redis/Redis - Observability, Slow Log & Latency Troubleshooting.md | ✅ 2026-11-16
- [x] T328 | deep-dive | AI Agents - Customer Support Agents for WhatsApp & Messaging | 13 - AI Engineering/AI Agents/AI Agents - Customer Support Agents for WhatsApp & Messaging.md | ✅ 2026-11-16
- [x] T329 | deep-dive | Cloudflare - Logs, Analytics & Security Events | 07 - DevOps & Infrastructure/Cloudflare/Cloudflare - Logs, Analytics & Security Events.md | ✅ 2026-11-16
- [x] T330 | maint | Link audit + MOC sync + refresh version_checked on 3 oldest notes | - | ✅ 2026-11-17
- [x] T331 | replenish | Next 12 tasks per CLAUDE.md §9 | - | ✅ 2026-11-17

### Wave 23 — DB tests, mobile uploads, admin tables, locking, n8n approvals, zero-downtime, DR, local LLMs, typed queries, sessions

- [x] T332 | deep-dive | Supabase - Database Testing with pgTAP & Policy Tests | 04 - Backend/Supabase/Supabase - Database Testing with pgTAP & Policy Tests.md | ✅ 2026-11-17
- [x] T333 | deep-dive | Flutter - Camera, Image Picking & File Uploads | 03 - Mobile/Flutter/Flutter - Camera, Image Picking & File Uploads.md | ✅ 2026-11-17
- [x] T334 | deep-dive | Next.js - Admin Dashboards, Data Tables & Server-Side Filtering | 02 - Frontend/Next.js/Next.js - Admin Dashboards, Data Tables & Server-Side Filtering.md | ✅ 2026-11-17
- [x] T335 | deep-dive | PostgreSQL - Locking, Deadlocks & Concurrency Control | 05 - Databases/PostgreSQL/PostgreSQL - Locking, Deadlocks & Concurrency Control.md | ✅ 2026-11-17
- [x] T336 | deep-dive | n8n - Forms, Approvals & Human-in-the-Loop Workflows | 08 - Automation/n8n/n8n - Forms, Approvals & Human-in-the-Loop Workflows.md | ✅ 2026-11-17
- [x] T337 | deep-dive | Docker - Healthchecks, Restart Policies & Zero-Downtime Deploys | 07 - DevOps & Infrastructure/Docker/Docker - Healthchecks, Restart Policies & Zero-Downtime Deploys.md | ✅ 2026-11-17
- [x] T338 | deep-dive | Coolify - Server Migration & Disaster Recovery | 07 - DevOps & Infrastructure/Coolify/Coolify - Server Migration & Disaster Recovery.md | ✅ 2026-11-17
- [x] T339 | deep-dive | LLM APIs & SDKs - Local & Open-Weight Models with Ollama & vLLM | 13 - AI Engineering/LLM APIs & SDKs/LLM APIs & SDKs - Local & Open-Weight Models with Ollama & vLLM.md | ✅ 2026-11-17
- [x] T340 | deep-dive | TypeScript - Supabase Generated Types & Typed Queries | 01 - Languages/TypeScript/TypeScript - Supabase Generated Types & Typed Queries.md | ✅ 2026-11-18
- [x] T341 | deep-dive | Authentication & Authorization - Session Management & Account Recovery | 10 - Security/Authentication & Authorization/Authentication & Authorization - Session Management & Account Recovery.md | ✅ 2026-11-18
- [x] T342 | maint | Link audit + MOC sync + refresh version_checked on 3 oldest notes | - | ✅ 2026-11-18
- [x] T343 | replenish | Next 12 tasks per CLAUDE.md §9 | - | ✅ 2026-11-18

### Wave 24 — e-Invoicing, PDPA deletion, reporting SQL, perf, Flutter web, Workspace, document AI, hardening, Pages, disk ops

- [x] T344 | deep-dive | n8n - MyInvois e-Invoicing Integration | 08 - Automation/n8n/n8n - MyInvois e-Invoicing Integration.md | ✅ 2026-11-18
- [x] T345 | deep-dive | Supabase - Data Retention, PDPA & Account Deletion | 04 - Backend/Supabase/Supabase - Data Retention, PDPA & Account Deletion.md | ✅ 2026-11-19
- [x] T346 | deep-dive | PostgreSQL - Reporting Queries, Window Functions & Materialized Views | 05 - Databases/PostgreSQL/PostgreSQL - Reporting Queries, Window Functions & Materialized Views.md | ✅ 2026-11-19
- [x] T347 | deep-dive | Next.js - Performance Profiling & Bundle Optimization | 02 - Frontend/Next.js/Next.js - Performance Profiling & Bundle Optimization.md | ✅ 2026-11-19
- [x] T348 | deep-dive | Flutter - Web Support, PWA & Desktop Trade-offs | 03 - Mobile/Flutter/Flutter - Web Support, PWA & Desktop Trade-offs.md | ✅ 2026-11-19
- [x] T349 | deep-dive | n8n - Google Workspace & Sheets Integrations | 08 - Automation/n8n/n8n - Google Workspace & Sheets Integrations.md | ✅ 2026-11-19
- [x] T350 | deep-dive | AI Agents - Document Processing & Invoice Extraction | 13 - AI Engineering/AI Agents/AI Agents - Document Processing & Invoice Extraction.md | ✅ 2026-11-20
- [x] T351 | deep-dive | Docker - Container Hardening, Rootless & Seccomp | 07 - DevOps & Infrastructure/Docker/Docker - Container Hardening, Rootless & Seccomp.md | ✅ 2026-11-20
- [x] T352 | deep-dive | Cloudflare - Pages & Workers Static Assets for Frontends | 07 - DevOps & Infrastructure/Cloudflare/Cloudflare - Pages & Workers Static Assets for Frontends.md | ✅ 2026-11-20
- [x] T353 | deep-dive | Linux Essentials - Disk, Inodes & Log Rotation Troubleshooting | 07 - DevOps & Infrastructure/Linux Essentials/Linux Essentials - Disk, Inodes & Log Rotation Troubleshooting.md | ✅ 2026-11-20
- [x] T354 | maint | Link audit + MOC sync + refresh version_checked on 3 oldest notes | - | ✅ 2026-11-20
- [x] T355 | replenish | Next 12 tasks per CLAUDE.md §9 | - | ✅ 2026-11-21

### Wave 25 — SaaS billing, WhatsApp Flows, email, remote config, bulk imports, API keys, AI cost, email routing, Traefik plugins, Kafka Connect

- [x] T356 | deep-dive | Next.js - SaaS Subscription Billing & Plan Entitlements | 02 - Frontend/Next.js/Next.js - SaaS Subscription Billing & Plan Entitlements.md | ✅ 2026-11-21
- [x] T357 | deep-dive | n8n - WhatsApp Flows & Interactive Messages | 08 - Automation/n8n/n8n - WhatsApp Flows & Interactive Messages.md | ✅ 2026-11-21
- [x] T358 | deep-dive | Supabase - Transactional Email, Auth SMTP & Deliverability | 04 - Backend/Supabase/Supabase - Transactional Email, Auth SMTP & Deliverability.md | ✅ 2026-11-21
- [x] T359 | deep-dive | Flutter - Feature Flags, Remote Config & Forced Updates | 03 - Mobile/Flutter/Flutter - Feature Flags, Remote Config & Forced Updates.md | ✅ 2026-11-21
- [x] T360 | deep-dive | PostgreSQL - Bulk Imports, COPY & Legacy Data Migration | 05 - Databases/PostgreSQL/PostgreSQL - Bulk Imports, COPY & Legacy Data Migration.md | ✅ 2026-11-23
- [x] T361 | deep-dive | REST API - Rate Limiting & API Keys for Public APIs | 09 - Networking & APIs/REST API/REST API - Rate Limiting & API Keys for Public APIs.md | ✅ 2026-11-23
- [x] T362 | deep-dive | AI Evals & Observability - Cost Tracking & Budgets per Tenant | 13 - AI Engineering/AI Evals & Observability/AI Evals & Observability - Cost Tracking & Budgets per Tenant.md | ✅ 2026-11-23
- [x] T363 | deep-dive | Cloudflare - Email Routing & Email Workers | 07 - DevOps & Infrastructure/Cloudflare/Cloudflare - Email Routing & Email Workers.md | ✅ 2026-11-23
- [x] T364 | deep-dive | Traefik - Plugins, Geo-Blocking & Bot Filtering | 07 - DevOps & Infrastructure/Traefik/Traefik - Plugins, Geo-Blocking & Bot Filtering.md | ✅ 2026-11-23
- [x] T365 | deep-dive | Kafka - Kafka Connect & Debezium Pipelines | 06 - Messaging & Streaming/Kafka/Kafka - Kafka Connect & Debezium Pipelines.md | ✅ 2026-11-23
- [x] T366 | maint | Link audit + MOC sync + refresh version_checked on 3 oldest notes | - | ✅ 2026-11-23
- [x] T367 | replenish | Next 12 tasks per CLAUDE.md §9 | - | ✅ 2026-11-23

### Wave 26 — PG19, Flutter 3.50 migration, HA, CSP, CRMs, Redis 8 search, registries, Hyperdrive, voice agents, perf triage

- [x] T368 | deep-dive | PostgreSQL - Version 19 New Features & Upgrade Planning | 05 - Databases/PostgreSQL/PostgreSQL - Version 19 New Features & Upgrade Planning.md | ✅ 2026-11-23
- [x] T369 | deep-dive | Flutter - Migrating to 3.50 & Standalone Material Packages | 03 - Mobile/Flutter/Flutter - Migrating to 3.50 & Standalone Material Packages.md | ✅ 2026-11-24
- [x] T370 | deep-dive | Supabase - Read Replicas, High Availability & Multi-Region | 04 - Backend/Supabase/Supabase - Read Replicas, High Availability & Multi-Region.md | ✅ 2026-11-24
- [x] T371 | deep-dive | Next.js - Content Security Policy, Nonces & Security Headers | 02 - Frontend/Next.js/Next.js - Content Security Policy, Nonces & Security Headers.md | ✅ 2026-11-24
- [x] T372 | deep-dive | n8n - CRM Integrations with HubSpot, Zoho & Pipedrive | 08 - Automation/n8n/n8n - CRM Integrations with HubSpot, Zoho & Pipedrive.md | ✅ 2026-11-24
- [x] T373 | deep-dive | Redis - Search, JSON & Vector Sets in Redis 8 | 05 - Databases/Redis/Redis - Search, JSON & Vector Sets in Redis 8.md | ✅ 2026-11-24
- [x] T374 | deep-dive | Docker - Private Registries & Image Promotion | 07 - DevOps & Infrastructure/Docker/Docker - Private Registries & Image Promotion.md | ✅ 2026-11-25
- [x] T375 | deep-dive | Cloudflare - Hyperdrive & Connecting Workers to Postgres | 07 - DevOps & Infrastructure/Cloudflare/Cloudflare - Hyperdrive & Connecting Workers to Postgres.md | ✅ 2026-11-25
- [x] T376 | deep-dive | AI Agents - Voice Agents & Phone Automation | 13 - AI Engineering/AI Agents/AI Agents - Voice Agents & Phone Automation.md | ✅ 2026-11-25
- [x] T377 | deep-dive | Linux Essentials - Performance Troubleshooting with top, vmstat & iostat | 07 - DevOps & Infrastructure/Linux Essentials/Linux Essentials - Performance Troubleshooting with top, vmstat & iostat.md | ✅ 2026-11-25
- [x] T378 | maint | Link audit + MOC sync + refresh version_checked on 3 oldest notes | - | ✅ 2026-11-25
- [x] T379 | replenish | Next 12 tasks per CLAUDE.md §9 | - | ✅ 2026-11-26

### Wave 27 — Hono, analytics, crash reporting, Drizzle, Stripe Connect, accounting, code review, PostGIS, multi-tenant RAG, legacy PHP

- [x] T380 | deep-dive | Node.js - Hono APIs on Node, Bun & Workers | 04 - Backend/Node.js/Node.js - Hono APIs on Node, Bun & Workers.md | ✅ 2026-11-26
- [x] T381 | deep-dive | Next.js - Product Analytics with PostHog & Plausible | 02 - Frontend/Next.js/Next.js - Product Analytics with PostHog & Plausible.md | ✅ 2026-11-26
- [x] T382 | deep-dive | Flutter - Crash Reporting & Analytics with Sentry & Firebase | 03 - Mobile/Flutter/Flutter - Crash Reporting & Analytics with Sentry & Firebase.md | ✅ 2026-11-26
- [x] T383 | deep-dive | Supabase - Drizzle ORM & Typed SQL | 04 - Backend/Supabase/Supabase - Drizzle ORM & Typed SQL.md | ✅ 2026-11-26
- [x] T384 | deep-dive | Next.js - Marketplace Payments with Stripe Connect | 02 - Frontend/Next.js/Next.js - Marketplace Payments with Stripe Connect.md | ✅ 2026-11-28
- [x] T385 | deep-dive | n8n - Accounting Integrations with Xero, QuickBooks & SQL Accounting | 08 - Automation/n8n/n8n - Accounting Integrations with Xero, QuickBooks & SQL Accounting.md | ✅ 2026-11-28
- [x] T386 | deep-dive | Git - Code Review, PR Templates & Conventional Commits | 07 - DevOps & Infrastructure/Git/Git - Code Review, PR Templates & Conventional Commits.md | ✅ 2026-11-28
- [x] T387 | deep-dive | PostgreSQL - Geospatial with PostGIS for Delivery & Outlets | 05 - Databases/PostgreSQL/PostgreSQL - Geospatial with PostGIS for Delivery & Outlets.md | ✅ 2026-11-28
- [x] T388 | deep-dive | RAG - Multi-Tenant Knowledge Bases & Access Control | 13 - AI Engineering/RAG/RAG - Multi-Tenant Knowledge Bases & Access Control.md | ✅ 2026-11-28
- [x] T389 | deep-dive | Nginx - Reverse Proxy for Legacy PHP & WordPress Clients | 07 - DevOps & Infrastructure/Nginx/Nginx - Reverse Proxy for Legacy PHP & WordPress Clients.md | ✅ 2026-11-29
- [x] T390 | maint | Link audit + MOC sync + refresh version_checked on 3 oldest notes | - | ✅ 2026-11-29
- [x] T391 | replenish | Next 12 tasks per CLAUDE.md §9 | - | ✅ 2026-11-29

### Wave 28 — Cache Components, shared inbox, WhatsApp commerce, Riverpod 3, view transitions, Telegram, Tailwind v4, Windmill, time-series, CF Queues

- [x] T405 | deep-dive | Next.js - Cache Components Adoption & Migration | 02 - Frontend/Next.js/Next.js - Cache Components Adoption & Migration.md | ✅ 2026-11-29
- [x] T406 | deep-dive | Supabase - Building a Shared Inbox with Realtime & Assignments | 04 - Backend/Supabase/Supabase - Building a Shared Inbox with Realtime & Assignments.md | ✅ 2026-11-29
- [x] T407 | deep-dive | n8n - WhatsApp Commerce with Catalogs, Orders & Payments | 08 - Automation/n8n/n8n - WhatsApp Commerce with Catalogs, Orders & Payments.md | ✅ 2026-11-30
- [x] T408 | deep-dive | Flutter - Riverpod 3 Migration & Patterns | 03 - Mobile/Flutter/Flutter - Riverpod 3 Migration & Patterns.md | ✅ 2026-11-30
- [x] T409 | deep-dive | React - View Transitions & Animation in React 19.3 | 02 - Frontend/React/React - View Transitions & Animation in React 19.3.md | ✅ 2026-11-30
- [x] T410 | deep-dive | n8n - Telegram Bots & Internal Notifications | 08 - Automation/n8n/n8n - Telegram Bots & Internal Notifications.md | ✅ 2026-11-30
- [x] T411 | deep-dive | Tailwind CSS - Tailwind v4 Migration & CSS-First Config | 02 - Frontend/Tailwind CSS/Tailwind CSS - Tailwind v4 Migration & CSS-First Config.md | ✅ 2026-11-30
- [x] T412 | deep-dive | Windmill - Scripts, Flows & Approvals in Practice | 08 - Automation/Windmill/Windmill - Scripts, Flows & Approvals in Practice.md | ✅ 2026-12-17
- [x] T413 | deep-dive | PostgreSQL - Time-Series Data with Partitioning & BRIN | 05 - Databases/PostgreSQL/PostgreSQL - Time-Series Data with Partitioning & BRIN.md | ✅ 2026-12-17
- [x] T414 | deep-dive | Cloudflare - Queues & Workflows for Durable Edge Jobs | 07 - DevOps & Infrastructure/Cloudflare/Cloudflare - Queues & Workflows for Durable Edge Jobs.md | ✅ 2026-12-17
- [x] T415 | maint | Link audit + MOC sync + refresh version_checked on 3 oldest notes | - | ✅ 2026-12-17
- [x] T416 | replenish | Next 12 tasks per CLAUDE.md §9 | - | ✅ 2026-12-17

### Wave 29 — runtime patching, Vault, POS hardware, component library, load testing, MCP for client data, sales agents, RabbitMQ/NATS, dev containers, SSH offboarding

- [x] T417 | deep-dive | Node.js - Runtime Upgrades & Security Patching Across Projects | 04 - Backend/Node.js/Node.js - Runtime Upgrades & Security Patching Across Projects.md | ✅ 2026-12-17
- [x] T418 | deep-dive | Supabase - Vault, Secrets & Encrypted Columns | 04 - Backend/Supabase/Supabase - Vault, Secrets & Encrypted Columns.md | ✅ 2026-12-17
- [x] T419 | deep-dive | Flutter - Printing, Bluetooth & POS Hardware | 03 - Mobile/Flutter/Flutter - Printing, Bluetooth & POS Hardware.md | ✅ 2026-12-17
- [x] T420 | deep-dive | Next.js - UI Component Library with shadcn-ui & Storybook | 02 - Frontend/Next.js/Next.js - UI Component Library with shadcn-ui & Storybook.md | ✅ 2026-12-17
- [x] T421 | deep-dive | Testing Strategy - Load Testing with k6 | 04 - Backend/Testing Strategy/Testing Strategy - Load Testing with k6.md | ✅ 2026-12-17
- [x] T422 | deep-dive | Model Context Protocol - Exposing Client Business Data via MCP | 13 - AI Engineering/Model Context Protocol/Model Context Protocol - Exposing Client Business Data via MCP.md | ✅ 2026-12-18
- [x] T423 | deep-dive | AI Agents - Sales & Lead Qualification Agents | 13 - AI Engineering/AI Agents/AI Agents - Sales & Lead Qualification Agents.md | ✅ 2026-12-18
- [x] T424 | deep-dive | Message Queues - RabbitMQ & NATS in Practice | 06 - Messaging & Streaming/Message Queues/Message Queues - RabbitMQ & NATS in Practice.md | ✅ 2026-12-18
- [x] T425 | deep-dive | Docker - Local Development with Compose Watch & Dev Containers | 07 - DevOps & Infrastructure/Docker/Docker - Local Development with Compose Watch & Dev Containers.md | ✅ 2026-12-18
- [x] T426 | deep-dive | Linux Essentials - SSH Key Management & Access Offboarding | 07 - DevOps & Infrastructure/Linux Essentials/Linux Essentials - SSH Key Management & Access Offboarding.md | ✅ 2026-12-18
- [x] T427 | maint | Link audit + MOC sync + refresh version_checked on 3 oldest notes | - | ✅ 2026-12-22
- [x] T428 | replenish | Next 12 tasks per CLAUDE.md §9 | - | ✅ 2026-12-22

### Wave 30 — AI chat UIs, log drains, UUIDv7 keys, deep links, marketplace sync, Coolify API, WAF, browser agents, RAG freshness, canary releases

- [x] T429 | deep-dive | Next.js - AI Chat UIs with the Vercel AI SDK | 02 - Frontend/Next.js/Next.js - AI Chat UIs with the Vercel AI SDK.md | ✅ 2026-12-22
- [x] T430 | deep-dive | Supabase - Observability, Logs & Log Drains | 04 - Backend/Supabase/Supabase - Observability, Logs & Log Drains.md | ✅ 2026-12-22
- [x] T431 | deep-dive | PostgreSQL - Primary Keys, UUIDv7 & Sequences | 05 - Databases/PostgreSQL/PostgreSQL - Primary Keys, UUIDv7 & Sequences.md | ✅ 2026-12-22
- [x] T432 | deep-dive | Flutter - Deep Links, App Links & Universal Links | 03 - Mobile/Flutter/Flutter - Deep Links, App Links & Universal Links.md | ✅ 2026-12-25
- [x] T433 | deep-dive | n8n - Marketplace Integrations with Shopee, Lazada & TikTok Shop | 08 - Automation/n8n/n8n - Marketplace Integrations with Shopee, Lazada & TikTok Shop.md | ✅ 2026-12-25
- [x] T434 | deep-dive | Coolify - API, Webhooks & GitOps Automation | 07 - DevOps & Infrastructure/Coolify/Coolify - API, Webhooks & GitOps Automation.md | ✅ 2026-12-25
- [x] T435 | deep-dive | Cloudflare - WAF Custom Rules & DDoS Protection | 07 - DevOps & Infrastructure/Cloudflare/Cloudflare - WAF Custom Rules & DDoS Protection.md | ✅ 2026-12-25
- [x] T436 | deep-dive | AI Agents - Browser & Computer-Use Agents | 13 - AI Engineering/AI Agents/AI Agents - Browser & Computer-Use Agents.md | ✅ 2026-12-25
- [x] T437 | deep-dive | RAG - Incremental Sync, Re-Indexing & Knowledge Freshness | 13 - AI Engineering/RAG/RAG - Incremental Sync, Re-Indexing & Knowledge Freshness.md | ✅ 2026-12-27
- [x] T438 | deep-dive | Traefik - Load Balancing, Sticky Sessions & Canary Releases | 07 - DevOps & Infrastructure/Traefik/Traefik - Load Balancing, Sticky Sessions & Canary Releases.md | ✅ 2026-12-27
- [x] T439 | maint | Link audit + MOC sync + refresh version_checked on 3 oldest notes | - | ✅ 2026-12-27
- [x] T440 | replenish | Next 12 tasks per CLAUDE.md §9 | - | ✅ 2026-12-27

### Wave 31 — RHF forms & wizards, Flutter codegen, PostgREST, autovacuum, Redis clients, n8n database workflows, Workers AI, reasoning models, online evals, serving fine-tunes

- [x] T441 | deep-dive | Next.js - Complex Forms with React Hook Form, Zod & Multi-Step Wizards | 02 - Frontend/Next.js/Next.js - Complex Forms with React Hook Form, Zod & Multi-Step Wizards.md | ✅ 2026-12-27
- [x] T442 | deep-dive | Flutter - Code Generation with Freezed, json_serializable & build_runner | 03 - Mobile/Flutter/Flutter - Code Generation with Freezed, json_serializable & build_runner.md | ✅ 2026-12-30
- [x] T443 | deep-dive | Supabase - PostgREST Data API, Embedding & Pagination | 04 - Backend/Supabase/Supabase - PostgREST Data API, Embedding & Pagination.md | ✅ 2026-12-30
- [x] T444 | deep-dive | PostgreSQL - Vacuum, Bloat & Autovacuum Tuning | 05 - Databases/PostgreSQL/PostgreSQL - Vacuum, Bloat & Autovacuum Tuning.md | ✅ 2026-12-30
- [x] T445 | deep-dive | Redis - Client Connections, Pooling & Failover Handling in Node.js | 05 - Databases/Redis/Redis - Client Connections, Pooling & Failover Handling in Node.js.md | ✅ 2026-12-30
- [x] T446 | deep-dive | n8n - Postgres & Supabase Database Workflows | 08 - Automation/n8n/n8n - Postgres & Supabase Database Workflows.md | ✅ 2026-12-30
- [x] T447 | deep-dive | Cloudflare - Workers AI & AI Gateway | 07 - DevOps & Infrastructure/Cloudflare/Cloudflare - Workers AI & AI Gateway.md | ✅ 2026-12-31
- [x] T448 | deep-dive | LLM Fundamentals - Reasoning Models & Thinking Budgets | 13 - AI Engineering/LLM Fundamentals/LLM Fundamentals - Reasoning Models & Thinking Budgets.md | ✅ 2026-12-31
- [x] T449 | deep-dive | AI Evals & Observability - Online Evals, User Feedback & A-B Tests | 13 - AI Engineering/AI Evals & Observability/AI Evals & Observability - Online Evals, User Feedback & A-B Tests.md | ✅ 2026-12-31
- [x] T450 | deep-dive | Fine-tuning LLMs - Evaluating & Serving Fine-Tuned Models | 13 - AI Engineering/Fine-tuning LLMs/Fine-tuning LLMs - Evaluating & Serving Fine-Tuned Models.md | ✅ 2026-12-31
- [x] T451 | maint | Link audit + MOC sync + refresh version_checked on 3 oldest notes | - | ✅ 2026-12-31
- [x] T452 | replenish | Next 12 tasks per CLAUDE.md §9 | - | ✅ 2027-01-01

### Wave 32 — safe DDL, graceful shutdown, PDF generation, money and time, Traefik tuning, email triage, browser rendering, Coolify databases, adaptive Flutter, React rendering

- [x] T453 | deep-dive | PostgreSQL - Zero-Downtime Schema Changes & Safe DDL | 05 - Databases/PostgreSQL/PostgreSQL - Zero-Downtime Schema Changes & Safe DDL.md | ✅ 2027-01-01
- [x] T454 | deep-dive | Node.js - Graceful Shutdown, Timeouts & Keep-Alive Behind Proxies | 04 - Backend/Node.js/Node.js - Graceful Shutdown, Timeouts & Keep-Alive Behind Proxies.md | ✅ 2027-01-01
- [x] T455 | deep-dive | Next.js - PDF Invoices, Receipts & Report Generation | 02 - Frontend/Next.js/Next.js - PDF Invoices, Receipts & Report Generation.md | ✅ 2027-01-01
- [x] T456 | deep-dive | PostgreSQL - Money, Timestamps & Time Zones | 05 - Databases/PostgreSQL/PostgreSQL - Money, Timestamps & Time Zones.md | ✅ 2027-01-01
- [x] T457 | deep-dive | Traefik - HTTP-3, Compression, Timeouts & Large Uploads | 07 - DevOps & Infrastructure/Traefik/Traefik - HTTP-3, Compression, Timeouts & Large Uploads.md | ✅ 2027-01-02
- [x] T458 | deep-dive | n8n - Email Inbox Triage with Gmail, IMAP & Outlook | 08 - Automation/n8n/n8n - Email Inbox Triage with Gmail, IMAP & Outlook.md | ✅ 2027-01-02
- [x] T459 | deep-dive | Cloudflare - Browser Rendering for Screenshots, PDFs & Scraping | 07 - DevOps & Infrastructure/Cloudflare/Cloudflare - Browser Rendering for Screenshots, PDFs & Scraping.md | ✅ 2027-01-02
- [x] T460 | deep-dive | Coolify - Managed Databases, Internal Networking & Resource Limits | 07 - DevOps & Infrastructure/Coolify/Coolify - Managed Databases, Internal Networking & Resource Limits.md | ✅ 2027-01-02
- [x] T461 | deep-dive | Flutter - Responsive & Adaptive Layouts for Phone, Tablet & POS | 03 - Mobile/Flutter/Flutter - Responsive & Adaptive Layouts for Phone, Tablet & POS.md | ✅ 2027-01-02
- [ ] T462 | deep-dive | React - Rendering Performance, Memoization & React Compiler | 02 - Frontend/React/React - Rendering Performance, Memoization & React Compiler.md
- [ ] T463 | maint | Link audit + MOC sync + refresh version_checked on 3 oldest notes | -
- [ ] T464 | replenish | Next 12 tasks per CLAUDE.md §9 | -
