# Grant Writing Assistant — Phased Development Plan

> Project: 277-grant-writing-assistant · Created: 2026-05-30
> Purpose: Provide sufficient detail for Claude Code (Opus) to implement each phase end-to-end.

This plan synthesises `research.md`, `features.md`, `standards.md`, `README.md`, and the four `data-model-suggestion-*.md` files. The database design is based primarily on **Data Model Suggestion 3 (Hybrid Relational + JSONB)** — a relational backbone for stable entities (organisations, users, proposals, budgets) with JSONB for the parts that vary by grant type (parsed FOA structure, section content, compliance rules). The normalised reference tables and seed data (budget categories, agency types, section types) are taken from **Data Model Suggestion 1**, and the immutable AI-generation / audit logging discipline is borrowed from **Data Model Suggestion 2**. This combination ships a multi-grant-type MVP without a migration per grant type while preserving integrity and auditability where federal compliance demands it.

---

## Product Summary

**What it does:** An open-source, AI-native platform that takes a user from a funding opportunity announcement (FOA/RFP) to a compliant, well-structured proposal draft. Core capabilities: parse FOAs into required sections / page limits / evaluation criteria; scaffold and AI-draft proposal sections; manage budgets aligned with OMB Uniform Guidance (2 CFR Part 200); generate budget justification narratives; track deadlines; maintain institutional memory (prior proposals, CVs, publications) for retrieval-augmented drafting; discover and rank funding opportunities; analyse reviewer feedback for resubmission.

**Who uses it:** Nonprofit development officers, academic research administrators, principal investigators (NIH/NSF/EU Horizon), SBIR/STTR coordinators, government-affairs teams.

**Key differentiators:** Open-source and self-hostable (incumbents are closed SaaS at $3k–$15k/yr with no public APIs); AI-native FOA parsing → compliant outline; institutional-memory RAG; zero-training-retention privacy; a documented public REST API (OAS 3.1) — a genuine gap in the market.

**Deployment model:** Self-hosted-first, Dockerised, multi-tenant (organisation-scoped). Hosted SaaS uses the same image.

---

## Technology Decisions

| Concern | Choice | Rationale |
|---------|--------|-----------|
| Language (backend) | Python 3.12 | The product is LLM-heavy (FOA parsing, drafting, RAG, reviewer analysis). Python has the strongest ecosystem for the Anthropic/OpenAI SDKs, pgvector, document parsing (unstructured, pypdf, python-docx), and embeddings. |
| API framework | FastAPI | Async-native (needed for streaming LLM responses via SSE per OAS 3.2), Pydantic-based request/response validation, and auto-generates the OpenAPI 3.1 document the project commits to publishing. |
| Data validation / models | Pydantic v2 | Single source of truth for API schemas and JSONB payload validation (the hybrid model validates JSONB at the application layer, per Data Model 3). |
| Database | PostgreSQL 16 + `pgvector` | Hybrid relational + JSONB requires Postgres JSONB and GIN indexing; `pgvector` powers institutional-memory semantic search (Data Model 1 §Knowledge Base). One engine, no extra datastore for vectors. |
| ORM / migrations | SQLAlchemy 2.0 + Alembic | Mature async support, JSONB column types, and versioned migrations (the seed reference data and schema evolve over phases). |
| Task queue | Celery + Redis | Async workloads: FOA parsing of 50–150 page PDFs, opportunity-source polling, embedding generation, long LLM calls. Redis doubles as cache and Celery broker/result backend. |
| LLM providers | Anthropic Claude (primary) + OpenAI (fallback) behind a provider abstraction | Claude's long context ingests full RFPs (50–150 pp.) in one pass (standards.md). A thin `LLMProvider` interface lets operators choose providers and supports zero-retention endpoints. |
| Embeddings | OpenAI `text-embedding-3-small` (1536-dim) via the same provider abstraction | Matches the `VECTOR(1536)` column in the data model; swappable. |
| Document parsing | `pypdf` + `python-docx` + `unstructured` | FOA ingestion (PDF/Word) and reviewer-feedback parsing; `unstructured` normalises messy agency PDFs into text blocks. |
| Document export | `python-docx` + WeasyPrint (HTML→PDF) | PDF/Word export with formatting preservation (MVP feature); templated per agency. |
| Frontend | Next.js 15 (React, App Router) + TypeScript + Tailwind + shadcn/ui | Dashboard + rich proposal editor + budget grids. WCAG 2.2 AA is a hard requirement (standards.md); shadcn/Radix components are accessible by default. SSE consumption for streaming drafts. |
| Rich text editor | TipTap (ProseMirror) | Section editing with inline comments and version anchors (data model has `anchor_start`/`anchor_end`). |
| Auth | OAuth 2.0 + JWT (RFC 6749 / RFC 7519); Authlib for third-party OAuth (ORCID, Grants.gov, Submittable) | Standards-mandated; ORCID/eRA integrations require OAuth 2.0. JWT for session/API auth. |
| Containerisation | Docker + docker-compose | Self-hosted-first deployment; compose wires api, worker, postgres, redis, web. |
| Testing | pytest + pytest-asyncio + httpx + factory_boy; Playwright (web e2e) | Standard Python stack; Playwright for accessible-UI e2e. |
| Code quality | Ruff (lint+format), mypy (types); ESLint + Prettier (web) | Fast, single-tool lint/format for Python; type checking enforced in CI. |
| Package manager | `uv` (Python), `pnpm` (web) | Fast, reproducible lockfiles. |
| External integrations | Simpler Grants.gov API, NSF Awards API, SAM.gov, Candid, ORCID, EU F&T Portal | Funder discovery + competitive landscape + investigator profiles (standards.md). Each behind an adapter. |
| MCP server (later) | `mcp` Python SDK | Expose grant data sources as MCP tools so agents can search/draft from live data (standards.md opportunity). |

