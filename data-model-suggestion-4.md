# Data Model Suggestion 4: Document-Oriented with Relational Anchors

> Project: Grant Writing Assistant · Created: 2026-05-25

## Philosophy

This model treats each grant proposal as a rich, self-contained document -- a nested JSON structure that captures the entire proposal state (sections, budget, team, compliance, metadata) in a single `proposal_document` column. Relational tables serve only as anchors for cross-document queries, multi-tenancy, and foreign-key integrity (organisations, users, opportunities). The proposal itself is a "living document" that can be read, written, versioned, and exported as a single unit.

This approach draws from document-oriented database design (MongoDB, CouchDB) but implements it within PostgreSQL using JSONB, preserving the ability to JOIN with relational anchors when needed. The pattern is used by content management systems, form builders, and collaborative editing tools where the document structure varies per instance and must be treated holistically. Notion, Airtable, and Google Docs all treat documents as first-class nested objects rather than normalised table rows.

For a grant writing assistant, the document-oriented approach matches how users think about proposals: as a single coherent document with sections, not as a collection of rows spread across 30 tables. It also matches how proposals are submitted -- as a single PDF or form upload -- and how they are versioned -- as complete snapshots at submission time. The AI components benefit too: feeding a complete proposal document to an LLM for analysis or revision is straightforward when the entire state is in one JSON object.

**Best for:** Teams that prioritise simplicity, rapid iteration, and treating proposals as holistic documents rather than decomposed database entities. Ideal for an AI-first product where proposals are frequently serialised for LLM processing.

**Trade-offs:**
- (+) Extremely low table count (~10) -- fastest path to a working product
- (+) Entire proposal state readable/writable as a single JSON document
- (+) Natural fit for LLM integration: serialize the proposal document and pass it to the model
- (+) Document versioning is trivial: snapshot the entire JSONB and store it
- (+) Schema changes to proposal structure require zero database migrations
- (-) Cross-proposal queries are expensive (e.g., "total budget across all proposals" requires JSONB extraction)
- (-) No database-level referential integrity within the document (e.g., team member user IDs)
- (-) Large JSONB documents can cause TOAST performance issues if they exceed ~1MB
- (-) Application must enforce all business rules; the database provides no structural validation
- (-) Concurrent editing of different proposal sections requires application-level conflict resolution

---

## Standards Alignment

| Standard | How It's Used |
|----------|---------------|
| OMB Uniform Guidance (2 CFR Part 200) | Budget structure within proposal documents follows SF-424A categories; validation enforced at application layer |
| NIH Application Guide | Proposal document templates define NIH-specific section structure, page limits, and formatting rules |
| NSF PAPPG | Alternative template for NSF proposals with different section definitions |
| Grants.gov XML Schema | Funding opportunities store raw XML in JSONB; proposal export can generate Grants.gov-compatible XML |
| ORCID | User profiles include ORCID data synced as nested JSON |
| JSON Schema (Draft 2020-12) | Proposal document structure validated against JSON Schema definitions stored in templates |
| ISO 8601 | All timestamps within documents use ISO 8601 format strings |

---

## Relational Anchors

```sql
-- ============================================================
-- Organisations (relational anchor for multi-tenancy)
-- ============================================================
CREATE TABLE organisations (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    name VARCHAR(500) NOT NULL,
    org_type VARCHAR(50) NOT NULL,
    identifiers JSONB NOT NULL DEFAULT '{}',
    -- { "ein": "...", "uei": "...", "ror_id": "..." }
    settings JSONB NOT NULL DEFAULT '{}',
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE INDEX idx_organisations_name ON organisations (name);

-- ============================================================
-- Users (relational anchor for authentication and permissions)
-- ============================================================
CREATE TABLE users (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organisation_id UUID NOT NULL REFERENCES organisations(id),
    email VARCHAR(320) NOT NULL UNIQUE,
    full_name VARCHAR(300) NOT NULL,
    role VARCHAR(50) NOT NULL,
    is_active BOOLEAN NOT NULL DEFAULT TRUE,
    profile JSONB NOT NULL DEFAULT '{}',
    /*
    {
      "orcid_id": "0000-0002-1234-5678",
      "era_commons_id": "JSMITH",
      "title": "Dr.",
      "department": "Biology",
      "education": [...],
      "publications": [...],
      "prior_funding": [...],
      "research_interests": ["genomics", "CRISPR"]
    }
    */
    last_login_at TIMESTAMPTZ,
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE INDEX idx_users_org ON users (organisation_id);

-- ============================================================
-- Funding Opportunities (relational anchor for discovery)
-- ============================================================
CREATE TABLE funding_opportunities (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    agency_name VARCHAR(500) NOT NULL,
    agency_abbreviation VARCHAR(50),
    title VARCHAR(1000) NOT NULL,
    opportunity_number VARCHAR(100),
    source VARCHAR(50) NOT NULL,
    status VARCHAR(30) NOT NULL DEFAULT 'open',
    close_date DATE,
    award_ceiling DECIMAL(15,2),
    details JSONB NOT NULL DEFAULT '{}',
    raw_source_data JSONB,
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE INDEX idx_opportunities_status ON funding_opportunities (status);
CREATE INDEX idx_opportunities_close ON funding_opportunities (close_date);
CREATE INDEX idx_opportunities_agency ON funding_opportunities (agency_abbreviation);
CREATE INDEX idx_opportunities_details ON funding_opportunities USING GIN (details jsonb_path_ops);
```

