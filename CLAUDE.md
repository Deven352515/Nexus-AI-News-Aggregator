# Nexus — AI News Aggregator

> A distraction-free AI intelligence feed. Filter and pointer, not a content platform.

## Project Overview

Nexus scans AI sources (arXiv, X, LinkedIn, Reddit, GitHub, Hugging Face, company blogs, conferences, newsletters, and more), surfaces the most relevant items as titles + summaries + direct links, and learns the user's preferences over time through thumbs up/down feedback. The user reads content on the original source — Nexus just tells them *what* to read and *where*.

**Reference document:** `ideas_v2.md` contains the full product vision, exhaustive source list (14 categories + sub-source curation system), feature details (filtering, feedback, source management), and the 6-phase development plan.

---

## Development Workflow

### Golden Rule: Plan Before Code

**NEVER implement without planning first.** Every feature, every phase, every sub-phase goes through:

1. **Planning** — Use `/plan` or `/prp-plan` to create an implementation plan
2. **User Confirmation** — Present the plan and **WAIT for explicit user approval**
3. **Execution** — Only after confirmation, begin implementation
4. **Review** — Use code review agents after writing code

### User Preference Checkpoints

**Ask the user's preference at every stage:**
- Before choosing a tech stack component
- Before starting any new phase or sub-phase
- Before making architectural decisions
- Before choosing between alternative approaches
- Before adding dependencies or libraries
- When trade-offs exist (performance vs. simplicity, etc.)
- After completing a feature, before moving to the next

Never assume. Always present options with trade-offs and let the user decide.

### Stage-Based Development

Development follows the 6-phase plan from `ideas_v2.md`:

| Phase | Focus | Status |
|-------|-------|--------|
| 1 — Foundation | Bootstrap, database, ingestion engine | Not started |
| 2 — Single User MVP | Feed UI, source management, feedback, filters | Not started |
| 3 — Intelligence | Recommendation engine, summaries, reading history | Not started |
| 4 — Multi-User | Auth, per-user data, personalized feeds | Not started |
| 5 — Production | Deployment, performance, monitoring | Not started |
| 6 — Advanced | Custom sources, collaboration, notifications, API | Not started |

Each phase has sub-phases (e.g., 1A, 1B, 1C). Complete and review each sub-phase before starting the next.

---

## Tech Stack (To Be Decided with User)

The following decisions need user confirmation before Phase 1 begins:

- [ ] **Framework:** Next.js 15 (App Router) — recommended but needs confirmation
- [ ] **Language:** TypeScript — recommended
- [ ] **Styling:** Tailwind CSS v4 — recommended
- [ ] **Database:** Supabase (PostgreSQL) or alternative
- [ ] **ORM:** Prisma, Drizzle, or Supabase client
- [ ] **Testing:** Vitest + Playwright
- [ ] **Deployment:** Vercel, self-hosted, or other
- [ ] **Package manager:** pnpm, npm, or yarn

---

## Key Architectural Concepts

### Nexus Is a Filter, Not a Host
- Store metadata only: title, summary/snippet, source, category, direct URL, timestamp, author, tags
- No full article content — users read on the original source
- Lightweight ingestion: API, RSS, structured scraping, or manual curation

### Source → Sub-Source Hierarchy
- A **source** is a platform (X, Reddit, arXiv, GitHub)
- A **sub-source** is a followable entity within a platform (account, subreddit, hashtag, channel, repo)
- Sub-sources have user quality ratings (1–5 stars); only 3+ star sub-sources remain active
- Rating-gated ingestion: higher-rated sub-sources get more content pulled

### Feedback-Driven Ranking
- Thumbs up / thumbs down on feed items
- Accumulated feedback shapes content ranking over time
- Cold start uses recency + source authority
- Noise floor drops as the user rates more sub-sources and items

---

## Skills & Agents by Phase

### Phase 1 — Foundation & Infrastructure

