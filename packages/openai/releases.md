# Releases

Reviewed source release: `1.6.0`. The entries below summarize the 1.x line and preserve notable v0 history.

## Changes in 1.6.0

Reviewed `1.5.0` → `1.6.0` against SDK source on 2026-12-20. Added `gpt-6.3-astra` to the known completion model IDs with a 1M context window and 128K output limit; reasoning-effort controls apply through the existing `gpt-6*` handling (`low`, `medium`, `high`, `xhigh`, and `max`, defaulting to `medium`). Refreshed dependencies, including the `openai` SDK range `^7.72.0` → `^7.77.0`. See [Models and media](/packages/openai/models-and-media) and [Capabilities](/packages/openai/capabilities).

## Changes in 1.5.0

Reviewed `1.4.3` → `1.5.0` against SDK source on 2026-12-12. Added callable provider factories while keeping `OpenAIClient` and the `openai` namespace exports. `openai(modelId)` is the default provider backed by `OPENAI_API_KEY` and optional `OPENAI_BASE_URL`; `createOpenAI(options)` takes explicit credentials or an injected OpenAI SDK client; `createOpenAICompatible(options)` targets OpenRouter, Ollama, LM Studio, and similar endpoints with a telemetry `name`, optional API key, free-form model IDs, and per-model or default capability overrides. `openai(...)` and `createOpenAI()(...)` default to the Responses API, while `OpenAIClient.completionModel()` and `createOpenAICompatible()` still default to Chat Completions. `OpenAIClient` also accepts a custom `fetch`. See [Get started](/packages/openai/get-started), [Compatible endpoints](/packages/openai/compatible-endpoints), and the [API reference](/packages/openai/api-reference).

## Changes in 1.4.3

Reviewed `1.4.2` → `1.4.3` against SDK source on 2026-12-12. Dependency-only: the `openai` SDK range moves to `^7.62.0` → `^7.72.0`. No adapter code changed.

## Changes in 1.4.2

Reviewed `1.4.1` → `1.4.2` against SDK source on 2026-12-05. Streamed Responses text deltas now carry an id built from the event's output item and content index (`${item_id}:${content_index}`, or the item id alone when the event has no numeric `content_index`), so text from separate messages in one response stays in separate streamed parts instead of being validated as one. See [event types](/sdk/streaming/event-types#completion-events).

## Changes in 1.4.1

Reviewed `1.4.0` → `1.4.1` against SDK source on 2026-11-23. Moved shared provider utilities to the internal `@anvia/core/internal/provider` subpath, split monolithic completion and decision modules, and guards against non-object provider responses in the embedding, image, and transcription adapters.

## Changes in 1.4.0

Reviewed `1.3.7` → `1.4.0` against SDK source on 2026-11-23. Aligns model IDs, context limits, and reasoning controls with the current OpenAI line, and refreshes dependencies.

## Changes through 1.3.7

