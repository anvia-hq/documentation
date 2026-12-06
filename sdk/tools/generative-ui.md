# Generative UI

A generative UI tool renders a React component for a tool call instead of plain text. Your
application owns the components; the model only fills in schema-validated props. No new stream part
is added: the component is a view of the existing `tool` message part, so persistence, replay,
approval, and resume keep working exactly as they do for text tools.

Two levels are supported:

- **Tool to component.** One tool per component, declared with `defineUITool` and rendered with
  `createToolUIRenderer`.
- **Composed layout.** One `compose_ui` tool in which the model arranges layout primitives
  (`stack`, `grid`, `card`, `text`) and your own registered components into a flat,
  ID-referenced tree.

`@anvia/core/ui` and `@anvia/react/ui` are experimental. They shipped in `@anvia/core` 1.27.0 and
`@anvia/react` 1.5.0.

```text
model tool call → validated input → tool part (input-available → output-available)
                                          ↓
                            createToolUIRenderer: safeParse input, then output
                                          ↓
                               your component (or a starter component)
```

The client validates again because `part.input` can hold raw model JSON before the server's
validation result reaches it, and an errored part can carry input that never validated.

## 1. Declare the tool

A declaration is plain data: no handler and no React, so the same file can be imported by the
server bundle and the browser bundle.

```ts
// app/ui-tools.ts
import { defineUITool } from '@anvia/core/ui'
import { z } from 'zod'

// Display-only: the data travels in the input.
export const showProfile = defineUITool({
  name: 'show_profile',
  description: 'Show a customer profile card.',
  inputSchema: z.object({
    name: z.string().min(1),
    plan: z.enum(['free', 'team', 'enterprise']),
  }),
})

// Data-backed: the handler fetches, the schema validates the result.
export const getRevenue = defineUITool({
  name: 'get_revenue',
  description: 'Fetch quarterly revenue for a year and display it.',
  inputSchema: z.object({ year: z.number().int() }),
  outputSchema: z.object({ year: z.number().int(), totalUsd: z.number() }),
})
```

| Option | Requirement | Effect |
| --- | --- | --- |
| `name` | Required, nonblank | Model-facing tool name, inferred as a string literal type. |
| `description` | Required, nonblank | Model-facing description. |
| `inputSchema` | Required | Props the model supplies. The renderer validates them before rendering. |
| `outputSchema` | Optional | Result the server returns. Declaring it makes the tool data-backed. |
| `examples` | Optional, non-empty | Sample inputs rendered into the model-facing tool description. |
| `requiresApproval` | Optional | Same contract as `createTool`; the runtime tool may override it. |

`defineUITool` freezes the declaration and throws a `TypeError` for a blank `name` or
`description`. The resulting `UIToolDefinition` carries the `name`, `inputSchema`, and
`outputSchema` types used by both `createUITool` and `createToolUIRenderer`.

### Display-only or data-backed

- **Display-only.** Omit `outputSchema`. The model puts the data in the tool input, and
  `createUITool` supplies a handler that returns `DEFAULT_UI_TOOL_ACKNOWLEDGEMENT`, the steering text
  "Rendered to the user. Do not repeat the full data in text; summarize only key takeaways if
  needed.", so the model does not narrate the chart verbatim.
- **Data-backed.** Declare `outputSchema`. Your handler fetches the data, and the client renders
  from validated `output` once `output-available` arrives, so the model never re-emits fetched data
  as tool input.

## 2. Create the runtime tool

