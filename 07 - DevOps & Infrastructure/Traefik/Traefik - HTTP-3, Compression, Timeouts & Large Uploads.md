---
title: "Traefik - HTTP-3, Compression, Timeouts & Large Uploads"
aliases: ["Traefik timeouts", "Traefik large uploads", "Traefik HTTP/3"]
type: deep-dive
domain: devops
tags: [domain/devops, type/deep-dive, topic/traefik]
status: draft
created: 2027-01-02
updated: 2027-01-02
version_checked: "Traefik 3.7.12+ (CVE-2026-88012 fix floor) — 2027-01"
parent: "[[Traefik]]"
related: ["[[Cloudflare]]", "[[Coolify]]", "[[Nginx]]"]
---

# Traefik - HTTP-3, Compression, Timeouts & Large Uploads

> [!info] Deep dive of [[Traefik]]

> [!abstract] TL;DR
> HTTP/3 needs UDP 443, compression is an opt-in middleware, and current releases cut off any request body that takes longer than 60 s to arrive.
> For large files, do not proxy them: send clients straight to object storage.

## Concept
- **EntryPoint settings** (static config) control protocols and connection timeouts. A restart is needed to change them.
- **Middlewares** (dynamic config) control per-router behaviour: `compress`, `buffering`.
- **ServersTransport** (dynamic config) controls Traefik → backend timeouts.
- Three different limits apply to one upload: time to read the request, body size, and time waiting for the backend.

## How It Works
```mermaid
flowchart LR
  C[Client] -- "TCP 443 (h1/h2) or UDP 443 (h3)" --> E[EntryPoint: respondingTimeouts]
  E --> M[Router middlewares: buffering, compress]
  M --> T[ServersTransport: forwardingTimeouts]
  T --> B[Backend container]
```
- HTTP/3 is advertised through the `Alt-Svc` response header. The first request is TCP; later ones may switch to QUIC.
- `advertisedPort` overrides the port in `Alt-Svc` when the public port differs from the listening port.
- `readTimeout` covers the whole request including the body. Default is `60s` since v2.11.2; earlier releases defaulted to `0s` (none).
- `writeTimeout` defaults to `0s`; `idleTimeout` defaults to `180s`.
- `compress` negotiates on `Accept-Encoding` and encodes the response only.
- `buffering` reads the full body into memory or disk before forwarding, so it can enforce a size cap and return `413`.

## Practical Usage
Static config: HTTP/3 plus an upload-friendly timeout on the public entry point.

```yaml
entryPoints:
  websecure:
    address: ":443"
    http3:
      advertisedPort: 443
    transport:
      respondingTimeouts:
        readTimeout: 600s    # whole request, body included
        writeTimeout: 0s
        idleTimeout: 180s
```

Publish both protocols, or HTTP/3 silently never happens:

```yaml
services:
  traefik:
    image: traefik:v3.7   # confirm the running patch is >= 3.7.12
    ports:
      - "80:80"
      - "443:443/tcp"
      - "443:443/udp"
```

Dynamic config: compression, a body cap, and slow-backend timeouts.

```yaml
http:
  middlewares:
    gzip-text:
      compress:
        minResponseBodyBytes: 1024
        excludedContentTypes:
          - text/event-stream
    cap-upload:
      buffering:
        maxRequestBodyBytes: 26214400   # 25 MiB
        memRequestBodyBytes: 1048576    # spill to disk above 1 MiB
  serversTransports:
    slow-api:
      forwardingTimeouts:
        dialTimeout: 5s
        responseHeaderTimeout: 120s     # 0 = wait forever
```

Attach with Docker labels:

```yaml
labels:
  - traefik.http.routers.api.middlewares=gzip-text@file,cap-upload@file
  - traefik.http.services.api.loadbalancer.serverstransport=slow-api@file
```

Verify from outside:

```bash
curl -sI https://app.example.com | grep -i alt-svc
curl --http3-only -sI https://app.example.com        # needs an HTTP/3-capable curl
curl -sI -H 'Accept-Encoding: br, gzip' https://app.example.com | grep -i content-encoding
```

