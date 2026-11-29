# Business Rules

Status: Draft
Owner: System Architect
Last updated: 2026-11-29

## 1. Scope

Business rules for the **Leave Management module (MOD-004)**. Rules that depend on unanswered policy questions are marked `Draft (pending Q#)` and stay unapproved until the user answers.

## 2. Rule Register

| ID     | Rule                                                                                                                                         | Source                           | Related requirements    | Enforced at                                       | Status                           | Approved on |
| ------ | -------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------- | ----------------------- | ------------------------------------------------- | -------------------------------- | ----------- |
| BR-001 | A leave request can only use an active leave type.                                                                                           | `project_plan.md` §1.4           | REQ-001, REQ-004        | Form Request + service                            | Draft                            | —           |
| BR-002 | `end_date` must be on or after `start_date`. A half-day request covers a single day (start = end); the split is defined per Q8.              | `project_plan.md` §1.4           | REQ-004, REQ-005        | Validation + service                              | Draft (pending Q8)               | —           |
| BR-003 | Available balance is validated when a request is submitted and re-validated when it is approved.                                             | `project_plan.md` §3.3 step 2    | REQ-006, REQ-008        | Service (action)                                  | Draft                            | —           |
| BR-004 | The approval chain is: reporting manager first level; HR final level when the leave policy requires it. The trigger criteria are pending Q4. | `project_plan.md` §3.3 steps 3–5 | REQ-007                 | Service (action) + policy                         | Draft (pending Q4)               | —           |
| BR-005 | Approved leave reduces the balance exactly once, in the same database transaction as the status change.                                      | `project_plan.md` §3.3 step 6    | REQ-008, REQ-017        | Service + database transaction                    | Draft                            | —           |
| BR-006 | A rejected or withdrawn request causes no deduction. Cancelling an approved request refunds the deducted balance.                            | `project_plan.md` §3.3           | REQ-008, EC-05          | Service                                           | Draft (pending Q7)               | —           |
| BR-007 | Balance adjustments require a mandatory reason and record the actor and before/after values.                                                 | `project_plan.md` §1.4, §1.8     | REQ-003, REQ-013        | Form Request + service + audit                    | Draft                            | —           |
| BR-008 | A manager can decide only requests of their own team (first level); HR/Super Admin decide the final level.                                   | `project_plan.md` §1.8           | REQ-007, REQ-015        | Policy                                            | Draft (pending ASM-002, MOD-001) | —           |
| BR-009 | Audit and ledger records are immutable through the application.                                                                              | `project_plan.md` §1.8           | REQ-013, REQ-016        | No update/delete routes; schema (no `updated_at`) | Draft                            | —           |
| BR-010 | Weekends, holidays and weekly offs within a leave range are deducted from the balance only if the policy says so.                            | `project_plan.md` §1.4           | REQ-006, REQ-008, EC-03 | Service (days computation)                        | Draft (pending Q5)               | —           |
| BR-011 | A balance may not go negative unless the leave type's policy allows it.                                                                      | `project_plan.md` §1.4           | REQ-006, EC-11          | Service                                           | Draft (pending Q5)               | —           |
| BR-012 | Overlapping leave requests of the same employee are either blocked or allowed with a warning.                                                | `project_plan.md` §1.4           | REQ-004, REQ-006, EC-01 | Service                                           | Draft (pending Q11)              | —           |
| BR-013 | Managers are notified of pending requests; employees are notified of decisions. Channels are pending Q12.                                    | `project_plan.md` §3.5           | REQ-012                 | Service (notification)                            | Draft (pending Q12)              | —           |

## 3. Enforcement Notes

- Validation rules live in Form Requests; state-dependent rules (balance, overlap, chain level) live in actions so they are never duplicated.
- Database-level guarantees: unique step per level (one decision per level), transactions for status + balance changes, immutable ledger/audit tables.
- No rule is `Approved` yet; all remain Draft until the user approves the requirements.

## Change Log

| Date       | Change                                                     | Reason                                           |
| ---------- | ---------------------------------------------------------- | ------------------------------------------------ |
| 2026-11-29 | Created draft rule register for Leave Management (MOD-004) | Project Manager flagged this document as missing |
