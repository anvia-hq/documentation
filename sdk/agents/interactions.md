# Interactions and continuations

An Agent interaction is an intentional, JSON-safe boundary where one run phase ends and control
returns to the application. Anvia v1 supports three interaction types:

- `tool-approval` asks whether one validated tool call may execute;
- `tool-question` asks for structured human answers before the tool call continues;
- `tool-response` collects a value the user submits for a tool call — a generative UI form, for
  example — and resumes with it as the tool result.

`generate()` and the terminal event from `stream()` return the same `interaction` outcome. It
contains the public interaction request plus an opaque continuation that trusted server code can
use to start a linked phase.

## Handle an approval

```ts
let result = await agent.generate({ prompt: 'Refund order A-100.' })

while (result.type === 'interaction') {
  if (result.interaction.type !== 'tool-approval') {
    throw new Error(`Unsupported interaction: ${result.interaction.type}`)
  }

  const decision = await approvals.decide({
    interactionId: result.interaction.id,
    toolName: result.interaction.toolName,
    input: result.interaction.input,
    reason: result.interaction.reason,
  })

  result = await agent.resume(
    result.continuation,
    {
      type: 'tool-approval',
      approved: decision.approved,
      reason: decision.reason,
    },
  )
}

if (result.type === 'response') console.log(result.output)
```

The continued phase receives a new `runId`. Its `resumedFrom` link contains the source run and interaction IDs so traces and application records can reconstruct the chain.

## Ask structured questions

```ts
import { createQuestionTool } from '@anvia/core/tool'

const askOperator = createQuestionTool({
  name: 'ask_operator',
  description: 'Ask the operator for missing details before continuing.',
})

const agent = new Agent({
  id: 'support-escalation',
  model,
  instructions: 'Use ask_operator when priority or delivery channel is missing.',
  tools: [askOperator],
})
```

The model supplies one or more prompts with a stable ID, text, optional choices, and optional custom-answer support. Continue a question with one answer for every requested ID:

```ts
if (result.type === 'interaction' && result.interaction.type === 'tool-question') {
  const continued = await agent.resume(
    result.continuation,
    {
      type: 'tool-question',
      answers: result.interaction.questions.map((question) => ({
        questionId: question.id,
        value: answersById[question.id],
      })),
    },
  )
}
```

Core rejects missing, duplicate, or undeclared choice answers when custom input is disabled.

## Collect a user-submitted tool response

A response tool suspends the call before any handler runs and resumes with the value the user
submitted. `requiresResponse` lives on `createUITool` and `createComposeUITool` from
`@anvia/core/ui`; `Tool.requiresResponse` and `Tool.parseOutput` in `@anvia/core/tool` are the
runtime contract behind it.

```ts
import { Agent } from '@anvia/core/agent'
import { createUITool, defineUITool } from '@anvia/core/ui'
import { z } from 'zod'

const collectPlan = defineUITool({
  name: 'collect_plan',
  description: 'Ask which plan fits and collect an optional note.',
  inputSchema: z.object({ choices: z.array(z.string().min(1)).min(2) }),
  outputSchema: z.object({ choice: z.string().min(1), note: z.string().optional() }),
})

const planTool = createUITool(collectPlan, { requiresResponse: true })
const agent = new Agent({ id: 'onboarding', model, tools: [planTool] })
```

`requiresResponse` cannot be combined with a `handler` or with `requiresApproval`: the option types
set both to `never`, and `createUITool` throws a `TypeError` if either is supplied at runtime
(including `requiresApproval` inherited from the declaration). With the tool registered on the
agent, `generate()` returns `type: 'interaction'` whose `interaction.type` is `'tool-response'`, with
the validated arguments as `interaction.input` for the application to render:

```ts
let result = await agent.generate({ prompt: 'Which plan fits my team?' })

if (result.type === 'interaction' && result.interaction.type === 'tool-response') {
  result = await agent.resume(result.continuation, {
    type: 'tool-response',
    output: { choice: 'team', note: 'Four seats' },
  })
}

if (result.type === 'response') console.log(result.output)
```

Core validates `output` with the tool's `parseOutput` before recording it. For a declaration with an
`outputSchema` that is the declared schema; a declaration without one has a string result
(`z.string()`), so declare `outputSchema` whenever the submitted value is structured. The resume
records a `tool-response-response` tool message part and continues the same turn from that tool
result, including any remaining tool calls. The tool must still be registered with
`requiresResponse: true` when the response arrives, and a value that fails validation fails the
resume rather than reaching the model. `model` is application-owned, as in every agent example.

In the browser, `chat.interactions.pending` and `useHumanInput().responses.pending` list pending
response requests, and `chat.respondToInteraction({ interactionId, response })` with
`{ type: 'tool-response', output }` sends one. `chat.status` is `waiting` while the run is suspended,
and `chat.respondingInteractions` holds the IDs currently in flight.
`HumanInputPrimitive.Responses` and `HumanInputPrimitive.Response` render pending or all response
interactions, `HumanInputPrimitive.Panel` includes them alongside approvals and questions, and
`HumanInputPrimitive.Status` counts them in its pending total. `useToolUIResponse(definition,
toolCallId)` from `@anvia/react/ui` correlates a response tool part with its interaction, validates
the submitted output against the declaration's `outputSchema`, and submits it. You can still render
a custom form from `responses` directly. The server still owns authorization and the continuation.
See [generative UI](/sdk/tools/generative-ui) for the complete widget example.

## Continue a stream

Consume a stream through its terminal outcome. When it yields an interaction, resume with
`agent.stream({ continuation, response })`:

```ts
const first = agent.stream({ prompt: message })
let pending: Extract<Awaited<typeof first.result>, { type: 'interaction' }> | undefined

for await (const event of first) {
  if (event.type === 'interaction') pending = event
}

if (pending?.interaction.type === 'tool-approval') {
  const next = agent.stream({
    continuation: pending.continuation,
    response: { type: 'tool-approval', approved: true },
  })

  for await (const event of next) {
    if (event.type === 'text_delta') process.stdout.write(event.delta)
  }
}
```

## Own persistence and claims

Continuations contain strict JSON, but they are trusted runtime state—not browser authorization tokens. Keep them server-side and store them with the authenticated actor, tenant, agent ID, interaction ID, expiry, and claim state.

Before continuing:

1. authenticate and authorize the responder;
2. atomically claim the still-pending interaction;
3. verify the response type matches the request;
4. call the originating agent with `{ continuation, response }`; and
5. recheck current authorization and resource state inside the tool handler.

Core validates continuation integrity against the current Agent and tool catalog. It does not supply a durable continuation store, distributed lock, expiry policy, or exactly-once side-effect guarantee.

For browser applications, Client Protocol v3 represents responses as `type: 'interaction_response'`. `useChat()` exposes pending interactions and sends matching responses, while the server remains responsible for mapping the interaction ID to its protected continuation.

Continue with [Tool approval](/sdk/advanced/hooks/tool-control), [Server transport](/sdk/streaming/server-transport), or [Studio approvals and questions](/studio/playground/approvals-and-questions).

## Validate stored continuations and incoming responses

Import the public boundary APIs from `@anvia/core/agent/interactions`:

| API | Validates |
| --- | --- |
| `parseAgentContinuation(value)` | Continuation envelope, interaction shape, and strict-JSON state. |
| `parseAgentInteractionRequest(value)` | Approval, question, and tool-response request shape, IDs, and question definitions. |
| `parseAgentInteractionResponse(value)` | Response shape, including nonblank question answers and strict-JSON tool output. |
| `assertAgentInteractionResponse(request, response)` | Matching interaction type and exact question coverage; allowed choices when custom answers are disabled. |

The corresponding `agentContinuationSchema`, `agentInteractionRequestSchema`, and
`agentInteractionResponseSchema` expose `.parse()` and `.safeParse()`. Parsers return deeply frozen
values. Parsing a response alone does not match it to a pending request: the assertion rejects
missing, duplicate, unknown-question, and disallowed-choice answers. For free-text questions,
`allowCustom: false` is invalid; choice questions permit custom answers unless explicitly disabled.

This complete server handler declares its application dependencies. Implement `load`, `authorize`,
and `claim` in your protected storage layer; `resume` must call the originating Agent:

```ts anvia-check continuation-example
import {
  assertAgentInteractionResponse, parseAgentContinuation, parseAgentInteractionResponse,
  type AgentContinuation, type AgentInteractionResponse,
} from '@anvia/core/agent/interactions'

type PendingRecord = {
  continuation: unknown
  ownerId: string
  tenantId: string
  expiresAt: number
  revision: string
}
type Dependencies = {
  load(id: string): Promise<PendingRecord>
  authorize(actorId: string, pending: PendingRecord): Promise<void>
  // Compare revision and pending status atomically; exactly one claimant succeeds.
  claim(id: string, revision: string): Promise<boolean>
  resume(continuation: AgentContinuation, response: AgentInteractionResponse): Promise<unknown>
}
export async function continueInteraction(
  authenticatedActorId: string, interactionId: string, body: unknown, deps: Dependencies,
) {
  const pending = await deps.load(interactionId)
  await deps.authorize(authenticatedActorId, pending)
  if (pending.expiresAt <= Date.now()) throw new Error('Interaction expired')
  const continuation = parseAgentContinuation(pending.continuation)
  if (continuation.interaction.id !== interactionId) throw new Error('Interaction ID mismatch')
  const response = parseAgentInteractionResponse(body)
  assertAgentInteractionResponse(continuation.interaction, response)
  if (!await deps.claim(interactionId, pending.revision)) throw new Error('Interaction already claimed')
  return deps.resume(continuation, response)
}
```

Authenticate before calling the handler. `authorize` must check the current actor's access to the
stored owner/tenant and operation; never take those fields from the response body. Claiming must
also enforce current pending/expiry state in the same atomic operation, using `revision` to reject
stale records. Resume failures need an application recovery policy and audit state; blindly
releasing a claim may repeat a tool side effect.

A structurally valid continuation is not necessarily resumable: the originating Agent validates
its opaque state against its identity and current tool catalog. Preserve that state unchanged and
keep it server-side. Neither the schemas nor the matching assertion supply authorization,
durable locking, expiry enforcement, or an exactly-once execution guarantee.

## Question tool defaults and input limits

`createQuestionTool()` defaults to `ask_user` with built-in instructions for necessary clarification.
Override `name` or `description` independently. `DEFAULT_QUESTION_TOOL_NAME` and
`DEFAULT_QUESTION_TOOL_DESCRIPTION` are exported from `@anvia/core` and `@anvia/core/tool`.
Defaults apply only when options are omitted; explicitly supplied strings are preserved, so supply
nonblank overrides.

New calls accept 1–4 questions with unique, nonblank IDs and nonblank text. Optional choices require
2–4 entries with nonblank labels and unique nonblank values; input strings are trimmed. Set
`allowCustom: true` for answers outside the choices, or omit choices for free text. A free-text
question cannot set `allowCustom: false`. Stored interactions and continuations keep their existing
parsing rules. Calling the tool directly does not display a UI; the application renders the question
and resumes with one valid answer per requested ID.
