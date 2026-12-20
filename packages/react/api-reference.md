# Hook API reference

These hooks and their state types are exported from `@anvia/react`. Create transports with
`@anvia/client`. Component families live in the
[primitives API reference](/packages/react/primitives-api-reference).

```ts
import {
  useChat,
  useChatUISurfaces,
  useCompletion,
  useComposedUIRenderer,
  useDurableChat,
  useGenerativeUI,
  useSmoothStreamItems,
  useSmoothStreamText,
  useToolOutputs,
  useToolUIResponse,
  useUISurfaces,
} from '@anvia/react'
import { useGraphExplorer } from '@anvia/react/graph-explorer'
import { createHttpClientTransport } from '@anvia/client'
```

## `useChat`

```ts
const chat = useChat({
  transport,
  initialMessages,
  resume: { key, storage, auto },
  suggestions,
  onEvent,
  onError,
  maxRetainedEvents,
})
```

`transport` is required and follows `ClientTransport<ClientStreamRequest, Data, Metadata>`. Chat status is `'ready' | 'submitted' | 'streaming' | 'waiting' | 'error'`; `waiting` means a suspended interaction is awaiting a response.

The result exposes readonly `messages`, `events`, `runUsage`, `contextUsage`, `suggestions`, `status`, `error`, `text`, `streamId`, and `isResuming`, plus:

```ts
chat.setMessages(next)
await chat.sendMessage({ text, attachments, metadata })
await chat.regenerate()
chat.stop()
chat.reset()
await chat.resume()
chat.interactions.all
chat.interactions.pending
chat.respondingInteractions
await chat.respondToInteraction({
  interactionId,
  response: { type: 'tool-approval', approved: true },
})
```

For a structured question, pass `{ type: 'tool-question', answers: [{ questionId, value }] }` as the response, and for a user-submitted tool value, such as a generative UI form, pass `{ type: 'tool-response', output }`. The pending entry contains the complete `AgentInteractionRequest` under `request`.

`maxRetainedEvents` bounds how many of the newest events the hook keeps. It is a positive safe integer and is
unbounded by default. It truncates the retained event list, not the transcript or `messages`; `onEvent` still
receives every event.

`runUsage` holds the aggregate `Usage` for the latest run; the hook refreshes it from `run_end` and `error` events while per-message usage stays on each assistant message. `contextBreakdown` holds the latest run's scaled segment split, taken from `message_end`, `turn_end`, and `run_end` frames or from a replayed message's `generation`.

## `useHumanInput`

```ts
import { useHumanInput } from '@anvia/react'

const { approvals, questions, responses } = useHumanInput()
```

`useHumanInput()` reads the chat controller from `ChatProvider` and groups `chat.interactions` by
request type. `approvals`, `questions`, and `responses` each contain `all` and `pending` arrays of
`ClientInteraction` values whose `request` is the matching `AgentInteractionRequest`. `responses`
holds the `tool-response` requests of interactive — usually generative UI — tools.

`HumanInputPrimitive.Panel` and `HumanInputPrimitive.Status` cover all three collections: `Panel`
renders approvals, questions, and responses (respecting its `filter`), and `Status` counts pending
items across all three. Render responses with `HumanInputPrimitive.Responses`/`Response` or a
custom component from `responses.pending`, and submit with
`chat.respondToInteraction({ interactionId: item.request.id, response: { type: 'tool-response', output } })`.
For an interactive UI tool, `useToolUIResponse()` in the next section correlates the pending
interaction by `toolCallId`, validates the output, and prevents duplicate submits. See
[generative UI](/sdk/tools/generative-ui) for the widget and form flow.

## `useDurableChat`

`useDurableChat({ transport, ...useChatOptions })` returns the same result as `useChat()` plus `run`:

```ts
const chat = useDurableChat({ transport })
chat.run.id       // durable run ID, undefined before the first send
chat.run.status   // durable status, independent of chat.status
await chat.run.steer(input)
await chat.run.cancel()
await chat.run.retry()
await chat.run.resolveTool(operationId, output)
await chat.run.resolveMemoryWrite(operationKey, 'applied')
```

The transport must come from `@anvia/client/durable-chat` or expose an equivalent `controller`. Create it once,
not on every render. See [Durable chat hook](/packages/react/durable-chat).

## `useCompletion`

```ts
const completion = useCompletion({
  transport,
  initialInput,
  initialCompletion,
  onEvent,
  onError,
})

await completion.complete({ prompt, metadata })
await completion.submit()
completion.stop()
completion.reset()
```

