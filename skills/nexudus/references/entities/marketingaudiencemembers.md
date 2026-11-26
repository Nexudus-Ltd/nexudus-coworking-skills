# MarketingAudienceMembers

<!-- BEGIN:GENERATED entity=MarketingAudienceMembers -->

A person's stay in a marketing audience: the customer (Customers population) or newsletter subscriber (Subscribers population), when they were first found in the audience and when they stopped matching. Baseline rows started no workflow. Nexudus keeps these rows up to date as audiences are re-evaluated.

MarketingAudienceMembers support Search, Get (no Create or Delete via API).

| Command | Description |
| --- | --- |
| `nexudus marketingaudiencemembers list --agent` | List all marketingaudiencemembers |
| `nexudus marketingaudiencemembers list --id <id> --agent` | Filter by single ID |
| `nexudus marketingaudiencemembers list --id <id1> --id <id2> --agent` | Filter by multiple IDs |
| `nexudus marketingaudiencemembers list --unique-id <guid> --agent` | Filter by UniqueId (GUID) |
| `nexudus marketingaudiencemembers list --business-id <value> --business-name <value> --agent` | Filter marketingaudiencemembers by properties |
| `nexudus marketingaudiencemembers list --page-number 2 --page-size 10 --agent` | Paginated list |
| `nexudus marketingaudiencemembers list --order-by <property> --dir 0 --agent` | Sort results (0=asc, 1=desc) |
| `nexudus marketingaudiencemembers get <id> --agent` | Get single marketingaudiencemember |

#### MarketingAudienceMember list filter options

| Option | Type | Description |
| --- | --- | --- |
| `--business-id` | long | ID of the location that owns the audience. |
| `--business-name` | string | Display value for Business.Name. |
| `--marketing-audience-id` | long | ID of the audience. |
| `--marketing-audience-name` | string | Display value for MarketingAudience.Name. |
| `--coworker-id` | long | ID of the customer (Customers population). |
| `--coworker-full-name` | string | Display value for Coworker.FullName. |
| `--coworker-email` | string | Display value for Coworker.Email. |
| `--news-letter-subscriber-id` | long | ID of the newsletter subscriber (Subscribers population). |
| `--news-letter-subscriber-name` | string | Display value for NewsLetterSubscriber.Name. |
| `--news-letter-subscriber-email` | string | Display value for NewsLetterSubscriber.Email. |
| `--entered-on` | DateTime | UTC date and time the person was first found in the audience. |
| `--from-entered-on` | range | |
| `--to-entered-on` | range | |
| `--left-on` | DateTime | UTC date and time the person stopped matching; empty while they are in the audience. |
| `--from-left-on` | range | |
| `--to-left-on` | range | |
| `--baseline` | bool | True when the row started no workflow: people already in the audience when tracking started, and people coming back while the trigger doesn't allow re-entry. |
| `--from-created-on` | range | |
| `--to-created-on` | range | |
| `--from-updated-on` | range | |
| `--to-updated-on` | range | |

#### MarketingAudienceMember sorting

| Option | Description |
| --- | --- |
| `--order-by <property>` | Property name to sort by |
| `--dir <0\|1>` | Sort direction: 0 = ascending, 1 = descending |

Default sort: `EnteredOn` descending. If no `--order-by` is specified, the API returns results ordered by `EnteredOn` (descending).

#### MarketingAudienceMember PII fields

In non-interactive mode, these fields are tokenized in output. You can pass those tokens back into create/update options and the CLI resolves them before sending API requests.

| Option | Category | Token example |
| --- | --- | --- |
| `--coworker-full-name` | `NAME` | `«PII:NAME:a3f2b1c9»` |
| `--coworker-email` | `EMAIL` | `«PII:EMAIL:a3f2b1c9»` |
| `--news-letter-subscriber-email` | `EMAIL` | `«PII:EMAIL:a3f2b1c9»` |

Example:


<!-- END:GENERATED entity=MarketingAudienceMembers -->
