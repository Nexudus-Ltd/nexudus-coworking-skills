# AiAgentMemories

<!-- BEGIN:GENERATED entity=AiAgentMemories -->

Something an AI agent remembers between runs: a Note (a named fact it keeps for its next runs) or a Mark (a label it put on a record it dealt with, for example reminded on a CoworkerInvoice, so later runs skip it). Memories unused for 90 days are removed.

AiAgentMemories support Search, Get, Create, Update, Delete.

| Command | Description |
| --- | --- |
| `nexudus aiagentmemories list --agent` | List all aiagentmemories |
| `nexudus aiagentmemories list --id <id> --agent` | Filter by single ID |
| `nexudus aiagentmemories list --id <id1> --id <id2> --agent` | Filter by multiple IDs |
| `nexudus aiagentmemories list --unique-id <guid> --agent` | Filter by UniqueId (GUID) |
| `nexudus aiagentmemories list --agent-id <value> --agent-name <value> --agent` | Filter aiagentmemories by properties |
| `nexudus aiagentmemories list --page-number 2 --page-size 10 --agent` | Paginated list |
| `nexudus aiagentmemories list --order-by <property> --dir 0 --agent` | Sort results (0=asc, 1=desc) |
| `nexudus aiagentmemories get <id> --agent` | Get single aiagentmemory |
| `nexudus aiagentmemories create  --agent` | Create aiagentmemory |
| `nexudus aiagentmemories update <id> --name "New Name" --agent` | Update aiagentmemory |
| `nexudus aiagentmemories delete <id> --yes --agent` | Delete aiagentmemory (no prompt) |

#### AiAgentMemory list filter options

| Option | Type | Description |
| --- | --- | --- |
| `--agent-id` | long | The agent the memory belongs to. |
| `--agent-name` | string | Display value for Agent.Name. |
| `--kind` | enum | Note (a fact the agent keeps for its next runs) or Mark (a label the agent put on a record it dealt with). |
| `--name` | string | A note's name, or a mark's label (for example reminded). |
| `--value` | string | A note's text. Empty for a mark. |
| `--record-type` | string | The record type a mark is on, for example CoworkerInvoice. Empty for a note. |
| `--record-id` | int | ID of the record a mark is on. Empty for a note. |
| `--from-record-id` | range | |
| `--to-record-id` | range | |
| `--marked-on` | DateTime | UTC time a mark was last set. Empty for a note. |
| `--from-marked-on` | range | |
| `--to-marked-on` | range | |
| `--run-id` | int | ID of the agent run that last wrote it. |
| `--from-run-id` | range | |
| `--to-run-id` | range | |
| `--last-used-on` | DateTime | UTC time a run was last shown the note, or a memory tool last returned the mark. Removed 90 days after it. |
| `--from-last-used-on` | range | |
| `--to-last-used-on` | range | |
| `--from-created-on` | range | |
| `--to-created-on` | range | |
| `--from-updated-on` | range | |
| `--to-updated-on` | range | |

#### AiAgentMemory sorting

| Option | Description |
| --- | --- |
| `--order-by <property>` | Property name to sort by |
| `--dir <0\|1>` | Sort direction: 0 = ascending, 1 = descending |

Default sort: `Id` ascending. If no `--order-by` is specified, the API returns results ordered by `Id` (ascending).

#### AiAgentMemory create options

| Option | Type | Description |
| --- | --- | --- |

#### AiAgentMemory update options

| Option | Type | Description |
| --- | --- | --- |

<!-- END:GENERATED entity=AiAgentMemories -->
