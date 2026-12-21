---
title: Next.js - PDF Generation, Invoices & Report Exports
aliases: [Next.js PDF, react-pdf renderer, invoice PDF Next.js, Gotenberg, Puppeteer PDF, HTML to PDF, CSV export Next.js, Excel export exceljs, pdf-lib, report exports]
type: deep-dive
domain: frontend
tags: [domain/frontend, type/deep-dive, topic/nextjs, topic/pdf, topic/reporting, lang/typescript]
status: draft
created: 2026-12-21
updated: 2026-12-21
version_checked: "Next.js 16.4.x · @react-pdf/renderer 4.x (React 19 since 4.1) · Gotenberg 8.38.1 (2026-10-15) · pdf-lib 1.17 · exceljs 4.x — 2026-12"
parent: "[[Next.js]]"
related: ["[[Next.js - Background Jobs, Cron & Long-Running Tasks]]", "[[Next.js - Admin Dashboards, Data Tables & Server-Side Filtering]]", "[[n8n - MyInvois e-Invoicing Integration]]", "[[Supabase - Storage, Uploads & Image Transformations]]", "[[Docker]]", "[[PostgreSQL - Reporting Queries, Window Functions & Materialized Views]]"]
---

# Next.js - PDF Generation, Invoices & Report Exports

> [!info] Deep dive of [[Next.js]]

> [!abstract] TL;DR
> - **Structured documents** (invoices, receipts, quotations): **`@react-pdf/renderer`** in a Node route handler. It's JSX, needs no browser and renders in tens of ms.
> - **Pixel-perfect HTML/CSS** (reports with charts, existing web pages): **Gotenberg** (headless Chromium in its own container) on the internal Docker network. Don't bundle Puppeteer into the Next.js image.
> - **Fill, merge or stamp existing PDFs** (government forms, letterheads): **`pdf-lib`**.
> - **Tabular exports**: stream **CSV** straight from [[PostgreSQL]]. Use **exceljs** only when the client needs formatting or formulas.
> - **Issued invoices are immutable**: render once, store the file and its SHA-256, and serve that copy. Don't re-render from current data.

## Concept
| Need | Tool | Runs where | Cold render | Notes |
|---|---|---|---|---|
| Invoice / receipt / quotation | `@react-pdf/renderer` | Next.js Node runtime | ~20–150 ms | Flexbox subset, own `StyleSheet`, embed fonts yourself |
| Report with charts, Tailwind HTML | Gotenberg (Chromium) | Sidecar container | ~300 ms–2 s | Full CSS, `@page`, headers/footers; ~0.5–1 GB RAM under load |
| DOCX/XLSX → PDF | Gotenberg (LibreOffice) | Sidecar container | 1–5 s | Client templates made in Word |
| Fill AcroForm / merge / watermark | `pdf-lib` | Anywhere (pure JS) | ms | Can't lay out text flow. Positions are absolute |
| Quick "print this page" | `window.print()` + print CSS | Browser | 0 | Not reproducible: depends on browser, margins, fonts |
| Spreadsheet export | CSV stream / `exceljs` | Node runtime | streaming | CSV for >50k rows; exceljs `stream.xlsx.WorkbookWriter` for big formatted files |

Decision rule: **data-shaped document → react-pdf; designed page → Chromium; existing PDF → pdf-lib.**

## How It Works
```mermaid
flowchart LR
  U[User clicks Download / Issue] --> A{Size}
  A -- "< ~5 s, single doc" --> RH["Route handler (runtime: nodejs)"]
  A -- "batch / big report" --> Q["Job queue: pgmq / BullMQ / n8n"]
  RH --> R1["@react-pdf → Buffer"]
  RH --> R2["POST HTML → gotenberg:3000"]
  Q --> W[Worker renders] --> S[(Storage: Supabase / R2)]
  R1 --> S
  R2 --> S
  S --> L[Signed URL, short TTL] --> U
  S --> H["documents row: path, sha256, version"]
```
- Route handlers that render PDFs **must use the Node runtime** (`export const runtime = 'nodejs'`, the default). The Edge runtime has no `fs` or font loading, and react-pdf's dependencies don't run there.
- Renders over a few seconds belong in a job, not a request. The user gets "Your report is being prepared" and a notification or email with a signed link ([[Next.js - Background Jobs, Cron & Long-Running Tasks]]).

