# Get started

Install the provider with Core:

```sh
pnpm add @anvia/core @anvia/anthropic
```

Set `ANTHROPIC_API_KEY` in the server environment, then pass the default provider's completion model into an agent:

```ts
import { Agent } from '@anvia/core'
import { anthropic } from '@anvia/anthropic'

const agent = new Agent({
  id: 'analyst',
  model: anthropic('claude-sonnet-5'),
  instructions: 'Analyze the evidence before answering.',
})

const result = await agent.generate({
    prompt: 'Summarize the incident report.'
})

if (result.type === 'response') {
  console.log(result.output)
}
```

The returned streaming completion handle works with direct completion, streaming, tools, agents, extractors, and pipeline stages.

## Supply credentials in code

`createAnthropic` takes the same options as the `AnthropicClient` constructor and returns a callable provider. `ANTHROPIC_BASE_URL` optionally sets the endpoint for both forms:

```ts
import { createAnthropic } from '@anvia/anthropic'

const provider = createAnthropic({
  apiKey: process.env.ANTHROPIC_API_KEY!,
})

const model = provider('claude-sonnet-5')
```

The class-based form remains supported:

```ts
import { AnthropicClient } from '@anvia/anthropic'

const client = new AnthropicClient({
  apiKey: process.env.ANTHROPIC_API_KEY!,
})

const model = client.completionModel({
  modelId: 'claude-sonnet-5'
})
```

## List Anthropic models

```ts
const models = await anthropic.listModels()
```

`listModels()` is also available on providers created with `createAnthropic` and on `AnthropicClient`.

Use listing for inventory and diagnostics. Keep a separate production allowlist rather than enabling every returned model automatically.

## Use Vertex AI instead

```ts
import { createAnthropicVertex } from '@anvia/anthropic'

const vertex = createAnthropicVertex({
  projectId: 'my-gcp-project',
  region: 'global',
})

const model = vertex('claude-sonnet-5')
```

`createAnthropicVertex` takes the same options as the `AnthropicVertexClient` constructor. Vertex uses the same normalized completion adapter but a different official SDK and authentication path. It does not expose `listModels()`.

## Before production

- Keep Anthropic and Google credentials out of browser code.
- Create a model or call `createAnthropic()` during startup so a missing key fails before the first request.
- Set explicit model IDs and output limits.
- Authorize every tool inside the application, not only through its schema.
- Bound agent turns and cancellation.
- Test image input and tool behavior against the selected model.
- Review [Vertex AI](/packages/anthropic/vertex-ai) or [compatible endpoints](/packages/anthropic/compatible-endpoints) when not using Anthropic’s standard API.
