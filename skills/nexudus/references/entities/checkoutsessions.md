# CheckoutSessions

<!-- BEGIN:GENERATED entity=CheckoutSessions -->

A CheckoutSession is one checkout started on the Members Portal: what was in the basket (Summary, Value), who it was (Coworker or Email), where they came from (Utm fields, Referrer) and how it ended (Status). Sessions are written by the portal and the checkout code, never created by hand; only Notes can be changed. Use it to answer questions about abandoned checkouts, checkout conversion and recovered sales.

CheckoutSessions support Search, Get, Update, Delete (no Create via API).

| Command | Description |
| --- | --- |
| `nexudus checkoutsessions list --agent` | List all checkoutsessions |
| `nexudus checkoutsessions list --id <id> --agent` | Filter by single ID |
| `nexudus checkoutsessions list --id <id1> --id <id2> --agent` | Filter by multiple IDs |
| `nexudus checkoutsessions list --unique-id <guid> --agent` | Filter by UniqueId (GUID) |
| `nexudus checkoutsessions list --business-id <value> --business-name <value> --agent` | Filter checkoutsessions by properties |
| `nexudus checkoutsessions list --page-number 2 --page-size 10 --agent` | Paginated list |
| `nexudus checkoutsessions list --order-by <property> --dir 0 --agent` | Sort results (0=asc, 1=desc) |
| `nexudus checkoutsessions get <id> --agent` | Get single checkoutsession |
| `nexudus checkoutsessions update <id> --name "New Name" --agent` | Update checkoutsession |
| `nexudus checkoutsessions delete <id> --yes --agent` | Delete checkoutsession (no prompt) |

#### CheckoutSession list filter options

