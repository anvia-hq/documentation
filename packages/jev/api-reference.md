# `@anvia/jev` API reference

Import every public symbol from `@anvia/jev`. The package has no public subpath exports. The root
`exports` entry declares `import` and `default` conditions, so `require(esm)` and CommonJS loaders
resolve it.

## Client and model factory

```ts
type JevClientOptions =
  | {
      apiKey?: string
      baseUrl?: string
      decisionEndpoint?: string
      headers?: Record<string, string>
      compression?: Compression // 'zstd' | false
      fetch?: Fetch
      client?: never
    }
  | {
      client: TypeSafeClient
      apiKey?: never
      baseUrl?: never
      decisionEndpoint?: never
      headers?: never
      compression?: never
      fetch?: never
    }

class JevClient implements ModelListingClient {
  constructor(options: JevClientOptions)
  decisionModel(options: JevDecisionModelOptions): JevDecisionModelHandle
  listModels(options?: { abortSignal?: AbortSignal }): Promise<ModelList>
}

type JevDecisionModelOptions = { modelId: JevDecisionModelId }
type JevDecisionModelHandle = DecisionModel<unknown>
```

The constructor and factory require one options object. The model ID is explicit; there is no factory default. The handle is the Core `DecisionModel` contract. Its `provider` is `'jev'` and its `rawResponse` is the original SDK result.

`decisionEndpoint`, `compression`, and `fetch` are managed options, added in 1.1.0 for gateways:

- `decisionEndpoint` replaces the URL of the SDK's decision POST (its `/v1/systemone` request) with
  the given `http`/`https` URL. Every other request, including model listing, keeps `baseUrl`, which
  defaults to the endpoint's origin when `baseUrl` is omitted. An invalid value throws a `TypeError`.
- `compression` sets the SDK's request-body compression: `'zstd'`, or `false` to send bodies
  uncompressed for a gateway that rejects them.
- `fetch` replaces the HTTP transport. Without it, `decisionEndpoint` requires a global `fetch`.

`Compression` and `Fetch` come from `@typesafe-ai/sdk`. An injected `client` cannot be combined with
any of these options or with `apiKey`, `baseUrl`, and `headers`; combining them throws a `TypeError`.

## Declared capabilities

| Field | Value |
| --- | --- |
| `questionSupport` | `choice`, `score`, `check`: native. `multi-label`: composed. |
| `mixedQuestions` | `true` |
| `limits` | `maxChoiceOptions: 255`, `maxRubricLevels: 10` |

## Model IDs

```ts
const JEV_LATEST = 'jev-latest'
const JEV_PREVIEW = 'jev-preview'
type KnownJevDecisionModelId = typeof JEV_LATEST | typeof JEV_PREVIEW
type JevDecisionModelId = ModelId<KnownJevDecisionModelId>
```

Known IDs provide autocomplete while other strings remain valid.

## Model listing

`listModels()` returns `{ data }` where each item has `id` and `name` set to the SDK model name, plus `description` and `type: 'decision'`. Failures throw `ModelListingError` with `provider: 'jev'`, except a caller abort, which rejects with an `AbortError`.

## Namespace

The `jev` namespace re-exports the same client, constants, and public types. It has no state of its own.

## Core decision API

Question helpers and operations are not exported from this package. Import `choice`, `multiLabel`, `score`, `check`, `decide`, `decideBatch`, the errors, and the types from `@anvia/core/decision` (also available from `@anvia/core`). See [Typed decisions](/sdk/decisions).
