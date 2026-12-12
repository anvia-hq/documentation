# Get started

Install the adapter with Core:

```sh
pnpm add @anvia/core @anvia/openai
```

Set `OPENAI_API_KEY` in the server environment and create models with the default `openai` provider:

```ts
import { Agent } from '@anvia/core'
import { openai } from '@anvia/openai'

const agent = new Agent({
  id: 'support',
  model: openai('gpt-5.6-luna'),
  instructions: 'Answer support questions clearly.',
  maxTurns: 4,
})

const result = await agent.generate({
  prompt: 'Draft a concise reply to this ticket.'
})

if (result.type === 'response') {
  console.log(result.output)
}
```

`openai(modelId, options?)` returns an Anvia `StreamingCompletionModel`, so the same object works with agents and direct completion APIs. It reads `OPENAI_API_KEY` and the optional `OPENAI_BASE_URL` when a model is first created and throws when the key is missing.

`openai(...)` uses the Responses API. Pass `api: 'chat'`, or call `openai.chat(modelId)`, for Chat Completions; `openai.responses(modelId)` selects Responses explicitly.

## Use a class-based client

`OpenAIClient` remains supported for applications that prefer to construct and inject a client. Construction requires `apiKey` unless an initialized OpenAI SDK client is supplied, and `completionModel()` still defaults to `'chat'`:

```ts
import { Agent } from '@anvia/core'
import { OpenAIClient } from '@anvia/openai'

const client = new OpenAIClient({
  apiKey: process.env.OPENAI_API_KEY!,
})

const agent = new Agent({
  id: 'support',
  model: client.completionModel({
    modelId: 'gpt-5.6-luna',
    api: 'responses',
  }),
  instructions: 'Answer support questions clearly.',
  maxTurns: 4,
})
```

## Stream a run

```ts
for await (const event of agent.stream({
    prompt: 'Explain the resolution.'
})) {
  if (event.type === 'text_delta') {
    process.stdout.write(event.delta)
  }
}
```

The agent stream includes runtime events around the provider stream: turns, tools, usage, completion, and errors. For one provider call without an agent loop, use [Completions](/sdk/completions).

## Add another model capability

Create only the capability objects the process needs:

```ts
const embeddings = openai.embedding('text-embedding-3-small')
const image = openai.image('gpt-image-2')
const speech = openai.speech('tts-1')
const transcription = openai.transcription('whisper-1')
```

These objects share the underlying OpenAI SDK client but do not share request state. The client classes expose the same handles as `embeddingModel()`, `imageGenerationModel()`, `speechGenerationModel()`, and `transcriptionModel()`.

## Before production

- Keep the API key on the server.
- Set explicit model IDs instead of relying on defaults across releases.
- Bound agent turns, tool access, and request timeouts in application policy.
- Inspect provider errors rather than retrying every failure.
- Record normalized usage through an Anvia observer.
- Review [Responses and compatible endpoints](/packages/openai/compatible-endpoints) before targeting a non-OpenAI service.
