# `@anvia/core` API reference

Core exposes common authoring APIs from `@anvia/core` and larger contracts from capability-specific subpaths. Application code should not import `@anvia/core/internal/*`; those entry points exist for Anvia integration packages.

## Agents

Import from `@anvia/core` or `@anvia/core/agent`.

```ts
const agent = new Agent({
  id: 'support',
  model,
  name: 'Support agent',
  description: 'Answers account questions.',
  instructions: 'Use tools for account facts.',
  context: [staticDocument, contextIndex],
  tools: [lookupAccount, toolIndex],
  mcpServers: [mcpServer],
  skills,
  temperature: 0.2,
  maxTokens: 800,
  maxTurns: 5,
  toolChoice: 'auto',
  outputSchema,
  lifecycle,
  observability: { observers: { default: observer } },
  guardrails: policy,
  middlewares: [middleware],
  memory: { store: memoryStore },
})
```

Important methods:

```ts
agent.generate(options): Promise<AgentOutcome<Output>>
agent.resume(continuation, response, settings?): Promise<AgentOutcome<Output>>
agent.stream(options): AgentStream<Output, RawResponse>
agent.compactMemory({ session, abortSignal? }): Promise<MemoryCompactionResult>
agent.asTool(options): Tool
```

Run options include `maxTurns`, `retries`, `abortSignal`, `lifecycle`, `guardrails`, `toolConcurrency`, `middlewares`, `controls`, and `trace`.

`AgentOutcome` is a discriminated union. All branches share `runId`, `text`, `usage`, `messages`,
and optional finish, context, trace, guardrail, source, provider-tool, memory-compaction, and resume
metadata:

```ts
type AgentOutcome<Output> =
  | {
      type: 'response'
      output: Output
    }
  | {
      type: 'blocked'
      stage: 'input' | 'output'
      reason: string
      message?: string
    }
  | {
      type: 'interaction'
      interaction: AgentInteractionRequest
      continuation: AgentContinuation
    }
```

`AgentStream` is an async iterable of `AgentStreamEvent`. Its final emitted item is an
`AgentOutcome`, not a wrapped `final` event. The handle also exposes `events`, `textStream`,
`text: Promise<string>`, `result: Promise<AgentOutcome<Output>>`, `steer(input)`, and
`cancel(reason?)`. Consume only one iterable surface per stream.

Pass `session: { sessionId, userId?, metadata? }` with a prompt to load and persist memory for that run. Use the configured store's `load({ scope })` and `clear({ scope })` methods for authorized inspection and deletion.

Use `createVectorContext({ store, model, topK, minScore?, filter?, format? })` to register prompt-time vector retrieval in an agent's `context` array.

Set `trace.promptRef` on `generate()` or `stream()` to identify the prompt used by a run. The contract is `{ name: string; version?: number }`; completion-request middleware can override it per generation or clear it with `null`.

## Agent teams

Import from `@anvia/core` or `@anvia/core/agent`. See the [Agent teams guide](/sdk/advanced/multi-agent/agent-teams) for behavior and production boundaries.

```ts
const team = new AgentTeam({
  id: 'research-team',
  model,
  instructions: 'Delegate research, review it, answer.',
  members: [researcher, reviewer],
  communication: { siblings: false },
  spawning: [{ from: researcher, to: [researcher] }],
  limits: {
    maxDepth: 3,
    maxConcurrentAgents: 4,
    maxAgentInstances: 12,
    maxTotalTurns: 100,
    maxBufferedEvents: 1024,
  },
})
```

Important methods and handles:

```ts
team.generate(options): Promise<AgentTeamOutcome<Output>>
team.stream(options): AgentTeamStream<Output>
```

Run options take exactly one of `prompt` or `messages`, plus ordinary agent run settings (except `toolConcurrency`) and an optional `resolveInteraction(request: AgentTeamInteraction)`.

The runtime injects reserved coordination tools — `spawn_<member.id>`, `send_message`, `wait_for_agent`, `list_agents`, and `cancel_agent` (spawn-permitted instances only). Configured member tools must not use these names, and member IDs must form valid spawn tool names (1–58 letters, digits, underscores, or hyphens).

`AgentTeamOutcome` extends the Agent outcome union with `teamRunId`, aggregate `usage`, and a `members` array of `AgentTeamMemberSummary` (`instanceId`, `agentId`, `name`, `parentInstanceId?`, `depth`, `status`, `usage`, outcome or error). `AgentTeamStream` mirrors `AgentStream` with `events`, `textStream`, `text`, `result`, `steer(input)`, and `cancel(reason?)`, emitting `AgentTeamEvent`s attributed with `teamRunId` and `instanceId`.

Errors: `AgentTeamLimitError` (turn budget, event buffer overflow) and `AgentTeamInteractionError` (missing or failing interaction resolver).

## Direct completions

Import from `@anvia/core` or `@anvia/core/completion`.

```ts
const result = await generateCompletion({
    prompt: input,
    model,
    instructions,
    documents,
    tools,
    temperature,
    maxTokens,
    toolChoice,
    outputSchema,
    providerOptions,
    retries
})
```

Pass exactly one of `prompt` or `messages`. The result contains typed `output`, visible `text`, normalized assistant `content`, `usage`, and `rawResponse`.

```ts
const result = await generateCompletion({
    prompt: input,
    model,
    outputSchema: schema
})

console.log(result.output)
```

`generateCompletion` converts the `outputSchema` to provider JSON Schema (Zod natively, Valibot via the optional `@valibot/to-json-schema` peer, other Standard Schema libraries via `~standard.jsonSchema`), parses the returned JSON, and validates it locally through `~standard.validate`. Core also exports `StandardSchemaV1`, `StandardJSONSchemaV1`, and `isStandardSchema`.

```ts
for await (const event of streamCompletion({
    prompt: input,
    model
})) {
  if (event.type === 'text_delta') process.stdout.write(event.delta)
}
```

`CompletionModel`, `StreamingCompletionModel`, `CompletionRequest`, `CompletionResponse`, `CompletionStreamEvent`, capability types, message types, tool-call content, usage, and JSON value types are exported from the completion subpath.

Messages are strict JSON-safe structural objects. Core exports role/content types plus `parseMessage`, `parseMessages`, `messageSchema`, and `messagesSchema` for runtime validation.

## Model listing

`@anvia/core/model-listing` exports `ModelId`, `ListedModel`, `ModelList`, `ModelListingClient`,
and `ModelListingError`. Providers implement `ModelListingClient` and normalize their inventory into
`ModelList.data`:

```ts
const inventory = await modelClient.listModels()

for (const model of inventory.data) {
  console.log(model.id, model.contextLength, model.supportedParameters)
}
```

`ListedModel` carries `id`, optional display fields (`name`, `description`, `type`, `createdAt`,
`ownedBy`), and optional advertised metadata: `contextLength`, `supportedParameters` (provider
parameter names, not Anvia option names), and provider-specific `reasoning` and `pricing` objects.
The metadata objects are passed through without sub-field normalization or schema validation.
Missing metadata is unknown, not evidence of a missing capability; listed parameters and prices are
inventory hints, not an availability, capability, or billing guarantee. `ModelListingError` exposes
the provider, HTTP status when available, and the original `cause`.

