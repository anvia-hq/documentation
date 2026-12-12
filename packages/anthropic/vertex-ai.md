# Vertex AI

`createAnthropicVertex` runs the shared Anthropic completion adapter through Anthropic’s official Vertex SDK. `AnthropicVertexClient` is the class-based form and returns the same models.

```ts
import { createAnthropicVertex } from '@anvia/anthropic'

const vertex = createAnthropicVertex({
  projectId: 'my-gcp-project',
  region: 'global',
})

const model = vertex('claude-sonnet-5')
```

```ts
import { AnthropicVertexClient } from '@anvia/anthropic'

const client = new AnthropicVertexClient({
  projectId: 'my-gcp-project',
  region: 'global',
})

const model = client.completionModel({
    modelId: 'claude-sonnet-5'
})
```

Both forms take the same options and both build the Vertex SDK client immediately.

## Authentication

The official SDK follows Google authentication conventions. Environment-based setup can use:

```sh
export ANTHROPIC_VERTEX_PROJECT_ID='my-gcp-project'
export CLOUD_ML_REGION='global'
export GOOGLE_APPLICATION_CREDENTIALS='/absolute/path/service-account.json'
```

With those variables set, `createAnthropicVertex()` needs no options.

Application Default Credentials are preferable to embedding service-account JSON in application configuration. Never commit credential files.

Custom authentication options from the official SDK are also accepted:

```ts
const vertex = createAnthropicVertex({
  projectId: 'my-gcp-project',
  region: 'global',
  googleAuth,
})
```

The option type also permits an already configured `AnthropicVertex` client, which cannot be combined with any other option.

## Behavioral differences

- Every call requires an explicit model ID.
- The returned completion model has the same Anvia request and stream contracts.
- Neither `createAnthropicVertex` nor `AnthropicVertexClient` provides `listModels()`, because Vertex does not expose Anthropic’s Models API through this client.
- Available IDs, regions, quotas, and authentication failures are governed by the Vertex deployment.
- When the Google credential lookup fails during construction, the error surfaces as a rejected completion call. Since 1.5.1 it no longer also surfaces as an unhandled promise rejection.

## Production considerations

- Validate the project and region at startup.
- Give the workload identity only required Vertex permissions.
- Avoid passing externally supplied credential objects without validation.
- Record project/region as safe deployment metadata, not secrets.
- Test streaming and tool use in the target region.
- Do not assume an Anthropic API model ID is available through Vertex under the same name.
