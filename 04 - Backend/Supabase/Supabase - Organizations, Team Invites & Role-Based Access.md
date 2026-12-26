---
title: Supabase - Organizations, Team Invites & Role-Based Access
aliases: [Supabase organizations, Supabase teams, Supabase invites, team invitations, org membership, workspace members, Supabase RBAC]
type: deep-dive
domain: backend
tags: [domain/backend, type/deep-dive, topic/supabase, topic/multi-tenancy, topic/rbac, lang/sql, lang/typescript]
status: draft
created: 2026-12-26
updated: 2026-12-26
version_checked: "Supabase Auth admin API (inviteUserByEmail, generateLink type invite) · Custom Access Token Hook · default JWT expiry 3600 s — 2026-12"
parent: "[[Supabase]]"
related: ["[[Supabase - Row Level Security]]", "[[Supabase - Auth Flows, MFA & Custom Claims]]", "[[Authentication & Authorization - Multi-Tenant Authorization with RLS]]", "[[System Design - Multi-Tenant SaaS Architecture]]", "[[Next.js - Middleware, Auth & Multi-Tenant Routing]]", "[[Next.js - SaaS Subscription Billing & Plan Entitlements]]", "[[Supabase - Transactional Email, Auth SMTP & Deliverability]]"]
---

# Supabase - Organizations, Team Invites & Role-Based Access

> [!info] Deep dive of [[Supabase]]

> [!abstract] TL;DR
> B2B SaaS on Supabase needs an **org lifecycle**: create an org, invite people by email, accept, change roles, transfer ownership, remove members, and enforce seats. The permission *policies* live in [[Authentication & Authorization - Multi-Tenant Authorization with RLS]]. This note covers the tables, flows and invariants around them.
> - Store memberships in a table and check them in RLS through one `security definer` helper. Removals then take effect on the **next query**, not when the JWT expires (default 1 h).
> - Invites are **your own table** (hashed token, email, role, expiry). Accept them through a `security definer` RPC that checks the signed-in email, the expiry and the seat limit atomically. `inviteUserByEmail` is just one way to deliver the email.

## Concept
**Entities**:

| Table | Key columns | Invariants |
|---|---|---|
| `organizations` | `id`, `slug` (unique), `name`, `plan`, `seat_limit` | Slug is immutable, or redirect old slugs |
| `memberships` | `(org_id, user_id)` PK, `role` (`owner`/`admin`/`member`/`viewer`), `created_at` | ≥ 1 `owner` per org, always |
| `invitations` | `id`, `org_id`, `email` (lower-cased), `role`, `token_hash`, `invited_by`, `expires_at`, `accepted_at`, `revoked_at` | Max 1 open invite per `(org_id, email)` |
| `profiles` | `user_id`, `last_org_id` | Convenience only, never an authorization source |

**Where the current org comes from** decides your routing and security model:

| Source | Example | Pros | Cons |
|---|---|---|---|
| **URL path / subdomain** | `/o/acme/invoices`, `acme.app.com` | Multiple tabs on different orgs, shareable links, explicit | Every query must pass `org_id` |
| JWT claim (`active_org_id` via hook) | `auth.jwt() ->> 'active_org_id'` | Policies need no parameter | Switching orgs requires a token refresh. One org per session (tabs fight) |
| Cookie / `last_org_id` | Server reads the cookie | Simple | Stale across devices. Never trust it without a membership check |

Recommendation: put the org in the **URL**, verify membership in RLS on every row, and use `last_org_id` only to pick a default after login.

