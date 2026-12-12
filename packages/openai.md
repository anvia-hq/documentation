# `@anvia/openai`

OpenAI’s provider adapter covers the broadest set of Anvia model contracts: completions, embeddings, image generation, speech generation, transcription, decisions, and model listing. Use it at the model boundary while keeping agents and application logic provider-independent.

| | |
| --- | --- |
| Support | First-party |
| Version | `1.5.0` |
| Runtime | ESM, server-side JavaScript |
| Peer | Matching `@anvia/core` stable release |

## Install

```bash
pnpm add @anvia/openai @anvia/core
```

## Create a completion model

Set `OPENAI_API_KEY` in the server environment, then call the default `openai` provider with a model ID:

```ts
import { Agent } from '@anvia/core'
import { openai } from '@anvia/openai'

const agent = new Agent({
  id: 'assistant',
  model: openai('gpt-5.6-sol'),
  instructions: 'Answer clearly and concisely.',
})

const result = await agent.generate({
  prompt: 'Explain semantic search in one paragraph.'
})

if (result.type === 'response') {
  console.log(result.output)
}
```

`openai(modelId, options?)` reads `OPENAI_API_KEY` and the optional `OPENAI_BASE_URL` when a model is first created. It throws when the key is missing, so the provider can be imported before the environment is configured.

Completion models default to the Responses API. Select the API explicitly with `openai.chat(modelId)` or `openai.responses(modelId)`, or with the `api` option on `openai(modelId, { api })`. `OPENAI_BASE_URL` changes only the endpoint; it does not select the API.

The class-based form is still supported. `OpenAIClient.completionModel()` keeps its original default of `'chat'`, so pass `api` when the choice matters:

```ts
import { Agent } from '@anvia/core'
import { OpenAIClient } from '@anvia/openai'

const client = new OpenAIClient({
  apiKey: process.env.OPENAI_API_KEY!,
})

const agent = new Agent({
  id: 'assistant',
  model: client.completionModel({
    modelId: 'gpt-5.6-sol',
    api: 'responses',
  }),
  instructions: 'Answer clearly and concisely.',
})
```

## Capabilities

| Capability | Callable provider | Client class |
| --- | --- | --- |
| Streaming completion | `openai(modelId)`, `openai.chat(modelId)`, `openai.responses(modelId)` | `completionModel({ modelId, api })` |
| Typed decisions | `openai.decision(modelId)` | `decisionModel({ modelId })` |
| Dense embeddings | `openai.embedding(modelId)` | `embeddingModel({ modelId })` |
| Image generation | `openai.image(modelId)` | `imageGenerationModel({ modelId })` |
| Text-to-speech | `openai.speech(modelId)` | `speechGenerationModel({ modelId })` |
| Transcription | `openai.transcription(modelId)` | `transcriptionModel({ modelId })` |
| Model inventory | `openai.listModels()` | `listModels()` |

Both completion adapters normalize messages, tool calls, reasoning, usage, structured output, and streaming events into Anvia contracts. The Responses adapter is the native OpenAI path; the Chat adapter supports OpenAI-compatible endpoints and preserves provider-specific reasoning history when required. Reasoning effort is a typed control: the model factory derives the model's supported controls from its ID, `controls` can replace their descriptors, and individual requests pass values on top of the model defaults (see Configuration).

## Common patterns

### Configure an OpenAI-compatible endpoint

Use `createOpenAICompatible` for OpenRouter, Ollama, LM Studio, DeepSeek, Groq, vLLM, and other services that speak the OpenAI API. It defaults to Chat Completions and labels telemetry with the `name` you supply:

```ts
import { createOpenAICompatible } from '@anvia/openai'

const openrouter = createOpenAICompatible({
  name: 'openrouter',
  baseUrl: 'https://openrouter.ai/api/v1',
  apiKey: process.env.OPENROUTER_API_KEY,
})

const model = openrouter('provider/model-name')
```

See [Compatible endpoints](/packages/openai/compatible-endpoints) for keyless local servers, per-model capability overrides, and the `OpenAIClient` + `baseUrl` alternative.

### Pass credentials explicitly

```ts
import { createOpenAI } from '@anvia/openai'

const openai = createOpenAI({
  apiKey: process.env.OPENAI_API_KEY!,
  baseUrl: process.env.OPENAI_BASE_URL,
})
```

`createOpenAI()` falls back to `OPENAI_API_KEY` and `OPENAI_BASE_URL` and validates its options when called.

### Use one provider for several model capabilities

```ts
const completion = openai('gpt-5.6-sol')
const embeddings = openai.embedding('text-embedding-3-small', {
  dimensions: 1536,
  maxBatchSize: 64
})
const images = openai.image('gpt-image-2')
```

For Azure OpenAI and Azure AI Foundry, use [`@anvia/azure`](/packages/azure), which builds on this adapter.

Create the provider once at the server boundary. Keep credentials there, inject the returned model contracts, and keep fallback policy and tenant routing in application code.

## Compatibility

`@anvia/openai` is an ESM package and uses the official `openai` SDK. It accepts a preconfigured SDK client for custom transports. Provider packages can reuse the Responses model through the `@anvia/openai/adapters` subpath. Media and embedding methods require endpoints that implement the corresponding OpenAI APIs; an OpenAI-compatible chat endpoint does not imply support for those other capabilities.

## Continue

- [Get started](/packages/openai/get-started)
- [Capabilities](/packages/openai/capabilities)
- [Configuration](/packages/openai/configuration)
- [Compatible endpoints](/packages/openai/compatible-endpoints)
- [Models and media](/packages/openai/models-and-media)
- [API reference](/packages/openai/api-reference)
- [Releases](/packages/openai/releases)
- [OpenAI SDK guide](/sdk/providers/openai)
- [Source changelog](https://github.com/anvia-hq/anvia/blob/main/packages/provider-openai/CHANGELOG.md)
