# @anvia/slack

`@anvia/slack` combines Socket Mode for inbound events with Slack Web API calls for outbound messages in a production-oriented [channel](/channels/channel) adapter.

Start with `slack()` unless the host application already owns a Slack transport.

## Which utility should I use?

| Task                                            | Utility                                                    |
| ----------------------------------------------- | ---------------------------------------------------------- |
| Normal Socket Mode application or agent         | `slack()`                                                  |
| Outbound-only sender or agent (no Socket Mode)  | `slack({ botToken })`                                      |
| Inject an existing transport                    | `new SlackChannel({ transport })`                          |
| Use the built-in Socket Mode transport directly | `SlackSocketTransport`                                     |
| Use the Web API transport directly              | `SlackWebTransport`                                        |
| Implement a replacement transport               | `SlackTransport` interface                                 |
| Parse raw Socket Mode payloads                  | `parseSlackSocketEvent()`, `parseSlackSocketInteraction()`, `parseSlackSocketCommand()` |
| Normalize validated Slack values                | `normalizeSlackEvent()`                                    |
| Normalize messages, actions, or commands        | `normalizeSlackMessage()`, `normalizeSlackAction()`, `normalizeSlackCommand()` |
| Validate Slack IDs or message timestamps        | `isSlackId()`, `isSlackTimestamp()`, `validateSlackId()`, `validateSlackTimestamp()` |
| Build a handle for an inbound message           | `slackMessageRef()`                                        |
| Download a Slack attachment by URL              | `downloadSlackAttachment()`                                |
| Resolve sender display names                    | `createSlackUserDirectory()`                               |
| Sanitize outbound mentions                      | `sanitizeSlackMentions()`                                  |

Normal applications need only `slack()` and `sendChannelMessage()`. The parsing and identity helpers are for custom transports, workers, and tests.

## Configure the Slack app

1. Create a Slack app and enable **Socket Mode**.
2. Create an app-level token with `connections:write`; pass it as `appToken`.
3. Install the app with a bot token containing `chat:write`.
4. Add `app_mentions:read` plus the history scopes matching received conversations. A minimal direct-message setup uses `im:history`; broader subscriptions use `channels:history`, `groups:history`, or `mpim:history` as applicable.
5. Add `files:read` for incoming attachment downloads and outbound file-message lookup, `files:write` for outbound attachments and deletion, and `reactions:write` for `channel.react()`. To receive reaction lifecycle events, also add `reactions:read` and subscribe to `reaction_added` and `reaction_removed`.
6. Subscribe to `app_mention` and `message.im` for mention-driven channels and direct messages.
7. Enable **Interactivity & Shortcuts** for portable action buttons.
8. Reinstall the app after changing scopes or subscriptions, and invite it to channels where it should receive mentions.

Optional features need additional scopes: `assistant:write` for thread status (`setThreadStatus` and opt-in `showTyping`), `users:read` for `createSlackUserDirectory()`, and `chat:write.customize` for `persona` overrides. Request only the scopes the application uses. `chat:write.public` is needed only when the app must proactively post to public channels it has not joined. See Slack's [OAuth scope catalog](https://api.slack.com/scopes) and [Events API guide](https://api.slack.com/apis/connections/events-api) when selecting additional features.

## Create the adapter

```ts
import { slack } from '@anvia/slack'

const channel = slack({
  appToken: process.env.SLACK_APP_TOKEN!,
  botToken: process.env.SLACK_BOT_TOKEN!,
  maximumAttachmentBytes: 20 * 1024 * 1024,
  onError(error, context) {
    console.error('slack', context.operation, error)
  },
})
```

Use an app-level token (`xapp-…`) for `appToken` and the installed bot token (`xoxb-…`) for `botToken`. The adapter only checks that the tokens are non-empty strings, so a swapped or wrong token surfaces as a Slack API error at `start()` (or on the first Web API call for an outbound-only channel). Never log either token. `maximumAttachmentBytes` defaults to 20 MiB, must be a positive safe integer (`TypeError` otherwise), and caps outbound attachment downloads as well as inbound attachment fetches.

Omit `appToken` for an outbound-only channel that never opens Socket Mode: `slack({ botToken })`. Its `start()` rejects, but outbound Web API operations still work. Use it for agent bots or workers that only post, edit, delete, react, or upload files.

Other options:

- `fetch` replaces `globalThis.fetch` for downloading attachments and uploading outbound files. Pass a restricted implementation when attachment URLs can come from users or models: enforce an origin allowlist and block private-network destinations.
- `timeoutMs` bounds each Web API request; Slack `429` responses are retried after `Retry-After` by the Web API client.
- `persona` (`username`, `iconUrl`, `iconEmoji`) overrides the sender identity of text messages and requires `chat:write.customize`. Slack ignores personas on file uploads.
- `allowedMentionUserIds` lets specific `<@U…>` mentions through outbound sanitization; other token mentions remain escaped.
- `threadStatus` advertises `capabilities.typing` and maps `showTyping()` to `setThreadStatus()` with that status.
- `mentionIds` adds extra bot or user IDs that count as mentioning the bot, in addition to the app's bot user ID and bot ID.
- `userDirectory` fills `sender.displayName` from a cached user lookup such as `createSlackUserDirectory()`.
- Optional options accept an explicit `undefined`.

`onError` receives the error and a context object whose `operation` is `'socket'` for connection problems or `'handle'` when an event handler threw; the failing socket event is attached in the latter case. A handler failure is reported, not retried: the event is still recorded as handled, so Slack does not redeliver it to `slack()`. Socket Mode reconnects and disconnects are reported through the same callback. Observer failures never terminate delivery.

## Agent integration

```ts
import { createChannelAgent } from '@anvia/channel-agent'

const service = createChannelAgent({
  channel,
  agent,
  streaming: { placeholder: 'Thinking…' },
})
await service.start()
```

The default filter responds to direct conversations and to channel messages that mention the bot (`app_mention` events, inline `<@bot>` text, the app's bot ID, or IDs added with `mentionIds`). Broader Slack event subscriptions do not automatically broaden this filter; customize `shouldHandle` when other messages must reach the agent. Use `service.stop()`, not `channel.stop()`, when the service started the adapter.

## Continue with

- [Slack messaging](/channels/slack/messaging) — send, threads, attachments, edits, and reactions.
- [Receive Slack events](/channels/slack/receiving) — Socket Mode input and normalization.
- [Custom Slack transport](/channels/slack/transport) — own the transport and shut down cleanly.
- [Releases](/channels/slack/releases) — current version and package history.
