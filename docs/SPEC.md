# DEVQUEST — MASTER BUILD PROMPT
## AI-Powered Developer Growth Platform

Act as a senior full-stack engineer, software architect, product designer, AI engineer, and technical lead. Your mission is to design, implement, test, and deliver a complete, polished, functional web application called **DevQuest**.

Do not build a generic dashboard template. Build a distinctive, production-minded developer platform that combines GitHub repository analysis, AI-powered engineering feedback, personalized learning paths, and gamification.

You have autonomy to make reasonable technical and product decisions. Do not stop after planning or generating mockups. Inspect the existing project, create an implementation plan, and execute it until the application works.

---

# 1. PRODUCT VISION

**Product name:** DevQuest

**Tagline:** Don't just write code. Understand it. Improve it. Level up.

**Product category:** AI-powered developer growth platform.

**Core concept:**

DevQuest connects to a developer's GitHub account or allows them to analyze a public GitHub repository.

It analyzes real repository information and source code to identify potential weaknesses in the developer's engineering practices.

It then transforms these findings into:
- A personalized engineering quality report.
- Evidence-based technical recommendations.
- A developer skills assessment.
- Personalized learning paths.
- Actionable coding challenges called Quests.
- An XP, levels, achievements, and progression system.
- Progress tracking across subsequent repository analyses.

DevQuest should feel like a combination of:
- A modern developer analytics platform.
- An AI-powered code reviewer.
- A personalized technical mentor.
- A gamified learning experience.

**Core differentiator:**

DevQuest does not reward developers simply for writing more code or making more commits.

It rewards developers for improving the quality, maintainability, architecture, testing, documentation, and engineering practices of their projects.

The product must help users answer three questions:

1. What am I doing well as a developer?
2. What technical weaknesses should I improve?
3. What concrete actions can I take to become better?

---

# 2. PRODUCT PRINCIPLES

Follow these principles throughout development:

1. Real data over fake metrics.
2. Evidence-based analysis over unsupported AI opinions.
3. Actionable recommendations over generic advice.
4. Developer growth over meaningless gamification.
5. Transparent scoring over arbitrary ratings.
6. Privacy and security by default.
7. Excellent UX and clear information hierarchy.
8. Functional features over decorative components.

Never invent repository metrics, code findings, test coverage, or analysis results.

When information cannot be determined, explicitly show it as unavailable or not evaluated.

AI-generated findings must be distinguishable from deterministic static-analysis results.

---

# 3. TECHNOLOGY STACK

Use the following stack unless the existing project already has an equivalent, working implementation.

## Frontend
- React
- TypeScript
- Vite
- Tailwind CSS
- shadcn/ui
- Lucide React
- React Router
- TanStack Query
- Zustand for lightweight global UI state
- React Hook Form
- Zod

## Backend and infrastructure
- Supabase
- Supabase PostgreSQL
- Supabase Auth
- Supabase Edge Functions when appropriate
- Supabase Storage only when necessary
- PostgreSQL Row Level Security

## External integrations
- GitHub REST API
- GitHub OAuth when configured
- An LLM provider through a secure server-side integration

## Deployment
- Vercel for frontend hosting.
- Supabase for backend services.

Avoid introducing unnecessary infrastructure, frameworks, or dependencies.

Do not create a separate backend server unless there is a concrete technical reason.

---

# 4. DESIGN SYSTEM AND VISUAL IDENTITY

Create a distinctive visual identity.

DevQuest should look like a premium developer tool, not a generic SaaS template.

## Visual direction

Use a sophisticated dark interface inspired by modern developer tools, terminal environments, and premium analytics products.

Primary aesthetic:
- Dark graphite backgrounds.
- Deep navy surfaces.
- Subtle borders.
- White and muted gray typography.
- Electric violet as the main accent.
- Cyan for technical information.
- Green for improvements and achievements.
- Amber for warnings.
- Red for critical findings.

Suggested colors:
- Background: #090B10
- Surface: #11141C
- Elevated surface: #181D28
- Border: #262D3A
- Primary accent: #8B5CF6
- Secondary accent: #22D3EE
- Success: #22C55E
- Warning: #F59E0B
- Danger: #EF4444
- Main text: #F3F4F6
- Muted text: #9CA3AF

Use these as design references, not rigid limitations.

## Design requirements

