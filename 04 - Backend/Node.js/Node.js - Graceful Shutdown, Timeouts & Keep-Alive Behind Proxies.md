---
title: Node.js - Graceful Shutdown, Timeouts & Keep-Alive Behind Proxies
aliases: [SIGTERM, graceful shutdown, keepAliveTimeout, headersTimeout, requestTimeout, 502 Bad Gateway, connection draining]
type: deep-dive
domain: backend
tags: [domain/backend, type/deep-dive, topic/nodejs, topic/reliability, lang/typescript]
status: draft
created: 2027-01-01
updated: 2027-01-01
version_checked: "Node.js 26.x / 24.x http docs — 2027-01"
parent: "[[Node.js]]"
related: ["[[Traefik]]", "[[Docker - Healthchecks, Restart Policies & Zero-Downtime Deploys]]", "[[Message Queues - BullMQ in Production]]", "[[WebSocket - Scaling & Reliability]]"]
---

# Node.js - Graceful Shutdown, Timeouts & Keep-Alive Behind Proxies

> [!info] Deep dive of [[Node.js]]

> [!abstract] TL;DR
> Two causes of deploy-time and random 502s: the process dies with requests in flight, or Node closes an idle connection the proxy is about to reuse.
> Handle `SIGTERM` with a deadline, and make Node's idle timeout **longer** than the proxy's.

## Concept
**Server timeouts** (defaults from the Node 24 and 26 docs):

| Setting | Default | Controls |
|---|---|---|
| `server.keepAliveTimeout` | 5000 ms | Idle time between requests on one connection |
| `server.keepAliveTimeoutBuffer` | 1000 ms | Extra socket time on top of the above (24.6+, 22.19+) |
| `server.headersTimeout` | min(60000, `requestTimeout`) | Time to receive the full request headers |
| `server.requestTimeout` | 300000 ms | Time to receive the whole request |

None of these limits how long your handler runs. Use `AbortSignal.timeout()` on outbound calls for that.

**Idle-timeout rule**: the side that sends requests (the proxy) must give up on an idle connection **first**.

| In front of Node | Proxy upstream idle | Node `keepAliveTimeout` |
|---|---|---|
| Traefik (`idleConnTimeout` default 90 s) | 90 s | 95 s |
| Nginx upstream `keepalive_timeout` default 60 s | 60 s | 65 s |
| Cloud load balancer | Check its idle setting | Idle setting + 5 s |

## How It Works
```mermaid
sequenceDiagram
  participant O as Orchestrator
  participant P as Proxy
  participant N as Node
  O->>N: SIGTERM
  N->>N: readiness returns 503
  P->>N: health check fails, stop routing
  N->>N: server.close(), finish in-flight
  N->>N: close queue workers, DB pools
  N-->>O: exit 0 (before SIGKILL)
```

`server.close()` stops accepting connections, and since Node 19 it also closes keep-alive connections that are idle **at the time of the call**. It waits for active requests, and a socket that turns idle later can stay open until `keepAliveTimeout`, so call `closeIdleConnections()` periodically while draining. It does not end upgraded WebSocket connections, and long SSE streams keep it open.

## Practical Usage
```typescript
import { createServer } from "node:http";
import { setTimeout as sleep } from "node:timers/promises";

let draining = false;
const server = createServer((req, res) => {
  if (req.url === "/readyz") {
    res.writeHead(draining ? 503 : 200).end();
    return;
  }
  if (draining) res.setHeader("connection", "close");
  handle(req, res);
});

server.keepAliveTimeout = 95_000;
server.headersTimeout = 100_000;
server.listen(3000);

async function shutdown(signal: string) {
  if (draining) return;
  draining = true;
  console.info(`[shutdown] ${signal}`);

  const force = setTimeout(() => {
    console.warn("[shutdown] deadline hit");
    server.closeAllConnections();
    process.exit(1);
  }, 25_000);
  force.unref();

  await sleep(5_000); // placeholder: health-check interval × failure threshold
  // close() only drops sockets that are idle right now, so keep reaping
  const reap = setInterval(() => server.closeIdleConnections(), 250);
  const closed = new Promise<void>((ok, fail) =>
    server.close((e) => {
      clearInterval(reap);
      if (e) fail(e);
      else ok();
    }),
  );
  for (const res of sseStreams) res.end(); // clients reconnect elsewhere
  await Promise.all([closed, worker.close()]); // BullMQ: finish active jobs
  await pool.end();       // pg pool
  process.exitCode = 0;
}

for (const s of ["SIGTERM", "SIGINT"] as const) {
  process.on(s, () => {
    shutdown(s).catch((e: Error) => {
      console.warn("[shutdown]", e.name, e.message);
      process.exit(1);
    });
  });
}
```
`handle`, `worker`, `pool` and `sseStreams` (a `Set` of open SSE responses) are your application objects.

