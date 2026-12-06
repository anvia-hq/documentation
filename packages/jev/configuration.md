# Configuration

## Client options

```ts
const jev = new JevClient({
  apiKey: process.env.TYPESAFE_API_KEY,
  baseUrl: 'https://your-typesafe-compatible-endpoint.example',
  headers: { 'X-Application': 'catalog' },
})
```

| Option | Purpose |
| --- | --- |
| `apiKey` | Authenticates the managed SDK client. Falls back to `TYPESAFE_API_KEY`; a blank key is rejected. |
| `baseUrl` | Overrides the SDK base URL. |
| `decisionEndpoint` | Sends the decision request to this URL instead of the SDK's `/v1/systemone` path. Must be an `http` or `https` URL. |
| `headers` | Default request headers. |
| `compression` | Request-body compression: `'zstd'`, or `false` for uncompressed bodies. Unset means the SDK default. |
| `fetch` | Custom transport for every SDK request, including the redirected decision call. |
| `client` | Reuses an initialized `TypeSafeClient`. |

Managed options and `client` injection are mutually exclusive, and combining them throws a
`TypeError`. The injected form accepts none of `apiKey`, `baseUrl`, `decisionEndpoint`, `headers`,
`compression`, or `fetch`.

## Use a gateway such as OpenRouter

`decisionEndpoint` and `compression` exist for gateways that speak the TypeSafe decision API at a
different path or reject compressed request bodies. Add `fetch` when the gateway also needs a custom
transport:

```ts
const jev = new JevClient({
  apiKey: process.env.OPENROUTER_API_KEY,
  baseUrl: 'https://openrouter.ai/api/',
  decisionEndpoint: 'https://openrouter.ai/api/alpha/decisions',
  compression: false,
  fetch: (input, init) => globalThis.fetch(input, init),
})
```

Decisions go to `decisionEndpoint`; everything else, including `listModels()`, keeps using
`baseUrl`. When you omit `baseUrl`, the SDK base URL becomes `decisionEndpoint`'s origin. The
redirect matches the SDK's decision POST exactly, so any other request keeps its own URL. An invalid
value throws a `TypeError` rather than failing at request time.

`compression` is passed through to the SDK: `'zstd'` requires a runtime with zstd (Node.js 22.15 or
newer) and throws otherwise, while `false` sends every body uncompressed. Bodies under 1 KiB are
always sent uncompressed.

## Inject the official client

```ts
import { TypeSafeClient } from '@typesafe-ai/sdk'

const sdk = new TypeSafeClient({ apiKey: process.env.TYPESAFE_API_KEY! })
const jev = new JevClient({ client: sdk })
```

Use injection when native TypeSafe APIs and Anvia decisions should share credentials and transport settings. Managed clients disable SDK logging; injected clients retain their logging configuration.

## Retries

The adapter disables SDK retries on every call, for managed and injected clients. Use `decide({ retries })` or `decideBatch({ retries })` so Core's retry policy is the only layer.

## Model selection

```ts
const model = jev.decisionModel({ modelId: JEV_LATEST })
```

`modelId` is required and must be a non-empty string. `JEV_LATEST` is `'jev-latest'`; other IDs remain valid.

## Provider options

`providerOptions` on a decision request forwards extra JSON body fields. The adapter preserves `model`, `state`, and `questions`, so they cannot be replaced.

## Runtime

The package is ESM, ships declarations, and depends on `@typesafe-ai/sdk`, which requires Node.js 20 or newer. The root export declares both `import` and `default` conditions, so `require(esm)` and CommonJS loaders such as `drizzle-kit` resolve the entrypoint. Keep it server-side. Install a version of `@anvia/core` allowed by its peer range.