Common wrong way: setting `readTimeout: 0s` on the only public entry point to "fix" uploads. It removes slow-body protection for every route. Raise it to a bounded value, or add a second entry point or hostname for uploads.

## Patterns & Anti-patterns
| Pattern | When | Anti-pattern to avoid |
|---|---|---|
| Presigned direct-to-storage upload ([[Cloudflare - R2 Storage & Presigned Uploads]], Supabase Storage) | Files above a few tens of MB | Streaming video through Traefik and the app |
| Resumable or chunked upload (TUS, multipart) | Mobile networks | One request that must finish inside `readTimeout` |
| `buffering` only on upload routers | Need a hard size cap | Global buffering (breaks streaming, fills disk) |
| `compress` on HTML/JSON/JS | Text responses | Compressing images, video, archives |
| Job + polling for long work | Reports, AI calls over 100 s | Ever-larger proxy timeouts |

## Performance & Trade-offs
- **Timeouts stack:** the shortest one on the path wins. Cloudflare's proxy has its own origin response timeout (`524`) and a per-plan body limit (100 MB on Free and Pro), whatever Traefik allows.
- **HTTP/3 behind a proxied Cloudflare record:** the client's QUIC terminates at Cloudflare, so origin HTTP/3 adds nothing. Enable it at origin only for DNS-only hosts.
- **Compression costs CPU.** On a small VPS, let Cloudflare compress at the edge, or compress only at origin for DNS-only hosts.
- **Buffering costs memory and disk.** Concurrent large uploads multiply it.
- **Double compression:** if the app already sets `Content-Encoding`, Traefik leaves the response alone. Pick one layer to avoid confusion.
- **Large UDP traffic:** QUIC can be throttled by small kernel UDP buffers. Watch Traefik logs for buffer size warnings.

## Tips & Reminders
> [!tip]
> - In ZP's stack, [[Coolify]] owns the Traefik config. It passes static settings as command flags in the proxy compose file, so the `entryPoints` YAML above will not paste in as is: write `--entrypoints.https.transport.respondingTimeouts.readTimeout=600s` (match your entry point name), then restart the proxy.
> - Open UDP 443 in both the host firewall and the Hostinger panel firewall.
> - Symptom map: `413` = body cap, `504` = backend too slow, `524` = Cloudflare gave up, connection reset at exactly 60 s = `readTimeout`.
> - Test uploads with a throttled client: `curl --limit-rate 100k -F file=@big.bin https://...`

## Version Notes
- **v2.11.2:** `respondingTimeouts.readTimeout` default changed from `0s` to `60s`. It surprises upgrades from v2.11.1 or earlier, including straight to v3.
- **v3:** HTTP/3 is no longer experimental; the v2 `experimental.http3` flag must be removed.
- **3.7.12 / 2.11.56:** apply `respondingTimeouts` to HTTP/3 as well.

## Critical Issues & Gotchas
> [!danger]
> - **CVE-2026-88012** (medium, 5.3): `respondingTimeouts.readTimeout` was not applied to HTTP/3, so slow request bodies stayed open without limit. Affects v3.0.0 – 3.7.11 and v2.8.2 – 2.11.55. Upgrade before enabling HTTP/3. Older v3 minors get no backport.
> - Forgetting the UDP port mapping: `Alt-Svc` is sent, browsers try QUIC, fail and fall back. Nothing errors visibly.
> - Compressing `text/event-stream` can delay SSE and LLM token streaming. Exclude it explicitly.
> - `buffering` on a WebSocket or streaming route breaks the stream.

> [!warning] Unverified — check before relying on this
> `compress`, `buffering` and `serversTransport` option names come from prior knowledge; this run's searches only confirmed the entry point defaults and the CVE. Check them against the docs for your running version.

## Related
- [[Traefik]]
- [[Traefik - Middlewares, TLS & Routing]]
- [[Traefik - Observability & Troubleshooting]]
- [[Cloudflare]]

## References
- https://doc.traefik.io/traefik/reference/install-configuration/entrypoints/
- https://advisories.gitlab.com/golang/github.com/traefik/traefik/v3/CVE-2026-88012/
- https://doc.traefik.io/traefik/migration/v2-to-v3/
