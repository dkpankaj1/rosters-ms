# System Architecture

Status: Draft
Owner: System Architect
Last updated: 2026-11-29

## 1. Detected Stack and Versions

| Layer               | Technology                            | Version constraint | Source               |
| ------------------- | ------------------------------------- | ------------------ | -------------------- |
| Language            | PHP                                   | `^8.3`             | `composer.json`      |
| Framework           | Laravel                               | `^13.17`           | `composer.json`      |
| Server-side adapter | inertiajs/inertia-laravel             | `^3.0`             | `composer.json`      |
| Route type helpers  | laravel/wayfinder                     | `^0.1.14`          | `composer.json`      |
| Frontend            | React                                 | `^19.2`            | `package.json`       |
| React adapter       | @inertiajs/react                      | `^3.0`             | `package.json`       |
| CSS                 | Tailwind CSS                          | `^4.0`             | `package.json`       |
| Testing             | Pest                                  | `^4.7`             | `composer.json`      |
| Formatting          | Pint                                  | `^1.27`            | `composer.json`      |
| Static analysis     | Larastan (PHPStan)                    | `^3.9`             | `composer.json`      |
| Database target     | MySQL                                 | —                  | `project_plan.md` §2 |
| Auth guard          | `web` session guard, `users` provider | —                  | `config/auth.php`    |

Notes:

- The local default database connection is `sqlite` via env; MySQL is the production target per `project_plan.md` §2.
- This draft covers the **Leave Management module (MOD-004)** only. Other modules are registered below but not designed yet.

## 2. Architecture Overview

```mermaid
flowchart LR
    subgraph Browser
        UI[React + Inertia pages]
    end
    subgraph Laravel
        R[routes/web.php]
        C[Controllers]
        FR[Form Requests]
        A[Actions/Leave]
        P[Policies]
        M[Models]
        N[Notifications]
        Q[(Queue)]
    end
    DB[(MySQL)]
    UI -->|Inertia visits| R
    R --> C
    C --> FR
    C --> A
    A --> M
    A --> P
    A --> N
    N --> Q
    M --> DB
```

### Request flow for the leave approval chain

```text
Employee submits
  -> StoreLeaveRequest (Form Request) validates static rules
  -> SubmitLeaveRequest action validates type active, dates, balance (REQ-006),
     overlap (pending Q11); creates request + first step
  -> status = pending_manager; manager notified (REQ-012)
Manager decision (first level)
  -> LeaveDecision action: policy check (own team), re-validate balance
  -> if policy requires HR approval (pending Q4): status = pending_hr
  -> else: status = approved -> deduct balance once in DB transaction (REQ-008)
  -> ledger transaction + audit log (REQ-013)
HR decision (final level, when required)
  -> same action at HR level -> approved/rejected
Approved
  -> employee notified (REQ-012)
  -> LeaveApproved event emitted; Attendance (MOD-003) and Roster (MOD-002)
     consume it to reflect the leave (REQ-009)
```

## 3. Module Breakdown

| ID      | Module                   | Responsibility                                                                     | Key entities                                                                                                             | Requirements                     | Depends on                                                                                  |
| ------- | ------------------------ | ---------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------ | -------------------------------- | ------------------------------------------------------------------------------------------- |
| MOD-001 | Employee Management      | Employee profiles, departments, designations, reporting manager, employment status | `employees`, `departments`, `designations`                                                                               | Not drafted                      | MOD-008                                                                                     |
| MOD-002 | Roster Management        | Daily/weekly/monthly scheduling, shift allocation, publishing, swap requests       | Not drafted                                                                                                              | Not drafted                      | MOD-001, MOD-005, MOD-006                                                                   |
| MOD-003 | Attendance Management    | Check-in/out, working hours, late/overtime, corrections                            | Not drafted                                                                                                              | Not drafted                      | MOD-001, MOD-002                                                                            |
| MOD-004 | Leave Management         | Leave types, policies, balances, requests, approvals, history, reports, audit      | `leave_types`, `leave_policies`, `leave_balances`, `leave_requests`, `leave_request_steps`, `leave_balance_transactions` | REQ-001..REQ-019                 | MOD-001 (team scoping), MOD-002, MOD-003 (REQ-009), MOD-006 (EC-03), MOD-008 (roles, audit) |
| MOD-005 | Shift Management         | Shift templates, breaks, overnight shifts, grace periods                           | Not drafted                                                                                                              | Not drafted                      | —                                                                                           |
| MOD-006 | Holiday Management       | Public/company/department holidays, weekly offs                                    | Not drafted                                                                                                              | Not drafted                      | MOD-001                                                                                     |
| MOD-007 | Reports & Analytics      | Attendance, leave utilization, late/overtime and department analytics              | Not drafted                                                                                                              | REQ-011 (leave utilization part) | MOD-003, MOD-004, MOD-001                                                                   |
| MOD-008 | User & Access Management | Roles, permissions, approval workflow config, activity logs                        | `users`, roles, `activity_logs`                                                                                          | REQ-013, REQ-015 (shared)        | —                                                                                           |

## 4. Application Layering

The application is a monolith Laravel + Inertia SPA. Business logic is placed as follows:

