# Requirements

Status: Approved
Owner: System Architect
Last updated: 2026-11-30

## Purpose

This document registers the requirements for the Employee Roster, Attendance & Leave Management System. It is derived from `project_plan.md` (the planning input) and was **Approved** by the user on 2026-11-30. Detailed business rules will live in `docs/business-rules.md`; the technology stack and module design will live in `docs/system-architecture.md`.

## Project Scope

| Item                | Value                                                                                                     |
| ------------------- | --------------------------------------------------------------------------------------------------------- |
| Target organization | 50–200 employees                                                                                          |
| Shift pattern       | Flexible shifts                                                                                           |
| Attendance methods  | Employee self-service + HR/Admin                                                                          |
| Platform            | Responsive web application                                                                                |
| Core objective      | Centralize employee scheduling, attendance tracking, leave management and HR reporting in one application |

## User Roles

| Role        | Summary                                                                  |
| ----------- | ------------------------------------------------------------------------ |
| Super Admin | Full system administration.                                              |
| HR          | Employee, shift, roster, attendance and leave administration; approvals. |
| Manager     | Team schedules, team attendance and approval of team requests.           |
| Employee    | View own roster, mark attendance, apply for leave and corrections.       |

Role-based permissions and approval workflows are defined in `REQ-037`–`REQ-039`.

## Functional Requirements

### Employee Management

| ID      | Requirement                                                                  | Source    |
| ------- | ---------------------------------------------------------------------------- | --------- |
| REQ-001 | The system manages employee profiles with a unique employee ID per employee. | Plan §1.1 |
| REQ-002 | The system manages departments.                                              | Plan §1.1 |
| REQ-003 | The system manages designations.                                             | Plan §1.1 |
| REQ-004 | The system supports assigning a reporting manager to an employee.            | Plan §1.1 |
| REQ-005 | The system stores employee status and employment details.                    | Plan §1.1 |

### Roster Management

| ID      | Requirement                                                      | Source    |
| ------- | ---------------------------------------------------------------- | --------- |
| REQ-006 | The system supports daily, weekly and monthly roster scheduling. | Plan §1.2 |
| REQ-007 | The system supports flexible shift assignment.                   | Plan §1.2 |
| REQ-008 | The system supports employee shift allocation.                   | Plan §1.2 |
| REQ-009 | The system supports publishing and modifying rosters.            | Plan §1.2 |
| REQ-010 | The system supports shift swap requests.                         | Plan §1.2 |
| REQ-011 | The system detects scheduling conflicts during allocation.       | Plan §1.2 |

### Attendance Management

| ID      | Requirement                                                            | Source    |
| ------- | ---------------------------------------------------------------------- | --------- |
| REQ-012 | Employees can self check-in and check-out through the employee portal. | Plan §1.3 |
| REQ-013 | Admin/HR can create attendance records manually.                       | Plan §1.3 |
| REQ-014 | The system calculates working hours.                                   | Plan §1.3 |
| REQ-015 | The system tracks late arrivals and early departures.                  | Plan §1.3 |
| REQ-016 | The system calculates overtime.                                        | Plan §1.3 |
| REQ-017 | The system supports attendance correction requests.                    | Plan §1.3 |

### Leave Management

| ID      | Requirement                                          | Source    |
| ------- | ---------------------------------------------------- | --------- |
| REQ-018 | The system manages leave types and leave policies.   | Plan §1.4 |
| REQ-019 | The system manages leave balances.                   | Plan §1.4 |
| REQ-020 | The system supports leave application and approval.  | Plan §1.4 |
| REQ-021 | The system supports half-day and full-day leave.     | Plan §1.4 |
| REQ-022 | The system provides leave history and leave reports. | Plan §1.4 |

### Shift Management

| ID      | Requirement                                                     | Source    |
| ------- | --------------------------------------------------------------- | --------- |
| REQ-023 | HR can create custom shifts.                                    | Plan §1.5 |
| REQ-024 | Shifts support flexible start and end times.                    | Plan §1.5 |
| REQ-025 | Shifts support break duration configuration.                    | Plan §1.5 |
| REQ-026 | The system supports overnight shifts (shift spanning midnight). | Plan §1.5 |
| REQ-027 | Shifts support grace period configuration.                      | Plan §1.5 |

### Holiday Management

| ID      | Requirement                                     | Source    |
| ------- | ----------------------------------------------- | --------- |
| REQ-028 | The system manages public and company holidays. | Plan §1.6 |
| REQ-029 | The system supports department-wise holidays.   | Plan §1.6 |
| REQ-030 | The system supports weekly off configuration.   | Plan §1.6 |
| REQ-031 | The system provides a holiday calendar.         | Plan §1.6 |

### Reports & Analytics

