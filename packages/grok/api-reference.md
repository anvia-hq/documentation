# `@anvia/grok` API reference

The package exports the callable providers `grok` and `createGrok`, the `GrokClient` class, model IDs and handle types, provider-tool factories, model constants, typed reasoning controls, image helpers, and the same surface under the `grok` namespace. It has no public subpath exports.

## Callable provider

```ts
import type OpenAI from 'openai'

type GrokProviderOptions =
  | {
      apiKey?: string
      baseUrl?: string
      headers?: Record<string, string>
      fetch?: typeof fetch
      client?: never
      http?: never
    }
  | {
      client: OpenAI
      http: {
        apiKey: string
        baseUrl?: string
        headers?: Record<string, string>
        fetch?: typeof fetch
      }
      apiKey?: never
      baseUrl?: never
      headers?: never
      fetch?: never
    }

type GrokProviderCompletionModelOptions = Omit<GrokCompletionModelOptions, 'modelId'>
type GrokProviderVariantModelOptions = Omit<GrokProviderCompletionModelOptions, 'api'>

interface GrokProvider {
  (
    modelId: GrokCompletionModelId,
    options?: GrokProviderCompletionModelOptions,
  ): GrokCompletionModelHandle
  chat(modelId: GrokCompletionModelId, options?: GrokProviderVariantModelOptions):
    GrokCompletionModelHandle
  responses(modelId: GrokCompletionModelId, options?: GrokProviderVariantModelOptions):
    GrokCompletionModelHandle
  image(modelId: GrokImageGenerationModelId): GrokImageGenerationModelHandle
  speech(): GrokSpeechGenerationModelHandle
  transcription(): GrokTranscriptionModelHandle
  listModels(options?: { abortSignal?: AbortSignal }): Promise<ModelList>
  readonly tools: typeof tools
}

type GrokDefaultProvider = GrokProvider & typeof grokNamespace

const grok: GrokDefaultProvider
function createGrok(options?: GrokProviderOptions): GrokProvider
```

The two option forms are mutually exclusive. The managed form supplies credentials and transport to a client that Anvia creates. The injected form supplies an OpenAI SDK `client` and must also supply `http`, because Grok media endpoints need credentials and transport outside that client.

| Way to create | Reads `XAI_API_KEY`, `XAI_BASE_URL` | When credentials are read | Default API |
| --- | --- | --- | --- |
| `grok(...)` | Yes | On each model creation and `listModels()` call; the client is reused while both values are unchanged | Responses |
| `createGrok()(...)` | Yes, when `apiKey` and `baseUrl` are omitted | Once, when `createGrok` is called; a missing key throws there | Responses |
| `new GrokClient(...).completionModel(...)` | No; `apiKey` is required | In the constructor | Chat Completions |

`grok(modelId, options?)` and `createGrok()(...)` pass `api: 'responses'` unless the options set `api`. `grok.chat(modelId)` and `grok.responses(modelId)` fix the API and do not accept `api`. `grok.chat(modelId)` is equivalent to `grok(modelId, { api: 'chat' })`.

`grok.tools` is the same read-only `tools` object as the root export, so provider tools can be written as `grok.tools.webSearch(...)`.

```ts
import { grok, createGrok } from '@anvia/grok'

const responsesModel = grok('grok-4.6')
const chatModel = grok.chat('grok-4.6')
const imageModel = grok.image('grok-imagine-image')
const inventory = await grok.listModels()

const provider = createGrok({
  apiKey,
  baseUrl: 'https://api.x.ai/v1',
  headers: { 'X-Application': 'research-service' },
})
const model = provider('grok-4.6')
```

## Client

