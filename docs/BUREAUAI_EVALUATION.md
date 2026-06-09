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

*Generated as a draft knowledge artifact for the ReloPass evaluation. Refine in round-2, then
treat as canonical and/or split into per-domain briefs (retrieval, data-model, frontend,
integrations).*
