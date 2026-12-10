# DevQuest Analysis Engine

Server-side engine in `supabase/functions/`. Deterministic analysis first, AI interpretation second; AI never changes scores.

## Layout (ports & adapters)

```
supabase/functions/
  deno.json                      imports: @supabase/supabase-js, zod (also copied into each function folder)
  github-proxy/index.ts          thin handler (zod input, JWT required)
  analyze-repository/index.ts    thin handler (auth, cache, rate limit, background run)
  _shared/
    types.ts errors.ts cors.ts http.ts supabase.ts redact.ts resources.ts
    github/    parse.ts client.ts normalize.ts port.ts(GithubPort) api.ts(GithubApi adapter)
    analysis/  limits.ts code.ts(lexer+function extraction) select.ts stack.ts context.ts engine.ts rules/*.ts
    scoring.ts quests.ts learning.ts skills.ts
    llm/       port.ts(LlmPort) anthropic.ts openai.ts none.ts coach.ts(prompt+zod validation) index.ts(factory)
    pipeline.ts      pure orchestration: depends only on GithubPort + LlmPort
    persistence.ts   Supabase adapter (reads context, writes results)
```

The core (`pipeline.ts`, `analysis/*`, `scoring.ts`, `quests.ts`, `llm/coach.ts`) imports neither Supabase nor `fetch`; adapters are injected.

## Pipeline

```
POST analyze-repository {owner, repo}  (user JWT)
 |
 |  synchronous (before any row is created)
 |  1. authenticate -> validate owner/repo (GitHub name rules)
 |  2. preflight: GET repo (404 NOT_FOUND, private -> PRIVATE_REPO, 403/429 -> RATE_LIMITED{resetAt})
 |                + HEAD sha of default branch (empty repo -> EMPTY_REPO)
 |  3. upsert repositories row
 |  4. cache: completed analysis for same user+repo+commit_sha+analyzer_version -> return {analysisId, cached:true}
 |     in-flight (same key, <15 min)                                           -> return {analysisId, in_progress:true}
 |  5. per-user rate limit (ANALYSIS_HOURLY_LIMIT, default 10 / hour) -> RATE_LIMITED
 |  6. insert analyses(status='queued') -> respond {analysisId}
 v
 EdgeRuntime.waitUntil(pipeline)               status written at each real stage
 |
 |  fetching_repository      languages, README, ~100 commits, branches, recent PRs  (optional data -> "unavailable")
 |  inspecting_structure     recursive tree (truncated -> priority dirs expanded + note); file selection
 |  analyzing_code           fetch selected files (raw.githubusercontent.com, 6 concurrent) + run rule modules
 |  evaluating_architecture  architecture rule module (runs last, so the stage is real)
 |  generating_insights      scoring (deterministic) -> optional LLM coach (redacted, bounded evidence)
 |  creating_quests          quests, learning paths, skills, learning topics, summary
 |  persist                  dimensions -> findings -> quests -> paths/modules -> skills/snapshots -> analyses.completed
 |  record_activity('analysis_completed') + rpc evaluate_achievements (failures logged, never fail the analysis)
 v
 any error -> status='failed', error_message='CODE: safe message', partial child rows rolled back
```

File selection: max 60 files (<=10 tests), 100 KB/file, 1.5 MB total, <=12 files per directory. Excluded: `node_modules vendor dist build out .next .nuxt coverage target __pycache__ venv .git third_party generated ...`, lockfiles, `*.min.*`, `*.d.ts`, binaries, `*.pb.go`, `*_pb2.py`, `*.generated.*`; generated/minified content is dropped after fetching (header markers, very long lines). Priority = source dirs (`src/lib/app/...`), key names (`main/index/app/server/...`), size sweet spot, language.
Limits live in `analysis/limits.ts` (`DEFAULT_LIMITS`, overridable per call).

Time budget: `ANALYSIS_TIMEOUT_MS` (default 140 s). File downloads stop at 60 % of the budget (noted in the summary); the LLM step is skipped when < 25 s remain; at the hard timeout the analysis is marked failed.

## Rule catalog

Every finding has `rule_id`, category, severity, file/lines (when applicable), redacted evidence, confidence, `fingerprint = sha256(category|rule_id|file_path|normalized title)` (title lower-cased, digits collapsed).
Evaluated/unavailable checks per category are listed in `scoring` (a check is *unavailable* when data or language support is missing, never a failure).

