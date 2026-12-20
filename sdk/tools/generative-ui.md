# Generative UI

A generative UI tool renders a React component for a tool call instead of plain text. Your
application owns the components; the model only fills in schema-validated props. No new stream part
is added: the component is a view of the existing `tool` message part, so persistence, replay,
approval, and resume keep working exactly as they do for text tools.

The stack supports:

- **Tool to component.** One tool per component, declared with `defineUITool` and rendered with
  `createToolUIRenderer`.
- **Composed layout.** One `compose_ui` tool in which the model arranges layout, data, and form
  primitives (`stack`, `grid`, `card`, `text`, `metric`, `badge`, `divider`, `tabs`, `list`,
  `button`, `input`, `select`, `checkbox`) and your own registered components into a flat,
  ID-referenced tree.
- **Data bindings and checks.** `compose_ui` nodes bind to a JSON data model with RFC 6901 JSON
  Pointers (`{ $path }`), to prior tool outputs (`{ $refToolCallId, path? }`), and to declarative
  field checks (`required`, `minLength`, `maxLength`, `min`, `max`, `pattern`, `email`).
- **Live mutable surfaces.** A tool handler streams surface lifecycle events (`anvia.ui.surface`)
  through `context.emitData` / `emitUISurface` during `agent.stream()`.
- **Catalog negotiation and A2UI interop.** Clients advertise supported UI tools and capabilities in
  request metadata, and Anvia converts bidirectionally to and from A2UI v1.0 wire messages.

`@anvia/core/ui` and `@anvia/react/ui` are experimental. They shipped in `@anvia/core` 1.27.0 and
`@anvia/react` 1.5.0; the expanded primitives, bindings, surfaces, catalog helpers, and A2UI adapter
arrived in `@anvia/core` 1.28.0 and `@anvia/react` 1.6.0.

```text
model tool call → validated input → tool part (input-available → output-available)
                                          ↓
                            createToolUIRenderer: safeParse input, then output
                                          ↓
                               your component (or a starter component)

compose_ui input streams → parsePartialComposedUITree → progressive ComposedUITree
tool handler → context.emitData / emitUISurface → agent.stream() `data` event
                                                   → client surface reducer → UISurfaceRenderer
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
- `requiresResponse: true` is combined with a `handler` or with `requiresApproval` (on the options
  or the declaration).

When you pass `options.requiresApproval`, it replaces the declaration's value instead of combining
with it.

Attach UI tools only to agents that serve a client able to render them. On headless, CLI, or
chat-only channels, omit them so the model answers in text. Use
[client catalog negotiation](#negotiate-client-ui-catalog) when one server serves both kinds of
client.

### Split the model payload from the UI payload

Pass `formatModelOutput(output, args)` to `createUITool` when the full result is large but the model
only needs a compact summary. It works for display-only, data-backed, and `requiresResponse` tools
and must return a string, a strict JSON value, or `ToolOutput.content(...)` from
`@anvia/core/tool`.

```ts
import { createUITool, defineUITool } from '@anvia/core/ui'
import { z } from 'zod'

const runSql = defineUITool({
  name: 'run_sql',
  description: 'Run a read-only analytics query.',
  inputSchema: z.object({ query: z.string() }),
  outputSchema: z.object({
    rows: z.array(z.object({ region: z.string(), revenue: z.number() })),
  }),
})

