---
title: Composite NGOERP Platform Overview
role: All Users
apps_involved: ERPNext, HRMS, NGOERP
lms_course: Platform Overview
last_updated: 2026-11-26
---

## Integrated functionality
The NGOERP platform blends **ERPNext** core modules (Accounts, Stock, Assets), **HRMS** features (Employee, Payroll, Attendance), and **NGOERP** customisations (Donor & Grant management, Project operations, AnyFlow workflows). Users interact with a single Desk where all relevant DocTypes appear, regardless of their originating app.

### Key combined workflows
1. **Donor → Grant → Project → Expense**
   - A donor is recorded in the **Donor** DocType (ERPNext). NGOERP adds a *Donor Category* and links the donor to a **Grant Proposal**. The approved grant creates a **NGO Project**. Expenses for the project are entered via **Expense Claim**, which follows the standard ERPNext workflow but includes NGO‑specific fields such as *Funding Source*.
2. **Project budgeting and accounting**
   - NGOERP’s **Project Budget** and **Project Budget Line** feed directly into the ERPNext **Chart of Accounts** via the **Account** custom fields *Fund Code* and *Funding Source*. When a **Journal Entry** is posted, the system validates the linked project budget.
3. **Human resources for field projects**
   - HRMS employees are assigned to projects using the **Project Activity** DocType. Attendance and leave are tracked as usual, but the payroll calculation respects the project‑specific *Funding Source* to allocate costs correctly.
4. **Asset management aligned with projects**
   - Assets created in ERPNext can be linked to a **NGO Project**. Depreciation schedules are optional (marked *Upcoming*), but maintenance and movement logs are fully functional.

## User‑centric view
All of the above appears in functional sections of the documentation – *Donor & Grant Management*, *Project Operations*, *Financial Accounting*, *Human Resources*, *Asset Management*, and *Inventory & Stock*. The docs do not separate ERPNext, HRMS, or NGOERP by app; they describe **what the user accomplishes**, showing the combined behavior of the underlying apps.

## Future / Disabled features
Modules such as **Sales**, **POS**, **Coupon Code**, and **Subscription** are disabled for the composite site and are noted as *Future* where relevant.
