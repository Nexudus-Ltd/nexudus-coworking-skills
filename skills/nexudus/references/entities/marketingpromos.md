# MarketingPromos

<!-- BEGIN:GENERATED entity=MarketingPromos -->

A MarketingPromo is a promotion on the location's Members Portal: a Banner under the header, or a Popup that opens after some seconds, some scrolling or when the visitor is about to leave, and can ask for an email and send a single-use welcome code (WelcomeDiscountCode) by email. VisitorFilter and Pages decide who sees it and where (never on checkout, payment or sign-in pages); a comparison group of visitors sees nothing so the Revenue impact page can measure it. A campaign's banner is a promo with Campaign set and is edited from the campaign. Create promotions inactive unless asked otherwise.

MarketingPromos support Search, Get, Create, Update, Delete.

| Command | Description |
| --- | --- |
| `nexudus marketingpromos list --agent` | List all marketingpromos |
| `nexudus marketingpromos list --id <id> --agent` | Filter by single ID |
| `nexudus marketingpromos list --id <id1> --id <id2> --agent` | Filter by multiple IDs |
| `nexudus marketingpromos list --unique-id <guid> --agent` | Filter by UniqueId (GUID) |
| `nexudus marketingpromos list --business-id <value> --business-name <value> --agent` | Filter marketingpromos by properties |
| `nexudus marketingpromos list --page-number 2 --page-size 10 --agent` | Paginated list |
| `nexudus marketingpromos list --order-by <property> --dir 0 --agent` | Sort results (0=asc, 1=desc) |
| `nexudus marketingpromos get <id> --agent` | Get single marketingpromo |
| `nexudus marketingpromos create --business-id <value> --name <value> --kind <value> --visitor-filter <value> --pages <value> --trigger <value> --frequency-days <value> --headline <value> --welcome-code-validity-days <value> --holdout-percent <value> --priority <value> --agent` | Create marketingpromo |
| `nexudus marketingpromos update <id> --name "New Name" --agent` | Update marketingpromo |
| `nexudus marketingpromos delete <id> --yes --agent` | Delete marketingpromo (no prompt) |

#### MarketingPromo list filter options

| Option | Type | Description |
| --- | --- | --- |
| `--business-id` | long | ID of the location whose Members Portal shows the promotion. |
| `--business-name` | string | Display value for Business.Name. |
| `--name` | string | Name of the promotion, shown to the team only. Required, up to 255 characters. |
| `--kind` | enum | Banner (a bar under the Members Portal header) or Popup (a window that opens when the trigger fires; it can ask for an email and send a welcome code). |
| `--active` | bool | Whether the promotion can show. Create promotions inactive unless asked otherwise. |
| `--starts-on` | DateTime | Optional UTC date and time from which the promotion shows. |
| `--from-starts-on` | range | |
| `--to-starts-on` | range | |
| `--ends-on` | DateTime | Optional UTC date and time after which the promotion no longer shows. Must be after StartsOn when both are set. |
| `--from-ends-on` | range | |
| `--to-ends-on` | range | |
| `--marketing-audience-id` | long | ID of a Customers audience, for VisitorFilter SignedInAudience: only signed-in customers in it see the promotion. Leave empty otherwise. |
| `--marketing-audience-name` | string | Display value for MarketingAudience.Name. |
| `--visitor-filter` | enum | Everyone, NewVisitors (first visit in this browser), ReturningVisitors, NotSignedIn, or SignedInAudience (signed-in customers in MarketingAudience). |
| `--pages` | enum | Members Portal pages it shows on, one or more of Home, Search (resource search), Store, Plans and Events. Never shown on checkout, payment, sign-in or account pages. |
| `--trigger` | enum | Pop-ups only: Immediately, AfterSeconds (TriggerValue seconds, 3 to 120), AfterScrollPercent (TriggerValue percent of the page, 10 to 100) or ExitIntent (when the pointer leaves the window, computers only). Default AfterSeconds. |
| `--trigger-value` | int | Seconds for AfterSeconds (3 to 120, default 8) or percent for AfterScrollPercent (10 to 100, default 50). |
| `--from-trigger-value` | range | |
| `--to-trigger-value` | range | |
| `--frequency-days` | int | Shown at most once every this many days per visitor, 1 to 90. Default 7. |
| `--from-frequency-days` | range | |
| `--to-frequency-days` | range | |
| `--headline` | string | Customer-facing title, up to 120 characters, translatable. Required, for example '10% off your first booking'. |
| `--body` | string | Customer-facing text, plain text up to 400 characters, translatable. Optional. |
| `--image-file-name` | string | Current file name of the promotion image (read-only; upload via the corresponding URL field) |
| `--new-image-url` | string | URL of a new file to upload as the promotion image |
| `--clear-image-file` | bool | Set to true to remove the current promotion image file |
| `--cta-text` | string | Banner button text, up to 40 characters, translatable. Optional. |
| `--cta-path` | string | Members Portal path the banner button opens, starting with /, for example /meeting-rooms/list. Addresses of other sites are refused. |
| `--campaign-id` | long | ID of the campaign whose banner this is (Kind Banner); it then shows only to people in the running campaign, with their own code. Campaign banners are edited from the campaign. Leave empty for other promotions. |
| `--campaign-name` | string | Display value for Campaign.Name. |
| `--welcome-discount-code-id` | long | Pop-ups only: ID of the discount code whose offer the welcome code copies. When set, the pop-up asks for an email and emails a single-use code; never shown on screen. Must be active and not a generated code. |
| `--welcome-discount-code-code` | string | Display value for WelcomeDiscountCode.Code. |
| `--welcome-discount-code-description` | string | Display value for WelcomeDiscountCode.Description. |
| `--welcome-code-validity-days` | int | Days the welcome code works after it is sent, 1 to 60. Default 14. |
| `--from-welcome-code-validity-days` | range | |
| `--to-welcome-code-validity-days` | range | |
| `--new-customers-only` | bool | Pop-ups only: no welcome code for an email that belongs to a customer who has already paid for something. Default true. |
| `--subscriber-group-name` | string | Newsletter group that emails left in the pop-up join (a manual group, created when needed). Default 'Website pop-up'. |
| `--holdout-percent` | int | Share of visitors, 0 to 20, who don't see the promotion so the Revenue impact page can measure what it adds. Default 10. Visitors who haven't accepted marketing cookies can't be measured. |
| `--from-holdout-percent` | range | |
| `--to-holdout-percent` | range | |
| `--priority` | int | When several promotions of the same type match a page, the highest priority shows. Default 0. |
| `--from-priority` | range | |
| `--to-priority` | range | |
| `--show-in-passport` | bool | Also show in the Passport app. Default false. |
| `--show-in-widget` | bool | Also show when the Members Portal is embedded in the location's website. Default false. |
| `--from-created-on` | range | |
| `--to-created-on` | range | |
| `--from-updated-on` | range | |
| `--to-updated-on` | range | |

