# `@anvia/anthropic`

Anthropic’s provider adapter supplies streaming Claude completion models for Anvia agents, direct completions, extractors, and pipelines. It supports Anthropic’s API, compatible Messages endpoints, and Claude on Google Vertex AI.

| | |
| --- | --- |
| Support | First-party |
| Version | `1.5.1` |
| Runtime | ESM, server-side JavaScript |
| Peer | Matching `@anvia/core` stable release |

## Install

```bash
pnpm add @anvia/anthropic @anvia/core
```

## Create a Claude agent

```ts
import { Agent } from '@anvia/core'
import { anthropic } from '@anvia/anthropic'

const agent = new Agent({
  id: 'assistant',
  model: anthropic('claude-sonnet-5'),
  instructions: 'Give direct, well-supported answers.',
})

const result = await agent.generate({
    prompt: 'Summarize the release notes.'
})

if (result.type === 'response') {
  console.log(result.output)
}
```

`anthropic(modelId, options?)` is the default provider. It reads `ANTHROPIC_API_KEY`, which is required, and the optional `ANTHROPIC_BASE_URL` when a model is created, and it reuses the underlying client while both values stay unchanged. A missing key throws when `anthropic(...)` is called, not when the package is imported.

Pass explicit credentials with `createAnthropic({ apiKey, baseUrl })`, or keep the class-based form, which remains supported:

```ts
import { AnthropicClient } from '@anvia/anthropic'

const client = new AnthropicClient({
  apiKey: process.env.ANTHROPIC_API_KEY!,
})

const model = client.completionModel({
    modelId: 'claude-sonnet-5'
})
```

## Capabilities

| Capability | Support |
| --- | --- |
| Completion and streaming | Yes |
| Tools | Yes |
| Structured output | Tool input schemas only |
| Text and image message content | Yes |
| Model listing | Anthropic API only, through `anthropic.listModels()` and `AnthropicClient` |
| Vertex AI | `createAnthropicVertex` and `AnthropicVertexClient` |
| Embeddings and media generation | No |

The package maps Anvia history, documents, tools, tool results, reasoning, streaming events, and usage to Anthropic Messages. It intentionally does not pretend that Anthropic exposes Anvia embedding or media model contracts.

## Common patterns

### Use an Anthropic-compatible endpoint

```ts
import { createAnthropic } from '@anvia/anthropic'

const compatible = createAnthropic({
  apiKey: process.env.PROVIDER_API_KEY!,
  baseUrl: 'https://provider.example.com',
})

const model = compatible('provider/model-name')
```

`ANTHROPIC_BASE_URL` sets the same endpoint for the default `anthropic` provider.

### Run Claude through Vertex AI

```ts
import { createAnthropicVertex } from '@anvia/anthropic'

const vertex = createAnthropicVertex({
  projectId: 'my-gcp-project',
  region: 'global',
})

const model = vertex('claude-sonnet-5')
```

The Vertex provider follows Google authentication through the official Anthropic Vertex SDK. It can use Application Default Credentials or explicit SDK authentication options, but it does not expose `listModels()` because Vertex does not provide Anthropic’s Models API.

## Compatibility

`@anvia/anthropic` is ESM and depends on the official Anthropic and Anthropic Vertex SDKs. `createAnthropic` and `AnthropicClient` accept a preconfigured `Anthropic` client, which is mutually exclusive with `apiKey` and `baseUrl`. `AnthropicVertexClientOptions` extends the official Vertex `ClientOptions`, so transport and authentication compatibility follow that SDK.

## Continue

- [Get started](/packages/anthropic/get-started)
- [Capabilities](/packages/anthropic/capabilities)
- [Configuration](/packages/anthropic/configuration)
- [Compatible endpoints](/packages/anthropic/compatible-endpoints)
- [Vertex AI](/packages/anthropic/vertex-ai)
- [API reference](/packages/anthropic/api-reference)
- [Releases](/packages/anthropic/releases)
- [Anthropic SDK guide](/sdk/providers/anthropic)
- [Source changelog](https://github.com/anvia-hq/anvia/blob/main/packages/provider-anthropic/CHANGELOG.md)
