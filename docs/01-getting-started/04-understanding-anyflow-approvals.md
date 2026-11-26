---
title: Understanding AnyFlow Approvals
role: All Users
apps_involved: Frappe, ERPNext, HRMS, NGOERP
lms_course: Getting Started
last_updated: 2026-11-26
---

## Built‑in behavior
AnyFlow provides a generic **workflow engine**. DocTypes declare a workflow in `workflow.json`. When a document moves to the next state, the system creates a **ToDo** for the next approver and sends a notification.

## Customisation
NGOERP customises the **Expense Claim** and **Project Budget** workflows: it adds a **“Manager Review”** state and forces the **Approver** role to be an HR user. The custom `transition_flow.js` visualises the flow on the form.

## Future / Disabled
None.