### Project Structure

```
grant-writing-assistant/
├── docker-compose.yml
├── docker-compose.prod.yml
├── README.md
├── .env.example
├── backend/
│   ├── pyproject.toml
│   ├── uv.lock
│   ├── Dockerfile
│   ├── alembic.ini
│   ├── migrations/                     # Alembic versions + seed data migrations
│   ├── app/
│   │   ├── main.py                     # FastAPI app factory, router wiring, OAS metadata
│   │   ├── config.py                   # Pydantic Settings (env vars)
│   │   ├── db.py                       # async engine, session, base
│   │   ├── deps.py                     # FastAPI dependencies (current_user, org scope, db)
│   │   ├── security.py                 # JWT, password hashing, OAuth helpers
│   │   ├── models/                     # SQLAlchemy ORM models
│   │   │   ├── organisation.py
│   │   │   ├── user.py
│   │   │   ├── researcher.py
│   │   │   ├── opportunity.py
│   │   │   ├── proposal.py
│   │   │   ├── budget.py
│   │   │   ├── compliance.py
│   │   │   ├── document.py
│   │   │   ├── knowledge.py
│   │   │   ├── feedback.py
│   │   │   ├── deadline.py
│   │   │   └── logs.py                 # ai_generation_logs, audit_log
│   │   ├── schemas/                    # Pydantic request/response + JSONB payload models
│   │   ├── api/
│   │   │   ├── routes/                 # one module per resource
│   │   │   └── router.py               # aggregates routers under /api/v1
│   │   ├── services/                   # business logic (no FastAPI imports)
│   │   │   ├── foa_parser.py
│   │   │   ├── scaffolding.py
│   │   │   ├── drafting.py
│   │   │   ├── budget.py
│   │   │   ├── compliance.py
│   │   │   ├── knowledge_base.py       # ingest + retrieval (RAG)
│   │   │   ├── discovery.py            # opportunity matching/ranking
│   │   │   ├── feedback_analysis.py
│   │   │   └── export.py               # PDF/Word
│   │   ├── llm/
│   │   │   ├── provider.py             # LLMProvider protocol
│   │   │   ├── anthropic_provider.py
│   │   │   ├── openai_provider.py
│   │   │   ├── embeddings.py
│   │   │   └── prompts/                # versioned prompt templates (jinja2)
│   │   ├── integrations/               # external API adapters
│   │   │   ├── grants_gov.py
│   │   │   ├── nsf_awards.py
│   │   │   ├── sam_gov.py
│   │   │   ├── candid.py
│   │   │   └── orcid.py
│   │   ├── tasks/                      # Celery tasks
│   │   └── audit.py                    # audit-log writer (SQLAlchemy event hooks)
│   └── tests/
│       ├── conftest.py
│       ├── fixtures/                   # sample FOAs, reviewer docs, budgets
│       ├── unit/
│       ├── integration/
│       └── e2e/
├── frontend/
│   ├── package.json
│   ├── Dockerfile
│   ├── app/                            # Next.js App Router
│   ├── components/
│   ├── lib/                            # API client, SSE hooks
│   └── tests/                          # Playwright + component tests
└── docs/
    └── openapi.json                    # exported OAS 3.1 document (CI-generated)
```

The structure is grouped by concern (models / schemas / routes / services / integrations), not by phase, so every phase adds files without restructuring.

---

## Phase 1: Foundation & Project Skeleton

### Purpose
Establish the runnable skeleton: config, database connection, migrations, Docker, CI, and the FastAPI app exposing a health check and an auto-generated OpenAPI document. After this phase the stack boots with `docker-compose up`, tests run, and the OAS document is published — everything else builds on top.

### Tasks

#### 1.1 — Repository scaffolding and tooling
**What:** Create the monorepo layout, `pyproject.toml`, `uv` lockfile, Ruff/mypy config, and CI workflow.

**Design:**
- `pyproject.toml` declares deps (fastapi, uvicorn[standard], sqlalchemy[asyncio], asyncpg, alembic, pydantic, pydantic-settings, celery, redis, authlib, python-jose, passlib[bcrypt]) and dev deps (pytest, pytest-asyncio, httpx, factory_boy, ruff, mypy).
- Ruff config: line length 100, select `E,F,I,UP,B`. mypy: `strict = true` for `app/`.
- CI (GitHub Actions): jobs `lint` (ruff check + format --check), `typecheck` (mypy), `test` (pytest against a Postgres+Redis service container), `openapi` (export `docs/openapi.json` and fail if it diverges from committed copy).

**Testing:**
- `Unit: import app.main → app instance created without error.`
- `CI: ruff/mypy run clean on the skeleton.`

#### 1.2 — Configuration
**What:** Centralised settings loaded from environment.

**Design:**
```python
class Settings(BaseSettings):
    model_config = SettingsConfigDict(env_file=".env")
    database_url: str
    redis_url: str
    jwt_secret: str
    jwt_algorithm: str = "HS256"
    access_token_ttl_minutes: int = 60
    llm_provider: Literal["anthropic", "openai"] = "anthropic"
    anthropic_api_key: str | None = None
    openai_api_key: str | None = None
    embedding_model: str = "text-embedding-3-small"
    zero_retention: bool = True          # never persist raw prompts beyond logs the org opts into
    storage_backend: Literal["local", "s3"] = "local"
    storage_path: str = "/data/uploads"
    cors_origins: list[str] = ["http://localhost:3000"]
```
`.env.example` documents every variable.

**Testing:**
- `Unit: valid env → Settings populates with defaults applied.`
- `Unit: missing DATABASE_URL → ValidationError naming the field.`

