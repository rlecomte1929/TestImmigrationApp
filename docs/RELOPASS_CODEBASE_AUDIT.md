# ReloPass Codebase Audit

> **Scope & method.** This audit treats the checked-out repositories as ground truth. Two repos were mounted:
> `TestImmigrationApp/` (contains all code) and `Code/` (empty — no commits, no files). I read the actual source
> files and queried the live Supabase project I have access to. I did **not** modify any code. Where the repository
> and the live infrastructure disagree, I say so explicitly rather than smoothing it over.
>
> Audit date: 2026-06-09.

---

## 0. Critical context before reading (please read first)

There is a **material identity mismatch** between the name "ReloPass", the code in this repository, and the live
database I can reach. A due-diligence reviewer must not conflate them.

1. **The repository is not "ReloPass".** The only code present (`TestImmigrationApp/`) is a Next.js app whose
   `package.json` `name` is `bureaucracy-navigator` and whose `README.md` brands it **"BureauAI — AI Agents for
   Legal Workflows."** It is a focused, single-flow **consumer immigration-guidance demo** (Lovable-generated
   scaffolding + a custom retrieval/plan pipeline). It is *not* an HR/SME/university mobility platform.

2. **The repository does not match the live "ReloPass" database.**
   - `supabase/config.toml` pins `project_id = "yujrunusibfidumhvtqq"` — a project I have **no permission** to read.
   - The Supabase project I *can* read is `nsvefcvpvwwwhuqyuqmp` (name: **"ReloPass"**, created 2026-02-16,
     region eu-west-1). It contains **~230 tables**, RLS enabled on every one, with column/table comments that
     reference **Python services** (`services/policy_chunk_indexer.py`), many Edge Functions (`brain-update`,
     `submit-demo-request`), prompt registries, eval/observability tables, GDPR erasure tables, HRIS connectors,
     vendor/RFQ subsystems, "Parker Steps", and "Flywheels". **None of that backend code is in this checkout.**
   - The `Code/` repo, which would be the natural home for that larger system, is **empty**.

3. **Net effect.** The mature, production-shaped "ReloPass" platform implied by the live DB lives in a codebase
   that is *not present here*. What *is* present is a smaller, earlier-stage immigration-plan generator. The rest
   of this audit documents **what the repository actually contains**, and flags the live-DB discrepancy wherever
   relevant. I cannot audit code I cannot see, and I will not infer its quality from table comments.

---

## 1. Executive summary

`TestImmigrationApp/` is a **Next.js 14 (App Router) single-page immigration-guidance application**, branded
**BureauAI**, originally scaffolded with **Lovable** (residual `vite.config.ts`, `lovable-tagger`, `index.html`
remain even though the app now runs on Next via `next dev`/`next build`).

The product is one linear flow, driven entirely by client-side view state in `app/page.tsx`
(`landing → intake → loading → dashboard`):

1. A user types a free-text immigration prompt (or clicks a templated use-case card).
2. `POST /api/intake/start` creates an **in-memory** session and generates intake questions (static base questions
   + optional GPT-4o follow-ups).
3. The user answers; `POST /api/intake/complete` runs a **retrieval-then-synthesis pipeline**
   (`lib/intake/orchestrator.ts → buildPlan`): query a curated **Weaviate** corpus first, fall back to
   **Google Custom Search + Firecrawl** scraping, then ask **OpenAI gpt-4o** to emit a structured JSON "AgentPlan."
4. The dashboard (`components/dashboard/*`) renders the plan as workstreams/steps/checklist/timeline, with a
   side **chat panel** (a Supabase Edge Function proxying the **Lovable AI gateway → gemini-2.5-flash**), plus
   one-click **Google Calendar** and **SMTP email** export.

**Maturity:** prototype / hackathon-grade. There is **no authentication, no user accounts, no database persistence
of user data** (sessions and plans live in a process-local `Map`), **no RBAC, no RLS used by the app, no tests,
no rate limiting** in the Next API layer, and **no Zod runtime validation** despite `zod` being a dependency. The
README's central safety claim ("retrieve-only, no source → no answer, inline citations, lawyer-in-the-loop") is
**only partially** realized in code and the human-in-the-loop path is explicitly disabled.

---

## 2. Architecture map

