# `@anvia/azure` API reference

The package exports the callable providers `azure` and `createAzureOpenAI`, the `AzureOpenAIClient` class and its `AzureOpenAIClientOptions` type, and `AzureOpenAI`-prefixed aliases for the shared OpenAI completion, embedding, image generation, speech generation, and transcription option and handle types. It has no public subpath exports.

## Callable providers

```ts
import type OpenAI from 'openai'

type AzureOpenAIProviderOptions =
  | (
      | { endpoint?: string; baseUrl?: never }
      | { baseUrl?: string; endpoint?: never }
    ) &
    (
      | { apiKey?: string; azureADTokenProvider?: never }
      | { azureADTokenProvider: () => Promise<string>; apiKey?: never }
    ) & {
      headers?: Record<string, string>
      fetch?: typeof fetch
      client?: never
    }
  | {
      client: OpenAI
      endpoint?: never
      baseUrl?: never
      apiKey?: never
      azureADTokenProvider?: never
      headers?: never
      fetch?: never
    }

interface AzureOpenAIProvider {
  <const ModelId extends OpenAICompletionModelId, const Controls extends CompletionModelControls = OpenAIControlsFor<ModelId>>(
    modelId: ModelId,
    options?: AzureOpenAIProviderCompletionModelOptions<ModelId, Controls>,
  ): AzureOpenAICompletionModel<Controls>
  chat<const ModelId extends OpenAICompletionModelId, const Controls extends CompletionModelControls = OpenAIControlsFor<ModelId>>(
    modelId: ModelId,
    options?: AzureOpenAIProviderVariantModelOptions<ModelId, Controls>,
  ): AzureOpenAICompletionModel<Controls>
  responses<const ModelId extends OpenAICompletionModelId, const Controls extends CompletionModelControls = OpenAIControlsFor<ModelId>>(
    modelId: ModelId,
    options?: AzureOpenAIProviderVariantModelOptions<ModelId, Controls>,
  ): AzureOpenAICompletionModel<Controls>
  embedding(modelId: OpenAIEmbeddingModelId, options?: AzureOpenAIProviderEmbeddingModelOptions): AzureOpenAIEmbeddingModelHandle
  image(modelId: OpenAIImageGenerationModelId): AzureOpenAIImageGenerationModelHandle
  speech(modelId: OpenAISpeechGenerationModelId): AzureOpenAISpeechGenerationModelHandle
  transcription(modelId: OpenAITranscriptionModelId): AzureOpenAITranscriptionModelHandle
  listModels(options?: { abortSignal?: AbortSignal }): Promise<ModelList>
}

const azure: AzureDefaultProvider
function createAzureOpenAI(options?: AzureOpenAIProviderOptions): AzureOpenAIProvider
```

`OpenAICompletionModelId`, `OpenAIControlsFor`, and the media model-ID types are the `@anvia/openai` types. `AzureOpenAIProviderCompletionModelOptions` is `api?`, `contextLimits?`, and `controls?`; `AzureOpenAIProviderVariantModelOptions` is the same without `api`; `AzureOpenAIProviderEmbeddingModelOptions` is `dimensions?`, `user?`, and `maxBatchSize?`.

| Member | Behavior |
| --- | --- |
| `azure` | Default provider. Reads `AZURE_OPENAI_ENDPOINT` (or `AZURE_OPENAI_BASE_URL`) and `AZURE_OPENAI_API_KEY` when a model is first created, and rebuilds its client when either changes. Throws when the endpoint or key is missing. |
| `createAzureOpenAI(options)` | Creates a provider from explicit options when called. `endpoint` or `baseUrl` falls back to the environment variables; `apiKey` falls back to `AZURE_OPENAI_API_KEY`. |
| Calling the provider | Returns a completion model on the Responses API. `options.api` overrides it. |
| `.chat(modelId)`, `.responses(modelId)` | Return a completion model on the named API. |
| `.embedding`, `.image`, `.speech`, `.transcription` | Return the same handles as the matching `AzureOpenAIClient` factory. |
| `.listModels()` | Returns the endpoint's model inventory. Missing configuration rejects the promise instead of throwing synchronously. |

The provider has no `.decision()` method. `AzureDefaultProvider` is `AzureOpenAIProvider` combined with the `azure` namespace, so the exported value also carries `AzureOpenAIClient` and the type aliases below.

