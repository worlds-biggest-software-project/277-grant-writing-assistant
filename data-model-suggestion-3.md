# Data Model Suggestion 3: Hybrid Relational + JSONB

> Project: Grant Writing Assistant · Created: 2026-05-25

## Philosophy

This model uses a relational backbone for the core entities that are well-defined and stable (organisations, users, proposals, budget periods) while employing PostgreSQL JSONB columns for data that varies by grant type, agency, jurisdiction, or evolves rapidly. The key insight is that grant applications differ enormously in structure: an NIH R01 has Specific Aims, Research Strategy, and Biographical Sketch sections; an NSF proposal has Project Description, Broader Impacts, and Data Management Plan; an EU Horizon Europe proposal has Excellence, Impact, and Implementation sections; and a private foundation LOI might have free-form fields entirely. Rather than modelling every possible section type, compliance rule, and budget format as separate tables, this model stores the variable parts in JSONB with validation enforced at the application layer.

This approach is widely used in multi-tenant SaaS platforms that serve diverse customer segments. Shopify, Stripe, and Notion all use hybrid relational+JSONB schemas where core business logic runs on typed columns and customer-specific or product-specific extensions live in JSON. For a grant writing assistant that must support NIH, NSF, SBIR, EU Horizon, and foundation grants from day one, JSONB provides the flexibility to handle structural differences without a migration for every new grant type.

The model is designed for rapid MVP development. A small team can ship a working product with ~20 tables and extend the JSONB schemas as they learn more about each grant type. The relational core ensures data integrity where it matters most (budget totals, user permissions, proposal status), while JSONB absorbs the domain's inherent variability.

**Best for:** Startups and small teams building an MVP that must support multiple grant types from the start, with the flexibility to add new formats without schema migrations.

**Trade-offs:**
- (+) Low table count (~20) accelerates initial development and reduces migration burden
- (+) New grant types are added by defining JSONB templates, not altering the schema
- (+) JSONB containment queries and GIN indexes provide adequate search performance
- (+) Relational core still enforces integrity on critical fields (budgets, deadlines, permissions)
- (+) Natural fit for storing parsed FOA requirements that vary wildly between agencies
- (-) JSONB fields lack database-level type enforcement; validation shifts to the application
- (-) Complex cross-entity queries on JSONB fields are slower than on typed columns
- (-) Schema documentation requires discipline; JSONB structures can drift without governance
- (-) Reporting and analytics on JSONB data requires more complex queries (jsonb_path_query, containment operators)

---

## Standards Alignment

| Standard | How It's Used |
|----------|---------------|
| OMB Uniform Guidance (2 CFR Part 200) | Budget category codes are stored as typed fields; SF-424A structure is a JSONB template in `grant_type_templates` |
| NIH Application Guide | NIH proposal structure stored as a JSONB template defining sections, page limits, and formatting rules |
| NSF PAPPG | NSF-specific template with different sections and review criteria |
| EU Horizon Europe | EU template with Excellence/Impact/Implementation structure |
| Grants.gov XML Schema | Raw XML data preserved in JSONB alongside parsed fields |
| ORCID | Researcher ORCID data synced into JSONB `external_profiles` field |
| JSON Schema (Draft 2020-12) | JSONB template validation uses JSON Schema definitions |
| ISO 3166 | Country/jurisdiction codes in relational columns |

---

## Grant Type Templates

