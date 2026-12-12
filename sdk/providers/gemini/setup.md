# Setup

Install the Gemini adapter next to the core runtime:

```bash
pnpm add @anvia/core @anvia/gemini
```

## Configure the Gemini API

Set the API key in the server environment:

```sh
GEMINI_API_KEY="your-api-key"
```

`GOOGLE_API_KEY` is used when `GEMINI_API_KEY` is unset.

Create the model in a server-only module with the default `gemini` provider:

```ts
import { gemini } from '@anvia/gemini'

export const completionModel = gemini('gemini-3.6-flash')
```

The provider reads the key when a model is created or `listModels()` runs, not when the package is imported. A missing key throws at that point, so create at least one model during startup and let the deployment fail before it accepts traffic.

## Use explicit configuration

`createGemini` returns the same kind of callable provider and takes one of three mutually exclusive options: `apiKey` for the Gemini API, `vertexAi: { projectId, location }` for Vertex AI, or `client` for an existing `GoogleGenAI` instance.

```ts
import { createGemini } from '@anvia/gemini'

export const geminiProvider = createGemini({
  apiKey: process.env.GEMINI_API_KEY!,
})

export const completionModel = geminiProvider('gemini-3.6-flash')
```

`createGemini()` without `apiKey` falls back to `GEMINI_API_KEY` and then `GOOGLE_API_KEY`. It throws when no key is available. Validate environment configuration at startup so the deployment fails before it accepts traffic.

## Use the class-based client

`GeminiClient` remains supported with the same three options. It does not read environment variables, so `apiKey` is required unless `client` or `vertexAi` is supplied:

```ts
import { GeminiClient } from '@anvia/gemini'

const client = new GeminiClient({
  apiKey: process.env.GEMINI_API_KEY!,
})

export const completionModel = client.completionModel({
    modelId: 'gemini-3.6-flash'
})
```

## Use the model with an agent

```ts
import { Agent } from '@anvia/core'
import { completionModel } from './gemini'

export const supportAgent = new Agent({
  id: 'support',
  model: completionModel,
  instructions: 'Answer support questions clearly. Use tools for account data.',
  maxTurns: 4,
})
```

The agent remains provider-neutral. Provider selection stays in the model module, making it easier to test the workflow with a fake model or replace the deployment later.

## Inject an existing Google client

Pass `createGemini({ client })` when the application needs to own the construction of the `GoogleGenAI` instance:

```ts
import { GoogleGenAI } from '@google/genai'
import { createGemini } from '@anvia/gemini'

const google = new GoogleGenAI({
  apiKey: process.env.GEMINI_API_KEY!,
})

export const geminiProvider = createGemini({ client: google })
```

Install `@google/genai` directly when application code imports it. Authentication and SDK lifecycle are then the application's responsibility.

## Keep credentials out of the browser

Browser code should call an application route that owns the agent or completion request. Never expose a Gemini key through public environment variables, serialized page data, or browser-side SDK construction.

Continue to [Vertex AI](/sdk/providers/gemini/vertex-ai) when the deployment uses Google Cloud IAM instead of an API key.