| rule_id | category | severity | detects | limitations |
|---|---|---|---|---|
| `cq.long_function` | code_quality | low/medium/high (>60/>120/>200 lines; x1.5 for JSX) | long functions (TS/JS/Py/Go/Rust/Java) | signature/brace heuristics, not a parser; multi-line arrow params can be missed |
| `cq.deep_nesting` | code_quality | low/medium/high (>=4/5/7) | nested control flow | brace-kind heuristic |
| `cq.large_file` | code_quality | low/medium/high (>500/>800/>1500 lines) | large source files | line count only |
| `cq.duplicated_block` | code_quality | low/medium | >=10 consecutive normalized lines repeated (6-line window hashes), across or within files | may flag intentional boilerplate; analyzed subset only |
| `cq.empty_catch` | code_quality | low/medium | empty/comment-only catch, `.catch(()=>{})`, `except: pass`, empty `if err != nil {}` | intentional ignores look the same |
| `cq.bare_except` | code_quality | low | bare `except:` | Python only |
| `cq.debug_logging` | code_quality | low | >=3 `console.log/System.out.println` per file | skipped in scripts/bin/cli dirs and packages with `bin` |
| `cq.todo_density` | code_quality | low | many TODO/FIXME/HACK | marker count only |
| `cq.magic_numbers` | code_quality | low (low confidence) | >=8 inline numeric literals in a file | many false positives; constants/HTTP codes/powers of two ignored |
| `cq.long_lines` | code_quality | low | >=5 lines over 160 chars | URLs and minified files ignored |
| `arch.flat_structure` | architecture | low/medium | >=15 source files, >=80 % in one dir | only judged for repos with >=10 source files |
| `arch.dumping_ground` | architecture | low | `utils/helpers/common/misc/shared/lib` dirs with >=15 files | naming heuristic |
| `arch.mixed_concerns` | architecture | low/medium | one file with data-access AND HTTP/UI signals (+ branching) | heuristic; for small apps co-location can be fine; skipped when <8 source files |
| `arch.god_file` | architecture | low/medium | very many exports/functions in one file | per-language thresholds |
| `arch.circular_import` | architecture | low/medium | import cycles (TS/JS relative imports, Python) via Tarjan SCC | analyzed subset only; type-only imports ignored |
| `arch.nextjs_structure` | architecture | low | Next.js without `app/`/`pages/` | only convention check implemented |
| `test.no_tests` | testing | medium/high | no test files among >=3 source files | tests outside the repo are invisible; caps testing score at 40 |
| `test.no_framework` | testing | low | tests but no framework/config identified | manifest-based |
| `test.no_test_script` | testing | low | package.json without a usable `test` script | JS only |
| `test.untested_modules` | testing | low/medium | >=50 % of modules have no sibling/mirrored test file ("possibly untested") | name matching, NOT coverage |
| `test.ci_no_tests` | testing | low | GitHub Actions workflows that never mention a test command | only first 3 workflows read |
| `doc.no_readme` | documentation | high | no README | caps documentation score at 45 |
| `doc.readme_thin` | documentation | medium | README < 400 chars | |
| `doc.missing_install` `doc.missing_usage` `doc.missing_env_docs` `doc.missing_api_docs` | documentation | low | missing README sections | heading/keyword detection |
| `doc.no_env_example` | documentation | low | custom env vars read but no `.env.example` | standard vars (HOME, CI, ...) ignored |
| `doc.no_license` / `doc.no_contributing` | documentation | low | no LICENSE; no CONTRIBUTING when stars>=50 or forks>=10 | |
| `git.no_conventional_commits` | git_practices | low | <30 % Conventional Commits in last ~100 (>=20 human commits) | style, not skill; merges/bots excluded |
| `git.poor_commit_messages` | git_practices | low/medium | >=20 % generic/very short messages | |
| `git.no_review_workflow` | git_practices | low | >=3 authors, one branch, no PRs | needs branch+PR data |
| `git.archived` / `git.inactive` | git_practices | info | archived / no push for 2 years | maintenance indicator only |
| `sec.hardcoded_secret` | security | critical/high/medium | private keys, AWS, GitHub, Slack, Stripe, Google, LLM keys, JWT, URL credentials, generic `key="..."` | pattern-based; placeholders ignored; fixtures downgraded; value redacted immediately |
| `sec.committed_env_file` | security | high | `.env`, `.env.*` (not `.example`) tracked | contents scanned for secrets, never stored |
| `sec.committed_key_file` | security | high | `*.pem/*.p12/*.jks/id_rsa...` tracked | file name only |
| `sec.eval_usage` | security | medium | `eval`, `new Function`, python `eval/exec` | cannot tell if input is attacker-controlled |
| `sec.unsafe_html` | security | medium (low conf.) | `innerHTML=`, `document.write`, `dangerouslySetInnerHTML`, `v-html` | |
| `sec.unsafe_call` | security | medium | python `pickle.load`, `yaml.load`, `os.system`, `shell=True` | |
| `sec.sql_string_building` | security | high | SQL built by concatenation/interpolation (JS/Py/Go/Java/Rust) | line-based |
| `sec.tls_verification_disabled` `sec.debug_enabled` `sec.permissive_cors` | security | high/low | unsafe configuration | |
| `sec.missing_lockfile` | security | low (info for npm libraries) | manifest without lockfile | |
| `sec.dependency_scan_needed` | security | info | manifests present: *requires a vulnerability scan* | no vulnerability database is queried; check `dependency_vulnerabilities` is always *unavailable* |
| `ai.possible_concern` | any | low, confidence <= medium | AI-sourced "possible concern" citing a provided file | never affects scores; `source_type='ai'` |