export const sqlTool = createUITool(runSql, {
  handler: () => ({
    rows: [
      { region: 'APAC', revenue: 42_000 },
      { region: 'EMEA', revenue: 31_000 },
    ],
  }),
  formatModelOutput: (output) =>
    `Returned ${output.rows.length} rows; top region ${output.rows[0]?.region}.`,
})
```

At runtime the full validated output is streamed on the `tool_result` event for UI rendering,
while the tool result recorded in Core messages and sent back to the model contains the formatted
value. The formatter runs only for successful `json` or `text` outputs, does not run when a tool
approval is rejected, and is skipped when a result middleware replaced the output. The formatter
is also applied when a `requiresResponse` submission is resumed. Toolkits, tool indexes, and
`@anvia/extensions` wrappers preserve `formatModelOutput`. A custom `Tool` object can expose the
same optional `formatModelOutput(output, args)` method from `@anvia/core/tool`.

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

`createToolUIRenderer(declarations, renderers, options?)` returns a `ToolUIRenderFn`,
`(part: UIToolMessagePart) => ReactNode`. Each step receives a discriminated `ToolUIState` with the
validated data plus the underlying `part`:

| `status` | When | Available fields |
| --- | --- | --- |
| `streaming` | Input JSON is still arriving; `createToolUIRenderer` does not partial-parse (use `createComposedUIRenderer` for progressive composed trees). | `input` as the raw JSON string, `part` |
| `ready` | Input validated, no output yet. | `input`, `part` |
| `complete` | Output available. Validated against `outputSchema` when one is declared. | `input`, `output`, `part` |
| `error` | The call failed. | `input` when it validated, `rawInput`, `error`, `part` |
| `invalid` | Payload failed validation; `phase` is `'input'` or `'output'`. | `error`, `phase`, `rawInput` or `rawOutput`, and the validated side of the payload |

Renderer construction is checked: a duplicate declaration or a declaration without a renderer
throws a `TypeError` at creation. At render time an undeclared tool name returns `null`, and an
invalid payload becomes an `invalid` state instead of a React crash. Split renderers across feature
modules with `composeToolUIRenderers(...renderers)`, which returns the first non-null result.

Pass `{ errorBoundary: true }`, `errorFallback(error, reset)`, or `onWidgetError(error)` to wrap
non-null widget output in `ToolUIErrorBoundary`. Crash isolation is opt-in here and default-on for
the composed renderer and `useGenerativeUI`.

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
| `UIMetric` | `label`, `value`, `change?`, `trend?: 'up' \| 'down' \| 'neutral'` | KPI block with label, value, and optional change text |
| `UIBadge` | `text`, `tone?: 'neutral' \| 'info' \| 'success' \| 'warning' \| 'danger'` | Inline status pill |
| `UIDivider` | `label?` | Horizontal rule, or a labelled separator |
| `UITabs` | `tabs: { id, label, content }[]`, `defaultTabId?`, `activeTabId?`, `onTabChange?` | Accessible tab list and active panel |
| `UIButton` | `label`, `variant?: 'primary' \| 'secondary' \| 'ghost' \| 'danger'`, `onClick` | Action button |
| `UIInput` | `name`, `label?`, `inputType?`, `placeholder?`, `value`, `error?`, `onChange` | Labelled input, textarea, or error slot |
| `UISelect` | `name`, `label?`, `options`, `value`, `error?`, `onChange` | Labelled native select |
| `UICheckbox` | `name`, `label`, `checked`, `error?`, `onChange` | Labelled checkbox |

The composed tree uses these components by default; `layouts` overrides on `ComposedUITree`,
`createComposedUIRenderer`, and `UISurfaceRenderer` replace any subset with your design system. The
`@anvia/cli` registry item scaffolds editable Tailwind/shadcn overrides: see
[Scaffold the browser host](#scaffold-the-browser-host).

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
text. Pass `{ compose: true }` (or include `compose_ui`) to add a `compose_ui` tool backed by
`show_chart` and `show_table`. `@anvia/extensions` is pre-1.0.

Chart series colors come from `--anvia-chart-1` … `--anvia-chart-5` with fallbacks, so a theme can
restyle them without replacing the component. See [components and theming](/packages/react/components-and-theming).

## Compose a layout

`defineComposeUITool` declares one `compose_ui` tool whose input is a flat node list, an optional
`data` model, and a `rootId`:

```ts
import type { ComposedUIInput } from '@anvia/core/ui'

const tree: ComposedUIInput = {
  rootId: 'root',
  data: {
    revenue: '$1.2M',
    regions: [{ name: 'APAC' }, { name: 'EMEA' }],
  },
  nodes: [
    { id: 'root', kind: 'stack', direction: 'vertical', childIds: ['title', 'metrics'] },
    { id: 'title', kind: 'text', text: 'Weekly revenue', variant: 'heading' },
    { id: 'metrics', kind: 'grid', columns: 2, childIds: ['metric-mrr', 'metric-churn'] },
    {
      id: 'metric-mrr',
      kind: 'metric',
      label: 'MRR',
      value: { $path: '/revenue' },
      trend: 'up',
    },
    { id: 'metric-churn', kind: 'metric', label: 'Churn', value: 1.8 },
  ],
}
```

Flat nodes with child IDs survive provider strict-mode schema rules and are easier to validate than
a recursive tree.

| Node kind | Fields |
| --- | --- |
| `stack` | `childIds`, `direction?` (`vertical` by default), `gap?` (`sm`, `md`, `lg`) |
| `grid` | `childIds`, `columns?` (1–4), `gap?` |
| `card` | `childIds`, `title?`, `subtitle?` (dynamic strings) |
| `text` | `text` (dynamic string), `variant?` (`body`, `heading`, `muted`) |
| `metric` | `label` (dynamic string), `value` (dynamic string or number), `change?` (dynamic string), `trend?` (`up`, `down`, `neutral`) |
| `badge` | `text` (dynamic string), `tone?` (`neutral`, `info`, `success`, `warning`, `danger`) |
| `divider` | `label?` (nonblank string) |
| `tabs` | `tabs: { id, label, childId }[]` (at least one), `defaultTabId?` |
| `list` | `itemsPath`, `itemTemplateId`, `emptyText?`, `gap?` |
| `button` | `label` (dynamic string), `variant?` (`primary`, `secondary`, `ghost`, `danger`), `action` |
| `input` | `name`, `label?`, `inputType?` (`text`, `email`, `number`, `textarea`, `password`), `placeholder?`, `defaultValue?`, `bindPath?`, `checks?` |
| `select` | `name`, `label?`, `options: { label, value }[]` (at least one), `defaultValue?`, `bindPath?`, `checks?` |
| `checkbox` | `name`, `label` (nonblank), `defaultChecked?`, `bindPath?`, `checks?` |
| your components | `props`, validated against that component's `inputSchema` or supplied as a dynamic binding |

Register components with `components: [{ name, inputSchema }]`. The thirteen layout, data, and form
kinds above are reserved names, and component names must be unique; both violations throw a
`TypeError` at declaration time.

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
`DEFAULT_COMPOSE_UI_MAX_NODES` (40). The default description states both caps and explains the
binding syntax; pass `description` to override it.

`defineComposeUITool` also accepts `outputSchema`, `examples`, and `components`:

- **Default worked example.** Unless `examples: false`, a declaration whose `maxDepth` is at least 2
  and `maxNodes` is at least 4 gets one built-in example showing a card with a data-bound metric, a
  badge, and a `send_message` button. The example is rendered into the model-facing tool
  description. Pass `examples: false` to omit it or supply your own `{ input, note? }[]` list.
- **`outputSchema` and `requiresResponse`.** Declare `outputSchema` to type form submissions, then
  build the runtime tool with `createComposeUITool(composeUI, { requiresResponse: true })` or with a
  `handler`. `createComposeUITool` delegates to `createUITool`, so the handler, `requiresResponse`,
  `formatModelOutput`, and `requiresApproval` rules are the same as for tool-level UI tools.

The generated input schema enforces the caps plus structural rules: at least one node, no duplicate
IDs, a `rootId` that matches a node, no cycles, no node referenced twice (including repeated tab
children or a shared list template), every child target exists, `tabs` IDs are unique, `defaultTabId`
matches a tab, and `list.itemTemplateId` matches a node. `validateComposedUITree(input, { maxDepth?,
maxNodes? })` applies the same checks outside a tool call and returns an error message or
`undefined`.

## Bind data and validate fields

Built-in nodes accept dynamic values (`ComposedDynamicValue<T>`): either the literal value or a
binding object.

```ts
import type { ComposedDynamicValue } from '@anvia/core/ui'

