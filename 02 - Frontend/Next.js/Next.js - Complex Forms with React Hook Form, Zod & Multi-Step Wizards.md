---
title: Next.js - Complex Forms with React Hook Form, Zod & Multi-Step Wizards
aliases: [React Hook Form Next.js, RHF server actions, zodResolver, multi-step form, form wizard, useFieldArray, dynamic form rows, invoice line items form, shared Zod schema]
type: deep-dive
domain: frontend
tags: [domain/frontend, type/deep-dive, topic/nextjs, topic/forms, topic/validation, lang/typescript]
status: draft
created: 2026-12-27
updated: 2026-12-27
version_checked: "react-hook-form 7.82.x stable (8.0.0-beta.3 not GA) · @hookform/resolvers 5.x with zod 4 · Next.js 16.4 Server Actions — 2026-12"
parent: "[[Next.js]]"
related: ["[[React - Forms, Actions & Optimistic UI]]", "[[Next.js - Server Actions, Mutations & Security]]", "[[TypeScript - Runtime Validation with Zod & Type-Safe APIs]]", "[[Next.js - UI Component Library with shadcn-ui & Storybook]]", "[[Supabase - Storage, Uploads & Image Transformations]]", "[[Next.js - Error Handling, Logging & Observability]]"]
---

# Next.js - Complex Forms with React Hook Form, Zod & Multi-Step Wizards

> [!info] Deep dive of [[Next.js]]

> [!abstract] TL;DR
> Simple forms use native `<form action>` + `useActionState` (see [[React - Forms, Actions & Optimistic UI]]). Switch to **React Hook Form (RHF)** when a form has dynamic rows, conditional fields, many steps, or live cross-field validation.
> - **One Zod schema, two runs**: `zodResolver(schema)` on the client for instant feedback, `schema.safeParse()` again inside the Server Action. Only the server result counts.
> - Map server `fieldErrors` back with `setError`, so the UX is the same for client and server failures.
> - Wizards: one sub-schema per step, `trigger(stepFields)` before moving on, and the **full** schema on final submit.

## Concept
| Need | Native `<form action>` + `useActionState` | RHF + `zodResolver` |
|---|---|---|
| Works without JS | Yes | No (needs hydration) |
| Validate as you type / on blur | Manual | Built in (`mode: "onTouched"`) |
| Dynamic rows (line items, variants) | Awkward (`name="items.0.qty"` parsing) | `useFieldArray` |
| Conditional fields and cross-field rules | Manual | `superRefine` + `useWatch` |
| Re-renders per keystroke | None (uncontrolled) | Few (uncontrolled `register`) |
| Typical use | Login, contact, settings | Quotations, invoices, onboarding wizards, product editor |

**Where each rule lives:**

| Rule | Client (RHF) | Server Action | Database |
|---|---|---|---|
| Shape, required, formats | Zod | Zod (same schema) | `not null`, `check` |
| Cross-field (end > start) | `superRefine` | Same `superRefine` | `check (end_at > start_at)` |
| Uniqueness (SKU, email) | Optional async hint | Query | `unique` constraint (final word) |
| Permissions, tenant | **Never** | Session + RLS | RLS |

## How It Works
```mermaid
sequenceDiagram
  participant U as User
  participant F as RHF (client)
  participant A as Server Action
  participant DB as Supabase (RLS)
  U->>F: type / blur
  F->>F: zodResolver(schema) → field errors
  U->>F: submit
  F->>A: action(values) inside startTransition
  A->>A: schema.safeParse + session + tenant
  A->>DB: insert/update
  DB-->>A: ok | constraint error (23505)
  A-->>F: { ok } | { fieldErrors, formError }
  F->>F: setError per field, setFocus first error
```
- `register` keeps inputs uncontrolled. Values live in refs, so typing does not re-render the whole form.
- `Controller` wraps controlled components (shadcn `Select`, date pickers, comboboxes).
- `handleSubmit` runs the resolver first and calls your submit function only with valid, **typed** values.

## Practical Usage
**Shared schema** (`lib/schemas/quotation.ts`, imported by client and server):
```ts
import { z } from "zod";

export const lineItem = z.object({
  productId: z.uuid(),
  qty: z.coerce.number().int().min(1).max(10_000),
  unitPriceSen: z.coerce.number().int().min(0), // money in sen, never floats
});

export const quotationSchema = z.object({
  customerEmail: z.email(),
  validUntil: z.coerce.date(),
  items: z.array(lineItem).min(1, "Add at least one item").max(200),
  discountSen: z.coerce.number().int().min(0).default(0),
}).superRefine((q, ctx) => {
  const subtotal = q.items.reduce((s, i) => s + i.qty * i.unitPriceSen, 0);
  if (q.discountSen > subtotal)
    ctx.addIssue({ code: "custom", path: ["discountSen"], message: "Discount exceeds subtotal" });
});
export type QuotationInput = z.input<typeof quotationSchema>;
```