| ID      | Requirement                                                | Source    |
| ------- | ---------------------------------------------------------- | --------- |
| REQ-032 | The system generates daily and monthly attendance reports. | Plan §1.7 |
| REQ-033 | The system generates employee-wise attendance reports.     | Plan §1.7 |
| REQ-034 | The system generates leave utilization reports.            | Plan §1.7 |
| REQ-035 | The system generates late arrival and overtime reports.    | Plan §1.7 |
| REQ-036 | The system provides department-wise analytics.             | Plan §1.7 |

### User & Access Management

| ID      | Requirement                                                      | Source    |
| ------- | ---------------------------------------------------------------- | --------- |
| REQ-037 | The system supports Super Admin, HR, Manager and Employee roles. | Plan §1.8 |
| REQ-038 | The system enforces role-based permissions.                      | Plan §1.8 |
| REQ-039 | The system supports approval workflows.                          | Plan §1.8 |
| REQ-040 | The system records activity logs and audit history.              | Plan §1.8 |

### Cross-Module Workflows

| ID      | Requirement                                                                                                                                                                                         | Source    |
| ------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------- |
| REQ-041 | Roster workflow: create shift, create roster, assign employees, validate conflicts, publish roster, employees view schedules; managers approve shift swaps.                                         | Plan §3.1 |
| REQ-042 | Attendance workflow: check-in, record server timestamp, compare against assigned roster, check-out, calculate working hours and late/overtime, update attendance; HR can create or correct records. | Plan §3.2 |
| REQ-043 | Leave workflow: apply, validate leave balance, manager approval, HR approval if required, update balance on approval, reflect approved leave in attendance and roster.                              | Plan §3.3 |
| REQ-044 | Attendance correction workflow: employee submits correction, manager reviews, HR approves or rejects, approved changes recorded with audit history.                                                 | Plan §3.4 |
| REQ-045 | Notifications: roster published, shift changed, pending leave for managers, leave decision for employees, reminders for missing check-outs.                                                         | Plan §3.5 |

### Non-Functional Requirements

| ID      | Requirement                                                                                                 | Source         |
| ------- | ----------------------------------------------------------------------------------------------------------- | -------------- |
| REQ-046 | The application is a responsive web application usable on smartphones, tablets and desktops.                | Plan §2, Scope |
| REQ-047 | The application supports an organization of 50–200 employees.                                               | Plan Scope     |
| REQ-048 | Scheduling, attendance tracking, leave management and HR reporting are centralized in a single application. | Plan Scope     |

## Platform Constraints

From the plan and the current project scaffolding. Detailed design decisions belong to `docs/system-architecture.md`.

| Constraint     | Value                      |
| -------------- | -------------------------- |
| Backend        | Laravel 13 / PHP 8.3       |
| Frontend       | React 19 with Inertia.js 3 |
| UI             | Tailwind CSS 4             |
| Database       | MySQL                      |
| Authentication | Laravel Authentication     |
| Authorization  | Laravel Policies / RBAC    |
| Deployment     | Ubuntu, Nginx, PHP-FPM     |

## Open Questions

None. All 12 questions were answered by the user on 2026-11-30. The answers are registered as `REQ-049`–`REQ-080` below.

## Finalized Requirements (Answers to Open Questions)

### Overtime (Q1)

| ID      | Requirement                                                                       | Source                 |
| ------- | --------------------------------------------------------------------------------- | ---------------------- |
| REQ-049 | Overtime is calculated for time worked beyond the scheduled shift end.            | Q1 answer (2026-11-30) |
| REQ-050 | Overtime requires approval by the reporting manager and final verification by HR. | Q1 answer (2026-11-30) |
| REQ-051 | Approved and pending overtime are recorded separately.                            | Q1 answer (2026-11-30) |

### Leave Policies (Q2)

| ID      | Requirement                                                                                                                                                             | Source                 |
| ------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------- |
| REQ-052 | Leave quotas are configurable per employee and per leave type.                                                                                                          | Q2 answer (2026-11-30) |
| REQ-053 | Leave accrual: CL and SL are allocated yearly; EL is accrued monthly.                                                                                                   | Q2 answer (2026-11-30) |
| REQ-054 | The leave cycle is the calendar year (January–December).                                                                                                                | Q2 answer (2026-11-30) |
| REQ-055 | Every leave request goes first to the employee's reporting manager (hierarchy: Employee → Reporting Manager → HR if applicable). Employees cannot apply directly to HR. | Q2 answer (2026-11-30) |
| REQ-056 | Additional HR approval is required only for specific conditions: long-duration leave, LWP and special leave.                                                            | Q2 answer (2026-11-30) |
| REQ-057 | The system validates available leave balance before accepting paid leave applications and updates the balance automatically after final approval.                       | Q2 answer (2026-11-30) |
| REQ-058 | Employees can apply for Leave Without Pay (LWP), subject to company policy.                                                                                             | Q2 answer (2026-11-30) |
| REQ-059 | Employees can request cancellation of pending or approved leave, subject to applicable approval rules.                                                                  | Q2 answer (2026-11-30) |
| REQ-060 | HR/Admin can configure leave types, quotas, accrual rules and approval policies from the Admin Panel.                                                                   | Q2 answer (2026-11-30) |

