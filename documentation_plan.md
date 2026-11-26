# Updated Documentation Plan (Functional Sections Only)

## Goal
Produce a **single documentation repo** (`ngoerp-docs`) that is organized **by user‑centric functionality** rather than by app or module. Every DocType that is marked **Standard** or **Customized** in `FEATURE_MATRIX.md` will be documented, but the files will live under functional sections that reflect what users actually do (e.g., *Expense Claims*, *Budget Management*, *Project Operations*, *Financial Accounting*, *Human Resources*, *Asset Management*, *Inventory & Stock*, *Donor & Grant Management*). The *custom‑module‑ngoerp* folder is removed; NGOERP DocTypes are merged into the appropriate functional sections.

---

## Repository Layout (functional hierarchy)
```
ngoerp-docs/
├─ README.md
├─ _meta/
│  ├─ templates/
│  │   ├─ how-to-guide.md
│  │   └─ concept-overview.md
│  └─ scripts/          # placeholder .gitkeep files
├─ assets/
│  ├─ screenshots/
│  └─ diagrams/
└─ docs/
   ├─ 01-getting-started/
   ├─ 02-donor-and-grant-management/          # NGOERP + ERPNext CRM (disabled sales)
   ├─ 03-project‑operations/                  # NGOERP project workflow
   ├─ 04-financial‑accounting/                # ERPNext Accounts, Journals, Payments
   ├─ 05‑expense‑claims/                      # Expense Claim custom script & cache clear
   ├─ 06‑procurement/                         # Purchasing, Purchase Orders, Invoices
   ├─ 07‑human‑resources/                     # HRMS employee lifecycle, payroll, leave
   ├─ 08‑asset‑management/                    # Asset creation, maintenance, repair
   ├─ 09‑inventory‑and‑stock/                  # Items, Batches, Serial No, Delivery, Quality
   ├─ 10‑administration‑and‑setup/            # System settings, roles, permissions, workflow
   └─ 99‑troubleshooting‑and‑faqs/
```

### Section‑to‑Function Mapping (derived from FEATURE_MATRIX)
| Functional Section | Covered DocTypes (Standard + Customized) | Key Topics |
|--------------------|------------------------------------------|------------|
| **01‑getting‑started** | Core Frappe, Desk, Email, Flow, Geo, Integrations, Printing, Automation | Login, navigation, workspaces, notifications, AnyFlow basics |
| **02‑donor‑and‑grant‑management** | NGOERP: Donor, Donation, Donor Contract, Donor Project, Grant‑related DocTypes; ERPNext CRM (disabled sales) – only donor‑related parts are kept | On‑boarding donors, creating grant proposals, tracking fund utilization |
| **03‑project‑operations** | NGOERP: NGO Project, Project Budget, Project Budget Line, Project Ledger Entry, Project Period, Transition Flow, Travel Application, Travel Location, Vertical | Setting up field projects, budgeting, ledger entries, period tracking, travel requests |
| **04‑financial‑accounting** | ERPNext Accounts (Account, Bank, Bank Account, GL Entry, Journal Entry, Payment Entry, Payment Reconciliation, Tax Withholding Group/Category, Payment Terms – upcoming), plus custom permissions from `role_permissions.py` | Chart of accounts, bank reconciliation, journal & payment workflow, tax withholding, period closing |
| **05‑expense‑claims** | ERPNext **Expense Claim** (customised) – includes client‑script split and `on_update` cache‑clear logic | Submitting expense claims, approval flow, cache handling, permission matrix |
| **06‑procurement** | ERPNext Buying (Purchase Order, Purchase Invoice, Purchase Taxes and Charges Template), plus related custom fields/permissions | Raising purchase requests, creating purchase invoices, tax template usage |
| **07‑human‑resources** | HRMS (Employee, Attendance, Leave Application, Payroll Entry, Salary Slip, Employee Advance, Payroll) – all customised except the three disabled payroll‑related items | Employee onboarding, attendance & leave, payroll run, salary slip generation, advances |
| **08‑asset‑management** | ERPNext Assets (Asset, Asset Movement, Asset Maintenance, Asset Repair, Asset Activity, Asset Maintenance Log) – depreciation schedule marked *Upcoming* is omitted | Creating assets, moving assets, maintenance workflow, repair process |
| **09‑inventory‑and‑stock** | ERPNext Stock (Item, Batch, Bin, Serial No, Delivery Note, Packing Slip, Quality Inspection, Stock Reservation Entry, Stock Entry) – POS, Coupon Code, Shipping Rule disabled, others *Standard* |
| **10‑administration‑and‑setup** | ERPNext Setup (Company, Fiscal Year, Settings), Frappe Core (Custom, Desk, Email, Workflow), Automation (System Manager only) | System configuration, custom fields, role & permission customisation (`role_permissions.py`), workflow engine |
| **99‑troubleshooting‑and‑faqs** | Cross‑app common issues (permission errors, cache‑clear warnings, period‑close checklist, AnyFlow approval steps) |

