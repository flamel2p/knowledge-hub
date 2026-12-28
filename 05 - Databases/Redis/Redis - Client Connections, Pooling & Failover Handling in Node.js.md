---
title: Redis - Client Connections, Pooling & Failover Handling in Node.js
aliases: [node-redis vs ioredis, Redis connection pooling Node.js, createClientPool, ioredis retryStrategy, Redis reconnect strategy, Redis Sentinel client Node, Redis Cluster client Node, maxRetriesPerRequest null, Next.js Redis singleton, Upstash REST]
type: deep-dive
domain: databases
tags: [domain/databases, type/deep-dive, topic/redis, topic/connection-pooling, topic/high-availability, lang/typescript]
status: draft
created: 2026-12-28
updated: 2026-12-28
version_checked: "node-redis 6.4.0 (5.12.5 maint) · ioredis 6.2.0 · BullMQ 6.9.3 · @upstash/redis 1.41.1 · Redis 8.10.2 — 2026-12"
parent: "[[Redis]]"
related: ["[[Node.js]]", "[[Redis - Persistence & High Availability]]", "[[Redis - Observability, Slow Log & Latency Troubleshooting]]", "[[Redis - Streams & Pub-Sub in Practice]]", "[[Message Queues - BullMQ in Production]]", "[[n8n - Queue Mode & Scaling]]", "[[Next.js]]"]
---

# Redis - Client Connections, Pooling & Failover Handling in Node.js

> [!info] Deep dive of [[Redis]]

> [!abstract] TL;DR
> In [[Node.js]], **one multiplexed connection per process** (auto-pipelined) handles all normal commands. Reach for a **dedicated connection or a pool** only for blocking commands (`BLPOP`, `XREAD BLOCK`), subscribers and `WATCH` transactions.
> Most outages are client-side config problems, not Redis bugs: unbounded offline queues, no command timeout, a missing `error` listener, or no `READONLY` handling after failover.
> For new code use **node-redis** (v6 is the current major). ioredis 6 is still maintained, on a best-effort basis, and BullMQ/n8n still use it.
> Both v6 majors switched to **RESP3 by default**.

## Concept
| Concern | node-redis (`redis`) | ioredis |
|---|---|---|
| Status (2026-12) | 6.4.0. Official Redis client, recommended for new projects. 5.12.x still gets patches | 6.2.0. README: "stable… maintenance on a best-effort basis" |
| Connection model | 1 socket, commands auto-pipelined per tick | 1 socket. `enableAutoPipelining: true` is opt-in |
| Pool | `createClientPool()` (v5+, replaced v4 `isolated` mode) | None. Create extra `new Redis()` / `.duplicate()` instances yourself |
| Reconnect | `socket.reconnectStrategy(retries, cause)` | `retryStrategy(times)` + `reconnectOnError(err)` |
| Per-command limits | v6: `commandTimeout` default **5 s** | `maxRetriesPerRequest` (default 20), `commandTimeout` (off by default) |
| Sentinel / Cluster | `createSentinel()`, `createCluster()` | `new Redis({ sentinels })`, `new Redis.Cluster()` |
| Protocol default | v6: RESP3 (opt out with `RESP: 2`) | v6: RESP3 (opt out with `protocol: 2`) |
| Used by | Redis docs, new libraries | **BullMQ**, **n8n (Bull)**, many older libraries |

**Why multiplexing works:** Redis executes commands one at a time on a single thread anyway. A pool of N sockets doesn't make `GET`/`SET` faster. It only adds memory and file descriptors on both sides. Pipelining over one socket already saturates the server for typical workloads.

