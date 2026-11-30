# System Architecture

Status: Approved
Owner: System Architect
Last updated: 2026-11-30

## Purpose

This document defines the architecture for the Employee Roster, Attendance & Leave Management System. It is the source of truth for the Laravel Developer and the QA Tester. Requirements are registered in `docs/requirements.md` (`REQ-001`–`REQ-087`, Approved 2026-11-30). Business rules live in `docs/business-rules.md`, the database design in `docs/database-schema.md`, routes in `docs/api-design.md` and decisions in `docs/technical-decisions.md`.

## Detected Stack and Versions

| Layer           | Technology                 | Version                                | Source                         |
| --------------- | -------------------------- | -------------------------------------- | ------------------------------ |
| Language        | PHP                        | ^8.3                                   | `composer.json`                |
| Framework       | Laravel                    | ^13.17                                 | `composer.json`                |
| SPA integration | inertiajs/inertia-laravel  | ^3.0                                   | `composer.json`                |
| Typed routes    | laravel/wayfinder          | ^0.1.14                                | `composer.json`                |
| Frontend        | React + @inertiajs/react   | ^19 / ^3.0                             | `package.json`                 |
| UI              | Tailwind CSS (Vite plugin) | ^4.0                                   | `package.json`                 |
| Database        | MySQL                      | 8.x (connection provided by framework) | `config/database.php`, plan §2 |
| Testing         | Pest + pest-plugin-laravel | ^4                                     | `composer.json`                |
| Static analysis | Larastan / PHPStan         | ^3.9                                   | `composer.json`                |
| Code style      | Laravel Pint               | ^1.27                                  | `composer.json`                |
| Deployment      | Ubuntu, Nginx, PHP-FPM     | —                                      | plan §2                        |

Existing codebase facts: `User` model (name, email, password), an empty `App\Role` enum placeholder, a stub `EnsureUserHasRole` middleware, an empty `add_role_to_users_table` migration, and a single Inertia route `home`. The architecture below replaces the placeholders.

## Architecture Overview

A monolithic Laravel application serving an Inertia.js React SPA. All pages are Inertia routes; there is no separate JSON API (ADR-002). Authorization is role + policy based (ADR-001). Business logic lives in action/service classes; controllers stay thin (ADR-003).

```mermaid
flowchart TD
    subgraph Client
        R[React 19 pages<br/>Tailwind CSS 4]
    end
    R -->|Inertia requests / JSON| L[Laravel 13]
    L --> M[Route -> Middleware<br/>auth, EnsureUserHasRole]
    M --> C[Thin Controllers<br/>Inertia::render / redirect]
    C --> FR[Form Requests<br/>validation]
    FR --> SVC[Actions / Services<br/>business logic, transactions]
    SVC --> POL[Policies / Gates<br/>authorization]
    POL --> DB[(MySQL 8<br/>UTC storage)]
    SVC --> Q[(Queue<br/>notifications, mail, imports)]
    Q --> N[In-app notifications + Email]
    SCH[Task Scheduler<br/>EL accrual, reminders, retention] --> SVC
```

### Request Flow

1. Browser sends an Inertia request to a named Laravel route (Wayfinder-generated TypeScript functions from `@/routes` / `@/actions`).
2. `auth` middleware authenticates the session user; `EnsureUserHasRole` enforces role requirements (ADR-001).
3. The controller authorizes with policies (`$this->authorize('ability', $model)`) and delegates to Form Requests for validation.
4. Actions/services execute the operation inside database transactions where multi-step; policies are re-checked on every state-changing action.
5. The response is either `Inertia::render(...)` with page props, a redirect with flash, or a JSON error (`422`, `403`).

## Module Breakdown

| ID      | Module                   | Responsibility                                                                                    | Key entities                                     | Requirements                                       | Depends on                         |
| ------- | ------------------------ | ------------------------------------------------------------------------------------------------- | ------------------------------------------------ | -------------------------------------------------- | ---------------------------------- |
| MOD-001 | Employee Management      | Employee profiles, employee codes, departments, designations, reporting lines, employment details | `Department`, `Designation`, `Employee`, `User`  | REQ-001–005, REQ-066                               | MOD-008                            |
| MOD-002 | Shift Management         | Shift templates: times, breaks, grace periods, overnight and split shifts                         | `Shift`                                          | REQ-023–027, REQ-074–077                           | MOD-008                            |
| MOD-003 | Holiday Management       | Holiday calendar and weekly-off configuration with scoped overrides                               | `Holiday`, `WeeklyOff`                           | REQ-028–031, REQ-063–065                           | MOD-008                            |
| MOD-004 | Roster Management        | Daily/weekly/monthly rosters, publishing, conflict detection, shift swaps, Excel bulk import      | `Roster`, `RosterImport`, `ShiftSwap`            | REQ-006–011, REQ-081–087                           | MOD-001, MOD-002, MOD-003, MOD-009 |
| MOD-005 | Attendance Management    | Check-in/out, working hours, late/early, overtime, ad-hoc attendance, corrections                 | `Attendance`, `Overtime`, `AttendanceCorrection` | REQ-012–017, REQ-049–051, REQ-067–068, REQ-072–073 | MOD-003, MOD-004, MOD-008          |
| MOD-006 | Leave Management         | Leave types, quotas, accrual, balances, applications, two-level approval, cancellations           | `LeaveType`, `Leave`, `LeaveBalance`, `Approval` | REQ-018–022, REQ-052–060, REQ-073                  | MOD-001, MOD-005, MOD-008, MOD-009 |
| MOD-007 | Reports & Analytics      | Attendance, leave, late/OT and department analytics                                               | (read-only over all modules)                     | REQ-032–036                                        | MOD-004, MOD-005, MOD-006          |
| MOD-008 | User & Access Management | Users, roles, permissions, settings, activity and audit logs                                      | `User`, `Role`, `ActivityLog`, `Setting`         | REQ-037–040, REQ-078–080, REQ-062                  | —                                  |
| MOD-009 | Notifications            | In-app + email notifications, admin rules and personal preferences                                | `Notification`, `NotificationSetting`            | REQ-045, REQ-061–062                               | MOD-004, MOD-005, MOD-006          |

