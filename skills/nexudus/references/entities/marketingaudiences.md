# MarketingAudiences

<!-- BEGIN:GENERATED entity=MarketingAudiences -->

A MarketingAudience is a saved group of people chosen by behaviour: what they bought and when, whether they have a plan, how much they spent, checkouts they left, what they looked at, where they came from, newsletter groups and marketing consent (Customers population), or newsletter subscribers by group, sign-up date, purchases and pop-up claims (Subscribers population). RulesJson holds the rules (all must match, each may be negated). Audiences are used by campaigns (who gets the offer), Members Portal promotions (signed-in customers who see a banner or pop-up) and the workflow trigger 'Person joins an audience'. Count an audience with marketing_audience_preview before using it.

MarketingAudiences support Search, Get, Create, Update, Delete.

| Command | Description |
| --- | --- |
| `nexudus marketingaudiences list --agent` | List all marketingaudiences |
| `nexudus marketingaudiences list --id <id> --agent` | Filter by single ID |
| `nexudus marketingaudiences list --id <id1> --id <id2> --agent` | Filter by multiple IDs |
| `nexudus marketingaudiences list --unique-id <guid> --agent` | Filter by UniqueId (GUID) |
| `nexudus marketingaudiences list --business-id <value> --business-name <value> --agent` | Filter marketingaudiences by properties |
| `nexudus marketingaudiences list --page-number 2 --page-size 10 --agent` | Paginated list |
| `nexudus marketingaudiences list --order-by <property> --dir 0 --agent` | Sort results (0=asc, 1=desc) |
| `nexudus marketingaudiences get <id> --agent` | Get single marketingaudience |
| `nexudus marketingaudiences create --business-id <value> --name <value> --scope <value> --population <value> --rules-json <value> --agent` | Create marketingaudience |
| `nexudus marketingaudiences update <id> --name "New Name" --agent` | Update marketingaudience |
| `nexudus marketingaudiences delete <id> --yes --agent` | Delete marketingaudience (no prompt) |

#### MarketingAudience list filter options

