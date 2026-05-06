# Standards & API Reference

> Project: Grant Writing Assistant · Generated: 2026-05-03

## Industry Standards & Specifications

### Federal Grant Submission Standards

**NIH Application Guide (How to Apply — Application Guide)**
- URL: https://grants.nih.gov/grants-process/write-application/how-to-apply-application-guide
- Defines section-by-section requirements for NIH grant applications, including Specific Aims, Research Strategy, Budget, and Biographical Sketch formats. A grant writing assistant must parse and enforce these structural and page-limit requirements.

**NIH Common Forms (Biosketch and Current and Pending Other Support) — effective January 25, 2026**
- URL: https://guides.lib.unc.edu/NIH-biosketch
- As of January 25, 2026, all NIH submissions must use SciENcv-generated Common Forms for Biographical Sketches and Current and Pending (Other) Support documents. Certified PDFs from SciENcv are the only accepted format. A grant writing assistant must be aware of this requirement and guide users through compliant biosketch preparation.

**NSF Proposal and Award Policies and Procedures Guide (PAPPG NSF 23-1)**
- URL: https://www.nsf.gov/policies/pappg/23-1/ch-1-pre-submission
- Governing framework for all National Science Foundation proposal submissions, covering formatting, sections, budget justification, and review criteria. Current edition is NSF 23-1; proposals are submitted via Research.gov.

**OMB Uniform Guidance — 2 CFR Part 200 (2024 Revision)**
- URL: https://www.ecfr.gov/current/title-2/subtitle-A/chapter-II/part-200
- Establishes uniform administrative requirements, cost principles, and audit requirements for all US federal awards to non-federal entities. The 2024 revision (effective October 1, 2024) raised the single-audit threshold to $1 million, added cybersecurity internal control requirements, and increased fixed-amount subaward limits. Budget justification generation in the assistant must comply with these cost principles.

**SBIR/STTR Program Policy Directive**
- URL: https://www.sbir.gov/about
- Governs the Small Business Innovation Research and Small Business Technology Transfer programs across eleven federal agencies. Phase I and Phase II proposals follow structured formats with technical volume, budget, and commercialisation plan sections unique to each participating agency.

**Grants.gov XML Schema (S2S System-to-System)**
- URL: https://www.grants.gov/system-to-system/grantor-system-to-system/reference-implementation
- Standardised XML-based submission format used by federal agencies accepting grant applications through Grants.gov. Relevant for any integration enabling direct submission from the assistant to federal portals.

**SAM.gov Federal Assistance Listings**
- URL: https://open.gsa.gov/api/entity-api/
- SAM.gov is the authoritative source for federal assistance programme listings (the Catalogue of Federal Domestic Assistance). Entity eligibility and organisation registration data are required for federal grant applications.

**EU Horizon Europe Proposal Templates and Funding and Tenders Portal**
- URL: https://ec.europa.eu/info/funding-tenders/opportunities/portal/screen/support/apis
- The European Commission's Funding and Tenders Portal governs all Horizon Europe proposal submissions. Proposals use structured online forms; the Portal exposes APIs for programmatic access to opportunity listings and submission status.

### Researcher Identity Standards

**ORCID (Open Researcher and Contributor ID)**
- URL: https://info.orcid.org/documentation/integration-and-api-faq/
- Persistent digital identifier for researchers, required by NIH (linked to SciENcv), NSF, and major publishers. ORCID REST APIs use OAuth 2.0 and support reading and writing funding, employment, and works records. Integrating ORCID allows auto-population of investigator profiles in grant applications.

**SciENcv (Science Experts Network Curriculum Vitae)**
- URL: https://www.ncbi.nlm.nih.gov/sciencv/
- NCBI-hosted researcher profile system that generates NIH- and NSF-compliant biosketches and Current and Pending (Other) Support documents. SciENcv pulls data from eRA Commons, MyNCBI, and ORCID. As of May 7, 2026, SciENcv-generated documents are mandatory for all NIH submissions. A grant writing assistant should integrate with or guide users through SciENcv to produce compliant biosketches.

