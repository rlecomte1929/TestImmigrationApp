# ReloPass × BureauAI — Round-2 Technical & Product Reuse Assessment

> **Companion to** `docs/BUREAUAI_EVALUATION.md` (the factual codebase map). This document is
> the **decision layer**: what to reuse, adapt, rebuild, or reject from BureauAI for ReloPass,
> assessed against ReloPass's 10 product pillars. Verdicts are opinionated and actionable.
>
> **ReloPass framing.** AI-powered global-mobility / relocation platform. Initial focus: visa &
> relocation workflows for **HR teams, SMEs, universities, and mobile employees**. Needs:
> grounded immigration guidance, document automation, case tracking, HR visibility,
> policy/benefit logic, vendor coordination, broader relocation later.
>
> **Headline conclusion (read first).** BureauAI is a **single-tenant, anonymous, demo-grade**
> app with a **production-grade *idea*** (retrieve-only grounded planning) and several
> **genuinely reusable modules** (RAG orchestrator, scenario config, `AgentPlan` contract, a
> polished intake→dashboard→citation UX). It is **not** a multi-tenant SaaS and has **zero** of
> the HR/case/document/RBAC/audit machinery ReloPass needs. **Recommendation: build a greenfield
> multi-tenant ReloPass core and *harvest* ~6–8 BureauAI modules into it** (hybrid, not a fork,
> not a from-scratch rewrite). See §I.

---

## A. Feature inventory & reuse verdicts