## Practical Usage
### 1. Invoice with `@react-pdf/renderer`
```tsx
// lib/pdf/invoice.tsx
import { Document, Page, Text, View, Image, StyleSheet, Font } from '@react-pdf/renderer';
import path from 'node:path';

// Register once. Noto covers Latin + Chinese (Malaysian customer names); add Tamil if needed.
Font.register({ family: 'Noto', fonts: [
  { src: path.join(process.cwd(), 'assets/fonts/NotoSansSC-Regular.ttf') },
  { src: path.join(process.cwd(), 'assets/fonts/NotoSansSC-Bold.ttf'), fontWeight: 700 },
]});
Font.registerHyphenationCallback((w) => [w]); // stop mid-word hyphenation of IDs/emails

const s = StyleSheet.create({
  page: { padding: 32, fontFamily: 'Noto', fontSize: 9 },
  row: { flexDirection: 'row', borderBottomWidth: 0.5, borderColor: '#ddd', paddingVertical: 4 },
  num: { width: 70, textAlign: 'right' },
});

export function InvoicePdf({ inv }: { inv: InvoiceView }) {
  return (
    <Document title={`Invoice ${inv.number}`} author={inv.seller.name}>
      <Page size="A4" style={s.page}>
        <Text style={{ fontSize: 16, fontWeight: 700 }}>INVOICE {inv.number}</Text>
        {inv.lines.map((l) => (
          <View key={l.id} style={s.row} wrap={false}>
            <Text style={{ flex: 1 }}>{l.description}</Text>
            <Text style={s.num}>{l.qty}</Text>
            <Text style={s.num}>{l.amountFormatted}</Text>   {/* format money upstream, never floats */}
          </View>
        ))}
        {inv.myinvoisQr && <Image src={inv.myinvoisQr} style={{ width: 80, marginTop: 12 }} />}
        <Text fixed style={{ position: 'absolute', bottom: 16, right: 32 }}
          render={({ pageNumber, totalPages }) => `${pageNumber} / ${totalPages}`} />
      </Page>
    </Document>
  );
}
```
```tsx
// app/invoices/[id]/pdf/route.tsx  (JSX below, so .tsx)
import { renderToBuffer } from '@react-pdf/renderer';
export const runtime = 'nodejs';

export async function GET(_: Request, { params }: { params: Promise<{ id: string }> }) {
  const { id } = await params;
  const inv = await getInvoiceForCurrentUser(id);         // auth + tenant check FIRST
  if (!inv) return new Response('Not found', { status: 404 });
  if (inv.issuedPdfPath) return Response.redirect(await signedUrl(inv.issuedPdfPath, 60));
  const buf = await renderToBuffer(<InvoicePdf inv={toView(inv)} />); // drafts only
  return new Response(new Uint8Array(buf), { headers: {
    'Content-Type': 'application/pdf',
    'Content-Disposition': `inline; filename="DRAFT-${inv.number}.pdf"`,
    'Cache-Control': 'private, no-store',
  }});
}
```

### 2. HTML reports via Gotenberg on Coolify
```yaml
# docker-compose (Coolify): no public domain, internal network only
services:
  gotenberg:
    image: gotenberg/gotenberg:8.38.1        # pin; ':8' floats
    command: ["gotenberg", "--api-timeout=60s", "--chromium-auto-start", "--chromium-deny-list=^file:(?!//\\/tmp/).*"]
    mem_limit: 1g
    restart: unless-stopped
```
```ts
// lib/pdf/gotenberg.ts
export async function htmlToPdf(html: string): Promise<ArrayBuffer> {
  const fd = new FormData();
  fd.append('files', new Blob([html], { type: 'text/html' }), 'index.html'); // must be named index.html
  fd.append('paperWidth', '8.27'); fd.append('paperHeight', '11.7');         // A4, inches
  fd.append('marginTop', '0.4'); fd.append('printBackground', 'true');
  fd.append('waitForExpression', 'window.__chartsReady === true');           // wait for charts to finish
  const res = await fetch('http://gotenberg:3000/forms/chromium/convert/html', { method: 'POST', body: fd });
  if (!res.ok) throw new Error(`gotenberg ${res.status}`);
  return res.arrayBuffer();
}
```
Render the HTML yourself (a server-rendered React tree via `react-dom/server`, with Tailwind compiled into an inline `<style>`). Don't pass Gotenberg a URL to your authenticated app: cookies, auth walls and SSRF all become problems.

