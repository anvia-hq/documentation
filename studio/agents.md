# Agents

The Agents view is the registry for every agent attached to the current Studio process. Use it to confirm that Studio loaded the expected agent and to review its model, runtime composition, and enabled capabilities before starting a Chat run.

Open `http://localhost:4021/agents` when Studio is running on port `4021`; the compatibility path
`/ui/agents` redirects there.

## Register agents with Studio

Pass one or more agents to `Studio`:

```ts
import { Agent } from '@anvia/core/agent'
import { OpenAIClient } from '@anvia/openai'
import { Studio } from '@anvia/studio'

const client = new OpenAIClient({
  apiKey: process.env.OPENAI_API_KEY!,
})

const supportAgent = new Agent({
  id: 'support-operations',
  model: client.completionModel({
      modelId: 'gpt-5.6-luna',
      api: "responses"
  }),
  name: 'Support operations',
  description: 'Looks up tickets and prepares support actions.',
  maxTurns: 4,
})

new Studio([supportAgent]).start({ port: 4021 })
```

Each agent gets its own card, labelled with its name and, below it, its stable `id`, plus its
description when provided. Registering several agents adds them to the same Studio workspace, and
each card carries a **Chat** action that opens the conversation for that agent, selecting it first
when another agent is active. Tools, MCPs, Knowledge, and Memory show their own selector in the page
header and share the same selection, so switching there does not change the card grid.

## Read the runtime summary

Studio asks the running server for a summary of each registered agent. The summary describes configuration, not the outcome of a particular run.

| Fact | What Studio reports |
| --- | --- |
| Model | A readable provider/model identity when the model exposes one, otherwise `Not reported`. |
| Tools | Registered static and dynamic tools. |
| MCP tools | The subset of registered tools carrying MCP server provenance; omitted when there are none. |
| Context | Static context plus dynamic context registrations. |
| Observers | Observers attached to the agent. |
| Quick prompts | The number of quick prompts configured for that agent. |
| Max turns | The configured default maximum number of turns, when set. |
| Features | `Memory`, `Lifecycle`, and `Output schema` when the agent has them, otherwise `None`. |

The counts are intentionally compact. For example, **Context 3** means the agent has three static and
dynamic context registrations in total; it does not mean that all three were retrieved for the latest
prompt.

Likewise, an MCP tools count is provenance, not an additional tool collection. MCP tools participate
in the agent's registered tools and are identified separately so you can see which capabilities come
from connected servers.

## What the view does not show

The Agents view is an inventory surface. It does not expose full instructions, context documents, memory records, tool arguments, or previous responses.

Use the more focused Studio views for those questions:

- [Tools](/studio/tools) shows tool definitions, origins, schemas, and approval metadata.
- [Chat](/studio/playground) runs the agent and streams its tool activity.
- [Pipelines](/studio/pipelines) inspects registered workflows rather than agents.

If a card says **Runtime summary unavailable.** or **Loading runtime summary…**, the browser could not
load that agent's runtime endpoint, or has not finished. Confirm that the Studio process is still
running and that the agent remains registered under the displayed ID.

## Interpret capabilities carefully

A **Features** entry tells you that the agent is configured to use that facility. It is not a health
check for an external provider, database, MCP server, or vector store. Run a representative
prompt — or invoke a safe tool directly — to verify behavior against real dependencies.

Continue to [Tools](/studio/tools) to inspect the capabilities behind the tool count.
