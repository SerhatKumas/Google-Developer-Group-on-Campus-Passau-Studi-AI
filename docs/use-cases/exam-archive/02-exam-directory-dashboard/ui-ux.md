# Student and reviewer experience

## User journeys

1. **Browse by university structure:** On the dashboard, students see faculty cards (with separate small badges for past exams, student recollections, and AI practice sets). Selecting a faculty drills down into departments → lessons/courses → semester terms (rendered as `2025/26 WS` / `2025 SS`).
2. **Switch cleanly between exam origins:** Each course/term view displays **three clearly separated tabs** (with independent counts):
   - **Past exams / Altklausuren** — official cleared metadata and external links.
   - **Student recollections / Gedächtnisprotokolle** — anonymous recalled batches with a warning that memories may be incomplete.
   - **AI practice exams / KI-generierte Übungsklausuren** — clearly labeled synthetic exams showing grounding terms, model disclosure, human-review status, and possible-errors notice.
3. **Filter, search & reset:** Cascading filter bar (faculty, department, course, term, keyword) keeps selected values in the URL so students can share/bookmark filtered views without leaking user state. Includes a one-click reset control.
4. **Empty vs. error states:**
   - Zero results shows an explicit coverage message (e.g. *"No approved past exams yet for this semester"* / *"Für dieses Semester liegen noch keine freigegebenen Altklausuren vor"*) and links to the other tabs if they have entries.
   - Request failure shows a retryable error banner without claiming zero exams exist.
5. **Report an issue:** Every item card and detail view provides a keyboard-accessible "Report" / "Melden" action opening a simple dialog.

## Accessibility and localization

- Full EN and DE UI strings, origin badges, term labels, empty states, and disclaimers.
- Proper ARIA tab semantics (`role="tablist"`, `role="tab"`, `aria-selected`), live-region result count announcements (`aria-live="polite"`), visible focus rings, and restored focus when closing modals or clearing filters.
- Color is never the sole indicator differentiating exam origins—always pair distinct badges with explicit EN/DE text labels and icons.
