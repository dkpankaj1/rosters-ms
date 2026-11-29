# Requirements

Status: Draft
Owner: System Architect
Last updated: 2026-11-29

## 1. Purpose and Scope

This document records the requirements for the Employee Roster, Attendance & Leave Management System.

This draft covers the **Leave Management module only**, derived from `project_plan.md` §1.4, §3.3, the leave-related items of §3.5, the leave reports of §1.7, and the leave-related items of §1.8 (roles, approval workflows, audit logs). Leave policies are deliberately **not** defined in this draft; they are listed as blocking open questions in Section 10.

### In scope (this draft)

- Leave types and policies.
- Leave balance management.
- Leave application and approval workflow.
- Half-day and full-day leave.
- Leave history and leave utilization reports.
- Leave-related notifications.
- Audit logging of leave actions.

### Out of scope (future drafts; requirement IDs will continue the sequence)

- `project_plan.md` §1.1 Employee Management.
- `project_plan.md` §1.2 Roster Management.
- `project_plan.md` §1.3 Attendance Management.
- `project_plan.md` §1.5 Shift Management.
- `project_plan.md` §1.6 Holiday Management.
- `project_plan.md` §1.7 Reports & Analytics, except leave utilization reports.
- `project_plan.md` §1.8 User & Access Management, except what leave requires (roles, approval workflow, audit history).

> The Leave Management module is `MOD-004` (see `docs/system-architecture.md`). Every requirement below belongs to it.
> Business rules extracted from these requirements are recorded in `docs/business-rules.md` as `BR-001`–`BR-013` (Draft, pending answers).

## 2. User Roles

| Role        | Description (leave module context)                                                                                                                                                   |
| ----------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| Employee    | Staff member. Applies for their own leave, views their own leave balances and history, receives decision notifications.                                                              |
| Manager     | Reporting manager of a team. Views team leave, receives pending-request notifications, gives first-level approval or rejection.                                                      |
| HR          | Human resources staff. Manages leave types and policies, views all leave records, gives the final approval step when required, adjusts leave balances, views reports and audit logs. |
| Super Admin | Full access. Everything HR can do, plus user and role administration (owned by User & Access Management).                                                                            |

## 3. Functional Requirements

| ID      | Title                                  | Description                                                                                                                                                                                                                                                                                                           | Roles                              | Priority | Module           | Source                                 | Status |
| ------- | -------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------- | -------- | ---------------- | -------------------------------------- | ------ |
| REQ-001 | Manage leave types                     | Authorized users can create, view, edit, activate and deactivate leave types. Each type has at least a unique code and a display name. The set of default types and their attributes is pending Q1.                                                                                                                   | HR, Super Admin                    | P2       | Leave Management | `project_plan.md` §1.4                 | Draft  |
| REQ-002 | Configure leave policies               | Authorized users can configure the policy of a leave type: entitlement or accrual model, approval chain, and applicable validation limits. The exact policy model is pending Q2–Q5.                                                                                                                                   | HR, Super Admin                    | P2       | Leave Management | `project_plan.md` §1.4                 | Draft  |
| REQ-003 | Manage leave balances                  | The system maintains a leave balance per employee and leave type. Employees can view their own balances; HR and Super Admin can view all balances and adjust them. Adjustments require a mandatory reason and are recorded in the audit trail (REQ-013). The balance source (opening balance, accrual) is pending Q2. | Employee, HR, Super Admin          | P2       | Leave Management | `project_plan.md` §1.4                 | Draft  |
| REQ-004 | Submit leave request                   | An employee submits a leave request selecting a leave type, start and end dates, and a duration (full-day or half-day). The request may carry an optional note. Whether HR or managers may apply on behalf of an employee is pending Q7.                                                                              | Employee                           | P1       | Leave Management | `project_plan.md` §1.4, §3.3           | Draft  |
| REQ-005 | Support half-day and full-day leave    | Requests support full-day and half-day durations. The half-day split definition (morning/afternoon or first/second half) and its mapping to shifts, including overnight shifts, is pending Q8.                                                                                                                        | Employee                           | P1       | Leave Management | `project_plan.md` §1.4                 | Draft  |
| REQ-006 | Validate leave balance                 | The system validates available balance for the requested period when a request is submitted and again when it is approved, and blocks or flags insufficient balance. Whether the balance may go negative is pending Q5.                                                                                               | System                             | P1       | Leave Management | `project_plan.md` §3.3 step 2          | Draft  |
| REQ-007 | Leave approval workflow                | A submitted request follows an approval chain: the reporting manager gives first-level approval or rejection; when the leave policy requires it, HR gives the final approval. The criteria that trigger the HR step are pending Q4. Approval and rejection are recorded with the approver and timestamp.              | Manager, HR                        | P1       | Leave Management | `project_plan.md` §3.3 steps 3–5, §1.8 | Draft  |
| REQ-008 | Update balance on approval             | An approved leave reduces the employee's balance for the covered leave type exactly once, in the same database transaction as the status change.                                                                                                                                                                      | System                             | P1       | Leave Management | `project_plan.md` §3.3 step 6          | Draft  |
| REQ-009 | Reflect leave in attendance and roster | Approved leave is reflected in the attendance and roster for the covered days. Details depend on the Attendance and Roster modules (see Dependencies).                                                                                                                                                                | System                             | P2       | Leave Management | `project_plan.md` §3.3 step 7          | Draft  |
| REQ-010 | Leave history                          | Employees can view their own request history with statuses. Managers can view history for their team. HR and Super Admin can view all leave history, with filtering and pagination.                                                                                                                                   | Employee, Manager, HR, Super Admin | P2       | Leave Management | `project_plan.md` §1.4                 | Draft  |
| REQ-011 | Leave utilization reports              | Authorized users can view leave utilization reports by employee, leave type, and period, including department-wise views.                                                                                                                                                                                             | Manager (team), HR, Super Admin    | P3       | Leave Management | `project_plan.md` §1.4, §1.7           | Draft  |
| REQ-012 | Leave notifications                    | Managers are notified of pending leave requests. Employees are notified when a request is approved or rejected. Notification channels (in-app, email, or both) are pending Q12.                                                                                                                                       | System                             | P2       | Leave Management | `project_plan.md` §3.5                 | Draft  |
| REQ-013 | Audit trail for leave actions          | Every leave-related action — application, approval, rejection, and balance change — is logged with the actor, timestamp, and before/after values where applicable.                                                                                                                                                    | System                             | P2       | Leave Management | `project_plan.md` §1.8                 | Draft  |

