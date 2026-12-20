# Slack messaging

Send text, thread replies, files, buttons, and message lifecycle operations through the Slack Web API. Outbound Web API calls do not require Socket Mode to be started. See [@anvia/slack](/channels/slack) for setup.

## Send messages

```ts
import { sendChannelMessage } from '@anvia/channel'

await sendChannelMessage({
  channel,
  address: { platform: 'slack', conversationId: process.env.SLACK_CHANNEL_ID! },
  message: {
    text: 'The import needs review.',
    attachments: [
      {
        type: 'file',
        mediaType: 'text/csv',
        filename: 'invalid-rows.csv',
        source: { type: 'data', data: csvBuffer.toString('base64') },
      },
    ],
  },
})
```

A message without attachments is posted with `chat.postMessage` (link previews disabled). A message with attachments is published as one file message: each file is uploaded through `files.getUploadURLExternal`, then a single `files.completeUploadExternal` call shares them all with the text (or the action blocks) as the message body. If any step fails, the adapter deletes the uploaded files and any shared message, then rethrows. When that cleanup also fails it throws `SlackFileDeliveryError`, an `AggregateError` whose `errors` hold the delivery and cleanup failures and whose `retryCleanup()` retries the deletion.

`sendChannelMessage` splits text longer than 4000 characters into multiple messages and returns the sent parts. The Slack adapter keeps `replyToMessageId` on every split part, so continuations stay in the reply thread. Direct `channel.send()` does not split: text over 4000 characters throws a `RangeError`, and an empty message with no attachments throws a `TypeError`.

Actions become Slack `actions` blocks with one button per action; the action `id` is returned as the `actionId` of an action event, and `style: 'primary' | 'danger'` maps to the matching Slack button color.

Model-generated text is protected against unintended notifications: token mentions such as `<@U123>`, `<!channel>`, and `<#channel>` are HTML-escaped in outbound text, and `link_names` is disabled on `chat.postMessage` and `chat.update` calls. Pass `allowedMentionUserIds: ['U123']` to `slack()` to let specific `<@U…>` mentions through, or call `sanitizeSlackMentions(text, { allowedMentionUserIds })` directly. Allowlisted user mentions containing nested control sequences remain escaped.

## Threads and replies

Slack thread timestamps map directly to `ChannelAddress.threadId`. `replyToMessageId` takes precedence when explicitly provided; otherwise sends target the address thread:

```ts
if (event.type !== 'message') return

await channel.send(
  {
    platform: 'slack',
    conversationId: event.conversation.id,
    threadId: event.conversation.threadId,
  },
  { text: 'Following up in this thread.' },
)
```

Message IDs and thread IDs are Slack timestamps such as `1712345678.123456`, not arbitrary UUIDs, and are validated before any API call. A thread reply arriving without its own mention sets `replyTo` on the message event.

## Inbound message references

`slackMessageRef(event)` builds the `SentChannelMessage` handle (`{ id, address }`) for an inbound message so `channel.react()`, `edit()`, and `delete()` work on user messages without constructing a handle by hand:

```ts
import { slackMessageRef } from '@anvia/slack'

const ref = slackMessageRef(event)
if (ref !== undefined) {
  await channel.react(ref, 'eyes')
}
```

It resolves the message timestamp for `message`, `app_mention`, action, and message lifecycle events. It returns `undefined` for events without a message timestamp, such as Slack slash commands.

## Attachments

Incoming file URLs are token-bearing and private, so they are retained only inside the validated raw event. `channel.loadAttachment()` performs an authenticated, size-capped download with the bot token and returns base64 data; the token-bearing URL never reaches the agent prompt. Download URLs are restricted to Slack-controlled HTTPS domains.

