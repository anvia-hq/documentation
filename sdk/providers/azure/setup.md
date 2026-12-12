# Setup

Install the provider adapter beside Anvia core:

```sh
pnpm add @anvia/core @anvia/azure
```

Set `AZURE_OPENAI_ENDPOINT` (or `AZURE_OPENAI_BASE_URL`) and `AZURE_OPENAI_API_KEY` in the server environment and import the default provider in server-only code:

```ts
import { azure } from '@anvia/azure'

export const supportModel = azure(process.env.AZURE_OPENAI_DEPLOYMENT!)
```

The provider reads both variables when the first model is created and throws when either is missing.

## Provider options

`createAzureOpenAI(options)` creates a provider with explicit configuration. Provide exactly one endpoint (`endpoint` or `baseUrl`) and exactly one credential (`apiKey` or `azureADTokenProvider`):

```ts
import { createAzureOpenAI } from '@anvia/azure'

export const azure = createAzureOpenAI({
  endpoint: process.env.AZURE_OPENAI_ENDPOINT!,
  apiKey: process.env.AZURE_OPENAI_API_KEY!,
})
```

`endpoint` is the resource origin, such as `https://example.openai.azure.com`; the client appends `/openai/v1/`. A path on `endpoint` is rejected. Use `baseUrl` for a complete API URL, a gateway, or a Foundry project endpoint:

```ts
const projectAzure = createAzureOpenAI({
  baseUrl: 'https://example.services.ai.azure.com/api/projects/demo/openai/v1/',
  apiKey: process.env.AZURE_OPENAI_API_KEY!,
})
```

When `endpoint` and `baseUrl` are both omitted, the provider falls back to `AZURE_OPENAI_ENDPOINT`, then `AZURE_OPENAI_BASE_URL`. When `apiKey` is omitted and no token provider is given, it falls back to `AZURE_OPENAI_API_KEY`. `AzureOpenAIClient` reads none of these variables.

URLs must be HTTP(S) without embedded credentials, query strings, or fragments, and remote hosts must use HTTPS.

## Microsoft Entra authentication

Use `azureADTokenProvider` instead of `apiKey`. It is an asynchronous function that returns a bearer token, called for each request, so it owns token caching and refresh. Token providers require `createAzureOpenAI`; the default `azure` provider reads an API key only:

```ts
import { DefaultAzureCredential, getBearerTokenProvider } from '@azure/identity'
import { createAzureOpenAI } from '@anvia/azure'

export const azure = createAzureOpenAI({
  endpoint: process.env.AZURE_OPENAI_ENDPOINT!,
  azureADTokenProvider: getBearerTokenProvider(
    new DefaultAzureCredential(),
    'https://cognitiveservices.azure.com/.default',
  ),
})
```

Install `@azure/identity` separately. Foundry project endpoints use the `https://ai.azure.com/.default` scope; the adapter passes tokens through, so choose the scope the endpoint requires.

## Other provider options

`headers` adds default SDK headers and `fetch` supplies a custom `fetch` for the managed client. The managed client uses the Azure v1 API, so no `api-version` is needed, and disables SDK retries so Anvia owns retry policy.

## Inject an SDK client

For older versioned Azure APIs, inject the OpenAI SDK's Azure client. It owns endpoint, authentication, headers, and transport, and cannot be combined with managed options:

```ts
import { AzureOpenAI } from 'openai'
import { createAzureOpenAI } from '@anvia/azure'

export const azure = createAzureOpenAI({
  client: new AzureOpenAI({
    baseURL: `${process.env.AZURE_OPENAI_ENDPOINT!}/openai`,
    apiKey: process.env.AZURE_OPENAI_API_KEY!,
    apiVersion: process.env.AZURE_OPENAI_API_VERSION!,
  }),
})
```

## Class-based client

`AzureOpenAIClient` remains supported for applications that construct and inject a client. It takes the same options as `createAzureOpenAI`, but `endpoint` or `baseUrl` and the credential are required:

```ts
import { AzureOpenAIClient } from '@anvia/azure'

export const azureClient = new AzureOpenAIClient({
  endpoint: process.env.AZURE_OPENAI_ENDPOINT!,
  apiKey: process.env.AZURE_OPENAI_API_KEY!,
})

export const supportModel = azureClient.completionModel({
  modelId: process.env.AZURE_OPENAI_DEPLOYMENT!,
  api: 'responses',
})
```

`completionModel()` defaults to Chat Completions, so pass `api: 'responses'` for the Responses API that `azure(modelId)` uses by default.

Do not place the provider, key, or token provider in a browser bundle.