**Server Action** (re-validate, never trust the client):
```ts
"use server";
import { z } from "zod";
import { unstable_rethrow } from "next/navigation";
import { quotationSchema } from "@/lib/schemas/quotation";

export async function createQuotation(input: unknown) {
  const parsed = quotationSchema.safeParse(input);
  if (!parsed.success)
    return { ok: false as const, fieldErrors: z.flattenError(parsed.error).fieldErrors };
  try {
    const { supabase, tenantId } = await requireMember();      // tenant from session, not form
    const { error } = await supabase.rpc("create_quotation", { p_tenant: tenantId, p: parsed.data });
    if (error?.code === "23505") return { ok: false as const, formError: "Duplicate reference" };
    if (error) throw error;
    return { ok: true as const };
  } catch (err) {
    unstable_rethrow(err);                                       // let redirect()/notFound() through
    reportError("quotation:create", err);                        // console.warn tag, no form values
    return { ok: false as const, formError: "Could not save. Try again." };
  }
}
```

**Client form with dynamic rows:**
```tsx
"use client";
const form = useForm<QuotationInput>({
  resolver: zodResolver(quotationSchema),
  mode: "onTouched",
  defaultValues: { items: [{ productId: "", qty: 1, unitPriceSen: 0 }], discountSen: 0 },
});
const { fields, append, remove } = useFieldArray({ control: form.control, name: "items" });
const items = useWatch({ control: form.control, name: "items" }); // live subtotal. Move into a child <Totals /> to isolate re-renders
const [pending, startTransition] = useTransition();

const onSubmit = form.handleSubmit((values) =>
  startTransition(async () => {
    const res = await createQuotation(values);
    if (res.ok) return router.push("/quotations");
    if ("fieldErrors" in res) for (const [name, msgs] of Object.entries(res.fieldErrors ?? {}))
      form.setError(name as keyof QuotationInput, { message: msgs?.[0] });
    if ("formError" in res) form.setError("root.server", { message: res.formError });
  }));
```
Render rows with `key={field.id}` (not the index), or removing a middle row shifts values into the wrong inputs.

**Multi-step wizard** (onboarding: business → outlets → payment):
```ts
const steps = [
  { id: "business", fields: ["companyName", "ssmNumber"] },
  { id: "outlets", fields: ["outlets"] },
  { id: "payment", fields: ["bankName", "accountNo"] },
] as const;

async function next() {
  const ok = await form.trigger(steps[step].fields as any, { shouldFocus: true });
  if (!ok) return;
  await saveDraft(form.getValues());           // Server Action → onboarding_drafts row
  router.replace(`?step=${step + 1}`, { scroll: false });
}
```
- Keep **one `useForm` for the whole wizard** and mount all steps under one `FormProvider`. Set `shouldUnregister: false` (the default) so hidden steps keep their values.
- Put the step in the URL (`?step=2`) so refresh and the back button work. Persist drafts server-side for long flows (sessionStorage is lost across devices).
- Final submit validates the **full** schema on the server. A user can skip steps by editing the URL.

**File fields**: upload directly to storage with a signed upload URL, then submit only the object path. Server Actions cap the request body at 1 MB by default (`serverActions.bodySizeLimit`). Raising it to accept 20 MB PDFs ties up the Node process.
```ts
const { data } = await getSignedUpload(file.name);           // Server Action → createSignedUploadUrl
await supabase.storage.from("docs").uploadToSignedUrl(data.path, data.token, file);
form.setValue("ssmCertPath", data.path, { shouldValidate: true });
```

## Patterns & Anti-patterns
| Pattern | When | Anti-pattern to avoid |
|---|---|---|
| Shared Zod schema in `lib/schemas` | Every RHF form | Separate client and server rules that drift |
| `setError` from server `fieldErrors` | Every action-backed form | Toast "Something went wrong" for a field problem |
| `useWatch` for derived values | Totals, conditional sections | `watch()` at the top level re-rendering everything |
| `useFieldArray` + `field.id` keys | Line items, variants | Index keys, manual array state |
| Tenant and prices resolved on the server | Quotes, orders | Trusting hidden `tenant_id` or `unitPrice` inputs |
| `startTransition` + disabled submit | All submits | Double submit creating two quotations |
| `z.input` for form type, `z.output` for server | Coerced fields | One type that lies about strings vs numbers |