### 2.1 Framework & build
| Item | Reality | Path |
|------|---------|------|
| Framework | **Next.js 14.2 App Router**, React 18, TypeScript 5.8 | `package.json` (`"dev": "next dev"`), `app/` |
| Residual/contradictory config | Vite + Lovable scaffolding still present and unused by the running app | `vite.config.ts`, `index.html`, `lovable-tagger` in devDeps |
| Styling | Tailwind + shadcn/ui (Radix primitives) | `tailwind.config.ts`, `components/ui/*`, `components.json` |
| Path alias | `@/*` → repo root | `tsconfig.json` |
| **Undeclared dependency** | `openai` is imported (`lib/ai/openai.ts`) but **not listed in `package.json`** — build/install risk | `lib/ai/openai.ts:1`, `package.json` |

### 2.2 Routing & pages
| Path | Responsibility |
|------|----------------|
| `app/layout.tsx` | Root layout, fonts, `Providers` wrapper |
| `app/providers.tsx` | Wraps app in TanStack `QueryClientProvider` (React Query is installed but barely used for data) |
| `app/page.tsx` | **The entire UI.** Client component holding the `view` state machine; renders Landing, `QuestionFlow`, `LoadingAnimation`, or `Dashboard` |
| `app/api/intake/start/route.ts` | Create session, return intake questions |
| `app/api/intake/complete/route.ts` | Run `buildPlan`, return plan; fallback to `needs_human` on retrieval failure |
| `app/api/calendar-events/route.ts` | Build Google Calendar events/links from a plan |
| `app/api/email-report/route.ts` | Email a plan via SMTP (`generateEmailReport` + `smtpEmailClient`) |
| `app/api/templates/route.ts` + `templates/[id]/route.ts` | List/fetch hardcoded template plans (currently one, backed by `lib/mockData.ts`) |
| `app/api/debug-gate22/route.ts`, `app/api/test-gate22/route.ts` | **Debug/diagnostic endpoints** for a "Gate.22" MCP email gateway — unauthenticated, should not ship to prod |

### 2.3 Frontend organization
- `components/landing/LandingHeader.tsx` — landing header (note: a `{/* Auth Buttons */}` comment exists but there is **no auth implementation**).
- `components/onboarding/QuestionFlow.tsx` — renders intake questions.
- `components/dashboard/` — `DashboardRoot.tsx` (orchestrates state), `DashboardSidebar.tsx`, `WorkstreamCard.tsx`, `StepDetails.tsx` (831 LOC; renders a step, its sources, and the email/calendar export dialogs), `ChatPanel.tsx`, `WelcomePanel.tsx`.
- `components/ui/*` — full shadcn component library (≈55 files).
- `hooks/` — `use-mobile`, `use-toast`, `useTextSelection`.

### 2.4 Backend / server-side organization
- **No server actions.** All server logic is in **route handlers** (Node runtime) under `app/api/*` plus the library code in `lib/`.
- `lib/intake/` — orchestration: `orchestrator.ts` (core RAG + synthesis), `session-store.ts` (in-memory store), `questions.ts`, `options.ts`, `types.ts`.
- `lib/ai/` — provider clients: `openai.ts`, `weaviate.ts`, `firecrawl.ts`, `google-search.ts`.
- `lib/integrations/` — `calendar.ts` (Google Calendar), `smtp-email.ts` (Nodemailer), `gate22-email.ts` (MCP email gateway).
- `lib/data/` — `scenario-config.ts` (3 curated scenarios), `immigration-scraper.ts` (corpus population).
- `lib/templates/index.ts`, `lib/mockData.ts` — hardcoded template plan.
- `supabase/functions/chat-assistant/index.ts` — Deno Edge Function proxying the Lovable AI gateway (streamed).
- `scripts/` — `populate-database.ts`, `populate-scenario.ts`, `check-database.ts` (Weaviate seeding via `tsx`).

### 2.5 State management
- **Client:** React `useState` in `app/page.tsx` and `DashboardRoot.tsx`; TanStack Query provider mounted but not used as the data layer.
- **Server:** `lib/intake/session-store.ts` — a `Map<string, IntakeSession>` held on `globalThis` ("persist across hot reloads"). **Process-local and ephemeral**: lost on restart and **not shared across serverless instances**.

### 2.6 Auth / session handling
- **None.** No login, no Supabase Auth, no NextAuth, no middleware (`middleware.ts` absent), no route protection.
- The "session" concept (`IntakeSession`) is an anonymous, server-memory record keyed by a random UUID returned to the browser; there is no identity, ownership, or access control.
- `components/dashboard/ChatPanel.tsx:97-115` calls the Supabase Edge Function **directly from the browser with the anon key** (`NEXT_PUBLIC_SUPABASE_ANON_KEY`).
- `integrations/supabase/client.ts` (the only supabase-js client) reads **`import.meta.env.VITE_*`** (Vite-style) and is **imported nowhere** — a dead, likely-broken Lovable artifact in a Next app.

