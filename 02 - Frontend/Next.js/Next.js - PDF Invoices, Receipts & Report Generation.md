---
title: Next.js - PDF Invoices, Receipts & Report Generation
aliases: [PDF generation, react-pdf, Puppeteer PDF, HTML to PDF, invoice PDF, receipt PDF, MyInvois QR]
type: deep-dive
domain: frontend
tags: [domain/frontend, type/deep-dive, topic/nextjs, topic/pdf, lang/typescript]
status: draft
created: 2027-01-01
updated: 2027-01-01
version_checked: "@react-pdf/renderer 4.9.2 · puppeteer 26.3.0 (Node >=22.12) · playwright 1.66.1 · pdf-lib 1.17.1 (npm registry) — 2027-01"
parent: "[[Next.js]]"
related: ["[[Supabase - Storage, Uploads & Image Transformations]]", "[[Next.js - Background Jobs, Cron & Long-Running Tasks]]", "[[Cloudflare - R2 Storage & Presigned Uploads]]", "[[n8n - MyInvois e-Invoicing Integration]]"]
---

# Next.js - PDF Invoices, Receipts & Report Generation

> [!info] Deep dive of [[Next.js]]

> [!abstract] TL;DR
> Use `@react-pdf/renderer` for structured documents and headless Chromium only when the PDF must match real HTML/CSS.
> Treat an issued invoice as **immutable**: render once from a data snapshot, store the file, and serve that file afterwards.

## Concept
| Approach | Fidelity | Cost | Pick it when… |
|---|---|---|---|
| `@react-pdf/renderer` | Own layout engine, flexbox subset, no CSS files | Pure JS, small | Invoices, receipts, statements |
| Puppeteer / Playwright | Full Chromium print engine | Browser binary, hundreds of MB of RAM | Existing HTML, charts, complex CSS |
| `pdf-lib` | Draw or fill at coordinates | Smallest | Stamping, merging, filling forms (no release since 2021) |
| Separate render service | Chromium behind an HTTP API | One more container | Several apps need PDFs |
| `window.print()` + print CSS | User's browser | Zero server cost | Casual "print this page" |

## How It Works
```mermaid
flowchart LR
  A[Issue invoice] --> B[Snapshot lines, tax, seller, buyer]
  B --> C[Queue render job]
  C --> D[Render PDF]
  D --> E[Private storage + sha256]
  E --> F[Signed URL on download]
```
- **react-pdf**: React components map to PDF primitives (`Document`, `Page`, `View`, `Text`). There is no DOM.
- **Chromium**: load HTML, wait for fonts and data, call `page.pdf()`. Print media styles apply.

## Practical Usage
**Route handler with react-pdf** (`app/api/invoices/[id]/pdf/route.tsx`):
```tsx
import { Document, Page, Text, View, renderToBuffer } from "@react-pdf/renderer";

export const runtime = "nodejs";

export async function GET(_: Request, ctx: { params: Promise<{ id: string }> }) {
  const { id } = await ctx.params;
  const inv = await getInvoiceForCurrentUser(id); // authorization lives here
  if (!inv) return new Response("Not found", { status: 404 });

  const pdf = await renderToBuffer(
    <Document title={inv.number}>
      <Page size="A4" style={{ padding: 32, fontSize: 10 }}>
        <Text>{inv.sellerName}</Text>
        {inv.lines.map((l) => (
          <View key={l.id} wrap={false} style={{ flexDirection: "row" }}>
            <Text style={{ flex: 1 }}>{l.description}</Text>
            <Text>{formatSen(l.amountSen)}</Text>
          </View>
        ))}
        <Text render={({ pageNumber, totalPages }) => `${pageNumber}/${totalPages}`} fixed
          style={{ position: "absolute", bottom: 16, right: 32 }} />
      </Page>
    </Document>,
  );

  return new Response(new Uint8Array(pdf), {
    headers: {
      "content-type": "application/pdf",
      "content-disposition": `attachment; filename="${safeName(inv.number)}.pdf"`,
      "cache-control": "private, no-store",
    },
  });
}
```
`getInvoiceForCurrentUser`, `formatSen` and `safeName` are your own helpers. If the bundler fails on the library, add it to `serverExternalPackages`.

