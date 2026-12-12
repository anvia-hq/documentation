# Vertex AI

Use Vertex mode when Gemini is provisioned through a Google Cloud project. `createGemini({ vertexAi })` returns a callable provider and `GeminiClient` is the class-based form; both return the same Anvia model contracts, and only construction and authentication change.

## Configure Application Default Credentials

Set the project, location, and local credential source in the server environment:

```sh
export GOOGLE_CLOUD_PROJECT="my-gcp-project"
export GOOGLE_VERTEX_LOCATION="us-central1"
export GOOGLE_APPLICATION_CREDENTIALS="/absolute/path/service-account.json"
```

Create the provider with explicit project and location values:

```ts
import { createGemini } from '@anvia/gemini'

export const vertexGemini = createGemini({
  vertexAi: {
    projectId: process.env.GOOGLE_CLOUD_PROJECT!,
    location: process.env.GOOGLE_VERTEX_LOCATION ?? 'us-central1',
  },
})

export const model = vertexGemini('gemini-3.6-flash')
```

The default `gemini` provider has no Vertex mode. For the class-based form, pass the same `vertexAi` object to `new GeminiClient(...)` and call `client.completionModel({ modelId })`.

When `googleAuthOptions` is omitted, the official Google SDK uses Application Default Credentials. In Google-hosted environments, prefer the workload's attached service identity over a long-lived JSON key.

Both forms require non-empty `project` and `location` values. Validate both at startup instead of relying on implicit environment discovery inside the adapter.

## Use explicit Google authentication

Pass the Google SDK's `googleAuthOptions` when the application owns a trusted credential object or preconfigured authentication behavior:

```ts
const vertexGemini = createGemini({
  vertexAi: {
    projectId: 'my-gcp-project',
    location: 'us-central1',
    googleAuthOptions: {
      credentials: serviceAccountJson,
    },
  },
})
```

Validate externally supplied credential configuration and never commit service-account JSON or private keys. Use short-lived credentials or workload identity where possible.

## Keep Vertex concerns at the model boundary

```ts
import type { CompletionModel } from '@anvia/core'

export function createSupportModel(): CompletionModel {
  return vertexGemini('gemini-3.6-flash')
}
```

Agent and pipeline code can now depend on `CompletionModel` rather than project IDs, IAM details, or Google SDK types.

## Vertex-specific checks

- Verify that the model is available in the configured project and location.
- Grant the workload only the IAM permissions required for the enabled model operations.
- Test completion, streaming, embeddings, media, and model listing separately when the product uses them.
- Record the Google Cloud project, region, provider, and model as safe operational metadata.
- Treat quota, safety policy, and model availability as deployment-specific behavior.

Local ADC success does not prove that the production workload identity can use the selected model. Run an authenticated smoke test in every deployed environment.
