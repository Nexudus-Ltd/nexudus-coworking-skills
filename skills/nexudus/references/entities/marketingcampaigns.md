# MarketingCampaigns

<!-- BEGIN:GENERATED entity=MarketingCampaigns -->

A MarketingCampaign sends a discount offer to a MarketingAudience: by email (a newsletter, sent only to subscribers) and/or as a banner on the Members Portal, from StartsOn to EndsOn. Up to three variants (marketing_campaign_variant) split the people outside the comparison group and each gives its own single-use codes based on a template discount code, so the Revenue impact page compares the variants on revenue per person after discounts. Draft only: create and edit drafts and their variants; a person starts a campaign from the Marketing > Campaigns page after checking it (Status is read-only, and starting needs two-factor authentication).

MarketingCampaigns support Search, Get, Create, Update, Delete.

| Command | Description |
| --- | --- |
| `nexudus marketingcampaigns list --agent` | List all marketingcampaigns |
| `nexudus marketingcampaigns list --id <id> --agent` | Filter by single ID |
| `nexudus marketingcampaigns list --id <id1> --id <id2> --agent` | Filter by multiple IDs |
| `nexudus marketingcampaigns list --unique-id <guid> --agent` | Filter by UniqueId (GUID) |
| `nexudus marketingcampaigns list --business-id <value> --business-name <value> --agent` | Filter marketingcampaigns by properties |
| `nexudus marketingcampaigns list --page-number 2 --page-size 10 --agent` | Paginated list |
| `nexudus marketingcampaigns list --order-by <property> --dir 0 --agent` | Sort results (0=asc, 1=desc) |
| `nexudus marketingcampaigns get <id> --agent` | Get single marketingcampaign |
| `nexudus marketingcampaigns create --business-id <value> --name <value> --marketing-audience-id <value> --starts-on <value> --ends-on <value> --holdout-percent <value> --goal <value> --conversion-days <value> --agent` | Create marketingcampaign |
| `nexudus marketingcampaigns update <id> --name "New Name" --agent` | Update marketingcampaign |
| `nexudus marketingcampaigns delete <id> --yes --agent` | Delete marketingcampaign (no prompt) |

#### MarketingCampaign list filter options

