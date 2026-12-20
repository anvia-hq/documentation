# Anvia SDK

The Anvia SDK is a set of TypeScript runtime primitives for model calls, agents, tools, structured data, retrieval, workflows, application transports, and observability.

Anvia owns the model-facing runtime. Your application continues to own credentials, authentication, permissions, product data, persistence, side effects, deployment, and the response shown to users.

## Start with the smallest runtime shape

Choose the primitive that matches the work instead of starting every feature with an agent.

### Use a completion for one model call

A completion is appropriate when application code already knows the exact input and owns the entire flow.

```ts
import { generateCompletion } from '@anvia/core'

const result = await generateCompletion({
    prompt: 'Summarize this support ticket in one paragraph.',
    model,
    instructions: 'Keep the summary factual and concise.'
})

console.log(result.text)
```

`generateCompletion()` normalizes the request, response, content, and token usage. It does not run tools or persist conversation memory.

### Use an agent for reusable behavior

An agent is appropriate when instructions should be reused or the task may need tools, memory, context, approvals, guardrails, or multiple model turns.

```ts
import { Agent } from '@anvia/core'

const supportAgent = new Agent({
  id: 'support',
  model,
  instructions: 'Answer support questions clearly. Ask for missing details.',
  maxTurns: 4,
})

const response = await supportAgent.generate({
    prompt: 'What should I check when a password reset email does not arrive?'
})
```

In the v1 API, agents are constructed directly and runs start with `generate()` or `stream()`.

## Add capabilities as the product grows

The SDK is organized around explicit dependencies:

- [Models](/sdk/models) connect provider packages to the provider-neutral runtime.
- [Completions](/sdk/completions) perform direct model calls.
- [Agents](/sdk/agents) coordinate reusable behavior and model/tool turns.
- [Guardrails](/sdk/guardrails) enforce or observe input and output policies.
- [Evaluations](/sdk/evaluations) check behavior against versioned cases and metrics.
- [Tools](/sdk/tools) expose typed application-owned actions.
- [Memory](/sdk/memory) loads and appends durable session messages.
- [Knowledges](/sdk/knowledges) attach documents and retrieval indexes.
- [Structured output](/sdk/structured-output) turns model responses into validated data.
- [Typed decisions](/sdk/decisions) return validated labels, scores, and probabilities for routing and classification.
- [Pipelines](/sdk/pipelines) compose repeatable sequential and parallel workflows.
- [Streaming](/sdk/streaming) exposes normalized runtime events.
- [Server](/packages/server) and [React](/packages/react) connect the runtime to product interfaces.
- [CLI](/packages/cli) installs coding-agent skills and editable React components.
- [Observability](/sdk/observability) records runs, generations, tools, usage, and traces.

These capabilities extend the same runtime objects. Adding memory to an agent or observability to a pipeline does not require moving the feature into a different framework.

## Install Anvia v1

Install the core runtime and one provider package from the same release channel:

```bash
bun add @anvia/core @anvia/openai
```

```ts
import { Agent } from '@anvia/core'
import { createOpenAI } from '@anvia/openai'

const apiKey = process.env.OPENAI_API_KEY

if (!apiKey) {
  throw new Error('OPENAI_API_KEY is required')
}

const openai = createOpenAI({ apiKey })

const agent = new Agent({
  id: 'assistant',
  model: openai('gpt-6.3-astra'),
  instructions: 'Answer clearly and concisely.',
})

const response = await agent.generate({
    prompt: 'Explain Anvia in one sentence.'
})

if (response.type === 'response') {
  console.log(response.output)
}
```

Calling a provider returns a model that uses the Responses API; `openai.chat(modelId)` selects Chat Completions. Pass configuration explicitly with `createOpenAI()`, or use the package's default `openai` provider, which reads `OPENAI_API_KEY` and optional `OPENAI_BASE_URL` from the environment.

## Learn in order

1. [Install and setup](/sdk/install-and-setup) verifies the provider connection with a direct completion.
2. [Your first agent](/sdk/your-first-agent) adds reusable instructions and bounded execution.
3. [Tools](/sdk/tools) connects the model to application-owned reads and actions.
4. [Memory](/sdk/memory) adds durable conversation identity.
5. [Agent API and interfaces](/features/agent-api) exposes runtime events from a server.

For a complete package map, continue to the [Package catalog](/packages/catalog).