## 4. Non-Functional Requirements

| ID      | Title                                              | Description                                                                                                                                                 | Type | Roles  | Priority | Module           | Source                        | Status |
| ------- | -------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------- | ---- | ------ | -------- | ---------------- | ----------------------------- | ------ |
| REQ-014 | Pagination and query performance                   | Leave history and reports are paginated and backed by indexes on the filtered and sorted columns.                                                           | NFR  | All    | P2       | Leave Management | Project conventions           | Draft  |
| REQ-015 | Server-side authorization                          | Every leave action is authorized on the server (policies/gates). An employee can never read, modify, or approve another employee's leave (IDOR prevention). | NFR  | All    | P1       | Leave Management | `project_plan.md` §1.8, §2    | Draft  |
| REQ-016 | Immutable audit records                            | Audit records cannot be edited or deleted through the application.                                                                                          | NFR  | System | P2       | Leave Management | `project_plan.md` §1.8        | Draft  |
| REQ-017 | Transactional and concurrency-safe balance updates | Balance deduction and request status change happen in one database transaction. Concurrent approvals cannot deduct a balance twice.                         | NFR  | System | P1       | Leave Management | `project_plan.md` §3.3 step 6 | Draft  |
| REQ-018 | Time zone consistency                              | Leave dates and balance periods are evaluated in the company time zone.                                                                                     | NFR  | System | P2       | Leave Management | `project_plan.md` §2          | Draft  |
| REQ-019 | Responsive and accessible UI                       | Leave pages are usable on smartphones, tablets, and desktops, and forms are keyboard-accessible.                                                            | NFR  | All    | P3       | Leave Management | `project_plan.md` §2          | Draft  |

## 5. Role-Permission Matrix (Leave Module)

| Permission                                    | Employee   | Manager        | HR         | Super Admin |
| --------------------------------------------- | ---------- | -------------- | ---------- | ----------- |
| View own leave balance and history            | Yes        | Yes            | Yes        | Yes         |
| Submit own leave request                      | Yes        | Yes            | Yes        | Yes         |
| Withdraw or cancel a request                  | Pending Q7 | Pending Q7     | Pending Q7 | Pending Q7  |
| Approve or reject team requests (first level) | No         | Yes (own team) | Yes        | Yes         |
| Give final HR approval when required          | No         | No             | Yes        | Yes         |
| Apply on behalf of an employee                | No         | Pending Q7     | Pending Q7 | Pending Q7  |
| Manage leave types and policies               | No         | No             | Yes        | Yes         |
| View all leave records                        | No         | Own team only  | Yes        | Yes         |
| Adjust leave balances                         | No         | No             | Yes        | Yes         |
| View leave utilization reports                | No         | Own team only  | Yes        | Yes         |
| View leave audit log                          | No         | No             | Yes        | Yes         |

## 6. Edge Cases

| ID    | Edge case                                                        | Related requirements | Disposition                                                 |
| ----- | ---------------------------------------------------------------- | -------------------- | ----------------------------------------------------------- |
| EC-01 | Two requests covering the same dates for one employee            | REQ-004, REQ-006     | Open Q11 (block or warn)                                    |
| EC-02 | Balance consumed after submission but before approval            | REQ-006, REQ-008     | Re-validate at approval; override rule pending Q5           |
| EC-03 | Leave spanning weekends, holidays, or weekly offs                | REQ-006, REQ-008     | Pending Q5                                                  |
| EC-04 | Half-day leave on an overnight or flexible shift                 | REQ-005              | Pending Q8                                                  |
| EC-05 | Request withdrawn after first approval but before final approval | REQ-007              | State machine must cover intermediate states                |
| EC-06 | Employee has no reporting manager, or the manager is unavailable | REQ-007              | Escalation rule pending Q6                                  |
| EC-07 | Two approvers act on the same request concurrently               | REQ-007, REQ-008     | Idempotent state transitions, transaction locking (REQ-017) |
| EC-08 | Back-dated leave application                                     | REQ-004, REQ-007     | Pending Q9                                                  |
| EC-09 | Inactive or terminated employee submits a request                | REQ-004              | Pending Q10                                                 |
| EC-10 | Balance period boundary (calendar year vs. anniversary)          | REQ-003, REQ-006     | Pending Q13                                                 |
| EC-11 | Balance adjustment makes the balance negative                    | REQ-003, REQ-006     | Pending Q5                                                  |