## Application Layering

| Layer                         | Location                                                                                                                                                        | Responsibility                                                                             |
| ----------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------ |
| Routes                        | `routes/web.php` (grouped per module)                                                                                                                           | Map URIs to controllers; attach `auth` + role middleware                                   |
| Middleware                    | `app/Http/Middleware/`                                                                                                                                          | Session auth, role gate (`EnsureUserHasRole`), Inertia shared props                        |
| Controllers                   | `app/Http/Controllers/` per module                                                                                                                              | Thin: authorize, validate, call action, render/redirect                                    |
| Form Requests                 | `app/Http/Requests/`                                                                                                                                            | One class per write operation with explicit `rules()`, `authorize()` delegates to policies |
| Actions / Services            | `app/Actions/` (single operations) and `app/Services/` (engines: roster conflict detection, attendance calculation, leave balance, employee code, Excel import) | All business logic; database transactions live here                                        |
| Models + Policies             | `app/Models/`, `app/Policies/`                                                                                                                                  | Eloquent models, scopes, relationships; one policy per model                               |
| Events / Jobs / Notifications | `app/Events/`, `app/Jobs/`, `app/Notifications/`                                                                                                                | Workflow side effects, queued mail, reminder commands                                      |
| Frontend                      | `resources/js/pages/`, `resources/js/layouts/`, `resources/js/lib/`                                                                                             | React pages per module, shared layouts, UI primitives                                      |

Business logic is never duplicated: roster overlap checks, attendance calculation (working hours, late, early, overtime), leave balance updates and employee code generation each exist in exactly one service.

## Authentication and Authorization Design

- **Authentication:** Laravel session-based auth on the `users` table (`web` guard). Login, registration (admin-created only, see ADR-013), logout and password reset use the starter auth pages in `resources/js/pages/auth/`.
- **Roles:** a PHP enum `App\Role` (`SuperAdmin`, `Hr`, `Manager`, `Employee`) stored as a `role` column on `users` (ADR-001). `App\Models\Employee` extends the HR profile and links to `users`.
- **Authorization:** Laravel Policies per model (Employee, Department, Designation, Shift, Holiday, WeeklyOff, Roster, ShiftSwap, RosterImport, Attendance, Overtime, AttendanceCorrection, Leave, LeaveType, LeaveBalance, Report) plus the `EnsureUserHasRole` middleware for coarse route protection. `Gate::before` grants everything to `SuperAdmin`.
- **Data scoping:** Managers are scoped to their team via `Employee::where('reporting_manager_id', auth user employee id)`; employees see only their own records. Policies enforce this; queries use scopes to prevent IDOR.

### Role–Permission Matrix

