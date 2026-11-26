# AiAgentConnections

<!-- BEGIN:GENERATED entity=AiAgentConnections -->

Links an AI agent to a connected app (McpConnection) it may use, with the agent's choice per tool of that app: off, ask first or allow.

AiAgentConnections support Search, Get, Create, Update, Delete.

| Command | Description |
| --- | --- |
| `nexudus aiagentconnections list --agent` | List all aiagentconnections |
| `nexudus aiagentconnections list --id <id> --agent` | Filter by single ID |
| `nexudus aiagentconnections list --id <id1> --id <id2> --agent` | Filter by multiple IDs |
| `nexudus aiagentconnections list --unique-id <guid> --agent` | Filter by UniqueId (GUID) |
| `nexudus aiagentconnections list --agent-id <value> --agent-name <value> --agent` | Filter aiagentconnections by properties |
| `nexudus aiagentconnections list --page-number 2 --page-size 10 --agent` | Paginated list |
| `nexudus aiagentconnections list --order-by <property> --dir 0 --agent` | Sort results (0=asc, 1=desc) |
| `nexudus aiagentconnections get <id> --agent` | Get single aiagentconnection |
| `nexudus aiagentconnections create  --agent` | Create aiagentconnection |
| `nexudus aiagentconnections update <id> --name "New Name" --agent` | Update aiagentconnection |
| `nexudus aiagentconnections delete <id> --yes --agent` | Delete aiagentconnection (no prompt) |

#### AiAgentConnection list filter options

| Option | Type | Description |
| --- | --- | --- |
| `--agent-id` | long | The agent that uses the app. |
| `--agent-name` | string | Display value for Agent.Name. |
| `--connection-id` | long | The connected app the agent uses. |
| `--connection-name` | string | Display value for Connection.Name. |
| `--from-created-on` | range | |
| `--to-created-on` | range | |
| `--from-updated-on` | range | |
| `--to-updated-on` | range | |

#### AiAgentConnection sorting

| Option | Description |
| --- | --- |
| `--order-by <property>` | Property name to sort by |
| `--dir <0\|1>` | Sort direction: 0 = ascending, 1 = descending |

Default sort: `Id` ascending. If no `--order-by` is specified, the API returns results ordered by `Id` (ascending).

#### AiAgentConnection create options

| Option | Type | Description |
| --- | --- | --- |

#### AiAgentConnection update options

| Option | Type | Description |
| --- | --- | --- |

<!-- END:GENERATED entity=AiAgentConnections -->
