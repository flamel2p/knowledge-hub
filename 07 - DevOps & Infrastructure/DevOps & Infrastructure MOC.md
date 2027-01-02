---
title: "DevOps & Infrastructure MOC"
aliases: ["DevOps & Infrastructure"]
type: moc
domain: devops
tags: [domain/devops, type/moc]
status: draft
created: 2026-09-28
updated: 2027-01-02
version_checked: "n/a"
parent: "[[00 - Home]]"
---

# DevOps & Infrastructure MOC

> [!abstract] Scope
> Containers, orchestration, PaaS, reverse proxies, edge, CI-CD, OS.

## Notes
- [[Docker]] — images, containers, Compose, Engine 29, runc escapes, UFW bypass
  - [[Docker - Dockerfile & Image Best Practices]]
  - [[Docker - Networking & Volumes]]
  - [[Docker - Compose Patterns for Production]]
  - [[Docker - Logging, Metrics & Resource Limits on a VPS]]
  - [[Docker - Image Scanning, SBOMs & Signing]]
  - [[Docker - Multi-Architecture Builds for ARM & x86]]
  - [[Docker - Healthchecks, Restart Policies & Zero-Downtime Deploys]]
  - [[Docker - Container Hardening, Rootless & Seccomp]]
  - [[Docker - Private Registries & Image Promotion]]
  - [[Docker - Local Development with Compose Watch & Dev Containers]]
- [[Coolify]] — self-hosted PaaS over SSH + Traefik; v4 stable, Jan 2026 critical CVEs
  - [[Coolify - Operations, Backups & Hardening]]
  - [[Coolify - Multi-Server, Build Servers & Scaling]]
  - [[Coolify - Preview Deployments, Environments & Secrets]]
  - [[Coolify - One-Click Services & Compose Deployments]]
  - [[Coolify - Server Migration & Disaster Recovery]]
  - [[Coolify - API, Webhooks & GitOps Automation]]
  - [[Coolify - Managed Databases, Internal Networking & Resource Limits]]
- [[Kubernetes]] — declarative orchestrator; Gateway API over retired Ingress NGINX, cgroup v2 only, k3s for small VPS
  - [[Kubernetes - Core Objects]]
  - [[Kubernetes - k3s vs Coolify for Small Teams]]
- [[Traefik]] — label-driven reverse proxy + ACME; Coolify default, v3.7, 2026 ForwardAuth-bypass CVEs, Docker socket risk
  - [[Traefik - Middlewares, TLS & Routing]]
  - [[Traefik - Observability & Troubleshooting]]
  - [[Traefik - Rate Limiting, ForwardAuth & Multi-Tenant Routing]]
  - [[Traefik - Custom Domains, ACME DNS-01 & Wildcard Certificates]]
  - [[Traefik - Plugins, Geo-Blocking & Bot Filtering]]
  - [[Traefik - Load Balancing, Sticky Sessions & Canary Releases]]
  - [[Traefik - HTTP-3, Compression, Timeouts & Large Uploads]]
- [[Cloudflare]] — DNS/CDN/WAF edge, Tunnel + Access, R2 zero-egress, Workers; 2025 global outages = concentration risk
  - [[Cloudflare - Zero Trust Tunnel & Access]]
  - [[Cloudflare - R2 Storage & Presigned Uploads]]
  - [[Cloudflare - Workers for Webhooks & Edge APIs]]
  - [[Cloudflare - DNS, Email Authentication & Domain Ops]]
  - [[Cloudflare - Caching Rules, CDN & Cache Purging]]
  - [[Cloudflare - Turnstile & Bot Protection for Forms]]
  - [[Cloudflare - KV, D1 & Durable Objects for Edge State]]
  - [[Cloudflare - Logs, Analytics & Security Events]]
  - [[Cloudflare - Pages & Workers Static Assets for Frontends]]
  - [[Cloudflare - Email Routing & Email Workers]]
  - [[Cloudflare - Hyperdrive & Connecting Workers to Postgres]]
  - [[Cloudflare - Queues & Workflows for Durable Edge Jobs]]
  - [[Cloudflare - WAF Custom Rules & DDoS Protection]]
  - [[Cloudflare - Workers AI & AI Gateway]]
  - [[Cloudflare - Browser Rendering for Screenshots, PDFs & Scraping]]
- [[Git]] — content-addressed DAG VCS; merge vs rebase, secret hygiene, clone-time CVEs, Git 3.0 (main, SHA-256)
  - [[Git - Branching, Releases & Recovery]]
  - [[Git - Monorepo Workflows with pnpm & Turborepo]]
  - [[Git - Code Review, PR Templates & Conventional Commits]]
- [[Linux Essentials]] — VPS operations: users/perms, systemd/journald, ss/nftables, disk/OOM triage, LTS distros, kernel CVEs
  - [[Linux Essentials - VPS Hardening Runbook]]
  - [[Linux Essentials - systemd, Logs & Troubleshooting]]
  - [[Linux Essentials - Networking, Firewalls & Tailscale]]
  - [[Linux Essentials - Backups with restic & Off-Site Storage]]
  - [[Linux Essentials - Disk, Inodes & Log Rotation Troubleshooting]]
  - [[Linux Essentials - Performance Troubleshooting with top, vmstat & iostat]]
  - [[Linux Essentials - SSH Key Management & Access Offboarding]]
- [[CI-CD]] — pipelines, deploy strategies, DORA; GitHub Actions → GHCR → Coolify; SHA-pinning after tj-actions compromise
  - [[CI-CD - GitHub Actions Security Hardening]]
  - [[CI-CD - Deploy Pipelines for Coolify & Flutter Releases]]
  - [[CI-CD - Secrets Management with SOPS & Infisical]]
- [[Nginx]] — event-driven web server/proxy/cache; stable 1.30, 2026 memory-safety CVEs, SPA/PHP-FPM container use
  - [[Nginx - Caching & Performance Tuning]]
  - [[Nginx - Security Hardening]]
  - [[Nginx - Reverse Proxy for Legacy PHP & WordPress Clients]]

## Planned
_None — all planned overviews are written; queued deep dives are listed under Notes as (planned)._

## Cross-domain Links
- [[00 - Home]]