```sql
-- Defines the structure for each grant type (NIH R01, NSF Standard, EU Horizon, etc.)
-- This is the key table that enables multi-format support without schema changes
CREATE TABLE grant_type_templates (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    name VARCHAR(200) NOT NULL,          -- "NIH R01", "NSF Standard Grant", "EU Horizon RIA"
    agency VARCHAR(200) NOT NULL,
    code VARCHAR(50) NOT NULL UNIQUE,    -- "nih_r01", "nsf_standard", "eu_horizon_ria"
    description TEXT,

    -- JSONB defining the expected proposal sections for this grant type
    sections_template JSONB NOT NULL,
    /*
    Example for NIH R01:
    [
      {"key": "specific_aims", "label": "Specific Aims", "page_limit": 1, "required": true, "sort": 1},
      {"key": "research_strategy", "label": "Research Strategy", "page_limit": 12, "required": true, "sort": 2,
       "subsections": [
         {"key": "significance", "label": "Significance"},
         {"key": "innovation", "label": "Innovation"},
         {"key": "approach", "label": "Approach"}
       ]},
      {"key": "bibliography", "label": "Bibliography & References Cited", "page_limit": null, "required": true, "sort": 3},
      {"key": "facilities", "label": "Facilities & Other Resources", "page_limit": null, "required": true, "sort": 4},
      {"key": "equipment", "label": "Equipment", "page_limit": null, "required": true, "sort": 5},
      {"key": "biosketch", "label": "Biographical Sketch", "page_limit": 5, "required": true, "sort": 6, "per_person": true},
      {"key": "budget_justification", "label": "Budget Justification", "page_limit": null, "required": true, "sort": 7}
    ]
    */

    -- JSONB defining budget categories and rules
    budget_template JSONB NOT NULL,
    /*
    Example (aligned with SF-424A):
    {
      "categories": [
        {"code": "personnel", "label": "Personnel", "is_direct": true},
        {"code": "fringe", "label": "Fringe Benefits", "is_direct": true},
        {"code": "travel", "label": "Travel", "is_direct": true},
        {"code": "equipment", "label": "Equipment", "is_direct": true, "threshold": 5000},
        {"code": "supplies", "label": "Supplies", "is_direct": true},
        {"code": "contractual", "label": "Contractual", "is_direct": true},
        {"code": "other", "label": "Other Direct Costs", "is_direct": true},
        {"code": "indirect", "label": "Indirect Costs (F&A)", "is_direct": false}
      ],
      "max_periods": 5,
      "period_months": 12,
      "salary_cap": 221900
    }
    */

    -- JSONB defining compliance checklist items
    compliance_template JSONB NOT NULL,
    /*
    Example for NIH:
    [
      {"key": "human_subjects", "label": "Human Subjects (45 CFR 46)", "category": "Regulatory"},
      {"key": "vertebrate_animals", "label": "Vertebrate Animals", "category": "Regulatory"},
      {"key": "biohazards", "label": "Select Agent Research", "category": "Regulatory"},
      {"key": "font_size", "label": "Font size >= 11pt Arial/Georgia/Helvetica", "category": "Formatting"},
      {"key": "margins", "label": "Margins >= 0.5 inches", "category": "Formatting"},
      {"key": "page_limits", "label": "All sections within page limits", "category": "Formatting"},
      {"key": "biosketch_sciencv", "label": "Biosketches generated via SciENcv", "category": "Personnel"}
    ]
    */

    -- JSONB defining review criteria and weights
    review_criteria JSONB,
    /*
    [
      {"key": "significance", "label": "Significance", "weight": 0.20},
      {"key": "investigators", "label": "Investigator(s)", "weight": 0.20},
      {"key": "innovation", "label": "Innovation", "weight": 0.20},
      {"key": "approach", "label": "Approach", "weight": 0.20},
      {"key": "environment", "label": "Environment", "weight": 0.20}
    ]
    */

    is_active BOOLEAN NOT NULL DEFAULT TRUE,
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);
```

---

## Organisation and User Management

