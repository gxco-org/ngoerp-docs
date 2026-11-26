# NGOERP Composite Site — Feature & DocType Matrix

> Finalized scope for `frappe`, `erpnext`, `hrms`, and `ngoerp` (`india_payroll` excluded).
> Statuses: `Customized` | `Standard` | `Restricted (HR/Accounts)` | `System Manager Only` | `Upcoming` (disabled now, documented as upcoming) | `Disable` (strip permissions & hide).

## 1. Module Summary

| App | Module | DocTypes | Customized | Disabled/Upcoming | Module Scope |
|---|---|---:|---:|---:|---|
| `ngoerp` | **NGOERP** | 30 | 30 | 0 | **Customized** |
| `erpnext` | **Accounts** | 92 | 10 | 39 | **Customized** |
| `erpnext` | **Assets** | 14 | 2 | 2 | **Customized** |
| `erpnext` | **Bulk Transaction** | 2 | 0 | 2 | **Disable** |
| `erpnext` | **Buying** | 10 | 4 | 0 | **Customized** |
| `erpnext` | **CRM** | 15 | 0 | 15 | **Disable** |
| `erpnext` | **Communication** | 1 | 0 | 1 | **Disable** |
| `erpnext` | **EDI** | 2 | 0 | 2 | **Disable** |
| `erpnext` | **ERPNext Integrations** | 1 | 0 | 1 | **Disable** |
| `erpnext` | **Maintenance** | 2 | 0 | 2 | **Disable** |
| `erpnext` | **Manufacturing** | 18 | 0 | 18 | **Disable** |
| `erpnext` | **Projects** | 10 | 0 | 3 | **Restricted (HR/Accounts)** |
| `erpnext` | **Quality Management** | 8 | 0 | 8 | **Disable** |
| `erpnext` | **Regional** | 4 | 0 | 4 | **Disable** |
| `erpnext` | **Selling** | 12 | 0 | 12 | **Disable** |
| `erpnext` | **Setup** | 28 | 4 | 7 | **Customized** |
| `erpnext` | **Stock** | 44 | 5 | 20 | **Customized** |
| `erpnext` | **Subcontracting** | 4 | 0 | 4 | **Disable** |
| `erpnext` | **Support** | 6 | 0 | 6 | **Disable** |
| `erpnext` | **Telephony** | 4 | 0 | 4 | **Disable** |
| `erpnext` | **Utilities** | 3 | 0 | 3 | **Upcoming** |
| `hrms` | **HR** | 81 | 3 | 5 | **Customized** |
| `hrms` | **Payroll** | 25 | 3 | 0 | **Customized** |
| `frappe` | **Automation** | 10 | 0 | 0 | **System Manager Only** |
| `frappe` | **Contacts** | 5 | 0 | 0 | **Standard** |
| `frappe` | **Core** | 65 | 8 | 0 | **Customized** |
| `frappe` | **Custom** | 5 | 2 | 0 | **Customized** |
| `frappe` | **Desk** | 37 | 3 | 0 | **Customized** |
| `frappe` | **Email** | 13 | 1 | 0 | **Customized** |
| `frappe` | **Flow** | 14 | 0 | 0 | **Standard** |
| `frappe` | **Geo** | 2 | 1 | 0 | **Customized** |
| `frappe` | **Integrations** | 18 | 0 | 0 | **Standard** |
| `frappe` | **Printing** | 8 | 0 | 0 | **Standard** |
| `frappe` | **Studio** | 7 | 0 | 7 | **Disable** |
| `frappe` | **Website** | 24 | 0 | 24 | **Disable** |
| `frappe` | **Workflow** | 5 | 3 | 0 | **Customized** |

---

## 2. Detailed DocType Breakdown by App & Module

### App: `ngoerp`

#### NGOERP (30 DocTypes)

| DocType | Submittable | Single | Status | Notes |
|---|:---:|:---:|---|---|
| Authorisation Level |  |  | `Customized` | NGOERP native |
| Committee |  |  | `Customized` | NGOERP native |
| Donation | Yes |  | `Customized` | NGOERP native |
| Donor |  |  | `Customized` | NGOERP native |
| Donor Contract | Yes |  | `Customized` | NGOERP native |
| Donor Project |  |  | `Customized` | NGOERP native |
| Expense Purpose |  |  | `Customized` | NGOERP native |
| Expense Sub Purpose | Yes |  | `Customized` | NGOERP native |
| NGO Project |  |  | `Customized` | NGOERP native |
| NGO Project Location |  |  | `Customized` | NGOERP native |
| NGO Project Location Type |  |  | `Customized` | NGOERP native |
| NGOERP Settings |  | Yes | `Customized` | NGOERP native |
| NGOERP User Settings |  |  | `Customized` | NGOERP native |
| Organisation Budget |  |  | `Customized` | NGOERP native |
| Organisation Budget Allocation |  |  | `Customized` | NGOERP native |
| Organisation Budget Distribution |  |  | `Customized` | NGOERP native |
| Payout | Yes |  | `Customized` | NGOERP native |
| Payout Calender |  |  | `Customized` | NGOERP native |
| Payout Category |  |  | `Customized` | NGOERP native |
| Payout Type |  |  | `Customized` | NGOERP native |
| Professional Tax State |  |  | `Customized` | NGOERP native |
| Project Budget | Yes |  | `Customized` | NGOERP native |
| Project Budget Line |  |  | `Customized` | NGOERP native |
| Project Ledger Entry | Yes |  | `Customized` | NGOERP native |
| Project Period | Yes |  | `Customized` | NGOERP native |
| Transition Flow |  |  | `Customized` | NGOERP native |
| Travel Application | Yes |  | `Customized` | NGOERP native |
| Travel Location |  |  | `Customized` | NGOERP native |
| Travel Location Tier |  |  | `Customized` | NGOERP native |
| Vertical |  |  | `Customized` | NGOERP native |

### App: `erpnext`

#### Accounts (92 DocTypes)

