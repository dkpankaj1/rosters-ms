# Employee Roster, Attendance & Leave Management System

## 1. Main Modules

### 1.1 Employee Management

- Employee profiles and employee ID.
- Department and designation management.
- Reporting manager assignment.
- Employee status and employment details.

### 1.2 Roster Management

- Daily, weekly and monthly roster scheduling.
- Flexible shift assignment.
- Employee shift allocation.
- Roster publishing and modification.
- Shift swap requests.
- Scheduling conflict detection.

### 1.3 Attendance Management

- Employee self check-in/check-out.
- Admin/HR manual attendance.
- Working hours calculation.
- Late arrival and early departure tracking.
- Overtime calculation.
- Attendance correction requests.

### 1.4 Leave Management

- Leave types and policies.
- Leave balance management.
- Leave application and approval.
- Half-day and full-day leave.
- Leave history and reports.

### 1.5 Shift Management

- Custom shift creation.
- Flexible start and end times.
- Break duration configuration.
- Overnight shift support.
- Shift grace period configuration.

### 1.6 Holiday Management

- Public and company holidays.
- Department-wise holidays.
- Weekly off configuration.
- Holiday calendar.

### 1.7 Reports & Analytics

- Daily and monthly attendance reports.
- Employee-wise attendance reports.
- Leave utilization reports.
- Late arrival and overtime reports.
- Department-wise analytics.

### 1.8 User & Access Management

- Super Admin, HR, Manager and Employee roles.
- Role-based permissions.
- Approval workflows.
- Activity logs and audit history.

---

## 2. System Architecture

### Technology Stack

| Layer          | Technology              |
| -------------- | ----------------------- |
| Backend        | Laravel 13 / PHP        |
| Frontend       | React.js                |
| Integration    | Inertia.js              |
| Database       | MySQL                   |
| UI Framework   | Tailwind CSS            |
| Authentication | Laravel Authentication  |
| Authorization  | Laravel Policies / RBAC |
| Deployment     | Ubuntu, Nginx, PHP-FPM  |

### Architecture Flow

```text
        Admin / HR / Manager / Employee
                       |
                       |
              React + Inertia.js
                       |
                       |
                  Laravel
                       |
          -------------------------
          |          |            |
       Roster    Attendance      Leave
       Module      Module       Module
          |          |            |
          -------------------------
                       |
                    MySQL
                       |
              Reports & Analytics
```

### Application Structure

- **Admin Panel:** Manage employees, shifts, rosters, attendance and leave.
- **Manager Panel:** Manage team schedules, attendance and approvals.
- **Employee Portal:** View roster, mark attendance and apply for leave.
- **Mobile Responsive:** Accessible from smartphones, tablets and desktops.

---

## 3. Important Business Workflows

### 3.1 Roster Workflow

1. HR creates shift templates.
2. HR selects department and employees.
3. Assigns flexible shifts to employees.
4. System validates scheduling conflicts.
5. HR publishes the roster.
6. Employees view their assigned schedules.
7. Manager can approve shift swap requests.

**Flow:**

```text
Create Shift
     |
Create Roster
     |
Assign Employees
     |
Validate Conflicts
     |
Publish Roster
     |
Employee Views Schedule
```

### 3.2 Attendance Workflow

1. Employee checks in through the employee portal.
2. System records the server timestamp.
3. System compares attendance with the assigned roster.
4. Employee checks out after completing work.
5. System calculates working hours, late arrival and overtime.
6. HR can manually create or correct attendance.
7. Attendance corrections follow an approval workflow.

**Flow:**

```text
Employee Check-In
        |
Record Timestamp
        |
Employee Check-Out
        |
Calculate Working Hours
        |
Calculate Late / Overtime
        |
Update Attendance
```

### 3.3 Leave Workflow

1. Employee submits a leave request.
2. System validates leave balance.
3. Manager receives the approval request.
4. Manager approves or rejects the request.
5. HR completes approval if required.
6. Approved leave updates leave balance.
7. Attendance and roster reflect approved leave.

**Flow:**

```text
Leave Application
        |
Validate Leave Balance
        |
Manager Approval
        |
HR Approval (If Required)
        |
Update Leave Balance
        |
Update Attendance / Roster
```

### 3.4 Attendance Correction Workflow

1. Employee submits an attendance correction request.
2. Manager reviews the request.
3. HR approves or rejects it.
4. Approved changes are recorded with an audit history.

### 3.5 Notification Workflow

- Notify employees when a roster is published.
- Notify employees when their shift changes.
- Notify managers about pending leave requests.
- Notify employees about leave approval or rejection.
- Send reminders for missing check-outs.

---

## Project Scope

**Target Organization:** 50–200 Employees

**Shift Pattern:** Flexible Shifts

**Attendance Methods:** Employee Self-Service + HR/Admin

**Platform:** Responsive Web Application

**Core Objective:** Centralize employee scheduling, attendance tracking, leave management and HR reporting in one application.
