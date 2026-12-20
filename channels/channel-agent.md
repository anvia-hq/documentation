# @anvia/channel-agent

`@anvia/channel-agent` connects one `Channel` adapter to one Anvia agent executor, owning everything between a platform event and a delivered reply: filtering, conversation serialization, prompt preparation, streaming edits, long-message splitting, and paused interactions. Response-driven delivery is the default; opt-in tool-driven delivery lets the agent send explicit messages, edit or delete its own messages, react, or stay silent.

Complete [Install and setup](/sdk/install-and-setup) first if you have not built an agent yet; start with [Your first agent](/sdk/your-first-agent).

## Create the service

`createChannelAgent()` returns a `ChannelAgentService` that you start yourself:

```ts
import { createChannelAgent } from '@anvia/channel-agent'

const service = createChannelAgent({
  channel,
  agent,
  streaming: {
    placeholder: 'Thinking…',
    editIntervalMs: 750,
  },
  onError(error, context) {
    console.error(context.stage, error)
  },
})

await service.start()
```

The service starts the adapter, serializes runs inside one conversation and thread, streams text through message edits, splits long final output, and stops the adapter when `service.stop()` is called. Do not also call `channel.start()`; the service owns the adapter lifecycle.

Use `serveChannelAgent()` when a small executable wants an already-started service:

```ts
import { serveChannelAgent } from '@anvia/channel-agent'

const service = await serveChannelAgent({ channel, agent })
```

Both functions return a `ChannelAgentService`, and both must be stopped.

For tool-driven delivery, register `createChannelTools({ channel })` on the agent and set `deliveryMode: 'tools'`. See [Tool-driven delivery](/channels/channel-agent/delivery#tool-driven-delivery) for the tool list, conversation scoping, ownership, and cancellation behavior.

## Configuration options

| Option | Purpose |
| --- | --- |
| `channel` | The adapter whose lifecycle the service owns |
| `agent` | Executor with `generate()`, `stream()`, and optional `resume()`; an Anvia `Agent` satisfies it |
| `deliveryMode` | `'response'` (default) publishes final assistant output; `'tools'` uses `createChannelTools()` for explicit delivery |
| `onOutcome` | Observer receiving `{ outcome, event }` for each finished run; available in both delivery modes |
| `shouldHandle` | Message filter; defaults to non-bot direct messages and mentions. Applies to `message` events only, not to commands or actions |
| `createPrompt` | Prompt builder; defaults to `channelMessagePrompt()` under the `multimodal` policy (a custom builder owns its own attachment limits) |
| `createSession` | Memory scope factory; defaults to sender-isolated sessions |
| `renderOutcome` | Final response renderer for response delivery; returns a string or `ChannelMessage` |
| `streaming` | `enabled`, `placeholder`, `editIntervalMs`; disabled in tool delivery |
| `acknowledge` | Acceptance/completion reactions: a reaction string, full options, or `false` (default) |
| `commands` | Slash-command handling: `true` (every command, from anyone), options with your own `shouldHandle` and per-name handlers, or `false` (default) |
| `runTimeoutMs` | Per-run execution bound for `generate`, `stream`, and `resume`; default five minutes, `Infinity` disables it, maximum `2147483647` |
| `multimodal` | Attachment limits, or `false` to reject file input |
| `interactions` | Store, rendering, parsing, timeout, and cancel behavior, or `false` to disable |
| `errorMessage` | Failure reply shown to users in response delivery, or `false` to send nothing |
| `emptyResponseMessage` | Reply fallback when rendered text is empty; automatic empty-response replies are not sent in tool delivery |
| `onError` | Error observer receiving `(error, { stage, event })` |

## Continue with

- [Filter events and scope memory](/channels/channel-agent/filtering) — routing and conversation sessions.
- [Prompts and attachments](/channels/channel-agent/prompts) — multimodal prompt preparation.
- [Streaming and delivery](/channels/channel-agent/delivery) — placeholders, edits, splitting, and tool-driven delivery.
- [Slash commands and acknowledgements](/channels/channel-agent/commands) — command handling and working reactions.
- [Approvals and interactions](/channels/channel-agent/interactions) — paused tool approvals and questions.
- [Shutdown and errors](/channels/channel-agent/operations) — error stages and graceful shutdown.
- [End-to-end guide](/channels/end-to-end) — assemble the adapter, bridge, and agent in one program.
- [Releases](/channels/channel-agent/releases) — current version and package history.
