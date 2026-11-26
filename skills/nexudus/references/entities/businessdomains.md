# BusinessDomains

<!-- BEGIN:GENERATED entity=BusinessDomains -->

A BusinessDomain is a custom web address for a location's Members Portal, replacing its default <webaddress>.spaces.nexudus.com address with the location's own domain (coworking.com) or subdomain (members.coworking.com). On locations whose Members Portal runs on the current portal (theme vercel_v1), saving an active domain registers it with Nexudus's hosting; the location then points its DNS at Nexudus (a CNAME record for a subdomain, an A record for a root domain, plus a TXT record named _vercel when ownership has to be proved), and the SSL certificate is issued automatically once DNS is right. The exact records to add and the certificate status are shown on the domain's page in the dashboard; DNS changes can take up to 24 hours to be seen. Changing DomainURL or deleting the record removes the old address. Locations on an older portal theme need Nexudus support to set up the certificate. Always set SslProxy to true.

BusinessDomains support Search, Get, Create, Update, Delete.

| Command | Description |
| --- | --- |
| `nexudus businessdomains list --agent` | List all businessdomains |
| `nexudus businessdomains list --id <id> --agent` | Filter by single ID |
| `nexudus businessdomains list --id <id1> --id <id2> --agent` | Filter by multiple IDs |
| `nexudus businessdomains list --unique-id <guid> --agent` | Filter by UniqueId (GUID) |
| `nexudus businessdomains list --name <value> --domain-url <value> --agent` | Filter businessdomains by properties |
| `nexudus businessdomains list --page-number 2 --page-size 10 --agent` | Paginated list |
| `nexudus businessdomains list --order-by <property> --dir 0 --agent` | Sort results (0=asc, 1=desc) |
| `nexudus businessdomains get <id> --agent` | Get single businessdomain |
| `nexudus businessdomains create --business-id <value> --name <value> --domain-url <value> --agent` | Create businessdomain |
| `nexudus businessdomains update <id> --name "New Name" --agent` | Update businessdomain |
| `nexudus businessdomains delete <id> --yes --agent` | Delete businessdomain (no prompt) |

#### BusinessDomain list filter options

| Option | Type | Description |
| --- | --- | --- |
| `--business-id` | long | ID of the business linked to this record |
| `--name` | string | Display name for this domain mapping |
| `--domain-url` | string | The custom domain or subdomain hostname — despite the name, this is just the bare domain (e.g. coworking.com or london.coworking.com), without https:// or any path |
| `--active` | bool | Whether this domain mapping is active |
| `--ssl-proxy` | bool | Must always be set to true |
| `--active-from` | DateTime | Date from which this domain mapping becomes active |
| `--from-active-from` | range | |
| `--to-active-from` | range | |
| `--active-to` | DateTime | Date after which this domain mapping is no longer active |
| `--from-active-to` | range | |
| `--to-active-to` | range | |
| `--from-created-on` | range | |
| `--to-created-on` | range | |
| `--from-updated-on` | range | |
| `--to-updated-on` | range | |

#### BusinessDomain sorting

| Option | Description |
| --- | --- |
| `--order-by <property>` | Property name to sort by |
| `--dir <0\|1>` | Sort direction: 0 = ascending, 1 = descending |

Default sort: `Id` ascending. If no `--order-by` is specified, the API returns results ordered by `Id` (ascending).

#### BusinessDomain create options

| Option | Type | Description |
| --- | --- | --- |
| `--business-id` | long, required | ID of the business linked to this record |
| `--name` | string, required | Display name for this domain mapping |
| `--domain-url` | string, required | The custom domain or subdomain hostname — despite the name, this is just the bare domain (e.g. coworking.com or london.coworking.com), without https:// or any path |
| `--active` | bool | Whether this domain mapping is active |
| `--ssl-proxy` | bool | Must always be set to true |
| `--active-from` | DateTime | Date from which this domain mapping becomes active |
| `--active-to` | DateTime | Date after which this domain mapping is no longer active |

#### BusinessDomain update options

| Option | Type | Description |
| --- | --- | --- |
| `--business-id` | long | ID of the business linked to this record |
| `--name` | string | Display name for this domain mapping |
| `--domain-url` | string | The custom domain or subdomain hostname — despite the name, this is just the bare domain (e.g. coworking.com or london.coworking.com), without https:// or any path |
| `--active` | bool | Whether this domain mapping is active |
| `--ssl-proxy` | bool | Must always be set to true |
| `--active-from` | DateTime | Date from which this domain mapping becomes active |
| `--active-to` | DateTime | Date after which this domain mapping is no longer active |

### BusinessDomain (key fields)

`Id`, `Name`, `DomainURL`, `Active`

<!-- END:GENERATED entity=BusinessDomains -->
