# Client Onboarding Form (Next.js + React Hook Form + Zod)

A minimal, accessible client onboarding form built with **Next.js (App Router)**, **React Hook Form**, and **Zod**. Submits JSON to an external endpoint, shows inline validation, and renders clear success/error states.

## 🚀 Setup

```bash
npm install
cp .env.example .env.local
# edit .env.local if needed
npm run dev
```

### Env
- `NEXT_PUBLIC_ONBOARD_URL` — external POST endpoint (defaults to the test URL).

## 🧩 Tech Stack
- Next.js (App Router)
- React Hook Form + Zod (+ @hookform/resolvers)
- Tailwind CSS
- fetch API for submission

## ✅ Requirements Covered
- Zod validations with inline error messages
- Submit disabled while submitting
- Values persist on validation errors
- Success message with submitted summary (2xx)
- Error notice for non-2xx or network errors
- Accessible labels, fieldsets, focus states
- Services as multi-select checkboxes
- Native date input

## ➕ Bonus Features
- Pre-fill services from query params (e.g., `?service=UI%2FUX&service=Web%20Dev`)
- Unit tests for Zod schema (`npm test`)

## 🧪 Testing
```bash
npm test
```

## 🗂️ Structure
```
app/
  layout.tsx
  page.tsx
components/
  OnboardingForm.tsx
lib/
  schema.ts
__tests__/
  schema.test.ts
```

## 🔌 Submission
The form posts to `process.env.NEXT_PUBLIC_ONBOARD_URL` with headers:
```
Content-Type: application/json
```
Example body:
```json
{
  "fullName": "Ada Lovelace",
  "email": "ada@example.com",
  "companyName": "Analytical Engines Ltd",
  "services": ["UI/UX", "Web Dev"],
  "budgetUsd": 50000,
  "projectStartDate": "2025-09-01",
  "acceptTerms": true
}
```

## 📝 Assumptions
- Budget is optional, integer 100–1,000,000 when present.
- Dates validated against user's local date (today or later).
- Minimal styling via Tailwind; feel free to theme.

## 📄 License
MIT
