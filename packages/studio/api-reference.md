# `@anvia/studio` API reference

All supported exports come from `@anvia/studio`. Runtime route handlers and UI modules are internal.

## `Studio`

```ts
class Studio implements AnviaStudio {
  constructor(targets?: StudioTarget[], options?: StudioOptions)
  get app(): import('hono').Hono
  fetch(request: Request): Response | Promise<Response>
  config(): StudioConfig
  traceObserver(): StudioTraceObserver
  start(options?: StudioServeOptions): this
  serve(options?: StudioServeLifecycleOptions): Promise<void>
  shutdown(options?: { timeoutMs?: number }): Promise<void>
  close(): void
}
```

`start()` starts a server and returns immediately. `serve()` resolves after active runs drain and
shutdown completes. `allowedHosts` lists additional client-facing hostnames that may appear in the
`Host` or `Origin` header; ports are ignored. Loopback hostnames are always accepted, and an
explicit non-wildcard `hostname` is trusted automatically. Binding to `0.0.0.0` or `::` still
requires every public hostname to be listed. Requests with a foreign `Host` or `Origin` receive
`403` with `error.code: "forbidden"`. `shutdown()` exposes the same asynchronous draining for an application-owned
lifecycle. `close()` is synchronous, aborts active work, and does not wait for observers. `fetch()`
makes the same application usable in runtimes or servers that accept a Fetch handler.

```ts
type StudioServeOptions = {
  port?: number
  hostname?: string
  allowedHosts?: readonly string[]
  log?: boolean
  handleSignals?: boolean
  shutdownTimeoutMs?: number
}

type StudioServeLifecycleOptions = Omit<StudioServeOptions, 'handleSignals'> & {
  signal?: AbortSignal
  onShutdown?: () => void | Promise<void>
}
```

## Targets and configuration

```ts
type StudioTarget = Agent | AgentTeam<unknown> | Pipeline<any, any>

type StudioOptions = {
  evals?: StudioEvalSuite<any, any, any>[]
  quickPrompts?: Record<string, string[]>
  stores?: StudioStores
  ui?: boolean | StudioUiOptions
  models?: StudioModelConfig
  sandboxes?: readonly StudioSandboxRegistration[]
  autoDiscoverSandboxes?: boolean // default true
  graphs?: readonly StudioGraphRegistration[]
  maxBodyBytes?: number // default 10 MiB
}
```

`maxBodyBytes` is the largest JSON request body Studio accepts. It defaults to **10 MiB**, which leaves room for
full transcripts and inline images; raise it when an application sends larger prompts or attachments. The value
must be a positive safe integer. A larger body is rejected with HTTP `413` and error code `payload_too_large`,
before the request reaches a target. `StudioServeOptions` accepts the same option and applies it when Studio
starts, so a constructor value and a `serve()` value use the same ceiling; the serving option wins.

`autoDiscoverSandboxes` makes Studio find sandboxes attached to registered agents' tools; set it to `false` to inspect only `sandboxes`. A `StudioSandboxRegistration` has an `inspector`, optional `agentIds`, `toolNames`, and `views`, and an optional `dispose: () => Promise<void> | void`. Studio runs each `dispose` once during `shutdown()`, after active runs drain; `close()` does not run it. An explicit registration with the same provider and ID as a discovered sandbox overrides the discovered `agentIds`, `toolNames`, `views`, and `dispose` it sets. See [Sandboxes](/studio/sandboxes).

`StudioUiOptions` configures `path`, `rootRoutes`, `title`, `redirectRoot`, `clientScript`, and `protectShell`. `StudioStores` independently selects session, trace, pipeline-log, and pipeline-run stores; session and pipeline stores may be disabled with `false` where the type permits it.

The target configuration types are `StudioAgent`, `StudioAgentConfig`, `StudioAgentRuntimeSummary`,
`StudioPipeline`, `StudioPipelineConfig`, `StudioPipelineDetail`, `StudioGraphRegistration`,
`StudioGraphConfig`, and `StudioConfig`.

