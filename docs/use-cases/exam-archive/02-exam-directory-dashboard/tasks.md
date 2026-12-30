# Implementation tasks

- [ ] Confirm open decisions with chapter leads: finalize Next.js 16+ / Tailwind CSS v4 + Supabase PostgreSQL (EU region) stack, mock-exam classification, metadata-only vs. PDF file hosting (UrhG), auth-gated vs. public read access, and catalog source.
- [ ] Assign an archive lead and obtain approval on this specification PR before writing implementation code.
- [ ] Implement versioned catalog loader and taxonomy validation (supporting shared courses and historical renames).
- [ ] Implement `/api/catalog/tree`, `/api/directory/summary`, `/api/directory/items` (delegating to the shared `archive`, `recollections`, and `practice` services with single explicit `origin`, `q=` length/sanitization limits, and `Cache-Control: private, no-store`), and authenticated/idempotent `/api/reports` with exact-revision visibility checks and takedown enforcement.
- [ ] Update synthetic fixtures (`fixtures/past-exam.json`, `fixtures/recalled-question.json`) and `scripts/audit/content.mjs` during implementation to cover `sitting`, `sourceLabel`, and `questionCount` if added to card projections.
- [ ] Build the EN/DE dashboard directory UI with faculty/department/course/term drill-down, three strictly separated origin tabs, separate counts, empty-coverage vs. error states, and report dialog.
- [ ] Run D1–D7 integration and accessibility checks using synthetic `example-*` fixtures; confirm zero private fields leak into any public response.
- [ ] Update `scripts/audit/content.mjs` and tests only if a new approved exam kind (such as official lecturer mock exam) is added by team decision.
- [ ] Complete takedown cache-invalidation drill per the [moderation and takedown runbook](../../../runbooks/exam-moderation-and-takedown.md) before launch.
