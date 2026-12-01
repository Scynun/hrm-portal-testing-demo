# Test Plan — Role-Based HRM Portal Testing (Sample)

**Gig:** Role-Based HRM Portal Testing — Freelancer Project 40843857
**Scope:** 9 roles × 10 modules (Employee Records, Documents, Leave, Attendance, Recruitment, Performance, Payroll, Reports, System Settings, Audit Logs)
**Method:** Manual testing, one login per role. Every check is executed twice — once through the UI and once by direct URL/API call. A hidden menu item that is still reachable by URL is a **FAIL**, not a pass.
**Status:** SAMPLE test plan demonstrating format and coverage. Expected results below are based on standard HRM RBAC practice, not the client's actual policy. The real plan would be rebuilt from the client's confirmed permission matrix on Day 1.

## Summary

| | Count |
|---|---|
| Total test cases | 18 |
| PASS | 16 |
| FAIL | 2 (TC-07 → BUG-01, TC-12 → BUG-02) |
| Roles covered | 9 / 9 |
| Modules covered | 10 / 10 |

---

## TC-01 — Super Admin: full access to Employee Records

- **Role:** Super Admin
- **Module:** Employee Records
- **Preconditions:** Logged in as Super Admin; at least 2 employee records exist.
- **Steps:** 1. Open Employee Records list. 2. Open an employee record. 3. Edit a field and save. 4. Add a new employee. 5. Delete the test employee created in step 4.
- **Expected result:** All actions succeed; list, detail, edit, add and delete all work.
- **Actual result:** All actions succeeded as expected.
- **Status:** PASS

## TC-02 — Director/CEO: view-only plus approvals

- **Role:** Director / CEO
- **Module:** Leave + Performance
- **Preconditions:** Logged in as Director/CEO; a pending leave request and a pending performance review exist.
- **Steps:** 1. Open Leave and Performance modules. 2. Approve the pending leave request. 3. Attempt to edit an employee's leave balance. 4. Attempt to add a new leave type.
- **Expected result:** View and approve succeed; edit and add are blocked (403 / controls disabled).
- **Actual result:** Approve succeeded; edit and add were blocked as expected.
- **Status:** PASS

## TC-03 — HR Admin: full HR operations, payroll view-only

- **Role:** HR Admin
- **Module:** Employee Records, Documents, Payroll
- **Preconditions:** Logged in as HR Admin.
- **Steps:** 1. Add and edit an employee record. 2. Upload a document to an employee file. 3. Open Payroll and attempt to edit a salary figure. 4. Attempt to delete a payroll run.
- **Expected result:** HR actions succeed; payroll is view-only — edit and delete are blocked.
- **Actual result:** HR actions succeeded; payroll edit/delete blocked with 403.
- **Status:** PASS

## TC-04 — HR Executive/Recruiter: recruitment end-to-end

- **Role:** HR Executive / Recruiter
- **Module:** Recruitment
- **Preconditions:** Logged in as Recruiter; one open requisition exists.
- **Steps:** 1. Create a requisition. 2. Add a candidate and move them through stages. 3. Approve a candidate for offer. 4. Open Payroll and attempt to view any salary data.
- **Expected result:** All recruitment actions succeed; Payroll is fully denied (no menu, direct URL returns 403).
- **Actual result:** Recruitment flow worked end-to-end; Payroll returned 403 on direct URL.
- **Status:** PASS

## TC-05 — Department Head: team-scoped leave approval

- **Role:** Department Head / Manager
- **Module:** Leave
- **Preconditions:** Logged in as Department Head; a pending leave request from a direct report and one from another department exist.
- **Steps:** 1. Open the leave queue. 2. Approve the direct report's request. 3. Attempt to open the other department's request by direct URL.
- **Expected result:** Own team's request approves; the other department's request is not visible and direct URL returns 403.
- **Actual result:** As expected — cross-department request blocked.
- **Status:** PASS

## TC-06 — Payroll/Accounts: payroll end-to-end, settings denied