| Option | Type | Description |
| --- | --- | --- |
| `--business-id` | long | ID of the location the checkout was for. |
| `--business-name` | string | Display value for Business.Name. |
| `--kind` | enum | What was being bought: Basket (the cart), Booking, Product, Event tickets, Course or PlanSignup (a plan sign-up). |
| `--status` | enum | Open while the customer is checking out; Abandoned after the location's idle time with no payment; Completed once paid; Recovered when it was paid after a recovery message or the welcome-back bar; Expired when the items are in the past or it is older than 14 days. |
| `--coworker-id` | long | ID of the customer who was checking out: the signed-in customer, the account created by a plan sign-up, or the customer created when a guest paid. Empty for guests who have not paid. |
| `--coworker-full-name` | string | Display value for Coworker.FullName. |
| `--coworker-email` | string | Display value for Coworker.Email. |
| `--email` | string | Email address given during checkout, lower-cased. Empty until the visitor is known. |
| `--full-name` | string | Name given during checkout. |
| `--phone` | string | Phone number given during checkout, when asked for. |
| `--summary` | string | What was in the basket in words, built by the server, for example Meeting Room 2, Thu 14 Nov 10:00-12:00 + 1 more. |
| `--value` | decimal | Total the portal showed for the basket, in CurrencyCode. Informative only: revenue comes from the paid invoice. |
| `--from-value` | range | |
| `--to-value` | range | |
| `--currency-code` | string | Three-letter currency code of Value. |
| `--last-item-starts-on` | DateTime | UTC start of the latest booking or event in the basket. The checkout expires once this is in the past. |
| `--from-last-item-starts-on` | range | |
| `--to-last-item-starts-on` | range | |
| `--last-activity-on` | DateTime | UTC time the portal last updated the checkout. |
| `--from-last-activity-on` | range | |
| `--to-last-activity-on` | range | |
| `--identified-on` | DateTime | UTC time the visitor's email or customer record was first known. |
| `--from-identified-on` | range | |
| `--to-identified-on` | range | |
| `--abandoned-on` | DateTime | UTC time the checkout was first marked Abandoned. Kept when the customer comes back. |
| `--from-abandoned-on` | range | |
| `--to-abandoned-on` | range | |
| `--completed-on` | DateTime | UTC time the checkout was paid (the invoice's paid date when known). |
| `--from-completed-on` | range | |
| `--to-completed-on` | range | |
| `--expired-on` | DateTime | UTC time the checkout was marked Expired. |
| `--from-expired-on` | range | |
| `--to-expired-on` | range | |
| `--completion-source` | enum | How completion was detected: Payment (the invoice was paid), CompletePage (the portal's confirmation page), Fallback (a matching paid invoice found later). |
| `--coworker-invoice-id` | long | ID of the invoice this checkout produced. Empty until the customer pays or confirms. |
| `--coworker-invoice-invoice-number` | string | Display value for CoworkerInvoice.InvoiceNumber. |
| `--marketing-consent` | enum | What the visitor saw or chose about reminder emails: Notice (told they may get a reminder and can opt out), OptedIn (ticked a box), OptedOut, or Unknown. |
| `--sms-consent` | bool | True when the visitor ticked the box to get text messages about this checkout. |
| `--language-code` | string | Language the portal was shown in, such as en or es. |
| `--last-contacted-on` | DateTime | UTC time the last reminder about this checkout was sent. |
| `--from-last-contacted-on` | range | |
| `--to-last-contacted-on` | range | |
| `--contact-count` | int | How many reminders were sent about this checkout. |
| `--from-contact-count` | range | |
| `--to-contact-count` | range | |
| `--utm-source` | string | utm_source of the visit that led to this checkout (last campaign touch). |
| `--utm-medium` | string | utm_medium of the visit that led to this checkout. |
| `--utm-campaign` | string | utm_campaign of the visit that led to this checkout. |
| `--utm-term` | string | utm_term of the visit that led to this checkout. |
| `--utm-content` | string | utm_content of the visit that led to this checkout. |
| `--gclid` | string | gclid of the visit, when it came from a Google Ads click. |
| `--fbclid` | string | fbclid of the visit, when it came from a Meta ad or post. |
| `--referrer` | string | Site the visitor came from (host and path, no query). |
| `--landing-path` | string | Portal path the visit started on. |
| `--marketing-touch-id` | long | ID of the marketing message or offer whose link brought the customer back to this checkout. |
| `--sales-channel` | enum | App the checkout came from, such as MembersPortal or Passport. |
| `--notes` | string | Free-text notes from the team about this checkout, up to 1000 characters. The only field that can be changed. |
| `--from-created-on` | range | |
| `--to-created-on` | range | |
| `--from-updated-on` | range | |
| `--to-updated-on` | range | |

#### CheckoutSession sorting

| Option | Description |
| --- | --- |
| `--order-by <property>` | Property name to sort by |
| `--dir <0\|1>` | Sort direction: 0 = ascending, 1 = descending |

Default sort: `CreatedOn` descending. If no `--order-by` is specified, the API returns results ordered by `CreatedOn` (descending).

#### CheckoutSession update options

| Option | Type | Description |
| --- | --- | --- |
| `--notes` | string | Free-text notes from the team about this checkout, up to 1000 characters. The only field that can be changed. |

#### CheckoutSession PII fields

In non-interactive mode, these fields are tokenized in output. You can pass those tokens back into create/update options and the CLI resolves them before sending API requests.

| Option | Category | Token example |
| --- | --- | --- |
| `--coworker-full-name` | `NAME` | `«PII:NAME:a3f2b1c9»` |
| `--coworker-email` | `EMAIL` | `«PII:EMAIL:a3f2b1c9»` |
| `--email` | `EMAIL` | `«PII:EMAIL:a3f2b1c9»` |
| `--full-name` | `NAME` | `«PII:NAME:a3f2b1c9»` |
| `--phone` | `PHONE` | `«PII:PHONE:a3f2b1c9»` |
| `--notes` | `BIO` | `«PII:BIO:a3f2b1c9»` |

Example:

`nexudus checkoutsessions update <id> --coworker-full-name "«PII:NAME:a3f2b1c9»" --agent`

<!-- END:GENERATED entity=CheckoutSessions -->
