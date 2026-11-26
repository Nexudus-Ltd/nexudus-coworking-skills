# MarketingCampaignVariants

<!-- BEGIN:GENERATED entity=MarketingCampaignVariants -->

A MarketingCampaignVariant is one offer of a marketing campaign (A, B or C): its share of the people outside the comparison group (SplitPercent, the variants add up to 100), the template discount code whose offer each person's single-use code copies (or NoDiscount), the offer text and optionally its own email or subject. Only Draft campaigns can have their variants changed.

MarketingCampaignVariants support Search, Get, Create, Update, Delete.

| Command | Description |
| --- | --- |
| `nexudus marketingcampaignvariants list --agent` | List all marketingcampaignvariants |
| `nexudus marketingcampaignvariants list --id <id> --agent` | Filter by single ID |
| `nexudus marketingcampaignvariants list --id <id1> --id <id2> --agent` | Filter by multiple IDs |
| `nexudus marketingcampaignvariants list --unique-id <guid> --agent` | Filter by UniqueId (GUID) |
| `nexudus marketingcampaignvariants list --marketing-campaign-id <value> --marketing-campaign-name <value> --agent` | Filter marketingcampaignvariants by properties |
| `nexudus marketingcampaignvariants list --page-number 2 --page-size 10 --agent` | Paginated list |
| `nexudus marketingcampaignvariants list --order-by <property> --dir 0 --agent` | Sort results (0=asc, 1=desc) |
| `nexudus marketingcampaignvariants get <id> --agent` | Get single marketingcampaignvariant |
| `nexudus marketingcampaignvariants create --marketing-campaign-id <value> --name <value> --split-percent <value> --agent` | Create marketingcampaignvariant |
| `nexudus marketingcampaignvariants update <id> --name "New Name" --agent` | Update marketingcampaignvariant |
| `nexudus marketingcampaignvariants delete <id> --yes --agent` | Delete marketingcampaignvariant (no prompt) |

#### MarketingCampaignVariant list filter options

| Option | Type | Description |
| --- | --- | --- |
| `--marketing-campaign-id` | long | ID of the campaign this variant belongs to. The campaign must be a Draft. |
| `--marketing-campaign-name` | string | Display value for MarketingCampaign.Name. |
| `--name` | string | Short name of the variant: A, B or C. Required, unique within the campaign. |
| `--split-percent` | int | Share of the people outside the comparison group who get this variant, 1 to 100. The variants of a campaign must add up to 100. |
| `--from-split-percent` | range | |
| `--to-split-percent` | range | |
| `--no-discount` | bool | True for a variant that sends the email (or banner) without a code, to measure the message alone. |
| `--template-discount-code-id` | long | ID of the discount code whose offer (percentage or amount, and what it applies to) each person's single-use code copies. Required unless NoDiscount. Must be active, not a generated code, at the campaign's location or a parent. To compare 10% with 20%, give each variant its own template code. |
| `--template-discount-code-code` | string | Display value for TemplateDiscountCode.Code. |
| `--template-discount-code-description` | string | Display value for TemplateDiscountCode.Description. |
| `--offer-text` | string | How the offer reads in the email ({offer}) and on the results page, for example '20% off meeting rooms'. Up to 200 characters, translatable. Empty uses the template code's description. |
| `--news-letter-id` | long | Optional ID of a newsletter used for this variant instead of the campaign's email. |
| `--news-letter-name` | string | Display value for NewsLetter.Name. |
| `--subject-override` | string | Optional email subject for this variant; empty uses the email's own subject. |
| `--from-created-on` | range | |
| `--to-created-on` | range | |
| `--from-updated-on` | range | |
| `--to-updated-on` | range | |

#### MarketingCampaignVariant sorting

| Option | Description |
| --- | --- |
| `--order-by <property>` | Property name to sort by |
| `--dir <0\|1>` | Sort direction: 0 = ascending, 1 = descending |

Default sort: `Name` ascending. If no `--order-by` is specified, the API returns results ordered by `Name` (ascending).

#### MarketingCampaignVariant create options

| Option | Type | Description |
| --- | --- | --- |
| `--marketing-campaign-id` | long, required | ID of the campaign this variant belongs to. The campaign must be a Draft. |
| `--name` | string, required | Short name of the variant: A, B or C. Required, unique within the campaign. |
| `--split-percent` | int, required | Share of the people outside the comparison group who get this variant, 1 to 100. The variants of a campaign must add up to 100. |
| `--no-discount` | bool | True for a variant that sends the email (or banner) without a code, to measure the message alone. |
| `--template-discount-code-id` | long | ID of the discount code whose offer (percentage or amount, and what it applies to) each person's single-use code copies. Required unless NoDiscount. Must be active, not a generated code, at the campaign's location or a parent. To compare 10% with 20%, give each variant its own template code. |
| `--offer-text` | string | How the offer reads in the email ({offer}) and on the results page, for example '20% off meeting rooms'. Up to 200 characters, translatable. Empty uses the template code's description. |
| `--news-letter-id` | long | Optional ID of a newsletter used for this variant instead of the campaign's email. |
| `--subject-override` | string | Optional email subject for this variant; empty uses the email's own subject. |

#### MarketingCampaignVariant update options

| Option | Type | Description |
| --- | --- | --- |
| `--marketing-campaign-id` | long | ID of the campaign this variant belongs to. The campaign must be a Draft. |
| `--name` | string | Short name of the variant: A, B or C. Required, unique within the campaign. |
| `--split-percent` | int | Share of the people outside the comparison group who get this variant, 1 to 100. The variants of a campaign must add up to 100. |
| `--no-discount` | bool | True for a variant that sends the email (or banner) without a code, to measure the message alone. |
| `--template-discount-code-id` | long | ID of the discount code whose offer (percentage or amount, and what it applies to) each person's single-use code copies. Required unless NoDiscount. Must be active, not a generated code, at the campaign's location or a parent. To compare 10% with 20%, give each variant its own template code. |
| `--offer-text` | string | How the offer reads in the email ({offer}) and on the results page, for example '20% off meeting rooms'. Up to 200 characters, translatable. Empty uses the template code's description. |
| `--news-letter-id` | long | Optional ID of a newsletter used for this variant instead of the campaign's email. |
| `--subject-override` | string | Optional email subject for this variant; empty uses the email's own subject. |

<!-- END:GENERATED entity=MarketingCampaignVariants -->
