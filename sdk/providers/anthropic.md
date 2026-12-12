# Anthropic

`@anvia/anthropic` runs Anvia completions, agents, extractors, and pipelines on Claude. It adapts Anthropic's Messages API into the provider-neutral completion contract used throughout the SDK.

Use the same adapter with either Anthropic's direct API or Claude on Google Vertex AI. Only the provider setup changes; the model passed to the rest of the application remains an Anvia completion model.

## Choose a connection

Use the default `anthropic` provider for the direct service. It reads `ANTHROPIC_API_KEY` and needs no setup code.

Use `createAnthropic({ apiKey, baseUrl })` when the application supplies credentials or a custom endpoint in code.

Use `createAnthropicVertex(...)` with Google Application Default Credentials for Claude on Vertex AI.

`AnthropicClient` and `AnthropicVertexClient` are the class-based alternatives. They remain supported and accept the same options as the matching factory.

Use `baseUrl` (or `ANTHROPIC_BASE_URL`) only for an endpoint that intentionally implements the Anthropic Messages shape.

Start with the direct API unless the application already runs Claude through Google Cloud or needs an Anthropic-compatible gateway.

## Create a model

```ts
import { anthropic } from '@anvia/anthropic'

export const model = anthropic('claude-sonnet-5')
```

Pass `model` to an agent, direct completion, extractor, or pipeline. Keep the provider and credentials in server-only code.

## What the adapter supports

The completion adapter supports streaming, tools, tool choice, image input, file-document input, multimodal tool results, and Anthropic reasoning content. It does not declare support for Anvia final output schemas or provider-executed tools.

That distinction matters: use tool-backed extraction when you need structured data, and do not assume `generateCompletion(...)` or the agent `outputSchema` option is portable to this provider.

## In this section

- [Setup](/sdk/providers/anthropic/setup) installs the package and creates a model.
- [Capabilities](/sdk/providers/anthropic/capabilities) covers streaming, tools, media, reasoning, and structured data.
- [Model options](/sdk/providers/anthropic/model-options) explains model IDs and request settings.
- [Vertex AI](/sdk/providers/anthropic/vertex-ai) configures Google authentication.
- [Production](/sdk/providers/anthropic/production) covers boundaries, testing, and operational checks.
