# Technical Decisions

Status: Draft
Owner: System Architect
Last updated: 2026-11-29

## 1. Register

All decisions are `Proposed` and become `Accepted` only after user approval.

### ADR-001 — Inertia web routes with Wayfinder

- **Status:** Proposed
- **Date:** 2026-11-29
- **Context:** The application is an Inertia v3 + React SPA. The Leave module needs typed navigation from React pages to backend endpoints.
- **Decision:** Use Inertia web routes in `routes/web.php` with `leave.*` route names and Wayfinder-generated helpers (`@/actions`, `@/routes`) in the frontend. No separate versioned JSON API.
- **Alternatives considered:** Versioned JSON API (`/api/v1/...`); manual URL strings. Rejected: no external API consumers; hand-written URLs are error-prone.
- **Consequences:** Single routing source of truth; controllers return Inertia responses; typed helpers regenerate on route changes.

### ADR-002 — Business logic in action classes, thin controllers

- **Status:** Proposed
- **Date:** 2026-11-29
- **Context:** The leave workflow has multi-step operations (submit, decide, adjust) that must never be duplicated.
- **Decision:** Each business operation is one class in `app/Actions/Leave`; controllers stay thin and call actions; Form Requests own static validation.
- **Alternatives considered:** Logic in controllers (duplication, untestable); repository/service layer (abstraction without benefit at this scale).
- **Consequences:** Single place to enforce BR-001..BR-013; unit-testable without HTTP layer.

### ADR-003 — String columns with PHP enum casts; types as rows

- **Status:** Proposed
- **Date:** 2026-11-29
- **Context:** Request statuses and approval levels are closed sets; leave types are user-configurable.
- **Decision:** Closed sets (status, duration, level, action, transaction type, entitlement model) are string columns cast with PHP-backed enums. Leave types are rows in `leave_types`.
- **Alternatives considered:** DB-native ENUM (migration pain); lookup tables for statuses (overkill).
- **Consequences:** Typed PHP behavior, readable DB values, no enum migrations for new statuses.

### ADR-004 — Half-day as 0.5 days in `decimal(5,1)`

- **Status:** Proposed
- **Date:** 2026-11-29
- **Context:** The plan requires half-day and full-day leave; balance arithmetic must be exact.
- **Decision:** Durations are stored in days with 0.5 granularity (`decimal(5,1)`); all balance math stays in half-day units.
- **Alternatives considered:** Integer half-day units; float days. Rejected: decimals are self-documenting; floats risk rounding errors.
- **Consequences:** Exact balance accounting; `days` computed at submission; `half_split` pending Q8.

### ADR-005 — Immutable ledger for balances

- **Status:** Proposed
- **Date:** 2026-11-29
- **Context:** Balances change from openings, adjustments, deductions and refunds and must be auditable (REQ-003, REQ-013).
- **Decision:** Every balance change is an immutable `leave_balance_transactions` row; `leave_balances.available_balance` is a cached running value updated in the same DB transaction.
- **Alternatives considered:** Mutating a single balance column only (no audit trail); recomputing from requests on read (complex, slow).
- **Consequences:** Full auditability and cheap reads; slight write overhead per decision.

### ADR-006 — Shared immutable `activity_logs` table

- **Status:** Proposed
- **Date:** 2026-11-29
- **Context:** §1.8 requires activity logs and audit history across the system; the Leave module is first.
- **Decision:** One generic `activity_logs` table with a morph subject, actor, action, before/after JSON. Owned by MOD-008; Leave writes to it now.
- **Alternatives considered:** Per-module audit tables (fragmented); third-party activity-log package (new dependency).
- **Consequences:** Single audit viewer and retention policy later; slight JSON snapshot overhead.

### ADR-007 — Leave types: `is_active` flag, no soft delete

- **Status:** Proposed
- **Date:** 2026-11-29
- **Context:** Leave types are referenced by requests, balances and ledgers and must never be hard-deleted.
- **Decision:** Types are deactivated via `is_active`; soft deletes are not used for leave tables.
- **Alternatives considered:** Soft deletes (MySQL unique `code` collides across trashed rows); hard delete with cascade (destroys history).
- **Consequences:** Historical integrity; `code` stays unique; UI filters on `is_active`.

### ADR-008 — No new dependencies for the Leave module

- **Status:** Proposed
- **Date:** 2026-11-29
- **Context:** The starter kit already provides Inertia, Wayfinder, Pest, Pint, Larastan.
- **Decision:** Use framework features (Form Requests, Policies, Notifications, Jobs, Scheduler) only; no new Composer/NPM packages.
- **Alternatives considered:** Approval-flow or audit packages; date libraries. Rejected: unnecessary coupling.
- **Consequences:** Smaller surface; any future package needs its own ADR and user approval.

### ADR-009 — Dates as `date` in company time zone

- **Status:** Proposed
- **Date:** 2026-11-29
- **Context:** Leave is day-based; the plan targets one company.
- **Decision:** Leave boundaries are stored as `date` columns evaluated in the company time zone (`app.timezone`); timestamps remain UTC.
- **Alternatives considered:** UTC instants for leave boundaries (wrong across midnight shifts); per-user time zones (not required by the plan).
- **Consequences:** Simple date arithmetic; period boundaries pending Q13.

### ADR-010 — Step-based approval chain

- **Status:** Proposed
- **Date:** 2026-11-29
- **Context:** §3.3 defines a two-level chain whose second level is conditional ("if required").
- **Decision:** The chain is stored as `leave_request_steps` rows (one per level), with a unique constraint per level and the next action determined from the pending step.
- **Alternatives considered:** Single approver column (cannot express two levels); hardcoded two-field state machine (breaks if the chain changes).
- **Consequences:** Chain is configurable per type; concurrency-safe; `pending_hr` state exists only when policy requires.

## Change Log

| Date       | Change                                                    | Reason                                           |
| ---------- | --------------------------------------------------------- | ------------------------------------------------ |
| 2026-11-29 | Created draft ADR register for Leave Management (MOD-004) | Project Manager flagged this document as missing |