---

## Proposal Documents (Core)

```sql
-- ============================================================
-- The proposal document: the heart of the model
-- ============================================================
CREATE TABLE proposals (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organisation_id UUID NOT NULL REFERENCES organisations(id),
    opportunity_id UUID REFERENCES funding_opportunities(id),
    pi_user_id UUID NOT NULL REFERENCES users(id),

    -- Indexed summary fields for listing and filtering
    title VARCHAR(1000) NOT NULL,
    status VARCHAR(30) NOT NULL DEFAULT 'draft',
    grant_type VARCHAR(50),              -- 'nih_r01', 'nsf_standard', etc.
    total_budget DECIMAL(15,2),
    target_deadline DATE,
    submitted_at TIMESTAMPTZ,

    -- THE DOCUMENT: complete proposal state as nested JSON
    document JSONB NOT NULL DEFAULT '{}',
    /*
    {
      "metadata": {
        "submission_type": "new",
        "prior_proposal_id": null,
        "award_number": null,
        "internal_reference": "2026-BIO-001",
        "tags": ["genomics", "R01", "CRISPR"],
        "created_at": "2026-05-01T10:00:00Z",
        "last_modified_at": "2026-05-20T15:30:00Z"
      },

      "abstract": "This proposal seeks to develop novel CRISPR-based...",
      "lay_summary": "We aim to create a new gene editing tool...",

      "team": [
        {
          "user_id": "uuid-1",
          "name": "Dr. Jane Smith",
          "role": "pi",
          "effort_percent": 30,
          "is_key_personnel": true,
          "biosketch": {
            "personal_statement": "I have 15 years of experience...",
            "positions_and_honors": [...],
            "contributions": [...],
            "synergistic_activities": [...]
          }
        },
        {
          "user_id": "uuid-2",
          "name": "Dr. John Doe",
          "role": "co_pi",
          "effort_percent": 20,
          "is_key_personnel": true,
          "biosketch": {...}
        }
      ],

      "sections": [
        {
          "key": "specific_aims",
          "label": "Specific Aims",
          "sort_order": 1,
          "page_limit": 1,
          "is_required": true,
          "status": "approved",
          "content": "# Specific Aims\n\nThe long-term goal of this research...",
          "word_count": 450,
          "last_edited_by": "uuid-1",
          "last_edited_at": "2026-05-18T14:00:00Z"
        },
        {
          "key": "research_strategy",
          "label": "Research Strategy",
          "sort_order": 2,
          "page_limit": 12,
          "is_required": true,
          "status": "in_progress",
          "subsections": [
            {
              "key": "significance",
              "label": "Significance",
              "content": "Cancer remains the second leading cause...",
              "word_count": 1200
            },
            {
              "key": "innovation",
              "label": "Innovation",
              "content": "Our approach is innovative in three ways...",
              "word_count": 800
            },
            {
              "key": "approach",
              "label": "Approach",
              "content": null,
              "word_count": 0
            }
          ],
          "word_count": 2000,
          "last_edited_by": "uuid-1",
          "last_edited_at": "2026-05-20T15:30:00Z"
        }
      ],

      "budget": {
        "periods": [
          {
            "period_number": 1,
            "start_date": "2027-01-01",
            "end_date": "2027-12-31",
            "line_items": [
              {
                "id": "budget-item-1",
                "category": "personnel",
                "description": "PI - Dr. Jane Smith (3 calendar months)",
                "quantity": 1,
                "unit_cost": 55475.00,
                "total_cost": 55475.00,
                "cost_sharing": 0,
                "justification": "The PI will dedicate 25% effort..."
              },
              {
                "id": "budget-item-2",
                "category": "fringe",
                "description": "PI Fringe Benefits (28%)",
                "quantity": 1,
                "unit_cost": 15533.00,
                "total_cost": 15533.00,
                "cost_sharing": 0,
                "justification": "Fringe rate per negotiated agreement..."
              }
            ],
            "total_direct": 250000.00,
            "total_indirect": 100000.00,
            "total_cost_sharing": 0,
            "grand_total": 350000.00
          }
        ],
        "subawards": [
          {
            "name": "University of Michigan",
            "pi": "Dr. Alice Johnson",
            "total": 150000.00,
            "scope": "Provide expertise in computational modeling...",
            "periods": [
              {"period": 1, "amount": 75000},
              {"period": 2, "amount": 75000}
            ]
          }
        ],
        "total_all_periods": 500000.00
      },

      "compliance": {
        "checklist": [
          {"key": "human_subjects", "label": "Human Subjects (45 CFR 46)", "status": "compliant", "notes": "IRB Protocol #2026-001 approved", "checked_at": "2026-05-15"},
          {"key": "vertebrate_animals", "label": "Vertebrate Animals", "status": "not_applicable"},
          {"key": "biosketch_sciencv", "label": "Biosketches via SciENcv", "status": "compliant"},
          {"key": "font_size", "label": "Font >= 11pt", "status": "compliant"},
          {"key": "page_limits", "label": "All sections within limits", "status": "needs_review"}
        ],
        "summary": {"total": 5, "compliant": 3, "non_compliant": 0, "needs_review": 1, "not_applicable": 1}
      },

      "reviewer_feedback": [
        {
          "round": 1,
          "received_at": "2026-03-01",
          "overall_score": 25,
          "reviewers": [
            {
              "id": "reviewer_1",
              "scores": {"significance": 2, "innovation": 3, "approach": 2},
              "strengths": ["Strong preliminary data"],
              "weaknesses": ["Sample size justification weak"],
              "comments": "This proposal has merit but..."
            }
          ],
          "ai_revision_suggestions": [
            {"section": "approach", "issue": "Sample size", "suggestion": "Add power analysis...", "priority": "high"}
          ]
        }
      ],

      "ai_interactions": [
        {
          "timestamp": "2026-05-10T10:30:00Z",
          "type": "section_draft",
          "section_key": "specific_aims",
          "model": "claude-opus-4-6",
          "prompt_summary": "Draft Specific Aims for CRISPR therapeutic...",
          "tokens_in": 3200,
          "tokens_out": 1800,
          "accepted": true
        }
      ]
    }
    */

    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE INDEX idx_proposals_org ON proposals (organisation_id);
CREATE INDEX idx_proposals_status ON proposals (status);
CREATE INDEX idx_proposals_pi ON proposals (pi_user_id);
CREATE INDEX idx_proposals_deadline ON proposals (target_deadline);
CREATE INDEX idx_proposals_grant_type ON proposals (grant_type);
CREATE INDEX idx_proposals_document ON proposals USING GIN (document jsonb_path_ops);
```

