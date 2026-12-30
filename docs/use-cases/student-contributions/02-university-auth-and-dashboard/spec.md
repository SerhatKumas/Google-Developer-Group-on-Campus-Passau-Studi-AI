# Technical specification

## Architecture choice: Supabase Auth (`@supabase/ssr`) + PostgreSQL RLS

This specification selects **one coherent auth architecture**—**Supabase Auth**—so the application does **not** duplicate password hashing, session tables, or single-use token storage.

- **Supabase Auth owns:** `auth.users`, adaptive password hashing, email verification & recovery token issuance/expiry, and session cookie rotation/revocation via `@supabase/ssr`.
- **Our application owns:** private `profiles`, `user_roles`, and `role_audit_log` tables referencing `auth.users.id`, protected by strict deny-by-default PostgreSQL Row Level Security (RLS), plus thin server-side Route Handlers and Middleware enforcing domain policy, rate limits, CSRF checks, and anti-enumeration.

## Trust boundaries and auth flow

1. **Registration:** Client submits `email`, `password`, and preferred `locale` (`en` or `de`). Our server-side Route Handler validates syntax, password policy, rate limits, and the configured university domain allowlist **before** calling Supabase Auth `signUp`. A database trigger (or server-side service call) creates a default `profiles` row and `user_roles` row with `role = 'student'`. Responses always return a generic `202 Accepted` regardless of whether the email already exists.
2. **Verification (prefetch-safe):** Supabase sends an email pointing to a **frontend confirmation route** (e.g., `/verify-email?token_hash=...&type=email`), **not** a `GET` API endpoint that immediately consumes the token. The page renders a confirmation button; only the student's **explicit click** triggers `POST /api/auth/verify-email`, which calls Supabase `verifyOtp` atomically. Automated email scanners/prefetchers therefore cannot exhaust single-use tokens via `GET`.
3. **Login & session handling:** `POST /api/auth/login` checks rate limits and verifies credentials through Supabase Auth. To prevent `403` account-enumeration leaks, the handler **always verifies the password hash first** (executing a dummy password verification / normalized timing path when the user does not exist) **before** checking/returning `403` for unverified or suspended accounts. Sessions are stored by `@supabase/ssr` in `HttpOnly`, `SameSite=Lax` cookies; the `; Secure` attribute is enabled **conditionally when `NODE_ENV === "production"`** so `http://localhost:3000` works across browsers (including Safari) in local development. Every protected Route Handler, Server Action, and page validates the session server-side (`supabase.auth.getUser()`, never trusting unverified cookie claims alone).
4. **Password reset (prefetch-safe):** `POST /api/auth/password-reset/request` triggers Supabase recovery mail and returns a generic `202 Accepted`. The emailed link points to `/reset-password?token_hash=...&type=recovery`; submitting the new password form triggers `POST /api/auth/password-reset/confirm`, which verifies the token, updates the password via Supabase Auth, and revokes all other active sessions (`signOut({ scope: 'global' })`).
5. **CSRF defense:** Next.js Server Actions check `Origin` automatically, whereas **raw API Route Handlers do not**. Every cookie-authenticated mutating Route Handler therefore enforces **both**:
   - Strict `Origin` / `Host` header allowlist validation (rejecting missing or mismatched origins with `403`), **and**
   - Double-submit CSRF token validation (matching `HttpOnly`-false CSRF cookie against the `X-CSRF-Token` request header).
6. **Authorization:** A shared server-side guard checks verified session, `email_verified_at`, account `status === 'active'`, and role from `private.user_roles` (backed by RLS). Public archive and recollection projections never join `auth.users`, `private.profiles`, or `private.user_roles`.
7. **Account deletion (`DELETE /api/me`):** Requires recent re-authentication/password confirmation. Removes auth credentials and revokes sessions via the server-only Supabase Admin client, deletes `private.profiles` and private `draft`/`pending` submissions, and **preserves already-published anonymous `recalled-question` batches** with the owner reference nulled/tombstoned (matching [01-recalled-question-submission](../01-recalled-question-submission/spec.md) and the [privacy and rights runbook](../../../runbooks/privacy-and-rights.md)).
8. **Dashboard shell:** Authenticated layout loads a minimal session projection (`role`, `preferredLocale`, verification state—no raw email in shared caches) and links into the [exam directory dashboard](../../exam-archive/02-exam-directory-dashboard/description.md). Set `Cache-Control: private, no-store` on every authenticated HTML and API response.

## Operational controls and infrastructure alignment

- Store secrets (Supabase service-role key, SMTP API key, CSRF/rate-limit secrets) outside Git in environment variables or a secret manager. Add placeholder key names only to `.env.example` after stack approval. Never expose the Supabase service-role key to client bundles.
- Log security events (failed logins, lockouts, role changes, resets, deletions) using **opaque UUIDs only**—never passwords, tokens, raw cookies, or raw emails in shared logs.
- Purge expired unverified accounts on a scheduled job once retention windows are finalized.
- Standardize on the chapter stack (**Next.js 16+ App Router, React 19, TypeScript, Tailwind CSS v4**) alongside **Supabase Auth + PostgreSQL (RLS) in an EU region**. Verify official documentation for the exact pinned versions of `@supabase/ssr` and Next.js before implementation.
