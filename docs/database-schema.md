# Database Schema

Status: Draft
Owner: System Architect
Last updated: 2026-11-29

## 1. Scope and Conventions

This draft defines the database schema for the **Leave Management module (MOD-004)**. Employee, attendance, roster, shift and holiday tables belong to other modules and are not designed here; leave tables therefore reference `users` directly and will be re-pointed if MOD-001 introduces an `employees` table.

| Convention   | Rule                                                                                                     |
| ------------ | -------------------------------------------------------------------------------------------------------- |
| Table names  | `snake_case`, plural                                                                                     |
| Primary keys | `bigIncrements('id')` (`unsignedBigInteger`, auto-increment)                                             |
| Foreign keys | `foreignId(...)->constrained()` with explicit `onDelete` behavior                                        |
| Timestamps   | `created_at` / `updated_at` on mutable tables; ledger and audit tables are immutable (`created_at` only) |
| Soft deletes | Not used for leave tables (ADR-007)                                                                      |
| Enums        | Stored as strings, cast with PHP-backed enums in Eloquent (ADR-003)                                      |
| Durations    | `decimal(5,1)` days, half-day = `0.5` (ADR-004)                                                          |
| Dates        | `date` columns in the company time zone (REQ-018)                                                        |
| Money        | Not applicable to this module                                                                            |

## 2. Tables

### 2.1 `leave_types`

| Column                  | Type               | Nullable | Default | Constraints | Notes                                    |
| ----------------------- | ------------------ | -------- | ------- | ----------- | ---------------------------------------- |
| id                      | unsignedBigInteger | No       | auto    | PK          |                                          |
| code                    | string             | No       | —       | unique      | Stable identifier; never reused          |
| name                    | string             | No       | —       |             | Display name                             |
| is_paid                 | boolean            | No       | true    |             | Pending Q1 (type attributes)             |
| is_active               | boolean            | No       | true    |             | Deactivation instead of delete (ADR-007) |
| requires_hr_approval    | boolean            | No       | false   |             | Pending Q4                               |
| created_at / updated_at | timestamp          | No       | —       |             |                                          |

### 2.2 `leave_policies`

One row per leave type.

| Column                  | Type                 | Nullable | Default | Constraints                                  | Notes                   |
| ----------------------- | -------------------- | -------- | ------- | -------------------------------------------- | ----------------------- |
| id                      | unsignedBigInteger   | No       | auto    | PK                                           |                         |
| leave_type_id           | unsignedBigInteger   | No       | —       | FK `leave_types`, unique, on delete restrict |                         |
| entitlement_model       | string               | No       | `fixed` | values: `fixed`, `accrual`, `unlimited`      | Pending Q2              |
| annual_allowance_days   | decimal(5,1)         | Yes      | —       |                                              | For `fixed`; pending Q2 |
| accrual_frequency       | string               | Yes      | —       | values: `monthly`, `quarterly`, `yearly`     | Pending Q2              |
| carry_forward_days      | decimal(5,1)         | Yes      | —       |                                              | Pending Q3              |
| expiry_months           | unsignedSmallInteger | Yes      | —       |                                              | Pending Q3              |
| max_consecutive_days    | decimal(5,1)         | Yes      | —       |                                              | Pending Q5              |
| allow_negative_balance  | boolean              | No       | false   |                                              | Pending Q5              |
| created_at / updated_at | timestamp            | No       | —       |                                              |                         |

### 2.3 `leave_balances`

One row per employee, leave type and balance period.

| Column                  | Type               | Nullable | Default | Constraints                          | Notes                                                         |
| ----------------------- | ------------------ | -------- | ------- | ------------------------------------ | ------------------------------------------------------------- |
| id                      | unsignedBigInteger | No       | auto    | PK                                   |                                                               |
| user_id                 | unsignedBigInteger | No       | —       | FK `users`, on delete restrict       | Employee identity pending MOD-001                             |
| leave_type_id           | unsignedBigInteger | No       | —       | FK `leave_types`, on delete restrict |                                                               |
| period_start            | date               | No       | —       | unique with user_id, leave_type_id   | Period basis pending Q13                                      |
| period_end              | date               | No       | —       |                                      |                                                               |
| opening_balance         | decimal(5,1)       | No       | 0       |                                      | Pending Q2                                                    |
| available_balance       | decimal(5,1)       | No       | 0       |                                      | Maintained in the same transaction as ledger writes (ADR-005) |
| created_at / updated_at | timestamp          | No       | —       |                                      |                                                               |

### 2.4 `leave_requests`

