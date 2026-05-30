# Data Model Suggestion 1: Entity-Centric Normalized Relational

> Project: Grant Writing Assistant · Created: 2026-05-25

## Philosophy

This model follows a traditional third-normal-form relational design where every distinct concept in the grant writing domain gets its own table. Funding opportunities, proposals, budget line items, compliance checklists, reviewer feedback, researchers, and organisations are each modelled as independent entities connected through foreign keys and junction tables. The design prioritises data integrity, eliminates redundancy, and makes every relationship explicit in the schema.

This approach mirrors how federal grant systems (Grants.gov, eRA Commons, Research.gov) and institutional research information systems (CRIS/CERIF) structure their data internally. It is the natural choice for a platform that must enforce complex business rules -- budget totals must reconcile, compliance checklists must map to specific agency requirements, and proposal sections must satisfy page limits and formatting constraints defined by the funding opportunity.

The normalised model excels when the domain is well-understood and relatively stable, which is true for grant writing: the sections of an NIH R01, the budget categories defined by 2 CFR Part 200, and the structure of an NSF PAPPG proposal have been stable for decades. New grant types can be added by inserting rows into reference tables rather than altering the schema.

**Best for:** Organisations that need strong data integrity, complex cross-entity reporting, and compliance with well-defined federal grant structures.

**Trade-offs:**
- (+) Strong referential integrity prevents orphaned or inconsistent data
- (+) Complex queries across proposals, funders, budgets, and compliance are straightforward with JOINs
- (+) Well-understood by most developers; extensive PostgreSQL tooling support
- (+) Standards-aligned reference data (budget categories, agency types) are first-class entities
- (-) High table count (60+) increases migration complexity
- (-) Adding new grant types with unusual section structures requires schema changes or many reference data rows
- (-) Performance may degrade on deeply joined queries without careful indexing
- (-) Less flexible for rapid prototyping or MVP development

---

## Standards Alignment

| Standard | How It's Used |
|----------|---------------|
| OMB Uniform Guidance (2 CFR Part 200) | Budget categories table uses the 8 standard SF-424A categories (Personnel, Fringe Benefits, Travel, Equipment, Supplies, Contractual, Other, Indirect Costs) as seed data |
| NIH Application Guide | Proposal section types seeded with NIH-specific sections (Specific Aims, Research Strategy, Biographical Sketch, Budget Justification) |
| NSF PAPPG | Additional section types and compliance rules for NSF proposals |
| Grants.gov XML Schema | Funding opportunity fields align with Grants.gov XML Extract fields (CFDA number, funding instrument type, eligible applicants) |
| ORCID | Researcher profiles store ORCID iDs and sync employment/funding/works data |
| CERIF | Entity structure loosely follows CERIF base entities (Person, Organisation, Project, Funding) |
| ISO 3166 | Jurisdiction/country codes for multi-region funder and applicant data |
| ISO 8601 | All temporal fields use TIMESTAMPTZ with ISO 8601 formatting |

---

## Organisation and User Management

```sql
CREATE TABLE organisations (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    name VARCHAR(500) NOT NULL,
    org_type VARCHAR(50) NOT NULL CHECK (org_type IN ('university', 'nonprofit', 'small_business', 'government', 'foundation', 'other')),
    ein VARCHAR(20),                    -- IRS Employer Identification Number
    uei VARCHAR(12),                    -- Unique Entity Identifier (SAM.gov)
    duns VARCHAR(13),                   -- legacy DUNS number
    cage_code VARCHAR(10),              -- for federal contractors
    country_code CHAR(2) NOT NULL DEFAULT 'US',  -- ISO 3166-1 alpha-2
    state_province VARCHAR(100),
    city VARCHAR(200),
    website VARCHAR(500),
    ror_id VARCHAR(50),                 -- Research Organization Registry ID
    indirect_cost_rate DECIMAL(5,2),    -- negotiated F&A rate percentage
    indirect_cost_base VARCHAR(50),     -- MTDC, TDC, salary+wages, etc.
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE INDEX idx_organisations_name ON organisations (name);
CREATE INDEX idx_organisations_uei ON organisations (uei);
CREATE INDEX idx_organisations_ror_id ON organisations (ror_id);

CREATE TABLE users (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organisation_id UUID NOT NULL REFERENCES organisations(id),
    email VARCHAR(320) NOT NULL UNIQUE,
    full_name VARCHAR(300) NOT NULL,
    orcid_id VARCHAR(20),              -- ORCID iD (0000-0000-0000-0000)
    era_commons_id VARCHAR(50),        -- NIH eRA Commons username
    nsf_id VARCHAR(50),               -- NSF Research.gov ID
    role VARCHAR(50) NOT NULL CHECK (role IN ('admin', 'pi', 'co_pi', 'writer', 'budget_officer', 'viewer')),
    is_active BOOLEAN NOT NULL DEFAULT TRUE,
    last_login_at TIMESTAMPTZ,
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE INDEX idx_users_organisation_id ON users (organisation_id);
CREATE INDEX idx_users_email ON users (email);
CREATE INDEX idx_users_orcid_id ON users (orcid_id);
```