```ts
// app/agent.ts
import { Agent } from '@anvia/core/agent'
import { createUITool, defineUITool, showChart } from '@anvia/core/ui'
import { z } from 'zod'

// `showChart` is the ready-made `show_chart` declaration exported by @anvia/core/ui.
export const chartTool = createUITool(showChart)

// The data-backed declaration from app/ui-tools.ts, repeated so this file stands alone.
export const revenueTool = createUITool(
  defineUITool({
    name: 'get_revenue',
    description: 'Fetch quarterly revenue for a year and display it.',
    inputSchema: z.object({ year: z.number().int() }),
    outputSchema: z.object({ year: z.number().int(), totalUsd: z.number() }),
  }),
  {
    handler: ({ year }) => ({ year, totalUsd: 1_250_000 }),
  },
)

export const agent = new Agent({
  id: 'revenue-report',
  model,
  instructions: 'Present revenue with the chart and revenue tools.',
  maxTurns: 3,
  tools: [chartTool, revenueTool],
})
```

`model` and the revenue lookup are application-owned. A display-only declaration needs no options:
`createUITool(showProfile)` would use the default acknowledgement handler. `createUITool` delegates
to `createTool`, so middleware, toolkits, timeouts, hooks, observers, and `requiresApproval` behave
as they do for any other tool; see [tool approval](/sdk/tools/security).

Creation fails with a `TypeError` when:

- a data-backed declaration (one with `outputSchema`) is created without a `handler`;
- `requiresResponse: true` is combined with a `handler` or with `requiresApproval`.

When you pass `options.requiresApproval`, it replaces the declaration's value instead of combining
with it.

Attach UI tools only to agents that serve a client able to render them. On headless, CLI, or
chat-only channels, omit them so the model answers in text.

## 3. Render the tool part

```tsx
// app/render-tool-ui.tsx
import { showChart } from '@anvia/core/ui'
import { createToolUIRenderer, UIChart } from '@anvia/react/ui'
import { getRevenue } from './ui-tools'

export const renderToolUI = createToolUIRenderer([showChart, getRevenue], {
  show_chart: (state) => {
    if (state.status !== 'ready' && state.status !== 'complete') return null

    return (
      <UIChart
        kind={state.input.kind}
        labels={state.input.labels}
        series={state.input.series}
        title={state.input.title}
      />
    )
  },
  get_revenue: (state) => {
    if (state.status !== 'complete') return null

    return <p>{`${state.output.year}: $${state.output.totalUsd.toLocaleString()}`}</p>
  },
})
```

Mount the result on the tool part. Returning `null` lets the application fall back to its own
default tool display:

```tsx
import { MessagePrimitive } from '@anvia/react'
import { renderToolUI } from './render-tool-ui'

<MessagePrimitive.Tool>
  {(part) => renderToolUI(part) ?? <pre>{part.toolName}</pre>}
</MessagePrimitive.Tool>
```

`createToolUIRenderer(declarations, renderers)` returns a `ToolUIRenderFn`,
`(part: UIToolMessagePart) => ReactNode`. Each step receives a discriminated `ToolUIState` with the
validated data plus the underlying `part`:

| `status` | When | Available fields |
| --- | --- | --- |
| `streaming` | Input JSON is still arriving; no partial parsing exists. | `input` as the raw JSON string, `part` |
| `ready` | Input validated, no output yet. | `input`, `part` |
| `complete` | Output available. Validated against `outputSchema` when one is declared. | `input`, `output`, `part` |
| `error` | The call failed. | `input` when it validated, `rawInput`, `error`, `part` |
| `invalid` | Payload failed validation; `phase` is `'input'` or `'output'`. | `error`, `phase`, and the validated side of the payload |

Renderer construction is checked: a duplicate declaration or a declaration without a renderer
throws a `TypeError` at creation. At render time an undeclared tool name returns `null`, and an
invalid payload becomes an `invalid` state instead of a React crash. Split renderers across feature
modules with `composeToolUIRenderers(...renderers)`, which returns the first non-null result.

## Starter components

`@anvia/react/ui` ships presentational components with no charting or table dependency. They carry
default inline styles and stable data attributes, and accept `className` and `style` for overrides.

