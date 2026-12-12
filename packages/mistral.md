# `@anvia/mistral`

Mistral’s provider adapter supplies completion, embeddings, OCR, and model listing. It is useful when one server workflow needs both generative models and document extraction without changing Anvia’s core contracts.

| | |
| --- | --- |
| Support | First-party |
| Version | `1.4.0` |
| Runtime | ESM, server-side JavaScript |
| Peer | Matching `@anvia/core` stable release |

## Install

```bash
pnpm add @anvia/mistral @anvia/core
```

## Create a completion model

Set `MISTRAL_API_KEY` in the server environment, then call the default `mistral` provider with a model ID:

```ts
import { Agent } from '@anvia/core'
import { mistral } from '@anvia/mistral'

const agent = new Agent({
  id: 'assistant',
  model: mistral('mistral-large-latest'),
})

const result = await agent.generate({
    prompt: 'Extract the launch risks from this report.'
})

if (result.type === 'response') {
  console.log(result.output)
}
```

`mistral(modelId, options?)` reads `MISTRAL_API_KEY` and the optional `MISTRAL_BASE_URL` when a model is first created. Use `createMistral({ apiKey, baseUrl })` for explicit configuration, or keep the `MistralClient` class when you prefer `completionModel({ modelId })`.

## Capabilities

| Capability | Callable provider | Client class |
| --- | --- | --- |
| Streaming completion | `mistral(modelId)` | `completionModel({ modelId })` |
| Dense embeddings | `mistral.embedding(modelId, options?)` | `embeddingModel({ modelId })` |
| OCR | `mistral.ocr(modelId?)` | `ocrModel({ modelId })` |
| Model inventory | `mistral.listModels()` | `listModels()` |

Completion supports text, streaming, tools, tool choice, and structured output. Chat image input, chat document input, transcription, audio generation, and image generation are not currently model factories in this package.

## Common patterns

### Extract a remote document with OCR

```ts
const ocr = mistral.ocr('mistral-ocr-latest')

const result = await ocr.ocr({
  source: {
    type: 'document_url',
    url: 'https://example.com/invoice.pdf',
    documentName: 'invoice.pdf',
  },
  tableFormat: 'markdown',
})

console.log(result.markdown)
console.log(result.pages)
```

Byte sources are uploaded before OCR and expose upload metadata in `uploadedFile`. URL and existing file-ID sources avoid that upload step.

### Batch embeddings

```ts
const embeddings = mistral.embedding('mistral-embed', {
    maxBatchSize: 32
})

const vectors = await embeddings.embedTexts(['first document', 'second document'])
```

## Compatibility

`@anvia/mistral` is ESM and uses the official `@mistralai/mistralai` client. Supply `baseUrl` for a custom service or inject a preconfigured `Mistral` client. Exported request/response mapping helpers are available for custom adapters, but they still expect the Anvia and Mistral data shapes documented in the API reference.

## Continue

- [Get started](/packages/mistral/get-started)
- [Capabilities](/packages/mistral/capabilities)
- [Configuration](/packages/mistral/configuration)
- [OCR](/packages/mistral/ocr)
- [Mapping helpers](/packages/mistral/mapping-helpers)
- [API reference](/packages/mistral/api-reference)
- [Releases](/packages/mistral/releases)
- [Mistral SDK guide](/sdk/providers/mistral)
- [Source changelog](https://github.com/anvia-hq/anvia/blob/main/packages/provider-mistral/CHANGELOG.md)