---

## Researcher Profiles

```sql
CREATE TABLE researcher_profiles (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id UUID NOT NULL UNIQUE REFERENCES users(id),
    title VARCHAR(100),                -- Dr., Prof., etc.
    department VARCHAR(300),
    research_interests TEXT,
    h_index INTEGER,
    orcid_data_synced_at TIMESTAMPTZ,  -- last ORCID API sync
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE TABLE researcher_education (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    researcher_id UUID NOT NULL REFERENCES researcher_profiles(id),
    institution VARCHAR(500) NOT NULL,
    degree VARCHAR(100) NOT NULL,
    field_of_study VARCHAR(300),
    start_year INTEGER,
    end_year INTEGER,
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE INDEX idx_researcher_education_researcher ON researcher_education (researcher_id);

CREATE TABLE researcher_publications (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    researcher_id UUID NOT NULL REFERENCES researcher_profiles(id),
    title VARCHAR(1000) NOT NULL,
    journal VARCHAR(500),
    doi VARCHAR(100),
    pmid VARCHAR(20),                  -- PubMed ID
    publication_year INTEGER,
    citation_count INTEGER DEFAULT 0,
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE INDEX idx_researcher_publications_researcher ON researcher_publications (researcher_id);
CREATE INDEX idx_researcher_publications_doi ON researcher_publications (doi);

CREATE TABLE researcher_prior_funding (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    researcher_id UUID NOT NULL REFERENCES researcher_profiles(id),
    funder_name VARCHAR(500) NOT NULL,
    grant_number VARCHAR(100),
    title VARCHAR(1000),
    role VARCHAR(50) CHECK (role IN ('pi', 'co_pi', 'co_investigator', 'consultant', 'other')),
    amount DECIMAL(15,2),
    currency CHAR(3) DEFAULT 'USD',
    start_date DATE,
    end_date DATE,
    status VARCHAR(30) CHECK (status IN ('active', 'completed', 'pending', 'declined')),
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE INDEX idx_researcher_prior_funding_researcher ON researcher_prior_funding (researcher_id);
```

---

## Funding Opportunities