**When a connection must be exclusive:**
- **Blocking reads** (`BLPOP`, `BLMOVE`, `XREADGROUP BLOCK`, `WAIT`). They park the socket, so every command queued behind them waits too.
- **Subscriber mode** (RESP2): once you `SUBSCRIBE`, the connection only accepts pub/sub commands. RESP3 relaxes this, but a separate subscriber client is still the sane default. See [[Redis - Streams & Pub-Sub in Practice]].
- **`WATCH` + `MULTI`**: `WATCH` state is per connection. Another request's commands interleaving on a shared socket corrupt the optimistic lock. A plain `MULTI` that is queued client-side and sent in one go is safe on a shared client.
- **Long Lua or `CLIENT` state** (`SELECT db`, `CLIENT TRACKING`): connection-scoped state leaks across callers.

## How It Works

```mermaid
stateDiagram-v2
  [*] --> connecting: connect()
  connecting --> ready: TCP/TLS + AUTH/HELLO + SELECT ok
  ready --> reconnecting: socket error / close
  reconnecting --> connecting: backoff delay elapsed
  reconnecting --> closed: strategy returns Error/false (node-redis) or null (ioredis)
  ready --> closed: close()/quit()
```

- **Handshake on every (re)connect**: TCP → TLS → `HELLO 3 AUTH user pass` (or `AUTH` + RESP2) → `SELECT` → `CLIENT SETNAME` → re-`SUBSCRIBE` on subscriber clients. ioredis' `enableReadyCheck` also polls `INFO` until the loading phase finishes after a restart.
- **Offline queue**: commands issued while disconnected are buffered and replayed on reconnect. That's fine for blips, but a 2-minute outage at 5k req/s means 600k promises in RAM and a thundering replay. Bound it, or fail fast.
- **In-flight commands at disconnect**: node-redis rejects them. ioredis re-sends them up to `maxRetriesPerRequest` times. **Non-idempotent commands (`INCR`, `LPUSH`) can apply twice** if the server executed a command but the reply was lost.
- **Sentinel**: the client asks sentinels `SENTINEL get-master-addr-by-name`, connects, verifies `ROLE`, and subscribes to `+switch-master` so it reconnects on failover. See [[Redis - Persistence & High Availability]].
- **Cluster**: the client caches the 16,384-slot map (`CLUSTER SLOTS`/`SHARDS`) and opens a connection per node. `MOVED slot host:port` means a permanent move, so the client refreshes the map. `ASK` means a slot is migrating: send `ASKING` then retry once, with no map update. `TRYAGAIN`/`CLUSTERDOWN` should be retried with backoff.
- **Replica reads**: Cluster replicas reject reads with `MOVED` unless the connection sends `READONLY`. Clients do that for you when `useReplicas: true` (node-redis) or `scaleReads: 'slave'` (ioredis) is set. Replica reads are eventually consistent.

## Practical Usage

### node-redis: shared client + pool + subscriber (TypeScript)
```ts
import { createClient, createClientPool } from "redis";

const url = process.env.REDIS_URL!; // rediss://user:pass@host:6380 for TLS
const socket = {
  connectTimeout: 5_000, keepAlive: true,
  reconnectStrategy: (retries: number, cause: Error) => {
    if (retries > 20) return new Error(`redis: giving up after ${retries}`, { cause }); // ends client
    return Math.min(2 ** retries * 50, 3_000) + Math.floor(Math.random() * 200); // jittered backoff
  },
};

export const redis = createClient({ url, socket, disableOfflineQueue: false, name: "api" });
redis.on("error", (e) => console.warn("[redis:client]", e.name, e.message)); // REQUIRED or process crashes
await redis.connect();
// Pool only for blocking / WATCH work
export const pool = createClientPool({ url, socket }, { minimum: 1, maximum: 10, acquireTimeout: 3_000 });
pool.on("error", (e) => console.warn("[redis:pool]", e.name, e.message));
await pool.connect();
await pool.blPop("jobs", 5); // leases one client for the duration of the block
await pool.execute(async (c) => {           // exclusive client: WATCH is safe
  await c.watch("stock:42");
  const n = Number(await c.get("stock:42"));
  return c.multi().set("stock:42", String(n - 1)).exec(); // throws WatchError on conflict → retry
});
// Subscriber = dedicated connection
export const sub = redis.duplicate({ name: "sub" });
sub.on("error", (e) => console.warn("[redis:sub]", e.name, e.message)); await sub.connect();
await sub.subscribe("events", (msg) => handle(msg));
```

