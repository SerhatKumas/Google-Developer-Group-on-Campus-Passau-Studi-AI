# API and integration contracts

All endpoints validate taxonomy parameters on the server, return only approved public projections matching exact approved revisions, and omit all private/auth fields.

**Service delegation (no duplicated list logic):**
`GET /api/directory/items` is a unified dashboard facade that **delegates to the owning service layer** based on the required single `origin` parameter:
- `origin=archive-metadata` → delegates to the same service backing `GET /api/archive` ([01-faculty-exam-archive](../01-faculty-exam-archive/api.md)).
- `origin=student-recalled` → delegates to the same service backing `GET /api/recollections` ([01-recalled-question-submission](../../student-contributions/01-recalled-question-submission/api.md)).
- `origin=ai-generated` → delegates to the same service backing `GET /api/practice/{slug}` ([01-ai-practice-exam-generator](../../ai-exam-generation/01-ai-practice-exam-generator/api.md)).

**Caching & takedown headers:**
- Default `Cache-Control: private, no-store` on `GET /api/directory/summary` and `GET /api/directory/items` so withdrawn items disappear immediately from counts, lists, and search hits (Rule 09).
- If shared read caching is introduced later, require synchronous cache-tag/key invalidation before a withdrawal endpoint returns success, plus server-side visibility/revision rechecks on every read.

**Endpoints:**
- **`GET /api/catalog/tree?locale=en|de`**
  - Returns the active versioned faculty → department → course taxonomy plus available semester terms.
  - Supports caching keyed by catalog version and locale (`Cache-Control: public, max-age=300, stale-while-revalidate=600` when catalog-only and unauthenticated).
- **`GET /api/directory/summary?faculty=&department=&courseCode=&term=`**
  - Header: `Cache-Control: private, no-store`.
  - Returns separate origin counts: `{ taxonomy, counts: { pastExam, recalledQuestion, aiPracticeExam }, coverageStatus }`.
  - Returns `400` for incompatible filter combinations (e.g. course not in selected faculty).
  - Returns `200` with zero counts when valid taxonomy has no approved records yet.
- **`GET /api/directory/items?origin=archive-metadata|student-recalled|ai-generated&faculty=&department=&courseCode=&term=&q=&cursor=&limit=`**
  - Header: `Cache-Control: private, no-store`.
  - Requires an explicit single `origin` so responses never mix exam kinds.
  - Search parameter `q=` is trimmed, Unicode-normalized, capped at **100 characters**, rejected with `400` if oversized or containing control characters, and matched via parameterized queries **only after** applying the single `origin` filter.
  - Returns `{ origin, items, nextCursor, totalMatching }` with only the fields allowed for that origin's projection shape.
  - Returns `400` for missing/unknown `origin`, invalid `term`, invalid `q=`, or mismatched taxonomy filters.
- **Detail routes (delegating to owning use cases):**
  - `GET /api/archive/{slug}` — past exam metadata + authorized source link; `404` if hidden/withdrawn.
  - `GET /api/recollections?courseCode=&term=&sitting=` — approved anonymous batches only.
  - `GET /api/practice/{slug}` — visible `humanReviewed: true` practice set, disclosures, questions, and solutions; `404` if hidden/withdrawn (defined in [01-ai-practice-exam-generator](../../ai-exam-generation/01-ai-practice-exam-generator/api.md)).
- **`POST /api/reports`**
  - Actor: **authenticated, email-verified student session** in Milestone 1 (CSRF-checked via `Origin`/`Host` + double-submit token).
  - Input: `{ kind, slug, category, note }` (categories: `copyright`, `personal_data`, `active_exam_leak`, `wrong_taxonomy`, `other`) plus optional `Idempotency-Key` header.
  - Deduplication & idempotency: repeated requests with the same `Idempotency-Key` or an open report from the same account for the same `(kind, slug, category)` return `202 Accepted` with the existing opaque ticket ID rather than creating duplicate queue items.
  - Rate-limited; writes to restricted moderation queue only. Reporter identity is never exposed publicly.
  - Returns `401` if unauthenticated, `403` if unverified/suspended/CSRF check fails, `404` if target item is absent/unknown, `422` for invalid category/note, `429` when throttled.
- **Error states:** `400` invalid filter/`origin`/`q=`, `401` missing/expired session (on gated routes or `POST /api/reports`), `403` forbidden/CSRF failure, `404` absent or withdrawn item, `429` throttling, `503` fail-closed if visibility check or storage fails.
