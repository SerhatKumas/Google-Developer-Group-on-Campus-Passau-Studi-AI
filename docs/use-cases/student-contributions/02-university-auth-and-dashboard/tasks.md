# Implementation tasks

- [ ] Confirm open decisions with chapter leads: finalize Next.js 16+ / Tailwind CSS v4 + Supabase Auth/PostgreSQL (EU region) stack, email/SMTP provider, hosting, allowed university email domain(s), and MFA/SSO plan (including investigating Microsoft Entra ID / Azure AD and Shibboleth).
- [ ] Assign an auth/platform owner and privacy/GDPR reviewer; obtain approval on this specification PR before writing implementation code.
- [ ] Verify official documentation for the selected framework and auth SDK versions; document secret key names in `.env.example` only (never commit real secrets).
- [ ] Create `private.profiles`, `private.user_roles`, and append-only `private.role_audit_log` (opaque UUIDs only) referencing `auth.users.id`, with deny-by-default RLS policies; configure Supabase Auth (`@supabase/ssr`) and university domain validation (no custom `passwordHash` or `auth_tokens` tables).
- [ ] Implement `/api/auth/*`, prefetch-safe `/verify-email` and `/reset-password` confirmation routes, `/api/me`, and `DELETE /api/me` with conditional `Secure` cookie (`NODE_ENV === "production"`), strict `Origin`/`Host` + double-submit CSRF checks on Route Handlers, rate limits, `Cache-Control: private, no-store`, and server-side role guards.
- [ ] Build localized (EN/DE) sign-up, verification, login, password-reset, account-deletion, and authenticated dashboard shell UI with full keyboard/screen-reader accessibility.
- [ ] Execute U1–U7 including negative auth, cross-user, wrong-role, CSRF, rate-limit, and privacy-projection checks using synthetic `.invalid` accounts.
- [ ] Update privacy notice, Impressum links, and retention/deletion cleanup job per the [privacy and rights runbook](../../../runbooks/privacy-and-rights.md) before launch.