- Premium dark mode by default.
- Responsive desktop and mobile layouts.
- Consistent spacing and typography.
- Subtle gradients.
- Soft shadows and carefully controlled glow effects.
- Smooth hover states and transitions.
- Meaningful skeleton loaders.
- Empty states with useful explanations.
- Toast notifications.
- Accessible contrast.
- Consistent iconography.
- Clear visual hierarchy.

Avoid:
- Excessive gradients.
- Excessive glassmorphism.
- Giant empty cards.
- Unnecessary decorative elements.
- Overly rounded components everywhere.
- Generic AI-generated dashboard aesthetics.
- Fake graphs and meaningless metrics.

Use reusable components and design tokens.

---

# 5. APPLICATION STRUCTURE

Build the following main sections:

1. Landing page.
2. Authentication.
3. Developer onboarding.
4. Main dashboard.
5. GitHub repository explorer.
6. Repository analysis.
7. Developer profile and skills.
8. Quests and learning paths.
9. Achievements and progression.
10. Analysis history.
11. Settings.

Suggested routes:

/
/login
/register
/onboarding
/dashboard
/repositories
/repositories/:owner/:repo
/analysis/:analysisId
/skills
/quests
/quests/:questId
/achievements
/history
/settings

Protect authenticated routes.

Users must be able to navigate between all sections without encountering dead links or placeholder pages.

---

# 6. LANDING PAGE

Create a polished marketing page that explains the product immediately.

## Hero section

Headline:

"Your GitHub tells a story. Discover how to become a better developer."

Supporting text:

"Connect your repositories, uncover engineering weaknesses, and transform your code into a personalized journey of technical growth."

Primary CTA:
"Analyze my GitHub"

Secondary CTA:
"Explore how it works"

Include a visually impressive product preview showing a realistic DevQuest analysis dashboard.

## Additional sections

### How it works

1. Connect your GitHub.
2. Analyze your repositories.
3. Discover your engineering weaknesses.
4. Complete personalized quests.
5. Track your improvement.

### What DevQuest analyzes

- Code quality.
- Software architecture.
- Testing practices.
- Documentation.
- Security indicators.
- Git workflow.

### Developer progression

Explain how technical findings become actionable challenges.

### Product differentiation

Explain why DevQuest focuses on actual improvement instead of vanity metrics.

### CTA

"Your next level starts with understanding your code."

Add a polished footer with navigation and product information.

---

# 7. AUTHENTICATION AND ONBOARDING

Implement real authentication through Supabase Auth.

Support:
- Email and password.
- GitHub OAuth when correctly configured.
- Sign out.
- Password recovery.
- Persistent sessions.

Never fake successful authentication.

If credentials are unavailable, provide a clear configuration guide and a development-only demo mode with visibly labeled sample data.

## Onboarding

After registration, introduce the user to DevQuest.

Collect:
- Developer username.
- GitHub username.
- Main programming languages.
- Experience level.
- Main learning interests.
- Preferred development areas.

Suggested experience levels:
- Beginner.
- Junior.
- Intermediate.
- Advanced.

Do not treat experience level as a verified technical assessment.

Allow users to skip optional questions.

---

# 8. GITHUB INTEGRATION

This is one of the most important features.

Users should be able to:

1. Enter a GitHub username or repository URL.
2. Search for public repositories.
3. Browse repositories.
4. View repository metadata.
5. Select a repository.
6. Start an analysis.

For authenticated GitHub integration, support OAuth with minimal permissions.

For public repositories, allow analysis without requiring OAuth.

## Repository information

Retrieve when available:
- Repository name.
- Owner.
- Description.
- Primary language.
- Languages distribution.
- Stars.
- Forks.
- Default branch.
- Last update.
- Topics.
- Public repository status.
- README.
- File tree.
- Relevant source files.

Use pagination when required.

Handle:
- GitHub API rate limits.
- Missing repositories.
- Invalid URLs.
- Private repository permissions.
- Deleted repositories.
- Network errors.
- Large repositories.

Never request write permissions for the initial MVP.

Never expose GitHub tokens in frontend code, URLs, logs, or database records accessible to unauthorized users.

Use environment variables and server-side integrations.

---

# 9. REPOSITORY ANALYSIS ENGINE

Implement a real repository analysis pipeline.

Do not simply send the repository name to an LLM and ask it to invent a report.

