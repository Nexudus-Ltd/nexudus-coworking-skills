# UserMessages

<!-- BEGIN:GENERATED entity=UserMessages -->

A UserMessage is a contact request: a message someone sent through the location's website or portal contact form (fromName = their email, header = their name, body = the message). Each is linked to a customer (coworkerId), whose inbox conversation lists it.

UserMessages support Search, Get (no Create or Delete via API).

| Command | Description |
| --- | --- |
| `nexudus usermessages list --agent` | List all usermessages |
| `nexudus usermessages list --id <id> --agent` | Filter by single ID |
| `nexudus usermessages list --id <id1> --id <id2> --agent` | Filter by multiple IDs |
| `nexudus usermessages list --unique-id <guid> --agent` | Filter by UniqueId (GUID) |
| `nexudus usermessages list --business-id <value> --from-name <value> --agent` | Filter usermessages by properties |
| `nexudus usermessages list --page-number 2 --page-size 10 --agent` | Paginated list |
| `nexudus usermessages list --order-by <property> --dir 0 --agent` | Sort results (0=asc, 1=desc) |
| `nexudus usermessages get <id> --agent` | Get single usermessage |

#### UserMessage list filter options

| Option | Type | Description |
| --- | --- | --- |
| `--business-id` | long | ID of the business linked to this record |
| `--from-name` | string | Email address the sender gave (read-only) |
| `--from-user-id` | long | ID of the from user linked to this record |
| `--coworker-id` | long | System-managed ID of the customer this contact request is from: the customer with the sender's email in the location's network, or the inactive customer created for the sender when the request arrived. Null only for old requests nobody was matched to. |
| `--coworker-full-name` | string | Display value for Coworker.FullName. |
| `--header` | string | The name the sender gave on the contact form |
| `--body` | string | The message the sender wrote |
| `--is-read` | bool | Whether someone on the team has read or dealt with the request |
| `--from-created-on` | range | |
| `--to-created-on` | range | |
| `--from-updated-on` | range | |
| `--to-updated-on` | range | |

#### UserMessage sorting

| Option | Description |
| --- | --- |
| `--order-by <property>` | Property name to sort by |
| `--dir <0\|1>` | Sort direction: 0 = ascending, 1 = descending |

Default sort: `Id` ascending. If no `--order-by` is specified, the API returns results ordered by `Id` (ascending).

#### UserMessage PII fields

In non-interactive mode, these fields are tokenized in output. You can pass those tokens back into create/update options and the CLI resolves them before sending API requests.

| Option | Category | Token example |
| --- | --- | --- |
| `--coworker-full-name` | `NAME` | `«PII:NAME:a3f2b1c9»` |

Example:


**List properties (only returned by `get`, not by `list`):** `ToUsers`, `AddedToUsers`, `RemovedToUsers`

<!-- END:GENERATED entity=UserMessages -->