| Task | Skill / Agent | Purpose |
|------|--------------|---------|
| Project planning | `/plan`, `/prp-plan`, `/prp-prd` | Create implementation plan and PRD |
| Architecture decisions | `architect` agent | System design, database schema, ingestion pipeline |
| Tech stack research | `/ecc:search-first`, `/ecc:deep-research` | Evaluate framework/library options |
| Project scaffold | `/ecc:blueprint` | Generate project structure |
| Database design | `/ecc:database-migrations`, `/ecc:postgres-patterns` | Schema design, migrations |
| API design | `/ecc:api-design` | Define internal API contracts |
| Data scraping design | `/ecc:data-scraper-agent` | Design ingestion adapters |
| API connectors | `/ecc:api-connector-builder` | Build connectors for arXiv, GitHub, Reddit, etc. |
| Coding standards | `/ecc:coding-standards` | Enforce conventions from day one |
| TDD setup | `/tdd`, `tdd-guide` agent | Write tests first for ingestion pipeline |
| Code review | `/code-review`, `code-reviewer` agent | Review all written code |
| Security baseline | `/ecc:security-scan`, `security-reviewer` agent | Review env vars, API key handling |

### Phase 2 — Single User MVP

| Task | Skill / Agent | Purpose |
|------|--------------|---------|
| Feature planning | `/plan`, `/ecc:feature-dev` | Plan each sub-phase (2A–2E) |
| Frontend design | `/ecc:frontend-design`, `/ecc:frontend-patterns` | Feed UI, source management, filter UX |
| UI implementation | `/ecc:ui-demo` | Prototype and validate UI components |
| Backend patterns | `/ecc:backend-patterns` | API routes, data access patterns |
| Component review | `typescript-reviewer` agent | TypeScript-specific review |
| E2E testing | `/e2e`, `e2e-runner` agent | Test critical user flows |
| Performance check | `performance-optimizer` agent | Ensure mobile performance targets |
| Build errors | `/build-fix`, `build-error-resolver` agent | Fix build issues quickly |
| Quality gate | `/ecc:quality-gate` | Verify phase completion criteria |

### Phase 3 — Intelligence & Personalization

| Task | Skill / Agent | Purpose |
|------|--------------|---------|
| Algorithm design | `architect` agent | Design recommendation/ranking engine |
| Research | `/ecc:deep-research` | Research ranking algorithms, embedding approaches |
| LLM integration | `/ecc:claude-api` | LLM-generated summaries, trend detection |
| Content engine | `/ecc:content-engine` | Digest generation system |
| Database optimization | `database-reviewer` agent | Query optimization for ranking |
| Testing | `/tdd`, `tdd-guide` agent | Test ranking logic, summary quality |

### Phase 4 — Multi-User

| Task | Skill / Agent | Purpose |
|------|--------------|---------|
| Auth planning | `/plan` | Plan auth flow with user confirmation |
| Security review | `/ecc:security-review`, `security-reviewer` agent | Auth, session, data isolation review |
| Database migrations | `/ecc:database-migrations` | Per-user tables, RLS policies |
| E2E auth flows | `/e2e`, `e2e-runner` agent | Test sign-up, sign-in, sign-out, reset |
| Code review | `/code-review`, `code-reviewer` agent | Review auth implementation |

### Phase 5 — Production

| Task | Skill / Agent | Purpose |
|------|--------------|---------|
| Deployment | `/ecc:deployment-patterns`, `/ecc:docker-patterns` | CI/CD, containerization |
| Security hardening | `/ecc:security-scan`, `/ecc:security-review` | Production security audit |
| Performance | `performance-optimizer` agent | Bundle size, caching, load times |
| SEO | `/ecc:seo` | Meta tags, structured data, sitemap |
| Monitoring | `/ecc:dashboard-builder` | Health dashboard, alerting |
| Documentation | `/ecc:docs`, `doc-updater` agent | API docs, user guide |

### Phase 6 — Advanced Features

| Task | Skill / Agent | Purpose |
|------|--------------|---------|
| Feature planning | `/plan`, `/prp-plan` | Plan each advanced feature |
| API design | `/ecc:api-design` | Public API, webhook contracts |
| Integration patterns | `/ecc:api-connector-builder` | Slack, Discord, Notion integrations |
| Full review | `/ecc:verify`, `/ecc:quality-gate` | End-to-end verification |

---

## Agents for Parallel Execution

When working on independent tasks, run agents in parallel:

