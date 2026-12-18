---
title: Docker - Local Development with Compose Watch & Dev Containers
aliases: [docker compose watch, develop.watch, compose profiles, compose override, dev containers, devcontainer.json, VS Code dev containers, Codespaces, local dev environment, onboarding contractors, reproducible dev setup]
type: deep-dive
domain: devops
tags: [domain/devops, type/deep-dive, topic/docker, topic/developer-experience, topic/local-dev]
status: draft
created: 2026-12-18
updated: 2026-12-18
version_checked: "Docker Compose v2 (watch: sync, rebuild, sync+restart) · Dev Containers spec / VS Code extension · Docker Desktop & OrbStack (macOS) · Supabase CLI local stack — 2026-12"
parent: "[[Docker]]"
related: ["[[Docker - Compose Patterns for Production]]", "[[Supabase - Migrations, Branching & Local Development]]", "[[Git - Monorepo Workflows with pnpm & Turborepo]]", "[[Docker - Multi-Architecture Builds for ARM & x86]]", "[[CI-CD - Secrets Management with SOPS & Infisical]]", "[[Testing Strategy - Integration Testing with Testcontainers & Supabase]]"]
---

# Docker - Local Development with Compose Watch & Dev Containers

> [!info] Deep dive of [[Docker]]

> [!abstract] TL;DR
> - **Goal**: any developer or contractor clones a client repo and runs the full stack (Next.js, workers, Postgres/Supabase, Redis, n8n) in minutes, with the same versions as production.
> - **Compose for local services**: one `compose.yaml` with **profiles** (`app`, `workers`, `n8n`) and a `compose.override.yaml` for dev-only settings.
> - **`docker compose watch`** syncs source changes into containers, rebuilds on dependency changes, or restarts on config changes, with no bind-mount performance pain on macOS.
> - **Dev Containers** (`.devcontainer/devcontainer.json`) define the **editor's toolchain container** (Node version, pnpm, Supabase CLI, Flutter tools if needed). VS Code/Codespaces open the repo inside it.
> - **Keep the app runnable natively too**: many devs prefer `pnpm dev` on the host with only databases in Docker. Don't force containers where they slow people down.

## Concept
| Tool | Purpose | Pick it when… |
|---|---|---|
| `compose.yaml` + profiles | Run dependencies (DB, Redis, n8n, mail catcher) | Every project |
| `compose.override.yaml` | Dev-only ports, volumes, env | Separate dev vs prod concerns |
| `docker compose watch` | Hot-sync code into app containers | Running the app itself in Docker |
| Bind mounts | Simple live edits | Linux hosts. Small projects |
| Dev Containers | Reproducible toolchain + editor integration | Contractors, mixed OS, onboarding |
| Supabase CLI (`supabase start`) | Local Supabase stack | Supabase projects ([[Supabase - Migrations, Branching & Local Development]]) |
| Testcontainers | Ephemeral DBs in tests | Integration tests ([[Testing Strategy - Integration Testing with Testcontainers & Supabase]]) |

**Watch actions**:

| Action | Behaviour | Use for |
|---|---|---|
| `sync` | Copy changed files into the container | Source code with hot reload |
| `rebuild` | Rebuild image and recreate container | `package.json`, lockfile changes |
| `sync+restart` | Sync then restart the container | Config files read at startup |

## How It Works
```mermaid
flowchart LR
  DEV["Developer laptop (macOS/Windows/Linux)"] -->|"git clone"| REPO["Repo: compose.yaml, .devcontainer, .env.example"]
  REPO -->|"docker compose --profile app watch"| C["Containers: web (Next.js dev), worker, redis, mailpit"]
  REPO -->|"supabase start"| SB["Local Supabase (Postgres, Auth, Storage, Studio)"]
  REPO -->|"Reopen in Container"| DC["Dev container: Node 26, pnpm, Supabase CLI, gh"]
  C <-->|"file sync on save"| DEV
```

## Practical Usage
**compose.yaml with profiles and watch**:
```yaml
services:
  web:
    build: { context: ., target: dev }
    command: pnpm dev
    ports: ["3000:3000"]
    env_file: .env.local
    profiles: ["app"]
    develop:
      watch:
        - action: sync
          path: ./apps/web
          target: /app/apps/web
          ignore: [node_modules/, .next/]
        - action: rebuild
          path: ./pnpm-lock.yaml
  worker:
    build: { context: ., target: dev }
    command: pnpm --filter worker dev
    env_file: .env.local
    profiles: ["workers"]
    develop:
      watch:
        - action: sync+restart
          path: ./apps/worker/src
          target: /app/apps/worker/src
  redis:
    image: redis:8.10-alpine
    ports: ["6379:6379"]
  mailpit:                                   # catch outgoing emails locally
    image: axllent/mailpit:latest            # pin a version tag in your project
    ports: ["8025:8025", "1025:1025"]
```
```bash
docker compose up -d redis mailpit                # dependencies only (app runs natively)
docker compose --profile app --profile workers watch   # full stack with file sync
```
**Dev container** (`.devcontainer/devcontainer.json`):
```json
{
  "name": "client-app",
  "image": "mcr.microsoft.com/devcontainers/typescript-node:1-24-bookworm",
  "features": {
    "ghcr.io/devcontainers/features/docker-outside-of-docker:1": {},
    "ghcr.io/devcontainers/features/github-cli:1": {}
  },
  "postCreateCommand": "corepack enable && pnpm install && npm i -g supabase",
  "forwardPorts": [3000, 54321, 54323, 8025],
  "customizations": { "vscode": { "extensions": ["dbaeumer.vscode-eslint", "bradlc.vscode-tailwindcss"] } }
}
```
**`.env.example` committed, real secrets not**:
```bash
cp .env.example .env.local     # fill from the team's secret manager (Infisical/SOPS), never from chat
```
**Wrong way**:
```text
❌ Bind-mounting node_modules from macOS into Linux containers → native module mismatches, slow I/O
❌ One compose.yaml shared by dev and prod with dev ports open → accidental public DB ports in prod
❌ Real production secrets in .env committed to git            → leak to every contractor and fork
❌ Different Node/Postgres versions locally than in prod        → "works on my machine" bugs
```

