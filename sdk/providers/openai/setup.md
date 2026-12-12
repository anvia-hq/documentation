# Setup

Install the provider adapter beside Anvia core:

```sh
pnpm add @anvia/core @anvia/openai
```

Set `OPENAI_API_KEY` in the server environment and import the default provider in server-only code:

```ts
import { openai } from '@anvia/openai'

export const supportModel = openai('gpt-5.6-sol')
```

The provider reads `OPENAI_API_KEY` and the optional `OPENAI_BASE_URL` when the first model is created, so importing it does not throw. Creating a model throws when the key is missing.

Do not place the provider or API key in a browser bundle. Browser applications should call an application route that owns the model request.

## Provider options

`createOpenAI(options)` creates a provider with explicit configuration:

```ts
import { createOpenAI } from '@anvia/openai'

export const openai = createOpenAI({
  apiKey: process.env.OPENAI_API_KEY!,
  baseUrl: process.env.OPENAI_BASE_URL,
})
```

`apiKey` authenticates an SDK client created by the provider and falls back to `OPENAI_API_KEY`. `baseUrl` targets another OpenAI-shaped endpoint and falls back to `OPENAI_BASE_URL`. `headers` adds endpoint-specific default headers. `fetch` replaces the SDK's `fetch`. `client` injects an already-created OpenAI SDK instance and cannot be combined with the other options.

`openai(modelId)` uses the Responses API. Select Chat Completions with `api: 'chat'` or `openai.chat(modelId)`; `openai.responses(modelId)` selects Responses explicitly.

## Inject an OpenAI SDK client

A preconfigured client is useful when transport, organization-wide SDK configuration, or application dependency injection belongs elsewhere:

```ts
import OpenAI from 'openai'
import { createOpenAI } from '@anvia/openai'

const sdk = new OpenAI({
  apiKey: process.env.OPENAI_API_KEY!,
})

export const openai = createOpenAI({ client: sdk })
```

An injected client keeps its own retry, timeout, and transport settings.

## Class-based client

`OpenAIClient` remains supported for applications that construct and inject a client. The constructor requires either `apiKey` or `client`, and `completionModel()` defaults to Chat Completions, so pass `api` explicitly:

```ts
import { OpenAIClient } from '@anvia/openai'

export const client = new OpenAIClient({
  apiKey: process.env.OPENAI_API_KEY!,
})

export const supportModel = client.completionModel({
  modelId: 'gpt-5.6-sol',
  api: 'responses',
})
```

## Compatible endpoints

Compatible endpoints often share request shapes without supporting the same tools, schemas, reasoning fields, streaming chunks, or media behavior. Use `createOpenAICompatible` for them; it defaults to Chat Completions, accepts keyless servers, and labels telemetry with the `name` you supply:

```ts
import { createOpenAICompatible } from '@anvia/openai'

const compatible = createOpenAICompatible({
  name: 'provider',
  baseUrl: 'https://provider.example.com/v1',
  apiKey: process.env.COMPATIBLE_API_KEY,
})

const compatibleModel = compatible('provider/model-name')
```

`OpenAIClient` with `baseUrl` remains supported as a class-based alternative and requires an API key. Use the dedicated [Compatible APIs guide](/sdk/providers/compatible) and smoke test every required workflow. For Azure OpenAI and Azure AI Foundry, use the dedicated [`azure` provider from `@anvia/azure`](/sdk/providers/azure) instead of a custom `baseUrl`; it handles Azure endpoints, API-key or Microsoft Entra authentication, and Azure Responses stream differences.

## Export models, not credentials

A small model module keeps provider details out of agents and business logic:

```ts
export const supportModel = openai('gpt-5.6-sol')
export const knowledgeEmbeddings = openai.embedding('text-embedding-3-small')
```

Model-name types provide autocomplete for known IDs while still allowing custom strings. Validate a configured model ID at startup and with a deployment smoke test; autocomplete is not availability discovery.
