---
title: Logging Field Activities
role: Program Managers, Field Staff
apps_involved: ERPNext, NGOERP
lms_course: Project Operations
last_updated: 2026-11-26
---

## Built‑in behavior
The **Project Activity** DocType (custom in NGOERP) records a date, activity type, description, and linked **NGO Project**. Users add a new activity via **Project Activity > New**, fill required fields, and save. The activity list appears on the project’s timeline view.

## Customisation
NGOERP adds an **Activity Category** dropdown (Training, Distribution, Monitoring) and a **GPS Coordinates** field. Permissions are limited to **Program Managers**, **Field Staff**, and **NGOERP Admin** (see `role_permissions.py`). The timeline view shows a map marker for each activity that includes the coordinates.

## Future / Disabled
None.