| DocType | Submittable | Single | Status | Notes |
|---|:---:|:---:|---|---|
| Account |  |  | `Customized` | Overridden / Custom fields / Perms |
| Account Category |  |  | `Standard` |  |
| Account Closing Balance |  |  | `Standard` |  |
| Accounting Dimension |  |  | `Disable` | Strip permissions & hide |
| Accounting Dimension Filter |  |  | `Disable` | Strip permissions & hide |
| Accounting Period |  |  | `Standard` |  |
| Accounts Settings |  | Yes | `Standard` |  |
| Advance Payment Ledger Entry |  |  | `Standard` |  |
| Bank |  |  | `Customized` | Overridden / Custom fields / Perms |
| Bank Account |  |  | `Customized` | Overridden / Custom fields / Perms |
| Bank Account Balance |  |  | `Standard` |  |
| Bank Account Subtype |  |  | `Standard` |  |
| Bank Account Type |  |  | `Standard` |  |
| Bank Clearance |  | Yes | `Standard` |  |
| Bank Guarantee | Yes |  | `Disable` | Strip permissions & hide |
| Bank Reconciliation Tool |  | Yes | `Standard` |  |
| Bank Statement Import |  |  | `Standard` |  |
| Bank Statement Import Log |  |  | `Standard` |  |
| Bank Transaction | Yes |  | `Standard` |  |
| Bank Transaction Rule |  |  | `Standard` |  |
| Bisect Accounting Statements |  | Yes | `Standard` |  |
| Bisect Nodes |  |  | `Standard` |  |
| Budget | Yes |  | `Standard` |  |
| Cashier Closing | Yes |  | `Standard` |  |
| Chart of Accounts Importer |  | Yes | `Standard` |  |
| Cheque Print Template |  |  | `Standard` |  |
| Cost Center |  |  | `Standard` |  |
| Cost Center Allocation | Yes |  | `Standard` |  |
| Coupon Code |  |  | `Disable` | Strip permissions & hide |
| Currency Exchange Settings |  | Yes | `Standard` |  |
| Dunning | Yes |  | `Disable` | Strip permissions & hide |
| Dunning Type |  |  | `Disable` | Strip permissions & hide |
| Exchange Rate Revaluation | Yes |  | `Standard` |  |
| Finance Book |  |  | `Standard` |  |
| Financial Report Template |  |  | `Standard` |  |
| Fiscal Year |  |  | `Standard` |  |
| GL Entry |  |  | `Customized` | Overridden / Custom fields / Perms |
| Invoice Discounting | Yes |  | `Disable` | Strip permissions & hide |
| Item Tax Template |  |  | `Standard` |  |
| Journal Entry | Yes |  | `Customized` | Overridden / Custom fields / Perms |
| Journal Entry Template |  |  | `Standard` |  |
| Ledger Health |  |  | `Standard` |  |
| Ledger Health Monitor |  | Yes | `Standard` |  |
| Ledger Merge |  |  | `Disable` | Strip permissions & hide |
| Loyalty Point Entry |  |  | `Disable` | Strip permissions & hide |
| Loyalty Program |  |  | `Disable` | Strip permissions & hide |
| Mode of Payment |  |  | `Standard` |  |
| Monthly Distribution |  |  | `Standard` |  |
| Opening Invoice Creation Tool |  | Yes | `Disable` | Strip permissions & hide |
| POS Closing Entry | Yes |  | `Disable` | Strip permissions & hide |
| POS Invoice | Yes |  | `Disable` | Strip permissions & hide |
| POS Invoice Merge Log | Yes |  | `Disable` | Strip permissions & hide |
| POS Opening Entry | Yes |  | `Disable` | Strip permissions & hide |
| POS Profile |  |  | `Disable` | Strip permissions & hide |
| POS Settings |  | Yes | `Disable` | Strip permissions & hide |
| Party Link |  |  | `Standard` |  |
| Payment Entry | Yes |  | `Customized` | Overridden / Custom fields / Perms |
| Payment Gateway Account |  |  | `Standard` |  |
| Payment Ledger Entry |  |  | `Standard` |  |
| Payment Order | Yes |  | `Standard` |  |
| Payment Reconciliation |  | Yes | `Customized` | Overridden / Custom fields / Perms |
| Payment Request | Yes |  | `Standard` |  |
| Payment Term |  |  | `Upcoming` | Disabled now; planned for future release |
| Payment Terms Template |  |  | `Upcoming` | Disabled now; planned for future release |
| Pegged Currencies |  | Yes | `Standard` |  |
| Period Closing Voucher | Yes |  | `Standard` |  |
| Pricing Rule |  |  | `Disable` | Strip permissions & hide |
| Process Deferred Accounting | Yes |  | `Disable` | Strip permissions & hide |
| Process Payment Reconciliation | Yes |  | `Disable` | Strip permissions & hide |
| Process Payment Reconciliation Log |  |  | `Disable` | Strip permissions & hide |
| Process Period Closing Voucher | Yes |  | `Standard` |  |
| Process Statement Of Accounts |  |  | `Disable` | Strip permissions & hide |
| Process Subscription | Yes |  | `Standard` |  |
| Promotional Scheme |  |  | `Disable` | Strip permissions & hide |
| Purchase Invoice | Yes |  | `Customized` | Overridden / Custom fields / Perms |
| Purchase Taxes and Charges Template |  |  | `Standard` |  |
| Repost Accounting Ledger | Yes |  | `Upcoming` | Disabled now; planned for future release |
| Repost Payment Ledger | Yes |  | `Upcoming` | Disabled now; planned for future release |
| Sales Invoice | Yes |  | `Disable` | Strip permissions & hide |
| Sales Taxes and Charges Template |  |  | `Disable` | Strip permissions & hide |
| Share Transfer | Yes |  | `Disable` | Strip permissions & hide |
| Share Type |  |  | `Disable` | Strip permissions & hide |
| Shareholder |  |  | `Disable` | Strip permissions & hide |
| Shipping Rule |  |  | `Disable` | Strip permissions & hide |
| Subscription |  |  | `Upcoming` | Disabled now; planned for future release |
| Subscription Plan |  |  | `Upcoming` | Disabled now; planned for future release |
| Subscription Settings |  | Yes | `Upcoming` | Disabled now; planned for future release |
| Tax Category |  |  | `Disable` | Strip permissions & hide |
| Tax Rule |  |  | `Disable` | Strip permissions & hide |
| Tax Withholding Category |  |  | `Customized` | Overridden / Custom fields / Perms |
| Tax Withholding Group |  |  | `Customized` | Overridden / Custom fields / Perms |
| Unreconcile Payment | Yes |  | `Upcoming` | Disabled now; planned for future release |