## How It Works
```mermaid
sequenceDiagram
  participant A as Admin (org acme)
  participant API as Server (service role)
  participant DB as Postgres
  participant E as Email
  participant U as Invitee
  A->>API: invite(email, role)
  API->>DB: check caller is admin, seats left, insert invitation(token_hash, expires 7d)
  API->>E: send link /invite/<raw token>
  U->>API: open link → sign up / sign in (magic link, OAuth, password)
  U->>DB: rpc accept_invite(raw token)
  DB->>DB: hash token, check email = auth email, not expired, seats, insert membership
  DB-->>U: org slug → redirect /o/acme
```
1. **Invite**: only `owner`/`admin` may invite, and only up to their own role level (an admin can't mint owners).
2. **Token**: 32 random bytes, base64url, emailed once. Only `sha256(token)` is stored, so a DB leak can't be replayed.
3. **Accept**: the invitee authenticates in whatever way your app supports, then calls the RPC. The RPC binds the invite to `auth.jwt() ->> 'email'`. Without that check, a forwarded link lets anyone join.
4. **Effect**: the membership row exists → RLS helper returns true → access starts on the next query. No token refresh is needed because the role isn't in the JWT.

## Practical Usage
**Schema + invariants**:
```sql
create schema if not exists private;
grant usage on schema private to authenticated;          -- RLS helpers run as the querying role
create type public.org_role as enum ('owner', 'admin', 'member', 'viewer');

create table public.memberships (
  org_id uuid references public.organizations on delete cascade,
  user_id uuid references auth.users on delete cascade,
  role public.org_role not null default 'member',
  created_at timestamptz not null default now(),
  primary key (org_id, user_id)
);
create index on public.memberships (user_id);          -- "which orgs am I in?" + RLS helper lookups

create table public.invitations (
  id uuid primary key default gen_random_uuid(),
  org_id uuid not null references public.organizations on delete cascade,
  email text not null check (email = lower(trim(email))),
  role public.org_role not null check (role <> 'owner'),   -- ownership is transferred, never invited
  token_hash text not null unique,
  invited_by uuid not null references auth.users,
  expires_at timestamptz not null default now() + interval '7 days',
  accepted_at timestamptz, revoked_at timestamptz
);
create unique index invitations_one_open on public.invitations (org_id, email)
  where accepted_at is null and revoked_at is null;     -- resend/re-invite: revoke the old row first
-- RLS on, reads only: every write goes through security definer RPCs or the service role
alter table public.memberships enable row level security;
alter table public.invitations enable row level security;

-- Never leave an org ownerless (covers delete and demotion)
create or replace function private.keep_one_owner() returns trigger language plpgsql as $$
begin
  perform 1 from public.organizations where id = old.org_id for update;   -- serialize concurrent demotions
  if not found then
    return old;                                          -- org itself being deleted (cascade)
  end if;
  if old.role = 'owner' and (tg_op = 'DELETE' or new.role <> 'owner') and not exists (
       select 1 from public.memberships
       where org_id = old.org_id and role = 'owner' and user_id <> old.user_id) then
    raise exception 'org % must keep at least one owner', old.org_id using errcode = 'P0001';
  end if;
  return coalesce(new, old);
end $$;
create trigger memberships_keep_owner before update or delete on public.memberships
for each row execute function private.keep_one_owner();
```

**RLS helpers + policies**: a set-returning helper for policies (Postgres runs it once per statement as an initPlan), plus a boolean helper for RPCs:
```sql
create or replace function private.orgs_with_role(p_roles public.org_role[])
returns setof uuid language sql stable security definer set search_path = '' as $$
  select org_id from public.memberships where user_id = (select auth.uid()) and role = any (p_roles);
$$;
create or replace function private.has_org_role(p_org uuid, p_roles public.org_role[])
returns boolean language sql stable security definer set search_path = '' as $$
  select exists (select 1 from public.memberships
                 where org_id = p_org and user_id = (select auth.uid()) and role = any (p_roles));
$$;
revoke execute on all functions in schema private from public, anon;
grant execute on all functions in schema private to authenticated;

create policy "members see co-members" on public.memberships for select to authenticated
  using (org_id in (select private.orgs_with_role('{owner,admin,member,viewer}')));
create policy "members read invoices" on public.invoices for select to authenticated
  using (org_id in (select private.orgs_with_role('{owner,admin,member,viewer}')));
create policy "admins read invitations" on public.invitations for select to authenticated
  using (org_id in (select private.orgs_with_role('{owner,admin}')));   -- writes only via invite RPC
```

**Accept RPC** (atomic: confirmed-email binding + expiry + seat limit under a row lock):
```sql
create or replace function public.accept_invite(p_token text) returns text
language plpgsql security definer set search_path = '' as $$
declare inv public.invitations; org public.organizations; used int; v_email text;
begin
  select * into inv from public.invitations
   where token_hash = encode(extensions.digest(p_token, 'sha256'), 'hex')
     and accepted_at is null and revoked_at is null and expires_at > now()
   for update;
  if not found then raise exception 'invite invalid or expired' using errcode = 'P0002'; end if;
  select lower(email) into v_email from auth.users        -- not the JWT: require a *confirmed* email
   where id = auth.uid() and email_confirmed_at is not null and not coalesce(is_anonymous, false);
  if v_email is distinct from inv.email then              -- NULL (unconfirmed, anon, phone-only) fails too
    raise exception 'invite was sent to a different email' using errcode = '42501';
  end if;
  select * into org from public.organizations where id = inv.org_id for update;   -- serialize seat checks
  select count(*) into used from public.memberships where org_id = org.id;
  if org.seat_limit is not null and used >= org.seat_limit and not exists (
       select 1 from public.memberships where org_id = org.id and user_id = auth.uid()) then
    raise exception 'seat limit reached' using errcode = 'P0003';
  end if;
  insert into public.memberships (org_id, user_id, role) values (org.id, auth.uid(), inv.role)
  on conflict (org_id, user_id) do nothing;                                      -- already a member: idempotent
  update public.invitations set accepted_at = now() where id = inv.id;
  return org.slug;
end $$;
revoke execute on function public.accept_invite from anon, public;
grant execute on function public.accept_invite to authenticated;
```

**Sending the invite** (server action / Edge Function with the service role):
```ts
const raw = randomBytes(32).toString('base64url');
const hash = createHash('sha256').update(raw).digest('hex');
await admin.from('invitations').insert({ org_id, email: email.trim().toLowerCase(), role, token_hash: hash, invited_by: caller.id });
const link = `${APP_URL}/invite/${raw}`;
// Option A: your own transactional email (Resend/SES) — works for new AND existing users
await sendInviteEmail({ to: email, orgName, link });
// Option B: new users only — Supabase sends its "Invite user" template; redirectTo must be allow-listed
// await admin.auth.admin.inviteUserByEmail(email, { redirectTo: link });
```

**Wrong way**:
```sql
-- ❌ role from user-editable metadata → anyone can self-promote
using ((auth.jwt() -> 'user_metadata' ->> 'role') = 'admin')
-- ❌ invite token stored raw + no email binding → leaked/forwarded link joins anyone
select * from invitations where token = p_token;
```

## Patterns & Anti-patterns
| Pattern | When | Anti-pattern to avoid |
|---|---|---|
| Membership table + definer helper in RLS | Roles that change (most B2B apps) | Org roles only in JWT claims, so removed members keep access ≤ 1 h |
| Hashed, single-use, 7-day invite tokens bound to email | All invites | Raw tokens, no expiry, any signed-in user can accept |
| Own invite email for all; `inviteUserByEmail` optional | Existing users invited to new orgs | Relying on `inviteUserByEmail`, which can't invite an existing account |
| Ownership transfer as one RPC (promote new, demote old) | Owner leaves | Deleting the owner's account and orphaning the org |
| Role hierarchy check in RPCs (`can_assign(caller_role, target_role)`) | Role changes, invites | Admins able to make themselves or others owner |
| Org in URL; `last_org_id` for default | Multi-org users | Global "active org" in a cookie checked only in the UI |
| Seat check inside accept RPC with `for update` | Paid seats ([[Next.js - SaaS Subscription Billing & Plan Entitlements]]) | Count in app code, so two concurrent accepts exceed the limit |

## Performance & Trade-offs
- **Helper cost**: `org_id in (select private.orgs_with_role(…))` has no correlation to the row, so it runs once per statement as an initPlan and becomes a hashed set lookup. A per-row `has_org_role(org_id, …)` call in a policy runs once per row, which gets slow on 100k-row scans. Index `memberships (user_id)`; the PK covers `(org_id, user_id)` ([[Supabase - Performance Tuning & Advisors]]).
- **JWT claims vs table lookup**: claims save the lookup but go stale until the token refreshes (default `jwt_expiry` 3600 s). Use claims only for slow-changing, low-risk data (plan tier), and keep membership in the DB for revocation-sensitive checks.
- **Forcing freshness**: after a role change, the affected user's client can call `supabase.auth.refreshSession()`, prompted by a Realtime broadcast, if the UI caches roles. Server-side truth already changed.
- **Seat locking** serializes accepts per org. That's fine at SME scale (< 1 accept/s per org).

## Tips & Reminders
> [!tip] In ZP's stack
> - Next.js: route `/o/[slug]/…`. In the layout, resolve slug → `org_id` + caller role with one RPC (`get_org_context(slug)`), and pass `org_id` to every query. Hide buttons with the same role, and let RLS enforce it ([[Next.js - Middleware, Auth & Multi-Tenant Routing]]).
> - Flutter: keep the selected org in a Riverpod provider, re-fetched after login. Deep-link `/invite/<token>` straight to the accept screen ([[Flutter - Deep Links, App Links & Universal Links]]).
> - Agency model: give ZP's own staff a separate `support` role with audited, time-boxed access, never a hidden `owner` membership on client orgs.

- Lower-case and trim emails on write *and* compare. `Ali@Client.my` ≠ `ali@client.my` breaks accepts.
- Show pending invites in the org settings with resend/revoke actions. Resend = rotate the token (new hash, old one revoked).
- Rate-limit invites (for example 50/day per org) to stop the app being used as a spam relay ([[Supabase - Transactional Email, Auth SMTP & Deliverability]]).
- Log invites, accepts, role changes and removals to an audit table ([[PostgreSQL - Audit Logging & Change History]]).

## Version Notes
| Component | Note |
|---|---|
| `auth.admin.inviteUserByEmail` | Creates the user and sends the "Invite user" template. Not for existing users. Re-inviting an unconfirmed user resends but ignores new metadata. A non-allow-listed `redirectTo` silently falls back to Site URL |
| `auth.admin.generateLink({ type: 'invite' })` | Returns the link without sending, so you can deliver it via your own email provider |
| Custom Access Token Hook | Runs before each token issue. Changes only the JWT, not the auth response. Revoke execute from `authenticated`/`anon` |
| Supabase "Organizations" | Supabase's own dashboard orgs are for *your* projects, not an end-user feature. App orgs are always your schema |

## Critical Issues & Gotchas
> [!danger] Removed member keeps access
> If org roles live in JWT claims, a fired employee keeps reading client data until the token expires, and longer if refresh keeps re-issuing stale claims from a cache. Membership checks against the table close this. For high-risk apps, when someone is removed from their last org, also ban them server-side (`auth.admin.updateUserById(id, { ban_duration: '876000h' })`) so refresh tokens stop working. `auth.admin.signOut` needs the user's own JWT, which an admin doesn't have.

> [!danger] Invite link takeover
> Without email binding, any invite link that's forwarded, logged in analytics or previewed by an email scanner can be accepted by whoever clicks first. Bind to the authenticated, *confirmed* email (Confirm email on), single-use, short expiry, and never put tokens in query strings that get logged. Use path segments and strip them from analytics.

- **Email scanners** (Outlook Safe Links) pre-fetch links. A `GET /invite/<token>` that auto-accepts gets consumed by the scanner. Accept only on an explicit `POST` after sign-in.
- **Last owner deletes their account**: `on delete cascade` from `auth.users` removes the membership, and the owner trigger raises, which blocks account deletion. Handle it in the deletion flow: transfer or delete the org first ([[Supabase - Data Retention, PDPA & Account Deletion]]).
- **`security definer` helpers** need `set search_path = ''` and schema-qualified names, or they become privilege-escalation vectors.
- **Realtime**: private channels must apply the same membership check in `realtime.messages` policies, or removed members keep receiving broadcasts ([[Supabase - Realtime, Presence & Broadcast]]).

## Related
- [[Supabase]]
- [[Authentication & Authorization - Multi-Tenant Authorization with RLS]] — permission tables, policies, app-layer mirror
- [[Supabase - Row Level Security]] — policy mechanics and performance
- [[Supabase - Auth Flows, MFA & Custom Claims]] — access-token hook, claims
- [[System Design - Multi-Tenant SaaS Architecture]] — isolation models
- [[Next.js - SaaS Subscription Billing & Plan Entitlements]] — seats and plans

## References
- https://supabase.com/docs/reference/javascript/auth-admin-inviteuserbyemail
- https://supabase.com/docs/guides/auth/auth-hooks/custom-access-token-hook
- https://supabase.com/docs/guides/database/postgres/custom-claims-and-role-based-access-control-rbac
- https://github.com/orgs/supabase/discussions/6055
- https://github.com/point-source/supabase-tenant-rbac
