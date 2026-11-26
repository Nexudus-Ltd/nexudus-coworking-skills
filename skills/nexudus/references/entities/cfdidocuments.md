# CfdiDocuments

<!-- BEGIN:GENERATED entity=CfdiDocuments -->

A Mexican electronic invoice (CFDI) Nexudus stamped, or tried to stamp, through the location's Facturapi account for an invoice, credit note, payment or global invoice. Holds the SAT fiscal folio (UUID), the status and the last error.

CfdiDocuments support Search, Get, Create, Update (no Delete via API).

| Command | Description |
| --- | --- |
| `nexudus cfdidocuments list --agent` | List all cfdidocuments |
| `nexudus cfdidocuments list --id <id> --agent` | Filter by single ID |
| `nexudus cfdidocuments list --id <id1> --id <id2> --agent` | Filter by multiple IDs |
| `nexudus cfdidocuments list --unique-id <guid> --agent` | Filter by UniqueId (GUID) |
| `nexudus cfdidocuments list --business-id <value> --coworker-invoice-id <value> --agent` | Filter cfdidocuments by properties |
| `nexudus cfdidocuments list --page-number 2 --page-size 10 --agent` | Paginated list |
| `nexudus cfdidocuments list --order-by <property> --dir 0 --agent` | Sort results (0=asc, 1=desc) |
| `nexudus cfdidocuments get <id> --agent` | Get single cfdidocument |
| `nexudus cfdidocuments create --business-id <value> --document-type <value> --status <value> --attempts <value> --agent` | Create cfdidocument |
| `nexudus cfdidocuments update <id> --name "New Name" --agent` | Update cfdidocument |

#### CfdiDocument list filter options