#### Assets (14 DocTypes)

| DocType | Submittable | Single | Status | Notes |
|---|:---:|:---:|---|---|
| Asset | Yes |  | `Customized` | Overridden / Custom fields / Perms |
| Asset Activity |  |  | `Standard` |  |
| Asset Capitalization | Yes |  | `Standard` |  |
| Asset Category |  |  | `Standard` |  |
| Asset Depreciation Schedule | Yes |  | `Upcoming` | Disabled now; planned for future release |
| Asset Maintenance |  |  | `Standard` |  |
| Asset Maintenance Log | Yes |  | `Standard` |  |
| Asset Maintenance Team |  |  | `Standard` |  |
| Asset Movement | Yes |  | `Standard` |  |
| Asset Repair | Yes |  | `Standard` |  |
| Asset Shift Allocation | Yes |  | `Standard` |  |
| Asset Shift Factor |  |  | `Standard` |  |
| Asset Value Adjustment | Yes |  | `Upcoming` | Disabled now; planned for future release |
| Location |  |  | `Customized` | Overridden / Custom fields / Perms |

#### Bulk Transaction (2 DocTypes)

| DocType | Submittable | Single | Status | Notes |
|---|:---:|:---:|---|---|
| Bulk Transaction Log |  |  | `Disable` | Strip permissions & hide |
| Bulk Transaction Log Detail |  |  | `Disable` | Strip permissions & hide |

#### Buying (10 DocTypes)

| DocType | Submittable | Single | Status | Notes |
|---|:---:|:---:|---|---|
| Buying Settings |  | Yes | `Standard` |  |
| Purchase Order | Yes |  | `Customized` | Overridden / Custom fields / Perms |
| Request for Quotation | Yes |  | `Customized` | Overridden / Custom fields / Perms |
| Supplier |  |  | `Customized` | Overridden / Custom fields / Perms |
| Supplier Quotation | Yes |  | `Customized` | Overridden / Custom fields / Perms |
| Supplier Scorecard |  |  | `Standard` |  |
| Supplier Scorecard Criteria |  |  | `Standard` |  |
| Supplier Scorecard Period | Yes |  | `Standard` |  |
| Supplier Scorecard Standing |  |  | `Standard` |  |
| Supplier Scorecard Variable |  |  | `Standard` |  |

#### CRM (15 DocTypes)

| DocType | Submittable | Single | Status | Notes |
|---|:---:|:---:|---|---|
| Appointment |  |  | `Disable` | Strip permissions & hide |
| Appointment Booking Settings |  | Yes | `Disable` | Strip permissions & hide |
| CRM Settings |  | Yes | `Disable` | Strip permissions & hide |
| Campaign |  |  | `Disable` | Strip permissions & hide |
| Competitor |  |  | `Disable` | Strip permissions & hide |
| Contract | Yes |  | `Disable` | Strip permissions & hide |
| Contract Template |  |  | `Disable` | Strip permissions & hide |
| Email Campaign |  |  | `Disable` | Strip permissions & hide |
| Lead |  |  | `Disable` | Strip permissions & hide |
| Market Segment |  |  | `Disable` | Strip permissions & hide |
| Opportunity |  |  | `Disable` | Strip permissions & hide |
| Opportunity Lost Reason |  |  | `Disable` | Strip permissions & hide |
| Opportunity Type |  |  | `Disable` | Strip permissions & hide |
| Prospect |  |  | `Disable` | Strip permissions & hide |
| Sales Stage |  |  | `Disable` | Strip permissions & hide |

#### Communication (1 DocTypes)

| DocType | Submittable | Single | Status | Notes |
|---|:---:|:---:|---|---|
| Communication Medium |  |  | `Disable` | Strip permissions & hide |

#### EDI (2 DocTypes)

| DocType | Submittable | Single | Status | Notes |
|---|:---:|:---:|---|---|
| Code List |  |  | `Disable` | Strip permissions & hide |
| Common Code |  |  | `Disable` | Strip permissions & hide |

#### ERPNext Integrations (1 DocTypes)

| DocType | Submittable | Single | Status | Notes |
|---|:---:|:---:|---|---|
| Plaid Settings |  | Yes | `Disable` | Strip permissions & hide |

#### Maintenance (2 DocTypes)

| DocType | Submittable | Single | Status | Notes |
|---|:---:|:---:|---|---|
| Maintenance Schedule | Yes |  | `Disable` | Strip permissions & hide |
| Maintenance Visit | Yes |  | `Disable` | Strip permissions & hide |

#### Manufacturing (18 DocTypes)

| DocType | Submittable | Single | Status | Notes |
|---|:---:|:---:|---|---|
| BOM | Yes |  | `Disable` | Strip permissions & hide |
| BOM Creator | Yes |  | `Disable` | Strip permissions & hide |
| BOM Update Log | Yes |  | `Disable` | Strip permissions & hide |
| BOM Update Tool |  | Yes | `Disable` | Strip permissions & hide |
| Blanket Order | Yes |  | `Disable` | Strip permissions & hide |
| Downtime Entry |  |  | `Disable` | Strip permissions & hide |
| Job Card | Yes |  | `Disable` | Strip permissions & hide |
| Manufacturing Settings |  | Yes | `Disable` | Strip permissions & hide |
| Master Production Schedule |  |  | `Disable` | Strip permissions & hide |
| Operation |  |  | `Disable` | Strip permissions & hide |
| Plant Floor |  |  | `Disable` | Strip permissions & hide |
| Production Plan | Yes |  | `Disable` | Strip permissions & hide |
| Routing |  |  | `Disable` | Strip permissions & hide |
| Sales Forecast | Yes |  | `Disable` | Strip permissions & hide |
| Work Order | Yes |  | `Disable` | Strip permissions & hide |
| Workstation |  |  | `Disable` | Strip permissions & hide |
| Workstation Operating Component |  |  | `Disable` | Strip permissions & hide |
| Workstation Type |  |  | `Disable` | Strip permissions & hide |

#### Projects (10 DocTypes)