| Permission                                                | Super Admin | HR  | Manager | Employee |
| --------------------------------------------------------- | ----------- | --- | ------- | -------- |
| Manage users, roles, organization settings                | Y           | –   | –       | –        |
| Manage departments, designations, employees               | Y           | Y   | –       | –        |
| Manage shifts, holidays, weekly offs                      | Y           | Y   | –       | –        |
| Create / publish / modify rosters (manual + Excel)        | Y           | Y   | –       | –        |
| View all rosters                                          | Y           | Y   | –       | –        |
| View own roster                                           | Y           | Y   | Y       | Y        |
| View team roster                                          | Y           | Y   | Y       | –        |
| Request shift swap                                        | Y           | Y   | Y       | Y        |
| Approve shift swap                                        | Y           | Y   | Y       | –        |
| Self check-in / check-out                                 | –           | –   | Y       | Y        |
| Manual attendance for any employee                        | Y           | Y   | –       | –        |
| View team attendance                                      | Y           | Y   | Y       | –        |
| Submit attendance correction                              | –           | Y   | Y       | Y        |
| Review correction (manager step)                          | Y           | Y   | Y       | –        |
| Approve correction (HR step) / HR override                | Y           | Y   | –       | –        |
| Apply for leave                                           | –           | –   | Y       | Y        |
| Approve leave (reporting manager step)                    | Y           | Y   | Y       | –        |
| Approve leave (HR step, when required)                    | Y           | Y   | –       | –        |
| Cancel own pending/approved leave                         | –           | –   | Y       | Y        |
| Configure leave types, quotas, accrual, approval policies | Y           | Y   | –       | –        |
| Manage leave balances                                     | Y           | Y   | –       | –        |
| Request overtime                                          | –           | –   | Y       | Y        |
| Approve overtime (manager)                                | Y           | Y   | Y       | –        |
| Verify overtime (HR)                                      | Y           | Y   | –       | –        |
| Reports: organization-wide                                | Y           | Y   | –       | –        |
| Reports: own team                                         | Y           | Y   | Y       | –        |
| Reports: own records                                      | Y           | Y   | Y       | Y        |
| Configure notification rules                              | Y           | Y   | –       | –        |
| Manage personal notification preferences                  | Y           | Y   | Y       | Y        |
| View audit logs / archived data                           | Y           | Y   | –       | –        |

## Integrations, Background Processing and Scheduling

- **Mail:** Laravel mailer (`config/mail.php`) sends leave/overtime/correction notifications; queued.
- **Queue:** `database` driver locally, `redis` in production (ADR-011). Jobs: notification dispatch, Excel import processing, archive retention job.
- **Storage:** local disk for Excel uploads and correction attachments; private disk, validated extensions and MIME types, randomized names.
- **Scheduler** (`routes/console.php`):
    - Daily: missing check-out reminder (REQ-045), pending approval reminders.
    - Monthly: EL accrual (REQ-053).
    - Yearly: CL/SL allocation and leave cycle rollover (REQ-053, REQ-054).
    - Weekly: retention archive job (REQ-078, REQ-079).
- **Excel:** proposed package `maatwebsite/excel` (ADR-008) — new dependency, requires user approval before installation.

## Cross-Cutting Concerns

- **Security:** authorize every state-changing action in policies; validate all input in Form Requests; mass-assignable fields via guarded/`#[Fillable]` attributes only; escape output through React; CSRF and session protection default; file uploads size/mime validated; audit log written on every sensitive mutation (REQ-080).
- **Performance:** indexes on all foreign keys and filter/sort columns (see `docs/database-schema.md`); eager load roster/leave/attendance relations; paginate list pages; aggregate reports with single queries; overlap detection bounded by `(employee_id, date)` lookups; cache organization settings and shift/holiday lookups.
- **Scalability:** target 50–200 employees, so a single MySQL instance suffices; queue isolated for import jobs; rosters and attendance partitioned logically by date columns for future archive.
- **Logging and auditing:** `activity_logs` table with original/updated values, actor, action, timestamp and reason (REQ-080); login activity logged (1-year retention); no silent overwrite anywhere.
- **Error handling:** `422` validation errors rendered as Inertia errors; `403` policy failures; `404` for missing records; unexpected exceptions logged, generic error page rendered; queue failures retried with `failed_jobs` tracking.
- **Time zones (REQ-069–071):** all timestamps stored UTC; organization default timezone `Asia/Kolkata` with per-employee override; conversions applied at display and calculation boundaries using Carbon; historical records never rewritten on timezone change.

## Risks

| Risk                                                           | Likelihood | Impact | Mitigation                                                                                                     |
| -------------------------------------------------------------- | ---------- | ------ | -------------------------------------------------------------------------------------------------------------- |
| Overnight and split shifts produce wrong daily totals          | Medium     | High   | Single `AttendanceCalculationService` with unit tests for midnight-crossing, split sessions and timezone edges |
| Excel import corrupts existing rosters                         | Low        | High   | Preview → Validate → Confirm flow; transactional import; no silent overwrite; upload history (REQ-083–085)     |
| Approval workflow state leaks (double approval, skipped steps) | Medium     | Medium | `Approval` records per step; state machine in services; policies check step order                              |
| Leave balance drift from concurrent requests                   | Medium     | High   | Balance updates in DB transactions with row locks; balances recomputed on approval only                        |
| Historical attendance altered by policy changes                | Low        | High   | Calculated values persisted at calculation time; policy edits never rewrite history (REQ-076)                  |
| Role/permission misconfiguration exposes team data             | Medium     | High   | Policy-based scoping + tests per role; `Gate::before` only for Super Admin                                     |

## Change Log

| Date       | Change                                                                                             | Reason                                          |
| ---------- | -------------------------------------------------------------------------------------------------- | ----------------------------------------------- |
| 2026-11-30 | Drafted architecture from approved requirements (REQ-001–REQ-087) and current codebase inspection. | Architecture stage after requirements approval. |
