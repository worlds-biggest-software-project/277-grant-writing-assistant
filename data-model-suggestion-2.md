# Data Model Suggestion 2: Event-Sourced / Audit-First

> Project: Grant Writing Assistant · Created: 2026-05-25

## Philosophy

This model treats every state change in the grant writing lifecycle as an immutable event appended to a central event store. The current state of any proposal, budget, compliance check, or section is derived by replaying the event sequence rather than being stored directly in mutable relational tables. Materialised read models (CQRS pattern) provide fast query access for the UI, but the event log is the single source of truth.

This approach is inspired by event-sourcing patterns used in financial systems, the Open Cap Format (OCF) which uses an event-based architecture to capture lifecycle events for securities, and audit-heavy regulatory environments. In grant writing, the value is immediate: federal grants are subject to audit under 2 CFR Part 200, NIH and NSF routinely ask "what was the budget at time of submission vs. after the revision?", and reviewer feedback analysis benefits from knowing exactly how a proposal section changed between submission rounds. An event-sourced model answers these temporal questions natively.

The CQRS (Command Query Responsibility Segregation) layer separates write operations (append events) from read operations (query materialised views). This allows the AI components -- section drafting, budget justification generation, FOA parsing -- to emit structured events that are processed asynchronously, enabling a responsive UI while preserving a complete audit trail of every AI interaction.

**Best for:** Organisations where full audit trails are mandatory, temporal queries are common ("show me the proposal as it was on March 15"), and AI-generated content must be traceable end-to-end.

**Trade-offs:**
- (+) Complete, immutable audit trail by design -- every change is an event
- (+) Temporal queries are trivial: replay events to any point in time
- (+) AI interactions are first-class events, fully traceable
- (+) Event replay enables analytics on editing patterns, time-to-completion, revision effectiveness
- (+) Natural fit for collaborative editing where multiple users contribute changes
- (-) Higher implementation complexity; developers must understand event sourcing and CQRS
- (-) Eventual consistency between event store and read models requires careful handling
- (-) Debugging materialised view inconsistencies can be challenging
- (-) Storage grows monotonically; snapshots needed for performance on long-lived proposals
- (-) Querying across aggregates (e.g., "all proposals with budget > $1M") requires well-designed read models

---

## Standards Alignment

| Standard | How It's Used |
|----------|---------------|
| OMB Uniform Guidance (2 CFR Part 200) | Audit requirements are satisfied natively -- every budget change is an immutable event with timestamp and actor |
| NIH Application Guide | Proposal section events capture the complete editing history, supporting NIH's requirement to document changes between original and resubmission |
| Open Cap Format (OCF) | Event-based architecture pattern borrowed: lifecycle events capture state transitions for all entity types |
| Grants.gov XML Schema | Funding opportunity ingestion events capture raw XML data alongside parsed fields |
| ORCID | Researcher profile sync events record every ORCID data import/update |
| OCSF (Open Cybersecurity Schema Framework) | Event schema structure influenced by OCSF's activity/category/type taxonomy |
| ISO 8601 | All event timestamps use TIMESTAMPTZ with microsecond precision |

---

## Event Store (Core)

```sql
-- The single source of truth: an append-only event log
CREATE TABLE events (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    aggregate_type VARCHAR(100) NOT NULL, -- 'proposal', 'budget', 'opportunity', 'researcher', 'organisation'
    aggregate_id UUID NOT NULL,           -- the entity this event belongs to
    event_type VARCHAR(200) NOT NULL,     -- e.g., 'proposal.section.drafted', 'budget.item.added'
    event_version INTEGER NOT NULL,       -- schema version of this event type
    sequence_number BIGINT NOT NULL,      -- ordering within the aggregate
    organisation_id UUID NOT NULL,        -- tenant isolation
    actor_id UUID,                        -- user who triggered the event (NULL for system events)
    actor_type VARCHAR(30) NOT NULL DEFAULT 'user' CHECK (actor_type IN ('user', 'system', 'ai_agent')),
    payload JSONB NOT NULL,              -- event-specific data
    metadata JSONB,                       -- request context: IP, user agent, correlation ID
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    UNIQUE (aggregate_id, sequence_number)
);

-- Primary access pattern: replay events for a specific aggregate
CREATE INDEX idx_events_aggregate ON events (aggregate_type, aggregate_id, sequence_number);

-- Tenant-scoped queries
CREATE INDEX idx_events_organisation ON events (organisation_id, created_at);

-- Event type queries for projections and analytics
CREATE INDEX idx_events_type ON events (event_type, created_at);

-- Time-range queries for audit
CREATE INDEX idx_events_created ON events (created_at);

-- GIN index on payload for JSONB queries
CREATE INDEX idx_events_payload ON events USING GIN (payload jsonb_path_ops);
```

