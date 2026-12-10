# DevQuest Database

Postgres (Supabase), schema `public`. Source of truth: `supabase/migrations/`.

## Migrations

| File | Contents |
|------|----------|
| `20260101000001_extensions_and_helpers.sql` | pgcrypto, `set_updated_at()`, `is_valid_github_evidence_url()` |
| `20260101000002_core_tables.sql` | profiles (+ `handle_new_user` trigger), github_accounts, repositories, analyses, analysis_dimensions, findings |
| `20260101000003_gamification_tables.sql` | levels, xp_rewards, achievements, learning_paths(+modules), quests, quest_submissions, xp_transactions (+ total_xp trigger), user_achievements, developer_skills, skill_snapshots, activity_events |
| `20260101000004_rls_and_grants.sql` | RLS on every table, revoke-all + column-level grants |
| `20260101000005_rpc_functions.sql` | RPCs and execute grants |
| `20260101000006_seed_config_data.sql` | levels, XP rewards, achievement definitions |

## ER summary

```
auth.users 1-1 profiles            (profiles.id = auth.users.id, cascade)
auth.users 1-1 github_accounts     (unique user_id; encrypted_token_reference = Vault secret id)
auth.users 1-n repositories        unique (user_id, github_repository_id)
repositories 1-n analyses          (user_id denormalized for RLS/filters)
analyses 1-n analysis_dimensions   unique (analysis_id, category)
analyses 1-n findings              fingerprint indexed for diffing
analyses 1-n skill_snapshots
repositories 1-n quests            quests.analysis_id, quests.finding_id (set null on delete)
quests 1-n quest_submissions
quests 1-n xp_transactions         quest_id set null; idempotency_key UNIQUE
auth.users 1-n user_achievements   unique (user_id, achievement_id) -> achievements
auth.users 1-n developer_skills    unique (user_id, skill_name)
auth.users 1-n learning_paths 1-n learning_path_modules  (modules.quest_id -> quests, quests.learning_path_module_id -> modules)
auth.users 1-n activity_events
levels, xp_rewards, achievements   server-side config (no user ownership)
```

`profiles.total_xp` is maintained only by the `xp_transactions` AFTER INSERT trigger (security definer).
`quests.xp_reward` is always overwritten from `xp_rewards` by a BEFORE INSERT/UPDATE trigger.

Other notable constraints: quests require `completed_at` and `completion_type` exactly when status is `completed`/`verified`; `quest_submissions.evidence_url` must be a github.com commit/PR URL (or null).

## Privilege model

Supabase grants ALL on `public` tables to `anon`/`authenticated` by default. Migration 04 revokes everything, then grants back narrowly (column-level where partial). `anon` has no table privileges. `service_role` bypasses RLS and has full access (Edge Functions).

Client gotchas:
- `github_accounts`: `encrypted_token_reference` is not selectable by clients, so `select('*')` fails. List columns: `id, user_id, github_user_id, github_username, avatar_url, created_at`.
- `profiles` UPDATE is limited to `username, avatar_url, github_username, experience_level, learning_interests, languages, preferred_areas`. Use `complete_onboarding` to set `onboarding_completed`.

## RLS matrix

"own" = `user_id = auth.uid()` (or parent owned by caller). "-" = not granted/denied. All policies are `TO authenticated`.

| Table | select | insert | update | delete |
|-------|--------|--------|--------|--------|
| profiles | own | - (trigger) | own, columns: username, avatar_url, github_username, experience_level, learning_interests, languages, preferred_areas | - |
| github_accounts | own, all columns except encrypted_token_reference | - (service role) | - | own |
| repositories | own | own | own, descriptive columns (not user_id/github_repository_id) | own |
| analyses | own | - (service role) | - | - |
| analysis_dimensions | via analysis | - | - | - |
| findings | via analysis | - | - | - |
| quests | own | - (service role) | - (RPC only) | - |
| quest_submissions | own | - (RPC only) | - | - |
| xp_transactions | own | - | - | - |
| achievements | all authenticated | - | - | - |
| user_achievements | own | - | - | - |
| developer_skills | own | - | - | - |
| skill_snapshots | own | - | - | - |
| learning_paths | own | - (service role) | own, columns: title, description, status | - |
| learning_path_modules | via path | - (service role) | via path, column: status | - |
| activity_events | own | - | - | - |
| levels | all authenticated | - | - | - |
| xp_rewards | all authenticated | - | - | - |

