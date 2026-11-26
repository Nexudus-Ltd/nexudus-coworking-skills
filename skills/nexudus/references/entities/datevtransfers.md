# DatevTransfers

<!-- BEGIN:GENERATED entity=DatevTransfers -->

A DATEV-Format file (customers, invoices, credit notes or payments of one month) Nexudus uploaded, or is about to upload, to the tax advisor's DATEV client through DATEV Buchungsdatenservice. Holds the DATEV job, the status and DATEV's validation details.

DatevTransfers support Search, Get, Create, Update (no Delete via API).

| Command | Description |
| --- | --- |
| `nexudus datevtransfers list --agent` | List all datevtransfers |
| `nexudus datevtransfers list --id <id> --agent` | Filter by single ID |
| `nexudus datevtransfers list --id <id1> --id <id2> --agent` | Filter by multiple IDs |
| `nexudus datevtransfers list --unique-id <guid> --agent` | Filter by UniqueId (GUID) |
| `nexudus datevtransfers list --business-id <value> --consultant-number <value> --agent` | Filter datevtransfers by properties |
| `nexudus datevtransfers list --page-number 2 --page-size 10 --agent` | Paginated list |
| `nexudus datevtransfers list --order-by <property> --dir 0 --agent` | Sort results (0=asc, 1=desc) |
| `nexudus datevtransfers get <id> --agent` | Get single datevtransfer |
| `nexudus datevtransfers create --business-id <value> --consultant-number <value> --client-number <value> --kind <value> --year <value> --month <value> --part <value> --status <value> --record-count <value> --attempts <value> --checks <value> --agent` | Create datevtransfer |
| `nexudus datevtransfers update <id> --name "New Name" --agent` | Update datevtransfer |

#### DatevTransfer list filter options

| Option | Type | Description |
| --- | --- | --- |
| `--business-id` | long | ID of the location that owns the DATEV connection the file was uploaded with (its invoices can come from every location sharing that DATEV client) |
| `--consultant-number` | int | DATEV consultant number (Beraternummer) of the client the file went to |
| `--from-consultant-number` | range | |
| `--to-consultant-number` | range | |
| `--client-number` | int | DATEV client number (Mandantennummer) of the client the file went to |
| `--from-client-number` | range | |
| `--to-client-number` | range | |
| `--kind` | enum | Debtors (customer master data), Invoices, CreditNotes, Payments or Corrections |
| `--year` | int | Year of the month the file covers |
| `--from-year` | range | |
| `--to-year` | range | |
| `--month` | int | Month (1-12) the file covers |
| `--from-month` | range | |
| `--to-month` | range | |
| `--part` | int | 0 for a whole month; 1 or 2 when a DATEV fiscal year starts or ends inside the month and the month is split |
| `--from-part` | range | |
| `--to-part` | range | |
| `--period-from` | DateTime | First day the file covers (DateFrom in the file header) |
| `--from-period-from` | range | |
| `--to-period-from` | range | |
| `--period-to` | DateTime | Last day the file covers (DateTo in the file header) |
| `--from-period-to` | range | |
| `--to-period-to` | range | |
| `--fiscal-year-start` | DateTime | First day of the DATEV fiscal year the file is booked into |
| `--from-fiscal-year-start` | range | |
| `--to-fiscal-year-start` | range | |
| `--label` | string | Batch label written in the file header, shown in DATEV |
| `--file-name` | string | Name of the uploaded DATEV-Format file |
| `--file-file-name` | string | Current file name of the DATEV-Format file (read-only; upload via the corresponding URL field) |
| `--new-file-url` | string | URL of a new file to upload as the DATEV-Format file |
| `--clear-file-file` | bool | Set to true to remove the current DATEV-Format file file |
| `--job-id` | string | ID of the DATEV job that processes the file |
| `--status` | enum | Queued (built, waiting to be uploaded), Pending (uploaded, DATEV is processing it), Succeeded (DATEV accepted the file), Failed (refused or not uploaded, see LastError) or Discarded (a failed file an admin gave up; its records can be sent again) |
| `--record-count` | int | Postings (or customers, for a Debtors file) in the file |
| `--from-record-count` | range | |
| `--to-record-count` | range | |
| `--validation-details` | string | DATEV's validation details of a refused file, as DATEV returned them (JSON) |
| `--last-error` | string | Why the file failed, in words the admin can act on |
| `--last-error-help-url` | string | DATEV's help page for the last error |
| `--attempts` | int | Uploads sent so far |
| `--from-attempts` | range | |
| `--to-attempts` | range | |
| `--checks` | int | Job status queries sent so far |
| `--from-checks` | range | |
| `--to-checks` | range | |
| `--check-due-on` | DateTime | When a queued file is next due to be uploaded, or a pending job to be checked, in UTC |
| `--from-check-due-on` | range | |
| `--to-check-due-on` | range | |
| `--uploaded-on` | DateTime | When DATEV received the file, in UTC |
| `--from-uploaded-on` | range | |
| `--to-uploaded-on` | range | |
| `--completed-on` | DateTime | When DATEV finished processing the file (or it failed), in UTC |
| `--from-completed-on` | range | |
| `--to-completed-on` | range | |
| `--requested-by` | string | The admin who chose Transfer now, or the transfer rule |
| `--from-created-on` | range | |
| `--to-created-on` | range | |
| `--from-updated-on` | range | |
| `--to-updated-on` | range | |

#### DatevTransfer sorting

| Option | Description |
| --- | --- |
| `--order-by <property>` | Property name to sort by |
| `--dir <0\|1>` | Sort direction: 0 = ascending, 1 = descending |