---

## Event Type Catalogue

```sql
-- Reference table documenting all valid event types and their payload schemas
CREATE TABLE event_type_catalogue (
    event_type VARCHAR(200) PRIMARY KEY,
    category VARCHAR(100) NOT NULL,       -- 'proposal', 'budget', 'compliance', 'opportunity', etc.
    description TEXT NOT NULL,
    payload_schema JSONB NOT NULL,        -- JSON Schema defining the expected payload structure
    event_version INTEGER NOT NULL DEFAULT 1,
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

-- Example event types and their payload structures:
--
-- 'proposal.created'
-- { "title": "string", "opportunity_id": "uuid?", "pi_user_id": "uuid" }
--
-- 'proposal.section.drafted'
-- { "section_id": "uuid", "section_type": "string", "content": "string",
--   "word_count": "int", "source": "ai|manual" }
--
-- 'proposal.section.revised'
-- { "section_id": "uuid", "old_content_hash": "string", "new_content": "string",
--   "revision_reason": "string?" }
--
-- 'proposal.submitted'
-- { "submission_target": "string", "submitted_by": "uuid", "snapshot_id": "uuid" }
--
-- 'budget.item.added'
-- { "period_number": "int", "category_code": "string", "description": "string",
--   "unit_cost": "decimal", "quantity": "decimal", "total_cost": "decimal" }
--
-- 'budget.justification.generated'
-- { "item_id": "uuid", "model": "string", "prompt": "string",
--   "generated_text": "string", "token_count": "int" }
--
-- 'compliance.check.completed'
-- { "template_item_id": "uuid", "status": "string", "notes": "string?" }
--
-- 'opportunity.ingested'
-- { "source": "string", "opportunity_number": "string", "raw_data": "object" }
--
-- 'opportunity.sections.parsed'
-- { "sections": [{"type": "string", "label": "string", "page_limit": "int?"}] }
--
-- 'reviewer.feedback.imported'
-- { "reviewer_id": "string", "scores": {"significance": 2, "innovation": 3},
--   "comments": "string" }
--
-- 'ai.section.generated'
-- { "section_id": "uuid", "model_provider": "string", "model_name": "string",
--   "prompt_hash": "string", "output_hash": "string", "token_input": "int",
--   "token_output": "int", "latency_ms": "int" }
```

---

## Aggregate Snapshots

```sql
-- Periodic snapshots to avoid replaying full event history
CREATE TABLE aggregate_snapshots (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    aggregate_type VARCHAR(100) NOT NULL,
    aggregate_id UUID NOT NULL,
    sequence_number BIGINT NOT NULL,      -- snapshot taken at this event sequence
    state JSONB NOT NULL,                 -- full materialised state at this point
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    UNIQUE (aggregate_id, sequence_number)
);

CREATE INDEX idx_snapshots_aggregate ON aggregate_snapshots (aggregate_type, aggregate_id, sequence_number DESC);
```

---

## Materialised Read Models (CQRS Projections)

These tables are derived from the event store and can be rebuilt at any time by replaying events.

