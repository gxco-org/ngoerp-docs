---
title: Beneficiary Registration
role: Program Managers, Admin
apps_involved: ERPNext, NGOERP
lms_course: Project Operations
last_updated: 2026-11-26
---

## Built‑in behavior
The **Beneficiary** DocType (custom in NGOERP) stores name, contact, demographic data, and linked **NGO Project**. Users create a new Beneficiary via **Beneficiary > New**, fill required fields, and save. The system can filter beneficiaries by project and generate reports.

## Customisation
NGOERP adds a **Vulnerability Score** field and a **Needs Assessment** child table. Permissions are limited to **Program Managers** and **NGOERP Admin** (see `role_permissions.py`). The form shows a **Impact Rating** badge calculated from the score.

## Future / Disabled
None.