| DocType | Submittable | Single | Status | Notes |
|---|:---:|:---:|---|---|
| Activity Cost |  |  | `Disable` | Strip permissions & hide |
| Activity Type |  |  | `Disable` | Strip permissions & hide |
| Project |  |  | `Restricted (HR/Accounts)` | Enabled for HR Onboarding/Exit & Accounts only |
| Project Template |  |  | `Restricted (HR/Accounts)` | Enabled for HR Onboarding/Exit & Accounts only |
| Project Type |  |  | `Restricted (HR/Accounts)` | Enabled for HR Onboarding/Exit & Accounts only |
| Project Update | Yes |  | `Restricted (HR/Accounts)` | Enabled for HR Onboarding/Exit & Accounts only |
| Projects Settings |  | Yes | `Restricted (HR/Accounts)` | Enabled for HR Onboarding/Exit & Accounts only |
| Task |  |  | `Restricted (HR/Accounts)` | Enabled for HR Onboarding/Exit & Accounts only |
| Task Type |  |  | `Restricted (HR/Accounts)` | Enabled for HR Onboarding/Exit & Accounts only |
| Timesheet | Yes |  | `Disable` | Strip permissions & hide |

#### Quality Management (8 DocTypes)

| DocType | Submittable | Single | Status | Notes |
|---|:---:|:---:|---|---|
| Non Conformance |  |  | `Disable` | Strip permissions & hide |
| Quality Action |  |  | `Disable` | Strip permissions & hide |
| Quality Feedback |  |  | `Disable` | Strip permissions & hide |
| Quality Feedback Template |  |  | `Disable` | Strip permissions & hide |
| Quality Goal |  |  | `Disable` | Strip permissions & hide |
| Quality Meeting |  |  | `Disable` | Strip permissions & hide |
| Quality Procedure |  |  | `Disable` | Strip permissions & hide |
| Quality Review |  |  | `Disable` | Strip permissions & hide |

#### Regional (4 DocTypes)

| DocType | Submittable | Single | Status | Notes |
|---|:---:|:---:|---|---|
| Import Supplier Invoice |  |  | `Disable` | Strip permissions & hide |
| Lower Deduction Certificate |  |  | `Disable` | Strip permissions & hide |
| South Africa VAT Settings |  |  | `Disable` | Strip permissions & hide |
| UAE VAT Settings |  |  | `Disable` | Strip permissions & hide |

#### Selling (12 DocTypes)

| DocType | Submittable | Single | Status | Notes |
|---|:---:|:---:|---|---|
| Customer |  |  | `Disable` | Strip permissions & hide |
| Delivery Schedule Item |  |  | `Disable` | Strip permissions & hide |
| Industry Type |  |  | `Disable` | Strip permissions & hide |
| Installation Note | Yes |  | `Disable` | Strip permissions & hide |
| Party Specific Item |  |  | `Disable` | Strip permissions & hide |
| Product Bundle |  |  | `Disable` | Strip permissions & hide |
| Proforma Invoice | Yes |  | `Disable` | Strip permissions & hide |
| Quotation | Yes |  | `Disable` | Strip permissions & hide |
| SMS Center |  | Yes | `Disable` | Strip permissions & hide |
| Sales Order | Yes |  | `Disable` | Strip permissions & hide |
| Sales Partner Type |  |  | `Disable` | Strip permissions & hide |
| Selling Settings |  | Yes | `Disable` | Strip permissions & hide |

#### Setup (28 DocTypes)

| DocType | Submittable | Single | Status | Notes |
|---|:---:|:---:|---|---|
| Authorization Control |  | Yes | `Standard` |  |
| Authorization Rule |  |  | `Standard` |  |
| Branch |  |  | `Customized` | Overridden / Custom fields / Perms |
| Brand |  |  | `Standard` |  |
| Company |  |  | `Customized` | Overridden / Custom fields / Perms |
| Currency Exchange |  |  | `Standard` |  |
| Customer Group |  |  | `Disable` | Strip permissions & hide |
| Department |  |  | `Standard` |  |
| Designation |  |  | `Standard` |  |
| Driver |  |  | `Upcoming` | Disabled now; planned for future release |
| Email Digest |  |  | `Standard` |  |
| Employee |  |  | `Customized` | Overridden / Custom fields / Perms |
| Employee Group |  |  | `Standard` |  |
| Global Defaults |  | Yes | `Standard` |  |
| Holiday List |  |  | `Standard` |  |
| Incoterm |  |  | `Disable` | Strip permissions & hide |
| Item Group |  |  | `Standard` |  |
| Party Type |  |  | `Standard` |  |
| Quotation Lost Reason |  |  | `Standard` |  |
| Sales Partner |  |  | `Disable` | Strip permissions & hide |
| Sales Person |  |  | `Disable` | Strip permissions & hide |
| Supplier Group |  |  | `Standard` |  |
| Terms and Conditions |  |  | `Standard` |  |
| Territory |  |  | `Disable` | Strip permissions & hide |
| Transaction Deletion Record | Yes |  | `Standard` |  |
| UOM |  |  | `Customized` | Overridden / Custom fields / Perms |
| UOM Conversion Factor |  |  | `Standard` |  |
| Vehicle |  |  | `Upcoming` | Disabled now; planned for future release |

#### Stock (44 DocTypes)

