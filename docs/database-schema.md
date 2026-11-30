# Database Schema

Status: Approved
Owner: System Architect
Last updated: 2026-11-30

## Purpose

Database design for the Employee Roster, Attendance & Leave Management System on MySQL 8. Derived from the approved requirements (`docs/requirements.md`) and the architecture (`docs/system-architecture.md`).

## Conventions

- Table names: lowercase snake_case, plural (`employees`, `rosters`).
- Primary key: unsigned big integer auto-increment `id`.
- Foreign keys: `*_id` unsigned big integer, constrained with named keys; referential actions chosen per table below.
- Timestamps: `created_at` / `updated_at` on every operational table.
- Soft deletes: `deleted_at` on HR master data and operational records whose history must survive deletion (employees, departments, designations, shifts, rosters, attendances, leaves, leave types).
- Date/time: `date` for calendar dates; `time` for shift templates; `datetime` (UTC, per BR-020) for actual timestamps.
- Enums: PHP string-backed enums mirrored as MySQL `enum` columns in migrations.
- Money: not required by any approved requirement.
- JSON: `json` columns only for lists (weekly-off days, audit before/after values).
- Boolean: `boolean` (tinyint 1).

## Tables

### users (exists, extended)

Auth and role identity. Migration `0001_01_01_000000_create_users_table` exists; a new migration extends it.

| Column                  | Type                                     | Nullable | Default  | Constraints | Notes                     |
| ----------------------- | ---------------------------------------- | -------- | -------- | ----------- | ------------------------- |
| id                      | bigint unsigned                          | no       | auto     | PK          | —                         |
| name                    | varchar(255)                             | no       | —        | —           | display name              |
| email                   | varchar(255)                             | no       | —        | unique      | login                     |
| email_verified_at       | timestamp                                | yes      | null     | —           | —                         |
| password                | varchar(255)                             | no       | —        | —           | hashed                    |
| remember_token          | varchar(100)                             | yes      | null     | —           | —                         |
| role                    | enum(super_admin, hr, manager, employee) | no       | employee | index       | ADR-001                   |
| timezone                | varchar(64)                              | yes      | null     | —           | personal override, BR-019 |
| is_active               | boolean                                  | no       | true     | —           | login blocking            |
| created_at / updated_at | timestamp                                | no       | —        | —           | —                         |

### departments

| Column     | Type            | Nullable | Default | Constraints | Notes               |
| ---------- | --------------- | -------- | ------- | ----------- | ------------------- |
| id         | bigint unsigned | no       | auto    | PK          | —                   |
| name       | varchar(255)    | no       | —       | unique      | —                   |
| code       | varchar(50)     | yes      | null    | unique      | optional short code |
| is_active  | boolean         | no       | true    | —           | —                   |
| timestamps | —               | —        | —       | —           | —                   |
| deleted_at | timestamp       | yes      | null    | —           | soft delete         |

### designations

| Column        | Type            | Nullable | Default | Constraints                      | Notes                       |
| ------------- | --------------- | -------- | ------- | -------------------------------- | --------------------------- |
| id            | bigint unsigned | no       | auto    | PK                               | —                           |
| name          | varchar(255)    | no       | —       | —                                | —                           |
| department_id | bigint unsigned | yes      | null    | FK departments onDelete set null | optional default department |
| timestamps    | —               | —        | —       | —                                | —                           |
| deleted_at    | timestamp       | yes      | null    | —                                | soft delete                 |

### employees

HR profile, linked to auth user. Internal PK `id` is separate from `employee_code` (BR-016).

