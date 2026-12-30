# Exam directory dashboard

- **Status:** Proposed for review (Milestone 1 specification PR)
- **Owner:** Pending assignment (chapter archive lead)
- **Reviewers:** Chapter code owners (`@SerhatKumas`, `@Udalmia`), moderation lead, and academic review lead
- **Personas:** Signed-in University of Passau student, curator, moderator, academic reviewer

## Problem and outcome

Students opening the Studi AI dashboard need a single, easy-to-browse directory covering all faculties, departments, lessons/courses, and semester terms—showing previous exams alongside approved student recollections and mock/practice exams.

This use case builds on [01-faculty-exam-archive](../01-faculty-exam-archive/description.md) by defining how the authenticated dashboard combines and navigates all three exam origins without ever blurring official archive entries, anonymous recollections, and AI-generated practice exams.

## Scope

**In scope**
- Dashboard browse and search experience across all University of Passau faculties, departments, courses, and semester terms (`YYYY-WS` / `YYYY-SS`).
- Separate tabs/sections and independent counts for:
  - `past-exam` (`origin: "archive-metadata"`)
  - `recalled-question` (`origin: "student-recalled"`, always anonymous)
  - `ai-practice-exam` (`origin: "ai-generated"`, bilingual AI disclosure and human-review status)
- Empty-coverage indicators (distinguishing "no exams available yet for this course/term" from a failed request).
- Detail previews, authorized external links, report action, and immediate hiding of withdrawn/taken-down entries.

**Out of scope**
- Creating or editing archive entries, recalled submissions, or AI-generated exams (see [01-faculty-exam-archive](../01-faculty-exam-archive/description.md), [01-recalled-question-submission](../../student-contributions/01-recalled-question-submission/description.md), and [01-ai-practice-exam-generator](../../ai-exam-generation/01-ai-practice-exam-generator/description.md)).
- University account login and session handling (see [02-university-auth-and-dashboard](../../student-contributions/02-university-auth-and-dashboard/description.md)).
- AI-assisted exam upload and automated deduplication (planned for Milestone 2).

## Proposed tech stack (for review)

Aligned with the chapter owner's review feedback (final sign-off pending):

- **Frontend:** Next.js 16+ (App Router), React 19, TypeScript, Tailwind CSS v4 (standardized with `docs/reference/website-aidd/` to avoid App Router SSR friction and keep onboarding consistent; replaces earlier Next.js 15 + `styled-components` draft proposal), `lucide-react` (icons), `recharts` (faculty/term coverage analytics charts).
- **Optional PDF export (`jspdf`):** Deferred until needed for cleared/synthetic practice or summary sheets; must verify German umlauts (`ä/ö/ü/ß`) and math/LaTeX rendering before committing to `jspdf`, and never generate or re-host copyrighted past-exam PDFs (UrhG).
- **Backend:** Next.js API Routes, Server Actions & Middleware (Node.js runtime).
- **Database & storage:** Supabase PostgreSQL with Row Level Security (RLS) hosted in an **EU region (GDPR)**, keeping `past-exam`, `recalled-question`, and `ai-practice-exam` strictly separated; optional private Supabase Storage buckets only if file hosting receives separate clearance.
- **Additional items for confirmation:** validation (`zod`), EN/DE i18n, search/indexing, caching/invalidation strategy, and testing tools (Vitest + Playwright).

## Open decisions (confirm before implementation)

1. **Mock exam classification:** Are lecturer-provided official mock exams a subtype of `past-exam` (with `rightsCleared: true`), or do they require a fourth distinct `kind` / `origin`? AI-generated mock exams must remain `ai-practice-exam`.
2. **File hosting vs. metadata + links:** Milestone 1 defaults to metadata and authorized source links only (per [01-faculty-exam-archive](../01-faculty-exam-archive/description.md) and German copyright law UrhG). Hosting PDF files requires separate legal/university clearance.
3. **Access scope:** Should the catalog and `past-exam` metadata require login to view inside the dashboard, or remain publicly browsable with login required only for dashboard personalization and submissions?
4. **Catalog data source:** Authoritative source and sync cadence for University of Passau faculties, departments, and course codes.
5. **Tech stack:** Approve or revise the proposed stack above (including EU hosting region, search engine, caching layer, and `jspdf` export rules).
