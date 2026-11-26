# AttentionItems

<!-- BEGIN:GENERATED entity=AttentionItems -->

An AttentionItem is one thing about a location that needs an operator: something broken that costs money or service (a contract that stopped invoicing, payments that stopped collecting, an integration that keeps failing), a housekeeping gap (products without a tax rate) or an old leftover to clean up. Items are grouped by CheckKey, and the record they are about is EntityName plus EntityId. Items are found by an hourly evaluation or raised by services, never created by hand, and cannot be edited or deleted here. Hide or bring one back with the ATTENTION_SNOOZE, ATTENTION_DISMISS, ATTENTION_REOPEN and ATTENTION_ASSIGN commands, and fix the underlying record with its own tools; the item then resolves by itself. Prefer attention_summary for an overview of what needs attention at a location.

AttentionItems support Search, Get, Update (no Create or Delete via API).

| Command | Description |
| --- | --- |
| `nexudus attentionitems list --agent` | List all attentionitems |
| `nexudus attentionitems list --id <id> --agent` | Filter by single ID |
| `nexudus attentionitems list --id <id1> --id <id2> --agent` | Filter by multiple IDs |
| `nexudus attentionitems list --unique-id <guid> --agent` | Filter by UniqueId (GUID) |
| `nexudus attentionitems list --business-id <value> --business-name <value> --agent` | Filter attentionitems by properties |
| `nexudus attentionitems list --page-number 2 --page-size 10 --agent` | Paginated list |
| `nexudus attentionitems list --order-by <property> --dir 0 --agent` | Sort results (0=asc, 1=desc) |
| `nexudus attentionitems get <id> --agent` | Get single attentionitem |
| `nexudus attentionitems update <id> --name "New Name" --agent` | Update attentionitem |

#### AttentionItem list filter options

| Option | Type | Description |
| --- | --- | --- |
| `--business-id` | long | ID of the location the item is about. |
| `--business-name` | string | Display value for Business.Name. |
| `--check-key` | string | Stable key of the check that found the item, such as contract.not_invoicing, invoice.accounting_sync_failing, integration.errors, email.inbox_failing or billing.missing_tax_rate. Items are shown grouped by this key. |
| `--kind` | enum | How the item is treated: Broken means money or service has stopped and it interrupts (Home card, email, toast); Housekeeping is a setup gap batched into the weekly digest; Backlog is an old leftover shown once as a cleanup group and never interrupts. |
| `--severity` | enum | Critical (money or service stopped), Warning or Info. Drives the order on the Home card and the attention page. |
| `--entity-name` | string | Type of the record the item is about, such as CoworkerContract, CoworkerInvoice, Product or EmailAccount. Empty for location-level items, such as an integration that keeps failing. |
| `--entity-id` | int | ID of the record named by EntityName. Empty for location-level items. |
| `--from-entity-id` | range | |
| `--to-entity-id` | range | |
| `--dedup-key` | string | Identity of the item within its location: {CheckKey}:{EntityName}:{EntityId} for one record, or {CheckKey}:{group} for a group of errors from one source. Unique per location; the evaluation updates the existing item instead of adding a second one. |
| `--params-json` | string | Read-only JSON with the facts the item is rendered from: record name, amount, currency, error text, dates. It holds no sentences; the admin and the emails write those from CheckKey. Error text is HTML-encoded on output. |
| `--amount` | decimal | Money at risk in the location's currency when the check knows it, such as the contract price that is not being invoiced. Empty otherwise. |
| `--from-amount` | range | |
| `--to-amount` | range | |
| `--fingerprint` | string | Hash of the facts that matter to the check, such as the renewal date or the normalised error text. A dismissed item opens again when its fingerprint changes. |
| `--source` | enum | Evaluated items are found by the hourly evaluation and resolve when a pass no longer finds them. Event items are raised by a service as something happens (a webhook switched off, a sync error) and resolved by that service. |
| `--state` | enum | Open needs looking at. Snoozed is hidden until SnoozedUntil. Dismissed is hidden until its facts change (Fingerprint). Resolved means the problem went away. Change it with the ATTENTION_SNOOZE, ATTENTION_DISMISS and ATTENTION_REOPEN commands, never by writing this field. |
| `--snoozed-until` | DateTime | UTC time a Snoozed item opens again. |
| `--from-snoozed-until` | range | |
| `--to-snoozed-until` | range | |
| `--dismiss-reason` | string | Why the item was dismissed, as given by the operator. Shown on the Hidden tab. |
| `--state-changed-by-id` | long | ID of the user who last snoozed, dismissed or reopened the item. Empty when only the system has changed it. |
| `--state-changed-by-full-name` | string | Display value for StateChangedBy.FullName. |
| `--state-changed-on` | DateTime | UTC time State last changed, by a user or by the system. |
| `--from-state-changed-on` | range | |
| `--to-state-changed-on` | range | |
| `--assigned-to-id` | long | ID of the user the item was sent to with ATTENTION_ASSIGN. It then shows on that user's Home only. Empty means everyone at the location who may see the check. |
| `--assigned-to-full-name` | string | Display value for AssignedTo.FullName. |
| `--first-seen-on` | DateTime | UTC time the problem was first found. This is when the problem appeared, not when the record was last updated; "new since you last looked" compares against it. |
| `--from-first-seen-on` | range | |
| `--to-first-seen-on` | range | |
| `--last-seen-on` | DateTime | UTC time the problem was last found by the evaluation or last raised by a service. |
| `--from-last-seen-on` | range | |
| `--to-last-seen-on` | range | |
| `--resolved-on` | DateTime | UTC time the problem went away. Resolved items are kept for 90 days, then purged. |
| `--from-resolved-on` | range | |
| `--to-resolved-on` | range | |
| `--occurrences` | int | How many times a service raised the same item, for example how many sync errors from one integration. Repeats add to this count instead of adding items. |
| `--from-occurrences` | range | |
| `--to-occurrences` | range | |
| `--baseline` | bool | True for items created by a location's first evaluation of a check (when the account moves to Flow, or when a new check ships). Those carry history in quietly and never send a notification. |
| `--notified-on` | DateTime | UTC time the email, toast or push for this item went out. Empty for items that do not notify (Housekeeping, Backlog, Baseline) and for items not yet notified. |
| `--from-notified-on` | range | |
| `--to-notified-on` | range | |
| `--from-created-on` | range | |
| `--to-created-on` | range | |
| `--from-updated-on` | range | |
| `--to-updated-on` | range | |

#### AttentionItem sorting

| Option | Description |
| --- | --- |
| `--order-by <property>` | Property name to sort by |
| `--dir <0\|1>` | Sort direction: 0 = ascending, 1 = descending |

Default sort: `FirstSeenOn` descending. If no `--order-by` is specified, the API returns results ordered by `FirstSeenOn` (descending).

#### AttentionItem update options

| Option | Type | Description |
| --- | --- | --- |

#### AttentionItem PII fields

In non-interactive mode, these fields are tokenized in output. You can pass those tokens back into create/update options and the CLI resolves them before sending API requests.

| Option | Category | Token example |
| --- | --- | --- |
| `--state` | `ADDRESS` | `«PII:ADDRESS:a3f2b1c9»` |
| `--state-changed-by-full-name` | `NAME` | `«PII:NAME:a3f2b1c9»` |
| `--assigned-to-full-name` | `NAME` | `«PII:NAME:a3f2b1c9»` |

Example:

`nexudus attentionitems update <id> --state "«PII:ADDRESS:a3f2b1c9»" --agent`

<!-- END:GENERATED entity=AttentionItems -->