| Column               | Type                               | Nullable | Default | Constraints                           | Notes                            |
| -------------------- | ---------------------------------- | -------- | ------- | ------------------------------------- | -------------------------------- |
| id                   | bigint unsigned                    | no       | auto    | PK                                    | —                                |
| user_id              | bigint unsigned                    | no       | —       | FK users onDelete restrict, unique    | one profile per user             |
| employee_code        | varchar(50)                        | no       | —       | unique                                | generated, never reused (BR-016) |
| first_name           | varchar(100)                       | no       | —       | —                                     | —                                |
| last_name            | varchar(100)                       | no       | —       | —                                     | —                                |
| department_id        | bigint unsigned                    | yes      | null    | FK departments onDelete set null      | —                                |
| designation_id       | bigint unsigned                    | yes      | null    | FK designations onDelete set null     | —                                |
| reporting_manager_id | bigint unsigned                    | yes      | null    | FK employees (self) onDelete set null | BR-007 hierarchy                 |
| status               | enum(active, inactive, terminated) | no       | active  | index                                 | employment status                |
| date_of_joining      | date                               | yes      | null    | —                                     | employment detail                |
| date_of_leaving      | date                               | yes      | null    | —                                     | employment detail                |
| timezone             | varchar(64)                        | yes      | null    | —                                     | overrides org default (BR-019)   |
| timestamps           | —                                  | —        | —       | —                                     | —                                |
| deleted_at           | timestamp                          | yes      | null    | —                                     | soft delete; code never reused   |

### shifts

| Column        | Type              | Nullable | Default | Constraints | Notes                      |
| ------------- | ----------------- | -------- | ------- | ----------- | -------------------------- |
| id            | bigint unsigned   | no       | auto    | PK          | —                          |
| name          | varchar(100)      | no       | —       | unique      | e.g. "Night Shift"         |
| code          | varchar(50)       | yes      | null    | unique      | short code                 |
| start_time    | time              | no       | —       | —           | flexible, BR-024           |
| end_time      | time              | no       | —       | —           | if < start_time, overnight |
| is_overnight  | boolean           | no       | false   | —           | derived flag, BR-026       |
| break_minutes | smallint unsigned | no       | 60      | —           | BR-024                     |
| grace_minutes | smallint unsigned | no       | 15      | —           | BR-023                     |
| is_active     | boolean           | no       | true    | —           | —                          |
| timestamps    | —                 | —        | —       | —           | —                          |
| deleted_at    | timestamp         | yes      | null    | —           | soft delete                |

### weekly_offs

Scope-based weekly-off configuration (BR-013). Resolution order organization → department → employee.

| Column        | Type                                     | Nullable | Default | Constraints                     | Notes                          |
| ------------- | ---------------------------------------- | -------- | ------- | ------------------------------- | ------------------------------ |
| id            | bigint unsigned                          | no       | auto    | PK                              | —                              |
| scope         | enum(organization, department, employee) | no       | —       | —                               | BR-013                         |
| department_id | bigint unsigned                          | yes      | null    | FK departments onDelete cascade | required when scope=department |
| employee_id   | bigint unsigned                          | yes      | null    | FK employees onDelete cascade   | required when scope=employee   |
| days          | json                                     | no       | —       | —                               | array of ISO weekday numbers   |
| timestamps    | —                                        | —        | —       | —                               | —                              |

Uniqueness of `(scope, department_id, employee_id)` is enforced in the service layer (MySQL unique keys do not treat NULLs as equal); organization row has both FKs null.

### holidays

| Column              | Type                  | Nullable | Default | Constraints                     | Notes                  |
| ------------------- | --------------------- | -------- | ------- | ------------------------------- | ---------------------- |
| id                  | bigint unsigned       | no       | auto    | PK                              | —                      |
| name                | varchar(255)          | no       | —       | —                               | —                      |
| date                | date                  | no       | —       | —                               | calendar date          |
| type                | enum(public, company) | no       | public  | —                               | —                      |
| department_id       | bigint unsigned       | yes      | null    | FK departments onDelete cascade | null = all departments |
| is_recurring_yearly | boolean               | no       | false   | —                               | —                      |
| timestamps          | —                     | —        | —       | —                               | —                      |