```sql
CREATE TABLE organisations (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    name VARCHAR(500) NOT NULL,
    org_type VARCHAR(50) NOT NULL,
    identifiers JSONB NOT NULL DEFAULT '{}',
    /*
    {
      "ein": "12-3456789",
      "uei": "ABC123DEF456",
      "duns": "123456789",
      "cage_code": "1ABC2",
      "ror_id": "https://ror.org/01234abcd",
      "sam_gov_status": "active",
      "sam_gov_expiry": "2027-03-15"
    }
    */
    address JSONB NOT NULL DEFAULT '{}',
    /*
    {
      "country_code": "US",
      "state": "Massachusetts",
      "city": "Cambridge",
      "postal_code": "02139",
      "street": "77 Massachusetts Ave"
    }
    */
    indirect_cost_rate DECIMAL(5,2),
    indirect_cost_base VARCHAR(50),
    settings JSONB NOT NULL DEFAULT '{}',
    /*
    {
      "default_grant_type": "nih_r01",
      "default_currency": "USD",
      "branding": {"logo_url": "...", "primary_color": "#003366"},
      "ai_preferences": {"model_provider": "anthropic", "model": "claude-opus-4-6"}
    }
    */
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE INDEX idx_organisations_name ON organisations (name);
CREATE INDEX idx_organisations_identifiers ON organisations USING GIN (identifiers jsonb_path_ops);

CREATE TABLE users (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organisation_id UUID NOT NULL REFERENCES organisations(id),
    email VARCHAR(320) NOT NULL UNIQUE,
    full_name VARCHAR(300) NOT NULL,
    role VARCHAR(50) NOT NULL,
    is_active BOOLEAN NOT NULL DEFAULT TRUE,
    external_profiles JSONB NOT NULL DEFAULT '{}',
    /*
    {
      "orcid_id": "0000-0002-1234-5678",
      "orcid_synced_at": "2026-05-20T14:30:00Z",
      "era_commons_id": "JSMITH",
      "nsf_id": "000123456",
      "google_scholar_id": "abc123def",
      "scopus_id": "12345678901"
    }
    */
    researcher_profile JSONB NOT NULL DEFAULT '{}',
    /*
    {
      "title": "Dr.",
      "department": "Department of Biology",
      "research_interests": ["genomics", "computational biology", "CRISPR"],
      "h_index": 42,
      "education": [
        {"institution": "MIT", "degree": "PhD", "field": "Biology", "year": 2015},
        {"institution": "Stanford", "degree": "BS", "field": "Biochemistry", "year": 2010}
      ],
      "publications_count": 87,
      "recent_publications": [
        {"title": "...", "journal": "Nature", "doi": "10.1038/...", "year": 2026}
      ]
    }
    */
    notification_preferences JSONB NOT NULL DEFAULT '{}',
    last_login_at TIMESTAMPTZ,
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE INDEX idx_users_organisation ON users (organisation_id);
CREATE INDEX idx_users_email ON users (email);
CREATE INDEX idx_users_profiles ON users USING GIN (external_profiles jsonb_path_ops);
```

---

## Funding Opportunities