### 3. Stamp or fill an existing PDF with `pdf-lib`
```ts
import { PDFDocument, StandardFonts, rgb } from 'pdf-lib';
const pdf = await PDFDocument.load(templateBytes);
const form = pdf.getForm();
form.getTextField('company_name').setText(company.name);
form.flatten();                                         // make it non-editable
const page = pdf.getPage(0);
page.drawText('PAID', { x: 420, y: 760, size: 28, color: rgb(0.1, 0.6, 0.2),
  font: await pdf.embedFont(StandardFonts.HelveticaBold) });
const out = await pdf.save();
```
Standard fonts are WinAnsi only. Embed a TTF via `@pdf-lib/fontkit` for any non-Latin text.

### 4. Streaming CSV export (no memory blow-up)
```ts
// app/reports/orders.csv/route.ts
export const runtime = 'nodejs';
export async function GET() {
  const enc = new TextEncoder();
  const stream = new ReadableStream({
    async start(ctl) {
      ctl.enqueue(enc.encode('\uFEFForder_no,date,customer,total_myr\n')); // BOM so Excel reads UTF-8
      for await (const batch of ordersInBatches(5000)) {                   // keyset pagination
        ctl.enqueue(enc.encode(batch.map(toCsvRow).join('\n') + '\n'));
      }
      ctl.close();
    },
  });
  return new Response(stream, { headers: {
    'Content-Type': 'text/csv; charset=utf-8',
    'Content-Disposition': 'attachment; filename="orders.csv"',
  }});
}
// toCsvRow must quote fields and neutralise formula injection: prefix cells starting with = + - @ with '
```

## Patterns & Anti-patterns
| Pattern | When | Anti-pattern to avoid |
|---|---|---|
| Render once at "issue", store PDF + sha256 + template version | Invoices, receipts, credit notes | Re-rendering issued invoices from today's data (address or tax changes alter history) |
| Draft watermark + `no-store` for unissued docs | Previews | Caching PDFs on a CDN with customer data |
| Gotenberg as an internal-only service | HTML/Office conversion | Chromium inside the Next.js container (+400 MB image, zombie processes, OOM) |
| Job queue + signed link for >5 s renders | Monthly statements, bulk exports | 60 s request timeouts behind Traefik/Cloudflare (CF default 100 s) |
| Money formatted from integer sen / `numeric` | All financial docs | `toFixed(2)` on JS floats |
| Fonts committed under `assets/fonts` | Multilingual names | Relying on system fonts (Alpine images have none) |

## Performance & Trade-offs
- **react-pdf** is CPU-bound and synchronous inside `renderToBuffer`. A 30-page table can block the event loop for about 1 s. For bulk jobs, render in a worker thread or a separate worker container.
- **Chromium** costs RAM: about 150–300 MB per concurrent conversion. On a 4–8 GB Hostinger KVM, cap Gotenberg with `mem_limit` and queue conversions. Don't fan out 50 at once.
- Large tables: react-pdf `wrap` and `fixed` headers work, but layout cost grows with nodes. Above about 2,000 rows, offer CSV/XLSX instead of a PDF nobody reads.
- `exceljs` in-memory workbooks use about 10× the data size. Use `ExcelJS.stream.xlsx.WorkbookWriter` above ~20k rows.
- Store generated files in [[Supabase - Storage, Uploads & Image Transformations|Supabase Storage]] or [[Cloudflare - R2 Storage & Presigned Uploads|R2]] with short-TTL signed URLs (60–300 s).