**Signal delivery in [[Docker]]** — the common wrong way:
```dockerfile
CMD npm start                 # shell + npm sit between Docker and Node
```
Correct:
```dockerfile
CMD ["node", "dist/server.js"]
```

```yaml
services:
  api:
    init: true               # reaps zombies, forwards signals
    stop_grace_period: 30s   # default is 10s
```

**Next.js standalone**: the server handles `SIGTERM` itself. Set `NEXT_MANUAL_SIG_HANDLE=true` only if you replace that handling with your own.

**Outbound timeout**:
```typescript
const res = await fetch(url, { signal: AbortSignal.timeout(8_000) });
```

## Patterns & Anti-patterns
| Pattern | When | Anti-pattern to avoid |
|---|---|---|
| Readiness fails before close | Proxy health checks in use | Closing the listener the instant `SIGTERM` arrives |
| Hard deadline below the grace period | Always | Waiting forever on one slow request |
| Idempotent jobs | Queue workers | Assuming every job finishes before exit |
| Separate liveness and readiness | Orchestrators | Liveness that fails while draining (causes restarts) |
| Client reconnect logic | SSE and WebSocket | Expecting `server.close()` to end streams |

## Performance & Trade-offs
- A longer `keepAliveTimeout` holds more idle sockets. Behind one proxy the count is small.
- The pre-close delay adds that many seconds to every deploy. Match it to health-check interval × failure threshold.
- Draining needs a second healthy instance to be invisible to users. A single replica always has a gap unless the new container starts before the old one stops.
- A grace period longer than your slowest legitimate request protects it but slows rollbacks.

## Tips & Reminders
> [!tip]
> - Test it: run a slow request, send `docker stop`, and check that the request returns 200.
> - Log the shutdown start and finish. A missing "finish" line means `SIGKILL`.
> - In ZP's stack: on [[Coolify]] behind [[Traefik]], confirm the container health check and the stop grace period. Restart background workers with the same handler.

## Version Notes
| Version | Change |
|---|---|
| 18.0 | `requestTimeout` default became 300 s |
| 18.14 / 19.4 | `headersTimeout` default became min(60 s, `requestTimeout`) |
| 19.0 | `server.close()` closes idle connections |
| 22.19 / 24.6 | `keepAliveTimeoutBuffer` added |

## Critical Issues & Gotchas
> [!danger]
> - The default 5 s idle timeout is shorter than common proxy defaults. The result is intermittent 502s that load tests often miss.
> - Registering a `SIGTERM` listener removes Node's default exit. If the handler throws or never exits, the container waits until `SIGKILL`.
> - `process.exit()` right after a response can drop buffered logs and unflushed writes.
> - Retrying non-idempotent requests after a 502 can double-charge. See [[REST API - Webhooks & Idempotency]].

## Related
- [[Node.js]]
- [[Docker - Healthchecks, Restart Policies & Zero-Downtime Deploys]] — orchestration side
- [[Traefik - Load Balancing, Sticky Sessions & Canary Releases]] — health checks and routing
- [[Message Queues - BullMQ in Production]] — worker shutdown
- [[WebSocket - Scaling & Reliability]] — long-lived connections

## References
- https://nodejs.org/docs/latest-v26.x/api/http.html
- https://nodejs.org/api/process.html#signal-events
- https://doc.traefik.io/traefik/routing/services/#serverstransport
- https://nextjs.org/docs/app/guides/self-hosting
- https://docs.docker.com/reference/cli/docker/container/stop/