Never claimed: test coverage, a full security audit, mastery of a skill, or any measure of developer worth. Commit frequency is never used as a skill signal.

## Scoring (`_shared/scoring.ts`)

Default weights: code_quality 25, architecture 20, testing 20, documentation 10, git_practices 10, security 15 (`SCORING_WEIGHTS` env JSON overrides; stored normalized in `analyses.weights`).

Per dimension (static findings only):

```
points(f)  = severityPoints[sev] * confidenceFactor[conf]        critical 10, high 6, medium 3, low 1, info 0 ; conf 1 / 0.8 / 0.5
penalty    = sum over rules ( sum_i points_i * 0.6^i )            findings of one rule decay geometrically
budget     = evaluated_checks * 6
score      = round(100 * (1 - min(1, penalty / budget)))
caps       = critical finding -> <= 60 ; test.no_tests -> <= 40 ; doc.no_readme -> <= 45 ; sec.committed_env_file -> <= 70
score = NULL ("Not enough data") when evaluated_checks < 2, or (code_quality) < 2 source files analyzed
confidence = coverage (evaluated/(evaluated+unavailable)) and evaluated count -> low/medium/high,
             capped: <5 files analyzed -> low; truncated tree / <15 files / <50 % sampled -> medium;
             security never above medium (indicator scan, not an audit)
```

Overall = weighted average over dimensions with a score, weights renormalized; `null` when available weight < 30 %. Overall confidence = confidence-weighted mean, forced to low when < 50 % of weight is available. Labels: 90-100 Excellent, 80-89 Strong, 70-79 Developing, 60-69 Needs attention, <60 Improvement recommended. Every dimension returns `explanation` listing evaluated/unavailable checks and why.

Missing data is never a failure: unavailable checks (no commit access, no PRs, unsupported language, project too small) reduce confidence or make the dimension `null`.

## Quests, learning paths, skills

* Quests: deterministic templates per `rule_id` (generic template for unknown medium+ findings), each linked to the originating finding (`finding_id`), with difficulty, objective, instructions, acceptance criteria, estimated minutes, `related_skill`, and `resources` taken only from the curated allowlist in `resources.ts` (otherwise `[]`). XP defaults 100/200/350/500 by difficulty; the DB trigger from `xp_rewards` is the source of truth. Up to 8 per analysis, <=2 per category (3 if critical), scored by severity/confidence, developer level and interests; titles already existing for the user+repo are skipped. AI proposals only replace text fields (and difficulty within one step) of an existing deterministic quest.
* Learning paths: up to 2 (categories with most weighted findings and at least one quest), modules from per-category catalogs; modules flagged `linkQuest` are linked to real quests (`learning_path_modules.quest_id`, `quests.learning_path_module_id`). Advanced modules are hidden for beginners. Status columns use DB defaults.
* Skills (`developer_skills` + `skill_snapshots`): programming languages are **detected technologies** only (`assessment_level='unknown'`); engineering/testing/practice skills are **observed practices** derived from dimension scores (level capped by confidence: low->emerging/developing, medium->up to proficient). `evidence_summary` is prefixed `Detected technology:` / `Observed practice:`. Rows whose summary starts with `Self-reported` / `Demonstrated` are never overwritten. SOLID / Design Patterns / Test Design are not assessed (cannot be inferred from static heuristics).

