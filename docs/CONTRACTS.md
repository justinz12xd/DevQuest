# DevQuest — Shared Contracts

Binding decisions shared by every implementation agent. The full product spec lives in `docs/SPEC.md`.
If you need to deviate, document it in this file under "Deviations" with a reason.

## Stack
- Frontend: Vite + React 18/19 + TypeScript (strict) + Tailwind CSS v4 + shadcn/ui + lucide-react + React Router v7 (library/data mode) + TanStack Query v5 + Zustand + React Hook Form + Zod. Package manager: **pnpm**.
- Backend: Supabase (Postgres + Auth + RLS + Edge Functions in Deno). No separate backend server.
- LLM: server-side only, inside Edge Functions. Provider abstraction via env `LLM_PROVIDER` (`anthropic` | `openai` | `none`), `LLM_API_KEY`, `LLM_MODEL`. Default model for anthropic: `claude-sonnet-5-5`. When `none`/unset, the pipeline still completes with deterministic results and marks AI sections as "AI interpretation unavailable".

## Repository layout (screaming / feature-first)
```
src/
  app/            # providers, router, layouts, route guards
  features/
    auth/ onboarding/ landing/ dashboard/ repositories/ analysis/
    quests/ skills/ achievements/ history/ settings/ learning-paths/
  shared/
    ui/           # shadcn components + design-system primitives
    lib/          # supabase client, query client, utils, env
    domain/       # shared TS types mirroring DB + analysis contracts (types.ts)
    demo/         # demo-mode fixtures (fictional, clearly labeled)
supabase/
  migrations/     # timestamped SQL: schema, RLS, RPC functions, seed of achievements
  functions/
    _shared/      # Deno-compatible pure TS: github client, analysis engine, scoring, llm, quests
    analyze-repository/
    github-proxy/
  config.toml
docs/
```
Each feature folder owns: `pages/`, `components/` (presentational), `containers/` or hooks (`hooks/` with TanStack Query), `api.ts` (data access). Container-presentational pattern.

## Database (Postgres, schema `public`)
Tables exactly as in SPEC §22, plus:
- `analyses.status` CHECK in: `queued`, `fetching_repository`, `inspecting_structure`, `analyzing_code`, `evaluating_architecture`, `generating_insights`, `creating_quests`, `completed`, `failed`.
- `analyses.error_message text`, `analyses.weights jsonb`, `analyses.ai_available boolean`, `analyses.files_analyzed int`, `analyses.learning_topics jsonb`.
- `analysis_dimensions.category` / `findings.category` / `quests.category` CHECK in: `code_quality`, `architecture`, `testing`, `documentation`, `git_practices`, `security`.
- `analysis_dimensions.score` nullable (NULL = "Not enough data"). `confidence` CHECK in `low`,`medium`,`high`.
- `findings.severity` CHECK in `critical`,`high`,`medium`,`low`,`info`. `findings.source_type` CHECK in `static`,`ai`. `findings.ai_explanation text` nullable. `findings.fingerprint` = stable hash of (category, rule_id, file_path, normalized title) used to diff analyses. `findings.rule_id text`.
- `quests.difficulty` CHECK in `beginner`,`intermediate`,`advanced`,`expert`. `quests.status` CHECK in `available`,`in_progress`,`completed`,`verified`. `quests.completion_type` CHECK in `self_reported`,`verified`. `quests.resources jsonb` (only real, well-known doc URLs or none). `quests.learning_path_module_id` nullable.
- `quest_submissions.verification_status` CHECK in `self_reported`,`pending`,`verified`,`rejected`.
- `xp_transactions.idempotency_key` UNIQUE. `transaction_type` in `quest_completion`,`achievement_unlock`.
- `profiles` adds `onboarding_completed boolean default false`, `languages text[]`, `preferred_areas text[]`, `total_xp int default 0` (written only by security-definer functions).
- `learning_path_modules` adds `learning_objective`, `explanation`, `practical_activity`, `quest_id`.
- `skill_snapshots` (user_id, skill_name, assessment_level, analysis_id, created_at) for progress over time.

### RLS
Enabled on every table. Users select/insert/update only rows where `user_id = auth.uid()` (or via parent ownership for child tables). `achievements` readable by `authenticated`. Clients can NEVER write: `xp_transactions`, `user_achievements`, `profiles.total_xp`, `analyses`/`analysis_dimensions`/`findings` (written by the Edge Function using service role), `quests.status = 'verified'`, `quests.xp_reward`.

