Solution Name: Leave Tracker
Tier: Tier 1
End users: All employees (Employee, ~150 people) · Line managers (Manager, ~20 people) · HR (Admin, ~3 people). Peak concurrency: 40.
Sensitivity: Internal Only.

Problem
Leave requests happen over email and get lost. Managers can't see their team's upcoming time off, and HR reconciles balances by hand in a spreadsheet at year-end.

Proposed solution
Internal web app where employees request leave, managers approve or decline, and everyone sees an accurate running balance. HR manages leave types and the annual allowance.

Entities (likely)
LeaveRequest — employee (app user), leave type, start date, end date, day count, status (pending/approved/declined/cancelled), decided-by, decided date
LeaveBalance — employee, leave type, annual allowance, used days, remaining (computed)
LeaveType — small reference table (Annual, Sick, Unpaid, etc.) managed in Admin
User — framework Users table (Entra oid + display name + email)

Roles
Employee — submit a leave request, view own requests + balance, cancel a pending request
Manager — approve/decline requests from direct reports, view team calendar
Admin — HR. Manage leave types + annual allowances, adjust balances (audit-trail only), view all requests

Testable acceptance criteria
Employee can submit a request in <= 4 fields (type, start, end, note) and one click
Submitting a request that exceeds the remaining balance returns a clear validation error
Manager only sees and decides requests from their own direct reports (manager relationship from Users table)
A non-manager attempting to approve a request -> 403 Forbidden
Anonymous request -> 401
Cancelling a request soft-deletes it (audit trail retained)

Constraints / out of scope
No payroll integration
No public-holiday calendar auto-population (HR enters manually for v1)
No carry-over rules engine (simple annual reset for v1)
No org-chart visualisation
No external audience

Approved integrations
Microsoft Entra ID (auth)
Azure App Service + Azure SQL + Key Vault + Application Insights
No other external systems
