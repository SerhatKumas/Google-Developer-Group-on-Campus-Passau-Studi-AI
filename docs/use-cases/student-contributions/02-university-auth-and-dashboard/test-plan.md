# Test plan

All automated tests use synthetic `.invalid` email addresses (such as `student@example.invalid`) and never real student credentials.

- **U1 (Registration & verification):**
  - Reject non-university email domains (e.g. `user@example.com`) and weak passwords with `422`.
  - Confirm unverified users cannot access protected dashboard APIs (`401`/`403`).
  - Confirm valid verification link renders `/verify-email` without consuming the token on `GET` (prefetch-safe), activates the account once on explicit `POST`, and fails on replay (`400`/`410`).
  - Confirm expired verification tokens are rejected and resend stays rate-limited (`429`).
- **U2 (Login, logout & reset):**
  - Confirm identical generic responses and normalized failure path on unknown email vs. wrong password vs. duplicate registration vs. password-reset request (and confirm `login` checks the password hash first before returning `403` for unverified/suspended accounts).
  - Confirm session cookie flags (`HttpOnly`, `SameSite=Lax`, and `; Secure` when `NODE_ENV === "production"` while omitted on local `http://localhost:3000`) and session rotation on login.
  - Confirm logout and password reset revoke existing sessions immediately.
- **U3 (Authorization & role checks):**
  - Confirm unauthenticated requests to `/api/me`, dashboard data, and mutation routes return `401`.
  - Confirm submitting `role: "moderator"` or `role: "academic-reviewer"` during registration is ignored/rejected and always defaults to `student`.
  - Confirm `student` accounts receive `403` on moderator/reviewer endpoints even if client UI flags (`canModerate`, `canReviewAcademic`) are tampered with.
  - Confirm every role change writes a `private.role_audit_log` entry using opaque UUIDs only (no raw emails) and confirm `student` users cannot read or write `private.role_audit_log` (`403` / RLS denied).
- **U4 (Privacy & projection audit):**
  - Inspect `/api/me`, public archive, recollection, and dashboard payloads to confirm no `auth.users` fields, `private.profiles`/`user_roles` internals, session tokens, or cross-user emails ever appear.
  - Verify `Cache-Control: private, no-store` on authenticated responses.
- **U5 (Abuse & failure handling):**
  - Trigger rate limits on login/register/reset and verify `429`.
  - Confirm raw API Route Handler CSRF rejection on cookie-authenticated mutations when `Origin`/`Host` mismatches or `X-CSRF-Token` is missing/invalid (`403`).
  - Simulate email provider or auth DB outage and verify endpoints fail closed without leaking internals.
- **U6 (EN/DE & accessibility):**
  - Complete sign-up, login, error recovery, and logout using keyboard only in both English and German; verify focus moves to error summary and labels/announcements work with screen readers.
- **U7 (Account deletion):**
  - Confirm deletion requires fresh re-authentication, revokes sessions, deletes credentials and private `draft`/`pending` submissions, blocks subsequent login, and leaves already-published anonymous `recalled-question` batches intact with the owner reference nulled/tombstoned.