```sql
CREATE TABLE agencies (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    name VARCHAR(500) NOT NULL,
    abbreviation VARCHAR(50),          -- NIH, NSF, DOE, etc.
    agency_type VARCHAR(50) NOT NULL CHECK (agency_type IN ('federal', 'state', 'foundation', 'corporate', 'international', 'other')),
    country_code CHAR(2) DEFAULT 'US',
    website VARCHAR(500),
    grants_gov_agency_code VARCHAR(20),
    candid_funder_id VARCHAR(50),      -- Candid/Foundation Center ID
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE INDEX idx_agencies_abbreviation ON agencies (abbreviation);

CREATE TABLE funding_programmes (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    agency_id UUID NOT NULL REFERENCES agencies(id),
    name VARCHAR(500) NOT NULL,
    code VARCHAR(50),                  -- e.g., R01, R21, K99, SBIR Phase I
    description TEXT,
    cfda_number VARCHAR(20),           -- Catalogue of Federal Domestic Assistance
    typical_award_floor DECIMAL(15,2),
    typical_award_ceiling DECIMAL(15,2),
    typical_duration_months INTEGER,
    is_active BOOLEAN NOT NULL DEFAULT TRUE,
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE INDEX idx_funding_programmes_agency ON funding_programmes (agency_id);
CREATE INDEX idx_funding_programmes_cfda ON funding_programmes (cfda_number);

CREATE TABLE funding_opportunities (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    programme_id UUID REFERENCES funding_programmes(id),
    agency_id UUID NOT NULL REFERENCES agencies(id),
    title VARCHAR(1000) NOT NULL,
    opportunity_number VARCHAR(100),    -- e.g., PAR-26-001, NSF 26-500
    grants_gov_opportunity_id VARCHAR(50),
    source VARCHAR(50) NOT NULL CHECK (source IN ('grants_gov', 'nih_guide', 'nsf', 'eu_horizon', 'candid', 'manual')),
    status VARCHAR(30) NOT NULL DEFAULT 'open' CHECK (status IN ('forecasted', 'open', 'closed', 'archived')),
    description TEXT,
    eligibility_criteria TEXT,
    funding_instrument VARCHAR(50),     -- grant, cooperative_agreement, contract
    award_floor DECIMAL(15,2),
    award_ceiling DECIMAL(15,2),
    expected_awards_count INTEGER,
    total_funding_available DECIMAL(15,2),
    open_date DATE,
    close_date DATE,
    letter_of_intent_date DATE,
    application_url VARCHAR(500),
    raw_document_url VARCHAR(500),      -- link to full FOA/RFP PDF
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE INDEX idx_funding_opportunities_agency ON funding_opportunities (agency_id);
CREATE INDEX idx_funding_opportunities_programme ON funding_opportunities (programme_id);
CREATE INDEX idx_funding_opportunities_status ON funding_opportunities (status);
CREATE INDEX idx_funding_opportunities_close_date ON funding_opportunities (close_date);
CREATE INDEX idx_funding_opportunities_grants_gov ON funding_opportunities (grants_gov_opportunity_id);

CREATE TABLE opportunity_categories (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    opportunity_id UUID NOT NULL REFERENCES funding_opportunities(id),
    category VARCHAR(200) NOT NULL,     -- e.g., "Health", "STEM Education", "Climate"
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE INDEX idx_opportunity_categories_opportunity ON opportunity_categories (opportunity_id);

CREATE TABLE opportunity_eligible_applicants (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    opportunity_id UUID NOT NULL REFERENCES funding_opportunities(id),
    applicant_type VARCHAR(100) NOT NULL -- e.g., "State governments", "Nonprofits", "Higher education"
);

CREATE INDEX idx_opp_eligible_applicants_opportunity ON opportunity_eligible_applicants (opportunity_id);
```

---

## Funding Opportunity Requirements (Parsed from FOA/RFP)

```sql
CREATE TABLE opportunity_sections (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    opportunity_id UUID NOT NULL REFERENCES funding_opportunities(id),
    section_type VARCHAR(100) NOT NULL,  -- 'specific_aims', 'research_strategy', 'budget_justification', etc.
    section_label VARCHAR(300) NOT NULL,  -- display name from the FOA
    sort_order INTEGER NOT NULL DEFAULT 0,
    page_limit INTEGER,
    word_limit INTEGER,
    is_required BOOLEAN NOT NULL DEFAULT TRUE,
    formatting_notes TEXT,               -- font size, margins, etc.
    evaluation_weight DECIMAL(5,2),      -- percentage weight in review criteria
    guidance_text TEXT,                   -- instructions from the FOA
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE INDEX idx_opportunity_sections_opportunity ON opportunity_sections (opportunity_id);

CREATE TABLE opportunity_review_criteria (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    opportunity_id UUID NOT NULL REFERENCES funding_opportunities(id),
    criterion_name VARCHAR(300) NOT NULL,  -- "Significance", "Innovation", "Approach"
    description TEXT,
    weight DECIMAL(5,2),
    sort_order INTEGER NOT NULL DEFAULT 0,
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE INDEX idx_opp_review_criteria_opportunity ON opportunity_review_criteria (opportunity_id);
```

---

## Proposals