const title: ComposedDynamicValue<string> = { $path: '/report/title' }
const total: ComposedDynamicValue<string | number> = {
  $refToolCallId: 'call_revenue',
  path: '/totalUsd',
}
```

| Binding | Meaning |
| --- | --- |
| `{ $path: '/revenue' }` | RFC 6901 JSON Pointer into the tree's `data` object. `~1` decodes to `/`, `~0` to `~`; array indices must be canonical nonnegative integers. Forbidden segments (`__proto__`, `constructor`, `prototype`) resolve to `undefined`. |
| `{ $path: 'name' }` | Inside a `list` item, a pointer that does not start with `/` resolves against the current item. `'.'` or `''` resolves to the item itself. |
| `{ $path: '@index' }` | The current `list` item index. |
| `{ $refToolCallId: 'call_id' }` | The complete output of a prior tool call, looked up in the `toolOutputs` map. |
| `{ $refToolCallId: 'call_id', path: '/rows/0/region' }` | A JSON Pointer into that tool output. An omitted, empty, or `'/'` path returns the whole output. |

Built-in dynamic fields include card `title`/`subtitle`, text `text`, metric `label`/`value`/`change`,
badge `text`, and button `label`. A custom component node's entire `props` may be a dynamic binding,
or its regular props may be validated against its schema; `resolveBoundProps` resolves nested
bindings recursively and strips forbidden keys. Missing values resolve to `undefined` rather than
throwing.

Client helpers provide the binding context. `resolveBoundValue(value, { data, item, index,
toolOutputs })` resolves one value, `resolveBoundProps(value, context)` resolves nested props,
`resolveJsonPointer(root, pointer)` reads a pointer without throwing, `setJsonPointer(root, pointer,
value)` returns an immutable copy and supports array append with `'-'`, and `parseJsonPointer`,
`isDataPathBinding`, `isToolOutputRefBinding`, and `isDynamicBinding` expose the primitives. On the
client, `extractToolOutputsFromMessages(messages)` from `@anvia/client` indexes completed tool
outputs by `toolCallId` for `$refToolCallId`; `createComposedUIRenderer` takes an explicit
`toolOutputs` map, and the chat-wired React hooks provide one from `chat.messages` automatically.

### Declarative field checks

`input`, `select`, and `checkbox` nodes accept a `checks` array evaluated by `evaluateFieldChecks`
from `@anvia/core/ui`:

| Rule | Behavior | Default message |
| --- | --- | --- |
| `required` | Fails for `undefined`, `null`, blank strings, and `false` (so an unchecked required checkbox fails). | `This field is required.` |
| `minLength` / `maxLength` | Applies when the value is a string. | `Must be at least N characters.` / `Must be at most N characters.` |
| `min` / `max` | Skips empty values; accepts finite numbers and numeric strings; nonnumeric values fail. | `Must be at least N.` / `Must be at most N.` |
| `pattern` | Applies to nonempty strings. Inputs over 4,096 characters, empty or overlong patterns, backreferences, nested quantifiers, and invalid regular expressions fail safely. | `Value does not match the required format.` or `Invalid validation pattern.` |
| `email` | Applies to nonempty strings; checks length (max 320) and a basic address shape. | `Enter a valid email address.` |

Every rule accepts an optional `message` to replace its default. `evaluateFieldChecks(value,
checks)` returns the first failing message or `undefined`. In the composed tree, checks run when a
field changes and again on `submit_form`; failures render beside the field (`role="alert"`) and
block `onSubmitForm`. Checks are client-side UX only: the server still validates the tool's input
and `outputSchema` before resuming.

```ts anvia-check data-binding-checks-example
import {
  evaluateFieldChecks,
  resolveBoundValue,
  resolveJsonPointer,
  setJsonPointer,
} from '@anvia/core/ui'

const data = { report: { title: 'Revenue' }, items: [{ name: 'APAC' }] }
const toolOutputs = new Map([['call_sql', { rows: [{ region: 'APAC' }] }]])

const title = resolveBoundValue({ $path: '/report/title' }, { data })
const region = resolveBoundValue(
  { $refToolCallId: 'call_sql', path: '/rows/0/region' },
  { data, toolOutputs },
)
const itemName = resolveBoundValue({ $path: 'name' }, { data, item: data.items[0], index: 0 })
const next = setJsonPointer(data, '/report/title', 'Quarterly revenue')
const nextTitle = resolveJsonPointer(next, '/report/title')
const missing = resolveJsonPointer(data, '/__proto__/polluted')
const error = evaluateFieldChecks('', [{ rule: 'required' }, { rule: 'email' }])