| Layer         | Location                     | Responsibility                                                                                                                                |
| ------------- | ---------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------- |
| Routes        | `routes/web.php`             | Inertia route definitions, `auth` middleware, policy abilities                                                                                |
| Controllers   | `app/Http/Controllers/Leave` | Thin: resolve input, call actions, return Inertia responses                                                                                   |
| Form Requests | `app/Http/Requests/Leave`    | Static validation of request payloads                                                                                                         |
| Actions       | `app/Actions/Leave`          | Each business operation exactly once: `SubmitLeaveRequest`, `DecideLeaveRequest`, `AdjustLeaveBalance`, `StoreLeaveType`, `UpdateLeavePolicy` |
| Models        | `app/Models/Leave`           | Eloquent models with PHP enum casts for statuses and levels                                                                                   |
| Policies      | `app/Policies`               | `LeaveRequestPolicy`, `LeaveTypePolicy`, `LeaveBalancePolicy`, `LeaveReportPolicy`, `LeaveAuditPolicy`                                        |
| Notifications | `app/Notifications/Leave`    | `PendingLeaveRequest`, `LeaveRequestDecided`                                                                                                  |
| Events        | `app/Events`                 | `LeaveApproved`, `LeaveRejected` — consumed later by MOD-002/MOD-003 (REQ-009)                                                                |

Design decisions behind this structure: ADR-001 (Inertia/Wayfinder), ADR-002 (actions, thin controllers), ADR-010 (step-based approval chain).

## 5. Authentication and Authorization

- **Authentication:** Laravel session guard (`web`) with the existing `User` model. No token or SPA auth.
- **Roles:** `employee`, `manager`, `hr`, `super_admin` (ASM-001). Role storage and assignment are owned by MOD-008; the current `app/Role.php` enum and `add_role_to_users_table` migration are empty stubs and will be completed when MOD-008 is designed.
- **Authorization:** Laravel Policies on every leave action (REQ-015). Permissions per `docs/requirements.md` §5.
- **Data scoping:**

| Role            | Scoping rule                                                                                             |
| --------------- | -------------------------------------------------------------------------------------------------------- |
| Employee        | Own requests and balances only                                                                           |
| Manager         | Own data plus requests of their direct reports (team resolution pending MOD-001 reporting-manager field) |
| HR, Super Admin | All leave data, types, policies, balances, reports, audit                                                |

- **Level enforcement:** first-level decisions are restricted to the requester's reporting manager (pending ASM-002); final level to HR/Super Admin. A decision is rejected if the actor does not hold the level that is next in the chain.

## 6. Integrations, Background Processing, Scheduling

| Concern                       | Design                                                                             | Status                                        |
| ----------------------------- | ---------------------------------------------------------------------------------- | --------------------------------------------- |
| Notifications (REQ-012)       | Laravel Notifications; in-app and/or mail channels                                 | Channels pending Q12                          |
| Queue                         | Email notifications dispatched through the framework queue                         | Queue driver from env                         |
| Attendance & Roster (REQ-009) | `LeaveApproved`/`LeaveRejected` events; listeners implemented with MOD-002/MOD-003 | Interface defined, consumers not yet designed |
| Scheduler                     | Accrual computation jobs                                                           | Conditional on Q2 (accrual model)             |
| Scheduler                     | Approval reminders / escalation                                                    | Pending Q6                                    |
| Third-party services          | None identified                                                                    | —                                             |

## 7. Cross-Cutting Concerns

| Concern         | Approach                                                                                            |
| --------------- | --------------------------------------------------------------------------------------------------- |
| Security        | Server-side policies on every action (REQ-015), mass-assignment guards, no user input in raw SQL    |
| IDOR prevention | All queries scoped by policy; employees can never read foreign requests                             |
| Performance     | Indexes on filter/sort columns (see `docs/database-schema.md`), eager loading, pagination (REQ-014) |
| Concurrency     | Balance deduction and status change in one DB transaction with row locking (REQ-017)                |
| Auditability    | Immutable `activity_logs` rows (REQ-013, REQ-016)                                                   |
| Error handling  | Form Request 422 responses; Inertia error pages for HTTP exceptions                                 |
| Time zones      | `app.timezone` set to the company time zone; leave dates stored as `date` (REQ-018)                 |

## 8. Risks

| Risk                                                     | Likelihood | Impact | Mitigation                                                                                |
| -------------------------------------------------------- | ---------- | ------ | ----------------------------------------------------------------------------------------- |
| Q1–Q10 policy questions unanswered                       | High       | High   | Policy table and status fields designed configurable; pending fields marked in the schema |
| Roles and team scoping not implemented (MOD-008/MOD-001) | High       | Medium | Provisional design on `users`; migration path recorded                                    |
| Attendance/Roster integration undefined                  | Medium     | Medium | Event contract defined now; listeners deferred                                            |
| Half-day semantics across flexible/overnight shifts      | Medium     | Medium | `half_split` field pending Q8                                                             |
| Double balance deduction under concurrent decisions      | Low        | High   | Transaction + unique step constraint (REQ-017)                                            |

## Change Log

| Date       | Change                                            | Reason                                           |
| ---------- | ------------------------------------------------- | ------------------------------------------------ |
| 2026-11-29 | Created draft covering Leave Management (MOD-004) | Project Manager flagged this document as missing |
