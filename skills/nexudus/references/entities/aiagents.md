# AiAgents

<!-- BEGIN:GENERATED entity=AiAgents -->

An AI agent is an assistant a location sets up to do a job on its own: it runs from triggers in a hidden workflow, follows the operator's Instructions, acts as its own service user in the locations and areas it is given, and asks in the Inbox before doing anything its trust settings don't allow. Daily run, step and monthly spend limits cap what it can do; Nexudus pauses it when a limit is hit. Agents are saved off (Enabled false).

AiAgents support Search, Get, Create, Update, Delete.

| Command | Description |
| --- | --- |
| `nexudus aiagents list --agent` | List all aiagents |
| `nexudus aiagents list --id <id> --agent` | Filter by single ID |
| `nexudus aiagents list --id <id1> --id <id2> --agent` | Filter by multiple IDs |
| `nexudus aiagents list --unique-id <guid> --agent` | Filter by UniqueId (GUID) |
| `nexudus aiagents list --business-id <value> --business-name <value> --agent` | Filter aiagents by properties |
| `nexudus aiagents list --page-number 2 --page-size 10 --agent` | Paginated list |
| `nexudus aiagents list --order-by <property> --dir 0 --agent` | Sort results (0=asc, 1=desc) |
| `nexudus aiagents get <id> --agent` | Get single aiagent |
| `nexudus aiagents create --name <value> --max-runs-per-day <value> --max-steps-per-run <value> --agent` | Create aiagent |
| `nexudus aiagents update <id> --name "New Name" --agent` | Update aiagent |
| `nexudus aiagents delete <id> --yes --agent` | Delete aiagent (no prompt) |

#### AiAgent list filter options

| Option | Type | Description |
| --- | --- | --- |
| `--business-id` | long | ID of the location that owns the agent. |
| `--business-name` | string | Display value for Business.Name. |
| `--name` | string | The agent's name, shown on its runs, the audit trail and Inbox requests. |
| `--photo-file-name` | string | File name of the agent's picture, or empty for the default. |
| `--description` | string | A short line on what the agent is for. |
| `--instructions` | string | What the agent does each time it runs, in the operator's words. |
| `--enabled` | bool | Whether the agent's triggers start runs. Agents are saved off. |
| `--paused-reason` | string | Why Nexudus paused the agent (for example its daily run limit), or empty. |
| `--paused-on` | DateTime | UTC time Nexudus paused the agent. |
| `--from-paused-on` | range | |
| `--to-paused-on` | range | |
| `--service-user-id` | long | The user the agent acts as: not an admin, linked only to the agent's locations, with roles from its areas. |
| `--service-user-full-name` | string | Display value for ServiceUser.FullName. |
| `--workflow-id` | long | The hidden workflow that holds the agent's triggers (SourceType Agent). |
| `--workflow-name` | string | Display value for Workflow.Name. |
| `--all-locations` | bool | Whether the agent works in every location of the owner's network. |
| `--max-runs-per-day` | int | Most runs a day; once reached, later runs are skipped until the next day. |
| `--from-max-runs-per-day` | range | |
| `--to-max-runs-per-day` | range | |
| `--max-steps-per-run` | int | Most model steps in one run (up to 25). |
| `--from-max-steps-per-run` | range | |
| `--to-max-steps-per-run` | range | |
| `--monthly-spend-cap-usd` | decimal | Optional most AI spend a month for this agent, in US dollars. |
| `--from-monthly-spend-cap-usd` | range | |
| `--to-monthly-spend-cap-usd` | range | |
| `--template-key` | string | Key of the suggested agent this one started from, or empty. |
| `--created-by-user-id` | long | Admin who created the agent. |
| `--created-by-user-full-name` | string | Display value for CreatedByUser.FullName. |
| `--last-run-on` | DateTime | UTC time the agent last ran. |
| `--from-last-run-on` | range | |
| `--to-last-run-on` | range | |
| `--last-run-status` | string | How the last run ended: completed, incomplete, failed or skipped. |
| `--from-created-on` | range | |
| `--to-created-on` | range | |
| `--from-updated-on` | range | |
| `--to-updated-on` | range | |

#### AiAgent sorting

| Option | Description |
| --- | --- |
| `--order-by <property>` | Property name to sort by |
| `--dir <0\|1>` | Sort direction: 0 = ascending, 1 = descending |

Default sort: `Name` ascending. If no `--order-by` is specified, the API returns results ordered by `Name` (ascending).

#### AiAgent create options

| Option | Type | Description |
| --- | --- | --- |
| `--name` | string, required | The agent's name, shown on its runs, the audit trail and Inbox requests. |
| `--photo-file-name` | string | File name of the agent's picture, or empty for the default. |
| `--description` | string | A short line on what the agent is for. |
| `--instructions` | string | What the agent does each time it runs, in the operator's words. |
| `--enabled` | bool | Whether the agent's triggers start runs. Agents are saved off. |
| `--all-locations` | bool | Whether the agent works in every location of the owner's network. |
| `--max-runs-per-day` | int, required | Most runs a day; once reached, later runs are skipped until the next day. |
| `--max-steps-per-run` | int, required | Most model steps in one run (up to 25). |
| `--monthly-spend-cap-usd` | decimal | Optional most AI spend a month for this agent, in US dollars. |
| `--template-key` | string | Key of the suggested agent this one started from, or empty. |

#### AiAgent update options

| Option | Type | Description |
| --- | --- | --- |
| `--name` | string | The agent's name, shown on its runs, the audit trail and Inbox requests. |
| `--photo-file-name` | string | File name of the agent's picture, or empty for the default. |
| `--description` | string | A short line on what the agent is for. |
| `--instructions` | string | What the agent does each time it runs, in the operator's words. |
| `--enabled` | bool | Whether the agent's triggers start runs. Agents are saved off. |
| `--all-locations` | bool | Whether the agent works in every location of the owner's network. |
| `--max-runs-per-day` | int | Most runs a day; once reached, later runs are skipped until the next day. |
| `--max-steps-per-run` | int | Most model steps in one run (up to 25). |
| `--monthly-spend-cap-usd` | decimal | Optional most AI spend a month for this agent, in US dollars. |
| `--template-key` | string | Key of the suggested agent this one started from, or empty. |

#### AiAgent PII fields

In non-interactive mode, these fields are tokenized in output. You can pass those tokens back into create/update options and the CLI resolves them before sending API requests.

| Option | Category | Token example |
| --- | --- | --- |
| `--service-user-full-name` | `NAME` | `«PII:NAME:a3f2b1c9»` |
| `--created-by-user-full-name` | `NAME` | `«PII:NAME:a3f2b1c9»` |

Example:

`nexudus aiagents update <id> --service-user-full-name "«PII:NAME:a3f2b1c9»" --agent`

<!-- END:GENERATED entity=AiAgents -->