```sql
CREATE TABLE proposals (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organisation_id UUID NOT NULL REFERENCES organisations(id),
    opportunity_id UUID REFERENCES funding_opportunities(id),
    title VARCHAR(1000) NOT NULL,
    internal_reference VARCHAR(100),     -- internal tracking number
    status VARCHAR(30) NOT NULL DEFAULT 'draft' CHECK (status IN (
        'draft', 'in_review', 'submitted', 'under_review',
        'funded', 'declined', 'withdrawn', 'resubmission'
    )),
    submission_type VARCHAR(30) CHECK (submission_type IN ('new', 'resubmission', 'renewal', 'supplement')),
    prior_proposal_id UUID REFERENCES proposals(id),  -- for resubmissions
    pi_user_id UUID NOT NULL REFERENCES users(id),
    abstract TEXT,
    lay_summary TEXT,
    target_start_date DATE,
    target_end_date DATE,
    total_budget_requested DECIMAL(15,2),
    submitted_at TIMESTAMPTZ,
    decision_date DATE,
    award_number VARCHAR(100),
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE INDEX idx_proposals_organisation ON proposals (organisation_id);
CREATE INDEX idx_proposals_opportunity ON proposals (opportunity_id);
CREATE INDEX idx_proposals_pi ON proposals (pi_user_id);
CREATE INDEX idx_proposals_status ON proposals (status);

CREATE TABLE proposal_team_members (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    proposal_id UUID NOT NULL REFERENCES proposals(id),
    user_id UUID NOT NULL REFERENCES users(id),
    role VARCHAR(50) NOT NULL CHECK (role IN ('pi', 'co_pi', 'senior_personnel', 'postdoc', 'student', 'consultant', 'other')),
    effort_percent DECIMAL(5,2),        -- percent of effort committed
    is_key_personnel BOOLEAN NOT NULL DEFAULT FALSE,
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    UNIQUE (proposal_id, user_id)
);

CREATE INDEX idx_proposal_team_proposal ON proposal_team_members (proposal_id);
CREATE INDEX idx_proposal_team_user ON proposal_team_members (user_id);
```

---

## Proposal Sections (Content)

```sql
CREATE TABLE proposal_sections (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    proposal_id UUID NOT NULL REFERENCES proposals(id),
    opportunity_section_id UUID REFERENCES opportunity_sections(id),
    section_type VARCHAR(100) NOT NULL,
    section_label VARCHAR(300) NOT NULL,
    sort_order INTEGER NOT NULL DEFAULT 0,
    content TEXT,                        -- rich text / markdown content
    word_count INTEGER DEFAULT 0,
    page_count DECIMAL(4,1) DEFAULT 0,
    status VARCHAR(30) NOT NULL DEFAULT 'not_started' CHECK (status IN (
        'not_started', 'ai_draft', 'in_progress', 'in_review', 'approved', 'locked'
    )),
    ai_generation_prompt TEXT,           -- the prompt used to generate AI draft
    last_edited_by UUID REFERENCES users(id),
    last_edited_at TIMESTAMPTZ,
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE INDEX idx_proposal_sections_proposal ON proposal_sections (proposal_id);

CREATE TABLE proposal_section_versions (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    section_id UUID NOT NULL REFERENCES proposal_sections(id),
    version_number INTEGER NOT NULL,
    content TEXT NOT NULL,
    word_count INTEGER,
    change_summary VARCHAR(500),
    edited_by UUID REFERENCES users(id),
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    UNIQUE (section_id, version_number)
);

CREATE INDEX idx_section_versions_section ON proposal_section_versions (section_id);

CREATE TABLE proposal_section_comments (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    section_id UUID NOT NULL REFERENCES proposal_sections(id),
    user_id UUID NOT NULL REFERENCES users(id),
    parent_comment_id UUID REFERENCES proposal_section_comments(id),
    content TEXT NOT NULL,
    anchor_start INTEGER,              -- character offset for inline comments
    anchor_end INTEGER,
    is_resolved BOOLEAN NOT NULL DEFAULT FALSE,
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE INDEX idx_section_comments_section ON proposal_section_comments (section_id);
```

---

## Budget Management

