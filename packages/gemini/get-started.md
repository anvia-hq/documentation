# Get started

Install the adapter with Core:

```sh
pnpm add @anvia/core @anvia/gemini
```

Set `GEMINI_API_KEY` (or `GOOGLE_API_KEY`) in the server environment for the Gemini Developer API, then pass a model from the default `gemini` provider into an agent:

```ts
import { Agent } from '@anvia/core'
import { gemini } from '@anvia/gemini'

const agent = new Agent({
  id: 'assistant',
  model: gemini('gemini-3.6-flash')
})

const result = await agent.generate({
    prompt: 'Summarize this document.'
})

if (result.type === 'response') {
  console.log(result.output)
}
```

## Supply configuration in code

`createGemini` returns the same kind of callable provider with explicit options. `GeminiClient` remains supported as the class-based form:

```ts
import { GeminiClient, createGemini } from '@anvia/gemini'

const provider = createGemini({
  apiKey: process.env.GEMINI_API_KEY!,
})

const model = provider('gemini-3.6-flash')

const client = new GeminiClient({
  apiKey: process.env.GEMINI_API_KEY!,
})

const classModel = client.completionModel({
  modelId: 'gemini-3.6-flash'
})
```

## Add embeddings

```ts
const documents = gemini.embedding('gemini-embedding-001', {
  taskType: 'RETRIEVAL_DOCUMENT',
  dimensions: 768
})

const vectors = await documents.embedTexts([
  'Anvia is a provider-neutral TypeScript runtime.',
])
```

Create a second model configured with `RETRIEVAL_QUERY` for queries while keeping model and dimensions aligned with indexed documents.

## Use Vertex AI

```ts
import { createGemini } from '@anvia/gemini'

const vertex = createGemini({
  vertexAi: {
    projectId: 'my-gcp-project',
    location: 'us-central1',
  },
})
```

Vertex mode and API-key mode are mutually exclusive. See [Vertex AI](/packages/gemini/vertex-ai).

## Before production

- Keep credentials server-side.
- Create a model or call `createGemini()` during startup so a missing key fails before the first request.
- Use explicit model IDs for each capability.
- Confirm model availability in the selected API or Vertex region.
- Test image, audio, tools, and schemas with the exact model.
- Reindex vectors when dimensions or task configuration changes.
- Treat malformed provider output as an error.
