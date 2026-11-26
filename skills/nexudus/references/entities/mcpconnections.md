# McpConnections

<!-- BEGIN:GENERATED entity=McpConnections -->

A connected app: an outside MCP server (for example HubSpot) whose tools a location's AI agents can call. Holds the server address, how Nexudus signs in to it (OAuth, API key, header or none) with the secrets encrypted and never returned, the connection status and the server's last tool list. It can be shared with the other locations of the network.

McpConnections support Search, Get, Create, Update, Delete.

| Command | Description |
| --- | --- |
| `nexudus mcpconnections list --agent` | List all mcpconnections |
| `nexudus mcpconnections list --id <id> --agent` | Filter by single ID |
| `nexudus mcpconnections list --id <id1> --id <id2> --agent` | Filter by multiple IDs |
| `nexudus mcpconnections list --unique-id <guid> --agent` | Filter by UniqueId (GUID) |
| `nexudus mcpconnections list --business-id <value> --business-name <value> --agent` | Filter mcpconnections by properties |
| `nexudus mcpconnections list --page-number 2 --page-size 10 --agent` | Paginated list |
| `nexudus mcpconnections list --order-by <property> --dir 0 --agent` | Sort results (0=asc, 1=desc) |
| `nexudus mcpconnections get <id> --agent` | Get single mcpconnection |
| `nexudus mcpconnections create --name <value> --server-url <value> --auth-type <value> --agent` | Create mcpconnection |
| `nexudus mcpconnections update <id> --name "New Name" --agent` | Update mcpconnection |
| `nexudus mcpconnections delete <id> --yes --agent` | Delete mcpconnection (no prompt) |

#### McpConnection list filter options

| Option | Type | Description |
| --- | --- | --- |
| `--business-id` | long | ID of the location that owns the connection. |
| `--business-name` | string | Display value for Business.Name. |
| `--name` | string | Name the operator gave the app, for example HubSpot. Also the prefix of the app's tool names in agent runs. |
| `--description` | string | What agents should use the app for, written by the operator (for example Use it for leads and deals). Added to every tool description from this app. |
| `--server-url` | string | HTTPS address of the app's MCP server (Streamable HTTP). |
| `--catalogue-key` | string | Key of the curated catalogue entry the connection was made from, or empty for an app added by URL. |
| `--auth-type` | enum | How Nexudus signs in to the app: OAuth (a sign-in through the app), ApiKey (sent as a bearer token), Header (a secret in the named header) or None. |
| `--header-name` | string | Header that carries the secret when AuthType is Header, for example X-API-Key. |
| `--o-auth-client-id` | string | OAuth client id: pasted by the operator, issued by the app's dynamic client registration, or Nexudus's client metadata document URL. |
| `--token-expires-on` | DateTime | UTC time the current OAuth access token expires. Nexudus refreshes it before then when the app gave a refresh token. |
| `--from-token-expires-on` | range | |
| `--to-token-expires-on` | range | |
| `--connected-by-user-id` | long | Admin who connected the app or signed in last. |
| `--connected-by-user-full-name` | string | Display value for ConnectedByUser.FullName. |
| `--connected-account-label` | string | The account in the other app that the connection acts as, when the app says (for example jane@acme.com). |
| `--status` | enum | Connected, WaitingForSignIn, SignInExpired (someone must sign in again), Error (LastError says why) or Disabled. |
| `--last-error` | string | Why the last check or sign-in failed. Empty after a success. |
| `--last-checked-on` | DateTime | UTC time of the last connection test or tool list refresh. |
| `--from-last-checked-on` | range | |
| `--to-last-checked-on` | range | |
| `--server-name` | string | Name the MCP server reported about itself. |
| `--server-version` | string | Version the MCP server reported about itself. |
| `--protocol-version` | string | MCP protocol version agreed with the server, for example 2026-07-28. |
| `--shared-with-network` | bool | Whether agents at the other locations of this location's network may use the app's tools. Only this location changes, signs in to or removes it. |
| `--from-created-on` | range | |
| `--to-created-on` | range | |
| `--from-updated-on` | range | |
| `--to-updated-on` | range | |

#### McpConnection sorting

| Option | Description |
| --- | --- |
| `--order-by <property>` | Property name to sort by |
| `--dir <0\|1>` | Sort direction: 0 = ascending, 1 = descending |

Default sort: `Name` ascending. If no `--order-by` is specified, the API returns results ordered by `Name` (ascending).

#### McpConnection create options

| Option | Type | Description |
| --- | --- | --- |
| `--name` | string, required | Name the operator gave the app, for example HubSpot. Also the prefix of the app's tool names in agent runs. |
| `--description` | string | What agents should use the app for, written by the operator (for example Use it for leads and deals). Added to every tool description from this app. |
| `--server-url` | string, required | HTTPS address of the app's MCP server (Streamable HTTP). |
| `--catalogue-key` | string | Key of the curated catalogue entry the connection was made from, or empty for an app added by URL. |
| `--auth-type` | enum, required | How Nexudus signs in to the app: OAuth (a sign-in through the app), ApiKey (sent as a bearer token), Header (a secret in the named header) or None. |
| `--header-name` | string | Header that carries the secret when AuthType is Header, for example X-API-Key. |
| `--o-auth-client-id` | string | OAuth client id: pasted by the operator, issued by the app's dynamic client registration, or Nexudus's client metadata document URL. |
| `--shared-with-network` | bool | Whether agents at the other locations of this location's network may use the app's tools. Only this location changes, signs in to or removes it. |

#### McpConnection update options

| Option | Type | Description |
| --- | --- | --- |
| `--name` | string | Name the operator gave the app, for example HubSpot. Also the prefix of the app's tool names in agent runs. |
| `--description` | string | What agents should use the app for, written by the operator (for example Use it for leads and deals). Added to every tool description from this app. |
| `--server-url` | string | HTTPS address of the app's MCP server (Streamable HTTP). |
| `--catalogue-key` | string | Key of the curated catalogue entry the connection was made from, or empty for an app added by URL. |
| `--auth-type` | enum | How Nexudus signs in to the app: OAuth (a sign-in through the app), ApiKey (sent as a bearer token), Header (a secret in the named header) or None. |
| `--header-name` | string | Header that carries the secret when AuthType is Header, for example X-API-Key. |
| `--o-auth-client-id` | string | OAuth client id: pasted by the operator, issued by the app's dynamic client registration, or Nexudus's client metadata document URL. |
| `--shared-with-network` | bool | Whether agents at the other locations of this location's network may use the app's tools. Only this location changes, signs in to or removes it. |

#### McpConnection PII fields

In non-interactive mode, these fields are tokenized in output. You can pass those tokens back into create/update options and the CLI resolves them before sending API requests.

| Option | Category | Token example |
| --- | --- | --- |
| `--connected-by-user-full-name` | `NAME` | `«PII:NAME:a3f2b1c9»` |

Example:

`nexudus mcpconnections update <id> --connected-by-user-full-name "«PII:NAME:a3f2b1c9»" --agent`

#### McpConnection enum values

| Option | Valid values |
| ------ | ------------ |
| `--auth-type` | `1` OAuth, `2` ApiKey, `3` Header, `4` None |

<!-- END:GENERATED entity=McpConnections -->