console.log(title, region, itemName, nextTitle, missing, error)
```

## Stream partial composed layouts

`parsePartialComposedUITree(raw)` scans a streaming `compose_ui` JSON string and returns
`{ rootId?, data?, nodes, complete }` or `undefined`. Complete JSON is parsed directly; incomplete
JSON yields already-completed `rootId`, `data`, and node objects while the current node is still
arriving. A trailing incomplete node is omitted. `PartialComposedUITree` is the exported result
type.

`createComposedUIRenderer` renders partial trees live by default (`progressive: true`). While
`input-streaming`, it calls `parsePartialComposedUITree(part.input)` and, when a `rootId` and at
least one matching node are available, renders the completed nodes in a wrapper marked
`data-streaming="true"` and `data-ui-component="compose-streaming"`. Otherwise it calls
`options.loading()`, or renders an empty `data-ui-component="compose-loading"` element. Pass
`progressive: false` to always wait for complete input. During streaming, component nodes whose
props do not yet validate render nothing; after input completes, an invalid component node renders
a `data-ui-component="compose-invalid"` alert instead, and a payload that fails the compose
declaration schema calls `options.error(message)` or renders a `role="alert"` element.

## Render a composed layout

```tsx
import { createComposedUIRenderer } from '@anvia/react/ui'
import { composeUI, metricSchema } from './compose'
import { MetricCard } from './metric-card'

export const renderComposedUI = createComposedUIRenderer(
  composeUI,
  [{ name: 'metric', inputSchema: metricSchema }],
  { metric: (props) => <MetricCard {...props} /> },
  {
    // layout overrides, tool outputs, and action handlers are optional
    onAction: (action) => {
      if (action.type === 'client_action') console.log(action.name, action.payload)
    },
    onSubmitForm: (values) => console.log('submitted', values),
  },
)
```

Compose the result with the per-tool renderer:
`composeToolUIRenderers(renderToolUI, renderComposedUI)`. A missing or duplicate component renderer
throws at creation. `createComposedUIRenderer(declaration, components, renderers, options?)` accepts:

- `layouts` — partial overrides for `stack`, `grid`, `card`, `text`, `metric`, `badge`, `divider`,
  `tabs`, `button`, `input`, `select`, and `checkbox` primitives (props are the corresponding
  `UI*` component props).
- `toolOutputs` — a `Map<string, JsonValue>` used by `$refToolCallId` bindings.
- `progressive`, `loading`, `error` — progressive streaming behavior and custom loading/error UI.
- `onAction(action, context, part)` — receives `send_message`, `client_action`, and `submit_form`
  actions with `{ data, formValues }`.
- `onSubmitForm(values, data, part)` — called after a valid `submit_form` action; `values` is keyed
  by field `name` (list items use `listId[0].field` style keys).
- `errorBoundary` (default `true`), `errorFallback`, `onWidgetError`, `maxDepth`, and
  `maxRenderedNodes` (default 500).

Button actions are `{ type: 'send_message', prompt }`, `{ type: 'client_action', name, payload? }`,
and `{ type: 'submit_form', formId? }`. A `submit_form` action validates reachable form fields
across the tree (or scoped to `formId` when it matches a node ID), activates the first tab
containing a failing field, and stops before `onSubmitForm` when any check fails. Bound fields
(`bindPath`) write edits back into the data model immutably; unbound fields keep local form values.

`ComposedUITree` is also exported for applications that hold a validated tree themselves. It takes
`tree`, `components` (renderers keyed by node kind), optional `componentSchemas`, `layouts`,
`toolOutputs`, `onAction`, `onSubmitForm`, `streaming`, `maxDepth` (default 6), and
`maxRenderedNodes` (default 500). `createComposedUIRenderer` leaves `maxDepth` unbounded after input
completes when `options.maxDepth` is omitted, because the tool schema already enforces the caps; it
uses the default depth guard of 6 while streaming a partial tree. A node kind with no registered
renderer renders nothing instead of throwing.

### Wire the chat hooks

`@anvia/react/ui` exports chat-aware hooks that replace the manual wiring:

- `useComposedUIRenderer(declaration, components, renderers, options?)` wraps
  `createComposedUIRenderer`, supplies `toolOutputs` from `chat.messages`, dispatches
  `send_message` actions to `chat.sendMessage` (`autoSendMessage`, default `true`), and submits
  `submit_form` values to the matching pending `tool-response` interaction by `toolCallId`
  (`autoSubmitToolResponse`, default `true`), validating against the declaration's `outputSchema`
  first. Use `onSubmitError` and `onActionError` for failures.
- `useGenerativeUI({ tools, renderers, toolOptions, compose, layouts, ... })` combines the
  tool-level renderer, composed renderer, live surfaces, and `$refToolCallId` outputs into one
  `renderToolUI`, and returns `{ renderToolUI, surfaces, toolOutputs, handleSurfaceAction }`.
- `useToolUIResponse(definition, toolCallId)` correlates a `requiresResponse` tool part with its
  pending `tool-response` interaction, validates submitted output against `outputSchema`, and
  returns `{ interaction, status, isPending, isSubmitting, error, submit(output) }`.
- `HumanInputPrimitive.Responses` and `HumanInputPrimitive.Response` render pending or all
  response interactions; `HumanInputPrimitive.Panel` includes them, and
  `HumanInputPrimitive.Status` counts them with approvals and questions.
- `useChatUISurfaces()`, `useUISurfaces(messages)`, and `useToolOutputs(messages)` expose the live
  surface map and completed tool outputs described in
  [Stream live UI surfaces](#stream-live-ui-surfaces).

The package reference lists every hook signature and primitive in the
[`@anvia/react/ui` primitives reference](/packages/react/primitives-api-reference).

### Scaffold the browser host

`bunx @anvia/cli ui add generative-ui` adds an editable `generative-ui.tsx` file exporting
`generativeUILayouts` (Tailwind/shadcn overrides for all composed primitives) and a
`<GenerativeUISurfaces />` host that renders active surfaces with `UISurfaceRenderer`, supplies tool
outputs, and wires `send_message` actions. The scaffold assumes your application already owns the
Tailwind/shadcn setup; review the generated file before use.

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

The same contract works for a composed form: declare `outputSchema` on `defineComposeUITool`, call
`createComposeUITool(composeUI, { requiresResponse: true })`, and add an
`{ type: 'submit_form' }` button. `onSubmitForm` receives the collected form values after
declarative field checks pass, and the chat-wired composed renderer submits them as the
`tool-response` output when `outputSchema` validates.

In the browser, `chat.interactions.pending`, `useHumanInput().responses`, and
`chat.respondToInteraction({ interactionId, response })` carry the same flow, and `chat.status` is
`waiting` while the run is suspended. `useToolUIResponse(definition, toolCallId)` automates the
correlation and submission for a tool part, while `HumanInputPrimitive.Responses` /
`HumanInputPrimitive.Response` render the pending requests and `HumanInputPrimitive.Panel` includes
them. For a custom form, render from `responses.pending` or `useToolUIResponse`:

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
error to the person instead of retrying blindly. `useToolUIResponse` performs that output validation
before calling `respondToInteraction`.

## Stream live UI surfaces

A tool part is immutable once written, so a live dashboard or progress display uses **UI surfaces**
instead: a small event protocol carried on existing `data` events. The event name is
`ANVIA_UI_SURFACE_EVENT` (`'anvia.ui.surface'`), and the surface state is a flat node tree plus a
JSON data model:

```ts
import type { UISurfaceEvent } from '@anvia/core/ui'