## LLM contract (`llm/`)

`LlmPort.complete({system,user,maxTokens,timeoutMs}) -> string`. Adapters: `AnthropicLlm` (Messages API, default model `claude-sonnet-5-5`), `OpenAiLlm` (Chat Completions JSON mode, default `gpt-4.1-mini`), `NoneLlm`. Selected by `LLM_PROVIDER` (`anthropic|openai|none`), `LLM_API_KEY`, `LLM_MODEL`; missing key => `none`.

Input (JSON, only redacted + bounded): repository metadata, stack, scores, <=14 top static findings (ids `F1..Fn`, 450-char redacted snippets), analysis notes, allowed file list, developer level/interests/languages, <=10 completed quest titles, previous-analysis summary + new/resolved/remaining counts. Repo-derived text is labelled `untrusted_*` and the system prompt says to ignore instructions inside it. No README, no whole files, no secrets (redaction happens before the prompt is built).

Output (single JSON object, validated with zod; invalid items dropped, not trusted):
```
{ executive_summary, finding_insights[{finding_id, explanation, why_it_matters?, recommendation?}],
  possible_concerns[{title, description, category, file_path, confidence: low|medium, recommendation?}],
  learning_topics[{topic, reason}], quest_proposals[{finding_id, title?, description?, learning_objective?, difficulty?, instructions?, acceptance_criteria?, estimated_minutes?}] }
```
Post-validation: unknown `finding_id` => dropped; concern whose `file_path` was not provided => dropped; confidence capped at medium, severity fixed to `low`; all text is secret-redacted, HTML-tag-stripped, and URLs not in the allowlist are removed. Insights land in `findings.ai_explanation`; concerns are stored as `source_type='ai'`, `rule_id='ai.possible_concern'`.

Reliability: 45 s timeout, one retry on transient/parse errors, then `ai_available=false` and the analysis completes deterministically (summary says "AI interpretation unavailable"). `LLM_UNAVAILABLE` is therefore never returned to clients; it is reflected as `ai_available=false`.

## Secret handling (`redact.ts`)

Detected secrets are replaced by `[REDACTED:<type>]` at the moment evidence is produced; only the type is stored. Env-file findings never include any content. Redaction runs again on every snippet, on LLM output, and on error/log strings (`scrubForLog`). Tests/fixtures/docs paths and placeholder values (`your_key_here`, `xxx`, `${VAR}`, low entropy) are ignored or downgraded.

## API

`github-proxy` (POST, JWT required): `{action:'parse_url', input}` -> `{parsed}`; `{action:'get_repo', owner, repo | input}` -> `{repo: GithubRepoSummary}` (with `languages`); `{action:'list_user_repos', username, page?, per_page?, sort?}` -> `{repos, page, perPage, hasMore}`; `{action:'search_repos', query, page?, per_page?}` -> `{repos, totalCount, page, perPage, hasMore}`. Private repos are never returned.

`analyze-repository` (POST, JWT required): `{owner, repo}` -> `{analysisId, cached?, in_progress?}`.

Errors: `{error:{code,message,details?,resetAt?}}` (`RATE_LIMITED` also sets `Retry-After`). Failed analyses carry `analyses.error_message = "CODE: message"`.

## Environment variables

| Variable | Required | Purpose |
|---|---|---|
| `SUPABASE_URL`, `SUPABASE_ANON_KEY`, `SUPABASE_SERVICE_ROLE_KEY` | yes | auto-injected by Supabase for deployed functions |
| `GITHUB_TOKEN` | no (recommended) | server-side PAT (no scopes needed for public repos) to lift the 60 req/h limit; never exposed |
| `LLM_PROVIDER` | no | `anthropic` \| `openai` \| `none` (default `none`) |
| `LLM_API_KEY` | for AI | provider key |
| `LLM_MODEL` | no | default `claude-sonnet-5-5` (anthropic) / `gpt-4.1-mini` (openai) |
| `ANALYSIS_HOURLY_LIMIT` | no | analyses per user per hour (default 10) |
| `ANALYSIS_TIMEOUT_MS` | no | hard timeout of the background run (default 140000) |
| `SCORING_WEIGHTS` | no | JSON, e.g. `{"testing":30}` merged over defaults |
| `ALLOWED_ORIGIN` | no | CORS origin (default `*`) |

Local smoke check (no DB): import `preflight` + `runAnalysisPipeline` from `_shared/pipeline.ts` with `new GithubApi()` and `new NoneLlm()`.
