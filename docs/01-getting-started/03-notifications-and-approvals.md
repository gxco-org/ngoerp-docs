---
title: Notifications and Approvals
role: All Users
apps_involved: Frappe, ERPNext, HRMS, NGOERP
lms_course: Getting Started
last_updated: 2026-11-26
---

## Built‑in behavior
The top‑right bell icon shows **Notifications** for comments, mentions, assignments, and workflow actions. Clicking a notification opens the related document. The **Approve** button appears on workflow‑enabled DocTypes (e.g., Expense Claim) when the user has a role with the **Approve** permission.

## Customisation
NGOERP adds a **system‑wide banner** that appears after any settings change, reminding admins to clear the cache. The banner is triggered by the custom `on_update` hook in `Expense Claim Settings`.

## Future / Disabled
None.