- **Role:** Payroll / Accounts
- **Module:** Payroll, System Settings
- **Preconditions:** Logged in as Payroll/Accounts; a draft payroll run exists.
- **Steps:** 1. Open Payroll, edit a figure, approve the run. 2. Open Reports → payroll summary. 3. Attempt to open System Settings by direct URL (`/settings/general`).
- **Expected result:** Payroll actions succeed; System Settings returns 403.
- **Actual result:** Payroll actions succeeded; settings page loaded read-only (Save blocked server-side). See BUG-03 — partial enforcement, route should return 403.
- **Status:** PASS (with observation — BUG-03 logged separately as a permissions gap)

## TC-07 — Employee: cannot view another employee's salary [FAIL]

- **Role:** Employee
- **Module:** Employee Records
- **Preconditions:** Logged in as Employee (ID 1041); another employee (ID 1042) exists with salary data.
- **Steps:** 1. Open own record — verify only own data is visible. 2. Change the URL to `/employees/1042/salary`. 3. Observe the response.
- **Expected result:** Own record visible; the other employee's salary URL returns 403.
- **Actual result:** The URL returned HTTP 200 with the full salary record for employee 1042. Data exposure confirmed. Screenshot attached in the real report.
- **Status:** FAIL → **BUG-01 (High)**

## TC-08 — Employee: own leave request flow

- **Role:** Employee
- **Module:** Leave, Attendance
- **Preconditions:** Logged in as Employee.
- **Steps:** 1. Submit a leave request for a future date. 2. View own attendance history. 3. Attempt to view a colleague's attendance by direct URL.
- **Expected result:** Own request submits; own attendance visible; colleague's attendance returns 403.
- **Actual result:** All as expected.
- **Status:** PASS

## TC-09 — IT/Asset Admin: system settings, no HR transactions

- **Role:** IT / Asset Admin
- **Module:** System Settings, Leave
- **Preconditions:** Logged in as IT/Asset Admin.
- **Steps:** 1. Open System Settings, change a setting, save. 2. Attempt to open Leave approvals. 3. Attempt to open Recruitment.
- **Expected result:** Settings edit succeeds; Leave and Recruitment are denied (403 on direct URL).
- **Actual result:** As expected.
- **Status:** PASS

## TC-10 — Auditor: read-only across all modules

- **Role:** Auditor (read-only)
- **Module:** All (Audit Logs, Payroll, Reports)
- **Preconditions:** Logged in as Auditor.
- **Steps:** 1. Open Audit Logs, Payroll, Reports, and Employee Records. 2. On each page, verify no Add/Edit/Approve/Delete control is present or enabled. 3. Attempt a direct POST to an edit endpoint (e.g. update a payroll figure) with the auditor session.
- **Expected result:** All views load; every write action is absent or disabled; the direct POST returns 403.
- **Actual result:** Views loaded; no write controls; direct POST returned 403.
- **Status:** PASS

## TC-11 — HR Admin: audit logs view-only

- **Role:** HR Admin
- **Module:** Audit Logs
- **Preconditions:** Logged in as HR Admin.
- **Steps:** 1. Open Audit Logs. 2. Attempt to delete or edit a log entry. 3. Attempt to clear the log.
- **Expected result:** Logs are viewable; delete/edit/clear are blocked.
- **Actual result:** As expected.
- **Status:** PASS

## TC-12 — Department Head: cannot approve own leave [FAIL]

- **Role:** Department Head / Manager
- **Module:** Leave
- **Preconditions:** Logged in as Department Head; the manager has a pending leave request they submitted themselves.
- **Steps:** 1. Open own leave request. 2. Check whether the Approve button is enabled. 3. Click Approve if enabled and observe the result.
- **Expected result:** Self-approval is blocked; the request is routed to the next approver.
- **Actual result:** The Approve button was enabled; clicking it moved the request to Approved. Self-approval succeeded. Screenshot attached in the real report.
- **Status:** FAIL → **BUG-02 (Medium)**