Index: `(date)`. Duplicate prevention (same date, same department scope) is validated in the service layer.

### rosters

One row per employee-shift-session assignment (supports split shifts, BR-026). Weekly-off assignment is a roster row with `type = weekly_off` and `shift_id = null`.

| Column         | Type                              | Nullable | Default | Constraints                   | Notes                                |
| -------------- | --------------------------------- | -------- | ------- | ----------------------------- | ------------------------------------ |
| id             | bigint unsigned                   | no       | auto    | PK                            | —                                    |
| employee_id    | bigint unsigned                   | no       | —       | FK employees onDelete cascade | —                                    |
| shift_id       | bigint unsigned                   | yes      | null    | FK shifts onDelete restrict   | null for weekly_off                  |
| roster_date    | date                              | no       | —       | —                             | —                                    |
| start_datetime | datetime                          | no       | —       | —                             | may cross midnight (BR-031)          |
| end_datetime   | datetime                          | no       | —       | —                             | —                                    |
| type           | enum(shift, weekly_off)           | no       | shift   | —                             | BR-030                               |
| status         | enum(draft, published, cancelled) | no       | draft   | index                         | BR-029                               |
| published_by   | bigint unsigned                   | yes      | null    | FK users onDelete set null    | —                                    |
| published_at   | datetime                          | yes      | null    | —                             | —                                    |
| remarks        | varchar(255)                      | yes      | null    | —                             | —                                    |
| timestamps     | —                                 | —        | —       | —                             | —                                    |
| deleted_at     | timestamp                         | yes      | null    | —                             | soft delete; audit required (BR-034) |

Indexes: `(employee_id, roster_date)`, `(roster_date)`, `(status)`. Overlap prevention at service level (BR-035).

### roster_imports

Upload history for Excel bulk creation (BR-032).

| Column            | Type                              | Nullable | Default   | Constraints                | Notes                      |
| ----------------- | --------------------------------- | -------- | --------- | -------------------------- | -------------------------- |
| id                | bigint unsigned                   | no       | auto      | PK                         | —                          |
| uploaded_by       | bigint unsigned                   | no       | —         | FK users onDelete restrict | —                          |
| file_path         | varchar(500)                      | no       | —         | —                          | private storage            |
| original_name     | varchar(255)                      | no       | —         | —                          | —                          |
| status            | enum(previewed, imported, failed) | no       | previewed | —                          | BR-032                     |
| total_rows        | int unsigned                      | no       | 0         | —                          | —                          |
| success_rows      | int unsigned                      | no       | 0         | —                          | —                          |
| failed_rows       | int unsigned                      | no       | 0         | —                          | —                          |
| error_report_path | varchar(500)                      | yes      | null      | —                          | failed-row report (BR-032) |
| imported_at       | datetime                          | yes      | null      | —                          | —                          |
| timestamps        | —                                 | —        | —         | —                          | —                          |

### shift_swaps

| Column             | Type                                         | Nullable | Default | Constraints                    | Notes                  |
| ------------------ | -------------------------------------------- | -------- | ------- | ------------------------------ | ---------------------- |
| id                 | bigint unsigned                              | no       | auto    | PK                             | —                      |
| requester_id       | bigint unsigned                              | no       | —       | FK employees onDelete cascade  | —                      |
| roster_id          | bigint unsigned                              | no       | —       | FK rosters onDelete cascade    | requester's assignment |
| target_employee_id | bigint unsigned                              | yes      | null    | FK employees onDelete set null | optional swap partner  |
| target_roster_id   | bigint unsigned                              | yes      | null    | FK rosters onDelete set null   | partner's assignment   |
| requested_date     | date                                         | no       | —       | —                              | —                      |
| reason             | text                                         | no       | —       | —                              | —                      |
| status             | enum(pending, approved, rejected, cancelled) | no       | pending | index                          | BR-036                 |
| timestamps         | —                                            | —        | —       | —                              | —                      |

