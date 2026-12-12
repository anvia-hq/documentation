# Configuration

Start with the default `anthropic` provider and environment variables. Use `createAnthropic`, `createAnthropicVertex`, or the `AnthropicClient` and `AnthropicVertexClient` classes when the application should supply credentials and transport explicitly.

## Environment variables

| Variable | Used by | Purpose |
| --- | --- | --- |
| `ANTHROPIC_API_KEY` | `anthropic`, `createAnthropic` | Required when `apiKey` and `client` are not supplied. |
| `ANTHROPIC_BASE_URL` | `anthropic`, `createAnthropic` | Optional. Targets Anthropic or a compatible Messages endpoint. |

Both values are trimmed, and a blank value counts as unset. `anthropic` reads them each time a model is created or `listModels()` runs and reuses its client while they are unchanged. `createAnthropic()` reads them once, when it is called. `AnthropicClient` reads neither.

## Anthropic API

```ts
import { anthropic, createAnthropic } from '@anvia/anthropic'

const model = anthropic('claude-sonnet-5')

const provider = createAnthropic({
  apiKey: process.env.ANTHROPIC_API_KEY!,
  baseUrl: 'https://api.anthropic.com',
})
```

| Option | Purpose |
| --- | --- |
| `apiKey` | Optional for `createAnthropic`, which falls back to `ANTHROPIC_API_KEY`. Required by `AnthropicClient` when `client` is absent. |
| `baseUrl` | Optional for `createAnthropic`, which falls back to `ANTHROPIC_BASE_URL`. Targets Anthropic or a compatible Messages endpoint. |
| `client` | Reuses an initialized official `Anthropic` SDK client. Cannot be combined with `apiKey` or `baseUrl`. |

Inject an official client when custom timeouts, retries, transports, or headers should be configured at the SDK layer:

```ts
import Anthropic from '@anthropic-ai/sdk'
import { createAnthropic } from '@anvia/anthropic'

const native = new Anthropic({
  apiKey: process.env.ANTHROPIC_API_KEY!,
  timeout: 60_000,
})

const provider = createAnthropic({ client: native })
```

The class-based form takes the same three options: `new AnthropicClient({ apiKey, baseUrl })` or `new AnthropicClient({ client: native })`, followed by `client.completionModel({ modelId })`.

## Completion options

Use Anvia request fields for messages, documents, tools, token limits, and cancellation. Do not set `temperature`: since 1.4.2 the model declares `capabilities.temperature: false`, so a request or Agent with `temperature` fails with `CompletionCapabilityError` before the provider call. Put provider-specific options in completion `providerOptions`. Validate them against the selected Anthropic SDK and model; the adapter does not make vendor options portable.

## Token limits

Set an output limit with `maxTokens`. It resolves as `maxTokens`, then `providerOptions.max_tokens`, then a model-aware default: 16384, capped by the model's maximum output tokens and by the non-streaming threshold the adapter applies to `@anthropic-ai/sdk` requests (21333 tokens). The Opus 4 and 4.1 IDs that the SDK limits to 8192 non-streaming tokens are capped there instead: `claude-opus-4@20250514`, `claude-opus-4-1@20250805`, and `anthropic.claude-opus-4-1-20250805-v1:0`. An unrecognized custom model ID falls back to 4096, also capped by the threshold.

A non-streaming `completion()` whose resolved `max_tokens` exceeds the threshold streams internally and returns the assembled response, so a large limit does not fail at the SDK. `providerOptions.stream` is stripped from the request: streaming is chosen by calling `streamCompletion()`, not by a provider option.

## Vertex AI

`createAnthropicVertex` and `AnthropicVertexClient` take the same `AnthropicVertexClientOptions`, which extends the official Vertex SDK `ClientOptions`. It supports project, region, Google authentication, access tokens, and transport configuration. The options object is optional for `createAnthropicVertex` and required by the class. See [Vertex AI](/packages/anthropic/vertex-ai) for examples and deployment boundaries.

## Runtime and production

The package is ESM, includes declarations, and should use a version compatible with its declared `@anvia/core` dependency range. It depends on the official Anthropic and Anthropic Vertex SDKs. Keep both the providers and the clients server-side.

Set explicit model IDs in deployment configuration. Provider aliases can change behavior without a code change; dated IDs give more reproducible runs when the provider supports them.