| DocType | Submittable | Single | Status | Notes |
|---|:---:|:---:|---|---|
| Batch |  |  | `Disable` | Strip permissions & hide |
| Bin |  |  | `Disable` | Strip permissions & hide |
| Customs Tariff Number |  |  | `Disable` | Strip permissions & hide |
| Delivery Note | Yes |  | `Disable` | Strip permissions & hide |
| Delivery Settings |  | Yes | `Disable` | Strip permissions & hide |
| Delivery Trip | Yes |  | `Disable` | Strip permissions & hide |
| Inventory Dimension |  |  | `Standard` |  |
| Item |  |  | `Customized` | Overridden / Custom fields / Perms |
| Item Alternative |  |  | `Standard` |  |
| Item Attribute |  |  | `Standard` |  |
| Item Lead Time |  |  | `Standard` |  |
| Item Manufacturer |  |  | `Standard` |  |
| Item Price |  |  | `Standard` |  |
| Item Variant Settings |  | Yes | `Standard` |  |
| Landed Cost Voucher | Yes |  | `Customized` | Overridden / Custom fields / Perms |
| Manufacturer |  |  | `Standard` |  |
| Material Request | Yes |  | `Customized` | Overridden / Custom fields / Perms |
| Packing Slip | Yes |  | `Disable` | Strip permissions & hide |
| Pick List | Yes |  | `Disable` | Strip permissions & hide |
| Price List |  |  | `Standard` |  |
| Purchase Receipt | Yes |  | `Customized` | Overridden / Custom fields / Perms |
| Putaway Rule |  |  | `Disable` | Strip permissions & hide |
| Quality Inspection | Yes |  | `Disable` | Strip permissions & hide |
| Quality Inspection Parameter |  |  | `Disable` | Strip permissions & hide |
| Quality Inspection Parameter Group |  |  | `Disable` | Strip permissions & hide |
| Quality Inspection Template |  |  | `Disable` | Strip permissions & hide |
| Quick Stock Balance |  | Yes | `Disable` | Strip permissions & hide |
| Repost Item Valuation | Yes |  | `Disable` | Strip permissions & hide |
| Serial No |  |  | `Disable` | Strip permissions & hide |
| Serial and Batch Bundle | Yes |  | `Disable` | Strip permissions & hide |
| Shipment | Yes |  | `Disable` | Strip permissions & hide |
| Shipment Parcel Template |  |  | `Disable` | Strip permissions & hide |
| Stock Closing Balance |  |  | `Standard` |  |
| Stock Closing Entry | Yes |  | `Standard` |  |
| Stock Entry | Yes |  | `Standard` |  |
| Stock Entry Type |  |  | `Standard` |  |
| Stock Ledger Entry |  |  | `Standard` |  |
| Stock Reconciliation | Yes |  | `Standard` |  |
| Stock Reposting Settings |  | Yes | `Standard` |  |
| Stock Reservation Entry | Yes |  | `Disable` | Strip permissions & hide |
| Stock Settings |  | Yes | `Standard` |  |
| UOM Category |  |  | `Standard` |  |
| Warehouse |  |  | `Customized` | Overridden / Custom fields / Perms |
| Warehouse Type |  |  | `Standard` |  |

#### Subcontracting (4 DocTypes)

| DocType | Submittable | Single | Status | Notes |
|---|:---:|:---:|---|---|
| Subcontracting BOM |  |  | `Disable` | Strip permissions & hide |
| Subcontracting Inward Order | Yes |  | `Disable` | Strip permissions & hide |
| Subcontracting Order | Yes |  | `Disable` | Strip permissions & hide |
| Subcontracting Receipt | Yes |  | `Disable` | Strip permissions & hide |

#### Support (6 DocTypes)

| DocType | Submittable | Single | Status | Notes |
|---|:---:|:---:|---|---|
| Issue |  |  | `Disable` | Strip permissions & hide |
| Issue Priority |  |  | `Disable` | Strip permissions & hide |
| Issue Type |  |  | `Disable` | Strip permissions & hide |
| Service Level Agreement |  |  | `Disable` | Strip permissions & hide |
| Support Settings |  | Yes | `Disable` | Strip permissions & hide |
| Warranty Claim |  |  | `Disable` | Strip permissions & hide |

#### Telephony (4 DocTypes)

| DocType | Submittable | Single | Status | Notes |
|---|:---:|:---:|---|---|
| Call Log |  |  | `Disable` | Strip permissions & hide |
| Incoming Call Settings |  |  | `Disable` | Strip permissions & hide |
| Telephony Call Type | Yes |  | `Disable` | Strip permissions & hide |
| Voice Call Settings |  |  | `Disable` | Strip permissions & hide |

#### Utilities (3 DocTypes)

| DocType | Submittable | Single | Status | Notes |
|---|:---:|:---:|---|---|
| Rename Tool |  | Yes | `Upcoming` | Disabled now; planned for future release |
| Video |  |  | `Upcoming` | Disabled now; planned for future release |
| Video Settings |  | Yes | `Upcoming` | Disabled now; planned for future release |

### App: `hrms`

#### HR (81 DocTypes)

