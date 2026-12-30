# API and integration contracts

All Route Handlers are thin server-side wrappers around **Supabase Auth (`@supabase/ssr`)** and PostgreSQL RLS. Every endpoint requires HTTPS in production, sets `Cache-Control: private, no-store`, and never exposes internal `user_id`, raw emails in shared caches, or provider internals.

**Cookie & CSRF rules:**
- Session cookies set by `@supabase/ssr` use `HttpOnly`, `SameSite=Lax`, and `; Secure` **conditionally when `NODE_ENV === "production"`** (allowing `http://localhost:3000` in local dev across browsers including Safari).
- Because raw Next.js API Route Handlers do **not** automatically enforce CSRF checks (unlike Server Actions), every mutating cookie-authenticated Route Handler requires **strict `Origin` / `Host` allowlist validation AND a matching double-submit CSRF token** (`X-CSRF-Token` header matching CSRF cookie).

**Endpoints:**
- **`POST /api/auth/register`**
  - Actor: unauthenticated visitor.
  - Input: `{ email, password, locale }`.
  - Validation: allowed university domain, password policy, rate limit. Calls Supabase Auth `signUp` with email link targeting the frontend route `/verify-email`.
  - Output: `202 Accepted` with generic confirmation message (prevents account enumeration). Returns `400`/`422` for invalid domain or weak password, `429` when throttled.
- **`POST /api/auth/verify-email`** *(called only after explicit user action on `/verify-email` — never via `GET`)*
  - Actor: visitor with Supabase verification `token_hash`.
  - Input: `{ tokenHash, type: "email" }`.
  - Output: `200 OK` on atomic single-use verification via Supabase `verifyOtp`; `400`/`410` for invalid, expired, or already-used token.
- **`POST /api/auth/resend-verification`**
  - Actor: unauthenticated visitor (rate-limited by IP and email hash).
  - Input: `{ email }`.
  - Output: `202 Accepted` generic response. Returns `429` when throttled.
- **`POST /api/auth/login`**
  - Actor: unauthenticated visitor.
  - Input: `{ email, password }`.
  - Anti-enumeration rule: **Always verify the password hash first** (executing a dummy password verification / normalized timing path when the user does not exist) **before** checking/returning `403` for unverified or suspended accounts.
  - Output: `200 OK` rotating the session via `@supabase/ssr` cookie and returning minimal projection `{ role, preferredLocale, emailVerified: true }`. Returns `401` with generic message for invalid credentials, `403` only *after* valid password check if email is unverified or account suspended, `429` when throttled.
- **`POST /api/auth/logout`**
  - Actor: authenticated user (CSRF-checked).
  - Output: `204 No Content`, revokes session via Supabase Auth and clears session cookies.
- **`POST /api/auth/password-reset/request`**
  - Actor: unauthenticated visitor (rate-limited).
  - Input: `{ email }`. Sends recovery email targeting frontend route `/reset-password` (never auto-consuming on `GET`).
  - Output: `202 Accepted` generic response.
- **`POST /api/auth/password-reset/confirm`** *(called only on explicit form submit from `/reset-password`)*
  - Actor: visitor with recovery `token_hash`.
  - Input: `{ tokenHash, newPassword }`.
  - Output: `200 OK`, verifies token, updates password via Supabase Auth, and revokes all active sessions (`scope: "global"`). Returns `400`/`410` for invalid/expired token, `422` for weak password.
- **`GET /api/me`**
  - Actor: authenticated user (`supabase.auth.getUser()` verified server-side).
  - Output: `200 OK` with `{ role, preferredLocale, emailVerifiedAt, canModerate, canReviewAcademic }`.
  - **Important:** `canModerate` and `canReviewAcademic` are **UI display hints only** — every mutation and restricted query must re-verify role server-side against `private.user_roles` and RLS. Returns `401` when unauthenticated or session revoked.
- **`DELETE /api/me`**
  - Actor: authenticated user (CSRF-checked; requires fresh password confirmation / re-auth).
  - Behavior: revokes all sessions, deletes the `auth.users` account (cascading `private.profiles` and `private.user_roles`), removes private `draft`/`pending` submissions, and **preserves already-published anonymous `recalled-question` batches** with the owner reference nulled/tombstoned.
  - Output: `202`/`204`. Returns `401` if unauthenticated or re-auth missing.
- **Error envelope:** `{ code, messageKey }` localized on the client in EN and DE; never leak stack traces, SQL errors, or provider internals.
