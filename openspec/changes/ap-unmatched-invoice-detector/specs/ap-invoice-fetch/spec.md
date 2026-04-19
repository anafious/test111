## ADDED Requirements

### Requirement: Fetch Supplier Invoices from SAP S/4HANA

The workflow SHALL query `API_SUPPLIERINVOICE_PROCESS_SRV` via HTTP Request node to retrieve supplier invoice headers for the last 7 days with PO reference items expanded inline.

#### Scenario: Successful invoice retrieval

Given the S/4HANA system is reachable and credentials are valid,
When the Schedule Trigger fires on Monday at 07:00,
Then the HTTP Request node calls `GET .../A_SupplierInvoice` with `$filter`, `$expand=to_SuplrInvcItemPurOrdRef`, and `$top=1000`,
And returns the `d.results` array of invoice objects with nested `to_SuplrInvcItemPurOrdRef.results`.

#### Scenario: API error routing

Given the S/4HANA API returns a 4xx or 5xx HTTP status,
When the HTTP Request node encounters the error,
Then it routes to the error handler node,
And the workflow does not stop silently.
