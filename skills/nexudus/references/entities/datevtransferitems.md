# DatevTransferItems

<!-- BEGIN:GENERATED entity=DatevTransferItems -->

An invoice, credit note, payment or customer that Nexudus sent, or is sending, to the tax advisor's DATEV client in a DATEV transfer file, with the DATEV document number and debtor account it was booked with.

DatevTransferItems support Search, Get, Create, Update (no Delete via API).

| Command | Description |
| --- | --- |
| `nexudus datevtransferitems list --agent` | List all datevtransferitems |
| `nexudus datevtransferitems list --id <id> --agent` | Filter by single ID |
| `nexudus datevtransferitems list --id <id1> --id <id2> --agent` | Filter by multiple IDs |
| `nexudus datevtransferitems list --unique-id <guid> --agent` | Filter by UniqueId (GUID) |
| `nexudus datevtransferitems list --datev-transfer-id <value> --datev-transfer-file-name <value> --agent` | Filter datevtransferitems by properties |
| `nexudus datevtransferitems list --page-number 2 --page-size 10 --agent` | Paginated list |
| `nexudus datevtransferitems list --order-by <property> --dir 0 --agent` | Sort results (0=asc, 1=desc) |
| `nexudus datevtransferitems get <id> --agent` | Get single datevtransferitem |
| `nexudus datevtransferitems create --datev-transfer-id <value> --business-id <value> --record-type <value> --record-id <value> --action <value> --agent` | Create datevtransferitem |
| `nexudus datevtransferitems update <id> --name "New Name" --agent` | Update datevtransferitem |

#### DatevTransferItem list filter options