The system must retrieve actual repository information and inspect relevant source files.

## Analysis dimensions

### A. Code Quality

Evaluate:
- Excessively long functions.
- Large files.
- Deep nesting.
- Potential duplication.
- Naming clarity.
- Error handling patterns.
- Unnecessary complexity.
- Maintainability indicators.

### B. Architecture

Evaluate:
- Folder organization.
- Separation of concerns.
- Layer responsibilities.
- Coupling indicators.
- Repeated business logic.
- Dependency organization.
- Framework-specific conventions when identifiable.

Do not assume that every project needs Clean Architecture, Hexagonal Architecture, or microservices.

Recommendations must respect the project's size and technology.

### C. Testing

Evaluate:
- Presence of test directories.
- Test configuration.
- Testing frameworks.
- Existing test files.
- Approximate test organization.
- Potentially untested modules based on available evidence.

Do not claim actual test coverage unless tests are executed through a supported coverage tool.

### D. Documentation

Evaluate:
- README existence.
- Project description.
- Installation instructions.
- Environment configuration documentation.
- Usage examples.
- API documentation indicators.
- Contribution guidelines when relevant.

### E. Git Practices

Evaluate:
- Commit history when accessible.
- Commit message conventions.
- Branch organization when accessible.
- Pull request practices when accessible.
- Repository maintenance indicators.

Never interpret commit frequency as a direct measure of developer skill.

### F. Security Indicators

Look for:
- Hardcoded secrets in accessible source files.
- Potentially unsafe configuration.
- Exposed environment files.
- Insecure coding patterns.
- Dependency metadata that may require further vulnerability checks.

Do not claim comprehensive security auditing.

Never store discovered secrets in analysis results, logs, or AI prompts. Redact them immediately.

---

# 10. ANALYSIS PIPELINE

Build an architecture that separates deterministic analysis from AI interpretation.

Recommended pipeline:

STEP 1: Repository metadata retrieval.

STEP 2: File tree retrieval.

STEP 3: Relevant file selection.

STEP 4: Static analysis.

STEP 5: Evidence extraction.

STEP 6: AI-assisted interpretation.

STEP 7: Scoring.

STEP 8: Personalized recommendations.

STEP 9: Quest generation.

STEP 10: Persistence in Supabase.

## Important implementation rules

- Implement language-aware analysis where feasible.
- Use configurable file limits.
- Exclude generated files, binaries, dependencies, build artifacts, and vendored directories.
- Prioritize relevant source files.
- Use deterministic rules for measurable findings.
- Use an LLM for contextual explanation and recommendations.
- Include source file paths and line ranges when available.
- Distinguish confirmed findings from possible concerns.
- Avoid sending entire large repositories to an LLM.
- Respect context and token limits.
- Cache completed analysis where appropriate.
- Record the analyzed commit SHA.
- Handle analysis failures gracefully.

Analysis should be asynchronous when necessary.

Show progress states such as:
- Fetching repository.
- Inspecting structure.
- Analyzing code.
- Evaluating architecture.
- Generating insights.
- Creating personalized quests.

Never display fake progress percentages as if they represented actual backend work.

---

# 11. SCORING SYSTEM

Create a transparent and explainable engineering quality score.

Initial dimensions:

- Code Quality: 25%.
- Architecture: 20%.
- Testing: 20%.
- Documentation: 10%.
- Git Practices: 10%.
- Security Indicators: 15%.

The weights must be configurable.

Each dimension should return:
- Score.
- Confidence.
- Number of evaluated checks.
- Number of findings.
- Number of unavailable checks.
- Explanation.

A score of zero must not mean that the repository is necessarily terrible. Missing evidence should be treated as unknown, not automatically as failure.

When insufficient evidence exists, show "Not enough data" rather than manufacturing a score.

The overall score should account for missing dimensions transparently.

Suggested score labels:
- 90–100: Excellent.
- 80–89: Strong.
- 70–79: Developing.
- 60–69: Needs attention.
- Below 60: Improvement recommended.

These labels are product heuristics, not industry certifications or objective developer rankings.

The score evaluates the analyzed repository, not the personal worth or overall competence of its author.

---

# 12. AI DEVELOPER COACH

Build an AI-powered developer mentor.

The AI must receive:
- Repository metadata.
- Static analysis findings.
- Code evidence.
- Technology stack.
- Developer interests.
- Developer experience level.
- Previous completed quests.
- Previous analysis results when available.