```ts
import type { CompletionModelControls, ModelContextLimits } from '@anvia/core/completion'

class GrokClient {
  constructor(options: GrokClientOptions)

  completionModel<
    const ModelId extends GrokCompletionModelId,
    const Controls extends CompletionModelControls = GrokControlsFor<ModelId>,
  >(options: {
    modelId: ModelId
    api?: 'responses' | 'chat' // defaults to 'chat'
    contextLimits?: ModelContextLimits
    controls?: Controls
  }): GrokCompletionModelHandle<Controls>

  imageGenerationModel(options: {
    modelId: GrokImageGenerationModelId
  }): GrokImageGenerationModelHandle

  speechGenerationModel(): GrokSpeechGenerationModelHandle
  transcriptionModel(): GrokTranscriptionModelHandle
  listModels(options?: { abortSignal?: AbortSignal }): Promise<ModelList>
}
```

`GrokClientOptions` is the same union as `GrokProviderOptions`, except that the managed form requires `apiKey`. The class constructor reads no environment variables.

Model IDs are explicit on every factory. On the class, `api` defaults to `'chat'`, so set `'responses'` when you need Grok provider tools. Omitting `controls` applies per-model reasoning defaults derived from the model ID (`GrokControlsFor`). When injecting an OpenAI SDK client, supply `http` separately because Grok media endpoints also need credentials and transport settings.

## Provider tools

```ts
function webSearch(options?: GrokWebSearchOptions): GrokProviderTool
function xSearch(options?: GrokXSearchOptions): GrokProviderTool
function codeInterpreter(): GrokProviderTool
function fileSearch(options: GrokFileSearchOptions): GrokProviderTool
function mcp(options: GrokMcpOptions): GrokProviderTool

const tools = { webSearch, xSearch, codeInterpreter, fileSearch, mcp }
```

`webSearch()` validates mutually exclusive allowed/excluded domains. `xSearch()` does the same for handles and validates its date range. `fileSearch()` requires vector-store IDs. `mcp()` requires an HTTPS server URL that is not a private or reserved host, and validates its labels, credentials, headers, and tool allow-list.

## Other exports

The package exports known and extensible completion/image model IDs, the corresponding model handle and option types, `XAI_BASE_URL`, Grok model constants, typed reasoning controls, the provider types `GrokProvider`, `GrokProviderOptions`, `GrokProviderCompletionModelOptions`, `GrokProviderVariantModelOptions`, and `GrokDefaultProvider`, and:

```ts
function imageResponseFromGrok(
  response: unknown,
  fetchFn?: typeof fetch,
  abortSignal?: AbortSignal,
): Promise<ImageGenerationResult<unknown>>

function aspectRatio(width: number, height: number): string
```

Use `imageResponseFromGrok()` only when adapting raw xAI image responses yourself; ordinary applications should call the image-generation model contract.

Typed reasoning controls: `GROK_REASONING_EFFORTS` enumerates `none | low | medium | high | xhigh`, and `GrokControlsFor`, `GrokReasoningControls`, and `GrokReasoningEffort` type the per-model surface. The `grok-4.6`/`grok-4.7` families (`grok-4.6`, `grok-4.6-latest`, `grok-4.7`, `grok-4.7-latest`, `grok-4.20-multi-agent-0309`) allow `low` to `xhigh` with `high` as the default; `grok-4.5` allows `low | medium | high`, also defaulting to `high`; `grok-4.3` and `grok-4.3-latest` allow `none` to `high` with no default. Other model IDs expose no reasoning controls.

### Named model constants

| Constant | Model ID string |
| --- | --- |
| `GROK_4_3` | `grok-4.3` |
| `GROK_4_5` | `grok-4.5` |
| `GROK_4_6` | `grok-4.6` |
| `GROK_4_7` | `grok-4.7` |
| `GROK_4_20` | `grok-4.20` |
| `GROK_4_20_NON_REASONING` | `grok-4.20-non-reasoning` |
| `GROK_BUILD_0_1` | `grok-build-0.1` |
| `GROK_IMAGINE_IMAGE` | `grok-imagine-image` |
| `GROK_IMAGINE_IMAGE_2_0` | `grok-imagine-image-2.0` |
| `GROK_IMAGINE_IMAGE_QUALITY` | `grok-imagine-image-quality` |

Constants are source identifiers, not a live availability check. Select models explicitly and
check upstream availability for the account and endpoint you use.