### ioredis: production defaults + failover-aware reconnect
```ts
import Redis from "ioredis";
export const redis = new Redis(process.env.REDIS_URL!, {
  connectionName: "api", connectTimeout: 10_000,
  commandTimeout: 2_000,              // fail fast instead of hanging requests
  maxRetriesPerRequest: 3, enableOfflineQueue: true, // API traffic: bounded; BullMQ Workers: null
  retryStrategy: (times) => Math.min(times * 100, 3_000), // null = stop reconnecting
  reconnectOnError: (err) => (err.message.startsWith("READONLY") ? 2 : false), // 2 = reconnect + resend
  // protocol: 2,                     // pin RESP2 while upgrading 5 → 6
});
redis.on("error", (e) => console.warn("[redis:client]", e.name, e.message));
```

### Sentinel and Cluster
```ts
// node-redis Sentinel: master pool + optional replica reads
import { createSentinel, createCluster } from "redis";
const sentinel = createSentinel({
  name: "mymaster",
  sentinelRootNodes: [{ host: "s1", port: 26379 }, { host: "s2", port: 26379 }, { host: "s3", port: 26379 }],
  nodeClientOptions: { password: process.env.REDIS_PASSWORD }, masterPoolSize: 2, replicaPoolSize: 1,
});
await sentinel.connect();
await sentinel.use(async (c) => { /* exclusive lease for WATCH/blocking */ });
// node-redis Cluster with replica reads + Docker/NAT address mapping
const cluster = createCluster({
  rootNodes: [{ url: "redis://10.0.0.11:6379" }, { url: "redis://10.0.0.12:6379" }],
  defaults: { password: process.env.REDIS_PASSWORD, socket: { tls: true } },
  useReplicas: true,
  nodeAddressMap: { "172.18.0.5:6379": { host: "redis-1.internal", port: 6379 } },
});
// ioredis equivalents
new Redis({ sentinels: [{ host: "s1", port: 26379 }], name: "mymaster", sentinelPassword: process.env.SENTINEL_PW, password: process.env.REDIS_PASSWORD });
new Redis.Cluster([{ host: "10.0.0.11", port: 6379 }], { scaleReads: "slave",
  dnsLookup: (addr, cb) => cb(null, addr), // required for TLS clusters behind DNS (e.g. ElastiCache)
  redisOptions: { tls: {}, password: process.env.REDIS_PASSWORD },
});
```

### Next.js singleton (no new connection per `next dev` hot reload)
```ts
import { createClient, type RedisClientType } from "redis";
const g = globalThis as unknown as { __redis?: RedisClientType };
export const redis = g.__redis ?? createClient({ url: process.env.REDIS_URL });
if (!g.__redis) {
  redis.on("error", (e) => console.warn("[app:redis]", e.name, e.message));
  void redis.connect().catch((e) => console.warn("[app:redis-connect]", e.name, e.message));
  if (process.env.NODE_ENV !== "production") g.__redis = redis;
}
```
- Import it only from server code (`import "server-only"`). TCP clients don't run on the Edge runtime. There, use `@upstash/redis` (HTTP/REST, so no connection state) or a Worker binding. See [[Cloudflare - Workers for Webhooks & Edge APIs]].

