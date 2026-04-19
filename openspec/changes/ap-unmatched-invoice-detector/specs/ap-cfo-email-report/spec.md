## ADDED Requirements

### Requirement: Build and Send Weekly CFO Email Report

The workflow SHALL build an HTML email from the unmatched invoice list and MUST dispatch it to the CFO via SMTP every Monday at 07:00.

#### Scenario: Unmatched invoices found – full report sent

Given unmatched invoices were detected (count > 0),
When the Build Email node runs,
Then it generates an HTML email body with a styled table containing Invoice ID, Supplier, PO Reference, Net Due Date, Disc. 1 %, Disc. 1 Deadline, Gross Amount, Currency, and Payment Block,
And the Send Email node dispatches it to the CFO with subject `Weekly AP Exception Report – Unmatched Invoices (<runDate>)`.

#### Scenario: No unmatched invoices – notice sent

Given no unmatched invoices were detected (count == 0),
When the Build Email node runs,
Then it generates a brief "no exceptions this week" HTML message,
And the Send Email node dispatches it to the CFO address.

#### Scenario: API error – failure notification sent

Given the Fetch Invoices HTTP node fails,
When the error handler Code node runs,
Then it generates an error notification HTML message,
And the Send Email node dispatches a failure alert to the CFO address.
