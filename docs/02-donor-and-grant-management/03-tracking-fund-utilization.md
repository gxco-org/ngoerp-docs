---
title: Tracking Fund Utilization
role: Fundraising Staff, Admin
apps_involved: ERPNext, NGOERP
lms_course: Donor & Grant Management
last_updated: 2026-11-26
---

## Built‑in behavior
The **Donor Project** DocType links a donor to a grant. Users open a grant and click **Fund Utilization** to see a table of expenses, payments, and remaining balance. The table aggregates amounts from **Expense Claim**, **Purchase Invoice**, and **Payment Entry** records linked to the project.

## Customisation
NGOERP adds a **Utilization Percentage** field that calculates `total_spent / approved_amount * 100`. Permissions are limited to **Fundraising Staff** and **NGOERP Admin** (see `role_permissions.py`). The view includes a **Donor Impact** chart that shows spending by program.

## Future / Disabled
None.
