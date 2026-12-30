# Data model

The directory dashboard **reads typed public projections** and does not duplicate or flatten private operational tables.

- **Taxonomy catalog (`faculties`, `departments`, `courses`, `course_department_map`):**
  - Stable opaque IDs mapped to localized EN/DE names, canonical `courseCode`, and effective terms (`effectiveFrom`, `effectiveTo`).
  - Explicit many-to-many `course_department_map` supports courses offered across multiple departments/faculties.
- **Directory summary projection (grouped by `facultyId`, `departmentId`, `courseCode`, `term`):**
  - `counts`: `{ pastExam: number, recalledQuestion: number, aiPracticeExam: number }`
  - Only counts records that are currently published/approved on their exact latest revision and not withdrawn.
- **Three strictly separate item shapes:**
  1. **`PastExamCard` (`kind: "past-exam"`, `origin: "archive-metadata"`):**
     `slug`, `title`, `faculty`, `department`, `courseCode`, `term`, `sitting`, `sourceLabel`, `sourceUrl`, `rightsCleared: true`.
  2. **`RecalledGroupCard` (`kind: "recalled-question"`, `origin: "student-recalled"`):**
     `slug`, `title`, `faculty`, `department`, `courseCode`, `term`, `sitting`, `anonymousPublic: true`, `questionCount`. **Explicitly omits** `userId`, `email`, `studentId`, `matriculationNumber`, `privateNotes`, and raw submission timestamps.
  3. **`AiPracticeExamCard` (`kind: "ai-practice-exam"`, `origin: "ai-generated"`):**
     `slug`, `title`, `faculty`, `department`, `courseCode`, `term`, `groundedInTerms`, `modelDisclosure`, `humanReviewed: true`, `disclosure: { en: "AI-generated practice exam", de: "KI-generierte Übungsklausur" }`.
     *Projection invariant:* `humanReviewed: true` acts as the strict public-projection filter—unreviewed or newly edited sets stay hidden until an `academic-reviewer` approves that exact revision (matching [01-ai-practice-exam-generator](../../ai-exam-generation/01-ai-practice-exam-generator/data-model.md)).
- **Fixture & validator alignment note:**
  - `sitting`, `sourceLabel`, and `questionCount` on `PastExamCard` and `RecalledGroupCard` are not yet present in `fixtures/past-exam.json` or `fixtures/recalled-question.json`. Updating those synthetic fixtures and `scripts/audit/content.mjs` is tracked as an implementation task in [tasks.md](tasks.md).
- **Uniqueness & invariants:**
  - `slug` uniqueness is **global across all three origins** (matching the existing checks in `scripts/audit/content.mjs` and `test/content-audit.test.mjs`).
  - Term format strictly matches `/^\d{4}-(WS|SS)$/`.
  - Any official-mock-exam subtype or 4th `kind` requires an explicit update to this data model, rules, and `scripts/audit/content.mjs` after team approval.