### W3C and IETF Web Standards

**W3C WCAG 2.2 (Web Content Accessibility Guidelines)**
- URL: https://www.w3.org/WAI/standards-guidelines/wcag/
- The current legally enforced accessibility standard (Level AA) under ADA Title II (deadline April 24, 2026), the European Accessibility Act, and equivalent national frameworks. Grant writing software serving academic institutions, nonprofits, and government grantees must comply with WCAG 2.2 AA. WCAG 3.0 working draft is in review as of March 2026, with final publication expected no earlier than 2028.

**RFC 9110 — HTTP Semantics (IETF)**
- URL: https://www.rfc-editor.org/rfc/rfc9110
- The current specification governing HTTP/1.1 and HTTP/2 semantics. Foundational standard for all REST API design in the platform.

**RFC 6749 — OAuth 2.0 Authorization Framework (IETF)**
- URL: https://www.rfc-editor.org/rfc/rfc6749
- The standard authentication and authorisation protocol used by Grants.gov, ORCID, eRA Commons, Candid, and institutional identity providers (SSO). The grant writing assistant must implement OAuth 2.0 for third-party service integrations.

**RFC 7519 — JSON Web Tokens (JWT) (IETF)**
- URL: https://www.rfc-editor.org/rfc/rfc7519
- Widely used token format for OAuth 2.0 and OpenID Connect flows. Relevant for session management and API authentication within the platform.

### Data Model and API Specification Standards

**OpenAPI Specification 3.2 (OAS)**
- URL: https://spec.openapis.org/oas/v3.2.0.html
- Industry-standard machine-readable description format for REST APIs. Version 3.2.0 (released September 2025) adds streaming media type support (SSE, JSON Lines), native QUERY method support, and OAuth 2.0 Device Authorization Flow. The grant writing assistant's own API should publish an OAS 3.1+ document.

**JSON Schema (Draft 2020-12)**
- URL: https://json-schema.org/specification
- Standard for validating and describing JSON document structures. Applicable for defining structured data models for proposals, funders, budget line items, and compliance checklists within the platform.

### Security and Privacy Standards

**GDPR (General Data Protection Regulation) — EU 2016/679**
- URL: https://gdpr.eu/
- Applies to any AI tool processing personal data of EU residents, including researcher names, institutional affiliations, and unpublished research content. Key implications: data minimisation, purpose limitation, right to erasure, Data Protection Impact Assessments (DPIAs) for high-risk AI processing. Grant writing assistants must adopt zero-training-data-retention policies to protect proprietary research content.

**NIST SP 800-53 (Security and Privacy Controls for Information Systems)**
- URL: https://csrc.nist.gov/publications/detail/sp/800-53/rev-5/final
- Widely adopted US government framework for security controls applicable to systems handling federal grant data. Academic institutions and federal contractors using the platform may require NIST-aligned security controls.

**SOC 2 Type II (AICPA Trust Services Criteria)**
- URL: https://www.aicpa-cima.com/interest-areas/information-technology/resources/assurance
- De-facto enterprise SaaS security certification. Required by many institutional buyers (universities, hospitals, government agencies) before software procurement approval. Zero-data-retention policies for AI model training are critical for SOC 2 compliance in this domain.

### MCP Server Specification

**Model Context Protocol (MCP) — Anthropic**
- URL: https://modelcontextprotocol.io/
- Open standard (introduced November 2024) that defines how AI systems integrate with external tools and data sources. Relevant for building MCP server integrations that connect the grant writing assistant to Grants.gov, ORCID, institutional repositories, and research databases, enabling AI agents to search, retrieve, and draft from live data sources.

---

## Similar Products — Developer Documentation and APIs

### Grants.gov (US Federal Grant Opportunities)