### Graceful shutdown + health check
```ts
process.once("SIGTERM", async () => {
  server.close();                                   // stop new HTTP work
  await worker?.close();                            // BullMQ: finish active jobs
  const t = setTimeout(() => { redis.destroy(); sub.destroy(); }, 10_000); // hard stop (ioredis: disconnect())
  await Promise.allSettled([redis.close(), sub.close(), pool.close()]);    // v5+: close() = QUIT (ioredis: quit())
  clearTimeout(t);
});
// readiness, not liveness: a Redis blip must not restart every pod/container
app.get("/readyz", async (_req, res) => {
  const ok = redis.isReady && (await Promise.race([redis.ping(), sleep(500).then(() => "TIMEOUT")])) === "PONG";
  res.status(ok ? 200 : 503).end();
});
```

## Patterns & Anti-patterns
| Pattern | When | Anti-pattern to avoid |
|---|---|---|
| One shared client per process, created at module scope | All request/response commands | `createClient()` + `connect()` per HTTP request (connection storm, `maxclients`) |
| `duplicate()` for subscriber / blocking consumer | Pub/sub, `XREADGROUP BLOCK`, BullMQ Worker | Blocking commands on the shared API client (head-of-line blocking) |
| `createClientPool` / `pool.execute` | `WATCH` transactions, many concurrent blocking ops | A pool of 50 for plain `GET`/`SET` "for throughput" |
| Bounded retries + `commandTimeout` on API clients | User-facing latency SLOs | Default unbounded offline queue: requests hang for the whole outage |
| `maxRetriesPerRequest: null` on BullMQ Worker connections | Long-lived blocking job fetch | Reusing that same `null` connection for API calls (requests never fail) |
| `reconnectOnError` for `READONLY` | Sentinel/ElastiCache/managed failover via DNS | Keeping a socket to the demoted primary: every write errors until restart |
| Readiness probe pings Redis; liveness doesn't | Docker/[[Kubernetes]]/Coolify health checks | Liveness depends on Redis, so a 30 s blip restarts the whole fleet |

## Performance & Trade-offs
- **Connection budget**: `connected_clients` ≈ processes × (1 shared + subscribers + pool max + BullMQ 2 per Worker + 1 per QueueEvents). For example, 8 Next.js instances × 1 + 6 workers × 3 queues × 3 ≈ 62 connections. Redis `maxclients` defaults to **10000**, capped by `ulimit -n` minus 32. Managed and serverless plans often cap at 30–1000.
- **Memory per connection**: roughly 20 KB idle server-side, plus query and output buffers. Big replies to slow consumers grow `client-output-buffer-limit` buffers. Pub/sub defaults to `32mb 8mb 60` before Redis disconnects the client.
- **Auto-pipelining**: node-redis batches every command issued in the same event-loop tick into one write. ioredis' `enableAutoPipelining` does the same, typically +30–50% throughput under concurrency. Neither helps sequential `await` chains: batch those with `Promise.all`/`multi()`.
- **Timeouts layering**: `connectTimeout` (5 s node-redis / 10 s ioredis) < command timeout (1–5 s for APIs) < HTTP request timeout < load-balancer idle timeout. A command timeout only abandons the promise, so the server may still execute the command.
- **Keepalive and idle**: server `timeout 0` (default) never closes idle clients, so set 300+ if leaks pile up. `tcp-keepalive 300` (default) probes server-side. Client side, enable `socket.keepAlive` (node-redis v6 default initial delay is 30 s) so cloud NATs, load balancers and proxies (idle timeouts often 60–350 s) don't silently drop idle subscriber sockets.
- **TLS**: adds a 1–3 RTT handshake on every reconnect and roughly 5–15% CPU on both sides. Use `rediss://`, set `servername` when connecting by IP, and pin a CA for self-signed setups. Inside a single Docker network on one host, plaintext plus ACL auth is the usual trade-off.
- **Serverless**: every cold instance opens its own socket, and frozen instances keep half-dead ones. Prefer HTTP clients (`@upstash/redis`) on edge and short-lived functions. On long-lived containers ([[Coolify]]), TCP is faster and cheaper.