| Component | Props | Renders |
| --- | --- | --- |
| `UIChart` | `kind: 'line' \| 'bar'`, `title`, `labels?`, `series: { label, values }[]` | Inline SVG figure with a title caption, axis labels, and a legend |
| `UITable` | `title?`, `columns: { key, label }[]`, `rows` | Table with a caption, a `No rows` empty state, and `—` for null cells |
| `UIStack` | `direction?: 'vertical' \| 'horizontal'`, `gap?: 'sm' \| 'md' \| 'lg'` | Flex container; vertical and `md` by default |
| `UIGrid` | `columns?: 1 \| 2 \| 3 \| 4`, `gap?` | CSS grid; two columns and `md` by default |
| `UICard` | `title?`, `subtitle?` | Bordered section with an optional header and a body |
| `UIText` | `text`, `variant?: 'body' \| 'heading' \| 'muted'` | Paragraph, or an `h2` for `heading` |

Two presets remove the need for a local declaration file. `showChart` declares `show_chart` with
`kind` (`line` or `bar`), `title`, optional `labels`, and `series`; `showTable` declares `show_table`
with `title?`, `columns`, and `rows`. Both are display-only, so `createUITool(showChart)` needs no
handler, and `ShowChartInput` and `ShowTableInput` are their input types.

```ts
import { createUITool, showChart, showTable } from '@anvia/core/ui'

const tools = [createUITool(showChart), createUITool(showTable)]
```

`@anvia/extensions` packages the same two tools as a ready-made `ui()` toolkit — `import { ui } from
'@anvia/extensions/tools'` — with default instructions that discourage restating rendered data in
text. `@anvia/extensions` is pre-1.0.

Chart series colors come from `--anvia-chart-1` … `--anvia-chart-5` with fallbacks, so a theme can
restyle them without replacing the component. See [components and theming](/packages/react/components-and-theming).

## Compose a layout

`defineComposeUITool` declares one `compose_ui` tool whose input is a flat node list:

```ts
import type { ComposedUIInput } from '@anvia/core/ui'

const tree: ComposedUIInput = {
  rootId: 'root',
  nodes: [
    { id: 'root', kind: 'stack', direction: 'vertical', childIds: ['title', 'metrics'] },
    { id: 'title', kind: 'text', text: 'Weekly revenue', variant: 'heading' },
    { id: 'metrics', kind: 'grid', columns: 2, childIds: ['metric-mrr', 'metric-churn'] },
    { id: 'metric-mrr', kind: 'metric', props: { label: 'MRR', value: 42000 } },
    { id: 'metric-churn', kind: 'metric', props: { label: 'Churn', value: 1.8 } },
  ],
}
```

Flat nodes with child IDs survive provider strict-mode schema rules and are easier to validate than
a recursive tree.

| Node kind | Fields |
| --- | --- |
| `stack` | `childIds`, `direction?` (`vertical` by default), `gap?` |
| `grid` | `childIds`, `columns?` (1–4), `gap?` |
| `card` | `childIds`, `title?`, `subtitle?` |
| `text` | `text`, `variant?` (`body`, `heading`, `muted`) |
| your components | `props`, validated against that component's `inputSchema` |

Register components with `components: [{ name, inputSchema }]`. `stack`, `grid`, `card`, and `text`
are reserved names, and component names must be unique; both violations throw a `TypeError` at
declaration time.

```ts
// app/compose.ts
import { createComposeUITool, defineComposeUITool } from '@anvia/core/ui'
import { z } from 'zod'

export const metricSchema = z.object({ label: z.string().min(1), value: z.number() })

export const composeUI = defineComposeUITool({
  components: [{ name: 'metric', inputSchema: metricSchema }],
  maxDepth: 6,
  maxNodes: 40,
})

export const composeTool = createComposeUITool(composeUI)
```

Defaults are the tool name `compose_ui`, `DEFAULT_COMPOSE_UI_MAX_DEPTH` (6), and
`DEFAULT_COMPOSE_UI_MAX_NODES` (40); `description` defaults to a line that states both caps.

