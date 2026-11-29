# API Design

Status: Draft
Owner: System Architect
Last updated: 2026-11-29

## 1. Routing and Versioning Conventions

- The application is an Inertia SPA (ADR-001). Endpoints are web routes in `routes/web.php` that return `Inertia::render()` or redirect back with flash data.
- No versioned JSON API is introduced for the Leave module; internal SPA traffic only.
- Route names follow `leave.*`. Frontend navigation uses Wayfinder-generated helpers from `@/actions` and `@/routes`; hardcoded URLs are not used.
- Controllers live in `app/Http/Controllers/Leave`.
- Middleware: `web`, `auth`. Authorization is enforced by policy abilities on every action (REQ-015); role-based middleware is added when MOD-008 defines role storage.
- Route model binding uses `leaveRequest`, `leaveType`, `leaveBalance` parameter names.

## 2. Endpoints

| Method | URI                                          | Route name                   | Controller@action                    | Middleware | Ability         | Requirement      |
| ------ | -------------------------------------------- | ---------------------------- | ------------------------------------ | ---------- | --------------- | ---------------- |
| GET    | `/leave`                                     | `leave.index`                | LeaveRequestController@index         | web, auth  | `viewAny` (own) | REQ-010          |
| GET    | `/leave/{leaveRequest}`                      | `leave.show`                 | LeaveRequestController@show          | web, auth  | `view`          | REQ-010          |
| POST   | `/leave`                                     | `leave.store`                | LeaveRequestController@store         | web, auth  | `create`        | REQ-004, REQ-006 |
| POST   | `/leave/{leaveRequest}/withdraw`             | `leave.withdraw`             | LeaveRequestController@withdraw      | web, auth  | `withdraw`      | Pending Q7       |
| GET    | `/leave/balances`                            | `leave.balances.index`       | LeaveBalanceController@index         | web, auth  | `viewAny` (own) | REQ-003          |
| GET    | `/leave/approvals`                           | `leave.approvals.index`      | LeaveApprovalController@index        | web, auth  | `reviewAny`     | REQ-007          |
| POST   | `/leave/{leaveRequest}/approve`              | `leave.approve`              | LeaveApprovalController@approve      | web, auth  | `approve`       | REQ-007, REQ-008 |
| POST   | `/leave/{leaveRequest}/reject`               | `leave.reject`               | LeaveApprovalController@reject       | web, auth  | `reject`        | REQ-007          |
| GET    | `/leave/admin`                               | `leave.admin.index`          | AdminLeaveController@index           | web, auth  | `viewAll`       | REQ-010          |
| GET    | `/leave/types`                               | `leave.types.index`          | LeaveTypeController@index            | web, auth  | `viewAny`       | REQ-001          |
| POST   | `/leave/types`                               | `leave.types.store`          | LeaveTypeController@store            | web, auth  | `create`        | REQ-001          |
| PATCH  | `/leave/types/{leaveType}`                   | `leave.types.update`         | LeaveTypeController@update           | web, auth  | `update`        | REQ-001          |
| PATCH  | `/leave/types/{leaveType}/activation`        | `leave.types.activation`     | LeaveTypeController@toggleActivation | web, auth  | `update`        | REQ-001          |
| PUT    | `/leave/types/{leaveType}/policy`            | `leave.types.policy.update`  | LeavePolicyController@update         | web, auth  | `update`        | REQ-002          |
| GET    | `/leave/balances/admin`                      | `leave.balances.admin.index` | AdminLeaveBalanceController@index    | web, auth  | `viewAll`       | REQ-003          |
| POST   | `/leave/balances/{leaveBalance}/adjustments` | `leave.balances.adjust`      | AdminLeaveBalanceController@adjust   | web, auth  | `adjust`        | REQ-003          |
| GET    | `/leave/reports`                             | `leave.reports.index`        | LeaveReportController@index          | web, auth  | `viewAny`       | REQ-011          |
| GET    | `/leave/audit`                               | `leave.audit.index`          | LeaveAuditController@index           | web, auth  | `viewAudit`     | REQ-013          |

## 3. Validation Rules

### Store leave request (`leave.store`)

