# Configuration

Start with the default `gemini` provider and `GEMINI_API_KEY`. Use `createGemini` when the application supplies credentials in code, selects Vertex AI, or injects a `GoogleGenAI` client. `GeminiClient` takes the same three forms as a class and does not read environment variables.

## Environment variables

| Variable | Used by | Purpose |
| --- | --- | --- |
| `GEMINI_API_KEY` | `gemini`, `createGemini` | API key for the Gemini Developer API. |
| `GOOGLE_API_KEY` | `gemini`, `createGemini` | Fallback when `GEMINI_API_KEY` is unset. |

Values are trimmed, and a blank value counts as unset. `gemini` reads them each time a model is created or `listModels()` runs and reuses its client while the key is unchanged. `createGemini()` reads them once, when it is called.

## Gemini Developer API

```ts
import { createGemini, gemini } from '@anvia/gemini'

const model = gemini('gemini-3.6-flash')

const provider = createGemini({
  apiKey: process.env.GEMINI_API_KEY!,
})
```

`apiKey` is optional for `createGemini` and falls back to the environment variables above. It is required by `GeminiClient` unless `client` is supplied. Do not set `project` or `location` in this mode.

## Vertex AI

```ts
import { createGemini } from '@anvia/gemini'

const provider = createGemini({
  vertexAi: {
    projectId: 'my-gcp-project',
    location: 'us-central1',
    googleAuthOptions: {
      credentials: trustedServiceAccount,
    },
  },
})
```

`projectId` and `location` are required in the `vertexAi` option shape, and the Anvia constructor rejects blank values for either when it creates the Google client. They are only omitted when an initialized `client` is supplied. `vertexAi` cannot be combined with `apiKey`.

## Inject a Google client

```ts
import { GoogleGenAI } from '@google/genai'
import { createGemini } from '@anvia/gemini'

const native = new GoogleGenAI({ apiKey })
const provider = createGemini({ client: native })
```

Injection is useful when application code also calls native files, caches, or live APIs. `client` cannot be combined with `apiKey` or `vertexAi`.

## Class-based client

`GeminiClient` remains supported with the same three forms: `new GeminiClient({ apiKey })`, `new GeminiClient({ vertexAi: { ... } })`, or `new GeminiClient({ client })`. Call `completionModel({ modelId })`, `embeddingModel({ modelId })`, `imageGenerationModel({ api, modelId })`, `transcriptionModel({ modelId })`, or `listModels()` on the instance.

## Embedding configuration

```ts
const model = gemini.embedding('gemini-embedding-001', {
  dimensions: 768,
  maxBatchSize: 50,
  taskType: 'RETRIEVAL_DOCUMENT',
  title: 'Product documentation'
})
```

Changing dimensions or semantic task changes index compatibility. Store those settings alongside collection metadata.

## Additional parameters

Completion, images, and transcription accept provider-specific additional parameters through their Anvia request types. Image requests merge a nested `config` object with the adapter’s response modality and aspect-ratio defaults. Test overrides carefully because the provider can accept combinations that no longer yield an image.

## Runtime

The package is ESM, uses Node binary utilities for media conversion, includes declarations, and should use a version compatible with its declared `@anvia/core` dependency range. Validate media and streaming behavior before targeting a non-Node runtime.