The generated input schema enforces them plus structural rules: at least one node, no duplicate
IDs, a `rootId` that matches a node, no cycles, no node referenced twice, and the depth and
node-count caps. `validateComposedUITree(input, { maxDepth?, maxNodes? })` applies the same checks
outside a tool call and returns an error message or `undefined`.

Render it with `createComposedUIRenderer`, which maps component node kinds to your components and
everything else to the layout primitives:

```tsx
import { createComposedUIRenderer } from '@anvia/react/ui'
import { composeUI, metricSchema } from './compose'
import { MetricCard } from './metric-card'

export const renderComposedUI = createComposedUIRenderer(
  composeUI,
  [{ name: 'metric', inputSchema: metricSchema }],
  { metric: (props) => <MetricCard {...props} /> },
)
```

Compose the result with the per-tool renderer:
`composeToolUIRenderers(renderToolUI, renderComposedUI)`. A missing or duplicate component renderer
throws at creation. While input streams, the renderer calls `options.loading()` and otherwise
renders an empty `data-ui-component="compose-loading"` element; on a failed call or an invalid
payload it calls `options.error(message)`, or renders a `role="alert"` element. A node kind with no
registered renderer renders nothing instead of throwing.

`createComposedUIRenderer` hands `options.maxDepth` to `ComposedUITree` and leaves it unbounded when
omitted, because the tool schema already enforces the caps. `ComposedUITree` is also exported for
applications that hold a validated tree themselves: `ComposedUITree({ tree, components, maxDepth })`
takes the tree, a record of component renderers keyed by node kind, and a depth guard that defaults
to 6.

## Collect input mid-run

Interactive widgets suspend the tool call and resume the same turn with a value the user supplied:

```ts
// app/ui-tools.ts
import { defineUITool } from '@anvia/core/ui'
import { z } from 'zod'

export const collectPlan = defineUITool({
  name: 'collect_plan',
  description: 'Ask the user which plan fits and collect an optional note.',
  inputSchema: z.object({ choices: z.array(z.string().min(1)).min(2) }),
  outputSchema: z.object({ choice: z.string().min(1), note: z.string().optional() }),
})
```

```ts
// app/agent.ts
import { Agent } from '@anvia/core/agent'
import { createUITool } from '@anvia/core/ui'
import { collectPlan } from './ui-tools'

export const planTool = createUITool(collectPlan, { requiresResponse: true })
export const agent = new Agent({ id: 'onboarding', model, tools: [planTool] })
```

With `requiresResponse: true`, `generate()` returns `type: 'interaction'` with
`interaction.type === 'tool-response'` and the validated args as `interaction.input`; no handler
runs. Resume with the user's output:

```ts
// `agent` registers planTool, as in the previous sections.
const outcome = await agent.generate({ prompt: 'Which plan fits my team?' })

if (outcome.type === 'interaction' && outcome.interaction.type === 'tool-response') {
  const resumed = await agent.resume(outcome.continuation, {
    type: 'tool-response',
    output: { choice: 'team', note: 'Four seats' },
  })

  if (resumed.type === 'response') console.log(resumed.output)
}
```

Core validates the submitted output with the tool's `parseOutput` (the declared `outputSchema`, or
`z.string()` when the declaration omits one), records a `tool-response-response` tool message part,
and continues the run from that tool result. A non-string submission to a declaration without
`outputSchema` fails validation, so declare `outputSchema` whenever the value is structured.

In the browser, `chat.interactions.pending`, `useHumanInput().responses`, and
`chat.respondToInteraction({ interactionId, response })` carry the same flow, and `chat.status` is
`waiting` while the run is suspended. `HumanInputPrimitive.Panel` and `HumanInputPrimitive.Status`
only cover approvals and questions, so a pending tool response is neither rendered nor counted
there; render your own collection from `responses.pending`:

