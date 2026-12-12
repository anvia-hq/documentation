# `@anvia/grok`

Grok’s provider adapter connects Anvia to xAI completions, provider-executed search and code tools, image generation, batch speech, transcription, and model listing. It delegates compatible completion behavior to `@anvia/openai` while adding xAI-specific models and tools.

| | |
| --- | --- |
| Support | First-party |
| Version | `1.3.0` |
| Runtime | ESM, server-side JavaScript with `fetch` |
| Peer | Matching `@anvia/core` stable release |

## Install

```bash
pnpm add @anvia/grok @anvia/core
```

## Create a Grok agent

```ts
import { Agent } from '@anvia/core'
import { grok, tools as grokTools } from '@anvia/grok'

const agent = new Agent({
  id: 'researcher',
  model: grok('grok-4.5'),
  tools: [grokTools.webSearch({ allowedDomains: ['x.ai'] })],
})

const result = await agent.generate({
    prompt: 'Summarize the latest xAI product updates.'
})

if (result.type === 'response') {
  console.log(result.output)
  console.log(result.sources)
}
```

`grok(modelId, options?)` is the default provider. It reads `XAI_API_KEY`, which is required, and the optional `XAI_BASE_URL` each time a model is created or listed, and it defaults to the Responses API, so Grok provider tools work with it directly. A missing key throws when `grok(...)` is called, not when the package is imported.

Pass explicit credentials with `createGrok({ apiKey, baseUrl })`, or keep the class-based form, which remains supported and still defaults to Chat Completions:

```ts
import { GrokClient } from '@anvia/grok'

const client = new GrokClient({
  apiKey: process.env.XAI_API_KEY!,
})

const model = client.completionModel({
  modelId: 'grok-4.5',
  api: 'responses',
})
```

## Capabilities

| Capability | Callable provider | Class factory | Default |
| --- | --- | --- | --- |
| Streaming completion | `grok(modelId)`, `grok.responses(modelId)`, `grok.chat(modelId)` | `completionModel({ modelId, api })` | Explicit model. `grok(...)` uses the Responses API; `completionModel()` uses Chat Completions |
| Server tools | `tools.*` | `tools` export | Responses API only |
| Image generation | `grok.image(modelId)` | `imageGenerationModel({ modelId })` | Explicit model |
| Text-to-speech | `grok.speech()` | `speechGenerationModel()` | Provider-selected |
| Transcription | `grok.transcription()` | `transcriptionModel()` | Provider-selected |
| Model inventory | `grok.listModels()` | `listModels()` | Provider model list |

The typed provider tools include web search, X search, code interpreter, xAI file search, and remote MCP. They run on xAI’s servers and are not local Anvia tools. The Chat Completions adapter does not support them.

## Common patterns

### Select Chat Completions explicitly

```ts
import { createGrok } from '@anvia/grok'

const provider = createGrok({
  apiKey: process.env.XAI_API_KEY!,
})

const chat = provider.chat('grok-4.5')
```

`grok.chat(modelId)` and `grok('grok-4.5', { api: 'chat' })` are equivalent. Use Chat only when the workflow specifically requires that API and does not depend on Grok provider tools.

### Generate an image

```ts
const image = await grok.image('grok-imagine-image-quality').imageGeneration({
  prompt: 'A robot sketching a distributed system on glass',
  width: 1024,
  height: 1024,
})

console.log(image.images[0].data.byteLength)
```

Supported width/height ratios map to xAI aspect ratios; unsupported ratios become `auto`. The computed `aspect_ratio` always wins: the adapter spreads `providerOptions` first and then writes `aspect_ratio` from `width` and `height`, so an explicit `providerOptions.aspect_ratio` is overwritten.

## Compatibility

`@anvia/grok` is ESM, depends on `@anvia/openai` and the official `openai` SDK, and targets `https://api.x.ai/v1` by default (`XAI_BASE_URL` overrides it for `grok` and `createGrok`). Image URL responses and batch speech require a `fetch` implementation; pass one through the `fetch` option of `createGrok` or `GrokClient` on runtimes without global `fetch`.

The package does not expose embeddings, video generation, realtime voice, streaming speech, file management, or collection management.

## Continue

- [Get started](/packages/grok/get-started)
- [Capabilities](/packages/grok/capabilities)
- [Configuration](/packages/grok/configuration)
- [Server tools](/packages/grok/server-tools)
- [Models and media](/packages/grok/models-and-media)
- [API reference](/packages/grok/api-reference)
- [Releases](/packages/grok/releases)
- [Provider capability matrix](/sdk/providers/capability-matrix)
- [Source changelog](https://github.com/anvia-hq/anvia/blob/main/packages/provider-grok/CHANGELOG.md)