```sql
-- ============================================================
-- READ MODEL: Organisations
-- ============================================================
CREATE TABLE rm_organisations (
    id UUID PRIMARY KEY,
    name VARCHAR(500) NOT NULL,
    org_type VARCHAR(50) NOT NULL,
    ein VARCHAR(20),
    uei VARCHAR(12),
    country_code CHAR(2) NOT NULL DEFAULT 'US',
    indirect_cost_rate DECIMAL(5,2),
    updated_at TIMESTAMPTZ NOT NULL,
    event_sequence BIGINT NOT NULL       -- last event processed
);

-- ============================================================
-- READ MODEL: Users
-- ============================================================
CREATE TABLE rm_users (
    id UUID PRIMARY KEY,
    organisation_id UUID NOT NULL,
    email VARCHAR(320) NOT NULL,
    full_name VARCHAR(300) NOT NULL,
    orcid_id VARCHAR(20),
    role VARCHAR(50) NOT NULL,
    is_active BOOLEAN NOT NULL DEFAULT TRUE,
    updated_at TIMESTAMPTZ NOT NULL,
    event_sequence BIGINT NOT NULL
);

CREATE INDEX idx_rm_users_org ON rm_users (organisation_id);

-- ============================================================
-- READ MODEL: Funding Opportunities
-- ============================================================
CREATE TABLE rm_funding_opportunities (
    id UUID PRIMARY KEY,
    agency_name VARCHAR(500) NOT NULL,
    agency_abbreviation VARCHAR(50),
    programme_name VARCHAR(500),
    programme_code VARCHAR(50),
    title VARCHAR(1000) NOT NULL,
    opportunity_number VARCHAR(100),
    source VARCHAR(50) NOT NULL,
    status VARCHAR(30) NOT NULL,
    close_date DATE,
    award_ceiling DECIMAL(15,2),
    categories TEXT[],
    section_count INTEGER DEFAULT 0,
    updated_at TIMESTAMPTZ NOT NULL,
    event_sequence BIGINT NOT NULL
);

CREATE INDEX idx_rm_opportunities_status ON rm_funding_opportunities (status);
CREATE INDEX idx_rm_opportunities_close ON rm_funding_opportunities (close_date);

-- ============================================================
-- READ MODEL: Proposals (denormalised for listing/search)
-- ============================================================
CREATE TABLE rm_proposals (
    id UUID PRIMARY KEY,
    organisation_id UUID NOT NULL,
    opportunity_id UUID,
    title VARCHAR(1000) NOT NULL,
    status VARCHAR(30) NOT NULL,
    submission_type VARCHAR(30),
    pi_name VARCHAR(300),
    pi_email VARCHAR(320),
    opportunity_title VARCHAR(1000),
    agency_name VARCHAR(500),
    total_budget DECIMAL(15,2),
    section_count INTEGER DEFAULT 0,
    sections_completed INTEGER DEFAULT 0,
    compliance_total INTEGER DEFAULT 0,
    compliance_passed INTEGER DEFAULT 0,
    target_deadline DATE,
    submitted_at TIMESTAMPTZ,
    created_at TIMESTAMPTZ NOT NULL,
    updated_at TIMESTAMPTZ NOT NULL,
    event_sequence BIGINT NOT NULL
);

CREATE INDEX idx_rm_proposals_org ON rm_proposals (organisation_id);
CREATE INDEX idx_rm_proposals_status ON rm_proposals (status);
CREATE INDEX idx_rm_proposals_deadline ON rm_proposals (target_deadline);

-- ============================================================
-- READ MODEL: Proposal Sections (current content)
-- ============================================================
CREATE TABLE rm_proposal_sections (
    id UUID PRIMARY KEY,
    proposal_id UUID NOT NULL,
    section_type VARCHAR(100) NOT NULL,
    section_label VARCHAR(300) NOT NULL,
    sort_order INTEGER NOT NULL,
    content TEXT,
    word_count INTEGER DEFAULT 0,
    page_limit INTEGER,
    status VARCHAR(30) NOT NULL,
    version_count INTEGER DEFAULT 0,
    last_edited_by_name VARCHAR(300),
    last_edited_at TIMESTAMPTZ,
    updated_at TIMESTAMPTZ NOT NULL,
    event_sequence BIGINT NOT NULL
);

CREATE INDEX idx_rm_sections_proposal ON rm_proposal_sections (proposal_id);

-- ============================================================
-- READ MODEL: Budget Summary (per proposal, per period)
-- ============================================================
CREATE TABLE rm_budget_summary (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    proposal_id UUID NOT NULL,
    period_number INTEGER NOT NULL,
    category_code VARCHAR(20) NOT NULL,
    category_name VARCHAR(200) NOT NULL,
    item_count INTEGER DEFAULT 0,
    total_direct_cost DECIMAL(15,2) DEFAULT 0,
    total_cost_sharing DECIMAL(15,2) DEFAULT 0,
    updated_at TIMESTAMPTZ NOT NULL,
    event_sequence BIGINT NOT NULL,
    UNIQUE (proposal_id, period_number, category_code)
);

CREATE INDEX idx_rm_budget_proposal ON rm_budget_summary (proposal_id);

-- ============================================================
-- READ MODEL: Opportunity Matches
-- ============================================================
CREATE TABLE rm_opportunity_matches (
    id UUID PRIMARY KEY,
    organisation_id UUID NOT NULL,
    opportunity_id UUID NOT NULL,
    opportunity_title VARCHAR(1000),
    agency_name VARCHAR(500),
    match_score DECIMAL(5,4),
    close_date DATE,
    status VARCHAR(30),
    updated_at TIMESTAMPTZ NOT NULL,
    event_sequence BIGINT NOT NULL
);

CREATE INDEX idx_rm_matches_org ON rm_opportunity_matches (organisation_id);
CREATE INDEX idx_rm_matches_score ON rm_opportunity_matches (match_score DESC);

-- ============================================================
-- READ MODEL: Deadlines (flattened from multiple sources)
-- ============================================================
CREATE TABLE rm_deadlines (
    id UUID PRIMARY KEY,
    organisation_id UUID NOT NULL,
    proposal_id UUID,
    proposal_title VARCHAR(1000),
    deadline_type VARCHAR(50) NOT NULL,
    title VARCHAR(500) NOT NULL,
    due_date TIMESTAMPTZ NOT NULL,
    status VARCHAR(30) NOT NULL,
    assigned_to_name VARCHAR(300),
    updated_at TIMESTAMPTZ NOT NULL,
    event_sequence BIGINT NOT NULL
);

CREATE INDEX idx_rm_deadlines_org ON rm_deadlines (organisation_id);
CREATE INDEX idx_rm_deadlines_due ON rm_deadlines (due_date);
```