| Column                  | Type               | Nullable | Default           | Constraints                                                                               | Notes                                         |
| ----------------------- | ------------------ | -------- | ----------------- | ----------------------------------------------------------------------------------------- | --------------------------------------------- |
| id                      | unsignedBigInteger | No       | auto              | PK                                                                                        |                                               |
| user_id                 | unsignedBigInteger | No       | —                 | FK `users`, on delete restrict                                                            | Requester                                     |
| leave_type_id           | unsignedBigInteger | No       | —                 | FK `leave_types`, on delete restrict                                                      |                                               |
| start_date              | date               | No       | —                 |                                                                                           | Back-dating pending Q9                        |
| end_date                | date               | No       | —                 | `end_date >= start_date` (app rule)                                                       |                                               |
| duration                | string             | No       | `full`            | values: `full`, `half`                                                                    | Half-day semantics pending Q8                 |
| half_split              | string             | Yes      | —                 | values: `first`, `second`                                                                 | Pending Q8                                    |
| days                    | decimal(5,1)       | No       | —                 |                                                                                           | Computed; weekend/holiday counting pending Q5 |
| note                    | text               | Yes      | —                 |                                                                                           | Optional                                      |
| status                  | string             | No       | `pending_manager` | values: `pending_manager`, `pending_hr`, `approved`, `rejected`, `withdrawn`, `cancelled` | Withdraw/cancel pending Q7                    |
| submitted_by_user_id    | unsignedBigInteger | Yes      | —                 | FK `users`, on delete restrict                                                            | On-behalf applications pending Q7             |
| created_at / updated_at | timestamp          | No       | —                 |                                                                                           |                                               |

### 2.5 `leave_request_steps`

One row per approval level per request; records the chain and decisions.

| Column                  | Type               | Nullable | Default   | Constraints                                                 | Notes                                                      |
| ----------------------- | ------------------ | -------- | --------- | ----------------------------------------------------------- | ---------------------------------------------------------- |
| id                      | unsignedBigInteger | No       | auto      | PK                                                          |                                                            |
| leave_request_id        | unsignedBigInteger | No       | —         | FK `leave_requests`, on delete cascade; unique with `level` |                                                            |
| level                   | string             | No       | `manager` | values: `manager`, `hr`                                     | Second level exists only when policy requires (pending Q4) |
| approver_user_id        | unsignedBigInteger | Yes      | —         | FK `users`, on delete restrict                              | Filled on decision                                         |
| action                  | string             | Yes      | —         | values: `approve`, `reject`                                 | Null while pending                                         |
| comment                 | string             | Yes      | —         |                                                             | Rejection reason requirement pending Q14                   |
| decided_at              | timestamp          | Yes      | —         |                                                             |                                                            |
| created_at / updated_at | timestamp          | No       | —         |                                                             |                                                            |

### 2.6 `leave_balance_transactions`

Immutable ledger (ADR-005).

| Column             | Type               | Nullable | Default | Constraints                                            | Notes                                    |
| ------------------ | ------------------ | -------- | ------- | ------------------------------------------------------ | ---------------------------------------- |
| id                 | unsignedBigInteger | No       | auto    | PK                                                     |                                          |
| leave_balance_id   | unsignedBigInteger | No       | —       | FK `leave_balances`, on delete restrict                |                                          |
| type               | string             | No       | —       | values: `opening`, `adjustment`, `deduction`, `refund` |                                          |
| amount             | decimal(5,1)       | No       | —       |                                                        | Positive or negative; deduction negative |
| reason             | string             | Yes      | —       |                                                        | Mandatory for adjustments (REQ-003)      |
| leave_request_id   | unsignedBigInteger | Yes      | —       | FK `leave_requests`, on delete restrict                | For deductions/refunds                   |
| created_by_user_id | unsignedBigInteger | Yes      | —       | FK `users`, on delete restrict                         | Null for system entries                  |
| created_at         | timestamp          | No       | —       |                                                        | No `updated_at` (immutable)              |

### 2.7 `activity_logs`

Shared audit table. Owned by MOD-008, defined here because MOD-004 depends on it.

| Column        | Type               | Nullable | Default | Constraints                    | Notes                                   |
| ------------- | ------------------ | -------- | ------- | ------------------------------ | --------------------------------------- |
| id            | unsignedBigInteger | No       | auto    | PK                             |                                         |
| actor_user_id | unsignedBigInteger | Yes      | —       | FK `users`, on delete restrict | Null for system events                  |
| subject_type  | string             | No       | —       | index with subject_id          | Morphed subject (e.g., `LeaveRequest`)  |
| subject_id    | unsignedBigInteger | No       | —       |                                |                                         |
| action        | string             | No       | —       |                                | e.g., `leave.created`, `leave.approved` |
| before        | json               | Yes      | —       |                                | Snapshot                                |
| after         | json               | Yes      | —       |                                | Snapshot                                |
| created_at    | timestamp          | No       | —       |                                | No `updated_at` (immutable, REQ-016)    |