## Performance & Trade-offs
- RHF adds about 10 kB gzip client JS. Do not use it for a 2-field newsletter form.
- Forms with 200+ inputs: avoid `formState` destructuring at the top (it subscribes to everything). Read `formState.errors` inside field components, or use `useFormState({ name })`.
- `mode: "onChange"` runs the resolver on every keystroke across the whole schema. Heavy `superRefine` (totals over 200 rows) gets slow. `onTouched` or `onBlur` is the usual choice.
- Async uniqueness checks per keystroke flood the server. Debounce 300–500 ms, or check on blur only.
- Client validation hides latency but doubles maintenance if schemas are not shared. Server-only validation is acceptable for rarely used admin forms.

## Tips & Reminders
> [!tip] In ZP's stack
> shadcn-ui form fields wrap RHF `Controller`. Keep the zero-gap focus rule in the shared field component: 1 px focused border plus a soft 3 px halo with `ring-offset-0`, and keep the error state visible while focused (`aria-invalid` styling).

> [!tip] Surface errors, never swallow them
> Route every caught submit error through one helper (`reportError(scope, err)` → `console.warn("[app:forms]", name, message)`). Never log form values: they hold emails, IC numbers and bank accounts.

- `shouldFocusError: true` (default) focuses the first invalid field after a failed client submit. For server errors, call `form.setFocus(firstErrorField)` yourself.
- Reset after success with `form.reset(savedValues)` so `isDirty` is accurate for the "unsaved changes" prompt.
- Dates: send ISO strings and coerce on the server. Store `timestamptz`, and show Asia/Kuala_Lumpur in the UI.
- Malaysian formats: validate SSM numbers and phone (`+60`) with `z.string().regex(...)` in the shared schema, so Flutter and web can mirror the same rules.

## Version Notes
| Library | Version | Notes |
|---|---|---|
| react-hook-form | 7.82.x (stable) | Current stable line |
| react-hook-form | 8.0.0-beta.3 | Breaking: `watch` callback API removed (use `subscribe`), `setValue` no longer updates `useFieldArray` directly, ref handling changes. Not GA yet |
| @hookform/resolvers | 5.x | `zodResolver` works with Zod 4 (`zod` / `zod/v4`). A 7.x line exists on npm, likely tied to RHF v8 (unverified) |
| zod | 4.x | `z.email()`, `z.uuid()` top-level. `z.flattenError(err)` replaces `err.flatten()` |
| Next.js | 16.x | Server Actions accept plain objects. `bodySizeLimit` default 1 MB |

> [!warning] Unverified — check before relying on this
> The RHF v8 timeline and the resolvers 7.x pairing come from npm listings and release pages, not an official announcement.

## Critical Issues & Gotchas
> [!danger] Client validation is not security
> A Server Action is a public POST endpoint. Anyone can call it with any object. Always `safeParse` on the server, take `tenant_id` and user from the session, and re-read prices from the DB.

> [!danger] Hidden fields as trust boundary
> Wizards often carry `planId`, `price` or `tenantId` in hidden inputs between steps. Users can edit them in DevTools. Recompute them on the server at final submit.

> [!danger] `redirect()` inside try/catch
> `redirect()` and `notFound()` work by throwing. A catch-all that turns every error into "Could not save" breaks navigation after success. Call `unstable_rethrow(err)` first.

- `z.coerce.number()` turns `""` into `0`, which passes `min(0)`. Use `z.preprocess` or a required message for empty strings.
- React Compiler: memoized components may miss `watch()` updates (reported RHF issues). Prefer `useWatch` in components the compiler optimizes.
- Large wizards with `shouldUnregister: true` silently drop values from unmounted steps.

## Related
- [[Next.js]]
- [[React - Forms, Actions & Optimistic UI]] — native forms, `useActionState`, `useOptimistic`
- [[Next.js - Server Actions, Mutations & Security]] — action security model and wrappers
- [[TypeScript - Runtime Validation with Zod & Type-Safe APIs]] — schema design and error shapes
- [[Next.js - UI Component Library with shadcn-ui & Storybook]] — shared field components
- [[Supabase - Storage, Uploads & Image Transformations]] — signed upload URLs
- [[Next.js - Error Handling, Logging & Observability]] — the shared error reporting helper

## References
- https://react-hook-form.com/docs
- https://github.com/react-hook-form/react-hook-form/releases
- https://github.com/react-hook-form/resolvers
- https://zod.dev/v4
- https://nextjs.org/docs/app/api-reference/config/next-config-js/serverActions