---

## Projection Tracking

```sql
-- Tracks the last event processed by each projection/read model
CREATE TABLE projection_checkpoints (
    projection_name VARCHAR(100) PRIMARY KEY,
    last_event_id UUID NOT NULL,
    last_sequence BIGINT NOT NULL,
    last_processed_at TIMESTAMPTZ NOT NULL,
    status VARCHAR(30) NOT NULL DEFAULT 'running' CHECK (status IN ('running', 'paused', 'rebuilding', 'error')),
    error_message TEXT,
    updated_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);
```

---

## Example: Temporal Query — Proposal State at a Point in Time

```sql
-- Reconstruct proposal state as of March 15, 2026
-- Start from the most recent snapshot before that date, then replay subsequent events

WITH snapshot AS (
    SELECT state, sequence_number
    FROM aggregate_snapshots
    WHERE aggregate_id = '{{proposal_id}}'
      AND created_at <= '2026-03-15T23:59:59Z'
    ORDER BY sequence_number DESC
    LIMIT 1
),
subsequent_events AS (
    SELECT event_type, payload, created_at
    FROM events
    WHERE aggregate_id = '{{proposal_id}}'
      AND sequence_number > COALESCE((SELECT sequence_number FROM snapshot), 0)
      AND created_at <= '2026-03-15T23:59:59Z'
    ORDER BY sequence_number
)
SELECT * FROM subsequent_events;

-- The application layer applies these events to the snapshot state
-- to produce the proposal as it existed on March 15.
```

