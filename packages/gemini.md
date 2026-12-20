# `@anvia/gemini`

Gemini’s provider adapter connects Anvia to the Gemini Developer API or Vertex AI. It includes completion, embeddings, native Gemini image generation, Imagen generation, transcription, and model listing.

| | |
| --- | --- |
| Support | First-party |
| Version | `1.3.0` |
| Runtime | ESM, server-side JavaScript |
| Peer | Matching `@anvia/core` stable release |

## Install

```bash
bun add @anvia/gemini @anvia/core
```

## Create a Gemini agent

```ts
import { Agent } from '@anvia/core'
import { gemini } from '@anvia/gemini'

const agent = new Agent({
  id: 'assistant',
  model: gemini('gemini-3.6-flash')
})

const result = await agent.generate({
    prompt: 'Describe this system in three bullets.'
})

if (result.type === 'response') {
  console.log(result.output)
}
```

`gemini(modelId, options?)` is the default provider for the Gemini Developer API. It reads `GEMINI_API_KEY`, or `GOOGLE_API_KEY` when the first is unset, each time a model is created or listed. A missing key throws at that call, not when the package is imported.

Use `createGemini` to supply credentials in code, to select Vertex AI, or to inject a `GoogleGenAI` client:

```ts
import { createGemini } from '@anvia/gemini'

const client = createGemini({
  apiKey: process.env.GEMINI_API_KEY!,
})

const model = client('gemini-3.6-flash')
```

## Capabilities

| Capability | Callable provider | Default |
| --- | --- | --- |
| Streaming completion | `gemini(modelId)` | Explicit model |
| Dense embeddings | `gemini.embedding(modelId)` | Explicit model |
| Gemini-native images | `gemini.image(modelId)` | Explicit model |
| Imagen images | `gemini.image(modelId)` | Explicit model |
| Audio transcription | `gemini.transcription(modelId)` | Explicit model |
| Model inventory | `gemini.listModels()` | Provider model list |

Gemini-native images run through `generateContent`; Imagen uses `generateImages`. `gemini.image(modelId)` picks `generateImages` when the model ID starts with `imagen-` or `models/imagen-` and `generateContent` otherwise; pass `{ api: 'generateContent' }` or `{ api: 'generateImages' }` to choose explicitly. One set of factories supports both provider APIs and model families. Audio generation is not implemented.

## Common patterns

### Use Vertex AI

```ts
import { createGemini } from '@anvia/gemini'

const vertex = createGemini({
  vertexAi: {
    projectId: 'my-gcp-project',
    location: 'us-central1',
  },
})

const model = vertex('gemini-3.6-flash')
```

Vertex mode uses Google Application Default Credentials unless `googleAuthOptions` supplies another trusted configuration.

### Tune embeddings for retrieval

```ts
const queryEmbeddings = gemini.embedding('gemini-embedding-001', {
  taskType: 'RETRIEVAL_QUERY',
  dimensions: 768,
  maxBatchSize: 32
})
```

Use matching dimensions and a compatible task configuration when indexing and querying the same vector collection. `title` is intended for document-oriented embedding tasks.

## Compatibility

`@anvia/gemini` is ESM and uses `@google/genai`. The options for `createGemini` are a discriminated union: API-key mode cannot include `vertexAi`, and Vertex mode cannot include `apiKey`. A preconfigured `GoogleGenAI` client is the third mutually exclusive form.

## Continue

- [Get started](/packages/gemini/get-started)
- [Capabilities](/packages/gemini/capabilities)
- [Configuration](/packages/gemini/configuration)
- [Vertex AI](/packages/gemini/vertex-ai)
- [Models and media](/packages/gemini/models-and-media)
- [API reference](/packages/gemini/api-reference)
- [Releases](/packages/gemini/releases)
- [Gemini SDK guide](/sdk/providers/gemini)
- [Source changelog](https://github.com/anvia-hq/anvia/blob/main/packages/provider-gemini/CHANGELOG.md)