Its job is to generate meaningful technical recommendations.

## Required capabilities

1. Explain findings in understandable language.
2. Explain why each issue matters.
3. Provide possible solutions.
4. Suggest relevant technical concepts to study.
5. Recommend practical exercises.
6. Generate personalized quests.
7. Explain the trade-offs of architectural recommendations.
8. Adapt recommendations to the developer's level.

## Example

Finding:

"Several functions contain both database operations and business rules."

AI explanation:

"This can make the code harder to test and maintain. Consider separating the business rules from the infrastructure layer. Start by extracting one use case and introducing a repository interface."

Possible learning topics:
- Separation of concerns.
- Dependency inversion.
- Repository pattern.
- Unit testing.

## AI safety and reliability

The AI must:
- Never fabricate source files or code.
- Reference evidence provided by the analysis engine.
- Clearly state uncertainty.
- Avoid prescribing complex architecture without justification.
- Avoid automatically modifying repositories.
- Avoid treating style preferences as universal engineering rules.

---

# 13. QUEST SYSTEM

Quests are the central gamification mechanic.

Every quest should originate from:
- An actual repository finding.
- A learning objective.
- A technical skill gap.
- A previously identified improvement opportunity.

Each quest should contain:

- Title.
- Description.
- Difficulty.
- Category.
- Related skill.
- Related repository.
- Original finding.
- Learning objective.
- Step-by-step instructions.
- Acceptance criteria.
- Suggested resources.
- Estimated duration.
- XP reward.
- Status.
- Completion evidence.

## Difficulty

- Beginner.
- Intermediate.
- Advanced.
- Expert.

## Status

- Available.
- In progress.
- Completed.
- Verified.

## Examples

Quest 1: Testing Apprentice.

Objective:
Create unit tests for a module that currently lacks tests.

Quest 2: Architecture Refactor.

Objective:
Separate business logic from infrastructure responsibilities.

Quest 3: Documentation Master.

Objective:
Improve the README with setup instructions, environment variables, and usage examples.

Quest 4: Error Handling Specialist.

Objective:
Improve error handling in a selected module.

## Quest completion

Allow users to:
- Start a quest.
- View instructions.
- Mark it as completed.
- Submit a GitHub commit or PR URL as evidence.
- Add an explanation of the changes.

For the initial version, user-submitted completion must be labeled "Self-reported" unless an actual verification mechanism confirms the changes.

Do not award verified status simply because the user clicks a button.

---

# 14. GAMIFICATION AND PROGRESSION

Implement an XP and level system.

Suggested initial rewards:
- Complete a beginner quest: 100 XP.
- Complete an intermediate quest: 200 XP.
- Complete an advanced quest: 350 XP.
- Complete an expert quest: 500 XP.

Use configurable rewards.

## Levels

Create a progression system with increasingly higher XP requirements.

Example:
- Level 1: Apprentice.
- Level 2: Junior Developer.
- Level 3: Code Explorer.
- Level 4: Software Craftsman.
- Level 5: Senior Mindset.
- Level 6: Engineering Master.

These are playful game titles, not professional experience certifications.

## Achievements

Examples:
- First Analysis.
- First Quest.
- Testing Apprentice.
- Clean Code Initiate.
- Documentation Hero.
- Architecture Explorer.
- Consistency Builder.
- Repository Improver.

Achievements should be unlocked through actual events.

Implement server-side validation for XP awards and achievement unlocking.

Prevent duplicate rewards and manipulation through repeated requests.

Maintain an XP transaction history.

---

# 15. MAIN DASHBOARD

Create an attractive personalized dashboard.

## Header

Display:
- Welcome message.
- GitHub username.
- Avatar.
- Notification indicator.
- Profile menu.

## Main overview

Display:
- Overall developer progression.
- Current level.
- Total XP.
- Next level progress.
- Analyzed repositories.
- Completed quests.
- Current streak, if based on actual recorded activity.

## Engineering overview

Show:
- Latest repository score.
- Score by dimension.
- Most important findings.
- Areas needing attention.
- Latest analysis date.

## Active quests

Display:
- Quest title.
- Difficulty.
- XP reward.
- Completion status.
- Quick action.

## Recent activity

Display actual events:
- Repository analyzed.
- Quest started.
- Quest completed.
- Achievement unlocked.
- New analysis generated.