---

## Example: AI Content Traceability Query

```sql
-- Find all AI-generated content for a proposal, with the full generation context
SELECT
    e.created_at,
    e.payload->>'section_id' AS section_id,
    e.payload->>'model_provider' AS model_provider,
    e.payload->>'model_name' AS model_name,
    e.payload->>'token_input' AS tokens_in,
    e.payload->>'token_output' AS tokens_out,
    e.payload->>'latency_ms' AS latency_ms,
    -- Check if a subsequent revision event accepted or modified the AI output
    EXISTS (
        SELECT 1 FROM events rev
        WHERE rev.aggregate_id = e.aggregate_id
          AND rev.event_type = 'proposal.section.revised'
          AND rev.payload->>'section_id' = e.payload->>'section_id'
          AND rev.sequence_number > e.sequence_number
    ) AS was_subsequently_revised
FROM events e
WHERE e.aggregate_id = '{{proposal_id}}'
  AND e.event_type = 'ai.section.generated'
ORDER BY e.sequence_number;
```

---

## Example: Budget Change History

```sql
-- Full audit trail of budget changes for a proposal
SELECT
    e.created_at,
    e.event_type,
    e.payload->>'category_code' AS category,
    e.payload->>'description' AS description,
    e.payload->>'total_cost' AS total_cost,
    u.full_name AS changed_by
FROM events e
LEFT JOIN rm_users u ON u.id = e.actor_id
WHERE e.aggregate_id = '{{proposal_id}}'
  AND e.event_type LIKE 'budget.%'
ORDER BY e.sequence_number;
```

---

## Table Count Summary

| Category | Tables | Notes |
|----------|--------|-------|
| Event Store | 1 | Single append-only events table |
| Event Catalogue | 1 | Event type definitions and payload schemas |
| Snapshots | 1 | Periodic aggregate state snapshots |
| Read Models | 9 | Materialised projections for UI queries |
| Projection Tracking | 1 | Checkpoint tracking for each projection |
| **Total** | **13** | Much lower table count; complexity is in event handlers |

---

## Key Design Decisions

1. **Single event store table** — all events for all aggregate types live in one table, partitioned logically by `aggregate_type` and physically by `created_at` (range partitioning recommended for production). This simplifies infrastructure and enables cross-aggregate temporal queries.

2. **Events carry full payload, not diffs** — each event contains all the data needed to understand what happened, not just a delta. This makes events self-contained and readable without needing to reconstruct prior state. The trade-off is larger storage, mitigated by snapshots.

3. **Actor type distinguishes human, system, and AI** — the `actor_type` field explicitly marks whether an event was triggered by a user, a system process (e.g., opportunity ingestion cron), or an AI agent (section generation, compliance check). This is critical for AI transparency and audit compliance.

4. **Materialised read models are disposable** — every `rm_*` table can be dropped and rebuilt from the event store. This allows schema evolution on read models without data migration. New reporting needs just create a new projection.

5. **Aggregate snapshots for performance** — proposals with hundreds of section edits would be slow to reconstruct from events alone. Snapshots are taken periodically (e.g., every 50 events or on submission) and stored as JSONB, providing a fast starting point for event replay.

6. **Event version field enables schema evolution** — when the payload structure for an event type changes, the `event_version` is incremented. Projections handle multiple versions of the same event type, ensuring backward compatibility without rewriting historical events.

7. **JSONB payload with GIN index** — the event payload is flexible JSONB rather than typed columns, allowing each event type to carry different data. The GIN index supports efficient queries like "find all events where payload contains a specific section_id".

8. **Projection checkpoints enable reliable rebuilds** — each read model tracks which event it last processed. If a projection falls behind (server restart, error), it resumes from the checkpoint rather than replaying the entire event history.
