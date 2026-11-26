# MarketingSuppressions

<!-- BEGIN:GENERATED entity=MarketingSuppressions -->

An email address or phone number that marketing must not contact on a channel (Email, Sms or WhatsApp), because the person unsubscribed, the address bounced or complained, an admin added it, or they replied STOP. Kept at the network's root location and stored only as a SHA-256 hash of the normalised address.

MarketingSuppressions support Search, Get, Update (no Create or Delete via API).

| Command | Description |
| --- | --- |
| `nexudus marketingsuppressions list --agent` | List all marketingsuppressions |
| `nexudus marketingsuppressions list --id <id> --agent` | Filter by single ID |
| `nexudus marketingsuppressions list --id <id1> --id <id2> --agent` | Filter by multiple IDs |
| `nexudus marketingsuppressions list --unique-id <guid> --agent` | Filter by UniqueId (GUID) |
| `nexudus marketingsuppressions list --business-id <value> --business-name <value> --agent` | Filter marketingsuppressions by properties |
| `nexudus marketingsuppressions list --page-number 2 --page-size 10 --agent` | Paginated list |
| `nexudus marketingsuppressions list --order-by <property> --dir 0 --agent` | Sort results (0=asc, 1=desc) |
| `nexudus marketingsuppressions get <id> --agent` | Get single marketingsuppression |
| `nexudus marketingsuppressions update <id> --name "New Name" --agent` | Update marketingsuppression |

#### MarketingSuppression list filter options

| Option | Type | Description |
| --- | --- | --- |
| `--business-id` | long | ID of the network's root location. |
| `--business-name` | string | Display value for Business.Name. |
| `--channel` | enum | Email for addresses, Sms or WhatsApp for phone numbers. |
| `--address-hash` | string | SHA-256 of the normalised email or phone. |
| `--reason` | enum | Unsubscribed, Bounced, Complained, Manual or SmsStop. The most recent reason wins. |
| `--notes` | string | Where the suppression came from, for example Unsubscribe link. |
| `--from-created-on` | range | |
| `--to-created-on` | range | |
| `--from-updated-on` | range | |
| `--to-updated-on` | range | |

#### MarketingSuppression sorting

| Option | Description |
| --- | --- |
| `--order-by <property>` | Property name to sort by |
| `--dir <0\|1>` | Sort direction: 0 = ascending, 1 = descending |

Default sort: `CreatedOn` descending. If no `--order-by` is specified, the API returns results ordered by `CreatedOn` (descending).

#### MarketingSuppression update options

| Option | Type | Description |
| --- | --- | --- |

#### MarketingSuppression PII fields

In non-interactive mode, these fields are tokenized in output. You can pass those tokens back into create/update options and the CLI resolves them before sending API requests.

| Option | Category | Token example |
| --- | --- | --- |
| `--notes` | `BIO` | `«PII:BIO:a3f2b1c9»` |

Example:

`nexudus marketingsuppressions update <id> --notes "«PII:BIO:a3f2b1c9»" --agent`

<!-- END:GENERATED entity=MarketingSuppressions -->