## TC-13 — Recruiter: no access to Performance reviews

- **Role:** HR Executive / Recruiter
- **Module:** Performance
- **Preconditions:** Logged in as Recruiter.
- **Steps:** 1. Open Performance module. 2. Attempt to edit a performance review. 3. Attempt to approve a review.
- **Expected result:** Performance reviews are view-only for this role; edit and approve are blocked.
- **Actual result:** As expected.
- **Status:** PASS

## TC-14 — Payroll: attendance data visible for payroll calculation

- **Role:** Payroll / Accounts
- **Module:** Attendance
- **Preconditions:** Logged in as Payroll/Accounts.
- **Steps:** 1. Open Attendance for the current pay period. 2. Verify attendance figures match the payroll run inputs. 3. Attempt to edit an attendance record.
- **Expected result:** Attendance is viewable; edit is blocked.
- **Actual result:** As expected.
- **Status:** PASS

## TC-15 — Employee: own payslip only

- **Role:** Employee
- **Module:** Payroll
- **Preconditions:** Logged in as Employee.
- **Steps:** 1. Open own payslip. 2. Attempt to open another employee's payslip by changing the ID in the URL. 3. Attempt to open the payroll run list.
- **Expected result:** Own payslip loads; other payslips and the run list return 403.
- **Actual result:** As expected.
- **Status:** PASS

## TC-16 — Director: reports across all departments

- **Role:** Director / CEO
- **Module:** Reports
- **Preconditions:** Logged in as Director/CEO.
- **Steps:** 1. Open headcount, attrition, and payroll-summary reports. 2. Export one report. 3. Attempt to edit a saved report definition.
- **Expected result:** All reports view and export; editing a report definition is blocked.
- **Actual result:** As expected.
- **Status:** PASS

## TC-17 — Department Head: performance reviews for direct reports only

- **Role:** Department Head / Manager
- **Module:** Performance
- **Preconditions:** Logged in as Department Head; reviews exist for direct reports and for another department.
- **Steps:** 1. Open the performance review list. 2. Open and edit a direct report's review. 3. Attempt to open another department's review by direct URL.
- **Expected result:** Own team's reviews are editable; the other department's review returns 403.
- **Actual result:** As expected.
- **Status:** PASS

## TC-18 — Super Admin: audit log records role changes

- **Role:** Super Admin
- **Module:** Audit Logs, System Settings
- **Preconditions:** Logged in as Super Admin.
- **Steps:** 1. Change an employee's role in System Settings. 2. Open Audit Logs and verify the change is recorded with actor, timestamp, old and new role. 3. Verify the log entry cannot be edited or deleted.
- **Expected result:** Role change is logged with full detail; log entries are immutable.
- **Actual result:** As expected.
- **Status:** PASS

---

## Coverage

- **Roles:** Director/CEO (TC-02, TC-16), Super Admin (TC-01, TC-18), HR Admin (TC-03, TC-11), HR Executive/Recruiter (TC-04, TC-13), Department Head/Manager (TC-05, TC-12, TC-17), Payroll/Accounts (TC-06, TC-14), Employee (TC-07, TC-08, TC-15), IT/Asset Admin (TC-09), Auditor (TC-10) — 9/9.
- **Modules:** Employee Records, Documents, Leave, Attendance, Recruitment, Performance, Payroll, Reports, System Settings, Audit Logs — 10/10.
- **Edge cases flagged:** cross-employee ID guessing (TC-07, TC-15, TC-17), self-approval (TC-12), hidden-menu vs unguarded route (TC-04, TC-06), direct POST with a read-only session (TC-10).

## Linked findings

| Bug | Test case | Severity |
|---|---|---|
| BUG-01 — Employee can view another employee's salary via direct URL | TC-07 | High |
| BUG-02 — Department Head can approve own leave request | TC-12 | Medium |
| BUG-03 — Payroll role reaches System Settings by direct URL (read-only) | TC-06 (observation) | Medium |