Reviewed `1.3.1` → `1.3.7` against SDK source on 2026-11-04. Accepted repeated Chat Completions usage snapshots, preserved advertised model `pricing` alongside `reasoning`, treated blank tool-call arguments as `{}`, and filtered replayed history when a conversation switches providers. See [model listing](/sdk/providers/openai/model-listing#read-advertised-metadata) and [provider switching](/sdk/providers/openai#continue-a-conversation-across-providers).

Reviewed `1.2.0` → `1.3.0` against SDK source on 2026-10-15. Added `OpenAIClient.decisionModel()`, `GPT_6_LUNA`, decision model types, native choice/score/check mappings, composed multi-label checks, and typed refusal handling. Requires OpenAI SDK 7.30.0 or newer. See [OpenAI decisions](/packages/openai/decisions).

See the [source changelog](https://github.com/anvia-hq/anvia/blob/2c057cebff1c9f5e73269e4fab38a79065e7db11/packages/provider-openai/CHANGELOG.md) for individual release entries. The reviewed version is a source baseline; consult npm for the currently published tag.

## Recent changes

| Version | Type | Summary |
| --- | --- | --- |
| `1.6.0` | Minor | Added the `gpt-6.3-astra` known completion model with a 1M context window and 128K output limit, using the existing `gpt-6*` reasoning-effort controls, and updated the OpenAI SDK dependency to `^7.77.0`. |
| `1.5.0` | Minor | Added callable provider factories `openai`, `createOpenAI`, and `createOpenAICompatible`, defaulting the OpenAI providers to the Responses API, with `OpenAIClient` and namespace exports preserved and a custom `fetch` accepted by `OpenAIClient`. |
| `1.4.3` | Patch | Updated upstream runtime dependencies within their current majors, including the OpenAI SDK to `^7.72.0`. |
| `1.4.2` | Patch | Tagged Responses API `text_delta` events with their output item and content index so text from separate messages in one response stays in separate parts. |
| `1.4.1` | Patch | Moved shared provider utilities to the internal `@anvia/core/internal/provider` subpath, split monolithic completion and decision modules, and guards against non-object provider responses in the embedding, image, and transcription adapters. |
| `1.3.7` | Patch | Fixed continuation after a provider switch by replaying only provider-valid history; omitted foreign reasoning, thought signatures, and tool-call IDs where the target provider rejects them. |
| `1.3.5` | Patch | Preserved advertised `pricing` metadata in model listings and carried settled durable history across started failed or cancelled runs. |
| `1.3.4` | Patch | Exposed advertised `supportedParameters` and provider-specific `reasoning` metadata in model listings. |
| `1.3.3` | Patch | Accepted repeated Chat Completions usage snapshots, using the latest reported usage and emitting one final event. |
| `1.3.2` | Patch | Treated empty or whitespace-only tool-call arguments as `{}` for OpenAI-compatible backends. |
| `1.2.0` | Minor | Added the `@anvia/openai/adapters` export with the reusable Responses model, request-mapping and stream-normalization extension points, for the new `@anvia/azure` package. Moved Azure Responses function-name recovery out of the OpenAI parser into `@anvia/azure`; OpenAI's parser keeps native events, including unnamed argument events without synthesizing a name, and completed tool calls stay validated. Existing `OpenAIClient` custom endpoints remain supported. |
| `1.1.8` | Patch | Refreshed package README and usage guides. |
| `1.1.7` | Patch | Updated the OpenAI SDK to `^7.23.0`. |
| `1.1.6` | Patch | Updated upstream runtime dependencies, including the OpenAI SDK `7.18.0`. |
| `1.1.5` | Patch | Supported Azure AI Foundry Responses streams that omit the function name from the terminal tool-argument event. |
| `1.1.4` | Patch | Updated upstream runtime and schema dependencies across the workspace. |
| `1.1.3` | Patch | Declared compatible workspace peer ranges so additive internal dependency releases do not force major releases of dependents. |
| `1.1.2` | Patch | completionModel() api now optional, defaulting to Chat Completions; gpt-6-astra added to the known model list (Grok provider tools stay Responses-only). |
| `1.1.1` | Patch | Bumped upstream runtime dependencies to their latest versions, aligned zod to `4.5.4` across all packages and workspaces, and updated the Core dependency to `1.1.1`. |
| `1.0.10` | Patch | Updated the Core dependency to `1.0.10`. |
| `1.0.9` | Patch | Added typed completion model controls with provider-neutral reasoning effort support, Agent defaults, per-run overrides, Studio selectors and persistence, and normalized observability attributes. |
| `1.0.8` | Patch | Updated the Core dependency to `1.0.8`. |
| `1.0.7` | Patch | Updated the Core dependency to `1.0.7`. |
| `1.0.6` | Patch | Updated the Core dependency to `1.0.6`. |
| `1.0.5` | Patch | Declared and verified Bun 1.3.14 runtime compatibility across the OpenAI SDK transport and media paths, and stabilized structured tool-output branding across Core module instances. |
| `1.0.4` | Patch | Updated the Core dependency to `1.0.4`. |
| `1.0.3` | Patch | Updated the Core dependency to `1.0.3`. |
| `1.0.2` | Patch | Updated the Core dependency to `1.0.2`. |
| `1.0.1` | Patch | Refreshed upstream SDK and runtime dependencies to their latest supported releases. |
| `1.0.0` | Major | Prepared the synchronized Anvia 1.0 release train. |
| `0.5.1` | Patch | Published updated upstream runtime dependencies. |
| `0.5.0` | Minor | Added model-aware context limits and provider-reported active context usage across normalized completion results and streams. |
| `0.4.1` | Patch | Improved complete-input tracing, safe/full capture behavior, prompt metadata, usage normalization, and observability integration. |
| `0.4.0` | Minor | Added provider-executed tool contracts and normalized provider tool/citation events used by compatible Responses integrations. |

## Compatibility and correctness milestones

The `0.3.x` series contains several behaviorally important hardening changes:

- `0.3.25` emitted public streaming tool-call deltas by default.
- `0.3.23` stabilized compatible-provider reasoning stream identity.
- `0.3.22` retained authoritative usage on failed Responses streams when supplied.
- `0.3.21` rejected invalid streaming tool indices and incomplete terminal tool metadata.
- `0.3.20` rejected malformed JSON tool arguments.
- `0.3.16` preserved refusal text and terminal Responses failure states.
- `0.3.15` introduced autocomplete-friendly model name types while keeping custom IDs.
- `0.3.12` moved Core to a peer dependency to avoid duplicate private-type incompatibilities.
- `0.3.4` hardened embedding and image response validation.

These summaries are selective. Review the complete source history before upgrading across several versions.

- [Full `@anvia/openai` changelog](https://github.com/anvia-hq/anvia/blob/main/packages/provider-openai/CHANGELOG.md)
- [Compatibility and versioning](/packages/compatibility-and-versioning)
- [API reference](/packages/openai/api-reference)
- [`@anvia/azure`](/packages/azure) for Azure OpenAI and Foundry