| Option | Type | Description |
| --- | --- | --- |
| `--business-id` | long | ID of the location whose Facturapi organization issued the document |
| `--coworker-invoice-id` | long | ID of the Nexudus invoice or credit note the CFDI was stamped for; empty for global invoices and payment complements |
| `--coworker-invoice-invoice-number` | string | Display value for CoworkerInvoice.InvoiceNumber. |
| `--coworker-invoice-bill-to-name` | string | Display value for CoworkerInvoice.BillToName. |
| `--coworker-invoice-total-amount` | decimal | Display value for CoworkerInvoice.TotalAmount. |
| `--from-coworker-invoice-total-amount` | range | |
| `--to-coworker-invoice-total-amount` | range | |
| `--coworker-ledger-entry-id` | long | ID of the payment a payment complement (Pago) was stamped for; empty for other documents |
| `--coworker-ledger-entry-description` | string | Display value for CoworkerLedgerEntry.Description. |
| `--coworker-ledger-entry-credit` | decimal | Display value for CoworkerLedgerEntry.Credit. |
| `--from-coworker-ledger-entry-credit` | range | |
| `--to-coworker-ledger-entry-credit` | range | |
| `--document-type` | enum | Income (Ingreso, an invoice), Egress (Egreso, a credit note), Payment (Pago, a payment complement) or Global (global invoice to público en general) |
| `--status` | enum | Queued (waiting to be stamped), Pending (sent, the SAT has not answered yet), Stamped, Failed (needs the admin, see LastError), CancellationPending, Cancelled or CancellationRejected |
| `--live` | bool | True when stamped with a Live key and sent to the SAT; false for test-mode documents, which have no fiscal validity |
| `--provider-id` | string | Facturapi invoice id |
| `--uuid` | string | Fiscal folio (UUID) the SAT assigned when the document was stamped |
| `--due-on` | DateTime | When a queued document is next due to be sent (stamp delay or retry backoff), in UTC |
| `--from-due-on` | range | |
| `--to-due-on` | range | |
| `--attempts` | int | Stamping requests sent so far |
| `--from-attempts` | range | |
| `--to-attempts` | range | |
| `--payment-method` | string | SAT payment method: PUE (paid in one installment) or PPD (in installments or deferred) |
| `--payment-form` | string | SAT payment form code (c_FormaPago), e.g. 03 transfer, 04 credit card, 99 to be defined |
| `--series` | string | CFDI series (the location's Nexudus series) |
| `--folio` | int | CFDI folio within the series, assigned by Facturapi |
| `--from-folio` | range | |
| `--to-folio` | range | |
| `--total` | decimal | Total of the stamped CFDI in its currency |
| `--from-total` | range | |
| `--to-total` | range | |
| `--currency-code` | string | ISO currency of the CFDI |
| `--exchange-rate` | decimal | Mexican pesos per unit of the CFDI currency (1 for MXN) |
| `--from-exchange-rate` | range | |
| `--to-exchange-rate` | range | |
| `--installment` | int | Payment complements: installment number for the related invoice |
| `--from-installment` | range | |
| `--to-installment` | range | |
| `--previous-balance` | decimal | Payment complements: balance of the related invoice before the payment |
| `--from-previous-balance` | range | |
| `--to-previous-balance` | range | |
| `--amount` | decimal | Payment complements: amount of the payment applied to the related invoice |
| `--from-amount` | range | |
| `--to-amount` | range | |
| `--cancellation-motive` | string | SAT cancellation motive: 01 replaced, 02 error without replacement, 03 not carried out, 04 global invoice |
| `--substitution-uuid` | string | Motive 01: UUID of the CFDI that replaces this one |
| `--verification-url` | string | SAT page that verifies the CFDI (the link in the PDF's QR code) |
| `--xml-file-file-name` | string | Current file name of the stamped CFDI XML (read-only; upload via the corresponding URL field) |
| `--new-xml-file-url` | string | URL of a new file to upload as the stamped CFDI XML |
| `--clear-xml-file-file` | bool | Set to true to remove the current stamped CFDI XML file |
| `--pdf-file-file-name` | string | Current file name of the CFDI PDF (read-only; upload via the corresponding URL field) |
| `--new-pdf-file-url` | string | URL of a new file to upload as the CFDI PDF |
| `--clear-pdf-file-file` | bool | Set to true to remove the current CFDI PDF file |
| `--last-error-code` | string | Provider, PAC or SAT code of the last failure, e.g. CFDI40162 |
| `--last-error` | string | What went wrong the last time, in words the admin can act on |
| `--stamped-on` | DateTime | When the SAT stamped the document, in UTC |
| `--from-stamped-on` | range | |
| `--to-stamped-on` | range | |
| `--cancelled-on` | DateTime | When the SAT accepted the cancellation, in UTC |
| `--from-cancelled-on` | range | |
| `--to-cancelled-on` | range | |
| `--global-document-id` | int | On a row that records an invoice included in a global invoice: the ID of that global invoice's CFDI document |
| `--from-global-document-id` | range | |
| `--to-global-document-id` | range | |
| `--periodicity` | string | Global invoices: the period they cover, day, week, fortnight or month |
| `--period-start` | DateTime | Global invoices: first day of the period they cover, in the location's time zone |
| `--from-period-start` | range | |
| `--to-period-start` | range | |
| `--period-end` | DateTime | Global invoices: the day after the period they cover ends, in the location's time zone |
| `--from-period-end` | range | |
| `--to-period-end` | range | |
| `--from-created-on` | range | |
| `--to-created-on` | range | |
| `--from-updated-on` | range | |
| `--to-updated-on` | range | |

#### CfdiDocument sorting

| Option | Description |
| --- | --- |
| `--order-by <property>` | Property name to sort by |
| `--dir <0\|1>` | Sort direction: 0 = ascending, 1 = descending |

Default sort: `CreatedOn` descending. If no `--order-by` is specified, the API returns results ordered by `CreatedOn` (descending).

#### CfdiDocument create options

| Option | Type | Description |
| --- | --- | --- |
| `--business-id` | long, required | ID of the location whose Facturapi organization issued the document |
| `--coworker-invoice-id` | long | ID of the Nexudus invoice or credit note the CFDI was stamped for; empty for global invoices and payment complements |
| `--coworker-ledger-entry-id` | long | ID of the payment a payment complement (Pago) was stamped for; empty for other documents |
| `--document-type` | enum, required | Income (Ingreso, an invoice), Egress (Egreso, a credit note), Payment (Pago, a payment complement) or Global (global invoice to público en general) |
| `--status` | enum, required | Queued (waiting to be stamped), Pending (sent, the SAT has not answered yet), Stamped, Failed (needs the admin, see LastError), CancellationPending, Cancelled or CancellationRejected |
| `--live` | bool | True when stamped with a Live key and sent to the SAT; false for test-mode documents, which have no fiscal validity |
| `--provider-id` | string | Facturapi invoice id |
| `--uuid` | string | Fiscal folio (UUID) the SAT assigned when the document was stamped |
| `--due-on` | DateTime | When a queued document is next due to be sent (stamp delay or retry backoff), in UTC |
| `--attempts` | int, required | Stamping requests sent so far |
| `--payment-method` | string | SAT payment method: PUE (paid in one installment) or PPD (in installments or deferred) |
| `--payment-form` | string | SAT payment form code (c_FormaPago), e.g. 03 transfer, 04 credit card, 99 to be defined |
| `--series` | string | CFDI series (the location's Nexudus series) |
| `--folio` | int | CFDI folio within the series, assigned by Facturapi |
| `--total` | decimal | Total of the stamped CFDI in its currency |
| `--currency-code` | string | ISO currency of the CFDI |
| `--exchange-rate` | decimal | Mexican pesos per unit of the CFDI currency (1 for MXN) |
| `--installment` | int | Payment complements: installment number for the related invoice |
| `--previous-balance` | decimal | Payment complements: balance of the related invoice before the payment |
| `--amount` | decimal | Payment complements: amount of the payment applied to the related invoice |
| `--cancellation-motive` | string | SAT cancellation motive: 01 replaced, 02 error without replacement, 03 not carried out, 04 global invoice |
| `--substitution-uuid` | string | Motive 01: UUID of the CFDI that replaces this one |
| `--verification-url` | string | SAT page that verifies the CFDI (the link in the PDF's QR code) |
| `--new-xml-file-url` | string | URL of a new file to upload as the stamped CFDI XML |
| `--clear-xml-file-file` | bool | Set to true to remove the current stamped CFDI XML file |
| `--new-pdf-file-url` | string | URL of a new file to upload as the CFDI PDF |
| `--clear-pdf-file-file` | bool | Set to true to remove the current CFDI PDF file |
| `--last-error-code` | string | Provider, PAC or SAT code of the last failure, e.g. CFDI40162 |
| `--last-error` | string | What went wrong the last time, in words the admin can act on |
| `--stamped-on` | DateTime | When the SAT stamped the document, in UTC |
| `--cancelled-on` | DateTime | When the SAT accepted the cancellation, in UTC |
| `--global-document-id` | int | On a row that records an invoice included in a global invoice: the ID of that global invoice's CFDI document |
| `--periodicity` | string | Global invoices: the period they cover, day, week, fortnight or month |
| `--period-start` | DateTime | Global invoices: first day of the period they cover, in the location's time zone |
| `--period-end` | DateTime | Global invoices: the day after the period they cover ends, in the location's time zone |

#### CfdiDocument update options

| Option | Type | Description |
| --- | --- | --- |
| `--business-id` | long | ID of the location whose Facturapi organization issued the document |
| `--coworker-invoice-id` | long | ID of the Nexudus invoice or credit note the CFDI was stamped for; empty for global invoices and payment complements |
| `--coworker-ledger-entry-id` | long | ID of the payment a payment complement (Pago) was stamped for; empty for other documents |
| `--document-type` | enum | Income (Ingreso, an invoice), Egress (Egreso, a credit note), Payment (Pago, a payment complement) or Global (global invoice to público en general) |
| `--status` | enum | Queued (waiting to be stamped), Pending (sent, the SAT has not answered yet), Stamped, Failed (needs the admin, see LastError), CancellationPending, Cancelled or CancellationRejected |
| `--live` | bool | True when stamped with a Live key and sent to the SAT; false for test-mode documents, which have no fiscal validity |
| `--provider-id` | string | Facturapi invoice id |
| `--uuid` | string | Fiscal folio (UUID) the SAT assigned when the document was stamped |
| `--due-on` | DateTime | When a queued document is next due to be sent (stamp delay or retry backoff), in UTC |
| `--attempts` | int | Stamping requests sent so far |
| `--payment-method` | string | SAT payment method: PUE (paid in one installment) or PPD (in installments or deferred) |
| `--payment-form` | string | SAT payment form code (c_FormaPago), e.g. 03 transfer, 04 credit card, 99 to be defined |
| `--series` | string | CFDI series (the location's Nexudus series) |
| `--folio` | int | CFDI folio within the series, assigned by Facturapi |
| `--total` | decimal | Total of the stamped CFDI in its currency |
| `--currency-code` | string | ISO currency of the CFDI |
| `--exchange-rate` | decimal | Mexican pesos per unit of the CFDI currency (1 for MXN) |
| `--installment` | int | Payment complements: installment number for the related invoice |
| `--previous-balance` | decimal | Payment complements: balance of the related invoice before the payment |
| `--amount` | decimal | Payment complements: amount of the payment applied to the related invoice |
| `--cancellation-motive` | string | SAT cancellation motive: 01 replaced, 02 error without replacement, 03 not carried out, 04 global invoice |
| `--substitution-uuid` | string | Motive 01: UUID of the CFDI that replaces this one |
| `--verification-url` | string | SAT page that verifies the CFDI (the link in the PDF's QR code) |
| `--new-xml-file-url` | string | URL of a new file to upload as the stamped CFDI XML |
| `--clear-xml-file-file` | bool | Set to true to remove the current stamped CFDI XML file |
| `--new-pdf-file-url` | string | URL of a new file to upload as the CFDI PDF |
| `--clear-pdf-file-file` | bool | Set to true to remove the current CFDI PDF file |
| `--last-error-code` | string | Provider, PAC or SAT code of the last failure, e.g. CFDI40162 |
| `--last-error` | string | What went wrong the last time, in words the admin can act on |
| `--stamped-on` | DateTime | When the SAT stamped the document, in UTC |
| `--cancelled-on` | DateTime | When the SAT accepted the cancellation, in UTC |
| `--global-document-id` | int | On a row that records an invoice included in a global invoice: the ID of that global invoice's CFDI document |
| `--periodicity` | string | Global invoices: the period they cover, day, week, fortnight or month |
| `--period-start` | DateTime | Global invoices: first day of the period they cover, in the location's time zone |
| `--period-end` | DateTime | Global invoices: the day after the period they cover ends, in the location's time zone |

#### CfdiDocument enum values

| Option | Valid values |
| ------ | ------------ |
| `--document-type` | `1` Income, `2` Egress, `3` Payment, `4` Global |
| `--status` | `1` Queued, `2` Pending, `3` Stamped, `4` Failed, `5` CancellationPending, `6` Cancelled, `7` CancellationRejected |

<!-- END:GENERATED entity=CfdiDocuments -->