| DocType | Submittable | Single | Status | Notes |
|---|:---:|:---:|---|---|
| Appointment Letter |  |  | `Standard` |  |
| Appointment Letter Template |  |  | `Standard` |  |
| Appraisal | Yes |  | `Standard` |  |
| Appraisal Cycle |  |  | `Standard` |  |
| Appraisal Template |  |  | `Standard` |  |
| Asset Request | Yes |  | `Standard` |  |
| Attendance | Yes |  | `Standard` |  |
| Attendance Request | Yes |  | `Standard` |  |
| Bank Details Change Request | Yes |  | `Standard` |  |
| Compensatory Leave Request | Yes |  | `Standard` |  |
| Employee Advance | Yes |  | `Customized` | Overridden / Custom fields / Perms |
| Employee Attendance Tool |  | Yes | `Standard` |  |
| Employee Checkin |  |  | `Standard` |  |
| Employee Document Type |  |  | `Standard` |  |
| Employee Feedback Criteria |  |  | `Standard` |  |
| Employee Grade |  |  | `Standard` |  |
| Employee Grievance | Yes |  | `Standard` |  |
| Employee Health Insurance |  |  | `Standard` |  |
| Employee Onboarding | Yes |  | `Standard` |  |
| Employee Onboarding Template |  |  | `Standard` |  |
| Employee Performance Feedback | Yes |  | `Standard` |  |
| Employee Promotion | Yes |  | `Standard` |  |
| Employee Referral | Yes |  | `Standard` |  |
| Employee Separation | Yes |  | `Standard` |  |
| Employee Separation Template |  |  | `Standard` |  |
| Employee Skill Map |  |  | `Standard` |  |
| Employee Transfer | Yes |  | `Disable` | Strip permissions & hide |
| Employment Type |  |  | `Standard` |  |
| Exit Interview | Yes |  | `Standard` |  |
| Expense Claim | Yes |  | `Customized` | Overridden / Custom fields / Perms |
| Expense Claim Type |  |  | `Customized` | Overridden / Custom fields / Perms |
| Full and Final Statement | Yes |  | `Standard` |  |
| Goal |  |  | `Standard` |  |
| Grievance Type |  |  | `Standard` |  |
| HR Settings |  | Yes | `Standard` |  |
| HR Telemetry Milestone |  |  | `Standard` |  |
| Holiday List Assignment | Yes |  | `Standard` |  |
| Interest |  |  | `Standard` |  |
| Interview | Yes |  | `Standard` |  |
| Interview Feedback | Yes |  | `Standard` |  |
| Interview Type |  |  | `Standard` |  |
| Job Applicant |  |  | `Standard` |  |
| Job Applicant Source |  |  | `Standard` |  |
| Job Offer | Yes |  | `Standard` |  |
| Job Offer Term Template |  |  | `Standard` |  |
| Job Opening |  |  | `Standard` |  |
| Job Opening Template |  |  | `Standard` |  |
| Job Requisition |  |  | `Standard` |  |
| KRA |  |  | `Standard` |  |
| Leave Adjustment | Yes |  | `Standard` |  |
| Leave Allocation | Yes |  | `Standard` |  |
| Leave Application | Yes |  | `Standard` |  |
| Leave Block List |  |  | `Standard` |  |
| Leave Control Panel |  | Yes | `Standard` |  |
| Leave Encashment | Yes |  | `Standard` |  |
| Leave Ledger Entry | Yes |  | `Standard` |  |
| Leave Period |  |  | `Standard` |  |
| Leave Policy | Yes |  | `Standard` |  |
| Leave Policy Assignment | Yes |  | `Standard` |  |
| Leave Type |  |  | `Standard` |  |
| Offer Term |  |  | `Standard` |  |
| Overtime Slip | Yes |  | `Standard` |  |
| Overtime Type |  |  | `Standard` |  |
| PWA Notification |  |  | `Standard` |  |
| Purpose of Travel |  |  | `Disable` | Strip permissions & hide |
| Shift Assignment | Yes |  | `Standard` |  |
| Shift Assignment Tool |  | Yes | `Standard` |  |
| Shift Location |  |  | `Standard` |  |
| Shift Request | Yes |  | `Standard` |  |
| Shift Schedule | Yes |  | `Standard` |  |
| Shift Schedule Assignment |  |  | `Standard` |  |
| Shift Type |  |  | `Standard` |  |
| Skill |  |  | `Standard` |  |
| Staffing Plan | Yes |  | `Standard` |  |
| Training Event | Yes |  | `Standard` |  |
| Training Feedback | Yes |  | `Standard` |  |
| Training Program |  |  | `Standard` |  |
| Training Result | Yes |  | `Standard` |  |
| Travel Request | Yes |  | `Disable` | Strip permissions & hide |
| Vehicle Log | Yes |  | `Upcoming` | Disabled now; planned for future release |
| Vehicle Service Item |  |  | `Upcoming` | Disabled now; planned for future release |

#### Payroll (25 DocTypes)

| DocType | Submittable | Single | Status | Notes |
|---|:---:|:---:|---|---|
| Additional Salary | Yes |  | `Standard` |  |
| Arrear | Yes |  | `Standard` |  |
| Bulk Salary Structure Assignment |  | Yes | `Standard` |  |
| Employee Benefit Application | Yes |  | `Standard` |  |
| Employee Benefit Claim | Yes |  | `Standard` |  |
| Employee Benefit Ledger |  |  | `Standard` |  |
| Employee Incentive | Yes |  | `Standard` |  |
| Employee Other Income | Yes |  | `Standard` |  |
| Employee Tax Exemption Category |  |  | `Standard` |  |
| Employee Tax Exemption Declaration | Yes |  | `Standard` |  |
| Employee Tax Exemption Proof Submission | Yes |  | `Standard` |  |
| Employee Tax Exemption Sub Category |  |  | `Standard` |  |
| Gratuity | Yes |  | `Standard` |  |
| Gratuity Rule |  |  | `Standard` |  |
| Income Tax Slab | Yes |  | `Standard` |  |
| Payroll Correction | Yes |  | `Standard` |  |
| Payroll Entry | Yes |  | `Customized` | Overridden / Custom fields / Perms |
| Payroll Period |  |  | `Standard` |  |
| Payroll Settings |  | Yes | `Standard` |  |
| Retention Bonus | Yes |  | `Standard` |  |
| Salary Component |  |  | `Customized` | Overridden / Custom fields / Perms |
| Salary Slip | Yes |  | `Customized` | Overridden / Custom fields / Perms |
| Salary Structure | Yes |  | `Standard` |  |
| Salary Structure Assignment | Yes |  | `Standard` |  |
| Salary Withholding | Yes |  | `Standard` |  |

### App: `frappe`

#### Automation (10 DocTypes)

| DocType | Submittable | Single | Status | Notes |
|---|:---:|:---:|---|---|
| Assignment Rule |  |  | `System Manager Only` | Reset permissions to System Manager only |
| Auto Repeat |  |  | `System Manager Only` | Reset permissions to System Manager only |
| Automation Event Subscription |  |  | `System Manager Only` | Reset permissions to System Manager only |
| Automation Flow |  |  | `System Manager Only` | Reset permissions to System Manager only |
| Automation Run |  |  | `System Manager Only` | Reset permissions to System Manager only |
| Automation Settings |  | Yes | `System Manager Only` | Reset permissions to System Manager only |
| Automation Trigger Queue |  |  | `System Manager Only` | Reset permissions to System Manager only |
| Milestone |  |  | `System Manager Only` | Reset permissions to System Manager only |
| Milestone Tracker |  |  | `System Manager Only` | Reset permissions to System Manager only |
| Reminder |  |  | `System Manager Only` | Reset permissions to System Manager only |

#### Contacts (5 DocTypes)

| DocType | Submittable | Single | Status | Notes |
|---|:---:|:---:|---|---|
| Address |  |  | `Standard` |  |
| Address Template |  |  | `Standard` |  |
| Contact |  |  | `Standard` |  |
| Gender |  |  | `Standard` |  |
| Salutation |  |  | `Standard` |  |

#### Core (65 DocTypes)