---

## Proposal Snapshots (Versioning)

```sql
-- Complete document snapshots at key milestones
CREATE TABLE proposal_snapshots (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    proposal_id UUID NOT NULL REFERENCES proposals(id),
    snapshot_type VARCHAR(50) NOT NULL CHECK (snapshot_type IN (
        'auto_save', 'manual_save', 'pre_submission', 'submitted',
        'resubmission_baseline', 'milestone'
    )),
    version_label VARCHAR(200),          -- "v1.0 - Initial Submission", "v2.0 - Resubmission"
    document JSONB NOT NULL,             -- full document state at this point
    created_by UUID REFERENCES users(id),
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE INDEX idx_snapshots_proposal ON proposal_snapshots (proposal_id, created_at DESC);
CREATE INDEX idx_snapshots_type ON proposal_snapshots (snapshot_type);
```

---

## Grant Type Templates

```sql
-- Document templates defining the expected structure for each grant type
CREATE TABLE grant_type_templates (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    code VARCHAR(50) NOT NULL UNIQUE,
    name VARCHAR(200) NOT NULL,
    agency VARCHAR(200) NOT NULL,
    description TEXT,

    -- The template document: a proposal document with empty content
    -- but fully defined structure (sections, budget categories, compliance items)
    template_document JSONB NOT NULL,
    /*
    Same structure as proposals.document but with:
    - sections[].content = null (empty, to be filled)
    - budget.periods = [] (empty)
    - compliance.checklist populated with all required checks
    - team = [] (empty)
    */

    -- JSON Schema for validating proposal documents of this type
    validation_schema JSONB,

    is_active BOOLEAN NOT NULL DEFAULT TRUE,
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);
```