### approvals

Generic two-step approval trail for leaves, overtime, corrections and swaps (BR-007, BR-018, BR-039).

| Column          | Type                     | Nullable | Default | Constraints                | Notes                                            |
| --------------- | ------------------------ | -------- | ------- | -------------------------- | ------------------------------------------------ |
| id              | bigint unsigned          | no       | auto    | PK                         | —                                                |
| approvable_type | varchar(255)             | no       | —       | morph                      | Leave, Overtime, AttendanceCorrection, ShiftSwap |
| approvable_id   | bigint unsigned          | no       | —       | morph                      | —                                                |
| approver_id     | bigint unsigned          | no       | —       | FK users onDelete restrict | —                                                |
| level           | enum(manager, hr)        | no       | —       | —                          | step in hierarchy                                |
| decision        | enum(approved, rejected) | no       | —       | —                          | —                                                |
| comment         | text                     | yes      | null    | —                          | —                                                |
| decided_at      | datetime                 | no       | —       | —                          | —                                                |
| timestamps      | —                        | —        | —       | —                          | —                                                |

Indexes: `(approvable_type, approvable_id)`.

### attendances

One row per session (split shifts produce multiple rows per day, BR-026). Calculated values are persisted and never rewritten by policy changes (BR-025).

| Column           | Type                                                                       | Nullable | Default    | Constraints                   | Notes                           |
| ---------------- | -------------------------------------------------------------------------- | -------- | ---------- | ----------------------------- | ------------------------------- |
| id               | bigint unsigned                                                            | no       | auto       | PK                            | —                               |
| employee_id      | bigint unsigned                                                            | no       | —          | FK employees onDelete cascade | —                               |
| roster_id        | bigint unsigned                                                            | yes      | null       | FK rosters onDelete set null  | null for ad-hoc (BR-021)        |
| attendance_date  | date                                                                       | no       | —          | —                             | —                               |
| check_in_at      | datetime                                                                   | yes      | null       | —                             | UTC                             |
| check_out_at     | datetime                                                                   | yes      | null       | —                             | UTC                             |
| status           | enum(present, absent, weekly_off, holiday, on_leave, half_day, unassigned) | no       | unassigned | —                             | BR-021                          |
| working_minutes  | int unsigned                                                               | yes      | null       | —                             | check-out − check-in − break    |
| overtime_minutes | int unsigned                                                               | yes      | null       | —                             | beyond shift end (BR-001)       |
| late_minutes     | int unsigned                                                               | yes      | null       | —                             | vs shift start + grace (BR-037) |
| early_minutes    | int unsigned                                                               | yes      | null       | —                             | vs shift end                    |
| source           | enum(self, manual, system)                                                 | no       | self       | —                             | —                               |
| created_by       | bigint unsigned                                                            | yes      | null       | FK users onDelete set null    | for manual entries              |
| remarks          | varchar(255)                                                               | yes      | null       | —                             | —                               |
| timestamps       | —                                                                          | —        | —          | —                             | —                               |
| deleted_at       | timestamp                                                                  | yes      | null       | —                             | audit instead of silent delete  |

Indexes: `(employee_id, attendance_date)`, `(attendance_date)`.

### overtimes

Approved and pending overtime are separate rows (BR-003).

| Column            | Type                                                | Nullable | Default | Constraints                      | Notes                 |
| ----------------- | --------------------------------------------------- | -------- | ------- | -------------------------------- | --------------------- |
| id                | bigint unsigned                                     | no       | auto    | PK                               | —                     |
| employee_id       | bigint unsigned                                     | no       | —       | FK employees onDelete cascade    | —                     |
| attendance_id     | bigint unsigned                                     | yes      | null    | FK attendances onDelete set null | source session        |
| date              | date                                                | no       | —       | —                                | —                     |
| requested_minutes | int unsigned                                        | no       | —       | —                                | —                     |
| approved_minutes  | int unsigned                                        | yes      | null    | —                                | final verified amount |
| status            | enum(pending, manager_approved, verified, rejected) | no       | pending | index                            | BR-002                |
| reason            | varchar(255)                                        | yes      | null    | —                                | —                     |
| timestamps        | —                                                   | —        | —       | —                                | —                     |