## Tips & Reminders
> [!tip] Defaults worth overriding
> - Always attach `.on("error")` to every client, pool, duplicate and cluster.
> - Name connections (`name` / `connectionName`). `CLIENT LIST` then shows `name=api` vs `name=sub`, so leaks are attributable (see [[Redis - Observability, Slow Log & Latency Troubleshooting]]).
> - Log `reconnecting` events with the attempt count; alert on sustained reconnect loops and rising `rejected_connections`. Make retried writes idempotent: `SET key v NX`, `INCR` behind an idempotency key, or Lua that checks state first.

> [!tip] In ZP's stack
> - **Next.js on Coolify** (standalone Node server): use the `globalThis` singleton above, `REDIS_URL=redis://default:<pw>@redis:6379` on the internal Docker network, no published port. See [[Next.js - Self-Hosting, Standalone Builds & ISR on Coolify]].
> - **BullMQ workers**: give each `Worker` its own ioredis connection with `maxRetriesPerRequest: null`. Producers inside API routes use a bounded-retry client. Details: [[Message Queues - BullMQ in Production]].
> - **n8n queue mode**: n8n's Bull uses ioredis, configured via `QUEUE_BULL_REDIS_HOST/PORT/PASSWORD/DB`, `QUEUE_BULL_REDIS_TLS=true` and `QUEUE_BULL_REDIS_CLUSTER_NODES`. `QUEUE_BULL_REDIS_TIMEOUT_THRESHOLD` (ms) controls how long n8n tolerates Redis being down before exiting. See [[n8n - Queue Mode & Scaling]].
> - **Cloudflare Workers / Vercel Edge**: use `@upstash/redis` over HTTPS. Don't ship node-redis/ioredis to edge bundles.

## Version Notes
| Version | Released | Change relevant to connections |
|---|---|---|
| node-redis 4.0 | 2021-11 | Promise API, auto-pipelining, `isolated` commands via internal isolation pool |
| node-redis 5.0 → 5.12.5 | 2025-04-30 → 2026-12-03 | Isolation pool removed, so use `createClientPool()`. `createSentinel()` added. `quit()`/`disconnect()` became `close()`/`destroy()`. RESP3 opt-in (`RESP: 3`). 5.12.x still patched for apps not yet on v6 |
| node-redis 6.0 → 6.4.0 | 2026-05-28 → 2026-11-23 | **RESP3 default**, **Node ≥ 20**, new defaults `keepAliveInitialDelay` 30 s and `commandTimeout` **5 s**. Sentinel pub/sub failover and cluster sharded pub/sub reconnect fixes. 6.4.0 is latest stable |
| ioredis 6.0 | 2026-07-31 | **RESP3 default** (`protocol: 2` to keep v5 behaviour), **Node ≥ 20**, "improved default connection resilience", cluster fix for circular `MOVED` |
| ioredis 6.1 / 6.2 | 2026 → 2026-12-14 | Smart client handoffs on Redis maintenance notifications (6.1). 6.2.0 latest |
| BullMQ 6.0 | 2026-07-30 | Pluggable backends (Redis, PostgreSQL). `ioredis` is now an **optional peer dependency**, so install it explicitly. `connection` option replaced by a `BackendFactory` |

> [!warning] Unverified — check before relying on this
> Whether BullMQ 6's Redis backend still *requires* `maxRetriesPerRequest: null`, and how fully it supports node-redis, wasn't confirmed in the changelog. Read the 6.x connection docs before migrating from 5.x. The exact behaviour of how node-redis 6's 5 s `commandTimeout` interacts with long blocking commands (`BLPOP key 30`) also needs checking: test it, or set an explicit timeout on blocking clients.

## Critical Issues & Gotchas
> [!danger] Missing `error` listener = crashed process
> node-redis clients are plain `EventEmitter`s: an unhandled `'error'` (ECONNREFUSED during a Redis restart) throws and kills the Node process, so a whole fleet can die on a 2-second Redis restart. ioredis only prints `[ioredis] Unhandled error event`, which hides the outage in noisy logs. Attach a listener on both.

