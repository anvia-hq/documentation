# Configuration

Start with the default `grok` provider and environment variables. Use `createGrok` when the application should supply credentials, transport, or its own OpenAI SDK client in code. `GrokClient` takes the same options as a class and does not read environment variables.

## Environment variables

| Variable | Used by | Purpose |
| --- | --- | --- |
| `XAI_API_KEY` | `grok`, `createGrok` | Credential for completion and media requests. Required when `apiKey` and `client` are not supplied. |
| `XAI_BASE_URL` | `grok`, `createGrok` | Optional. Defaults to `https://api.x.ai/v1`. |

Values are trimmed, and a blank value counts as unset. `grok` reads them each time a model is created or `listModels()` runs and reuses its client while both are unchanged. `createGrok()` reads them once, when it is called.

## Provider options

```ts
import { createGrok, grok } from '@anvia/grok'

const model = grok('grok-4.5')

const provider = createGrok({
  apiKey: process.env.XAI_API_KEY!,
  baseUrl: 'https://api.x.ai/v1',
  headers: { 'X-Application': 'research-service' },
  fetch: customFetch,
})
```

| Option | Purpose |
| --- | --- |
| `apiKey` | Credential for completion and media requests. Optional for `createGrok`, which falls back to `XAI_API_KEY`. Required by `GrokClient`. |
| `baseUrl` | Defaults to `https://api.x.ai/v1`. Optional for `createGrok`, which falls back to `XAI_BASE_URL`. |
| `headers` | Default SDK and media request headers. |
| `fetch` | Supplies transport for SDK, image URLs, TTS, and STT. |
| `client` | Reuses an initialized OpenAI-compatible SDK client. Requires `http` and excludes the four options above. |
| `http` | Media credential (`apiKey`, required) and optional base URL, headers, and fetch for use with `client`. |

`createGrok` accepts its options object as optional; the `GrokClient` constructor requires it.

## Inject a client

```ts
import { createGrok } from '@anvia/grok'

const provider = createGrok({
  client: openAiSdkClient,
  http: {
    apiKey: process.env.XAI_API_KEY!,
    baseUrl: 'https://api.x.ai/v1',
    headers: { 'X-Application': 'research-service' },
    fetch: customFetch,
  },
})
```

When an injected client is used, pass the required `http` object with the media credential and optional base URL, headers, and fetch implementation. `http` cannot be supplied without `client`, and `client` cannot be combined with `apiKey`, `baseUrl`, `headers`, or `fetch`.

## Class-based client

`GrokClient` remains supported: `new GrokClient({ apiKey, baseUrl, headers, fetch })` or `new GrokClient({ client, http })`. Call `completionModel({ modelId })`, `imageGenerationModel({ modelId })`, `speechGenerationModel()`, `transcriptionModel()`, or `listModels()` on the instance.

## Completion options

Both `completionModel({ modelId, api })` and the callable provider accept `api: 'responses' | 'chat'`. The default is `'chat'` on `GrokClient.completionModel()` and `'responses'` on `grok(...)` and `createGrok()(...)`. `grok.chat(modelId)` and `grok.responses(modelId)` fix the API.

Provider controls belong in `providerOptions`:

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

Provider-tool factories are preferable to manually authored `providerOptions.tools` because they validate xAI-specific configuration. Raw `providerOptions.tools` are not merged: the Responses adapter discards them and rebuilds `tools` from the request's canonical `tools` plus provider tools, so the factories always take precedence.

## Media transport

Without `options.fetch`, the package uses a compatible `fetch` from the injected client or `globalThis`. Media factories can be constructed even when no fetch is available, but their request fails when transport is needed.

## Runtime

The package is ESM, uses Node binary utilities, depends on `@anvia/openai` and the official `openai` SDK, and should use Anvia versions with compatible declared dependency ranges. Validate binary, `FormData`, and fetch support in edge runtimes.
