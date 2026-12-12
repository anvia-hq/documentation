# Configuration

Configure one provider at the server boundary, then create capability-specific model objects. The callable provider is the default form; `AzureOpenAIClient` accepts the same endpoint and credential options.

## Callable provider options

`azure(modelId, options?)` reads its connection settings from the environment the first time a model is created, and rebuilds its client when either variable changes:

| Variable | Purpose |
| --- | --- |
| `AZURE_OPENAI_ENDPOINT` | Resource origin. Used first. |
| `AZURE_OPENAI_BASE_URL` | Full API URL. Used only when `AZURE_OPENAI_ENDPOINT` is unset. |
| `AZURE_OPENAI_API_KEY` | Required. Throws when missing. |

The default provider cannot take a Microsoft Entra token provider. Use `createAzureOpenAI` for that.

`createAzureOpenAI(options)` creates a separate callable provider and validates its options when called:

| Option | Purpose |
| --- | --- |
| `endpoint` | Azure resource origin, such as `https://example.openai.azure.com`. The client appends `/openai/v1/`. |
| `baseUrl` | Full API URL or gateway, including Foundry project endpoints. Exactly one of `endpoint` or `baseUrl`; falls back to the environment variables above when both are omitted. |
| `apiKey` | Azure API key. Falls back to `AZURE_OPENAI_API_KEY` when omitted. |
| `azureADTokenProvider` | Asynchronous function returning a Microsoft Entra bearer token. Exactly one of `apiKey` or `azureADTokenProvider`. |
| `headers` | Default SDK headers for the managed client. |
| `fetch` | Custom `fetch` for the managed client. |
| `client` | Reuses an initialized official OpenAI SDK client. Cannot be combined with any option above. |

```ts
import { createAzureOpenAI } from '@anvia/azure'

const azure = createAzureOpenAI({
  endpoint: process.env.AZURE_OPENAI_ENDPOINT!,
  apiKey: process.env.AZURE_OPENAI_API_KEY!,
})

const model = azure('my-chat-deployment')
```

`createAzureOpenAI` throws when both or neither of `endpoint` and `baseUrl` is given, or when both `apiKey` and `azureADTokenProvider` are given (`createAzureOpenAI requires exactly one of ...`). When neither option of a pair is given, the environment supplies it: the endpoint variables above, then `AZURE_OPENAI_API_KEY`. An injected `client` combined with a managed option throws `createAzureOpenAI cannot combine client with <option>.`

## Client options

`AzureOpenAIClient` takes the same options, requires `endpoint` or `baseUrl` and `apiKey` or `azureADTokenProvider` explicitly, and does not read environment variables:

| Option | Purpose |
| --- | --- |
| `endpoint` | Azure resource origin, such as `https://example.openai.azure.com`. The client appends `/openai/v1/`. |
| `baseUrl` | Full API URL or gateway, including Foundry project endpoints. Used instead of `endpoint`. |
| `apiKey` | Azure API key. Must be a non-empty string. |
| `azureADTokenProvider` | Asynchronous function returning a Microsoft Entra bearer token. Used instead of `apiKey`. |
| `headers` | Default SDK headers for the managed client. |
| `fetch` | Custom `fetch` for the managed client. |
| `client` | Reuses an initialized official OpenAI SDK client. Cannot be combined with any option above. |

Starting in `0.1.3`, `endpoint` and `baseUrl` require `https://` for non-loopback hosts. Plain `http://` is allowed only for loopback development hosts: `localhost`, `127.0.0.1`, or `[::1]`. For example, `endpoint: 'http://127.0.0.1:10000'` and `baseUrl: 'http://[::1]:10000/openai/v1/'` remain valid for local emulators. Remote gateways must use HTTPS.

The constructor validates its input and throws a `TypeError` when:

- both or neither of `endpoint` and `baseUrl` are given;
- both or neither of `apiKey` and `azureADTokenProvider` are given;
- `apiKey` is empty, or `azureADTokenProvider` is not a function, or the provider returns an empty token;
- the URL is not HTTP(S), or contains credentials, a query string, or a fragment;
- the URL uses plain HTTP with a non-loopback host;
- `endpoint` has a path (it must be a resource origin; use `baseUrl` for a full API URL);
- `client` is combined with managed options.

The managed client uses the Azure v1 API, so no `api-version` query parameter is needed, and it sets SDK retries to `0` so Anvia owns retry policy.

## Resource endpoint with an API key

