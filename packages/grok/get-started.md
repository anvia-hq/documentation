# Get started

Install the adapter with Core:

```sh
bun add @anvia/core @anvia/grok
```

Set `XAI_API_KEY` in the server environment, then pass a model from the default `grok` provider into an agent:

```ts
import { Agent } from '@anvia/core'
import { grok, tools as grokTools } from '@anvia/grok'

const agent = new Agent({
  id: 'researcher',
  model: grok('grok-4.5'),
  maxTurns: 5,
  tools: [grokTools.webSearch({ allowedDomains: ['x.ai'] }), grokTools.codeInterpreter()],
})

const result = await agent.generate({
    prompt: 'Summarize recent xAI product updates.'
})

if (result.type === 'response') {
  console.log(result.output)
  console.log(result.sources)
}
```

The example selects `grok-4.5` explicitly. `grok(...)` uses the Responses API by default, which provider tools require. Use `grok.chat(modelId)` for Chat Completions.

## Supply credentials in code

`createGrok` accepts explicit credentials and returns a callable provider. `XAI_BASE_URL` optionally overrides `https://api.x.ai/v1`:

```ts
import { createGrok } from '@anvia/grok'

const provider = createGrok({
  apiKey: process.env.XAI_API_KEY!,
})

const model = provider('grok-4.5')
```

## Add media

```ts
const image = grok.image('grok-imagine-image-quality')
const speech = grok.speech()
const transcription = grok.transcription()
```

These are batch media APIs. Realtime voice and streaming speech are not included.

## Before production

- Keep xAI credentials server-side.
- Create a model or call `createGrok()` during startup so a missing key fails before the first request.
- Allowlist provider tools and their domains, handles, stores, or MCP servers.
- Treat remote MCP headers and authorization as secrets.
- Bound turns and server-tool activity.
- Pass `fetch` explicitly in runtimes without a global implementation.
- Test image ratios and audio formats against the current xAI API.
