# NGOERP Documentation

## Overview

NGOERP is a composite platform built on Frappe Framework, ERPNext, and HRMS. It supports NGOs that manage multi-donor grants, FCRA and Non-FCRA compliance, and field operations. This repository holds role-based, workflow-oriented documentation.

## Who This Is For

This documentation serves six user groups:

- Field Staff
- Program Managers
- Finance and Accounts teams
- HR and Payroll teams
- Procurement teams
- System Administrators

## Repository Structure

The `docs/` folder organizes content into seven sections:

```text
docs/
├── 01-getting-started/
├── 02-grant-and-donor-management/
├── 03-program-and-project-ops/
├── 04-finance-and-procurement/
├── 05-hr-and-payroll/
├── 06-administration-and-setup/
└── 99-troubleshooting-and-faqs/
```

Each folder covers one area of the platform:

- `01-getting-started`: Login, navigation, workspaces, notifications, and approvals.
- `02-grant-and-donor-management`: Donors, contracts, projects, budgets, and donations.
- `03-program-and-project-ops`: NGO Projects, locations, expense purposes, and organization budgets.
- `04-finance-and-procurement`: Expense claims, advances, procurement workflow, payouts, and reconciliation.
- `05-hr-and-payroll`: Attendance, leaves, travel, payroll, onboarding, and exit.
- `06-administration-and-setup`: Users, roles, company setup, settings, and workflows.
- `99-troubleshooting-and-faqs`: Common errors, checklists, and FAQs.

## Documentation Standards

Follow these four rules for every documentation file:

1. Add YAML frontmatter to every file with `title`, `role`, `apps_involved`, `lms_course`, and `last_updated`.
2. Write atomic files where one file covers one task.
3. Write self-contained headings for RAG retrieval.
4. Use relative image paths from `assets/`.

## How to Contribute

Follow these steps to contribute:

1. Fork the repository.
2. Create a branch for your changes.
3. Write your files using the templates in `_meta/templates/`.
4. Submit a pull request for review.

## Target Tools

Three target tools use the files in this repository:

- **Frappe Wiki**: Sets the sidebar order from numbered files.
- **Frappe Learning LMS**: Maps folders to courses and files to lessons.
- **AnythingLLM RAG**: Uses atomic files as clean chunks.
