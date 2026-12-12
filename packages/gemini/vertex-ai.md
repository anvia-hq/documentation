# Vertex AI

Select Vertex with the `vertexAi` connection object. `createGemini` returns a callable provider and `GeminiClient` is the class-based form; both take the same options.

```ts
import { createGemini } from '@anvia/gemini'

const vertex = createGemini({
  vertexAi: {
    projectId: 'my-gcp-project',
    location: 'us-central1',
  },
})

const model = vertex('gemini-3.6-flash')
```

```ts
import { GeminiClient } from '@anvia/gemini'

const client = new GeminiClient({
  vertexAi: {
    projectId: 'my-gcp-project',
    location: 'us-central1',
  },
})

const model = client.completionModel({
    modelId: 'gemini-3.6-flash'
})
```

The returned factories use the same Anvia model contracts as Gemini API-key mode. The default `gemini` provider always uses the Gemini Developer API; it has no Vertex mode.

## Authentication

The official Google GenAI SDK follows Application Default Credentials. A service-account file can be selected through:

```sh
export GOOGLE_APPLICATION_CREDENTIALS='/absolute/path/service-account.json'
```

Trusted credentials can be passed through `googleAuthOptions`, but never accept an arbitrary credential object from an untrusted request.

## Project and location

Anvia requires both values when constructing the client. Model families and media APIs may have different regional availability. Validate every factory in the deployment region rather than assuming parity with the Gemini Developer API.

## Production considerations

- Prefer workload identity or Application Default Credentials.
- Grant only the required Vertex permissions.
- Keep project and region in deployment configuration.
- Test model listing because returned identifiers and metadata can differ.
- Confirm whether image generation and Imagen are enabled in the region.
- Record the serving platform in traces without exporting credentials.

## Switching modes

The agent and pipeline code can keep the same Anvia model interface. Swap the provider at the application boundary:

```ts
import { createGemini } from '@anvia/gemini'

const geminiProvider = useVertex
  ? createGemini({ vertexAi: { projectId: project, location: region } })
  : createGemini({ apiKey })

const model = geminiProvider(configuredModelId)
```

`apiKey` and `vertexAi` are mutually exclusive, so the two modes cannot leak into one provider.

Do not assume one model ID is served identically by both platforms. Treat a platform switch as a provider migration and replay representative tests.