| Field         | Rules                                              | Notes                        |
| ------------- | -------------------------------------------------- | ---------------------------- |
| leave_type_id | `required`, `exists:leave_types,id,is_active,true` | REQ-001                      |
| start_date    | `required`, `date`                                 | Back-dating rules pending Q9 |
| end_date      | `required`, `date`, `after_or_equal:start_date`    | BR-002                       |
| duration      | `required`, `in:full,half`                         | REQ-005                      |
| half_split    | `required_if:duration,half`, `in:first,second`     | Pending Q8                   |
| note          | `nullable`, `string`, `max:1000`                   |                              |

Service-level checks (in `SubmitLeaveRequest` action, not Form Request):

- Sufficient available balance for the computed `days` (REQ-006).
- Overlap with existing requests of the same employee (pending Q11).
- `days` computation and weekend/holiday counting (pending Q5).

### Approval decision (`leave.approve` / `leave.reject`)

| Field   | Rules                                         | Notes                   |
| ------- | --------------------------------------------- | ----------------------- |
| comment | `nullable` / `required`, `string`, `max:1000` | Requirement pending Q14 |

Service-level checks: actor holds the level that is next in the chain; balance re-validated on approval (REQ-006, EC-02).

### Balance adjustment (`leave.balances.adjust`)

| Field  | Rules                             | Notes   |
| ------ | --------------------------------- | ------- |
| amount | `required`, `numeric`, `not_in:0` |         |
| reason | `required`, `string`, `max:255`   | REQ-003 |

### Leave type and policy

| Field                                                           | Rules                                                     |
| --------------------------------------------------------------- | --------------------------------------------------------- |
| code                                                            | `required`, `string`, `max:50`, `unique:leave_types,code` |
| name                                                            | `required`, `string`, `max:100`                           |
| is_paid, is_active, requires_hr_approval                        | `sometimes`, `boolean`                                    |
| entitlement_model                                               | `required`, `in:fixed,accrual,unlimited` (pending Q2)     |
| annual_allowance_days, max_consecutive_days, carry_forward_days | `nullable`, `numeric`, `min:0` (pending Q2, Q3, Q5)       |
| accrual_frequency                                               | `nullable`, `in:monthly,quarterly,yearly` (pending Q2)    |
| expiry_months                                                   | `nullable`, `integer`, `min:1` (pending Q3)               |
| allow_negative_balance                                          | `sometimes`, `boolean` (pending Q5)                       |

## 4. Response Shapes

Inertia pages (props described per page; exact components live in `resources/js/pages`):

| Page                  | Props                             |
| --------------------- | --------------------------------- |
| `Leave/Index`         | `requests` (paginator), `filters` |
| `Leave/Show`          | `request`, `steps`, `balances`    |
| `Leave/Balances`      | `balances`                        |
| `Leave/Approvals`     | `pending` (paginator)             |
| `Leave/Admin`         | `requests` (paginator), `filters` |
| `Leave/Types`         | `types`, `policies`               |
| `Leave/BalancesAdmin` | `balances` (paginator), `filters` |
| `Leave/Reports`       | `report` rows, `filters`          |
| `Leave/Audit`         | `logs` (paginator), `filters`     |

- Successful POST/PATCH/PUT actions redirect back or to the relevant page with a flash message (`success` / `info`).
- Failure on POST returns 422 with validation errors and the previous Inertia page state.

## 5. Error Format, Pagination, Filtering, Sorting

- **Error format:** standard Inertia/Laravel — `errors: { field: [messages] }` for 422; 403 aborts render the Inertia error page; flash props for business-rule failures.
- **Pagination:** Laravel paginator; links rendered client-side from `links`/`meta`; per-page default 15 (leave history) with `per_page` query parameter.
- **Filtering:** query parameters `employee`, `leave_type`, `status`, `from`, `to`; applied via model scopes, never raw SQL.
- **Sorting:** `sort` (whitelisted columns per page) and `direction` (`asc`/`desc`).

## Change Log

| Date       | Change                                                  | Reason                                           |
| ---------- | ------------------------------------------------------- | ------------------------------------------------ |
| 2026-11-29 | Created draft API design for Leave Management (MOD-004) | Project Manager flagged this document as missing |