### RPC (SECURITY DEFINER, `set search_path = public`)
- `start_quest(p_quest_id uuid) returns quests`
- `submit_quest_completion(p_quest_id uuid, p_evidence_url text, p_explanation text) returns jsonb` — validates ownership & status, inserts submission (`self_reported`), sets quest `completed` + `completion_type='self_reported'`, awards XP from server-side config table `xp_rewards(difficulty, amount)` using idempotency key `quest:<quest_id>`, then calls `evaluate_achievements(auth.uid())`. Returns `{xp_awarded, total_xp, level, unlocked_achievements[]}`.
- `evaluate_achievements(p_user uuid)` — internal (not granted to `authenticated`); unlocks based on real events, idempotent via unique (user_id, achievement_id) and key `achievement:<code>`.
- `get_user_progress() returns jsonb` — level, xp, next-level threshold. Level thresholds in table `levels(level, title, min_xp)`: 1 Apprentice 0, 2 Junior Developer 300, 3 Code Explorer 800, 4 Software Craftsman 1600, 5 Senior Mindset 3000, 6 Engineering Master 5000.
- `log_activity` happens inside functions / edge function, not from the client (clients may insert only `quest_started` via `start_quest`).

## Edge Functions (Deno, `supabase/functions`)
- `github-proxy` — POST `{action: 'parse_url'|'get_repo'|'list_user_repos'|'search_repos', ...}`. Uses `GITHUB_TOKEN` if set, else unauthenticated. Normalizes responses to `GithubRepoSummary`. Surfaces rate limits as `{error:{code:'RATE_LIMITED', resetAt}}`.
- `analyze-repository` — POST `{owner, repo}` with user JWT. Creates `analyses` row (`queued`), returns `{analysisId}` immediately, continues in background (`EdgeRuntime.waitUntil`), updating `status` per stage. Pipeline per SPEC §10. Persists dimensions, findings, quests, learning path, skills, activity event, and calls `evaluate_achievements`. Caches: if a completed analysis exists for same user+repo+commit_sha+analyzer_version, return it.
- Error envelope for all functions: `{ error: { code: string, message: string, details?: unknown } }`. Codes: `INVALID_INPUT`, `NOT_FOUND`, `RATE_LIMITED`, `PRIVATE_REPO`, `REPO_TOO_LARGE`, `EMPTY_REPO`, `LLM_UNAVAILABLE`, `UNAUTHORIZED`, `INTERNAL`.
- `ANALYZER_VERSION = '1.0.0'`. Comparisons only between equal analyzer versions.

## Frontend data access
- Supabase JS client in `src/shared/lib/supabase.ts` (null-safe: if env missing, app runs in demo mode only).
- Analysis progress: poll `analyses` row via TanStack Query `refetchInterval` while status not in (`completed`,`failed`). Show real stage name, no fake percentages.
- Demo mode: `useDemoMode()` from a Zustand store; entering demo shows a persistent amber "DEMO — fictional sample data" banner. Demo data lives only in `src/shared/demo/` and is never written to Supabase.

## Shared TS domain types
`src/shared/domain/types.ts` mirrors the DB rows (Profile, Repository, Analysis, AnalysisDimension, Finding, Quest, QuestSubmission, XpTransaction, Achievement, UserAchievement, DeveloperSkill, LearningPath, LearningPathModule, ActivityEvent, GithubRepoSummary). The edge-function side keeps its own copy in `supabase/functions/_shared/types.ts` with the same names/fields.

## Design tokens
From SPEC §4: bg #090B10, surface #11141C, elevated #181D28, border #262D3A, primary #8B5CF6, secondary #22D3EE, success #22C55E, warning #F59E0B, danger #EF4444, text #F3F4F6, muted #9CA3AF. Fonts: Geist (UI) + JetBrains Mono (code/technical). Radius modest (6–10px). Dark by default.