| Option | Type | Description |
| --- | --- | --- |
| `--business-id` | long | ID of the location that owns the audience. For Scope Network this is the network's root location, and the rules look at every location of the network. |
| `--business-name` | string | Display value for Business.Name. |
| `--name` | string | Name of the audience, shown to the team only, for example 'Lapsed day-pass buyers'. Required, up to 255 characters. |
| `--scope` | enum | Location (customers and purchases of this location only, the default) or Network (every location of the network; only for the network's root location). |
| `--population` | enum | Customers (the default: customers of the location, with the customer rules) or Subscribers (newsletter subscribers, including pop-up leads without an account, with the subscriber rules). Each population has its own rule types. |
| `--rules-json` | string | The rules as JSON: {"version":1,"rules":[...]}, 1 to 12 rules, every rule must match, a rule with "negate":true must not match. Each rule has an "id" (any short unique text) and a "type". Customers rules: purchased {item: any|booking|pass|product|event_ticket|plan, resourceTypeIds?, timePassIds?, productIds?, eventCategoryIds?, tariffIds?, withinDays 1-730, minCount?}; lapsed {days} (bought on demand before, nothing in the last N days); membership {state: member|on_plans|former_member|never_member, tariffIds?}; spend {withinDays, min?, max?} (net of tax and discounts, location currency); checkout_abandoned {withinDays, kinds?: basket|booking|product|event|course|plan_signup}; interest {item: resource|resource_type|plan|product|event|course, itemIds?, withinDays up to 60, minViews?}; acquisition {field: utm_source|utm_medium|utm_campaign|referrer_host, values}; newsletter_group {groupIds}; marketing_consent {}; location {mode: home|bought_at, businessIds, withinDays?}. Subscribers rules: subscriber_group {groupIds}; subscribed_within {days}; is_customer {hasPurchased}; promo_claimed {promoIds, codeUnused?}. Example: {"version":1,"rules":[{"id":"r1","type":"purchased","item":"booking","withinDays":60,"minCount":2},{"id":"r2","type":"membership","state":"member","negate":true}]} = booked at least twice in 60 days and is not a member. Use marketing_audience_preview to count it. |
| `--last-count` | int | How many people matched when the audience was last counted. Read-only. |
| `--from-last-count` | range | |
| `--to-last-count` | range | |
| `--last-emailable-count` | int | How many of them were newsletter subscribers who can be emailed when last counted. Read-only. |
| `--from-last-emailable-count` | range | |
| `--to-last-emailable-count` | range | |
| `--last-evaluated-on` | DateTime | UTC date and time of the last count. Read-only. |
| `--from-last-evaluated-on` | range | |
| `--to-last-evaluated-on` | range | |
| `--last-evaluation-ms` | int | How long the last count took, in milliseconds. Read-only. |
| `--from-last-evaluation-ms` | range | |
| `--to-last-evaluation-ms` | range | |
| `--track-membership` | bool | True while an enabled workflow trigger 'Person joins an audience' uses this audience: the audience is then rebuilt once a day and people who newly match start the workflow. Read-only. |
| `--last-membership-sync-on` | DateTime | UTC date and time the list of people was last rebuilt for the workflow trigger. Read-only. |
| `--from-last-membership-sync-on` | range | |
| `--to-last-membership-sync-on` | range | |
| `--archived` | bool | Archived audiences are hidden from the campaign, promotion and workflow pickers. An audience used by a running campaign, an active promotion or an enabled workflow trigger can't be archived or deleted. |
| `--from-created-on` | range | |
| `--to-created-on` | range | |
| `--from-updated-on` | range | |
| `--to-updated-on` | range | |

#### MarketingAudience sorting

| Option | Description |
| --- | --- |
| `--order-by <property>` | Property name to sort by |
| `--dir <0\|1>` | Sort direction: 0 = ascending, 1 = descending |

Default sort: `Name` ascending. If no `--order-by` is specified, the API returns results ordered by `Name` (ascending).

#### MarketingAudience create options

| Option | Type | Description |
| --- | --- | --- |
| `--business-id` | long, required | ID of the location that owns the audience. For Scope Network this is the network's root location, and the rules look at every location of the network. |
| `--name` | string, required | Name of the audience, shown to the team only, for example 'Lapsed day-pass buyers'. Required, up to 255 characters. |
| `--scope` | enum, required | Location (customers and purchases of this location only, the default) or Network (every location of the network; only for the network's root location). |
| `--population` | enum, required | Customers (the default: customers of the location, with the customer rules) or Subscribers (newsletter subscribers, including pop-up leads without an account, with the subscriber rules). Each population has its own rule types. |
| `--rules-json` | string, required | The rules as JSON: {"version":1,"rules":[...]}, 1 to 12 rules, every rule must match, a rule with "negate":true must not match. Each rule has an "id" (any short unique text) and a "type". Customers rules: purchased {item: any|booking|pass|product|event_ticket|plan, resourceTypeIds?, timePassIds?, productIds?, eventCategoryIds?, tariffIds?, withinDays 1-730, minCount?}; lapsed {days} (bought on demand before, nothing in the last N days); membership {state: member|on_plans|former_member|never_member, tariffIds?}; spend {withinDays, min?, max?} (net of tax and discounts, location currency); checkout_abandoned {withinDays, kinds?: basket|booking|product|event|course|plan_signup}; interest {item: resource|resource_type|plan|product|event|course, itemIds?, withinDays up to 60, minViews?}; acquisition {field: utm_source|utm_medium|utm_campaign|referrer_host, values}; newsletter_group {groupIds}; marketing_consent {}; location {mode: home|bought_at, businessIds, withinDays?}. Subscribers rules: subscriber_group {groupIds}; subscribed_within {days}; is_customer {hasPurchased}; promo_claimed {promoIds, codeUnused?}. Example: {"version":1,"rules":[{"id":"r1","type":"purchased","item":"booking","withinDays":60,"minCount":2},{"id":"r2","type":"membership","state":"member","negate":true}]} = booked at least twice in 60 days and is not a member. Use marketing_audience_preview to count it. |
| `--archived` | bool | Archived audiences are hidden from the campaign, promotion and workflow pickers. An audience used by a running campaign, an active promotion or an enabled workflow trigger can't be archived or deleted. |

#### MarketingAudience update options

| Option | Type | Description |
| --- | --- | --- |
| `--business-id` | long | ID of the location that owns the audience. For Scope Network this is the network's root location, and the rules look at every location of the network. |
| `--name` | string | Name of the audience, shown to the team only, for example 'Lapsed day-pass buyers'. Required, up to 255 characters. |
| `--scope` | enum | Location (customers and purchases of this location only, the default) or Network (every location of the network; only for the network's root location). |
| `--population` | enum | Customers (the default: customers of the location, with the customer rules) or Subscribers (newsletter subscribers, including pop-up leads without an account, with the subscriber rules). Each population has its own rule types. |
| `--rules-json` | string | The rules as JSON: {"version":1,"rules":[...]}, 1 to 12 rules, every rule must match, a rule with "negate":true must not match. Each rule has an "id" (any short unique text) and a "type". Customers rules: purchased {item: any|booking|pass|product|event_ticket|plan, resourceTypeIds?, timePassIds?, productIds?, eventCategoryIds?, tariffIds?, withinDays 1-730, minCount?}; lapsed {days} (bought on demand before, nothing in the last N days); membership {state: member|on_plans|former_member|never_member, tariffIds?}; spend {withinDays, min?, max?} (net of tax and discounts, location currency); checkout_abandoned {withinDays, kinds?: basket|booking|product|event|course|plan_signup}; interest {item: resource|resource_type|plan|product|event|course, itemIds?, withinDays up to 60, minViews?}; acquisition {field: utm_source|utm_medium|utm_campaign|referrer_host, values}; newsletter_group {groupIds}; marketing_consent {}; location {mode: home|bought_at, businessIds, withinDays?}. Subscribers rules: subscriber_group {groupIds}; subscribed_within {days}; is_customer {hasPurchased}; promo_claimed {promoIds, codeUnused?}. Example: {"version":1,"rules":[{"id":"r1","type":"purchased","item":"booking","withinDays":60,"minCount":2},{"id":"r2","type":"membership","state":"member","negate":true}]} = booked at least twice in 60 days and is not a member. Use marketing_audience_preview to count it. |
| `--archived` | bool | Archived audiences are hidden from the campaign, promotion and workflow pickers. An audience used by a running campaign, an active promotion or an enabled workflow trigger can't be archived or deleted. |

#### MarketingAudience enum values

| Option | Valid values |
| ------ | ------------ |
| `--scope` | `1` Location, `2` Network |
| `--population` | `1` Customers, `2` Subscribers |

<!-- END:GENERATED entity=MarketingAudiences -->
