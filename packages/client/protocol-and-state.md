# Protocol and state

The public stream protocol is always framed as `anvia.client.v3`. `createHttpClientTransport()` validates the response protocol header, frame sequence, stream identity, and monotonically increasing event IDs before yielding application events.

## Request union

```ts
type ClientStreamRequest =
  | {
      type: 'messages'
      messages: readonly Message[]
      metadata?: JsonObject
      resume?: ClientStreamCursor
    }
  | {
      type: 'interaction_response'
      interactionId: string
      response: AgentInteractionResponse
      metadata?: JsonObject
      resume?: ClientStreamCursor
    }
```

`UIMessage[]` is client state; it does not cross the server boundary. Convert deliberately with `uiMessagesToMessages()` and `messagesToUIMessages()`.

## Interactions

`ClientInteraction` records the public interaction request, originating run ID, and `pending`, `responded`, or `cancelled` status. A response addresses the interaction by ID. The server owns the continuation, verifies the caller, claims it once, and rejects unknown, expired, already-used, or mismatched responses.

## State reduction

`applyClientStreamEvent(messages, event)` applies canonical events to `UIMessage[]`. Runtime status, usage, context usage, and trace correlation live in `UIMessage.generation`; app-owned metadata round-trips separately.

The stream adapters emit one `text_start`, its `text_delta` frames, and a `text_end` per text part, so an assistant message can hold several text parts: a turn whose provider sent two messages ends with two parts instead of one joined part. The durable chat transport instead puts a message's deltas in a single text part. Part IDs in those frames are client-generated and stable for the life of the part, and the reducer appends each delta to the part named by `partId`. `messageText()` and `assistantText()` concatenate every text part of a message in order. See [event types](/sdk/streaming/event-types#completion-events) for the provider-side `id` that decides where a part starts.

Errors are masked by default. Use `mapError` only at the trusted adapter boundary when the application intentionally exposes a safe public shape.

## UI surfaces and data events

`data` events carry named application or runtime payloads:

```ts
{ type: 'data', name: string, data: JsonValue, transient?: boolean }
```

`parseClientStreamEvent()` validates every `data` payload as strict JSON; optional `dataSchemas` validate named payloads with application schemas. `agentToClientStream()` forwards Core agent `data` events, including live surface events emitted from tools with `context.emitData()` or `emitUISurface()`, preserving `name`, `data`, `transient`, and child-agent scope.

`applyClientStreamEvent()` ignores child-agent-scoped events (`scope.parentToolCallId`), does not persist `transient: true` data events into messages, and appends non-transient data events as a `data` part on the last assistant message. UI surface state is reduced separately so transient updates can appear while streaming and persisted updates can replay from history:

- `extractUISurfacesFromMessages(messages)` reduces persisted `anvia.ui.surface` and `a2ui` data parts into active `UISurfaceState` values.
- `applyClientStreamEventToSurfaces(surfaces, event)` applies one `data` event incrementally during a stream.
- `extractLiveUISurfaces(messages, events)` combines persisted parts with root-run events in chronological order, skipping non-transient events already persisted as parts and ignoring child-agent-scoped events.
- `extractToolOutputsFromMessages(messages)` indexes completed tool outputs by `toolCallId` for composed-UI bindings.

Client UI capabilities can be advertised in request metadata under `ANVIA_UI_CATALOG_METADATA_KEY` (`'anvia.ui.catalog'`) with `createUICatalogMetadata({ tools, components?, surfaces?, a2ui? })`. The server reads it with `readUICatalogFromMetadata()` and can filter UI tools with `filterToolsForUICatalog()` from `@anvia/core/ui`. See [UI surfaces and catalog metadata](/packages/client/api-reference#ui-surfaces-and-catalog-metadata).

## Retries and message reset

Protocol 1.6.0 adds the validated `message_reset` event:

```ts
{ type: 'message_reset', messageId: string }
```

A server emits it before retry content when a repeated `generation_start` targets an unfinished turn. `applyClientStreamEvent()` clears that message's parts, metadata, and generation state while preserving its ID and role. Completed turns and other agent scopes are unaffected. Custom reducers must handle the event; an older client validator rejects it, so upgrade the server and frontend copies of `@anvia/client` together.

## Public error boundaries

`ClientProtocolError` from `@anvia/client` identifies invalid request/event/frame/message shapes and
framed transport contract violations. Its optional `value` may retain the offending payload.
A generic HTTP failure instead throws `EventStreamHttpError` from `@anvia/client/transport` with
the HTTP response and raw text body.

Malformed JSON frames are a separate boundary. `readJsonlStream`, `readSseStream`, and
`readSseFrames` skip them by default and report an `EventStreamParseError` through `onParseError`;
`strict: true` throws instead. `createFetchEventTransport` and `createHttpClientTransport` accept
`onParseError`, while `DurableClient` streams always parse strictly. A malformed frame that is
skipped is not a `ClientProtocolError`, and the framed protocol validator never receives it.
Application event validation can still throw before any valid protocol event is available.

`maskedClientError()` returns `{ message: 'An unexpected error occurred.' }` for a public stream.
`normalizeClientError(value)` returns an Error: existing Errors are returned unchanged; valid
`ClientStreamError` objects preserve their message and optional name; strings become the message;
other values get a generic message. Normalization is not redaction. Never send `value`, HTTP
`body`, stack traces, or arbitrary exception messages to a browser without an explicit safe mapping.

```ts anvia-check client-errors-example
import { maskedClientError, normalizeClientError, ClientProtocolError, parseClientStreamRequest } from '@anvia/client'

const publicError = maskedClientError()
const localError = normalizeClientError({ message: 'Safe application message', name: 'ApplicationError' })
try {
  parseClientStreamRequest({ type: 'unknown' })
} catch (error) {
  if (!(error instanceof ClientProtocolError)) throw error
  console.log(publicError.message, localError.name)
}
```

For custom event protocols, validate every parsed value with `mapEvent`; see
[generic transports](/packages/client/api-reference#generic-event-transport-reference).

For durable runs, the [durable chat transport](/packages/client/durable-chat) produces these
frames from the durable journal and uses a run ID plus sequence as its resume cursor.
