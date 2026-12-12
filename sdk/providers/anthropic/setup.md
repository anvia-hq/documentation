# Setup

Install the Anthropic adapter next to the core runtime:

```bash
pnpm add @anvia/core @anvia/anthropic
```

## Configure the direct API

Set the API key in the server environment:

```sh
ANTHROPIC_API_KEY="your-api-key"
```

Create the model in a server-only module with the default `anthropic` provider:

```ts
import { anthropic } from '@anvia/anthropic'

export const completionModel = anthropic('claude-sonnet-5')
```

The provider reads `ANTHROPIC_API_KEY` when a model is created or `listModels()` runs, not when the package is imported. A missing key throws at that point, so create at least one model during startup and let the deployment fail before it accepts traffic.

## Use explicit credentials

Replace the default provider with `createAnthropic` when the application should pass credentials, a compatible endpoint, or its own Anthropic SDK client in code:

```ts
import { createAnthropic } from '@anvia/anthropic'

export const provider = createAnthropic({
  apiKey: process.env.ANTHROPIC_API_KEY!,
  baseUrl: process.env.ANTHROPIC_BASE_URL,
})

export const completionModel = provider('claude-sonnet-5')
```

`createAnthropic()` without `apiKey` falls back to `ANTHROPIC_API_KEY`, and `baseUrl` falls back to `ANTHROPIC_BASE_URL`. It throws when no key is available, and `{ client }` cannot be combined with either option. Fail during application startup instead of waiting for the first user request.

## Use the class-based client

`AnthropicClient` remains supported and returns the same completion models:

```ts
import { AnthropicClient } from '@anvia/anthropic'

const client = new AnthropicClient({
  apiKey: process.env.ANTHROPIC_API_KEY!,
})

export const completionModel = client.completionModel({
    modelId: 'claude-sonnet-5'
})
```

The constructor requires either `apiKey` or an existing Anthropic SDK `client` and does not read environment variables.

## Use it with an agent

```ts
import { Agent } from '@anvia/core'
import { completionModel } from './anthropic'

export const supportAgent = new Agent({
  id: 'support',
  model: completionModel,
  instructions: 'Answer support questions clearly. Use tools for account data.',
  maxTurns: 4,
})
```

The agent is provider-neutral. Provider selection stays in the model module, which makes testing and later model changes easier.

## Use an Anthropic-compatible endpoint

Pass `baseUrl` to `createAnthropic` when a gateway exposes an Anthropic-compatible Messages API:

```ts
import { createAnthropic } from '@anvia/anthropic'

const provider = createAnthropic({
  apiKey: process.env.PROVIDER_API_KEY!,
  baseUrl: process.env.PROVIDER_BASE_URL,
})

const model = provider('provider/model-name')
```

Compatibility labels do not guarantee identical behavior. Smoke test streaming, required tool calls, media blocks, usage reporting, and error responses against the exact endpoint.

## Keep credentials out of the browser

Browser code should call an application route that owns the agent or completion request. Never expose an Anthropic key through client-side environment variables, serialized props, or a public configuration endpoint.