### attendance_corrections

| Column              | Type                                                | Nullable | Default | Constraints                      | Notes                       |
| ------------------- | --------------------------------------------------- | -------- | ------- | -------------------------------- | --------------------------- |
| id                  | bigint unsigned                                     | no       | auto    | PK                               | —                           |
| attendance_id       | bigint unsigned                                     | no       | —       | FK attendances onDelete restrict | —                           |
| requested_by        | bigint unsigned                                     | no       | —       | FK users onDelete restrict       | —                           |
| requested_date      | date                                                | yes      | null    | —                                | correctable fields (BR-017) |
| requested_check_in  | datetime                                            | yes      | null    | —                                | —                           |
| requested_check_out | datetime                                            | yes      | null    | —                                | —                           |
| requested_shift_id  | bigint unsigned                                     | yes      | null    | FK shifts onDelete set null      | —                           |
| reason              | text                                                | no       | —       | —                                | mandatory (BR-017)          |
| status              | enum(pending, manager_approved, approved, rejected) | no       | pending | index                            | BR-018                      |
| timestamps          | —                                                   | —        | —       | —                                | —                           |

Original values stay on the attendance row until approval; the diff is written to `activity_logs` (BR-028).

### attachments

Polymorphic files (correction supporting documents, BR-018).

| Column          | Type            | Nullable | Default | Constraints | Notes        |
| --------------- | --------------- | -------- | ------- | ----------- | ------------ |
| id              | bigint unsigned | no       | auto    | PK          | —            |
| attachable_type | varchar(255)    | no       | —       | morph       | —            |
| attachable_id   | bigint unsigned | no       | —       | morph       | —            |
| path            | varchar(500)    | no       | —       | —           | private disk |
| original_name   | varchar(255)    | no       | —       | —           | —            |
| mime            | varchar(100)    | no       | —       | —           | validated    |
| size            | bigint unsigned | no       | —       | —           | validated    |
| timestamps      | —               | —        | —       | —           | —            |

Index: `(attachable_type, attachable_id)`.

### leave_types

| Column               | Type                  | Nullable | Default | Constraints | Notes                    |
| -------------------- | --------------------- | -------- | ------- | ----------- | ------------------------ |
| id                   | bigint unsigned       | no       | auto    | PK          | —                        |
| name                 | varchar(100)          | no       | —       | unique      | CL, SL, EL, LWP, Special |
| code                 | varchar(20)           | no       | —       | unique      | —                        |
| accrual              | enum(yearly, monthly) | no       | yearly  | —           | BR-005                   |
| default_quota        | decimal(6,2)          | yes      | null    | —           | yearly types             |
| is_paid              | boolean               | no       | true    | —           | false = LWP              |
| requires_hr_approval | boolean               | no       | false   | —           | BR-008                   |
| is_active            | boolean               | no       | true    | —           | —                        |
| timestamps           | —                     | —        | —       | —           | —                        |
| deleted_at           | timestamp             | yes      | null    | —           | soft delete              |

### leaves