> **All disabled or upcoming DocTypes** (e.g., Sales Invoice, POS, Coupon Code, Shipping Rule, Subscription, Repost Ledger, etc.) are **not** turned into separate docs. Where a functional section would normally contain such a DocType, we add a one‑line *Future / Disabled* note.

---

## File Generation Strategy
1. **Template** – each markdown file starts with the YAML front‑matter defined in `_meta/templates/how-to-guide.md`.
2. **Content** – Simplified Technical English, active voice, ≤ 25 words per sentence.
3. **Built‑in Section** – describes the out‑of‑the‑box behavior of the DocType.
4. **Customization Section** – pulls in overrides (custom fields, permission changes from `role_permissions.py`, client‑script modules, workflow tweaks, cache‑clear code, etc.).
5. **Future / Disabled** – a concise note if the DocType is present in the matrix but flagged as *Disable* or *Upcoming*.
6. **Atomic Files** – one task per file, ~400 words, each file placed under the functional folder that best matches the user’s workflow.

---

## Sample File List (excerpt)
```
# Getting Started
01‑logging‑in‑and‑navigation.md
02‑understanding‑workspaces.md
03‑notifications‑and‑approvals.md
04‑understanding‑anyflow‑approvals.md

# Donor & Grant Management
01‑onboarding‑a‑new‑donor.md
02‑creating‑a‑grant‑proposal.md
03‑tracking‑fund‑utilization.md

# Project Operations
01‑setting‑up‑a‑field‑project.md
02‑budget‑creation‑and‑allocation.md
03‑project‑ledger‑entries.md
04‑travel‑application‑process.md

# Financial Accounting
01‑chart‑of‑accounts‑overview.md
02‑bank‑reconciliation‑guide.md
03‑journal‑entry‑workflow.md
04‑payment‑entry‑process.md
05‑tax‑withholding‑setup.md
06‑period‑closing‑checklist.md

# Expense Claims
01‑submitting‑expense‑claims.md   # includes cache‑clear on_update code and client script split description

# Procurement
01‑raising‑a‑purchase‑request.md
02‑creating‑a‑purchase‑invoice.md
03‑tax‑template‑configuration.md

# Human Resources
01‑creating‑an‑employee.md
02‑attendance‑and‑leave‑management.md
03‑running‑monthly‑payroll.md
04‑employee‑advance‑process.md

# Asset Management
01‑asset‑creation‑and‑tracking.md
02‑asset‑maintenance‑workflow.md
03‑asset‑repair‑procedure.md

# Inventory & Stock
01‑item‑master‑management.md
02‑batch‑and‑serial‑number‑setup.md
03‑delivery‑note‑workflow.md
04‑quality‑inspection‑process.md
05‑stock‑reservation‑entry.md

# Administration & Setup
01‑system‑settings‑overview.md
02‑custom‑field‑creation.md
03‑role‑permissions‑setup.md   # pulls from role_permissions.py
04‑workflow‑configuration.md

# Troubleshooting & FAQs
01‑common‑permission‑errors.md
02‑cache‑clear‑warning‑guide.md
03‑anyflow‑approval‑steps.md
```
Estimated total files: **≈55** (all functional sections).

---

## Execution Steps
1. **Generate content** for each file using the template in `_meta/templates/how-to-guide.md`.
2. **Write files** into the local clone (`/tmp/ngoerp-docs`).  Use `write_file` with `Overwrite:true` for each markdown file.
3. **Commit** after completing each functional folder (e.g., after `04‑financial‑accounting`).
4. **Push** to GitHub `main` branch.
5. **Update `PROGRESS.md`** with a checklist of completed sections.
6. Add placeholder `.gitkeep` files in empty asset sub‑folders.

If this functional‑only plan matches your expectations, I will start creating the markdown files accordingly.