Provide meaningful empty states for new users.

Never populate a real user's dashboard with fabricated metrics.

---

# 16. REPOSITORY EXPLORER

Create a repository browsing page.

Each repository card should display:
- Name.
- Description.
- Primary language.
- Stars.
- Last updated.
- Latest analysis status.
- Latest score if available.

Include:
- Search.
- Filtering.
- Sorting.
- Empty states.
- Loading states.

Clicking a repository should open its detail page.

---

# 17. REPOSITORY DETAIL PAGE

This page should explain a repository's health and history.

Include:
- Repository metadata.
- Technology stack.
- Latest analysis.
- Score by dimension.
- Findings.
- Suggested quests.
- Analysis history.
- Changes between analyses.

The user must be able to initiate a new analysis.

---

# 18. ANALYSIS REPORT

Create a detailed, visually impressive report.

## Report header

Display:
- Repository name.
- Owner.
- Commit SHA.
- Analysis timestamp.
- Overall score, when sufficient evidence exists.
- Confidence indicator.

## Main sections

1. Executive summary.
2. Engineering quality overview.
3. Category breakdown.
4. Critical findings.
5. Detailed code evidence.
6. AI recommendations.
7. Suggested learning topics.
8. Personalized quests.

Each finding should display:
- Severity.
- Category.
- Title.
- Explanation.
- File path.
- Line range when available.
- Evidence.
- Suggested improvement.
- Confidence.

Use severity levels:
- Critical.
- High.
- Medium.
- Low.
- Informational.

Do not use severity to exaggerate ordinary style preferences.

---

# 19. SKILLS AND DEVELOPER PROFILE

Create a dedicated developer skills page.

Organize skills into categories:

### Programming
- TypeScript.
- JavaScript.
- Python.
- Rust.
- Java.
- Other detected languages.

### Software Engineering
- Clean Code.
- SOLID.
- Software Architecture.
- Design Patterns.
- Error Handling.
- Maintainability.

### Testing
- Unit Testing.
- Integration Testing.
- Test Design.
- Mocking.

### Development Practices
- Git.
- Documentation.
- Code Review.
- CI/CD.
- Security Awareness.

Each skill should display:
- Current assessment.
- Evidence.
- Related findings.
- Related quests.
- Learning recommendations.
- Progress over time.

Do not infer mastery simply from a programming language appearing in a repository.

Distinguish:
- Detected technologies.
- Observed engineering practices.
- Demonstrated skills.
- Self-reported skills.

Use clear labels for each.

---

# 20. LEARNING PATHS

Generate personalized learning paths based on analysis findings.

Example:

Learning path: Better Software Architecture.

Module 1: Separation of Concerns.

Module 2: Dependency Inversion.

Module 3: Repository Pattern.

Module 4: Testing Business Logic.

Module 5: Refactoring a Real Repository.

Each module should include:
- Learning objective.
- Explanation.
- Practical activity.
- Related quest.
- Completion status.

Provide useful educational resources where available.

Do not generate fake resource URLs.

---

# 21. HISTORY AND PROGRESS

Create an analysis history section.

Allow users to compare analyses of the same repository.

Display:
- Previous score.
- Current score.
- Dimension changes.
- New findings.
- Resolved findings.
- Remaining findings.
- Completed quests between analyses.

Only compare results from compatible analysis versions and comparable commits.

Explain when results are not directly comparable.

A developer should be able to see concrete evidence of improvement over time.

---

# 22. SUPABASE DATABASE DESIGN

Create a normalized, secure PostgreSQL schema.

At minimum, implement:

## profiles
- id UUID primary key referencing auth.users.
- username.
- avatar_url.
- github_username.
- experience_level.
- learning_interests.
- created_at.
- updated_at.

## github_accounts
- id.
- user_id.
- github_user_id.
- github_username.
- avatar_url.
- encrypted_token_reference when OAuth is configured.
- created_at.

Do not store raw access tokens in publicly accessible tables.

## repositories
- id.
- user_id.
- github_repository_id.
- owner.
- name.
- full_name.
- description.
- primary_language.
- default_branch.
- html_url.
- stars.
- forks.
- last_updated.
- created_at.

## analyses
- id.
- user_id.
- repository_id.
- commit_sha.
- status.
- overall_score.
- confidence.
- analyzer_version.
- started_at.
- completed_at.
- summary.