> [!danger] RESP3 default changes reply shapes (v6 upgrades)
> Upgrading node-redis 5 → 6 or ioredis 5 → 6 flips to RESP3. Map, set and double replies (`HGETALL`, `CONFIG GET`, `XINFO`, `ZRANGE … WITHSCORES`, `CLIENT INFO`) can deserialize differently, and pub/sub messages arrive as push frames. Pin `RESP: 2` / `protocol: 2`, upgrade, run tests, then flip deliberately.

> [!danger] `READONLY You can't write against a read only replica`
> After a failover behind a stable DNS name or IP (managed Redis, Sentinel plus a proxy), existing sockets stay attached to the demoted primary. Without `reconnectOnError` (ioredis), or a reconnect-on-error handler that calls `destroy()` + `connect()`, every write fails until the process restarts.

> [!danger] Unbounded offline queue + retries = memory blow-up and duplicate writes
> Defaults buffer commands forever while disconnected, then replay them all at once. Retried in-flight `INCR`/`LPUSH`/`XADD` commands can double-apply. For API clients: `disableOfflineQueue`/`enableOfflineQueue: false` or a short command timeout, bounded retries, and idempotent writes.

> [!warning] Connection leaks
> Sources: `next dev` HMR without the `globalThis` cache, per-request `createClient()`, `duplicate()` without `close()`, serverless functions that never quit. Symptoms: `connected_clients` climbs steadily, then `ERR max number of clients reached`. Check `CLIENT LIST` grouped by `name=` and `age=`. Kill stragglers with `CLIENT KILL ID <id>`, and set `timeout 300` as a backstop.

> [!warning] Cluster behind Docker/NAT
> `CLUSTER SLOTS` advertises internal IPs, so clients outside the network get `MOVED 172.18.0.5:6379` and hang. Fix it with `cluster-announce-ip`/`cluster-announce-hostname` on the server, or `nodeAddressMap` (node-redis) / `natMap` (ioredis) on the client.

## Related
- [[Redis]] · [[Redis - Persistence & High Availability]] · [[Redis - Observability, Slow Log & Latency Troubleshooting]]
- [[Redis - Streams & Pub-Sub in Practice]] · [[Redis - Caching Patterns & Invalidation]] · [[Valkey]] · [[Node.js]] · [[TypeScript]] · [[Next.js]] · [[Next.js - Self-Hosting, Standalone Builds & ISR on Coolify]]
- [[Message Queues - BullMQ in Production]] · [[n8n - Queue Mode & Scaling]] · [[Cloudflare - Workers for Webhooks & Edge APIs]]

## References
- node-redis docs (Redis): https://redis.io/docs/latest/develop/clients/nodejs/
- node-redis releases (6.0.0 notes): https://github.com/redis/node-redis/releases/tag/redis%406.0.0
- node-redis pool / v4→v5 guide: https://github.com/redis/node-redis/blob/master/docs/v4-to-v5.md
- node-redis Sentinel & Cluster: https://github.com/redis/node-redis/blob/master/docs/sentinel.md · https://github.com/redis/node-redis/blob/master/docs/clustering.md
- ioredis README & 6.0.0 release: https://github.com/redis/ioredis · https://github.com/redis/ioredis/releases/tag/v6.0.0
- BullMQ changelog & connections: https://docs.bullmq.io/changelog · https://docs.bullmq.io/guide/connections
- Redis clients handling (maxclients, timeouts, output buffers): https://redis.io/docs/latest/develop/reference/clients/
- Cluster spec (MOVED/ASK/READONLY): https://redis.io/docs/latest/operate/oss_and_stack/reference/cluster-spec/
- Upstash Redis REST SDK: https://upstash.com/docs/redis/sdks/ts/overview
