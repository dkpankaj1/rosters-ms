# Business Rules

Status: Approved
Owner: System Architect
Last updated: 2026-11-30

## Purpose

Every business rule of the Employee Roster, Attendance & Leave Management System, derived from the approved requirements in `docs/requirements.md`. Each rule states where it is enforced. No rule here is invented; each is sourced from an approved requirement.

## Rule Register

| ID     | Rule                                                                                                                                                                                                                     | Source                 | Related requirements      | Enforced at                    | Status   |
| ------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ---------------------- | ------------------------- | ------------------------------ | -------- |
| BR-001 | Overtime is counted only for time worked beyond the scheduled shift end.                                                                                                                                                 | Q1 answer              | REQ-049                   | Service                        | Approved |
| BR-002 | Overtime requires approval by the reporting manager and final verification by HR before it counts as approved overtime.                                                                                                  | Q1 answer              | REQ-050                   | Service + Policy               | Approved |
| BR-003 | Approved and pending overtime are kept as separate records.                                                                                                                                                              | Q1 answer              | REQ-051                   | Database + Service             | Approved |
| BR-004 | Leave quotas are configured per employee and per leave type.                                                                                                                                                             | Q2 answer              | REQ-052                   | Service + Database             | Approved |
| BR-005 | CL and SL are allocated yearly; EL is accrued monthly.                                                                                                                                                                   | Q2 answer              | REQ-053                   | Scheduler + Service            | Approved |
| BR-006 | The leave cycle is the calendar year (January–December).                                                                                                                                                                 | Q2 answer              | REQ-054                   | Service                        | Approved |
| BR-007 | Every leave request goes first to the employee's reporting manager. The hierarchy is Employee → Reporting Manager → HR (if applicable). Employees cannot apply directly to HR.                                           | Q2 answer              | REQ-055                   | Policy + Service               | Approved |
| BR-008 | Additional HR approval is required only for specific conditions: long-duration leave, LWP and special leave.                                                                                                             | Q2 answer              | REQ-056                   | Policy + Service               | Approved |
| BR-009 | A paid leave application is accepted only if the available balance is sufficient, and the balance is updated automatically only after final approval.                                                                    | Q2 answer              | REQ-057                   | Service + Database transaction | Approved |
| BR-010 | Leave Without Pay (LWP) can be applied for, subject to company policy.                                                                                                                                                   | Q2 answer              | REQ-058                   | Service + Policy               | Approved |
| BR-011 | Cancellation of pending or approved leave is by request and subject to the applicable approval rules.                                                                                                                    | Q2 answer              | REQ-059                   | Service + Policy               | Approved |
| BR-012 | Only HR/Admin can configure leave types, quotas, accrual rules and approval policies.                                                                                                                                    | Q2 answer              | REQ-060                   | Policy                         | Approved |
| BR-013 | Weekly off resolution order: organization-wide default, then department override, then employee override.                                                                                                                | Q4 answer              | REQ-063                   | Service                        | Approved |
| BR-014 | One common organization-wide holiday calendar exists; HR/Admin manage weekly offs and holidays.                                                                                                                          | Q4 answer              | REQ-064                   | Policy + Database              | Approved |
| BR-015 | Weekly offs and holidays are considered during attendance calculation.                                                                                                                                                   | Q4 answer              | REQ-065                   | Service                        | Approved |
| BR-016 | Employee codes are generated automatically using an admin-configurable format; they are unique and never reused after an employee is deleted; the internal primary key and the employee code remain separate.            | Q5 answer              | REQ-066                   | Service + Database             | Approved |
| BR-017 | Correctable attendance fields are check-in time, check-out time, attendance date and assigned shift. Requests may be submitted by the employee, the reporting manager or HR/Admin. A reason is mandatory.                | Q6 answer              | REQ-067                   | Validation                     | Approved |
| BR-018 | A correction requires approval by the reporting manager and HR; the original and corrected records are both kept; attachments are optional; authorized HR/Admin may override in exceptional cases.                       | Q6 answer              | REQ-068                   | Service + Database             | Approved |
| BR-019 | Time zone configuration uses an organization default (`Asia/Kolkata`, IST UTC+5:30) with an employee-wise override.                                                                                                      | Q7 answer              | REQ-069                   | Service + Database             | Approved |
| BR-020 | Timestamps are stored in UTC and displayed in the configured local time zone; changing the time zone never alters historical attendance timestamps.                                                                      | Q7 answer              | REQ-070, REQ-071          | Service + Database             | Approved |
| BR-021 | An employee may check in without an assigned shift/roster; the record is marked `Unassigned Shift`, requires a reason, is verified by the reporting manager, and does not automatically qualify as approved overtime.    | Q8 answer              | REQ-072                   | Service + Policy               | Approved |
| BR-022 | Half-day leave supports First Half and Second Half; check-in and check-out are mandatory during the working half; the deduction is 0.5 day; the half-day leave is linked to the attendance record.                       | Q9 answer              | REQ-073                   | Service + Validation           | Approved |
| BR-023 | Grace period defaults to 15 minutes, configurable as an organization default with shift-wise overrides by HR/Admin.                                                                                                      | Q10 answer             | REQ-074                   | Service + Database             | Approved |
| BR-024 | Break duration defaults to 60 minutes, configurable as an organization default with shift-wise overrides; break time is excluded from actual working hours.                                                              | Q10 answer             | REQ-075                   | Service + Database             | Approved |
| BR-025 | Changes to grace period or break duration policies never modify previously calculated attendance.                                                                                                                        | Q10 answer             | REQ-076                   | Service + Database             | Approved |
| BR-026 | Split shifts default to one shift per employee per day with no fixed system maximum. Each session has separate check-in/check-out records; all sessions combine for daily totals; overlapping shifts are rejected.       | Q11 answer             | REQ-077                   | Validation + Service           | Approved |
| BR-027 | Retention: attendance, leave, roster and audit logs 5 years; login activity logs 1 year. Expired records are archived, never silently deleted.                                                                           | Q12 answer             | REQ-078, REQ-079          | Scheduler + Database           | Approved |
| BR-028 | The audit trail records original values, updated values, action performed, user ID, timestamp and reason; historical attendance and audit records are never silently overwritten.                                        | Q12 answer             | REQ-080                   | Service + Database             | Approved |
| BR-029 | Roster creation uses two methods: manual entry and Excel bulk upload. Both use the same validation rules, appear in the same calendar, and are restricted to authorized HR/Admin.                                        | Additional requirement | REQ-081, REQ-087          | Policy + Service               | Approved |
| BR-030 | Manual roster creation supports selecting one or more employees, a shift and roster date; shift start/end date-time; overnight shifts; weekly off assignment; overlap validation; save and publish.                      | Additional requirement | REQ-082                   | Validation + Service           | Approved |
| BR-031 | Excel upload validates employee IDs, shift assignments, dates and date-time formats, duplicates and overlaps; supports cross-midnight shifts; shows row-wise errors before import and never silently skips invalid rows. | Additional requirement | REQ-083, REQ-084          | Service + Validation           | Approved |
| BR-032 | The import flow is Preview → Validate → Confirm Import → Import Summary; after import, success/failure counts, upload history (uploaded by, date, time) and an error report for failed rows are recorded.                | Additional requirement | REQ-084, REQ-085          | Service + Database             | Approved |
| BR-033 | The Excel template contains the columns Employee ID, Shift Name, Roster Date, Start DateTime, End DateTime and Remarks.                                                                                                  | Additional requirement | REQ-086                   | Service                        | Approved |
| BR-034 | Existing roster records are never silently overwritten; roster modification and deletion maintain audit history.                                                                                                         | Additional requirement | REQ-087                   | Service + Database             | Approved |
| BR-035 | Scheduling conflicts (overlapping shifts for the same employee) are detected and rejected during allocation, both manual and via Excel.                                                                                  | Plan §1.2              | REQ-011                   | Service + Validation           | Approved |
| BR-036 | Shift swaps are requested by employees and approved by managers.                                                                                                                                                         | Plan §3.1              | REQ-010                   | Policy + Service               | Approved |
| BR-037 | Late arrivals and early departures are measured against the assigned shift start/end times using the configured grace period.                                                                                            | Plan §1.3              | REQ-015, REQ-074          | Service                        | Approved |
| BR-038 | Working hours = checkout − checkin − break duration, summed across sessions for split shifts.                                                                                                                            | Plan §1.3              | REQ-014, REQ-075, REQ-077 | Service                        | Approved |
| BR-039 | Attendance corrections follow: employee submits → manager reviews → HR approves or rejects → approved changes recorded with audit history.                                                                               | Plan §3.4              | REQ-044, REQ-068          | Service + Policy               | Approved |
| BR-040 | Notifications are delivered in-app and by email; the admin configures system-wide rules and employees manage personal preferences.                                                                                       | Q3 answer              | REQ-061, REQ-062          | Service + Policy               | Approved |

