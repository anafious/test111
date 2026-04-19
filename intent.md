# AP Unmatched Invoice Detector – Weekly CFO Summary

Automated detection of unmatched accounts payable invoices in SAP S/4HANA with weekly CFO email reporting.

## Business challenge

The AP team needs an automated mechanism to detect supplier invoices that cannot be matched to a purchase order in SAP S/4HANA. Currently this process is manual or missing altogether, causing payment delays, cash flow risks, and missed early-payment discounts. The CFO requires a weekly summary of all unmatched invoices including full context (supplier, PO reference, payment terms, due dates, and discount information) to support timely remediation decisions.

## Business Architecture (RBA)

### End-to-End Process

Source to Pay (S2P)

### Process Hierarchy

```
Source to Pay (E2E)
└── Invoice Management
    └── Accounts Payable Processing
        └── Supplier Invoice Matching
            └── Detect Unmatched Invoices
            └── Exception Reporting & Escalation
        └── Payment Terms Management
            └── Monitor Due Dates & Discounts
```

### Summary

The challenge maps to the Accounts Payable Processing sub-process within Source to Pay, specifically the invoice matching and exception escalation activities. The solution automates exception detection using S/4HANA OData APIs and delivers executive-level visibility via scheduled email reporting.

## Fit Gap Analysis

| Requirement (business) | Standard asset(s) found | Gap? | Notes / assumptions |
| ---------------------- | ----------------------- | ---- | ------------------- |
| Detect unmatched/blocked supplier invoices | S/4HANA Situation Handling (2R0); `API_SUPPLIERINVOICE_PROCESS_SRV` | No | Standard API exposes invoice headers and PO references; match status can be derived from `A_SuplrInvcItemPurOrdRef` entity |
| Retrieve supplier invoice details + PO references | `API_SUPPLIERINVOICE_PROCESS_SRV` / `OP_API_SUPPLIERINVOICE_PROCESS_SRV` | No | Both Cloud and On-Premise editions available; entities: `A_SupplierInvoice`, `A_SuplrInvcItemPurOrdRef` |
| Retrieve payment terms, due dates, discount info | Invoice header fields in `A_SupplierInvoice` (NetPaymentDays, CashDiscount1Days, CashDiscount1Percent) | No | Payment terms and discount fields are part of the standard invoice header entity |
| Weekly automated scheduled execution | n8n Schedule Trigger node | No | Native n8n capability; configure for weekly cadence (e.g., every Monday 07:00) |
| CFO email notification with formatted summary | n8n Send Email / Gmail / SMTP node | No | Native n8n email node; HTML email with invoice table |
| No additional SAC or BTP infrastructure needed | n8n workflow (lightweight automation) | No | n8n handles scheduling, API calls, filtering, and email dispatch in a single workflow |

### Key findings
- The standard SAP S/4HANA OData API `API_SUPPLIERINVOICE_PROCESS_SRV` covers all required data fields (invoice header, PO references, payment terms, due dates, discount terms)
- Unmatched invoices are identified by querying invoices where PO references are missing or where the invoice is in a blocked/parked status
- n8n is the ideal lightweight integration layer: no BTP footprint required, built-in scheduling, HTTP/OData connectivity, and email dispatch
- The landscape shows SAP S/4HANA On-Premise Finance module and Microsoft 365 (Outlook) in active use — both are compatible with this workflow
- No gaps identified; all requirements are met by standard assets

## Recommendations

### n8n Workflow for AP Unmatched Invoice Detection & CFO Reporting

#### Executive Summary

Build a weekly n8n workflow that queries SAP S/4HANA OData APIs to retrieve all supplier invoices, filters for unmatched ones (missing PO reference or blocked status), enriches each with payment terms, due dates, and discount data, and sends a formatted HTML email summary to the CFO every Monday morning.

#### Recommended Solution

An n8n workflow with:
1. **Schedule Trigger** – fires every Monday at 07:00
2. **HTTP Request node** – calls `API_SUPPLIERINVOICE_PROCESS_SRV` to fetch recent supplier invoices (filtered by posting date in the last 7 days)
3. **HTTP Request node** – calls `A_SuplrInvcItemPurOrdRef` to retrieve PO reference data per invoice
4. **Code node** – joins invoice headers with PO reference data; flags invoices with no PO reference or blocked payment status as "unmatched"
5. **HTTP Request node** – calls supplier master data API to enrich with supplier names
6. **Code node** – builds formatted HTML summary table (Invoice ID, Supplier, PO Ref, Net Due Date, Cash Discount %, Discount Deadline, Amount, Currency)
7. **Send Email node** – delivers the HTML report to the CFO

#### Recommended solution category

n8n Workflow

#### Intent fit
95%
