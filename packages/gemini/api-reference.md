# `@anvia/gemini` API reference

Import public symbols from `@anvia/gemini`; the package has no public subpath exports.

## Callable provider

```ts
type GeminiProviderOptions =
  | { apiKey?: string; vertexAi?: never; client?: never }
  | {
      vertexAi: {
        projectId: string
        location: string
        googleAuthOptions?: GoogleGenAIOptions['googleAuthOptions']
      }
      apiKey?: never
      client?: never
    }
  | { client: GoogleGenAI; apiKey?: never; vertexAi?: never }

type GeminiProviderCompletionModelOptions = Omit<GeminiCompletionModelOptions, 'modelId'>
type GeminiProviderEmbeddingModelOptions = Omit<GeminiEmbeddingModelOptions, 'modelId'>
type GeminiProviderImageModelOptions = { api?: 'generateContent' | 'generateImages' }

interface GeminiProvider {
  (modelId: GeminiCompletionModelId, options?: GeminiProviderCompletionModelOptions):
    GeminiCompletionModelHandle
  embedding(
    modelId: GeminiEmbeddingModelId,
    options?: GeminiProviderEmbeddingModelOptions,
  ): GeminiEmbeddingModelHandle
  image(
    modelId: GeminiGenerateContentImageModelId | GeminiGenerateImagesModelId,
    options?: GeminiProviderImageModelOptions,
  ): GeminiImageGenerationModelHandle
  transcription(modelId: GeminiTranscriptionModelId): GeminiTranscriptionModelHandle
  listModels(options?: { abortSignal?: AbortSignal }): Promise<ModelList>
}

type GeminiDefaultProvider = GeminiProvider & typeof geminiNamespace

const gemini: GeminiDefaultProvider
function createGemini(options?: GeminiProviderOptions): GeminiProvider
```

`gemini(modelId, options?)` is the default provider for the Gemini Developer API. It reads `GEMINI_API_KEY`, or `GOOGLE_API_KEY` when `GEMINI_API_KEY` is unset, each time a model is created or listed, and it reuses its client while the key is unchanged.

`createGemini(options?)` builds the provider once with one of three mutually exclusive forms:

- `{ apiKey }`, or no options, falls back to `GEMINI_API_KEY` and then `GOOGLE_API_KEY`.
- `{ vertexAi: { projectId, location, googleAuthOptions? } }` uses Vertex AI with Google Application Default Credentials unless `googleAuthOptions` says otherwise. It cannot be combined with `apiKey`.
- `{ client }` reuses a `GoogleGenAI` instance owned by the application.

Every call takes an explicit model ID. `image()` chooses its provider API from the model ID when `api` is omitted: IDs that start with `imagen-` or `models/imagen-` use `generateImages`, and every other ID uses `generateContent`.

```ts
import { GEMINI_3_PRO_IMAGE, createGemini, gemini } from '@anvia/gemini'

const model = gemini('gemini-3.6-flash')
const embeddings = gemini.embedding('gemini-embedding-001', { dimensions: 256 })
const imageModel = gemini.image(GEMINI_3_PRO_IMAGE)
const inventory = await gemini.listModels()

const vertex = createGemini({
  vertexAi: { projectId, location: 'us-central1' },
})
const vertexModel = vertex('gemini-3.6-flash')
```

## Client

```ts
type GeminiClientOptions =
  | { apiKey: string; vertexAi?: never; client?: never }
  | {
      vertexAi: {
        projectId: string
        location: string
        googleAuthOptions?: GoogleGenAIOptions['googleAuthOptions']
      }
      apiKey?: never
      client?: never
    }
  | { client: GoogleGenAI; apiKey?: never; vertexAi?: never }

class GeminiClient {
  constructor(options: GeminiClientOptions)
  completionModel(options: {
    modelId: GeminiCompletionModelId
    contextLimits?: ModelContextLimits
    controls?: Controls
  }): GeminiCompletionModelHandle
  embeddingModel(options: GeminiEmbeddingModelOptions): GeminiEmbeddingModelHandle
  imageGenerationModel(
    options:
      | { api: 'generateContent'; modelId: GeminiGenerateContentImageModelId }
      | { api: 'generateImages'; modelId: GeminiGenerateImagesModelId },
  ): GeminiImageGenerationModelHandle
  transcriptionModel(options: {
    modelId: GeminiTranscriptionModelId
  }): GeminiTranscriptionModelHandle
  listModels(options?: { abortSignal?: AbortSignal }): Promise<ModelList>
}
```

`GeminiClient` is the class-based form of the same surface and does not read environment variables: its constructor requires `apiKey`, `vertexAi`, or `client`. API-key, Vertex AI, and injected-client modes are mutually exclusive. All of its model factories require an options object with an explicit model ID, and `imageGenerationModel()` requires the `api` discriminant.
When `controls` is omitted on `completionModel()`, known model IDs receive typed reasoning-effort controls resolved through `geminiControlsForModel`: efforts `minimal`, `low`, `medium`, `high`, and `xhigh` (exported as `GEMINI_REASONING_EFFORTS`), tiered per model; the Hydrogen and Neon families accept `xhigh`, and unknown IDs expose no controls. The same resolution applies when `controls` is omitted on `gemini(modelId)`.

## Embedding options

```ts
type GeminiEmbeddingModelOptions = {
  modelId: GeminiEmbeddingModelId
  dimensions?: number
  maxBatchSize?: number
  taskType?: GeminiEmbeddingTaskType
  title?: string
}
```

`GeminiProviderEmbeddingModelOptions` is the same type without `modelId`, which `gemini.embedding(modelId, options?)` takes as its first argument.

`GeminiEmbeddingTaskType` includes retrieval query/document, semantic similarity, classification, clustering, question answering, fact verification, and code retrieval query.

## Images

The `api` discriminant selects the provider surface. `generateContent` accepts Gemini image-capable IDs; `generateImages` accepts Imagen IDs. Both return the common `ImageGenerationModel<unknown>` handle.

`gemini.image(modelId, { api? })` makes the discriminant optional and defaults it from the model ID as described under [Callable provider](#callable-provider). Any other `api` value throws. `GeminiProviderImageModelOptions` is the exported option type.

The package exports `GEMINI_2_5_FLASH_IMAGE`, `GEMINI_3_1_FLASH_IMAGE`, `GEMINI_3_1_FLASH_LITE_IMAGE`, `GEMINI_3_PRO_IMAGE`, `GEMINI_3_PRO_IMAGE_PREVIEW`, and `IMAGEN_4_GENERATE` as convenient known IDs.

## Exported types

The root exports known and extensible model-ID types, model option types, contract-oriented handle types for completion, embeddings, images, and transcription, the provider types `GeminiProvider`, `GeminiProviderOptions`, `GeminiProviderCompletionModelOptions`, `GeminiProviderEmbeddingModelOptions`, `GeminiProviderImageModelOptions`, and `GeminiDefaultProvider`, plus the same surface under the `gemini` namespace.

`GeminiDefaultProvider` is `GeminiProvider` combined with the package namespace, so `gemini` is callable and also carries every public type as read-only properties.
