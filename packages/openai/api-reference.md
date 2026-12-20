# `@anvia/openai` API reference

The package exports the callable providers `openai`, `createOpenAI`, and `createOpenAICompatible`, the `OpenAIClient` class, model option/handle types, known and extensible model-ID types, media model constants, typed reasoning controls, and the client surface under the `openai` namespace.

## Callable providers

```ts
import type { CompletionModelControls, ModelContextLimits } from '@anvia/core/completion'

type OpenAIProviderOptions =
  | {
      apiKey?: string
      baseUrl?: string
      headers?: Record<string, string>
      fetch?: typeof fetch
      client?: never
    }
  | {
      client: OpenAI
      apiKey?: never
      baseUrl?: never
      headers?: never
      fetch?: never
    }

interface OpenAIProvider {
  <const ModelId extends OpenAICompletionModelId, const Controls extends CompletionModelControls = OpenAIControlsFor<ModelId>>(
    modelId: ModelId,
    options?: OpenAIProviderCompletionModelOptions<ModelId, Controls>,
  ): OpenAICompletionModel<Controls>
  chat<const ModelId extends OpenAICompletionModelId, const Controls extends CompletionModelControls = OpenAIControlsFor<ModelId>>(
    modelId: ModelId,
    options?: OpenAIProviderVariantModelOptions<ModelId, Controls>,
  ): OpenAICompletionModel<Controls>
  responses<const ModelId extends OpenAICompletionModelId, const Controls extends CompletionModelControls = OpenAIControlsFor<ModelId>>(
    modelId: ModelId,
    options?: OpenAIProviderVariantModelOptions<ModelId, Controls>,
  ): OpenAICompletionModel<Controls>
  embedding(modelId: OpenAIEmbeddingModelId, options?: OpenAIProviderEmbeddingModelOptions): OpenAIEmbeddingModelHandle
  image(modelId: OpenAIImageGenerationModelId): OpenAIImageGenerationModelHandle
  speech(modelId: OpenAISpeechGenerationModelId): OpenAISpeechGenerationModelHandle
  transcription(modelId: OpenAITranscriptionModelId): OpenAITranscriptionModelHandle
  decision(modelId: OpenAIDecisionModelId): OpenAIDecisionModelHandle
  listModels(options?: { abortSignal?: AbortSignal }): Promise<ModelList>
}

const openai: OpenAIDefaultProvider
function createOpenAI(options?: OpenAIProviderOptions): OpenAIProvider
```

`OpenAIProviderCompletionModelOptions` is the `completionModel()` options without `modelId`: `api?`, `contextLimits?`, and `controls?`. `OpenAIProviderVariantModelOptions` is the same without `api`, because `.chat()` and `.responses()` select it. `OpenAIProviderEmbeddingModelOptions` is `dimensions?`, `user?`, and `maxBatchSize?`.

| Member | Behavior |
| --- | --- |
| `openai` | Default provider. Reads `OPENAI_API_KEY` (required) and optional `OPENAI_BASE_URL` when a model is first created, and rebuilds its client when `OPENAI_API_KEY`, `OPENAI_BASE_URL`, `OPENAI_ORG_ID`, `OPENAI_PROJECT_ID`, or `OPENAI_CUSTOM_HEADERS` change. |
| `createOpenAI(options)` | Creates a provider from explicit options when called. `apiKey` falls back to `OPENAI_API_KEY`; a missing key throws. |
| Calling the provider | Returns a completion model on the Responses API. `options.api` overrides it. |
| `.chat(modelId)`, `.responses(modelId)` | Return a completion model on the named API. |
| `.embedding`, `.image`, `.speech`, `.transcription`, `.decision` | Return the same handles as the matching `OpenAIClient` factory. |
| `.listModels()` | Returns the endpoint's model inventory. Rejects asynchronously when credentials are missing. |

The managed options (`apiKey`, `baseUrl`, `headers`, `fetch`) and the injected `client` are mutually exclusive; mixing them throws `createOpenAI cannot combine client with <option>.`