### Notifications (Q3)

| ID      | Requirement                                                                                                 | Source                 |
| ------- | ----------------------------------------------------------------------------------------------------------- | ---------------------- |
| REQ-061 | Notification channels are in-app and email.                                                                 | Q3 answer (2026-11-30) |
| REQ-062 | Admin can configure system-wide notification rules; employees can manage personal notification preferences. | Q3 answer (2026-11-30) |

### Weekly Off & Holidays (Q4)

| ID      | Requirement                                                                                       | Source                 |
| ------- | ------------------------------------------------------------------------------------------------- | ---------------------- |
| REQ-063 | Weekly off supports an organization-wide default plus department and employee overrides.          | Q4 answer (2026-11-30) |
| REQ-064 | One common organization-wide holiday calendar is used; HR/Admin manages weekly offs and holidays. | Q4 answer (2026-11-30) |
| REQ-065 | Weekly offs and holidays are considered during attendance calculations.                           | Q4 answer (2026-11-30) |

### Employee ID (Q5)

| ID      | Requirement                                                                                                                                                                                                                                          | Source                 |
| ------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------- |
| REQ-066 | Employee IDs are generated automatically by the system with a format fully customizable by Admin. IDs are unique, are not reused after employee deletion, and the internal primary key (`id`) stays separate from the employee ID (`employee_code`). | Q5 answer (2026-11-30) |

### Attendance Corrections (Q6)

| ID      | Requirement                                                                                                                                                                                                                | Source                 |
| ------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------- |
| REQ-067 | Correctable fields are check-in time, check-out time, attendance date and assigned shift. Requests can be submitted by the employee, the reporting manager and HR/Admin. A correction reason is mandatory.                 | Q6 answer (2026-11-30) |
| REQ-068 | Corrections require approval by the reporting manager and HR. Original and corrected attendance records are maintained. Supporting attachments are optional. Authorized HR/Admin can override for exceptional corrections. | Q6 answer (2026-11-30) |

### Time Zone (Q7)

| ID      | Requirement                                                                                                                                                 | Source                 |
| ------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------- |
| REQ-069 | Time zone configuration uses an organization default with an employee-wise override. The default time zone is `Asia/Kolkata` (IST, UTC+5:30).               | Q7 answer (2026-11-30) |
| REQ-070 | Timestamps are stored in UTC in the database and converted to the configured local time zone for display.                                                   | Q7 answer (2026-11-30) |
| REQ-071 | Shift and attendance calculations use the assigned employee/organization time zone. Changing the time zone must not alter historical attendance timestamps. | Q7 answer (2026-11-30) |

### Ad-hoc Attendance (Q8)

| ID      | Requirement                                                                                                                                                                                                                                                                            | Source                 |
| ------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------- |
| REQ-072 | Employees can check in without an assigned shift/roster; the attendance status is `Unassigned Shift`. The employee must provide a reason. The reporting manager verifies the record and HR/Admin can review it. Ad-hoc attendance does not automatically qualify as approved overtime. | Q8 answer (2026-11-30) |

### Half-Day Leave (Q9)

| ID      | Requirement                                                                                                                                                                                                                                                                                               | Source                 |
| ------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------- |
| REQ-073 | Half-day leave supports First Half and Second Half options. Check-in and check-out are mandatory during the working half. Duration is calculated from assigned shift working hours; 0.5 day is deducted from the leave balance; half-day leave and actual attendance are linked in the attendance record. | Q9 answer (2026-11-30) |

### Grace Periods & Break Durations (Q10)

| ID      | Requirement                                                                                                                                 | Source                  |
| ------- | ------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------- |
| REQ-074 | Grace period: organization default with shift-wise override; default is 15 minutes. HR/Admin can customize the values.                      | Q10 answer (2026-11-30) |
| REQ-075 | Break duration: organization default with shift-wise override; default is 60 minutes. Break duration is excluded from actual working hours. | Q10 answer (2026-11-30) |
| REQ-076 | Policy changes to grace periods or break durations must not modify previously calculated attendance.                                        | Q10 answer (2026-11-30) |

### Split Shifts (Q11)

| ID      | Requirement                                                                                                                                                                                                                                                                 | Source                  |
| ------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------- |
| REQ-077 | Split shifts are configurable; the default is one shift per employee per day with no fixed system maximum. Each shift session has separate check-in/check-out records. All sessions' working hours are combined for daily calculations. Overlapping shifts are not allowed. | Q11 answer (2026-11-30) |