### 2.7 Environment variables (actually referenced in code)
`OPENAI_API_KEY`, `WEAVIATE_URL`, `WEAVIATE_API_KEY`, `GOOGLE_SEARCH_API_KEY`, `GOOGLE_SEARCH_ENGINE_ID`,
`FIRECRAWL_API_KEY`, `FIRECRAWL_BASE_URL`, `NEXT_PUBLIC_SUPABASE_URL`, `NEXT_PUBLIC_SUPABASE_ANON_KEY`,
`SMTP_HOST`, `SMTP_PORT`, `SMTP_USER`, `SMTP_PASS`, `GOOGLE_CALENDAR_CLIENT_ID/SECRET/REDIRECT_URI`,
`GATE22_MCP_URL`, `LOVABLE_API_KEY` (edge function), `SCENARIO_ID` (scripts), `NODE_ENV`.
No `.env.example` is committed despite the README referencing it.

---

## 3. Data model map

> **The repository's own application data is not stored in Postgres.** It is stored either in process memory
> (intake sessions/plans) or in a Weaviate vector class. The generated `integrations/supabase/types.ts` declares
> **zero tables** (`Tables: { [_ in never]: never }`), confirming the app code does not model a relational schema.
> The ~230-table live "ReloPass" Postgres DB (project `nsvefcvpvwwwhuqyuqmp`) belongs to a **separate codebase not
> in this checkout** and is listed at the end for completeness only.

### 3.1 Entities the repository actually defines

| Entity / store | Purpose | Key fields | Relationships | RLS status | Maturity |
|----------------|---------|------------|---------------|------------|----------|
| `IntakeSession` (`lib/intake/session-store.ts`) | Anonymous intake + generated plan | `id`, `prompt`, `scenarioId`, `questions`, `answers`, `status`, `plan`, `templatePlan` | Holds an `AgentPlan` | N/A — **in-memory `Map`, not a DB** | Prototype; non-durable, not multi-instance safe |
| `AgentPlan` (`lib/types.ts`) | The structured output shown on the dashboard | `userContext`, `planSummary`, `workstreams[]`, `checklist[]`, `timeline[]`, `sources[]`, `hitl?` | `Workstream → Step → Source` | N/A (transient) | Well-typed TS; the strongest modelled artifact in the repo |
| `Source` (`lib/types.ts`) | Citation/source record | `id`, `title`, `url`, `type` (`official`/`lawyer-verified`/`guide`), `fees`, `processingTime`, `formNumbers`, `officialWebsite`, `scenarioId` | Referenced by `Step.sources` | N/A | Reasonable shape; provenance fields exist |
| `ImmigrationSource` (Weaviate class, `lib/ai/weaviate.ts`) | Curated RAG corpus | `scenarioId`, `title`, `content`, `url`, `countryFrom/To`, `visaType`, `category`, `fees`, `processingTime`, `formNumbers`, `lastUpdated`, `_additional.certainty` | Keyed loosely by `scenarioId` | N/A — Weaviate (no Postgres RLS); vectorizer `text2vec-openai` ada-002 | Functional single-class store; no per-tenant scoping |
| `ScenarioDefinition` (`lib/data/scenario-config.ts`) | 3 hardcoded curated scenarios (PH-nurse→Berlin, AU-482 AAT appeal, +others) | `id`, `countryFrom/To`, `keywords`, `searchQueries`, `officialSites`, `intakeFocus` | Drives retrieval & intake | N/A (static config) | Curated, demo-scoped |

**Tenant model:** none. **Case model:** none (a "plan" is transient). **Document model:** none (no upload/storage).
**Message/thread model:** none (chat is ephemeral, not persisted). **Policy/benefit model:** none.
**Vendor model:** none. **Audit-log model:** none. (All of these exist in the *live* DB below, but **not in this code**.)