const events: UISurfaceEvent[] = [
  {
    op: 'create',
    surfaceId: 'job-1',
    rootId: 'm1',
    nodes: [{ id: 'm1', kind: 'metric', label: 'Progress', value: { $path: '/pct' } }],
    data: { pct: '10%' },
  },
  { op: 'update_data', surfaceId: 'job-1', path: '/pct', value: '100%' },
  { op: 'delete', surfaceId: 'job-1' },
]
```

| Operation | Fields and behavior |
| --- | --- |
| `create` | `surfaceId`, `rootId`, `nodes`, optional `data` and `catalogId`. Replaces any existing surface with that ID and copies `nodes` and `data`. |
| `update_components` | `surfaceId`, `nodes`, optional `rootId`. Merges nodes by `id` (later nodes replace earlier ones); creates the surface with `rootId` (or first node ID, or `'root'`) and `{}` data when it does not exist yet. |
| `update_data` | `surfaceId`, optional `path`, `value`. An omitted/empty `path` shallow-merges a plain object into top-level data; `path: '/'` replaces the root data object when `value` is a plain object; any other pointer updates immutably through `setJsonPointer` and leaves the surface unchanged on failure. No-op when the surface does not exist. |
| `delete` | `surfaceId`. Removes the surface. |

`applyUISurfaceEvent(surfaces, event)` and `applyUISurfaceEvents(surfaces, events)` reduce events
into a new `ReadonlyMap<string, UISurfaceState>` without mutating the input. `isUISurfaceEvent`
validates event shape, nonblank IDs, node records, plain-object data, and safe pointer paths.
`createUISurfaceDataEvent(event)` wraps an event as `{ name: 'anvia.ui.surface', data }`.

### Emit from a tool handler

`ToolCallContext.emitData(event)` emits a typed `data` event into the active `agent.stream()` run:

```ts
import { emitUISurface, type UISurfaceEvent } from '@anvia/core/ui'
import type { ToolCallContext } from '@anvia/core/tool'

async function publish(context: ToolCallContext, event: UISurfaceEvent, transient = true) {
  await emitUISurface(context, event, { transient })
}
```

`emitUISurface(context, event, { transient? })` validates the event, strips explicit `undefined`
properties, requires a strict JSON payload, and forwards `{ name: 'anvia.ui.surface', data,
transient? }` to `context.emitData`. It throws a `TypeError` for malformed events or non-JSON
payloads (such as `NaN`, `Date`, functions, or cycles). A raw `context.emitData({ name, data,
transient? })` call works for other data events and is validated by the runtime the same way.

During `agent.stream()`, the run yields `{ type: 'data', turn, name, data, transient? }`. During
`agent.generate()` or a direct `tool.call()` without an `emitData` callback, emission is a no-op.
Emitted events are live: they are not replayed from durable checkpoints, so a resumed durable run
must rebuild state from tool results or emit fresh events. With `transient: true`, the client
reducer does not append the event to message parts; without it, the event becomes a `data` part on
the last assistant UI message and survives replay of client messages.

`agentToClientStream` from `@anvia/client` automatically forwards agent `data` events as client
`data` events (`type: 'data'`, `name`, `data`, optional `transient`). On the client:

- `extractUISurfacesFromMessages(messages)` reduces persisted `data` parts named
  `'anvia.ui.surface'` and `'a2ui'` into a surface map.
- `applyClientStreamEventToSurfaces(surfaces, event)` applies one live or persisted `data` event.
- `extractLiveUISurfaces(messages, events)` combines persisted parts and live root events in
  chronological order, skipping child-agent scoped events and deduplicating non-transient events
  already present in messages.
- `useChatUISurfaces()`, `useUISurfaces(messages)`, and `<UISurfaceRenderer surface={...} />`
  (or `<A2UISurfaceRenderer messages={...} />`) render the surfaces in React.

```ts anvia-check surface-reducer-example
import {
  ANVIA_UI_SURFACE_EVENT,
  applyUISurfaceEvent,
  emitUISurface,
  type UISurfaceEvent,
  type UISurfaceState,
} from '@anvia/core/ui'

