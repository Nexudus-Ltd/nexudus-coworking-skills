# MarketingTouches

<!-- BEGIN:GENERATED entity=MarketingTouches -->

A MarketingTouch is one marketing contact made by a Nexudus marketing tool (a checkout reminder email, an on-site offer, a membership offer, a campaign email) or one holdout: a person picked at random and deliberately not contacted, so the Revenue impact page can compare the two groups. Outcome fields (ConvertedOn, Revenue, Mrr) are filled for both groups by an hourly job. Touches are read-only records.

MarketingTouches support Search, Get, Update (no Create or Delete via API).

| Command | Description |
| --- | --- |
| `nexudus marketingtouches list --agent` | List all marketingtouches |
| `nexudus marketingtouches list --id <id> --agent` | Filter by single ID |
| `nexudus marketingtouches list --id <id1> --id <id2> --agent` | Filter by multiple IDs |
| `nexudus marketingtouches list --unique-id <guid> --agent` | Filter by UniqueId (GUID) |
| `nexudus marketingtouches list --business-id <value> --business-name <value> --agent` | Filter marketingtouches by properties |
| `nexudus marketingtouches list --page-number 2 --page-size 10 --agent` | Paginated list |
| `nexudus marketingtouches list --order-by <property> --dir 0 --agent` | Sort results (0=asc, 1=desc) |
| `nexudus marketingtouches get <id> --agent` | Get single marketingtouch |
| `nexudus marketingtouches update <id> --name "New Name" --agent` | Update marketingtouch |

#### MarketingTouch list filter options

