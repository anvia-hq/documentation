# Migrate from `@anvia/openai`

Applications that reached Azure through `OpenAIClient` with a custom `baseUrl` can move to `azure` / `createAzureOpenAI` or to `AzureOpenAIClient`. Existing `@anvia/openai` custom endpoints remain supported, but Azure Responses event normalization belongs to `AzureOpenAIClient`.

## Swap the provider

The callable form:

```ts
import { createAzureOpenAI } from '@anvia/azure'

const azure = createAzureOpenAI({ apiKey, baseUrl: azureBaseUrl })
```

The class form:

```ts
import { AzureOpenAIClient } from '@anvia/azure'

const client = new AzureOpenAIClient({ apiKey, baseUrl: azureBaseUrl })
```

Replace the import, keep your Azure `baseUrl` and `apiKey` (or switch to `endpoint` and an Entra `azureADTokenProvider`), and keep the same model-handle calls. Use Azure credential variable names, such as `AZURE_OPENAI_API_KEY`, to keep the two providers separate.

The callable provider defaults to the Responses API. If you relied on `OpenAIClient.completionModel()` defaulting to Chat Completions, call `azure.chat(modelId)` to keep that behavior. `AzureOpenAIClient.completionModel()` keeps the Chat Completions default.

## What changes

- Provider identity becomes `azure-openai` (and `azure-openai-chat` or `azure-openai-responses` in request traces) instead of `openai`, so telemetry separates the providers.
- The Responses model resolves an omitted terminal function name from the earlier function-call item with the same item ID, per stream. Missing identities and conflicting names are rejected.
- Azure Responses requests tag conversation messages with `type: "message"` for Foundry project endpoints, preserving function-call and tool-result item shapes.
- The callable `azure(modelId)` and `createAzureOpenAI()(...)` default to the Responses API, where the OpenAI class factory defaulted to Chat Completions.
- SDK retries are disabled on the managed client.

OpenAI's own parser accepts an unnamed arguments-done event without synthesizing a name and validates the name on the completed function call. Azure's behavior is layered on through `@anvia/openai/adapters`, so request mapping, tool-result serialization, argument validation, and stream completion checks remain shared.

## Upgrade to 0.1.3

If your `endpoint` or `baseUrl` uses `http://` for a remote host, configure HTTPS on that service or gateway and update the URL to `https://` before upgrading. Otherwise, `AzureOpenAIClient` construction throws a `TypeError`; see the [exact error](/packages/azure/api-reference#errors).

Existing HTTPS configurations need no changes. Local emulator URLs using `http://localhost`, `http://127.0.0.1`, or `http://[::1]` (with optional ports) remain allowed.

## Build a similar provider

Provider packages that implement an OpenAI-shaped Responses endpoint can reuse the protocol adapter:

```ts
import { OpenAIResponsesCompletionModel } from '@anvia/openai/adapters'
```

`OpenAIResponsesCompletionModel` exposes two protected extension points: `normalizeStream(stream)` to adapt endpoint-specific stream events before they are mapped, and `requestParams(request)` to adapt the outgoing request. Subclasses can also override `provider` and `traceRequest()`. The `adapters` subpath currently exports only this class; ordinary applications should keep using the root entry point.
