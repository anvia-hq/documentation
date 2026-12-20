# Releases

Reviewed source release: `1.3.4`. The entries below summarize recent v1 changes and preserve notable
v0 history.

Prompt retrieval/compilation is already included in this reviewed source baseline. The published 1.2.5 artifact was independently checked for `promptClient()` on 2026-11-23; that does not change the inventory revision or establish the first supporting published version. Server features use the separate [Lens server review](/lens/#reviewed-baselines), with deployment guidance checked at v0.20.1.

## Changes in 1.3.4

Reviewed `1.3.3` → `1.3.4` against SDK source on 2026-12-20. Dependency-only: moves the OTLP exporters to `0.303.x` and `@opentelemetry/resources`, `sdk-logs`, and `sdk-trace` to `3.2.x` as part of the SDK-wide dependency refresh. No Anvia API changed.

## Changes in 1.3.3

Reviewed `1.3.2` → `1.3.3` against SDK source on 2026-12-12. Part of the SDK-wide dependency refresh of upstream runtime dependencies within their current major versions. Lens moves the OTLP exporters to `0.302.x` and `@opentelemetry/resources`, `sdk-logs`, and `sdk-trace` to `3.1.2`, and picks up `@anvia/otel` 1.4.2. No Anvia API changed.

## Changes in 1.3.2

Reviewed `1.3.1` → `1.3.2` against SDK source on 2026-11-23. Inherits the new evaluation reporter fields from `@anvia/otel`; `LensDatasetItem` accepts optional `tags` and types `metadata` as `JsonObject`, so dataset items pass straight into `runEvalSuite`.

## Changes in 1.3.1

Reviewed `1.2.4` → `1.3.1` against SDK source on 2026-11-23. Upgrades OpenTelemetry to 3.x and refreshes transitive dependencies.

## Changes through 1.2.3

Reviewed `1.2.0` → `1.2.3` against SDK source on 2026-10-15. Refreshed package guidance and aligned OpenTelemetry dependencies. Parentless durable roots now finish correctly in Lens, and `LensClient` installs `createAnviaIdGenerator()` automatically. See [Durable tracing](/packages/durable/tracing).

See the [source changelog](https://github.com/anvia-hq/anvia/blob/2322fcd9b00e4cb82166c7aca319454ee97abe4e/packages/observability-lens/CHANGELOG.md) for individual release entries. The reviewed version is a source baseline; consult npm for the currently published tag.

## Notable history

| Version | Change |
| --- | --- |
| `1.2.0` | Applied client capture policy and per-reporter overrides to evaluation payloads, enforced bounded payload serialization, and validated Lens base URLs eagerly. Added error and metadata redaction surfaces through OpenTelemetry and centralized PII redaction in `@anvia/core/redaction`. |
| `1.1.3` | Updated to the shared Core 1.1.3 and OpenTelemetry 1.1.3 contracts. |
| `1.1.2` | Updated to the shared Core 1.1.2 and OpenTelemetry 1.1.2 contracts. |
| `1.1.1` | Bumped upstream runtime dependencies, aligned zod to 4.5.4 across workspaces, and updated to the shared Core and OpenTelemetry 1.1.1 contracts. |
| `1.0.11` | Updated to the shared Core 1.0.10 and OpenTelemetry 1.0.11 contracts. |
| `1.0.10` | Added typed completion model controls with provider-neutral reasoning effort support, Agent defaults, per-run overrides, Studio selectors and persistence, and normalized observability attributes. |
| `1.0.9` | Updated to the shared Core 1.0.8 and OpenTelemetry 1.0.9 contracts. |
| `1.0.8` | Updated to the shared Core 1.0.7 and OpenTelemetry 1.0.8 contracts. |
| `1.0.7` | Updated to the shared Core 1.0.6 and OpenTelemetry 1.0.7 contracts. |
| `1.0.6` | Added trace-correlated runtime scoring with explicit end-user feedback provenance, exposed through both the OpenTelemetry scorer and `LensClient.score()`. |
| `1.0.5` | Updated to the shared Core 1.0.5 and OpenTelemetry 1.0.5 contracts. |
| `1.0.4` | Added constructor-level named Pipeline observability with run and stage lifecycles, primary trace results, automatic parent propagation into Agent stages, and OpenTelemetry and Lens Pipeline observers exporting nested spans. |
| `1.0.3` | Updated to the shared Core and OpenTelemetry 1.0.3 contracts. |
| `1.0.2` | Adopted explicit cancelled-run reporting from Core and OpenTelemetry. |
| `1.0.1` | Refreshed supported upstream dependencies. |
| `0.5.2` | Updated to the OpenTelemetry adapter that captures request instructions in full generation inputs. |
| `0.5.0` | Added richer evaluation results, optional environment setup, bundled eval integration, and run-end flushing. |
| `0.4.0` | Added authenticated reads for immutable managed-dataset versions with automatic pagination. |
| `0.3.0` | Added opt-in evaluation case payload capture with inherited redaction and size limits. |
| `0.2.0` | Added evaluation run identity and lifecycle reporting. |
| `0.1.0` | Introduced native Lens tracing and correlated evaluation reporting. |

Install versions compatible with the declared `@anvia/core` and `@anvia/otel` dependency ranges.

Read the [complete source changelog](https://github.com/anvia-hq/anvia/blob/main/packages/observability-lens/CHANGELOG.md) for every release.
