# Get started

Install the adapter with Core:

```sh
pnpm add @anvia/core @anvia/mistral
```

Set `MISTRAL_API_KEY` on the server and create a model with the callable provider:

```ts
import { Agent } from '@anvia/core'
import { mistral } from '@anvia/mistral'

const agent = new Agent({
  id: 'assistant',
  model: mistral('mistral-large-latest'),
})

const result = await agent.generate({
    prompt: 'Extract the launch risks.'
})

if (result.type === 'response') {
  console.log(result.output)
}
```

For explicit credentials or endpoints, use `createMistral({ apiKey, baseUrl })`. The default `mistral` reads `MISTRAL_API_KEY` and optional `MISTRAL_BASE_URL` lazily. `MistralClient` remains supported for class-based factories.

## Create embeddings

```ts
const embeddings = mistral.embedding('mistral-embed', {
    maxBatchSize: 32
})

const vectors = await embeddings.embedTexts([
  'Password reset links expire after thirty minutes.',
])
```

## Process a document with OCR

```ts
const ocr = mistral.ocr('mistral-ocr-latest')
const result = await ocr.ocr({
  source: {
    type: 'document_url',
    url: 'https://example.com/report.pdf',
    documentName: 'report.pdf',
  },
  tableFormat: 'markdown',
})

console.log(result.markdown)
```

See [OCR](/packages/mistral/ocr) before accepting untrusted URLs or uploading bytes.

## Before production

- Keep provider keys and document access server-side.
- Bound model turns and tool execution.
- Validate OCR source authorization and size before provider upload.
- Keep model IDs explicit and allowlisted.
- Test malformed tool arguments and stream termination.
- Rebuild vector indexes after changing embedding dimensions.