## 7. Dependencies

| Dependency                                               | Needed for                     | Status                                  |
| -------------------------------------------------------- | ------------------------------ | --------------------------------------- |
| User & Access Management (roles, permissions)            | REQ-007, REQ-015               | Not yet designed                        |
| Employee Management (reporting manager, employee status) | REQ-004, REQ-007, EC-06, EC-09 | Not yet designed                        |
| Attendance Management                                    | REQ-009                        | Not yet designed                        |
| Roster Management                                        | REQ-009                        | Not yet designed                        |
| Holiday Management and weekly off configuration          | EC-03, balance calculation     | Not yet designed                        |
| Laravel Notifications and mail configuration             | REQ-012                        | Framework capability, configuration TBD |
| Third-party services                                     | —                              | None identified                         |

## 8. Assumptions

| ID      | Assumption                                                                      | Impact                                              | Confirmed                    |
| ------- | ------------------------------------------------------------------------------- | --------------------------------------------------- | ---------------------------- |
| ASM-001 | The four roles are exactly Employee, Manager, HR, and Super Admin.              | Shapes the permission matrix and approval workflow. | Yes (`project_plan.md` §1.8) |
| ASM-002 | The reporting manager from Employee Management is the first-level approver.     | Determines request routing in REQ-007.              | No                           |
| ASM-003 | A leave balance is kept per employee and per leave type.                        | Data model of REQ-003.                              | No                           |
| ASM-004 | The HR approval step is configurable per leave type ("if required" in §3.3).    | State machine of REQ-007.                           | No                           |
| ASM-005 | Leave types are administratively configurable; no fixed default set is assumed. | REQ-001, REQ-002.                                   | No                           |
| ASM-006 | HR and Super Admin may adjust leave balances with a mandatory reason.           | REQ-003, REQ-013.                                   | No                           |

## 9. Open Questions

| #   | Question                                                                                                                                                                         | Blocking | Answer | Date |
| --- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------- | ------ | ---- |
| Q1  | Which leave types must the system support out of the box (e.g., annual, sick, casual, unpaid)?                                                                                   | Yes      | —      | —    |
| Q2  | What is the entitlement model per leave type: fixed annual grant, accrual, or unlimited? If accrual, at what frequency? Does probation or tenure affect eligibility?             | Yes      | —      | —    |
| Q3  | Do unused balances carry over to the next period, and do they expire?                                                                                                            | Yes      | —      | —    |
| Q4  | Which requests require HR approval after manager approval (by type, duration, amount)?                                                                                           | Yes      | —      | —    |
| Q5  | Are weekends, holidays, and weekly offs deducted from the balance when a leave spans them? May a balance go negative, and is there a maximum consecutive-days limit per request? | Yes      | —      | —    |
| Q6  | What happens when an employee has no reporting manager or the manager does not act? Is there an escalation rule or timeout?                                                      | Yes      | —      | —    |
| Q7  | Can HR or managers apply on behalf of an employee? Can employees withdraw pending requests or cancel approved leave, and within what window?                                     | Yes      | —      | —    |
| Q8  | How is a half-day defined (morning/afternoon, or first/second half) and how does it apply to flexible or overnight shifts?                                                       | Yes      | —      | —    |
| Q9  | Are back-dated leave applications allowed, and under which approval rules?                                                                                                       | Yes      | —      | —    |
| Q10 | Can inactive or terminated employees submit requests? Who can submit on their behalf after separation?                                                                           | Yes      | —      | —    |
| Q11 | Should overlapping leave requests for the same employee be blocked at submission, or allowed with a warning?                                                                     | No       | —      | —    |
| Q12 | Which notification channels are required for leave events: in-app only, email, or both?                                                                                          | No       | —      | —    |
| Q13 | Is the balance period the calendar year or the employee's anniversary date?                                                                                                      | No       | —      | —    |
| Q14 | Is a rejection reason required or optional when rejecting a request?                                                                                                             | No       | —      | —    |

## Change Log

| Date       | Change                                                          | Reason                                          |
| ---------- | --------------------------------------------------------------- | ----------------------------------------------- |
| 2026-11-29 | Created initial draft covering the Leave Management module only | User request; `project_plan.md` is the source   |
| 2026-11-29 | Linked module to `MOD-004` and referenced `BR-001`–`BR-013`     | Consistency with the new architecture documents |