```sql
CREATE TABLE funding_opportunities (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    title VARCHAR(1000) NOT NULL,
    opportunity_number VARCHAR(100),
    source VARCHAR(50) NOT NULL,          -- 'grants_gov', 'nih_guide', 'nsf', 'eu_horizon', 'candid', 'manual'
    status VARCHAR(30) NOT NULL DEFAULT 'open',
    grant_type_code VARCHAR(50) REFERENCES grant_type_templates(code),

    -- Core structured fields for search and filtering
    agency_name VARCHAR(500) NOT NULL,
    agency_abbreviation VARCHAR(50),
    programme_name VARCHAR(500),
    cfda_number VARCHAR(20),
    close_date DATE,
    open_date DATE,
    award_floor DECIMAL(15,2),
    award_ceiling DECIMAL(15,2),

    -- All the variable details go in JSONB
    details JSONB NOT NULL DEFAULT '{}',
    /*
    {
      "description": "...",
      "eligibility": ["State governments", "Nonprofits", "Higher education"],
      "categories": ["Health", "Biomedical Research"],
      "funding_instrument": "grant",
      "expected_awards": 10,
      "total_funding": 5000000,
      "letter_of_intent_date": "2026-06-15",
      "application_url": "https://...",
      "foa_document_url": "https://...",
      "grants_gov_id": "GRANT-2026-12345",
      "review_criteria": [
        {"name": "Significance", "weight": 0.20, "description": "..."},
        {"name": "Innovation", "weight": 0.20, "description": "..."}
      ],
      "required_sections": [
        {"type": "specific_aims", "label": "Specific Aims", "page_limit": 1},
        {"type": "research_strategy", "label": "Research Strategy", "page_limit": 12}
      ],
      "formatting_rules": {
        "font": "Arial, Helvetica, or Georgia",
        "font_size_min": 11,
        "margins_min_inches": 0.5,
        "line_spacing": "single"
      }
    }
    */

    -- Raw ingested data preserved for reference
    raw_source_data JSONB,               -- original XML/JSON from Grants.gov, NIH Guide, etc.

    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE INDEX idx_opportunities_status ON funding_opportunities (status);
CREATE INDEX idx_opportunities_close ON funding_opportunities (close_date);
CREATE INDEX idx_opportunities_agency ON funding_opportunities (agency_abbreviation);
CREATE INDEX idx_opportunities_cfda ON funding_opportunities (cfda_number);
CREATE INDEX idx_opportunities_details ON funding_opportunities USING GIN (details jsonb_path_ops);
```

---

## Proposals

```sql
CREATE TABLE proposals (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organisation_id UUID NOT NULL REFERENCES organisations(id),
    opportunity_id UUID REFERENCES funding_opportunities(id),
    grant_type_code VARCHAR(50) REFERENCES grant_type_templates(code),
    title VARCHAR(1000) NOT NULL,
    status VARCHAR(30) NOT NULL DEFAULT 'draft',
    submission_type VARCHAR(30) DEFAULT 'new',
    prior_proposal_id UUID REFERENCES proposals(id),
    pi_user_id UUID NOT NULL REFERENCES users(id),

    -- Core summary fields (relational for fast querying)
    abstract TEXT,
    total_budget DECIMAL(15,2),
    target_deadline DATE,
    submitted_at TIMESTAMPTZ,
    award_number VARCHAR(100),

    -- Team members stored as JSONB (avoids a junction table for simple cases)
    team_members JSONB NOT NULL DEFAULT '[]',
    /*
    [
      {"user_id": "uuid", "name": "Dr. Jane Smith", "role": "pi", "effort_percent": 30, "is_key_personnel": true},
      {"user_id": "uuid", "name": "Dr. John Doe", "role": "co_pi", "effort_percent": 20, "is_key_personnel": true},
      {"user_id": "uuid", "name": "Alice Johnson", "role": "postdoc", "effort_percent": 100, "is_key_personnel": false}
    ]
    */

    -- Compliance status tracking
    compliance_status JSONB NOT NULL DEFAULT '{}',
    /*
    {
      "total_checks": 15,
      "passed": 12,
      "failed": 1,
      "pending": 2,
      "items": [
        {"key": "human_subjects", "status": "compliant", "checked_by": "uuid", "checked_at": "...", "notes": "IRB approved"},
        {"key": "font_size", "status": "compliant", "checked_by": "uuid", "checked_at": "..."},
        {"key": "page_limits", "status": "non_compliant", "checked_by": "uuid", "notes": "Research Strategy is 13 pages (limit: 12)"}
      ]
    }
    */

    -- Metadata
    tags TEXT[] DEFAULT '{}',
    metadata JSONB NOT NULL DEFAULT '{}',

    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE INDEX idx_proposals_org ON proposals (organisation_id);
CREATE INDEX idx_proposals_status ON proposals (status);
CREATE INDEX idx_proposals_pi ON proposals (pi_user_id);
CREATE INDEX idx_proposals_deadline ON proposals (target_deadline);
CREATE INDEX idx_proposals_tags ON proposals USING GIN (tags);
```

