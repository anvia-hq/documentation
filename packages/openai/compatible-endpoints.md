# Compatible endpoints

`@anvia/openai` reaches services that implement an OpenAI-compatible API through two routes:

- `createOpenAICompatible(options)`, a callable provider for OpenRouter, Ollama, LM Studio, DeepSeek, Groq, vLLM, gateways, and local servers. It defaults to Chat Completions, accepts keyless endpoints, and labels telemetry with a name you choose.
- `OpenAIClient` with `baseUrl`, the class-based route. It requires an API key and reports the `openai` provider identity.

## Create a compatible provider

```ts
import { Agent } from '@anvia/core'
import { createOpenAICompatible } from '@anvia/openai'

const openrouter = createOpenAICompatible({
  name: 'openrouter',
  baseUrl: 'https://openrouter.ai/api/v1',
  apiKey: process.env.OPENROUTER_API_KEY,
})

const agent = new Agent({
  id: 'assistant',
  model: openrouter('openai/gpt-5.6-sol'),
})
```

| Option | Purpose |
| --- | --- |
| `name` | Required, non-empty. Stamped on models, request traces, and listing errors. |
| `baseUrl` | Required. The API root as an `http:` or `https:` URL, including any path prefix such as `/v1`. |
| `apiKey` | Optional. When omitted, the endpoint receives no `Authorization` header. |
| `headers` | Default headers, such as gateway routing values. An explicit `Authorization` header is kept. |
| `fetch` | Replaces the `fetch` used by the SDK client. |
| `api` | Default wire API for completion models: `'chat'` (the default) or `'responses'`. |
| `capabilities` | Default capability overrides merged into every completion model. |
| `client` | Reuses an initialized official OpenAI SDK client instead of the options above. |

`client` cannot be combined with `baseUrl`, `apiKey`, `headers`, or `fetch`; mixing them throws.

### Defaults

- **Chat Completions.** Calling the provider or omitting `api` uses Chat Completions, the API most compatible services implement. `.responses(modelId)` selects the Responses API, and per-model `api` overrides the provider default.
- **Free-form model IDs.** Model IDs are plain strings, so `provider/model-name`, `qwen3:32b`, and gateway aliases all work. No known-model context limits or reasoning controls are applied by default; pass `contextLimits`, `controls`, and `capabilities` per model or as provider defaults.
- **Capability declarations.** Chat models declare streaming, tools, tool choice, image input, output schemas, and reasoning, but not document input or provider-executed tools. Responses models add document input and start with provider-executed tools turned off. Pass `capabilities` to correct either set for your endpoint.
- **Keyless requests.** Without `apiKey`, no `Authorization` header is sent. Headers named in `OPENAI_CUSTOM_HEADERS` are always stripped, and the SDK never adds the OpenAI organization or project headers, so OpenAI credentials cannot leak into a third-party endpoint.
- **Provider identity.** Models report `provider` equal to `name`. Request traces report `name` for Responses models and `name-chat` for Chat Completions models. `listModels()` failures throw a `ModelListingError` with the same `name`.
- **Retries.** The SDK client the provider creates sets `maxRetries: 0`. Application retry policy owns retries. An injected `client` keeps its own retry setting.
- **Completion and embeddings only.** The provider exposes `.embedding(modelId, options?)` and `.listModels()`. It has no image, speech, transcription, or decision methods.

## Local and keyless servers

Omit `apiKey` for servers that do not authenticate:

```ts
const ollama = createOpenAICompatible({
  name: 'ollama',
  baseUrl: 'http://localhost:11434/v1',
})

const model = ollama('qwen3:32b')
```

Test an endpoint that does accept a key with the key present. A server that ignores credentials in development may enforce them in production.

## Select the Responses API

Use Responses only when the service documents that compatibility. Set `api: 'responses'` as the provider default, or call `.responses(modelId)` for one model:

```ts
const model = openrouter.responses('provider/model-name', {
  contextLimits: { contextWindow: 64_000, maxOutputTokens: 8_192 },
  capabilities: { outputSchema: false },
})
```

Per-model `capabilities` win over the provider defaults in `createOpenAICompatible({ capabilities })`.

## Declare controls for a reasoning model

```ts
const model = ollama.chat('qwen3:32b', {
  controls: {
    reasoningEffort: {
      type: 'select',
      label: 'Reasoning effort',
      options: ['low', 'high'],
    },
  },
})
```

`controls` replaces the control descriptors, so requests can pass `controls.reasoningEffort` and the Chat Completions adapter sends it as `reasoning_effort`.

## Class-based alternative

`OpenAIClient` with `baseUrl` remains supported. It requires `apiKey`, applies the OpenAI known-model context limits and reasoning controls when the model ID matches an OpenAI model, and reports `provider: 'openai'`:

```ts
import { OpenAIClient } from '@anvia/openai'

const client = new OpenAIClient({
  apiKey: process.env.PROVIDER_API_KEY!,
  baseUrl: 'https://provider.example.com/v1',
})

const model = client.completionModel({
    modelId: 'provider/model-name',
    api: 'chat',
})
```

`completionModel()` defaults to `api: 'chat'`. Select Responses with `api: 'responses'`. Image, speech, and transcription handles are available through the class (`imageGenerationModel()`, `speechGenerationModel()`, `transcriptionModel()`) and the `openai` provider, but not through the compatible provider. They work only where the endpoint implements the matching OpenAI API.

## Azure OpenAI and Foundry

Use [`azure` or `AzureOpenAIClient` from `@anvia/azure`](/packages/azure) for Azure OpenAI and Azure AI Foundry endpoints. A custom `baseUrl` on `OpenAIClient` remains supported, but Azure Responses stream normalization (restoring a function name that Azure omits from the terminal tool-argument event) and Azure provider identities belong to `@anvia/azure`. See [Migrate from `@anvia/openai`](/packages/azure/migration).

## Compatibility is capability-specific

An endpoint that supports Chat Completions may not implement:

- `/responses`;
- embeddings;
- image generation;
- speech or transcription;
- model listing;
- OpenAI’s exact streaming, tool-call, or structured-output fields.

Test each capability independently. Do not infer media support from a successful completion.

## Reasoning and tools

Some compatible Chat endpoints return reasoning in provider-specific fields while using ordinary OpenAI tool calls. The adapter retains recognized reasoning history so later tool-result turns can be accepted by providers that require it.

Provider rules still apply. For example, a provider may reject forced tool choice while a thinking mode is active. Put provider-only thinking controls in `providerOptions`, and let the model choose tools when the endpoint requires that behavior.

## Production checklist

- Pin the endpoint, provider `name`, and model ID in deployment configuration.
- Test text, tools, structured output, streaming termination, usage, and cancellation separately.
- Treat unknown stream chunks and malformed tool arguments as failures.
- Confirm whether retries can repeat side effects around tool execution. The provider does not retry on its own.
- Keep an allowlist of models even if `listModels()` returns a larger inventory.
- Capture the provider name and selected adapter (`<name>` for Responses versus `<name>-chat` for Chat Completions) in telemetry.

For exact signatures, see the [API reference](/packages/openai/api-reference).