## Tips & Reminders
> [!tip] In ZP's stack
> - Malaysian e-invoices: after MyInvois validation, put the **validation QR code / link** on the visual invoice. Generate the QR server-side (`qrcode` → data URL) from the UUID and long ID returned by the API ([[n8n - MyInvois e-Invoicing Integration]]).
> - Keep a `documents` table: `id, tenant_id, kind, number, storage_path, sha256, template_version, issued_at`. RLS by tenant, and storage policies that mirror it.
> - Number invoices from a per-tenant **counter row** (`update invoice_counters set next = next + 1 … returning next` in the issuing transaction). That's gapless and race-free. Postgres `SEQUENCE`s leave gaps on rollback, and `count(*) + 1` produces duplicates.

> [!tip] Testing
> - Snapshot the **view model** passed to the template, not the PDF bytes (bytes include timestamps and IDs).
> - Visual check: `pdftoppm -png -r 72 out.pdf page` in CI-free local scripts, then compare PNGs.

## Version Notes
| Version | Change |
|---|---|
| Next.js 14.1.1+ | Fixed `ba.Component is not a constructor` with react-pdf in the App Router. On older versions, add `@react-pdf/renderer` to server external packages |
| Next.js 15+ | `serverExternalPackages` (stable, renamed from `experimental.serverComponentsExternalPackages`) for packages with native/binary deps |
| @react-pdf/renderer 4.1 | React 19 support |
| Gotenberg 8.x | 8.34.0 (2026-06) blocks LibreOffice content linked from untrusted locations. Latest seen 8.38.1 (2026-10-15). `8-chromium` image variant (~480 MB vs ~670 MB full) |

> [!warning] Unverified — check before relying on this
> The latest `@react-pdf/renderer` 4.x minor and the Gotenberg patch version came from mirrors, not official release pages. Check npm and GitHub releases before pinning.

## Critical Issues & Gotchas
> [!danger] SSRF and local file reads through Chromium
> Rendering user-controlled HTML (notes, descriptions, rich text) in Chromium lets `<img src="http://169.254.169.254/...">` or `<iframe src="file:///etc/passwd">` reach internal services or files. Escape all user content, keep Gotenberg off public networks, and use `--chromium-deny-list` / `--chromium-allow-list`. Never point it at URLs taken from requests.

> [!danger] CSV/Excel formula injection
> A customer named `=HYPERLINK("http://evil","Click")` becomes a live formula when finance opens the export. Prefix cells starting with `=`, `+`, `-`, `@`, tab or CR with `'`.

> [!danger] Leaking other tenants' documents
> PDF routes are often written quickly and skip the tenant check (`/invoices/123/pdf`). Do the same authorisation as the HTML page, use unguessable IDs, and serve stored files only through short-lived signed URLs.

> [!warning] Gotchas
> - Missing glyphs render as blank boxes, with no error. Test with Chinese and Tamil names before launch.
> - react-pdf supports a subset of CSS: no grid, no `calc()`, limited `%` units. Don't port Tailwind markup.
> - Gotenberg's `index.html` must use that exact name, and assets must be sent as extra `files` parts or inlined.
> - `Content-Disposition` filenames with non-ASCII characters need `filename*=UTF-8''...` encoding.

## Related
- [[Next.js]]
- [[Next.js - Background Jobs, Cron & Long-Running Tasks]] — queueing big renders
- [[Next.js - Admin Dashboards, Data Tables & Server-Side Filtering]] — export buttons on filtered tables
- [[PostgreSQL - Reporting Queries, Window Functions & Materialized Views]] — the data behind reports
- [[n8n - MyInvois e-Invoicing Integration]] — validated e-invoice QR codes
- [[AI Agents - Document Processing & Invoice Extraction]] — the reverse direction: reading PDFs

## References
- https://react-pdf.org/compatibility
- https://react-pdf.org/fonts
- https://gotenberg.dev/docs/routes
- https://github.com/gotenberg/gotenberg/releases
- https://pdf-lib.js.org/
- https://owasp.org/www-community/attacks/CSV_Injection
