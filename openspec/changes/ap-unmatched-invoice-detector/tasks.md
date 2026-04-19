## 1. Preparation

- [x] 1.1 Re-read `product-requirements-document.md` to confirm all requirements
- [x] 1.2 Create the `assets/n8n/workflows/` directory if it does not exist
- [x] 1.3 Create `assets/n8n/asset.yaml` if it does not exist

## 2. Workflow File Creation

- [x] 2.1 Create `assets/n8n/workflows/ap-unmatched-invoice-detector.n8n.json` with the following nodes connected in order:

  **Node 1 – Schedule Trigger**
  - Type: `n8n-nodes-base.scheduleTrigger`
  - typeVersion: 1.2
  - Rule: every Monday at 07:00 (cronExpression `0 7 * * 1`)

  **Node 2 – Fetch Invoices (HTTP Request)**
  - Type: `n8n-nodes-base.httpRequest`
  - typeVersion: 4.4
  - Method: GET
  - URL: `={{ $credentials.s4hanaBaseUrl }}/sap/opu/odata/sap/API_SUPPLIERINVOICE_PROCESS_SRV/A_SupplierInvoice`
  - Query parameters (as `sendQuery: true`, `queryParameters.parameters` array):
    - `$filter`: `PostingDate ge datetime'{{ new Date(Date.now()-7*24*60*60*1000).toISOString().split('T')[0] }}T00:00:00'`
    - `$expand`: `to_SuplrInvcItemPurOrdRef`
    - `$select`: `SupplierInvoice,FiscalYear,CompanyCode,InvoicingParty,DocumentDate,PostingDate,InvoiceGrossAmount,DocumentCurrency,PaymentTerms,DueCalculationBaseDate,NetPaymentDays,CashDiscount1Days,CashDiscount1Percent,CashDiscount2Days,CashDiscount2Percent,PaymentBlockingReason,to_SuplrInvcItemPurOrdRef/PurchaseOrder,to_SuplrInvcItemPurOrdRef/PurchaseOrderItem`
    - `$format`: `json`
    - `$top`: `1000`
  - Authentication: `genericCredentialType` → `httpBasicAuth` (credential name: `S4HANA Basic Auth`)
  - On error: continue to error handler

  **Node 3 – Detect Unmatched Invoices (Code)**
  - Type: `n8n-nodes-base.code`
  - typeVersion: 2
  - Language: JavaScript
  - Logic:
    ```javascript
    const invoices = $input.item.json.d?.results ?? [];
    const unmatched = [];
    for (const inv of invoices) {
      const poRefs = inv.to_SuplrInvcItemPurOrdRef?.results ?? [];
      const isUnmatched = poRefs.length === 0 || (inv.PaymentBlockingReason && inv.PaymentBlockingReason !== '');
      if (!isUnmatched) continue;
      const baseDate = inv.DueCalculationBaseDate || inv.PostingDate || null;
      function addDays(odataDate, days) {
        if (!odataDate || !days) return null;
        const ms = parseInt(odataDate.replace('/Date(','').replace(')/',''), 10);
        const d = new Date(ms + days * 86400000);
        return d.toISOString().split('T')[0];
      }
      const baseDateStr = baseDate;
      unmatched.push({
        invoiceId: inv.SupplierInvoice,
        fiscalYear: inv.FiscalYear,
        companyCode: inv.CompanyCode,
        supplier: inv.InvoicingParty,
        documentDate: inv.DocumentDate,
        postingDate: inv.PostingDate,
        grossAmount: inv.InvoiceGrossAmount,
        currency: inv.DocumentCurrency,
        paymentTerms: inv.PaymentTerms,
        netDueDate: addDays(baseDate, Number(inv.NetPaymentDays)),
        discount1Deadline: inv.CashDiscount1Days > 0 ? addDays(baseDate, Number(inv.CashDiscount1Days)) : null,
        discount1Percent: inv.CashDiscount1Percent,
        discount2Deadline: inv.CashDiscount2Days > 0 ? addDays(baseDate, Number(inv.CashDiscount2Days)) : null,
        discount2Percent: inv.CashDiscount2Percent,
        paymentBlock: inv.PaymentBlockingReason || '',
        matchStatus: poRefs.length === 0 ? 'No PO Reference' : 'Payment Blocked',
        poReferences: poRefs.map(r => r.PurchaseOrder).filter(Boolean).join(', ') || 'None'
      });
    }
    return [{ json: { invoices: unmatched, count: unmatched.length, runDate: new Date().toISOString().split('T')[0] } }];
    ```

  **Node 4 – Build Email (Code)**
  - Type: `n8n-nodes-base.code`
  - typeVersion: 2
  - Language: JavaScript
  - Logic: Build HTML email body:
    - If `count > 0`: generate styled HTML table with all invoice fields
    - If `count == 0`: generate brief "no exceptions" message
    - Return `{ subject, htmlBody, invoiceCount: count, runDate }`

  **Node 5 – Has Unmatched Invoices? (IF)**
  - Type: `n8n-nodes-base.if`
  - typeVersion: 2.3
  - Condition: `{{ $json.invoiceCount }} > 0` (number, greater than, 0)

  **Node 6 – Send CFO Report (Send Email)**
  - Type: `n8n-nodes-base.emailSend`
  - typeVersion: 2.1
  - Connected from IF true branch (invoices found)
  - toEmail: configured via SMTP credential (set in n8n UI)
  - subject: `={{ $json.subject }}`
  - message: `={{ $json.htmlBody }}`
  - options: `{ allowUnauthorizedCerts: false }`

  **Node 7 – Send No Exceptions Notice (Send Email)**
  - Type: `n8n-nodes-base.emailSend`
  - typeVersion: 2.1
  - Connected from IF false branch (no invoices)
  - Same credential as Node 6
  - subject: `={{ $json.subject }}`
  - message: `={{ $json.htmlBody }}`

  **Node 8 – API Error Handler (Code)**
  - Type: `n8n-nodes-base.code`
  - typeVersion: 2
  - Builds error notification HTML and returns `{ subject, htmlBody }`
  - Connected from HTTP Request node's error output

  **Node 9 – Send Error Notification (Send Email)**
  - Type: `n8n-nodes-base.emailSend`
  - typeVersion: 2.1
  - Connected from Error Handler node

## 3. Connections

- [x] 3.1 Wire connections: Schedule Trigger → Fetch Invoices → Detect Unmatched → Build Email → Has Unmatched? → [true: Send CFO Report] / [false: Send No Exceptions Notice]
- [x] 3.2 Wire error path: Fetch Invoices (on error) → API Error Handler → Send Error Notification

## 4. Validation

- [x] 4.1 Validate workflow JSON with `n8n-mcp__validate-n8n-workflow` (structure valid; credential warnings are expected – configure in n8n UI)
- [x] 4.2 Verify all node `type` and `typeVersion` values match catalog values
- [x] 4.3 Verify all connections reference nodes by `name` (not `id`)