const emitted: { name: string; data: unknown; transient?: boolean }[] = []
const context = {
  emitData(event: { name: string; data: unknown; transient?: boolean }) {
    emitted.push(event)
  },
}

const create: UISurfaceEvent = {
  op: 'create',
  surfaceId: 'job-1',
  rootId: 'm1',
  nodes: [{ id: 'm1', kind: 'metric', label: 'Progress', value: { $path: '/pct' } }],
  data: { pct: '10%' },
}

await emitUISurface(context, create, { transient: true })
let surfaces = new Map<string, UISurfaceState>()
for (const event of emitted) {
  if (event.name === ANVIA_UI_SURFACE_EVENT) {
    surfaces = applyUISurfaceEvent(surfaces, event.data as UISurfaceEvent)
  }
}
surfaces = applyUISurfaceEvent(surfaces, {
  op: 'update_data',
  surfaceId: 'job-1',
  path: '/pct',
  value: '100%',
})

console.log(surfaces.get('job-1')?.data)
```

The `@anvia/client` package reference covers the surface helpers, and the
[`@anvia/react/ui` primitives reference](/packages/react/primitives-api-reference) covers
`UISurfaceRenderer` and `A2UISurfaceRenderer`.

## Negotiate client UI catalog

A single server can serve renderers and text-only clients by advertising the client's supported UI
tools and capabilities in request metadata. The helpers are transport-agnostic:

- `createUICatalogMetadata(catalog)` builds a JSON object under the key
  `ANVIA_UI_CATALOG_METADATA_KEY` (`'anvia.ui.catalog'`) from `{ tools, components?, surfaces?,
  a2ui? }`. `tools` is required; optional arrays are copied and optional booleans are kept only when
  supplied.
- `readUICatalogFromMetadata(metadata)` reads and validates that key, returning a frozen
  `UIClientCatalog` or `undefined` when metadata is missing or invalid (`tools` must be a string
  array; invalid optional fields are ignored).
- `filterToolsForUICatalog(tools, uiToolNames, catalog)` keeps every non-UI tool, and keeps a UI
  tool only when `catalog` is defined and `catalog.tools` includes its name. Passing `undefined`
  removes all UI tools.

Core does not read request metadata or filter tools automatically: your endpoint reads its request
metadata, calls `readUICatalogFromMetadata`, and builds or filters the agent's tools per request.

```ts anvia-check catalog-negotiation-example
import { createTool } from '@anvia/core/tool'
import {
  createUICatalogMetadata,
  createUITool,
  defineUITool,
  filterToolsForUICatalog,
  readUICatalogFromMetadata,
  showChart,
} from '@anvia/core/ui'
import { z } from 'zod'

const searchTool = createTool({
  name: 'search_docs',
  description: 'Search documentation.',
  inputSchema: z.object({ query: z.string() }),
  handler: ({ query }) => `results for ${query}`,
})
const chartTool = createUITool(showChart)
const profileTool = createUITool(
  defineUITool({
    name: 'show_profile',
    description: 'Show a profile card.',
    inputSchema: z.object({ name: z.string() }),
  }),
)

const metadata = createUICatalogMetadata({
  tools: ['show_chart'],
  components: ['show_chart'],
  surfaces: true,
  a2ui: true,
})
const catalog = readUICatalogFromMetadata(metadata)
const uiToolNames = new Set(['show_chart', 'show_profile'])
const tools = filterToolsForUICatalog([searchTool, chartTool, profileTool], uiToolNames, catalog)