`OpenAIDefaultProvider` is `OpenAIProvider` combined with the `openai` namespace, so the exported value also carries `OpenAIClient`, the types, and the constants.

## OpenAI-compatible provider

```ts
type OpenAICompatibleProviderOptions =
  | {
      name: string
      baseUrl: string
      apiKey?: string
      headers?: Record<string, string>
      fetch?: typeof fetch
      api?: 'chat' | 'responses'
      capabilities?: Partial<CompletionModelCapabilities>
      client?: never
    }
  | {
      name: string
      client: OpenAI
      baseUrl?: never
      apiKey?: never
      headers?: never
      fetch?: never
      api?: 'chat' | 'responses'
      capabilities?: Partial<CompletionModelCapabilities>
    }

type OpenAICompatibleModelOptions<Controls extends CompletionModelControls = NoCompletionModelControls> = {
  api?: 'chat' | 'responses'
  contextLimits?: ModelContextLimits
  controls?: Controls
  capabilities?: Partial<CompletionModelCapabilities>
}

interface OpenAICompatibleProvider<ModelId extends string = string> {
  <const Controls extends CompletionModelControls = NoCompletionModelControls>(
    modelId: ModelId,
    options?: OpenAICompatibleModelOptions<Controls>,
  ): OpenAICompletionModel<Controls>
  chat<const Controls extends CompletionModelControls = NoCompletionModelControls>(
    modelId: ModelId,
    options?: OpenAICompatibleVariantModelOptions<Controls>,
  ): OpenAICompletionModel<Controls>
  responses<const Controls extends CompletionModelControls = NoCompletionModelControls>(
    modelId: ModelId,
    options?: OpenAICompatibleVariantModelOptions<Controls>,
  ): OpenAICompletionModel<Controls>
  embedding(modelId: string, options?: OpenAIProviderEmbeddingModelOptions): OpenAIEmbeddingModelHandle
  listModels(options?: { abortSignal?: AbortSignal }): Promise<ModelList>
}

function createOpenAICompatible<ModelId extends string = string>(
  options: OpenAICompatibleProviderOptions,
): OpenAICompatibleProvider<ModelId>
```

`OpenAICompatibleVariantModelOptions` is `OpenAICompatibleModelOptions` without `api`. The generic restricts model IDs to a union when you want one; the default is `string`.

`createOpenAICompatible` throws a `TypeError` when `name` is empty, when `baseUrl` is missing or not an `http:` or `https:` URL, when `apiKey` is blank, or when `client` is combined with managed options (`createOpenAICompatible cannot combine client with <option>.`). Defaults and environment behavior are described in [Compatible endpoints](/packages/openai/compatible-endpoints).

## Client

```ts
import type OpenAI from 'openai'

type OpenAIClientOptions =
  | {
      apiKey: string
      baseUrl?: string
      headers?: Record<string, string>
      fetch?: typeof fetch
      client?: never
    }
  | {
      client: OpenAI
      apiKey?: never
      baseUrl?: never
      headers?: never
      fetch?: never
    }

class OpenAIClient {
  constructor(options: OpenAIClientOptions)

  completionModel<
    const ModelId extends OpenAICompletionModelId,
    const Controls extends CompletionModelControls = OpenAIControlsFor<ModelId>,
  >(options: {
    modelId: ModelId
    api?: 'responses' | 'chat'
    contextLimits?: ModelContextLimits
    controls?: Controls
  }): OpenAICompletionModel<Controls>

  decisionModel(options: OpenAIDecisionModelOptions): OpenAIDecisionModelHandle

  embeddingModel(options: {
    modelId: OpenAIEmbeddingModelId
    dimensions?: number
    user?: string
    maxBatchSize?: number
  }): OpenAIEmbeddingModelHandle

  imageGenerationModel(options: {
    modelId: OpenAIImageGenerationModelId
  }): OpenAIImageGenerationModelHandle

  speechGenerationModel(options: {
    modelId: OpenAISpeechGenerationModelId
  }): OpenAISpeechGenerationModelHandle

  transcriptionModel(options: {
    modelId: OpenAITranscriptionModelId
  }): OpenAITranscriptionModelHandle

  listModels(options?: { abortSignal?: AbortSignal }): Promise<ModelList>
}
```

