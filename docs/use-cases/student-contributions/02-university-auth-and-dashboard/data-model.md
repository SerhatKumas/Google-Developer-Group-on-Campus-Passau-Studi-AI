# Data model

Authentication credentials, password hashes, single-use verification/reset tokens, and session records are **managed exclusively by Supabase Auth (`auth.users`)**. Our application stores **no** `passwordHash`, custom `sessions`, or `auth_tokens` tables.

All app-owned account tables live in a **private schema (`private.*`)** with deny-by-default PostgreSQL Row Level Security (RLS), completely separate from public `past-exam`, `recalled-question`, and `ai-practice-exam` projections.

- **`auth.users` (Supabase-managed, never exposed publicly):**
  - Canonical `id` (UUID), normalized email, adaptive password hash, `email_confirmed_at`, and token/session state managed internally by Supabase Auth.
  - Accessed only via Supabase Auth SDKs and server-only Admin calls.
- **`private.profiles` (private):**
  - `user_id` — UUID primary key referencing `auth.users(id)` (`ON DELETE CASCADE`)
  - `preferred_locale` — `'en'` | `'de'`
  - `status` — `'pending_verification'` | `'active'` | `'suspended'` | `'deleted'`
  - `created_at`, `updated_at`
  - **RLS:** authenticated user may `SELECT`/`UPDATE` only `preferred_locale` where `user_id = auth.uid()`. `status` changes require server-only service role.
- **`private.user_roles` (private):**
  - `user_id` — UUID primary key referencing `auth.users(id)` (`ON DELETE CASCADE`)
  - `role` — enum: `'student'` (default), `'curator'`, `'moderator'`, `'academic-reviewer'`
  - `granted_at`, `updated_at`
  - **RLS:** authenticated user may `SELECT` only their own row; zero client `INSERT`/`UPDATE`/`DELETE` policies (role changes happen solely via audited server-only admin operations).
- **`private.role_audit_log` (restricted operational log, append-only):**
  - `id` — UUID primary key
  - `target_user_id` — opaque UUID (no raw email, nullable only if target is later purged per retention policy)
  - `actor_user_id` — opaque UUID (no raw email)
  - `previous_role`, `new_role`, `reason`, `created_at`
  - **RLS:** completely inaccessible to `student` and anonymous roles (service-role / audited admin access only).
- **Indexes & invariants:**
  - Never store matriculation numbers, real names, or exam PDFs in `private.profiles` or `auth.users` metadata unless approved by a separate privacy decision.
  - Deleting an account deletes `auth.users` (cascading `private.profiles` and `private.user_roles`), removes private `draft`/`pending` submissions, and **nulls/tombstones the owner reference on already-published anonymous `recalled-question` batches** so public study content stays intact and anonymous.
  - Public archive, directory, and recollection projections must never join `auth.users`, `private.profiles`, `private.user_roles`, or `private.role_audit_log`.
  - Synthetic test accounts must use reserved `.invalid` email addresses (for example `student@example.invalid`) and never real Passau accounts.
