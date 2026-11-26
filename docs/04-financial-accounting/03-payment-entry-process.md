---
title: Payment Entry Process
role: Accounts Users, Admin
apps_involved: ERPNext, NGOERP
lms_course: Financial Accounting
last_updated: 2026-11-26
---

## Built‑in behavior
The **Payment Entry** DocType records a payment against a **Sales Invoice**, **Purchase Invoice**, or **Expense Claim**. Users select the **Party Type** (Customer or Supplier), the party, the **Payment Type** (Receive or Pay), and the **Paid From** and **Paid To** accounts. After entering the amount, the entry is submitted, creating a **GL Entry** and updating the linked invoice status.

## Customisation
NGOERP adds a **Funding Source** field that links the payment to a **Funding Source** DocType. Permissions are limited to **Accounts User** and **Accounts Manager** (see `role_permissions.py`). The form includes a **Validate Funding** button that checks the source has sufficient balance.

## Future / Disabled
None.
