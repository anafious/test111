## Context

SAP S/4HANA exposes supplier invoice data via the standard OData v2 service `API_SUPPLIERINVOICE_PROCESS_SRV`. Invoices that are unmatched lack entries in the `A_SuplrInvcItemPurOrdRef` navigation property, or carry a non-empty `PaymentBlockingReason` on the header. The n8n workflow fetches this data weekly, detects exceptions in-memory, and dispatches an HTML email to the CFO.

**API References:**
- EDMX spec: `openspec/changes/ap-unmatched-invoice-detector/api-specs/supplier-invoice-cloud.edmx`
- Discovery results: `api-discovery-results.md`
- ORD ID (Cloud): `sap.s4:apiResource:API_SUPPLIERINVOICE_PROCESS_SRV:v1`
- ORD ID (On-Premise): `sap.s4:apiResource:OP_API_SUPPLIERINVOICE_PROCESS_SRV:v1`

**Key entities used:**
- `A_SupplierInvoice` — invoice header; fields: `SupplierInvoice`, `FiscalYear`, `CompanyCode`, `InvoicingParty`, `DocumentDate`, `PostingDate`, `InvoiceGrossAmount`, `DocumentCurrency`, `PaymentTerms`, `DueCalculationBaseDate`, `NetPaymentDays`, `CashDiscount1Days`, `CashDiscount1Percent`, `CashDiscount2Days`, `CashDiscount2Percent`, `PaymentBlockingReason`
- `A_SuplrInvcItemPurOrdRef` — PO reference items per invoice item; key fields: `SupplierInvoice`, `FiscalYear`, `PurchaseOrder`, `PurchaseOrderItem`
- Navigation property: `to_SuplrInvcItemPurOrdRef` (from `A_SupplierInvoice`)

**OData query pattern:**
```
GET /sap/opu/odata/sap/API_SUPPLIERINVOICE_PROCESS_SRV/A_SupplierInvoice
  ?$filter=PostingDate ge datetime'<7-days-ago>T00:00:00'
  &$expand=to_SuplrInvcItemPurOrdRef
  &$select=SupplierInvoice,FiscalYear,CompanyCode,InvoicingParty,DocumentDate,PostingDate,
           InvoiceGrossAmount,DocumentCurrency,PaymentTerms,DueCalculationBaseDate,
           NetPaymentDays,CashDiscount1Days,CashDiscount1Percent,
           CashDiscount2Days,CashDiscount2Percent,PaymentBlockingReason,
           to_SuplrInvcItemPurOrdRef/PurchaseOrder,to_SuplrInvcItemPurOrdRef/PurchaseOrderItem
  &$format=json
```

## Goals / Non-Goals

**Goals:**
- Fetch all supplier invoices posted in the last 7 days from S/4HANA via OData
- Detect unmatched invoices (no PO ref items OR payment block set)
- Compute due date and discount deadlines from `DueCalculationBaseDate` + `NetPaymentDays` / `CashDiscount1Days`
- Send a formatted HTML summary email to the CFO every Monday at 07:00
- Send a "no exceptions" notice when no unmatched invoices are found
- Handle API errors gracefully by sending a failure notification email

**Non-Goals:**
- Write back to SAP S/4HANA
- Resolve or release blocked invoices
- Cover invoices older than 7 days in a single run
- Integrate with SAP Analytics Cloud

## Decisions

**D1: Single OData call with $expand vs. two separate calls**
Chose single call with `$expand=to_SuplrInvcItemPurOrdRef` to reduce round trips and keep matching logic simple. The expand returns PO ref items inline per invoice. Alternative (separate call per invoice) would hit rate limits for large volumes.

**D2: Unmatched detection logic**
An invoice is flagged as unmatched if:
- `to_SuplrInvcItemPurOrdRef.results` is empty or absent (no PO line referenced), OR
- `PaymentBlockingReason` is non-empty (payment manually blocked)
This covers both GR/PO match failures and manually blocked invoices.

**D3: Due date and discount deadline computation in Code node**
JavaScript Code node computes:
- `netDueDate = DueCalculationBaseDate + NetPaymentDays days`
- `discount1Deadline = DueCalculationBaseDate + CashDiscount1Days days`
- `discount2Deadline = DueCalculationBaseDate + CashDiscount2Days days`
This avoids a separate payment terms API call.

**D4: SMTP for email dispatch**
n8n's built-in `emailSend` node (SMTP) is used. Microsoft Outlook / Gmail are available via SMTP relay in the customer environment. No additional connector needed.

## Risks / Trade-offs

- [Large invoice volumes] → OData paging via `$top`/`$skip` is handled by fetching up to 1000 records. Pagination loop not implemented in MVP; mitigated by 7-day filter scope.
- [Authentication] → Basic Auth used in the node credential; OAuth2 client credentials preferred for production. Credential type is configurable in n8n UI.
- [Date filtering OData syntax] → `datetime'YYYY-MM-DDTHH:MM:SS'` format is required for S/4HANA OData v2; incorrect format silently returns all records.
- [Missing `DueCalculationBaseDate`] → Falls back to `PostingDate` for due date computation if `DueCalculationBaseDate` is null.