All constructors and factories require one options object. `completionModel()` defaults to `api: 'chat'`; `baseUrl` does not select it. Omitting `controls` applies per-model reasoning defaults derived from the model ID (`OpenAIControlsFor`). The two client forms are mutually exclusive: either provide managed connection options or inject an initialized OpenAI SDK client. The constructor requires `apiKey` and does not read environment variables.

## Model IDs and handles

The package exports known-ID unions and extensible IDs for completion, embedding, image generation, speech generation, and transcription. Factory results are exported as contract-oriented handle types:

```ts
type OpenAICompletionModel<Controls extends CompletionModelControls = CompletionModelControls> =
  StreamingCompletionModel<unknown, Controls>
type OpenAIEmbeddingModelHandle = EmbeddingModel
type OpenAIImageGenerationModelHandle = ImageGenerationModel<unknown>
type OpenAISpeechGenerationModelHandle = SpeechGenerationModel<unknown>
type OpenAITranscriptionModelHandle = TranscriptionModel<unknown>
```

Known IDs provide autocomplete while `ModelId<Known>` still permits provider or gateway IDs that are not yet in the package. `KnownOpenAICompletionModelId` includes `gpt-6.3-astra`, which has a 1M context window and 128K output limit; `gpt-6*` IDs use reasoning-effort controls restricted to `low`, `medium`, `high`, `xhigh`, and `max` (default `medium`).

## Constants and namespace

```ts
import {
  DALL_E_2,
  DALL_E_3,
  GPT_4O_MINI_TRANSCRIBE,
  GPT_4O_MINI_TTS,
  GPT_4O_TRANSCRIBE,
  GPT_4O_TRANSCRIBE_DIARIZE,
  GPT_IMAGE_1,
  GPT_IMAGE_2,
  GPT_6_LUNA,
  GPT_TRANSCRIBE,
  OPENAI_REASONING_EFFORTS,
  TTS_1,
  TTS_1_HD,
  WHISPER_1,
  openai,
} from '@anvia/openai'
```

`openai` is the callable default provider. The `openai` namespace carries the same types and constants as the root entry point, including the provider, compatible-provider, client, and model types. The package has one public subpath, `@anvia/openai/adapters`, described below.

`OPENAI_REASONING_EFFORTS` enumerates every accepted reasoning effort (`none`, `minimal`, `low`, `medium`, `high`, `xhigh`, `max`). `OpenAIControlsFor`, `OpenAIReasoningControls`, and `OpenAIReasoningEffort` type the per-model controls surface; `OpenAICompletionModelOptions` mirrors the `completionModel()` options.

## Adapters subpath

`@anvia/openai/adapters` (added in `1.2.0`) exports `OpenAIResponsesCompletionModel`, the reusable Responses completion model. Provider packages such as [`@anvia/azure`](/packages/azure) extend it and override its protected hooks: `normalizeStream(stream)` adapts endpoint-specific stream events before they are mapped, and `requestParams(request)` adapts the outgoing request. Subclasses can also override `provider` and `traceRequest()`. OpenAI's own parser keeps native event handling, including unnamed argument events, and validates tool-call names on completed calls. Application code should create models through `openai`, `createOpenAI`, `createOpenAICompatible`, or `OpenAIClient` from the root entry point.

## Decision models

`OpenAIDecisionModelOptions` is `{ modelId: OpenAIDecisionModelId }`, and
`OpenAIDecisionModelHandle` is `DecisionModel<unknown>`. `KnownOpenAIDecisionModelId` is the type of
`GPT_6_LUNA`; `OpenAIDecisionModelId` also admits extensible string IDs. These types are exported
from the root and `openai` namespace. Create decision models with `openai.decision()` or the client factory rather than internal model classes.
See [OpenAI decisions](/packages/openai/decisions) for mappings, limits, and refusal handling.
