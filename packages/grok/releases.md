# Releases

Reviewed source release: `1.4.0`. The entries below summarize the 1.0 line and preserve notable v0 history.

## Changes in 1.4.0

Reviewed `1.3.0` → `1.4.0` against SDK source on 2026-12-20. Added `grok-imagine-image-2.0` to the known image-generation model IDs and exported the `GROK_IMAGINE_IMAGE_2_0` constant. Refreshed dependencies: the `openai` SDK moves to `^7.77.0` and `@anvia/openai` to `1.6.0`. No other adapter behavior changed. See [Models and media](/packages/grok/models-and-media) and the [API reference](/packages/grok/api-reference).

## Changes in 1.3.0

Reviewed `1.2.3` → `1.3.0` against SDK source on 2026-12-12. Adds callable provider factories: `grok(modelId, options?)` reads `XAI_API_KEY` and optional `XAI_BASE_URL` lazily, defaults to the Responses API, and also offers `grok.chat()`, `grok.responses()`, `grok.image()`, `grok.speech()`, `grok.transcription()`, `grok.listModels()`, and `grok.tools`; `createGrok({ apiKey?, baseUrl?, headers?, fetch? })` or `createGrok({ client, http })` builds a provider with explicit configuration. `GrokClient` and the `grok` namespace types are unchanged and remain supported; `GrokClient.completionModel()` still defaults to Chat Completions. Depends on `@anvia/openai` 1.5.0. See [Get started](/packages/grok/get-started).

## Changes in 1.2.3

Reviewed `1.2.2` → `1.2.3` against SDK source on 2026-12-12. Dependency-only: the `openai` SDK moves to 7.72 and `@anvia/openai` to 1.4.3. Grok's own adapters are unchanged.

## Changes in 1.2.2

Reviewed `1.2.1` → `1.2.2` against SDK source on 2026-12-05. Dependency-only: depends on `@anvia/openai` 1.4.2, which tags Responses `text_delta` events with their output item and content index. Grok's own adapters are unchanged.

## Changes in 1.2.1

Reviewed `1.2.0` → `1.2.1` against SDK source on 2026-11-23. Extracted model listing and unified controls, and now shares provider helpers through `@anvia/core/internal/provider`; depends on `@anvia/openai` 1.4.1.

## Changes in 1.2.0

Reviewed `1.1.11` → `1.2.0` against SDK source on 2026-11-23. Aligns model IDs and controls (including Grok 4.7), guards remote MCP URLs, and refreshes dependencies.

## Changes through 1.1.10

Reviewed `1.1.9` → `1.1.10` against SDK source on 2026-10-15. Aligned the OpenAI dependency with its Decisions-capable release. Grok retains its documented completion API; use the OpenAI package for OpenAI Decisions.