## Deviations
- **DB / achievement XP idempotency key**: `achievement:<user_id>:<code>` instead of `achievement:<code>`, because `xp_transactions.idempotency_key` is globally UNIQUE and the bare code would collide across users.
- **DB / client writes are stricter than "select/insert/update own"**: clients only get SELECT on most tables (see `docs/DATABASE.md` RLS matrix). Clients can insert/update/delete `repositories` (own), delete `github_accounts`, update limited profile/learning-path columns. `github_accounts.encrypted_token_reference` is not selectable, so clients must not `select('*')` on it.
- **DB / `profiles.onboarding_completed`** is not client-updatable; use `complete_onboarding(...)` (all args optional).
- **DB / extra fields**: `quests.analysis_id`, `quests.related_skill`, `quests.started_at`, `quests.updated_at`, `repositories.is_private`, `analyses.updated_at`. Reference config tables `levels` and `xp_rewards`.
- **DB / `submit_quest_completion`** requires explanation of 10-2000 chars, accepts quests in `available` or `in_progress`, and returns extra keys `level_title, leveled_up, already_completed, quest_id, completion_type` (re-submitting a completed quest is an idempotent no-op with `xp_awarded: 0`). `xp_awarded` is quest XP only; `total_xp` includes achievement bonuses.
- **DB / `evaluate_achievements`** returns a jsonb array of newly unlocked achievements. `record_activity` and `level_for_xp` are service-role only.
- **Frontend / shadcn location**: shadcn components live in `src/shared/ui` (alias `@/shared/ui/*`), not `src/components/ui`. Design-system primitives are exported from `@/shared/ui` (index.ts) next to them.
- **Frontend / theme tokens**: shadcn `--secondary` maps to the elevated surface (neutral) so stock components stay usable; the cyan accent is exposed as Tailwind `cyan` / `--dq-cyan` (also `surface`, `elevated`, `success`, `warning`, `danger`). Dark-only (no light theme).
- **Frontend / versions**: TypeScript pinned to ~5.9 (typescript-eslint does not support TS 7); React Router 7.x (`createBrowserRouter` + lazy routes); Vite 8, Tailwind 4, React 19.
- **Frontend / extra type values** (backend should use these strings): `SkillAssessmentLevel` = unknown|emerging|developing|proficient|strong; `LearningStatus` = not_started|in_progress|completed; `SkillCategory` = programming|software_engineering|testing|development_practices; `ActivityEventType` = repository_analyzed|analysis_completed|quest_started|quest_completed|achievement_unlocked. `types.ts` still needs reconciling with the DB extras above (`analysis_id`, `started_at`, `is_private`, ...) by the data-layer agents.
- **Frontend / routes**: added `/forgot-password`, `/reset-password` (public). Scripts `db:link`, `db:push`, `functions:deploy` use the Supabase CLI devDependency (3.5.0).
- **Engine / `analysis_dimensions.unavailable_checks`**: the column is `jsonb` (default `'[]'`), but the shared TS type says `number`. The engine writes the integer count (works in jsonb). The per-check reasons are included in `explanation` text. If a list is preferred, change one line in `_shared/persistence.ts`.
- **Engine / `analyses.error_message`** is `"<CODE>: <safe message>"` (e.g. `REPO_TOO_LARGE: ...`) so the UI can map recovery actions by prefix.
- **Engine / success payloads of `github-proxy`** (not specified before): `parse_url -> {parsed}`, `get_repo -> {repo}` (with `languages`), `list_user_repos -> {repos,page,perPage,hasMore}`, `search_repos -> {repos,totalCount,page,perPage,hasMore}`. `get_repo` also accepts `{input}` (URL/owner/repo). Private repos are rejected with `PRIVATE_REPO`.
- **Engine / `analyze-repository` response** is `{analysisId}` plus optional `cached: true` (cache hit) or `in_progress: true` (an identical run started <15 min ago). Rate limit: `ANALYSIS_HOURLY_LIMIT` (default 10/h/user) counts all analysis rows incl. failed.
- **Engine / skills vocabulary**: `developer_skills.assessment_level` uses the frontend enum (`unknown|emerging|developing|proficient|strong`). Detected technologies are `unknown`; observed practices are capped by confidence. The evidence kind is encoded as the `evidence_summary` prefix (`Detected technology:` / `Observed practice:`); categories are `programming|software_engineering|testing|development_practices`. Skills whose summary starts with `Self-reported`/`Demonstrated` are never overwritten.
- **Engine / `LLM_UNAVAILABLE`** is never returned to clients: LLM failure => analysis completes with `ai_available=false`.
- **Engine / repo-level findings** (README, tests, git, lockfile, TODO density...) have `file_path = NULL`.
- **Engine / activity event**: one `analysis_completed` event per analysis (metadata: analysis_id, repository, overall_score, findings, quests_created); `repository_analyzed` is not emitted.
- **Engine / zod** is pinned to `npm:zod@3` in `supabase/functions/deno.json` (also duplicated into each function folder so the Supabase CLI resolves imports per function).
- **Engine / quest de-duplication**: a quest whose title already exists for the same user+repo (any status) is not generated again, so repeated analyses cannot be used to farm XP.