---

## Documents (Attachments)

```sql
CREATE TABLE documents (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organisation_id UUID NOT NULL REFERENCES organisations(id),
    proposal_id UUID REFERENCES proposals(id),
    uploaded_by UUID NOT NULL REFERENCES users(id),
    file_name VARCHAR(500) NOT NULL,
    file_type VARCHAR(50) NOT NULL,
    document_type VARCHAR(50) NOT NULL,
    storage_path VARCHAR(1000) NOT NULL,
    file_size_bytes BIGINT,
    metadata JSONB NOT NULL DEFAULT '{}',
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE INDEX idx_documents_org ON documents (organisation_id);
CREATE INDEX idx_documents_proposal ON documents (proposal_id);
```

---

## Opportunity Matching

```sql
CREATE TABLE opportunity_matches (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organisation_id UUID NOT NULL REFERENCES organisations(id),
    opportunity_id UUID NOT NULL REFERENCES funding_opportunities(id),
    match_score DECIMAL(5,4),
    status VARCHAR(30) NOT NULL DEFAULT 'new',
    match_details JSONB NOT NULL DEFAULT '{}',
    assigned_to UUID REFERENCES users(id),
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    UNIQUE (organisation_id, opportunity_id)
);

CREATE INDEX idx_matches_org ON opportunity_matches (organisation_id);
CREATE INDEX idx_matches_score ON opportunity_matches (match_score DESC);
```

---

## Knowledge Base

```sql
CREATE TABLE knowledge_entries (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organisation_id UUID NOT NULL REFERENCES organisations(id),
    source_type VARCHAR(50) NOT NULL,
    source_proposal_id UUID REFERENCES proposals(id),
    title VARCHAR(500),
    content TEXT NOT NULL,
    content_embedding VECTOR(1536),
    metadata JSONB NOT NULL DEFAULT '{}',
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE INDEX idx_knowledge_org ON knowledge_entries (organisation_id);
CREATE INDEX idx_knowledge_embedding ON knowledge_entries USING ivfflat (content_embedding vector_cosine_ops);
CREATE INDEX idx_knowledge_metadata ON knowledge_entries USING GIN (metadata jsonb_path_ops);
```

---

## Deadlines

```sql
CREATE TABLE deadlines (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organisation_id UUID NOT NULL REFERENCES organisations(id),
    proposal_id UUID REFERENCES proposals(id),
    opportunity_id UUID REFERENCES funding_opportunities(id),
    title VARCHAR(500) NOT NULL,
    deadline_type VARCHAR(50) NOT NULL,
    due_date TIMESTAMPTZ NOT NULL,
    status VARCHAR(30) NOT NULL DEFAULT 'upcoming',
    assigned_to UUID REFERENCES users(id),
    details JSONB NOT NULL DEFAULT '{}',
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE INDEX idx_deadlines_org ON deadlines (organisation_id);
CREATE INDEX idx_deadlines_due ON deadlines (due_date);
```

---

## Audit Log

```sql
CREATE TABLE audit_log (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organisation_id UUID NOT NULL,
    user_id UUID,
    entity_type VARCHAR(100) NOT NULL,
    entity_id UUID NOT NULL,
    action VARCHAR(30) NOT NULL,
    changes JSONB NOT NULL,
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE INDEX idx_audit_org ON audit_log (organisation_id);
CREATE INDEX idx_audit_entity ON audit_log (entity_type, entity_id);
CREATE INDEX idx_audit_created ON audit_log (created_at);
```

---

## Example: Creating a Proposal from a Template

```sql
-- 1. Read the template for an NIH R01
SELECT template_document FROM grant_type_templates WHERE code = 'nih_r01';

-- 2. The application populates the template with proposal-specific data
-- and inserts the complete document

INSERT INTO proposals (
    organisation_id, opportunity_id, pi_user_id,
    title, status, grant_type, target_deadline, document
)
VALUES (
    '{{org_id}}', '{{opp_id}}', '{{pi_id}}',
    'Novel CRISPR-Based Therapeutic Approaches',
    'draft', 'nih_r01', '2026-09-05',
    -- document is the template_document with metadata populated
    jsonb_set(
        (SELECT template_document FROM grant_type_templates WHERE code = 'nih_r01'),
        '{metadata}',
        '{"submission_type": "new", "internal_reference": "2026-BIO-001"}'::jsonb
    )
);
```

---

## Example: Serialising a Proposal for LLM Processing