```ts
import { createAzureOpenAI } from '@anvia/azure'

const azure = createAzureOpenAI({
  endpoint: 'https://example.openai.azure.com',
  apiKey: process.env.AZURE_OPENAI_API_KEY!,
})
```

Azure OpenAI resource domains and `services.ai.azure.com` resource domains can both be used. For a complete API URL or a gateway, use `baseUrl`:

```ts
const foundry = createAzureOpenAI({
  baseUrl: 'https://example.services.ai.azure.com/openai/v1/',
  apiKey: process.env.AZURE_OPENAI_API_KEY!,
})
```

## Microsoft Entra authentication

Pass an asynchronous token provider instead of `apiKey`. Install `@azure/identity` separately when using this example:

```ts
import { DefaultAzureCredential, getBearerTokenProvider } from '@azure/identity'
import { createAzureOpenAI } from '@anvia/azure'

const azure = createAzureOpenAI({
  endpoint: process.env.AZURE_OPENAI_ENDPOINT!,
  azureADTokenProvider: getBearerTokenProvider(
    new DefaultAzureCredential(),
    'https://cognitiveservices.azure.com/.default',
  ),
})
```

The token provider is called for each request and owns token caching and refresh. The adapter passes tokens through without choosing a scope.

## Foundry project endpoints

Use the full project URL and the project token scope:

```ts
const projectAzure = createAzureOpenAI({
  baseUrl: 'https://example.services.ai.azure.com/api/projects/demo/openai/v1/',
  azureADTokenProvider: getBearerTokenProvider(
    new DefaultAzureCredential(),
    'https://ai.azure.com/.default',
  ),
})
```

Select the scope required by the endpoint you call.

## Deployments and models

The callable provider and the client class return the same handles. The examples use `createAzureOpenAI`; replace `azure` with an `AzureOpenAIClient` instance to use the class factories:

```ts
const responses = azure('my-chat-deployment')
const chat = azure.chat('my-chat-deployment')
const embeddings = azure.embedding('my-embedding-deployment')
const images = azure.image('my-image-deployment')
const speech = azure.speech('my-speech-deployment')
const transcription = azure.transcription('my-transcription-deployment')
```

Use deployment names as `modelId`. `azure(...)` defaults to the Responses API; `AzureOpenAIClient.completionModel()` defaults to Chat Completions.

Known OpenAI model names retain their inferred reasoning controls and context limits. For a custom deployment name, declare them yourself and match them to the deployed model:

```ts
const model = azure('production-reasoning', {
  contextLimits: { contextWindow: 128_000, maxOutputTokens: 16_000 },
  controls: {
    reasoningEffort: {
      type: 'select',
      label: 'Reasoning effort',
      options: ['low', 'medium', 'high'],
    },
  },
})
```

For DALL-E deployments with a custom name, pass `providerOptions: { response_format: 'b64_json' }` to image generation. The shared adapter returns image bytes and does not download URL responses.

## Injected SDK clients and versioned endpoints

For older Azure APIs that require `api-version`, inject the OpenAI SDK's Azure client. The option names differ intentionally: Anvia uses `baseUrl`, while the OpenAI SDK uses `baseURL`.

```ts
import { AzureOpenAI } from 'openai'
import { createAzureOpenAI } from '@anvia/azure'

const azure = createAzureOpenAI({
  client: new AzureOpenAI({
    baseURL: `${process.env.AZURE_OPENAI_ENDPOINT!}/openai`,
    apiKey: process.env.AZURE_OPENAI_API_KEY!,
    apiVersion: process.env.AZURE_OPENAI_API_VERSION!,
  }),
})
```

Pass the same `client` to `new AzureOpenAIClient({ client })` for the class form. Install `openai` separately when importing the SDK directly, and choose an API version supported by the operations you use. An injected client owns endpoint, authentication, headers, transport, and retries; combining `client` with managed configuration is rejected with `createAzureOpenAI cannot combine client with <option>.` or `AzureOpenAIClient cannot combine client with <option>.`

## Live test

The package's ordinary tests use mocked SDK calls or `fetch`. Its live Responses tool-call test makes a real provider request and runs only when `ANVIA_AZURE_OPENAI_TESTS=1`, `AZURE_OPENAI_API_KEY`, `AZURE_OPENAI_BASE_URL` (the full API URL), and `AZURE_OPENAI_DEPLOYMENT` are set. Use the same variables in your own smoke test of the exact deployment you ship.
