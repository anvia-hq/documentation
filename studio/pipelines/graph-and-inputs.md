# Graph and inputs

The pipeline graph answers two questions before you run anything: what stages exist, and how does data move between them? The Run tab then lets you exercise that graph with a value that matches the pipeline's input schema.

## Read the graph

Studio renders the value returned by `pipeline.graph()`. The graph describes workflow structure, not the values produced during a run.

```text
Input → Normalize ticket → Analyze ticket → Build decision → Output
                               ├─ classification
                               ├─ priority
                               └─ routing
```

A graph can contain these node kinds:

| Kind | Meaning |
| --- | --- |
| `input` | Entry point for the value submitted to the pipeline. |
| `step` | A synchronous or asynchronous TypeScript transform. |
| `pipeline` | A composed pipeline operation. |
| `parallel` | The parent stage that starts named branches together. |
| `route` | The parent stage that asks a typed `choice` decision and runs one named branch. |
| `branch` | One named operation inside a parallel or route stage. |
| `agent` | A prompt sent through an Anvia agent. |
| `extractor` | Model output parsed into a schema-defined value. |
| `decision` | Typed decision questions answered by a decision model. |
| `output` | The final value returned by the workflow. |

Edges show execution order. Edges from a route to its branches carry the option key as a label. Branch nodes expose their branch key and `branchOf`, which is `parallel` or `route`. During a run, only the selected route branch starts. See [Decisions and routing](/sdk/pipelines/decisions-and-routing).

The graph is generated from the current in-process pipeline definition. Restart Studio after changing the pipeline so the browser loads the new structure.

## Make nodes useful to operators

Add stage metadata when constructing the pipeline:

```ts
const pipeline = new Pipeline({
    id: 'ticket-triage',
    name: 'Ticket triage',
    description: 'Routes incoming support tickets.',
    metadata: { owner: 'support-operations' },
    inputSchema: z.string(),
})
    .step({
    id: 'normalize-ticket',
    name: 'Normalize ticket',
    description: 'Remove surrounding whitespace before classification.',
    metadata: { dataClass: 'support-ticket' },
    run: ({ input: text }) => text.trim()
});

```

Select a node in the graph to open the stage inspector in the sidebar. It takes the place of the
tabs until you close it, and it can show:

- the stage's ID, kind, and description;
- a branch key for a parallel or route branch;
- its full node path when it is nested;
- previous and next stage controls for walking the graph;
- the run status when that stage has started, completed, or failed;
- **Input**, **Output**, and **Error** cards holding the payloads recorded for that stage, each with
  **Pretty**/**JSON** and **Copy** controls.

The canvas overlay reports the stage count, whether the graph contains a parallel stage, and the
agent count. The stage count excludes the synthetic input and output nodes, so it matches what the
pipeline runs.

## Enter input with the schema-driven editor

Studio derives a JSON Schema from the pipeline's `inputSchema` and renders an editor for it, so the
form you fill in matches the shape that pipeline accepts.

| Pipeline input schema | Editor |
| --- | --- |
| Plain `z.string()` | A text field. Type `ORDER 11001` directly; Studio wraps it as the JSON string `"ORDER 11001"` for you. |
| `z.object({...})` | Named fields with a **Form** and **JSON** mode over the same value. |
| Any other shape | A single labelled field for that shape, without a mode switch. |

The editor starts from `metadata.sampleInput` when the pipeline declares one, and otherwise from the
schema's defaults, enum values, and required fields. After you edit, **Reset sample** restores that
starting value; while it is untouched the header shows `Sample loaded`.

For a typed object pipeline:

```ts
const pipeline = new Pipeline({
    inputSchema: z.object({
        ticket: z.string(),
        accountId: z.string(),
        urgent: z.boolean().default(false),
    }),
    id: 'account-ticket-triage',
    name: 'Account ticket triage',
})
    .step({
    id: "step-1",
    run: ({ input: input }) => (({ ticket, accountId, urgent }) => ({
        accountId,
        ticket: ticket.trim(),
        priority: urgent ? 'high' : 'normal',
    }))(input)
});

```

Enter the matching object:

```json
{
  "ticket": "Checkout is unavailable",
  "accountId": "acct_42",
  "urgent": true
}
```

Each editor mode still produces one JSON value, and the pipeline validates that value with its input
schema before the first stage runs. The two failure points are different:

1. **JSON** mode parses its text as JSON. Malformed JSON never starts a run.
2. The pipeline parses the submitted value with its input schema. A well-formed value of the wrong
   shape starts a run that ends in an error.

**Form** and plain-text modes keep the value well-formed, so a mistake there surfaces as a schema
failure on the run rather than a client-side parse error. Studio submits the value unchanged: an
object stays an object, and plain text becomes a string.

## Watch stage state

During a Studio run, stage lifecycle logs drive the status shown on graph nodes:

| Status | Meaning |
| --- | --- |
| `running` | Studio received the stage's `stage_started` event. |
| `completed` | The stage returned and reported its duration. |
| `failed` | The stage threw or rejected and reported an error. |

Statuses belong to the active run, or to the saved run you are inspecting, and are not a permanent
overlay of an unrelated run. Input validation happens before a named stage, so a schema failure
produces a failed run without marking one of the workflow stages as failed. The stage inspector's
**Input** and **Output** cards come from the run record, so they appear once the run record loads
rather than from the live event stream.

Continue with [Runs, logs, and replay](/studio/pipelines/runs-logs-and-replay) to inspect the evidence created by each execution.