#### 1.3 — Database connection, base, and Alembic
**What:** Async SQLAlchemy engine/session, declarative base, and Alembic wired for autogenerate.

**Design:**
- `db.py`: `create_async_engine(settings.database_url)`, `async_sessionmaker`, `class Base(DeclarativeBase)`.
- All models use `UUID` PKs (`server_default=text("gen_random_uuid()")`), `created_at`/`updated_at` `TIMESTAMPTZ` mixins (Data Model 1 decision #1).
- Alembic `env.py` runs async; first migration enables extensions: `CREATE EXTENSION IF NOT EXISTS pgcrypto; CREATE EXTENSION IF NOT EXISTS vector;`.

**Testing:**
- `Integration (real Postgres): run alembic upgrade head → extensions present, no tables yet beyond alembic_version.`
- `Unit: session dependency yields and closes an AsyncSession.`

#### 1.4 — App factory, health check, OpenAPI metadata
**What:** FastAPI app with `/api/v1/health`, CORS, exception handlers, and OAS metadata.

**Design:**
- `GET /api/v1/health` → `{"status": "ok", "version": <pkg version>, "db": "up"|"down"}` (pings DB).
- App metadata: `title`, `version`, `openapi_version="3.1.0"`; global handler maps `ValidationError`→422, `IntegrityError`→409 with a stable error envelope `{"error": {"code", "message", "details"}}`.

**Testing:**
- `Integration (mocked DB up): GET /health → 200, status ok.`
- `Integration (DB down): GET /health → 200 with db: down (degraded, not 500).`
- `Unit: openapi.json generates and is valid OAS 3.1.`

#### 1.5 — Docker & compose
**What:** Containerise api, worker, web; compose wires postgres+redis.

**Design:** Multi-stage backend Dockerfile (uv install → slim runtime). `docker-compose.yml` services: `postgres` (pgvector image), `redis`, `api` (depends_on healthy db), `worker` (celery), `web`. Named volume for uploads and pgdata.

**Testing:**
- `E2E: docker-compose up → /api/v1/health reachable on host, returns ok.`

---

## Phase 2: Identity, Multi-Tenancy & Core Entities

### Purpose
Implement organisation-scoped multi-tenancy, users, auth, and the foundational entities everything references. Every data-bearing table chains back to `organisations.id` (Data Model 1 decision #2). After this phase, users can register an organisation, log in, and the authorization spine is in place for all later resources.

### Tasks

#### 2.1 — Organisation & user models
**What:** ORM models + migrations for `organisations` and `users`.

**Design:** Port the DDL from Data Model 1 (organisations: `org_type`, `ein`, `uei`, `duns`, `ror_id`, `indirect_cost_rate`, `indirect_cost_base`, ISO 3166 `country_code`; users: `email UNIQUE`, `orcid_id`, `era_commons_id`, `nsf_id`, `role IN (admin,pi,co_pi,writer,budget_officer,viewer)`). Roles drive RBAC in 2.4.

**Testing:**
- `Unit: create organisation with invalid org_type → CHECK violation.`
- `Integration: duplicate user email → IntegrityError → 409.`

#### 2.2 — Password auth, JWT issuance
**What:** Registration, login, token issuance/refresh (RFC 7519).

**Design:**
- `POST /api/v1/auth/register` → creates org + first admin user; body `{org_name, org_type, email, full_name, password}`.
- `POST /api/v1/auth/login` → `{access_token, refresh_token, token_type:"bearer"}`. Passwords hashed with bcrypt. JWT claims: `sub`(user id), `org`(org id), `role`, `exp`.

**Testing:**
- `Integration: register → login → JWT decodes with correct org/role claims.`
- `Integration: wrong password → 401, no token.`
- `Integration: expired token → 401.`

#### 2.3 — Auth dependencies & org scoping
**What:** FastAPI deps `current_user`, `require_role(...)`, and `org_scope` that injects `organisation_id` into every query.

**Design:** `get_current_user` decodes JWT, loads user; `org_scope` returns the user's `organisation_id`; all later repository queries filter by it. A reusable `OrgScopedRepository` base enforces the filter so cross-tenant reads are impossible.

**Testing:**
- `Integration: user from Org A requests Org B's resource → 404 (not 403, to avoid leaking existence).`
- `Unit: require_role("admin") on a writer → 403.`

#### 2.4 — User management endpoints
**What:** CRUD for users within an org (admin only).

**Design:** `GET/POST /api/v1/users`, `PATCH/DELETE /api/v1/users/{id}`; soft-delete via `is_active`. Pagination envelope `{items, total, page, page_size}` reused everywhere.

**Testing:**
- `Integration: admin invites user → user listed, is_active true.`
- `Integration: non-admin POST /users → 403.`

#### 2.5 — Audit log infrastructure
**What:** Immutable `audit_log` written on every create/update/delete/submit/approve/export (Data Model 1 §Audit, decision #7).

**Design:** `audit_log` table (entity_type, entity_id, action, changed_fields, old_values/new_values JSONB, ip, user_agent). Implemented via SQLAlchemy `after_flush` event hooks plus an explicit `record_action()` helper for non-CRUD actions (submit/export). Org id always set.

**Testing:**
- `Integration: update a proposal title → audit row with changed_fields=["title"], old/new values captured.`
- `Integration: audit rows are never updated/deleted (no API exposes mutation).`

---

## Phase 3: Funding Opportunities & FOA Parsing (Core Value #1)

### Purpose
Deliver the first headline capability: ingest a funding opportunity announcement and parse it into structured required sections, page/word limits, formatting rules, and evaluation criteria. This is the foundation for scaffolding (Phase 4) and compliance (Phase 6). It ships the AI-native differentiator early (plan principle #3).

### Tasks

#### 3.1 — Reference data: agencies, programmes, opportunities
**What:** Models + seed data for `agencies`, `funding_programmes`, `funding_opportunities` and related tables.

**Design:** Port Data Model 1 §Funding Opportunities (agencies with `agency_type`, `grants_gov_agency_code`, `candid_funder_id`; programmes with `code` e.g. R01/SBIR-I and `cfda_number`; opportunities with `source IN (grants_gov,nih_guide,nsf,eu_horizon,candid,manual)`, dates, award floor/ceiling, `raw_document_url`). Seed agencies: NIH, NSF, DOE, NEH, plus generic `foundation`. CRUD endpoints under `/api/v1/opportunities` (org-scoped for manual entries; shared catalogue read-only).

**Testing:**
- `Integration: create manual opportunity → retrievable, source=manual.`
- `Unit: invalid source value → CHECK violation.`

#### 3.2 — Document ingestion & storage
**What:** Upload FOA documents (PDF/Word), store metadata in `documents`, extract text.

**Design:**
- `documents` table per Data Model 1 (`document_type` incl. `foa`, `reviewer_feedback`, `prior_proposal`, `cv`, etc.; `storage_path`, `mime_type`). Storage backend abstraction (`local` | `s3`).
- `POST /api/v1/documents` (multipart) → stores file, returns id. A text-extraction service (`pypdf`/`python-docx`/`unstructured`) produces normalised text blocks `[{page, text, kind:"heading"|"body"|"table"}]`.

**Testing:**
- `Unit: extract text from fixture FOA PDF → non-empty blocks with page numbers.`
- `Integration: upload 2MB PDF → 201, document row, file on disk.`
- `Integration: upload .exe → 415 unsupported media type.`

#### 3.3 — LLM provider abstraction
**What:** Pluggable `LLMProvider` for completions (with JSON/structured output) and streaming.

**Design:**
```python
class LLMProvider(Protocol):
    async def complete(self, *, system: str, user: str,
                       response_model: type[BaseModel] | None = None,
                       max_tokens: int = 4096) -> LLMResult: ...
    async def stream(self, *, system: str, user: str) -> AsyncIterator[str]: ...

class LLMResult(BaseModel):
    text: str
    parsed: dict | None
    input_tokens: int
    output_tokens: int
    latency_ms: int
    model: str
    provider: str
```
Anthropic provider uses long-context single-pass ingestion for full RFPs. Every call is logged to `ai_generation_logs` (Data Model 1 §AI Generation Tracking) with `generation_type`, tokens, latency, and `user_accepted` (set later). When `zero_retention=true`, raw prompt text storage is suppressed and only metadata is logged.

**Testing:**
- `Unit (mocked SDK): complete() with response_model → parsed dict populated, log row written.`
- `Unit: zero_retention=true → ai_generation_logs.prompt_text is null but token counts present.`
- `Unit: provider switch via settings → openai_provider selected.`

#### 3.4 — FOA parsing service
**What:** Parse extracted FOA text into structured `opportunity_sections` and `opportunity_review_criteria`.

**Design:**
- Service `foa_parser.parse(document_id) -> ParsedFOA`. Prompt template (jinja2, versioned) instructs the model to extract a strict JSON object validated by:
```python
class ParsedSection(BaseModel):
    section_type: str          # normalised slug, e.g. "specific_aims"
    section_label: str
    sort_order: int
    page_limit: int | None
    word_limit: int | None
    is_required: bool = True
    formatting_notes: str | None
    evaluation_weight: float | None
    guidance_text: str | None

class ParsedCriterion(BaseModel):
    criterion_name: str
    description: str | None
    weight: float | None
    sort_order: int

class ParsedFOA(BaseModel):
    sections: list[ParsedSection]
    criteria: list[ParsedCriterion]
    overall_page_limit: int | None
    formatting_summary: str | None
```
- Section-type normalisation maps free-text labels to known slugs (specific_aims, research_strategy, project_description, broader_impacts, data_management_plan, budget_justification, biographical_sketch, …) with a fallback to a slugified label.
- Runs as a Celery task for large PDFs; persists rows to `opportunity_sections`/`opportunity_review_criteria`.
- `POST /api/v1/opportunities/{id}/parse` (body: `{document_id}`) enqueues; `GET /api/v1/opportunities/{id}/requirements` returns parsed structure.

**Testing:**
- `Integration (mocked LLM returning fixture JSON): parse NIH R01 FOA → 3+ sections incl. specific_aims with page_limit=1, research_strategy page_limit=12.`
- `Unit: malformed model JSON → ValidationError surfaced as 422 with a retry flag, no partial rows committed.`
- `Unit: unknown section label → slugified fallback section_type.`
- `Fixture-based: committed sample FOAs (NIH, NSF, EU Horizon) each parse to expected section sets.`

#### 3.5 — Standards-aligned opportunity fields
**What:** Ensure parsed/imported opportunities carry standards fields used downstream.

**Design:** Persist `cfda_number`, `opportunity_number`, eligible applicants (`opportunity_eligible_applicants`), and categories. These feed compliance template selection (Phase 6) and discovery matching (Phase 7).

**Testing:**
- `Unit: opportunity with CFDA number and eligible applicants round-trips through API.`

---

## Phase 4: Proposals, Sections & AI Scaffolding (Core Value #2)

### Purpose
Turn parsed requirements into a working proposal: create a proposal against an opportunity, scaffold its sections from the parsed FOA, and AI-draft section content with human-in-the-loop refinement (the dominant 2026 methodology). This is the heart of the product.

### Tasks

#### 4.1 — Proposal & team models
**What:** `proposals` and `proposal_team_members`.

**Design:** Port Data Model 1 §Proposals (status state machine `draft → in_review → submitted → under_review → funded|declined|withdrawn|resubmission`; `submission_type`, `prior_proposal_id` self-FK for resubmissions; `pi_user_id`; abstract/lay_summary; `total_budget_requested`). Team members with `role`, `effort_percent`, `is_key_personnel`. CRUD under `/api/v1/proposals`.

**Testing:**
- `Integration: create proposal against opportunity → status draft, PI set.`
- `Unit: illegal status transition (draft→funded) rejected by service-layer state machine.`

#### 4.2 — Proposal section model (hybrid)
**What:** `proposal_sections` with content and a JSONB `metadata` field.

**Design:** Relational columns for the stable fields (`section_type`, `section_label`, `sort_order`, `content`, `word_count`, `page_count`, `status IN (not_started, ai_draft, in_progress, in_review, approved, locked)`, `last_edited_by/at`). A JSONB `requirements_snapshot` stores the parsed limits at scaffold time (page/word limits, guidance) so the editor can show compliance against a frozen target (Data Model 3 rationale: per-grant-type variability in JSONB).

**Testing:**
- `Unit: section word_count recomputed on content update.`
- `Integration: section status transitions follow allowed set.`

#### 4.3 — Scaffolding service
**What:** Generate the section skeleton for a proposal from the linked opportunity's parsed requirements.

**Design:** `scaffolding.scaffold(proposal_id)` reads `opportunity_sections`, creates one `proposal_sections` row per required section (preserving order, copying limits into `requirements_snapshot`, status `not_started`). Idempotent: re-running reconciles (adds missing, never overwrites authored content). `POST /api/v1/proposals/{id}/scaffold`.

**Testing:**
- `Integration: scaffold proposal whose opportunity has 5 parsed sections → 5 proposal_sections created in order.`
- `Integration: re-scaffold after FOA re-parse adds a new section, leaves authored ones untouched.`
- `Integration: scaffold with no parsed requirements → 409 with guidance to parse first.`

#### 4.4 — AI section drafting (streaming, human-in-the-loop)
**What:** Generate a draft for a section, streamed to the editor; user accepts/edits.

**Design:**
- `POST /api/v1/proposals/{id}/sections/{sid}/draft` → SSE stream (OAS 3.2 streaming media type). Prompt assembles: section guidance + page/word limit + proposal abstract + retrieved institutional-memory passages (Phase 5; empty in this phase) + any user instructions.
- Prompt template (versioned) system message: *"You are an expert grant writer drafting the {section_label} section for a {agency} {programme} proposal. Adhere to the page limit ({page_limit}) and the funder's guidance. Produce ~80% complete content for the user to refine."*
- On completion: section status → `ai_draft`, content saved, `ai_generation_logs` row updated with `user_accepted=null`; a `PATCH .../accept` sets `user_accepted=true`.
- Section versioning: every save creates a `proposal_section_versions` row (Data Model 1 decision #5).

**Testing:**
- `Integration (mocked streaming LLM): draft section → SSE chunks received, final content persisted, status ai_draft, version v1 created.`
- `Integration: edit then save → version v2 with change_summary, word_count updated.`
- `Unit: draft respects word_limit hint in prompt (assert prompt contains the limit).`

#### 4.5 — Section comments & versions API
**What:** Inline comments and version history.

**Design:** `proposal_section_comments` (with `anchor_start/end`, threaded via `parent_comment_id`, `is_resolved`). Endpoints to list/restore versions and resolve comments.

**Testing:**
- `Integration: add inline comment with anchors → returned with offsets; resolve → is_resolved true.`
- `Integration: restore v1 → current content equals v1, new version row created (no destructive overwrite).`

---

## Phase 5: Institutional Memory & RAG

### Purpose
Build the differentiating institutional-memory system: ingest prior proposals, publications, and CVs into a vector knowledge base, then retrieve relevant passages to ground section drafting. Once complete, drafting (4.4) becomes retrieval-augmented and the product's "learns from your past wins" value is realised.

### Tasks

#### 5.1 — Knowledge base model & embeddings
**What:** `knowledge_base_entries` with `pgvector` column and ingestion pipeline.

**Design:** Port Data Model 1 §Knowledge Base (`source_type IN (prior_proposal, publication, cv, boilerplate, template)`, `content`, `content_embedding VECTOR(1536)`, `section_type`, `was_funded`). `knowledge_base.ingest(document_id|proposal_id)`: chunk text (~800 tokens, 100 overlap), embed each chunk via the embeddings provider, store rows. IVFFlat index for cosine search.

**Testing:**
- `Integration (mocked embeddings): ingest a prior proposal doc → N chunk rows with 1536-dim vectors.`
- `Unit: chunker splits on section/paragraph boundaries, respects overlap.`

#### 5.2 — Retrieval service
**What:** Semantic retrieval scoped to the organisation.

**Design:** `knowledge_base.retrieve(org_id, query, k=6, prefer_funded=True, section_type=None) -> list[Passage]`. Cosine similarity via pgvector; boosts `was_funded=true` and matching `section_type`. Always org-scoped (no cross-tenant leakage).

**Testing:**
- `Integration: retrieve "aims about cancer immunotherapy" → returns chunks from the relevant prior proposal, ranked.`
- `Integration: Org A retrieval never returns Org B chunks.`
- `Unit: prefer_funded reorders two equal-similarity chunks in favour of funded.`

#### 5.3 — Wire RAG into drafting
**What:** Inject retrieved passages into the 4.4 drafting prompt.

**Design:** Before drafting, call `retrieve()` with the section type + proposal abstract; include top passages in the prompt under a clearly delimited "Relevant prior content (for grounding, do not copy verbatim)" block; record which `knowledge_base_entries` were used in the `ai_generation_logs` metadata.

**Testing:**
- `Integration (mocked LLM + real retrieval): draft section → prompt includes retrieved passages; log records source entry ids.`
- `Integration: org with empty KB → drafting still works, no passages block.`

---

## Phase 6: Budgets, Justifications & Compliance

### Purpose
Add the money and rules: OMB-Uniform-Guidance-aligned budgets, AI budget-justification narratives, and agency compliance checklists. These are MVP must-haves and key reasons institutional buyers adopt grant tooling.

### Tasks

#### 6.1 — Budget model & reference categories
**What:** `budget_categories` (seeded), `proposal_budget_periods`, `proposal_budget_items`, `proposal_subawards`.

**Design:** Seed the 8 SF-424A categories from 2 CFR Part 200 (Personnel, Fringe Benefits, Travel, Equipment, Supplies, Contractual, Other Direct Costs, Indirect/F&A) as reference rows (Data Model 1 decision #4). Multi-period budgets; line items with `quantity`, `unit_cost`, `total_cost`, `cost_sharing_amount`. CRUD under `/api/v1/proposals/{id}/budget`.

**Testing:**
- `Integration: migration seeds exactly 8 budget categories with correct codes.`
- `Integration: add line item → total_cost = quantity * unit_cost validated.`

#### 6.2 — Budget reconciliation & indirect costs
**What:** Compute totals and apply the organisation's negotiated F&A rate.

**Design:** `budget.summary(proposal_id)` returns per-period and grand totals, direct vs indirect split, indirect computed from `organisations.indirect_cost_rate` on the configured base (`MTDC`/`TDC`). Updates `proposals.total_budget_requested`. Reconciliation guard: indirect lines cannot be entered manually when an auto-rate exists.

**Testing:**
- `Unit: MTDC base excludes equipment & subaward-over-25k from indirect calculation.`
- `Integration: budget summary totals reconcile across 3 periods.`

#### 6.3 — AI budget justification generator
**What:** Generate narrative justifications from structured line items (AI-native differentiator).

**Design:** `POST /api/v1/proposals/{id}/budget/justify` → for each line item (or category), produce `ai_generated_justification` aligned with 2 CFR Part 200 cost principles. Prompt includes the line item, category, effort percentages, and agency. Result saved to `proposal_budget_items.ai_generated_justification`; user edits land in `justification`.

**Testing:**
- `Integration (mocked LLM): justify personnel line → narrative references role, effort %, and salary basis; saved to ai field.`
- `Unit: justification request for empty budget → 409.`

#### 6.4 — Compliance templates & checks
**What:** Template/instance compliance checklists per agency/programme (Data Model 1 decision #8).

**Design:** `compliance_templates` + `compliance_template_items` (with `regulation_reference` e.g. "2 CFR 200.308", "45 CFR 46"); seed NIH R01, NSF, EU Horizon templates. Instantiating creates `proposal_compliance_checks` rows (`status IN unchecked, compliant, non_compliant, not_applicable, needs_review`). `POST /api/v1/proposals/{id}/compliance/instantiate`, `PATCH .../{checkId}`.

**Testing:**
- `Integration: instantiate NIH R01 template → check rows match template items.`
- `Integration: mark item non_compliant with note → persisted, audit logged.`

#### 6.5 — Automated compliance gap detection (AI)
**What:** Cross-check proposal content/budget against parsed FOA requirements and flag gaps.

**Design:** `compliance.detect_gaps(proposal_id)` compares: required sections present & non-empty; section page/word counts within limits; required budget categories present. LLM pass reviews each section against its `guidance_text` and returns `{check_id, verdict, rationale}`. Auto-updates check statuses to `needs_review` with rationale; never auto-marks `compliant` without human confirmation (human-in-the-loop).

**Testing:**
- `Integration: proposal missing a required section → gap reported, corresponding check needs_review.`
- `Integration: section over page limit → flagged with the measured vs allowed pages.`
- `Unit: detector never sets status=compliant automatically.`

---

## Phase 7: Funder Discovery & Opportunity Matching

### Purpose
Ingest live opportunities from external sources and rank them by organisational fit — turning the platform from a drafting tool into a pipeline tool. Depends on the opportunity model (Phase 3) and benefits from the KB profile (Phase 5).

### Tasks

#### 7.1 — Source integration adapters
**What:** Adapters for Simpler Grants.gov, NSF Awards, SAM.gov, Candid.

**Design:** Each adapter implements `OpportunitySource.fetch(since: datetime) -> list[NormalisedOpportunity]`, mapping provider fields to `funding_opportunities` columns. Grants.gov search is unauthenticated; SAM.gov/Candid/ORCID use API keys/OAuth from config. Respect rate limits (SAM.gov 10/day public) with backoff. NSF Awards API used for competitive-landscape data.

**Testing:**
- `Unit (mocked HTTP with recorded fixtures): Grants.gov response → normalised opportunities with CFDA, dates, award ceiling.`
- `Unit: rate-limit 429 → exponential backoff then surfaced error after max retries.`

#### 7.2 — Scheduled polling
**What:** Celery beat tasks that poll sources and upsert opportunities.

**Design:** Periodic task per source; upsert by `(source, grants_gov_opportunity_id|opportunity_number)`; mark closed when past `close_date`. New opportunities trigger match recomputation for opted-in orgs.

**Testing:**
- `Integration (mocked source): poll twice → second run upserts, no duplicates.`
- `Integration: opportunity past close_date → status closed.`

#### 7.3 — Matching & ranking
**What:** Score opportunity fit per organisation.

**Design:** `opportunity_matches` (UNIQUE org+opportunity, `match_score 0–1`, `match_reasons`, `status IN new, interested, pursuing, dismissed`). Score blends eligibility (org_type vs eligible_applicants), semantic similarity between the org's KB/research profile and the opportunity description (pgvector), award-size fit, and deadline feasibility. `GET /api/v1/opportunities/matches?min_score=` returns ranked matches with reasons.

**Testing:**
- `Unit: ineligible org_type → match_score heavily penalised, reason cites eligibility.`
- `Integration: org with cancer-research KB → oncology FOA ranks above unrelated FOA.`
- `Integration: dismiss a match → excluded from default list, audit logged.`

---

## Phase 8: Reviewer Feedback Analysis & Resubmission

### Purpose
Close the loop after a decision: parse reviewer critiques, map them to original review criteria, and recommend specific revisions for resubmission — a feature incumbents handle poorly or not at all.

### Tasks

#### 8.1 — Feedback ingestion & parsing
**What:** Upload reviewer documents; parse into structured per-criterion feedback.

**Design:** `reviewer_feedback` + `reviewer_feedback_criteria` (Data Model 1). Parse the uploaded summary statement into `{reviewer_identifier, overall_score, recommendation, criteria:[{criterion_name, score, comments}]}` via LLM, matching `criterion_name` to the opportunity's `opportunity_review_criteria` where possible. `POST /api/v1/proposals/{id}/feedback` (body: `{document_id, review_round}`).

**Testing:**
- `Integration (mocked LLM + fixture NIH summary statement): parse → 3 criteria (Significance/Innovation/Approach) with scores.`
- `Unit: unmatched criterion name stored verbatim, flagged unmatched.`

#### 8.2 — Resubmission recommendations
**What:** Generate targeted revision recommendations cross-referenced to criteria.

**Design:** For each criticised criterion, `feedback_analysis.recommend()` produces `ai_suggested_revision` referencing the specific proposal section(s) that map to that criterion (via section_type ↔ criterion mapping). Output includes priority ordering by score weight. Creates a resubmission proposal (`submission_type=resubmission`, `prior_proposal_id` set) on request, carrying section content forward.

**Testing:**
- `Integration (mocked LLM): low-scoring Approach criterion → recommendation references the Research Strategy section with concrete edits.`
- `Integration: create resubmission → new proposal links prior, sections copied, status draft.`

---

## Phase 9: Export & Document Generation

### Purpose
Produce submission-ready PDF/Word output with formatting preservation — the final MVP must-have that makes the proposal usable in the real submission portals.

### Tasks

#### 9.1 — Export service
**What:** Render a proposal to Word and PDF per agency formatting rules.

**Design:** `export.render(proposal_id, fmt, template)` assembles ordered sections, applies agency templates (margins, fonts, page limits from `requirements_snapshot`), and produces `.docx` (python-docx) or PDF (HTML→WeasyPrint). Budget rendered as SF-424A-style tables; justification appended. `POST /api/v1/proposals/{id}/export` → returns a document download. Export action recorded in `audit_log`.

**Testing:**
- `Integration: export proposal to docx → file opens, contains all sections in order with headings.`
- `Integration: export to PDF → page count within FOA overall_page_limit, or a warning surfaced if exceeded.`
- `Fixture-based: NIH-template export matches expected section ordering and font.`

#### 9.2 — Compliance pre-export check
**What:** Block/warn on export if gaps exist.

**Design:** Before export, run `compliance.detect_gaps`; if hard failures (missing required section, over hard page limit) return `409` with the list unless `force=true`; soft warnings included in response headers/body.

**Testing:**
- `Integration: export with missing required section → 409 listing the gap.`
- `Integration: export with force=true despite warnings → succeeds, warnings echoed.`

---

## Phase 10: Frontend Application

### Purpose
Deliver the WCAG 2.2 AA web UI tying the API together: dashboard, opportunity browser, proposal editor with streaming AI drafts, budget grids, compliance panel, and feedback analysis. Can be developed in parallel with Phases 6–9 once the Phase 4 API is stable.

### Tasks

#### 10.1 — App shell, auth & API client
**What:** Next.js shell with login, org context, typed API client.

**Design:** Typed client generated from `docs/openapi.json`. Auth via JWT in httpOnly cookie; protected layouts. Accessible nav (skip links, focus management) per WCAG 2.2 AA.

**Testing:**
- `Playwright: login flow → redirected to dashboard; logout clears session.`
- `Playwright (axe): dashboard has no critical accessibility violations.`

#### 10.2 — Opportunity browser & FOA upload
**What:** Browse/import opportunities, upload + parse FOAs, view ranked matches.

**Design:** Opportunity list with match scores/reasons; FOA upload triggers parse, shows parsed requirements when ready (poll task status).

**Testing:**
- `Playwright (mocked API): upload FOA → parsed sections render.`
- `Playwright: matches list sorts by score, dismiss removes item.`

#### 10.3 — Proposal editor
**What:** TipTap section editor with streaming AI draft, inline comments, version history, live limit indicators.

**Design:** Section list from scaffold; "Draft with AI" consumes SSE and streams into the editor; word/page indicators compare against `requirements_snapshot`; comment threads and version restore.

**Testing:**
- `Playwright (mocked SSE): click Draft → text streams in, Accept sets status.`
- `Playwright: over-limit section shows warning indicator.`

#### 10.4 — Budget & compliance panels
**What:** Budget grid with totals/justification and compliance checklist.

**Design:** Editable budget grid (per period/category) with live reconciliation; "Generate justification" per line; compliance checklist with status toggles and gap-detection results.

**Testing:**
- `Playwright: edit line item → totals update; generate justification populates field.`
- `Playwright: compliance gap detection lists missing section.`

---

## Phase 11: Privacy, Security Hardening & Standards Compliance

### Purpose
Make the platform safe for sensitive unpublished research: enforce zero-retention, GDPR data-subject rights, RBAC review, and security controls aligned with NIST SP 800-53 / SOC 2 expectations.

### Tasks

#### 11.1 — Zero-training-retention enforcement
**What:** Guarantee raw prompts/content are not retained beyond opt-in logging.

**Design:** With `zero_retention=true`, `ai_generation_logs` stores metadata only (no `prompt_text`/`generated_text`); use provider zero-retention endpoints/headers where available; document the data flow. Per-org override.

**Testing:**
- `Integration: zero_retention on → no prompt/output text anywhere in DB after a draft.`
- `Integration: org opts in to logging → text retained only for that org.`

#### 11.2 — GDPR data-subject rights
**What:** Export and erasure endpoints.

**Design:** `GET /api/v1/me/export` (machine-readable bundle of the user's data) and `DELETE /api/v1/me` / org-level erasure that purges or anonymises personal data while preserving audit integrity (anonymise actor ids).

**Testing:**
- `Integration: erasure request → personal fields nulled/anonymised, audit rows retain action but not PII.`
- `Integration: data export bundles user's proposals, profile, documents metadata.`

#### 11.3 — Security hardening
**What:** Rate limiting, input limits, dependency scanning, secrets handling.

**Design:** Per-IP and per-token rate limits (Redis); upload size/type limits; CSP and security headers on the web app; CI dependency audit; secrets only via env. Document NIST SP 800-53 control mapping in `docs/security.md`.

**Testing:**
- `Integration: exceed rate limit → 429 with Retry-After.`
- `Integration: oversized upload → 413.`
- `Security: no secrets in repo (CI secret scan passes).`

---

## Phase 12: External Identity Integrations & MCP Server

### Purpose
Reduce data entry and open the platform to the ecosystem: ORCID for investigator profiles, optional Submittable/EU portal hooks, and an MCP server exposing grant data sources to AI agents — the integration surface the market currently lacks.

### Tasks

#### 12.1 — ORCID integration
**What:** OAuth 2.0 connect; sync employment, education, works, funding into researcher profile.

**Design:** Authlib OAuth flow; on connect, populate `researcher_profiles`, `researcher_education`, `researcher_publications`, `researcher_prior_funding` (Data Model 1). Auto-populate investigator data in proposals/biosketch prep (note SciENcv Common Forms requirement).

**Testing:**
- `Integration (mocked ORCID API): connect → education/publications synced, orcid_data_synced_at set.`
- `Unit: token refresh on expiry.`

#### 12.2 — MCP server
**What:** Expose grant data as MCP tools for agents.

**Design:** `mcp` SDK server with tools: `search_opportunities`, `get_requirements`, `retrieve_institutional_memory`, `draft_section`. Auth via scoped API token; org-scoped throughout.

**Testing:**
- `Integration: MCP search_opportunities tool → returns ranked opportunities for the token's org.`
- `Integration: MCP retrieve tool respects org scoping.`

#### 12.3 — Public API documentation
**What:** Publish the OAS 3.1 document and a developer guide.

**Design:** `docs/openapi.json` exported in CI; a `/docs` Swagger UI; quickstart in `docs/api.md`. This is a stated differentiator (no incumbent publishes an API).

**Testing:**
- `CI: openapi.json validates as OAS 3.1 and matches committed copy.`
- `Integration: every route appears in the generated spec.`

---

## Phase Summary & Dependencies

```
Phase 1: Foundation & Skeleton        ─── required by everything
    │
Phase 2: Identity & Multi-Tenancy     ─── requires 1
    │
Phase 3: Opportunities & FOA Parsing  ─── requires 2   (Core Value #1)
    │
Phase 4: Proposals & AI Scaffolding   ─── requires 3   (Core Value #2)
    ├── Phase 5: Institutional Memory / RAG     ─── requires 4 (enhances 4.4)
    ├── Phase 6: Budgets, Justification, Compliance ─── requires 4
    ├── Phase 7: Funder Discovery & Matching    ─── requires 3 (benefits from 5)
    └── Phase 9: Export & Document Generation   ─── requires 4,6
Phase 8: Reviewer Feedback & Resubmission ─── requires 4 (and 3 criteria)
Phase 10: Frontend                     ─── requires 4 API; tracks 5–9 as they land
Phase 11: Privacy & Security           ─── requires 3 (LLM logging) + 2
Phase 12: External Integrations & MCP  ─── requires 2,3,5
```

**Parallelism opportunities:**
- After Phase 4: Phases 5, 6, 7 can be built concurrently (different services, shared models already in place).
- Phase 10 (frontend) can start as soon as the Phase 4 API stabilises and proceed in parallel with backend Phases 5–9.
- Phase 11 (privacy/security) can begin right after Phase 3 introduces LLM logging, in parallel with feature work.
- Phase 8 depends only on Phase 4 (+ Phase 3 criteria) and can run alongside 5–7.

---

## Definition of Done (per phase)

Every phase is complete only when:

1. All tasks implemented as specified.
2. All unit and integration tests pass; new code has tests for happy path and at least one edge case.
3. `ruff check` and `ruff format --check` pass; `mypy` passes for `app/`.
4. Backend `docker-compose up` builds and starts; `/api/v1/health` returns ok.
5. The feature works end-to-end (verified via integration or Playwright e2e as appropriate).
6. New config options added to `Settings` and documented in `.env.example`.
7. New/changed API endpoints appear in the generated `docs/openapi.json` (CI check passes).
8. Alembic migration(s) created for any schema change; `alembic upgrade head` and `downgrade` both run cleanly; reference/seed data migrations included where applicable.
9. Any audit-relevant action writes an `audit_log` row; any LLM call writes an `ai_generation_logs` row (metadata-only under zero-retention).
10. Org-scoping verified: no endpoint can read or write another organisation's data.
11. Frontend additions pass an axe accessibility check (no critical WCAG 2.2 AA violations).
