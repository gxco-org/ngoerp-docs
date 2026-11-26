---
title: Chart of Accounts Overview
role: Accounts Users, Admin
apps_involved: ERPNext, NGOERP
lms_course: Financial Accounting
last_updated: 2026-11-26
---

## Built‑in behavior
The **Account** DocType stores a ledger account code, name, parent, and type (Asset, Liability, Income, Expense). Users create a new account via **Account > New** and set its hierarchy. The system validates that the tree has a single root and prevents circular references.

## Customisation
NGOERP overrides the form to show the **NGOERP Settings** organization prefix in the account code. Custom fields **Fund Code** and **Funding Source** are added. Permissions are limited to roles **Accounts User** and **Accounts Manager** (see `role_permissions.py`).

## Future / Disabled
None.
