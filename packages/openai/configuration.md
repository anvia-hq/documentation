# Configuration

Configure one provider at the server boundary, then create capability-specific model objects. The callable provider is the default form; `OpenAIClient` accepts the same connection options.

## Callable provider options

`openai(modelId, options?)` reads its connection settings from the environment the first time a model is created and reuses the client until one of the variables changes:

| Variable | Purpose |
| --- | --- |
| `OPENAI_API_KEY` | Required. Throws when missing or blank. |
| `OPENAI_BASE_URL` | Optional. Replaces the OpenAI API base URL. |

`createOpenAI(options)` creates a separate callable provider with explicit options. It validates the options when called:

| Option | Purpose |
| --- | --- |
| `apiKey` | Credential. Falls back to `OPENAI_API_KEY` when omitted. |
| `baseUrl` | Replaces the OpenAI API base URL. Falls back to `OPENAI_BASE_URL` when omitted. |
| `headers` | Adds default SDK headers. |
| `fetch` | Replaces the `fetch` used by the SDK client. |
| `client` | Reuses an initialized official OpenAI SDK client. |

```ts
import { createOpenAI } from '@anvia/openai'

const openai = createOpenAI({
  apiKey: process.env.OPENAI_API_KEY!,
  headers: {
    'X-Application': 'support-api',
  },
})

const model = openai('gpt-5.6-sol')
```

The managed options (`apiKey`, `baseUrl`, `headers`, `fetch`) and the injected `client` are mutually exclusive; combining them throws.

## Client options

`OpenAIClient` takes the same options, except that `apiKey` is required when `client` is not supplied and environment variables are not read:

| Option | Purpose |
| --- | --- |
| `apiKey` | Credential used when `client` is not supplied. |
| `baseUrl` | Replaces the OpenAI API base URL. |
| `headers` | Adds default SDK headers. |
| `fetch` | Replaces the `fetch` used by the SDK client. |
| `client` | Reuses an initialized official OpenAI SDK client. |

```ts
const client = new OpenAIClient({
  apiKey: process.env.OPENAI_API_KEY!,
  headers: {
    'X-Application': 'support-api',
  },
})

const model = client.completionModel({
  modelId: 'gpt-5.6-sol',
  api: 'responses',
})
```

When `client` is provided, its transport, retry, timeout, and connection settings remain owned by the official SDK instance. Clients the adapter creates set SDK retries to `0`, so application retry policy owns retries.

## Completion model options

`openai(modelId, options)`, `openai.chat(modelId, options)`, and `openai.responses(modelId, options)` accept `contextLimits` and `controls`; only the direct call also accepts `api`. `OpenAIClient.completionModel()` takes the same options plus `modelId`.

## Completion request options

Use normal Anvia agent or direct-completion options for messages, tools, schemas, temperature, and token limits. Provider-only fields belong in `providerOptions`:

```ts
const response = await model.completion({
  chatHistory,
  documents: [],
  tools: [],
  providerOptions: {
    reasoning: { effort: 'high' },
  },
})
```

Only send fields supported by the selected OpenAI API and model. `providerOptions` is a pass-through, not cross-provider validation, and its mapping differs by adapter:

- Responses (`api: 'responses'`) forwards `providerOptions.reasoning` to the request.
- Chat Completions (`api: 'chat'`) does not read `providerOptions.reasoning`. On that API, `reasoning_effort` is set exclusively from the request's `controls.reasoningEffort`.

## Typed reasoning controls

The completion model factories derive the model's supported controls from its family. The exported union
`OPENAI_REASONING_EFFORTS` covers `none | minimal | low | medium | high | xhigh | max`. The `gpt-5.6` family
allows `none | low | medium | high | xhigh | max` with `medium` as the default; other families expose narrower
sets, for example `gpt-5.3` allows `low` to `xhigh`, the `-pro` variants restrict `gpt-5-pro` to `high`, and
legacy `o`-series models allow `low | medium | high`. Omitting an override applies these model-specific
defaults.

The `controls` option replaces the control **descriptors**, not the selected values.
Supply a complete select descriptor when you need a different set of choices:

```ts
const model = openai('gpt-5.6-sol', {
  controls: {
    reasoningEffort: {
      type: 'select',
      label: 'Reasoning effort',
      options: ['low', 'medium', 'high', 'xhigh'],
      defaultValue: 'high',
    },
  },
})
```

Passing `controls: { reasoningEffort: 'xhigh' }` throws, because a string is not a descriptor.

Requests override the model default. Every `generateCompletion` call and agent run accepts a `controls`
object of values, and `controls.reasoningEffort` wins over the model default and `providerOptions`:

```ts
const response = await model.completion({
  chatHistory,
  controls: { reasoningEffort: 'low' },
})
```

On the Responses API a request-level effort is merged into the outgoing `reasoning` object, overriding any `providerOptions.reasoning.effort`. On Chat Completions it is the only source for `reasoning_effort`.

## Embedding options

```ts
const embeddings = openai.embedding('text-embedding-3-small', {
    dimensions: 768,
    user: 'tenant-safe-correlation-id',
    maxBatchSize: 128
})
```

`maxBatchSize` controls application batching, not provider concurrency, and defaults to `1024`. Keep it within endpoint limits. Do not put secrets or raw customer data into `user` merely for logging convenience. `OpenAIClient.embeddingModel()` takes the same options plus `modelId`.

## Media options

Image, speech, and transcription requests accept `providerOptions`. These objects are spread into the provider request first, and the adapter then sets its normalized fields (`model`, `prompt`, and `size` for images), so normalized fields win over matching `providerOptions` keys. Use `providerOptions` for additional provider fields, and test the resulting media type and output shape.

## Runtime and production

The package is ESM, includes TypeScript declarations, should use a version compatible with its declared `@anvia/core` dependency range, and uses the official `openai` SDK. Keep it in a trusted server runtime. If an edge runtime is required, validate the official SDK, upload APIs, binary handling, and streaming behavior in that exact environment.