---

## Proposal Sections

```sql
CREATE TABLE proposal_sections (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    proposal_id UUID NOT NULL REFERENCES proposals(id) ON DELETE CASCADE,
    section_key VARCHAR(100) NOT NULL,    -- matches template section key
    section_label VARCHAR(300) NOT NULL,
    sort_order INTEGER NOT NULL DEFAULT 0,
    content TEXT,                          -- current content (markdown/rich text)
    status VARCHAR(30) NOT NULL DEFAULT 'not_started',

    -- Section metadata from template
    constraints JSONB NOT NULL DEFAULT '{}',
    /*
    {
      "page_limit": 12,
      "word_limit": null,
      "is_required": true,
      "formatting_notes": "Must use 11pt Arial, 0.5in margins",
      "subsections": ["significance", "innovation", "approach"]
    }
    */

    -- AI generation tracking
    ai_history JSONB NOT NULL DEFAULT '[]',
    /*
    [
      {
        "generated_at": "2026-05-20T10:30:00Z",
        "model": "claude-opus-4-6",
        "prompt_summary": "Draft Specific Aims for CRISPR-based therapeutic...",
        "word_count": 450,
        "accepted": true,
        "token_input": 3200,
        "token_output": 1800
      }
    ]
    */

    word_count INTEGER DEFAULT 0,
    last_edited_by UUID REFERENCES users(id),
    last_edited_at TIMESTAMPTZ,
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    UNIQUE (proposal_id, section_key)
);

CREATE INDEX idx_sections_proposal ON proposal_sections (proposal_id);

-- Section version history (relational for reliable ordering)
CREATE TABLE section_versions (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    section_id UUID NOT NULL REFERENCES proposal_sections(id) ON DELETE CASCADE,
    version_number INTEGER NOT NULL,
    content TEXT NOT NULL,
    word_count INTEGER,
    change_summary VARCHAR(500),
    edited_by UUID REFERENCES users(id),
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    UNIQUE (section_id, version_number)
);

CREATE INDEX idx_versions_section ON section_versions (section_id);
```

---

## Budget

```sql
CREATE TABLE proposal_budgets (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    proposal_id UUID NOT NULL REFERENCES proposals(id) ON DELETE CASCADE,
    period_number INTEGER NOT NULL,
    start_date DATE NOT NULL,
    end_date DATE NOT NULL,

    -- Line items stored as JSONB array
    line_items JSONB NOT NULL DEFAULT '[]',
    /*
    [
      {
        "id": "uuid",
        "category_code": "personnel",
        "description": "PI - Dr. Jane Smith (3 calendar months)",
        "quantity": 1,
        "unit_cost": 55475.00,
        "total_cost": 55475.00,
        "cost_sharing": 0,
        "justification": "The PI will dedicate 25% effort...",
        "ai_justification": "Dr. Smith's 25% effort (3 calendar months) at an annual salary of $221,900 is essential for..."
      },
      {
        "id": "uuid",
        "category_code": "fringe",
        "description": "PI Fringe Benefits (28%)",
        "quantity": 1,
        "unit_cost": 15533.00,
        "total_cost": 15533.00,
        "cost_sharing": 0,
        "justification": "Fringe benefits calculated at the university's negotiated rate of 28%..."
      }
    ]
    */

    -- Computed totals (denormalised for fast access)
    total_direct_costs DECIMAL(15,2) DEFAULT 0,
    total_indirect_costs DECIMAL(15,2) DEFAULT 0,
    total_cost_sharing DECIMAL(15,2) DEFAULT 0,
    grand_total DECIMAL(15,2) DEFAULT 0,

    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    UNIQUE (proposal_id, period_number)
);

CREATE INDEX idx_budgets_proposal ON proposal_budgets (proposal_id);

-- Subawards are complex enough to warrant their own table
CREATE TABLE proposal_subawards (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    proposal_id UUID NOT NULL REFERENCES proposals(id) ON DELETE CASCADE,
    subrecipient_name VARCHAR(500) NOT NULL,
    subrecipient_org_id UUID REFERENCES organisations(id),
    total_amount DECIMAL(15,2) NOT NULL,
    scope_of_work TEXT,
    budget_details JSONB NOT NULL DEFAULT '{}',
    /*
    {
      "periods": [
        {"period": 1, "amount": 50000, "items": [...]},
        {"period": 2, "amount": 55000, "items": [...]}
      ]
    }
    */
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE INDEX idx_subawards_proposal ON proposal_subawards (proposal_id);
```