Retrieval evidence may include `StudioKnowledgeEvidenceMatch` entries (`toolName` and `score`) when a dynamic tool
index selected definitions for a generation. A score ranks a match; it is not execution evidence.

## Pipelines, input schemas, and stage records

A `StudioPipelineDetail` adds the pipeline graph and an optional `inputSchema` to `StudioPipelineConfig`.
`inputSchema` is a **JSON Schema** derived from the pipeline's Zod `inputSchema` with
`z.toJSONSchema(...)` in input mode, not the Zod schema itself; it is `undefined` when the schema cannot
be represented as JSON - derivation throws, or the result is not a JSON object - and is then omitted
from the detail.
The console uses it to render typed input fields instead of a raw JSON box.

```ts
type StudioPipelineStageRunStatus = 'running' | 'completed' | 'failed'

type StudioPipelineStageRunRecord = {
  path: string[]
  status: StudioPipelineStageRunStatus
  input?: JsonValue
  output?: JsonValue
  error?: JsonValue
  durationMs?: number
  startedAt?: string
  endedAt?: string
}
```

`StudioPipelineRunRecord` and `StudioPipelineRunSaveInput` carry an optional `stages` array of those
records. Studio appends one per stage that starts, filling `input` from the pipeline's `stage_started`
event and `output`, `error`, and `durationMs` from its terminal event, so a stored run keeps each
stage's payloads after the stream that produced them is gone. A record saved by an older Studio
version simply has no `stages`; treat the field as optional when reading stored history.

## Models

```ts
type StudioModelRef = { providerId: string; modelId: string }

type StudioModelProvider = {
  id: string
  name?: string
  defaultModelId?: string
  models?: StudioModelDefinition[]
  createCompletionModel(options: { modelId: string }):
    CompletionModel | StreamingCompletionModel
  listModels?: (options?: { abortSignal?: AbortSignal }) => Promise<ModelList>
  metadata?: JsonObject
}

type StudioAgentModelPolicy = {
  defaultModelRef?: StudioModelRef
  allowed?: Array<StudioModelRef | `${string}:*`>
}

type StudioModelConfig = {
  providers: StudioModelProvider[]
  defaultModelRef?: StudioModelRef
  agents?: Record<string, StudioAgentModelPolicy>
}
```

Supporting public types include `StudioModelDefinition`, `StudioModelModality`, `StudioModelModalities`, `StudioAgentModelPolicy`, `StudioModelSummary`, `StudioModelProviderConfig`, `StudioAgentModelPolicyConfig`, `StudioModelsConfig`, and `StudioAgentModelsSummary`.

## Stores

```ts
function createInMemoryStudioStore():
  & StudioSessionStore
  & StudioTraceStore
  & StudioPipelineLogStore
  & StudioPipelineRunStore

type SqliteSessionStoreOptions = { path?: string }

type SqliteSessionStoreHandle =
  & StudioSessionStore
  & StudioTraceStore
  & StudioPipelineLogStore
  & StudioPipelineRunStore
  & { close(): void }

function createSqliteSessionStore(options?: SqliteSessionStoreOptions): SqliteSessionStoreHandle
```

`close()` releases the underlying SQLite handle. It is synchronous, safe to call more than once, and the store reopens lazily on its next operation. If schema setup fails after the database was opened (for example the legacy `messages_json` guard), the handle is closed before the error is rethrown.

Store contracts are intentionally public so applications can provide another backend:

| Contract | Responsibilities |
| --- | --- |
| `StudioMemoryStore` | Append messages and record memory errors. |
| `StudioSessionStore` | Create, list, load, update, and delete Studio sessions. |
| `StudioTraceStore` | Save, get, and list traces. |
| `StudioPipelineLogStore` | Append and list ordered pipeline log entries. |
| `StudioPipelineRunStore` | Save, get, and list replayable pipeline runs. |

