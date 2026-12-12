# Can I use Azure OpenAI or Azure AI Foundry?

Yes. `@anvia/azure` connects Anvia agents to Azure OpenAI and Azure AI Foundry endpoints. It owns Azure endpoint and credential configuration and reuses `@anvia/openai` for request and response mapping.

```ts
import { Agent } from '@anvia/core'
import { azure } from '@anvia/azure'

const agent = new Agent({
  id: 'assistant',
  model: azure(process.env.AZURE_OPENAI_DEPLOYMENT!),
})
```

The model ID is your Azure deployment name. The default `azure` provider reads `AZURE_OPENAI_ENDPOINT` (or `AZURE_OPENAI_BASE_URL`) and `AZURE_OPENAI_API_KEY`. It defaults to Responses; use `azure.chat(deployment)` for Chat Completions. For explicit configuration, use `createAzureOpenAI({ endpoint, apiKey })`, with `endpoint` as the resource origin or `baseUrl` as a full API URL. `AzureOpenAIClient.completionModel()` remains supported and defaults to Chat Completions.

## What does it support?

The client supports completion (Chat Completions or Responses), embeddings, image generation, text-to-speech, transcription, and model listing, where your deployment offers them. Authenticate with an `apiKey` or a Microsoft Entra `azureADTokenProvider`, or inject an existing OpenAI SDK client.

## Is it stable?

`@anvia/azure` is on the stable v1 line (reviewed source `1.1.0`). Pin its version and review its [releases](/packages/azure/releases) before upgrading. The default provider reads credentials from environment variables; the client class requires explicit configuration. The package does not enumerate Azure deployments or provide Azure Speech adapters.

See the [Azure provider guide](/sdk/providers/azure), [configuration](/packages/azure/configuration), and [migration from `@anvia/openai`](/packages/azure/migration).

Reviewed against Anvia SDK `06582535` on 2026-12-12.
