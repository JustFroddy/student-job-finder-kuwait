# Student Job Finder Kuwait (MVP)

Modern, bilingual (Arabic/English) platform connecting students (17+) in Kuwait with part‑time or full‑time jobs. Includes:
- Landing page
- Auth (email/password) for Students & Employers (JWT)
- Student dashboard (profile, search, save, apply, track)
- Employer dashboard (post jobs, manage applicants, message)
- Job search & details
- File upload for CV
- In‑app notifications (MVP)
- SQLite database (self‑contained), Express backend
- React + Vite + Tailwind frontend
- i18n (Arabic / English)
- Payment stubs for monetization (placeholders)

> **Note:** Google/Apple login & payment gateway are stubbed with placeholders. Swap in real providers later (e.g., Firebase Auth, Apple Sign-In, MyFatoorah/Tap).

---

## Quick Start

### 1) Backend
```bash
cd backend
cp .env.example .env   # optionally edit JWT secret
npm install
npm run migrate        # sets up SQLite DB
npm run dev            # http://localhost:4000
```

### 2) Frontend
```bash
cd frontend
npm install
npm run dev            # http://localhost:5173
```

Default student test user:
- email: student@test.com
- password: 123456

Default employer test user:
- email: employer@test.com
- password: 123456

---

## Tech
- **Backend:** Node.js, Express, SQLite (better-sqlite3), JWT, bcrypt, multer
- **Frontend:** React (Vite), React Router, TailwindCSS, i18next
- **Design:** Minimal, student-friendly, mobile-first

## Environment
- Node 18+ recommended
- No external services required for MVP

## Structure
```
backend/  # API + DB
frontend/ # React app
uploads/  # stored CVs (local dev only)
```

## Monetization (stubs)
- Featured listings flag on jobs
- Subscription checks (fake middleware)
- Payment gateway placeholders (MyFatoorah/Tap integration points in backend/payments.js)

---

## Production Notes
- Replace JWT secret & CORS origins
- Serve frontend via the backend in production or host statically
- Swap SQLite with Postgres/MySQL for scale
- Replace stubbed payments and OAuth with real providers
