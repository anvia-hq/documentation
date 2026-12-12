# `@anvia/anthropic` API reference

Import every public symbol from `@anvia/anthropic`. The package has no public subpath exports.

## Callable providers

```ts
type AnthropicProviderOptions =
  | { apiKey?: string; baseUrl?: string; client?: never }
  | { client: Anthropic; apiKey?: never; baseUrl?: never }

type AnthropicProviderCompletionModelOptions = Omit<
  AnthropicCompletionModelOptions,
  'modelId'
>

interface AnthropicProvider {
  (modelId: AnthropicCompletionModelId, options?: AnthropicProviderCompletionModelOptions):
    AnthropicCompletionModelHandle
  listModels(options?: { abortSignal?: AbortSignal }): Promise<ModelList>
}

interface AnthropicVertexProvider {
  (modelId: AnthropicCompletionModelId, options?: AnthropicProviderCompletionModelOptions):
    AnthropicVertexCompletionModelHandle
}

type AnthropicDefaultProvider = AnthropicProvider & typeof anthropicNamespace

const anthropic: AnthropicDefaultProvider
function createAnthropic(options?: AnthropicProviderOptions): AnthropicProvider
function createAnthropicVertex(options?: AnthropicVertexClientOptions): AnthropicVertexProvider
```

`anthropic(modelId, options?)` creates a completion model with `ANTHROPIC_API_KEY` (required) and the optional `ANTHROPIC_BASE_URL`. Both are read from `process.env` each time a model is created or listed, and the underlying client is reused while the values are unchanged. `anthropic.listModels()` lists models from the configured Anthropic API.

`createAnthropic(options?)` builds the provider once. Without `apiKey`, it reads `ANTHROPIC_API_KEY`; without `baseUrl`, it reads `ANTHROPIC_BASE_URL`. `createAnthropic({ client })` reuses an official `Anthropic` SDK client and cannot be combined with `apiKey` or `baseUrl`.

`createAnthropicVertex(options?)` takes the same options as the `AnthropicVertexClient` constructor and returns a callable provider without `listModels()`.

Every provider call takes an explicit model ID. There is no default model.

```ts
import { anthropic, createAnthropic, createAnthropicVertex } from '@anvia/anthropic'

const model = anthropic('claude-sonnet-5', { promptCache: true })

const provider = createAnthropic({ apiKey, baseUrl: 'https://api.anthropic.com' })
const compatibleModel = provider('provider/model-name')
const inventory = await provider.listModels()

const vertex = createAnthropicVertex({ projectId, region: 'global' })
const vertexModel = vertex('claude-sonnet-5')
```

## Direct Anthropic client

```ts
type AnthropicClientOptions =
  | { apiKey: string; baseUrl?: string; client?: never }
  | { client: Anthropic; apiKey?: never; baseUrl?: never }

type AnthropicCompletionModelOptions = {
  modelId: AnthropicCompletionModelId
  contextLimits?: ModelContextLimits
  controls?: Controls
  promptCache?: AnthropicPromptCacheSettings
}

class AnthropicClient implements ModelListingClient {
  constructor(options: AnthropicClientOptions)
  completionModel(options: AnthropicCompletionModelOptions):
    AnthropicCompletionModelHandle
  listModels(options?: { abortSignal?: AbortSignal }): Promise<ModelList>
}
```

The class constructors require an options object, and `AnthropicClient` does not read environment variables: `apiKey` is required unless `client` is supplied. Managed credentials and an injected SDK client are mutually exclusive. The completion model ID is explicit; there is no default model.

`AnthropicCompletionModelHandle` is a `StreamingCompletionModel<unknown, Controls>`. It normalizes Messages API responses, stream events, usage, tool calls, documents, images, and reasoning into Anvia completion contracts.
`completionModel()` accepts optional `controls` and `promptCache` on both clients, and the callable providers accept the same options as their second argument. `promptCache: true` adds
Anthropic cache breakpoints with the 5-minute TTL; `{ ttl: '1h' }` uses the extended cache. See
[Prompt caching](/sdk/providers/anthropic/prompt-caching). When omitted, controls resolve from the model ID through the exported `AnthropicControlsFor` type, which tiers a typed reasoning-effort control drawn from `ANTHROPIC_REASONING_EFFORTS` (`low`, `medium`, `high`, `xhigh`, `max`): `claude-fable-5`, `claude-mythos-5`, `claude-opus-4-7`, `claude-opus-4-8`, `claude-opus-5`, and `claude-sonnet-5` accept all five efforts; `claude-mythos-preview`, `claude-opus-4-6`, and `claude-sonnet-4-6` accept up to `max`; `claude-opus-4-5` accepts up to `high`; unknown IDs expose no controls. The selected effort is forwarded as `output_config.effort` on the Messages request.

## Vertex AI client

```ts
type AnthropicVertexClientOptions =
  | (Omit<ClientOptions, 'maxRetries'> & { client?: never })
  | { client: AnthropicVertex /* all managed options are excluded */ }

type AnthropicVertexCompletionModelOptions = {
  modelId: AnthropicCompletionModelId
  contextLimits?: ModelContextLimits
  controls?: Controls
  promptCache?: AnthropicPromptCacheSettings
}

class AnthropicVertexClient {
  constructor(options: AnthropicVertexClientOptions)
  completionModel(options: AnthropicVertexCompletionModelOptions):
    AnthropicVertexCompletionModelHandle
}
```

`ClientOptions` comes from `@anthropic-ai/vertex-sdk`. The class constructor requires an options object. Vertex and injected-client construction are mutually exclusive, the model ID is required, and this client intentionally has no `listModels()` method.

## Model IDs and namespace

`AnthropicCompletionModelId` is `ModelId<KnownAnthropicCompletionModelId>`, preserving autocomplete for known Claude IDs while accepting other string IDs. The exact known-ID union is exported and evolves with provider support.

`AnthropicDefaultProvider` is `AnthropicProvider` combined with the package namespace, so `anthropic` is callable and also carries the class and every public option, handle, and model-ID type as read-only properties. The types are also reachable as `anthropic.AnthropicClientOptions`, `anthropic.AnthropicCompletionModelOptions`, and so on.
