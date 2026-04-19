## Why

AP teams have no automated mechanism to detect supplier invoices that are unmatched (missing PO reference or payment-blocked) in SAP S/4HANA. The CFO has no weekly visibility into these exceptions, leading to payment delays and missed early-payment discounts.

## What Changes

- New n8n workflow that runs every Monday at 07:00 and queries SAP S/4HANA OData API for supplier invoices
- Filtering logic to identify unmatched invoices (no PO ref item or PaymentBlockingReason set)
- HTML summary email with full invoice context sent to the CFO via SMTP

## Capabilities

### New Capabilities
- `ap-invoice-fetch`: Retrieve supplier invoice headers with payment terms, due dates, and discount fields from SAP S/4HANA via `API_SUPPLIERINVOICE_PROCESS_SRV`
- `ap-po-ref-fetch`: Retrieve PO reference items per invoice via `A_SuplrInvcItemPurOrdRef` entity (used for matching detection)
- `ap-unmatched-detection`: Join invoice headers with PO reference data; flag invoices with no PO ref entries or non-empty `PaymentBlockingReason`
- `ap-cfo-email-report`: Build formatted HTML table and send weekly email summary to CFO address via SMTP

### Modified Capabilities
(none)

## Impact

- New file: `assets/n8n/workflows/ap-unmatched-invoice-detector.n8n.json`
- Requires n8n credentials: SAP S/4HANA HTTP Basic Auth (or OAuth2), SMTP
- No write-back to SAP S/4HANA; read-only OData queries only
- API: `GET /sap/opu/odata/sap/API_SUPPLIERINVOICE_PROCESS_SRV/A_SupplierInvoice` with `$expand=to_SuplrInvcItemPurOrdRef`