```tsx
import type { JsonValue } from '@anvia/core/completion'
import { useChatContext, useHumanInput } from '@anvia/react'
import { collectPlan } from './ui-tools'
import { PlanForm } from './plan-form'

export function PendingPlanForms() {
  const chat = useChatContext()
  const { responses } = useHumanInput()

  return (
    <>
      {responses.pending.map((item) => {
        const parsed = collectPlan.inputSchema.safeParse(item.request.input)
        if (!parsed.success) return null

        return (
          <PlanForm
            key={item.request.id}
            choices={parsed.data.choices}
            onSubmit={(output: JsonValue) =>
              void chat.respondToInteraction({
                interactionId: item.request.id,
                response: { type: 'tool-response', output },
              })}
          />
        )
      })}
    </>
  )
}
```

The server authorizes the responder and owns the continuation, as with every interaction; see
[interactions and continuations](/sdk/agents/interactions). A response whose output does not match
`outputSchema` fails the resume, so validate the submitted value in the form as well and surface the
error to the person instead of retrying blindly.

## Entry points

`@anvia/core/ui` is imported by the shared declaration file and the server:

- Value exports: `defineUITool`, `createUITool`, `DEFAULT_UI_TOOL_ACKNOWLEDGEMENT`,
  `defineComposeUITool`, `createComposeUITool`, `validateComposedUITree`,
  `DEFAULT_COMPOSE_UI_MAX_DEPTH`, `DEFAULT_COMPOSE_UI_MAX_NODES`, `showChart`, `showTable`.
- Type exports: `UIToolDefinition`, `DefineUIToolOptions`, `CreateDisplayUIToolOptions`,
  `CreateDataUIToolOptions`, `ComposedUIInput`, `ComposedUINode`, `ComposedLayoutNode`,
  `ComposedStackNode`, `ComposedGridNode`, `ComposedCardNode`, `ComposedTextNode`,
  `ComposedComponentNode`, `ComposedUIToolComponent`, `ComposedLayoutGap`,
  `DefineComposeUIToolOptions`, `ValidateComposedUIOptions`, `ShowChartInput`, `ShowTableInput`.

`@anvia/react/ui` is imported by the browser and is also exported from the `@anvia/react` root. Its
exports are listed in the [`@anvia/react/ui` primitives reference](/packages/react/primitives-api-reference).

## Failure modes

| Symptom | Cause |
| --- | --- |
| `TypeError` at creation: missing handler | A declaration with `outputSchema` was created without a `handler` or `requiresResponse: true`. |
| `TypeError` at creation: duplicate or missing renderer | `createToolUIRenderer` declarations and renderers disagree. |
| Renderer returns `null` | The part's tool name is not in the declarations, or your renderer chose to fall through. |
| `invalid` state | Input or output did not match its schema; the checks use `safeParse`, so the transcript keeps rendering. |
| `TypeError` on resume: no longer a response tool | The resumed agent does not register the same tool name with `requiresResponse: true`. |
| Resume fails with a validation error | The submitted output did not satisfy `parseOutput` (the declared `outputSchema`, or `z.string()`). |

## Application responsibilities

- **Authorization and data scoping.** A UI tool is a normal tool: authorize the actor and tenant in
  the handler and filter data there. A schema validates shape, not permission.
- **Channel registration.** Add UI tools only for clients that render them.
- **Error isolation.** Wrap widgets in a React error boundary so a failing custom component
  degrades to raw tool content instead of breaking the transcript.
- **Tokens and payload size.** Tool input and output reach both the model and the client. Keep
  payloads small, or return a model-visible summary and render the details from a separate tool.
- **Styling.** `@anvia/react/ui` components carry inline defaults and data attributes, and the
  headless primitives still ship no CSS; your application owns color, typography, and spacing.

Continue with [Tools](/sdk/tools), [interactions](/sdk/agents/interactions), or the
[`@anvia/react/ui` primitives reference](/packages/react/primitives-api-reference).
