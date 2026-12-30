# Test plan

Use synthetic `example-*` fixtures spanning at least two faculties, one shared cross-department course, a renamed department, multiple sittings within a term, and an empty term.

- **D1 (Taxonomy & filters):**
  - Verify cascading faculty → department → course → term filters and shared-course visibility across both mapped departments.
  - Confirm historical links resolve after a department/course rename.
  - Confirm mismatched filter combinations return `400`.
- **D2 (Strict origin separation):**
  - Seed all three origins for the same `(faculty, department, courseCode, term)`.
  - Verify `/api/directory/summary` returns separate counts and `/api/directory/items` rejects missing/combined origins with `400`.
  - Verify `q=` search queries never mix items across origins, sanitize/reject control characters and queries over 100 characters with `400`, and use parameterized queries only.
  - Confirm UI never merges counts or renders recalled/AI items inside the `Past exams` tab.
- **D3 (Disclosures & anonymity):**
  - Verify `Past exam` / `Altklausur`, `Student recollection` / `Gedächtnisprotokoll`, and `AI-generated practice exam` / `KI-generierte Übungsklausur` appear in EN and DE.
  - Verify `recalled-question` payloads contain zero identity/private fields (`email`, `userId`, `studentId`, `matriculationNumber`, `privateNotes`).
  - Verify `ai-practice-exam` items display `groundedInTerms`, `modelDisclosure`, `humanReviewed`, and error warning; confirm sets with `humanReviewed: false` stay excluded from counts, lists, and `GET /api/practice/{slug}`.
  - Verify `slug` uniqueness is enforced globally across all three origins.
- **D4 (Approval & takedown visibility):**
  - Seed an entry with stale approval (`approval.revision !== revision`) and verify it is excluded from summary counts, lists, and details.
  - Withdraw a published entry while cache eviction is delayed and confirm `GET /api/directory/summary`, `GET /api/directory/items`, detail routes (including `GET /api/practice/{slug}`), and redirects all stop serving it immediately and return `Cache-Control: private, no-store`.
- **D5 (Empty vs. error states):**
  - Verify valid empty term renders the "no coverage yet" message (distinct from `503` backend outage banner).
- **D6 (Keyboard & EN/DE accessibility):**
  - Navigate faculties, switch origin tabs, filter, clear filters, and open/close the report dialog using keyboard only in EN and DE; confirm `aria-live` updates.
- **D7 (Reporting):**
  - Reject unauthenticated `POST /api/reports` with `401` and unverified/CSRF-invalid requests with `403`.
  - Submit a valid report, verify `202` opaque ticket response, duplicate/idempotent replay returning the existing ticket without duplicating moderation rows, rate-limit behavior (`429`), and verify reports are invisible in public APIs.
