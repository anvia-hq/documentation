# Pipelines

Studio turns an Anvia pipeline into a runnable development surface. Register a pipeline once, then use the browser to inspect its graph, supply typed input, watch stages change state, read each stage's input and output, and rerun saved runs.

Studio does not replace the pipeline API. Build and type the workflow with `Pipeline`; use Studio to understand how that workflow behaves while you develop it.

![Studio pipeline inspector showing a branching pipeline graph](/images/studio/pipeline-graph.png)

## Register a pipeline

Pass built pipelines alongside any agents that Studio should expose:

```ts
import { Pipeline } from '@anvia/core/pipeline';
import { Studio } from '@anvia/studio';
import { z } from 'zod';
const ticketPipeline = new Pipeline({
    id: 'ticket-triage-pipeline',
    name: 'Ticket triage',
    description: 'Normalizes a ticket and prepares a routing decision.',
    metadata: { owner: 'support-operations' },
    inputSchema: z.string(),
})
    .step({
    id: 'normalize-ticket',
    name: 'Normalize ticket',
    run: ({ input: ticket }) => ticket.trim()
})
    .step({
    id: 'classify-priority',
    name: 'Classify priority',
    run: ({ input: ticket }) => ({
        ticket,
        priority: ticket.toLowerCase().includes('outage') ? 'high' : 'normal',
    })
});
new Studio([ticketPipeline]).start({ port: 4021 });

```

Open `http://localhost:4021/pipelines`; the compatibility path `/ui/pipelines` redirects there.
Pipelines appears in the sidebar once at least one pipeline is registered. Without one, the
capability is not served and `/pipelines` reports that the runtime does not expose pipelines.

You can register several pipelines, or mix pipelines and agents in the same target list:

```ts
new Studio([
  supportAgent,
  orderStatusPipeline,
  ticketRoutingPipeline,
]).start()
```

Use a stable, descriptive pipeline `id`. Studio uses it to address the pipeline, associate logs and runs, and locate the original input during replay.

## The Studio workflow

```text
Select pipeline
      ↓
Inspect graph and stage metadata
      ↓
Fill the schema-driven input editor
      ↓
Run and watch stage state
      ↓
Inspect output, per-stage payloads, logs, and history
      ↓
Change the implementation, load a saved input, or rerun a saved run
```

The inspector sidebar has three tabs. Selecting a node in the graph opens a stage inspector in place
of the tab panels until you close it.

| Tab | What it shows |
| --- | --- |
| **Run** | The typed input editor, the **Run** control (which becomes **Stop** while a run is active), the latest output or error, and the stage list. |
| **History** | Saved runs with their status, time, and duration, plus **Load input** and **Rerun**. |
| **Logs** | Ordered pipeline and stage lifecycle events. |

## Choose the next page

| Goal | Page |
| --- | --- |
| Understand the graph, stage details, and typed input rules | [Graph and inputs](/studio/pipelines/graph-and-inputs) |
| Inspect stage events, stage payloads, failures, persistence, and replay | [Runs, logs, and replay](/studio/pipelines/runs-logs-and-replay) |
| Learn how to construct typed pipelines | [Anvia SDK pipelines](/sdk/pipelines) |

Studio is most useful for a pipeline with meaningful stage names and descriptions. They become the labels and explanations in the inspector, so operational names such as `Load account` or `Draft response` are more useful than generic names such as `Step 2`. A `metadata.sampleInput` value becomes the editor's starting value and its **Reset sample** target.
