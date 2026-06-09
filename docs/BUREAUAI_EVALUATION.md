# BureauAI / "Bureaucracy Navigator" — Deep Technical Evaluation Report

> **Status:** DRAFT v1 — intended for a round-2 critique pass before being treated as canonical.
>
> **Purpose of this document.** A complete, agent-consumable map of the BureauAI codebase
> (this repo) so that downstream Claude agents can (a) dissect the features that exist,
> (b) identify what is missing, and (c) judge — element by element — what would be **better or
> worse to reuse** for the **ReloPass** relocation project. This is a *knowledge artifact*, not
> a code-change plan.
>
> **Context / why this exists.** ReloPass (a relocation product in the same domain as this app)
> wants to mine BureauAI's architecture for reusable principles and code. BureauAI was built in
> a single overnight hackathon (sprint notes at 11pm → 2am → 5am) and migrated from a
> Lovable/Vite SPA to Next.js mid-build. It is feature-rich but carries migration cruft and
> "demo-grade" shortcuts. This report separates the **durable architecture** from the
> **throwaway scaffolding** so reuse decisions are made with eyes open.

---

## 0. How agents should read this document

| If your task is… | Go to section |
|---|---|
| Understand the product & what it does | §1, §2 |
| Understand the runtime behaviour / data flow | §4, §5 (flowcharts) |
| Understand the data contract between layers | §6 (type system) |
| Find the file that owns a responsibility | §7, §13 (file index) |
| Understand grounding / anti-hallucination design | §8 |
| Know what env/config is required to run it | §9 |
| Know what's broken / incomplete / risky | §10 |
| **Decide what to reuse for ReloPass** | **§11 (reuse matrix), §12 (gap map)** |
| Know what to double-check before trusting this report | §14 |

**Verification stance:** every claim below is grounded in a file read; key claims carry
`path:line` anchors. Where the codebase contradicts its own README, this report flags the
*code* as ground truth (see §10).

---

## 1. Project identity & purpose

- **Internal names:** package = `bureaucracy-navigator` (`package.json:2`); product brand =
  "BureauAI" (UI) / "Bureau AI" (chat persona, edge function). README title = "BureauAI — AI
  Agents for Legal Workflows".
- **What it does:** turns a free-text immigration question into a **structured, cited,
  step-by-step action plan** (workstreams → steps → instructions + checklist + timeline),
  then lets the user export it to email and calendar and ask follow-up questions via a
  streaming chat.
- **Core thesis (the product principle):** *"Retrieve truth, not guesswork."* Retrieval-only,
  lawyer-in-the-loop generation. The model is never allowed to free-form legal facts; it may
  only assemble facts from retrieved official sources (`README.md:30`, `:62-68`).
- **Maturity:** working end-to-end demo for ~5 curated scenarios; **not** production-hardened
  (no auth, no persistence, no rate limiting — see §10/§12).

---

## 2. Core design principles (the "why" behind the code)

These are the transferable ideas — the part of BureauAI most worth stealing for ReloPass.

1. **Retrieve-only / grounded generation.** "No source → no answer." If retrieval yields
   nothing, the pipeline throws and the user gets a *"needs human review"* plan rather than a
   hallucinated one (`app/api/intake/complete/route.ts:70-99`).
2. **Scenario-as-configuration.** Each supported journey is a single declarative object
   (`lib/data/scenario-config.ts`). One object drives **three** subsystems: intake questions,
   retrieval targets, and prompt overrides. Adding a corridor = adding data, not code.
3. **Curated-first, web-fallback retrieval.** Query a vetted vector store first; only scrape
   the live web when the curated store is empty (`lib/intake/orchestrator.ts:483-498`).
4. **Schema-constrained LLM output.** Every model call is `temperature:0` +
   `response_format: json_schema`, so output is deterministic, parseable, and renderable as
   UI rather than prose.
5. **Deterministic enrichment guardrail.** After the LLM responds, code re-attaches sources by
   category and injects known statutory deadlines the model omitted
   (`orchestrator.ts:504-558`). Critical facts live in code, not in the model's memory.
6. **Gov-source bias.** Search results are re-ranked to put `.gov / .gov.uk / .gc.ca …`
   domains first (`orchestrator.ts:62-66`); scraped sources are typed `official` vs `guide`.
7. **Human-in-the-loop (HITL) escapes.** The plan schema carries an optional `hitl` block to
   surface "missing facts / get a human" (currently wired but **disabled** —
   `orchestrator.ts:574`, `complete/route.ts:62`).
8. **Progressive disclosure UX.** Landing → intake → loading → dashboard state machine; the
   dashboard is a resizable 3-pane IDE-like layout; "explain-as-you-go" via text-selection →
   chat.

---

## 3. Tech stack inventory

| Layer | Technology | Notes |
|---|---|---|
| Framework | **Next.js 14 App Router** + React 18 + TypeScript | `package.json`, App Router under `app/` |
| Styling | Tailwind 3.4 + shadcn/ui + Radix primitives | `@tailwindcss/typography`, `tailwindcss-animate` |
| Server state | `@tanstack/react-query` v5 | provider in `app/providers.tsx` |
| Icons | `lucide-react` (primary), `@phosphor-icons/react` (present, light use) | |
| LLM (server) | **OpenAI `gpt-4o`** via `openai` SDK, structured JSON | `lib/ai/openai.ts` |
| LLM (chat) | **`google/gemini-2.5-flash`** via Lovable AI gateway | Supabase edge fn, *not* OpenAI |
| Vector DB | **Weaviate** (`text2vec-openai`, ada-002) | `lib/ai/weaviate.ts` |
| Search/scrape | Google Custom Search + **Firecrawl** | `lib/ai/google-search.ts`, `firecrawl.ts` |
| Email | **Nodemailer SMTP (active)** + Gate22/ACI.dev **MCP** (built, not wired) | `lib/integrations/*` |
| Calendar | Google Calendar **deep-link URLs (demo)** — no OAuth | `lib/integrations/calendar.ts` |
| Serverless | Supabase Edge Function (Deno) — streaming chat proxy | `supabase/functions/chat-assistant` |
| Validation | `zod` (declared; light use), TS interfaces are the real contract | |
| Build cruft | **orphaned** `vite.config.ts`, `index.html`, `lovable-tagger` | migration leftovers (§10) |

---

## 4. System architecture (high-level)

```mermaid
flowchart TB
    subgraph Client["Browser (Next.js client components)"]
        LP[Landing / prompt + templates]
        QF[QuestionFlow intake wizard]
        DASH[Dashboard 3-pane]
        CHAT[ChatPanel streaming]
    end

    subgraph API["Next.js API routes (server)"]
        START["/api/intake/start"]
        COMPLETE["/api/intake/complete"]
        EMAIL["/api/email-report"]
        CAL["/api/calendar-events"]
        TPL["/api/templates(/:id)"]
    end

    subgraph Core["lib/ orchestration"]
        SESS[(in-memory sessionStore)]
        SCEN[scenario-config detectScenario]
        QGEN[questions generateIntakeQuestions]
        ORCH[orchestrator buildPlan]
        ENR[heuristic enrichStep]
    end

    subgraph Retrieval["Retrieval + synthesis"]
        WEAV[(Weaviate vector DB)]
        GSEARCH[Google Custom Search]
        FIRE[Firecrawl scrape]
        OAI[OpenAI gpt-4o JSON-schema]
    end

    subgraph Edge["Supabase Edge (Deno)"]
        CA[chat-assistant - Gemini via Lovable gateway]
    end

    LP -->|prompt| START
    START --> SCEN --> QGEN --> SESS
    START -->|questions| QF
    QF -->|answers| COMPLETE
    COMPLETE --> ORCH
    ORCH --> WEAV
    ORCH -->|fallback| GSEARCH --> FIRE
    ORCH --> OAI --> ENR --> SESS
    COMPLETE -->|AgentPlan| DASH
    DASH --> EMAIL
    DASH --> CAL
    DASH --> CHAT -->|SSE| CA
    LP --> TPL
```

