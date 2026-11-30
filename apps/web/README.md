# web-frontend

Web app for the Interview Platform. Talks to `core-api` for authentication.

## What this app does

- `/login`: email and password sign-in. There is no signup page or invite flow: every account
  is created directly (with a real password) by a super admin (`POST /users` on `core-api`)
  and logs in here with that password from the start.
- `/dashboard`: landing page after login.
- `/dashboard/companies` (super admin only): every company on the platform, and a dialog to
  found a new one together with its first hiring manager.
- `/dashboard/team` (hiring manager only): the hiring managers in the caller's own company.
- `/dashboard/jobs`: a hiring manager's own jobs (super admin sees every company's, read-only);
  create a job with a rich-text description.
- `/dashboard/jobs/[id]`: one job — its description, bulk resume upload (drag-and-drop PDFs,
  each becomes a candidate), the candidate list, and per-candidate interview scheduling. The
  Schedule button hides once a candidate already has a session (one interview per candidate).
- `/dashboard/jobs/[id]/candidates/[candidateId]`: one candidate's full parsed resume profile
  (summary, work experience, education, skills grouped by the resume's own categories, and
  every other resume section such as projects/certificates/achievements) plus their interview
  history. Resume hyperlinks (LinkedIn, GitHub, project repos, certificate badges, ...) render
  inline on the exact resume text they're attached to, not as a separate link list. When the
  interview has a system design round, the submitted board, simulation results and AI
  evaluation show here too.
- `/dashboard/system-design-problems` (hiring manager): the system design problem bank, presets
  plus the company's own problems, with create, edit and delete.
- `/interview/[token]/system-design`: the candidate's system design round, a drag-and-drop AWS
  board with per-component config, load simulation and AI hints. A walkthrough video lives at
  `public/system-design-walkthrough.mp4`.

## Running this app

Start the whole stack from the repo root with `docker compose up --build`, see the
[root README](../../README.md#quickstart). The app is available at `http://localhost:3000`.

To run it without Docker (requires Node.js 20+ installed locally):

```bash
npm install
npm run dev
```

## Code structure

```
src/
  app/         pages (Next.js App Router): /, /login, /dashboard, /dashboard/companies,
               /dashboard/team, /dashboard/jobs, /dashboard/jobs/[id],
               /dashboard/jobs/[id]/candidates/[candidateId]
  components/
    layout/    dashboard shell (sidebar, header)
    ui/        shadcn/ui primitives (Button, Input, Dialog, FileDropzone, DateTimePicker,
               RichTextEditor, ...)
  lib/
    api.ts     typed client for every core-api endpoint this app calls
    utils.ts   the cn() class-name helper
  styles/      global CSS, Tailwind theme tokens
```

Convention: every backend call goes through `src/lib/api.ts`, never a direct `fetch` call
inside a component.
