# DatevAccounts

<!-- BEGIN:GENERATED entity=DatevAccounts -->

The tax advisor's DATEV chart of accounts as Nexudus last read it (Datenservice Export Rechnungswesen): account numbers, names and tax functions, including the debtor accounts and their names.

DatevAccounts support Search, Get, Create, Update (no Delete via API).

| Command | Description |
| --- | --- |
| `nexudus datevaccounts list --agent` | List all datevaccounts |
| `nexudus datevaccounts list --id <id> --agent` | Filter by single ID |
| `nexudus datevaccounts list --id <id1> --id <id2> --agent` | Filter by multiple IDs |
| `nexudus datevaccounts list --unique-id <guid> --agent` | Filter by UniqueId (GUID) |
| `nexudus datevaccounts list --business-id <value> --consultant-number <value> --agent` | Filter datevaccounts by properties |
| `nexudus datevaccounts list --page-number 2 --page-size 10 --agent` | Paginated list |
| `nexudus datevaccounts list --order-by <property> --dir 0 --agent` | Sort results (0=asc, 1=desc) |
| `nexudus datevaccounts get <id> --agent` | Get single datevaccount |
| `nexudus datevaccounts create --business-id <value> --consultant-number <value> --client-number <value> --account-number <value> --agent` | Create datevaccount |
| `nexudus datevaccounts update <id> --name "New Name" --agent` | Update datevaccount |

#### DatevAccount list filter options

| Option | Type | Description |
| --- | --- | --- |
| `--business-id` | long | ID of the location that owns the DATEV client the account belongs to |
| `--consultant-number` | int | DATEV consultant number (Beraternummer) of the client |
| `--from-consultant-number` | range | |
| `--to-consultant-number` | range | |
| `--client-number` | int | DATEV client number (Mandantennummer) of the client |
| `--from-client-number` | range | |
| `--to-client-number` | range | |
| `--fiscal-year-start` | DateTime | First day of the DATEV fiscal year the chart of accounts was read from |
| `--from-fiscal-year-start` | range | |
| `--to-fiscal-year-start` | range | |
| `--account-number` | int | The account number as the client writes it (G/L accounts with the client's account length, debtor and creditor accounts with one digit more) |
| `--from-account-number` | range | |
| `--to-account-number` | range | |
| `--is-personal` | bool | A debtor or creditor (personal) account rather than a general ledger account |
| `--caption` | string | The account's name in DATEV (for a debtor, the customer's name as the tax advisor keeps it) |
| `--main-function` | int | DATEV main function type: 0 none, 1 automatic input tax, 2 automatic VAT, 3 general, 4 collective, 6/7 collective automatic, 8 deactivated |
| `--from-main-function` | range | |
| `--to-main-function` | range | |
| `--main-function-number` | int | DATEV main function number (10 for cash and bank accounts) |
| `--from-main-function-number` | range | |
| `--to-main-function-number` | range | |
| `--function-extension` | int | DATEV function extension: for automatic accounts the rate they book (1 normal, 2 reduced, or the rate times ten, such as 190) |
| `--from-function-extension` | range | |
| `--to-function-extension` | range | |
| `--additional-function` | string | Which tax the account allows: sales_tax_permissible, no_sales_tax_permissible, only_input_tax, only_VAT_permissible |
| `--from-created-on` | range | |
| `--to-created-on` | range | |
| `--from-updated-on` | range | |
| `--to-updated-on` | range | |

#### DatevAccount sorting

| Option | Description |
| --- | --- |
| `--order-by <property>` | Property name to sort by |
| `--dir <0\|1>` | Sort direction: 0 = ascending, 1 = descending |

Default sort: `AccountNumber` ascending. If no `--order-by` is specified, the API returns results ordered by `AccountNumber` (ascending).

#### DatevAccount create options

| Option | Type | Description |
| --- | --- | --- |
| `--business-id` | long, required | ID of the location that owns the DATEV client the account belongs to |
| `--consultant-number` | int, required | DATEV consultant number (Beraternummer) of the client |
| `--client-number` | int, required | DATEV client number (Mandantennummer) of the client |
| `--fiscal-year-start` | DateTime | First day of the DATEV fiscal year the chart of accounts was read from |
| `--account-number` | int, required | The account number as the client writes it (G/L accounts with the client's account length, debtor and creditor accounts with one digit more) |
| `--is-personal` | bool | A debtor or creditor (personal) account rather than a general ledger account |
| `--caption` | string | The account's name in DATEV (for a debtor, the customer's name as the tax advisor keeps it) |
| `--main-function` | int | DATEV main function type: 0 none, 1 automatic input tax, 2 automatic VAT, 3 general, 4 collective, 6/7 collective automatic, 8 deactivated |
| `--main-function-number` | int | DATEV main function number (10 for cash and bank accounts) |
| `--function-extension` | int | DATEV function extension: for automatic accounts the rate they book (1 normal, 2 reduced, or the rate times ten, such as 190) |
| `--additional-function` | string | Which tax the account allows: sales_tax_permissible, no_sales_tax_permissible, only_input_tax, only_VAT_permissible |

#### DatevAccount update options

| Option | Type | Description |
| --- | --- | --- |
| `--business-id` | long | ID of the location that owns the DATEV client the account belongs to |
| `--consultant-number` | int | DATEV consultant number (Beraternummer) of the client |
| `--client-number` | int | DATEV client number (Mandantennummer) of the client |
| `--fiscal-year-start` | DateTime | First day of the DATEV fiscal year the chart of accounts was read from |
| `--account-number` | int | The account number as the client writes it (G/L accounts with the client's account length, debtor and creditor accounts with one digit more) |
| `--is-personal` | bool | A debtor or creditor (personal) account rather than a general ledger account |
| `--caption` | string | The account's name in DATEV (for a debtor, the customer's name as the tax advisor keeps it) |
| `--main-function` | int | DATEV main function type: 0 none, 1 automatic input tax, 2 automatic VAT, 3 general, 4 collective, 6/7 collective automatic, 8 deactivated |
| `--main-function-number` | int | DATEV main function number (10 for cash and bank accounts) |
| `--function-extension` | int | DATEV function extension: for automatic accounts the rate they book (1 normal, 2 reduced, or the rate times ten, such as 190) |
| `--additional-function` | string | Which tax the account allows: sales_tax_permissible, no_sales_tax_permissible, only_input_tax, only_VAT_permissible |

<!-- END:GENERATED entity=DatevAccounts -->