**One-paragraph mental model:** *Scenario config drives a retrieve-only RAG pipeline, which
feeds a JSON-schema-constrained LLM, whose output is deterministically enriched and pushed to
real-world tools (email/calendar) and a separate streaming chat.* Each layer removes one class
of error: wrong routing → grounding gaps → unstructured output → dead-end advice.

---

## 5. End-to-end runtime flows

### 5.1 Intake start (session creation + dynamic questions)

```mermaid
sequenceDiagram
    participant U as User
    participant P as app/page.tsx
    participant S as /api/intake/start
    participant I as initSession
    participant D as detectScenario
    participant Q as generateIntakeQuestions
    participant O as OpenAI
    U->>P: enter prompt / pick template
    P->>S: POST {prompt, templateId?}
    S->>I: initSession(prompt, templatePlan?)
    I->>D: detectScenario({prompt})
    D-->>I: ScenarioDefinition | undefined
    I->>Q: generateIntakeQuestions(prompt, defaults, scenario)
    Q->>Q: base + scenario-specific questions
    Q->>O: 2-3 dynamic follow-ups (json_schema)
    O-->>Q: questions[]
    Q-->>I: merged questions
    I-->>S: session (status=collecting, in-memory)
    S-->>P: {sessionId, questions, defaultAnswers}
    P->>U: render QuestionFlow
```

### 5.2 Plan generation (the heart — retrieval → synthesis → enrichment)

```mermaid
flowchart TD
    A[POST /api/intake/complete sessionId + answers] --> B{templatePlan present?}
    B -->|yes| B1[clone template plan, hydrate userContext] --> Z[return plan]
    B -->|no| C[detectScenario on prompt+answers]
    C --> D[buildPlan session]
    D --> E[searchWeaviateFirst]
    E --> F{curated sources found?}
    F -->|yes scenario match or similarity>=threshold| H[sources]
    F -->|no| G[generateSearchQueries -> googleSearch -> toGovFirst -> firecrawlScrape]
    G --> H
    H --> I{any sources at all?}
    I -->|no| ERR[throw -> needs_human fallback plan]
    I -->|yes| J[synthesizePlan: gpt-4o + json_schema + scenario prompt overrides]
    J --> K[enrichStep: attach sources by category, inject known deadlines]
    K --> L[hydrate sources, build AgentPlan]
    L --> Z[return AgentPlan -> Dashboard]
```

Key anchors: `orchestrator.ts:483` (`buildPlan`), `:431` (`searchWeaviateFirst`),
`:122` (`buildSourceSet` web fallback), `:164` (`synthesizePlan`), `:504` (`enrichStep`).

### 5.3 Offline data-ingestion / population pipeline (`npm run populate-db`)

```mermaid
flowchart TD
    A[scripts/populate-database.ts] --> B[scrapeAllScenarios]
    B --> C[weaviate.initializeSchema idempotent + auto-add props]
    B --> D[for each SCENARIO_DEFINITION]
    D --> E[scrapeScenario]
    E --> F[officialSites -> firecrawlScrape]
    E --> G[searchQueries -> googleSearch -> firecrawlScrape]
    F --> H[splitMarkdownIntoSections, chunkSection 250-1800 chars]
    G --> H
    H --> I[createSourcesFromDocument: regex extract forms/fees/processingTime/officeHours + categorizeContent]
    I --> J[ImmigrationSource per chunk]
    J --> K[weaviate.addSourcesBatch, auto-embed via text2vec-openai]
    K --> L[(Weaviate ImmigrationSource class)]
```

Anchors: `lib/data/immigration-scraper.ts` (`scrapeScenario:128`, `chunkSection:50`,
`categorizeContent:221`, regex extractors `:265-308`). Verify with `npm run check-db`.

### 5.4 Streaming chat (separate from the planning pipeline)

```mermaid
sequenceDiagram
    participant C as ChatPanel.tsx
    participant E as supabase/functions/chat-assistant
    participant G as Lovable AI gateway (Gemini 2.5 Flash)
    C->>E: POST {messages} (Bearer anon key)
    E->>G: chat/completions stream=true + system persona
    G-->>E: SSE chunks (choices[].delta.content)
    E-->>C: passthrough text/event-stream
    C->>C: parse "data:" lines, accumulate, tidyText/trimToSentence
    C->>C: render react-markdown + remark-gfm
```

Note the **two different LLM providers**: planning uses **OpenAI gpt-4o**; chat uses
**Gemini via Lovable gateway**. Anchors: `ChatPanel.tsx:87-204`,
`supabase/functions/chat-assistant/index.ts:21-40`.

### 5.5 Export flows

- **Email:** `StepDetails` → `POST /api/email-report {plan, userEmail}` →
  `smtpEmailClient.sendEmail()` (Nodemailer) with an inline-CSS HTML report
  (`smtp-email.ts:133-259`, XSS-escaped). *Gate22 MCP path exists but is NOT wired into this
  route* (§10).
- **Calendar:** `StepDetails` → `POST /api/calendar-events {plan}` →
  `createEventsFromPlan()` returns **Google Calendar `render?` deep-link URLs** (no OAuth, TZ
  hardcoded `America/New_York`) (`calendar.ts:62-101`, `:106`).

---

## 6. Domain data model (the cross-layer contract)

The single most reusable asset for ReloPass. Defined in `lib/types.ts`.

```mermaid
classDiagram
    class AgentPlan {
      sessionId
      userContext
      planSummary
      workstreams
      checklist
      timeline
      sources
      hitl
    }
    class Workstream { id; title; icon; progress; steps; successRate }
    class Step { id; name; status; description; priority; deadline; estimatedTime; confidenceScore; instructions; documentRequired; sources; officeAddress }
    class Source { id; title; url; type; excerpt; fees; processingTime; formNumbers; officialWebsite; officeHours; scenarioId }
    class UserContext { visaType; deadline; currentStatus; location; initialPrompt }
    class PlanSummary { headline; overview; keyMetrics }
    class ChecklistItem { id; label; status; relatedStepId; sourceId }
    class TimelineItem { id; title; description; dueDate; sourceId }
    AgentPlan --> Workstream
    AgentPlan --> Source
    AgentPlan --> ChecklistItem
    AgentPlan --> TimelineItem
    Workstream --> Step
    Step --> Source
```

Related contracts:
- **`ImmigrationSource`** (`weaviate.ts:7-24`) — the *storage/retrieval* shape (scenarioId,
  countryFrom/To, visaType, category, fees, processingTime, formNumbers, officeHours,
  certainty). Distinct from the *presentation* `Source` shape above — there is an implicit
  mapping in `orchestrator.searchWeaviateFirst` (`:460-472`).
- **`IntakeQuestion`** (`intake/types.ts`) — `{id,type(text|radio|date|select),question,options?,required?}`.
- **`IntakeSession`** (`session-store.ts:8-22`) — the in-memory per-user state envelope.
- **`ScenarioDefinition`** (`scenario-config.ts:1-14`) — corridor config (keywords, aliases,
  searchQueries, officialSites, intakeFocus).