Default sort: `CreatedOn` descending. If no `--order-by` is specified, the API returns results ordered by `CreatedOn` (descending).

#### DatevTransfer create options

| Option | Type | Description |
| --- | --- | --- |
| `--business-id` | long, required | ID of the location that owns the DATEV connection the file was uploaded with (its invoices can come from every location sharing that DATEV client) |
| `--consultant-number` | int, required | DATEV consultant number (Beraternummer) of the client the file went to |
| `--client-number` | int, required | DATEV client number (Mandantennummer) of the client the file went to |
| `--kind` | enum, required | Debtors (customer master data), Invoices, CreditNotes, Payments or Corrections |
| `--year` | int, required | Year of the month the file covers |
| `--month` | int, required | Month (1-12) the file covers |
| `--part` | int, required | 0 for a whole month; 1 or 2 when a DATEV fiscal year starts or ends inside the month and the month is split |
| `--period-from` | DateTime | First day the file covers (DateFrom in the file header) |
| `--period-to` | DateTime | Last day the file covers (DateTo in the file header) |
| `--fiscal-year-start` | DateTime | First day of the DATEV fiscal year the file is booked into |
| `--label` | string | Batch label written in the file header, shown in DATEV |
| `--file-name` | string | Name of the uploaded DATEV-Format file |
| `--new-file-url` | string | URL of a new file to upload as the DATEV-Format file |
| `--clear-file-file` | bool | Set to true to remove the current DATEV-Format file file |
| `--job-id` | string | ID of the DATEV job that processes the file |
| `--status` | enum, required | Queued (built, waiting to be uploaded), Pending (uploaded, DATEV is processing it), Succeeded (DATEV accepted the file), Failed (refused or not uploaded, see LastError) or Discarded (a failed file an admin gave up; its records can be sent again) |
| `--record-count` | int, required | Postings (or customers, for a Debtors file) in the file |
| `--validation-details` | string | DATEV's validation details of a refused file, as DATEV returned them (JSON) |
| `--last-error` | string | Why the file failed, in words the admin can act on |
| `--last-error-help-url` | string | DATEV's help page for the last error |
| `--attempts` | int, required | Uploads sent so far |
| `--checks` | int, required | Job status queries sent so far |
| `--check-due-on` | DateTime | When a queued file is next due to be uploaded, or a pending job to be checked, in UTC |
| `--uploaded-on` | DateTime | When DATEV received the file, in UTC |
| `--completed-on` | DateTime | When DATEV finished processing the file (or it failed), in UTC |
| `--requested-by` | string | The admin who chose Transfer now, or the transfer rule |

#### DatevTransfer update options

| Option | Type | Description |
| --- | --- | --- |
| `--business-id` | long | ID of the location that owns the DATEV connection the file was uploaded with (its invoices can come from every location sharing that DATEV client) |
| `--consultant-number` | int | DATEV consultant number (Beraternummer) of the client the file went to |
| `--client-number` | int | DATEV client number (Mandantennummer) of the client the file went to |
| `--kind` | enum | Debtors (customer master data), Invoices, CreditNotes, Payments or Corrections |
| `--year` | int | Year of the month the file covers |
| `--month` | int | Month (1-12) the file covers |
| `--part` | int | 0 for a whole month; 1 or 2 when a DATEV fiscal year starts or ends inside the month and the month is split |
| `--period-from` | DateTime | First day the file covers (DateFrom in the file header) |
| `--period-to` | DateTime | Last day the file covers (DateTo in the file header) |
| `--fiscal-year-start` | DateTime | First day of the DATEV fiscal year the file is booked into |
| `--label` | string | Batch label written in the file header, shown in DATEV |
| `--file-name` | string | Name of the uploaded DATEV-Format file |
| `--new-file-url` | string | URL of a new file to upload as the DATEV-Format file |
| `--clear-file-file` | bool | Set to true to remove the current DATEV-Format file file |
| `--job-id` | string | ID of the DATEV job that processes the file |
| `--status` | enum | Queued (built, waiting to be uploaded), Pending (uploaded, DATEV is processing it), Succeeded (DATEV accepted the file), Failed (refused or not uploaded, see LastError) or Discarded (a failed file an admin gave up; its records can be sent again) |
| `--record-count` | int | Postings (or customers, for a Debtors file) in the file |
| `--validation-details` | string | DATEV's validation details of a refused file, as DATEV returned them (JSON) |
| `--last-error` | string | Why the file failed, in words the admin can act on |
| `--last-error-help-url` | string | DATEV's help page for the last error |
| `--attempts` | int | Uploads sent so far |
| `--checks` | int | Job status queries sent so far |
| `--check-due-on` | DateTime | When a queued file is next due to be uploaded, or a pending job to be checked, in UTC |
| `--uploaded-on` | DateTime | When DATEV received the file, in UTC |
| `--completed-on` | DateTime | When DATEV finished processing the file (or it failed), in UTC |
| `--requested-by` | string | The admin who chose Transfer now, or the transfer rule |

#### DatevTransfer enum values

| Option | Valid values |
| ------ | ------------ |
| `--kind` | `1` Debtors, `2` Invoices, `3` CreditNotes, `4` Payments, `5` Corrections, `6` Documents, `7` PaymentsFromDatev |
| `--status` | `1` Queued, `2` Pending, `3` Succeeded, `4` Failed, `5` Discarded, `6` Resent |

<!-- END:GENERATED entity=DatevTransfers -->
