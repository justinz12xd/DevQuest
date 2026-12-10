# DevQuest

> Don't just write code. Understand it. Improve it. Level up.

DevQuest is an AI-powered developer growth platform. It analyzes real GitHub repositories, surfaces evidence-based engineering findings, and turns them into personalized learning paths and hands-on coding challenges (**Quests**) with an XP and progression system.

DevQuest does **not** reward commit counts or lines of code. It rewards improving the quality, maintainability, architecture, testing, documentation, and engineering practices of your projects.

> **Status:** 🚧 Work in progress. The application is under active development; this README will be expanded with full setup, deployment, and test results as features land.

---

## Preview

> Screenshots from the in-progress app running in **demo mode** (fictional sample data, clearly labeled in the UI).

**Dashboard** — progression, real engineering overview per dimension, and "Not enough data" when evidence is missing.

![DevQuest dashboard](docs/screenshots/dashboard.png)

**Analysis report** — overall score, per-dimension confidence and evaluated/unavailable checks, findings with evidence, AI recommendations and personalized quests ([full-page capture](docs/screenshots/analysis-report-full.png)).

![DevQuest analysis report](docs/screenshots/analysis-report.png)

**Quests** — challenges generated from real findings, with difficulty, XP reward and status.

![DevQuest quests](docs/screenshots/quests.png)

## What it answers

1. What am I doing well as a developer?
2. What technical weaknesses should I improve?
3. What concrete actions can I take to become better?

## Core features

- **Repository analysis** — fetches real repository data (metadata, file tree, relevant source files, README, commits) through the GitHub REST API.
- **Deterministic static analysis** across six dimensions:
  | Dimension | Default weight |
  |---|---|
  | Code Quality | 25% |
  | Architecture | 20% |
  | Testing | 20% |
  | Security Indicators | 15% |
  | Documentation | 10% |
  | Git Practices | 10% |
- **AI interpretation** — an LLM (server-side only) explains *actual* findings, suggests improvements and learning topics. AI output is always labeled and distinguishable from static-analysis results.
- **Transparent scoring** — every dimension reports score, confidence, evaluated checks, unavailable checks and an explanation. Missing evidence is shown as *Not enough data*, never as a failure.
- **Quests** — challenges generated from real findings, with instructions, acceptance criteria, difficulty and XP rewards. Completion is labeled *Self-reported* unless actually verified.
- **Progression** — XP, levels, achievements and an XP transaction history, all awarded server-side with idempotency guarantees.
- **Skills profile & learning paths** — distinguishes detected technologies, observed practices, demonstrated skills and self-reported skills.
- **History & comparison** — compare compatible analyses of the same repository to see resolved, new and remaining findings.
- **Demo mode** — a clearly labeled mode with fictional sample data, usable without any credentials.

## Product principles

- Real data over fake metrics.
- Evidence-based analysis over unsupported AI opinions.
- Actionable recommendations over generic advice.
- Developer growth over meaningless gamification.
- Transparent scoring over arbitrary ratings.
- Privacy and security by default.

The score evaluates the analyzed **repository**, not the worth or overall competence of its author.

## Tech stack

**Frontend:** React · TypeScript · Vite · Tailwind CSS · shadcn/ui · React Router · TanStack Query · Zustand · React Hook Form · Zod · Lucide

**Backend:** Supabase (PostgreSQL, Auth, Row Level Security, Edge Functions on Deno)

**Integrations:** GitHub REST API · GitHub OAuth · LLM provider (Anthropic or OpenAI, server-side)

**Deployment:** Vercel (frontend) · Supabase (backend)

## Architecture overview

```
src/
  app/          # providers, router, layouts, route guards
  features/     # feature-first modules (auth, dashboard, repositories,
                # analysis, quests, skills, achievements, history, ...)
  shared/       # ui (design system), lib (clients/utils), domain types, demo fixtures
supabase/
  migrations/   # schema, RLS policies, RPC functions, seed config
  functions/
    _shared/    # framework-free analysis engine, GitHub client, scoring, LLM, quests
    analyze-repository/
    github-proxy/
docs/           # spec, contracts, database and analysis-engine docs
```

### Analysis pipeline

```
metadata → file tree → relevant file selection → static analysis → evidence extraction
        → AI interpretation → scoring → recommendations → quest generation → persistence
```

Deterministic rules produce measurable findings (with file paths and line ranges); the LLM only interprets the evidence it is given. Secrets detected in source files are redacted immediately and never stored, logged or sent to the LLM.

### Security model

- Row Level Security on every user-owned table.
- XP awards, quest completion and achievement unlocking happen only in `SECURITY DEFINER` database functions with idempotency keys — clients cannot award themselves XP.
- GitHub tokens, LLM keys and the Supabase service-role key are only used server-side.

## Getting started

> Full instructions will be finalized as the implementation completes.

```bash
pnpm install
cp .env.example .env.local   # fill in VITE_SUPABASE_URL and VITE_SUPABASE_ANON_KEY
pnpm dev
```

Without Supabase credentials the app still runs and offers the labeled **demo mode**.

### Environment variables

| Variable | Where | Required for |
|---|---|---|
| `VITE_SUPABASE_URL` | frontend | auth & data (mandatory outside demo mode) |
| `VITE_SUPABASE_ANON_KEY` | frontend | auth & data (mandatory outside demo mode) |
| `GITHUB_TOKEN` | Edge Functions secret | higher GitHub API rate limits (optional) |
| `GITHUB_CLIENT_ID` / `GITHUB_CLIENT_SECRET` | Supabase Auth provider | GitHub OAuth login (optional) |
| `LLM_PROVIDER` / `LLM_API_KEY` / `LLM_MODEL` | Edge Functions secret | AI interpretation (optional; analysis still completes without it) |

### Supabase

```bash
pnpm exec supabase login
pnpm db:link --project-ref <your-project-ref>
pnpm db:push               # apply migrations
pnpm functions:deploy      # deploy edge functions
```

## Documentation

| Document | What it covers |
|---|---|
| [Product spec](docs/SPEC.md) | Full product vision, principles, features, scoring, quest system and acceptance criteria |
| [Shared contracts](docs/CONTRACTS.md) | Binding technical decisions: layout, DB enums, RPCs, edge-function APIs, error envelope, design tokens |
| [Database](docs/DATABASE.md) | Schema, RLS matrix, RPC signatures and return shapes |
| [Analysis engine](docs/ANALYSIS_ENGINE.md) | Pipeline, rule catalog, scoring formula, LLM contract |

## Roadmap

- [x] Product spec and shared contracts
- [x] Database schema, RLS policies and RPC functions
- [x] Frontend foundation and design system
- [x] Analysis engine and Edge Functions
- [ ] Feature pages (dashboard, repositories, reports, quests, skills, history, settings)
- [ ] Deployment (Vercel + Supabase)
- [ ] Automated tests

## License

To be defined.