---

## Documents

```sql
CREATE TABLE documents (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organisation_id UUID NOT NULL REFERENCES organisations(id),
    proposal_id UUID REFERENCES proposals(id),
    uploaded_by UUID NOT NULL REFERENCES users(id),
    file_name VARCHAR(500) NOT NULL,
    file_type VARCHAR(50) NOT NULL,
    storage_path VARCHAR(1000) NOT NULL,
    file_size_bytes BIGINT,
    document_type VARCHAR(50) NOT NULL,
    metadata JSONB NOT NULL DEFAULT '{}',
    /*
    {
      "mime_type": "application/pdf",
      "page_count": 15,
      "is_template": false,
      "parsed_at": "2026-05-20T10:00:00Z",
      "parsed_sections": ["specific_aims", "research_strategy"],
      "description": "Original FOA for PA-26-001"
    }
    */
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE INDEX idx_documents_org ON documents (organisation_id);
CREATE INDEX idx_documents_proposal ON documents (proposal_id);
CREATE INDEX idx_documents_type ON documents (document_type);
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
    /*
    {
      "reasons": [
        {"factor": "research_area_overlap", "score": 0.85, "detail": "Strong match on genomics and CRISPR"},
        {"factor": "budget_fit", "score": 0.70, "detail": "Award ceiling $500K matches typical request"},
        {"factor": "eligibility", "score": 1.00, "detail": "Organisation type eligible"},
        {"factor": "historical_success", "score": 0.60, "detail": "2/5 similar proposals funded"}
      ],
      "recommended_pi": {"user_id": "uuid", "name": "Dr. Jane Smith", "reason": "Prior R01 in this area"}
    }
    */
    assigned_to UUID REFERENCES users(id),
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    UNIQUE (organisation_id, opportunity_id)
);

CREATE INDEX idx_matches_org ON opportunity_matches (organisation_id);
CREATE INDEX idx_matches_score ON opportunity_matches (match_score DESC);
```

---

## Reviewer Feedback

```sql
CREATE TABLE reviewer_feedback (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    proposal_id UUID NOT NULL REFERENCES proposals(id),
    review_round INTEGER NOT NULL DEFAULT 1,
    raw_document_id UUID REFERENCES documents(id),

    -- Parsed feedback stored as JSONB (structure varies by agency)
    feedback_data JSONB NOT NULL DEFAULT '{}',
    /*
    {
      "overall_score": 25,
      "overall_impact": "High",
      "reviewers": [
        {
          "identifier": "Reviewer 1",
          "scores": {"significance": 2, "investigators": 1, "innovation": 3, "approach": 2, "environment": 1},
          "overall_score": 2,
          "strengths": ["Strong preliminary data", "Experienced team"],
          "weaknesses": ["Sample size justification insufficient", "Timeline aggressive"],
          "comments": "This is a well-conceived proposal..."
        }
      ],
      "panel_summary": "The reviewers were enthusiastic about...",
      "ai_revision_suggestions": [
        {
          "section": "approach",
          "issue": "Sample size justification insufficient",
          "suggestion": "Add power analysis showing N=200 sufficient for effect size d=0.3...",
          "priority": "high"
        }
      ]
    }
    */

    parsed_at TIMESTAMPTZ,
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE INDEX idx_feedback_proposal ON reviewer_feedback (proposal_id);
```

