---
title: Creating a Grant Proposal
role: Fundraising Staff, Admin
apps_involved: ERPNext, NGOERP
lms_course: Donor & Grant Management
last_updated: 2026-11-26
---

## Built‑in behavior
ERPNext provides the **Grant Proposal** DocType (custom in NGOERP). Users click **Grant Proposal > New**, fill **Title**, **Donor**, **Amount**, **Start Date**, **End Date**, and **Program**. The record is saved as a draft and can be submitted for approval.

## Customisation
NGOERP adds a **Grant Type** field (Research, Capacity Building, Emergency) and a **Required Documents** table that lists files to upload. Permissions are limited to **Fundraising Staff** and **NGOERP Admin** (see `role_permissions.py`). The form shows a **Project Impact** section pre‑filled from the selected **NGO Project**.

## Future / Disabled
None.