```sql
-- Seed with OMB Uniform Guidance SF-424A categories
CREATE TABLE budget_categories (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    code VARCHAR(20) NOT NULL UNIQUE,
    name VARCHAR(200) NOT NULL,
    description TEXT,
    sort_order INTEGER NOT NULL DEFAULT 0,
    is_direct_cost BOOLEAN NOT NULL DEFAULT TRUE,
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

-- Seed data: Personnel, Fringe Benefits, Travel, Equipment, Supplies,
-- Contractual, Other Direct Costs, Indirect Costs (F&A)

CREATE TABLE proposal_budget_periods (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    proposal_id UUID NOT NULL REFERENCES proposals(id),
    period_number INTEGER NOT NULL,
    start_date DATE NOT NULL,
    end_date DATE NOT NULL,
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    UNIQUE (proposal_id, period_number)
);

CREATE INDEX idx_budget_periods_proposal ON proposal_budget_periods (proposal_id);

CREATE TABLE proposal_budget_items (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    budget_period_id UUID NOT NULL REFERENCES proposal_budget_periods(id),
    category_id UUID NOT NULL REFERENCES budget_categories(id),
    description VARCHAR(500) NOT NULL,
    quantity DECIMAL(10,2) DEFAULT 1,
    unit_cost DECIMAL(15,2) NOT NULL,
    total_cost DECIMAL(15,2) NOT NULL,
    cost_sharing_amount DECIMAL(15,2) DEFAULT 0,
    justification TEXT,                  -- narrative budget justification
    ai_generated_justification TEXT,     -- AI-produced justification text
    sort_order INTEGER NOT NULL DEFAULT 0,
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE INDEX idx_budget_items_period ON proposal_budget_items (budget_period_id);
CREATE INDEX idx_budget_items_category ON proposal_budget_items (category_id);

CREATE TABLE proposal_subawards (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    proposal_id UUID NOT NULL REFERENCES proposals(id),
    subrecipient_org_id UUID REFERENCES organisations(id),
    subrecipient_name VARCHAR(500) NOT NULL,
    subrecipient_pi VARCHAR(300),
    total_amount DECIMAL(15,2) NOT NULL,
    scope_of_work TEXT,
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE INDEX idx_subawards_proposal ON proposal_subawards (proposal_id);
```

---

## Compliance Checklists

```sql
CREATE TABLE compliance_templates (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    agency_id UUID REFERENCES agencies(id),
    programme_id UUID REFERENCES funding_programmes(id),
    name VARCHAR(300) NOT NULL,          -- "NIH R01 Compliance Checklist"
    version VARCHAR(20),
    is_active BOOLEAN NOT NULL DEFAULT TRUE,
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE TABLE compliance_template_items (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    template_id UUID NOT NULL REFERENCES compliance_templates(id),
    category VARCHAR(100),               -- "Formatting", "Human Subjects", "Budget"
    requirement TEXT NOT NULL,
    regulation_reference VARCHAR(200),   -- "2 CFR 200.308", "45 CFR 46"
    sort_order INTEGER NOT NULL DEFAULT 0,
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE INDEX idx_compliance_items_template ON compliance_template_items (template_id);

CREATE TABLE proposal_compliance_checks (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    proposal_id UUID NOT NULL REFERENCES proposals(id),
    template_item_id UUID NOT NULL REFERENCES compliance_template_items(id),
    status VARCHAR(30) NOT NULL DEFAULT 'unchecked' CHECK (status IN ('unchecked', 'compliant', 'non_compliant', 'not_applicable', 'needs_review')),
    checked_by UUID REFERENCES users(id),
    notes TEXT,
    checked_at TIMESTAMPTZ,
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE INDEX idx_compliance_checks_proposal ON proposal_compliance_checks (proposal_id);
```

---

## Document and File Management

```sql
CREATE TABLE documents (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organisation_id UUID NOT NULL REFERENCES organisations(id),
    uploaded_by UUID NOT NULL REFERENCES users(id),
    file_name VARCHAR(500) NOT NULL,
    file_type VARCHAR(50) NOT NULL,      -- pdf, docx, xlsx, etc.
    file_size_bytes BIGINT,
    storage_path VARCHAR(1000) NOT NULL, -- S3 key or file system path
    mime_type VARCHAR(100),
    document_type VARCHAR(50) NOT NULL CHECK (document_type IN (
        'foa', 'proposal_draft', 'budget_spreadsheet', 'biosketch',
        'letter_of_support', 'reviewer_feedback', 'award_letter',
        'prior_proposal', 'publication', 'cv', 'other'
    )),
    proposal_id UUID REFERENCES proposals(id),
    description VARCHAR(500),
    is_template BOOLEAN NOT NULL DEFAULT FALSE,
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE INDEX idx_documents_organisation ON documents (organisation_id);
CREATE INDEX idx_documents_proposal ON documents (proposal_id);
CREATE INDEX idx_documents_type ON documents (document_type);
```

---

## Funder Discovery and Matching