## Patterns & Anti-patterns
| Pattern | When | Anti-pattern to avoid |
|---|---|---|
| Dependencies in Docker, app native (default) | Fast DX | Forcing everything into containers |
| Profiles for optional services (n8n, workers) | Large stacks | Starting 12 containers for a CSS fix |
| `watch` instead of bind mounts on macOS | Containerized app dev | Slow polling bind mounts |
| Same major versions as prod (Node, Postgres, Redis) | All projects | Drift |
| `.env.example` + secret manager | Secrets | Sharing `.env` over WhatsApp |
| Seed scripts for realistic local data | Testing UIs | Empty databases |
| Dev container for contractors | Onboarding | Long setup docs that go stale |

## Performance & Trade-offs
- **macOS file I/O**: Docker Desktop/OrbStack virtiofs improved bind mounts, but large `node_modules` trees are still slow. Keep `node_modules` inside the container, or run the app natively.
- **ARM laptops** (Apple Silicon) pull arm64 images. Ensure images are multi-arch, or set `platform` for amd64-only images ([[Docker - Multi-Architecture Builds for ARM & x86]]).
- **Dev containers** add startup time but eliminate toolchain drift. Worth it for teams and contractors, optional for a solo dev.
- **Resource use**: a full local stack (Supabase + n8n + app) can need 6–8 GB RAM. Profiles keep it manageable.

## Tips & Reminders
> [!tip] In ZP's stack
> - **Client handover/contractors**: a working `compose.yaml` + dev container + `.env.example` + seed script is part of a professional handover. It cuts onboarding from a day to an hour ([[Git - Monorepo Workflows with pnpm & Turborepo]]).
> - **Supabase projects**: use `supabase start` for the DB/Auth/Storage stack, and Compose only for Redis, n8n and mail catcher. Don't reinvent the Supabase stack.
> - **n8n locally**: run it in a `n8n` profile with a local Postgres, and import workflows from git for testing ([[n8n - Testing, Versioning & Deploying Workflows]]).

- Pin image versions in compose files, same as production.
- Use Mailpit to inspect auth/transactional emails locally.
- Document `make dev` / `pnpm dev:stack` shortcuts in the README.
- Clean up with `docker compose down -v` carefully: `-v` deletes local data volumes.

## Version Notes
| Date | Change relevant here |
|---|---|
| 2023 | `docker compose watch` (Compose v2.22) |
| 2024 | Watch GA. Dev Containers spec adoption broadens |
| 2025–26 | Compose include/profiles widely used. OrbStack common on macOS |

> [!warning] Unverified — check before relying on this
> The exact Compose version where `watch` became GA, current devcontainer base image tags, and Mailpit image versions weren't verified this run.

## Critical Issues & Gotchas
> [!danger] Local setups leaking production data or secrets
> Copying production `.env` files or database dumps to laptops spreads customer personal data and credentials to devices that get lost, shared or compromised. Use anonymized seed data, separate dev credentials, and a secret manager with per-environment access ([[CI-CD - Secrets Management with SOPS & Infisical]]).

> [!danger] Dev configuration leaking into production
> Reusing dev compose files on servers (published DB ports, debug modes, default passwords, `pnpm dev`) exposes services and runs unoptimized builds. Keep production compose separate (or via Coolify), and review published ports before deploy ([[Docker - Compose Patterns for Production]]).

- **Port conflicts** with locally installed Postgres/Redis. Remap ports in the override file.
- **File watchers** inside containers may need polling settings on some setups (`WATCHPACK_POLLING=true`).
- **Line endings** on Windows (CRLF) break shell scripts in containers. Use `.gitattributes`.
- **Volume data** persists across runs. Reset deliberately when schemas change.

## Related
- [[Docker]]
- [[Docker - Compose Patterns for Production]] — production compose (separate from dev)
- [[Supabase - Migrations, Branching & Local Development]] — local Supabase stack
- [[Git - Monorepo Workflows with pnpm & Turborepo]] — monorepo dev scripts
- [[Docker - Multi-Architecture Builds for ARM & x86]] — Apple Silicon compatibility
- [[CI-CD - Secrets Management with SOPS & Infisical]] — dev secrets handling

## References
- https://docs.docker.com/compose/how-tos/file-watch/
- https://docs.docker.com/compose/how-tos/profiles/
- https://containers.dev/implementors/json_reference/
- https://code.visualstudio.com/docs/devcontainers/containers
- https://supabase.com/docs/guides/local-development