### 3.2 Live Supabase project (out-of-repo, for completeness)
- Project `nsvefcvpvwwwhuqyuqmp` ("ReloPass"): **~230 tables, RLS enabled on all of them.** Table comments
  reference subsystems the repo does not contain: `agent_runs`/`ai_decisions`/`prompt_versions` (AI observability &
  EU AI Act Art.14 oversight), `consent_records`/`erasure_requests`/`data_access_log` (GDPR), `companies`/
  `case_assignments`/`mobility_cases`/`relocation_cases` (tenant + case models), `policy_*` (policy/benefit engine),
  `vendors`/`providers`/`rfq_*`/`quotes` (vendor coordination), `messages`/`threads`/`collaboration_*` (messaging),
  `hris_connections`/`bamboohr_sync_log`/`personio_sync_log` (HRIS), `canonical_policy_*`/`policy_assistant_chunks`
  (RAG), `support_tickets`/`support_drafts` (HITL support).
- `supabase/config.toml` points at a **different** project (`yujrunusibfidumhvtqq`, no access).
- **Conclusion: uncertain and unverifiable from this checkout** — the relational platform exists in infrastructure
  but its source is absent, and the repo isn't even wired to the project I can see. This gap should be resolved
  (which repo/branch is the real backend?) before any technical due-diligence conclusion is drawn.

---

## 4. AI / RAG map

| Feature | Files / functions | Provider / model | Prompt location | Grounding status | Validation status | Risks |
|---------|-------------------|------------------|-----------------|------------------|-------------------|-------|
| Intake question generation | `lib/intake/questions.ts → generateIntakeQuestions` | OpenAI **gpt-4o**, temp 0 | Inline `systemInstruction` | Not grounded (generates questions) | OpenAI `response_format: json_schema`; then `JSON.parse` + TS cast. **No Zod.** | Graceful degrade to static questions if no key |
| Search-query generation | `orchestrator.ts → generateSearchQueries` | OpenAI gpt-4o, temp 0 | Inline system msg | N/A | json_schema + `JSON.parse` | Falls back to naive queries on error |
| Retrieval (primary) | `orchestrator.ts → searchWeaviateFirst`; `lib/ai/weaviate.ts → searchByScenario`/`searchSimilar` | Weaviate `text2vec-openai` (ada-002) | — | **This is the grounding source**; certainty threshold 0.6–0.75 | — | Single shared class, no tenant scoping; `weaviateClient` constructed at import time and **throws if env missing** (hard import-time failure) |
| Retrieval (fallback) | `orchestrator.ts → buildSourceSet`; `lib/ai/google-search.ts`, `lib/ai/firecrawl.ts`; `toGovFirst` | Google Custom Search + Firecrawl | — | Gov-domain-first heuristic | — | Open-web scraping; quality/freshness unverified |
| **Plan synthesis** | `orchestrator.ts → synthesizePlan` / `buildPlan` | OpenAI **gpt-4o**, temp 0 | Large inline `systemLines` + scenario overrides (`orchestrator.ts:174-246`) | Sources passed as context; **citations NOT enforced** — `enrichStep` *heuristically* re-attaches sources by keyword when the model omits them | json_schema constrains shape; `JSON.parse` + `as PlanSchema` cast, no semantic/citation validation | Model can assert facts/instructions without a backing source; **"no source → no answer" is not enforced**, only "no sources collected at all → throw" |
| Chat assistant | `supabase/functions/chat-assistant/index.ts`; `components/dashboard/ChatPanel.tsx` | **Lovable AI gateway → google/gemini-2.5-flash**, streamed | Inline system prompt (formatting rules only) | **No grounding, no retrieval, no citations** — free generation | None | Direct contradiction of the "retrieve-only/no-hallucination" claim; called from browser with anon key |
| JSON helper | `lib/ai/openai.ts → safeParseJson` | — | — | — | Just `JSON.parse` in a try/catch | Misleadingly named "safe"; no schema validation |

**Embeddings/vector store:** Weaviate, `ImmigrationSource` class, OpenAI ada-002 vectorizer (`lib/ai/weaviate.ts`).
**Fail-closed behavior:** *partial* — `buildPlan` throws if **zero** sources are collected, and
`app/api/intake/complete/route.ts` then returns a `needs_human` fallback plan. But if *any* source is found, the
model is free to synthesize beyond it with no per-claim verification.
**Human-escalation logic:** types exist (`hitl`, `SessionStatus = "needs_human"`) but are **disabled**:
`orchestrator.ts:574` `hitl: undefined, // Disable HITL for now`; `complete/route.ts:62`
`const status = "ready"; // Always mark as ready, no HITL`. So HITL only triggers on retrieval *failure*, never on
low-confidence content.

---

## 5. Product capability map

