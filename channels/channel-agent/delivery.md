# Streaming and delivery

In the default response delivery mode, the bridge streams the agent's answer through live message edits, then splits the final response with the adapter's `splitMessage()`. Set `deliveryMode: 'tools'` when the agent should send explicit messages through tools instead. See [Channel agent](/channels/channel-agent) for service setup and the full option reference.

## Streaming and long messages

Streaming is on by default in response delivery; it turns off when you set `streaming.enabled: false`, when the model advertises `capabilities.streaming: false`, or in tool delivery. While a run streams, the service edits the placeholder message at most once per `editIntervalMs` (default 750 ms) and only the first message part. Placeholder delivery requires `channel.edit`; without it the service buffers and sends only the final response. In response delivery, when the adapter declares `capabilities.typing`, the service calls `showTyping()` once as each run or resume starts (even with `placeholder: false`); it does not refresh the indicator, so on platforms where typing expires after a few seconds it may disappear before a long run finishes. Typing failures are reported with the `delivery` stage and never stop the run.

Disable the placeholder to skip the provisional message entirely:

```ts
const service = createChannelAgent({
  channel,
  agent,
  streaming: { placeholder: false },
})
```

The final response is split by the adapter's `splitMessage()` (Discord 2,000, Slack 4,000, Telegram 4,096 characters). When a placeholder is on screen, its message is edited into the first part and the remaining parts are sent as new messages.

`renderOutcome` may return a string or a complete `ChannelMessage`:

```ts
const service = createChannelAgent({
  channel,
  agent,
  renderOutcome({ outcome }) {
    if (outcome.type !== 'response') return outcome.text

    return {
      text: outcome.text,
      attachments: [
        {
          type: 'file',
          mediaType: 'application/json',
          filename: 'result.json',
          source: {
            type: 'data',
            data: Buffer.from(JSON.stringify(outcome.output)).toString('base64'),
          },
        },
      ],
    }
  },
})
```

A rich final message with attachments is sent first and the placeholder is then deleted, which requires the adapter's `delete` capability. Attachment-capable adapters without delete support never get a placeholder in the first place.

## Tool-driven delivery

Set `deliveryMode: 'tools'` and register `createChannelTools({ channel })` on the agent when replies should be explicit tool calls instead of final assistant output. In this mode the agent can send one or more messages, edit or delete its own messages, react to incoming messages, or remain silent.

```ts
import { Agent } from '@anvia/core'
import { createChannelAgent, createChannelTools } from '@anvia/channel-agent'

const channelTools = createChannelTools({ channel })
const agent = new Agent({
  id: 'channel-assistant',
  model,
  tools: channelTools,
  instructions: 'Use channel_send for all user-facing replies. Final assistant text is internal.',
})
const service = createChannelAgent({
  channel,
  agent,
  deliveryMode: 'tools',
  onOutcome({ outcome }) {
    recordOutcome(outcome)
  },
})
await service.start()
```

`channel` and `model` are application values, and `recordOutcome` is an application observer. Register the tools on the same agent used by the service.

Tools are bound to the active service run and adapter instance through asynchronous execution context; they do not accept destination IDs. Calls outside an active run, through another adapter instance, after cancellation, or after a timeout are rejected. Custom executors must invoke tools within the service call's asynchronous context. When a platform's event ID differs from its message ID, supply `incomingMessageRef` to resolve the incoming message handle; for Slack, use `slackMessageRef`:

```ts
import { createChannelTools } from '@anvia/channel-agent'
import { slackMessageRef } from '@anvia/slack'

const channelTools = createChannelTools({
  channel,
  incomingMessageRef: slackMessageRef,
})
```

Resolver destinations are ignored: the service's current conversation remains authoritative. `slackMessageRef` returns `undefined` for events with no reactable message timestamp, such as Slack slash commands.

| Tool | Arguments | Availability |
| --- | --- | --- |
| `channel_send` | `{ text }` | Always |
| `channel_edit` | `{ messageId, text }` | `capabilities.messageEdits === true` and `channel.edit` |
| `channel_react` | `{ reaction, messageId? }` | `capabilities.reactions === true` and `channel.react` |
| `channel_delete` | `{ messageId }` | `capabilities.delete === true` and `channel.delete` |

`channel_send` returns `{ messages: [{ id }] }`, including each split part. Other operations return `{ id }`. Edit and delete accept only tool-owned message IDs from the current run or its persisted continuation; edits must fit one platform message. `channel_react` defaults to the incoming message and otherwise accepts only the incoming message or tool-owned messages. Tool arguments are validated as non-empty strings with no unknown properties. This initial tool API is text-only; use the portable channel API separately for application-authorized proactive destinations or attachments.

Owned message receipts are stored with approval and question continuations, so a resumed run can still edit, delete, or react to messages sent before the pause. `SqliteChannelAgentInteractionStore` persists and validates those receipts alongside the continuation.

Tool delivery never streams model text, creates reply placeholders, renders final outcomes, sends empty-response fallbacks, or sends automatic error messages. Errors still reach `onError`, finished outcomes still reach `onOutcome`, and opt-in acknowledgement reactions remain available. Approval and question prompts and interaction notices are still service-managed, including durable resumption with `SqliteChannelAgentInteractionStore`.

When the execution runtime supplies `ToolCallContext.operationId`, one tool catalog deduplicates identical operations by destination, tool name, and operation ID. Reusing an identity with different arguments is rejected; an identical retry reuses the prior result and re-records its owned messages. Partial sends retain their failure evidence and are not blindly retried. The cache is process-local, bounded to 1,000 identities, and rejects new identities when full; recreate the catalog during application lifecycle rotation. This is not durable exactly-once delivery across restarts, and calls without an operation ID are not deduplicated. In-flight platform requests cannot be undone by cancellation; subsequent split parts are blocked. When a resumed run finishes or times out, the service closes tool admission and drains already-started mutations before persisting ownership or releasing the conversation queue. This can extend handling and graceful shutdown beyond `runTimeoutMs`, potentially indefinitely if the transport never settles, so configure transport-level request deadlines.

## Continue with

- [Prompts and attachments](/channels/channel-agent/prompts) — what feeds the run being streamed.
- [Slash commands and acknowledgements](/channels/channel-agent/commands) — command prompts and working reactions.