| DocType | Submittable | Single | Status | Notes |
|---|:---:|:---:|---|---|
| API Request Log |  |  | `Standard` |  |
| Access Log |  |  | `Standard` |  |
| Activity Log |  |  | `Standard` |  |
| Attachment Queue |  |  | `Standard` |  |
| Audit Trail |  | Yes | `Standard` |  |
| Comment |  |  | `Standard` |  |
| Communication |  |  | `Customized` | Overridden / Custom fields / Perms |
| Custom DocPerm |  |  | `Customized` | Overridden / Custom fields / Perms |
| Custom Role |  |  | `Standard` |  |
| Data Export |  | Yes | `Standard` |  |
| Data Import |  |  | `Standard` |  |
| Data Import Log |  |  | `Standard` |  |
| Deleted Document |  |  | `Standard` |  |
| DocShare |  |  | `Standard` |  |
| DocType |  |  | `Customized` | Overridden / Custom fields / Perms |
| DocType Settings Map |  |  | `Standard` |  |
| Document Naming Rule |  |  | `Standard` |  |
| Document Naming Settings |  | Yes | `Standard` |  |
| Document Share Key |  |  | `Standard` |  |
| Domain |  |  | `Standard` |  |
| Domain Settings |  | Yes | `Standard` |  |
| DuckDB Sync | Yes |  | `Standard` |  |
| Error Log |  |  | `Standard` |  |
| File |  |  | `Standard` |  |
| Installed Applications |  | Yes | `Standard` |  |
| Language |  |  | `Standard` |  |
| Log Settings |  | Yes | `Standard` |  |
| Module Def |  |  | `Standard` |  |
| Module Profile |  |  | `Customized` | Overridden / Custom fields / Perms |
| Navbar Settings |  | Yes | `Standard` |  |
| Package |  |  | `Standard` |  |
| Package Import |  |  | `Standard` |  |
| Package Release |  |  | `Standard` |  |
| Page |  |  | `Standard` |  |
| Patch Log |  |  | `Standard` |  |
| Permission Inspector |  | Yes | `Standard` |  |
| Permission Log |  |  | `Standard` |  |
| Permission Type |  |  | `Standard` |  |
| Prepared Report |  |  | `Standard` |  |
| RQ Job |  |  | `Standard` |  |
| RQ Worker |  |  | `Standard` |  |
| Recorder |  |  | `Standard` |  |
| Report |  |  | `Standard` |  |
| Role |  |  | `Customized` | Overridden / Custom fields / Perms |
| Role Permission for Page and Report |  | Yes | `Standard` |  |
| Role Profile |  |  | `Standard` |  |
| SMS Log |  |  | `Standard` |  |
| SMS Settings |  | Yes | `Standard` |  |
| Scheduled Job Log |  |  | `Standard` |  |
| Scheduled Job Type |  |  | `Standard` |  |
| Scheduler Event |  |  | `Standard` |  |
| Security Settings |  | Yes | `Standard` |  |
| Server Script |  |  | `Standard` |  |
| Session Default Settings |  | Yes | `Standard` |  |
| Submission Queue |  |  | `Standard` |  |
| Success Action |  |  | `Standard` |  |
| System Settings |  | Yes | `Standard` |  |
| Translation |  |  | `Customized` | Overridden / Custom fields / Perms |
| User |  |  | `Customized` | Overridden / Custom fields / Perms |
| User Group |  |  | `Standard` |  |
| User Invitation |  |  | `Standard` |  |
| User Permission |  |  | `Customized` | Overridden / Custom fields / Perms |
| User Type |  |  | `Standard` |  |
| Version |  |  | `Standard` |  |
| View Log |  |  | `Standard` |  |

#### Custom (5 DocTypes)

| DocType | Submittable | Single | Status | Notes |
|---|:---:|:---:|---|---|
| Client Script |  |  | `Standard` |  |
| Custom Field |  |  | `Customized` | Overridden / Custom fields / Perms |
| Customize Form |  | Yes | `Standard` |  |
| DocType Layout |  |  | `Standard` |  |
| Property Setter |  |  | `Customized` | Overridden / Custom fields / Perms |

#### Desk (37 DocTypes)

| DocType | Submittable | Single | Status | Notes |
|---|:---:|:---:|---|---|
| Bulk Update |  | Yes | `Standard` |  |
| Calendar View |  |  | `Standard` |  |
| Console Log |  |  | `Standard` |  |
| Custom HTML Block |  |  | `Standard` |  |
| Custom Sidebar |  |  | `Standard` |  |
| Custom Workspace |  |  | `Standard` |  |
| Dashboard |  |  | `Standard` |  |
| Dashboard Chart |  |  | `Standard` |  |
| Dashboard Chart Source |  |  | `Standard` |  |
| Dashboard Settings |  |  | `Standard` |  |
| Desktop Icon |  |  | `Standard` |  |
| Desktop Layout |  |  | `Standard` |  |
| Desktop Settings |  | Yes | `Standard` |  |
| Dock |  |  | `Standard` |  |
| Event |  |  | `Customized` | Overridden / Custom fields / Perms |
| Form Tour |  |  | `Standard` |  |
| Global Search Settings |  | Yes | `Standard` |  |
| Kanban Board |  |  | `Standard` |  |
| List Filter |  |  | `Standard` |  |
| List View Settings |  |  | `Standard` |  |
| Module Onboarding |  |  | `Standard` |  |
| Note |  |  | `Standard` |  |
| Notification Log |  |  | `Customized` | Overridden / Custom fields / Perms |
| Notification Settings |  |  | `Standard` |  |
| Notification Type |  |  | `Standard` |  |
| Number Card |  |  | `Standard` |  |
| Onboarding Step |  |  | `Standard` |  |
| Route History |  |  | `Standard` |  |
| Sidebar |  |  | `Standard` |  |
| Sidebar Item Group |  |  | `Standard` |  |
| System Console |  | Yes | `Standard` |  |
| System Health Report |  | Yes | `Standard` |  |
| Tag |  |  | `Standard` |  |
| Tag Link |  |  | `Standard` |  |
| ToDo |  |  | `Customized` | Overridden / Custom fields / Perms |
| Workspace |  |  | `Standard` |  |
| Workspace Sidebar |  |  | `Standard` |  |

#### Email (13 DocTypes)

| DocType | Submittable | Single | Status | Notes |
|---|:---:|:---:|---|---|
| Auto Email Report |  |  | `Standard` |  |
| Document Follow |  |  | `Standard` |  |
| Email Account |  |  | `Standard` |  |
| Email Domain |  |  | `Standard` |  |
| Email Flag Queue |  |  | `Standard` |  |
| Email Group |  |  | `Standard` |  |
| Email Group Member |  |  | `Standard` |  |
| Email Queue |  |  | `Standard` |  |
| Email Rule |  |  | `Standard` |  |
| Email Template |  |  | `Customized` | Overridden / Custom fields / Perms |
| Email Unsubscribe |  |  | `Standard` |  |
| Notification |  |  | `Standard` |  |
| Unhandled Email |  |  | `Standard` |  |