| Column              | Type                                                           | Nullable | Default | Constraints                      | Notes            |
| ------------------- | -------------------------------------------------------------- | -------- | ------- | -------------------------------- | ---------------- |
| id                  | bigint unsigned                                                | no       | auto    | PK                               | —                |
| employee_id         | bigint unsigned                                                | no       | —       | FK employees onDelete cascade    | —                |
| leave_type_id       | bigint unsigned                                                | no       | —       | FK leave_types onDelete restrict | —                |
| start_date          | date                                                           | no       | —       | —                                | —                |
| end_date            | date                                                           | no       | —       | —                                | —                |
| half                | enum(none, first, second)                                      | no       | none    | —                                | BR-022           |
| days                | decimal(4,1)                                                   | no       | —       | —                                | computed         |
| reason              | text                                                           | yes      | null    | —                                | —                |
| status              | enum(pending, manager_approved, approved, rejected, cancelled) | no       | pending | index                            | BR-007, BR-039   |
| cancellation_reason | text                                                           | yes      | null    | —                                | BR-011           |
| timestamps          | —                                                              | —        | —       | —                                | —                |
| deleted_at          | timestamp                                                      | yes      | null    | —                                | audit on changes |

Index: `(employee_id, start_date)`.

### leave_balances

Materialized balances per employee, type and cycle (BR-004, BR-009). Updated only through the leave service inside transactions.

| Column        | Type              | Nullable | Default | Constraints                     | Notes                         |
| ------------- | ----------------- | -------- | ------- | ------------------------------- | ----------------------------- |
| id            | bigint unsigned   | no       | auto    | PK                              | —                             |
| employee_id   | bigint unsigned   | no       | —       | FK employees onDelete cascade   | —                             |
| leave_type_id | bigint unsigned   | no       | —       | FK leave_types onDelete cascade | —                             |
| cycle_year    | smallint unsigned | no       | —       | —                               | calendar year (BR-006)        |
| opening       | decimal(6,2)      | no       | 0       | —                               | —                             |
| accrued       | decimal(6,2)      | no       | 0       | —                               | monthly EL (BR-005)           |
| used          | decimal(6,2)      | no       | 0       | —                               | after final approval (BR-009) |
| closing       | decimal(6,2)      | no       | 0       | —                               | opening + accrued − used      |
| timestamps    | —                 | —        | —       | —                               | —                             |

Unique: `(employee_id, leave_type_id, cycle_year)`.

### activity_logs

Audit trail (BR-027, BR-028).

| Column          | Type            | Nullable | Default | Constraints                | Notes                                              |
| --------------- | --------------- | -------- | ------- | -------------------------- | -------------------------------------------------- |
| id              | bigint unsigned | no       | auto    | PK                         | —                                                  |
| user_id         | bigint unsigned | yes      | null    | FK users onDelete set null | actor                                              |
| action          | varchar(100)    | no       | —       | —                          | e.g. attendance.corrected, roster.published, login |
| subject_type    | varchar(255)    | yes      | null    | morph                      | —                                                  |
| subject_id      | bigint unsigned | yes      | null    | morph                      | —                                                  |
| original_values | json            | yes      | null    | —                          | BR-028                                             |
| updated_values  | json            | yes      | null    | —                          | BR-028                                             |
| reason          | text            | yes      | null    | —                          | BR-028                                             |
| ip_address      | varchar(45)     | yes      | null    | —                          | —                                                  |
| archived_at     | datetime        | yes      | null    | —                          | retention job (BR-027)                             |
| created_at      | timestamp       | no       | —       | —                          | —                                                  |

Indexes: `(subject_type, subject_id)`, `(user_id, created_at)`, `(action, created_at)`.

### settings

Organization-level key/value configuration (BR-023, BR-024, BR-016, BR-008 threshold, BR-019).

| Column     | Type            | Nullable | Default | Constraints | Notes                      |
| ---------- | --------------- | -------- | ------- | ----------- | -------------------------- |
| id         | bigint unsigned | no       | auto    | PK          | —                          |
| key        | varchar(100)    | no       | —       | unique      | e.g. default_grace_minutes |
| value      | json            | no       | —       | —           | typed value                |
| timestamps | —               | —        | —       | —           | —                          |

Keys: `default_timezone` (`Asia/Kolkata`), `default_grace_minutes` (15), `default_break_minutes` (60), `employee_code_format`, `long_leave_hr_approval_days`, `notification_rules`.

