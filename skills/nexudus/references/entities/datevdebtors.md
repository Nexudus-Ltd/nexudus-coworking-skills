# DatevDebtors

<!-- BEGIN:GENERATED entity=DatevDebtors -->

The DATEV debtor (personal) account number a customer has in the tax advisor's DATEV client, and whether a transfer or export has used it yet.

DatevDebtors support Search, Get, Create, Update (no Delete via API).

| Command | Description |
| --- | --- |
| `nexudus datevdebtors list --agent` | List all datevdebtors |
| `nexudus datevdebtors list --id <id> --agent` | Filter by single ID |
| `nexudus datevdebtors list --id <id1> --id <id2> --agent` | Filter by multiple IDs |
| `nexudus datevdebtors list --unique-id <guid> --agent` | Filter by UniqueId (GUID) |
| `nexudus datevdebtors list --business-id <value> --consultant-number <value> --agent` | Filter datevdebtors by properties |
| `nexudus datevdebtors list --page-number 2 --page-size 10 --agent` | Paginated list |
| `nexudus datevdebtors list --order-by <property> --dir 0 --agent` | Sort results (0=asc, 1=desc) |
| `nexudus datevdebtors get <id> --agent` | Get single datevdebtor |
| `nexudus datevdebtors create --business-id <value> --consultant-number <value> --client-number <value> --customer-id <value> --account-number <value> --agent` | Create datevdebtor |
| `nexudus datevdebtors update <id> --name "New Name" --agent` | Update datevdebtor |

#### DatevDebtor list filter options

| Option | Type | Description |
| --- | --- | --- |
| `--business-id` | long | ID of the location that owns the DATEV client (its customers and those of the locations sharing the client have accounts here) |
| `--consultant-number` | int | DATEV consultant number (Beraternummer) of the client the account is in |
| `--from-consultant-number` | range | |
| `--to-consultant-number` | range | |
| `--client-number` | int | DATEV client number (Mandantennummer) of the client the account is in |
| `--from-client-number` | range | |
| `--to-client-number` | range | |
| `--coworker-id` | long | ID of the customer the debtor account is for; empty once the customer was deleted (the number stays taken) |
| `--coworker-full-name` | string | Display value for Coworker.FullName. |
| `--customer-id` | int | ID of the customer, kept when the customer is deleted |
| `--from-customer-id` | range | |
| `--to-customer-id` | range | |
| `--account-number` | int | The DATEV debtor (personal) account number, one digit longer than the client's G/L accounts (10000-69999 for 4 digits) |
| `--from-account-number` | range | |
| `--to-account-number` | range | |
| `--assigned` | bool | Chosen by an admin (an account the tax advisor already had), not the next free number |
| `--sent-on` | DateTime | When an export or transfer first used the number, in UTC; after that it never changes |
| `--from-sent-on` | range | |
| `--to-sent-on` | range | |
| `--from-created-on` | range | |
| `--to-created-on` | range | |
| `--from-updated-on` | range | |
| `--to-updated-on` | range | |

#### DatevDebtor sorting

| Option | Description |
| --- | --- |
| `--order-by <property>` | Property name to sort by |
| `--dir <0\|1>` | Sort direction: 0 = ascending, 1 = descending |

Default sort: `AccountNumber` ascending. If no `--order-by` is specified, the API returns results ordered by `AccountNumber` (ascending).

#### DatevDebtor create options

| Option | Type | Description |
| --- | --- | --- |
| `--business-id` | long, required | ID of the location that owns the DATEV client (its customers and those of the locations sharing the client have accounts here) |
| `--consultant-number` | int, required | DATEV consultant number (Beraternummer) of the client the account is in |
| `--client-number` | int, required | DATEV client number (Mandantennummer) of the client the account is in |
| `--coworker-id` | long | ID of the customer the debtor account is for; empty once the customer was deleted (the number stays taken) |
| `--customer-id` | int, required | ID of the customer, kept when the customer is deleted |
| `--account-number` | int, required | The DATEV debtor (personal) account number, one digit longer than the client's G/L accounts (10000-69999 for 4 digits) |
| `--assigned` | bool | Chosen by an admin (an account the tax advisor already had), not the next free number |
| `--sent-on` | DateTime | When an export or transfer first used the number, in UTC; after that it never changes |

#### DatevDebtor update options

| Option | Type | Description |
| --- | --- | --- |
| `--business-id` | long | ID of the location that owns the DATEV client (its customers and those of the locations sharing the client have accounts here) |
| `--consultant-number` | int | DATEV consultant number (Beraternummer) of the client the account is in |
| `--client-number` | int | DATEV client number (Mandantennummer) of the client the account is in |
| `--coworker-id` | long | ID of the customer the debtor account is for; empty once the customer was deleted (the number stays taken) |
| `--customer-id` | int | ID of the customer, kept when the customer is deleted |
| `--account-number` | int | The DATEV debtor (personal) account number, one digit longer than the client's G/L accounts (10000-69999 for 4 digits) |
| `--assigned` | bool | Chosen by an admin (an account the tax advisor already had), not the next free number |
| `--sent-on` | DateTime | When an export or transfer first used the number, in UTC; after that it never changes |

#### DatevDebtor PII fields

In non-interactive mode, these fields are tokenized in output. You can pass those tokens back into create/update options and the CLI resolves them before sending API requests.

| Option | Category | Token example |
| --- | --- | --- |
| `--coworker-full-name` | `NAME` | `«PII:NAME:a3f2b1c9»` |

Example:

`nexudus datevdebtors update <id> --coworker-full-name "«PII:NAME:a3f2b1c9»" --agent`

<!-- END:GENERATED entity=DatevDebtors -->