console.log(tools.map((tool) => tool.name))
```

`@anvia/client` re-exports `ANVIA_UI_CATALOG_METADATA_KEY`, `createUICatalogMetadata`,
`readUICatalogFromMetadata`, and `UIClientCatalog` for browser use; the server imports
`filterToolsForUICatalog` from `@anvia/core/ui`.

## Interoperate with A2UI v1.0

`@anvia/core/ui` ships a zero-dependency, bidirectional adapter for A2UI v1.0 wire messages and
Anvia composed nodes/surfaces.

| API | Direction and behavior |
| --- | --- |
| `isA2UIMessage(value)` | Validates `createSurface`, `updateComponents`, `updateDataModel`, and `deleteSurface` message shapes. |
| `a2uiComponentsToComposedNodes(components)` | Converts A2UI components (`Column`, `Row`, `Grid`, `Card`, `Text`, `Metric`, `Badge`, `Divider`, `Tabs`, `List`, `Button`, `TextField`, `ChoicePicker`, `Select`, `CheckBox`) to composed nodes. Unknown components become `{ id, kind: component, props }`. |
| `composedNodesToA2UIComponents(nodes)` | Converts composed nodes back to A2UI components, including checks, actions, bindings, and custom component props. |
| `a2uiToAnviaSurfaceEvents(messages)` | Converts a message list to `UISurfaceEvent[]` (`create`, `update_components`, `update_data`, `delete`). |
| `anviaSurfaceToA2UIMessages(surface)` | Emits one `createSurface` snapshot for a `UISurfaceState` (including `catalogId` and nonempty `dataModel`). It does not reconstruct update history. |
| `applyA2UIMessages(surfaces, messages)` | Converts and reduces A2UI messages directly into a surface map. |

Bindings map between `{ '@path': '/x' }` (or a single-key `{ path: '/x' }`) and `{ $path: '/x' }`,
and `{ '@call': '@index' }` maps to `{ $path: '@index' }`. Check rules map between A2UI
`{ call, args?, message? }` (also accepting `@call`) and Anvia rules: `required` → `required`,
`email` → `email`, `regex`/`pattern` → `pattern`, `length` `{ min, max }` → `minLength`/`maxLength`,
and `numeric` `{ min, max }` → `min`/`max`. Actions map `send_message` ↔ `{ event: { name:
'send_message', context: { prompt } } }`, `submit_form` ↔ `{ event: { name: 'submit', context?:
{ formId } } }`, and `client_action` ↔ `{ '@call': name, args? }` (incoming `functionCall` and
`event` actions also convert to `client_action`). `$refToolCallId` has no A2UI equivalent and is not
converted.

A2UI messages also ride on `data` events: `@anvia/client` exports `A2UI_DATA_EVENT` (`'a2ui'`),
and its surface reducer accepts a single A2UI message or an array in a `data` part or event named
`'a2ui'`. `<A2UISurfaceRenderer messages={...} />` from `@anvia/react/ui` renders them natively
through `UISurfaceRenderer` and your `layouts` overrides.

```ts anvia-check a2ui-roundtrip-example
import {
  a2uiComponentsToComposedNodes,
  anviaSurfaceToA2UIMessages,
  applyA2UIMessages,
  composedNodesToA2UIComponents,
  isA2UIMessage,
  type A2UIMessage,
} from '@anvia/core/ui'

const messages: A2UIMessage[] = [
  {
    createSurface: {
      surfaceId: 'booking',
      rootId: 'col',
      dataModel: { guest: { email: '' } },
      components: [
        { id: 'col', component: 'Column', children: ['heading', 'emailField'] },
        { id: 'heading', component: 'Text', text: 'Reserve Table', variant: 'h2' },
        {
          id: 'emailField',
          component: 'TextField',
          label: 'Email',
          variant: 'email',
          value: { '@path': '/guest/email' },
          checks: [{ call: 'required' }, { call: 'email' }],
        },
      ],
    },
  },
  {
    updateDataModel: { surfaceId: 'booking', path: '/guest/email', value: 'ada@example.com' },
  },
]

if (!messages.every(isA2UIMessage)) throw new Error('Invalid A2UI messages')
const surfaces = applyA2UIMessages(new Map(), messages)
const surface = surfaces.get('booking')
if (surface === undefined) throw new Error('Missing surface')