---

## Knowledge Base

```sql
CREATE TABLE knowledge_entries (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organisation_id UUID NOT NULL REFERENCES organisations(id),
    source_type VARCHAR(50) NOT NULL,
    source_proposal_id UUID REFERENCES proposals(id),
    source_document_id UUID REFERENCES documents(id),
    title VARCHAR(500),
    content TEXT NOT NULL,
    content_embedding VECTOR(1536),       -- pgvector
    metadata JSONB NOT NULL DEFAULT '{}',
    /*
    {
      "section_type": "specific_aims",
      "grant_type": "nih_r01",
      "was_funded": true,
      "funding_year": 2025,
      "research_area": "genomics",
      "tags": ["CRISPR", "gene therapy"]
    }
    */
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
    /*
    {
      "description": "Internal review deadline for R01 submission",
      "reminder_days": [14, 7, 3, 1],
      "reminders_sent": [14, 7],
      "dependencies": ["budget_approved", "biosketches_complete"]
    }
    */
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
    /*
    {
      "changed_fields": ["status", "total_budget"],
      "old": {"status": "draft", "total_budget": 450000},
      "new": {"status": "in_review", "total_budget": 475000}
    }
    */
    request_context JSONB,
    /*
    {
      "ip_address": "192.168.1.100",
      "user_agent": "Mozilla/5.0...",
      "correlation_id": "req-abc-123"
    }
    */
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE INDEX idx_audit_org ON audit_log (organisation_id);
CREATE INDEX idx_audit_entity ON audit_log (entity_type, entity_id);
CREATE INDEX idx_audit_created ON audit_log (created_at);
```

---

## Example: Adding a New Grant Type (No Migration Required)

```sql
-- Adding support for a Department of Energy (DOE) SBIR Phase I grant
-- requires only an INSERT, no ALTER TABLE or new tables

INSERT INTO grant_type_templates (name, agency, code, sections_template, budget_template, compliance_template, review_criteria)
VALUES (
    'DOE SBIR Phase I',
    'Department of Energy',
    'doe_sbir_phase1',
    '[
      {"key": "technical_abstract", "label": "Technical Abstract", "page_limit": 1, "required": true, "sort": 1},
      {"key": "technical_volume", "label": "Technical Volume", "page_limit": 25, "required": true, "sort": 2},
      {"key": "commercialization_plan", "label": "Commercialization Plan", "page_limit": 10, "required": true, "sort": 3},
      {"key": "key_personnel_biosketches", "label": "Key Personnel Biosketches", "page_limit": 3, "required": true, "sort": 4, "per_person": true}
    ]'::jsonb,
    '{
      "categories": [
        {"code": "personnel", "label": "Direct Labor", "is_direct": true},
        {"code": "fringe", "label": "Fringe Benefits", "is_direct": true},
        {"code": "travel", "label": "Travel", "is_direct": true},
        {"code": "equipment", "label": "Equipment", "is_direct": true, "threshold": 5000},
        {"code": "supplies", "label": "Materials/Supplies", "is_direct": true},
        {"code": "contractual", "label": "Subcontracts/Consultants", "is_direct": true},
        {"code": "other", "label": "Other Direct Costs", "is_direct": true},
        {"code": "indirect", "label": "Indirect Costs", "is_direct": false}
      ],
      "max_periods": 1,
      "period_months": 12,
      "max_award": 200000
    }'::jsonb,
    '[
      {"key": "us_small_business", "label": "Applicant is a US small business", "category": "Eligibility"},
      {"key": "pi_employment", "label": "PI employed by applicant at time of award", "category": "Personnel"},
      {"key": "page_limits", "label": "All sections within page limits", "category": "Formatting"}
    ]'::jsonb,
    '[
      {"key": "technical_merit", "label": "Scientific/Technical Merit", "weight": 0.30},
      {"key": "feasibility", "label": "Feasibility", "weight": 0.20},
      {"key": "qualifications", "label": "Qualifications of Key Personnel", "weight": 0.20},
      {"key": "commercialization", "label": "Commercialization Potential", "weight": 0.20},
      {"key": "relevance", "label": "Relevance to DOE Mission", "weight": 0.10}
    ]'::jsonb
);
```