Their related input, list-options, record, status, summary, paging, and event types are public and listed by family below.

## Trace observer

```ts
class StudioTraceObserver implements AgentObserver {
  constructor(options: StudioTraceObserverOptions)
  startRun(args: AgentRunStartArgs): AgentRunObserver
}

type StudioTraceObserverOptions = {
  store: StudioTraceStore | (() => StudioTraceStore | undefined) | undefined
}

function traceSummary(trace: StudioTrace): StudioTraceSummary
```

Trace records use `StudioTrace`, `StudioTraceSummary`, `StudioTraceObservation`, `StudioTraceStatus`, `StudioTraceObservationKind`, `StudioTraceListOptions`, and `StudioSessionTraceListOptions`.

## Requests, events, and errors

`AgentRunRequest` is a `type`-discriminated union: `{ type: 'messages', messages, ... }` or `{ type: 'interaction_response', ... }`, with optional streaming, model, metadata, trace, and control fields. `AgentRunResponse` is core's `AgentOutcome` minus the interaction continuation: interaction outcomes are stripped of `continuation` and `messages`.

`AgentRunStreamEvent` combines core agent events with Studio approval, question, session-log, pipeline-log, and pipeline-final events.

## Team runs

Registered `AgentTeam` targets gain live run routes. Team IDs occupy a separate namespace from agent IDs.

```ts
const studio = new Studio([agent, team])

// Config exposure
GET /teams                    // -> { teams: StudioTeamConfig[] }
GET /teams/:teamId            // -> StudioTeamConfig

// Run lifecycle (JSONL event stream)
POST /teams/:teamId/runs                                          // { prompt } | { messages }
POST /teams/:teamId/runs/:runId/steer                             // { prompt } | user-only { messages }
POST /teams/:teamId/runs/:runId/cancel                            // {}
POST /teams/:teamId/runs/:runId/interactions/:interactionId       // AgentInteractionResponse
```

`StudioTeamRunRequest` is `{ prompt }` or `{ messages }` (at most 256 messages, last must be a user message). `StudioTeamRunEvent` is `{ type: 'team_run_started', teamId, runId }`, then core `AgentTeamEvent`s, then a terminal outcome or `{ type: 'error', error }`. The Studio control ID also arrives in the `x-anvia-team-run-id` response header. Disconnecting or shutting down cancels the run; completed runs return 404 on later control requests.

```ts
type StudioErrorCode =
  | 'bad_request'
  | 'conflict'
  | 'forbidden'
  | 'not_found'
  | 'payload_too_large'
  | 'service_unavailable'
  | 'unsupported_capability'
  | 'internal_error'
```

`StudioErrorResponse` wraps the code, message, and optional JSON details.

## Public type inventory

The remaining public types are grouped by the Studio surface that produces or consumes them.