- **Description:** The official US federal grant portal, distributing over $700 billion annually across all federal agencies. The Simpler Grants.gov initiative is rebuilding the platform with a modern RESTful API.
- **API Documentation:** https://www.grants.gov/api / https://grants.gov/api/api-guide
- **Simpler Grants.gov API:** https://simpler.grants.gov/developers — early-development RESTful API for opportunity search
- **GitHub:** https://github.com/HHS/simpler-grants-gov
- **Standards:** REST/JSON, API key authentication, paginated search
- **Authentication:** API key (obtained via Help Desk for some endpoints; primary search endpoint is unauthenticated)
- **Rate Limits:** Public endpoints available without authentication for opportunity search and retrieval

### NIH eRA Commons

- **Description:** NIH's Electronic Research Administration system for grant application submission, review tracking, and award management. As of 2026, it enforces the Common Forms (SciENcv-generated biosketches) for all submissions.
- **API Documentation:** https://www.era.nih.gov/ (system-to-system submission via Grants.gov XML Schema)
- **Developer Guide:** https://grants.nih.gov/grants-process/write-application/how-to-apply-application-guide
- **Standards:** XML-based S2S submission via Grants.gov; eRA Commons uses web-form-based submission for most applicants
- **Authentication:** eRA Commons username/password; institutional sign-on via federation
- **Key 2026 Change:** SciENcv Common Forms mandatory as of May 7, 2026

### NSF Research.gov

- **Description:** NSF's proposal preparation and submission system, replacing FastLane. All NSF principal investigators must use Research.gov.
- **API Documentation:** https://www.nsf.gov/digital/developer
- **Awards API:** https://resources.research.gov/common/webapi/awardapisearch-v1.htm — search awarded grants by keyword, institution, PI, and date
- **GitHub:** https://github.com/nsf-open
- **Standards:** REST/JSON for the Awards API; proposals submitted via web interface
- **Authentication:** Research.gov account; API key for Awards API
- **Notes:** Public Awards API supports programmatic search of funded NSF grants — useful for competitive landscape analysis features

### SAM.gov (System for Award Management)

- **Description:** The authoritative US government system for entity registration, federal contractor eligibility, and assistance listings (CFDA). Required for all federal grant applicants.
- **API Documentation:** https://open.gsa.gov/api/entity-api/
- **Federal Assistance Listings API:** https://open.gsa.gov/api/get-opportunities-public-api/
- **Standards:** REST/JSON, OpenAPI-described
- **Authentication:** API key from SAM.gov account settings
- **Rate Limits:** 10 requests/day (public); 1,000/day (registered entity)

### Candid (Foundation Directory Online)

- **Description:** The leading nonprofit funder database, aggregating IRS Form 990 data, direct funder reporting, and grant records. Provides programmatic access for grant prospecting and funder discovery.
- **API Developer Portal:** https://developer.candid.org/
- **Grants API:** https://developer.candid.org/reference/get-started-with-grants-api — returns grant dollar values, funder counts, recipient counts, and grant history
- **Grant Application Pre-population API:** https://developer.candid.org/docs/prepopulate-the-grant-application — Premier API v3 that auto-populates grant application forms with organisation data
- **Standards:** REST/JSON
- **Authentication:** API key
- **Notes:** Data includes grants from foundations, IRS 990 filings, and direct foundation reporting; highly relevant for funder discovery features

### ORCID API

- **Description:** Open Researcher and Contributor ID registry. Provides persistent researcher identifiers and structured profile data (education, employment, funding, publications). Mandatory for NIH submissions via SciENcv.
- **API Documentation:** https://info.orcid.org/documentation/integration-and-api-faq/
- **API Tutorial:** https://orcid.github.io/orcid-api-tutorial/
- **Integration Guide:** https://orcidus.lyrasis.org/technical-integration-guide/
- **SDKs/Libraries:** Community-maintained clients in Python, Java, and PHP
- **Standards:** REST/JSON, OAuth 2.0, OpenID Connect
- **Authentication:** OAuth 2.0 (Public API for read; Member API for write access)
- **Supported Identifiers:** ROR (Research Organization Registry), Fundref, Ringgold for institutional identifiers