See the [source changelog](https://github.com/anvia-hq/anvia/blob/2c057cebff1c9f5e73269e4fab38a79065e7db11/packages/provider-grok/CHANGELOG.md) for individual release entries. The reviewed version is a source baseline; consult npm for the currently published tag.

## Recent changes

| Version | Type | Summary |
| --- | --- | --- |
| `1.4.0` | Minor | Added `grok-imagine-image-2.0` and the `GROK_IMAGINE_IMAGE_2_0` constant, updated the OpenAI SDK dependency to `^7.77.0`, and updated `@anvia/openai` to `1.6.0`. |
| `1.3.0` | Minor | Added the callable `grok` provider, which defaults to the Responses API and exposes `chat()`, `responses()`, `image()`, `speech()`, `transcription()`, `listModels()`, and `tools`, plus `createGrok`; `GrokClient` still defaults to Chat Completions. |
| `1.2.3` | Patch | Updated the `openai` SDK to 7.72 and `@anvia/openai` to 1.4.3; no Grok adapter changes. |
| `1.2.2` | Patch | Follows `@anvia/openai` 1.4.2, which tags Responses `text_delta` events with their output item and content index; no Grok adapter changes. |
| `1.2.1` | Patch | Extracted model listing and unified controls, and now shares provider helpers through `@anvia/core/internal/provider`; depends on `@anvia/openai` 1.4.1. |
| `1.2.0` | Minor | Aligned model IDs and controls (including Grok 4.7), guarded remote MCP URLs, and refreshed dependencies. |
| `1.1.9` | Patch | Updated to OpenAI adapter `1.2.0`, which adds the `@anvia/openai/adapters` export. |
| `1.1.8` | Patch | Refreshed package README and usage guides. |
| `1.1.7` | Patch | Updated the OpenAI SDK to `^7.23.0`. |
| `1.1.6` | Patch | Updated upstream runtime dependencies, including the OpenAI SDK `7.18.0`. |
| `1.1.5` | Patch | Updated to OpenAI adapter `1.1.5`, including the Azure AI Foundry terminal tool-argument stream fix. |
| `1.1.4` | Patch | Updated upstream runtime and schema dependencies and aligned the OpenAI adapter dependency. |
| `1.1.3` | Patch | Declared compatible workspace peer ranges so additive internal dependency releases do not force major releases of dependents. |
| `1.1.2` | Patch | completionModel() api now optional, defaulting to Chat Completions; gpt-6-astra added to the known model list (Grok provider tools stay Responses-only). |
| `1.1.1` | Patch | Bumped upstream runtime dependencies to their latest versions, aligned zod to `4.5.4` across all packages and workspaces, and updated Core and OpenAI adapter dependencies to `1.1.1`. |
| `1.0.10` | Patch | Updated Core and OpenAI adapter dependencies to `1.0.10`. |
| `1.0.9` | Patch | Added typed completion model controls with provider-neutral reasoning effort support, Agent defaults, per-run overrides, Studio selectors and persistence, and normalized observability attributes. |
| `1.0.8` | Patch | Updated Core and OpenAI adapter dependencies to `1.0.8`. |
| `1.0.7` | Patch | Updated Core and OpenAI adapter dependencies to `1.0.7`. |
| `1.0.6` | Patch | Updated Core and OpenAI adapter dependencies to `1.0.6`. |
| `1.0.5` | Patch | Updated Core and OpenAI adapter dependencies to `1.0.5`. |
| `1.0.4` | Patch | Updated Core and OpenAI adapter dependencies to `1.0.4`. |
| `1.0.3` | Patch | Updated Core and OpenAI adapter dependencies to `1.0.3`. |
| `1.0.2` | Patch | Updated Core and OpenAI adapter dependencies to `1.0.2`. |
| `1.0.1` | Patch | Refreshed upstream SDK and runtime dependencies to their latest supported releases and updated the OpenAI adapter to `1.0.1`. |
| `1.0.0` | Major | Prepared the synchronized Anvia 1.0 release train. |
| `0.4.1` | Patch | Published updated upstream dependencies, including `@anvia/openai`. |
| `0.4.0` | Minor | Added model-aware context limits and provider-reported active context usage. |
| `0.3.1` | Patch | Improved tracing capture and usage normalization through the provider stack. |
| `0.3.0` | Minor | Added provider tools, normalized sources, batch TTS/STT, Grok 4.5 defaults, and documented image-ratio behavior. |
| `0.2.0` | Minor | Introduced the first-class Grok package for completion, image generation, and model listing. |

Many `0.2.x` patch releases track fixes inherited from the delegated OpenAI-compatible adapter, including streaming tools, reasoning history, usage on failures, and provider dependency updates. Check both changelogs when diagnosing compatibility behavior.

- [Full `@anvia/grok` changelog](https://github.com/anvia-hq/anvia/blob/main/packages/provider-grok/CHANGELOG.md)
- [OpenAI adapter changelog](https://github.com/anvia-hq/anvia/blob/main/packages/provider-openai/CHANGELOG.md)
- [Compatibility and versioning](/packages/compatibility-and-versioning)
- [API reference](/packages/grok/api-reference)