```sql
CREATE TABLE opportunity_matches (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organisation_id UUID NOT NULL REFERENCES organisations(id),
    opportunity_id UUID NOT NULL REFERENCES funding_opportunities(id),
    match_score DECIMAL(5,4),            -- 0.0000 to 1.0000
    match_reasons TEXT,                   -- why this opportunity was surfaced
    status VARCHAR(30) NOT NULL DEFAULT 'new' CHECK (status IN ('new', 'interested', 'pursuing', 'dismissed')),
    assigned_to UUID REFERENCES users(id),
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    UNIQUE (organisation_id, opportunity_id)
);

CREATE INDEX idx_opp_matches_organisation ON opportunity_matches (organisation_id);
CREATE INDEX idx_opp_matches_score ON opportunity_matches (match_score DESC);
```

---

## Reviewer Feedback and Resubmission

```sql
CREATE TABLE reviewer_feedback (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    proposal_id UUID NOT NULL REFERENCES proposals(id),
    review_round INTEGER NOT NULL DEFAULT 1,
    reviewer_identifier VARCHAR(100),    -- "Reviewer 1", "Reviewer 2"
    overall_score DECIMAL(5,2),
    overall_comments TEXT,
    recommendation VARCHAR(30) CHECK (recommendation IN ('fund', 'fund_with_changes', 'do_not_fund', 'unscored')),
    raw_document_id UUID REFERENCES documents(id),
    parsed_at TIMESTAMPTZ,
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE INDEX idx_reviewer_feedback_proposal ON reviewer_feedback (proposal_id);

CREATE TABLE reviewer_feedback_criteria (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    feedback_id UUID NOT NULL REFERENCES reviewer_feedback(id),
    criterion_name VARCHAR(300) NOT NULL, -- "Significance", "Innovation", "Approach"
    score DECIMAL(5,2),
    comments TEXT,
    ai_suggested_revision TEXT,           -- AI-generated revision recommendation
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE INDEX idx_feedback_criteria_feedback ON reviewer_feedback_criteria (feedback_id);
```

---

## Deadlines and Milestones

```sql
CREATE TABLE deadlines (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organisation_id UUID NOT NULL REFERENCES organisations(id),
    proposal_id UUID REFERENCES proposals(id),
    opportunity_id UUID REFERENCES funding_opportunities(id),
    title VARCHAR(500) NOT NULL,
    description TEXT,
    deadline_type VARCHAR(50) NOT NULL CHECK (deadline_type IN (
        'loi', 'full_proposal', 'internal_review', 'budget_approval',
        'institutional_signoff', 'resubmission', 'progress_report', 'custom'
    )),
    due_date TIMESTAMPTZ NOT NULL,
    reminder_days_before INTEGER[] DEFAULT '{14,7,3,1}',
    status VARCHAR(30) NOT NULL DEFAULT 'upcoming' CHECK (status IN ('upcoming', 'completed', 'overdue', 'cancelled')),
    assigned_to UUID REFERENCES users(id),
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE INDEX idx_deadlines_organisation ON deadlines (organisation_id);
CREATE INDEX idx_deadlines_due_date ON deadlines (due_date);
CREATE INDEX idx_deadlines_proposal ON deadlines (proposal_id);
```

---

## Institutional Knowledge Base (Prior Proposals)

```sql
CREATE TABLE knowledge_base_entries (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organisation_id UUID NOT NULL REFERENCES organisations(id),
    source_type VARCHAR(50) NOT NULL CHECK (source_type IN (
        'prior_proposal', 'publication', 'cv', 'boilerplate', 'template'
    )),
    source_proposal_id UUID REFERENCES proposals(id),
    source_document_id UUID REFERENCES documents(id),
    title VARCHAR(500),
    content TEXT NOT NULL,
    content_embedding VECTOR(1536),      -- pgvector for semantic search
    section_type VARCHAR(100),           -- what proposal section this came from
    was_funded BOOLEAN,                  -- did the source proposal get funded?
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE INDEX idx_knowledge_base_organisation ON knowledge_base_entries (organisation_id);
CREATE INDEX idx_knowledge_base_embedding ON knowledge_base_entries USING ivfflat (content_embedding vector_cosine_ops);
```

---

## AI Generation Tracking

