# Vendor First — Master Specification

> **Upload Once. Map Many. Stay Compliant.**
> Version 2.0 — Complete Development Reference

This document is the single source of truth for building Vendor First. Every screen, field, rule, API endpoint, database table, error code, and business logic decision is defined here. Nothing should need to be guessed during development.

---

## Table of Contents

- [00 · Master Content Alignment Sheet](#00-master-content-alignment-sheet)
- [01 · Vision, Business & Strategy](#01-vision-business--strategy)
- [02 · Pitch Deck](#02-pitch-deck)
- [03 · Product Specification](#03-product-specification)
  - [A · Design System & Component Library](#section-a-design-system--component-library)
  - [B · Authentication & Onboarding](#section-b-authentication--onboarding)
  - [C · Dashboard](#section-c-dashboard)
  - [D · Documents Module](#section-d-documents-module)
  - [E · Assets Module](#section-e-assets-module)
  - [F · Staff Module](#section-f-staff-module)
  - [G · Clients Module](#section-g-clients-module)
  - [H · Requirements Engine](#section-h-requirements-engine)
  - [I · Mapping Engine](#section-i-mapping-engine)
  - [J · Compliance Scoring Engine](#section-j-compliance-scoring-engine)
  - [K · Alerts & Notification Engine](#section-k-alerts--notification-engine)
  - [L · Shared Compliance Portal](#section-l-shared-compliance-portal)
  - [M · Settings Module](#section-m-settings-module)
  - [N · Global Search](#section-n-global-search)
  - [O · Export & Reports](#section-o-export--reports)
  - [P · API Standards](#section-p-api-standards)
  - [Q · Permissions & Security Model](#section-q-permissions--security-model)
  - [R · Activity Logging Framework](#section-r-activity-logging-framework)
  - [S · Audit Trail System](#section-s-audit-trail-system)
  - [T · Email Templates](#section-t-email-templates)
  - [U · Error Handling & Error Codes](#section-u-error-handling--error-codes)
  - [V · Background Jobs & Queue System](#section-v-background-jobs--queue-system)
  - [W · Analytics & Event Tracking](#section-w-analytics--event-tracking)
  - [X · Testing Strategy](#section-x-testing-strategy)
  - [Y · DevOps, Deployment & Environment](#section-y-devops-deployment--environment)
  - [Z · MVP Acceptance Criteria](#section-z-mvp-acceptance-criteria)
- [04 · Master Data Dictionary & Business Rules Engine](#04-master-data-dictionary--business-rules-engine)
- [05 · Technical Architecture Blueprint](#05-technical-architecture-blueprint)
- [06 · Screen-by-Screen Wireframe Specification](#06-screen-by-screen-wireframe-specification)
- [07 · User Journeys & Workflow Maps](#07-user-journeys--workflow-maps)

---

# 00. Master Content Alignment Sheet

**Version:** 1.0 · **Authority:** Overrides all verbal decisions · **Status:** Active

---

## One-Sentence Description

Vendor First is a compliance management platform that helps multi-client vendors upload documents once and instantly prove compliance to every client, requirement, asset, and staff member — all from one place.

---

## Problem / Insight / Mission / Vision

**Problem:** Multi-client vendors waste hours every week chasing, organizing, and re-sending compliance documents because each client has different requirements and there is no central system to manage it all.

**Insight:** Compliance is not just about having the right documents — it is about being able to prove it to the right people at the right time, without friction.

**Mission:** Make compliance effortless for the businesses that power other businesses.

**Vision:** A world where vendors are trusted by default because their compliance is always visible, current, and verifiable.

---

## Who We Serve / Who We Don't Serve

**We serve:**
- Multi-client vendors in transportation, staffing, facilities, construction, and logistics
- Companies with 10–500 employees
- Operations managers, compliance managers, fleet managers, and business owners
- Vendors who must prove compliance to 2 or more clients simultaneously

**We do not serve:**
- Enterprise corporations with dedicated in-house compliance teams
- Single-client vendors with simple, static document needs
- Individual freelance contractors
- Clients who want to manage vendor compliance themselves (we serve the vendor side)

---

## Core Users

| Role | Description | Primary Pain |
|---|---|---|
| Operations Manager | Day-to-day compliance tracking | Chasing renewals, tracking deadlines |
| Compliance Manager | Formal audits and regulatory filings | Proving compliance on demand |
| Fleet Manager | Vehicle and driver documentation | DOT compliance, insurance, licenses |
| Business Owner | High-level visibility and risk awareness | Not knowing if the business is at risk |

---

## 5 Product Philosophy Principles

1. **Upload Once, Use Many Times** — A document uploaded once satisfies every requirement it matches, across every client.
2. **Compliance Must Be Proactive** — Warn operators before problems occur, not after penalties arrive.
3. **Built for Operators, Not Lawyers** — Plain language, clear status indicators, minimal clicks to accomplish any task.
4. **No Guessing Allowed** — Every compliance status must have a clear, traceable reason that any user can understand.
5. **Clients Trust What They Can See** — Give clients read-only portals so they never have to email for proof again.

---

## Four Core Entities

| Entity | What It Represents |
|---|---|
| Documents | The compliance evidence — PDF, DOCX, or image files |
| Assets | Physical objects requiring compliance (vehicles, equipment, machines) |
| Staff | People requiring compliance documentation (drivers, employees, contractors) |
| Clients | Organizations that require proof of vendor compliance |

---

## Compliance Relationship Model

```
Client
  └── has Requirements
        └── fulfilled by Documents
              └── mapped to Entities (Asset or Staff)
                    └── produces Compliance Status
                          └── rolls up to Compliance Score
```

---

## Key Terminology Glossary

| Term | Authoritative Definition |
|---|---|
| Mapping | The explicit link between a specific document and a specific requirement + entity + client combination |
| Compliance Status | The evaluated state of a single mapping: Compliant / Expiring / Expired / Missing |
| Compliance Score | The aggregated health percentage (0–100%) of all mappings for a given scope |
| Shared Portal | A tokenized, read-only web page that shows a vendor's compliance to an external viewer without login |
| Alert | A system-generated warning triggered by an upcoming or past compliance event |
| Requirement | A rule defining what document is needed, for what entity type, under what conditions |
| Version | A new file upload for an existing document record (e.g., renewed insurance) |
| Entity | An Asset or Staff member that has compliance requirements |
| Soft Delete | Setting deleted_at on a record instead of removing it from the database |
| Expiring Window | The period during which a document is considered "Expiring" (1–30 days before expiry) |

---

## Success Metrics

| Metric | Target |
|---|---|
| Time to first compliance score after signup | < 10 minutes |
| Document upload success rate | > 99% |
| Alert false positive rate | < 1% |
| Portal load time (public) | < 2 seconds |
| Dashboard load time | < 2 seconds |
| Compliance recalculation time | < 30 seconds |
| MRR at Month 12 | $50,000 |
| Customers at Month 12 | 150 |
| Monthly churn | < 3% |
| NPS | > 40 |

---

## Final Decision Rules

1. When in doubt about a feature: *Does this make it easier for a vendor to prove compliance to a client?* If no — don't build it.
2. When in doubt about data: refer to Section 04 (Master Data Dictionary). It overrides all other documents.
3. When in doubt about UI: refer to Section 03-A (Design System). Consistency over creativity.
4. When in doubt about business logic: the 5 compliance rules in Section 04 are absolute. No exceptions.

---

# 01. Vision, Business & Strategy

## Executive Summary

Vendor First is a compliance operating system built for multi-client vendors. The businesses we serve — transportation companies, staffing agencies, facility managers — must prove they are compliant to multiple different clients simultaneously. Today they do this with spreadsheets, shared drives, and email chains. The result is missed renewals, failed audits, and lost contracts.

Vendor First replaces that chaos with a single platform: upload documents once, map them to every client and requirement automatically, and let the system track expiry dates, calculate compliance scores, and generate share links for clients on demand.

**Tagline:** Upload Once. Map Many. Stay Compliant.

---

## Problem in Depth

A typical transportation vendor with 5 clients faces this reality:

- Each client requires proof of general liability insurance, vehicle registration, driver licenses, and DOT certifications
- Some clients require different coverage minimums
- Documents expire at different times throughout the year
- Every time a document is renewed, the vendor must manually re-send it to all 5 clients
- If a client conducts an audit, the vendor must locate 40–60 documents across email, shared drives, and filing cabinets
- One missed renewal can trigger a contract suspension

Multiply this across 10–50 clients and the compliance burden becomes a full-time job — one that most vendors handle poorly.

---

## The Insight

The market has compliance tools built for the **client side** (enterprise risk management, vendor qualification portals) and tools built for **document management** (DocuSign, SharePoint). 

No tool is built from the **vendor's perspective** — the company that must prove compliance, not the company that demands it.

Vendor First is the first platform designed exclusively for the vendor. One upload. Many proofs. One score.

---

## Competitive Landscape

| Competitor Type | Examples | Why They Fail Vendors |
|---|---|---|
| Spreadsheets | Excel, Google Sheets | Manual, no automation, no alerts, no scoring |
| Generic Doc Management | SharePoint, Dropbox | Not compliance-specific, no expiry tracking |
| E-Signature Tools | DocuSign, Adobe Sign | Signature-focused, not ongoing compliance |
| Enterprise GRC | ServiceNow, Archer | $50k+/year, built for clients not vendors |
| Fleet Software | Samsara, Geotab | Asset-focused, no multi-client compliance |
| Vendor Qualification Portals | Avetta, ISNetworld | Client-owned, vendors are forced participants |

**Vendor First's moat:** purpose-built for vendor-side multi-client compliance, priced for SMB, designed for non-technical operators, with a self-serve onboarding experience.

---

## Business Model

| Plan | Monthly Price | Annual Price | Limits |
|---|---|---|---|
| Starter | $99/mo | $950/yr | 1 user, 3 clients, 50 documents |
| Professional | $299/mo | $2,870/yr | 5 users, unlimited clients, unlimited documents |
| Enterprise | Custom | Custom | Unlimited everything, SSO, API access, dedicated support |

Add-ons (future):
- Additional users: $29/user/month (Professional)
- API access: $99/month
- White-label portal: $199/month

---

## Go-To-Market Strategy

**Phase 1 — Transportation Vertical (Months 1–12)**
- ICPs: bus operators, trucking companies, logistics providers, limo services
- Channels: LinkedIn outbound, industry Facebook groups, trucking associations
- Key proof points: DOT compliance, driver license tracking, vehicle insurance, FMCSA requirements
- Target: 150 customers, $50k MRR

**Phase 2 — Adjacent Verticals (Months 12–24)**
- Staffing agencies: employee certifications, background checks, I-9 compliance
- Facility management: contractor insurance, safety certifications
- Healthcare staffing: licensing, background checks, CPR certifications

**Phase 3 — Platform (Months 24+)**
- Client-side API for pulling vendor compliance data
- White-label portal for enterprise clients
- Compliance template marketplace
- Integration ecosystem (ADP, Procore, Workday)

---

## What We Will Not Build in Phase 1

- Mobile native app (responsive web only)
- Client-side compliance input tool
- E-signature workflows
- Payroll or HR integrations
- AI document extraction or OCR
- Two-way client data sync
- Public API
- White-label product

---

## Long-Term Vision

Vendor First becomes the compliance identity layer of the B2B economy. In five years, a vendor does not email documents — they share a Vendor First profile. Clients subscribe to vendor compliance feeds and are notified in real time when anything changes. Compliance becomes a continuous, verifiable signal instead of a periodic audit event.

---

## Elevator Pitch

Vendor First is compliance software for multi-client vendors. Instead of hunting for documents every time a client asks, vendors upload once and share with everyone. Our mapping engine links documents to clients, assets, and staff automatically — so when insurance renews, every client sees it immediately. We track expiry dates, calculate compliance scores, and give clients a live portal to verify you anytime. It is the compliance layer for the vendor side of every B2B relationship.

---

# 02. Pitch Deck

> A dedicated pitch deck was not included in the project files. This section is reserved. The elevator pitch above (Section 01) and the Official Company Statement (Section 00) are the approved messaging to use until a formal deck is completed.

---

# 03. Product Specification

---

## Section A: Design System & Component Library

### A.1 Design Philosophy

Vendor First must feel like the tools that sophisticated operators trust: Stripe for clarity, Linear for speed, Mercury for professionalism, Ramp for data-first design, Notion for flexibility. The UI must project competence and trustworthiness — this is a compliance tool, not a consumer app.

**Four non-negotiable UX principles:**
1. Compliance status is always visible and always color-coded
2. Any common action must be reachable in 2 clicks or fewer
3. Empty states teach — they never just say "nothing here"
4. One confirmation dialog maximum for any destructive action

---

### A.2 Color System

All colors must be defined as CSS variables and referenced by token name throughout the codebase. Never hard-code hex values in components.

| Token Name | Hex Value | Usage |
|---|---|---|
| `--color-primary` | `#2563EB` | Primary buttons, active nav items, links, focus rings |
| `--color-primary-hover` | `#1D4ED8` | Hover state for primary elements |
| `--color-primary-light` | `#EFF6FF` | Primary button backgrounds in ghost/outline variant |
| `--color-success` | `#10B981` | Compliant status, success toasts, green badges |
| `--color-success-light` | `#ECFDF5` | Success badge backgrounds |
| `--color-warning` | `#F59E0B` | Expiring status, warning toasts, yellow badges |
| `--color-warning-light` | `#FFFBEB` | Warning badge backgrounds |
| `--color-danger` | `#EF4444` | Expired status, error toasts, red badges, destructive buttons |
| `--color-danger-light` | `#FEF2F2` | Error badge backgrounds |
| `--color-bg` | `#F8FAFC` | Page background |
| `--color-surface` | `#FFFFFF` | Cards, modals, dropdowns, sidebar |
| `--color-border` | `#E2E8F0` | Card borders, table dividers, input borders |
| `--color-border-focus` | `#2563EB` | Input focus border |
| `--color-text-primary` | `#0F172A` | Headings, body text, table content |
| `--color-text-secondary` | `#64748B` | Labels, subtitles, captions, placeholder text |
| `--color-text-disabled` | `#94A3B8` | Disabled input text, muted content |
| `--color-overlay` | `rgba(0,0,0,0.5)` | Modal backdrop |

**Compliance status colors** (used throughout the app consistently):

| Status | Background | Text | Border |
|---|---|---|---|
| Compliant | `#ECFDF5` | `#065F46` | `#10B981` |
| Expiring | `#FFFBEB` | `#92400E` | `#F59E0B` |
| Expired | `#FEF2F2` | `#991B1B` | `#EF4444` |
| Missing | `#F8FAFC` | `#475569` | `#CBD5E1` |

---

### A.3 Typography

**Font:** Inter, loaded from Google Fonts. Fallback: `-apple-system, BlinkMacSystemFont, 'Segoe UI', sans-serif`

| Token | Size | Line Height | Weight | Usage |
|---|---|---|---|---|
| `--text-h1` | 30px | 36px | 700 | Page titles |
| `--text-h2` | 24px | 32px | 600 | Section titles, modal titles |
| `--text-h3` | 20px | 28px | 600 | Card titles, panel headers |
| `--text-h4` | 16px | 24px | 600 | Subsection titles |
| `--text-h5` | 14px | 20px | 600 | Labels, small headers |
| `--text-body` | 14px | 20px | 400 | Default body text, table cells |
| `--text-small` | 12px | 16px | 400 | Captions, metadata, timestamps |
| `--text-tiny` | 11px | 16px | 500 | Badges, tags, chips |

---

### A.4 Spacing System

Base unit: 4px. All spacing must use multiples of 4.

| Token | Value | Usage |
|---|---|---|
| `--space-1` | 4px | Tight gaps (icon to label) |
| `--space-2` | 8px | Default small gap |
| `--space-3` | 12px | Form element internal padding |
| `--space-4` | 16px | Card internal padding (small) |
| `--space-5` | 20px | Standard gap |
| `--space-6` | 24px | Card padding, section gaps |
| `--space-8` | 32px | Large section gaps |
| `--space-10` | 40px | Page section gaps |
| `--space-12` | 48px | Large whitespace areas |
| `--space-16` | 64px | Page-level padding |

---

### A.5 Layout System

```
Viewport
├── Top Navigation Bar (fixed, 72px height, z-index: 50)
│   ├── Left: Logo (40px height) + App name
│   ├── Center: Global search bar
│   └── Right: Bell icon (+ badge) | User avatar + dropdown
│
└── Body (below nav, height: calc(100vh - 72px))
    ├── Sidebar (fixed, 280px width, full height, z-index: 40)
    │   ├── Nav section label: "MAIN"
    │   ├── Nav items (icon + label)
    │   ├── Divider
    │   └── Nav items (icon + label) — Settings, Help
    │
    └── Main Content Area (margin-left: 280px, padding: 32px)
        ├── Page Header (title + subtitle + action buttons)
        ├── Filter/Search Bar (sticky on scroll)
        └── Content (table, cards, or form)
```

**Sidebar active state:** left border 3px primary blue, background primary-light, text primary blue  
**Sidebar hover state:** background #F1F5F9, text primary

---

### A.6 Button System

| Variant | Background | Text | Border | Hover | Use Case |
|---|---|---|---|---|---|
| Primary | `--color-primary` | white | none | `--color-primary-hover` | Main CTA: Save, Create, Confirm |
| Secondary | white | `--color-text-primary` | `--color-border` | `#F8FAFC` | Edit, Export, secondary action |
| Danger | `--color-danger` | white | none | `#DC2626` | Archive, Delete, Revoke |
| Ghost | transparent | `--color-text-secondary` | none | `#F8FAFC` | Cancel, Dismiss, tertiary |
| Link | transparent | `--color-primary` | none | underline | Text-only navigation action |

**Button sizes:**

| Size | Height | Padding H | Font Size | Use Case |
|---|---|---|---|---|
| sm | 32px | 12px | 12px | Table row actions, secondary compact actions |
| md | 40px | 16px | 14px | Default — most buttons |
| lg | 48px | 24px | 16px | Primary page-level CTA |

**Button states:** default · hover · active (pressed) · disabled (opacity 0.5, cursor not-allowed) · loading (spinner replaces label)

**Loading state rule:** on any async action, button immediately shows spinner + disables. Never allow double-submit.

---

### A.7 Form Inputs

All inputs share these base styles:
- Height: 40px (textarea: auto)
- Border: 1px solid `--color-border`
- Border-radius: 6px
- Padding: 0 12px
- Font: 14px Inter regular
- Background: white
- Focus: border color `--color-border-focus`, box-shadow `0 0 0 3px rgba(37,99,235,0.1)`
- Error state: border color `--color-danger`, error message below in 12px danger color
- Disabled: background `#F8FAFC`, text `--color-text-disabled`

**Input types and their specific behaviors:**

| Input Type | Special Behavior |
|---|---|
| Text | Standard |
| Email | Lowercase on blur, validate format |
| Password | Toggle visibility icon on right, never autofill on admin-created forms |
| Number | Remove spinner arrows, validate min/max inline |
| Date | Native date picker with custom styling, display format: MMM D, YYYY |
| Textarea | Min height 80px, auto-grow, max height 300px then scroll |
| Select | Custom dropdown with search for > 6 options |
| Multi-select | Tag-style selected items, searchable dropdown |
| Tag Input | Press Enter or comma to add, click × to remove |
| File Upload | Drag-drop zone + click to browse, show file name + size after selection |

**Validation rules:**
- Validate on blur (not on every keystroke)
- Show error messages below the field, never in a toast
- On form submit, focus the first invalid field
- Required fields show a red asterisk (*) in the label

---

### A.8 Badge / Status Indicator System

All compliance statuses and counts throughout the app use these badge styles. Never use raw text for status — always use a badge.

```
<Badge variant="compliant">Compliant</Badge>
<Badge variant="expiring">Expiring</Badge>
<Badge variant="expired">Expired</Badge>
<Badge variant="missing">Missing</Badge>
<Badge variant="active">Active</Badge>
<Badge variant="inactive">Inactive</Badge>
<Badge variant="archived">Archived</Badge>
```

Badge anatomy: 6px vertical padding, 10px horizontal padding, border-radius 999px (pill), font-size 11px, font-weight 500, uppercase letter-spacing 0.5px

---

### A.9 Table System

Every data table in the app follows this spec:

**Structure:**
- Sticky header (position: sticky, top: 0, z-index: 10, background: white, border-bottom)
- Row height: 56px (comfortable touch target)
- Alternating row background: white / #FAFAFA (every other row)
- Row hover: background `#F8FAFC`
- Row click area: entire row navigates to detail page (if applicable)
- Checkbox column: 40px wide, leftmost, for bulk selection

**Columns:**
- Column header: 12px, 600 weight, uppercase, color `--color-text-secondary`, letter-spacing 0.5px
- Sortable columns: chevron icon next to label, click to sort ASC, click again for DESC, third click clears sort
- Only one column sortable at a time

**Empty state (no records at all):**
- Centered in table body, 200px height minimum
- Icon (48px, muted color) + title + description + CTA button

**Empty state (no records matching filter):**
- "No results match your filters" + "Clear filters" link
- No icon needed

**Loading state:**
- Skeleton rows matching exact column layout
- Animate with a left-to-right shimmer
- Show same number of skeleton rows as previous page (default: 10)

**Pagination:**
- Bottom right of table
- Format: "Showing 1–25 of 143 results"
- Prev / page numbers / Next buttons
- Page size selector: 25 / 50 / 100
- Default page size: 25

**Bulk actions:**
- When 1+ rows selected: action bar appears above table
- Action bar shows: "{N} selected" + available bulk actions + "Clear selection"
- Bulk actions available depend on module (e.g., Archive, Export)

---

### A.10 Modal System

**Sizes:**

| Size | Width | Use Case |
|---|---|---|
| sm | 400px | Confirmation dialogs, simple alerts |
| md | 560px | Standard forms (Add Asset, Add Staff) |
| lg | 720px | Complex forms (Add Client, Mapping Wizard) |
| xl | 900px | Full-detail views, document preview |
| fullscreen | 100vw × 100vh | Multi-step wizards |

**Structure:**
- Header: title (H3) + close button (top-right X icon)
- Body: scrollable, max-height calc(100vh - 200px)
- Footer: right-aligned buttons (Cancel on left of primary)
- Backdrop: semi-transparent overlay, click to close (except destructive confirmations)
- Keyboard: Escape key closes modal

**Stacking:** modals can stack (e.g., a confirm dialog over a form modal). Max stack depth: 2.

---

### A.11 Toast Notification System

Toasts appear in the bottom-right corner of the viewport.

| Variant | Icon | Color | Auto-dismiss |
|---|---|---|---|
| success | CheckCircle | Green | 4 seconds |
| error | XCircle | Red | 8 seconds (longer to read) |
| warning | AlertTriangle | Amber | 6 seconds |
| info | Info | Blue | 4 seconds |

**Rules:**
- Max 3 toasts visible at once (stack upward, oldest at bottom)
- All toasts dismissible by clicking × or clicking the toast
- Error toasts persist until dismissed if they require action
- Never use toasts for field-level validation errors — those go inline

---

### A.12 Empty State System

Every list page and every tab on detail pages must have a designed empty state.

**Standard empty state anatomy:**
1. Icon — 48px Lucide icon, color `--color-text-disabled`
2. Title — "No [entity] yet" — H4, color `--color-text-primary`
3. Description — one to two sentences explaining what this section is for and what to do
4. CTA Button — primary button to create the first item (only when user has permission)

**Empty states for each module:**

| Module | Icon | Title | Description |
|---|---|---|---|
| Documents | `FileText` | No documents yet | Upload your first compliance document to start tracking expiry dates and mapping to clients. |
| Assets | `Truck` | No assets added | Add your vehicles, equipment, or machinery to track their compliance documents and assignments. |
| Staff | `Users` | No staff members | Add your employees, drivers, or contractors to manage their credentials and compliance status. |
| Clients | `Building2` | No clients yet | Add the clients you serve to define their requirements and track compliance scores. |
| Requirements | `ClipboardList` | No requirements defined | Create requirements to specify what documents each client needs from your assets and staff. |
| Mappings | `GitBranch` | No mappings created | Use the Mapping Wizard to link your documents to requirements and start generating compliance scores. |
| Alerts | `Bell` | No alerts | You're all caught up. Alerts will appear here when documents are approaching expiry or compliance gaps are detected. |
| Portals | `Share2` | No portals created | Create a shared portal to give a client or auditor a live view of your compliance status. |

---

### A.13 Loading Skeleton System

Use skeleton screens — never spinners — for initial page loads and data fetches.

**Rules:**
- Skeleton shape must match the real content's exact layout
- Animate with CSS shimmer effect: `background: linear-gradient(90deg, #F0F0F0 25%, #E0E0E0 50%, #F0F0F0 75%)` + `animation: shimmer 1.5s infinite`
- Show skeletons for maximum 3 seconds — after that, show error state
- Inline mutations (row actions, toggles) use a local spinner on the element, not a full skeleton

---

### A.14 Sidebar Navigation

```
[ Logo ]  Vendor First

─ MAIN ────────────────
  [LayoutDashboard]  Dashboard
  [FileText]         Documents
  [Truck]            Assets
  [Users]            Staff
  [Building2]        Clients
  [ClipboardList]    Requirements
  [GitBranch]        Mappings
  [ShieldCheck]      Compliance
  [Bell]             Alerts        [3]  ← unread badge
  [Share2]           Portals

─ ──────────────────────
  [Settings]         Settings
  [HelpCircle]       Help & Docs
```

The unread alert count badge: small circle, red background, white text, 18px diameter, positioned top-right of the Bell icon.

---

## Section B: Authentication & Onboarding

### B.1 Overview

Authentication uses JWT access tokens (15-minute expiry) stored in memory (not localStorage) and HTTP-only refresh tokens (7-day expiry) stored in cookies. The frontend never has access to the refresh token value.

---

### B.2 Signup Flow

**URL:** `/signup`

**Page layout:** Full-page centered card (480px wide), logo at top, no sidebar

**Fields:**

| Field | Type | Required | Validation |
|---|---|---|---|
| First Name | text | Yes | 2–100 chars, letters and spaces only |
| Last Name | text | Yes | 2–100 chars, letters and spaces only |
| Email | email | Yes | Valid email format, lowercase on blur |
| Password | password | Yes | Min 12 chars, must include: 1 uppercase, 1 lowercase, 1 number, 1 special char |
| Confirm Password | password | Yes | Must match Password field |
| Company Name | text | Yes | 2–200 chars |
| Agree to Terms | checkbox | Yes | Must be checked |

**Password strength indicator:** 4-segment bar below password field
- 1 segment (red): < 12 chars
- 2 segments (orange): 12+ chars but missing complexity
- 3 segments (yellow): meets minimum requirements
- 4 segments (green): strong (16+ chars, all complexity met)

**Submit behavior:**
1. Validate all fields client-side
2. POST /auth/signup
3. On success: show "Check your email" page — do not auto-login yet
4. On error: show inline error (email already exists, etc.)

**API Request:**
```
POST /auth/signup
Content-Type: application/json

{
  "firstName": "Jane",
  "lastName": "Smith",
  "email": "jane@acmefleet.com",
  "password": "SecurePass123!",
  "companyName": "Acme Fleet Services"
}
```

**API Response (201):**
```json
{
  "success": true,
  "data": {
    "message": "Verification email sent. Please check your inbox.",
    "email": "jane@acmefleet.com"
  }
}
```

**API Errors:**

| Code | HTTP | Scenario |
|---|---|---|
| EMAIL_ALREADY_EXISTS | 409 | Email is already registered |
| INVALID_PASSWORD_STRENGTH | 422 | Password does not meet requirements |
| COMPANY_NAME_TAKEN | 409 | Company name already registered (exact match) |

**Side effects on success:**
- Create Company record
- Create User record (role: owner, status: invited)
- Send verification email (see Section T)
- Write activity log: "Account created for {company name}"

---

### B.3 Email Verification Flow

**Verification email** contains a link: `https://app.vendorfirst.com/verify-email?token={token}`

**Token spec:** 32-byte random hex string, expires in 24 hours, single-use

**URL:** `/verify-email?token={token}`

**Behavior on page load:**
1. Extract token from query param
2. POST /auth/verify-email with token
3. If valid: mark user as active, auto-login (issue tokens), redirect to `/onboarding`
4. If expired: show "Link expired" message + resend button
5. If already used: show "Already verified" + login link

**Resend verification:**
- `POST /auth/resend-verification` with `{ email }` 
- Rate limit: 1 resend per 60 seconds per email
- New token invalidates old token

---

### B.4 Login Flow

**URL:** `/login`

**Fields:**

| Field | Type | Validation |
|---|---|---|
| Email | email | Required, valid format |
| Password | password | Required |
| Remember me | checkbox | Optional — extends session to 30 days |

**Submit behavior:**
1. POST /auth/login
2. On success: store access token in memory, redirect to `/dashboard`
3. On error: show generic "Invalid email or password" (never specify which is wrong)

**Rate limiting:** 5 failed attempts within 15 minutes triggers a 15-minute lockout. Show remaining lockout time in the error message.

**API Request:**
```
POST /auth/login
Content-Type: application/json

{
  "email": "jane@acmefleet.com",
  "password": "SecurePass123!",
  "rememberMe": false
}
```

**API Response (200):**
```json
{
  "success": true,
  "data": {
    "accessToken": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
    "user": {
      "id": "uuid",
      "email": "jane@acmefleet.com",
      "firstName": "Jane",
      "lastName": "Smith",
      "role": "owner",
      "companyId": "uuid",
      "companyName": "Acme Fleet Services"
    }
  }
}
```

Refresh token is set as HTTP-only cookie (`vendorfirst_refresh`). It is never returned in the response body.

**API Errors:**

| Code | HTTP | Scenario |
|---|---|---|
| INVALID_CREDENTIALS | 401 | Wrong email or password |
| ACCOUNT_NOT_VERIFIED | 403 | Email not yet verified |
| ACCOUNT_SUSPENDED | 403 | Account suspended by admin |
| RATE_LIMIT_EXCEEDED | 429 | Too many failed attempts |

---

### B.5 Token Refresh Flow

The frontend intercepts any 401 response and attempts a silent token refresh before retrying the original request.

**Request:**
```
POST /auth/refresh
(no body — uses HTTP-only cookie automatically)
```

**Response (200):**
```json
{
  "success": true,
  "data": {
    "accessToken": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9..."
  }
}
```

If refresh fails (token expired or revoked): clear all tokens, redirect to `/login` with query param `?reason=session_expired` which shows a banner: "Your session expired. Please log in again."

---

### B.6 Forgot Password Flow

**URL:** `/forgot-password`

**Step 1 — Request reset:**
- Field: Email address
- POST /auth/forgot-password
- Always show "If that email exists, we sent a reset link" (prevents email enumeration)
- Rate limit: 3 requests per email per hour

**Step 2 — Reset link email:**
- Link: `https://app.vendorfirst.com/reset-password?token={token}`
- Token: 32-byte random hex, expires in 1 hour, single-use

**Step 3 — New password form:**
- URL: `/reset-password?token={token}`
- Fields: New Password + Confirm Password (same rules as signup)
- On success: invalidate all existing refresh tokens for this user, redirect to login with success banner
- On expired token: show "This link has expired" + link to request a new one

---

### B.7 Logout

**Behavior:**
1. POST /auth/logout (invalidates refresh token on server)
2. Clear access token from memory
3. Redirect to `/login`

**Auto-logout:** after 12 hours of inactivity (last API call timestamp tracked), show a modal: "You've been logged out due to inactivity" → redirect to login.

---

### B.8 First-Time Onboarding Wizard

**URL:** `/onboarding`

Shown immediately after email verification for new accounts. A 5-step wizard that guides the user to set up their environment before reaching the dashboard. Progress is saved — if the user closes and returns, they resume where they left off.

**Wizard step structure:**
- Progress indicator: step dots at top (1–5 filled/empty)
- Back / Next / Skip buttons
- "Skip for now" available on steps 2–5 (they can complete later)

**Step 1 — Company Profile (required)**
- Company Name (pre-filled from signup)
- Industry (select: Transportation / Staffing / Facility Management / Construction / Logistics / Other)
- Company Size (select: 1–10 / 11–50 / 51–200 / 201–500 / 500+)
- Phone number (optional)

**Step 2 — Upload Your First Document (recommended)**
- Mini upload interface
- Instructions: "Start with your most important document — like your General Liability Insurance"
- Can upload 1 document in this step
- Skip → go to step 3

**Step 3 — Add Your First Asset or Staff Member (recommended)**
- Two options side-by-side: "Add Asset" / "Add Staff Member"
- Brief form for one record
- Skip → go to step 4

**Step 4 — Add Your First Client (recommended)**
- Client name + contact email
- Skip → go to step 5

**Step 5 — You're set up!**
- Celebration state: checkmark animation
- Summary of what was created
- "Go to Dashboard" button
- No skip — this is the final step

**Onboarding completion tracking:**
- `company.onboarding_completed_at` set when wizard is finished or skipped entirely
- If wizard not completed, dashboard shows an onboarding banner with remaining steps

---

## Section C: Dashboard

### C.1 Overview

**URL:** `/dashboard`

The dashboard is the first page users see after login. It provides a real-time compliance health overview and quick access to urgent items.

**Layout:** Standard sidebar + content area. No sub-navigation tabs.

**Data refresh:** Real-time via polling every 60 seconds. No websockets in Phase 1.

---

### C.2 Dashboard Widgets

**Widget 1 — Vendor Compliance Score (top-left, large)**
- Circular doughnut chart, 160px diameter
- Center: large score number (e.g., "87%") in H1 size
- Doughnut color: green/yellow/red based on score threshold
- Below doughnut: "Overall Compliance" label
- Right of doughnut: three mini-scores in a column:
  - Clients: {score}% ({count} clients)
  - Assets: {score}% ({count} assets)
  - Staff: {score}% ({count} staff)
- Click anywhere on widget → navigate to `/compliance`

**Widget 2 — Expiring Soon (top-right)**
- Card showing documents expiring in the next 30 days
- Table inside card: Document Name | Entity | Days Left | Expiry Date
- Max 5 rows, "View all {N}" link at bottom → `/alerts?type=document_expiry`
- If nothing expiring: green "All documents current" state with CheckCircle icon

**Widget 3 — Recent Alerts (middle-left)**
- Title: "Alerts" + unread count badge
- List of top 5 unresolved alerts, sorted by priority (critical first)
- Each row: priority dot | alert title | entity name | time ago
- "View all alerts" link → `/alerts`
- If no alerts: "No active alerts" green state

**Widget 4 — Quick Actions (middle-right)**
- Grid of 4 large icon buttons:
  - [Upload] Upload Document
  - [Plus] Add Asset
  - [UserPlus] Add Staff Member
  - [Building2] Add Client
- Each button opens the corresponding creation modal directly from the dashboard

**Widget 5 — Recent Activity (bottom, full width)**
- Title: "Recent Activity"
- Last 10 activity log entries
- Each row: avatar initials | human-readable description | timestamp
- Timestamp: relative ("2 hours ago") for < 7 days, absolute date for older
- "View full activity log" link → `/settings/activity`

**Widget 6 — Onboarding Checklist (shown only if onboarding not completed)**
- Dismissible card at top of dashboard
- Checklist of 5 steps with progress
- "Resume Setup" CTA button

---

### C.3 Dashboard API Calls

All called in parallel on page load:

```
GET /dashboard/summary
```

**Response:**
```json
{
  "success": true,
  "data": {
    "vendorScore": 87,
    "vendorScoreStatus": "yellow",
    "clientScore": 91,
    "clientCount": 5,
    "assetScore": 84,
    "assetCount": 12,
    "staffScore": 82,
    "staffCount": 18,
    "expiringDocuments": [...],
    "recentAlerts": [...],
    "recentActivity": [...],
    "onboardingCompleted": true
  }
}
```

---

## Section D: Documents Module

### D.1 Overview

Documents are the core evidence objects in Vendor First. Every compliance proof is a document. Documents are versioned — uploading a new version never overwrites the previous one.

---

### D.2 Documents List Page

**URL:** `/documents`

**Page header:**
- Title: "Documents"
- Subtitle: "{N} total documents"
- Primary button: "Upload Document"

**Filter bar:**
- Search: by document name (debounced 300ms)
- Filter: Document Type (text input, filters by partial match)
- Filter: Owner Type (All / Company / Asset / Staff)
- Filter: Status (All / Active / Archived / Expiring / Expired)
- Filter: Expiry Range (date range picker — from/to)
- "Clear filters" link (visible only when any filter is active)

**Table columns:**

| Column | Source | Sortable | Width |
|---|---|---|---|
| Document Name | documents.name | Yes | 25% |
| Type | documents.document_type | Yes | 15% |
| Owner | owner_type + entity name | No | 15% |
| Version | current version number | No | 8% |
| Expiry Date | document_versions.expiry_date | Yes | 12% |
| Status | computed from expiry + archived | Yes | 12% |
| Uploaded | document_versions.created_at (current) | Yes | 8% |
| Actions | — | No | 5% |

**Status computation for display:**
- If `documents.status = 'archived'` → badge: Archived (gray)
- Else if expiry_date < today → badge: Expired (red)
- Else if expiry_date within 30 days → badge: Expiring (amber)
- Else → badge: Active (green)

**Row click:** navigate to Document Details page

**Row actions (⋯ menu):**
- View Details
- Upload New Version
- Download Current Version
- Archive (if active) / Restore (if archived)

**Bulk actions (when rows selected):**
- Export selected (CSV)
- Archive selected

---

### D.3 Upload Document Modal

**Trigger:** "Upload Document" button

**Modal size:** lg (720px)

**Section 1 — Document Info:**

| Field | Type | Required | Validation |
|---|---|---|---|
| Document Name | text | Yes | 2–200 chars |
| Document Type | text with suggestions | Yes | Max 100 chars. System suggests existing types as user types (autocomplete from company's existing document_types) |
| Description | textarea | No | Max 1000 chars |
| Tags | tag input | No | Max 10 tags, each max 50 chars |

**Document Type suggestions (pre-populated):**
General Liability Insurance · Commercial Auto Insurance · Workers Compensation · Vehicle Registration · Driver License · DOT Medical Certificate · FMCSA Authority · Business License · W-9 · Certificate of Insurance · Background Check · Drug Test Results · Safety Certification

**Section 2 — Ownership:**

| Field | Type | Required | Validation |
|---|---|---|---|
| Belongs To | radio group | Yes | Company / Asset / Staff |
| Select Asset / Select Staff | searchable select | Conditional | Required if Asset or Staff selected |

The "Belongs To" field determines who owns this document. Once set, it cannot be changed.

**Section 3 — File Upload:**

| Field | Type | Required | Validation |
|---|---|---|---|
| File | file drop zone | Yes | PDF, DOCX, PNG, JPG, JPEG only. Max 50MB |
| Issue Date | date | No | Cannot be future date |
| Expiry Date | date | No | Must be after Issue Date if both provided |

**File upload UX:**
- Drag-and-drop zone: dashed border, icon, "Drop file here or click to browse"
- After file selected: show file name, size, and type icon
- File validations run immediately client-side (type and size)
- Progress bar during upload (streaming to S3)

**Upload flow:**
1. Client requests upload URL: `POST /documents/upload-url`
2. Backend generates pre-signed S3 PUT URL (15-minute expiry) and a pending document_version record
3. Client uploads file directly to S3 using the pre-signed URL (bypasses backend for large files)
4. Client confirms upload: `POST /documents/upload-confirm` with the version ID
5. Backend triggers document-processing queue job (virus scan, metadata extraction)
6. On success: close modal, toast "Document uploaded successfully", refresh list

**API — Create Document with Version:**
```
POST /documents
Authorization: Bearer {token}

{
  "name": "General Liability Insurance 2025",
  "documentType": "General Liability Insurance",
  "description": "Annual GL policy from Hartford Insurance",
  "ownerType": "company",
  "ownerId": null,
  "tags": ["insurance", "annual"],
  "issueDate": "2025-01-01",
  "expiryDate": "2026-01-01",
  "fileKey": "s3-upload-key",
  "fileName": "gl-insurance-2025.pdf",
  "fileSize": 245312,
  "fileType": "application/pdf"
}
```

**Response (201):**
```json
{
  "success": true,
  "data": {
    "id": "uuid",
    "name": "General Liability Insurance 2025",
    "documentType": "General Liability Insurance",
    "ownerType": "company",
    "status": "active",
    "currentVersion": {
      "id": "uuid",
      "versionNumber": 1,
      "expiryDate": "2026-01-01",
      "isCurrent": true
    }
  }
}
```

---

### D.4 Document Details Page

**URL:** `/documents/{id}`

**Page header:**
- Document name (H1) + document type badge
- Status badge (Active / Expiring / Expired / Archived)
- Actions: "Upload New Version" | "Download" | "Archive" (or "Restore")

**Main content — two-column layout:**

**Left column (60%):**

*Current Version panel:*
- Version number (e.g., "Version 3")
- File name + size + type
- Issue Date
- Expiry Date (with color-coded remaining days)
- Uploaded by + date
- Download button

*Version History panel:*
- Table: Version # | File Name | Expiry Date | Uploaded By | Date | Actions (Download)
- All versions listed, current version highlighted

**Right column (40%):**

*Owner panel:*
- Owner type badge (Company / Asset / Staff)
- Owner name with link to their detail page

*Mapped Requirements panel:*
- List of all requirements this document is currently mapped to
- Each row: Requirement Name | Client | Status badge
- If not mapped: "Not mapped to any requirements" + link to Mapping Wizard

*Tags panel:*
- Editable inline tags

---

### D.5 Upload New Version Modal

**Trigger:** "Upload New Version" button on Document Details page

**Fields:**
- File upload (same rules as initial upload)
- Issue Date (optional)
- New Expiry Date (optional — pre-filled with current expiry + 1 year as a suggestion)
- Notes (optional — "what changed in this version?")

**Behavior on success:**
1. New document_version record created with `is_current = true`
2. Previous version has `is_current = false`
3. All requirement_mappings using this document have their `document_version_id` updated to the new version
4. Compliance Engine re-evaluates all affected mappings
5. Alerts related to the old expiry date are resolved
6. New alerts may be created for the new expiry date
7. Activity log: "Jane uploaded {Document Name} v{N}"

---

### D.6 Document Archive / Restore

**Archive behavior:**
1. Set `documents.status = 'archived'`
2. Soft-delete is NOT used here — archiving is a status change, not a delete
3. All mappings using this document are re-evaluated → they become `missing`
4. Compliance scores recalculated
5. Alerts generated for newly missing requirements
6. Activity log: "Jane archived {Document Name}"

**Restore behavior:**
1. Set `documents.status = 'active'`
2. Mappings using this document are re-evaluated → they return to their previous status
3. Compliance scores recalculated
4. Activity log: "Jane restored {Document Name}"

---

### D.7 Document API Endpoints

| Method | Path | Auth | Description |
|---|---|---|---|
| GET | /documents | Required | List documents (paginated, filtered) |
| POST | /documents | Required | Create document + first version |
| GET | /documents/:id | Required | Get document with all versions |
| PATCH | /documents/:id | Required | Update document metadata |
| DELETE | /documents/:id | Required | Soft delete document |
| POST | /documents/:id/versions | Required | Upload new version |
| GET | /documents/:id/versions | Required | Get all versions |
| GET | /documents/:id/versions/:versionId/download | Required | Get signed download URL |
| PATCH | /documents/:id/archive | Required | Archive document |
| PATCH | /documents/:id/restore | Required | Restore archived document |
| GET | /documents/:id/mappings | Required | Get all mappings for this document |
| POST | /documents/upload-url | Required | Request pre-signed S3 upload URL |
| POST | /documents/upload-confirm | Required | Confirm S3 upload completed |

---

### D.8 Document DB Tables

```sql
CREATE TABLE documents (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  company_id UUID NOT NULL REFERENCES companies(id),
  name VARCHAR(200) NOT NULL,
  document_type VARCHAR(100) NOT NULL,
  description TEXT,
  status VARCHAR(20) NOT NULL DEFAULT 'active' CHECK (status IN ('active', 'archived')),
  owner_type VARCHAR(20) NOT NULL CHECK (owner_type IN ('company', 'asset', 'staff')),
  owner_id UUID,
  tags TEXT[] DEFAULT '{}',
  created_by UUID NOT NULL REFERENCES users(id),
  created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
  updated_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
  deleted_at TIMESTAMPTZ,
  CONSTRAINT fk_owner_type CHECK (
    (owner_type = 'company' AND owner_id IS NULL) OR
    (owner_type IN ('asset', 'staff') AND owner_id IS NOT NULL)
  )
);

CREATE INDEX idx_documents_company_id ON documents(company_id);
CREATE INDEX idx_documents_status ON documents(status);
CREATE INDEX idx_documents_owner ON documents(owner_type, owner_id);
CREATE INDEX idx_documents_company_active ON documents(company_id, status) WHERE deleted_at IS NULL;

-- ─────────────────────────────────────────────────────────

CREATE TABLE document_versions (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  document_id UUID NOT NULL REFERENCES documents(id),
  company_id UUID NOT NULL REFERENCES companies(id),
  version_number INTEGER NOT NULL,
  file_name VARCHAR(500) NOT NULL,
  file_path VARCHAR(1000) NOT NULL,
  file_size BIGINT NOT NULL,
  file_type VARCHAR(100) NOT NULL,
  expiry_date DATE,
  issue_date DATE,
  notes TEXT,
  uploaded_by UUID NOT NULL REFERENCES users(id),
  is_current BOOLEAN NOT NULL DEFAULT true,
  virus_scan_status VARCHAR(20) DEFAULT 'pending' CHECK (virus_scan_status IN ('pending', 'clean', 'infected', 'error')),
  virus_scan_at TIMESTAMPTZ,
  created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
  UNIQUE (document_id, version_number)
);

CREATE INDEX idx_doc_versions_document_id ON document_versions(document_id);
CREATE INDEX idx_doc_versions_expiry ON document_versions(expiry_date) WHERE is_current = true;
CREATE INDEX idx_doc_versions_current ON document_versions(document_id, is_current);
```

---

## Section E: Assets Module

### E.1 Assets List Page

**URL:** `/assets`

**Page header:** "Assets" + "{N} total" + "Add Asset" button

**Filter bar:**
- Search: name, registration number, VIN (debounced 300ms)
- Filter: Asset Type (multi-select)
- Filter: Status (All / Active / Inactive / Sold / Scrapped)
- Filter: Compliance Score (All / Green 90–100 / Yellow 70–89 / Red 0–69)
- Filter: Client (multi-select — assets assigned to a specific client)

**Table columns:**

| Column | Source | Sortable | Notes |
|---|---|---|---|
| Asset Name | assets.name | Yes | Click → Asset Details |
| Type | assets.asset_type | Yes | Badge |
| Reg # | assets.registration_number | No | — |
| Year | assets.year | Yes | — |
| Status | assets.status | Yes | Badge |
| Compliance | compliance score | Yes | Color-coded % |
| Clients | count of assigned clients | No | — |
| Documents | count of active docs | No | — |
| Updated | assets.updated_at | Yes | Relative time |

**Row actions:** View · Edit · Archive

**Bulk actions:** Export (CSV) · Archive selected

---

### E.2 Add Asset Modal

**Modal size:** lg

**All fields:**

| Field | Type | Required | Validation | Default |
|---|---|---|---|---|
| Asset Name | text | Yes | 2–200 chars | — |
| Asset Type | select | Yes | bus / mini_bus / van / suv / sedan / trailer / equipment / other | — |
| Registration Number | text | No | Max 50 chars, alphanumeric + spaces | — |
| VIN | text | No | Exactly 17 chars if provided, alphanumeric | — |
| Year | number | No | 1900 – current year + 1 | — |
| Manufacturer | text | No | Max 100 chars | — |
| Model | text | No | Max 100 chars | — |
| Capacity | number | No | 1–999 | — |
| Status | select | Yes | active / inactive / sold / scrapped | active |
| Purchase Date | date | No | Cannot be future date | — |
| Notes | textarea | No | Max 2000 chars | — |
| Tags | tag input | No | Max 20 tags, each max 50 chars | — |

**Asset Type display labels:**

| Value | Display Label |
|---|---|
| bus | Bus |
| mini_bus | Mini Bus |
| van | Van |
| suv | SUV |
| sedan | Sedan |
| trailer | Trailer |
| equipment | Equipment |
| other | Other |

**API:**
```
POST /assets
Authorization: Bearer {token}

{
  "name": "Fleet Bus #12",
  "assetType": "bus",
  "registrationNumber": "CA 4RT 892",
  "vin": "1HGBH41JXMN109186",
  "year": 2019,
  "manufacturer": "Blue Bird",
  "model": "Vision",
  "capacity": 48,
  "status": "active",
  "purchaseDate": "2019-06-15",
  "notes": "Primary school route bus",
  "tags": ["school", "route-12"]
}
```

**Response (201):**
```json
{
  "success": true,
  "data": {
    "id": "uuid",
    "name": "Fleet Bus #12",
    "assetType": "bus",
    "status": "active",
    "complianceScore": null,
    "createdAt": "2025-01-15T10:30:00Z"
  }
}
```

---

### E.3 Asset Details Page

**URL:** `/assets/{id}`

**Page header:**
- Asset name + type badge + status badge
- Actions: Edit | Archive

**6 tabs:**

**Tab 1 — Overview:**
- Two-column layout
- Left: all asset fields, inline-editable (click to edit, auto-save)
- Right: compliance score widget (circular, same style as dashboard) + score breakdown

**Tab 2 — Documents:**
- List of all documents where `owner_type = 'asset' AND owner_id = asset.id`
- Columns: Name | Type | Expiry | Status | Version
- "Upload Document for This Asset" button

**Tab 3 — Staff:**
- Staff members assigned to work with this asset
- Columns: Name | Role | Status | Compliance Score
- "Assign Staff Member" button

**Tab 4 — Clients:**
- Clients this asset is serving (derived from mappings)
- Columns: Client Name | Requirements | Compliance Status
- Read-only — assignments managed via Mapping Engine

**Tab 5 — Compliance:**
- Full compliance breakdown for this asset
- Table: Requirement | Client | Document | Status | Expiry
- Each row is a mapping record
- Status badge per row
- "Add Mapping" button → opens Mapping Wizard pre-filtered to this asset

**Tab 6 — Activity:**
- Chronological activity log for this asset
- Columns: Actor | Action | Date
- Full history, no pagination limit (paginated at 50/page)

---

### E.4 Asset State Machine

Valid status transitions:

```
active → inactive  (decommissioned temporarily)
active → sold      (permanent removal from fleet)
active → scrapped  (permanent removal)
inactive → active  (brought back into service)
inactive → sold
inactive → scrapped
sold → [no transitions] (terminal state)
scrapped → [no transitions] (terminal state)
```

When asset is sold or scrapped:
- All active mappings using this asset's documents are soft-deleted
- Compliance scores recalculated for all affected clients
- Alerts generated for newly missing requirements

---

### E.5 Asset API Endpoints

| Method | Path | Description |
|---|---|---|
| GET | /assets | List assets |
| POST | /assets | Create asset |
| GET | /assets/:id | Get asset detail |
| PATCH | /assets/:id | Update asset |
| DELETE | /assets/:id | Soft delete |
| GET | /assets/:id/documents | Documents for asset |
| GET | /assets/:id/staff | Staff assigned to asset |
| GET | /assets/:id/clients | Clients via mappings |
| GET | /assets/:id/compliance | Compliance score + mappings |
| GET | /assets/:id/activity | Activity log |
| PATCH | /assets/:id/status | Change status (with transition validation) |

---

### E.6 Asset DB Table

```sql
CREATE TABLE assets (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  company_id UUID NOT NULL REFERENCES companies(id),
  name VARCHAR(200) NOT NULL,
  asset_type VARCHAR(20) NOT NULL CHECK (
    asset_type IN ('bus','mini_bus','van','suv','sedan','trailer','equipment','other')
  ),
  registration_number VARCHAR(50),
  vin VARCHAR(17) CHECK (LENGTH(vin) = 17 OR vin IS NULL),
  year INTEGER CHECK (year >= 1900 AND year <= EXTRACT(YEAR FROM NOW()) + 1),
  manufacturer VARCHAR(100),
  model VARCHAR(100),
  capacity INTEGER CHECK (capacity > 0),
  status VARCHAR(20) NOT NULL DEFAULT 'active' CHECK (
    status IN ('active','inactive','sold','scrapped')
  ),
  purchase_date DATE CHECK (purchase_date <= CURRENT_DATE),
  notes TEXT,
  tags TEXT[] DEFAULT '{}',
  created_by UUID NOT NULL REFERENCES users(id),
  created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
  updated_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
  deleted_at TIMESTAMPTZ
);

CREATE INDEX idx_assets_company_id ON assets(company_id);
CREATE INDEX idx_assets_company_status ON assets(company_id, status);
CREATE INDEX idx_assets_deleted ON assets(deleted_at);
CREATE INDEX idx_assets_tags ON assets USING GIN(tags);
```

---

## Section F: Staff Module

### F.1 Staff List Page

**URL:** `/staff`

**Filter bar:**
- Search: name, employee ID, email
- Filter: Role (multi-select)
- Filter: Employment Type (multi-select)
- Filter: Status (All / Active / Inactive / Terminated)
- Filter: Compliance Score range

**Table columns:**

| Column | Source | Sortable |
|---|---|---|
| Name | first_name + last_name | Yes |
| Employee ID | staff.employee_id | No |
| Role | staff.role | Yes |
| Employment Type | staff.employment_type | Yes |
| Status | staff.status | Yes |
| Compliance | compliance score | Yes |
| Clients | count via mappings | No |
| Documents | count of owned docs | No |
| Hire Date | staff.hire_date | Yes |

---

### F.2 Add Staff Modal

**All fields:**

| Field | Type | Required | Validation |
|---|---|---|---|
| First Name | text | Yes | 1–100 chars |
| Last Name | text | Yes | 1–100 chars |
| Employee ID | text | No | Max 50 chars, must be unique within company |
| Email | email | No | Valid format, unique within company |
| Phone | text | No | E.164 format preferred |
| Role | select | Yes | See roles below |
| Employment Type | select | Yes | full_time / part_time / contractor / seasonal |
| Hire Date | date | No | Cannot be future date |
| Status | select | Yes | active / inactive / terminated. Default: active |
| Notes | textarea | No | Max 2000 chars |
| Tags | tag input | No | Max 20 tags |

**Role options:**

| Value | Display Label |
|---|---|
| driver | Driver |
| mechanic | Mechanic |
| dispatcher | Dispatcher |
| operations | Operations |
| compliance | Compliance |
| manager | Manager |
| contractor | Contractor |
| other | Other |

---

### F.3 Staff Details Page

**URL:** `/staff/{id}`

**6 tabs:** Overview · Documents · Assignments · Clients · Compliance · Activity

**Tab 3 — Assignments:** Assets this staff member is assigned to

**Tab 4 — Clients:** Clients this staff member serves (via mappings)

**Tab 5 — Compliance:** All requirement mappings for this staff member
- Table: Requirement | Client | Document | Status | Expiry

---

### F.4 Staff API Endpoints

| Method | Path | Description |
|---|---|---|
| GET | /staff | List staff (paginated, filtered) |
| POST | /staff | Create staff member |
| GET | /staff/:id | Get staff detail |
| PATCH | /staff/:id | Update staff member |
| DELETE | /staff/:id | Soft delete |
| GET | /staff/:id/documents | Owned documents |
| GET | /staff/:id/assignments | Asset assignments |
| GET | /staff/:id/clients | Clients via mappings |
| GET | /staff/:id/compliance | Compliance score + mappings |
| GET | /staff/:id/activity | Activity log |

---

### F.5 Staff DB Table

```sql
CREATE TABLE staff (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  company_id UUID NOT NULL REFERENCES companies(id),
  first_name VARCHAR(100) NOT NULL,
  last_name VARCHAR(100) NOT NULL,
  employee_id VARCHAR(50),
  email VARCHAR(255),
  phone VARCHAR(50),
  role VARCHAR(20) NOT NULL CHECK (
    role IN ('driver','mechanic','dispatcher','operations','compliance','manager','contractor','other')
  ),
  employment_type VARCHAR(20) NOT NULL CHECK (
    employment_type IN ('full_time','part_time','contractor','seasonal')
  ),
  hire_date DATE CHECK (hire_date <= CURRENT_DATE),
  status VARCHAR(20) NOT NULL DEFAULT 'active' CHECK (
    status IN ('active','inactive','terminated')
  ),
  notes TEXT,
  tags TEXT[] DEFAULT '{}',
  created_by UUID NOT NULL REFERENCES users(id),
  created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
  updated_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
  deleted_at TIMESTAMPTZ,
  UNIQUE (company_id, employee_id) DEFERRABLE INITIALLY DEFERRED,
  UNIQUE (company_id, email) DEFERRABLE INITIALLY DEFERRED
);

CREATE INDEX idx_staff_company_id ON staff(company_id);
CREATE INDEX idx_staff_company_status ON staff(company_id, status);
CREATE INDEX idx_staff_role ON staff(company_id, role);
CREATE INDEX idx_staff_tags ON staff USING GIN(tags);
```

---

## Section G: Clients Module

### G.1 Clients List Page

**URL:** `/clients`

**Filter bar:**
- Search: client name, contact name, contact email
- Filter: Status (All / Active / Inactive)
- Filter: Compliance Score range (Green / Yellow / Red)
- Filter: Industry

**Table columns:**

| Column | Source | Sortable |
|---|---|---|
| Client Name | clients.name | Yes |
| Industry | clients.industry | Yes |
| Contact | contact_name + email | No |
| Status | clients.status | Yes |
| Compliance Score | compliance score | Yes |
| Requirements | count | No |
| Portals | count of active portals | No |
| Last Activity | clients.updated_at | Yes |

---

### G.2 Add Client Modal

**Modal size:** lg (3 sections)

**Section 1 — Basic Info:**

| Field | Type | Required | Validation |
|---|---|---|---|
| Client Name | text | Yes | 2–200 chars, unique within company |
| Industry | select | No | Transportation / Staffing / Facilities / Construction / Healthcare / Logistics / Government / Other |
| Status | select | Yes | active / inactive. Default: active |
| Notes | textarea | No | Max 2000 chars |
| Tags | tag input | No | Max 20 tags |

**Section 2 — Primary Contact:**

| Field | Type | Required | Validation |
|---|---|---|---|
| Contact Name | text | No | Max 200 chars |
| Contact Email | email | No | Valid format |
| Contact Phone | text | No | Max 50 chars |

**Section 3 — Compliance Settings:**

| Field | Type | Required | Default | Description |
|---|---|---|---|---|
| Compliance Threshold | number slider | Yes | 80 | Score below this triggers a "Score Drop" alert. Range: 50–100. |
| Alert Notifications | toggle | Yes | On | Send email alerts for this client's compliance changes |

---

### G.3 Client Details Page

**URL:** `/clients/{id}`

**8 tabs:**

**Tab 1 — Overview:**
- Client info card (name, industry, contact, notes) — inline editable
- Compliance Score widget (same circular style as dashboard) for this client specifically
- Score breakdown: by asset, by staff, by requirement type

**Tab 2 — Requirements:**
- All requirements defined for this client
- Table: Requirement Name | Type | Document Type | Mandatory | Mappings | Compliance
- "Add Requirement" button (opens requirement creation pre-filtered to this client)

**Tab 3 — Assets:**
- Assets serving this client (derived from mappings)
- Table: Asset Name | Type | Documents Mapped | Compliance Score | Status
- "Add Asset Mapping" button

**Tab 4 — Staff:**
- Staff serving this client (derived from mappings)
- Table: Name | Role | Documents Mapped | Compliance Score | Status
- "Add Staff Mapping" button

**Tab 5 — Documents:**
- All documents mapped to requirements for this client
- Table: Document Name | Type | Owner | Expiry | Status | Requirement

**Tab 6 — Compliance:**
- Master compliance table for this client
- Grouped by entity (each asset and staff member)
- Sub-rows for each requirement per entity
- Status badge on each row
- Overall client score at top

**Tab 7 — Shared Access:**
- All portals created for this client
- Table: Portal Name | Type | Views | Last Viewed | Expires | Status | Actions
- "Create Portal" button → opens portal creation modal pre-set to this client

**Tab 8 — Activity:**
- Activity log filtered to this client

---

### G.4 Client API Endpoints

| Method | Path | Description |
|---|---|---|
| GET | /clients | List clients |
| POST | /clients | Create client |
| GET | /clients/:id | Get client detail |
| PATCH | /clients/:id | Update client |
| DELETE | /clients/:id | Soft delete |
| GET | /clients/:id/requirements | Requirements for client |
| GET | /clients/:id/assets | Assets via mappings |
| GET | /clients/:id/staff | Staff via mappings |
| GET | /clients/:id/compliance | Full compliance breakdown |
| GET | /clients/:id/portals | Shared portals |
| GET | /clients/:id/activity | Activity log |

---

### G.5 Client DB Table

```sql
CREATE TABLE clients (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  company_id UUID NOT NULL REFERENCES companies(id),
  name VARCHAR(200) NOT NULL,
  industry VARCHAR(50),
  contact_name VARCHAR(200),
  contact_email VARCHAR(255),
  contact_phone VARCHAR(50),
  status VARCHAR(20) NOT NULL DEFAULT 'active' CHECK (status IN ('active', 'inactive')),
  compliance_threshold INTEGER NOT NULL DEFAULT 80 CHECK (
    compliance_threshold BETWEEN 50 AND 100
  ),
  alert_notifications BOOLEAN NOT NULL DEFAULT true,
  notes TEXT,
  tags TEXT[] DEFAULT '{}',
  created_by UUID NOT NULL REFERENCES users(id),
  created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
  updated_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
  deleted_at TIMESTAMPTZ,
  UNIQUE (company_id, name) DEFERRABLE INITIALLY DEFERRED
);

CREATE INDEX idx_clients_company_id ON clients(company_id);
CREATE INDEX idx_clients_company_status ON clients(company_id, status);
```

---

## Section H: Requirements Engine

### H.1 Overview

Requirements define the rules — what document is needed, for what entity type, under what conditions, for which client. Requirements are the "what" — mappings are the "proof that the what has been fulfilled."

---

### H.2 Requirement Types Explained

| Type | What It Means | Example |
|---|---|---|
| `company` | A document the vendor company itself must maintain, not tied to any specific asset or staff | General Liability Insurance, Business License |
| `asset` | A document that each asset of a certain type must have | Vehicle Registration (for all Buses), Commercial Auto Insurance |
| `staff` | A document that each staff member of a certain role must have | Driver's License (for all Drivers), DOT Medical Certificate |
| `client_specific` | A document required only when working with a particular client, for a specific entity type | Client X requires W-9 for all contractors |

---

### H.3 Requirements List Page

**URL:** `/requirements`

**Filter bar:**
- Search: requirement name
- Filter: Type (Company / Asset / Staff / Client Specific)
- Filter: Client (which client this requirement belongs to)
- Filter: Status (Active / Inactive)
- Filter: Mandatory (Yes / No)

**Table columns:**

| Column | Source | Sortable |
|---|---|---|
| Requirement Name | requirements.name | Yes |
| Type | requirements.requirement_type | Yes |
| Client | client.name (if client_specific) | No |
| Document Type Required | requirements.document_type | No |
| Entity Target | requirements.entity_type | No |
| Mandatory | requirements.is_mandatory | No |
| Mappings | count of active mappings | No |
| Compliance | % of entities satisfying this requirement | Yes |
| Status | requirements.status | Yes |

---

### H.4 Add Requirement Modal (4 Sections)

**Section 1 — Basic Info:**

| Field | Type | Required | Validation |
|---|---|---|---|
| Requirement Name | text | Yes | 2–200 chars |
| Description | textarea | No | Max 1000 chars |
| Status | select | Yes | active / inactive. Default: active |

**Section 2 — Compliance Rules:**

| Field | Type | Required | Default | Description |
|---|---|---|---|---|
| Requirement Type | radio | Yes | — | company / asset / staff / client_specific |
| Is Mandatory | toggle | Yes | On | If off, missing this doesn't count against compliance score |
| Requires Expiry Date | toggle | Yes | On | If off, a document without expiry date can satisfy this |
| Grace Period Days | number | No | 0 | Days after expiry before status switches from Expiring to Expired |

**Section 3 — Validation Settings:**

| Field | Type | Required | Description |
|---|---|---|---|
| Document Type Required | text with autocomplete | No | The specific document type that satisfies this requirement. If blank, any document type is accepted. |
| Allowed File Types | multi-select | No | Restrict to specific file types. Default: all allowed types. |

**Section 4 — Assignment Target:**

This section changes based on Requirement Type selected in Section 2:

- If `company`: No additional target. Requirement applies to the company.
- If `asset`: Show "Asset Types" multi-select. Requirement applies to all assets of selected types. If none selected, applies to ALL asset types.
- If `staff`: Show "Staff Roles" multi-select. Requirement applies to all staff of selected roles. If none selected, applies to ALL roles.
- If `client_specific`: Show "Client" dropdown (required) + "Entity Type" select (company / asset / staff) + optional "Asset Types" or "Staff Roles" multi-select.

---

### H.5 Requirement Details Page

**URL:** `/requirements/{id}`

**Layout:**
- Requirement info panel (top) — editable
- Three panels below:
  - Left: All mappings for this requirement (table: Entity | Client | Document | Status | Expiry)
  - Right: Compliance summary (% satisfied, count by status)
- Activity log (bottom)

---

### H.6 Requirement Status Engine

The engine evaluates **which entities are supposed to have mappings** for a given requirement, then compares against actual mappings to calculate a "coverage score."

**Coverage calculation:**
```
requirement_coverage = (entities with compliant mapping) / (total entities in scope) × 100
```

Example: Requirement "Driver's License" applies to all Drivers. Company has 10 active drivers.
- 8 have a compliant mapping
- 1 has an expired mapping
- 1 has no mapping
- Coverage: 8 / 10 = 80%

---

### H.7 Requirements API Endpoints

| Method | Path | Description |
|---|---|---|
| GET | /requirements | List requirements |
| POST | /requirements | Create requirement |
| GET | /requirements/:id | Get detail |
| PATCH | /requirements/:id | Update |
| DELETE | /requirements/:id | Soft delete |
| GET | /requirements/:id/mappings | All mappings |
| GET | /requirements/:id/coverage | Coverage stats |
| GET | /requirements/:id/missing | Entities without mappings |

---

### H.8 Requirements DB Table

```sql
CREATE TABLE requirements (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  company_id UUID NOT NULL REFERENCES companies(id),
  client_id UUID REFERENCES clients(id),
  name VARCHAR(200) NOT NULL,
  description TEXT,
  requirement_type VARCHAR(20) NOT NULL CHECK (
    requirement_type IN ('company','asset','staff','client_specific')
  ),
  entity_type VARCHAR(20) CHECK (entity_type IN ('company','asset','staff')),
  applies_to_asset_types TEXT[],
  applies_to_staff_roles TEXT[],
  document_type VARCHAR(100),
  is_mandatory BOOLEAN NOT NULL DEFAULT true,
  requires_expiry_date BOOLEAN NOT NULL DEFAULT true,
  grace_period_days INTEGER NOT NULL DEFAULT 0 CHECK (grace_period_days >= 0),
  status VARCHAR(20) NOT NULL DEFAULT 'active' CHECK (status IN ('active','inactive')),
  created_by UUID NOT NULL REFERENCES users(id),
  created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
  updated_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
  deleted_at TIMESTAMPTZ,
  CONSTRAINT client_required_for_client_specific CHECK (
    requirement_type != 'client_specific' OR client_id IS NOT NULL
  )
);

CREATE INDEX idx_requirements_company_id ON requirements(company_id);
CREATE INDEX idx_requirements_client_id ON requirements(client_id);
CREATE INDEX idx_requirements_type ON requirements(requirement_type);
```

---

## Section I: Mapping Engine

### I.1 Overview

The Mapping Engine is the core intelligence of Vendor First. A mapping is the explicit link between:
- A **Document** (the evidence)
- A **Requirement** (the rule)
- An **Entity** (the asset or staff member the rule applies to)
- A **Client** (the client requiring the proof)

One document can satisfy multiple requirements across multiple clients simultaneously. Changing a document version automatically updates all its mappings.

---

### I.2 Mappings List Page

**URL:** `/mappings`

**Filter bar:**
- Search: document name, requirement name, entity name
- Filter: Requirement
- Filter: Entity Type (Company / Asset / Staff)
- Filter: Client
- Filter: Compliance Status (Compliant / Expiring / Expired / Missing)

**Table columns:**

| Column | Source | Sortable |
|---|---|---|
| Document | document.name | Yes |
| Requirement | requirement.name | Yes |
| Entity | entity type + entity name | No |
| Client | client.name | Yes |
| Status | compliance_status (badge) | Yes |
| Expiry | document_version.expiry_date | Yes |
| Last Evaluated | last_evaluated_at | Yes |

---

### I.3 Mapping Wizard (5 Steps)

**Trigger:** "Create Mapping" button from Mappings page, Requirement Details, Asset Details → Compliance tab, Staff Details → Compliance tab, Client Details → Requirements tab

**Step 1 — Select Requirement:**
- Search input for requirement name
- List of requirements matching search
- Each row: Requirement Name | Type | Client | Document Type Required
- Required: select exactly 1 requirement
- After selection: shows requirement details panel (type, target, document type needed)

**Step 2 — Select Entity:**
- Conditionally shown based on requirement type:
  - `company`: skip this step (entity = company-level, no entity_id)
  - `asset`: show searchable list of active assets. Can select multiple.
  - `staff`: show searchable list of active staff. Can select multiple.
  - `client_specific`: show entity type selector first (asset or staff), then list

**Step 3 — Select Document:**
- Search and filter documents
- Filtered by: owner_type matching entity type, company_id, status = active
- Each row: Document Name | Type | Current Expiry | Status | Version
- Documents that don't match the requirement's `document_type` are shown in gray with a warning icon (allowed but flagged)
- Required: select exactly 1 document

**Step 4 — Validation Review:**
- System evaluates the proposed mapping immediately
- Shows result:
  - Proposed status: [Compliant / Expiring / Expired / Missing] with explanation
  - Document expiry: {date} ({N} days remaining)
  - Requirement satisfaction: ✓ Document type matches / ⚠ Document type does not match requirement
  - Warnings if any:
    - "This document expires in {N} days"
    - "This document type does not match the requirement's expected type"
    - "This entity already has a mapping for this requirement — creating this will replace it"

**Step 5 — Confirm:**
- Summary: {Document} → {Requirement} → {Entity/Entities} → {Client}
- If multiple entities selected: shows count ("Will create 5 mappings")
- "Create Mapping" button (primary) | "Back" button
- On success:
  - Toast: "Mapping created. Compliance recalculation in progress."
  - Close wizard
  - Refresh mappings list
  - Background job queued for compliance recalculation

---

### I.4 Compliance Evaluation Engine (Full Detail)

The engine runs as a BullMQ job whenever triggered. It processes one mapping at a time.

**Input:** `mappingId`

**Algorithm:**
```
1. Load mapping record (with document, document_version, requirement)
2. Check 1 — Document existence:
   IF document is null or deleted_at IS NOT NULL → status = 'missing', STOP
3. Check 2 — Document status:
   IF document.status = 'archived' → status = 'missing', STOP
4. Check 3 — Document version existence:
   IF document has no is_current=true version → status = 'missing', STOP
5. Check 4 — Expiry check:
   IF current_version.expiry_date IS NULL:
     IF requirement.requires_expiry_date = true → status = 'missing', STOP
     ELSE → expiry passes
   IF current_version.expiry_date < TODAY - grace_period_days → status = 'expired', STOP
   IF current_version.expiry_date <= TODAY + 30 days → status = 'expiring', STOP
6. All checks passed → status = 'compliant'
7. Update mapping.compliance_status = computed status
8. Update mapping.last_evaluated_at = NOW()
9. Enqueue compliance score recalculation for all affected scopes
```

---

### I.5 Bulk Mapping

**Trigger:** "Bulk Map" button on Mappings page

**Flow:**
1. Select a Requirement
2. Select a Document
3. Choose entities: show multi-select list of ALL entities in scope for this requirement
4. Checkboxes for each entity
5. "Select All" option
6. Preview: "Will create {N} mappings"
7. Submit → creates N mapping records in a single transaction
8. If any entity already has a mapping for this requirement: show conflict warning before submitting. Options: Skip existing / Overwrite existing.

---

### I.6 Mapping API Endpoints

| Method | Path | Description |
|---|---|---|
| GET | /mappings | List mappings |
| POST | /mappings | Create single mapping |
| POST | /mappings/bulk | Create multiple mappings |
| GET | /mappings/:id | Get mapping detail |
| PATCH | /mappings/:id | Update mapping (change document) |
| DELETE | /mappings/:id | Soft delete |
| POST | /mappings/:id/evaluate | Force re-evaluation |
| POST | /mappings/evaluate-all | Re-evaluate all company mappings |

**Create Mapping Request:**
```json
{
  "requirementId": "uuid",
  "documentId": "uuid",
  "entityType": "asset",
  "entityId": "uuid",
  "clientId": "uuid"
}
```

**Bulk Create Request:**
```json
{
  "requirementId": "uuid",
  "documentId": "uuid",
  "entities": [
    { "entityType": "asset", "entityId": "uuid1", "clientId": "uuid" },
    { "entityType": "asset", "entityId": "uuid2", "clientId": "uuid" }
  ],
  "overwriteExisting": false
}
```

---

### I.7 Mapping DB Table

```sql
CREATE TABLE requirement_mappings (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  company_id UUID NOT NULL REFERENCES companies(id),
  requirement_id UUID NOT NULL REFERENCES requirements(id),
  document_id UUID NOT NULL REFERENCES documents(id),
  document_version_id UUID NOT NULL REFERENCES document_versions(id),
  entity_type VARCHAR(20) NOT NULL CHECK (entity_type IN ('company','asset','staff')),
  entity_id UUID,
  client_id UUID REFERENCES clients(id),
  compliance_status VARCHAR(20) NOT NULL DEFAULT 'missing' CHECK (
    compliance_status IN ('compliant','expiring','expired','missing')
  ),
  mapped_by UUID NOT NULL REFERENCES users(id),
  mapped_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
  last_evaluated_at TIMESTAMPTZ,
  notes TEXT,
  created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
  updated_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
  deleted_at TIMESTAMPTZ,
  CONSTRAINT entity_required_for_non_company CHECK (
    entity_type = 'company' OR entity_id IS NOT NULL
  ),
  UNIQUE (requirement_id, entity_type, entity_id, client_id) DEFERRABLE INITIALLY DEFERRED
);

CREATE INDEX idx_mappings_company_id ON requirement_mappings(company_id);
CREATE INDEX idx_mappings_requirement_id ON requirement_mappings(requirement_id);
CREATE INDEX idx_mappings_document_id ON requirement_mappings(document_id);
CREATE INDEX idx_mappings_entity ON requirement_mappings(entity_type, entity_id);
CREATE INDEX idx_mappings_client_id ON requirement_mappings(client_id);
CREATE INDEX idx_mappings_status ON requirement_mappings(compliance_status);
CREATE INDEX idx_mappings_active ON requirement_mappings(company_id, compliance_status)
  WHERE deleted_at IS NULL;
```

---

## Section J: Compliance Scoring Engine

### J.1 Score Types and Scopes

| Score Type | Scope | Calculated From |
|---|---|---|
| `vendor` | The entire company | All active mappings |
| `client` | One specific client | All mappings where client_id = X |
| `asset` | One specific asset | All mappings where entity_type = 'asset' AND entity_id = X |
| `staff` | One specific staff member | All mappings where entity_type = 'staff' AND entity_id = X |
| `requirement` | One specific requirement | All mappings where requirement_id = X |

---

### J.2 Scoring Formula

```
score = ROUND(
  SUM(weight(mapping.compliance_status))
  / COUNT(active_mappings)
  × 100
)

where weight:
  'compliant'  → 1.0
  'expiring'   → 0.5
  'expired'    → 0.0
  'missing'    → 0.0

Non-mandatory requirements: still included in score at half weight
  compliant    → 0.5 (counts as partial credit)
  expiring     → 0.25
  expired/missing → 0.0
```

**Score status thresholds:**

| Range | Status | Color Token |
|---|---|---|
| 90–100 | `green` | `--color-success` |
| 70–89 | `yellow` | `--color-warning` |
| 0–69 | `red` | `--color-danger` |

---

### J.3 Score Calculation Job

**Queue:** `compliance-recalc`

**Job payload:**
```json
{
  "companyId": "uuid",
  "scope": "client",
  "entityId": "uuid",
  "triggeredBy": "mapping_updated",
  "mappingId": "uuid"
}
```

**Job steps:**
1. Fetch all active (non-deleted) mappings for the scope
2. Apply weight formula to each
3. Calculate score
4. Determine status (green/yellow/red)
5. Upsert `compliance_scores` record
6. Check if score dropped below `clients.compliance_threshold` → enqueue score-drop alert if so
7. Snapshot to `compliance_score_history` for trend data
8. Mark job complete

**Cascading recalculation:** When an asset score changes → trigger vendor score recalculation. When a staff score changes → trigger vendor score recalculation. When any score changes → trigger client score recalculation.

---

### J.4 Compliance Score DB Tables

```sql
CREATE TABLE compliance_scores (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  company_id UUID NOT NULL REFERENCES companies(id),
  score_type VARCHAR(20) NOT NULL CHECK (
    score_type IN ('vendor','client','asset','staff','requirement')
  ),
  entity_id UUID,
  score INTEGER NOT NULL CHECK (score BETWEEN 0 AND 100),
  status VARCHAR(10) NOT NULL CHECK (status IN ('green','yellow','red')),
  total_mappings INTEGER NOT NULL DEFAULT 0,
  compliant_count INTEGER NOT NULL DEFAULT 0,
  expiring_count INTEGER NOT NULL DEFAULT 0,
  expired_count INTEGER NOT NULL DEFAULT 0,
  missing_count INTEGER NOT NULL DEFAULT 0,
  calculated_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
  updated_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
  UNIQUE (company_id, score_type, entity_id)
);

CREATE INDEX idx_scores_company_id ON compliance_scores(company_id);
CREATE INDEX idx_scores_type_entity ON compliance_scores(score_type, entity_id);

-- ─────────────────────────────────────────────────────────

CREATE TABLE compliance_score_history (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  company_id UUID NOT NULL REFERENCES companies(id),
  score_type VARCHAR(20) NOT NULL,
  entity_id UUID,
  score INTEGER NOT NULL,
  status VARCHAR(10) NOT NULL,
  snapshot_date DATE NOT NULL DEFAULT CURRENT_DATE,
  created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
  UNIQUE (company_id, score_type, entity_id, snapshot_date)
);

CREATE INDEX idx_score_history_lookup ON compliance_score_history(company_id, score_type, entity_id, snapshot_date);
```

---

### J.5 Compliance Page

**URL:** `/compliance`

**Layout:** Score overview at top, detailed breakdown below

**Top section:**
- Large vendor score widget
- 3 mini-score cards: Clients | Assets | Staff

**Filter tabs:** All | By Client | By Asset | By Staff | By Requirement

**"By Client" view:**
- Table: Client Name | Score | Requirements | Compliant | Expiring | Expired | Missing
- Click row → expands to show entity breakdown per requirement

**"By Asset" view:**
- Table: Asset Name | Type | Score | Mappings | Critical Issues
- Click row → Asset Details Compliance tab

**Score trend chart:**
- Line chart of vendor score over time
- Toggle: 7d | 30d | 90d | 12m
- Tooltip shows exact score and date

---

## Section K: Alerts & Notification Engine

### K.1 Alert Types (Complete)

| Alert Type | Value | Trigger Condition |
|---|---|---|
| Document Expiry | `document_expiry` | Document version expiry within warning windows |
| Requirement Missing | `requirement_missing` | Mandatory requirement has no mapping for an in-scope entity |
| Mapping Gap | `mapping_gap` | Entity is in scope but has no document mapped to a requirement |
| Score Drop | `score_drop` | Compliance score drops below the client's configured threshold |
| Critical | `critical` | Vendor score drops below 50% |

---

### K.2 Alert Priority Decision Matrix

| Scenario | Priority |
|---|---|
| Document expires in 90 days | low |
| Document expires in 60 days | low |
| Document expires in 30 days | medium |
| Document expires in 14 days | high |
| Document expires in 7 days | high |
| Document expires in 1 day | critical |
| Document expired today | critical |
| Mandatory requirement has no mapping | medium |
| Client score drops below threshold | high |
| Vendor score drops below 50% | critical |

---

### K.3 Alert Deduplication Rules

**Rule:** For document expiry alerts, only ONE alert per (document_version_id, warning_window) combination may exist at a time. If an alert already exists for that combination, skip creation.

**Implementation:** Before creating any alert, query for existing unresolved alert with matching:
- `company_id`
- `alert_type`
- `entity_id` (the document_version_id)
- `trigger_date` (the expiry date)

If found: do not create duplicate. If not found: create new alert.

---

### K.4 Alert Auto-Resolution Rules

Alerts are automatically resolved (without user action) in these scenarios:

| Alert Type | Auto-Resolve Trigger |
|---|---|
| document_expiry | A new document version is uploaded with a future expiry date, and the mapping is re-evaluated as Compliant |
| requirement_missing | A mapping is created for the entity/requirement combo |
| mapping_gap | A mapping is created satisfying the requirement |
| score_drop | Score recovers above the client's threshold |
| critical | Vendor score recovers above 50% |

On auto-resolution: set `alerts.is_resolved = true`, `resolved_at = NOW()`, `resolved_by = NULL` (system-resolved).

---

### K.5 Alert Center Page

**URL:** `/alerts`

**Summary bar (top):**
- Count badges by priority: Critical (red) | High (orange) | Medium (amber) | Low (gray)
- "Mark all as read" button

**Filter bar:**
- Filter: Type (all types + each individual type)
- Filter: Priority (Critical / High / Medium / Low)
- Filter: Status (Unread / Read / Resolved / All)
- Filter: Date range

**Table columns:**

| Column | Notes |
|---|---|
| Priority | Colored dot (critical=red, high=orange, medium=amber, low=gray) |
| Alert Title | Bold if unread |
| Related Entity | Entity type icon + name, click → entity detail page |
| Trigger Date | When the event occurs (e.g., expiry date) |
| Created | When the alert was generated |
| Status | Unread / Read / Resolved |
| Actions | Mark read · Resolve · View |

**Row click:** mark as read + navigate to Alert Details page

---

### K.6 Alert Details Page

**URL:** `/alerts/{id}`

**Content:**
- Priority badge + alert type
- Title (H2) + full message (paragraph)
- Related entity card (name, type, link to detail page)
- Compliance context:
  - If document expiry: document name, current version, expiry date, days remaining, affected mappings count
  - If score drop: score before → score after, threshold, affected client
- Resolution section:
  - If unresolved: "Mark as Resolved" button + optional note input
  - If resolved: "Resolved on {date} by {user}" or "Auto-resolved by system"
- Activity: history of status changes for this alert

---

### K.7 Alert Email — Immediate (High/Critical)

Sent within 5 minutes of alert creation for High and Critical priority alerts.

**Subject:** `[URGENT] {Alert Title} — Vendor First`

**Body:** See Section T (Email Templates).

---

### K.8 Daily Digest Job

**Schedule:** Every day at 7:00 AM user's local timezone (approximated by company timezone setting; default UTC).

**Logic:**
1. Find all companies with unresolved Low/Medium alerts
2. For each company, find all users with alert_notifications = true
3. Compose digest email with:
   - Summary: N unresolved alerts (X critical, Y high, Z medium, W low)
   - Table of top 10 alerts sorted by priority
   - Current vendor compliance score
   - Link to Alert Center
4. Send email

**Skip if:** No unresolved alerts. No active users.

---

### K.9 Alert API Endpoints

| Method | Path | Description |
|---|---|---|
| GET | /alerts | List alerts |
| GET | /alerts/:id | Get alert detail |
| PATCH | /alerts/:id/read | Mark as read |
| PATCH | /alerts/:id/resolve | Mark as resolved (with optional note) |
| POST | /alerts/mark-all-read | Mark all unread as read |
| GET | /alerts/counts | Count by priority and status |
| GET | /alerts/unread-count | Bell icon count (lightweight) |

---

### K.10 Alert DB Table

```sql
CREATE TABLE alerts (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  company_id UUID NOT NULL REFERENCES companies(id),
  alert_type VARCHAR(30) NOT NULL CHECK (
    alert_type IN ('document_expiry','requirement_missing','mapping_gap','score_drop','critical')
  ),
  priority VARCHAR(10) NOT NULL CHECK (priority IN ('low','medium','high','critical')),
  title VARCHAR(300) NOT NULL,
  message TEXT NOT NULL,
  entity_type VARCHAR(20),
  entity_id UUID,
  metadata JSONB,
  is_read BOOLEAN NOT NULL DEFAULT false,
  is_resolved BOOLEAN NOT NULL DEFAULT false,
  resolved_at TIMESTAMPTZ,
  resolved_by UUID REFERENCES users(id),
  resolution_note TEXT,
  trigger_date DATE,
  auto_resolved BOOLEAN NOT NULL DEFAULT false,
  created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
  updated_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE INDEX idx_alerts_company_id ON alerts(company_id);
CREATE INDEX idx_alerts_company_unresolved ON alerts(company_id, is_resolved, priority)
  WHERE is_resolved = false;
CREATE INDEX idx_alerts_entity ON alerts(entity_type, entity_id);
CREATE INDEX idx_alerts_trigger_date ON alerts(trigger_date);
```

---

## Section L: Shared Compliance Portal

### L.1 Portal Types (Detail)

| Type | Who Sees It | What's Shown |
|---|---|---|
| `client_specific` | One specific client | Only requirements, assets, staff, and documents relevant to that client |
| `general` | Any viewer with the link | Overall vendor compliance — all documents, assets, staff, scores |
| `audit` | Auditors or regulators | Curated document set selected by the vendor at creation time |

---

### L.2 Portal Creation Modal (5 Sections)

**Section 1 — Link Info:**

| Field | Type | Required | Validation |
|---|---|---|---|
| Portal Name | text | Yes | 2–200 chars |
| Description | textarea | No | Max 500 chars (shown on public portal) |
| Portal Type | radio | Yes | client_specific / general / audit |
| Client | select | Conditional | Required if type = client_specific |

**Section 2 — Access Control:**

| Field | Type | Default | Description |
|---|---|---|---|
| Expiry Date | date | None (never expires) | Portal stops working after this date |
| Password Protection | toggle | Off | If on: show password field. Visitor must enter password before viewing. |
| Password | text | — | Min 6 chars if enabled |
| Max Views | number | Unlimited | Portal deactivates after N views. Enter 0 for unlimited. |
| Notify on View | toggle | Off | Send email to creator each time the portal is opened |

**Section 3 — Visible Sections:**

Checkboxes for what the viewer can see:
- [ ] Overall Compliance Score (default: on)
- [ ] Document List (default: on)
- [ ] Asset Breakdown (default: on)
- [ ] Staff Breakdown (default: on)
- [ ] Requirement Status Table (default: on)
- [ ] Last Updated Date (default: on)

**Section 4 — Document Visibility:**

Radio: All Documents (default) / Select Specific Documents

If "Select Specific Documents": multi-select list of company's active documents. Viewer can only see documents in this list.

**Section 5 — Entity Filters (for client_specific and general types):**

Radio: All Assets & Staff / Filter to Specific

If filtering: show checkboxes for specific assets and staff members to include.

---

### L.3 Token Generation

```typescript
// Server-side only — never in frontend code
import { randomBytes } from 'crypto';

function generatePortalToken(): string {
  return randomBytes(48).toString('hex'); // 96-character hex string
}
```

Token stored in `shared_portals.token` as plain text (it is a long random value, not a secret).
Portal URL: `https://app.vendorfirst.com/portal/{token}`

---

### L.4 Public Portal Page

**URL:** `/portal/{token}` (no auth required)

**On page load server-side:**
1. Look up portal by token
2. If not found → 404 page: "This link is invalid or has been removed."
3. If `status = 'revoked'` → show: "This compliance portal has been deactivated."
4. If `expires_at < NOW()` → show: "This compliance portal link has expired."
5. If `max_views > 0 AND view_count >= max_views` → show: "This portal has reached its maximum view limit."
6. If `password_hash IS NOT NULL` → show password gate (do not load content yet)
7. All checks pass → render portal content

**Portal content layout (no sidebar, minimal nav):**
```
[ Vendor First logo — small, top-left ] [ "Powered by Vendor First" text ]

[ Vendor Company Name — H1 ]
[ "{Portal Name}" — H2 ]
[ "Compliance Status as of {today's date}" — caption ]

[ Compliance Score Widget — if enabled ]

[ Section: Documents — if enabled ]
[ Section: Assets — if enabled ]
[ Section: Staff — if enabled ]
[ Section: Requirements — if enabled ]

[ Footer: "This compliance report was generated by Vendor First. Last updated: {date}" ]
```

**Password gate:**
- Centered card: "This portal is password protected"
- Password input + "View Portal" button
- POST /portal/{token}/verify with `{ password }`
- On correct: set session cookie for this portal, reload content
- On incorrect: "Incorrect password. Please try again." (no lockout in Phase 1)
- 5 failed attempts → 15-minute lockout

**View tracking:** On each successful load (after auth checks), increment `view_count` and log to `portal_views`.

---

### L.5 Portal Management Page

**URL:** `/portals`

**Table columns:**

| Column | Notes |
|---|---|
| Portal Name | Click → preview the portal (opens in new tab) |
| Type | Badge: Client-Specific / General / Audit |
| Client | If client-specific |
| Status | Active / Expired / Revoked |
| Views | Total view count |
| Last Viewed | Relative time or "Never" |
| Expires | Date or "Never" |
| Actions | Copy Link · View · Revoke |

**Actions:**
- Copy Link: copies full portal URL to clipboard, shows "Copied!" toast
- View: opens `/portal/{token}` in new tab
- Revoke: confirmation modal → sets status = 'revoked', portal immediately inaccessible

---

### L.6 Portal API Endpoints

| Method | Path | Auth | Description |
|---|---|---|---|
| GET | /portals | Required | List company's portals |
| POST | /portals | Required | Create portal |
| GET | /portals/:id | Required | Get portal detail |
| PATCH | /portals/:id | Required | Update portal settings |
| DELETE | /portals/:id | Required | Revoke portal |
| GET | /portal/:token | None | Public portal page data |
| POST | /portal/:token/verify | None | Verify portal password |
| GET | /portals/:id/views | Required | View tracking history |

---

### L.7 Portal DB Tables

```sql
CREATE TABLE shared_portals (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  company_id UUID NOT NULL REFERENCES companies(id),
  created_by UUID NOT NULL REFERENCES users(id),
  token VARCHAR(200) NOT NULL UNIQUE,
  portal_type VARCHAR(20) NOT NULL CHECK (portal_type IN ('client_specific','general','audit')),
  client_id UUID REFERENCES clients(id),
  name VARCHAR(200) NOT NULL,
  description TEXT,
  status VARCHAR(20) NOT NULL DEFAULT 'active' CHECK (status IN ('active','expired','revoked')),
  expires_at TIMESTAMPTZ,
  password_hash VARCHAR(200),
  max_views INTEGER DEFAULT 0,
  view_count INTEGER NOT NULL DEFAULT 0,
  last_viewed_at TIMESTAMPTZ,
  notify_on_view BOOLEAN NOT NULL DEFAULT false,
  visible_sections JSONB NOT NULL DEFAULT '{"score":true,"documents":true,"assets":true,"staff":true,"requirements":true}',
  document_filter JSONB,
  entity_filter JSONB,
  created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
  updated_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
  deleted_at TIMESTAMPTZ
);

CREATE INDEX idx_portals_company_id ON shared_portals(company_id);
CREATE INDEX idx_portals_token ON shared_portals(token);
CREATE INDEX idx_portals_client_id ON shared_portals(client_id);

-- ─────────────────────────────────────────────────────────

CREATE TABLE portal_views (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  portal_id UUID NOT NULL REFERENCES shared_portals(id),
  company_id UUID NOT NULL REFERENCES companies(id),
  ip_address INET,
  user_agent TEXT,
  viewed_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE INDEX idx_portal_views_portal_id ON portal_views(portal_id);
CREATE INDEX idx_portal_views_viewed_at ON portal_views(viewed_at);
```

---

## Section M: Settings Module

### M.1 Settings Navigation

**URL:** `/settings`

Settings uses a two-column layout: left sidebar with sub-nav (200px), right content area.

**Sub-nav items:**
- Company Profile
- Team Members
- Notifications
- Security
- Billing & Plan
- Data & Export

---

### M.2 Company Profile Settings

**URL:** `/settings/company`

**Editable fields:**

| Field | Type | Validation |
|---|---|---|
| Company Name | text | 2–200 chars |
| Industry | select | Same options as onboarding |
| Company Size | select | Same options as onboarding |
| Phone | text | Max 50 chars |
| Website | url | Valid URL format |
| Timezone | select | IANA timezone list (for daily digest email timing) |
| Logo | image upload | PNG or JPG, max 2MB, min 200×200px |

**Save behavior:** inline save button appears when a field changes. Auto-save on blur is an option but explicit save is preferred for settings.

---

### M.3 Team Members Settings

**URL:** `/settings/team`

**Access:** Owner only (Managers cannot access Team settings)

**Current Members table:**

| Column | Notes |
|---|---|
| Name + Avatar | — |
| Email | — |
| Role | Badge: Owner / Manager / Staff |
| Status | Active / Invited / Suspended |
| Joined | Date |
| Actions | Edit Role · Suspend · Remove |

**Actions:**
- Edit Role: dropdown to change between Manager and Staff (cannot change Owner role)
- Suspend: sets user.status = 'suspended', user cannot log in but data is retained
- Remove: soft-deletes user. Cannot remove yourself. Cannot remove the last Owner.

**Invite Member:**
- Button: "Invite Team Member"
- Modal: Email + Role (Manager / Staff)
- System sends invite email (see Section T)
- Invited user appears in table with status "Invited"
- Invite expires after 7 days
- Resend invite option available

**Invite API:**
```
POST /settings/team/invite
{
  "email": "newuser@company.com",
  "role": "manager"
}
```

---

### M.4 Notification Preferences

**URL:** `/settings/notifications`

**Per-user settings (each user sets their own):**

| Setting | Type | Default | Description |
|---|---|---|---|
| Critical alerts | toggle | On | Immediate email for critical priority alerts |
| High priority alerts | toggle | On | Immediate email for high priority alerts |
| Daily digest email | toggle | On | Daily summary of Low/Medium alerts at 7 AM |
| Portal view notifications | toggle | Off | Email when a shared portal is opened |
| Weekly compliance report | toggle | Off | Weekly email with compliance score summary |
| Marketing & product updates | toggle | On | Occasional product news from Vendor First |

---

### M.5 Security Settings

**URL:** `/settings/security`

**Sections:**

**Change Password:**
- Fields: Current Password, New Password, Confirm New Password
- On success: all other active sessions are invalidated (refresh tokens revoked)
- All fields required, new password must meet strength requirements

**Active Sessions:**
- Table of all active refresh tokens
- Columns: Device (browser + OS from user agent), Location (IP-based), Last Active, Actions
- "Revoke" button on each non-current session
- "Sign out of all other devices" bulk action

**Two-Factor Authentication (Phase 2):**
- Placeholder section: "Coming soon — enable 2FA for extra security"

---

### M.6 Billing & Plan

**URL:** `/settings/billing`

**Current Plan section:**
- Plan name (Starter / Professional / Enterprise)
- Monthly/annual billing toggle
- Price displayed
- Renewal date
- Usage stats:
  - Users: 2 / 5 used
  - Clients: 12 / Unlimited
  - Documents: 147 / Unlimited

**Upgrade/Downgrade button → opens pricing modal**

**Payment Method section:**
- Current card: ••••  ••••  ••••  4242 (Visa) — expires 12/26
- "Update Payment Method" button

**Invoice History table:**
- Columns: Date | Amount | Plan | Status | Download PDF

**Cancel Subscription:**
- Bottom of page, small "Cancel subscription" link
- Multi-step confirmation with reason survey before cancellation

*Note: Billing integration uses Stripe. Stripe Customer Portal is embedded or linked for payment method management and invoice download.*

---

### M.7 Data & Export

**URL:** `/settings/data`

**Export options:**

| Export | Format | Contents |
|---|---|---|
| All Documents | CSV | All document records + current version metadata |
| All Assets | CSV | All asset records |
| All Staff | CSV | All staff records |
| All Clients | CSV | All client records |
| All Mappings | CSV | All mapping records with compliance status |
| Full Compliance Report | PDF | Snapshot of current compliance scores + mapping table |
| Activity Log | CSV | Last 90 days of activity |

Each export is generated as an async job. User receives an email with download link when ready (link expires in 24 hours).

**Account Deletion:**
- "Delete Account" button (danger zone, at bottom)
- Requires typing the company name to confirm
- Soft-deletes company and all records
- Cancels subscription
- Retains data for 90 days per data retention policy before permanent deletion

---

## Section N: Global Search

### N.1 Overview

**UI trigger:** Search bar in top navigation (center of nav bar)

**Keyboard shortcut:** `Cmd+K` (Mac) / `Ctrl+K` (Windows) — opens search instantly from anywhere

**Search is scoped to the user's company** — results never cross company boundaries.

---

### N.2 Search Behavior

- Debounce: 200ms
- Minimum query length: 2 characters
- Search runs on the server (not client-side filtering)
- Results grouped by entity type
- Maximum 5 results per entity type shown in dropdown

**Searchable fields:**

| Entity | Fields Searched |
|---|---|
| Documents | name, document_type, tags |
| Assets | name, registration_number, vin, manufacturer, model, tags |
| Staff | first_name, last_name, employee_id, email, tags |
| Clients | name, contact_name, contact_email, tags |
| Requirements | name, description, document_type |
| Alerts | title, message |

---

### N.3 Search Results Dropdown

```
─ Documents ─────────────────────────────
  [FileText] General Liability Insurance 2025   Active
  [FileText] Commercial Auto Insurance          Expiring

─ Assets ────────────────────────────────
  [Truck]    Fleet Bus #12                      Active

─ Staff ─────────────────────────────────
  [User]     John Martinez                      Driver

─ Clients ───────────────────────────────
  [Building] Acme School District               Active

  ↵ Press Enter to see all results for "{query}"
```

**Keyboard navigation:** Arrow keys to move, Enter to select, Escape to close

**Full results page:** `/search?q={query}` — shows all results across all entity types with pagination

---

### N.4 Search API Endpoint

```
GET /search?q={query}&limit=5
Authorization: Bearer {token}

Response:
{
  "success": true,
  "data": {
    "documents": [...],
    "assets": [...],
    "staff": [...],
    "clients": [...],
    "requirements": [...],
    "total": 23
  }
}
```

---

## Section O: Export & Reports

### O.1 Export Jobs

All exports that generate large files run as background jobs.

**Flow:**
1. User clicks export button
2. POST /exports (creates export_jobs record, enqueues job)
3. Response: `{ jobId, estimatedTime }` → show "Export in progress" toast
4. Job runs: queries data, generates file, uploads to S3
5. On completion: send email with download link, update job status
6. User can also see exports in `/settings/data` with download status

**Export job states:** `pending → processing → completed → failed`

---

### O.2 Compliance Report PDF

The compliance report PDF is the most important export. It is used for audits.

**Report contents:**
1. Cover page: Company name, logo, "Compliance Report as of {date}"
2. Executive Summary: Overall vendor score, count of clients/assets/staff
3. Score Summary Table: score by client, by asset, by staff
4. Detailed Mapping Table: every mapping with current status
5. Expiring Documents (next 90 days)
6. Missing Requirements
7. Appendix: Document version details

---

## Section P: API Standards

### P.1 Request/Response Format

**All requests:**
- Content-Type: `application/json`
- Authorization: `Bearer {accessToken}` (on all protected endpoints)
- Accept-Language: `en` (Phase 1 — English only)

**Success response envelope:**
```json
{
  "success": true,
  "data": { },
  "meta": {
    "total": 143,
    "page": 1,
    "limit": 25,
    "totalPages": 6
  }
}
```

`meta` is only present on paginated list endpoints.

**Error response envelope:**
```json
{
  "success": false,
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "Human-readable error message for display",
    "details": [
      {
        "field": "email",
        "code": "INVALID_EMAIL",
        "message": "Must be a valid email address"
      }
    ]
  }
}
```

---

### P.2 HTTP Status Codes

| Code | Usage |
|---|---|
| 200 | Successful GET, PATCH |
| 201 | Successful POST (resource created) |
| 204 | Successful DELETE (no response body) |
| 400 | Bad request — malformed JSON, missing required params |
| 401 | Unauthenticated — no token or expired token |
| 403 | Forbidden — authenticated but insufficient permission |
| 404 | Resource not found (or soft-deleted) |
| 409 | Conflict — duplicate unique field |
| 422 | Validation error — request is valid JSON but fails business rules |
| 429 | Rate limit exceeded |
| 500 | Internal server error |

---

### P.3 Pagination

All list endpoints support:
- `?page=1` — page number (default: 1)
- `?limit=25` — items per page (default: 25, max: 100)
- `?sort=name` — field to sort by
- `?order=asc` — asc or desc (default: desc for dates, asc for names)

---

### P.4 Filtering

Standard filter params:
- `?status=active` — filter by status
- `?search=query` — text search
- `?from=2025-01-01&to=2025-12-31` — date range
- Multiple values: `?status=active&status=expiring`

---

### P.5 RESTful URL Naming

| Pattern | Example |
|---|---|
| Collection | `GET /assets` |
| Single resource | `GET /assets/:id` |
| Nested collection | `GET /assets/:id/documents` |
| Action on resource | `PATCH /alerts/:id/resolve` |
| Bulk action | `POST /alerts/mark-all-read` |
| Non-REST action | `POST /mappings/evaluate-all` |

---

### P.6 Rate Limiting

| Endpoint Group | Limit |
|---|---|
| Auth endpoints (login, signup, forgot-password) | 10 req/min per IP |
| Resend verification / resend invite | 3 req/min per email |
| All other authenticated endpoints | 100 req/min per user |
| Public portal endpoints | 30 req/min per IP |
| File upload | 10 req/min per user |
| Search | 30 req/min per user |

Rate limit response includes headers:
- `X-RateLimit-Limit: 100`
- `X-RateLimit-Remaining: 73`
- `X-RateLimit-Reset: 1735689600`

---

## Section Q: Permissions & Security Model

### Q.1 Role Definitions

| Role | Value | Description |
|---|---|---|
| Owner | `owner` | Created at company signup. Full access to everything including billing and user management. Cannot be changed to another role. Only one Owner per company. |
| Manager | `manager` | Full operational access. Cannot manage billing, cannot remove Owner, cannot change their own role. |
| Staff | `staff` | Read-only access to documents and compliance scores. Cannot create, edit, or delete anything. |

---

### Q.2 Complete Permission Matrix

| Action | Owner | Manager | Staff |
|---|---|---|---|
| **Auth** | | | |
| Login / logout | ✅ | ✅ | ✅ |
| Change own password | ✅ | ✅ | ✅ |
| **Dashboard** | | | |
| View dashboard | ✅ | ✅ | ✅ |
| **Documents** | | | |
| View documents | ✅ | ✅ | ✅ |
| Upload document | ✅ | ✅ | ❌ |
| Upload new version | ✅ | ✅ | ❌ |
| Archive/restore document | ✅ | ✅ | ❌ |
| Delete document | ✅ | ✅ | ❌ |
| Download document | ✅ | ✅ | ✅ |
| **Assets** | | | |
| View assets | ✅ | ✅ | ✅ |
| Create/edit asset | ✅ | ✅ | ❌ |
| Archive asset | ✅ | ✅ | ❌ |
| **Staff** | | | |
| View staff | ✅ | ✅ | ✅ |
| Create/edit staff | ✅ | ✅ | ❌ |
| **Clients** | | | |
| View clients | ✅ | ✅ | ✅ |
| Create/edit client | ✅ | ✅ | ❌ |
| **Requirements** | | | |
| View requirements | ✅ | ✅ | ✅ |
| Create/edit requirement | ✅ | ✅ | ❌ |
| **Mappings** | | | |
| View mappings | ✅ | ✅ | ✅ |
| Create/edit mapping | ✅ | ✅ | ❌ |
| Delete mapping | ✅ | ✅ | ❌ |
| **Compliance** | | | |
| View compliance scores | ✅ | ✅ | ✅ |
| Trigger manual recalculation | ✅ | ✅ | ❌ |
| **Alerts** | | | |
| View alerts | ✅ | ✅ | ✅ |
| Mark alert as read/resolved | ✅ | ✅ | ❌ |
| **Portals** | | | |
| View portals | ✅ | ✅ | ✅ |
| Create portal | ✅ | ✅ | ❌ |
| Revoke portal | ✅ | ✅ | ❌ |
| **Settings** | | | |
| Company profile | ✅ | ✅ | ❌ |
| Team management | ✅ | ❌ | ❌ |
| Billing | ✅ | ❌ | ❌ |
| Own notification prefs | ✅ | ✅ | ✅ |
| Own security settings | ✅ | ✅ | ✅ |
| Export data | ✅ | ✅ | ❌ |
| **Audit** | | | |
| View audit trail | ✅ | ✅ | ❌ |

---

### Q.3 Security Implementation Requirements

| Requirement | Implementation |
|---|---|
| Password minimum | 12 characters |
| Password complexity | At least 1 uppercase, 1 lowercase, 1 digit, 1 special character |
| Password hashing | bcrypt with cost factor 12 |
| Password reset | Token-based, 1-hour expiry, single-use, invalidates existing sessions |
| Access token | JWT (HS256), 15-minute expiry, stored in memory only (never localStorage) |
| Refresh token | 64-byte random hex, stored HTTP-only cookie, 7-day expiry, rotated on each use |
| Session timeout | 12 hours from last API activity |
| Portal token | 96-char hex string (48 random bytes), globally unique |
| Bcrypt salt rounds | 12 |
| HTTPS | Enforced — no HTTP in production. HSTS header required. |
| Multi-tenancy | `company_id` filter applied at repository layer, not just controller |
| File access | Pre-signed S3 URLs with 15-minute expiry, never public S3 URLs |
| SQL injection | Prisma ORM with parameterized queries — never raw string concatenation |
| XSS prevention | Input sanitization + CSP headers |
| CSRF | SameSite cookie attribute on refresh token |
| Rate limiting | Redis-based sliding window |

---

## Section R: Activity Logging Framework

### R.1 What Gets Logged

Every user action that creates, modifies, or deletes a record must produce an activity log entry. System-generated actions (background jobs) also produce entries with `actor_type = 'system'`.

**Complete list of logged actions:**

| Entity | Actions |
|---|---|
| Company | profile_updated |
| User | invited, joined, role_changed, suspended, removed, password_changed |
| Document | uploaded, version_uploaded, archived, restored, deleted |
| Asset | created, updated, archived, status_changed, deleted |
| Staff | created, updated, status_changed, deleted |
| Client | created, updated, status_changed, deleted |
| Requirement | created, updated, deactivated, deleted |
| Mapping | created, updated, deleted, bulk_created |
| Compliance Score | recalculated (system only) |
| Alert | created (system), read, resolved, auto_resolved (system) |
| Portal | created, updated, revoked, viewed (system) |
| Export | requested, completed, downloaded |

---

### R.2 Activity Log DB Table

```sql
CREATE TABLE activity_log (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  company_id UUID NOT NULL REFERENCES companies(id),
  actor_type VARCHAR(10) NOT NULL DEFAULT 'user' CHECK (actor_type IN ('user','system')),
  actor_id UUID REFERENCES users(id),
  actor_name VARCHAR(200) NOT NULL,
  action VARCHAR(50) NOT NULL,
  entity_type VARCHAR(50) NOT NULL,
  entity_id UUID,
  entity_name VARCHAR(200),
  description TEXT NOT NULL,
  metadata JSONB DEFAULT '{}',
  ip_address INET,
  created_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE INDEX idx_activity_company_id ON activity_log(company_id);
CREATE INDEX idx_activity_entity ON activity_log(entity_type, entity_id);
CREATE INDEX idx_activity_actor ON activity_log(actor_id);
CREATE INDEX idx_activity_created_at ON activity_log(company_id, created_at DESC);
```

---

### R.3 Activity Description Templates

All descriptions use past tense. `{actor}` = actor_name. `{name}` = entity_name.

| Action | Template |
|---|---|
| Document uploaded | `{actor} uploaded {name}` |
| Version uploaded | `{actor} uploaded a new version of {name} (v{N})` |
| Document archived | `{actor} archived {name}` |
| Document restored | `{actor} restored {name}` |
| Asset created | `{actor} added asset {name}` |
| Asset updated | `{actor} updated {name}` |
| Asset status changed | `{actor} changed {name} status to {status}` |
| Staff created | `{actor} added staff member {name}` |
| Client created | `{actor} added client {name}` |
| Requirement created | `{actor} created requirement {name}` |
| Mapping created | `{actor} mapped {document_name} to requirement {requirement_name} for {entity_name}` |
| Mapping bulk created | `{actor} created {N} mappings for requirement {requirement_name}` |
| Alert resolved | `{actor} resolved alert: {alert_title}` |
| Alert auto-resolved | `System auto-resolved alert: {alert_title}` |
| Portal created | `{actor} created shared portal {name}` |
| Portal revoked | `{actor} revoked shared portal {name}` |
| Portal viewed | `Shared portal {name} was viewed` |
| Compliance recalculated | `System recalculated compliance score for {entity_name}: {old_score}% → {new_score}%` |
| User invited | `{actor} invited {email} as {role}` |
| User role changed | `{actor} changed {name}'s role from {old_role} to {new_role}` |

---

## Section S: Audit Trail System

### S.1 Audit vs Activity Log

The activity log is for human display. The audit trail is for compliance and legal purposes.

| Feature | Activity Log | Audit Trail |
|---|---|---|
| Purpose | User-facing history feed | Legal/compliance immutable record |
| Format | Human sentence | Structured JSON diff (old + new values) |
| Deletable | No | No — enforced by DB permissions |
| Editable | No | No — enforced by DB permissions |
| Viewable by | All roles (Owner, Manager) | Owner only |
| Retention | 7 years | 7 years minimum |
| Written by | Application code | Database trigger (recommended) OR application code |

---

### S.2 Audit Trail DB Table

```sql
CREATE TABLE audit_trail (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  company_id UUID NOT NULL,
  table_name VARCHAR(100) NOT NULL,
  record_id UUID NOT NULL,
  action VARCHAR(10) NOT NULL CHECK (action IN ('INSERT','UPDATE','DELETE')),
  old_value JSONB,
  new_value JSONB,
  changed_fields TEXT[],
  changed_by_user_id UUID,
  changed_by_name VARCHAR(200),
  changed_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
  ip_address INET,
  user_agent TEXT,
  session_id VARCHAR(200)
);

-- IMMUTABILITY: Grant INSERT only — no UPDATE or DELETE
REVOKE UPDATE, DELETE ON audit_trail FROM application_role;
GRANT INSERT, SELECT ON audit_trail TO application_role;

CREATE INDEX idx_audit_company ON audit_trail(company_id, changed_at DESC);
CREATE INDEX idx_audit_record ON audit_trail(table_name, record_id);
CREATE INDEX idx_audit_user ON audit_trail(changed_by_user_id);
CREATE INDEX idx_audit_changed_at ON audit_trail(changed_at);
```

---

### S.3 What Gets Audited

Every table mutation in these tables must generate an audit record:
- companies, users, documents, document_versions, assets, staff, clients, requirements, requirement_mappings, shared_portals

Fields excluded from audit (not sensitive):
- `updated_at` (always changes with any update, noise)
- `last_evaluated_at` (system field, not user-driven)

---

## Section T: Email Templates

### T.1 Welcome / Verification Email

**Trigger:** Immediately after signup  
**Subject:** `Verify your Vendor First account`

```
Hi {first_name},

Welcome to Vendor First! You're one step away from having 
your compliance fully under control.

Click the button below to verify your email address:

  [ Verify Email Address ]
  (link: https://app.vendorfirst.com/verify-email?token={token})

This link expires in 24 hours.

If you didn't create this account, you can safely ignore this email.

— The Vendor First Team
```

---

### T.2 Password Reset Email

**Trigger:** Forgot password request  
**Subject:** `Reset your Vendor First password`

```
Hi {first_name},

We received a request to reset the password for your account 
({email}).

Click the button below to create a new password:

  [ Reset Password ]
  (link: https://app.vendorfirst.com/reset-password?token={token})

This link expires in 1 hour and can only be used once.

If you didn't request this, no action is needed — your password 
is unchanged.

— The Vendor First Team
```

---

### T.3 Team Invite Email

**Trigger:** Owner invites a new team member  
**Subject:** `{inviter_name} invited you to join {company_name} on Vendor First`

```
Hi,

{inviter_name} has invited you to join {company_name} 
on Vendor First as a {role}.

Vendor First helps {company_name} manage compliance documents 
and track expiry dates across all their clients.

Click below to accept the invitation and create your account:

  [ Accept Invitation ]
  (link: https://app.vendorfirst.com/accept-invite?token={token})

This invitation expires in 7 days.

If you weren't expecting this, you can safely ignore this email.

— The Vendor First Team
```

---

### T.4 High Priority Alert Email

**Trigger:** Alert created with priority = 'high' or 'critical'  
**Subject:** `[{PRIORITY}] {alert_title} — Action Required`

```
Hi {first_name},

A compliance alert requires your attention:

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

{priority badge} {alert_title}

{alert_message}

Related: {entity_type} — {entity_name}
Date: {trigger_date}

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

  [ View Alert ]
  (link: https://app.vendorfirst.com/alerts/{alert_id})

Your current compliance score: {vendor_score}%

If you have already resolved this issue, the alert will 
automatically close.

— Vendor First Alert System
```

---

### T.5 Daily Digest Email

**Trigger:** Daily job at 7 AM, only sent when there are unresolved alerts  
**Subject:** `Compliance Digest — {N} alerts need attention · {company_name}`

```
Hi {first_name},

Here's your daily compliance summary for {company_name}:

COMPLIANCE SCORE
  Overall: {vendor_score}%  [{status color indicator}]

ALERTS SUMMARY
  🔴 Critical:  {critical_count}
  🟠 High:      {high_count}
  🟡 Medium:    {medium_count}
  ⚪ Low:       {low_count}

TOP ALERTS
  {for each of top 5 alerts by priority:}
  [{priority}] {alert_title}
              {entity_name} · {trigger_date}

EXPIRING SOON (next 14 days)
  {for each expiring document:}
  {document_name} — expires {expiry_date} ({N} days)

  [ View All Alerts ]
  (link: https://app.vendorfirst.com/alerts)

To change your notification preferences:
https://app.vendorfirst.com/settings/notifications

— Vendor First
```

---

### T.6 Portal Share Email

**Trigger:** User clicks "Share via Email" on a portal  
**Subject:** `{company_name} shared their compliance portal with you`

```
Hi {recipient_name},

{sender_name} from {company_name} has shared a 
compliance portal with you via Vendor First.

You can view {company_name}'s current compliance 
status by clicking the link below:

  [ View Compliance Portal ]
  (link: https://app.vendorfirst.com/portal/{token})

{if expires_at:}
This link is valid until {expires_at}.
{endif}

{if password_protected:}
This portal is password protected. 
Password: {password}  ← only shown for email share, never stored plaintext
{endif}

What you'll see:
- Current compliance score
- Document status
- Expiry dates

Powered by Vendor First — the compliance platform for multi-client vendors.
```

---

### T.7 Export Ready Email

**Trigger:** Export job completes  
**Subject:** `Your export is ready — {export_type}`

```
Hi {first_name},

Your {export_type} export is ready for download.

  [ Download Export ]
  (link: {signed_s3_url})

This download link expires in 24 hours.

File: {filename}
Records: {record_count}
Generated: {created_at}

— Vendor First
```

---

## Section U: Error Handling & Error Codes

### U.1 Complete Error Code Reference

**Authentication errors:**

| Code | HTTP | Message |
|---|---|---|
| `INVALID_CREDENTIALS` | 401 | Invalid email or password |
| `ACCOUNT_NOT_VERIFIED` | 403 | Please verify your email address before logging in |
| `ACCOUNT_SUSPENDED` | 403 | Your account has been suspended. Contact your account owner. |
| `TOKEN_EXPIRED` | 401 | Your session has expired. Please log in again. |
| `TOKEN_INVALID` | 401 | Invalid authentication token |
| `REFRESH_TOKEN_INVALID` | 401 | Session expired — please log in again |
| `RATE_LIMIT_EXCEEDED` | 429 | Too many attempts. Try again in {N} minutes. |
| `ACCOUNT_LOCKED` | 429 | Account temporarily locked due to too many failed attempts |

**Authorization errors:**

| Code | HTTP | Message |
|---|---|---|
| `INSUFFICIENT_PERMISSIONS` | 403 | You do not have permission to perform this action |
| `OWNER_ONLY` | 403 | This action requires Owner role |
| `WRONG_COMPANY` | 403 | Access denied |

**Validation errors:**

| Code | HTTP | Message |
|---|---|---|
| `VALIDATION_ERROR` | 422 | One or more fields are invalid (details in `error.details`) |
| `REQUIRED_FIELD_MISSING` | 422 | {field} is required |
| `INVALID_EMAIL` | 422 | Must be a valid email address |
| `INVALID_PASSWORD_STRENGTH` | 422 | Password must be at least 12 characters with uppercase, lowercase, number, and special character |
| `PASSWORDS_DO_NOT_MATCH` | 422 | Passwords do not match |
| `INVALID_DATE` | 422 | {field} must be a valid date |
| `DATE_IN_PAST` | 422 | {field} cannot be a past date |
| `DATE_IN_FUTURE` | 422 | {field} cannot be a future date |
| `INVALID_FILE_TYPE` | 422 | File type not allowed. Allowed: PDF, DOCX, PNG, JPG, JPEG |
| `FILE_TOO_LARGE` | 422 | File size exceeds 50MB limit |
| `INVALID_VIN_LENGTH` | 422 | VIN must be exactly 17 characters |

**Conflict errors:**

| Code | HTTP | Message |
|---|---|---|
| `EMAIL_ALREADY_EXISTS` | 409 | An account with this email already exists |
| `EMPLOYEE_ID_TAKEN` | 409 | This employee ID is already in use |
| `CLIENT_NAME_TAKEN` | 409 | A client with this name already exists |
| `MAPPING_ALREADY_EXISTS` | 409 | A mapping already exists for this entity and requirement |
| `COMPANY_NAME_TAKEN` | 409 | This company name is already registered |

**Not found errors:**

| Code | HTTP | Message |
|---|---|---|
| `NOT_FOUND` | 404 | The requested resource was not found |
| `DOCUMENT_NOT_FOUND` | 404 | Document not found |
| `ASSET_NOT_FOUND` | 404 | Asset not found |
| `STAFF_NOT_FOUND` | 404 | Staff member not found |
| `CLIENT_NOT_FOUND` | 404 | Client not found |
| `PORTAL_NOT_FOUND` | 404 | Portal not found or has been removed |
| `PORTAL_EXPIRED` | 410 | This portal link has expired |
| `PORTAL_REVOKED` | 410 | This portal has been deactivated |
| `PORTAL_MAX_VIEWS` | 410 | This portal has reached its view limit |

**Business rule errors:**

| Code | HTTP | Message |
|---|---|---|
| `CANNOT_DELETE_LAST_OWNER` | 422 | Cannot remove the last owner of the company |
| `CANNOT_CHANGE_OWNER_ROLE` | 422 | The Owner role cannot be changed |
| `CANNOT_REMOVE_SELF` | 422 | You cannot remove your own account |
| `DOCUMENT_ARCHIVED` | 422 | This document is archived and cannot be mapped |
| `ASSET_SOLD_OR_SCRAPPED` | 422 | This asset has been sold or scrapped and cannot be mapped |
| `INVALID_STATUS_TRANSITION` | 422 | Invalid status transition for this entity |
| `INVITE_EXPIRED` | 410 | This invitation has expired. Request a new one. |
| `INVITE_ALREADY_USED` | 409 | This invitation has already been accepted |
| `VERIFICATION_TOKEN_EXPIRED` | 410 | Verification link expired. Request a new one. |
| `RESET_TOKEN_EXPIRED` | 410 | Password reset link has expired. Request a new one. |

**Server errors:**

| Code | HTTP | Message |
|---|---|---|
| `INTERNAL_ERROR` | 500 | Something went wrong. Our team has been notified. |
| `UPLOAD_FAILED` | 500 | File upload failed. Please try again. |
| `JOB_FAILED` | 500 | Background processing failed. Please try again. |

---

### U.2 Frontend Error Handling Rules

1. **401 errors:** Attempt silent token refresh. If refresh fails → redirect to login.
2. **403 errors:** Show "You don't have permission" message inline. Do not redirect.
3. **422 errors:** Show field-level errors inline below each field. Never use toasts for validation.
4. **409 errors:** Show inline error on the relevant field.
5. **404 errors:** Show a full-page 404 component with "Go back" link.
6. **500 errors:** Show error toast: "Something went wrong. Please try again." Log to Sentry.
7. **Network errors (no response):** Show "Connection lost. Please check your internet." toast.

---

## Section V: Background Jobs & Queue System

### V.1 Queue Architecture

**Queue system:** BullMQ with Redis  
**Retry policy:** All jobs retry up to 3 times with exponential backoff (1s, 5s, 30s)  
**Dead letter:** Failed jobs after 3 retries move to DLQ — alert sent to engineering team  
**Concurrency:** Each queue has its own worker pool

---

### V.2 Queue Definitions

| Queue Name | Purpose | Concurrency | Priority |
|---|---|---|---|
| `compliance-recalc` | Recalculate compliance scores | 5 workers | Normal |
| `alert-engine` | Generate and schedule alerts | 3 workers | High |
| `notification-delivery` | Send emails | 10 workers | Normal |
| `document-processing` | Virus scan + metadata | 3 workers | High |
| `audit-trail` | Write audit records | 5 workers | Low |
| `export-jobs` | Generate export files | 2 workers | Low |
| `portal-tracking` | Log portal views | 5 workers | Low |

---

### V.3 Job Specifications

**compliance-recalc job:**
```typescript
interface ComplianceRecalcJob {
  companyId: string;
  scope: 'vendor' | 'client' | 'asset' | 'staff' | 'requirement';
  entityId?: string;
  triggeredBy: 'mapping_created' | 'mapping_updated' | 'mapping_deleted' 
             | 'document_version_uploaded' | 'document_archived' 
             | 'document_restored' | 'manual' | 'scheduled';
  mappingId?: string;
}
```

**alert-engine job:**
```typescript
interface AlertEngineJob {
  type: 'daily_scan' | 'mapping_change' | 'score_change';
  companyId: string;
  entityId?: string;
  triggeredBy?: string;
}
```

**document-processing job:**
```typescript
interface DocumentProcessingJob {
  documentVersionId: string;
  companyId: string;
  s3Key: string;
  fileType: string;
}
```

Steps:
1. Scan file for viruses using ClamAV or external scanning service
2. If infected: set `virus_scan_status = 'infected'`, notify user, do NOT make available
3. If clean: set `virus_scan_status = 'clean'`, make file accessible
4. Extract metadata: file dimensions for images, page count for PDFs (store in metadata JSONB)

---

### V.4 Scheduled Jobs (Cron)

| Job | Schedule (UTC) | Purpose |
|---|---|---|
| Daily alert scan | `0 6 * * *` (6 AM UTC) | Check all document expiry dates, create alerts |
| Daily digest | `0 7 * * *` (7 AM UTC) | Send daily digest emails |
| Compliance snapshot | `0 0 * * *` (midnight UTC) | Snapshot all scores to history table |
| Portal expiry check | `0 6 * * *` (6 AM UTC) | Mark expired portals as 'expired' |
| Invite expiry | `0 6 * * *` (6 AM UTC) | Mark 7-day-old invites as expired |
| Weekly report | `0 8 * * 1` (8 AM UTC, Monday) | Send weekly compliance reports to opted-in users |

---

## Section W: Analytics & Event Tracking

### W.1 Tool

Phase 1: **PostHog** (self-hosted or cloud). All events are sent server-side from the NestJS backend (not client-side) to prevent ad-blockers from affecting data quality.

---

### W.2 Event Reference

All events use snake_case naming with a noun_verb pattern.

**Auth events:**

| Event | Properties |
|---|---|
| `user_signed_up` | company_id, plan, industry, company_size |
| `user_logged_in` | user_id, company_id, role |
| `user_logged_out` | user_id |
| `password_reset_requested` | — |
| `password_reset_completed` | — |
| `email_verified` | company_id |

**Onboarding events:**

| Event | Properties |
|---|---|
| `onboarding_started` | company_id |
| `onboarding_step_completed` | company_id, step_number, step_name |
| `onboarding_completed` | company_id, time_to_complete_seconds |
| `onboarding_skipped` | company_id, skipped_at_step |

**Document events:**

| Event | Properties |
|---|---|
| `document_uploaded` | company_id, document_id, owner_type, file_type, has_expiry_date |
| `document_version_uploaded` | company_id, document_id, version_number, file_type |
| `document_archived` | company_id, document_id |
| `document_downloaded` | company_id, document_id |

**Mapping events:**

| Event | Properties |
|---|---|
| `mapping_created` | company_id, mapping_id, entity_type, initial_status |
| `mapping_bulk_created` | company_id, count, entity_type, requirement_id |
| `mapping_wizard_started` | company_id |
| `mapping_wizard_completed` | company_id, time_to_complete_seconds |
| `mapping_wizard_abandoned` | company_id, abandoned_at_step |

**Portal events:**

| Event | Properties |
|---|---|
| `portal_created` | company_id, portal_type, has_password, has_expiry |
| `portal_viewed` | company_id, portal_type, is_unique_viewer (first view?) |
| `portal_revoked` | company_id |
| `portal_link_copied` | company_id |

**Compliance events:**

| Event | Properties |
|---|---|
| `compliance_score_calculated` | company_id, score, status, scope |
| `score_dropped_below_threshold` | company_id, client_id, old_score, new_score, threshold |
| `first_green_score_achieved` | company_id, days_since_signup |

**Alert events:**

| Event | Properties |
|---|---|
| `alert_created` | company_id, alert_type, priority |
| `alert_resolved_by_user` | company_id, alert_id, priority, days_open |
| `alert_auto_resolved` | company_id, alert_id, alert_type |

---

## Section X: Testing Strategy

### X.1 Testing Layers

| Layer | Tool | Coverage Target |
|---|---|---|
| Unit tests | Jest | Business logic, utility functions |
| Integration tests | Jest + Supertest | API endpoints, DB operations |
| E2E tests | Playwright | Critical user flows |
| Load tests | k6 | Performance benchmarks |

---

### X.2 Unit Test Requirements

All of these must have 100% unit test coverage:

- Compliance status evaluation algorithm (all 5 rules, all edge cases)
- Score calculation formula (all status weights, rounding)
- Alert deduplication logic
- Token generation utilities
- Date calculation utilities (expiry window checks)
- Password strength validation
- File type validation

**Example unit test cases for compliance evaluation:**

```typescript
describe('ComplianceEvaluator', () => {
  it('returns missing when no document version exists')
  it('returns missing when document is archived')
  it('returns missing when document has no current version')
  it('returns missing when document requires expiry but has none')
  it('returns expired when expiry date is yesterday')
  it('returns expired when expiry date is in the past beyond grace period')
  it('returns expiring when expiry date is exactly 30 days from now')
  it('returns expiring when expiry date is tomorrow')
  it('returns compliant when expiry date is 31 days from now')
  it('returns compliant when expiry date is null and requirement does not require expiry')
  it('returns expired correctly with grace_period_days = 5')
  it('handles timezone correctly for expiry date comparison')
})
```

---

### X.3 Integration Test Requirements

Every API endpoint must have integration tests covering:
- Successful response (happy path)
- Authentication required (401 when no token)
- Authorization (403 when wrong role)
- Not found (404 when record doesn't exist)
- Validation errors (422 with field details)
- Cross-company isolation (cannot access another company's data)

**Cross-company isolation test pattern:**
```typescript
it('cannot access another company\'s asset', async () => {
  const response = await request(app)
    .get(`/assets/${otherCompanyAsset.id}`)
    .set('Authorization', `Bearer ${company1UserToken}`)
  
  expect(response.status).toBe(404) // Must be 404, not 403 (don't leak existence)
})
```

---

### X.4 E2E Test Scenarios (Playwright)

**Critical paths — must always pass before deployment:**

1. **Signup → Verify → Onboard → First compliance score**
   - Sign up → receive verification email → click link → complete onboarding wizard → verify compliance score appears

2. **Upload document → Map to requirement → Verify score improves**
   - Start with a missing mapping → upload document → run mapping wizard → verify status changes to Compliant → verify score increases

3. **Alert lifecycle**
   - Set document expiry to tomorrow → run alert engine → verify alert appears in UI → upload new version → verify alert auto-resolves

4. **Shared portal**
   - Create portal → copy link → open in incognito → verify content loads → verify view count increments

5. **Login → Session expiry → Re-login**
   - Login → expire access token manually → make API call → verify silent refresh → verify user stays logged in

---

### X.5 Test Data Strategy

**Test fixtures defined in:** `/test/fixtures/`

Each test suite creates its own isolated company with:
- 1 Owner user
- 2 Manager users
- 1 Staff user
- 5 sample assets
- 5 sample staff members
- 3 clients
- 10 requirements
- Mix of compliant/expiring/expired/missing mappings

Tests clean up after themselves using `afterEach` hooks. No shared state between test suites.

---

## Section Y: DevOps, Deployment & Environment

### Y.1 Environment Variables

**Backend (.env):**

| Variable | Required | Description |
|---|---|---|
| `DATABASE_URL` | Yes | PostgreSQL connection string |
| `REDIS_URL` | Yes | Redis connection string |
| `JWT_SECRET` | Yes | Secret for signing access tokens (min 64 chars) |
| `REFRESH_TOKEN_SECRET` | Yes | Secret for refresh token signing (min 64 chars) |
| `AWS_ACCESS_KEY_ID` | Yes | AWS credentials |
| `AWS_SECRET_ACCESS_KEY` | Yes | AWS credentials |
| `AWS_REGION` | Yes | e.g., `us-east-1` |
| `AWS_S3_BUCKET` | Yes | S3 bucket name |
| `SENDGRID_API_KEY` | Yes | Or `RESEND_API_KEY` |
| `EMAIL_FROM` | Yes | `noreply@vendorfirst.com` |
| `APP_URL` | Yes | `https://app.vendorfirst.com` |
| `FRONTEND_URL` | Yes | `https://app.vendorfirst.com` |
| `PORT` | No | Backend server port (default: 3001) |
| `NODE_ENV` | Yes | `development` / `staging` / `production` |
| `STRIPE_SECRET_KEY` | Yes | Stripe API key |
| `STRIPE_WEBHOOK_SECRET` | Yes | Stripe webhook signing secret |
| `POSTHOG_API_KEY` | No | Analytics (skip in development) |
| `SENTRY_DSN` | No | Error tracking (skip in development) |
| `CORS_ORIGIN` | Yes | Allowed origins (comma-separated) |
| `BCRYPT_ROUNDS` | No | Default: 12 |
| `VIRUS_SCAN_API_KEY` | No | External virus scanning service API key |

**Frontend (.env.local):**

| Variable | Description |
|---|---|
| `NEXT_PUBLIC_API_URL` | Backend URL: `https://api.vendorfirst.com` |
| `NEXT_PUBLIC_APP_URL` | Frontend URL: `https://app.vendorfirst.com` |
| `NEXT_PUBLIC_POSTHOG_KEY` | PostHog key (client-side events only) |
| `NEXT_PUBLIC_STRIPE_PUBLISHABLE_KEY` | Stripe publishable key |

---

### Y.2 Environments

| Environment | Domain | Branch | Database |
|---|---|---|---|
| Development | localhost:3000 | any feature branch | Local PostgreSQL |
| Staging | staging.vendorfirst.com | `main` | AWS RDS (staging) |
| Production | app.vendorfirst.com | `release/*` tags | AWS RDS (production) |

---

### Y.3 CI/CD Pipeline

**Tool:** GitHub Actions

**On every pull request:**
1. Lint (ESLint + Prettier check)
2. Type check (TypeScript `tsc --noEmit`)
3. Unit tests (`jest --testPathPattern=.spec.`)
4. Integration tests (`jest --testPathPattern=.integration.`)
5. Build check (`next build` + `nest build`)

**On merge to `main`:**
1. All PR checks above
2. Deploy to Staging (auto)
3. Run E2E tests against Staging (Playwright)
4. Notify Slack on success/failure

**On release tag (`v*`):**
1. Deploy to Production
2. Run smoke tests
3. Notify Slack

---

### Y.4 Database Migration Strategy

**Tool:** Prisma Migrate

**Rules:**
- Every schema change requires a migration file
- Migration files are committed to the repository
- Migrations run automatically on deploy (before app starts)
- **Never modify an existing migration file** — create a new one
- All migrations must be reversible (include down migration in comments)
- Production migrations run in a maintenance window for large tables

**Migration naming:** `YYYYMMDDHHMMSS_describe_change.sql`

---

### Y.5 Infrastructure

| Service | AWS Resource | Spec |
|---|---|---|
| Backend API | ECS Fargate | 0.5 vCPU, 1GB RAM — auto-scales to 4 instances |
| Frontend | Vercel | Auto-scaling included |
| Database | RDS PostgreSQL | db.t3.small (staging), db.t3.medium (prod) |
| Redis | ElastiCache | cache.t3.micro |
| File Storage | S3 | Standard storage class |
| Email | SES or Resend | — |
| CDN | CloudFront | For S3 public assets (logo, etc.) |

---

### Y.6 Monitoring & Alerting

**Error tracking:** Sentry — all unhandled backend exceptions + frontend JS errors  
**Uptime:** Better Uptime or UptimeRobot — check `/health` endpoint every 60 seconds  
**Performance:** AWS CloudWatch for ECS metrics, RDS metrics  
**Logs:** CloudWatch Logs, retained 30 days (staging) / 90 days (production)

**Health check endpoint:**
```
GET /health

Response (200):
{
  "status": "ok",
  "database": "connected",
  "redis": "connected",
  "timestamp": "2025-01-15T10:30:00Z",
  "version": "1.2.3"
}
```

Engineering team is alerted (Slack + PagerDuty) when:
- Uptime check fails 2 consecutive checks
- Error rate exceeds 1% in a 5-minute window
- Database CPU > 80% for 10 minutes
- Queue depth exceeds 1000 jobs

---

## Section Z: MVP Acceptance Criteria

### Z.1 Authentication & Accounts

- [ ] User can sign up with email, password, and company name
- [ ] Password must be minimum 12 characters with complexity requirements
- [ ] Verification email sent immediately on signup
- [ ] User cannot log in before verifying email
- [ ] Email verification link expires after 24 hours
- [ ] Resend verification link available, rate-limited to 3/hour per email
- [ ] Login returns JWT access token (15 min) and sets HTTP-only refresh cookie
- [ ] Silent token refresh works (user stays logged in without interruption)
- [ ] Session expires after 12 hours of inactivity
- [ ] Forgot password flow sends reset email within 1 minute
- [ ] Password reset link expires after 1 hour
- [ ] Resetting password invalidates all other active sessions
- [ ] 5 failed login attempts within 15 minutes triggers 15-minute lockout
- [ ] Logout invalidates refresh token on server

### Z.2 Onboarding

- [ ] New users see onboarding wizard after email verification
- [ ] Wizard progress is saved — users can return and resume
- [ ] Wizard can be skipped entirely after step 1
- [ ] Dashboard shows onboarding checklist if wizard not completed
- [ ] Onboarding checklist disappears once all steps complete

### Z.3 Dashboard

- [ ] Dashboard loads in under 2 seconds
- [ ] Vendor compliance score displayed correctly with color coding
- [ ] Client, Asset, and Staff sub-scores displayed
- [ ] Expiring Soon panel shows documents expiring in next 30 days
- [ ] Recent Alerts panel shows top 5 unresolved alerts
- [ ] Recent Activity feed shows last 10 actions
- [ ] Quick actions open correct modals
- [ ] Data refreshes every 60 seconds

### Z.4 Documents

- [ ] Upload PDF, DOCX, PNG, JPG, JPEG — max 50MB
- [ ] File type validated client-side before upload starts
- [ ] File size validated client-side before upload starts
- [ ] Upload goes directly to S3 via pre-signed URL (backend not in upload path)
- [ ] Virus scan runs on every upload
- [ ] Infected files are rejected and user is notified
- [ ] Expiry date and issue date can be set on upload
- [ ] Document type is free-text with autocomplete suggestions
- [ ] Document owner (Company/Asset/Staff) is set at creation and cannot change
- [ ] Uploading a new version creates a new document_version record
- [ ] Old versions are retained and downloadable
- [ ] Archiving a document triggers mapping re-evaluation
- [ ] Restoring a document triggers mapping re-evaluation
- [ ] Download via signed URL (15-minute expiry)

### Z.5 Assets

- [ ] All 8 asset types selectable
- [ ] Registration number and VIN validated for format
- [ ] Year validated within acceptable range
- [ ] Asset soft-deleted (never hard deleted)
- [ ] Asset status transitions validated (e.g., cannot un-sell a sold asset)
- [ ] All 6 tabs on Asset Details work correctly
- [ ] Compliance tab shows real-time score + all mappings

### Z.6 Staff

- [ ] All role and employment type options available
- [ ] Employee ID unique within company (enforced)
- [ ] Email unique within company (enforced)
- [ ] Staff soft-deleted (never hard deleted)
- [ ] All 6 tabs on Staff Details work correctly

### Z.7 Clients

- [ ] Compliance threshold configurable per client (50–100)
- [ ] Client name unique within company
- [ ] All 8 tabs on Client Details work correctly
- [ ] Compliance tab shows per-entity breakdown

### Z.8 Requirements

- [ ] All 4 requirement types supported
- [ ] client_specific type requires a client to be selected
- [ ] applies_to_asset_types and applies_to_staff_roles work correctly for scoping
- [ ] Grace period applied correctly in evaluation engine
- [ ] Requirement coverage % calculated and displayed correctly

### Z.9 Mapping Engine

- [ ] Mapping Wizard guides through all 5 steps correctly
- [ ] Step 4 correctly evaluates proposed mapping before creation
- [ ] Bulk mapping creates correct number of records
- [ ] Duplicate mapping detected and handled with user choice
- [ ] Compliance evaluation runs immediately after mapping creation
- [ ] Mapping deletion triggers compliance recalculation
- [ ] Document version update automatically reflects in all mappings

### Z.10 Compliance Scoring

- [ ] Vendor score calculated correctly from all mappings
- [ ] Client scores calculated correctly per client
- [ ] Asset scores calculated correctly per asset
- [ ] Staff scores calculated correctly per staff member
- [ ] Score updates within 30 seconds of any mapping change
- [ ] Score history snapshot taken daily
- [ ] Trend charts available for 7d / 30d / 90d / 12m
- [ ] Manual recalculation triggers full rebuild
- [ ] Score color reflects correct threshold (green/yellow/red)

### Z.11 Alerts

- [ ] Alerts generated at 90/60/30/14/7/1/0 days before expiry
- [ ] No duplicate alerts for same document + warning window
- [ ] Bell icon shows correct unread count
- [ ] Critical alerts show red badge on bell icon
- [ ] Alert Center shows all alerts with correct filters
- [ ] High/Critical alerts trigger immediate email (within 5 minutes)
- [ ] Daily digest email sent at 7 AM with correct content
- [ ] Alerts auto-resolve when compliance is restored
- [ ] Manual resolve works with optional note

### Z.12 Shared Portal

- [ ] Portal token is minimum 64 characters, cryptographically random
- [ ] Public portal accessible without login
- [ ] Expired portal shows correct message
- [ ] Revoked portal shows correct message
- [ ] Max views limit enforced
- [ ] Password protection gate works correctly (5 failed attempts → lockout)
- [ ] View count increments on every successful load
- [ ] View tracking logs IP and user agent
- [ ] Notify on view sends email when enabled
- [ ] Portal content reflects selected sections and filters
- [ ] Vendor can revoke any portal instantly

### Z.13 Settings

- [ ] Company profile editable by Owner and Manager
- [ ] Team invite flow works end-to-end
- [ ] Invite expires after 7 days
- [ ] Role changes reflected immediately
- [ ] User suspension prevents login
- [ ] Cannot remove last Owner
- [ ] Cannot remove self
- [ ] Notification preferences saved per user
- [ ] Password change invalidates other sessions

### Z.14 Security

- [ ] All endpoints require authentication (except /portal/:token and /auth/*)
- [ ] All queries filter by company_id — cross-company isolation verified
- [ ] Passwords hashed with bcrypt (verified by checking hash format)
- [ ] HTTPS enforced (no HTTP in production)
- [ ] Signed S3 URLs used — no public S3 URLs
- [ ] Audit trail written for all mutations
- [ ] Audit trail records cannot be deleted or updated
- [ ] Role-based permissions enforced on every endpoint

### Z.15 Performance

- [ ] Dashboard loads in < 2 seconds (measured on staging with 1000 records)
- [ ] File upload completes in < 5 seconds for a 10MB file
- [ ] Compliance recalculation completes in < 30 seconds for 100 mappings
- [ ] List pages load in < 1.5 seconds
- [ ] Public portal loads in < 2 seconds
- [ ] Search returns results in < 500ms

### Z.16 Data Integrity

- [ ] No hard deletes anywhere in the system
- [ ] All parent soft-deletes cascade to children
- [ ] Audit trail covers all 12 tracked tables
- [ ] Activity log entry created for every user action
- [ ] Document versions never overwrite — always additive
- [ ] Compliance evaluation always re-runs after any relevant change

---

# 04. Master Data Dictionary & Business Rules Engine

> **This section is the authoritative source of truth. In any conflict between this section and any other section, this section wins.**

---

## Companies Table

```sql
CREATE TABLE companies (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  name VARCHAR(200) NOT NULL,
  slug VARCHAR(200) NOT NULL UNIQUE,
  industry VARCHAR(50),
  company_size VARCHAR(20),
  phone VARCHAR(50),
  website VARCHAR(500),
  logo_url VARCHAR(1000),
  timezone VARCHAR(100) NOT NULL DEFAULT 'UTC',
  plan VARCHAR(20) NOT NULL DEFAULT 'starter' CHECK (plan IN ('starter','professional','enterprise')),
  status VARCHAR(20) NOT NULL DEFAULT 'active' CHECK (status IN ('active','suspended','cancelled')),
  onboarding_completed_at TIMESTAMPTZ,
  stripe_customer_id VARCHAR(200),
  stripe_subscription_id VARCHAR(200),
  created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
  updated_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
  deleted_at TIMESTAMPTZ
);
```

---

## Users Table

```sql
CREATE TABLE users (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  company_id UUID NOT NULL REFERENCES companies(id),
  email VARCHAR(255) NOT NULL UNIQUE,
  password_hash VARCHAR(200) NOT NULL,
  first_name VARCHAR(100) NOT NULL,
  last_name VARCHAR(100) NOT NULL,
  role VARCHAR(20) NOT NULL CHECK (role IN ('owner','manager','staff')),
  status VARCHAR(20) NOT NULL DEFAULT 'invited' CHECK (status IN ('active','invited','suspended')),
  email_verified_at TIMESTAMPTZ,
  last_login_at TIMESTAMPTZ,
  notification_prefs JSONB NOT NULL DEFAULT '{"critical_alerts":true,"high_alerts":true,"daily_digest":true,"portal_views":false,"weekly_report":false,"marketing":true}',
  created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
  updated_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
  deleted_at TIMESTAMPTZ
);

CREATE INDEX idx_users_company_id ON users(company_id);
CREATE INDEX idx_users_email ON users(email);
```

---

## Auth Tokens Tables

```sql
CREATE TABLE refresh_tokens (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  user_id UUID NOT NULL REFERENCES users(id),
  token_hash VARCHAR(200) NOT NULL UNIQUE,
  expires_at TIMESTAMPTZ NOT NULL,
  revoked_at TIMESTAMPTZ,
  user_agent TEXT,
  ip_address INET,
  created_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE TABLE verification_tokens (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  user_id UUID NOT NULL REFERENCES users(id),
  token VARCHAR(200) NOT NULL UNIQUE,
  type VARCHAR(30) NOT NULL CHECK (type IN ('email_verification','password_reset','team_invite')),
  email VARCHAR(255),
  role VARCHAR(20),
  expires_at TIMESTAMPTZ NOT NULL,
  used_at TIMESTAMPTZ,
  created_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);
```

---

## Document Versions Table (with AI extraction fields)

```sql
CREATE TABLE document_versions (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  document_id UUID NOT NULL REFERENCES documents(id),
  company_id UUID NOT NULL REFERENCES companies(id),
  version_number INTEGER NOT NULL,
  file_name VARCHAR(500) NOT NULL,
  file_path VARCHAR(1000) NOT NULL,
  file_size BIGINT NOT NULL,
  file_type VARCHAR(100) NOT NULL,
  expiry_date DATE,
  issue_date DATE,
  notes TEXT,
  uploaded_by UUID NOT NULL REFERENCES users(id),
  is_current BOOLEAN NOT NULL DEFAULT true,
  virus_scan_status VARCHAR(20) DEFAULT 'pending' CHECK (
    virus_scan_status IN ('pending','clean','infected','error')
  ),
  virus_scan_at TIMESTAMPTZ,
  extracted_fields JSONB,
  extraction_confidence DECIMAL(3,2) CHECK (extraction_confidence BETWEEN 0 AND 1),
  needs_review BOOLEAN NOT NULL DEFAULT false,
  extraction_status VARCHAR(20) DEFAULT 'pending' CHECK (
    extraction_status IN ('pending','completed','failed','skipped')
  ),
  created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
  UNIQUE (document_id, version_number)
);

CREATE INDEX idx_doc_versions_document_id ON document_versions(document_id);
CREATE INDEX idx_doc_versions_expiry ON document_versions(expiry_date) WHERE is_current = true;
CREATE INDEX idx_doc_versions_current ON document_versions(document_id, is_current);
```

---

## Requirements Table (with criticality field)

```sql
CREATE TABLE requirements (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  company_id UUID NOT NULL REFERENCES companies(id),
  client_id UUID REFERENCES clients(id),
  name VARCHAR(200) NOT NULL,
  description TEXT,
  requirement_type VARCHAR(20) NOT NULL CHECK (
    requirement_type IN ('company','asset','staff','client_specific')
  ),
  entity_type VARCHAR(20) CHECK (entity_type IN ('company','asset','staff')),
  applies_to_asset_types TEXT[],
  applies_to_staff_roles TEXT[],
  document_type VARCHAR(100),
  is_mandatory BOOLEAN NOT NULL DEFAULT true,
  requires_expiry_date BOOLEAN NOT NULL DEFAULT true,
  grace_period_days INTEGER NOT NULL DEFAULT 0 CHECK (grace_period_days >= 0),
  criticality VARCHAR(10) NOT NULL DEFAULT 'medium' CHECK (
    criticality IN ('critical','high','medium','low')
  ),
  status VARCHAR(20) NOT NULL DEFAULT 'active' CHECK (status IN ('active','inactive')),
  from_template_id UUID,
  created_by UUID NOT NULL REFERENCES users(id),
  created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
  updated_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
  deleted_at TIMESTAMPTZ,
  CONSTRAINT client_required_for_client_specific CHECK (
    requirement_type != 'client_specific' OR client_id IS NOT NULL
  )
);

CREATE INDEX idx_requirements_company_id ON requirements(company_id);
CREATE INDEX idx_requirements_client_id ON requirements(client_id);
CREATE INDEX idx_requirements_type ON requirements(requirement_type);
```

---

## Requirement Templates Tables (new)

```sql
CREATE TABLE requirement_templates (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  industry VARCHAR(30) NOT NULL CHECK (
    industry IN ('transportation','staffing','facilities','other')
  ),
  name VARCHAR(200) NOT NULL,
  description TEXT,
  version INTEGER NOT NULL DEFAULT 1,
  is_active BOOLEAN NOT NULL DEFAULT true,
  created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
  updated_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE TABLE requirement_template_items (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  template_id UUID NOT NULL REFERENCES requirement_templates(id),
  name VARCHAR(200) NOT NULL,
  description TEXT,
  requirement_type VARCHAR(20) NOT NULL,
  entity_type VARCHAR(20),
  applies_to_asset_types TEXT[],
  applies_to_staff_roles TEXT[],
  document_type VARCHAR(100),
  is_mandatory BOOLEAN NOT NULL DEFAULT true,
  requires_expiry_date BOOLEAN NOT NULL DEFAULT true,
  criticality VARCHAR(10) NOT NULL DEFAULT 'medium',
  sort_order INTEGER NOT NULL DEFAULT 0,
  created_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE INDEX idx_template_items_template_id ON requirement_template_items(template_id);
CREATE INDEX idx_templates_industry ON requirement_templates(industry);
```

---

## Renewal Requests Table (new)

```sql
CREATE TABLE renewal_requests (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  company_id UUID NOT NULL REFERENCES companies(id),
  requirement_mapping_id UUID NOT NULL REFERENCES requirement_mappings(id),
  document_id UUID REFERENCES documents(id),
  status VARCHAR(20) NOT NULL DEFAULT 'requested' CHECK (
    status IN ('requested','in_progress','received')
  ),
  outreach_sent BOOLEAN NOT NULL DEFAULT false,
  outreach_sent_at TIMESTAMPTZ,
  outreach_email_to VARCHAR(255),
  outreach_draft TEXT,
  notes TEXT,
  requested_by UUID NOT NULL REFERENCES users(id),
  requested_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
  received_at TIMESTAMPTZ,
  created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
  updated_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE INDEX idx_renewal_requests_company_id ON renewal_requests(company_id);
CREATE INDEX idx_renewal_requests_mapping_id ON renewal_requests(requirement_mapping_id);
```

---

## Client Requirement Requests Table (new)

```sql
CREATE TABLE client_requirement_requests (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  company_id UUID NOT NULL REFERENCES companies(id),
  client_id UUID NOT NULL REFERENCES clients(id),
  submitted_description TEXT NOT NULL,
  submitted_by_name VARCHAR(200),
  submitted_by_email VARCHAR(255),
  status VARCHAR(20) NOT NULL DEFAULT 'pending' CHECK (
    status IN ('pending','approved','rejected')
  ),
  created_requirement_id UUID REFERENCES requirements(id),
  reviewed_by UUID REFERENCES users(id),
  reviewed_at TIMESTAMPTZ,
  rejection_reason TEXT,
  token VARCHAR(200) UNIQUE,
  created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
  updated_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE INDEX idx_client_req_requests_company_id ON client_requirement_requests(company_id);
```

---

## Mobile Upload Tokens Table (new)

```sql
CREATE TABLE mobile_upload_tokens (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  company_id UUID NOT NULL REFERENCES companies(id),
  staff_id UUID REFERENCES staff(id),
  asset_id UUID REFERENCES assets(id),
  requirement_id UUID REFERENCES requirements(id),
  token VARCHAR(200) NOT NULL UNIQUE,
  created_by UUID NOT NULL REFERENCES users(id),
  expires_at TIMESTAMPTZ NOT NULL,
  used_at TIMESTAMPTZ,
  created_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE INDEX idx_mobile_upload_tokens_token ON mobile_upload_tokens(token);
```

---

## 5 Core Business Rules (Authoritative)

**Rule 1 — Compliant:** Document version exists AND document.status = 'active' AND (expiry_date IS NULL OR expiry_date > TODAY + 30 days).

**Rule 2 — Expiring:** Document version exists AND document.status = 'active' AND expiry_date between TODAY and TODAY + 30 days.

**Rule 3 — Expired:** Document version exists AND document.status = 'active' AND expiry_date < TODAY - grace_period_days.

**Rule 4 — Missing:** No active document version mapped, OR document is archived.

**Rule 5 — Precedence:** Missing > Expired > Expiring > Compliant

---

## Risk-Weighted Score Formula

```
criticality_weights = { critical: 4, high: 3, medium: 2, low: 1 }

entity_score = ROUND(
  SUM(mapping_score * criticality_weight[requirement.criticality])
  / SUM(criticality_weight[requirement.criticality])
  * 100
)

where mapping_score:
  compliant  = 1.0
  expiring   = 0.5
  expired    = 0.0
  missing    = 0.0
```

Score thresholds: Green 90–100 · Yellow 70–89 · Red 0–69

---

## Industry Requirement Templates — Seed Data

### Transportation

| Name | Type | Applies To | Document Type | Criticality |
|---|---|---|---|---|
| General Liability Insurance | company | — | General Liability Insurance | critical |
| Commercial Auto Insurance | company | — | Commercial Auto Insurance | critical |
| Workers Compensation Insurance | company | — | Workers Compensation Certificate | critical |
| FMCSA Operating Authority | company | — | FMCSA Authority Letter | critical |
| Vehicle Registration | asset | bus, mini_bus, van, sedan, suv, trailer | Vehicle Registration | high |
| Annual Vehicle Inspection | asset | bus, mini_bus, van, sedan, suv, trailer | DOT Inspection Report | high |
| Driver's License | staff | driver | Driver's License | critical |
| DOT Medical Certificate | staff | driver | DOT Medical Certificate | critical |
| Drug & Alcohol Testing Record | staff | driver | Drug Test Result | high |
| Driver Qualification File | staff | driver | Driver Qualification Record | high |
| IFTA License | company | — | IFTA License | medium |

### Staffing

| Name | Type | Applies To | Document Type | Criticality |
|---|---|---|---|---|
| General Liability Insurance | company | — | General Liability Insurance | critical |
| Workers Compensation Insurance | company | — | Workers Compensation Certificate | critical |
| COI Naming Client as Additional Insured | client_specific | — | Certificate of Insurance | critical |
| Background Check | staff | all roles | Background Check Report | high |
| I-9 Verification | staff | all roles | I-9 Form | high |
| Professional License | staff | all roles | Professional License | medium |

### Facilities

| Name | Type | Applies To | Document Type | Criticality |
|---|---|---|---|---|
| General Liability Insurance | company | — | General Liability Insurance | critical |
| Workers Compensation Insurance | company | — | Workers Compensation Certificate | critical |
| Bonding Certificate | company | — | Surety Bond Certificate | high |
| Contractor License | company | — | Contractor License | critical |
| Trade License | staff | all roles | Trade License | high |
| Safety Certification | staff | all roles | Safety Certificate | medium |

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

1. Never hard-delete any record
2. Never store passwords in plaintext
3. Never store files in the database
4. Never expose a portal without a 64+ char token
5. Never query without a company_id filter
6. Never skip audit trail writes

---

# 05. Technical Architecture Blueprint

## System Diagram

```
[ Next.js Frontend (Vercel) ]
         |  HTTPS/REST
[ NestJS Backend API (AWS ECS Fargate) ]
    |          |          |
[PostgreSQL] [Redis]   [AWS S3]
   (RDS)  (ElastiCache)

[ BullMQ Workers (ECS Tasks) ]
  - compliance-recalc
  - alert-engine
  - notification-delivery
  - document-processing
  - document-extraction  <-- NEW (AI)
  - audit-trail
  - export-jobs
  - portal-tracking

[ External APIs ]
  - AI Vision Model (extraction)
  - Stripe (billing)
  - Resend/SES (email)
  - Sentry (errors)
  - PostHog (analytics)
```

---

## Tech Stack

| Layer | Technology |
|---|---|
| Frontend | Next.js 14+ (App Router), TypeScript, Tailwind CSS, Shadcn UI, React Query, Zustand |
| Backend | NestJS, TypeScript, Prisma ORM |
| Database | PostgreSQL 15+ |
| Cache/Queue | Redis (ElastiCache) + BullMQ |
| File Storage | AWS S3 |
| Auth | JWT (HS256, 15min) + HTTP-only refresh cookie (7 days) |
| Email | Resend or AWS SES |
| AI | GPT-4o Vision / Google Document AI / AWS Textract (TBD) |
| Payments | Stripe |
| PDF Generation | Puppeteer or @react-pdf/renderer |
| Error Tracking | Sentry |
| Analytics | PostHog |
| CI/CD | GitHub Actions |

---

## Database Standards

- Every table: `id` (UUID), `company_id` (UUID), `created_at`, `updated_at`, `deleted_at`
- All queries: filter by `company_id` + `WHERE deleted_at IS NULL`
- No hard deletes. No `SELECT *`. No raw string SQL.
- Index all `company_id`, `status`, and foreign key columns.

---

## Queue Definitions

| Queue | Trigger | Workers |
|---|---|---|
| `compliance-recalc` | Mapping/document change | 5 |
| `alert-engine` | Daily 6AM cron + mapping changes | 3 |
| `notification-delivery` | Alert creation + daily digest | 10 |
| `document-processing` | File upload confirmation | 3 |
| `document-extraction` | After virus scan passes | 3 |
| `audit-trail` | Every DB mutation | 5 |
| `export-jobs` | User export request | 2 |
| `portal-tracking` | Portal page load | 5 |

---

## Scheduled Cron Jobs

| Job | Schedule (UTC) | Purpose |
|---|---|---|
| Daily alert scan | `0 6 * * *` | Check all expiry dates, create alerts |
| Daily digest | `0 7 * * *` | Send digest emails |
| Compliance snapshot | `0 0 * * *` | Snapshot scores to history |
| Portal expiry check | `0 6 * * *` | Mark expired portals |
| Weekly report | `0 8 * * 1` | Weekly compliance report emails |

---

## Environment Variables

**Backend:**
`DATABASE_URL`, `REDIS_URL`, `JWT_SECRET`, `REFRESH_TOKEN_SECRET`, `AWS_ACCESS_KEY_ID`, `AWS_SECRET_ACCESS_KEY`, `AWS_REGION`, `AWS_S3_BUCKET`, `RESEND_API_KEY`, `EMAIL_FROM`, `APP_URL`, `FRONTEND_URL`, `STRIPE_SECRET_KEY`, `STRIPE_WEBHOOK_SECRET`, `AI_PROVIDER_API_KEY`, `POSTHOG_API_KEY`, `SENTRY_DSN`, `CORS_ORIGIN`, `NODE_ENV`

**Frontend:**
`NEXT_PUBLIC_API_URL`, `NEXT_PUBLIC_APP_URL`, `NEXT_PUBLIC_POSTHOG_KEY`, `NEXT_PUBLIC_STRIPE_PUBLISHABLE_KEY`

---

## Deployment

| Service | Target |
|---|---|
| Frontend | Vercel |
| Backend API | AWS ECS Fargate |
| Queue Workers | AWS ECS Fargate (separate task definition) |
| Database | AWS RDS PostgreSQL |
| Redis | AWS ElastiCache |
| Storage | AWS S3 |
| CDN | CloudFront |

CI/CD: GitHub Actions → auto-deploy to staging on `main` merge → E2E tests → manual promote to production on release tag.

---

## AI Extraction — Document Intelligence

**Flow:** Upload → virus scan → extraction job → AI parses → fields written back → frontend shows pre-filled form for user review.

**Extraction prompt targets:** document_type, issue_date, expiry_date, insured_name, coverage_amounts, additional_insured

**COI (Certificate of Insurance) specific parsing:**
- Minimum coverage amounts vs required minimum (checked against requirement.metadata)
- Additional insured name matching
- Policy period dates
- Endorsement numbers

**Confidence threshold:** 0.70 — fields below this are flagged for manual review (`needs_review = true`)

---

# 06. Screen-by-Screen Wireframe Specification

## Standard Page Format

Every page spec: Purpose · URL · Layout · Header · Filters · Table · Row Actions · Empty State · Mobile · API Calls

---

## Auth Pages

`/login` — full-page centered card, email + password + remember me. Rate-limit lockout timer shown on too many failures.

`/signup` — full-page card, all signup fields. Post-submit → "Check your email" page.

`/verify-email` — auto-submits token from URL param → redirects to /onboarding.

`/forgot-password` — email field, generic success message.

`/reset-password` — new password + confirm. Invalidates all sessions on success.

`/onboarding` — 5-step wizard. Progress saved. Step 1.5 = Industry Template selection (new).

`/accept-invite` — set password for team invite. Pre-filled email from token.

---

## /dashboard
Widgets: Vendor Score (circular) · Client/Asset/Staff sub-scores · Expiring Soon (30d) · Recent Alerts (top 5) · Quick Actions grid · Recent Activity feed · Onboarding checklist (if incomplete)
API: `GET /dashboard/summary`

---

## /documents
Filters: Search · Document Type · Owner Type · Status · Expiry Range
Table: Name · Type · Owner · Version · Expiry (color-coded) · Status badge · Uploaded · Actions
Primary action: Upload Document → Upload Modal (AI extraction pre-fills fields)

---

## /documents/{id}
Left: Current version panel + Version History table
Right: Owner panel + Mapped Requirements + Tags
Actions: Upload New Version · Download · Archive/Restore

---

## /assets
Filters: Search · Asset Type · Status · Compliance Score · Client
Table: Name · Type · Reg # · Year · Status · Compliance · Clients · Documents · Updated
6 tabs on detail: Overview · Documents · Staff · Clients · Compliance · Activity

---

## /staff
Filters: Search · Role · Employment Type · Status · Compliance
Table: Name · Employee ID · Role · Type · Status · Compliance · Clients · Docs · Hire Date
6 tabs on detail: Overview · Documents · Assignments · Clients · Compliance · Activity

---

## /clients
Filters: Search · Status · Compliance · Industry
Table: Name · Industry · Contact · Status · Compliance · Requirements · Portals · Last Activity
8 tabs on detail: Overview · Requirements · Assets · Staff · Documents · Compliance · Shared Access · Activity
Requirements tab: shows "Pending Client Requests" panel (new — Section T)

---

## /requirements
Filters: Search · Type · Client · Status · Mandatory · Criticality
Table: Name · Type · Client · Doc Type · Entity Target · Mandatory · Criticality · Mappings · Compliance · Status

---

## /mappings
Table: Document · Requirement · Entity · Client · Status · Expiry · Last Evaluated
Primary actions: Create Mapping (wizard) · Bulk Map

---

## /compliance
Score summary bar · 4 tabs (By Client / By Asset / By Staff / By Requirement) · Score trend chart (7d/30d/90d/12m)

---

## /alerts
Priority badge counts · Filter by type/priority/status · Table: Priority · Title · Entity · Trigger Date · Status · Actions

---

## /portals
Table: Name · Type · Client · Status · Views · Last Viewed · Expires · Actions (Copy / View / Revoke)

---

## /portal/{token} — Public
No login. Password gate if set. Expired/revoked messages. Compliance data per portal config. View count tracked.

---

## /mobile-upload/{token} — Public
No login, no nav. Mobile-optimized. Large camera/file selector. Single upload button. Done confirmation screen.

---

## /search
Full results page. Grouped by entity. Filter sidebar. Keyboard navigation.

---

## /settings/*
`/settings/company` · `/settings/team` · `/settings/notifications` · `/settings/security` · `/settings/billing` · `/settings/data`

---

# 07. User Journeys & Workflow Maps

## Journey 1: New Vendor Onboarding (Updated)

```
1. Signup → email verification → /onboarding

1.5 Select Industry Template
    → System shows draft requirements list from template
    → User edits, removes irrelevant, adds custom
    → Confirm → Requirements created

2. Upload first document (optional, AI extracts fields)

3. Add first asset or staff member (optional)

4. Add first client (optional)

5. Onboarding complete → Dashboard
   → Compliance score visible (likely 0%/red, mapping needed)
```

---

## Journey 2: Insurance Renewal

```
1. Alert at 30 days (Medium) + 14 days (High)
2. Renewal Request optionally created → outreach sent to broker
3. New certificate arrives
4. Upload → AI extracts new expiry date
5. User confirms → new version saved
6. All mappings auto-updated → Compliant
7. Score recalculated → alert auto-resolved
```

---

## Journey 3: New Client Onboarding

```
1. Create client record
2. Add requirements (or accept from client request — Journey 9)
3. Map assets → create mappings
4. Map staff → create mappings
5. Client compliance score calculated
6. Create Shared Portal → send link to client
```

---

## Journey 4: Audit Request

```
1. Receive audit request
2. Create Audit Portal → select documents → set expiry
3. Share link → portal loads immediately
4. Views tracked → revoke when done
```

---

## Journey 5: Driver License Expiry

```
1. Alert 90d (Low) → 14d (High) → immediate email
2. Manager sends mobile upload link to driver
3. Driver opens link on phone → uploads photo of new license
4. File routed to driver's record → AI extracts new expiry
5. Mapping updated → Compliant → alert auto-resolved
```

---

## Journey 6: AI-Assisted Document Upload (new)

```
1. User selects file → uploads to S3
2. Virus scan passes
3. AI extraction job runs → parses document
4. Upload form opens pre-filled:
   - Document Type: "Certificate of Insurance" [98% confidence]
   - Issue Date: "Jan 1, 2025" [95%]
   - Expiry Date: "Jan 1, 2026" [97%]
   Fields below 70% confidence shown in amber: "Please verify"
5. User reviews → confirms or corrects → saves
6. If extraction fails → form opens blank, manual entry
```

---

## Journey 7: RFP / Procurement Packet Export (new)

```
1. Receive bid opportunity requiring compliance proof
2. Navigate to Documents → "Create Packet Export"
3. Select relevant active/valid documents
4. Export as PDF:
   Cover page · Table of contents · Document list with expiry dates · Compliance score page
5. Download → attach to bid submission
```

---

## Journey 8: Renewal Request Automation (new)

```
1. Alert fires at 30-day warning (critical document)
2. System auto-drafts outreach email to broker/DMV
3. User reviews draft in Renewal Request detail page
4. User edits if needed → clicks "Send Outreach"
5. Status: requested → in_progress (user confirms receipt)
6. Document received → user uploads
7. Status auto-updates to received
8. Alert auto-resolved
```

---

## Journey 9: Client Requirement Request (new)

```
1. Client asks vendor to provide new document/compliance proof
2. Vendor: Client Details → Requirements → "Request from Client"
3. System sends form link to client contact
4. Client fills simple form (no login needed)
5. Submission creates Client Requirement Request (pending)
6. Vendor reviews → approves → draft Requirement created
7. Vendor refines and activates Requirement
8. Normal mapping flow begins
```

---

## Journey 10: Mobile-Lite Document Upload (new)

```
1. Manager: Staff Details → Documents → "Send Upload Link"
2. Selects document type and requirement (optional)
3. System generates mobile_upload_token (72hr expiry)
4. SMS/email sent to staff member with link
5. Staff opens link on phone → camera/gallery selector
6. Photo uploaded → routed to staff record
7. AI extraction runs → new expiry captured if possible
8. Mapping auto-updated → compliance evaluated
9. Manager notified → token invalidated
```

---

## Open Decisions

**1 — Subcontractor chain compliance:**
Currently out of scope. Recommendation: keep v1 hard boundary (vendor serves clients, not vendors-of-vendors). Revisit as Phase 2 after understanding actual usage patterns.

**2 — Mobile scope:**
Mobile-lite upload link (Journey 10) is sufficient for v1. No native app. Evaluate at Month 6 based on feedback.

---

*End of Vendor First Master Specification*

---

**New vs. prior version:**
- Section B: Auth & Onboarding (new, fully detailed)
- Section C: Dashboard (new, all widgets)
- Section D: Documents Module (new, upload/versioning/archive fully specced)
- Section N: Global Search (new)
- Section O: Export & Reports (new)
- Section Q: Document Intelligence / AI Extraction (new)
- Section R: Industry Requirement Templates (new)
- Section S: Renewal Workflow Automation (new)
- Section T: Client Requirement Request (new)
- Section U: Error Handling & Error Codes (new, complete list)
- Section V: Background Jobs (new, all job specs)
- Section W: Analytics & Event Tracking (new)
- Section X: Testing Strategy (new)
- Section Y: DevOps & Environment (new, all env vars, CI/CD)
- Section Z: MVP Acceptance Criteria (expanded, 16 categories)
- Risk-weighted scoring formula (updated)
- AI extraction fields on document_versions (new)
- Criticality field on requirements (new)
- 6 new DB tables: requirement_templates, requirement_template_items, renewal_requests, client_requirement_requests, mobile_upload_tokens, compliance_score_history
- 10 user journeys (was 5)