---
title: Setting Up a Field Project
role: Program Managers, Admin
apps_involved: ERPNext, NGOERP
lms_course: Project Operations
last_updated: 2026-11-26
---

## Built‑in behavior
The **NGO Project** DocType stores project name, location, start/end dates, and linked **NGO Project Location** records. Users create a new project via **NGO Project > New**, fill the required fields, and save as draft.

## Customisation
NGOERP adds a **Project Category** field (Health, Education, Water) and a **Budget Summary** child table that aggregates values from **Project Budget Line**. Permissions are limited to **Program Managers** and **NGOERP Admin** (see `role_permissions.py`). A **Project Dashboard** tile is added to the Home workspace showing progress bars.

## Future / Disabled
None.