## RPC signatures

Errors are raised with a code prefix in the message: `UNAUTHORIZED:` (28000), `INVALID_INPUT:` (22023), `NOT_FOUND:` (P0002), `CONFLICT:` (55000), `INTERNAL:` (XX000). All are SECURITY DEFINER with `search_path = public`.

| Function | Callable by | Returns |
|----------|-------------|---------|
| `start_quest(p_quest_id uuid)` | authenticated | `quests` row. `available` -> `in_progress` (idempotent if already in progress; `CONFLICT` if completed/verified) |
| `submit_quest_completion(p_quest_id uuid, p_evidence_url text, p_explanation text)` | authenticated | jsonb below |
| `get_user_progress()` | authenticated | jsonb below |
| `complete_onboarding(p_username, p_github_username, p_languages text[], p_experience_level, p_learning_interests text[], p_preferred_areas text[])` | authenticated | `profiles` row. All args optional (NULL keeps current value); sets `onboarding_completed = true` |
| `evaluate_achievements(p_user uuid)` | service_role only | jsonb array of newly unlocked achievements |
| `record_activity(p_user uuid, p_type text, p_metadata jsonb default '{}')` | service_role only | uuid of the event |
| `level_for_xp(p_xp int)` | service_role only | int |

`submit_quest_completion` validation: `evidence_url` null or `https://github.com/<owner>/<repo>/pull/<n>` / `/commit/<7-40 hex>` (optional sub-path/query/fragment, max 500 chars); explanation 10-2000 chars after trim. Quest must belong to caller and be `available` or `in_progress`. Always records `self_reported`; XP key `quest:<quest_id>` (ON CONFLICT DO NOTHING). Re-submitting a completed quest returns `xp_awarded: 0, already_completed: true`.

```jsonc
// submit_quest_completion
{
  "xp_awarded": 200,            // quest XP only (0 if already completed)
  "total_xp": 350,              // includes achievement bonuses
  "level": 2, "level_title": "Junior Developer", "leveled_up": true,
  "already_completed": false,
  "quest_id": "uuid", "completion_type": "self_reported",
  "unlocked_achievements": [
    { "code": "first_quest", "title": "...", "description": "...", "icon": "flag", "xp_reward": 50 }
  ]
}

// get_user_progress  (next_* and xp_to_next_level are null at max level)
{
  "level": 2, "level_title": "Junior Developer", "total_xp": 550,
  "level_min_xp": 300, "next_level": 3, "next_level_title": "Code Explorer",
  "next_level_min_xp": 800, "xp_to_next_level": 250, "progress_pct": 50.0,
  "is_max_level": false, "quests_completed": 2, "achievements_unlocked": 3
}
```

## Achievements (criteria implemented by `evaluate_achievements`)

| code | criteria jsonb | XP |
|------|----------------|----|
| first_analysis | `{"type":"analysis_completed","min_count":1}` | 50 |
| first_quest | `{"type":"quests_completed","min_count":1}` | 50 |
| testing_apprentice | `{"type":"category_quest_completed","category":"testing","min_count":1}` | 100 |
| clean_code_initiate | same, `code_quality` | 100 |
| documentation_hero | same, `documentation` | 100 |
| architecture_explorer | same, `architecture` | 100 |
| consistency_builder | `{"type":"distinct_quest_days","min_days":3}` (distinct UTC days) | 150 |
| repository_improver | `{"type":"findings_reduced"}`: a completed analysis has fewer `static` findings than the previous completed analysis of the same repo, same `analyzer_version`, different `commit_sha` | 200 |

Achievement XP ledger key: `achievement:<user_id>:<code>`.

## Applying

Local: `supabase start` (applies migrations and `seed.sql`), `supabase db reset` to rebuild.
Hosted: `supabase link --project-ref <ref>` then `supabase db push`.
GitHub OAuth is disabled in `config.toml`; enable it by setting `SUPABASE_AUTH_GITHUB_CLIENT_ID` / `SUPABASE_AUTH_GITHUB_SECRET` and `enabled = true`.
Edge Functions must use the service role key to write analyses, dimensions, findings, quests, learning paths, skills and to call `evaluate_achievements` / `record_activity`.