## 3. Relationships and ERD

```mermaid
erDiagram
    users ||--o{ leave_requests : "submits"
    users ||--o{ leave_requests : "submitted_by"
    users ||--o{ leave_request_steps : "decides"
    users ||--o{ leave_balances : "owns"
    leave_types ||--|| leave_policies : "has"
    leave_types ||--o{ leave_balances : ""
    leave_types ||--o{ leave_requests : ""
    leave_balances ||--o{ leave_balance_transactions : "ledger"
    leave_requests ||--o{ leave_request_steps : "approval chain"
    leave_requests ||--o{ leave_balance_transactions : "deductions"
```

Eloquent relationship types:

| From                    | To                         | Relationship                                   |
| ----------------------- | -------------------------- | ---------------------------------------------- |
| LeaveType               | LeavePolicy                | `hasOne` / `belongsTo`                         |
| LeaveType               | LeaveBalance, LeaveRequest | `hasMany`                                      |
| User                    | LeaveRequest               | `hasMany` (requester), `hasMany` (submittedBy) |
| LeaveRequest            | User                       | `belongsTo`                                    |
| LeaveRequest            | LeaveRequestStep           | `hasMany`; step `belongsTo`                    |
| LeaveRequestStep        | User                       | `belongsTo` (approver)                         |
| LeaveBalance            | LeaveBalanceTransaction    | `hasMany`                                      |
| LeaveBalanceTransaction | LeaveRequest               | `belongsTo` (nullable)                         |
| ActivityLog             | subject                    | `morphTo` / `morphMany`                        |

## 4. Indexes and Unique Constraints

| Table                      | Index / constraint | Columns                                    | Justification                                             |
| -------------------------- | ------------------ | ------------------------------------------ | --------------------------------------------------------- |
| leave_types                | unique             | `code`                                     | Stable identifiers, no duplicates                         |
| leave_policies             | unique             | `leave_type_id`                            | One policy per type                                       |
| leave_policies             | FK index           | `leave_type_id`                            | Constraint lookup                                         |
| leave_balances             | unique             | `user_id`, `leave_type_id`, `period_start` | One balance per employee/type/period                      |
| leave_balances             | FK index           | `leave_type_id`                            | Balance-by-type queries                                   |
| leave_requests             | index              | `user_id`                                  | Own history (REQ-010)                                     |
| leave_requests             | index              | `status`                                   | Pending inboxes and filters                               |
| leave_requests             | index              | `user_id`, `start_date`, `end_date`        | Overlap detection (EC-01, pending Q11) and period filters |
| leave_requests             | FK index           | `leave_type_id`, `submitted_by_user_id`    | Constraint lookup and on-behalf filtering                 |
| leave_request_steps        | unique             | `leave_request_id`, `level`                | One decision per level; concurrency safety (REQ-017)      |
| leave_request_steps        | FK index           | `approver_user_id`                         | Approval inbox                                            |
| leave_balance_transactions | FK index           | `leave_balance_id`, `leave_request_id`     | Ledger reads per balance/request                          |
| activity_logs              | index              | `subject_type`, `subject_id`               | Per-subject audit views                                   |
| activity_logs              | FK index           | `actor_user_id`                            | Per-actor audit                                           |

## 5. Referential Actions and Data Integrity

| Rule                     | Behavior                                                                                                |
| ------------------------ | ------------------------------------------------------------------------------------------------------- |
| Deleting a leave type    | Restricted while referenced; deactivation via `is_active` only (ADR-007)                                |
| Deleting a user          | Restricted for requests, balances, decisions, ledger rows                                               |
| Deleting a leave request | `leave_request_steps` cascade; ledger rows restricted (financial auditability)                          |
| Status/balance coupling  | Request status change and balance deduction share one DB transaction (REQ-008, REQ-017)                 |
| Immutability             | `leave_balance_transactions` and `activity_logs` have no update/delete routes or `updated_at` (REQ-016) |

## 6. Migration Order

1. `create_leave_types_table`
2. `create_leave_policies_table`
3. `create_leave_balances_table`
4. `create_leave_requests_table`
5. `create_leave_request_steps_table`
6. `create_leave_balance_transactions_table`
7. `create_activity_logs_table` (MOD-008, placed here for leave dependency)

Data migration notes: none (greenfield). If MOD-001 later introduces an `employees` table, `leave_requests.user_id` and `leave_balances.user_id` will be re-pointed via new migrations; no data loss expected.

## Change Log

| Date       | Change                                              | Reason                                           |
| ---------- | --------------------------------------------------- | ------------------------------------------------ |
| 2026-11-29 | Created draft schema for Leave Management (MOD-004) | Project Manager flagged this document as missing |