```sql
CREATE TABLE ai_generation_logs (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    proposal_id UUID REFERENCES proposals(id),
    section_id UUID REFERENCES proposal_sections(id),
    user_id UUID NOT NULL REFERENCES users(id),
    generation_type VARCHAR(50) NOT NULL CHECK (generation_type IN (
        'section_draft', 'budget_justification', 'abstract', 'lay_summary',
        'compliance_check', 'foa_parse', 'reviewer_analysis', 'opportunity_match'
    )),
    model_provider VARCHAR(50),          -- 'anthropic', 'openai'
    model_name VARCHAR(100),             -- 'claude-opus-4-6', 'gpt-5.5'
    prompt_text TEXT,
    generated_text TEXT,
    token_count_input INTEGER,
    token_count_output INTEGER,
    latency_ms INTEGER,
    user_accepted BOOLEAN,
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE INDEX idx_ai_logs_proposal ON ai_generation_logs (proposal_id);
CREATE INDEX idx_ai_logs_created ON ai_generation_logs (created_at);
```

---

## Audit Trail

```sql
CREATE TABLE audit_log (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organisation_id UUID NOT NULL,
    user_id UUID REFERENCES users(id),
    entity_type VARCHAR(100) NOT NULL,   -- 'proposal', 'budget_item', 'section', etc.
    entity_id UUID NOT NULL,
    action VARCHAR(30) NOT NULL CHECK (action IN ('create', 'update', 'delete', 'submit', 'approve', 'export')),
    changed_fields TEXT[],               -- list of field names that changed
    old_values JSONB,
    new_values JSONB,
    ip_address INET,
    user_agent VARCHAR(500),
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE INDEX idx_audit_log_organisation ON audit_log (organisation_id);
CREATE INDEX idx_audit_log_entity ON audit_log (entity_type, entity_id);
CREATE INDEX idx_audit_log_created ON audit_log (created_at);
CREATE INDEX idx_audit_log_user ON audit_log (user_id);
```

---

## Table Count Summary

| Category | Tables | Notes |
|----------|--------|-------|
| Organisation & Users | 2 | Core multi-tenant identity |
| Researcher Profiles | 4 | ORCID-aligned CV/biosketch data |
| Funding Opportunities | 6 | Agencies, programmes, opportunities, categories, eligibility, sections |
| Opportunity Requirements | 2 | Parsed FOA sections and review criteria |
| Proposals | 2 | Proposals and team members |
| Proposal Content | 3 | Sections, versions, comments |
| Budget Management | 4 | Categories, periods, line items, subawards |
| Compliance | 3 | Templates, template items, proposal checks |
| Documents | 1 | File storage metadata |
| Funder Discovery | 1 | Opportunity matching scores |
| Reviewer Feedback | 2 | Feedback and per-criterion scores |
| Deadlines | 1 | Milestone and deadline tracking |
| Knowledge Base | 1 | Institutional memory with vector embeddings |
| AI Tracking | 1 | Generation logs |
| Audit | 1 | Change audit trail |
| **Total** | **34** | |

---

## Key Design Decisions

1. **UUID primary keys throughout** — enables distributed ID generation, safe cross-system references, and prevents sequential ID enumeration attacks.

2. **Organisation-scoped multi-tenancy** — every data-bearing table chains back to `organisations.id` either directly or through `proposals`. Row-level security policies can be layered on `organisation_id` without schema changes.

3. **Separate tables for opportunity sections and proposal sections** — the opportunity defines what sections are required; the proposal contains the actual content. This enforces compliance: you can verify that every required section has content.

4. **Budget categories as a reference table seeded from 2 CFR Part 200** — the 8 standard SF-424A categories are first-class entities, not hard-coded strings. Agency-specific categories can be added without schema changes.

5. **Section versioning as a separate table** — rather than overwriting content, every edit creates a new version row. This provides a complete revision history without the complexity of full event sourcing.

6. **pgvector for knowledge base** — institutional memory entries are embedded for semantic search, enabling "find relevant content from our prior funded proposals" queries using vector similarity.

7. **AI generation logs are immutable records** — every AI-generated draft is logged with full prompt, output, model details, and user acceptance status. This supports both audit compliance and AI quality improvement.

8. **Compliance modelled as template/instance** — reusable compliance templates (per agency/programme) are instantiated per proposal. This avoids duplicating checklist definitions across proposals while allowing proposal-specific notes.