Outbound attachments accept HTTPS URLs or base64 data. Each file is downloaded or decoded, size-checked against `maximumAttachmentBytes`, and uploaded as described in [Send messages](#send-messages); the completed file message is posted with `thread_ts` when the target is threaded. The adapter then calls `files.info` to resolve the posted message timestamp, which is why outbound files need `files:read`. A files-only message uses a zero-width-space text fallback because Slack requires one.

For in-memory files, `channel.sendFiles()` uploads `Uint8Array` data without a base64 round trip and publishes all files in one message:

```ts
await channel.sendFiles(address, {
  text: 'Release artifacts',
  files: [{ filename: 'report.csv', bytes: reportBytes }],
  replyToMessageId: sourceMessageId,
})
```

It requires at least one file, non-empty filenames, and `Uint8Array` bytes, caps each file at `maximumAttachmentBytes`, and uses the same zero-width-space text fallback when `text` is empty. `replyToMessageId` and `address.threadId` follow the same reply routing as `channel.send()`.

For a worker that only has a serialized `event.raw.files[].privateDownloadUrl`, use `downloadSlackAttachment()`:

```ts
import { downloadSlackAttachment } from '@anvia/slack'

const bytes = await downloadSlackAttachment(privateDownloadUrl, {
  botToken: process.env.SLACK_BOT_TOKEN!,
  maximumBytes: 20 * 1024 * 1024,
})
```

It returns a `Uint8Array`, defaults to a 20 MiB limit, accepts Slack-controlled HTTPS URLs only, and rejects redirects. `maximumBytes`, `signal`, and `fetch` are optional. Invalid options throw `TypeError`, oversized downloads throw `RangeError`, aborts rethrow, and other failures are wrapped as `Slack file download failed` with the original error as `cause`.

The sent-message `id` of a file message is an opaque handle, `<timestamp>:<fileId>…` (for example `1712345678.123456:F0123ABCD`), rather than a bare timestamp. Persist the whole handle: `channel.delete()` uses the file IDs to remove the files as well as the message, and a bare timestamp would leave the files behind.

## Outbound-only and persona delivery

Omit `appToken` for a send-only channel that never opens Socket Mode: `slack({ botToken })`. `start()` rejects on such a channel, but `send()`, `sendFiles()`, `edit()`, `delete()`, `react()`, `unreact()`, `setThreadStatus()`, and `sendChannelMessage()` work. Use it for agent bots that only post.

`persona: { username, iconUrl, iconEmoji }` overrides the sender identity of text messages and requires `chat:write.customize`. Slack ignores personas on file uploads. `timeoutMs` bounds each Web API request; Slack `429` responses are retried after `Retry-After` by the Web API client.

## Thread status and typing

`channel.setThreadStatus(address, 'Analyzing charts…')` calls `assistant.threads.setStatus` (scope `assistant:write`, assistant threads only); an empty string clears it. The address must include a `threadId` (`TypeError` otherwise).

Configure `slack({ threadStatus: 'Thinking…' })` to advertise `capabilities.typing` and map `showTyping()` to that status. Without `threadStatus`, `capabilities.typing` stays absent and `showTyping()` does nothing. In response delivery, the channel agent calls `showTyping()` once as each run or resume starts when typing is advertised; use the placeholder message when users need ongoing progress feedback.

## Edits, deletes, and reactions

```ts
const [sent] = await sendChannelMessage({ channel, address, message })

await channel.edit(sent, { text: 'The import is under review.' })
await channel.react(sent, 'eyes')
await channel.delete(sent)
```

`message` and `address` are application values; `sent` is the first part returned by `sendChannelMessage()`.

`edit()` accepts text-only changes; attachments and reply targets cannot be edited and throw a `TypeError`. `react()` strips surrounding colons from the emoji name before calling `reactions.add`. `unreact()` removes the bot's own reaction through `reactions.remove`, stripping colons the same way.

The adapter reports `actions`, `replies`, `reactions`, `reactionRemovals`, `delete`, and `messageEdits`, with outbound attachments of every kind. `capabilities.typing` is present only when `threadStatus` is configured; otherwise it is absent and `showTyping()` does nothing. Use the [channel agent](/channels/channel-agent) placeholder message when users need progress feedback without thread status.

## Continue with

- [Receive Slack events](/channels/slack/receiving) — Socket Mode input, normalization, and sender names.
- [Custom Slack transport](/channels/slack/transport) — own the transport and shut down cleanly.
