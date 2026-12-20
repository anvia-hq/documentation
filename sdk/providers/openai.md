# OpenAI

`@anvia/openai` turns OpenAI APIs into Anvia model contracts. Create the provider once at the server boundary, choose the model capability the workflow needs, and pass that model into agents, completions, retrieval, or media pipelines.

```ts
import { openai } from '@anvia/openai'

export const supportModel = openai('gpt-5.6-sol')
```

The default `openai` provider reads `OPENAI_API_KEY` and the optional `OPENAI_BASE_URL` when the first model is created. `createOpenAI(options)` passes credentials or an injected OpenAI SDK client explicitly, and `OpenAIClient` remains supported as the class-based form. See [Setup](/sdk/providers/openai/setup).

## Choose a model

Call the provider with a model ID, or use `openai.chat()` or `openai.responses()`, for agents, direct completions, tools, and structured output.

Use `openai.embedding(modelId)` for retrieval and semantic search.

Use `openai.decision(modelId)` for [typed decisions](/packages/openai/decisions), including classification, scoring, and probability checks.

Use `openai.image(modelId)`, `openai.speech(modelId)`, and `openai.transcription(modelId)` for their separate [media contracts](/sdk/providers/openai/media).

Use `openai.listModels()` for administrative [model inventory](/sdk/providers/openai/model-listing).

`openai('gpt-5.6-sol')` uses the Responses API. Pass `api: 'chat'`, or call `openai.chat(modelId)`, for Chat Completions. The `OpenAIClient` factories take the same model IDs and expose the media factories as methods; its `completionModel({ modelId, api })` defaults to `'chat'`. `OPENAI_BASE_URL` or a `baseUrl` changes only the endpoint, not the API. The differences are covered in [Responses and Chat](/sdk/providers/openai/responses-and-chat).

`gpt-6.3-astra` is in the known model list with a 1M context window and 128K output limit. Known `gpt-6*` IDs, including `gpt-6-astra`, `gpt-6.2-astra`, and `gpt-6.3-astra`, expose `reasoningEffort` controls restricted to `low`, `medium`, `high`, `xhigh`, and `max` (default `medium`).

## Compatible endpoints

For OpenRouter, Ollama, LM Studio, DeepSeek, Groq, vLLM, and other services that implement the OpenAI API, use `createOpenAICompatible({ name, baseUrl, apiKey? })` from the same package. It defaults to Chat Completions, accepts keyless endpoints, and labels telemetry with `name`. See the [Compatible APIs guide](/sdk/providers/compatible).

## Continue a conversation across providers

Assistant messages record the provider that generated them. When a session continues on a different provider, adapters replay only history the next API can accept. OpenAI Responses (and Azure, which shares it) omits a `function_call` item ID that is not valid for Responses, such as one from another provider, while `call_id` still links the tool result. Anthropic replays only its own signed thinking and omits assistant turns left empty; Gemini keeps thought signatures only for its own turns.

These rules make a deliberate mid-thread switch safer to attempt, but reasoning and provider-issued hidden state do not transfer. If continuity of hidden reasoning or provider-specific tool state matters, start a new thread or keep the original provider, and test the exact history sequence before relying on it.

## What the provider owns

The package maps Anvia requests, content, tool calls, streams, usage, and media results to and from OpenAI. The application still owns instructions, tool permissions, memory, tenant routing, credential storage, fallback policy, retries, and observability.

Keep those boundaries visible in code. A provider model should be an injected dependency, not the place where product behavior or authorization decisions are hidden.

## Start here

1. [Install and configure the provider](/sdk/providers/openai/setup).
2. [Create a completion model](/sdk/providers/openai/completions) for an agent or direct request.
3. Compare [Responses and Chat](/sdk/providers/openai/responses-and-chat).
4. Add only the additional capability models the workflow uses.
5. Review the [production checklist](/sdk/providers/openai/production).