Verdicts: **Reuse** (port ~as-is) · **Adapt** (port w/ edits) · **Rebuild** (good idea, weak
impl) · **Reject** (don't carry over).

| # | Feature | Files / components | User value | ReloPass relevance | Verdict | Port cmplx | Key deps | Risks | Next action |
|---|---|---|---|---|---|---|---|---|---|
| 1 | Retrieve-only plan orchestration | `lib/intake/orchestrator.ts` | Grounded, cited plans; no hallucination | **Core** (pillars 1,5) | **Adapt** | High | OpenAI, Weaviate, scenario ids | Immigration-coupled; prompt-fragile | Extract pipeline; swap provider→Claude; decouple scenario ids |
| 2 | Scenario-as-config + detector | `lib/data/scenario-config.ts` | Per-journey questions/sources/prompts from data | **Core** (1,2) | **Adapt** | Med | none (pure data) | Keyword heuristic mis-routes | Re-model as relocation corridors; upgrade detector to embeddings |
| 3 | Weaviate vector client | `lib/ai/weaviate.ts` | Semantic retrieval over curated corpus | **Core** (5) | **Adapt** | Med | Weaviate, OpenAI embeds | Vendor lock; single class schema | Keep client; redesign schema; consider pgvector (see §D) |
| 4 | Ingestion / chunking / metadata | `lib/data/immigration-scraper.ts` | Builds curated corpus from official sites | **Core** (5) | **Adapt** | Med | Firecrawl, Google CSE | Regex extractors brittle | Reuse chunker; rework extractors + categories for relocation |
| 5 | Firecrawl scraper (retry/backoff) | `lib/ai/firecrawl.ts` | Robust page→markdown | High (5) | **Reuse** | Low | Firecrawl | API cost/limits | Copy ~verbatim |
| 6 | Google Custom Search wrapper | `lib/ai/google-search.ts` | Find official pages | Med (5) | **Adapt** | Low | Google CSE | **Silent `[]` on failure** | Copy; add error signaling |
| 7 | Dynamic intake question gen | `lib/intake/questions.ts` | Tailored intake, fewer dead questions | High (1,2) | **Adapt** | Med | OpenAI | Q-bank is immigration-specific | Reuse mechanism; rebuild question banks |
| 8 | `AgentPlan` domain contract | `lib/types.ts` | Renderable structured plan | **Core** (1,2) | **Adapt** | Low | none | Field naming immigration-leaky | Rename → relocation `Case`/`Roadmap` (see §C) |
| 9 | JSON-schema structured output | inline in orchestrator/questions | Deterministic, parseable LLM output | **Core** (1,2,5) | **Reuse** (technique) | Low | OpenAI schema | No runtime validation | Keep technique; add zod (see §E) |
| 10 | Deterministic enrichment guardrail | `orchestrator.ts:504` `enrichStep` | Injects statutory deadlines/sources model missed | High (1,5,6) | **Adapt** | Med | scenario data | Hardcoded per-scenario | Generalize into a rules layer |
| 11 | HITL data block | `types.ts` `hitl`, banner | Escalate when facts missing | **Core** (6) | **Rebuild** | High | none (disabled) | No workflow/queue/reviewer | Build review queue + reviewer UI + states |
| 12 | In-memory session store | `lib/intake/session-store.ts` | Per-session state | n/a | **Reject** | — | globalThis Map | Lost on cold start; single instance | Replace w/ Postgres (`cases`) |
| 13 | Template / mock plan | `lib/templates`, `lib/mockData.ts` | Instant-load demo plan | Low | **Reject** (keep pattern) | Low | — | Single H-1B mock | Replace w/ real seeded roadmaps |
| 14 | SMTP email + HTML report | `lib/integrations/smtp-email.ts` | Email the plan | Med (9) | **Adapt** | Low | Nodemailer | Inline-CSS template | Keep as fallback; templatize |
| 15 | Gate22 **MCP** email client | `lib/integrations/gate22-email.ts` | Tool-agnostic actions via MCP | High (9) | **Adapt** | Med | ACI.dev gateway | Session reset each send | Port MCP *pattern*; use native MCP servers |
| 16 | Calendar deep-link export | `lib/integrations/calendar.ts` | Add deadlines to calendar | Med (2,9) | **Rebuild** | Med | googleapis | **Demo URLs, TZ hardcoded** | Real OAuth or Calendar MCP |
| 17 | Streaming chat (SSE edge fn) | `supabase/functions/chat-assistant` | Ask-follow-up assistant | High (1) | **Adapt** | Low | Supabase/Deno, Lovable/Gemini | 2nd provider/key | Keep pattern; swap →Claude; keep keys server-side |
| 18 | Intake wizard UI | `components/onboarding/QuestionFlow.tsx` | Guided multi-type intake | High (10) | **Reuse** | Low | shadcn/Radix | — | Copy; wire to ReloPass questions |
| 19 | Dashboard 3-pane shell | `components/dashboard/DashboardRoot.tsx` | Workspace layout | High (4,10) | **Adapt** | Med | react-resizable-panels | Single-case only | Reuse layout; add case-list/HR shell |
| 20 | Workstream cards + progress | `WorkstreamCard.tsx`, `DashboardSidebar.tsx` | Visual progress | High (2,4,10) | **Reuse** | Low | lucide | — | Copy |
| 21 | Step detail dossier | `components/dashboard/StepDetails.tsx` | Instructions + citations + chips + export | High (1,2,10) | **Adapt** | High (~830 LOC) | many UI deps | Dense/monolithic | Refactor into subcomponents while porting |
| 22 | Source/citation dossier cards | within `StepDetails.tsx` | Trust via cited sources | **Core** (5,10) | **Reuse** | Low | — | — | Extract as standalone component |
| 23 | Text-selection → chat | `hooks/useTextSelection.tsx` | "Explain this term" UX | Med (10) | **Reuse** | Low | — | — | Copy |
| 24 | Context pills header | `shared/SecondaryHeader.tsx` | At-a-glance case context | Med (4,10) | **Reuse** | Low | — | — | Copy |
| 25 | Gov-first source reranking | `orchestrator.ts:62` `toGovFirst` | Prioritize official sources | High (5) | **Reuse** | Low | — | regex list finite | Copy; expand domain list |
| 26 | Fail-closed retrieval | `orchestrator.ts` + complete route | No source → honest "needs review" | **Core** (5,6) | **Reuse** (principle) | Low | — | — | Enforce as invariant |
| 27 | Loading-stage UX | `app/page.tsx`, `loading-animation` | Perceived progress over 20–30s | Med (10) | **Reuse** | Low | — | — | Copy |
| 28 | test/debug-gate22 routes | `app/api/(test|debug)-gate22` | Dev diagnostics | n/a | **Reject** | — | — | **Leaks gateway URL** | Don't port; build guarded health checks |
| 29 | Vite/index.html/lovable-tagger | root | — | n/a | **Reject** | — | — | Dead migration cruft | Leave behind |
| 30 | Supabase stub/auth client | `integrations/supabase/*` | (intended) auth/db | **Core** target (7,8) | **Reject** (stub) → **Rebuild** | High | Supabase | Empty schema, `VITE_*` split-brain | Design real multi-tenant schema + RLS |

**Net:** ~12 Reuse/Adapt-low items (cheap wins), ~6 Adapt/Rebuild-high (the real work),
~5 Reject. No single feature delivers HR/multi-tenant/document/audit — those are net-new.

---

## B. Code portability analysis (per reusable item)

| Item | Domain-agnostic? | Coupled to | Must change for ReloPass | Copy / refactor / rewrite |
|---|---|---|---|---|
| `firecrawl.ts` | ✅ agnostic | Firecrawl API | nothing structural | **Copy** |
| `google-search.ts` | ✅ agnostic | Google CSE | add error propagation | **Copy + small refactor** |
| `weaviate.ts` | ⚠️ schema is immigration | Weaviate, OpenAI embeds | new schema/classes; provider-agnostic embeddings; or migrate to **pgvector** | **Refactor** |
| `immigration-scraper.ts` | ❌ immigration | Firecrawl, CSE, scenario-config | relocation categories + extractors; pluggable source registry | **Refactor** |
| `scenario-config.ts` | ⚠️ pattern agnostic, data specific | none | replace data; generalize `ScenarioDefinition`→`Corridor`; embedding detector | **Refactor** |
| `orchestrator.ts` | ❌ immigration (prompts, scenario overrides) | OpenAI, Weaviate, scenario ids | provider→Claude; extract prompts to versioned store; rules engine for overrides; zod-validate output | **Refactor (heavy)** |
| `questions.ts` | ⚠️ mechanism agnostic | OpenAI | new question banks; same gen mechanism | **Refactor** |
| `types.ts` (`AgentPlan`…) | ✅ mostly agnostic | none | rename immigration fields; add tenant/case/owner/role fields | **Copy + extend** |
| `smtp-email.ts` | ✅ agnostic | Nodemailer | templatize; per-tenant sender | **Copy + refactor** |
| `gate22-email.ts` | ✅ pattern agnostic | ACI.dev gateway | swap to native MCP servers; session pooling | **Rewrite as thin MCP adapter** |
| `calendar.ts` | ✅ agnostic | googleapis | real OAuth/MCP; per-user TZ | **Rewrite** |
| `chat-assistant` edge fn | ✅ agnostic | Supabase Deno, Lovable | provider→Claude; auth/tenant scoping; rate limit | **Copy + refactor** |
| `QuestionFlow.tsx` | ✅ agnostic | shadcn/Radix | wire to ReloPass schema | **Copy** |
| `DashboardRoot.tsx` | ⚠️ single-case | react-resizable-panels | add case list + HR shell + role gating | **Refactor** |
| `WorkstreamCard/Sidebar` | ✅ agnostic | lucide | none | **Copy** |
| `StepDetails.tsx` | ⚠️ has immigration copy | many UI deps | split into Header/Instructions/Sources/Actions; relocation copy; doc-upload slot | **Refactor (decompose)** |
| `useTextSelection`, `SecondaryHeader`, `use-toast`, `use-mobile` | ✅ agnostic | — | none | **Copy** |

**Stack coupling summary:** Next.js (fine — keep), **OpenAI** (replace/complement w/ Claude),
**Weaviate** (decision point vs pgvector), **Lovable gateway** (drop), **Supabase** (keep but as a
*real* DB + auth + RLS, not a stub), **hardcoded scenarios** (replace w/ corridor registry).

---

## C. Data-model mapping (BureauAI → ReloPass)

| BureauAI entity | Maps to ReloPass | Mapping notes | Action |
|---|---|---|---|
| `AgentPlan` | **Case** (+ embedded **Roadmap**) | Plan ≈ a case's generated roadmap snapshot; needs `tenantId`, `companyId`, `assigneeId`, `status`, versioning | Rename + extend; persist (not in-memory) |
| `Workstream` | **Roadmap phase / track** | e.g. Immigration, Housing, Tax, Healthcare, Onboarding | Reuse shape; make tracks configurable per policy |
| `Step` | **Roadmap step / requirement task** | add `ownerRole` (employee/HR/vendor), `blockedBy`, `documentRefs[]`, `vendorId?` | Extend |
| `Source` | **Source** (citation) | mostly 1:1; add `jurisdiction`, `effectiveDate`, `retrievedAt`, `hash` for freshness/audit | Extend |
| `ScenarioDefinition` | **Corridor** (origin×dest×relocationType) + **Policy template** | split: *factual corridor* vs *company policy*; corridor drives retrieval, policy drives entitlements | Split into two entities |
| `IntakeSession` | **Case intake** / draft Case | becomes a persisted Case in `collecting` status | Replace store |
| `IntakeQuestion` | **Requirement question** / intake field | reuse type; back with a question bank table | Reuse + persist |
| `ChecklistItem` | **Requirement** / document-completeness item | tie to `Document` + `requiredFor` | Reuse + **render** (currently unrendered) |
| `TimelineItem` | **Milestone / deadline** | add `calendarSync`, `reminderPolicy`, statutory vs advisory flag | Extend |

**Missing ReloPass entities (net-new — no BureauAI equivalent):**
- **Company / Tenant** (multi-tenant root) · **User** + **Role** (employee, HR/GMM admin,
  reviewer, vendor) · **Membership** (user×company×role) · **Document** (upload, type, status,
  OCR/extracted fields, completeness) · **Policy** (benefits, tiers, eligibility) · **Policy
  Exception** (approvals) · **Vendor** (relocation/legal partners) + **Vendor task** ·
  **Message / Thread** (case comms, HITL escalation) · **Audit log** (GDPR/who-did-what) ·
  **Consent / DPA record** (GDPR lawful basis) · **Assignment / SLA** (case ownership, due dates).

**Implication:** ReloPass's schema is a **superset** of BureauAI's. BureauAI gives you the
*plan/roadmap* sub-graph; ReloPass must add the *tenancy, identity, documents, policy, vendor,
comms, audit* graph around it.

---

## D. RAG & grounding assessment + ReloPass-grade recommendation

### D.1 Current pipeline review
| Stage | BureauAI impl | Grade | Issue for ReloPass |
|---|---|---|---|
| Ingestion | Firecrawl + Google CSE over `officialSites`/`searchQueries` | B | Manual site lists; no scheduling/refresh; no provenance hash |
| Chunking | heading split + 250–1800 char greedy packing | B | Fixed sizes; no overlap; loses table/structure semantics |
| Metadata extraction | regex (forms/fees/processing/officeHours) + keyword categories | C | Brittle; immigration-specific; no jurisdiction/effectiveDate |
| Vector search | Weaviate `nearText` + `certainty` threshold; `searchByScenario` exact filter | B+ | Single class; certainty only; no hybrid/keyword; no reranker |
| Scenario detection | weighted token scoring ≥4 | C+ | Mis-routes ambiguous prompts; binary |
| Gov-source priority | `toGovFirst` regex rerank | B | Finite domain list; coarse |
| Web fallback | LLM query-gen → CSE → Firecrawl (≤5) | B | Live-scrape latency; uncached; quality variance |
| Citation attachment | model-cited + heuristic `enrichStep` re-attach | B | Heuristic substring matching; no span-level grounding |
| Fail-closed | zero sources → throw → needs_human | **A** | Keep this invariant |
| Hallucination risk | low (grounded + schema) but **no citation-faithfulness check** | B | Model can mis-cite/over-claim from a real source |
| Prompt-injection risk | **scraped page content fed into prompt unguarded** | **D** | Malicious/poisoned page could steer output |
| Freshness | `lastUpdated` set at ingest; no re-validation | C | Legal info goes stale; no recrawl/TTL |
| Citation correctness | URLs preserved; no dead-link / version check | C | Links rot; no snapshot |

### D.2 ReloPass-grade RAG recommendation
1. **Storage:** prefer **Supabase Postgres + pgvector** over a separate Weaviate for v1 — one
   datastore, RLS-native tenant isolation, simpler ops, transactional with case data. Keep the
   Weaviate client as a fallback abstraction behind a `VectorStore` interface (port the search
   shape from `weaviate.ts`).
2. **Hybrid retrieval:** BM25/keyword + vector + a **reranker** (e.g. cross-encoder or
   Claude-as-reranker) instead of cosine-certainty alone.
3. **Provenance & freshness:** every chunk carries `{sourceUrl, jurisdiction, publisher,
   effectiveDate, retrievedAt, contentHash, snapshotRef}`. Scheduled recrawl + TTL per source
   class; flag stale sources in the UI.
4. **Two-tier corpus, formalized:** *Tier-1 curated/official* (versioned, reviewer-approved) vs
   *Tier-2 web-fallback* (clearly labeled "unverified" in citations). Carry the tier into the
   `Source` badge.
5. **Citation-faithfulness gate:** post-synthesis, verify each claim's cited span actually
   supports it (Claude verifier pass or NLI check) before marking a step "grounded."
6. **Prompt-injection defenses:** wrap scraped content in clearly delimited
   `<untrusted_source>` envelopes; instruct the model to treat it as data, not instructions;
   strip/escape directive-looking text; never let retrieved text trigger tool calls.
7. **Per-jurisdiction routing:** replace keyword scenario scoring with embedding similarity over
   corridor descriptors + structured intake (origin/dest/type) as hard filters.
8. **Caching:** cache (query→sources) and (sources→synthesis) keyed by `contentHash` to cut the
   20–30s latency and API cost.
9. **Human-approved corpus for legal claims:** Tier-1 sources should be reviewer-curated; the
   model assembles, a human signs off (pillar 6).

---

## E. Prompt & schema assessment

### E.1 Inventory (where the prompts/schemas live)
- **Query generation** — `orchestrator.ts:81` (json_schema `queries`, temp 0).
- **Plan synthesis** — `orchestrator.ts:164–411` (large json_schema `agent_plan`; system prompt
  with detailed "GOOD/BAD" instruction examples + **per-scenario legal overrides** for AAT-482
  and PH-nurse-Berlin at `:216–244`).
- **Dynamic intake questions** — `questions.ts:212–266` (json_schema `dynamic_questions`).
- **Chat persona** — `chat-assistant/index.ts:31` (markdown-style guardrails for "Bureau AI").

### E.2 Assessment
| Dimension | Finding | Recommendation |
|---|---|---|
| Prompt quality | Strong, concrete (navigation-level instructions, examples) | Keep style; **extract to a versioned prompt store** (not inline) |
| Legal-risk language | Disclaimer in email/README; but synthesis prompt pushes *very* specific "do X, pay $Y" claims | Add explicit "advisory, not legal advice; cite source for every factual claim; if unsure, defer to HITL" guardrails into the system prompt |
| Missing guardrails | No anti-injection, no citation-faithfulness, no refusal path for out-of-scope | Add §D.5–D.6 guardrails; add explicit "if no source supports a step, omit it" |
| Schema validation | JSON-schema at the API boundary **only**; parsed with bare `JSON.parse`; no runtime type guard | **Add `zod`** schemas mirroring `AgentPlan`; validate every LLM output; reject/repair on failure |
| zod / runtime validation | `zod` is a dependency but **barely used** | Make zod the contract at every LLM→app boundary and every API route input |
| Claude vs OpenAI | OpenAI gpt-4o for plans; Gemini for chat | **Adopt Claude** for grounded synthesis + verification (stronger no-hallucination, tool-use, long-context for many sources). Suggested: **Claude Sonnet 4.6** (`claude-sonnet-4-6`) default for synthesis/chat; **Claude Opus 4.8** (`claude-opus-4-8`) for hard legal reasoning / reranking / faithfulness checks; **Claude Haiku 4.5** for cheap classification (scenario routing, doc typing). Use Claude structured outputs / tool-use for the schema-locked steps. |
| Eval tests required | None exist | Build an eval harness (see below) |

### E.3 Required eval tests (before trusting synthesis in prod)
- **Grounding/faithfulness:** every step claim is supported by a cited source span (NLI/judge).
- **Citation validity:** cited URLs resolve and match the claimed content hash.
- **Schema conformance:** 100% of outputs pass zod.
- **Refusal/escape:** out-of-scope or no-source prompts → `needs_human`, not a fabricated plan.
- **Injection resistance:** poisoned-source fixtures don't alter instructions/tool use.
- **Regression set:** golden corridor cases (e.g., the 5 existing scenarios) with expected
  workstreams/deadlines; diff on prompt/model changes.
- **Jurisdiction routing accuracy:** labeled prompts → correct corridor.

---

## F. Security & production-readiness review (ranked by severity)

| Sev | Issue | Evidence | ReloPass requirement | Fix |
|---|---|---|---|---|
| **P0** | No auth / no identity | anonymous sessions; Supabase auth unused | RBAC (employee/HR/reviewer/vendor) | Supabase Auth (or equivalent) + roles from day 1 |
| **P0** | No multi-tenant isolation | in-memory Map, no `tenantId` anywhere | Hard tenant isolation | Postgres + **RLS** keyed on `companyId`; every row tenant-scoped |
| **P0** | No session/data persistence | `session-store.ts:25` Map | Durable cases/docs/audit | Postgres tables (§C) |
| **P0** | PII handling absent | intake/answers/email in memory + logs | GDPR lawful basis, minimization, retention | Consent records, field-level encryption for sensitive PII, retention/erasure jobs |
| **P0** | No audit trail | nothing records who/what/when | GDPR Art.30 + HR accountability | Append-only `audit_log` on every case/doc/policy action |
| **P1** | Debug endpoints leak config | `test-gate22`/`debug-gate22` echo gateway URL | No info leak | Remove; replace w/ auth. health checks |
| **P1** | API keys / provider sprawl | OpenAI + Lovable + Google + Firecrawl + SMTP | Central secret mgmt | Vault/secret manager; least-privilege; rotate |
| **P1** | No rate limiting / cost caps | none on OpenAI/Firecrawl/CSE | Abuse + budget control | Per-tenant quotas + global limiter + circuit breakers |
| **P1** | Document upload risk (future) | not present yet | Malware/PII in docs | AV scan, type allowlist, signed URLs, encrypted-at-rest, no public buckets |
| **P1** | Prompt injection via scraped content | unguarded page text → prompt | Trust boundary | §D.6 envelopes + data-not-instructions |
| **P2** | Logging leaks PII | heavy `console.log` of plans/answers | GDPR | Structured logging, redact PII, log levels |
| **P2** | No observability | console only (per 2am notes) | SLOs, error tracking | Sentry/OTel + metrics + tracing on retrieval/synthesis |
| **P2** | Stale config/cruft | `VITE_*` split, vite/index.html | Hygiene | Remove; single config source |
| **P2** | Egress/SSRF via Firecrawl/CSE | scrapes arbitrary URLs | Controlled fetch | Allowlist domains for Tier-1; sandbox fetch |

**GDPR readiness verdict:** currently **non-compliant by construction** (no consent, no
isolation, no audit, no erasure, PII in logs/memory). All P0s are GDPR-blocking and must land in
the core schema-hardening phase, *before* feature porting.

---

## G. UX & product reuse (global-mobility-manager lens)

| Pattern | Reuse for ReloPass? | GMM/employee fit | Gap to close |
|---|---|---|---|
| Intake wizard (`QuestionFlow`) | ✅ **Reuse** | Great for employee self-intake & HR-initiated case creation | Add save/resume, HR-prefill, branching by policy |
| 3-pane dashboard (`DashboardRoot`) | ✅ **Adapt** | Excellent per-*case* workspace | Missing **case-list / portfolio** view for HR; role-aware panes |
| Workstream cards + progress | ✅ **Reuse** | Clear phase/progress for both personas | Map to relocation tracks; add owner avatars |
| Step detail dossier (`StepDetails`) | ✅ **Adapt** | Strong for "what do I do + proof" | Decompose; add **document upload + completeness** slot; vendor handoff |
| Source/citation cards | ✅ **Reuse** | Builds trust; key differentiator | Add tier/freshness badges |
| Chat panel (SSE) | ✅ **Adapt** | Good employee self-serve | Scope to case context + RBAC; Claude; audit Q&A |
| Email export | ✅ **Adapt** | Useful for sharing | Per-tenant branding; deliverability |
| Calendar export | ⚠️ **Rebuild** | Deadlines matter a lot | Real sync (OAuth/MCP), per-user TZ, reminders |
| Checklist rendering | ❗ **Build** (data exists, UI doesn't) | Core to document completeness | Render `ChecklistItem`s tied to documents |
| Mobile experience | ✅ **Reuse** | Sheet/overlay patterns are solid | Test HR portfolio on mobile |
| **HR visibility** | ❌ **Missing** | *Critical gap* | Build portfolio dashboard: all cases, status, SLA, risk, filters, exports |
| **Employee vs HR role split** | ❌ **Missing** | *Critical gap* | Two app shells / role-gated views; employee = my case, HR = all cases + policy + vendors |

**Adopt these BureauAI UX patterns:** intake wizard, per-case 3-pane workspace, workstream
progress, citation dossier, text-selection→chat, context pills, staged loading.
**Net-new UX ReloPass must design:** HR portfolio/case-list, role-based navigation, document
upload + completeness UI, policy/benefit configuration, vendor coordination, approvals/HITL
review queue, audit/activity timeline.

---

## H. Implementation roadmap (Claude-Code-ready backlog)

> **Sequencing rule:** everything tagged **before-core** must precede feature porting; the
> multi-tenant schema + auth + RLS + audit is the foundation everything else binds to.

### Epic 0 — Foundation (before core schema hardening = these *are* the core)
| Task | Description | Acceptance criteria | Files impacted | Deps | Risk | Effort | Pri | Order |
|---|---|---|---|---|---|---|---|---|
| 0.1 Multi-tenant schema | Postgres tables: company, user, membership/role, case, requirement, roadmap_step, document, source, policy, policy_exception, vendor, message_thread, audit_log, consent | Migrations apply; ER diagram; seed tenant | new `supabase/migrations/*` | — | H | L | P0 | before |
| 0.2 Auth + RBAC | Supabase Auth; roles employee/HR/reviewer/vendor; route guards | Login; role-gated routes; tests | `app/*`, middleware | 0.1 | H | M | P0 | before |
| 0.3 RLS isolation | Row-level security on every tenant table | Cross-tenant read denied (tests) | migrations/policies | 0.1 | H | M | P0 | before |
| 0.4 Audit log | Append-only audit on case/doc/policy mutations | Every mutation logged w/ actor | server actions/services | 0.1 | M | S | P0 | before |
| 0.5 Secrets & config | Central secret mgmt; remove `VITE_*`/cruft; per-tenant settings | One config source; secrets not in repo | root config | — | M | S | P0 | before |
| 0.6 GDPR primitives | Consent capture, retention jobs, erasure endpoint, PII-redacted logging | Consent recorded; erasure works | services, logging | 0.1,0.4 | H | M | P0 | before |

### Epic 1 — RAG core (harvest + harden)
| 1.1 VectorStore abstraction | Interface over pgvector (default) / Weaviate (port `weaviate.ts` search) | Pluggable; tenant-scoped corpus | `lib/rag/*` | 0.1 | M | M | P0 | after |
| 1.2 Ingestion v2 | Port Firecrawl/chunker; add provenance/freshness/jurisdiction; recrawl schedule | Chunks carry hash+effectiveDate; recrawl runs | `lib/rag/ingest` | 1.1 | M | M | P1 | after |
| 1.3 Hybrid retrieval + rerank | Keyword+vector+reranker; tiered corpus | Better recall@k vs baseline (eval) | `lib/rag/retrieve` | 1.1 | M | M | P1 | after |
| 1.4 Injection defenses | Untrusted-source envelopes; data-not-instructions | Poisoned fixtures don't alter output | `lib/rag`, prompts | 1.3 | M | S | P0 | after |
| 1.5 Citation-faithfulness gate | Verifier pass before "grounded" | Unsupported claims flagged/dropped | `lib/rag/verify` | 1.3 | M | M | P1 | after |

### Epic 2 — Planning/synthesis (port orchestrator)
| 2.1 Orchestrator port | Decouple from scenario ids; provider→Claude; zod-validate output | Plans generated + validated; fail-closed kept | `lib/intake/orchestrator.ts`→`lib/planning/*` | 1.x | H | L | P0 | after |
| 2.2 Prompt store + rules engine | Versioned prompts; per-corridor/policy overrides as data | Prompt changes tracked; overrides data-driven | `lib/planning/prompts` | 2.1 | M | M | P1 | after |
| 2.3 Corridor registry | Generalize `ScenarioDefinition`; embedding router | New corridor = data; routing eval passes | `lib/corridors/*` | 1.1 | M | M | P1 | after |
| 2.4 Eval harness | Grounding/citation/schema/refusal/injection/regression tests | CI gate on synthesis | `evals/*` | 2.1 | M | M | P0 | after |

### Epic 3 — Case & document management (net-new)
| 3.1 Case lifecycle | Persist intake→case; statuses; ownership/SLA | Cases CRUD; assignable | services, `app/cases` | 0.x | M | M | P0 | after |
| 3.2 Document module | Upload (signed URL, AV scan, type allowlist), extract fields, completeness vs requirements | Docs stored encrypted; completeness shown | `lib/documents/*`, storage | 0.x | H | L | P1 | after |
| 3.3 HITL review queue | Reviewer states, queue, decisions, audit | Escalations actionable; tracked | `app/review`, services | 0.4 | M | M | P1 | after |
| 3.4 Policy/benefit engine | Policies, tiers, eligibility, exceptions/approvals | Entitlements computed per case | `lib/policy/*` | 0.1 | M | M | P2 | after |
| 3.5 Vendor coordination | Vendor entity, task handoff, status | Vendor tasks tracked | `lib/vendors/*` | 0.1 | M | M | P2 | after |

### Epic 4 — UX port
| 4.1 Intake wizard port | Copy `QuestionFlow`; wire to question bank | Works against ReloPass schema | `components/onboarding/*` | 3.1 | L | S | P1 | after |
| 4.2 Case workspace | Adapt 3-pane; role-aware panes | Employee + HR variants | `components/dashboard/*` | 3.1 | M | M | P1 | after |
| 4.3 Step dossier refactor | Decompose `StepDetails`; add doc-upload + completeness slot | Componentized; covered by tests | `components/dashboard/StepDetails.*` | 3.2 | M | L | P1 | after |
| 4.4 HR portfolio dashboard | Net-new: all cases, filters, SLA, risk, export | HR sees portfolio | `app/(hr)/*` | 3.1 | M | L | P0 | after |
| 4.5 Checklist rendering | Render `ChecklistItem`s tied to docs | Gap closed | `components/dashboard/*` | 3.2 | L | S | P1 | after |
| 4.6 Chat panel port | SSE→Claude; case-scoped; RBAC; audited | Scoped Q&A | `components/dashboard/ChatPanel.*`, edge fn | 0.2,2.1 | M | M | P2 | after |

### Epic 5 — Integrations
| 5.1 MCP action layer | Thin adapter over native MCP (Gmail/Calendar/Notion/Supabase) | Email/calendar via MCP | `lib/integrations/mcp/*` | 0.2 | M | M | P2 | after |
| 5.2 Email v2 | Port SMTP as fallback; per-tenant branding | Sends + branded | `lib/integrations/smtp-email.ts` | 0.5 | L | S | P2 | after |
| 5.3 Calendar v2 | Real OAuth/MCP sync; per-user TZ; reminders | Events created (not URLs) | `lib/integrations/calendar.*` | 5.1 | M | M | P2 | after |
| 5.4 HRIS connectors | Net-new (Workday/BambooHR etc.) | One connector E2E | `lib/integrations/hris/*` | 0.1 | H | M | P2 | after |

---

## I. Final recommendation

### I.1 Top 10 BureauAI assets to REUSE/ADAPT
1. Retrieve-only **fail-closed** principle (`orchestrator` + complete route).
2. `AgentPlan` domain contract (`lib/types.ts`) — the renderable plan graph.
3. RAG orchestrator pipeline shape (`orchestrator.ts:buildPlan`).
4. Scenario-as-config pattern (`scenario-config.ts`) → corridor registry.
5. Weaviate search interface + ingestion/chunker (`weaviate.ts`, `immigration-scraper.ts`).
6. JSON-schema structured output technique (everywhere).
7. Intake wizard UI (`QuestionFlow.tsx`).
8. 3-pane case workspace + workstream progress + citation dossier (`dashboard/*`).
9. Gov-first reranking + source typing (`toGovFirst`, `Source.type`).
10. Text-selection→chat + context-pills UX (`useTextSelection`, `SecondaryHeader`).

### I.2 Top 10 assets to AVOID / leave behind
1. In-memory session store (`session-store.ts`).
2. Supabase stub + `VITE_*` split-brain (`integrations/supabase/*`).
3. Vite config / `index.html` / `lovable-tagger` cruft.
4. `test-gate22` / `debug-gate22` routes (config leak).
5. Calendar deep-link "demo" (hardcoded TZ).
6. Lovable/Gemini chat gateway coupling.
7. Hardcoded per-scenario prompt overrides (move to data/rules).
8. Single H-1B mock/template as a "feature."
9. Silent-failure error handling (Google/Firecrawl swallow errors).
10. Inline, unversioned prompts with no eval/zod validation.

### I.3 Top 10 gaps ReloPass must solve independently (no BureauAI starting point)
1. Multi-tenant data model + **RLS** isolation.
2. Auth + **RBAC** (employee / HR / reviewer / vendor).
3. **Audit trail** + GDPR (consent, retention, erasure, PII handling).
4. **Document** upload + storage + completeness/OCR.
5. **HR portfolio** dashboard + case management/SLA.
6. **Policy / benefit** engine + exceptions/approvals.
7. **Vendor** coordination + handoffs.
8. **HITL review queue** workflow (beyond the disabled data block).
9. Rate limiting / cost caps / observability.
10. HRIS + production integration layer (MCP-based).

### I.4 Clean-rebuild vs fork-and-adapt — **VERDICT: Hybrid ("greenfield core, harvest modules")**
- **Do NOT fork** the repo wholesale — it bakes in single-tenant, anonymous, demo assumptions
  and migration cruft that would be liabilities (P0 security/GDPR) you'd spend longer unwinding
  than rebuilding.
- **Do NOT rebuild everything from scratch** — the RAG orchestrator, scenario pattern,
  `AgentPlan` contract, and the intake→dashboard→citation UX are genuinely strong and would cost
  weeks to re-derive.
- **DO:** stand up a **greenfield ReloPass core** (Next.js + Supabase Postgres + Auth + RLS +
  audit, multi-tenant from commit 1), then **harvest the ~8 modules** in §I.1 into it, refactoring
  immigration coupling into a corridor/policy registry and swapping OpenAI/Gemini → Claude with
  zod + eval gates.

### I.5 First 5 Claude Code tasks to execute (in order)
1. **Task 0.1** — design & migrate the multi-tenant Postgres schema (entities from §C, incl.
   net-new). *Foundation; everything depends on it.*
2. **Task 0.2 + 0.3** — Supabase Auth + RBAC roles + RLS isolation (with cross-tenant deny
   tests). *Security foundation.*
3. **Task 2.1** — port `orchestrator.ts` into `lib/planning/`, decoupled from scenario ids,
   provider-swapped to **Claude**, output **zod-validated**, fail-closed preserved. *Core value.*
4. **Task 1.1** — `VectorStore` abstraction over **pgvector** (porting the search shape from
   `weaviate.ts`), tenant-scoped corpus. *Grounding backbone.*
5. **Task 4.1 + 4.2** — port `QuestionFlow` intake + adapt the 3-pane workspace into an
   employee case view (with the HR portfolio shell stubbed). *First visible vertical slice.*

> After these 5, layer Epic 1 hardening (hybrid retrieval, injection defenses, faithfulness +
> eval harness — Tasks 1.3–1.5, 2.4) before exposing synthesis to real users.

---

*Round-2 assessment. Pair with `docs/BUREAUAI_EVALUATION.md` (factual map). Both are drafts for
your critique; refine, then hand the §H backlog to Claude Code agents.*