#### MarketingPromo sorting

| Option | Description |
| --- | --- |
| `--order-by <property>` | Property name to sort by |
| `--dir <0\|1>` | Sort direction: 0 = ascending, 1 = descending |

Default sort: `Priority` descending. If no `--order-by` is specified, the API returns results ordered by `Priority` (descending).

#### MarketingPromo create options

| Option | Type | Description |
| --- | --- | --- |
| `--business-id` | long, required | ID of the location whose Members Portal shows the promotion. |
| `--name` | string, required | Name of the promotion, shown to the team only. Required, up to 255 characters. |
| `--kind` | enum, required | Banner (a bar under the Members Portal header) or Popup (a window that opens when the trigger fires; it can ask for an email and send a welcome code). |
| `--active` | bool | Whether the promotion can show. Create promotions inactive unless asked otherwise. |
| `--starts-on` | DateTime | Optional UTC date and time from which the promotion shows. |
| `--ends-on` | DateTime | Optional UTC date and time after which the promotion no longer shows. Must be after StartsOn when both are set. |
| `--marketing-audience-id` | long | ID of a Customers audience, for VisitorFilter SignedInAudience: only signed-in customers in it see the promotion. Leave empty otherwise. |
| `--visitor-filter` | enum, required | Everyone, NewVisitors (first visit in this browser), ReturningVisitors, NotSignedIn, or SignedInAudience (signed-in customers in MarketingAudience). |
| `--pages` | enum, required | Members Portal pages it shows on, one or more of Home, Search (resource search), Store, Plans and Events. Never shown on checkout, payment, sign-in or account pages. |
| `--trigger` | enum, required | Pop-ups only: Immediately, AfterSeconds (TriggerValue seconds, 3 to 120), AfterScrollPercent (TriggerValue percent of the page, 10 to 100) or ExitIntent (when the pointer leaves the window, computers only). Default AfterSeconds. |
| `--trigger-value` | int | Seconds for AfterSeconds (3 to 120, default 8) or percent for AfterScrollPercent (10 to 100, default 50). |
| `--frequency-days` | int, required | Shown at most once every this many days per visitor, 1 to 90. Default 7. |
| `--headline` | string, required | Customer-facing title, up to 120 characters, translatable. Required, for example '10% off your first booking'. |
| `--body` | string | Customer-facing text, plain text up to 400 characters, translatable. Optional. |
| `--new-image-url` | string | URL of a new file to upload as the promotion image |
| `--clear-image-file` | bool | Set to true to remove the current promotion image file |
| `--cta-text` | string | Banner button text, up to 40 characters, translatable. Optional. |
| `--cta-path` | string | Members Portal path the banner button opens, starting with /, for example /meeting-rooms/list. Addresses of other sites are refused. |
| `--campaign-id` | long | ID of the campaign whose banner this is (Kind Banner); it then shows only to people in the running campaign, with their own code. Campaign banners are edited from the campaign. Leave empty for other promotions. |
| `--welcome-discount-code-id` | long | Pop-ups only: ID of the discount code whose offer the welcome code copies. When set, the pop-up asks for an email and emails a single-use code; never shown on screen. Must be active and not a generated code. |
| `--welcome-code-validity-days` | int, required | Days the welcome code works after it is sent, 1 to 60. Default 14. |
| `--new-customers-only` | bool | Pop-ups only: no welcome code for an email that belongs to a customer who has already paid for something. Default true. |
| `--subscriber-group-name` | string | Newsletter group that emails left in the pop-up join (a manual group, created when needed). Default 'Website pop-up'. |
| `--holdout-percent` | int, required | Share of visitors, 0 to 20, who don't see the promotion so the Revenue impact page can measure what it adds. Default 10. Visitors who haven't accepted marketing cookies can't be measured. |
| `--priority` | int, required | When several promotions of the same type match a page, the highest priority shows. Default 0. |
| `--show-in-passport` | bool | Also show in the Passport app. Default false. |
| `--show-in-widget` | bool | Also show when the Members Portal is embedded in the location's website. Default false. |