### Data Retention & Audit (Q12)

| ID      | Requirement                                                                                                                                                                         | Source                  |
| ------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------- |
| REQ-078 | Retention periods: attendance, leave and roster records and audit logs 5 years; login activity logs 1 year.                                                                         | Q12 answer (2026-11-30) |
| REQ-079 | Expired records are archived instead of being automatically deleted. Authorized HR/Admin users can access archived historical records.                                              | Q12 answer (2026-11-30) |
| REQ-080 | The audit trail records original values, updated values, action performed, user ID, timestamp and reason. Historical attendance and audit records must not be silently overwritten. | Q12 answer (2026-11-30) |

## Roster Creation & Bulk Import (Additional Requirement)

### Creation Methods

| ID      | Requirement                                                                                                                                                                                                      | Source                              |
| ------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------- |
| REQ-081 | Roster creation is supported by two methods: manual creation in the application and bulk creation via Excel file upload.                                                                                         | Additional requirement (2026-11-30) |
| REQ-082 | Manual creation supports: selecting one or multiple employees, a shift and a roster date; defining shift start and end date-time; overnight shifts; weekly off assignment; overlap validation; save and publish. | Additional requirement (2026-11-30) |

### Excel Bulk Upload

| ID      | Requirement                                                                                                                                                                                                                                                                                  | Source                              |
| ------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------- |
| REQ-083 | Excel upload supports: downloading a predefined template; uploading files with multiple roster entries; validating employee IDs, shift assignments, dates and date-time formats; detecting duplicate entries and overlapping shifts; cross-midnight shifts; importing valid records in bulk. | Additional requirement (2026-11-30) |
| REQ-084 | The import follows a Preview → Validate → Confirm Import → Import Summary flow. Row-wise validation errors are shown before import and invalid records are never silently skipped. HR/Admin can correct the file and upload again. Duplicate roster creation is prevented.                   | Additional requirement (2026-11-30) |
| REQ-085 | After a successful upload the system saves validated records, displays successful and failed record counts, maintains upload history (uploaded by, upload date and time) and provides an error report for failed rows.                                                                       | Additional requirement (2026-11-30) |
| REQ-086 | The predefined Excel template contains the columns Employee ID, Shift Name, Roster Date, Start DateTime, End DateTime and Remarks.                                                                                                                                                           | Additional requirement (2026-11-30) |

Template columns:

| Column         | Example          |
| -------------- | ---------------- |
| Employee ID    | EMP-2026-0001    |
| Shift Name     | Night Shift      |
| Roster Date    | 30-11-2026       |
| Start DateTime | 30-11-2026 21:00 |
| End DateTime   | 01-12-2026 03:00 |
| Remarks        | Regular Shift    |

### Roster Business Rules

| ID      | Requirement                                                                                                                                                                                                                                                                                                        | Source                              |
| ------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ----------------------------------- |
| REQ-087 | Manual and Excel-based roster creation use the same validation rules. Manual and uploaded rosters appear in the same roster calendar. Existing roster records are not silently overwritten. Roster modification and deletion maintain audit history. Only authorized HR/Admin users can create and upload rosters. | Additional requirement (2026-11-30) |

## Assumptions

Explicit assumptions made during the initial draft, with their resolution status after the user's answers (2026-11-30):

- A1. All time-based calculations use a single organization time zone. → Superseded by `REQ-069`–`REQ-071` (organization default + employee override).
- A2. Notifications are in-app as a minimum; email is optional. → Superseded by `REQ-061` (in-app + email).
- A3. Leave balances are tracked per employee, per leave type, per cycle. → Confirmed by `REQ-052`–`REQ-054`.
- A4. Shift swaps are requested by employees and approved by managers. → Confirmed (Plan §3.1).
- A5. Approval flows are two-level: manager, then HR where configured. → Confirmed by `REQ-055`–`REQ-056`.

No unresolved assumptions remain.

## Change Log

| Date       | Change                                                                                                                                                                                                                                   | Reason                                                 |
| ---------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------ |
| 2026-11-30 | Created draft requirements register from `project_plan.md`.                                                                                                                                                                              | Initial draft for user review.                         |
| 2026-11-30 | Registered the user's answers to the 12 open questions (`REQ-049`–`REQ-080`) and the Roster Creation & Bulk Import requirement (`REQ-081`–`REQ-087`); consolidated the Q&A text into the register; marked assumptions A1–A5 as resolved. | User finalized open questions and added a requirement. |
| 2026-11-30 | Requirements approved by the user; document status set to Approved (2026-11-30)                                                                                                                                                          |                                                        |
