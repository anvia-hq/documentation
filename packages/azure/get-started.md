# Get started

Install the adapter with Core:

```sh
pnpm add @anvia/core @anvia/azure
```

Set `AZURE_OPENAI_ENDPOINT` (or `AZURE_OPENAI_BASE_URL`) and `AZURE_OPENAI_API_KEY` in the server environment and create models with the default `azure` provider:

```ts
import { Agent } from '@anvia/core'
import { azure } from '@anvia/azure'

const agent = new Agent({
  id: 'support',
  model: azure(process.env.AZURE_OPENAI_DEPLOYMENT!),
  instructions: 'Answer support questions clearly.',
  maxTurns: 4,
})

const result = await agent.generate({
  prompt: 'Draft a concise reply to this ticket.',
})

if (result.type === 'response') {
  console.log(result.output)
}
```

`modelId` is the Azure deployment name. `azure(modelId, options?)` returns an Anvia `StreamingCompletionModel`, so the same object works with agents and direct completion APIs. It reads the endpoint and key when a model is first created and throws when either is missing.

`azure(...)` uses the Responses API. Call `azure.chat(modelId)`, or pass `api: 'chat'`, for Chat Completions.

## Configure the provider explicitly

`createAzureOpenAI(options)` takes exactly one endpoint form (`endpoint` or `baseUrl`) and exactly one credential (`apiKey` or `azureADTokenProvider`), unless you inject an initialized SDK client. It validates the options when called:

```ts
import { Agent } from '@anvia/core'
import { createAzureOpenAI } from '@anvia/azure'

const azure = createAzureOpenAI({
  endpoint: process.env.AZURE_OPENAI_ENDPOINT!,
  apiKey: process.env.AZURE_OPENAI_API_KEY!,
})

const agent = new Agent({
  id: 'support',
  model: azure(process.env.AZURE_OPENAI_DEPLOYMENT!),
  instructions: 'Answer support questions clearly.',
  maxTurns: 4,
})
```

`AzureOpenAIClient` remains supported as the class-based form. It takes the same options, and its `completionModel()` still defaults to Chat Completions:

```ts
import { AzureOpenAIClient } from '@anvia/azure'

const client = new AzureOpenAIClient({
  endpoint: process.env.AZURE_OPENAI_ENDPOINT!,
  apiKey: process.env.AZURE_OPENAI_API_KEY!,
})

const responsesModel = client.completionModel({
  modelId: process.env.AZURE_OPENAI_DEPLOYMENT!,
  api: 'responses',
})
```

## Stream a run

```ts
for await (const event of agent.stream({ prompt: 'Explain the resolution.' })) {
  if (event.type === 'text_delta') {
    process.stdout.write(event.delta)
  }
}
```

## Add another capability

```ts
const embeddings = azure.embedding('my-embedding-deployment')
const images = azure.image('my-image-deployment')
const speech = azure.speech('my-speech-deployment')
const transcription = azure.transcription('my-transcription-deployment')
```

These objects share the underlying SDK client but not request state, and each needs a matching deployment on your endpoint. The client classes expose the same handles as `embeddingModel()`, `imageGenerationModel()`, `speechGenerationModel()`, and `transcriptionModel()`.

## Before production

- Keep the key or token provider on the server.
- Use one credential variable set per provider, such as `AZURE_OPENAI_*`, rather than reusing OpenAI variable names.
- Use deployment names as model IDs and keep them in deployment configuration.
- Set explicit `contextLimits` and `controls` for custom deployment names.
- Bound agent turns, tool access, and request timeouts in application policy; the managed client does not retry.
- Smoke test streaming and tool calls against the real endpoint. See [Configuration](/packages/azure/configuration#live-test).
