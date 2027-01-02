---
title: "Coolify - Managed Databases, Internal Networking & Resource Limits"
aliases: ["Coolify databases", "Coolify internal network"]
type: deep-dive
domain: devops
tags: [domain/devops, type/deep-dive, topic/coolify]
status: draft
created: 2027-01-02
updated: 2027-01-02
version_checked: "v4.7.13 latest per secondary reporting · 4.8.0 at rc.2 — 2027-01"
parent: "[[Coolify]]"
related: ["[[PostgreSQL]]", "[[Redis]]", "[[Docker]]"]
---

# Coolify - Managed Databases, Internal Networking & Resource Limits

> [!info] Deep dive of [[Coolify]]

> [!abstract] TL;DR
> Connect apps to databases over the Docker network with the internal URL, never a public port.
> Set memory limits: the default is none, so one container can starve the whole VPS.

## Concept
- A Coolify "database" is a container plus volume that Coolify provisions, backs up and shows credentials for. It is not a managed service: failover, tuning and major upgrades are yours.
- Each destination has a Docker network (default name `coolify`). Containers on the same network resolve each other by container name.
- Compose stacks get their own isolated network named after the resource UUID. Reaching a standalone database from a stack needs **Connect To Predefined Network**.

## How It Works
```mermaid
flowchart LR
  I[Internet] --> T[Traefik] --> A[App container]
  A -- "internal URL, network: coolify" --> P[(PostgreSQL)]
  A -- internal URL --> R[(Redis)]
  S[Compose stack, own network] -. "predefined network on" .-> P
```
1. Create the database; Coolify generates credentials and an internal URL on its configuration page.
2. Paste that URL into the app's environment variables as a secret.
3. Redeploy. The hostname is the database's container name, resolved by Docker DNS.
4. "Publicly available" starts a TCP proxy on a host port. Leave it off.

## Practical Usage
App environment (copy the real values from the UI):

```bash
DATABASE_URL="postgres://app:${DB_PASSWORD}@<db-uuid>:5432/app"
REDIS_URL="redis://default:${REDIS_PASSWORD}@<redis-uuid>:6379/0"
```

Compose stack that brings its own database, with limits and a healthcheck:

```yaml
services:
  api:
    image: ghcr.io/acme/api:1.4.2
    environment:
      - DATABASE_URL=postgres://app:${SERVICE_PASSWORD_DB}@db:5432/app
    depends_on:
      db:
        condition: service_healthy
    mem_limit: 512m
    cpus: 1.0
  db:
    image: postgres:17
    environment:
      - POSTGRES_USER=app
      - POSTGRES_PASSWORD=${SERVICE_PASSWORD_DB}
      - POSTGRES_DB=app
    volumes:
      - pgdata:/var/lib/postgresql/data
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U app"]
      interval: 5s
      retries: 10
    mem_limit: 1g
volumes:
  pgdata:
```

Admin access without exposing a port:

```bash
ssh vps 'docker exec -it <db-uuid> psql -U app -d app'
```

Check what is actually enforced:

```bash
docker stats --no-stream
docker inspect -f '{{.HostConfig.Memory}} {{.HostConfig.MemorySwap}}' <db-uuid>
docker network inspect coolify -f '{{range .Containers}}{{.Name}} {{end}}'
```

## Patterns & Anti-patterns
| Pattern | When | Anti-pattern to avoid |
|---|---|---|
| Standalone database resource | You want UI backups and shared use | Database buried in an app stack with no backup |
| Database inside the stack | Private to one app | Sharing it across stacks by guessing names |
| SSH tunnel for GUI tools | Occasional admin | Public port with a password only |
| One Redis per purpose | Queue vs cache | Evicting queue keys with a cache `maxmemory-policy` |
| Separate destination network | Isolating a client's resources | Every client on the one `coolify` network |

## Performance & Trade-offs
Resource Limits on a database: CPU limit, CPU set, CPU weight, memory reservation, memory limit, memory + swap limit. `0` means unlimited. Save, then restart or redeploy.

Starting budget for an 8 GB VPS (measure, then adjust):

| Container | Memory limit | Note |
|---|---|---|
| PostgreSQL | 2 GB | `shared_buffers` ≈ 25% of the limit |
| Redis | 512 MB | set `maxmemory` below the container limit |
| Apps | 512 MB – 1 GB each | Node: `--max-old-space-size` ≈ 75% |
| Host + Coolify + Traefik | leave ≥ 2 GB | builds spike memory |

- A hard limit protects neighbours but gets the container OOM-killed when exceeded.
- `work_mem` applies per sort/hash node per connection; many connections can blow a tight limit.
- CPU limits throttle rather than kill, but look like random latency.

## Tips & Reminders
> [!tip]
> - Schedule database backups to S3-compatible storage such as R2, and restore one before you trust it.
> - Builds on the same host compete with the database. Move builds to CI or a build server ([[Coolify - Multi-Server, Build Servers & Scaling]]).
> - Pin the image major version. A major PostgreSQL upgrade needs dump/restore or `pg_upgrade`, not a tag bump.
> - Keep the app in Singapore next to its database; a cross-region database turns each query into a visible delay.

## Version Notes
- From `4.0.0-beta.455`, Connect To Predefined Network is on by default for some resources; older deployments may need it enabled by hand. Verify per resource.
- v4.7.12 shipped bundled dependency security fixes. v4.8.0 is a release candidate: keep client servers on stable.

## Critical Issues & Gotchas
> [!danger]
> - **UFW does not protect published Docker ports.** A "publicly available" database is reachable despite UFW rules; use the provider firewall.
> - **Predefined network deadlock** (coollabsio/coolify issue #11295): the network is attached after `docker compose up -d` returns, so a health-gated `depends_on` service that needs it can hang the deploy.
> - **Shared network is not isolation:** any compromised container on `coolify` can try your database password. Use distinct credentials and least-privilege roles.
> - Deleting a resource can delete its volume. Read the confirmation options and take a backup first.

> [!warning] Unverified — check before relying on this
> The latest Coolify version comes from secondary reporting. Check the releases page before upgrading.

## Related
- [[Coolify]]
- [[Coolify - Operations, Backups & Hardening]]
- [[Docker - Networking & Volumes]]
- [[PostgreSQL]]
- [[Redis]]

## References
- https://coolify.io/docs/databases/configuration/resource-limits
- https://coolify.io/docs/services/configuration/networking
- https://coolify.io/docs/applications/build-packs/docker-compose
- https://github.com/coollabsio/coolify/issues/11295
- https://github.com/coollabsio/coolify/releases
