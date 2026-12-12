# Completion models

A completion model converts normalized instructions, messages, documents, and tools into assistant content. It is the model contract used by direct completions, agents, structured output, extractors, and model-driven pipeline stages.

## 1. Create a completion model

The provider client maps Anvia requests into the provider API and normalizes the response.

```ts
import { OpenAIClient } from '@anvia/openai'

const client = new OpenAIClient({ apiKey })

export const model = client.completionModel({
    modelId: 'gpt-5.6-sol',
    api: "responses"
})
```

`OpenAIClient.completionModel()` accepts `api: 'responses' | 'chat'` and defaults to `'chat'`. The callable `openai(modelId)` and `createOpenAI()(modelId)` default to Responses; use `.chat(modelId)` to select Chat Completions. `createOpenAICompatible()` defaults to Chat Completions. A compatible `baseUrl` does not select the adapter.

## 2. Send one completion

Pass the input and request options in one object.

```ts
import { generateCompletion } from '@anvia/core'
import { model } from './model'

const result = await generateCompletion({
    prompt: 'Summarize this incident in one sentence.',
    model,
    instructions: 'Answer clearly and concisely.',
    maxTokens: 120
})

console.log(result.text)
console.log(result.usage)
```

The result contains visible text, normalized assistant content, usage, and the original provider `rawResponse`.

## 3. Stream a completion

Use `streamCompletion()` for a direct model call that should update an interface incrementally.

```ts
import { streamCompletion } from '@anvia/core'

for await (const event of streamCompletion({
    prompt: 'Draft a short incident update.',
    model
})) {
  if (event.type === 'text_delta') {
    process.stdout.write(event.delta)
  }

  if (event.type === 'final') {
    process.stdout.write('\n')
    console.log(event.result.usage)
  }
}
```

The model must declare `capabilities.streaming: true`. Anvia rejects unsupported requests before invoking the provider.

## 4. Inspect capabilities

Completion capabilities describe what the adapter can accept and return.

```ts
const {
  streaming,
  tools,
  toolChoice,
  imageInput,
  documentInput,
  outputSchema,
  reasoning,
  providerTools,
} = model.capabilities
```

Capabilities are adapter-level declarations, not a guarantee that every provider model ID or account supports the feature. Test the exact configuration used by the application.

Reasoning-capable adapters also advertise typed request controls on the model. Inspect `model.controls` before sending `controls` on a completion or agent run:

```ts
const reasoningEffort = model.controls?.reasoningEffort

if (reasoningEffort) {
  console.log(reasoningEffort.options)
  console.log(reasoningEffort.defaultValue)
}
```

Pass values per call with `controls: { reasoningEffort: 'high' }` on `generateCompletion()` or an agent run; model-level `controls` only advertise the typed options.

OpenAI, Anthropic, Gemini, and Grok advertise `reasoningEffort`. Mistral does not. Allowed values depend on the exact model ID. Invalid names or values are rejected before the provider call. Omitting a control leaves the Agent default in place when one is configured; otherwise the provider chooses.

## 5. Reuse the model in an agent

The same completion model can power reusable agent behavior:

```ts
import { Agent } from '@anvia/core'

const agent = new Agent({
  id: 'incident-assistant',
  model,
  instructions: 'Help responders write accurate incident updates.',
  maxTurns: 4,
})

const response = await agent.generate({
    prompt: 'Draft the first customer update.'
})
```

Use a [direct completion](/sdk/completions) when application code owns one call. Use an [agent](/sdk/agents) when behavior is reusable or the task may need tools, memory, context, approvals, or multiple turns.

Continue with [Embedding models](/sdk/models/embeddings).