## analysis_dimensions
- id.
- analysis_id.
- category.
- score.
- confidence.
- evaluated_checks.
- findings_count.
- unavailable_checks.
- explanation.

## findings
- id.
- analysis_id.
- category.
- severity.
- title.
- description.
- file_path.
- start_line.
- end_line.
- evidence.
- recommendation.
- confidence.
- source_type.
- fingerprint.
- created_at.

## quests
- id.
- user_id.
- repository_id.
- finding_id.
- title.
- description.
- difficulty.
- category.
- learning_objective.
- instructions JSONB.
- acceptance_criteria JSONB.
- estimated_minutes.
- xp_reward.
- status.
- completion_type.
- created_at.
- completed_at.

## quest_submissions
- id.
- quest_id.
- user_id.
- evidence_url.
- explanation.
- verification_status.
- submitted_at.
- reviewed_at.

## xp_transactions
- id.
- user_id.
- quest_id.
- amount.
- transaction_type.
- idempotency_key.
- created_at.

## achievements
- id.
- code.
- title.
- description.
- icon.
- xp_reward.
- criteria JSONB.

## user_achievements
- id.
- user_id.
- achievement_id.
- unlocked_at.

## developer_skills
- id.
- user_id.
- skill_name.
- category.
- assessment_level.
- confidence.
- evidence_summary.
- updated_at.

## learning_paths
- id.
- user_id.
- title.
- description.
- status.
- created_at.

## learning_path_modules
- id.
- learning_path_id.
- title.
- description.
- order_index.
- status.

## activity_events
- id.
- user_id.
- event_type.
- metadata JSONB.
- created_at.

Add:
- Foreign keys.
- Appropriate indexes.
- Unique constraints.
- Check constraints.
- Timestamps.
- RLS policies.

Adapt this schema where implementation requires additional tables or fields.

Do not duplicate information unnecessarily.

---

# 23. SECURITY AND SUPABASE POLICIES

Implement Row Level Security on all user-owned tables.

Users may only access and modify their own private information.

Public achievement definitions can be readable by authenticated users.

Use secure server-side functions for:
- XP awards.
- Quest verification.
- Achievement unlocking.
- Analysis creation.
- GitHub API requests requiring credentials.
- AI API requests.

Never expose:
- Supabase service role key.
- LLM API keys.
- GitHub access tokens.
- Private repository contents to unauthorized users.

Validate all external input.

Apply request limits where appropriate.

Avoid trusting client-supplied XP values, scores, analysis results, or verification status.

Use secure secret management.

---

# 24. ERROR HANDLING AND UX

Implement consistent handling for:

- Authentication failures.
- GitHub API failures.
- Rate limits.
- Invalid repository URLs.
- Unsupported languages.
- Large repositories.
- LLM provider errors.
- Supabase errors.
- Analysis timeouts.
- Missing configuration.
- Empty repositories.

Show useful messages and recovery actions.

Do not silently fail.

Do not leave loading indicators running indefinitely.

---

# 25. DEMO MODE

The application should be demonstrable even if external API credentials are not configured.

Implement an explicitly labeled demo mode.

Use a fictional sample developer and fictional sample repositories.

Provide:
- A sample analysis report.
- Sample findings.
- Sample quests.
- Sample achievements.
- Sample dashboard activity.

Never mix demo data with real user data.

Make the difference visually obvious.

The real GitHub integration must still be implemented independently.

---

# 26. ENVIRONMENT CONFIGURATION

Create a complete `.env.example`.

Include only the variables actually required by the implementation, such as:

VITE_SUPABASE_URL=
VITE_SUPABASE_ANON_KEY=
GITHUB_CLIENT_ID=
GITHUB_CLIENT_SECRET=
GITHUB_TOKEN=
LLM_PROVIDER=
LLM_API_KEY=
LLM_MODEL=

Secrets must only be accessed server-side.

Document which variables are optional and which are mandatory for each feature.

Do not commit real secrets.

---

# 27. TESTING

Implement meaningful tests.

At minimum:
- Authentication-related behavior.
- Repository URL parsing.
- GitHub API response normalization.
- Static analysis rules.
- Scoring calculation.
- Quest generation validation.
- XP transaction idempotency.
- RLS access restrictions.
- Dashboard data handling.
- Error states.

