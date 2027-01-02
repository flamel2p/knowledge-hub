---
title: "Cloudflare - Browser Rendering for Screenshots, PDFs & Scraping"
aliases: ["Browser Run", "Cloudflare Browser Rendering"]
type: deep-dive
domain: devops
tags: [domain/devops, type/deep-dive, topic/cloudflare]
status: draft
created: 2027-01-02
updated: 2027-01-02
version_checked: "Browser Run (renamed 2026-04-15) limits and pricing — 2027-01"
parent: "[[Cloudflare]]"
related: ["[[n8n]]", "[[Next.js]]", "[[OWASP Top 10]]"]
---

# Cloudflare - Browser Rendering for Screenshots, PDFs & Scraping

> [!info] Deep dive of [[Cloudflare]]

> [!abstract] TL;DR
> Cloudflare renamed Browser Rendering to **Browser Run**: managed headless Chrome, billed by browser time (plus concurrency for Puppeteer/Playwright sessions).
> Use one-shot REST "Quick Actions" for simple output, and Puppeteer/Playwright in a Worker for multi-step flows.

## Concept
| Mode | Use for | Control |
|---|---|---|
| Quick Actions (REST or binding) | `/screenshot`, `/pdf`, `/markdown`, `/scrape`, `/crawl` | One request, one result |
| Browser binding + Puppeteer/Playwright | Login, clicking, multi-page flows | Full script |

It replaces running Chrome on your VPS, which costs hundreds of MB of RAM per instance and needs patching.

## How It Works
1. A request or Worker asks for a browser.
2. Cloudflare starts or reuses an isolated session.
3. The page loads, subject to navigation and action timeouts.
4. Output is returned; the session closes, or idles out (1 minute by default, extendable to 20 minutes with `keep_alive`).

Limits (defaults, not hard maximums):

| | Workers Free | Workers Paid |
|---|---|---|
| Browser time | 10 min/day | 10 h/month included, then $0.09/h |
| Quick Actions rate | 1 per 10 s | up to 30/s (check the limits page) |
| New browsers | 1 per 20 s | up to 3/s |
| Concurrent browsers | 3 | 200 default; Puppeteer/Playwright: 10 included, then $2.00 each (monthly average of daily peaks) |

Quick Action navigation timeout defaults to 30 s (max 60 s); the action timeout maximum is 5 minutes.

## Practical Usage
PDF from HTML you control (invoices, receipts):

```bash
curl -sS -X POST \
  "https://api.cloudflare.com/client/v4/accounts/$CF_ACCOUNT_ID/browser-rendering/pdf" \
  -H "Authorization: Bearer $CF_API_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"html":"<h1>INV-0001</h1>","pdfOptions":{"format":"a4","printBackground":true}}' \
  -o invoice.pdf
```
The path may also appear as `browser-run` in newer docs after the rename; confirm in the API reference.

Puppeteer in a Worker, for an allow-listed host only:

```ts
import puppeteer from "@cloudflare/puppeteer";

const ALLOWED = new Set(["app.example.com"]);

export default {
  async fetch(req: Request, env: { BROWSER: Fetcher; KEY: string }) {
    if (req.headers.get("x-api-key") !== env.KEY) return new Response("no", { status: 401 });
    const target = new URL(new URL(req.url).searchParams.get("url") ?? "");
    if (target.protocol !== "https:" || !ALLOWED.has(target.hostname))
      return new Response("blocked", { status: 400 });

    const browser = await puppeteer.launch(env.BROWSER);
    try {
      const page = await browser.newPage();
      await page.goto(target.href, { waitUntil: "networkidle0", timeout: 30_000 });
      return new Response(await page.screenshot(), { headers: { "content-type": "image/png" } });
    } finally {
      await browser.close();   // leaked sessions bill until idle timeout
    }
  },
};
```

```jsonc
// wrangler.jsonc
{
  "compatibility_date": "2026-03-24",
  "compatibility_flags": ["nodejs_compat"],
  "browser": { "binding": "BROWSER" }
}
```

## Patterns & Anti-patterns
| Pattern | When | Anti-pattern to avoid |
|---|---|---|
| Send `html` directly | You own the template | Rendering a private page and passing session cookies around |
| Queue + retry with backoff | Bulk PDFs | Fan-out that trips `429` |
| Store output in R2, return a link | Re-downloaded documents | Re-rendering the same invoice each time |
| Official API first | Data has an API | Scraping a marketplace against its terms |
| Wait for a specific selector | SPA content | Fixed sleeps |

## Performance & Trade-offs
- Quick Actions bill duration only; Puppeteer/Playwright also bill concurrency above 10. Slow third-party assets cost money. Block fonts, ads and video you do not need.
- Reusing one session across pages is cheaper than launching per page.
- HTML-to-PDF here vs a library (react-pdf, pdf-lib): the browser gives CSS fidelity; a library is cheaper and deterministic for fixed layouts.
- Versus self-hosted Playwright on [[Coolify]]: self-hosting wins at steady high volume, and loses on maintenance and isolation.

## Tips & Reminders
> [!tip]
> - On `429`, honour `Retry-After`. "Browser time limit exceeded for today" means the Free daily cap; it resets the next UTC day.
> - A `422` is most often a timeout: raise `gotoOptions.timeout` or relax `waitUntil`.
> - Embed fonts for Chinese text in PDFs; do not assume the renderer has your typeface.
> - In ZP's stack, call Quick Actions from [[n8n]] with an HTTP Request node and a token scoped to browser rendering only.

## Version Notes
- **2026-03-04:** paid REST rate limit raised (3 → 10 req/s), later raised again.
- **2026-04-15:** product renamed to Browser Run.
- **2026-08-20:** paid concurrency default raised (120 → 200 browsers).
- Quick Actions from the Worker binding (`quickAction()`) need compatibility date `2026-03-24` or later.

## Critical Issues & Gotchas
> [!danger]
> - **SSRF and open proxy:** an endpoint that renders any caller-supplied URL lets strangers browse from your account and bill you. Require auth and allow-list hosts. Check redirects too: the allow-list above only checks the first URL.
> - **Token scope:** an account-wide API token in a workflow is a full-account risk. Create a narrow token.
> - **Injected HTML:** escape customer data in templates; script in a rendered invoice runs in the browser session.
> - **Bot detection:** traffic is identifiable as automated. Sites with bot protection may block it; do not build a business process on bypassing them.
> - Scraping personal data brings PDPA duties, whatever tool collects it.

## Related
- [[Cloudflare]]
- [[Cloudflare - Workers for Webhooks & Edge APIs]]
- [[Cloudflare - Queues & Workflows for Durable Edge Jobs]]
- [[Cloudflare - R2 Storage & Presigned Uploads]]
- [[OWASP Top 10]]

## References
- https://developers.cloudflare.com/browser-run/limits/
- https://developers.cloudflare.com/browser-run/reference/timeouts/
- https://developers.cloudflare.com/changelog/product/browser-run/
- https://developers.cloudflare.com/changelog/post/2026-04-15-br-rename/
