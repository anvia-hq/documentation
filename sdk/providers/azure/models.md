# Deployment models

Azure routes requests by deployment name, so every model factory takes your deployment name as `modelId`.

```ts
import { Agent } from '@anvia/core'
import { azure } from '@anvia/azure'

const model = azure(process.env.AZURE_OPENAI_DEPLOYMENT!)

export const supportAgent = new Agent({
  id: 'support',
  model,
  instructions: 'Answer support questions clearly and concisely.',
})
```

`azure(modelId)` uses the Responses API. The returned model implements Anvia's streaming completion contract, so it backs `agent.generate()`, `agent.stream()`, and the direct completion helpers. The examples below use the default provider; a provider from `createAzureOpenAI(options)` exposes the same methods.

## Responses or Chat

Call `azure.chat(modelId)`, or pass `api: 'chat'`, for Chat Completions. `azure.responses(modelId)` selects the Responses API explicitly. On `AzureOpenAIClient`, `completionModel()` defaults to `'chat'` instead.

The Azure Responses model resolves a function name that Azure omits from the terminal tool-argument stream event using the earlier function-call item, rejects streams where it cannot, and sends explicit `type: "message"` on conversation messages for Foundry project endpoints. Both handles report the `azure-openai` provider. See [Responses and Chat](/sdk/providers/openai/responses-and-chat) for the API differences.

## Other capabilities

```ts
const embeddings = azure.embedding('my-embedding-deployment')
const images = azure.image('my-image-deployment')
const speech = azure.speech('my-speech-deployment')
const transcription = azure.transcription('my-transcription-deployment')
```

These share the OpenAI adapters' behavior; see [Embeddings](/sdk/providers/openai/embeddings) and [Media models](/sdk/providers/openai/media). `AzureOpenAIClient` exposes the same handles as `embeddingModel()`, `imageGenerationModel()`, `speechGenerationModel()`, and `transcriptionModel()`. Availability of tools, media options, and model listing depends on your Azure endpoint and deployment. `listModels()` calls the endpoint's model listing API; it does not enumerate Azure Resource Manager deployments. It uses the same normalization as the OpenAI adapter, so `supportedParameters`, `reasoning`, and `pricing` are preserved when the endpoint returns them; they remain provider metadata, not an availability guarantee. See [model-listing metadata](/sdk/providers/openai/model-listing#read-advertised-metadata).

## Custom deployment names

Known OpenAI model names keep their inferred reasoning controls and context limits. A custom deployment name such as `production-reasoning` has none, so declare them to match the deployed model:

```ts
const model = azure('production-reasoning', {
  contextLimits: { contextWindow: 128_000, maxOutputTokens: 16_000 },
  controls: {
    reasoningEffort: {
      type: 'select',
      label: 'Reasoning effort',
      options: ['low', 'medium', 'high'],
    },
  },
})
```

For DALL-E deployments with a custom name, pass `providerOptions: { response_format: 'b64_json' }` to image generation; the adapter returns image bytes and does not download URL responses.