**Reuse note:** the `AgentPlan` graph is domain-agnostic enough that a relocation plan
(housing, tax registration, healthcare, schooling) maps onto `workstreams→steps` cleanly. The
*only* immigration-specific leakage is field naming inside `UserContext` (`visaType`) and some
`Step` fields (`officeAddress`, `documentRequired`).

---

## 7. Component-by-component breakdown (roles)

### 7.1 Backend orchestration (`lib/`)
| File | Role | Key anchors |
|---|---|---|
| `intake/orchestrator.ts` | **The brain.** Weaviate-first retrieval, web fallback, gpt-4o synthesis w/ per-scenario prompt overrides, heuristic enrichment, final `AgentPlan` assembly | `buildPlan:483`, `synthesizePlan:164`, `enrichStep:504` |
| `ai/weaviate.ts` | Vector client: schema init/auto-migrate, batch insert, `searchSimilar` (nearText+certainty threshold), `searchByScenario` (where-filter) | `searchSimilar:275`, `searchByScenario:298` |
| `data/immigration-scraper.ts` | Ingestion: markdown→sections→chunks, regex metadata extraction, heuristic categorization | `scrapeScenario:128`, `categorizeContent:221` |
| `data/scenario-config.ts` | 5 corridor definitions + weighted token-scoring detector (threshold ≥4) | `detectScenario:269` |
| `intake/questions.ts` | Base + scenario-specific + 2-3 gpt-4o dynamic follow-ups (json_schema) | `generateIntakeQuestions:187` |
| `intake/session-store.ts` | **In-memory `Map`** session store w/ `globalThis` hot-reload survival; `initSession` | `:25`, `:62`, `:68` |
| `ai/openai.ts` | Lazy singleton OpenAI client + `safeParseJson` | `getOpenAI:5` |
| `ai/firecrawl.ts` | Scrape→markdown w/ 4× retry, 429 + 5xx exp-backoff + jitter | `firecrawlScrape`, `MAX_RETRIES:31` |
| `ai/google-search.ts` | Custom Search wrapper; **fails silently → `[]`** | `googleSearch` |
| `templates/index.ts` + `mockData.ts` | One pre-baked plan (`h1b-document-kit` = `MOCK_PLAN`) used for instant-load template card | — |

### 7.2 API routes (`app/api/`)
| Route | Method | Role | Status |
|---|---|---|---|
| `intake/start` | POST | create session + questions | ✅ |
| `intake/complete` | POST | orchestrate plan; template short-circuit; needs_human fallback | ✅ (HITL disabled) |
| `email-report` | POST | SMTP email of plan | ✅ (SMTP only) |
| `calendar-events` | POST | Google Calendar deep-links | ⚠️ demo URLs, no OAuth |
| `templates`, `templates/[id]` | GET | list / fetch template | ✅ |
| `test-gate22`, `debug-gate22` | GET | MCP connection diagnostics | 🔧 dev-only; **leaks gateway URL in responses** |

### 7.3 Integrations (`lib/integrations/`)
- `smtp-email.ts` — **active** email path; Nodemailer; HTML report builder w/ `escapeHtml`.
- `gate22-email.ts` — full **MCP (JSON-RPC 2.0)** client to ACI.dev gateway: `initialize` →
  `mcp-session-id` → `SEARCH_TOOLS` → `EXECUTE_TOOL: GMAIL__SEND_EMAIL`. **Built but not
  invoked by any route** — only by the test/debug endpoints. Resets session every send.
- `calendar.ts` — demo deep-link generator; OAuth scaffolding present but unused.

### 7.4 Edge function
- `supabase/functions/chat-assistant/index.ts` — Deno SSE proxy to Lovable gateway (Gemini),
  keeps `LOVABLE_API_KEY` server-side, handles 429/402, tight markdown system persona.

### 7.5 Frontend (`app/`, `components/`, `hooks/`)
| Area | File | Role |
|---|---|---|
| Root state machine | `app/page.tsx` | `view: landing|intake|loading|dashboard`; orchestrates start→complete calls; staged loading UX |
| Providers | `app/providers.tsx` | React Query + Radix Tooltip + dual toasters (Radix + Sonner) |
| Intake wizard | `components/onboarding/QuestionFlow.tsx` | renders 5 question types, progress bar, answer persistence, back/next |
| Dashboard shell | `components/dashboard/DashboardRoot.tsx` | resizable 3-pane (sidebar/main/chat), mobile Sheet fallback, progress recompute, HITL banner |
| Sidebar | `DashboardSidebar.tsx` + `WorkstreamCard.tsx` | workstream list w/ SVG progress rings + per-step dots |
| Step detail | `StepDetails.tsx` (~830 lines) | the dense feature view: instruction accordion w/ per-instruction status, source dossier cards, fees/processing chips, office map link, email+calendar dialogs, text-selection "Ask Further" |
| Chat | `ChatPanel.tsx` | SSE consumption, `tidyText`/`trimToSentence` cleanup, markdown render, auto-trigger from selection |
| Context header | `shared/SecondaryHeader.tsx` | removable context pills (visaType/deadline/status/location) |
| Hooks | `useTextSelection.tsx`, `use-mobile.tsx`, `use-toast.ts` | selection→chat bridge, responsive breakpoint, toast reducer |

**Render map:** `AgentPlan.workstreams`→sidebar/cards; `.planSummary.headline`→SecondaryHeader;
`.userContext`→context pills; `Step.instructions/sources`→StepDetails accordion;
`.timeline`→calendar export; `.checklist`→**not currently rendered**; `.hitl`→banner.

---

## 8. The "secret sauce" — grounding & safety mechanisms (reuse-priority)

1. **Two-tier retrieval w/ certainty threshold** — curated `searchByScenario` (exact) →
   `searchSimilar` (≥0.6–0.75 certainty) → web fallback (`orchestrator.ts:431-481`).
2. **Gov-first reranking** (`toGovFirst:62`) + `official|guide` typing of every source.
3. **Schema-locked output** — `response_format.json_schema`, `temperature:0` on every call.
4. **Deterministic enrichment** — code injects sources + statutory deadlines post-LLM
   (`enrichStep:504-543`).
