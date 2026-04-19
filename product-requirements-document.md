# Product Requirements Document (PRD)

**Title:** AP Unmatched Invoice Detector – Weekly CFO Summary  
**Date:** 2026-04-16  
**Owner:** Finance / AP Operations  
**Solution Category:** n8n Workflow

---

## Product Purpose & Value Proposition

**Elevator Pitch:**  
Unmatched supplier invoices sit undetected in SAP S/4HANA, causing payment delays, missed early-payment discounts, and cash flow blind spots. This n8n workflow automatically detects those invoices every week and delivers a formatted summary directly to the CFO — no manual effort, no custom BTP infrastructure.

**Business Need:**  
The AP team currently has no automated way to surface supplier invoices that are missing a purchase order match or are in a blocked/parked payment status. The CFO has no executive-level visibility into these exceptions on a recurring basis, which impairs timely remediation and discount capture.

**Expected Value:**
- Reduce time-to-detect unmatched invoices from days (manual review) to same-day (automated detection)
- Prevent missed early-payment discounts by surfacing discount deadlines in the weekly report
- Provide the CFO with structured, weekly AP exception visibility without manual preparation

**Product Objectives (Prioritized):**
1. Automatically detect all unmatched/blocked supplier invoices in S/4HANA each week
2. Deliver a formatted HTML email summary to the CFO every Monday
3. Include full invoice context: supplier, PO reference, payment terms, due date, cash discount details, and amount

---

## User Profiles & Personas

### Primary Persona: CFO

A senior financial executive who needs weekly visibility into AP exceptions. Does not operate SAP directly. Relies on emailed summaries to make informed decisions about cash flow, supplier relationships, and payment prioritization. Frustrated by the lack of automated reporting and the need to chase the AP team for updates.

### Secondary Persona: AP Manager

Manages accounts payable operations. Responsible for resolving invoice matching exceptions. Benefits from the workflow as a cross-check that confirms exceptions are surfaced and escalated without manual effort.

---

## Requirements

### Must-Have Requirements

**R1**: Weekly Scheduled Execution

- **User Story**: As the CFO, I need the exception report to arrive automatically every Monday morning, so I can review it without requesting it.
- **Acceptance Criteria**:
  - Given the n8n workflow is active, when Monday 07:00 arrives, then the workflow executes without manual trigger.
- **Priority Rank**: 1

**R2**: Retrieve Supplier Invoice Data from SAP S/4HANA

- **User Story**: As the AP Manager, I need the workflow to fetch current supplier invoices including PO references, payment terms, due dates, and discount fields, so that exception detection is based on live data.
- **Acceptance Criteria**:
  - Given valid S/4HANA credentials, when the workflow runs, then it queries `API_SUPPLIERINVOICE_PROCESS_SRV` and retrieves invoice headers and PO reference items.
  - Fetched fields include: `SupplierInvoice`, `CompanyCode`, `Supplier`, `DocumentDate`, `PostingDate`, `InvoiceGrossAmount`, `DocumentCurrency`, `PaymentTerms`, `DueCalculationBaseDate`, `NetPaymentDays`, `CashDiscount1Days`, `CashDiscount1Percent`, `CashDiscount2Days`, `CashDiscount2Percent`, `PaymentBlockingReason`.
- **Priority Rank**: 2

**R3**: Detect Unmatched Invoices

- **User Story**: As the CFO, I need the workflow to identify invoices with no PO reference or a payment block, so I can focus on exceptions that require action.
- **Acceptance Criteria**:
  - Given a set of supplier invoices, when the workflow processes them, then it flags invoices where `A_SuplrInvcItemPurOrdRef` has no entries, or `PaymentBlockingReason` is non-empty.
  - The filtered list excludes fully matched and unblocked invoices.
- **Priority Rank**: 3

**R4**: Send Weekly HTML Email to CFO

- **User Story**: As the CFO, I need to receive a structured HTML email with the list of unmatched invoices, so I can review exceptions without accessing SAP.
- **Acceptance Criteria**:
  - Given unmatched invoices are found, when the workflow completes, then an HTML email is sent to the configured CFO email address.
  - Email contains a table with columns: Invoice ID, Supplier, PO Reference (or "None"), Net Due Date, Cash Discount %, Discount Deadline, Gross Amount, Currency.
  - If no unmatched invoices are found, a brief "no exceptions this week" email is still sent.
- **Priority Rank**: 4

---

## Solution Architecture

**Architecture Overview:**  
A single n8n workflow with seven nodes. No BTP infrastructure required. The workflow runs on-schedule, communicates with SAP S/4HANA via OData HTTP calls authenticated with Basic Auth or OAuth2, processes and filters the data in-memory, and dispatches the HTML email via SMTP/Gmail.

**Key Components:**

- **Schedule Trigger node** – fires every Monday at 07:00
- **HTTP Request node (Invoice Headers)** – calls `GET /API_SUPPLIERINVOICE_PROCESS_SRV/A_SupplierInvoice` with `$filter` on posting date (last 7 days) and `$expand=to_SuplrInvcItemPurOrdRef`
- **HTTP Request node (Supplier Details, optional)** – enriches invoices with supplier names via Business Partner API if not embedded
- **Code node (Matching Logic)** – joins header with PO reference data; flags unmatched invoices (no PO ref, or `PaymentBlockingReason` set)
- **Code node (Report Builder)** – builds HTML email table from unmatched invoice list
- **IF node** – branches: if list is empty → send "no exceptions" note; otherwise → send full table
- **Send Email node** – SMTP or Gmail node dispatches HTML email to CFO

**Integration Points:**

- **SAP S/4HANA OData API** (`API_SUPPLIERINVOICE_PROCESS_SRV` / `OP_API_SUPPLIERINVOICE_PROCESS_SRV`): read-only, queried weekly, authenticated via Basic Auth or OAuth2 client credentials
- **SMTP / Gmail**: email dispatch to CFO address configured as n8n credential

**Deployment Environments:**

- n8n instance (self-hosted or cloud): single workflow, no environment-specific branching required for MVP

### Automation & Agent Behaviour

**Automation Level:** Rule-based

**Actions the system performs without human approval:**
- Querying SAP S/4HANA OData API (read-only)
- Filtering invoices against matching logic
- Sending email to CFO

**Actions that require human review or approval:**
- None (this is a read + notify workflow; no write-back to SAP)

**Model or engine used:** Rule-based JavaScript logic in n8n Code nodes

**Tools or connectors invoked:**

- SAP S/4HANA OData HTTP connector (read-only)
- SMTP / Gmail email connector (write: sends email)

**Guardrails & fail-safes:**
- Workflow is read-only — no data is written back to SAP
- If the S/4HANA API call fails, the workflow logs the error and sends a failure notification email to the CFO address
- Email is always sent (either report or "no exceptions" notice) to ensure the CFO knows the workflow ran

---

## Appendix

### References

- SAP API: `API_SUPPLIERINVOICE_PROCESS_SRV` – https://api.sap.com/api/API_SUPPLIERINVOICE_PROCESS_SRV/overview
- SAP API (On-Premise): `OP_API_SUPPLIERINVOICE_PROCESS_SRV` – https://api.sap.com/api/OP_API_SUPPLIERINVOICE_PROCESS_SRV/overview
- Key entities: `A_SupplierInvoice`, `A_SuplrInvcItemPurOrdRef`