## Tools

Import from `@anvia/core` or `@anvia/core/tool`.

```ts
const tool = createTool({
  name: 'lookup_order',
  description: 'Look up one authorized order.',
  inputSchema: z.object({ orderId: z.string() }),
  outputSchema: z.object({
    orderId: z.string(),
    status: z.string(),
  }),
  requiresApproval: ({ orderId }) => ({
    reason: `Review access to ${orderId}.`,
  }),
  async handler(input, context) {
    return orders.lookup(input.orderId, context)
  },
})
```

`inputSchema` always validates arguments before execution. `outputSchema` is optional; when present, it validates and types the handler result. `requiresApproval` accepts a boolean, `{ reason? }`, or a callback returning one of those values or `false`. Use `handler`; the older `execute` spelling still works but is deprecated for the next major, and supplying both throws. Optional `examples: [{ input, note? }]` are validated at creation and appended to the model-facing description, costing prompt tokens on every turn.

`ToolCallContext` passes `abortSignal`, `operationId`, `emitStreamEvent`, and `emitData(event)` to the handler. `emitData` takes `{ name, data, transient? }` (a strict JSON payload with a nonblank name), emits a `data` event into the active `agent.stream()` run, and is a no-op during `agent.generate()`; see [generative UI](/sdk/tools/generative-ui#stream-live-ui-surfaces). `Tool.requiresResponse` and `Tool.parseOutput(output)` are the runtime contract behind `tool-response` interactions. `Tool.formatModelOutput?(output, args)` is an optional method returning a string, strict JSON value, or `ToolOutput.content(...)`: when present on a successful tool, the full output is streamed on `tool_result` for UI rendering while the recorded tool result sent to the model uses the formatted value. `createUITool` exposes it as an option, and toolkits, tool indexes, and `@anvia/extensions` wrappers preserve it.

Create a semantic tool catalog with:

```ts
const index = await createToolIndex({
    model: embeddingModel,
    tools: tools,
    topK: 4,
    minScore: 0.72,
    filter,
    content,
    metadata,
    concurrency: 2
});
```

Pass the returned `ToolIndex` directly in `Agent.tools`. `embedTools(...)` returns embedded tool documents without constructing an index. `isToolIndex(...)` identifies the public catalog type. Both `createToolIndex` and `embedTools` also accept toolkits in `tools`; they are flattened, and their instructions are ignored.

Group tools with `createToolkit(definition, options?)` (1.25.0+):

```ts
const billing = createToolkit(
  { name: 'billing', tools: [getInvoice, voidInvoice], instructions: 'Use for invoice questions.' },
  { include: ['get_invoice'], prefix: 'billing_', timeoutMs: 10_000 },
)
```

`createToolkit` returns a frozen `Toolkit` (`{ kind: 'toolkit', name, tools, instructions? }`); `ToolkitDefinition` is the first argument and `ToolkitOptions` the second (`include`, `exclude`, `prefix`, `requiresApproval`, `timeoutMs`, `instructions`). `isToolkit(value)` identifies one. A toolkit is accepted in `Agent.tools`; its instructions are appended after the agent instructions, and its `requiresApproval` option replaces the selected tools' own setting. See [Toolkits](/sdk/tools/toolkits).

`createMiddleware(...)` preserves middleware callbacks for completion requests, completion responses, tool input, and tool output. `createThinkTool(...)` creates a model-visible scratch tool.

## Tool approval

Generated runs return `type: 'interaction'` before a guarded tool executes:

```ts
const pending = await agent.generate({
    prompt: input
})

if (pending.type === 'interaction' && pending.interaction.type === 'tool-approval') {
  const result = await agent.resume(
    pending.continuation,
    {
      type: 'tool-approval',
      approved: reviewer.approved,
      reason: reviewer.reason,
    },
  )
}
```

The continuation must return to the originating agent. Approval is orchestration; authorization still belongs in the tool handler. `createQuestionTool({ name, description })` creates the other first-class interaction boundary for structured free-text or choice questions.

## Generative UI tools

Import from `@anvia/core/ui` (1.27.0+, expanded in 1.28.0). A UI tool is an ordinary `Tool` whose call the client
renders as a component; the declaration is shared by the server and the client, and `createUITool` builds the
runtime tool.

```ts
import { createUITool, defineUITool, showChart } from '@anvia/core/ui'
import { z } from 'zod'

export const getRevenue = defineUITool({
  name: 'get_revenue',
  description: 'Show quarterly revenue for a year.',
  inputSchema: z.object({ year: z.number().int() }),
  outputSchema: z.object({ year: z.number().int(), totalUsd: z.number() }),
})

const revenueTool = createUITool(getRevenue, {
  handler: ({ year }) => ({ year, totalUsd: 1_250_000 }),
})

const chartTool = createUITool(showChart)
```

`defineUITool` is a pure, frozen declaration (`name`, `description`, `inputSchema`, optional `outputSchema`,
optional `requiresApproval`, optional `examples`). A declaration with `outputSchema` needs a `handler` unless it
is created with `requiresResponse: true`, which suspends the run as a `tool-response` interaction instead; an
interactive tool cannot also declare `handler` or `requiresApproval`. A display-only tool answers the model
with `DEFAULT_UI_TOOL_ACKNOWLEDGEMENT`. `createUITool` accepts `formatModelOutput(output, args)` for
display-only, data-backed, and `requiresResponse` tools: the full validated output streams on `tool_result`
for UI rendering, while the recorded tool result sent to the model carries the formatted string, strict JSON
value, or `ToolOutput.content(...)`. The formatter is skipped for failed calls, rejected approvals, and
middleware-replaced results, and applies to resumed `requiresResponse` output.

### Composed UI (`compose_ui`)

`defineComposeUITool(options?)` declares a flat, ID-referenced tree tool with optional `data`, default name
`compose_ui`, `maxDepth` `DEFAULT_COMPOSE_UI_MAX_DEPTH` (6), and `maxNodes` `DEFAULT_COMPOSE_UI_MAX_NODES`
(40). Options are `name`, `description`, `components` (`{ name, inputSchema }[]`), `outputSchema`, `examples`
(`{ input, note? }[]` or `false`), `maxDepth`, and `maxNodes`. The default description states both caps and
binding syntax. Unless `examples: false`, a declaration with `maxDepth >= 2` and `maxNodes >= 4` includes one
built-in worked example rendered into the model-facing description.

Reserved primitive kinds are `stack`, `grid`, `card`, `text`, `metric`, `badge`, `divider`, `tabs`, `list`,
`button`, `input`, `select`, and `checkbox`; registering one as a component, or repeating a component name,
throws a `TypeError`. The generated input schema enforces at least one node, unique node IDs, a `rootId` that
matches a node, no cycles or shared node references, existing child targets (including tab children and list
templates), unique tab IDs, a matching `defaultTabId`, the depth cap, and the node-count cap.
`validateComposedUITree(input, { maxDepth?, maxNodes? })` applies the same checks outside a tool call and
returns an error message or `undefined`. `createComposeUITool(definition, options?)` delegates to
`createUITool`, so it supports `handler`, `requiresResponse: true`, `requiresApproval`, and
`formatModelOutput` under the same rules; declaring `outputSchema` types interactive form submissions.
Composed nodes include dynamic values (`ComposedDynamicValue<T>`), button actions (`send_message`,
`client_action`, `submit_form`), and form controls with `bindPath` and `checks`.

### Data bindings and field checks

A dynamic binding is either `{ $path: string }` (RFC 6901 JSON Pointer into `data`; inside a list item a
pointer without a leading `/` resolves against the item; `@index` resolves to the item index; `~1`/`~0`
escapes decode; forbidden `__proto__`/`constructor`/`prototype` segments resolve to `undefined`) or
`{ $refToolCallId: string, path?: string }` (a prior tool output, optionally dereferenced by JSON Pointer).
`resolveBoundValue(value, context)` resolves one binding, `resolveBoundProps(value, context)` resolves nested
bindings and strips forbidden keys, `resolveJsonPointer(root, pointer)` reads safely, and
`setJsonPointer(root, pointer, value)` returns an immutable copy with array append (`'-'`), `RangeError` for
invalid indices, and `TypeError` for forbidden segments. `parseJsonPointer`, `isDataPathBinding`,
`isToolOutputRefBinding`, and `isDynamicBinding` expose the primitives. Client surfaces supply tool outputs via
`extractToolOutputsFromMessages(messages)` from `@anvia/client`.

`evaluateFieldChecks(value, checks)` returns the first failing message or `undefined` for declarative rules
`required` (fails on `undefined`, `null`, blank strings, and `false`), `minLength`, `maxLength`, `min`, `max`
(empty values skipped; numeric strings accepted), `pattern` (nonempty strings; rejects unsafe/overlong patterns
and inputs over 4,096 characters), and `email` (nonempty strings; max 320 characters). Each rule accepts an
optional `message` overriding its default text.

`parsePartialComposedUITree(raw)` extracts `{ rootId?, data?, nodes, complete }` from a streaming
`compose_ui` JSON string for progressive rendering; completed node objects are returned while the trailing
node is still arriving.

### Mutable UI surfaces and data events

`ANVIA_UI_SURFACE_EVENT` is `'anvia.ui.surface'`. Surface events are `create` (`surfaceId`, `rootId`,
`nodes`, optional `data`, `catalogId`), `update_components` (`surfaceId`, `nodes`, optional `rootId`; merges
nodes by ID), `update_data` (`surfaceId`, optional `path`, `value`; shallow-merges when path is omitted, replaces
root for `'/'`, otherwise uses `setJsonPointer`), and `delete` (`surfaceId`).
`isUISurfaceEvent(value)` validates the event shape and safe pointer paths; `createUISurfaceDataEvent(event)`
wraps one as `{ name, data }`; `applyUISurfaceEvent(surfaces, event)` and
`applyUISurfaceEvents(surfaces, events)` reduce immutably into `Map<string, UISurfaceState>`.

`emitUISurface(context, event, { transient? })` validates the event, strips explicit `undefined` properties,
requires strict JSON, and forwards `{ name: 'anvia.ui.surface', data, transient? }` through
`ToolCallContext.emitData` into the active `agent.stream()` run. It is a no-op during `agent.generate()` and
for direct calls without `emitData`; events are not replayed from durable checkpoints. `agentToClientStream`
auto-forwards agent `data` events; on the client, non-transient events become `data` parts and transient ones
are live-only. `@anvia/client` adds `extractUISurfacesFromMessages`, `applyClientStreamEventToSurfaces`,
`extractLiveUISurfaces`, and `extractToolOutputsFromMessages`, and re-exports the surface/A2UI/catalog helpers.

### Client catalog negotiation

`ANVIA_UI_CATALOG_METADATA_KEY` is `'anvia.ui.catalog'`. `createUICatalogMetadata({ tools, components?,
surfaces?, a2ui? })` builds a JSON metadata object under that key. `readUICatalogFromMetadata(metadata)`
validates and freezes the advertised `UIClientCatalog`, returning `undefined` when missing or invalid.
`filterToolsForUICatalog(tools, uiToolNames, catalog)` always keeps non-UI tools and keeps a UI tool only when
`catalog` is defined and lists its name; `undefined` removes all UI tools. Core does not read request metadata
or filter tools automatically; the application passes the metadata and filters per request.

### A2UI v1.0 adapter

The zero-dependency adapter converts bidirectionally between A2UI v1.0 wire messages and Anvia composed
nodes/surfaces: `isA2UIMessage(value)`, `a2uiComponentsToComposedNodes(components)`,
`composedNodesToA2UIComponents(nodes)`, `a2uiToAnviaSurfaceEvents(messages)`,
`anviaSurfaceToA2UIMessages(surface)` (one `createSurface` snapshot), and `applyA2UIMessages(surfaces,
messages)`. Built-in components (`Column`, `Row`, `Grid`, `Card`, `Text`, `Metric`, `Badge`, `Divider`, `Tabs`,
`List`, `Button`, `TextField`, `ChoicePicker`/`Select`, `CheckBox`) map to Anvia primitives; unknown components
pass through as component nodes with props. `@path` bindings map to `$path`, `@call: '@index'` to
`$path: '@index'`, check rules map to/from `required`, `email`, `regex`/`pattern`, `length`, and `numeric`, and
actions map to/from `send_message`, `submit_form`, and `client_action`; `$refToolCallId` is Anvia-only.
`@anvia/client` adds `A2UI_DATA_EVENT` (`'a2ui'`) and accepts A2UI messages in surface data parts/events.

Values: `defineUITool`, `createUITool`, `DEFAULT_UI_TOOL_ACKNOWLEDGEMENT`, `defineComposeUITool`,
`createComposeUITool`, `validateComposedUITree`, `DEFAULT_COMPOSE_UI_MAX_DEPTH`, `DEFAULT_COMPOSE_UI_MAX_NODES`,
`showChart`, `showTable`, `parsePartialComposedUITree`, `evaluateFieldChecks`, `resolveBoundValue`,
`resolveBoundProps`, `resolveJsonPointer`, `setJsonPointer`, `parseJsonPointer`, `isDataPathBinding`,
`isToolOutputRefBinding`, `isDynamicBinding`, `ANVIA_UI_SURFACE_EVENT`, `isUISurfaceEvent`,
`createUISurfaceDataEvent`, `applyUISurfaceEvent`, `applyUISurfaceEvents`, `emitUISurface`,
`ANVIA_UI_CATALOG_METADATA_KEY`, `createUICatalogMetadata`, `readUICatalogFromMetadata`,
`filterToolsForUICatalog`, `isA2UIMessage`, `a2uiComponentsToComposedNodes`,
`composedNodesToA2UIComponents`, `a2uiToAnviaSurfaceEvents`, `anviaSurfaceToA2UIMessages`,
`applyA2UIMessages`. Types: `DefineUIToolOptions`, `UIToolDefinition`, `CreateDisplayUIToolOptions`,
`CreateDataUIToolOptions`, `ComposedUIInput`, `ComposedUINode`, `ComposedLayoutNode`, `ComposedStackNode`,
`ComposedGridNode`, `ComposedCardNode`, `ComposedTextNode`, `ComposedMetricNode`, `ComposedBadgeNode`,
`ComposedDividerNode`, `ComposedTabsNode`, `ComposedTabItem`, `ComposedListNode`, `ComposedButtonNode`,
`ComposedInputNode`, `ComposedSelectNode`, `ComposedSelectOption`, `ComposedCheckboxNode`,
`ComposedComponentNode`, `ComposedUIToolComponent`, `ComposedLayoutGap`, `ComposedUIAction`,
`ComposedFormOutput`, `DefineComposeUIToolOptions`, `ValidateComposedUIOptions`, `ShowChartInput`,
`ShowTableInput`, `PartialComposedUITree`, `ComposedDynamicValue`, `ComposedUIFieldCheck`,
`DataBindingContext`, `DataPathBinding`, `ToolOutputRefBinding`, `DynamicBinding`, `UISurfaceNode`,
`UISurfaceState`, `UISurfaceEvent`, `UISurfaceCreateEvent`, `UISurfaceUpdateComponentsEvent`,
`UISurfaceUpdateDataEvent`, `UISurfaceDeleteEvent`, `UIClientCatalog`, `A2UIComponent`, `A2UIMessage`,
`A2UIBinding`, `A2UICheckRule`, `A2UIAction`, `A2UICreateSurfaceMessage`, `A2UIUpdateComponentsMessage`,
`A2UIUpdateDataModelMessage`, `A2UIDeleteSurfaceMessage`.

The `tool-response` request and reply join `tool-approval` and `tool-question` in `@anvia/core/agent/interactions`;
the submitted value is validated with `Tool.parseOutput` and recorded as a `ToolOutputResponsePart`
(`type: 'tool-response-response'`) in `@anvia/core/completion`. See
[Generative UI](/sdk/tools/generative-ui).

## Guardrails and lifecycle

`@anvia/core/guardrails` exports `defineGuardrailPolicy`, `defineInputGuardrail`, `defineOutputGuardrail`, and built-in factories under `guardrails`.

Input and output guardrails can allow, block, or rewrite at their supported boundary. `GuardrailPolicyInput` can be configured on the agent and supplemented for one run.

An `AgentLifecycle` can implement:

```ts
const lifecycle = {
  onStart(event) {},
  onStepFinish(event) {},
  onToolStart(event) {},
  onToolFinish(event) {},
  onFinish(event) {},
  onError(event) {},
}
```

`Agent.lifecycle` and the run-level `lifecycle` accept an `AgentLifecycleInput`: one `AgentLifecycle` or, since 1.25.0, a readonly array of them. Array handlers run in order for each event, each awaited with its own snapshot; a throw stops the remaining handlers for that event and fails the run. `normalizeAgentLifecycle(input)` returns one composed lifecycle (or `undefined` for an empty input), and `composeAgentLifecycle(first, second)` composes two, first then second.

Lifecycle callbacks observe stable run boundaries. They are not an authorization substitute and do not replace `requiresApproval`.

## Memory

Import contracts from `@anvia/core/memory`.

```ts
interface MemoryStore {
  readonly inspector?: MemoryInspector
  readonly compaction?: MemoryCompactionCapability
  load(options: { scope: MemoryScope }): Promise<Message[]>
  append(options: MemoryAppendOptions): Promise<void>
  clear(options: { scope: MemoryScope }): Promise<void>
  recordError?(options: MemoryErrorOptions): Promise<void>
}
```

The subpath also exports memory options, scope types, inspector contracts, compaction contracts, `createSummaryMemoryCompactor`, `isMemoryCompactionMessage`, and compaction errors.

`MemoryStore.load()` returns canonical replayable history. `MemoryCompactionCapability.snapshot()`
returns the model-context projection: canonical history before compaction, then the latest summary
checkpoint plus the unsummarized tail. `replacePrefix()` advances that checkpoint atomically and
must not delete or overwrite canonical messages.

Token-aware compaction uses `trigger.afterTokens`, optional `retention.recentTurns` (default `1`),
an optional sync or async `tokenCounter`, and a `compactor`. Deprecated
`retention.recentTokens` remains available as a mutually exclusive migration path. Core exports
`estimateMemoryTokens` as the default provider-neutral estimate; inline image and file data counts as
a bounded 8,000 characters (about 2,000 tokens) regardless of payload size. `createSummaryMemoryCompactor()`
sends no `temperature` unless configured, so models that reject the parameter work by default; set
`temperature: 0` for deterministic summaries. `MemoryCompactionInfo` records original, compacted,
retained, and result token/message counts, attempts, and summary-model usage.
`MemoryCompactionError` includes the provider's error message, keeps the original error as `cause`,
and reports usage accumulated before the failure. `agent.compactMemory({ session })` forces an
eligible prefix compaction and returns `type: 'compacted'` or `type: 'skipped'`.

## Embeddings and vector stores

`@anvia/core/embeddings` exports:

```ts
const { embedding } = await embedText({ model, text })
const { embeddings } = await embedTexts({ model, texts })
const { embedding: sparseQuery } = await embedSparseQuery({ model: sparseModel, query })
const { embeddings: sparse } = await embedSparseTexts({ model: sparseModel, texts })
const { documents: denseDocuments } = await embedDocuments({
  model,
  documents,
  id,
  content,
  metadata,
})
const { documents: hybridDocuments } = await embedDocuments({
  models: { dense: model, sparse: sparseModel },
  documents,
  id,
  content,
  metadata,
})
```

`embedDocuments()` also accepts text-only input: strings and `{ text }` objects are embedded
without `content`, and the hybrid overload takes the same shapes.

It also exports dense, sparse, and hybrid model contracts plus distance helpers. Its option types
include `EmbedTextDocumentsOptions`, `EmbedTextDocumentsBaseOptions`,
`EmbedHybridTextDocumentsOptions`, and `TextLikeDocument`.

`@anvia/core/vector-store` exports `InMemoryVectorStore`, `InMemoryVectorStoreOptions`,
`InMemoryVectorStoreFromDocumentsOptions`, `VectorStore`, `HybridVectorStore`, `createVectorIndex`,
`createVectorSearchTool`, `retrieveDocuments`, `ingestVectorText`, `ingestVectorDocuments`,
`vectorFilter`, `matchesVectorFilter`, `normalizeVectorFilter`, `isVectorFilter`,
`parseVectorInspectCursor`, and `VectorInspectCursorError`.
Its types include `VectorFilter`, `VectorFilterInput`, `VectorFilterShorthand`,
`VectorFilterFieldOperators`, `VectorFilterOperator`, `VectorFilterComparisonOperator`,
`VectorFilterList`, `VectorMetric`, `VectorFusion`, `VectorSearchRequest`, `VectorSearchResult`,
`VectorInspectRequest`, `VectorInspectPage`, `VectorInspectItem`, `VectorStoreUpsertOptions`,
`VectorStoreDeleteOptions`, `VectorReranker`, `VectorRerankOptions`, `VectorIndex`,
`CreateVectorIndexOptions`, `CreateDenseVectorIndexOptions`, `CreateHybridVectorIndexOptions`,
`VectorIndexDocumentInput`, `VectorIndexIngestInput`, `VectorIndexIngestOptions`,
`VectorIndexRetrieveOptions`, `VectorIndexToolOptions`, `VectorIndexContextOptions`,
`VectorIngestGranularity`, `IngestVectorDocumentsOptions`, `IngestVectorTextOptions`, and
`IngestVectorDocumentsResult`.

`createVectorIndex()` binds a store, an embedding model, and retrieval defaults into one handle with
`ensure()`, `validate()`, `ingest()`, `delete()`, `retrieve()`, `asTool()`, and `asContext()`.
Omitting `store` uses a process-local `InMemoryVectorStore`. See
[vector stores](/sdk/knowledges/vector-stores).

```ts
const docsIndex = createVectorIndex({ model: embeddingModel, topK: 4 })

await docsIndex.ingest([{ id: 'support/reset-links', text }])
const hits = await docsIndex.retrieve('How long do reset links last?', { topK: 3 })
await docsIndex.delete('support/reset-links')
```

`retrieveDocuments()` defaults `topK` to `5`. Pass `rerank` with `candidateTopK` (default three
times `topK`) to reorder store matches before the final cut. A result may carry `matchedText`, the
stored chunk text that produced its best score.

`store.delete({ documentIds })` removes records by id; adapters implement it with an optional
`inspect()` for chunk-granularity resolution. Bundled adapter clients also implement
`[Symbol.asyncDispose]()`.

`InMemoryVectorStore` scores with cosine similarity by default. Pass `metric: 'cosine' | 'euclidean'
| 'dotProduct'` to change it. Scores always remain higher-is-better: `euclidean` returns negated
distance, so `minScore` acts as a negative distance threshold, and `dotProduct` returns the raw
inner product. Non-cosine metrics are approximate with an LSH index.

`vectorFilter` builds `eq`, `ne`, `gt`, `gte`, `lt`, `lte`, `in`, and variadic `and`/`or` filters.
`and()` and `or()` take one or more children; `in()` accepts an array of metadata values, and native
adapters reject an empty array.

```ts
const store = InMemoryVectorStore.fromDocuments({
  documents: embedded,
  metric: 'euclidean',
})

const filter = vectorFilter.and(
  vectorFilter.eq('tenantId', 'acme'),
  vectorFilter.ne('status', 'archived'),
  vectorFilter.in('product', ['billing', 'accounts']),
  vectorFilter.gte('revision', 3),
  vectorFilter.lte('revision', 8),
  vectorFilter.or(
    vectorFilter.eq('visibility', 'internal'),
    vectorFilter.gte('priority', 2),
  ),
)

const results = await retrieveDocuments({
  store,
  model: embeddingModel,
  query,
  topK: 5,
  minScore: -0.25,
  filter,
})
```

`inspect({ limit, cursor?, filter? })` pages stored documents. In-memory cursors are opaque decimal
offsets: pass `nextCursor` back unchanged. `parseVectorInspectCursor()` validates the canonical
non-negative safe-integer form, and invalid input throws `VectorInspectCursorError`, a `RangeError`
subclass identifiable with `VectorInspectCursorError.isCursorError(error)`. Other adapters may use
different opaque cursor formats.

For raw text, the ingestion helpers share Core's deterministic document chunking and replace the
complete embedded representation for each stable source ID:

```ts
await ingestVectorText({
  store,
  document: { id: 'incident-42', text, metadata: { tenant: 'acme' } },
  embeddingModel,
  chunking: {
    strategy: 'recursive',
    maxSize: 1_000,
    overlap: 100,
    separators: ['\n\n', '\n', ' '],
  },
})
```

## Documents

`@anvia/core/documents` exports `chunkText`, `chunkTextDocuments`, `DEFAULT_CHUNK_SIZE` (`1000`),
`DEFAULT_CHUNK_SEPARATORS` (`['\n\n', '\n', '. ', ' ']`), and their option/result types. The shared
records are `TextDocument`, `TextDocumentChunk`, `TextDocumentMetadata`, and
`TextDocumentChunkingOptions`. Ingesting without `chunking`, or with `{ strategy: 'none' }`, embeds
each source document as one chunk.

The application owns file discovery, storage reads, document parsing or OCR, upload authorization,
malware scanning, and source IDs. Pass normalized text into Core; provider-specific PDF attachments
are a separate completion capability.

## Structured extraction

Import from `@anvia/core/extractor`.

```ts
const result = await extract({
  model,
  text,
  outputSchema: schema,
  instructions: 'Extract stated facts only.',
  retries,
  temperature,
  maxTokens,
  providerOptions,
})

console.log(result.output)
```

The result includes schema-validated `output`, normalized `content`, cumulative `usage`, and `rawResponse`. Exhausted attempts throw `ExtractionError`.

## Pipelines

Import from `@anvia/core/pipeline`.

```ts
const pipeline = new Pipeline({
  id: 'ticket-triage',
  inputSchema: ticketSchema,
  name: 'Ticket triage',
  description: 'Classifies one support ticket.',
  metadata: { owner: 'support' },
  observability: {
    observers: { telemetry: pipelineObserver },
    primaryTrace: 'telemetry',
    errorPolicy: 'ignore',
  },
})
  .step({
    id: "step-1",
    name: 'Normalize',
    run: ({ input }) => normalizeTicket(input),
  })
  .parallel({
    id: "parallel-1",
    branches: { policy: policyPipeline, signals: signalPipeline },
  })
  .step({
    id: "step-2",
    run: ({ input }) => mergeResults(input),
  })
  .agent({
    id: "agent-1",
    agent: synthesizer,
    suspension: "reject",
    request: ({ input }) => ({ prompt: String(input) }),
  })
```

`Pipeline` is immutable; each composition method returns a new typed pipeline. Public composition methods are `step`, `compose`, `parallel`, `route`, `agent`, `extract`, and `decide`; `compose({ id, pipeline })` nests another pipeline as a single stage.

`decide({ id, model, state, questions, retries?, providerOptions? })` returns the typed
`DecisionResult`. `route({ id, model, question, state, branches, retries?, providerOptions? })`
asks one `choice` question and runs only the branch keyed by the selected option; branches must
match the options exactly. Its output is `RouteOutput<Branches>`: `{ branch, answer, usage?, output }`,
discriminated by `branch`. Route branch graph nodes carry `branchOf: 'route'`, parallel branch
nodes carry `branchOf: 'parallel'`, and route edges are labelled with the option key. See
[Decisions and routing](/sdk/pipelines/decisions-and-routing).

```ts
const result = await pipeline.run({
  input,
  trace: { sessionId },
  observer,
  failOnObserverError: false,
})

console.log(result.trace)

await pipeline.runBatch({
  inputs,
  concurrency: 4,
})

const graph = pipeline.graph()
```

Constructor-level `observability` configures named run and stage observers. `primaryTrace` selects
which observer contributes `result.trace`; `errorPolicy` is `'ignore'` by default and can be set to
`'throw'`. For Agent stages, Core propagates the stage trace only when the Pipeline and Agent
`primaryTrace` names match.

The `observer` passed to `run()` is the separate `PipelineRunObserver` stage-event sink.
`failOnObserverError` applies only to that sink.

`PipelineRunEvent` keeps the `stage_started`, `stage_completed`, and `stage_failed` names. `stage_started`
carries the stage `input`, `stage_completed` carries `durationMs` and the stage `output`, and `stage_failed`
carries `durationMs` and `error`. The payloads are optional so a sink can consume older shapes.

The subpath exports graph and stage metadata plus `PipelineObserver`, `PipelineRunObservation`,
`PipelineStageObservation`, their lifecycle argument types, `PipelineObservabilityOptions`,
`PipelineTraceOptions`, `PipelineTraceInfo`, `PipelineRunObserver`, run-event types, batch options,
`PipelineDecideOptions`, `PipelineRouteOptions`, `PipelineRouteBranches`, `RouteOutput`, and
`PipelineObserverDispatchError`.

## Media

Use the direct helpers from their capability subpaths:

```ts
const image = await generateImage({
    prompt: prompt,
    model: imageModel,
    width: 1024,
    height: 1024,
    providerOptions,
    retries
})
```

```ts
const speech = await generateSpeech({
    text: text,
    model: audioModel,
    voice: 'alloy',
    speed: 1,
    providerOptions,
    retries
})
```

```ts
const transcript = await transcribe({
    audio: {
        data: audioBytes,
        filename: 'recording.wav'
    },
    model: transcriptionModel,
    language: 'en',
    prompt,
    temperature: 0,
    providerOptions,
    retries
})
```

Model, request, response, result, and retry types are exported from `@anvia/core/image-generation`, `@anvia/core/speech-generation`, and `@anvia/core/transcription`.

## MCP and skills

`@anvia/core/mcp` exports only `isMcpTool` and the lightweight `McpServer`, `McpTool`, and
`McpServerInfo` types used by `Agent`. Connection ownership, transports, discovery, result mapping,
and cleanup live in the optional [`@anvia/mcp`](/packages/mcp) package.

The built-in HTTP transport has an explicit configuration boundary. `McpStreamableHttpTransport` is
exported from `@anvia/mcp`, not from Core:

```ts
type McpStreamableHttpTransport = {
  type: 'streamableHttp'
  url: string | URL
  ssrfProtection?: 'strict' | 'disabled'
  headers?: Readonly<Record<string, string>>
  authProvider?: OAuthClientProvider
  reconnectionOptions?: StreamableHTTPReconnectionOptions
  sessionId?: string
}
```

`headers` applies string values only to the exact MCP endpoint. Redirects fail, OAuth traffic receives none of those headers, and transport-owned protocol headers cannot be overridden. Arbitrary `requestInit` is not supported. A static `Authorization` header and `authProvider` are mutually exclusive.

Streamable HTTP accepts `ssrfProtection?: 'strict' | 'disabled'` and defaults to `'strict'`. Use the explicit opt-out only for an application-owned local or private endpoint:

```ts
import { McpClient } from '@anvia/mcp'

const localMcp = new McpClient({
  name: 'local',
  transport: {
    type: 'streamableHttp',
    url: 'http://localhost:3000/mcp',
    ssrfProtection: 'disabled',
  },
})
```

See [MCP transport configuration](/sdk/advanced/mcp/transports#streamable-http) for header scoping and SSRF guidance.

`@anvia/core/skills` exports `skill.local(...)`, `loadSkills(...)`, `SkillSet`, and validation types.

## Streaming helpers

`@anvia/core/streaming` exports `toReadableStream(events, options?)`, which converts an async iterable into JSONL bytes. `options.errorSerialization: 'anvia'` opts in to a safe terminal error envelope (`type`, `error`, optional `usage`); the default keeps generic `JSON.stringify` behavior. See [errors and cancellation](/sdk/streaming/errors-and-cancellation#_5-serialize-terminal-errors-safely-as-jsonl).

## Typed decisions

`@anvia/core/decision` (also exported from the Core root) provides provider-neutral typed decisions. Build a question with `choice`, `multiLabel`, `score`, or `check`, run it with `decide({ model, state, questions })`, or run many with `decideBatch({ model, inputs, concurrency })`, which returns results in input order with per-item retries and cancellation. A model that cannot answer a question kind throws `DecisionCapabilityError`; malformed provider answers throw `DecisionProviderOutputError`, and provider refusals throw `DecisionRefusalError` with application question names and the raw response. See [Typed decisions](/sdk/decisions) for questions, answers, execution, batches, custom decision models, and errors, and [`@anvia/jev`](/packages/jev) or [OpenAI decisions](/packages/openai/decisions) for provider adapters.

## Redaction

`@anvia/core/redaction` exports the shared PII-redaction implementation used by the Lens and
Langfuse adapters:

```ts
import { createRedactor, DEFAULT_PATTERNS } from '@anvia/core/redaction'

const redactor = createRedactor({ replacement: '<redacted>' })
const safeValue = redactor.redact(value)
```

The subpath also exports `Redactor`, `RedactionOptions`, and `RedactionPattern`. A redactor returns
non-mutating copies and provides `redactString()`, `redactObject()`, `redactMessages()`, and
`patternNames()`. Custom `patterns` replace the defaults rather than extending them. Default patterns
cover email addresses, validated payment cards, IPv4 addresses, standalone phone-number runs, JWTs,
common API-key prefixes, bearer tokens, complete and truncated PEM private keys, and context-labelled AWS
secret access keys. An arbitrary bare 40-character string is not treated as an AWS secret: the pattern needs a
`secret_access_key`-style label. This is pattern matching, not a guarantee that every secret is found. Traversal marks circular references and values deeper
than 16 levels instead of exporting them unchanged. The `data` string of an object whose `type` is `base64`, `data` (1.25.0+), `encrypted`, `image`, or `redacted` is treated as encoded content and passed through unredacted, so do not place readable sensitive text in such fields.

Provider adapters also validate a provider-executed tool's normalized shape with
`assertProviderToolShape(tool)`, which throws on a definition the durable or streaming paths cannot persist.

## Observability

`@anvia/core/observability` exports the observer contracts for runs, model generations, and tools, along with trace options and `AgentObserverDispatchError`. Observer implementations come from integrations such as `@anvia/lens`, `@anvia/langfuse`, and `@anvia/otel`.

Attach observers to the agent and supply request identity through the run's `trace` option:

```ts
const result = await agent.generate({
    prompt: input,
    trace: {
        name: 'support-reply',
        userId,
        sessionId,
        tags: ['support'],
        metadata: { channel: 'web' },
    }
})
```

## Evaluations

`@anvia/core/evals` exports `defineEvalSuite`, `defineMetric`, `runEvalSuite`, built-in metrics, judge helpers, reporters, result formatters, and evaluation case/run types.

Use the [production evaluations guide](/examples/production/evaluations) for suite construction and reporter lifecycle. Use the package source for an exhaustive symbol list tied to the installed version.

### Evaluation assertions and interaction targets

Import these APIs from `@anvia/core/evals`:

| API | Contract |
| --- | --- |
| `defineEvalCases(cases)` | Preserve literal case IDs and input/expected types. |
| `defineEvalExpectations(suite, expectations)` | Type-check case and metric names. |
| `assertEvalTotals(result, expected)` | Check specified metric/case counts. |
| `assertEvalOutcomes(result, expected)` | Check per-case metrics; unspecified required metrics default to pass. |
| `EvalAssertionError` | Assertion failure with `mismatches: string[]`. |
| `evalExitCode(result, expectations?)` | Compute `0`, `1`, or `2` without changing process state. |
| `runEvalCli(options)` | Run, print, and optionally raise the process exit code. `failOnRegression` (default `true`) lets a baseline regression raise the code to `1`. |
| `formatEvalResult(result, options?)` / `printEvalResult(result, options?)` | Format or write pretty/JSON/quiet output with optional truncation and redaction. |
| `agentEvalTarget({ agent, request?, interactions?, output? })` | Map inputs, resume with a bounded responder, select completed output. `request` is required only when a case input is not a string. |
| `AgentEvalSuspensionError` | Missing responder or exhausted response limit; inspect `result`. |
| `agentEvalTarget(agent)` | Short form for string-prompt cases; the adapter sends `{ prompt: input }`. |
| `createJudgeMetrics({ model, ...defaults })` | Share one judge model and defaults (`retries`, `temperature`, `includeReason`, `strictMode`, `required`) across the judge metrics, with `model` optional per metric. |
| `llmJudge`, `llmScore`, and task-specific judge metrics: `temperature?` | Since 1.24.1, judges omit `temperature` unless set. Models declaring `temperature: false` (Anthropic) reject it with `CompletionCapabilityError`. |
| `EvalOutcome.fromError(error, kind?)` | Build an `invalid` outcome; without `kind`, infer `timeout`, `provider` (provider SDK errors, HTTP 4xx/5xx), `configuration` (`CompletionCapabilityError`), or `metric`, and append the direct cause message to the reason. |
| `EvalInvalidKind` | `target`, `metric`, `configuration`, `provider`, or `timeout`. |
| `createMemoryEvalCache()` / `createFileEvalCache(path)` / `cachedEvalTarget(target, cache)` | Reuse target outputs; a hit reports `cached: true` and restores the recorded duration. |
| `defaultEvalCacheKey(testCase, trial)` | The default cache key: case id, trial, and serialized input. |
| `loadEvalCases(path, { format?, autoId?, schema? })` | Load cases from JSON, `{ cases }`, or JSONL/NDJSON with optional Zod validation. |
| `saveEvalResult(path, result, options?)` / `loadEvalResult(path)` | Persist and reload a baseline snapshot. |
| `compareEvalResults(baseline, candidate, options?)` | Classify regressions, improvements, added/removed cases, missing metrics, and metric deltas. |
| `compareEvalTargets({ targets, baselineTarget?, scoreTolerance?, ...suite })` | Run several targets over one case set and compare each with a baseline target; `scoreTolerance` is forwarded to each comparison. |
| `assertEvalPassed(result, expectations?)` | Throw `EvalAssertionError` with per-metric or per-expectation details. |
| `parseEvalCliArgs(argv)` | Parse CLI flags into suite overrides without running a suite. |

See [expectations](/sdk/evaluations#assert-intentional-negative-cases) and the
[offline interaction example](/sdk/evaluations#respond-to-agent-interactions-in-evaluations).

## Message and interaction boundary validation

`@anvia/core` and `@anvia/core/completion` export `createMessageSchema({ metadataSchema })`,
`isMessage(value)`, `parseMessage(value)`, `parseMessages(value)`, `messageSchema`, and
`messagesSchema`. A custom metadata schema still permits absent metadata; `isMessage` checks the
standard contract only. See [metadata validation](/sdk/messages/roles#validate-application-metadata).

`@anvia/core/agent/interactions` exports `agentContinuationSchema`,
`agentInteractionRequestSchema`, `agentInteractionResponseSchema`, `parseAgentContinuation`,
`parseAgentInteractionRequest`, `parseAgentInteractionResponse`, and
`assertAgentInteractionResponse(request, response)`, plus the continuation/request/response and
question types. Parsing checks shape; the assertion matches answers to the request. See the
[server boundary example](/sdk/agents/interactions#validate-stored-continuations-and-incoming-responses).

## Custom completion controls and context accounting

| API | Public import path | Contract |
| --- | --- | --- |
| `defineCompletionModelControls(controls)` | root or completion | Validate/freeze typed select controls. |
| `REASONING_EFFORT_CONTROL_ID` | root or completion | Standard control ID `reasoningEffort`. |
| `mergeCompletionControlValues(defaults, overrides)` | completion | Merge string values; overrides win, no option validation. |
| `assertCompletionControlsSupported(model, values)` | completion | Reject unknown IDs/unsupported options. |
| `assertCompletionRequestSupported(model, request, options?)` | completion | Check request controls and capabilities, including optional streaming. |
| `resolveModelContextLimits(modelId, catalog, override?)` | root or completion | Override, exact catalog entry, or undefined. |
| `calculateContextUsage(usage, modelInfo)` | root or completion | Input-token context-window snapshot, or undefined. |
| `withContextUsage(response, modelInfo)` | root or completion | Attach usable context accounting to a response. |

For the per-segment input split, `@anvia/core/context` exports `CONTEXT_SEGMENT_IDS` and `isContextBreakdown`, and its estimator accepts `skillInstructions` and `skillToolNames` to fill the `skills` segment (`Agent` detects skills automatically). See [Context](/sdk/agents/context).

Here root means `@anvia/core`; completion means `@anvia/core/completion`. Types include
`CompletionModelControls`, `CompletionModelSelectControl`, `CompletionControlValues`,
`CompletionModelControlsOf`, `ModelContextLimits`, `CompletionModelInfo`, and `ContextUsage`.
See the [complete custom model](/sdk/providers/model-boundary#_7-declare-controls-in-a-custom-model).

## Provider and adapter error reference

| Public class | Import path | Trigger and diagnostic fields |
| --- | --- | --- |
| `CompletionProviderOutputError` | root or completion | Invalid/incomplete provider contract; `code`, `kind`, optional `toolCallId`, `finishReason`, `usage`; no raw arguments. |
| `AgentRunBlockedError` | root or agent | Completed-output adapter received blocked outcome; `result`. |
| `AgentToolSuspensionError` | root or agent | Agent-as-tool received an interaction; `result`. |
| `AgentStreamClosedError` | root or agent | Steering after input closed. |
| `PipelineAgentSuspensionError` | pipeline | Agent stage received an interaction; `result`. |
| `AgentEvalSuspensionError` | evals | Missing/exhausted eval responder; `result`. |
| `ToolNotFoundError`, `ToolJsonError`, `ToolCallError` | tool | Registry/JSON/execution failure; `toolName` or `cause`. |
| `ToolResultSerializationError` | tool | Unsupported normalized result; raw `output`. |

Paths above mean `@anvia/core` and `@anvia/core/{completion,agent,pipeline,evals,tool}` respectively.
`COMPLETION_PROVIDER_OUTPUT_ERROR_CODE` is exported with the provider error. Full outcomes, raw
outputs, and causes need application redaction. See [provider kinds and retry policy](/sdk/structured-output/validation-errors#_4-handle-invalid-provider-output),
[adapter behavior](/sdk/agents/errors-and-limits#_6-distinguish-outcomes-from-adapter-errors),
and [tool normalization](/sdk/tools/validation-and-execution#public-tool-errors).

## Memory scope keys

`createMemoryScopeKey({ scope, includeUserId?, metadataKeys? }): string` is exported from
`@anvia/core` and `@anvia/core/memory`. `CreateMemoryScopeKeyOptions`, `MemoryScopeKeyOptions`, and
`MemoryScopeKeyResolver` are exported from the memory subpath. The helper derives an ordered JSON
key; it does not authorize a scope or enforce required tenant metadata. See the
[complete custom-store factory](/sdk/memory/custom-stores#_6-reuse-the-official-scope-key-helper)
for applying the same policy to canonical data, errors, inspection, and compaction.

## Integration utility reference

These exported utilities support adapter, reporter, and presentation code. Import them from the
specified public subpath; a discriminator or formatter is not a complete validation boundary.

| Subpath after `@anvia/core/` | Utilities and behavior |
| --- | --- |
| `completion` | `normalizeDocuments(documents)` returns a user message or undefined for an empty list; `formatDocument(document)` renders text with file/metadata markers, not an escaped security envelope. |
| `completion` | `reasoningDisplayText(reasoningOrDetails)` joins visible text/summary details; `textFromAssistantContent(parts)` joins text parts. Neither decrypts reasoning or redacts content. |
| `completion` | `isStreamingCompletionModel(model)` checks for a streaming method; `isProviderTool(value)` checks the provider-tool shape and JSON-safe configuration. |
| `agent` | `isVectorContext(value)` checks the context marker, store search method, and model presence; it does not probe the store or model. |
| `tool` | `isQuestionTool(tool)` checks the question-tool marker; `parseToolArgs(rawJson)` parses strict JSON but does not apply a tool's input schema. |
| `tool` | `normalizeToolResultOutput(value)` returns normalized text/JSON/content or throws `ToolResultSerializationError`; `toolResultContentToText(parts)` renders text and file media-type placeholders. |
| `evals` | `selectPromptOutput(args)` requires an output object with a string `output` field. |
| `evals` | `resolveEvalTraceRef({ output?, input?, metadata? })` selects a trace from output, input, then metadata; `defaultEvalTraceSelector(args)` applies that order to a case. |
| `evals` | `projectEvalOutcome(outcome, dataType, projectScore?)` maps outcomes/scores into reporter projections, with optional numeric/categorical fields and explanation. |
| `evals` | `EvalTimeoutError.timeoutMs` identifies case timeout; suite cancellation rejects with its abort reason (`EvalAbortError` when no reason is available). `EvalFailFastError` has `caseId`, `outcome`, `caseResult`, and `partialResults`; `EvalReporterDispatchError` has `phase`/aggregate `errors`. |
| `redaction` | `passesLuhn(digits)` checks a digit-string checksum only; it does not establish a valid card, issuer, ownership, or permission. |

Low-level `runInputGuardrails`, `runOutputGuardrails`, `normalizeGuardrailPolicies`,
`appendGuardrailPolicies`, and `hasEnforcedOutputGuardrails` are exported from
`@anvia/core/guardrails` for runtime integrators. Ordinary applications use
[policies attached to Agents](/sdk/guardrails); separate tutorials for these runtime helpers are
intentionally excluded from the coverage inventory.

### Embedding distances

Import these numerical functions from `@anvia/core/embeddings`:

| Function | Result |
| --- | --- |
| `dotProduct(left, right)` | Sum of pairwise products. |
| `cosineSimilarity(left, right)` | Normalized dot product; returns zero if either magnitude is zero. |
| `angularDistance(left, right)` | `acos(clampedCosine) / PI`. |
| `euclideanDistance(left, right)` | Square root of summed squared differences. |
| `manhattanDistance(left, right)` | Sum of absolute differences. |
| `chebyshevDistance(left, right)` | Maximum absolute difference; zero for empty vectors. |

Dimensions must match. These functions do not validate finite elements or normalize a store's
score semantics; use vectors from a compatible embedding model.

```ts anvia-check embedding-utilities-example
import { cosineSimilarity, euclideanDistance } from '@anvia/core/embeddings'

const similarity = cosineSimilarity([1, 0], [1, 0])
const distance = euclideanDistance([0, 0], [3, 4])
console.log(similarity, distance) // 1, 5
```

See the contributor [SDK coverage review](/sdk-coverage) for the entrypoint map, tested feature
inventory, explicit exclusions, and validation scope.

## Observer failure reporting and question defaults

`AgentObservabilityOptions.onObserverError?: AgentObserverErrorHandler` receives
`AgentObserverFailureReport` (`phase`, `observer`, original `error`) for swallowed observer failures.
The default reports to `console.error`; use a no-op to silence it. Handler promises are not awaited,
and handler errors cannot fail the run. These types are exported from `@anvia/core/observability`.
See [Observability](/sdk/observability#route-observer-failures).

`createQuestionTool()` accepts omitted options and defaults to `ask_user` with built-in model
instructions. `DEFAULT_QUESTION_TOOL_NAME` and `DEFAULT_QUESTION_TOOL_DESCRIPTION` are exported
from the root and `@anvia/core/tool`. New calls require 1–4 questions, unique nonblank IDs, and
nonblank text. Choices, when supplied, require 2–4 entries with unique nonblank values and nonblank
labels. Input strings are trimmed. Free-text questions cannot set `allowCustom: false`. Existing
stored interactions retain their previous parsing rules. See [Interactions](/sdk/agents/interactions).