| Option | Type | Description |
| --- | --- | --- |
| `--datev-transfer-id` | long | ID of the DATEV transfer (file) the record went in |
| `--datev-transfer-file-name` | string | Display value for DatevTransfer.FileName. |
| `--business-id` | long | ID of the location the invoice, payment or customer belongs to |
| `--record-type` | enum | Invoice (an invoice or credit note), Payment (a payment or refund) or Customer (debtor master data) |
| `--record-id` | int | ID of the invoice, payment (ledger entry) or customer; kept when the record is deleted |
| `--from-record-id` | range | |
| `--to-record-id` | range | |
| `--action` | enum | Post (the record's postings) or Reverse (a general reversal of postings sent before) |
| `--coworker-invoice-id` | long | ID of the invoice or credit note posted, or the invoice a payment was for |
| `--coworker-invoice-invoice-number` | string | Display value for CoworkerInvoice.InvoiceNumber. |
| `--coworker-ledger-entry-id` | long | ID of the payment or refund posted; empty for invoices and customers |
| `--coworker-ledger-entry-description` | string | Display value for CoworkerLedgerEntry.Description. |
| `--coworker-id` | long | ID of the customer: the debtor of an invoice or payment, or the customer whose master data was sent |
| `--coworker-full-name` | string | Display value for Coworker.FullName. |
| `--reference` | string | Invoice number or customer name when the record was transferred |
| `--document-number` | string | The invoice number as written in DATEV's Belegfeld 1 (only the characters DATEV accepts) |
| `--debtor-account` | int | DATEV debtor (personal) account the record was booked to |
| `--from-debtor-account` | range | |
| `--to-debtor-account` | range | |
| `--amount` | decimal | Gross amount posted (sum of the record's postings) |
| `--from-amount` | range | |
| `--to-amount` | range | |
| `--document-guid` | string | GUID of the invoice PDF uploaded to DATEV Unternehmen online and linked from the postings (Beleglink) |
| `--document-uploaded-on` | DateTime | When DATEV Unternehmen online stored the PDF (DocumentGuid), in UTC; empty while it is still to be uploaded |
| `--from-document-uploaded-on` | range | |
| `--to-document-uploaded-on` | range | |
| `--changed-on` | DateTime | When Nexudus found that the record no longer matches what this posting sent to DATEV (an edited invoice), in UTC; a correction is due. Empty while it matches |
| `--from-changed-on` | range | |
| `--to-changed-on` | range | |
| `--reversed-item-id` | int | Reversals only: ID of the transfer item whose postings this one reverses in DATEV (general reversal) |
| `--from-reversed-item-id` | range | |
| `--to-reversed-item-id` | range | |
| `--active` | bool | True while the record counts as sent (or being sent); false once its transfer was discarded or a correction replaced it |
| `--from-created-on` | range | |
| `--to-created-on` | range | |
| `--from-updated-on` | range | |
| `--to-updated-on` | range | |

#### DatevTransferItem sorting

| Option | Description |
| --- | --- |
| `--order-by <property>` | Property name to sort by |
| `--dir <0\|1>` | Sort direction: 0 = ascending, 1 = descending |

Default sort: `CreatedOn` descending. If no `--order-by` is specified, the API returns results ordered by `CreatedOn` (descending).

#### DatevTransferItem create options

| Option | Type | Description |
| --- | --- | --- |
| `--datev-transfer-id` | long, required | ID of the DATEV transfer (file) the record went in |
| `--business-id` | long, required | ID of the location the invoice, payment or customer belongs to |
| `--record-type` | enum, required | Invoice (an invoice or credit note), Payment (a payment or refund) or Customer (debtor master data) |
| `--record-id` | int, required | ID of the invoice, payment (ledger entry) or customer; kept when the record is deleted |
| `--action` | enum, required | Post (the record's postings) or Reverse (a general reversal of postings sent before) |
| `--coworker-invoice-id` | long | ID of the invoice or credit note posted, or the invoice a payment was for |
| `--coworker-ledger-entry-id` | long | ID of the payment or refund posted; empty for invoices and customers |
| `--coworker-id` | long | ID of the customer: the debtor of an invoice or payment, or the customer whose master data was sent |
| `--reference` | string | Invoice number or customer name when the record was transferred |
| `--document-number` | string | The invoice number as written in DATEV's Belegfeld 1 (only the characters DATEV accepts) |
| `--debtor-account` | int | DATEV debtor (personal) account the record was booked to |
| `--amount` | decimal | Gross amount posted (sum of the record's postings) |
| `--document-guid` | string | GUID of the invoice PDF uploaded to DATEV Unternehmen online and linked from the postings (Beleglink) |
| `--document-uploaded-on` | DateTime | When DATEV Unternehmen online stored the PDF (DocumentGuid), in UTC; empty while it is still to be uploaded |
| `--changed-on` | DateTime | When Nexudus found that the record no longer matches what this posting sent to DATEV (an edited invoice), in UTC; a correction is due. Empty while it matches |
| `--reversed-item-id` | int | Reversals only: ID of the transfer item whose postings this one reverses in DATEV (general reversal) |
| `--active` | bool | True while the record counts as sent (or being sent); false once its transfer was discarded or a correction replaced it |

#### DatevTransferItem update options

| Option | Type | Description |
| --- | --- | --- |
| `--datev-transfer-id` | long | ID of the DATEV transfer (file) the record went in |
| `--business-id` | long | ID of the location the invoice, payment or customer belongs to |
| `--record-type` | enum | Invoice (an invoice or credit note), Payment (a payment or refund) or Customer (debtor master data) |
| `--record-id` | int | ID of the invoice, payment (ledger entry) or customer; kept when the record is deleted |
| `--action` | enum | Post (the record's postings) or Reverse (a general reversal of postings sent before) |
| `--coworker-invoice-id` | long | ID of the invoice or credit note posted, or the invoice a payment was for |
| `--coworker-ledger-entry-id` | long | ID of the payment or refund posted; empty for invoices and customers |
| `--coworker-id` | long | ID of the customer: the debtor of an invoice or payment, or the customer whose master data was sent |
| `--reference` | string | Invoice number or customer name when the record was transferred |
| `--document-number` | string | The invoice number as written in DATEV's Belegfeld 1 (only the characters DATEV accepts) |
| `--debtor-account` | int | DATEV debtor (personal) account the record was booked to |
| `--amount` | decimal | Gross amount posted (sum of the record's postings) |
| `--document-guid` | string | GUID of the invoice PDF uploaded to DATEV Unternehmen online and linked from the postings (Beleglink) |
| `--document-uploaded-on` | DateTime | When DATEV Unternehmen online stored the PDF (DocumentGuid), in UTC; empty while it is still to be uploaded |
| `--changed-on` | DateTime | When Nexudus found that the record no longer matches what this posting sent to DATEV (an edited invoice), in UTC; a correction is due. Empty while it matches |
| `--reversed-item-id` | int | Reversals only: ID of the transfer item whose postings this one reverses in DATEV (general reversal) |
| `--active` | bool | True while the record counts as sent (or being sent); false once its transfer was discarded or a correction replaced it |

#### DatevTransferItem PII fields

In non-interactive mode, these fields are tokenized in output. You can pass those tokens back into create/update options and the CLI resolves them before sending API requests.

| Option | Category | Token example |
| --- | --- | --- |
| `--coworker-full-name` | `NAME` | `«PII:NAME:a3f2b1c9»` |

Example:

`nexudus datevtransferitems update <id> --coworker-full-name "«PII:NAME:a3f2b1c9»" --agent`

#### DatevTransferItem enum values

| Option | Valid values |
| ------ | ------------ |
| `--record-type` | `1` Invoice, `2` Payment, `3` Customer |
| `--action` | `1` Post, `2` Reverse |

<!-- END:GENERATED entity=DatevTransferItems -->