#### MarketingPromo update options

| Option | Type | Description |
| --- | --- | --- |
| `--business-id` | long | ID of the location whose Members Portal shows the promotion. |
| `--name` | string | Name of the promotion, shown to the team only. Required, up to 255 characters. |
| `--kind` | enum | Banner (a bar under the Members Portal header) or Popup (a window that opens when the trigger fires; it can ask for an email and send a welcome code). |
| `--active` | bool | Whether the promotion can show. Create promotions inactive unless asked otherwise. |
| `--starts-on` | DateTime | Optional UTC date and time from which the promotion shows. |
| `--ends-on` | DateTime | Optional UTC date and time after which the promotion no longer shows. Must be after StartsOn when both are set. |
| `--marketing-audience-id` | long | ID of a Customers audience, for VisitorFilter SignedInAudience: only signed-in customers in it see the promotion. Leave empty otherwise. |
| `--visitor-filter` | enum | Everyone, NewVisitors (first visit in this browser), ReturningVisitors, NotSignedIn, or SignedInAudience (signed-in customers in MarketingAudience). |
| `--pages` | enum | Members Portal pages it shows on, one or more of Home, Search (resource search), Store, Plans and Events. Never shown on checkout, payment, sign-in or account pages. |
| `--trigger` | enum | Pop-ups only: Immediately, AfterSeconds (TriggerValue seconds, 3 to 120), AfterScrollPercent (TriggerValue percent of the page, 10 to 100) or ExitIntent (when the pointer leaves the window, computers only). Default AfterSeconds. |
| `--trigger-value` | int | Seconds for AfterSeconds (3 to 120, default 8) or percent for AfterScrollPercent (10 to 100, default 50). |
| `--frequency-days` | int | Shown at most once every this many days per visitor, 1 to 90. Default 7. |
| `--headline` | string | Customer-facing title, up to 120 characters, translatable. Required, for example '10% off your first booking'. |
| `--body` | string | Customer-facing text, plain text up to 400 characters, translatable. Optional. |
| `--new-image-url` | string | URL of a new file to upload as the promotion image |
| `--clear-image-file` | bool | Set to true to remove the current promotion image file |
| `--cta-text` | string | Banner button text, up to 40 characters, translatable. Optional. |
| `--cta-path` | string | Members Portal path the banner button opens, starting with /, for example /meeting-rooms/list. Addresses of other sites are refused. |
| `--campaign-id` | long | ID of the campaign whose banner this is (Kind Banner); it then shows only to people in the running campaign, with their own code. Campaign banners are edited from the campaign. Leave empty for other promotions. |
| `--welcome-discount-code-id` | long | Pop-ups only: ID of the discount code whose offer the welcome code copies. When set, the pop-up asks for an email and emails a single-use code; never shown on screen. Must be active and not a generated code. |
| `--welcome-code-validity-days` | int | Days the welcome code works after it is sent, 1 to 60. Default 14. |
| `--new-customers-only` | bool | Pop-ups only: no welcome code for an email that belongs to a customer who has already paid for something. Default true. |
| `--subscriber-group-name` | string | Newsletter group that emails left in the pop-up join (a manual group, created when needed). Default 'Website pop-up'. |
| `--holdout-percent` | int | Share of visitors, 0 to 20, who don't see the promotion so the Revenue impact page can measure what it adds. Default 10. Visitors who haven't accepted marketing cookies can't be measured. |
| `--priority` | int | When several promotions of the same type match a page, the highest priority shows. Default 0. |
| `--show-in-passport` | bool | Also show in the Passport app. Default false. |
| `--show-in-widget` | bool | Also show when the Members Portal is embedded in the location's website. Default false. |

#### MarketingPromo enum values

| Option | Valid values |
| ------ | ------------ |
| `--kind` | `1` Banner, `2` Popup |
| `--visitor-filter` | `1` Everyone, `2` NewVisitors, `3` ReturningVisitors, `4` NotSignedIn, `5` SignedInAudience |
| `--trigger` | `1` Immediately, `2` AfterSeconds, `3` AfterScrollPercent, `4` ExitIntent |

<!-- END:GENERATED entity=MarketingPromos -->
