---
title: Journal Entry Workflow
role: Accounts Users, Admin
apps_involved: ERPNext, NGOERP
lms_course: Financial Accounting
last_updated: 2026-11-26
---

## Built‑in behavior
The **Journal Entry** DocType records debit/credit lines for multiple accounts. Users open **Journal Entry > New**, add lines, set posting date, and submit. The system validates that total debits equal total credits and creates GL entries.

## Customisation
NGOERP adds a **Reference Project** field linking to **NGO Project** and a **Fund Code** column in each line. Permissions are limited to **Accounts User** and **Accounts Manager** (see `role_permissions.py`). The form includes a **Pre‑fill** button that copies budget amounts from the selected project.

## Future / Disabled
None.