---

## Example: JSONB Containment Query

```sql
-- Find all opportunities in Health category with award ceiling > $500K
SELECT id, title, agency_name, close_date, award_ceiling
FROM funding_opportunities
WHERE details @> '{"categories": ["Health"]}'
  AND award_ceiling > 500000
  AND status = 'open'
ORDER BY close_date;

-- Find proposals where compliance check for human_subjects failed
SELECT p.id, p.title, p.status
FROM proposals p
WHERE p.compliance_status @> '{"items": [{"key": "human_subjects", "status": "non_compliant"}]}';
```

---

## Table Count Summary

| Category | Tables | Notes |
|----------|--------|-------|
| Templates | 1 | Grant type templates with JSONB section/budget/compliance definitions |
| Organisation & Users | 2 | Researcher profiles embedded as JSONB in users |
| Funding Opportunities | 1 | Variable details in JSONB; raw source data preserved |
| Proposals | 1 | Team members and compliance status as JSONB |
| Proposal Content | 2 | Sections (current) and version history |
| Budget | 2 | Budget periods with JSONB line items; subawards |
| Documents | 1 | File metadata with JSONB extras |
| Matching | 1 | Opportunity match scores with JSONB reasons |
| Reviewer Feedback | 1 | Parsed feedback as JSONB (varies by agency) |
| Knowledge Base | 1 | Institutional memory with embeddings and JSONB metadata |
| Deadlines | 1 | Milestone tracking with JSONB details |
| Audit | 1 | Change log with JSONB diffs |
| **Total** | **15** | ~55% fewer tables than the normalised model |

---

## Key Design Decisions

1. **Grant type templates as the cornerstone** — the `grant_type_templates` table is the single most important table in this model. It defines the complete structure for each grant type (sections, budget categories, compliance checks, review criteria) as JSONB templates. Adding a new grant type is an INSERT, not a migration.

2. **Researcher profiles embedded in users** — rather than 4 separate tables (education, publications, prior funding, profile), all researcher data lives in a JSONB column on the users table. This is a deliberate MVP trade-off: it eliminates 3 tables and simplifies the API, at the cost of making it harder to query across all researchers' publications.

3. **Budget line items as JSONB arrays** — each budget period contains its line items as a JSONB array rather than in a separate table. This keeps related data together and matches the mental model of editing a budget spreadsheet. Computed totals are denormalised into typed columns for fast aggregation queries.

4. **Compliance as proposal-level JSONB** — compliance checklist status is stored directly on the proposal rather than in separate template/instance tables. The template defines what checks exist; the proposal tracks their status. This eliminates 2 tables at the cost of coupling compliance to the proposal record.

5. **Raw source data preserved** — the `raw_source_data` column on funding opportunities stores the original Grants.gov XML or API JSON response. This allows re-parsing if the extraction logic improves, without needing to re-fetch from external sources.

6. **GIN indexes on all JSONB columns** — every JSONB column used for filtering gets a `jsonb_path_ops` GIN index, ensuring that containment queries (`@>`) perform well even at scale.

7. **Relational where it matters, JSONB where it varies** — the split is deliberate: fields that drive application logic (status, deadlines, budget totals, foreign keys) are typed columns with constraints. Fields that vary by grant type, agency, or configuration are JSONB. This hybrid prevents both over-normalisation and under-validation.

8. **pgvector for knowledge base** — semantic search over prior proposals uses the same vector embedding approach as the normalised model, but metadata (section type, funding status, research area) is JSONB rather than separate columns, enabling flexible filtering without schema changes.
