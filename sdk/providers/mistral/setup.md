# Setup

Install the Mistral adapter beside Anvia core:

```sh
pnpm add @anvia/core @anvia/mistral
```

Set `MISTRAL_API_KEY` in the server environment and use the default callable provider:

```ts
import { mistral } from '@anvia/mistral'

export const supportModel = mistral('mistral-large-latest')
```

The default provider reads `MISTRAL_API_KEY` and optional `MISTRAL_BASE_URL` lazily. Use `createMistral({ apiKey, baseUrl })` for explicit configuration. Keep credentials and providers out of browser bundles; browser requests should pass through your application server.

The `MistralClient` class remains supported for `completionModel({ modelId })`, `embeddingModel({ modelId })`, and `ocrModel({ modelId })`.

## Configure the SDK endpoint

`createMistral()` accepts these options (also supported by `MistralClient`):

- `apiKey` authenticates the SDK client created by the adapter.
- `baseUrl` points that SDK client at an alternate Mistral-compatible endpoint.
- `client` reuses an existing `Mistral` SDK instance.

For example, keep an alternate server URL in trusted deployment configuration:

```ts
import { createMistral } from '@anvia/mistral'

const mistral = createMistral({
  apiKey: process.env.MISTRAL_API_KEY!,
  baseUrl: process.env.MISTRAL_BASE_URL,
})
```

An alternate endpoint may support basic completions but differ for streaming, tools, schemas, embeddings, OCR, or model listing. Smoke-test every capability the application uses.

## Bring an existing SDK client

Install the Mistral SDK directly when another infrastructure module constructs it:

```sh
pnpm add @mistralai/mistralai
```

```ts
import { Mistral } from '@mistralai/mistralai'
import { createMistral } from '@anvia/mistral'

const sdk = new Mistral({
  apiKey: process.env.MISTRAL_API_KEY!,
})

export const mistral = createMistral({ client: sdk })
```

When `client` is supplied, the adapter uses it directly. This is useful for dependency injection or shared SDK transport configuration.

## Export configured models

Create named model dependencies at the application boundary:

```ts
export const supportModel = mistral('mistral-large-latest')
export const knowledgeEmbeddings = mistral.embedding('mistral-embed')
export const documentOcr = mistral.ocr('mistral-ocr-latest')
```

Known IDs provide editor autocomplete, while custom string IDs remain valid. Treat each selected ID as deployment configuration and verify it against the target account and endpoint.
