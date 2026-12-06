# Releases

Reviewed source release: `1.1.0` (2026-12-05). `@anvia/jev` graduated to v1 alongside the runtime
packages; the first functional release was `0.3.1`.

## Changes in 1.1.0

Reviewed `1.0.0` → `1.1.0` against SDK source on 2026-12-05. Fixes runtime and gateway compatibility:

- `JevClientOptions` accepts `decisionEndpoint`, `compression`, and `fetch`. `decisionEndpoint` sends
  the SDK's decision POST to a custom `http`/`https` URL, which is how a gateway such as OpenRouter
  receives decisions; `compression: false` sends request bodies uncompressed when a gateway rejects
  zstd; `fetch` replaces the transport. All three are managed options, so they cannot be combined
  with an injected `client`. See [Configuration](/packages/jev/configuration#client-options).
- The package root declares a `default` export condition beside `import`, so `require(esm)` and
  CommonJS loaders such as `drizzle-kit` resolve its entrypoint. The same change shipped in
  `@anvia/core`, `@anvia/durable`, and `@anvia/neo4j`.

## Changes in 1.0.0

Version-only release: `@anvia/jev` moved to v1 with the runtime packages and the changelog records no
adapter changes.

## Changes in 0.3.1

Reviewed `0.3.0` → `0.3.1` against SDK source on 2026-11-23. Split the decision modules and moved shared helpers to the internal `@anvia/core/internal/provider` subpath.

## Changes in 0.3.0

Reviewed `0.2.0` → `0.3.0` against SDK source on 2026-11-23. Aligns model IDs (including `JEV_PREVIEW`), context limits, and reasoning controls.

## Recent changes

| Version | Type | Summary |
| --- | --- | --- |
| `1.1.0` | Minor | Added `decisionEndpoint`, `compression`, and `fetch` to `JevClientOptions` for custom gateways, and a `default` export condition so CJS and `require(esm)` loaders resolve the entrypoint. |
| `1.0.0` | Major | Version-only release alongside the runtime packages. |
| `0.3.1` | Patch | Split the decision modules and moved shared helpers to the internal `@anvia/core/internal/provider` subpath. |
| `0.2.0` | Minor | Added `@anvia/jev` on TypeSafe's official SDK, with mixed questions, multi-label composition, normalized usage, raw responses, model listing, and injected clients. Score responses validate the returned legend against the sent rubric criteria before normalization. Introduced provider-neutral typed decisions in `@anvia/core/decision` (choice, multiple labels, rubric scores, boolean probabilities, validated execution, and ordered batches with retries and cancellation), exported from the Core root as well. |

A `0.0.0-bootstrap.0` placeholder was published once to the `bootstrap` tag to establish the package on npm. It contains no adapter and should not be used in applications.

- [Full `@anvia/jev` changelog](https://github.com/anvia-hq/anvia/blob/a778f7f44bef2474d13c2ee227f44301471fa5d4/packages/provider-jev/CHANGELOG.md)
- [Compatibility and versioning](/packages/compatibility-and-versioning)
- [API reference](/packages/jev/api-reference)
- [Typed decisions guide](/sdk/decisions)
