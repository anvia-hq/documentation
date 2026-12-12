# `@anvia/azure`

The Azure provider adapter connects Anvia agents to Azure OpenAI and Azure AI Foundry endpoints. It owns Azure endpoint and credential configuration, provider identity, and Azure Responses stream normalization, and reuses `@anvia/openai` for request and response mapping.

| | |
| --- | --- |
| Support | First-party |
| Version | `1.1.0` |
| Runtime | ESM, server-side JavaScript |
| Peer | Matching `@anvia/core` stable release |
| Depends on | `@anvia/openai`, official `openai` SDK |

## Install

```bash
pnpm add @anvia/azure @anvia/core
```

## Create an Azure agent

Set `AZURE_OPENAI_ENDPOINT` (or `AZURE_OPENAI_BASE_URL`) and `AZURE_OPENAI_API_KEY` in the server environment, then call the default `azure` provider with your deployment name:

```ts
import { Agent } from '@anvia/core'
import { azure } from '@anvia/azure'

const agent = new Agent({
  id: 'assistant',
  model: azure(process.env.AZURE_OPENAI_DEPLOYMENT!),
})

const result = await agent.generate({ prompt: 'Hello!' })

if (result.type === 'response') {
  console.log(result.output)
}
```

`azure(modelId, options?)` reads the endpoint and key when a model is first created and throws when either is missing. `modelId` is your Azure deployment name, not necessarily the underlying model name. Models use the Responses API by default; call `azure.chat(modelId)` for Chat Completions.

To pass configuration explicitly, create a provider with `createAzureOpenAI(options)`:

```ts
import { createAzureOpenAI } from '@anvia/azure'

const azure = createAzureOpenAI({
  endpoint: process.env.AZURE_OPENAI_ENDPOINT!,
  apiKey: process.env.AZURE_OPENAI_API_KEY!,
})
```

`endpoint` is the resource origin, such as `https://example.openai.azure.com`; the client appends `/openai/v1/`. Use `baseUrl` instead for a full API URL, including a Foundry project endpoint.

The class-based form is still supported. `AzureOpenAIClient` takes the same endpoint and credential options, and its `completionModel()` keeps its original default of `'chat'`:

```ts
import { Agent } from '@anvia/core'
import { AzureOpenAIClient } from '@anvia/azure'

const client = new AzureOpenAIClient({
  endpoint: process.env.AZURE_OPENAI_ENDPOINT!,
  apiKey: process.env.AZURE_OPENAI_API_KEY!,
})

const agent = new Agent({
  id: 'assistant',
  model: client.completionModel({
    modelId: process.env.AZURE_OPENAI_DEPLOYMENT!,
    api: 'responses',
  }),
})
```

Starting in `0.1.3`, both `endpoint` and `baseUrl` require HTTPS for non-loopback hosts. Plain `http://` is allowed only for loopback development hosts (`localhost`, `127.0.0.1`, or `[::1]`); other HTTP URLs throw a `TypeError` when the client is created. See [Configuration](/packages/azure/configuration#client-options).

## Capabilities

| Capability | Callable provider | Client class |
| --- | --- | --- |
| Streaming completion | `azure(modelId)`, `azure.chat(modelId)`, `azure.responses(modelId)` | `completionModel({ modelId, api? })` |
| Dense embeddings | `azure.embedding(modelId)` | `embeddingModel({ modelId })` |
| Image generation | `azure.image(modelId)` | `imageGenerationModel({ modelId })` |
| Text-to-speech | `azure.speech(modelId)` | `speechGenerationModel({ modelId })` |
| Transcription | `azure.transcription(modelId)` | `transcriptionModel({ modelId })` |
| Model inventory | `azure.listModels()` | `listModels()` |

`azure(...)` defaults to the Responses API; `completionModel()` defaults to Chat Completions. The package has no decision model factory.

Availability of APIs, tools, media options, and model listing depends on your Azure endpoint and deployment. Handles and listing errors identify the provider as `azure-openai`; request traces use `azure-openai-chat` or `azure-openai-responses`.

## Authentication

Pass exactly one credential to `createAzureOpenAI` or `AzureOpenAIClient`:

- `apiKey`, a non-empty Azure key.
- `azureADTokenProvider`, an asynchronous function that returns a Microsoft Entra bearer token, such as the result of `getBearerTokenProvider` from `@azure/identity`.

Alternatively, inject an existing OpenAI SDK client with `client`, for example the SDK's `AzureOpenAI` client for versioned endpoints that need `api-version`. See [Configuration](/packages/azure/configuration).

## Compatibility

`@anvia/azure` is an ESM package. The managed client targets the Azure v1 API, which does not require an `api-version` query parameter, and disables SDK retries so Anvia owns retry policy. Azure Responses requests tag conversation messages with `type: "message"` for Foundry project endpoints, and the Azure Responses stream normalizer resolves a function name that Azure omits from the terminal tool-argument event.

`AzureOpenAIClient` does not read environment variables. The default `azure` provider reads only `AZURE_OPENAI_ENDPOINT`, `AZURE_OPENAI_BASE_URL`, and `AZURE_OPENAI_API_KEY`; it never discovers other credentials. The package does not enumerate Azure Resource Manager deployments or provide AI SDK-style file-ID prefix inference, hosted-tool helpers, or Azure Speech and MAI adapters.

## Continue

- [Get started](/packages/azure/get-started)
- [Capabilities](/packages/azure/capabilities)
- [Configuration](/packages/azure/configuration)
- [Migrate from `@anvia/openai`](/packages/azure/migration)
- [API reference](/packages/azure/api-reference)
- [Releases](/packages/azure/releases)
- [Azure SDK guide](/sdk/providers/azure)
- [Source changelog](https://github.com/anvia-hq/anvia/blob/main/packages/provider-azure/CHANGELOG.md)