**CJK and other non-Latin text** needs an embedded font. The built-in PDF fonts have no Chinese glyphs:
```tsx
import { Font } from "@react-pdf/renderer";
Font.register({ family: "NotoSansSC", src: "/app/fonts/NotoSansSC-Regular.ttf" });

// registering is not enough: apply it
<Page size="A4" style={{ fontFamily: "NotoSansSC" }}>{children}</Page>;
```

**Chromium** for HTML-faithful output:
```typescript
const browser = await puppeteer.launch();
try {
  const page = await browser.newPage();
  await page.setContent(html, { waitUntil: "load" });
  await page.evaluate(() => document.fonts.ready.then(() => undefined));
  return await page.pdf({ format: "A4", printBackground: true, preferCSSPageSize: true });
} finally {
  await browser.close();
}
```
```css
@page { size: A4; margin: 14mm; }
thead { display: table-header-group; }   /* repeat header on each page */
tr    { break-inside: avoid; }
```

**Wrong way**: rendering today's product price and company address into an invoice issued last year. Read from the snapshot.

## Patterns & Anti-patterns
| Pattern | When | Anti-pattern to avoid |
|---|---|---|
| Render once, store, serve | Legal documents | Re-rendering on every download |
| Worker queue for bulk runs | Month-end statements | Looping 500 renders inside one request |
| Private bucket + short signed URL | Any customer document | Public URLs with guessable invoice numbers |
| Integer minor units | All totals | Float sums that differ from the ledger by 1 sen |
| Golden-file test on extracted text | Template changes | Byte comparison (timestamps and IDs differ) |

## Performance & Trade-offs
- Rendering is CPU-bound and runs on the JavaScript thread for react-pdf. Large reports stall other requests: move them to a worker.
- Reuse one Chromium instance, open a new context per job, cap concurrency (start at 2 per 1 GB free RAM, then measure), and recycle the browser periodically.
- Images dominate file size. Resize logos before embedding.
- For exports above a few thousand rows, offer CSV or XLSX instead of a PDF.

## Tips & Reminders
> [!tip]
> - Keep one shared money and date formatter for screen and PDF.
> - In ZP's stack: run bulk renders in a [[Message Queues - BullMQ in Production|BullMQ]] worker on Coolify and store files in [[Supabase - Storage, Uploads & Image Transformations|Supabase Storage]] or [[Cloudflare - R2 Storage & Presigned Uploads|R2]].
> - Malaysia e-Invoice: a validated document's visual copy carries a QR code with the MyInvois validation link. Generate the final PDF **after** validation returns the IDs. See [[n8n - MyInvois e-Invoicing Integration]].
> - Personal data in PDFs falls under PDPA: set a retention period for stored files.

## Version Notes
- Puppeteer 25 raised the floor to Node 22; 26.3.0 declares `>=22.12.0`.
- `@react-pdf/renderer` 4.x peer range covers React 16.8 to 19.
- Pin exact renderer versions. Layout can shift between minors, so review golden files on upgrade.

## Critical Issues & Gotchas
> [!danger]
> - **HTML injection / SSRF**: customer-controlled HTML in Chromium can fetch internal URLs and local resources. Escape all values, disable JavaScript with `page.setJavaScriptEnabled(false)` if the template does not need it, and block outbound requests with request interception.
> - Do not run Chromium with `--no-sandbox` on untrusted content.
> - An IDOR on the download route leaks every customer's invoice. Authorize by tenant on each request, not only by ID.
> - Slim Docker images lack fonts and shared libraries. Text renders as blank boxes or Chromium fails to launch.

## Related
- [[Next.js]]
- [[Next.js - Background Jobs, Cron & Long-Running Tasks]] — where to run bulk renders
- [[Supabase - Storage, Uploads & Image Transformations]] — private buckets and signed URLs
- [[Cloudflare - R2 Storage & Presigned Uploads]] — alternative file store
- [[n8n - MyInvois e-Invoicing Integration]] — validation flow

## References
- https://react-pdf.org/
- https://pptr.dev/api/puppeteer.page.pdf
- https://playwright.dev/docs/api/class-page#page-pdf
- https://pdf-lib.js.org/
- https://developer.mozilla.org/en-US/docs/Web/CSS/@page