Test the most critical flows manually or automatically.

Do not claim tests passed unless they were actually executed.

---

# 28. DEVELOPMENT EXECUTION STRATEGY

Follow this sequence.

## Phase 1 — Project inspection

- Inspect the current repository.
- Identify the framework and installed dependencies.
- Understand the existing file structure.
- Check for existing Supabase configuration.
- Identify incomplete implementations.
- Avoid destroying working code.

## Phase 2 — Architecture

- Establish application structure.
- Define data models.
- Create reusable UI components.
- Define service boundaries.
- Define analysis pipeline.
- Create database migrations.

## Phase 3 — Design and frontend

Implement:
- Design system.
- Landing page.
- Authentication screens.
- Dashboard.
- Repository explorer.
- Repository details.
- Analysis reports.
- Quests.
- Skills.
- History.
- Settings.

## Phase 4 — Backend integration

Implement:
- Supabase client.
- Authentication.
- Database operations.
- RLS policies.
- GitHub API integration.
- Static analysis.
- AI interpretation.
- Quest generation.
- XP and achievements.

## Phase 5 — Integration

Connect every frontend section to actual application services.

Remove placeholder actions and dead buttons.

Make sure forms validate and provide feedback.

## Phase 6 — Verification

- Run the application.
- Run available tests.
- Run TypeScript checks.
- Run linting.
- Fix errors.
- Test important user journeys.
- Verify responsiveness.
- Verify authentication and authorization.
- Verify that secrets are not exposed.

Do not stop after writing code.

---

# 29. ACCEPTANCE CRITERIA

The application is not complete until the following flows work:

### Flow A — First-time developer
1. User opens DevQuest.
2. User registers or signs in.
3. User completes onboarding.
4. User arrives at the dashboard.

### Flow B — Repository analysis
1. User enters a public GitHub repository URL.
2. DevQuest validates it.
3. DevQuest retrieves repository information.
4. DevQuest inspects relevant files.
5. Static analysis executes.
6. AI interprets actual findings.
7. A report is generated and saved.
8. User can inspect evidence.

### Flow C — Personalized learning
1. User opens the report.
2. User reviews weaknesses.
3. DevQuest generates personalized quests.
4. User starts a quest.
5. User completes the task.
6. User submits evidence.
7. XP is awarded only according to the configured verification policy.
8. Progress is updated.

### Flow D — Developer progression
1. User analyzes the same repository again.
2. DevQuest compares compatible analyses.
3. Resolved and remaining findings are displayed.
4. The developer can see their progress.

### Flow E — Security
1. User A cannot read User B's private data.
2. Client requests cannot arbitrarily award XP.
3. Secrets never appear in frontend bundles.
4. Analysis data is associated with the correct user.

---

# 30. FINAL PRODUCT QUALITY EXPECTATIONS

Deliver a product that feels cohesive.

Every major screen should have:
- Clear purpose.
- Consistent design.
- Functional navigation.
- Real or explicitly labeled demo data.
- Loading states.
- Empty states.
- Error states.

Prioritize a polished, complete core experience over an enormous number of unfinished features.

Do not:
- Replace real functionality with hardcoded values.
- Create fake analytics.
- Invent API responses.
- Generate nonfunctional buttons.
- Leave major pages empty.
- Hide missing credentials.
- Ignore TypeScript errors.
- Ignore security policies.

If a feature cannot be fully implemented because external credentials are missing, build the integration, provide an honest fallback, and document the exact configuration required.

---

# 31. FINAL DELIVERABLES

At completion, provide:

1. Working application.
2. Complete frontend.
3. Supabase SQL migrations.
4. RLS policies.
5. GitHub integration.
6. Repository analysis engine.
7. AI analysis integration.
8. Quest and XP system.
9. Demo mode.
10. `.env.example`.
11. README with installation and setup instructions.
12. Deployment instructions.
13. Test results.
14. Known limitations.

Also provide a concise implementation summary containing:
- Features completed.
- Architecture decisions.
- Files and migrations created.
- Required external credentials.
- Tests actually executed.
- Remaining limitations.

**Final instruction:**

Think like a product engineer building a real developer tool, not an AI generating a visual prototype.

Make DevQuest useful, technically credible, visually memorable, and functional.

Start by inspecting the repository and then execute the implementation. Do not stop at the planning stage.