| Option | Type | Description |
| --- | --- | --- |
| `--business-id` | long | ID of the location that runs the campaign. Its newsletter allowance, quiet hours and Members Portal are used. |
| `--business-name` | string | Display value for Business.Name. |
| `--name` | string | Name of the campaign, shown to the team only, for example 'Autumn meeting rooms'. Required, up to 255 characters. |
| `--status` | enum | Draft, Scheduled (starts at StartsOn), Running, Ended or Cancelled. Read-only: only a person can start a campaign, from Marketing > Campaigns in the admin, after checking the numbers. |
| `--marketing-audience-id` | long | ID of the MarketingAudience the campaign goes to. Required. The people in it are taken when the campaign starts. |
| `--marketing-audience-name` | string | Display value for MarketingAudience.Name. |
| `--starts-on` | DateTime | UTC date and time the campaign starts (emails go out within 15 minutes). Must be outside the location's quiet hours. |
| `--from-starts-on` | range | |
| `--to-starts-on` | range | |
| `--ends-on` | DateTime | UTC date and time the campaign ends; the codes stop working then. At most 90 days after StartsOn. |
| `--from-ends-on` | range | |
| `--to-ends-on` | range | |
| `--holdout-percent` | int | Share of the audience, 0 to 20, kept as a comparison group that gets nothing, so the Revenue impact page can measure what the campaign added. Default 10. At 0 only sales after a click can be shown. |
| `--from-holdout-percent` | range | |
| `--to-holdout-percent` | range | |
| `--send-email` | bool | Whether the campaign emails the audience (newsletter subscribers only) through the newsletter sender. Needs NewsLetter. |
| `--news-letter-id` | long | ID of the newsletter (NewsLetter) used as the campaign email. It may use {discountcode}, {discountexpires}, {offer} and {discountlink}. A newsletter that belongs to a campaign can't be sent as a newsletter. |
| `--news-letter-name` | string | Display value for NewsLetter.Name. |
| `--show-banner` | bool | Whether people in the campaign see a banner with their code on the Members Portal (signed in, or arriving from the campaign email). The banner is a MarketingPromo of Kind Banner linked to this campaign. |
| `--goal` | enum | AnyPurchase (default: any paid purchase at the location) or DiscountedItems (only what the variants' discount codes apply to). |
| `--conversion-days` | int | Purchases up to this many days after EndsOn still count, 0 to 30. Default 7. |
| `--from-conversion-days` | range | |
| `--to-conversion-days` | range | |
| `--send-state` | enum | NotStarted, Snapshotting (taking the audience), Sending, Sent or Failed. Read-only. |
| `--launched-on` | DateTime | UTC date and time the audience was taken. Read-only. |
| `--from-launched-on` | range | |
| `--to-launched-on` | range | |
| `--ended-on` | DateTime | UTC date and time the campaign ended. Read-only. |
| `--from-ended-on` | range | |
| `--to-ended-on` | range | |
| `--cancelled-on` | DateTime | UTC date and time the campaign was stopped. Read-only. |
| `--from-cancelled-on` | range | |
| `--to-cancelled-on` | range | |
| `--next-attempt-on` | DateTime | UTC time the campaign task carries on (after quiet hours). Read-only. |
| `--from-next-attempt-on` | range | |
| `--to-next-attempt-on` | range | |
| `--started-by-id` | long | ID of the user who started the campaign. Read-only. |
| `--started-by-full-name` | string | Display value for StartedBy.FullName. |
| `--started-by-email` | string | Display value for StartedBy.Email. |
| `--audience-count` | int | People in the audience when the campaign started. Read-only. |
| `--from-audience-count` | range | |
| `--to-audience-count` | range | |
| `--email-recipients` | int | People to be emailed (outside the comparison group, subscribed and contactable). Read-only. |
| `--from-email-recipients` | range | |
| `--to-email-recipients` | range | |
| `--holdout-count` | int | People kept in the comparison group. Read-only. |
| `--from-holdout-count` | range | |
| `--to-holdout-count` | range | |
| `--sent-count` | int | Emails sent so far. Read-only. |
| `--from-sent-count` | range | |
| `--to-sent-count` | range | |
| `--last-error` | string | Why the last launch or send attempt failed, if it did. Read-only. |
| `--from-created-on` | range | |
| `--to-created-on` | range | |
| `--from-updated-on` | range | |
| `--to-updated-on` | range | |

#### MarketingCampaign sorting

| Option | Description |
| --- | --- |
| `--order-by <property>` | Property name to sort by |
| `--dir <0\|1>` | Sort direction: 0 = ascending, 1 = descending |

Default sort: `CreatedOn` descending. If no `--order-by` is specified, the API returns results ordered by `CreatedOn` (descending).

#### MarketingCampaign create options

| Option | Type | Description |
| --- | --- | --- |
| `--business-id` | long, required | ID of the location that runs the campaign. Its newsletter allowance, quiet hours and Members Portal are used. |
| `--name` | string, required | Name of the campaign, shown to the team only, for example 'Autumn meeting rooms'. Required, up to 255 characters. |
| `--marketing-audience-id` | long, required | ID of the MarketingAudience the campaign goes to. Required. The people in it are taken when the campaign starts. |
| `--starts-on` | DateTime, required | UTC date and time the campaign starts (emails go out within 15 minutes). Must be outside the location's quiet hours. |
| `--ends-on` | DateTime, required | UTC date and time the campaign ends; the codes stop working then. At most 90 days after StartsOn. |
| `--holdout-percent` | int, required | Share of the audience, 0 to 20, kept as a comparison group that gets nothing, so the Revenue impact page can measure what the campaign added. Default 10. At 0 only sales after a click can be shown. |
| `--send-email` | bool | Whether the campaign emails the audience (newsletter subscribers only) through the newsletter sender. Needs NewsLetter. |
| `--news-letter-id` | long | ID of the newsletter (NewsLetter) used as the campaign email. It may use {discountcode}, {discountexpires}, {offer} and {discountlink}. A newsletter that belongs to a campaign can't be sent as a newsletter. |
| `--show-banner` | bool | Whether people in the campaign see a banner with their code on the Members Portal (signed in, or arriving from the campaign email). The banner is a MarketingPromo of Kind Banner linked to this campaign. |
| `--goal` | enum, required | AnyPurchase (default: any paid purchase at the location) or DiscountedItems (only what the variants' discount codes apply to). |
| `--conversion-days` | int, required | Purchases up to this many days after EndsOn still count, 0 to 30. Default 7. |

#### MarketingCampaign update options

| Option | Type | Description |
| --- | --- | --- |
| `--business-id` | long | ID of the location that runs the campaign. Its newsletter allowance, quiet hours and Members Portal are used. |
| `--name` | string | Name of the campaign, shown to the team only, for example 'Autumn meeting rooms'. Required, up to 255 characters. |
| `--marketing-audience-id` | long | ID of the MarketingAudience the campaign goes to. Required. The people in it are taken when the campaign starts. |
| `--starts-on` | DateTime | UTC date and time the campaign starts (emails go out within 15 minutes). Must be outside the location's quiet hours. |
| `--ends-on` | DateTime | UTC date and time the campaign ends; the codes stop working then. At most 90 days after StartsOn. |
| `--holdout-percent` | int | Share of the audience, 0 to 20, kept as a comparison group that gets nothing, so the Revenue impact page can measure what the campaign added. Default 10. At 0 only sales after a click can be shown. |
| `--send-email` | bool | Whether the campaign emails the audience (newsletter subscribers only) through the newsletter sender. Needs NewsLetter. |
| `--news-letter-id` | long | ID of the newsletter (NewsLetter) used as the campaign email. It may use {discountcode}, {discountexpires}, {offer} and {discountlink}. A newsletter that belongs to a campaign can't be sent as a newsletter. |
| `--show-banner` | bool | Whether people in the campaign see a banner with their code on the Members Portal (signed in, or arriving from the campaign email). The banner is a MarketingPromo of Kind Banner linked to this campaign. |
| `--goal` | enum | AnyPurchase (default: any paid purchase at the location) or DiscountedItems (only what the variants' discount codes apply to). |
| `--conversion-days` | int | Purchases up to this many days after EndsOn still count, 0 to 30. Default 7. |

#### MarketingCampaign PII fields

In non-interactive mode, these fields are tokenized in output. You can pass those tokens back into create/update options and the CLI resolves them before sending API requests.

| Option | Category | Token example |
| --- | --- | --- |
| `--send-email` | `EMAIL` | `«PII:EMAIL:a3f2b1c9»` |
| `--started-by-full-name` | `NAME` | `«PII:NAME:a3f2b1c9»` |
| `--started-by-email` | `EMAIL` | `«PII:EMAIL:a3f2b1c9»` |

Example:

`nexudus marketingcampaigns update <id> --send-email "«PII:EMAIL:a3f2b1c9»" --agent`

#### MarketingCampaign enum values

| Option | Valid values |
| ------ | ------------ |
| `--goal` | `1` AnyPurchase, `2` DiscountedItems |

<!-- END:GENERATED entity=MarketingCampaigns -->
