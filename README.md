# Interview Platform

A hiring tool where the candidate gets one link and no account. A hiring manager posts a job,
uploads resumes (parsed automatically, no AI), and schedules an interview. The candidate opens a
token-gated portal and works through the interview rounds, and the hiring manager reviews the
results from a dashboard.

This repo holds the whole thing: the web app, the API, the code-execution proxy, a Bruno
collection for testing the API by hand, and the design docs.

## Architecture

```mermaid
flowchart LR
    Web["apps/web<br/>Next.js dashboard +<br/>candidate portal"]
    Core["services/core-api<br/>auth, orgs, jobs, candidates,<br/>sessions, grading"]
    Judge["services/judge-service<br/>stateless proxy"]
    J0["Judge0<br/>(self-hosted, separate)"]
    DB[("Postgres")]
    S3[("S3<br/>resumes")]

    Web -->|REST| Core
    Web -->|"ad hoc Run"| Judge
    Core -->|"grading, server-to-server"| Judge
    Judge --> J0
    Core --> DB
    Core --> S3

    subgraph Roadmap
      Video["video-call-service"]
      WS["workspace-orchestrator"]
      Collab["collab-service"]
    end
    Web -.-> Video
    Web -.-> WS
    Web -.-> Collab
```

core-api is the only service that talks to the database. Hidden DSA test cases never reach the
browser: the web app calls judge-service directly only for an ungraded "Run", and core-api calls
it server-to-server for grading. More detail in [docs/architecture.md](docs/architecture.md).

## What works today and what's planned

Working:

- Login, a super admin who creates hiring managers along with their companies, and role checks
- Jobs, bulk PDF resume upload to S3, and resume parsing into a structured profile
- Scheduling an interview, which creates the candidate's one link and three rounds, plus an
  optional fourth system design round when the hiring manager picks a problem
- The DSA round: two random questions from a pool, a 60 minute timer, Run against Judge0,
  graded submissions, one-shot locking per question, and focus-loss reporting
- The system design round: the candidate drags AWS components onto a board, wires them up and
  runs a deterministic load simulation (steady, spike, AZ failure) against the problem's target
  load. With `GROQ_API_KEY` set, an LLM adds up to 8 hints per round and grades the final
  design; without it the simulation still runs
- A problem bank for system design: seeded presets (`npm run seed:system-design` in
  `services/core-api`) plus each company's own problems, and a review of the submitted board,
  simulation results and AI evaluation on the candidate page
- The hiring manager dashboard for jobs, candidates, companies, and team

Planned (see [docs/roadmap.md](docs/roadmap.md)):

- AI technical round over a live voice call (video-call-service, Groq for question generation)
- VSCode bug-fix round in a browser VS Code (workspace-orchestrator)
- Live collaborative editing in the DSA round (collab-service)

## Layout

| Path | What it is |
|---|---|
| `apps/web` | Next.js 15 dashboard and candidate portal |
| `services/core-api` | Express 5, Prisma, Postgres. Endpoints in `services/core-api/API.md` |
| `services/judge-service` | Express proxy to a self-hosted Judge0 CE |
| `api-collections` | Bruno requests for core-api, grouped by role |
| `docs` | Architecture and plan, roadmap |

## Quickstart

You need Docker. Judge0 is not part of this stack; run it separately on the host (see
`services/judge-service/README.md`) or code execution returns a 502.

```bash
cp .env.example .env    # fill in SECRET_KEY at least
docker compose up --build
```

- Web: http://localhost:3000
- core-api: http://localhost:4000 (routes under `/api/v1`)
- judge-service: http://localhost:4001

Compose starts Postgres and pushes the Prisma schema on boot. To create the first super admin
in development, call `POST /api/v1/auth/bootstrap-admin` (it reads `SUPER_ADMIN_*` from `.env`),
or run the Bruno "Super Admin" folder in `api-collections`. Resume uploads need the AWS
variables.

### Without Docker

Each package is a standalone npm project with its own lockfile (Node 22):

```bash
cd services/core-api && npm ci && npx prisma generate && npm test
cd services/judge-service && npm ci && npm test
cd apps/web && npm ci && npm run typecheck && npm run build
```

CI runs typecheck, tests, and build for each package on every pull request.

## History

The code was consolidated from separate repos (`web-frontend`, `core-api`, `judge-service`,
`bruno-collection`, `platform`) with their full commit history kept under the new paths.