`createAzureOpenAI` throws a `TypeError` when both `endpoint` and `baseUrl` are given (`createAzureOpenAI requires exactly one of endpoint or baseUrl.`) or when both `apiKey` and `azureADTokenProvider` are given (`createAzureOpenAI requires exactly one of apiKey or azureADTokenProvider.`). `client` cannot be combined with any managed option (`createAzureOpenAI cannot combine client with <option>.`). With neither option of a pair given and no matching environment variable, or with a blank `apiKey`, it throws `Missing Azure OpenAI endpoint`, `Missing Azure OpenAI credentials`, or `AzureOpenAIClient apiKey must be a non-empty string.`

## Client

```ts
import type OpenAI from 'openai'

type AzureOpenAIClientOptions =
  | ({ endpoint: string; baseUrl?: never } | { baseUrl: string; endpoint?: never }) &
      (
        | { apiKey: string; azureADTokenProvider?: never }
        | { azureADTokenProvider: () => Promise<string>; apiKey?: never }
      ) & {
        headers?: Record<string, string>
        fetch?: typeof fetch
        client?: never
      }
  | {
      client: OpenAI
      endpoint?: never
      baseUrl?: never
      apiKey?: never
      azureADTokenProvider?: never
      headers?: never
      fetch?: never
    }

class AzureOpenAIClient {
  constructor(options: AzureOpenAIClientOptions)

  completionModel(options: AzureOpenAICompletionModelOptions): AzureOpenAICompletionModel
  embeddingModel(options: AzureOpenAIEmbeddingModelOptions): AzureOpenAIEmbeddingModelHandle
  imageGenerationModel(
    options: AzureOpenAIImageGenerationModelOptions,
  ): AzureOpenAIImageGenerationModelHandle
  speechGenerationModel(
    options: AzureOpenAISpeechGenerationModelOptions,
  ): AzureOpenAISpeechGenerationModelHandle
  transcriptionModel(
    options: AzureOpenAITranscriptionModelOptions,
  ): AzureOpenAITranscriptionModelHandle
  listModels(options?: { abortSignal?: AbortSignal }): Promise<ModelList>
}
```

`completionModel({ modelId, api?, contextLimits?, controls? })` takes the deployment name as `modelId`, with `api` defaulting to `'chat'`. The option and handle types are the corresponding `@anvia/openai` types under an `AzureOpenAI` prefix:

| Azure alias | Source type |
| --- | --- |
| `AzureOpenAICompletionModel`, `AzureOpenAICompletionModelOptions` | `OpenAICompletionModel`, `OpenAICompletionModelOptions` |
| `AzureOpenAIEmbeddingModelHandle`, `AzureOpenAIEmbeddingModelOptions` | `OpenAIEmbeddingModelHandle`, `OpenAIEmbeddingModelOptions` |
| `AzureOpenAIImageGenerationModelHandle`, `AzureOpenAIImageGenerationModelOptions` | `OpenAIImageGenerationModelHandle`, `OpenAIImageGenerationModelOptions` |
| `AzureOpenAISpeechGenerationModelHandle`, `AzureOpenAISpeechGenerationModelOptions` | `OpenAISpeechGenerationModelHandle`, `OpenAISpeechGenerationModelOptions` |
| `AzureOpenAITranscriptionModelHandle`, `AzureOpenAITranscriptionModelOptions` | `OpenAITranscriptionModelHandle`, `OpenAITranscriptionModelOptions` |

Handles report `provider: 'azure-openai'`. Chat request traces report `azure-openai-chat` and Responses traces report `azure-openai-responses`. `listModels()` failures throw a `ModelListingError` with `provider: 'azure-openai'` and the original error as `cause`.

## Errors

`createAzureOpenAI` validates its options when called. `AzureOpenAIClient` validates in its constructor, and the default `azure` provider validates when it creates its client at first use. Each throws `TypeError` for invalid endpoint, credential, or option combinations, as listed in [Configuration](/packages/azure/configuration#client-options).

Starting in `0.1.3`, a plain `http://` URL in either `endpoint` or `baseUrl` with a non-loopback host throws during construction, before any request:

```text
TypeError: AzureOpenAIClient requires HTTPS for non-loopback endpoints; plain HTTP is allowed only for loopback development hosts.
```

Use `https://` for remote endpoints and gateways. HTTP remains allowed for loopback development hosts (`localhost`, `127.0.0.1`, or `[::1]`).

Azure Responses streams that cannot resolve or that conflict on a function name reject with a `CompletionProviderOutputError` of kind `invalid-tool-call`.

## Related `@anvia/openai` export

`@anvia/openai/adapters` (added in `@anvia/openai` 1.2.0) exports `OpenAIResponsesCompletionModel`, the reusable Responses model that provider packages extend. See [Migrate from `@anvia/openai`](/packages/azure/migration#build-a-similar-provider).

Return to the [`@anvia/azure` overview](/packages/azure).
