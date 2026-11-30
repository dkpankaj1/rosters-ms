# Technical Decisions

Status: Approved
Owner: System Architect
Last updated: 2026-11-30

## Purpose

Register of architectural decisions for the Employee Roster, Attendance & Leave Management System. All decisions are `Proposed` until the user approves them; an ADR becomes `Accepted` only on explicit user approval.

## Decisions

### ADR-001 — Roles as a PHP enum on `users.role` with Policies (no permission package)

- **Status:** Accepted
- **Date:** 2026-11-30
- **Context:** Four roles are required (REQ-037). The codebase already has an empty `App\Role` enum and a stub `EnsureUserHasRole` middleware. Permissions are role-centric, not fine-grained per-user.
- **Decision:** Store a single `role` enum column (`super_admin`, `hr`, `manager`, `employee`) on `users`; enforce authorization with Laravel Policies and the `EnsureUserHasRole` middleware; `Gate::before` grants everything to Super Admin.
- **Alternatives considered:** spatie/laravel-permission (extra dependency, more complex than needed); role tables and pivot (overhead without per-user permission grants).
- **Consequences:** No new dependency; simple querying; adding a fifth role later requires a migration and policy updates.

### ADR-002 — Inertia web routes only, no JSON API

- **Status:** Accepted
- **Date:** 2026-11-30
- **Context:** The application is an internal responsive web app (REQ-046); the starter uses Inertia with a single route; Wayfinder is installed.
- **Decision:** All pages and actions are Inertia routes with Wayfinder-generated typed helpers; no `api.php` routes or API Resources.
- **Alternatives considered:** versioned JSON API + separate SPA (double the surface, no consumer); hybrid API for future mobile (can be added later).
- **Consequences:** Simpler security (session + CSRF); if a mobile client is required later, a JSON API can be layered on the same services.

### ADR-003 — Thin controllers with Actions/Services and Form Requests

- **Status:** Accepted
- **Date:** 2026-11-30
- **Context:** Attendance calculation, roster conflict detection, leave balance updates and approvals are complex and reused across controllers, reports and the scheduler.
- **Decision:** Business logic lives in `app/Services` (calculation engines: `AttendanceCalculationService`, `RosterConflictService`, `LeaveBalanceService`, `EmployeeCodeGenerator`, `ExcelRosterImportService`) and single-operation `app/Actions`; controllers authorize, validate and delegate.
- **Alternatives considered:** logic in controllers (duplication across report/scheduler paths); repository layer (unnecessary abstraction over Eloquent).
- **Consequences:** One place per rule (BR register points at services); unit-testable engines without HTTP.

### ADR-004 — MySQL 8 with UTC storage and time/datetime split

- **Status:** Accepted
- **Date:** 2026-11-30
- **Context:** Plan mandates MySQL; BR-019/BR-020 mandate UTC storage with organization default + employee timezone overrides; overnight shifts span midnight.
- **Decision:** `datetime` (UTC) for actual events (check-in/out, roster start/end), `date` for calendar dates, `time` for shift templates; Carbon converts at the calculation/display boundary using the employee's effective timezone.
- **Alternatives considered:** local-time storage (breaks on timezone changes); epoch integers (loss of MySQL date functions for reporting).
- **Consequences:** Historical timestamps stay immutable when timezone settings change; reporting uses `CONVERT_TZ`/Carbon consistently.

### ADR-005 — Materialized leave balances updated on approval, accrual via scheduler

- **Status:** Accepted
- **Date:** 2026-11-30
- **Context:** BR-004/BR-005/BR-009 require per-employee per-type quotas, yearly CL/SL allocation, monthly EL accrual and automatic balance updates after final approval.
- **Decision:** A `leave_balances` row per (employee, leave_type, cycle_year) stores `opening`, `accrued`, `used`, `closing`; the scheduler runs monthly EL accrual and yearly CL/SL allocation; the leave service updates `used` transactionally on final approval only.
- **Alternatives considered:** computing balances on the fly from leave history (expensive, fragile across corrections); third-party accrual libraries.
- **Consequences:** Fast, auditable balances; requires correct scheduler setup and locking on concurrent approvals.

### ADR-006 — Custom `activity_logs` audit table (no activity-log package)

- **Status:** Accepted
- **Date:** 2026-11-30
- **Context:** BR-027/BR-028 require an audit trail with original/updated values, actor, action, timestamp and reason, with archive-not-delete retention.
- **Decision:** A framework-native `activity_logs` table written by model events/services on sensitive mutations; a scheduled archive job marks expired rows.
- **Alternatives considered:** spatie/laravel-activitylog (new dependency, retention customization is custom anyway); appending to model events only (misses workflow decisions without model changes).
- **Consequences:** Full control over retention and fields; manual recording discipline required in services.

### ADR-007 — In-app notifications via framework database notifications + queued email

