# Receive Slack events

Inbound events arrive through Slack Socket Mode and are normalized into shared `ChannelEvent` values before reaching your handler. See [@anvia/slack](/channels/slack) for setup.

## Start the handler

```ts
await channel.start(async (event) => {
  if (event.type === 'message') {
    console.log(event.text, event.attachments, event.conversation.threadId)
  }
  if (event.type === 'action') {
    console.log(event.actionId)
  }
  if (event.type === 'command') {
    console.log(event.name, event.text)
  }
})
```

Lifecycle events arrive too: `message-edited` carries the new text and attachments, `message-deleted` carries only the message ID, and `reaction` carries the emoji and a `removed` flag.

Socket envelopes are acknowledged before handler execution, so Slack does not re-deliver while the handler runs. Bot-authored events are filtered before the application handler runs.

Duplicate deliveries are suppressed in memory. Every event is keyed by its envelope type and event ID, and `message` and `app_mention` events also share a `message:<teamId>:<channelId>:<timestamp>` key, so a mention that Slack delivers through both subscriptions starts one run, not two. A key is recorded as handled only after the transport handler resolves, and an event whose key is still in flight is skipped. Each set remembers the most recent 1,000 keys, so deduplication does not survive a restart.

With `slack()`, the channel catches application handler errors and reports them through `onError` (`operation: 'handle'`) without disconnecting. Because the error does not reach the transport, the event is still marked handled and is not retried. Only a handler passed directly to `SlackSocketTransport.start()` that throws leaves its keys unrecorded, so a redelivery or the paired envelope can run it again; see [Custom Slack transport](/channels/slack/transport).

On start, the adapter calls `auth.test` to resolve the team, bot user identity, and bot ID before accepting events. Direct messages and app-home conversations normalize with conversation kind `'direct'`, multi-party direct messages with `'group'`, and channels with `'channel'`. Raw `channelType` is `undefined` when Slack omits it (for example on some reactions and commands); the normalized conversation kind is then inferred from the channel ID, where `D…` becomes `'direct'` and other IDs become `'channel'`.

A message is flagged `mentionedBot` for `app_mention` events, when its text contains the bot user mention or the app's bot ID (for Slack mobile `<@B…>` mentions), or when it mentions any ID passed in `mentionIds`. Both `<@ID>` and `<@ID|name>` forms match.

## Sender display names

The socket parser fills `sender.displayName` from the event's `user_profile` when Slack supplies it. To resolve names for other senders, create a cached directory from `users.info` (requires `users:read`) and pass it as `slack({ userDirectory })`:

```ts
import { createSlackUserDirectory, slack } from '@anvia/slack'

const userDirectory = createSlackUserDirectory({ botToken: process.env.SLACK_BOT_TOKEN! })
const channel = slack({
  appToken: process.env.SLACK_APP_TOKEN!,
  botToken: process.env.SLACK_BOT_TOKEN!,
  userDirectory,
})
```

`createSlackUserDirectory()` caches display names for 10 minutes by default with at most 1,000 entries, deduplicates concurrent lookups, and accepts a custom `lookup(userId)` instead of `botToken`, plus `ttlMs`, `maximumEntries`, and `now`. It tries `profile.display_name`, `profile.real_name`, `user.real_name`, then `user.name`. A failed lookup is reported through `onError` (`operation: 'handle'`) and the event is still delivered without a display name.

## Continue with

- [Slack messaging](/channels/slack/messaging) — reply in threads and manage messages.
- [Custom Slack transport](/channels/slack/transport) — replace the transport and shut down cleanly.