#### Flow (14 DocTypes)

| DocType | Submittable | Single | Status | Notes |
|---|:---:|:---:|---|---|
| Flow Agent |  |  | `Standard` |  |
| Flow Agent Memory |  |  | `Standard` |  |
| Flow Knowledge Base |  |  | `Standard` |  |
| Flow Knowledge Chunk |  |  | `Standard` |  |
| Flow Knowledge Settings |  | Yes | `Standard` |  |
| Flow Knowledge Source |  |  | `Standard` |  |
| Flow Model |  |  | `Standard` |  |
| Flow Provider |  |  | `Standard` |  |
| Flow Run |  |  | `Standard` |  |
| Flow Session |  |  | `Standard` |  |
| Flow Settings |  | Yes | `Standard` |  |
| Flow Skill |  |  | `Standard` |  |
| Flow Tool |  |  | `Standard` |  |
| Flow Trigger |  |  | `Standard` |  |

#### Geo (2 DocTypes)

| DocType | Submittable | Single | Status | Notes |
|---|:---:|:---:|---|---|
| Country |  |  | `Standard` |  |
| Currency |  |  | `Customized` | Overridden / Custom fields / Perms |

#### Integrations (18 DocTypes)

| DocType | Submittable | Single | Status | Notes |
|---|:---:|:---:|---|---|
| Connected App |  |  | `Standard` |  |
| Geolocation Settings |  | Yes | `Standard` |  |
| Google Calendar |  |  | `Standard` |  |
| Google Contacts |  |  | `Standard` |  |
| Google Settings |  | Yes | `Standard` |  |
| Integration Request |  |  | `Standard` |  |
| LDAP Settings |  | Yes | `Standard` |  |
| OAuth Authorization Code |  |  | `Standard` |  |
| OAuth Bearer Token |  |  | `Standard` |  |
| OAuth Client |  |  | `Standard` |  |
| OAuth Provider Settings |  | Yes | `Standard` |  |
| OAuth Settings |  | Yes | `Standard` |  |
| Push Notification Settings |  | Yes | `Standard` |  |
| Slack Webhook URL |  |  | `Standard` |  |
| Social Login Key |  |  | `Standard` |  |
| Token Cache |  |  | `Standard` |  |
| Webhook |  |  | `Standard` |  |
| Webhook Request Log |  |  | `Standard` |  |

#### Printing (8 DocTypes)

| DocType | Submittable | Single | Status | Notes |
|---|:---:|:---:|---|---|
| Letter Head |  |  | `Standard` |  |
| Network Printer Settings |  |  | `Standard` |  |
| Print Format |  |  | `Standard` |  |
| Print Format Field Template |  |  | `Standard` |  |
| Print Format Snippet |  |  | `Standard` |  |
| Print Heading |  |  | `Standard` |  |
| Print Settings |  | Yes | `Standard` |  |
| Print Style |  |  | `Standard` |  |

#### Studio (7 DocTypes)

| DocType | Submittable | Single | Status | Notes |
|---|:---:|:---:|---|---|
| Studio AI Message |  |  | `Disable` | Strip permissions & hide |
| Studio AI Session |  |  | `Disable` | Strip permissions & hide |
| Studio App |  |  | `Disable` | Strip permissions & hide |
| Studio App File |  |  | `Disable` | Strip permissions & hide |
| Studio Component |  |  | `Disable` | Strip permissions & hide |
| Studio Page |  |  | `Disable` | Strip permissions & hide |
| Studio Settings |  | Yes | `Disable` | Strip permissions & hide |

#### Website (24 DocTypes)

| DocType | Submittable | Single | Status | Notes |
|---|:---:|:---:|---|---|
| About Us Settings |  | Yes | `Disable` | Strip permissions & hide |
| Color |  |  | `Disable` | Strip permissions & hide |
| Contact Us Settings |  | Yes | `Disable` | Strip permissions & hide |
| Discussion Reply |  |  | `Disable` | Strip permissions & hide |
| Discussion Topic |  |  | `Disable` | Strip permissions & hide |
| Help Article |  |  | `Disable` | Strip permissions & hide |
| Help Category |  |  | `Disable` | Strip permissions & hide |
| Personal Data Deletion Request |  |  | `Disable` | Strip permissions & hide |
| Personal Data Download Request |  |  | `Disable` | Strip permissions & hide |
| Portal Settings |  | Yes | `Disable` | Strip permissions & hide |
| UTM Campaign |  |  | `Disable` | Strip permissions & hide |
| UTM Medium |  |  | `Disable` | Strip permissions & hide |
| UTM Source |  |  | `Disable` | Strip permissions & hide |
| Web Form |  |  | `Disable` | Strip permissions & hide |
| Web Form Request |  |  | `Disable` | Strip permissions & hide |
| Web Page |  |  | `Disable` | Strip permissions & hide |
| Web Page View |  |  | `Disable` | Strip permissions & hide |
| Web Template |  |  | `Disable` | Strip permissions & hide |
| Website Route Meta |  |  | `Disable` | Strip permissions & hide |
| Website Script |  | Yes | `Disable` | Strip permissions & hide |
| Website Settings |  | Yes | `Disable` | Strip permissions & hide |
| Website Sidebar |  |  | `Disable` | Strip permissions & hide |
| Website Slideshow |  |  | `Disable` | Strip permissions & hide |
| Website Theme |  |  | `Disable` | Strip permissions & hide |

#### Workflow (5 DocTypes)

| DocType | Submittable | Single | Status | Notes |
|---|:---:|:---:|---|---|
| Workflow |  |  | `Customized` | Overridden / Custom fields / Perms |
| Workflow Action |  |  | `Standard` |  |
| Workflow Action Master |  |  | `Customized` | Overridden / Custom fields / Perms |
| Workflow State |  |  | `Customized` | Overridden / Custom fields / Perms |
| Workflow Transition Tasks |  |  | `Standard` |  |