### notifications

Laravel's standard `notifications` table (framework migration) for in-app notifications; email is sent through queued mailables.

### notification_preferences

Per-user delivery preferences per notification event (REQ-062, BR-040).

| Column     | Type            | Nullable | Default | Constraints               | Notes                                |
| ---------- | --------------- | -------- | ------- | ------------------------- | ------------------------------------ |
| id         | bigint unsigned | no       | auto    | PK                        | —                                    |
| user_id    | bigint unsigned | no       | —       | FK users onDelete cascade | —                                    |
| event      | varchar(100)    | no       | —       | —                         | e.g. roster.published, leave.decided |
| in_app     | boolean         | no       | true    | —                         | —                                    |
| email      | boolean         | no       | true    | —                         | —                                    |
| timestamps | —               | —        | —       | —                         | —                                    |

Unique: `(user_id, event)`.

## Relationships (Eloquent)

| From                 | Type      | To                                                                  | Notes                         |
| -------------------- | --------- | ------------------------------------------------------------------- | ----------------------------- |
| User                 | hasOne    | Employee                                                            | one profile per user          |
| Employee             | belongsTo | User / Department / Designation                                     | —                             |
| Employee             | belongsTo | Employee (reportingManager)                                         | self relation                 |
| Employee             | hasMany   | Employee (directReports)                                            | manager's team scope          |
| Department           | hasMany   | Employee / Designation / Holiday / WeeklyOff                        | —                             |
| Shift                | hasMany   | Roster                                                              | —                             |
| Employee             | hasMany   | Roster / Attendance / Overtime / Leave / LeaveBalance / ShiftSwap   | —                             |
| Roster               | belongsTo | Employee / Shift / User (publishedBy)                               | —                             |
| Roster               | hasMany   | Attendance                                                          | linked sessions               |
| RosterImport         | belongsTo | User                                                                | —                             |
| ShiftSwap            | belongsTo | Employee (requester) / Employee (target) / Roster / Roster (target) | —                             |
| Attendance           | belongsTo | Employee / Roster / User (createdBy)                                | —                             |
| Attendance           | hasMany   | AttendanceCorrection                                                | —                             |
| Overtime             | belongsTo | Employee / Attendance                                               | —                             |
| AttendanceCorrection | belongsTo | Attendance / User / Shift                                           | —                             |
| AttendanceCorrection | morphMany | Attachment                                                          | —                             |
| LeaveType            | hasMany   | Leave / LeaveBalance                                                | —                             |
| Leave                | belongsTo | Employee / LeaveType                                                | —                             |
| LeaveBalance         | belongsTo | Employee / LeaveType                                                | —                             |
| Approval             | morphTo   | approvable (Leave, Overtime, AttendanceCorrection, ShiftSwap)       | two levels                    |
| Approval             | belongsTo | User (approver)                                                     | —                             |
| User                 | hasMany   | NotificationPreference                                              | personal delivery preferences |
| ActivityLog          | morphTo   | subject; belongsTo User                                             | —                             |
| WeeklyOff            | belongsTo | Department / Employee (nullable by scope)                           | —                             |
| Holiday              | belongsTo | Department (nullable)                                               | —                             |

## ERD

```mermaid
erDiagram
    users ||--o| employees : "user_id"
    departments ||--o{ employees : ""
    designations ||--o{ employees : ""
    employees ||--o{ employees : "reporting_manager_id"
    departments ||--o{ holidays : "department_id"
    departments ||--o{ weekly_offs : "department_id"
    employees ||--o{ weekly_offs : "employee_id"
    shifts ||--o{ rosters : "shift_id"
    employees ||--o{ rosters : ""
    users ||--o{ rosters : "published_by"
    rosters ||--o{ attendances : "roster_id"
    employees ||--o{ attendances : ""
    attendances ||--o{ overtime : "attendance_id"
    attendances ||--o{ attendance_corrections : ""
    attendance_corrections ||--o{ attachments : "attachable"
    leave_types ||--o{ leaves : ""
    leave_types ||--o{ leave_balances : ""
    employees ||--o{ leaves : ""
    employees ||--o{ leave_balances : ""
    employees ||--o{ shift_swaps : "requester"
    approvals }o--|| users : "approver_id"
    leaves ||--o{ approvals : "approvable"
    overtime ||--o{ approvals : "approvable"
    attendance_corrections ||--o{ approvals : "approvable"
    shift_swaps ||--o{ approvals : "approvable"
    users ||--o{ activity_logs : "user_id"
```