| Surface | Public types |
| --- | --- |
| Team runs | `StudioTeamConfig`, `StudioTeamRunRequest`, `StudioTeamRunEvent` |
| Capabilities and status | `StudioCapability`, `StudioCapabilityConfig`, `StudioStatusSummary`, `StudioStores`, `StudioConfig` |
| Evaluations | `StudioEvalSuite`, `StudioEvalSuiteConfig`, `StudioEvalCasePreview`, `StudioEvalMetricSummary`, `StudioEvalRunRequest`, `StudioEvalRunResponse` |
| Tools and MCP | `StudioAgentToolSource`, `StudioAgentToolApprovalMetadata`, `StudioAgentToolMetadata`, `StudioAgentToolsSummary`, `StudioToolRunRequest`, `StudioToolRunResponse`, `StudioAgentMcpToolMetadata`, `StudioAgentMcpServerMetadata`, `StudioAgentMcpsSummary` |
| Approvals | `StudioToolApproval`, `StudioToolApprovalDecision`, `StudioToolApprovalStatus`, `StudioToolApprovalTranscript`, `StudioToolApprovalRequestEvent`, `StudioToolApprovalResultEvent` |
| Questions | `StudioToolQuestion`, `StudioToolQuestionChoice`, `StudioToolQuestionPrompt`, `StudioToolQuestionAnswer`, `StudioToolQuestionStatus`, `StudioToolQuestionTranscript`, `StudioToolQuestionRequestEvent`, `StudioToolQuestionResultEvent` |
| Sessions and transcripts | `StudioSession`, `StudioSessionSummary`, `StudioSessionCreateInput`, `StudioSessionListOptions`, `StudioSessionRunStatus`, `StudioSessionRunTranscriptInput`, `StudioTranscriptEntry`, `StudioTranscriptChatEntry`, `StudioTranscriptReasoningEntry`, `StudioTranscriptToolEntry`, `StudioTranscriptAttachment`, `StudioTranscriptChildAgentEvent` |
| Session logs | `StudioSessionLogEntry`, `StudioSessionLogAppendInput`, `StudioSessionLogListOptions`, `StudioSessionLogLevel`, `StudioSessionLogCategory`, `StudioSessionLogEvent` |
| Pipeline runs | `StudioPipelineRunRequest`, `StudioPipelineReplayRequest`, `StudioPipelineRunResponse`, `StudioPipelineRunRecord`, `StudioPipelineRunSaveInput`, `StudioPipelineRunListOptions`, `StudioPipelineRunGetOptions`, `StudioPipelineRunStatus`, `StudioPipelineStageRunStatus`, `StudioPipelineStageRunRecord`, `StudioPipelineFinalEvent` |
| Pipeline logs | `StudioPipelineLogEntry`, `StudioPipelineLogAppendInput`, `StudioPipelineLogListOptions`, `StudioPipelineLogLevel`, `StudioPipelineLogCategory`, `StudioPipelineLogEvent` |
| Knowledge | `StudioAgentKnowledgeConfig`, `StudioKnowledgeSourceKind`, `StudioKnowledgeSourceSummary`, `StudioStaticKnowledgeDocument`, `StudioKnowledgeEvidence`, `StudioKnowledgeEvidenceDocument`, `StudioKnowledgeItem`, `StudioKnowledgeItemKind`, `StudioKnowledgeItemsPage`, `StudioKnowledgeSummary` |
| Graphs | `StudioGraphRegistration`, `StudioGraphConfig`, `StudioGraphExploreRequest` |
| Memory inspection | `StudioMemoryScope`, `StudioMemoryAppendOptions`, `StudioMemoryErrorOptions`, `StudioMemoryUserSummary`, `StudioMemoryConversationSummary`, `StudioMemoryConversationsPage`, `StudioMemoryUsersPage`, `StudioMemoryConversationMessages`, `StudioMemoryConversationSteps`, `StudioMemoryMessageRecord`, `StudioMemorySourceKind`, `StudioMemorySourceSummary`, `StudioMemorySourcesPage`, `StudioMemorySourceConversationSummary`, `StudioMemorySourceConversationsPage`, `StudioMemorySourceUsersPage`, `StudioMemorySourceConversationMessages`, `StudioMemorySourceConversationSteps` |
| Sandboxes | `StudioSandboxInspector`, `StudioSandboxRegistration`, `StudioSandboxCapabilities`, `StudioSandboxSummary`, `StudioSandboxesSummary`, `StudioSandboxFileType`, `StudioSandboxFileEntry`, `StudioSandboxFilesResponse`, `StudioSandboxPort`, `StudioSandboxPortsResponse`, `StudioSandboxProcessStatus`, `StudioSandboxProcess`, `StudioSandboxProcessesResponse`, `StudioSandboxProcessLogsResponse` |
| Observability | `StudioObservabilityEventType`, `StudioObservabilityEvent`, `AgentTraceInfo`, `AgentTraceOptions` |

The exact fields for these transport and storage types are part of the published declarations. Prefer consuming the types directly instead of reproducing request shapes locally.
