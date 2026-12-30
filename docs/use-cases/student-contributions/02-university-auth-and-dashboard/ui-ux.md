# Student and reviewer experience

## User journeys

1. **Sign-up:** Student enters their university email and password, sees password rules and an inline note listing accepted university domains (plus privacy notice and Impressum links), and receives a clear confirmation screen asking them to verify their email—without revealing whether an account already existed.
2. **Email verification:** Opening the verification link confirms activation in EN/DE with a clear action to sign in, or an accessible expired-link view with a resend button.
3. **Login & password reset:** Simple sign-in form with show/hide password toggle, language switcher (EN/DE), and forgot-password link. Failed attempts show a generic, screen-reader-announced error summary without clearing the email field.
4. **Dashboard home:** After login, the student lands on a clean dashboard featuring:
   - Navigation to the **Exam Directory** (faculties, departments, courses, terms), **My Contributions** (placeholder/link to Milestone 2), and **Practice Exams** (placeholder/link to Milestone 3).
   - Quick summary of available catalog coverage separated by exam origin (past exams, student recollections, AI practice exams).
   - Account menu with language preference, privacy notice, sign out, and delete account action.
   - Role-gated links (moderation/academic review queues) rendered only when the server confirms the role.

## Localization and accessibility

- Provide full EN and DE strings for every label, validation error, email template, status banner, and privacy disclaimer (for example: `Sign in` / `Anmelden`, `Create account` / `Konto erstellen`, `Verify your university email` / `Universitäts-E-Mail bestätigen`).
- Associate every `<input>` with an explicit `<label>`, `autocomplete` hints (`email`, `current-password`, `new-password`), and `aria-describedby` for rules and errors.
- Move focus to an error summary on failed submission and support full keyboard navigation with visible focus indicators.