const roundTripped = anviaSurfaceToA2UIMessages(surface)
const nodes = a2uiComponentsToComposedNodes(composedNodesToA2UIComponents(surface.nodes))
console.log(surface.data, roundTripped.length, nodes.map((node) => node.kind))
```

## Entry points

`@anvia/core/ui` is imported by the shared declaration file and the server:

- Value exports: `defineUITool`, `createUITool`, `DEFAULT_UI_TOOL_ACKNOWLEDGEMENT`,
  `defineComposeUITool`, `createComposeUITool`, `validateComposedUITree`,
  `DEFAULT_COMPOSE_UI_MAX_DEPTH`, `DEFAULT_COMPOSE_UI_MAX_NODES`, `showChart`, `showTable`,
  `parsePartialComposedUITree`, `evaluateFieldChecks`, `resolveBoundValue`, `resolveBoundProps`,
  `resolveJsonPointer`, `setJsonPointer`, `parseJsonPointer`, `isDataPathBinding`,
  `isToolOutputRefBinding`, `isDynamicBinding`, `ANVIA_UI_SURFACE_EVENT`, `isUISurfaceEvent`,
  `createUISurfaceDataEvent`, `applyUISurfaceEvent`, `applyUISurfaceEvents`, `emitUISurface`,
  `ANVIA_UI_CATALOG_METADATA_KEY`, `createUICatalogMetadata`, `readUICatalogFromMetadata`,
  `filterToolsForUICatalog`, `isA2UIMessage`, `a2uiComponentsToComposedNodes`,
  `composedNodesToA2UIComponents`, `a2uiToAnviaSurfaceEvents`, `anviaSurfaceToA2UIMessages`, and
  `applyA2UIMessages`.
- Type exports: `UIToolDefinition`, `DefineUIToolOptions`, `CreateDisplayUIToolOptions`,
  `CreateDataUIToolOptions`, `ComposedUIInput`, `ComposedUINode`, `ComposedLayoutNode`,
  `ComposedStackNode`, `ComposedGridNode`, `ComposedCardNode`, `ComposedTextNode`,
  `ComposedMetricNode`, `ComposedBadgeNode`, `ComposedDividerNode`, `ComposedTabsNode`,
  `ComposedTabItem`, `ComposedListNode`, `ComposedButtonNode`, `ComposedInputNode`,
  `ComposedSelectNode`, `ComposedSelectOption`, `ComposedCheckboxNode`, `ComposedComponentNode`,
  `ComposedUIToolComponent`, `ComposedLayoutGap`, `ComposedUIAction`, `ComposedFormOutput`,
  `DefineComposeUIToolOptions`, `ValidateComposedUIOptions`, `ShowChartInput`, `ShowTableInput`,
  `PartialComposedUITree`, `ComposedDynamicValue`, `ComposedUIFieldCheck`, `DataBindingContext`,
  `DataPathBinding`, `ToolOutputRefBinding`, `DynamicBinding`, `UISurfaceNode`, `UISurfaceState`,
  `UISurfaceEvent`, `UISurfaceCreateEvent`, `UISurfaceUpdateComponentsEvent`,
  `UISurfaceUpdateDataEvent`, `UISurfaceDeleteEvent`, `UIClientCatalog`, `A2UIComponent`,
  `A2UIMessage`, `A2UIBinding`, `A2UICheckRule`, `A2UIAction`, `A2UICreateSurfaceMessage`,
  `A2UIUpdateComponentsMessage`, `A2UIUpdateDataModelMessage`, and `A2UIDeleteSurfaceMessage`.

`ToolCallContext`, `ToolCallDataEvent`, `Tool`, `RichToolOutput`, and `ToolOutput` are exported
from `@anvia/core/tool` (the context and data event types also from `@anvia/core`). `@anvia/client`
re-exports the surface, A2UI message, and catalog helpers listed above plus
`extractUISurfacesFromMessages`, `extractLiveUISurfaces`, `applyClientStreamEventToSurfaces`,
`extractToolOutputsFromMessages`, and `A2UI_DATA_EVENT`. `@anvia/react/ui` is imported by the
browser and is also exported from the `@anvia/react` root. Its exports are listed in the
[`@anvia/react/ui` primitives reference](/packages/react/primitives-api-reference).

## Failure modes

| Symptom | Cause |
| --- | --- |
| `TypeError` at creation: missing handler | A declaration with `outputSchema` was created without a `handler` or `requiresResponse: true`. |
| `TypeError` at creation: reserved or duplicate component | `defineComposeUITool` components reuse a layout primitive name or repeat a name. |
| `TypeError` at creation: duplicate or missing renderer | `createToolUIRenderer` or `createComposedUIRenderer` declarations and renderers disagree. |
| Renderer returns `null` | The part's tool name is not in the declarations, or your renderer chose to fall through. |
| `invalid` state or `compose-invalid` alert | Input or output did not match its schema; the checks use `safeParse`, so the transcript keeps rendering. |
| Form submit does nothing | A declarative check failed; the first failing tab is focused and the error renders beside the field. |
| `TypeError` from `emitUISurface` | The event shape is invalid or the payload is not strict JSON (after stripping `undefined` properties). |
| Surface update has no effect | `update_data` targeted a missing surface or an unsafe pointer path; `applyUISurfaceEvent` leaves state unchanged. |
| UI tool hidden from the model | `filterToolsForUICatalog` removed it because the client catalog was missing or did not list its name. |
| `TypeError` on resume: no longer a response tool | The resumed agent does not register the same tool name with `requiresResponse: true`. |
| Resume fails with a validation error | The submitted output did not satisfy `parseOutput` (the declared `outputSchema`, or `z.string()`). |

## Application responsibilities

- **Authorization and data scoping.** A UI tool is a normal tool: authorize the actor and tenant in
  the handler and filter data there. A schema validates shape, not permission. A `$refToolCallId`
  binding resolves client-side from tool outputs the client already received, so never bind to
  another tenant's or user's tool call.
- **Channel registration and catalog negotiation.** Add UI tools only for clients that render them,
  and use request metadata plus `filterToolsForUICatalog` when one server serves mixed clients.
- **Server validation.** Declarative field checks and form validation are client-side UX; the
  server still validates tool input and `outputSchema` on the initial call and on resume.
- **Error isolation.** Wrap custom widgets in an error boundary (`ToolUIErrorBoundary`, or the
  renderer's `errorBoundary` option) so a failing component degrades to raw tool content instead of
  breaking the transcript.
- **Tokens and payload size.** Use `formatModelOutput` so large validated outputs reach the UI
  without being replayed to the model, and use `$refToolCallId` instead of asking the model to copy
  prior tool output into a composed tree. Tool input and output still reach both the model and the
  client; keep payloads small.
- **Live state and replay.** Mutable surface events are not replayed from durable checkpoints and
  transient events are not stored in client messages. Rebuild required state from tool results or
  emit fresh events after reconnect.
- **A2UI compatibility.** The adapter covers the built-in A2UI v1.0 components, bindings, checks,
  and actions listed above; custom components pass through as props and `$refToolCallId` is
  Anvia-only. Validate untrusted wire messages with `isA2UIMessage` and your own payload limits.
- **Styling.** `@anvia/react/ui` components carry inline defaults and data attributes, and the
  headless primitives still ship no CSS; your application owns color, typography, spacing, and any
  Tailwind/shadcn scaffold.

Continue with [Tools](/sdk/tools), [interactions](/sdk/agents/interactions), or the
[`@anvia/react/ui` primitives reference](/packages/react/primitives-api-reference).