```sql
-- Fetch the complete proposal as a single JSON document for AI analysis
-- This is the primary advantage of the document-oriented approach:
-- no JOINs, no assembly -- just read one column

SELECT
    p.title,
    p.document,
    u.full_name AS pi_name,
    fo.title AS opportunity_title,
    fo.details AS opportunity_details
FROM proposals p
JOIN users u ON u.id = p.pi_user_id
LEFT JOIN funding_opportunities fo ON fo.id = p.opportunity_id
WHERE p.id = '{{proposal_id}}';

-- The application can pass p.document directly to the LLM
-- for tasks like:
--   - "Review this proposal for compliance gaps"
--   - "Generate a budget justification for all line items"
--   - "Compare this draft against the funding opportunity requirements"
```

---

## Example: Comparing Proposal Versions

```sql
-- Compare the current proposal with the submitted version
-- to see what changed during revision

SELECT
    p.document AS current_version,
    ps.document AS submitted_version,
    ps.version_label,
    ps.created_at AS submitted_at
FROM proposals p
JOIN proposal_snapshots ps ON ps.proposal_id = p.id
WHERE p.id = '{{proposal_id}}'
  AND ps.snapshot_type = 'submitted'
ORDER BY ps.created_at DESC
LIMIT 1;

-- The application computes a JSON diff between the two documents
-- to show exactly what changed (sections edited, budget modified, etc.)
```

---

## Example: Cross-Proposal Budget Query (JSONB Extraction)

```sql
-- Total budget requested across all active proposals
-- This is more complex than in the normalised model, but still feasible

SELECT
    p.title,
    p.grant_type,
    p.total_budget,  -- denormalised for this exact query
    (p.document->'budget'->>'total_all_periods')::decimal AS budget_from_document,
    jsonb_array_length(p.document->'budget'->'periods') AS budget_periods,
    p.status
FROM proposals p
WHERE p.organisation_id = '{{org_id}}'
  AND p.status IN ('draft', 'in_review', 'submitted')
ORDER BY p.total_budget DESC;
```

---

## Table Count Summary

| Category | Tables | Notes |
|----------|--------|-------|
| Organisations & Users | 2 | Relational anchors with JSONB profiles |
| Funding Opportunities | 1 | Relational search fields + JSONB details |
| Proposals | 1 | Complete proposal as JSONB document |
| Proposal Snapshots | 1 | Full document versioning |
| Grant Type Templates | 1 | Structure templates with validation schemas |
| Documents | 1 | File attachment metadata |
| Opportunity Matching | 1 | Match scores and details |
| Knowledge Base | 1 | Institutional memory with vector embeddings |
| Deadlines | 1 | Milestone tracking |
| Audit Log | 1 | Change tracking |
| **Total** | **11** | Minimal table count; complexity is in the document structure |

---

## Key Design Decisions

1. **Proposal as a single JSONB document** — the entire proposal state (sections, budget, team, compliance, feedback, AI interactions) lives in one `document` column. This is the most radical departure from traditional relational design and the defining characteristic of this model. It makes proposals self-contained, portable, and easy to serialise for AI processing.

2. **Denormalised summary fields alongside the document** — `title`, `status`, `total_budget`, `target_deadline`, and `grant_type` are stored as typed relational columns even though they also exist in the document. This enables fast listing queries and index-based filtering without extracting from JSONB.

3. **Snapshot-based versioning** — rather than tracking individual field changes, this model takes full document snapshots at meaningful milestones (manual save, pre-submission, submitted). This is simpler than event sourcing but uses more storage. A typical proposal might have 10-50 snapshots over its lifecycle.

4. **Templates as empty documents** — grant type templates are stored as complete proposal documents with null content. Creating a new proposal from a template is a copy operation, not a schema interpretation. This means the application logic for creating proposals is trivially simple.

5. **JSON Schema validation** — since the database cannot enforce document structure, the `validation_schema` column on templates stores a JSON Schema definition that the application uses to validate proposal documents before saving. This provides structural validation without database constraints.

6. **Optimistic concurrency for collaborative editing** — with multiple users editing different proposal sections simultaneously, the application must implement optimistic locking (compare-and-swap on `updated_at`) or operational transform. This is the primary complexity cost of the document-oriented approach.

7. **GIN index on the full document** — the `jsonb_path_ops` GIN index on `proposals.document` enables containment queries across the entire document, but with performance caveats on very large documents. For proposals over ~500KB, selective indexing on extracted fields may be needed.

8. **Knowledge base remains relational** — despite the document-oriented philosophy, the knowledge base uses separate rows per content chunk (not one document per organisation) because vector similarity search requires per-chunk embeddings. This is a pragmatic concession to how semantic search works.