5. **Fail-closed** — zero sources ⇒ `throw` ⇒ honest needs_human plan, never a hallucination.
6. **Per-scenario prompt overrides** — hard legal rules (e.g., "28-day AAT deadline, no
   extension"; "Anmeldung within 14 days") injected into the system prompt by scenario id
   (`orchestrator.ts:216-244`).
7. **HTML escaping** in email rendering to prevent injection (`smtp-email.ts` / `gate22-email.ts`).

---

## 9. Configuration & environment matrix

| Variable | Used by | Required? | Failure mode if missing |
|---|---|---|---|
| `OPENAI_API_KEY` | openai, weaviate, questions, orchestrator | **Core** | hard error (synthesis), or degraded base questions |
| `WEAVIATE_URL`, `WEAVIATE_API_KEY` | weaviate | **Core** (curated tier) | constructor throws |
| `FIRECRAWL_API_KEY` (+ `FIRECRAWL_BASE_URL`) | firecrawl | Web fallback | scrape returns null silently |
| `GOOGLE_SEARCH_API_KEY`, `GOOGLE_SEARCH_ENGINE_ID` | google-search | Web fallback | returns `[]` silently |
| `SMTP_HOST/PORT/USER/PASS` | smtp-email | Email | runtime throw on send |
| `GATE22_MCP_URL` | gate22-email, test/debug routes | Optional (unwired) | MCP path unusable |
| `GOOGLE_CALENDAR_CLIENT_ID/SECRET/REDIRECT_URI` | calendar | Optional (demo) | OAuth path unusable (URLs still work) |
| `NEXT_PUBLIC_SUPABASE_URL`, `NEXT_PUBLIC_SUPABASE_ANON_KEY` | ChatPanel, supabase client | Chat | chat fails |
| `LOVABLE_API_KEY` | edge fn (Supabase env, not repo) | Chat | edge fn 500s |
| `VITE_SUPABASE_URL`, `VITE_SUPABASE_PUBLISHABLE_KEY` | `integrations/supabase/client.ts` | **stale** | leftover from Vite era (§10) |

**Config oddity worth flagging to agents:** the Supabase *client* reads `VITE_*` vars while the
*chat* reads `NEXT_PUBLIC_*` vars — a split-brain artifact of the migration.

---

## 10. Technical debt, known issues & migration cruft (code = ground truth)

> The READMEs claim "production-ready for core features." The code says otherwise for anything
> multi-user. Treat the following as authoritative.

**Architectural / blocking for production**
1. **Sessions are an in-memory `Map`** (`session-store.ts:25`) — dies on cold start, no
   cross-instance sharing. #1 thing to replace (Postgres/Redis).
2. **Supabase is effectively a stub** — `integrations/supabase/types.ts` has *zero* tables
   (`Tables: {[_ in never]: never}`); client is auth-only and unused in the data path. The real
   datastore is **Weaviate + memory**. (Despite README listing Supabase as "serverless proxy" —
   that's only the chat edge fn.)
3. **No auth, no rate limiting, no caching, no observability** (sprint notes `2amREADME:149-169`).
4. **Calendar = demo URLs only**, no OAuth; TZ hardcoded `America/New_York` (`calendar.ts:106`).
5. **Gate22 MCP email built but unwired** — no route selects it; SMTP is the only live path.
   No SMTP↔MCP fallback strategy.

**Migration cruft (delete candidates — confirm before removing)**
6. `vite.config.ts` — orphaned; alias `@→./src` (Next.js uses root), port 8080, `lovable-tagger`.
7. `index.html` — stale SPA entry referencing `/src/main.tsx` (Next.js ignores it).
8. `components.json` references `src/index.css` (doesn't exist in Next.js tree).
9. `lovable-tagger` devDep unused at build.

**Correctness / robustness**
10. `checklist` data is produced but **never rendered** in the dashboard.
11. Silent-failure surfaces: Google Search & Firecrawl swallow errors → user sees a thinner
    plan with no signal.
12. `test-gate22` / `debug-gate22` **echo the gateway URL** in responses (info leak; remove or
    guard before any deploy).
13. Prompts are hardcoded inline (no versioning / eval harness) — quality is prompt-fragile.
14. Two LLM providers (OpenAI for plans, Gemini for chat) → two billing/keys/failure domains.

---

## 11. Reuse assessment for ReloPass (the decision matrix)

Verdict legend: 🟢 reuse-as-pattern (steal the idea/shape) · 🔵 adapt code (port w/ edits) ·
🟡 rebuild (good idea, weak impl) · 🔴 avoid / leave behind.

| Element | Verdict | Rationale for ReloPass |
|---|---|---|
| Retrieve-only + fail-closed principle | 🟢 | Core trust property for any relocation advisor. Adopt wholesale. |
| Two-tier curated→web retrieval | 🟢🔵 | Pattern is excellent; `orchestrator` code is portable but coupled to immigration scenario ids. |
| Scenario-as-config | 🟢🔵 | Map to **relocation corridors** (origin→dest × type). Detector is a heuristic — fine to start, plan to upgrade to embeddings. |
| `AgentPlan` type graph | 🔵 | Strong, near domain-agnostic. Rename `visaType`/`officeAddress`; otherwise reuse. |
| JSON-schema-locked synthesis | 🟢🔵 | Keep the technique; **consider Claude (Opus/Sonnet) instead of gpt-4o** for grounded, no-hallucination synthesis. |
| Deterministic enrichment guardrail | 🟢 | Keep statutory facts in code/config; merge post-LLM. |
| Weaviate client + ingestion/chunking | 🔵 | Solid, reusable; revisit chunk sizes & regex extractors for relocation content. |
| Intake wizard + dynamic questions | 🔵 | Reusable; scenario-specific question banks are the valuable part. |
| StepDetails dossier UI | 🔵 | Rich and reusable; large/dense — refactor while porting. |
| Streaming chat (edge SSE) | 🔵 | Pattern good; swap Lovable/Gemini for your provider; keep keys server-side. |
| MCP email client | 🟢🔵 | The MCP *pattern* is the future-proof bit (any tool/action). You already have live Gmail/Calendar/Notion/Supabase MCP servers in this environment. |
| SMTP email + HTML report | 🔵 | Works; keep as fallback path. |
| Calendar (deep-link) | 🟡 | Replace with real OAuth/MCP event creation; fix hardcoded TZ. |
| In-memory session store | 🔴 | Do not reuse. Back with Postgres/Supabase from day one. |
| Supabase stub / `VITE_*` split | 🔴 | Leave behind; design a real schema (see §12). |
| Vite/index.html/lovable-tagger cruft | 🔴 | Do not carry over. |
| test/debug-gate22 routes | 🔴 | Don't port (info leak); rebuild as guarded health checks if needed. |

---

## 12. Capability gap map (what ReloPass must add beyond BureauAI)

```mermaid
flowchart LR
    subgraph Have["BureauAI provides"]
        H1[Retrieve-only RAG]
        H2[Scenario config]
        H3[Structured plan + UI]
        H4[Email/Calendar export]
        H5[Streaming chat]
    end
    subgraph Missing["ReloPass must build"]
        M1[Persistent sessions + plan history]
        M2[Auth / accounts / saved progress]
        M3[Rate limiting + cost caps]
        M4[Caching of scenarios/scrapes]
        M5[Observability / error monitoring]
        M6[Real calendar OAuth or MCP]
        M7[Prompt versioning + eval harness]
        M8[Multi-tenant data model in Postgres]
    end
    Have --> Missing
```

Suggested persistence target (replaces stub): Supabase Postgres tables for
`sessions`, `plans`, `plan_versions`, `sources_cache`, `users` — the client is already wired,
only the schema is missing.

---

## 13. Key file index (navigation map for agents)

```
app/
  page.tsx                         # view state machine (landing->intake->loading->dashboard)
  providers.tsx, layout.tsx        # RQ + tooltip + toasters; root layout
  api/intake/start|complete        # session + plan endpoints
  api/email-report, calendar-events, templates(/[id]), (test|debug)-gate22
lib/
  intake/orchestrator.ts           # * retrieval + synthesis + enrichment (buildPlan)
  intake/questions.ts              # dynamic intake question generation
  intake/session-store.ts          # in-memory sessions (* replace for prod)
  intake/options.ts, types.ts      # country/status option banks; IntakeQuestion
  data/scenario-config.ts          # * corridor definitions + detectScenario
  data/immigration-scraper.ts      # ingestion: chunk + extract + categorize
  ai/weaviate.ts                   # vector client + schema + search
  ai/openai.ts, firecrawl.ts, google-search.ts
  integrations/smtp-email.ts       # active email
  integrations/gate22-email.ts     # MCP email (unwired)
  integrations/calendar.ts         # demo calendar URLs
  types.ts                         # * AgentPlan domain model
  templates/index.ts, mockData.ts  # template + MOCK_PLAN (h1b)
components/
  onboarding/QuestionFlow.tsx
  dashboard/DashboardRoot.tsx, DashboardSidebar.tsx, WorkstreamCard.tsx,
            StepDetails.tsx (* dense), ChatPanel.tsx
  shared/Header.tsx, SecondaryHeader.tsx ; landing/LandingHeader.tsx
hooks/ useTextSelection.tsx, use-mobile.tsx, use-toast.ts
supabase/functions/chat-assistant/index.ts   # Deno SSE proxy (Gemini)
scripts/ populate-database.ts, populate-scenario.ts, check-database.ts
docs/ README.md + 11pm/2am/5amREADME.md (sprint history)
cruft/ vite.config.ts, index.html, components.json(src refs), lovable-tagger
```

---

## 14. Open questions / things to verify in the round-2 critique

1. **Provider strategy:** confirm whether ReloPass should standardize on Claude for synthesis
   (recommended) vs. keep OpenAI/Gemini split. Affects §3/§8 reuse calls.
2. **Persistence target:** Supabase Postgres vs. another store for sessions/plans (§12).
3. **Scenario scope for ReloPass:** which relocation corridors/types are in scope? Drives the
   scenario-config redesign (§2.2, §11).
4. **Checklist rendering:** is the unrendered `checklist` a deliberate cut or a bug to restore?
5. **MCP vs SMTP/OAuth:** given live MCP servers in this environment, should ReloPass go
   MCP-first for email+calendar rather than porting SMTP/deep-link code?
6. **Scope of reuse:** does the user want a *fork-and-adapt* of this repo, or a *clean rebuild*
   that borrows only patterns? (§11 verdicts shift accordingly.)
7. **`zod` usage:** declared but light — confirm whether to make schema validation first-class
   in ReloPass (recommended for the LLM-output boundary).
8. **Confirm cruft deletion** is safe (no hidden runtime dependency on `index.html`/Vite alias)
   before any cleanup task is generated.

---

### Appendix A — Numbers at a glance
- LLM calls per plan: up to 3 (query-gen + dynamic-questions + synthesis); all `temperature:0`.
- Retrieval: Weaviate limit 12–24; web fallback max 5 sources; certainty threshold 0.6–0.75.
- Chunking: 250–1800 chars/section. Reported plan latency: ~20–30s (scrape+synthesis).
- Scenarios defined: 5 (PH→DE nurse, AU 482 AAT appeal, US→AU, BR→DE, US→UK).
- Scenario detector: weighted token scoring, match threshold ≥4.

---

> **Appendices B–E below are the full, unabridged analysis** that the executive report
> (§1–14) was synthesized from. They are preserved here so every finding is in one file.
> B = frontend deep-dive · C = data/retrieval/type-system deep-dive ·
> D = routes/integrations/config/history deep-dive · E = sprint history & key code excerpts.

---

## Appendix B — Frontend / UI layer (full deep-dive)

### B.1 Root layout & providers
- `app/layout.tsx` — Next.js 14 root layout; wraps all pages in `<Providers>`; meta/OpenGraph
  (title "Bureaucracy Navigator").
- `app/providers.tsx` — client provider stack: `QueryClientProvider` (`@tanstack/react-query`
  v5, single `QueryClient` via `useState`), Radix `TooltipProvider`, **dual** toasters
  (`<Toaster/>` Radix + `<Sonner/>`).
- `app/globals.css` — Tailwind + CSS vars. `--primary: 0 0% 10%` (near-black),
  `--accent-orange: 15 100% 60%`, `--radius: 0.875rem`. Fonts: Instrument Sans (headings),
  Inter (body), Crimson Pro (serif). Sidebar + shadow utilities.

### B.2 Root page & view-state machine — `app/page.tsx` (HomePage)
State:
```ts
const [view, setView] = useState<"landing"|"intake"|"loading"|"dashboard">("landing");
const [loadingStage, setLoadingStage] = useState<"preparing"|"processing"|"generating">("preparing");
const [sessionId, setSessionId] = useState<string|null>(null);
const [questions, setQuestions] = useState<IntakeQuestion[]>([]);
const [defaultAnswers, setDefaultAnswers] = useState<Record<string,string>>({});
const [plan, setPlan] = useState<AgentPlan|null>(null);
const [error, setError] = useState<string|null>(null);
const [input, setInput] = useState("");
```
Flow: Landing (hero + textarea + template carousel) → `POST /api/intake/start {prompt,templateId?}`
→ `{sessionId, questions, defaultAnswers}` (soft 800ms transition) → intake questions →
`POST /api/intake/complete {sessionId, answers}` (simulated stage progression
preparing→processing(2s)→generating) → `<Dashboard plan={plan}/>`.
Template cards (lines ~15–60): pre-filled tiles (H-1B document kit, 482 AAT appeal, PH nurse→Berlin)
with lucide icons; `handleTemplateClick → handleStart(prompt, templateId)`.

### B.3 Intake wizard — `components/onboarding/QuestionFlow.tsx`
- 5 question types: `text`, `radio`, `select`, `date`, plus fallback set if none provided.
- Options from `COUNTRY_OPTIONS`, `IMMIGRATION_STATUS_OPTIONS`.
- Radix `<Progress>` bar = `(currentQuestion+1)/total*100`.
- `date` type uses Popover + Calendar (`react-day-picker`, `date-fns`).
- Answers persisted in `answers` keyed by `question.id`, seeded from `defaultAnswers`.
- `handleNext` → on last question `onComplete({...answers, initialPrompt})`; `handleBackClick`
  → back or `onBack?.()` to landing. Fixed top context box shows prompt + answered pills.

### B.4 Dashboard shell — `components/dashboard/DashboardRoot.tsx`
State: `workstreams`, `selectedWorkstream`, `selectedStep`, `context`, `sidebarOpen`,
`chatOpen`, `chatQuery`.
Layout: `react-resizable-panels` 3-pane (sidebar 20% [15–30], center 55–80%, chat 25% [20–40]
when open) with 1px `PanelResizeHandle`. Mobile: `<Sheet>` sidebar + absolute chat overlay
(`w-[85vw] max-w-sm`). Handlers: `handleSelectWorkstream` (auto-selects first in-progress/pending
step), `handleAskFurther` (opens chat with selection query), `handleStepStatusUpdate` (recomputes
workstream progress from completed-task ratio). HITL amber banner when `plan.hitl?.required`.

### B.5 Sidebar & workstream cards
- `DashboardSidebar.tsx` — left panel wrapper, "WORKSTREAMS" heading,
  `hsl(var(--sidebar-background))`.
- `WorkstreamCard.tsx` — SVG circular progress (animated `strokeDashoffset`, center % text),
  dynamic `LucideIcons[workstream.icon]` (fallback `FileText`), per-step progress dots (filled if
  `status==='complete'`), selected vs unselected styling.

### B.6 Step detail — `components/dashboard/StepDetails.tsx` (~830 lines, densest component)
Props: `{step, workstream?, plan?, onAskFurther?, onStepStatusUpdate?}`.
Sections:
1. Header — workstream title, description, deadline/estimated-time pills (Calendar/Clock icons).
2. Instructions accordion (Radix `Accordion type="single" collapsible`): numbered badge +
   instruction text + status dropdown (`incomplete|pending|complete`, color via `getStatusColor`),
   content = summary box (scenario badge via `SCENARIO_BADGE_CLASSES`, summary from
   `step.description`→source excerpt), highlight chips (fees/processingTime/formNumbers/officeHours
   aggregated across sources), website link pills, source dossier cards (title link, excerpt,
   type badge, metadata chips), office address w/ Google Maps link.
3. Action buttons — **Calendar** (dialog → generates events for main deadline + step deadlines +
   timeline items → opens Google Calendar URLs), **Email Report** (dialog → `POST /api/email-report`),
   **Mark Complete** (disabled until all instructions complete).
4. Text-selection popover — `useTextSelection()` shows "Ask Further" at cursor →
   `onAskFurther(selectedText)` opens chat.
State: `completionStatus`, `emailStatus(idle|sending|sent|error)`, `userEmail`,
`calendarStatus(idle|generating|success|error)`.

### B.7 Chat — `components/dashboard/ChatPanel.tsx`
Props `{isOpen, onClose, initialQuery?}`. Streams from
`${NEXT_PUBLIC_SUPABASE_URL}/functions/v1/chat-assistant` (Bearer `NEXT_PUBLIC_SUPABASE_ANON_KEY`),
body `{messages:[...history, userMessage]}`. SSE: `response.body.getReader()` → `TextDecoder` →
parse `data:` lines → `parsed.choices[0].delta.content` accumulate → live `setMessages`.
Post-process: `tidyText` (dedupe headers, collapse blanks, strip "ask burt"/"bureau ai" echoes),
`trimToSentence`. Render user (right/dark) vs assistant (left/muted, `react-markdown`+`remark-gfm`),
`Loader2` spinner, textarea Enter-to-send. `useEffect` auto-sends `initialQuery` when panel opens
with empty history (text-selection bridge).

### B.8 Shared headers & hooks
- `shared/SecondaryHeader.tsx` — sticky `top-14`, prompt summary + removable context pills
  (visaType/deadline/currentStatus/location) each with X button + `onRemoveContext`.
- `shared/Header.tsx` — dashboard sticky header (logo, settings/user icons).
- `landing/LandingHeader.tsx` — fixed transparent header (logo, nav links, login/signup).
- `hooks/use-toast.ts` — reducer-based toast (`TOAST_LIMIT=1`, long remove delay).
- `hooks/useTextSelection.tsx` — `selectionchange` listener → `{selectedText, position,
  clearSelection}`; position from bounding rect; powers StepDetails "Ask Further".
- `hooks/use-mobile.tsx` — `useIsMobile()` via `matchMedia` @768px.

### B.9 UI stack
shadcn/ui (Button, Card, Input, Textarea, Badge, RadioGroup, Select, Checkbox, Switch, Calendar,
Accordion, Tabs, Collapsible, Sheet, Dialog, Drawer, DropdownMenu, ContextMenu, Avatar, Progress,
Skeleton, Alert, HoverCard, Tooltip, Table, Carousel/embla, Resizable, Command/cmdk) over Radix
primitives. Icons: `lucide-react` (primary), `@phosphor-icons/react` (light). Styling: Tailwind +
`@tailwindcss/typography`, `class-variance-authority`, `tailwind-merge` (`cn()`),
`tailwindcss-animate`. Markdown: `react-markdown` + `remark-gfm`. Also Sonner, `date-fns`,
`react-day-picker`, `recharts` (present, not visibly used), `vaul`.

### B.10 Client → server data flow
1. `POST /api/intake/start` `{prompt, templateId?}` → `{sessionId, questions, defaultAnswers?}`.
2. `POST /api/intake/complete` `{sessionId, answers}` → `{status, plan}` (HITL fallback on error).
3. `POST /api/email-report` `{plan, userEmail}` → `{message, recipient}` (SMTP/nodemailer).
4. `POST /api/calendar-events` `{plan}` → `{message, events, totalEvents}` (Google Calendar URLs).
5. Edge `/functions/v1/chat-assistant` `{messages}` → SSE stream.
State: component-local `useState` + React Query provider; backend in-memory session Map.

### B.11 Component hierarchy
```
app/page.tsx (HomePage)
├── landing/LandingHeader.tsx
├── onboarding/QuestionFlow.tsx
├── ui/loading-animation.tsx
└── dashboard/DashboardRoot.tsx (Dashboard)
    ├── shared/Header.tsx
    ├── shared/SecondaryHeader.tsx
    ├── dashboard/DashboardSidebar.tsx → WorkstreamCard.tsx
    ├── dashboard/StepDetails.tsx (useTextSelection, accordion/dialog/dropdown/popover)
    └── dashboard/ChatPanel.tsx (scroll-area, textarea, react-markdown+remark-gfm)
```

---

## Appendix C — Data ingestion, retrieval & type system (full deep-dive)

### C.1 Scraping layer
- **`lib/ai/firecrawl.ts`** — `firecrawlScrape(url, attempt=1): Promise<ExtractedDocument|null>`.
  `ExtractedDocument = {title?, url, markdown?, html?}`. Base `FIRECRAWL_BASE_URL`
  (default `https://api.firecrawl.dev`), Bearer `FIRECRAWL_API_KEY`, `POST /v1/scrape
  {url, formats:["markdown"]}`. Retries: `MAX_RETRIES=4`, base `1500ms`; 429 → parse
  `retry after Xs`; 5xx → exp-backoff + jitter; returns `null` if no key/parse fail.
- **`lib/ai/google-search.ts`** — `googleSearch(query, limit=10): Promise<SearchResult[]>`.
  `SearchResult = {title, url, snippet?}`. Google Custom Search v1 (`GOOGLE_SEARCH_API_KEY` +
  `GOOGLE_SEARCH_ENGINE_ID`), max 10/req, **returns `[]` on error/missing creds (silent)**.

### C.2 Ingestion orchestrator — `lib/data/immigration-scraper.ts` (`ImmigrationScraper`)
- `splitMarkdownIntoSections` — regex `/^#{2,4}\s+(.*)/` → `{heading, body}[]`, default "Overview".
- `chunkSection` — paragraph (double-newline) greedy packing; `MAX=1800`, `MIN=250` chars.
- `createSourcesFromDocument` — one `ImmigrationSource` per chunk; `crypto.randomUUID()`;
  title = chunk heading + doc title; metadata extraction (see below); `categorizeContent`.
- `categorizeContent` — regex-based label: `tribunal_process|deadlines|evidence|case_law|
  legal_arguments|fees|processing_times|requirements|application_process|general`.
- Metadata extractors: `extractOfficialWebsite` (protocol+hostname), `extractFormNumbers`
  (`/Form\s+([A-Z0-9-]+)/gi`), `extractFees` (`/\$[\d,]+(?:\.\d{2})?/gi`, first 5),
  `extractProcessingTime`, `extractOfficeHours` (day-of-week+time, first 3).
- `scrapeScenario` — loops `scenario.officialSites` (scrape→chunk→sources) then
  `scenario.searchQueries` (search→scrape→sources); `Set` dedupe; per-query try/catch.
- `scrapeAllScenarios` — loops `SCENARIO_DEFINITIONS`, init schema, batch-insert per scenario.

### C.3 Vector DB — `lib/ai/weaviate.ts` (`WeaviateClient`, singleton `weaviateClient`)
- Constructor requires `WEAVIATE_URL`, `WEAVIATE_API_KEY`, `OPENAI_API_KEY` (X-OpenAI-Api-Key
  header). Class `ImmigrationSource`, vectorizer `text2vec-openai` (model `ada`, v `002`).
- Properties: scenarioId, title, content, url, countryFrom, countryTo, visaType, category,
  officialWebsite, formNumbers(text[]), fees, processingTime, officeHours, lastUpdated(date).
- `initializeSchema` — idempotent; **auto-adds missing properties** to existing class.
- `addSource` / `addSourcesBatch` (objectsBatcher).
- `searchSimilar(query, limit=10, threshold=0.7)` — `withNearText`, filter
  `certainty >= threshold`.
- `searchByScenario(scenarioId, limit=20)` — `withWhere {path:['scenarioId'], Equal, valueText}`.
- `deleteAll` — class deleter (reset). `mapGraphResults` extracts `_additional.certainty`.

### C.4 Intake types & options
- `lib/intake/types.ts` — `QuestionType = text|radio|date|select`; `IntakeQuestion =
  {id, type, question, placeholder?, options?, helperText?, required?}`.
- `lib/intake/options.ts` — `Option {value,label}`; `COUNTRY_OPTIONS` (~195), 
  `IMMIGRATION_STATUS_OPTIONS` (~27: H-1B, F-1, L-1, green card, DACA, …).
- `lib/intake/questions.ts` — `BASE_QUESTIONS` (visaType radio, deadline date, currentStatus
  select, location select). `getScenarioSpecificQuestions` branches for USA→AU
  (australiaSponsorStatus, anzscoOccupation, skillsAssessmentStatus), BR→Berlin
  (berlinEmploymentContract, grossSalaryEur, degreeRecognitionStatus), USA→UK Graduate
  (courseCompletionNotified, brpExpiryDate, graduateDependants). `generateIntakeQuestions`
  appends 2–3 gpt-4o follow-ups (json_schema, temp 0); `getRelevantBaseQuestions` drops
  `visaType` when scenario known or prompt names a visa.

### C.5 Sessions — `lib/intake/session-store.ts`
`SessionStatus = collecting|processing|needs_human|ready|error`. `IntakeSession`
= `{id, prompt, templateId?, scenarioId?, questions, answers, status, createdAt, updatedAt,
plan?, hitlMessage?, missingFacts?, templatePlan?}`. `SessionStore` = `Map`; persisted via
`globalThis.__sessionStore` in dev. `initSession(prompt, templatePlan?)` →
detect scenario, generate questions, create session (status `collecting`).

### C.6 Domain model — `lib/types.ts` (verbatim shapes)
```ts
type VisaType = 'h1b-work'|'f1-student'|'green-card'|'b2-tourist'|'other';
type StepStatus = 'complete'|'in-progress'|'pending'|'locked';
type Priority = 'high'|'medium'|'low';
interface Source { id; title; url; publisher?; type:'official'|'lawyer-verified'|'guide';
  publishedDate?; lastVerified?; excerpt?; fees?; processingTime?; formNumbers?:string[];
  officialWebsite?; officeHours?; scenarioId?; }
interface Step { id; name; status:StepStatus; description?; priority?:Priority; deadline?;
  estimatedTime?; confidenceScore?:number; instructions?:string[]; visualGuideUrl?;
  visualCaption?; documentRequired?:boolean; sources?:Source[]; officeAddress?; }
interface Workstream { id; title; icon; progress:number; steps:Step[];
  successRate?:{successful:number; total:number}; }
interface UserContext { visaType; deadline; currentStatus; location; initialPrompt; }
interface ChecklistItem { id; label; status:StepStatus; notes?; relatedStepId?; sourceId?; }
interface TimelineItem { id; title; description?; dueDate; sourceId?; }
interface PlanSummary { headline; overview:string[]; keyMetrics?:{label;value}[]; }
interface AgentPlan { sessionId; userContext:UserContext; planSummary:PlanSummary;
  workstreams:Workstream[]; checklist:ChecklistItem[]; timeline:TimelineItem[];
  sources:Source[]; hitl?:{required:boolean; message; missingFacts?:string[]}; }
```

### C.7 Templates & mock data
- `lib/templates/index.ts` — `TemplateSummary {id,title,description,icon,suggestedPrompt}`;
  `TemplateDefinition extends TemplateSummary {plan:AgentPlan}`. **Only one template**:
  `h1b-document-kit` → `MOCK_PLAN`. `listTemplates()`, `getTemplatePlan(id)`.
- `lib/mockData.ts` — `MOCK_PLAN` = full reference `AgentPlan` (sessionId `template-h1b`,
  H-1B Specialty Occupation; workstreams doc-prep/form-filling/appointment/arrival;
  keyMetrics fees $710–$960, 3–6 months, premium $1,805; checklist/timeline/sources;
  `hitl.required=false`).

### C.8 Supabase reality check
- `integrations/supabase/types.ts` — **auto-generated stub, ZERO tables**
  (`Tables: {[_ in never]: never}`). Supabase is NOT the datastore.
- `integrations/supabase/client.ts` — `createClient<Database>(VITE_SUPABASE_URL,
  VITE_SUPABASE_PUBLISHABLE_KEY, {auth:{storage:localStorage, persistSession:true,
  autoRefreshToken:true}})` — auth-only, **unused in the data pipeline**, reads `VITE_*` vars.

### C.9 Population scripts (`tsx`)
- `scripts/populate-database.ts` → `scrapeAllScenarios()` (`npm run populate-db`).
- `scripts/populate-scenario.ts` → single scenario by CLI arg / `SCENARIO_ID`
  (`npm run populate-scenario -- <id>`).
- `scripts/check-database.ts` → `searchSimilar('immigration visa work', 50, 0.1)`, groups by
  `countryFrom→countryTo (visaType)`, category distribution, sample sources (`npm run check-db`).

### C.10 Critical observations (data layer)
Automated ingestion (no manual curation step); Weaviate replaces a SQL DB; scenario-first
everything; in-memory sessions lost on restart; Supabase unconfigured; certainty filtering;
regex (not learned) categorization; minimal template system; no pagination; robust Firecrawl
retry vs silent Google failure.

---

## Appendix D — Routes, integrations, config & history (full deep-dive)

### D.1 Remaining API routes
- `app/api/email-report/route.ts` — validates `{plan,userEmail}`, `generateEmailReport()` +
  `smtpEmailClient.sendEmail()`; heavy logging; throws if SMTP creds missing.
- `app/api/calendar-events/route.ts` — `{plan}` → `createEventsFromPlan()`; **demo URLs only**;
  one event for main deadline + per step deadline + per timeline item; reminders email(1d)+
  popup(30–60m); TZ hardcoded `America/New_York`.
- `app/api/templates/route.ts` — `listTemplates()`.
- `app/api/templates/[id]/route.ts` — `getTemplatePlan(params.id)`, 404 if missing.
- `app/api/test-gate22/route.ts` — `gate22EmailClient.testConnection()`, filters email tools;
  **echoes `GATE22_MCP_URL` in error response**.
- `app/api/debug-gate22/route.ts` — 3 raw tests (GET, MCP `initialize` v2024-11-05,
  `tools/list`); returns raw bodies; dev-only, no auth.

### D.2 Email integrations
- `lib/integrations/smtp-email.ts` (**primary**) — Nodemailer; constructor reads
  `SMTP_HOST/PORT/USER/PASS` (default Gmail 587 TLS); `initialize()` createTransport+verify;
  `sendEmail()` HTML+text; `htmlToText()`; `generateEmailReport()` inline-CSS HTML (header,
  overview, per-workstream action items, timeline, footer+disclaimer) w/ `escapeHtml` (XSS).
- `lib/integrations/gate22-email.ts` (**built, unwired**) — MCP JSON-RPC 2.0 to ACI.dev gateway;
  `initialize` → `mcp-session-id` header; `callMCP`; `searchTools`/`listTools` (fallback to
  `SEARCH_TOOLS`); `sendEmail` → `EXECUTE_TOOL {tool_name:'GMAIL__SEND_EMAIL', sender:'me', …}`;
  special 403 (OAuth expired) handling; resets session each send.
- **Choice logic:** none — routes import SMTP only; Gate22 reachable only via test/debug routes.

### D.3 Calendar — `lib/integrations/calendar.ts`
OAuth scaffolding (`GOOGLE_CALENDAR_CLIENT_ID/SECRET/REDIRECT_URI`, default redirect
`http://localhost:3001/...`) but `createEvent` returns `generateCalendarUrl()` deep-link
(`calendar.google.com/calendar/render?...`). `createEventsFromPlan` builds events from main
deadline + step deadlines + timeline; TZ hardcoded.

### D.4 Build/config — dual Vite+Next evidence
- `vite.config.ts` — **orphaned**: `@vitejs/plugin-react-swc`, `lovable-tagger`, alias
  `@→./src`, port 8080. Won't work with App Router.
- `index.html` — stale SPA entry `<script src="/src/main.tsx">`, Lovable og:image.
- `components.json` — shadcn config referencing `src/index.css` (absent).
- `tsconfig.json` — correct for Next (`next` plugin, `@/*→./*`).
- `tailwind.config.ts` — scans `app/**`, `components/**`; `tailwindcss-animate`.
- `.eslintrc.json` — `next/core-web-vitals`. `postcss.config.js` — tailwind+autoprefixer.
- `package.json` — `next` scripts only; `lovable-tagger` devDep unused. **Conclusion:** fully
  migrated to Next.js 14; Vite artifacts are dead weight.

### D.5 Misc root files
- `headers.txt` / `session_headers.txt` — sample Gate22 MCP response headers (uvicorn server,
  `mcp-session-id`). `init_response.txt` — sample MCP init (ACI.dev MCP Gateway v0.0.1,
  "use SEARCH_TOOLS and EXECUTE_TOOL"). `test-email.json` — sample `GMAIL__SEND_EMAIL` payload.

### D.6 Full env inventory
**Core:** `OPENAI_API_KEY`, `FIRECRAWL_API_KEY` (+`FIRECRAWL_BASE_URL`), `GOOGLE_SEARCH_API_KEY`,
`GOOGLE_SEARCH_ENGINE_ID`, `WEAVIATE_URL`, `WEAVIATE_API_KEY`.
**Email:** SMTP (`SMTP_HOST/PORT/USER/PASS`) or Gate22 (`GATE22_MCP_URL`).
**Calendar (demo):** `GOOGLE_CALENDAR_CLIENT_ID/SECRET/REDIRECT_URI`.
**Chat:** `NEXT_PUBLIC_SUPABASE_URL`, `NEXT_PUBLIC_SUPABASE_ANON_KEY`, `LOVABLE_API_KEY`
(Supabase env). **Stale:** `VITE_SUPABASE_URL`, `VITE_SUPABASE_PUBLISHABLE_KEY`.
**Misc:** `SCENARIO_ID` (script arg), `NODE_ENV` (dev session persistence).

### D.7 Consolidated technical-debt list (16 items)
Critical: (1) stale `vite.config.ts`, (2) stale `index.html`, (3) in-memory sessions,
(4) no SMTP/Gate22 switching, (5) calendar demo-only, (6) no rate limiting, (7) no caching,
(8) no auth. Medium: (9) Weaviate hard-fail on missing env, (10) lazy SMTP init,
(11) silent Google failure, (12) Firecrawl slow on rate limits. Low: (13) unused
`lovable-tagger`, (14) hardcoded TZ, (15) naive html→text, (16) prompt-fragility/no versioning.

---

## Appendix E — Sprint history & key code excerpts

### E.1 Build narrative (the three timestamped READMEs)
- **11pmREADME.md** — Vite→Next.js migration; landing→intake→dashboard; shared providers;
  H-1B template preload; agent orchestration (questions/session-store/orchestrator); chat panel
  on Next env vars; lint green. Next steps already flagged: persist sessions (Redis/Supabase),
  seed Weaviate, store plan history, more templates, add Sentry.
- **2amREADME.md** — "fully functional"; Google Search + Firecrawl pipeline hardened; GPT-4o
  structured JSON; multi-stage loading UX; noise-texture backgrounds. Critical fixes: OpenAI
  `responses.create`→`chat.completions.create`; Firecrawl search→Google+Firecrawl; session
  hot-reload global; country-specific office locations; richer prompts. Explicit "Production
  Readiness Gaps": session storage, rate limiting, caching, auth, monitoring. Metrics: session
  2–4s, plan 20–30s, questions 3–5s.
- **5amREADME.md** — Weaviate curated KB (3 personas pre-ingested); scenario-aware intake +
  Weaviate-first retrieval; dossier-style `StepDetails` (scenario badges, fees/processing chips,
  office maps); Firecrawl retry, schema auto-migrate. Flagged "next feature": Google Calendar
  OAuth. Demo prompts listed.

### E.2 Key code excerpt — gov-first reranking (`orchestrator.ts:62`)
```ts
function toGovFirst(results: SearchResult[]): SearchResult[] {
  const gov = results.filter((r) =>
    /\.(gov|gc\.ca|gov\.au|gov\.uk|gouv\.fr|admin\.ch)/i.test(r.url));
  const others = results.filter((r) => !gov.includes(r));
  return [...gov, ...others];
}
```

### E.3 Key code excerpt — retrieve-first then web fallback (`orchestrator.ts:483`)
```ts
export async function buildPlan(session: IntakeSession): Promise<AgentPlan> {
  let sources = await searchWeaviateFirst(session);        // curated tier
  if (sources.length === 0) {                              // web fallback
    const queries = await generateSearchQueries(session);
    sources = await buildSourceSet(queries);
  }
  if (sources.length === 0) throw new Error("No sources collected …"); // fail-closed
  const plan = await synthesizePlan(session, sources);     // gpt-4o json_schema
  // … enrichStep() + source hydration …
}
```

### E.4 Key code excerpt — scenario scoring (`scenario-config.ts:269`)
```ts
// +2 countryFrom, +2 countryTo, +2 per alias group, +2 per keyword; pick best if score >= 4
if (score > bestScore && score >= 4) { bestScore = score; bestScenario = scenario; }
```

### E.5 Key code excerpt — chat edge function model (`chat-assistant/index.ts:21`)
```ts
fetch("https://ai.gateway.lovable.dev/v1/chat/completions", {
  headers: { Authorization: `Bearer ${LOVABLE_API_KEY}` },
  body: JSON.stringify({ model: "google/gemini-2.5-flash", messages: [...], stream: true }),
});
```

---

*Generated as a draft knowledge artifact for the ReloPass evaluation. §1–14 are the executive
synthesis; Appendices B–E are the full underlying analysis. Refine in round-2, then treat as
canonical and/or split into per-domain briefs (retrieval, data-model, frontend, integrations).*