| Capability | Exists? | Files | Maturity | Comments |
|------------|---------|-------|----------|----------|
| Case management | **No** | — | — | A "plan" is a transient in-memory object; no case entity, no persistence, no ownership |
| Roadmap / workstream / step logic | **Yes** | `lib/types.ts`, `orchestrator.ts`, `components/dashboard/{DashboardRoot,WorkstreamCard,StepDetails}.tsx` | Solid (demo) | AI-generated workstreams→steps with deadlines, instructions, confidence, sources; the product's strongest area |
| Visa / immigration guidance | **Yes** | `orchestrator.ts`, `scenario-config.ts`, Weaviate corpus | Functional, narrow | 3 curated scenarios + generic web fallback; heavily prompt-engineered for AU-482 and PH-nurse-Berlin |
| Document upload / OCR / completeness | **No** | — | — | Only referenced as text in prompts/`mockData`; no upload UI, storage, or OCR |
| HR dashboard / portfolio | **No** | — | — | Single-user consumer flow only |
| Employee dashboard | **Partial** | `components/dashboard/*` | Demo | A per-plan dashboard exists, but there is no employee account/identity behind it |
| Policy benefits / entitlements | **No** | — | — | Absent from repo (present in out-of-repo live DB only) |
| Vendor coordination | **No** | — | — | Absent from repo |
| Messaging / threading | **Partial** | `ChatPanel.tsx`, `chat-assistant/index.ts` | Demo | Ephemeral, ungrounded single-turn-ish chat; not persisted, not threaded, no participants |
| Calendar integration | **Partial** | `lib/integrations/calendar.ts`, `app/api/calendar-events/route.ts`, `StepDetails.tsx` | Demo | OAuth client constructed but flow is "create calendar URL" rather than authenticated insert ("For demo purposes…") |
| Email integration | **Partial** | `lib/integrations/smtp-email.ts` (Nodemailer), `gate22-email.ts` (MCP), `app/api/email-report/route.ts` | Demo | SMTP path is real; Gate.22 MCP path is experimental with unauthenticated debug routes |

---

## 6. Security & production readiness (ranked)

### P0 — must fix before any non-demo use
1. **No authentication or authorization anywhere.** Every API route (`/api/intake/*`, `/api/email-report`,
   `/api/calendar-events`, `/api/templates`, `/api/debug-gate22`, `/api/test-gate22`) is fully open. Anyone can
   generate plans, send emails to arbitrary addresses, and probe the MCP gateway. (`app/api/*`)
2. **Unauthenticated outbound email** via `/api/email-report` → `smtpEmailClient` enables open-relay / spam / phishing
   abuse and SMTP-credential cost exposure. Only a regex email check exists. (`app/api/email-report/route.ts`)
3. **Unauthenticated cost-bearing AI endpoints.** `/api/intake/complete` triggers multiple gpt-4o calls + Firecrawl
   + Google CSE per request with no auth, no quota, no rate limit → unbounded spend / DoS-by-cost.
4. **Debug endpoints shipped in the app router.** `/api/debug-gate22` and `/api/test-gate22` expose internal
   gateway probing and tool enumeration to the public. Remove or gate them.
5. **No data persistence / no durability of user data.** In-memory `SessionStore` means plans vanish on restart and
   are not shared across instances; in a serverless deploy `complete` will frequently 404 the session created by
   `start`. (`lib/intake/session-store.ts`)

### P1 — important
6. **"Retrieve-only / no hallucination" is claimed but not enforced.** Plan synthesis and especially the chat
   assistant can produce ungrounded legal/immigration instructions. For a legal-adjacent product this is a
   correctness *and* liability risk. (`orchestrator.ts → synthesizePlan`, `chat-assistant/index.ts`)
7. **Human-in-the-loop is disabled in code** despite being a headline safety feature. (`orchestrator.ts:574`,
   `complete/route.ts:62`)
8. **No runtime input validation.** Request bodies are hand-parsed with `typeof` checks; `zod` is a dependency but
   unused. Plans/answers from the client are trusted. (`app/api/*`, no `z.` usage anywhere)
9. **Undeclared `openai` dependency** → reproducible-build / fresh-install breakage. (`package.json` vs `lib/ai/openai.ts`)
10. **Secrets/architecture drift.** `supabase/config.toml` references a project the team can't access from here;
    the only supabase-js client is dead Vite code. Confirm which Supabase project is canonical.
11. **CORS `*` on the Edge Function** with anon-key auth from the browser — acceptable for a public demo, but the
    function has no per-user throttling of its own (relies on upstream gateway 402/429). (`chat-assistant/index.ts:3`)

