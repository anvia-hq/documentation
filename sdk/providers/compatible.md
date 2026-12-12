# OpenAI-compatible APIs

Use `@anvia/openai` when a provider or gateway exposes an OpenAI-compatible HTTP API. `createOpenAICompatible` gives the endpoint its own provider identity and handles the compatible wire format, while agents and application services continue to use Anvia model contracts.

```ts
import { createOpenAICompatible } from '@anvia/openai'

const provider = createOpenAICompatible({
  name: 'gateway',
  baseUrl: 'https://provider.example.com/v1',
  apiKey: process.env.COMPATIBLE_API_KEY,
})

export const model = provider('provider/model-name')
```

`name` is required and is stamped on models, traces, and listing errors. `apiKey` is optional: a keyless server such as a local Ollama instance receives no `Authorization` header. Model IDs are free-form strings.

OpenAI-compatible does not mean OpenAI-equivalent. An endpoint may accept one Chat Completions request but differ in streaming chunks, tool calls, schemas, reasoning fields, usage, media, errors, or model discovery.

## The configuration boundary

A compatible deployment has five important choices:

- `name` labels the provider in telemetry and errors.
- `baseUrl` selects the provider or gateway API root.
- `apiKey`, a custom `headers` set, or a preconfigured `client` supplies server-side authentication. A keyless endpoint omits `apiKey`.
- Calling the provider, `.chat(modelId)`, or `.responses(modelId)` selects the endpoint's exact model ID and the Chat or Responses adapter. Chat Completions is the default; `api` on the provider sets another default.
- `capabilities`, `contextLimits`, and `controls` declare what the selected model actually supports. None is applied by default.

Provider-specific request fields belong in `providerOptions` at the narrow call site that needs them.

Use `.responses(modelId)` only after proving that the endpoint implements the Responses API. The provider creates completion and embedding models and lists models; it has no image, speech, transcription, or decision methods.

## Prove compatibility per workflow

Do not approve an endpoint because one text request succeeded. Test every product path against the exact endpoint, adapter, model ID, account, and parameters:

- non-streaming and streaming text
- tools, tool choice, and multi-turn tool replay
- schema-constrained output
- reasoning metadata
- image or document input
- embeddings and media routes
- usage reporting and failure mapping

The smallest useful integration is often completion-only. Add other model factories only after the endpoint documents and passes tests for those OpenAI-compatible routes.

## Continue the setup

1. [Configure the endpoint and credentials](/sdk/providers/compatible/setup).
2. [Choose Chat or Responses](/sdk/providers/compatible/adapters).
3. [Verify required capabilities](/sdk/providers/compatible/capabilities).
4. [Pin models and provider parameters](/sdk/providers/compatible/models-and-parameters).
5. Run the [compatibility test plan](/sdk/providers/compatible/testing).
6. Review the [production checklist](/sdk/providers/compatible/production).