The hook also exposes `completion`, `input`, `setInput`, `status`, `error`, `events`, `usage`, and `contextUsage`. It accepts `maxRetainedEvents` with the same bounded-retention behavior as `useChat`. `usage` is the `Usage` reported by the latest run and is replaced by each `complete()` call.

## Stream smoothing

`useSmoothStreamText(content, lifecycle)` paces append-only text. `useSmoothStreamItems(items, { ...lifecycle, adapter })` preserves item ordering while pacing text in keyed items. Both return a `flush()` method.

## Generative UI hooks

These hooks are exported from `@anvia/react/ui` and re-exported from the `@anvia/react` root. The
chat-wired hooks read the active controller from `ChatProvider`; `useUISurfaces()` and
`useToolOutputs()` operate on any `UIMessage[]`. Component and renderer signatures are in the
[primitives API reference](/packages/react/primitives-api-reference#chat-wired-generative-ui-hooks).

### `useToolUIResponse`

```ts
const response = useToolUIResponse(definition, toolCallId)
response.interaction
response.status        // interaction status, or 'none'
response.isPending
response.isSubmitting
response.error
await response.submit(output)
```

`definition` is a `UIToolDeclaration` (such as the result of `defineUITool`) and `toolCallId`
identifies the UI tool part. The hook finds the matching pending `tool-response` interaction from
`useHumanInput().responses` (falling back to the latest matching interaction), validates `output`
against `definition.outputSchema` when one is declared, and calls
`chat.respondToInteraction({ interactionId, response: { type: 'tool-response', output } })`.
`submit()` returns `true` on success and `false` when there is no pending interaction, validation
fails, or another submit is in flight; failures also set `error`. `isSubmitting` stays true while
the hook or the chat controller is submitting that interaction. The error clears when `toolCallId`
or the matched interaction id changes.

```ts anvia-check
import { defineUITool } from '@anvia/core/ui'
import { useToolUIResponse } from '@anvia/react'
import { z } from 'zod'

const confirmSchedule = defineUITool({
  name: 'confirm_schedule',
  description: 'Ask the user to choose a slot.',
  inputSchema: z.object({ slots: z.array(z.string()) }),
  outputSchema: z.object({ selectedSlot: z.string() }),
})

export function useScheduleResponse(toolCallId: string) {
  const response = useToolUIResponse(confirmSchedule, toolCallId)

  return {
    isPending: response.isPending,
    isSubmitting: response.isSubmitting,
    error: response.error,
    submit: response.submit,
  }
}
```

### `useComposedUIRenderer`

```ts
const renderComposed = useComposedUIRenderer(
  declaration,
  components,
  renderers,
  options,
)
```

`useComposedUIRenderer` is the chat-wired wrapper around `createComposedUIRenderer`. It memoizes the
renderer and automatically:

- merges `useToolOutputs(chat.messages)` with any extra `options.toolOutputs` for `$refToolCallId`
  bindings;
- dispatches `{ type: 'send_message', prompt }` button actions through `chat.sendMessage({ text: prompt })`
  unless `autoSendMessage: false`, reporting rejections through `onActionError`;
- submits a valid `submit_form` action to the matching pending `tool-response` interaction for the
  tool part's `toolCallId` unless `autoSubmitToolResponse: false`, validating values against the
  declaration's `outputSchema` first; validation or transport failures are reported through
  `onSubmitError(error, part)`, and a validation failure skips `onSubmitForm`. Duplicate submits are
  blocked while one is in flight or the chat is responding to that interaction.

`options` accepts the `CreateComposedUIRendererOptions` fields except `toolOutputs` (which is
replaced by the merged map above), plus `autoSendMessage`, `autoSubmitToolResponse`,
`onSubmitError`, and `onActionError`. `onAction` and `onSubmitForm` still run with the originating
part as their third argument.

### `useGenerativeUI`

```ts
const ui = useGenerativeUI({
  tools,
  renderers,
  toolOptions,
  compose: { declaration, components, renderers, options },
  layouts,
  autoSendMessage,
  onSurfaceAction,
  onActionError,
})
ui.renderToolUI
ui.surfaces
ui.toolOutputs
ui.handleSurfaceAction(action, context)
```

`useGenerativeUI` combines the Level 1 tool renderer and the composed renderer into one
`renderToolUI` function using `composeToolUIRenderers`. If neither `tools`/`renderers` nor
`compose` is configured, `renderToolUI` returns `null`. `toolOptions` accepts
`CreateToolUIRendererOptions`; this hook enables the tool error boundary by default. `compose`
configures `useComposedUIRenderer` with the shared `layouts` override (compose-local `options`
cannot set `layouts`); the top-level `autoSendMessage` and `onActionError` also act as defaults for
compose options when those are omitted. `surfaces` is the live surface map from
`useChatUISurfaces()`, and `toolOutputs` is from `useToolOutputs(chat.messages)`.

`handleSurfaceAction(action, context)` is intended for `UISurfaceRenderer`'s `onAction`: it
automatically dispatches `{ type: 'send_message', prompt }` surface actions through
`chat.sendMessage({ text: prompt })` unless `autoSendMessage: false`, reports failures through
`onActionError`, and then calls `onSurfaceAction(action, context)`. Other action types are passed to
`onSurfaceAction` only.

```ts anvia-check
import { defineUITool } from '@anvia/core/ui'
import { useGenerativeUI } from '@anvia/react'
import { z } from 'zod'

const showStatus = defineUITool({
  name: 'show_status',
  description: 'Show a short status line.',
  inputSchema: z.object({ text: z.string() }),
})

export function useStatusUi() {
  return useGenerativeUI({
    tools: [showStatus],
    renderers: {
      show_status: (state) =>
        state.status === 'ready' || state.status === 'complete' ? state.input.text : null,
    },
  })
}
```

### `useChatUISurfaces`, `useUISurfaces`, and `useToolOutputs`

```ts
const liveSurfaces = useChatUISurfaces()
const persistedSurfaces = useUISurfaces(messages)
const toolOutputs = useToolOutputs(messages)
```

`useChatUISurfaces()` reads the active chat and combines persisted `anvia.ui.surface` and `a2ui`
data parts from `chat.messages` with transient live surface updates from `chat.events` in
chronological order. `useUISurfaces(messages)` and `useToolOutputs(messages)` are memoized pure
helpers over a message list: `useUISurfaces` reduces persisted surface parts into a map of active
`UISurfaceState` values, and `useToolOutputs` collects completed tool outputs keyed by
`toolCallId`. Render surfaces with `UISurfaceRenderer` or `A2UISurfaceRenderer` from
`@anvia/react/ui`.

```ts anvia-check
import type { UIMessage } from '@anvia/client'
import { useToolOutputs, useUISurfaces } from '@anvia/react'

export function useMessageSurfaces(messages: readonly UIMessage[]) {
  return {
    surfaces: useUISurfaces(messages),
    toolOutputs: useToolOutputs(messages),
  }
}
```

## `useGraphExplorer`

```ts
import { useGraphExplorer } from '@anvia/react/graph-explorer'

const explorer = useGraphExplorer({
  explore,
  initialResult,
  initialQuery,
  searchText,
})
```

`explore` is required and matches `GraphExplorer['explore']` from the optional `@anvia/graph` peer. The controller exposes readonly `nodes`, `nodeById`, `relationships`, `truncated`, `selectedNodeId`, `selectedNode`, `query`, `matchedNodeIds`, and `error`, with `status` of `'idle' | 'loading' | 'ready' | 'error'`, plus:

```ts
await explorer.explore({ mode: 'overview' })
await explorer.expandNode(nodeId, options)
await explorer.refresh()
explorer.selectNode(nodeId)
explorer.setQuery(query)
explorer.stop()
explorer.reset()
```

Overview results replace the current graph; `expand` results merge by node and relationship ID. Starting a request aborts the previous request, `refresh()` repeats the latest overview with a fresh abort signal, and `expandNode()` inherits the latest successful overview's filters and limits (`nodeTypes`, `relationships`, `includeProvenance`, `maxNodes`, `maxRelationships`) unless overridden. `matchedNodeIds` matches `query` against `searchText` output for local search. The entry point also exports `mergeGraphExploreResults()` and `graphExplorerNodeMatches()`, and the `GraphExplorerController`, `GraphExplorerExpandNodeOptions`, `GraphExplorerStatus`, and `UseGraphExplorerOptions` types.

## Related client API

Use `createHttpClientTransport({ endpoint, format, headers, body, fetch, init })` for HTTP or `createDirectClientTransport({ handler })` for an in-process stream. Public `UIMessage`, client-event, attachment, protocol, and transport types come from `@anvia/client`.

Generative UI tool renderers (`createToolUIRenderer`, `composeToolUIRenderers`,
`createComposedUIRenderer`), surface renderers (`UISurfaceRenderer`, `A2UISurfaceRenderer`),
`ToolUIErrorBoundary`, and their components are not hooks; they are documented in the
[primitives API reference](/packages/react/primitives-api-reference) and in
[generative UI](/sdk/tools/generative-ui).