### P2 — hygiene
12. **PII in logs.** Extensive `console.log` of prompts, answers, full plans, and raw model output
    (`orchestrator.ts`, `session-store.ts`, `ChatPanel.tsx`) — leaks user immigration details to log sinks.
13. **No structured logging / observability / error tracking** (no Sentry, no request IDs, no metrics).
14. **No tests** of any kind (no test runner, no spec files). No CI config in repo.
15. **Residual Lovable/Vite scaffolding** (`vite.config.ts`, `index.html`, `lovable-tagger`) adds confusion and dead config.
16. **`error/` handling is ad-hoc** — broad try/catch returning `error.message` (`details`) to clients can leak internals.

### GDPR / PII handling
- The repo collects sensitive immigration data (nationality, visa status, dates, salaries) and emails it out, but has
  **no consent capture, no retention/erasure, no access logging, no encryption-at-rest of its own** (data is transient
  in memory). All GDPR machinery (`consent_records`, `erasure_requests`, `data_access_log`) exists only in the
  *out-of-repo* live DB. For this codebase as-is: **not GDPR-ready.**

---

## 7. Missing or weak areas (most important gaps)

1. **Identity & multi-tenancy** — no auth, users, companies, or tenant isolation. Everything is anonymous and global.
2. **Durable persistence** — sessions/plans/chat are not stored; the app cannot survive a restart or scale horizontally.
3. **Enforced grounding & citation verification** — the core differentiator is asserted in the README but not
   guaranteed by code; the chat path is entirely ungrounded.
4. **Functional HITL/review workflow** — disabled; no reviewer queue, no approval gate before export/send.
5. **Document handling** — no upload, storage, OCR, or completeness checking despite being core to the stated mission.
6. **Authorization/rate-limiting/cost controls** on expensive and outbound-side-effect endpoints.
7. **Input validation & schema enforcement** (adopt the already-present `zod`).
8. **Tests, CI, and observability** — none.
9. **Repo/infra coherence** — reconcile `config.toml` project, the empty `Code/` repo, and the large live DB;
   determine where the "real" ReloPass backend source lives.
10. **The entire HR/SME/university mobility surface** described in the product brief (cases, policy/benefits,
    vendor coordination, HR & employee portals, HRIS) is **absent from this repository.**

---

## 8. Things that already look strong (reusable)

1. **Clean, well-typed plan domain model.** `lib/types.ts` (`AgentPlan`/`Workstream`/`Step`/`Source`/`ChecklistItem`/
   `TimelineItem`) is coherent and directly reusable as the canonical "roadmap" shape in a larger system.
2. **A real retrieval-first architecture.** `buildPlan` does the right *ordering*: curated Weaviate first, web
   fallback second, gov-domain prioritization (`toGovFirst`), then constrained synthesis. The skeleton for a
   grounded RAG pipeline is here.
3. **Structured-output discipline.** Every OpenAI call uses `response_format: json_schema` with `temperature: 0`,
   which is the right instinct for deterministic, parseable output.
4. **Scenario configuration pattern.** `lib/data/scenario-config.ts` (keywords, official sites, search queries,
   intake focus) is a tidy, extensible way to encode jurisdiction/corridor knowledge and curate sources.
5. **Solid, consistent UI foundation.** Full shadcn/ui + Tailwind component set, a usable dashboard
   (`DashboardRoot`/`StepDetails`) with source display, confidence, deadlines, and export dialogs.
6. **Graceful degradation in places** — missing `OPENAI_API_KEY` falls back to static questions/queries; retrieval
   failure routes to a `needs_human` fallback plan rather than crashing the user flow.
7. **Integration scaffolding** for Google Calendar, SMTP, and MCP email already exists and can be hardened.
8. **Provider abstraction** — AI/search/scrape clients are isolated under `lib/ai/*` and `lib/integrations/*`,
   making them straightforward to swap or wrap with auth/rate-limiting/observability.

---

### Appendix — uncertainties explicitly flagged
- **Which codebase is "ReloPass"?** Unverified from this checkout. The live DB strongly implies a substantial
  Python+Edge-Function platform that is **not present**; `Code/` is empty.
- **Live DB ↔ repo wiring:** the app never reads the relational DB at all; `config.toml` and the accessible project
  don't match. I could not confirm any runtime relationship between this repo and the ~230-table "ReloPass" DB.
- **Live table internals** (columns, RLS policy contents) were intentionally not enumerated here because they are
  not produced by, or governed by, the code in this repository; doing so would misrepresent out-of-repo
  infrastructure as part of this codebase.
