---
title: Onboarding a New Donor
role: Fundraising Staff, Admin
apps_involved: ERPNext, NGOERP
lms_course: Donor & Grant Management
last_updated: 2026-11-26
---

## Built‑in behavior
In ERPNext the **Donor** DocType stores contact details, address, and communication preferences. Users create a new Donor via **Donor > New**. Required fields are **Donor Name** and **Email**; optional fields include **Phone**, **Address**, and **Tax ID**.

## Customisation
NGOERP adds a **Donor Category** field (Individual, Corporate, Foundation) and a **Preferred Program** link to the **NGO Project** DocType. Permissions are limited to roles **Fundraising Staff** and **NGOERP Admin** (see `role_permissions.py`). The form includes a **Welcome Message** banner that shows the organization name from **NGOERP Settings**.

## Future / Disabled
None.
