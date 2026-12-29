---
title: "Redis - Client Connections, Pooling & Failover Handling in Node.js"
aliases: [ioredis, node-redis, Redis reconnect, Redis failover]
type: deep-dive
domain: databases
tags: [domain/databases, type/deep-dive, topic/redis, topic/nodejs, lang/typescript]
status: draft
created: 2026-12-29
updated: 2026-12-29
version_checked: "ioredis 6.2.0 · redis (node-redis) 6.4.0 · BullMQ 6.9.3 (npm, 2026-12-29)"
parent: "[[Redis]]"
related: ["[[Redis - Persistence & High Availability]]", "[[Node.js]]", "[[Message Queues]]"]
---

# Redis - Client Connections, Pooling & Failover Handling in Node.js

> [!info] Deep dive of [[Redis]]

> [!abstract] TL;DR
> One long-lived multiplexed connection per process, plus dedicated ones for blocking and Pub/Sub. Decide what a command does while Redis is down: queue and wait, or fail fast. Failover can lose acknowledged writes whatever the client does.

## Concept
- Redis executes commands on one main thread; a single TCP connection pipelines many in-flight requests, so a SQL-style pool is usually unnecessary.
- Separate connections are required for:

| Use | Why |
|---|---|
| `BLPOP`, `XREAD BLOCK`, BullMQ workers | Blocks everything queued behind it |
| `SUBSCRIBE` (RESP2) | Connection enters subscriber mode |
| `WATCH` + `MULTI` | Watch state is per connection |

- Library choice: ioredis is maintained on a best-effort basis and its README recommends **node-redis** for new projects. BullMQ defaults to ioredis; recent releases also offer a node-redis client.

## How It Works
```mermaid
flowchart LR
  A[app command] --> Q{socket ready?}
  Q -- yes --> R[Redis primary]
  Q -- no --> O[offline queue]
  O -->|reconnect| R
  O -->|retry limit| E[reject]
```

- On disconnect the client retries with backoff; commands queue meanwhile (both libraries default to an offline queue).
- Defaults:

| Behaviour | ioredis | node-redis |
|---|---|---|
| Backoff | `2^(n-1) × 50` ms, cap 5 s, jitter < 200 ms | exponential, cap 2 s, 0–200 ms jitter |
| Queued command limit | `maxRetriesPerRequest: 20` | no retry count; `commandOptions.timeout` (default 5000 ms) rejects |
| Offline queue switch | `enableOfflineQueue` | `disableOfflineQueue` |
| Connect timeout | `connectTimeout` 10000 ms | `socket.connectTimeout` 5000 ms |

## Practical Usage
ioredis for request-path cache (fail fast):

```ts
import { Redis } from 'ioredis';

export const cache = new Redis(process.env.REDIS_URL!, {
  maxRetriesPerRequest: 1,
  enableOfflineQueue: false,
  connectTimeout: 2000,
  commandTimeout: 500,
});
cache.on('error', (e) => console.warn('[app:redis]', e.name, e.message));

export async function cached<T>(key: string, load: () => Promise<T>): Promise<T> {
  try {
    const hit = await cache.get(key);
    if (hit) return JSON.parse(hit) as T;
  } catch (e) {
    console.warn('[app:redis-get]', (e as Error).name, (e as Error).message);
  }
  const value = await load();
  cache.set(key, JSON.stringify(value), 'EX', 60).catch((e: Error) =>
    console.warn('[app:redis-set]', e.name, e.message));
  return value;
}
```

With `enableOfflineQueue: false`, commands sent before the first `ready` also reject; the fallback above covers it.

node-redis:

```ts
import { createClient } from 'redis';

const client = createClient({
  url: process.env.REDIS_URL,
  disableOfflineQueue: true,
  socket: {
    connectTimeout: 2000,
    reconnectStrategy: (retries) =>
      Math.min(2 ** retries * 50, 2000) + Math.floor(Math.random() * 200),
  },
});
client.on('error', (e) => console.warn('[app:redis]', e.name, e.message));
await client.connect();
```

Sentinel with ioredis, plus `READONLY` handling after a demotion:

```ts
const ha = new Redis({
  sentinels: [{ host: 's1', port: 26379 }, { host: 's2', port: 26379 }, { host: 's3', port: 26379 }],
  name: 'mymaster',
  reconnectOnError: (err) => (err.message.startsWith('READONLY') ? 2 : false),
});
```

Returning `2` reconnects and resends the failed command. BullMQ workers need the opposite of the cache client:

```ts
const connection = new Redis(process.env.REDIS_URL!, { maxRetriesPerRequest: null });
```

Graceful shutdown: stop taking work, close workers, then `quit()` (ioredis) or `close()` (node-redis).

## Patterns & Anti-patterns
| Pattern | When | Anti-pattern to avoid |
|---|---|---|
| Module-level singleton client | Servers and workers | `new Redis()` per request |
| Separate cache vs queue clients | Different failure policy | One config for both |
| Idempotent writes | Anything retried after reconnect | Blind `INCR` for money or quotas |
| Hash tags `{tenant}:key` | Cluster multi-key ops | Cross-slot `MGET`/Lua (`CROSSSLOT`) |
| HTTP/REST Redis or a warm global | Serverless | Opening TCP on every invocation |

## Performance & Trade-offs
- **Pipelining** removes round trips: ioredis `enableAutoPipelining: true`; node-redis batches commands issued in the same tick.
- **Pool** only for blocking or `WATCH` workloads; each connection costs server memory and counts against `maxclients`.
- **Connection budget:** `replicas × clients per process × (1 + workers)`; compare with `INFO clients`.
- **Timeouts:** `commandTimeout` rejects the promise but cannot unsend the command; the write may still apply.
- **Big values** (> ~100 KB) stall the shared connection for everyone.

## Tips & Reminders
> [!tip]
> - **In ZP's stack:** Next.js cache reads fail fast; n8n queue mode manages its own connection (tune it with `QUEUE_BULL_REDIS_*`).
> - Always attach an `error` listener; an unhandled `error` event can crash the process.
> - Test failover on staging: `redis-cli -p 26379 sentinel failover mymaster` while load runs.
> - Name connections (`connectionName` / `name`) so `CLIENT LIST` shows the owner.
> - Keep `tcp-keepalive` on; Docker/NAT silently drop idle sockets.

## Version Notes
| Version | Change |
|---|---|
| ioredis 6.1.0 | Maintenance-notification handoffs (`maintNotifications` options); Sentinel retry rework |
| ioredis 6.x | Default retry backoff is exponential with jitter (v5 used `min(times×50, 2000)`) |
| node-redis 4+ | Promise API, explicit `connect()`; v3 callback code does not port |
| node-redis 5+ | RESP3 support and client-side caching options |

## Critical Issues & Gotchas
> [!danger]
> - **Lost writes on failover:** replication is asynchronous. `min-replicas-to-write` narrows, and `WAIT` reduces, but neither gives strong consistency.
> - **Offline queue on request paths** turns a Redis outage into hung HTTP requests and memory growth.
> - **Resent commands** after reconnect can execute twice.
> - **`retryStrategy` returning non-number** stops reconnecting permanently.
> - **Docker Sentinel** may announce container IPs the app cannot reach; configure announce addresses or `natMap`.
> - **Secrets:** never log `REDIS_URL`; it contains the password. Use TLS (`rediss://`) across hosts.

## Related
- [[Redis]]
- [[Redis - Persistence & High Availability]]
- [[Node.js]]

## References
- https://github.com/redis/ioredis
- https://github.com/redis/node-redis/blob/master/docs/client-configuration.md
- https://docs.bullmq.io/guide/connections
