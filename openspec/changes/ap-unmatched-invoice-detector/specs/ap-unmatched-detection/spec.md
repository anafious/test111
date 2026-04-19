## ADDED Requirements

### Requirement: Detect Unmatched Invoices

The workflow MUST detect unmatched invoices by processing the invoice array and enriching each flagged record with computed due dates and discount deadlines.

#### Scenario: Invoice with no PO reference flagged

Given an invoice header where `to_SuplrInvcItemPurOrdRef.results` is empty or absent,
When the detection code runs,
Then the invoice is included in the unmatched output with `matchStatus = 'No PO Reference'`.

#### Scenario: Invoice with payment block flagged

Given an invoice header where `PaymentBlockingReason` is non-empty,
When the detection code runs,
Then the invoice is included in the unmatched output with `matchStatus = 'Payment Blocked'`.

#### Scenario: Matched invoice excluded

Given an invoice with PO references and no payment block,
When the detection code runs,
Then the invoice is NOT included in the output array.

#### Scenario: Due date and discount deadline computed

Given an invoice with `DueCalculationBaseDate`, `NetPaymentDays`, and `CashDiscount1Days`,
When the Code node enriches the record,
Then `netDueDate` equals the base date plus `NetPaymentDays` calendar days,
And `discount1Deadline` equals the base date plus `CashDiscount1Days` days when `CashDiscount1Days > 0`.
