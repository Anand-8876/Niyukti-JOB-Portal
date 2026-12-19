# Niyukti: Job Portal (frontend)

Frontend for a job portal, plus an early prototype of an AI mock-interview app.

## What's here

**Job portal landing page (Next.js, `app/` + `components/`)**

- Hero search section
- Job categories grid
- Featured jobs with skills, location and salary tags
- Company spotlight
- Responsive layout with Tailwind CSS, Radix UI components and Framer Motion animations

Job data is currently static sample data; there is no backend yet.

**Mock-interview prototype (Vite + React, `src/`)**

- Interview setup, interview session and results pages, plus user and admin dashboards
- Voice answers with the browser **Web Speech API** (`SpeechRecognition` for speech-to-text, `speechSynthesis` to read questions aloud)
- Protected routes with a role check for admin pages (client-side demo auth)

> **Status:** two prototypes share this repo. `package.json` runs the Next.js portal; the interview app's config is in the `* (2).*` files and is not yet set up to run.

## Run the job portal

```bash
npm install
npm run dev   # http://localhost:3000
```

## Stack

Next.js, React, TypeScript, Tailwind CSS, Radix UI, Framer Motion · Vite, React Router, Web Speech API
