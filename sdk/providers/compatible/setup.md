# Endpoint setup

Install Anvia Core and the OpenAI provider adapter:

```sh
pnpm add @anvia/core @anvia/openai
```

Create the provider in server-only code. Keep the endpoint and credential in deployment configuration:

```ts
import { createOpenAICompatible } from '@anvia/openai'

const baseUrl = process.env.COMPATIBLE_BASE_URL
const apiKey = process.env.COMPATIBLE_API_KEY

if (!baseUrl) {
  throw new Error('Compatible provider configuration is incomplete')
}

export const compatible = createOpenAICompatible({
  name: 'gateway',
  baseUrl,
  apiKey,
})
```

`name` is required and must not be blank. `baseUrl` is required and must be an `http:` or `https:` URL. `apiKey` is optional and falls back to no authentication when omitted. Browser code should call your server, never receive the provider credential.

`createOpenAICompatible` validates these options when called and throws a `TypeError` for a blank `name`, a missing or non-HTTP(S) `baseUrl`, or a blank `apiKey`.

## Use a keyless local server

Omit `apiKey` for servers that do not authenticate:

```ts
export const ollama = createOpenAICompatible({
  name: 'ollama',
  baseUrl: 'http://localhost:11434/v1',
})
```

Without `apiKey`, no `Authorization` header is sent, unless you add one yourself in `headers`. Headers named in `OPENAI_CUSTOM_HEADERS` are always removed, and the OpenAI organization and project headers are never added, so an OpenAI credential on the same host cannot leak to the endpoint.

## Set the API root correctly

Use the API root documented by the target provider, including `/v1` or another path prefix when required:

```dotenv
COMPATIBLE_BASE_URL=https://provider.example.com/v1
COMPATIBLE_API_KEY=replace-with-a-deployment-secret
COMPATIBLE_MODEL=provider/model-name
```

Do not guess the prefix. The OpenAI SDK appends resource paths to `baseUrl`, so an incorrect root commonly returns 404 even when the hostname and credential are valid.

Validate trusted configuration before creating models:

```ts
const endpoint = new URL(baseUrl)

if (endpoint.protocol !== 'https:' && endpoint.hostname !== 'localhost') {
  throw new Error('Compatible provider must use HTTPS outside local development')
}
```

## Add trusted gateway headers

Use `headers` for server-controlled gateway values such as workspace or route selection:

```ts
const workspace = process.env.COMPATIBLE_WORKSPACE

export const compatible = createOpenAICompatible({
  name: 'gateway',
  baseUrl,
  apiKey,
  headers: workspace
    ? { 'X-Provider-Workspace': workspace }
    : undefined,
})
```

Do not let a browser request or model-generated tool argument choose authorization, organization, billing, or routing headers.

## Reuse an OpenAI SDK client

When application infrastructure owns SDK transport configuration, inject that client. It cannot be combined with `baseUrl`, `apiKey`, `headers`, or `fetch`:

```ts
import OpenAI from 'openai'
import { createOpenAICompatible } from '@anvia/openai'

const sdk = new OpenAI({
  apiKey: process.env.COMPATIBLE_API_KEY!,
  baseURL: process.env.COMPATIBLE_BASE_URL!,
})

export const compatible = createOpenAICompatible({ name: 'gateway', client: sdk })
```

The option names differ intentionally: Anvia uses `baseUrl`, while the OpenAI SDK uses `baseURL`.

## Export the model boundary

```ts
const modelId = process.env.COMPATIBLE_MODEL

if (!modelId) {
  throw new Error('COMPATIBLE_MODEL is required')
}

export const supportModel = compatible(modelId)
```

Agents now depend on an Anvia completion model rather than credentials or endpoint configuration.

## Class-based alternative

`OpenAIClient` with `baseUrl` remains supported. It requires an API key, applies OpenAI's known-model context limits and reasoning controls when the model ID matches an OpenAI model, and reports `openai` as the provider instead of your own name:

```ts
import { OpenAIClient } from '@anvia/openai'

const client = new OpenAIClient({
  apiKey: process.env.COMPATIBLE_API_KEY!,
  baseUrl: process.env.COMPATIBLE_BASE_URL!,
})

export const supportModel = client.completionModel({
  modelId: modelId,
  api: 'chat',
})
```

For Azure OpenAI and Azure AI Foundry, use the [`azure` provider from `@anvia/azure`](/sdk/providers/azure) instead; it handles Azure endpoints, API-key or Microsoft Entra authentication, and Azure Responses stream differences.