```
# Example: reviewing a completed sub-phase
Agent 1 (code-reviewer): Review code quality
Agent 2 (security-reviewer): Security analysis
Agent 3 (typescript-reviewer): TypeScript-specific review
Agent 4 (performance-optimizer): Performance analysis
```

```
# Example: researching tech stack options
Agent 1 (architect): Evaluate Next.js vs. alternatives
Agent 2 (database-reviewer): Evaluate database options
Agent 3 (general-purpose): Research API availability for top sources
```

---

## Coding Standards

### General
- **TypeScript strict mode** — no `any` types
- **Immutability** — create new objects, never mutate
- **Small files** — 200–400 lines typical, 800 max
- **Small functions** — under 50 lines
- **No deep nesting** — max 4 levels, use early returns
- **Explicit error handling** — never silently swallow errors
- **No hardcoded secrets** — environment variables only

### Frontend
- **Mobile-first** — design for phone screens first, scale up
- **Semantic HTML** — proper elements, ARIA labels
- **Compositor-only animations** — transform, opacity, clip-path
- **No template defaults** — intentional design, not scaffolding

### Testing
- **TDD workflow** — write tests first (RED → GREEN → REFACTOR)
- **80% minimum coverage** for all new code
- **AAA pattern** — Arrange, Act, Assert
- **E2E for critical paths** — feed loading, filtering, feedback, source management

### Git
- **Conventional commits** — `feat:`, `fix:`, `refactor:`, `docs:`, `test:`, `chore:`
- **Plan before commit** — ensure the change matches the approved plan
- **No force-push** to shared branches

---

## Security Checklist

Before every commit:
- [ ] No hardcoded API keys, passwords, or tokens
- [ ] All user input validated (especially source URLs, filter parameters)
- [ ] API keys for sources stored in environment variables
- [ ] Rate limiting on ingestion to avoid getting blocked
- [ ] No sensitive data in error messages or logs
- [ ] CSP headers configured for production

---

## File Structure (Planned)

```
nexus/
├── CLAUDE.md                    # This file
├── ideas.md                     # Raw ideas (original)
├── ideas_v2.md                  # Refined ideas (reference document)
├── docs/
│   ├── roadmap.md               # Living project roadmap
│   ├── architecture.md          # System architecture decisions
│   ├── source-registry.md       # Source inventory with tiers and status
│   └── decisions/               # Architecture Decision Records (ADRs)
├── src/
│   ├── app/                     # Next.js App Router pages
│   ├── components/              # UI components (organized by feature)
│   ├── lib/                     # Core logic
│   │   ├── ingestion/           # Source ingestion engine
│   │   │   ├── adapters/        # Per-source adapters (arXiv, GitHub, Reddit, etc.)
│   │   │   ├── scheduler.ts     # Refresh scheduling
│   │   │   ├── parser.ts        # Content parsing and normalization
│   │   │   └── dedup.ts         # Deduplication logic
│   │   ├── ranking/             # Recommendation and ranking engine
│   │   ├── sources/             # Source and sub-source management
│   │   ├── feedback/            # Feedback storage and processing
│   │   └── db/                  # Database client, migrations, schema
│   ├── hooks/                   # Custom React hooks
│   ├── types/                   # TypeScript type definitions
│   └── styles/                  # Global styles and design tokens
├── tests/
│   ├── unit/                    # Unit tests (Vitest)
│   ├── integration/             # Integration tests
│   └── e2e/                     # End-to-end tests (Playwright)
├── scripts/                     # Build scripts, seed data, utilities
└── .env.example                 # Environment variable template (no secrets)
```

---

## Quick Reference

| Action | Command |
|--------|---------|
| Plan a feature | `/plan "description"` |
| Plan with PRD | `/prp-plan "description"` |
| Implement from plan | `/prp-implement` |
| Run TDD | `/tdd` |
| Review code | `/code-review` |
| Fix build errors | `/build-fix` |
| Run E2E tests | `/e2e` |
| Security scan | `/ecc:security-scan` |
| Verify completion | `/ecc:verify` |
| Research a topic | `/ecc:deep-research "topic"` |
| Search for solutions | `/ecc:search-first "query"` |

---

## Current Status

**Phase:** Pre-Phase 1 (Ideation complete, planning next)
**Next step:** User confirmation on tech stack, then `/plan` for Phase 1A (Project Bootstrap)