- **Status:** Accepted
- **Date:** 2026-11-30
- **Context:** REQ-045/REQ-061/REQ-062 require in-app and email notifications with admin rules and personal preferences.
- **Decision:** Use Laravel's built-in `notifications` table for in-app items and queued mailables for email; a `notification_preferences` concept governs per-user delivery; admin rules stored as settings.
- **Alternatives considered:** real-time push via broadcasting (not required for v1); external mail API.
- **Consequences:** No new packages; email delivery depends on configured mailer and queue worker.

### ADR-008 — Excel import/export with `maatwebsite/excel`

- **Status:** Accepted
- **Date:** 2026-11-30
- **Context:** REQ-083–REQ-086 require a template download, row-level validation, preview, confirm and error reports for roster bulk upload.
- **Decision:** Use `maatwebsite/excel` for reading/writing `.xlsx` files.
- **Alternatives considered:** `phpoffice/phpspreadsheet` directly (more code, no Laravel integration); CSV-only (requirement explicitly says Excel).
- **Consequences:** **New dependency — requires user approval before installation.** Queue the import job to keep uploads responsive.

### ADR-009 — Two-level approval flow as request state machines + polymorphic `approvals` table

- **Status:** Accepted
- **Date:** 2026-11-30
- **Context:** Leaves, overtime, corrections and swaps each follow manager → HR (where applicable) steps (BR-007, BR-008, BR-018, BR-039) and must keep a decision trail.
- **Decision:** Each request carries a status column (pending → manager_approved → approved / rejected / cancelled); every decision writes an `approvals` row (approver, level, decision, comment, decided_at); policies enforce step order and approver rights.
- **Alternatives considered:** per-entity approval tables (duplication); generic workflow package (over-engineering).
- **Consequences:** Uniform approval UI and audit; status transitions are service-enforced.

### ADR-010 — Roster overlap detection in the service layer

- **Status:** Accepted
- **Date:** 2026-11-30
- **Context:** BR-035 requires rejecting overlapping shifts per employee, including cross-midnight and split shifts, for both manual and Excel flows.
- **Decision:** `RosterConflictService` checks `(employee_id, roster_date)` windows (accounting for overnight spans) before every create/import; the DB adds an index but no exclusion constraint.
- **Alternatives considered:** MySQL exclusion/generated-column constraints (no native exclusion constraint support).
- **Consequences:** Centralized, testable conflict rules; application-level check is authoritative.

### ADR-011 — Queue and scheduler configuration

- **Status:** Accepted
- **Date:** 2026-11-30
- **Context:** Notifications, Excel imports and reminders should not block requests (REQ-045); accrual and retention are periodic (BR-005, BR-027).
- **Decision:** Queue driver `database` locally, `redis` in production; scheduled commands: daily missing check-out + pending-approval reminders, monthly EL accrual, yearly CL/SL allocation, weekly retention archive.
- **Alternatives considered:** synchronous email/imports (blocking, fragile); external cron service.
- **Consequences:** Requires a queue worker and the Laravel scheduler configured in production (documented in deployment).

### ADR-012 — Soft deletes plus retention archiving

- **Status:** Accepted
- **Date:** 2026-11-30
- **Context:** BR-027/BR-028 forbid silent deletion and require archive-after-retention with HR/Admin access.
- **Decision:** Soft deletes on master/operational tables; expired rows are marked `archived_at` (activity logs) or filtered by age in archived views; HR/Admin retain read access to archived data.
- **Alternatives considered:** hard deletes (violates BR-027); moving rows to archive tables (schema duplication).
- **Consequences:** History preserved; periodic archive job keeps hot tables small.

### ADR-013 — Admin-created accounts only (no public self-registration)

- **Status:** Accepted
- **Date:** 2026-11-30
- **Context:** The system is internal (50–200 employees); users map 1:1 to employees (REQ-001) and roles are assigned by HR.
- **Decision:** Registration is invite-only; HR/Super Admin create user accounts and employee profiles; the starter registration page is restricted or removed.
- **Alternatives considered:** open registration (no approval workflow exists for new accounts).
- **Consequences:** Controlled onboarding; first Super Admin must be seeded.

## Architecture Decisions Rules Approval

| Architecture Decisions Rules ID | Status   |
| ------------------------------- | -------- |
| ADR-001                         | Approved |
| ADR-002                         | Approved |
| ADR-003                         | Approved |
| ADR-004                         | Approved |
| ADR-005                         | Approved |
| ADR-006                         | Approved |
| ADR-007                         | Approved |
| ADR-008                         | Approved |
| ADR-009                         | Approved |
| ADR-010                         | Approved |
| ADR-011                         | Approved |
| ADR-012                         | Approved |
| ADR-013                         | Approved |

## Change Log

| Date       | Change                                                                     | Reason                                          |
| ---------- | -------------------------------------------------------------------------- | ----------------------------------------------- |
| 2026-11-30 | Drafted 13 proposed architectural decisions.                               | Architecture stage after requirements approval. |
| 2026-11-30 | Approve proposed architectural decisions.                                  |                                                 |
| 2026-11-30 | Synced ADR statuses from Proposed to Accepted to match the approval table. | Status consistency after user approval.         |