### EU Funding and Tenders Portal

- **Description:** European Commission portal for all Horizon Europe, EIC, and other EU funding opportunity listings and proposal submissions.
- **API Documentation:** https://ec.europa.eu/info/funding-tenders/opportunities/portal/screen/support/apis
- **Submission System:** https://webgate.ec.europa.eu/funding-tenders-opportunities/spaces/OM/pages/1867927/Submit+a+proposal+%E2%80%94+Electronic+Submission+System
- **Standards:** EU Participant Portal web form-based submission; Portal APIs for opportunity discovery
- **Authentication:** EU Login (ECAS) federated identity
- **Notes:** Proposals submitted through the online Submission Wizard; structured section templates downloaded from the Portal

### Submittable

- **Description:** Grant application and programme management platform used by private foundations, government agencies, and nonprofit grantmakers. Supports both funder-side programme management and applicant submission.
- **API Documentation:** https://submittable-api.submittable.com/docs/v4/index.html (v4)
- **Python Client:** https://submittable-api-client.readthedocs.io/
- **Standards:** REST/JSON
- **Authentication:** Basic Authentication with API access token
- **Notes:** Read/write API enables programmatic submission retrieval, status updates, and workflow automation. Relevant for organisations using Submittable as their grant portal.

### OpenAI API (Text Generation)

- **Description:** REST API for GPT-series models used for proposal drafting, RFP parsing, budget narrative generation, and reviewer feedback analysis.
- **API Documentation:** https://platform.openai.com/docs/guides/text-generation
- **Developer Quickstart:** https://platform.openai.com/docs/quickstart
- **Models Reference:** https://platform.openai.com/docs/models
- **Standards:** REST/JSON, OpenAPI-described; Responses API preferred over Chat Completions
- **Authentication:** Bearer token (API key)
- **Notes:** GPT-5.5 is the current flagship for complex reasoning; GPT-5.4-mini and nano available for lower-latency workloads

### Anthropic Claude API

- **Description:** REST API for Claude models — suitable for long-document analysis (full RFP ingestion), structured data extraction from funding opportunity announcements, and proposal section drafting.
- **API Documentation:** https://platform.claude.com/docs/en/home
- **Python SDK:** https://github.com/anthropics/anthropic-sdk-python
- **Agent SDK:** https://github.com/anthropics/claude-agent-sdk-python
- **Standards:** REST/JSON; supports streaming (SSE)
- **Authentication:** API key (x-api-key header)
- **Notes:** Extended context windows are particularly useful for ingesting full RFP documents (often 50–150 pages) in a single pass for section extraction and compliance analysis

---

## Notes

**Zero-Data-Retention Policy Gap:** No published standard governs AI vendor zero-training-data-retention claims for grant writing tools. SOC 2 Type II and contractual Data Processing Addenda (DPAs) are currently the primary assurance mechanisms. This is an evolving area, particularly as academic and federal grant applicants handle highly sensitive unpublished research content.

**No Public Grant Writing Assistant APIs Found:** Neither Grantable, Grant Assistant (FreeWill), Granted AI, nor FundRobin publish developer APIs or SDKs. These are closed SaaS platforms with no integration surface beyond their own web interfaces. An open-source AI-native alternative with a well-documented public API would fill a significant gap in the ecosystem.

**Emerging MCP Integration Opportunity:** The Model Context Protocol (MCP) provides a natural integration layer for connecting a grant writing assistant to live data sources — Grants.gov opportunity listings, ORCID researcher profiles, Candid funder databases, and institutional repositories — without requiring custom one-off integrations for each data source.