| Option | Type | Description |
| --- | --- | --- |
| `--business-id` | long | ID of the location the message or offer was for. |
| `--business-name` | string | Display value for Business.Name. |
| `--tool` | enum | Marketing tool that made the contact, such as AbandonedCheckout, CheckoutOffer, MembershipOffer or Campaign. |
| `--experiment-group` | enum | Treatment means the person was contacted or shown the offer. Holdout means they were picked at random for the comparison group and deliberately not contacted, so extra revenue can be measured. |
| `--channel` | enum | Email, Sms, WhatsApp or OnSite (an offer shown on the Members Portal). |
| `--source-key` | string | Empty for the automatic tools; campaign:{id}, promo:{id} or workflow:{id} for contacts made by a campaign, promotion or workflow. |
| `--holdout-percent` | int | Share of people held back for comparison when this contact was assigned, 0-20. |
| `--from-holdout-percent` | range | |
| `--to-holdout-percent` | range | |
| `--unit-key` | string | What was randomised: a person (cw: or em:), a checkout (cs:) or a browser (vi:). |
| `--coworker-id` | long | ID of the customer contacted or held back. Empty for guests and anonymous visitors. |
| `--coworker-full-name` | string | Display value for Coworker.FullName. |
| `--coworker-email` | string | Display value for Coworker.Email. |
| `--email` | string | Email address contacted (or that would have been), lower-cased. |
| `--checkout-session-id` | long | ID of the checkout the contact was about, for recovery messages and checkout offers. |
| `--checkout-session-summary` | string | Display value for CheckoutSession.Summary. |
| `--proposed-action-id` | long | ID of the AI Inbox action that sends this message, when the tool goes through review. |
| `--step` | int | Step of a multi-step sequence, 1 for the first message. 0 for a manual send. |
| `--from-step` | range | |
| `--to-step` | range | |
| `--variant` | string | Offer or campaign variant shown, or manual for a send started by the team. |
| `--exclude-from-stats` | bool | True for manual and test sends, which are left out of the extra-revenue figures. |
| `--incentive-discount-code-id` | long | ID of the personal single-use discount code given with this contact, if any. |
| `--incentive-discount-code-code` | string | Display value for IncentiveDiscountCode.Code. |
| `--incentive-code` | string | Text of the discount code given with this contact, kept when the code itself is deleted so the discount cost can still be measured. |
| `--eligible-on` | DateTime | UTC time the person became eligible. The conversion window starts here for both groups. |
| `--from-eligible-on` | range | |
| `--to-eligible-on` | range | |
| `--sent-on` | DateTime | UTC time the message was sent. Always empty for holdouts. |
| `--from-sent-on` | range | |
| `--to-sent-on` | range | |
| `--shown-on` | DateTime | UTC time an on-site offer was first shown. |
| `--from-shown-on` | range | |
| `--to-shown-on` | range | |
| `--clicked-on` | DateTime | UTC time of the first click on a link in the message. |
| `--from-clicked-on` | range | |
| `--to-clicked-on` | range | |
| `--accepted-on` | DateTime | UTC time an on-site offer was added to the basket. |
| `--from-accepted-on` | range | |
| `--to-accepted-on` | range | |
| `--accepted-record-unique-id` | string | UniqueId of the booking, product or ticket an accepted offer added. Its invoice line carries the same id. |
| `--accepted-value` | decimal | Pre-tax value of what an accepted offer added. |
| `--from-accepted-value` | range | |
| `--to-accepted-value` | range | |
| `--provider-message-id` | string | Message id from the sending provider, such as a Twilio SID. |
| `--delivery-status` | enum | Delivery state reported by the provider for sent messages. |
| `--conversion-window-ends-on` | DateTime | UTC end of the window in which a purchase counts as a conversion. |
| `--from-conversion-window-ends-on` | range | |
| `--to-conversion-window-ends-on` | range | |
| `--revenue-horizon-ends-on` | DateTime | UTC end of the period whose revenue is counted for this contact. |
| `--from-revenue-horizon-ends-on` | range | |
| `--to-revenue-horizon-ends-on` | range | |
| `--converted-on` | DateTime | UTC time of the first qualifying purchase in the window. Filled for both groups. |
| `--from-converted-on` | range | |
| `--to-converted-on` | range | |
| `--conversion-invoice-id` | long | ID of the first qualifying invoice. |
| `--conversion-invoice-invoice-number` | string | Display value for ConversionInvoice.InvoiceNumber. |
| `--conversion-contract-id` | long | ID of the plan contract that counted as the conversion, for membership offers. |
| `--revenue` | decimal | Pre-tax revenue after discounts and refunds of the qualifying purchases, in CurrencyCode. |
| `--from-revenue` | range | |
| `--to-revenue` | range | |
| `--mrr` | decimal | Monthly recurring revenue added by a plan the contact led to. |
| `--from-mrr` | range | |
| `--to-mrr` | range | |
| `--discount-cost` | decimal | Discount given through the incentive code. Shown beside revenue, never subtracted again (revenue is already after discounts). |
| `--from-discount-cost` | range | |
| `--to-discount-cost` | range | |
| `--channel-cost` | decimal | Estimated cost of sending, such as SMS charges. |
| `--from-channel-cost` | range | |
| `--to-channel-cost` | range | |
| `--currency-code` | string | Three-letter currency code of the money fields. |
| `--outcome-computed-on` | DateTime | UTC time the outcome fields were last computed. |
| `--from-outcome-computed-on` | range | |
| `--to-outcome-computed-on` | range | |
| `--outcome-final` | bool | True once the revenue period has ended and the outcome no longer changes. |
| `--from-created-on` | range | |
| `--to-created-on` | range | |
| `--from-updated-on` | range | |
| `--to-updated-on` | range | |

#### MarketingTouch sorting

| Option | Description |
| --- | --- |
| `--order-by <property>` | Property name to sort by |
| `--dir <0\|1>` | Sort direction: 0 = ascending, 1 = descending |

Default sort: `EligibleOn` descending. If no `--order-by` is specified, the API returns results ordered by `EligibleOn` (descending).

#### MarketingTouch update options

| Option | Type | Description |
| --- | --- | --- |

#### MarketingTouch PII fields

In non-interactive mode, these fields are tokenized in output. You can pass those tokens back into create/update options and the CLI resolves them before sending API requests.

| Option | Category | Token example |
| --- | --- | --- |
| `--coworker-full-name` | `NAME` | `«PII:NAME:a3f2b1c9»` |
| `--coworker-email` | `EMAIL` | `«PII:EMAIL:a3f2b1c9»` |
| `--email` | `EMAIL` | `«PII:EMAIL:a3f2b1c9»` |

Example:

`nexudus marketingtouches update <id> --coworker-full-name "«PII:NAME:a3f2b1c9»" --agent`

<!-- END:GENERATED entity=MarketingTouches -->