## Indexes and Unique Constraints

| Table          | Index                                                                         | Type   | Justification                        |
| -------------- | ----------------------------------------------------------------------------- | ------ | ------------------------------------ |
| users          | `(email)`                                                                     | unique | login lookup                         |
| users          | `(role)`                                                                      | index  | role filtering in admin              |
| employees      | `(employee_code)`                                                             | unique | BR-016 uniqueness                    |
| employees      | `(department_id)`, `(reporting_manager_id)`, `(status)`                       | index  | team scoping, filters                |
| shifts         | `(name)`, `(code)`                                                            | unique | import lookup by Shift Name          |
| holidays       | `(date)`                                                                      | index  | calendar + attendance calc           |
| rosters        | `(employee_id, roster_date)`                                                  | index  | conflict detection and calendar view |
| rosters        | `(roster_date)`, `(status)`                                                   | index  | day views, publish filters           |
| attendances    | `(employee_id, attendance_date)`                                              | index  | daily records, reports               |
| attendances    | `(attendance_date)`                                                           | index  | daily/monthly reports                |
| overtimes      | `(employee_id, date)`, `(status)`                                             | index  | OT reports and queues                |
| leaves         | `(employee_id, start_date)`, `(status)`                                       | index  | balance checks, approval queues      |
| leave_balances | `(employee_id, leave_type_id, cycle_year)`                                    | unique | one balance per cycle (BR-004)       |
| approvals      | `(approvable_type, approvable_id)`                                            | index  | workflow queries                     |
| activity_logs  | `(subject_type, subject_id)`, `(user_id, created_at)`, `(action, created_at)` | index  | audit views and retention job        |

## Referential Actions and Data Integrity

- `restrict`: user deletion while an employee profile, leave or import history references it (prevents losing audit data).
- `cascade`: dependent records of soft-deleted employees (rosters, attendances, balances, swaps).
- `set null`: optional links (department of employee, published_by, roster of attendance) so history survives.
- Integrity rules enforced in services: roster overlap rejection (BR-035), balance sufficiency (BR-009), weekly-off uniqueness per scope, holiday uniqueness per date/scope, employee code non-reuse (BR-016).

## Migration Order

1. Extend `users`: add `role`, `timezone`, `is_active`.
2. `departments`, `designations`.
3. `employees` (self FK reporting_manager_id added in the same migration; created before `weekly_offs`).
4. `shifts`.
5. `weekly_offs`, `holidays`.
6. `rosters`, `roster_imports`, `shift_swaps`.
7. `attendances`, `overtimes`, `attendance_corrections`.
8. `attachments` (before corrections usage), `approvals`.
9. `leave_types`, `leaves`, `leave_balances`.
10. `settings`, `activity_logs`, `notification_preferences`; framework `notifications` table.
11. Seeders: default roles, a Super Admin user, default settings, default weekly-off organization row, baseline leave types (CL, SL, EL, LWP, Special).

No data migration is needed beyond the schema; the application starts empty.

## Change Log

| Date       | Change                                                               | Reason                                          |
| ---------- | -------------------------------------------------------------------- | ----------------------------------------------- |
| 2026-11-30 | Drafted database schema from approved requirements and architecture. | Architecture stage after requirements approval. |
