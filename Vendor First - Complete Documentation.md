# Vendor First — Complete Documentation

> **Upload Once. Map Many. Stay Compliant.**

This document is a combined reference of all Vendor First project documents.

---

## Table of Contents

0. [Master Content Alignment Sheet](#00-master-content-alignment-sheet)
1. [Vision, Business & Strategy Document](#01-vision-business--strategy-document)
2. [Pitch Deck](#02-pitch-deck)
3. [Product Specification (Sections A–P)](#03-product-specification-sections-ap)
4. [Master Data Dictionary & Business Rules Engine](#04-master-data-dictionary--business-rules-engine)
5. [Technical Architecture Blueprint](#05-technical-architecture-blueprint)
6. [Screen-by-Screen Wireframe Specification](#06-screen-by-screen-wireframe-specification)
7. [User Journeys & Workflow Maps](#07-user-journeys--workflow-maps)

---

# 00. Master Content Alignment Sheet

**Version:** 1.0  
**Status:** Single Source of Truth for Product Decisions

---

## One-Sentence Description

Vendor First is a compliance management platform that helps multi-client vendors upload documents once and instantly prove compliance to every client, requirement, asset, and staff member — all from one place.

---

## Problem / Insight / Mission / Vision

**Problem:** Multi-client vendors waste hours every week chasing, organizing, and re-sending compliance documents because each client has different requirements and there's no central system to manage it all.

**Insight:** Compliance isn't just about having the right documents — it's about being able to prove it to the right people at the right time, without friction.

**Mission:** Make compliance effortless for the businesses that power other businesses.

**Vision:** A world where vendors are trusted by default because their compliance is always visible, current, and verifiable.

---

## Who We Serve / Who We Don't Serve

**We serve:**
- Multi-client vendors (transportation, staffing, facilities, construction, logistics)
- Companies with 10–500 employees
- Operations managers, compliance managers, business owners
- Vendors who must prove compliance to 2+ clients simultaneously

**We don't serve:**
- Enterprise corporations with in-house compliance teams
- Single-client vendors with simple needs
- Individual contractors
- Clients who want to *manage* vendor compliance (we serve the vendor side)

---

## Core Users

| Role | Description | Primary Pain |
|---|---|---|
| Operations Manager | Day-to-day compliance tracking | Chasing renewals, organizing documents |
| Compliance Manager | Formal audits and regulatory filings | Proving compliance on demand |
| Fleet Manager | Vehicle and driver documentation | DOT compliance, insurance, licenses |
| Business Owner | High-level visibility | Knowing if the business is at risk |

---

## 5 Product Philosophy Principles

1. **Upload Once, Use Many Times** — A document uploaded once should satisfy every requirement it matches, across every client.
2. **Compliance Should Be Proactive, Not Reactive** — Warn operators before problems occur, not after.
3. **Built for Operators, Not Lawyers** — Plain language, clear status, minimal clicks.
4. **No Guessing** — Every compliance status must have a clear, traceable reason.
5. **Clients Trust What They Can See** — Give clients read-only portals so they never have to email for proof again.

---

## Four Core Entities

| Entity | Description |
|---|---|
| Documents | The compliance evidence — PDF, DOCX, image |
| Assets | Physical things that need compliance (vehicles, equipment) |
| Staff | People who need compliance (drivers, employees) |
| Clients | Organizations that require proof of compliance |

---

## Compliance Model

The compliance relationship flows:

```
Client → Requirement → Document → Entity → Compliance Status → Compliance Score
```

- A **Client** has **Requirements** (what they need to see)
- A **Requirement** is fulfilled by a **Document** (the evidence)
- A **Document** is mapped to an **Entity** (asset or staff member)
- The mapping produces a **Compliance Status** (Compliant / Expiring / Expired / Missing)
- Statuses roll up into a **Compliance Score** (0–100%)

---

## Key Terminology Glossary

| Term | Definition |
|---|---|
| Mapping | The link between a document and a requirement/entity/client |
| Compliance Status | The current state of a single requirement mapping (Compliant/Expiring/Expired/Missing) |
| Compliance Score | The aggregate health of all mappings for a vendor/client/asset/staff |
| Shared Portal | A read-only link given to clients to view vendor compliance |
| Alert | A proactive warning triggered by expiry or compliance risk |
| Requirement | A rule that defines what document is needed, for whom, by when |
| Version | A new upload of the same document type (e.g., renewed insurance) |

---

## Success Metrics (Product)

| Metric | Target |
|---|---|
| Time to first compliance score | < 10 minutes after signup |
| Document upload success rate | > 99% |
| Alert false positive rate | < 1% |
| Portal load time | < 2 seconds |
| Dashboard load time | < 2 seconds |

---

## Product Moat

1. **Multi-entity mapping** — one document, many destinations
2. **Auto-scoring** — compliance health calculated in real time
3. **Proactive alerts** — operators warned before expiry
4. **Client portal** — frictionless proof sharing

---

## Future Expansion Rule

We will only expand into a new feature or vertical when we can answer YES to all three:
1. Does it serve the vendor's need to prove compliance?
2. Does it reduce manual work for the operator?
3. Does it make the client relationship stronger?

---

## Final Decision Rule

When in doubt about a product decision, ask: *Does this make it easier for a vendor to prove compliance to a client?* If no — don't build it.

---

## Official Company Statement

Vendor First is a compliance operating system for multi-client vendors. We help transportation companies, staffing agencies, and service providers upload documents once and instantly prove compliance to every client, asset, and staff requirement — all from one platform. Our mission is to make compliance effortless for the businesses that power other businesses.

---

# 01. Vision, Business & Strategy Document

## Executive Summary

Vendor First is a compliance operating system built for multi-client vendors — transportation companies, staffing agencies, facility management firms, and similar businesses that must prove compliance to multiple clients simultaneously.

The core insight: compliance isn't just about *having* documents — it's about being able to *prove* it to the right people at the right time. Vendor First solves this with a single platform that lets vendors upload documents once and map them to unlimited clients, requirements, assets, and staff.

**Tagline:** Upload Once. Map Many. Stay Compliant.

---

## The Problem

Multi-client vendors face a compounding compliance burden:

- Each client has different requirements and formats
- Documents are scattered across email, shared drives, folders, and paper
- Manual tracking via spreadsheets breaks down at scale
- Renewals are missed because there is no early-warning system
- Audit requests require hours of document hunting

The result: lost contracts, failed audits, and operational chaos.

---

## The Insight

Most compliance tools are built for enterprises or for a single client-facing use case. No tool is designed specifically for the **vendor side** of the relationship — the company that must prove compliance to *many* clients at once.

Vendor First is built from the vendor's perspective. One upload. Many proofs.

---

## The Thesis

If you make it easy for vendors to maintain compliance across all their clients from one place, you:

1. Reduce the cost of compliance operations
2. Eliminate missed renewals and penalties
3. Create a competitive advantage (clients trust compliant vendors)
4. Generate a network effect as vendors share portals with clients

---

## Market Timing

- Regulatory burden on small/mid-size businesses is increasing
- Remote auditing has normalized since 2020 — clients now expect digital proof
- No dominant SaaS solution exists for vendor-side multi-client compliance
- AI-assisted document extraction is now affordable at the SMB price point

---

## Customer Profiles

### Primary: Operations Manager / Compliance Manager
- At a 20–200 person vendor company
- Responsible for renewing licenses, permits, insurance
- Currently using spreadsheets + email + shared drive
- Needs: one dashboard, early warnings, easy document uploads

### Secondary: Business Owner
- Wants visibility without being in the weeds
- Needs: high-level compliance score, audit-ready export

### Tertiary: Client (read-only)
- Wants to verify vendor compliance without chasing emails
- Needs: a link they can visit anytime to check status

---

## Product Description

Vendor First is a web-based SaaS platform with the following modules:

| Module | Purpose |
|---|---|
| Documents | Upload and version-control all compliance documents |
| Assets | Track vehicles, equipment, and physical assets |
| Staff | Track employees, drivers, contractors |
| Clients | Manage client relationships and requirements |
| Requirements | Define what documents are required for what |
| Mapping Engine | Link documents to requirements |
| Compliance Scoring | Auto-calculate compliance health |
| Alerts | Warn before things expire |
| Shared Portals | Give clients a read-only compliance view |

---

## Competitive Landscape

| Competitor | Weakness |
|---|---|
| Excel / Google Sheets | No automation, no scoring, no alerts |
| Generic document tools (DocuSign, SharePoint) | Not compliance-specific |
| Enterprise GRC tools (ServiceNow, Archer) | Too expensive, too complex, wrong audience |
| Industry-specific tools (e.g., fleet software) | Single-asset focused, not multi-client |

**Vendor First's moat:** purpose-built for multi-client vendor compliance, priced for SMB, designed for non-technical operators.

---

## Business Model

| Plan | Price | Included |
|---|---|---|
| Starter | $99/month | 1 user, 3 clients, 50 documents |
| Professional | $299/month | 5 users, unlimited clients, unlimited documents |
| Enterprise | Custom | Unlimited everything, SSO, API, dedicated support |

Annual plans offered at ~20% discount.

---

## Go-To-Market Strategy

**Phase 1 — Transportation Vertical**
- Target: trucking companies, bus operators, logistics providers
- Channel: direct outbound + LinkedIn
- Proof point: DOT compliance, driver license tracking, vehicle insurance

**Phase 2 — Expand to Adjacent Verticals**
- Staffing agencies (employee credentials)
- Facility management (vendor proof of insurance)
- Healthcare staffing (certifications, background checks)

**Phase 3 — Platform Play**
- API for clients to pull compliance data directly
- White-label portal for large enterprise clients
- Marketplace for compliance templates

---

## Success Metrics

| Metric | Target (Month 12) |
|---|---|
| Monthly Recurring Revenue (MRR) | $50,000 |
| Customers | 150 |
| Net Revenue Retention | >105% |
| Churn Rate | <3%/month |
| NPS | >40 |
| Support tickets per user | <0.5/month |

---

## What We Won't Build (Phase 1)

- We will NOT build a mobile app
- We will NOT build a client-facing compliance input tool
- We will NOT build e-signature workflows
- We will NOT build payroll or HR integrations
- We will NOT build AI document extraction (Phase 2+)

---

## Long-Term Vision

Vendor First becomes the compliance layer of the B2B economy — the platform through which any vendor proves trustworthiness to any client, in any industry.

In 5 years: vendors share a Vendor First compliance profile instead of emailing documents. Clients subscribe to vendor feeds. Compliance becomes a real-time signal, not a periodic audit.

---

## Company Mission, Vision & Tagline

**Mission:** Make compliance effortless for the businesses that power other businesses.

**Vision:** A world where vendors are trusted by default — because their compliance is always visible, always current, always verifiable.

**Tagline:** Upload Once. Map Many. Stay Compliant.

---

## Elevator Pitch

Vendor First is compliance software for multi-client vendors. Instead of hunting for documents every time a client asks for proof, vendors upload once and share with everyone. Our mapping engine links documents to clients, assets, and staff automatically — so when insurance renews, every client sees it immediately. We track expiry dates, calculate compliance scores, and give clients a live portal to verify you anytime. Think of it as the compliance layer for the vendor side of every B2B relationship.

---

# 02. Pitch Deck

> **Note:** A dedicated pitch deck PDF was not included in the provided project files. This section is reserved for pitch deck content when available.

---

# 03. Product Specification (Sections A–P)

## Universal Component Specification Standard (UCSS)

> The UCSS defines the exact specification for every component in the Vendor First platform. Every module follows the same 18-section template.

---

## UCSS Component Template (18 Required Sections)

Every component specification includes:

1. Component Overview
2. Component Purpose
3. Data Requirements
4. UI/UX Layout
5. Component States
6. User Interactions
7. Form Fields & Validation
8. API Integrations
9. Database Operations
10. Business Logic
11. Error Handling
12. Loading States
13. Empty States
14. Success States
15. Analytics Events
16. Accessibility
17. Mobile Behavior
18. Acceptance Criteria

---

## Development Philosophy

- **Server-first rendering** — all list pages use server components where possible
- **Optimistic UI** — mutations update local state before server confirmation
- **Error boundaries** — every module has an error boundary
- **Loading skeletons** — no spinners; use skeleton screens for all loading states
- **Accessibility first** — WCAG AA minimum on all components
- **Mobile responsive** — every page must work on 375px viewport minimum

---

## Section A: Foundation — Design System

**Primary Font:** Inter (Google Fonts)  
**Icon Library:** Lucide Icons (consistent throughout)

**Color System:**

| Token | Hex | Usage |
|---|---|---|
| Primary Blue | #2563EB | Primary buttons, links, active nav |
| Success Green | #10B981 | Compliant status, success states |
| Warning Amber | #F59E0B | Expiring status, warnings |
| Danger Red | #EF4444 | Expired status, errors, destructive |
| Background | #F8FAFC | Page background |
| Surface | #FFFFFF | Cards, modals, panels |
| Border | #E2E8F0 | Card borders, table dividers |
| Text Primary | #0F172A | Headings, main text |
| Text Secondary | #64748B | Labels, subtitles, captions |

**Typography Scale:**

| Token | Size | Weight | Usage |
|---|---|---|---|
| H1 | 30px | 700 | Page titles |
| H2 | 24px | 600 | Section titles |
| H3 | 20px | 600 | Card titles |
| H4 | 16px | 600 | Subsection titles |
| H5 | 14px | 600 | Labels, small titles |
| Body | 14px | 400 | Default body text |
| Small | 12px | 400 | Captions, metadata |

**Spacing System:** 8px base grid (4 / 8 / 12 / 16 / 24 / 32 / 48 / 64)

**Layout System:**
- Sidebar: 280px fixed width
- Top nav: 72px height
- Content area: remaining viewport

**Button System:**

| Variant | Usage |
|---|---|
| Primary | Main CTA (Add, Save, Confirm) |
| Secondary | Secondary actions (Edit, Export) |
| Danger | Destructive (Archive, Delete) |
| Ghost | Tertiary (Cancel, Dismiss) |

**Design References:** Stripe, Linear, Mercury, Ramp, Notion

**4 UX Principles:**
1. **Show status clearly** — Compliance status is the most important information. Always visible, always color-coded.
2. **Reduce clicks** — Common actions reachable in 2 clicks maximum.
3. **Guide new users** — Empty states teach, they don't just say "nothing here."
4. **Trust the user** — Don't ask for confirmation twice. One confirm dialog maximum for destructive actions.

---

## Section B: Assets Module

### Assets List Page

**URL:** `/assets`

**Table Columns:**

| Column | Data Source | Sortable |
|---|---|---|
| Asset Name | assets.name | Yes |
| Asset Type | assets.asset_type | Yes |
| Registration # | assets.registration_number | No |
| Status | assets.status (badge) | Yes |
| Compliance Score | compliance_scores | Yes |
| Documents | count of active mappings | No |
| Last Activity | assets.updated_at | Yes |

**Filters:** Asset Type, Status, Compliance Score Range  
**Search:** By asset name, registration number, VIN  
**Primary Action:** "Add Asset" → opens Add Asset Modal

---

### Add Asset Modal

| Field | Type | Required | Validation |
|---|---|---|---|
| Asset Name | text | Yes | Max 200 chars |
| Asset Type | select | Yes | bus / mini_bus / van / suv / sedan / trailer / equipment / other |
| Registration Number | text | No | Max 50 chars |
| VIN | text | No | Max 17 chars |
| Year | number | No | 4 digits, 1900–current+1 |
| Manufacturer | text | No | Max 100 chars |
| Model | text | No | Max 100 chars |
| Capacity | number | No | Positive integer |
| Status | select | Yes | active / inactive / sold / scrapped — default: active |
| Purchase Date | date | No | Must be past date |
| Notes | textarea | No | Max 2000 chars |
| Tags | tag input | No | Array of strings |

**API:** `POST /assets`

---

### Asset Details Page

**URL:** `/assets/{id}`

**Tabs:** Overview · Documents · Staff · Clients · Compliance · Activity

---

### Asset API Endpoints

| Method | Path | Description |
|---|---|---|
| GET | /assets | List all assets (paginated, filtered) |
| POST | /assets | Create new asset |
| GET | /assets/:id | Get asset details |
| PATCH | /assets/:id | Update asset |
| DELETE | /assets/:id | Soft delete asset |
| GET | /assets/:id/documents | Documents for asset |
| GET | /assets/:id/compliance | Compliance data |
| GET | /assets/:id/activity | Activity log |

---

### Asset DB Table

```sql
CREATE TABLE assets (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  company_id UUID NOT NULL REFERENCES companies(id),
  name VARCHAR(200) NOT NULL,
  asset_type VARCHAR(50) NOT NULL,
  registration_number VARCHAR(50),
  vin VARCHAR(17),
  year INTEGER,
  manufacturer VARCHAR(100),
  model VARCHAR(100),
  capacity INTEGER,
  status VARCHAR(20) NOT NULL DEFAULT 'active',
  purchase_date DATE,
  notes TEXT,
  tags TEXT[],
  created_by UUID NOT NULL REFERENCES users(id),
  created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
  updated_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
  deleted_at TIMESTAMPTZ
);

CREATE INDEX idx_assets_company_id ON assets(company_id);
CREATE INDEX idx_assets_status ON assets(status);
CREATE INDEX idx_assets_company_deleted ON assets(company_id, deleted_at);
```

---

### Assets Acceptance Criteria

- [ ] List all assets filtered by company
- [ ] Search by name or registration number
- [ ] Filter by type and status
- [ ] Add asset via modal with inline validation
- [ ] Edit existing asset
- [ ] Soft-delete (archive) asset
- [ ] Details page shows all 6 tabs
- [ ] Compliance tab shows real-time score and mapping statuses
- [ ] Activity tab shows all changes with actor and timestamp
- [ ] All API calls scoped to company_id

---

## Section C: Staff Module

### Staff List Page

**URL:** `/staff`

**Table Columns:**

| Column | Sortable |
|---|---|
| Name (first + last) | Yes |
| Employee ID | No |
| Role (badge) | Yes |
| Employment Type | Yes |
| Status (badge) | Yes |
| Compliance Score | Yes |
| Documents (count) | No |
| Last Activity | Yes |

**Primary Action:** "Add Staff Member" → Add Staff Modal

---

### Add Staff Modal

| Field | Type | Required | Validation |
|---|---|---|---|
| First Name | text | Yes | Max 100 chars |
| Last Name | text | Yes | Max 100 chars |
| Employee ID | text | No | Max 50 chars |
| Email | email | No | Valid email format |
| Phone | text | No | Phone format |
| Role | select | Yes | driver / mechanic / dispatcher / operations / compliance / manager / contractor / other |
| Employment Type | select | Yes | full_time / part_time / contractor / seasonal |
| Hire Date | date | No | Past date |
| Status | select | Yes | active / inactive / terminated — default: active |
| Notes | textarea | No | Max 2000 chars |
| Tags | tag input | No | Array |

**API:** `POST /staff`

---

### Staff Details Page

**URL:** `/staff/{id}`

**Tabs:** Overview · Documents · Assignments · Clients · Compliance · Activity

---

### Staff API Endpoints

| Method | Path | Description |
|---|---|---|
| GET | /staff | List all staff (paginated, filtered) |
| POST | /staff | Create new staff member |
| GET | /staff/:id | Get staff details |
| PATCH | /staff/:id | Update staff member |
| DELETE | /staff/:id | Soft delete |
| GET | /staff/:id/documents | Documents for this staff member |
| GET | /staff/:id/compliance | Compliance data |
| GET | /staff/:id/activity | Activity log |

---

### Staff Acceptance Criteria

- [ ] List all staff filtered by company
- [ ] Search by name or employee ID
- [ ] Filter by role, employment type, status
- [ ] Add staff member via modal with inline validation
- [ ] Edit staff member
- [ ] Soft-delete staff member
- [ ] Details page shows all 6 tabs
- [ ] Compliance tab shows real-time score and mapping statuses
- [ ] All calls scoped to company_id

---

## Section D: Clients Module

### Client List Page

**URL:** `/clients`

**Table Columns:**

| Column | Sortable |
|---|---|
| Client Name | Yes |
| Industry | Yes |
| Contact Name | No |
| Status (badge) | Yes |
| Compliance Score | Yes |
| Requirements (count) | No |
| Last Activity | Yes |

**Primary Action:** "Add Client" → Add Client Modal

---

### Add Client Modal

**Section 1 — Basic Info:** Client Name (required), Industry, Status, Notes, Tags

**Section 2 — Primary Contact:** Contact Name, Contact Email, Contact Phone

**Section 3 — Compliance Settings:** Compliance Threshold (0–100, default: 80), Alert notifications toggle

**API:** `POST /clients`

---

### Client Details Page

**URL:** `/clients/{id}`

**8 Tabs:** Overview · Requirements · Assets · Staff · Documents · Compliance · Shared Access · Activity

---

### Client API Endpoints

| Method | Path | Description |
|---|---|---|
| GET | /clients | List clients |
| POST | /clients | Create client |
| GET | /clients/:id | Get client details |
| PATCH | /clients/:id | Update client |
| DELETE | /clients/:id | Soft delete |
| GET | /clients/:id/requirements | Client requirements |
| GET | /clients/:id/compliance | Compliance breakdown |
| GET | /clients/:id/portals | Shared portals |
| GET | /clients/:id/activity | Activity log |

---

### Client Acceptance Criteria

- [ ] List all clients with pagination
- [ ] Search by client name
- [ ] Filter by status
- [ ] Add client with 3-section form
- [ ] Edit client info
- [ ] Soft-delete client
- [ ] Client Details shows 8 tabs
- [ ] Compliance tab shows score per entity
- [ ] Shared Access tab shows all portals and view counts

---

## Section E: Requirement Engine

### Requirement Types

| Type | Description |
|---|---|
| Company | Applies to the vendor company as a whole (e.g., general liability) |
| Asset | Applies to a specific asset type (e.g., vehicle registration) |
| Staff | Applies to a specific staff role (e.g., driver's license) |
| Client Specific | Applies only when serving a specific client |

---

### Requirements List Page

**URL:** `/requirements`

**Table Columns:** Requirement Name · Type (badge) · Client · Document Type Required · Mandatory · Active Mappings (count) · Status

**Primary Action:** "Add Requirement" → Add Requirement Modal

---

### Add Requirement Modal

**Section 1 — Basic Info:** Name (required), Description, Status

**Section 2 — Compliance Rules:** Requirement Type, Is Mandatory (toggle, default: on), Requires Expiry Date (toggle, default: on), Grace Period Days (default: 0)

**Section 3 — Validation Settings:** Document Type Required, Validation notes

**Section 4 — Assignment Target:**
- If client_specific → select Client
- If asset → select Asset Type(s)
- If staff → select Role(s)

**API:** `POST /requirements`

---

### Requirement Status Engine

Runs automatically (via BullMQ queue worker) whenever:
- A document mapping is created or updated
- A document version is uploaded
- A document expiry date changes
- The scheduled daily job runs

Evaluates every mapping against the 5 business rules and updates `compliance_status`.

---

### Requirement API Endpoints

| Method | Path | Description |
|---|---|---|
| GET | /requirements | List requirements |
| POST | /requirements | Create requirement |
| GET | /requirements/:id | Get details |
| PATCH | /requirements/:id | Update requirement |
| DELETE | /requirements/:id | Soft delete |
| GET | /requirements/:id/mappings | All mappings |
| GET | /requirements/:id/compliance | Compliance summary |

---

## Section F: Mapping Engine

> The Mapping Engine is the core intelligence layer of Vendor First. It links documents to requirements, entities, and clients — and evaluates compliance status.

### Mapping Types

| Mapping Type | Description |
|---|---|
| Company → Requirement | Company-level document satisfies a company requirement |
| Asset → Requirement | Asset document satisfies an asset requirement |
| Staff → Requirement | Staff document satisfies a staff requirement |
| Entity → Client Requirement | Any entity document satisfies a client-specific requirement |

---

### Mappings List Page

**URL:** `/mappings`

**Table Columns:** Document Name · Requirement · Entity (type + name) · Client · Compliance Status (badge) · Expiry Date · Last Evaluated

**Filters:** Requirement, Entity Type, Client, Compliance Status

---

### Mapping Wizard (5 Steps)

**Step 1 — Select Target Requirement:** Search and select a requirement

**Step 2 — Select Entity:** Based on requirement type — select asset, staff member, or company-level. Supports multi-select for bulk mapping.

**Step 3 — Select Document:** Browse or search documents filtered by owner type

**Step 4 — Validation Review:** System evaluates the proposed mapping and shows compliance status result with any warnings

**Step 5 — Confirm:** Summary of mapping details → "Create Mapping" → triggers compliance recalculation

---

### Compliance Evaluation Engine (5 Auto-Rules)

Runs automatically after any mapping change:

1. If no document version exists → `missing`
2. If document is archived or deleted → `missing`
3. If expiry date exists and is past → `expired`
4. If expiry date is within 30 days → `expiring`
5. All checks pass → `compliant`

---

### Bulk Mapping

User selects multiple entities → applies same document + requirement to all → wizard creates N mapping records → compliance recalculated for all N after creation.

---

### Mapping API Endpoints

| Method | Path | Description |
|---|---|---|
| GET | /mappings | List mappings |
| POST | /mappings | Create mapping |
| POST | /mappings/bulk | Bulk create mappings |
| GET | /mappings/:id | Get mapping details |
| PATCH | /mappings/:id | Update mapping |
| DELETE | /mappings/:id | Soft delete mapping |
| POST | /mappings/:id/evaluate | Trigger re-evaluation |

---

### Mapping DB Table

```sql
CREATE TABLE requirement_mappings (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  company_id UUID NOT NULL REFERENCES companies(id),
  requirement_id UUID NOT NULL REFERENCES requirements(id),
  document_id UUID NOT NULL REFERENCES documents(id),
  document_version_id UUID NOT NULL REFERENCES document_versions(id),
  entity_type VARCHAR(20) NOT NULL,
  entity_id UUID,
  client_id UUID REFERENCES clients(id),
  compliance_status VARCHAR(20) NOT NULL DEFAULT 'missing',
  mapped_by UUID NOT NULL REFERENCES users(id),
  mapped_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
  last_evaluated_at TIMESTAMPTZ,
  created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
  updated_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
  deleted_at TIMESTAMPTZ
);

CREATE INDEX idx_mappings_company_id ON requirement_mappings(company_id);
CREATE INDEX idx_mappings_requirement_id ON requirement_mappings(requirement_id);
CREATE INDEX idx_mappings_entity ON requirement_mappings(entity_type, entity_id);
CREATE INDEX idx_mappings_compliance_status ON requirement_mappings(compliance_status);
```

---

## Section G: Compliance Scoring Engine

### 5 Score Types

| Score Type | Description |
|---|---|
| Vendor Score | Overall compliance health across all mappings |
| Client Score | Compliance health for all entities serving a specific client |
| Asset Score | Compliance health for all requirements for a specific asset |
| Staff Score | Compliance health for all requirements for a specific staff member |
| Requirement Score | % of entities that satisfy a specific requirement |

---

### Scoring Methodology

```
score = (SUM of mapping weights) / (COUNT of mappings) × 100

where weight:
  compliant  → 1.0
  expiring   → 0.5
  expired    → 0.0
  missing    → 0.0
```

All scores rounded to nearest integer. Displayed as 0–100%.

**Score Status Thresholds:**

| Status | Range | Color |
|---|---|---|
| Green | 90–100% | #10B981 |
| Yellow | 70–89% | #F59E0B |
| Red | 0–69% | #EF4444 |

---

### Score Calculation Engine

BullMQ queue worker that:
1. Listens for `compliance-recalc` events
2. Fetches all relevant mappings
3. Calculates score using formula above
4. Saves to `compliance_scores` table
5. Triggers alerts if score drops below threshold

Triggers on: mapping created/updated/deleted · document version uploaded · document archived · daily cron (midnight UTC)

---

### Dashboard Score Widget

Circular progress indicator (doughnut chart):
- Large center number: overall vendor score %
- Color: green / amber / red based on threshold
- Below: breakdown by Client / Asset / Staff scores
- Click → navigate to Compliance module

---

### Compliance Trend Engine

| Period | Data Points |
|---|---|
| 7 days | Daily snapshots |
| 30 days | Daily snapshots |
| 90 days | Weekly snapshots |
| 12 months | Monthly snapshots |

---

### Compliance Score DB Table

```sql
CREATE TABLE compliance_scores (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  company_id UUID NOT NULL REFERENCES companies(id),
  score_type VARCHAR(20) NOT NULL,
  entity_id UUID,
  score INTEGER NOT NULL,
  status VARCHAR(10) NOT NULL,
  total_mappings INTEGER NOT NULL DEFAULT 0,
  compliant_count INTEGER NOT NULL DEFAULT 0,
  expiring_count INTEGER NOT NULL DEFAULT 0,
  expired_count INTEGER NOT NULL DEFAULT 0,
  missing_count INTEGER NOT NULL DEFAULT 0,
  calculated_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
  created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
  updated_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE INDEX idx_scores_company_id ON compliance_scores(company_id);
CREATE INDEX idx_scores_type_entity ON compliance_scores(score_type, entity_id);
```

---

### Compliance Scoring Acceptance Criteria

- [ ] Vendor, client, asset, and staff scores calculated correctly
- [ ] Score updates within 30 seconds of a mapping change
- [ ] Dashboard shows current vendor score with correct color
- [ ] Trend charts available for 7d / 30d / 90d / 12m
- [ ] Score history stored and queryable
- [ ] Manual rebuild available

---

## Section H: Alerts & Notification Engine

### 5 Alert Types

| Alert Type | Trigger |
|---|---|
| Document Expiry | Document approaches or passes expiry date |
| Requirement Missing | Requirement has no mapping after grace period |
| Mapping Gap | A required entity has no document mapped |
| Score Drop | Compliance score drops below threshold |
| Critical | Any combination that causes score < 50% |

---

### 4 Priority Levels

| Priority | Color | Response Time |
|---|---|---|
| Low | Gray | Informational only |
| Medium | Amber | Action needed within 30 days |
| High | Orange | Action needed within 14 days |
| Critical | Red | Action needed immediately |

---

### Warning Windows

| Days Before Expiry | Priority |
|---|---|
| 90 days | Low |
| 60 days | Low |
| 30 days | Medium |
| 14 days | High |
| 7 days | High |
| 1 day | Critical |
| 0 days (expiry day) | Critical |

---

### Alert Center Page

**URL:** `/alerts`

**Columns:** Priority (badge) · Alert Title · Related Entity (link) · Trigger Date · Status · Actions

**Features:** Filter by type/priority/status · "Mark all as read" · Per-row "Resolve" action

---

### Document Expiry Engine Schedule

Runs daily at 6:00 AM UTC. For every active document version with an expiry date:
1. Calculate days until expiry
2. If days matches a warning window: create alert
3. Check for duplicate — skip if alert already exists for this document + window
4. Set priority based on window
5. Queue email notification

---

### Notification Channels

**Phase 1 (MVP):** In-App (Alert Center + bell icon) · Email (immediate for High/Critical; daily digest for Low/Medium)

**Phase 2 (Future):** SMS · WhatsApp · Slack integration

---

### Bell Icon States

| State | Appearance |
|---|---|
| No unread alerts | Bell outline, no badge |
| 1–9 unread | Bell with number badge (blue) |
| 10+ unread | Bell with "9+" badge (blue) |
| Has critical alert | Bell with "!" badge (red) |

---

### Alert API Endpoints

| Method | Path | Description |
|---|---|---|
| GET | /alerts | List alerts (filtered, paginated) |
| GET | /alerts/:id | Get alert details |
| PATCH | /alerts/:id/read | Mark as read |
| PATCH | /alerts/:id/resolve | Mark as resolved |
| POST | /alerts/mark-all-read | Mark all as read |
| GET | /alerts/counts | Count by priority |

---

### Alerts Acceptance Criteria

- [ ] Alerts generated at 90/60/30/14/7/1/0 days before expiry
- [ ] No duplicate alerts for same document + window
- [ ] Alert Center shows all unresolved alerts
- [ ] Bell icon shows unread count; critical alerts show red badge
- [ ] Email sent immediately for High/Critical
- [ ] Daily digest email sent at 7 AM
- [ ] Alerts auto-resolve when compliance is restored

---

## Section I: Shared Compliance Portal

### 3 Portal Types

| Portal Type | Purpose |
|---|---|
| Client-Specific | Scoped to one client — shows their requirements and proof |
| General | Shows overall vendor compliance — for prospects or partners |
| Audit | Curated document set for a specific audit request |

---

### Share Link Creation Modal (5 Sections)

**Section 1 — Link Info:** Portal Name (required), Description, Portal Type, Client (if client_specific)

**Section 2 — Access Control:** Expiry Date (optional), Password Protection (optional), Max Views (optional)

**Section 3 — Visible Sections:** Toggles for Compliance Score / Document List / Asset List / Staff List / Requirement Status

**Section 4 — Document Visibility:** All Documents (default) or select specific documents

**Section 5 — Entity Filters:** All Entities (default) or filter to specific assets/staff

---

### Public Portal Page

**URL:** `/portal/{secure_token}`

Accessible without login (token only; password gate if set).

**Content:** Vendor company name · "Compliance Status as of [date]" · Compliance score widget · Sections per configuration (summary table / document list / asset breakdown / staff breakdown) · "Powered by Vendor First" footer

**Behavior:**
- Every view tracked (view_count + last_viewed_at)
- Expired portal: "This link has expired"
- Revoked portal: "This link is no longer active"

---

### Portal URL Structure

```
https://app.vendorfirst.com/portal/{secure_token}
```

Token: minimum 64 characters, cryptographically random, globally unique.

---

### Portal API Endpoints

| Method | Path | Description |
|---|---|---|
| GET | /portals | List all portals for company |
| POST | /portals | Create new portal |
| GET | /portals/:id | Get portal details |
| PATCH | /portals/:id | Update portal settings |
| DELETE | /portals/:id | Revoke portal |
| GET | /portal/:token | Public portal view (no auth) |
| POST | /portal/:token/verify | Verify portal password |
| GET | /portals/:id/views | View tracking history |

---

### Portal Acceptance Criteria

- [ ] Portal created with secure 64+ char token
- [ ] Public access without login via /portal/{token}
- [ ] Expired/revoked portals show correct message
- [ ] Password-protected portals require password before content
- [ ] Every view increments view count and logs IP/user agent/timestamp
- [ ] Vendor can revoke any portal instantly
- [ ] Content reflects section configuration set at creation

---

## Section J: System Architecture & Database Design

### 3 Architecture Principles

1. **Everything scoped to company_id** — Multi-tenancy enforced at every layer.
2. **Soft deletes everywhere** — No data permanently removed. Everything auditable.
3. **Events drive recalculation** — Scores and alerts are computed by background workers and stored. Reads are fast.

---

### Core Entity Relationship Model

```
Company (1)
  ├── Users (many)
  ├── Assets (many)
  ├── Staff (many)
  ├── Documents (many)
  │     └── Document Versions (many)
  ├── Clients (many)
  │     └── Requirements (many)
  │           └── Requirement Mappings (many)
  │                 ├── → Document Version
  │                 ├── → Entity (Asset or Staff)
  │                 └── → Compliance Status
  ├── Compliance Scores (many)
  ├── Alerts (many)
  └── Shared Portals (many)
```

---

### Core Tables Summary

All tables include: `id` (UUID) · `company_id` (UUID) · `created_at` · `updated_at` · `deleted_at`

**companies** · **users** · **documents** · **document_versions** · **assets** · **staff** · **clients** · **requirements** · **requirement_mappings** · **alerts** · **compliance_scores** · **shared_portals** · **portal_views** · **activity_log** · **audit_trail**

---

## Section K: Permissions & Security Model

### 3 Roles

| Role | Access Level |
|---|---|
| Owner | Full access — billing, user management, all operations |
| Manager | Full operational access — no billing, cannot remove Owner |
| Staff | Read-only — view documents and compliance status |

---

### Permission Matrix

| Action | Owner | Manager | Staff |
|---|---|---|---|
| View dashboard | ✅ | ✅ | ✅ |
| Upload documents | ✅ | ✅ | ❌ |
| Add/edit assets | ✅ | ✅ | ❌ |
| Add/edit staff | ✅ | ✅ | ❌ |
| Add/edit clients | ✅ | ✅ | ❌ |
| Create requirements | ✅ | ✅ | ❌ |
| Create mappings | ✅ | ✅ | ❌ |
| Create shared portals | ✅ | ✅ | ❌ |
| Manage users | ✅ | ❌ | ❌ |
| Access billing | ✅ | ❌ | ❌ |
| View audit trail | ✅ | ✅ | ❌ |

---

### Security Requirements

| Requirement | Specification |
|---|---|
| Password minimum | 12 characters |
| Password hashing | bcrypt, cost factor 12 |
| Session timeout | 12 hours |
| Access token | JWT, 15-minute expiry |
| Refresh token | 7 days, HTTP-only cookie |
| Portal tokens | 64+ characters, cryptographically random |
| Transport | HTTPS only |
| File access | Signed S3 URLs, 15-minute expiry |
| MFA | Phase 2 |

---

## Section L: API Standards

### Standard Response Format

**Success:**
```json
{
  "success": true,
  "data": { },
  "meta": { "total": 100, "page": 1, "limit": 25 }
}
```

**Error:**
```json
{
  "success": false,
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "Human-readable error message",
    "details": []
  }
}
```

### RESTful Naming Conventions

- Collections: plural nouns (`/assets`, `/clients`)
- Single record: `/{id}` (`/assets/uuid`)
- Nested resources: `/{parent}/{id}/{child}` (`/assets/{id}/documents`)
- Actions: `/{id}/{verb}` (`/alerts/{id}/resolve`)

Auth: `Authorization: Bearer {access_token}` header on all authenticated endpoints. Rate limit: 100 req/min per user (MVP).

---

## Section M: Activity Logging Framework

### Activity Log Table

```sql
CREATE TABLE activity_log (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  company_id UUID NOT NULL REFERENCES companies(id),
  actor_id UUID NOT NULL REFERENCES users(id),
  actor_name VARCHAR(200) NOT NULL,
  action VARCHAR(50) NOT NULL,
  entity_type VARCHAR(50) NOT NULL,
  entity_id UUID NOT NULL,
  entity_name VARCHAR(200) NOT NULL,
  description TEXT NOT NULL,
  metadata JSONB,
  created_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);
```

### Human-Readable Format

```
{Actor Name} {past-tense verb} {entity type} "{entity name}" {optional context}
```

Examples:
- "Sarah uploaded Insurance Certificate v3"
- "James added Asset Bus-042"
- "System recalculated compliance score for Acme Corp (82% → 91%)"

---

## Section N: Audit Trail System

### Activity Log vs Audit Trail

| Feature | Activity Log | Audit Trail |
|---|---|---|
| Audience | End users | Admins / Compliance officers |
| Format | Human-readable sentence | Structured JSON diff |
| Captures | What happened | Exact before/after values |
| Deletable | No | No |
| Retention | 7 years | 7 years |

---

### Audit Trail Table

```sql
CREATE TABLE audit_trail (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  company_id UUID NOT NULL,
  table_name VARCHAR(100) NOT NULL,
  record_id UUID NOT NULL,
  action VARCHAR(20) NOT NULL,
  old_value JSONB,
  new_value JSONB,
  changed_by UUID NOT NULL REFERENCES users(id),
  changed_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
  ip_address INET,
  user_agent TEXT
);

CREATE INDEX idx_audit_company_id ON audit_trail(company_id);
CREATE INDEX idx_audit_table_record ON audit_trail(table_name, record_id);
CREATE INDEX idx_audit_changed_at ON audit_trail(changed_at);
```

**Immutability Rule:** No application code may issue UPDATE or DELETE against `audit_trail`. Enforced at database level via row-level security.

---

## Section O: MVP Acceptance Criteria

### User Management
- [ ] Signup with email + password (12 char min)
- [ ] Email verification before first login
- [ ] JWT issued on login; refresh token rotates on use
- [ ] Session expires after 12 hours
- [ ] Role-based access enforced on all endpoints

### Documents
- [ ] Upload PDF, DOCX, PNG, JPG, JPEG (max 50MB)
- [ ] Files stored in S3 only
- [ ] Each upload creates a new version; prior versions retained
- [ ] Expiry date and issue date captured
- [ ] Soft-delete only (archive)

### Assets / Staff / Clients
- [ ] Full CRUD (soft delete)
- [ ] All enum options available
- [ ] Details pages with all tabs
- [ ] Compliance tab shows real-time score

### Requirements + Mapping
- [ ] 4 requirement types supported
- [ ] Mapping Wizard (5 steps)
- [ ] Bulk mapping creation
- [ ] Compliance status evaluated immediately on creation and on document update

### Compliance
- [ ] Vendor, client, asset, and staff scores calculated
- [ ] Score updates within 30 seconds of mapping change
- [ ] Score history tracked

### Alerts
- [ ] Alerts at 90/60/30/14/7/1/0 days
- [ ] No duplicate alerts
- [ ] In-app Alert Center + bell icon
- [ ] Email for High/Critical; daily digest for Low/Medium
- [ ] Alerts auto-resolve when compliance is restored

### Shared Portal
- [ ] 64+ char secure token
- [ ] Public access without login
- [ ] 3 portal types; password + expiry options
- [ ] View tracking

### Security
- [ ] All endpoints require auth (except portal)
- [ ] All queries filter by company_id
- [ ] bcrypt hashing; HTTPS only; signed S3 URLs

### Performance
- [ ] Dashboard load < 2 seconds
- [ ] File upload complete < 5 seconds
- [ ] Compliance recalculation < 30 seconds

---

## Section P: UX/UI Design System & Component Library

### Design Philosophy

**Professional** — Trustworthy, precise, reliable. No gimmicks.  
**Fast** — Optimistic updates, loading skeletons, prefetching.  
**Clean** — Information density without clutter.  
**Trustworthy** — Clean typography, consistent spacing, predictable behavior.

---

### Layout System

```
┌──────────────────────────────────────────────────────────────────┐
│  Top Navigation (72px)                                           │
│  Logo | Search | Bell | User Avatar                              │
├──────────────┬───────────────────────────────────────────────────┤
│              │                                                    │
│   Sidebar    │   Content Area                                     │
│   (280px)    │   (remaining viewport)                            │
│              │                                                    │
│   Nav Items  │   Page Header (title + actions)                   │
│              │   ─────────────────────────────                   │
│              │   Filter Bar                                       │
│              │   ─────────────────────────────                   │
│              │   Main Content (table / cards)                    │
│              │                                                    │
└──────────────┴───────────────────────────────────────────────────┘
```

### Sidebar Navigation

```
Dashboard
Documents
Assets
Staff
Clients
Requirements
Mappings
Compliance
Alerts  [+ badge]
Portals
── divider ──
Settings
Help
```

---

### Component Library

**Atoms:** Button · Badge · Input · Select · Toggle · Checkbox · Radio · Tag/Chip · Avatar · Tooltip · Divider

**Molecules:** Search Bar · Filter Bar · Pagination · Breadcrumb · Tabs · Card · Stat Card · Alert Banner · Toast · Empty State · Loading Skeleton

**Organisms:** Data Table · Modal · Drawer · Form · Compliance Score Widget · Activity Feed · Alert Center Panel · File Uploader

**Templates:** List Page · Details Page · Settings Page · Public Portal Page

---

### Table Component Spec

- Sticky header on scroll
- Row hover: light background highlight
- Row click: navigates to detail page
- Checkbox column for bulk actions
- Sort indicator: arrow icon in column header
- Empty state when filtered results = 0
- Loading state: skeleton rows

---

### Modal Spec

- Overlay: black at 50% opacity
- Width: 480px (standard) / 640px (wide) / fullscreen (wizard)
- Close: X button + click overlay + Escape key
- Footer: action buttons right-aligned (Cancel, Primary Action)
- Destructive actions: danger variant button, one confirmation max

---

### Empty State Spec

Every empty state: icon (Lucide, 48px) + "No {entity} yet" title + description + CTA button

Example — Assets: Truck icon · "No assets added yet" · "Track your vehicles and equipment to monitor their compliance status." · "Add Your First Asset"

---

### Accessibility (WCAG AA)

- Minimum contrast: 4.5:1 body text, 3:1 large text
- All interactive elements keyboard navigable
- Focus ring visible; all icons have aria-label or alt text
- Form fields have associated labels; errors linked via aria-describedby
- Modal traps focus; skip-to-content link on each page

---

### Mobile Responsiveness

- Breakpoints: 375px (mobile) / 768px (tablet) / 1024px (desktop)
- Mobile: single-column, sidebar collapses to bottom nav or hamburger
- Tables: horizontal scroll or card layout alternative
- Modals: full-screen on mobile
- Touch targets: minimum 44×44px

---

# 04. Master Data Dictionary & Business Rules Engine

> **This document is the authoritative source of truth. It overrides all other documents in cases of conflict.**

---

## Core Entities

### Company
The top-level tenant. Every record in the system belongs to a Company.

| Field | Type | Rules |
|---|---|---|
| id | UUID | PK |
| name | string | Required, max 200 chars |
| slug | string | Unique, auto-generated |
| plan | enum | starter / professional / enterprise |
| status | enum | active / suspended / cancelled |
| created_at | timestamp | Auto |
| updated_at | timestamp | Auto |
| deleted_at | timestamp | Soft delete only |

---

### User

| Field | Type | Rules |
|---|---|---|
| id | UUID | PK |
| company_id | UUID | FK → companies |
| email | string | Unique, lowercase, validated |
| password_hash | string | bcrypt, never plaintext |
| first_name | string | Required |
| last_name | string | Required |
| role | enum | owner / manager / staff |
| status | enum | active / invited / suspended |
| last_login_at | timestamp | Nullable |
| created_at | timestamp | Auto |
| updated_at | timestamp | Auto |
| deleted_at | timestamp | Soft delete only |

---

### Document

| Field | Type | Rules |
|---|---|---|
| id | UUID | PK |
| company_id | UUID | FK → companies |
| name | string | Required, max 200 chars |
| document_type | string | Free text, max 100 chars |
| description | string | Nullable, max 1000 chars |
| status | enum | active / archived |
| owner_type | enum | company / asset / staff |
| owner_id | UUID | FK to asset or staff record |
| tags | string[] | Array of strings |
| created_by | UUID | FK → users |
| created_at | timestamp | Auto |
| updated_at | timestamp | Auto |
| deleted_at | timestamp | Soft delete only |

---

### Document Version
Every upload creates a version. Documents are never overwritten.

| Field | Type | Rules |
|---|---|---|
| id | UUID | PK |
| document_id | UUID | FK → documents |
| company_id | UUID | FK → companies |
| version_number | integer | Auto-increment per document |
| file_name | string | Original filename |
| file_path | string | S3 key |
| file_size | integer | Bytes |
| file_type | string | MIME type |
| expiry_date | date | Nullable |
| issue_date | date | Nullable |
| uploaded_by | UUID | FK → users |
| is_current | boolean | Only one version is current at a time |
| created_at | timestamp | Auto |

---

### Asset

| Field | Type | Rules |
|---|---|---|
| id | UUID | PK |
| company_id | UUID | FK → companies |
| name | string | Required, max 200 chars |
| asset_type | enum | bus / mini_bus / van / suv / sedan / trailer / equipment / other |
| registration_number | string | Nullable, max 50 chars |
| vin | string | Nullable, max 17 chars |
| year | integer | Nullable, 4 digits |
| manufacturer | string | Nullable, max 100 chars |
| model | string | Nullable, max 100 chars |
| capacity | integer | Nullable |
| status | enum | active / inactive / sold / scrapped |
| purchase_date | date | Nullable |
| notes | text | Nullable |
| tags | string[] | Nullable |
| created_by | UUID | FK → users |
| created_at | timestamp | Auto |
| updated_at | timestamp | Auto |
| deleted_at | timestamp | Soft delete only |

---

### Staff

| Field | Type | Rules |
|---|---|---|
| id | UUID | PK |
| company_id | UUID | FK → companies |
| first_name | string | Required |
| last_name | string | Required |
| employee_id | string | Nullable, max 50 chars |
| email | string | Nullable, validated |
| phone | string | Nullable |
| role | enum | driver / mechanic / dispatcher / operations / compliance / manager / contractor / other |
| employment_type | enum | full_time / part_time / contractor / seasonal |
| hire_date | date | Nullable |
| status | enum | active / inactive / terminated |
| notes | text | Nullable |
| tags | string[] | Nullable |
| created_by | UUID | FK → users |
| created_at | timestamp | Auto |
| updated_at | timestamp | Auto |
| deleted_at | timestamp | Soft delete only |

---

### Client

| Field | Type | Rules |
|---|---|---|
| id | UUID | PK |
| company_id | UUID | FK → companies |
| name | string | Required, max 200 chars |
| industry | string | Nullable |
| contact_name | string | Nullable |
| contact_email | string | Nullable, validated |
| contact_phone | string | Nullable |
| status | enum | active / inactive |
| compliance_threshold | integer | Default: 80, range 0–100 |
| notes | text | Nullable |
| tags | string[] | Nullable |
| created_by | UUID | FK → users |
| created_at | timestamp | Auto |
| updated_at | timestamp | Auto |
| deleted_at | timestamp | Soft delete only |

---

### Requirement

| Field | Type | Rules |
|---|---|---|
| id | UUID | PK |
| company_id | UUID | FK → companies |
| client_id | UUID | FK → clients, nullable |
| name | string | Required, max 200 chars |
| description | text | Nullable |
| requirement_type | enum | company / asset / staff / client_specific |
| entity_type | enum | company / asset / staff, nullable |
| document_type | string | Nullable |
| is_mandatory | boolean | Default: true |
| requires_expiry_date | boolean | Default: true |
| grace_period_days | integer | Default: 0 |
| status | enum | active / inactive |
| created_by | UUID | FK → users |
| created_at | timestamp | Auto |
| updated_at | timestamp | Auto |
| deleted_at | timestamp | Soft delete only |

---

### Requirement Mapping
The core intelligence record.

| Field | Type | Rules |
|---|---|---|
| id | UUID | PK |
| company_id | UUID | FK → companies |
| requirement_id | UUID | FK → requirements |
| document_id | UUID | FK → documents |
| document_version_id | UUID | FK → document_versions |
| entity_type | enum | company / asset / staff |
| entity_id | UUID | FK to asset or staff, nullable for company-level |
| client_id | UUID | FK → clients |
| compliance_status | enum | compliant / expiring / expired / missing |
| mapped_by | UUID | FK → users |
| mapped_at | timestamp | Auto |
| last_evaluated_at | timestamp | Auto |
| created_at | timestamp | Auto |
| updated_at | timestamp | Auto |
| deleted_at | timestamp | Soft delete only |

---

### Alert

| Field | Type | Rules |
|---|---|---|
| id | UUID | PK |
| company_id | UUID | FK → companies |
| alert_type | enum | document_expiry / requirement_missing / mapping_gap / score_drop / critical |
| priority | enum | low / medium / high / critical |
| title | string | Auto-generated |
| message | text | Auto-generated |
| entity_type | enum | document / asset / staff / client / requirement |
| entity_id | UUID | FK to related record |
| is_read | boolean | Default: false |
| is_resolved | boolean | Default: false |
| resolved_at | timestamp | Nullable |
| resolved_by | UUID | FK → users, nullable |
| trigger_date | date | When the triggering event occurs |
| created_at | timestamp | Auto |
| updated_at | timestamp | Auto |

---

### Shared Portal

| Field | Type | Rules |
|---|---|---|
| id | UUID | PK |
| company_id | UUID | FK → companies |
| created_by | UUID | FK → users |
| token | string | Min 64 chars, cryptographically random, unique |
| portal_type | enum | client_specific / general / audit |
| client_id | UUID | FK → clients, nullable |
| name | string | Required |
| description | text | Nullable |
| status | enum | active / expired / revoked |
| expires_at | timestamp | Nullable |
| password_hash | string | Nullable |
| view_count | integer | Default: 0 |
| last_viewed_at | timestamp | Nullable |
| created_at | timestamp | Auto |
| updated_at | timestamp | Auto |
| deleted_at | timestamp | Soft delete only |

---

## 5 Core Compliance Business Rules

**Rule 1 — Compliant when:**
- Document version exists
- Document is not archived/deleted
- Expiry date is NULL OR more than 30 days in the future

**Rule 2 — Expiring when:**
- Document version exists
- Expiry date is within the next 1–30 days

**Rule 3 — Expired when:**
- Document version exists
- Expiry date is in the past

**Rule 4 — Missing when:**
- No document mapped to this requirement, OR
- Mapped document is archived or deleted

**Rule 5 — Status precedence (highest to lowest):**
```
Missing > Expired > Expiring > Compliant
```

---

## 5 Compliance Calculation Formulas

```
Formula 1 — Mapping Weight:
  compliant  → 100
  expiring   → 50
  expired    → 0
  missing    → 0

Formula 2 — Entity Score:
  entity_score = SUM(mapping_scores) / COUNT(mappings) × 100

Formula 3 — Client Score:
  client_score = SUM(entity_scores for client) / COUNT(entities) × 100

Formula 4 — Vendor Score:
  vendor_score = SUM(all mapping scores) / COUNT(all mappings) × 100

Formula 5 — Rounding:
  All scores rounded to nearest whole number
```

---

## 13 System Constants

| Constant | Value |
|---|---|
| MAX_FILE_SIZE_MB | 50 |
| ALLOWED_FILE_TYPES | PDF, DOCX, PNG, JPG, JPEG |
| DEFAULT_PAGINATION | 25 |
| SESSION_TIMEOUT_HOURS | 12 |
| ACCESS_TOKEN_EXPIRY_MINUTES | 15 |
| REFRESH_TOKEN_EXPIRY_DAYS | 7 |
| PORTAL_TOKEN_MIN_LENGTH | 64 |
| BCRYPT_COST_FACTOR | 12 |
| AUDIT_RETENTION_YEARS | 7 |
| SCORE_GREEN_THRESHOLD | 90 |
| SCORE_YELLOW_THRESHOLD | 70 |
| COMPLIANCE_EXPIRING_WINDOW_DAYS | 30 |
| DEFAULT_COMPLIANCE_THRESHOLD | 80 |

---

## 6 Prohibited Behaviors

1. Never hard-delete any record — soft deletes only
2. Never store passwords in plaintext — always bcrypt
3. Never store files in the database — always AWS S3
4. Never expose a portal without a secure 64+ char token
5. Never query without a company_id filter — multi-tenancy enforced at every query
6. Never skip audit trail writes — every mutation must be logged

---

## Deletion Rules

- Soft deletes only. Set `deleted_at` to current timestamp.
- No record may be permanently deleted.
- When a parent is soft-deleted, all children must be soft-deleted.
- Soft-deleted records excluded from all queries by default.
- Audit trail records are never deleted.

---

## Audit Rules

- Every create, update, or delete must be recorded in the audit trail.
- Audit records capture: table name, record ID, old value, new value, changed_by, timestamp.
- Audit records are immutable — never updated or deleted.
- Audit data retained for minimum 7 years.

---

## Activity Log Rules

- Human-readable summaries of user actions.
- Written in past tense: "John uploaded Insurance Certificate v2."
- Capture: actor, action, entity type, entity name, timestamp.
- Displayed on entity detail pages and global activity feed.

---

## Notification Priority Matrix

| Alert Type | Default Priority |
|---|---|
| Score drops below threshold | High |
| Document expires in 90/60 days | Low |
| Document expires in 30 days | Medium |
| Document expires in 14/7 days | High |
| Document expires in 1 day or today | Critical |
| Requirement with no mapping | Medium |
| Mapping gap detected | Medium |

---

# 05. Technical Architecture Blueprint

## System Overview

```
[ Frontend — Next.js ]
        ↓
[ Backend API — NestJS ]
        ↓
[ Business Logic Layer ]
        ↓
[ Database — PostgreSQL ]
        ↓
[ Storage — AWS S3 ]
        ↓
[ Queue Workers — BullMQ + Redis ]
```

---

## Frontend Architecture

**Framework:** Next.js (App Router) + TypeScript  
**Styling:** Tailwind CSS + Shadcn UI  
**State:** React Query (server state) + Zustand (UI state)

### Folder Structure

```
/app
  /(auth)          — login, register, forgot password
  /(dashboard)
    /dashboard
    /documents
    /assets
    /staff
    /clients
    /requirements
    /mappings
    /compliance
    /alerts
    /portals
    /settings
/components
  /ui              — base Shadcn components
  /shared          — reusable app components
  /modules         — module-specific components
/lib               — utilities, API client, constants
/hooks             — custom React hooks
/types             — TypeScript type definitions
```

---

## Backend Architecture

**Framework:** NestJS + TypeScript  
**Auth:** JWT (access token 15min) + Refresh Token (7 days)  
**ORM:** Prisma  
**Validation:** class-validator + class-transformer

### Folder Structure

```
/src
  /auth
  /users
  /documents
  /assets
  /staff
  /clients
  /requirements
  /mappings
  /compliance
  /alerts
  /portals
  /notifications
  /audit
  /queue
  /common
  /config
```

---

## Database Standards

**Database:** PostgreSQL

Every table MUST include: `id` (UUID PK) · `company_id` (UUID FK) · `created_at` · `updated_at` · `deleted_at`

**Rules:**
- No hard deletes. Ever.
- All queries must filter by `company_id`
- All queries must filter `WHERE deleted_at IS NULL` unless auditing
- Index all `company_id`, `status`, and foreign key columns

---

## Storage (AWS S3)

- All uploads to S3. Never binary files in database.
- Folder structure: `/{company_id}/{module}/{record_id}/{filename}`
- Signed URLs for access (15-minute expiry)
- Virus scanning before making files available
- Max file size: 50MB · Allowed types: PDF, DOCX, PNG, JPG, JPEG

---

## Queue Workers (BullMQ + Redis)

Background jobs:
- `compliance-recalc` — score recalculation
- `alert-engine` — alert generation and scheduling
- `notification-delivery` — email notifications
- `document-processing` — virus scan, processing
- `audit-trail` — async audit log writes

---

## Security

| Layer | Implementation |
|---|---|
| Authentication | JWT access tokens (15min) + HTTP-only refresh tokens (7 days) |
| Password hashing | bcrypt (cost factor 12) |
| Transport | HTTPS only |
| Multi-tenancy | Every query scoped to company_id |
| File access | Signed S3 URLs, never public |
| Session | 12-hour maximum |
| Portal tokens | Minimum 64 characters, cryptographically random |

---

## Environments

| Environment | Purpose |
|---|---|
| Development | Local, seed data |
| Staging | Pre-production, mirrors prod config |
| Production | Live system, full monitoring |

---

## Deployment Targets

| Service | Target |
|---|---|
| Frontend | Vercel (or AWS Amplify) |
| Backend | AWS ECS (Fargate) or Railway |
| Database | AWS RDS PostgreSQL |
| Redis | AWS ElastiCache |
| Storage | AWS S3 |
| Email | AWS SES or Resend |
| Monitoring | Datadog or Sentry |

---

## Recommended Tech Stack

| Layer | Technology |
|---|---|
| Frontend | Next.js 14+, TypeScript, Tailwind CSS, Shadcn UI |
| Backend | NestJS, TypeScript, Prisma ORM |
| Database | PostgreSQL 15+ |
| File Storage | AWS S3 |
| Queue | BullMQ + Redis |
| Auth | JWT + HTTP-only refresh token cookies |
| Email | AWS SES or Resend |

---

# 06. Screen-by-Screen Wireframe Specification

> This document is the **visual brain** of Vendor First. Every screen follows the standard page format below.

---

## Standard Page Specification Format

Each screen specification includes:

1. **Page Purpose** — one sentence describing what this page does and who uses it
2. **URL** — the route path
3. **Layout** — sidebar + content area description
4. **Header Area** — page title, subtitle, primary action buttons
5. **Filter / Search Bar** — what can be filtered/searched
6. **Main Content** — table or card layout with all visible columns
7. **Table Columns** — each column: label, data source, sortable?, width
8. **Row Actions** — what clicking a row or row-action button does
9. **Primary Action Buttons** — button labels and behaviors
10. **Empty State** — what the page shows when there are no records
11. **Loading State** — skeleton UI during data fetch
12. **Mobile Behavior** — how the layout adapts on small screens
13. **Modals Triggered** — which modals open from this page
14. **Navigation to Other Pages** — what clicking items navigates to
15. **Related API Calls** — what backend calls this page makes

---

## Dashboard

**Purpose:** Give the logged-in user a real-time compliance health overview of their entire vendor operation.

**URL:** `/dashboard`

**Key Components:**
- Vendor Compliance Score widget (circular progress, large)
- Score breakdown: Clients / Assets / Staff
- Recent Alerts panel (top 5 unresolved)
- Recent Activity feed (last 10 actions)
- Quick-action tiles (Upload Document, Add Asset, Add Staff, Add Client)
- Expiring Soon panel (next 30 days)

**Empty State:** Onboarding checklist with steps to complete setup

**Mobile Behavior:** Single-column stack, score widget full-width

---

## Documents Page

**Purpose:** Browse, upload, and manage all compliance documents.

**URL:** `/documents`

**Table Columns:**
| Column | Sortable |
|---|---|
| Document Name | Yes |
| Document Type | Yes |
| Owner (entity name + type) | No |
| Current Version | No |
| Expiry Date (color-coded) | Yes |
| Status (badge) | Yes |
| Uploaded | Yes |
| Actions (View / Upload Version / Archive) | No |

**Filters:** Document Type, Owner Type, Status, Expiry Range

**Primary Actions:** Upload Document

**Empty State:** "No documents yet. Upload your first compliance document to get started."

---

## Client Details Page

**Purpose:** View and manage everything related to a specific client.

**URL:** `/clients/{id}`

**8 Tabs:**
1. **Overview** — client info, contact details, compliance score card
2. **Requirements** — list of all requirements for this client
3. **Assets** — assets assigned to this client
4. **Staff** — staff assigned to this client
5. **Documents** — documents visible to this client
6. **Compliance** — detailed compliance breakdown with mapping statuses
7. **Shared Access** — portals created for this client
8. **Activity** — activity log for this client

---

## Asset Details Page

**URL:** `/assets/{id}`

**6 Tabs:** Overview · Documents · Staff · Clients · Compliance · Activity

---

## Staff Details Page

**URL:** `/staff/{id}`

**6 Tabs:** Overview · Documents · Assignments · Clients · Compliance · Activity

---

## Alert Center Page

**URL:** `/alerts`

**Columns:** Priority (badge) · Alert Title · Related Entity · Trigger Date · Status · Actions

**Features:** Alert count badges by priority · Filter by type/priority/status · "Mark all as read" · Per-row Resolve action

---

## Portals Page

**URL:** `/portals`

**Columns:** Portal Name · Type (badge) · Client · Status · Views · Last Viewed · Expires · Actions (Copy Link / View / Revoke)

---

## Public Portal Page

**URL:** `/portal/{secure_token}`

Accessible without login. Content based on portal configuration. Password gate if set. Shows vendor company name, compliance score, and configured sections. Every view tracked.

---

# 07. User Journeys & Workflow Maps

> This document is the **process brain** of Vendor First. It defines the end-to-end workflows users follow to accomplish key outcomes.

---

## Journey 1: New Vendor Onboarding

**Goal:** A new user signs up and sets up their compliance environment from scratch.

```
1. Signup
   → Enter email, password, company name
   → Email verification
   → Redirect to dashboard

2. Create Company Profile
   → Add company details
   → Upload company-level documents

3. Upload Core Documents
   → Upload each compliance document
   → Tag with type and expiry date
   → Set owner (company / asset / staff)

4. Create Assets
   → Add vehicles and equipment
   → Set type, registration, status

5. Create Staff
   → Add employees, drivers, contractors
   → Set role, employment type, hire date

6. Create Clients
   → Add each client the vendor serves
   → Set contact info, compliance threshold

7. Create Requirements
   → Define what each client needs
   → Set requirement type and document type required

8. Map Documents to Requirements
   → Use Mapping Wizard (5 steps)
   → Link each document to each requirement + entity + client

9. Generate Compliance Score
   → System calculates score automatically
   → First score appears on dashboard
   → Alerts generated for any gaps
```

**Outcome:** Vendor has a live compliance score and knows exactly what is missing.

---

## Journey 2: Insurance Renewal

**Goal:** Insurance certificate is expiring. Vendor renews it and maintains compliance.

```
1. Alert Generated (30 days before expiry)
   → Alert appears in Alert Center
   → Email notification sent

2. User Receives New Insurance Certificate

3. Upload New Version
   → Navigate to document → "Upload New Version"
   → Select file, enter new expiry date
   → New version marked as current

4. Mapping Updated Automatically
   → System re-evaluates all mappings using this document
   → Compliance status: Expiring → Compliant

5. Score Recalculated
   → Compliance score updates in real time

6. Alert Resolved
   → Original alert auto-resolved
   → No further alerts until next warning window
```

**Outcome:** Compliance maintained without any manual mapping work.

---

## Journey 3: New Client Onboarding

**Goal:** Vendor wins a new contract and sets up compliance for the client.

```
1. Create Client Record
   → Add name, contact, compliance threshold

2. Add Requirements
   → Define what this client requires
   → Link requirements to client

3. Assign Assets
   → Select which vehicles/equipment serve this client

4. Assign Staff
   → Select which employees/contractors serve this client

5. Create Mappings
   → Use Mapping Wizard for each requirement

6. Calculate Compliance Score
   → System evaluates all mappings
   → Client compliance score generated

7. Generate Shared Portal
   → Create portal (type: Client-Specific)
   → Set expiry, optional password
   → Send link to client contact
```

**Outcome:** Client has a live portal to view vendor compliance anytime.

---

## Journey 4: Audit Request

**Goal:** Client or regulator requests immediate proof of compliance.

```
1. Receive Audit Request
   → Client emails asking for proof

2. Create Audit Portal
   → Navigate to Portals → Create new (type: Audit)
   → Select which documents to include
   → Set expiry (e.g., 30 days)
   → Copy link

3. Share Link
   → Paste into email response
   → Portal accessible immediately

4. Track Access
   → Portal view tracking logs when link is opened
   → User sees view count and last accessed date

5. Revoke if Needed
   → User can revoke portal access at any time
```

**Outcome:** Audit fulfilled in under 5 minutes. No documents emailed. Full tracking.

---

## Journey 5: Driver License Expiry

**Goal:** Driver's license about to expire. Manager catches it early and maintains compliance.

```
1. Alert — Near Expiry (90 days out)
   → Low-priority alert, email digest

2. Alert — Escalation (14 days out)
   → High-priority alert
   → Immediate email notification

3. Manager Notified
   → Sees alert in Alert Center
   → Contacts driver to renew

4. Driver Renews License
   → Gets new license from DMV

5. Manager Uploads New License
   → Upload new version
   → Enter new expiry date

6. Mapping Updated
   → System re-evaluates all mappings using this document
   → Staff compliance status → Compliant

7. Compliance Restored
   → Staff and client scores update
   → Alert auto-resolved
```

**Outcome:** License renewed before expiry. Compliance never actually lapses.

---

*End of Vendor First Complete Documentation*

---

**Document compiled from:**
- 00 · Master Content Alignment Sheet
- 01 · Vision, Business & Strategy Document
- 02 · Pitch Deck *(file not provided)*
- 03 · Universal Component Specification Standard (UCSS), Sections A–P
- 04 · Master Data Dictionary & Business Rules Engine
- 05 · Technical Architecture Blueprint
- 06 · Screen-by-Screen Wireframe Specification
- 07 · User Journeys & Workflow Maps