## Business Rules Approval

| Business Rule ID | Status   |
| ---------------- | -------- |
| BR-001           | Approved |
| BR-002           | Approved |
| BR-003           | Approved |
| BR-004           | Approved |
| BR-005           | Approved |
| BR-006           | Approved |
| BR-007           | Approved |
| BR-008           | Approved |
| BR-009           | Approved |
| BR-010           | Approved |
| BR-011           | Approved |
| BR-012           | Approved |
| BR-013           | Approved |
| BR-014           | Approved |
| BR-015           | Approved |
| BR-016           | Approved |
| BR-017           | Approved |
| BR-018           | Approved |
| BR-019           | Approved |
| BR-020           | Approved |
| BR-021           | Approved |
| BR-022           | Approved |
| BR-023           | Approved |
| BR-024           | Approved |
| BR-025           | Approved |
| BR-026           | Approved |
| BR-027           | Approved |
| BR-028           | Approved |
| BR-029           | Approved |
| BR-030           | Approved |
| BR-031           | Approved |
| BR-032           | Approved |
| BR-033           | Approved |
| BR-034           | Approved |
| BR-035           | Approved |
| BR-036           | Approved |
| BR-037           | Approved |
| BR-038           | Approved |
| BR-039           | Approved |
| BR-040           | Approved |

## Change Log

| Date       | Change                                                                            | Reason                                          |
| ---------- | --------------------------------------------------------------------------------- | ----------------------------------------------- |
| 2026-11-30 | Drafted the business-rule register from the approved requirements.                | Architecture stage after requirements approval. |
| 2026-11-30 | Approved the business-rule register from the approved requirements.               |                                                 |
| 2026-11-30 | Synced rule register statuses from Draft to Approved to match the approval table. | Status consistency after user approval.         |
