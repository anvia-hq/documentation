# Tools

The Tools view is a development inventory of the tools available to each Studio agent. It brings static tools, dynamically indexed tools, and MCP-backed tools into one list, then lets you inspect the selected tool's input contract and invoke it without a model request.

Open `http://localhost:4021/tools` when Studio is running on port `4021`; the compatibility path
`/ui/tools` redirects there.

![Studio tool inspector showing a selected tool and its argument form](/images/studio/tools-inspector.png)

## What Studio discovers

Studio reads tool definitions from the registered agent. The tool rail lists the name and
description of every definition, with the MCP server name prefixed when the tool has one, and a
shield icon when it declares an approval policy. Selecting a row opens that tool's schema editor and
runner; there is no separate **Use** button.

| Origin | How the tool reached the agent | Shown in Studio |
| --- | --- | --- |
| Static | Added directly with the `tools` option. | `Static tool` in the runner header |
| Dynamic | Stored in a `ToolIndex` passed through the agent's `tools` option. | `Dynamic tool` in the runner header |
| MCP | Imported from a connected MCP server and carrying that server's provenance. | `MCP · <server>` in the runner header |

MCP is provenance layered on top of registration. An MCP tool can be part of the agent's static tools while Studio presents its more useful server origin instead of a generic static label.

Dynamic tools shown here are the definitions available in the registered tool index. During an agent prompt, retrieval still decides which dynamic definitions to send to the model for that request.

## A tool that is easy to inspect

Clear names, descriptions, and schema descriptions make both the model contract and the Studio UI easier to understand:

```ts
import { createTool } from '@anvia/core/tool'
import { z } from 'zod'

const getTicket = createTool({
  name: 'get_ticket',
  description: 'Read a support ticket from local application state.',
  inputSchema: z.object({
    id: z.string().describe('Ticket ID, for example TICKET-1001.'),
  }),
  outputSchema: z.object({
    id: z.string(),
    status: z.enum(['waiting_on_engineering', 'monitoring']),
    priority: z.enum(['high', 'medium']),
  }),
  handler: ({ id }) => loadTicket(id),
})
```

Register it on an agent and start Studio:

```ts
const agent = new Agent({
  id: 'support-inspector',
  model: model,
  name: 'Support inspector',
  tools: [getTicket],
})

new Studio([agent]).start({ port: 4021 })
```

The rail will show `get_ticket` as a static tool with one input field. Selecting its row opens it in
the runner.

## Understand the registry

When several agents are registered, the page header holds the agent selector. The rail's origin
chips update for that agent and double as filters:

- **All** is the number of definitions in the current registry;
- **Static** and **Dynamic** describe registration source;
- **MCP** counts definitions with MCP server provenance;
- **Approval** counts tools that declare an approval policy.

`Filter tools…` narrows the rail by name, description, or MCP server name; the chips only appear once
the registry holds more than one origin, and a chip with no matching tools is omitted.

A dynamic definition is hidden when a static tool already has the same name; otherwise definitions
are de-duplicated per source and name. Studio lists static definitions before dynamic definitions and
sorts names within each group.

## Inspection versus execution

The Tools view supports two related but separate jobs:

1. Inspect the contract the agent and model see.
2. Invoke the handler directly with test arguments.

Direct invocation is deliberately lower-level than a Chat run. It does not ask the model to choose
the tool, and it does not create an agent turn. Most importantly, the tool runner is not an approval
workflow: selecting **Run** calls the handler immediately, even when the tool declares an approval
policy.

Use the following pages for the details:

| Goal | Page |
| --- | --- |
| Understand fields, generated controls, and input/output validation | [Inspect schemas](/studio/tools/inspect-schemas) |
| Exercise a handler and read results or failures | [Run tools directly](/studio/tools/run-tools-directly) |
| Understand approval metadata and the Chat boundary | [Approval behavior](/studio/tools/approval-behavior) |

For production tool design, authorization, and middleware, continue to the [Anvia SDK Tools documentation](/sdk/tools).
