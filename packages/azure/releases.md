# Releases

Reviewed source release: `1.1.1`. `@anvia/azure` graduated to v1 alongside the runtime packages; its release
history starts at `0.1.x`.

## Changes in 1.1.1

Reviewed `1.1.0` → `1.1.1` against SDK source on 2026-12-20. Dependency-only: follows `@anvia/openai` 1.6.0, which moves the `openai` SDK range to `^7.77.0` and adds `gpt-6.3-astra` to its model list. Azure's own adapter code is unchanged.

## Changes in 1.1.0

Reviewed `1.0.2` → `1.1.0` against SDK source on 2026-12-12. Added the callable providers `azure` and `createAzureOpenAI` while keeping `AzureOpenAIClient` and the namespace type exports. `azure(modelId)` reads `AZURE_OPENAI_ENDPOINT` (or `AZURE_OPENAI_BASE_URL`) and `AZURE_OPENAI_API_KEY` lazily; `createAzureOpenAI(options)` takes `endpoint` or `baseUrl`, `apiKey` or `azureADTokenProvider`, optional `headers` and `fetch`, or an injected OpenAI SDK client. Both default to the Responses API, and `.chat(...)` selects Chat Completions; `AzureOpenAIClient.completionModel()` still defaults to Chat Completions. Azure has no `.decision()` method. Depends on `@anvia/openai` 1.5.0. See [Get started](/packages/azure/get-started) and the [API reference](/packages/azure/api-reference).

## Changes in 1.0.2

Reviewed `1.0.1` → `1.0.2` against SDK source on 2026-12-12. Dependency-only: follows `@anvia/openai` 1.4.3, which moves the `openai` SDK range to `^7.72.0`. Azure's own adapter code is unchanged.

## Changes in 1.0.1

Reviewed `1.0.0` → `1.0.1` against SDK source on 2026-12-05. Dependency-only: depends on `@anvia/openai` 1.4.2, which tags Responses `text_delta` events with their output item and content index so text from separate messages stays in separate streamed parts. Azure's own adapter code is unchanged.

## Changes in 0.1.12

Reviewed `0.1.11` → `0.1.12` against SDK source on 2026-11-23. Followed the `@anvia/openai` 1.4.1 provider refactor and guards against non-object provider responses.

## Changes in 0.1.11

Reviewed `0.1.9` → `0.1.11` against SDK source on 2026-11-23. Refreshes runtime dependencies.

## Patch releases through 0.1.9

Reviewed `0.1.4` → `0.1.9` against SDK source on 2026-11-04. These releases track the OpenAI adapter's model listing, argument parsing, usage handling, and provider-switch fixes. Azure has no separate decision factory; use the documented Responses completion adapter.

## HTTPS requirement in 0.1.3

Reviewed `0.1.3` against SDK source on 2026-10-16. Both `endpoint` and `baseUrl` now require HTTPS for non-loopback hosts. Plain `http://` is allowed only for loopback development hosts (`localhost`, `127.0.0.1`, or `[::1]`). Other HTTP URLs throw a `TypeError` during construction, preventing credentials from being sent over cleartext to remote hosts. Existing HTTPS configurations and local emulator URLs such as `http://127.0.0.1:10000` keep working.

See the [0.1.3 source changelog](https://github.com/anvia-hq/anvia/blob/2322fcd9b00e4cb82166c7aca319454ee97abe4e/packages/provider-azure/CHANGELOG.md#013) and [upgrade guidance](/packages/azure/migration#upgrade-to-0-1-3).

## Changes through 0.1.1

Reviewed `0.1.0` → `0.1.1` against SDK source on 2026-10-15. Aligned the OpenAI dependency with the Decisions-capable release. Azure continues to expose its documented Responses completion adapter; this dependency update does not add an Azure decision factory.

See the [source changelog](https://github.com/anvia-hq/anvia/blob/065825350d1eacc0d03aa6c8c87f34c2786d3252/packages/provider-azure/CHANGELOG.md) for individual release entries. The reviewed version is a source baseline; consult npm for the currently published tag.

## Recent changes

| Version | Type | Summary |
| --- | --- | --- |
| `1.1.0` | Minor | Added callable provider factories `azure` and `createAzureOpenAI`, defaulting to the Responses API, with `AzureOpenAIClient` preserved. |
| `1.0.2` | Patch | Follows `@anvia/openai` 1.4.3, which updates the OpenAI SDK to `^7.72.0`; no Azure adapter changes. |
| `1.0.1` | Patch | Follows `@anvia/openai` 1.4.2, which tags Responses `text_delta` events with their output item and content index; no Azure adapter changes. |
| `0.1.12` | Patch | Followed the `@anvia/openai` 1.4.1 provider refactor and guards against non-object provider responses. |
| `0.1.3` | Patch | Require HTTPS for non-loopback `endpoint` and `baseUrl` values; retain HTTP support for loopback development hosts. |
| `0.1.0` | Minor | Added `AzureOpenAIClient` for Azure OpenAI and Foundry v1 endpoints with API-key or Microsoft Entra token authentication, injected SDK clients, and Azure provider identities. Moved Azure Responses function-name recovery and the opt-in Azure integration test into the package, and added explicit message types to Azure Responses requests for Foundry project endpoints. Built on `@anvia/openai` `1.2.0`. |

## Related changes

- `@anvia/openai` `1.2.0` added the `@anvia/openai/adapters` export with request-mapping and stream-normalization extension points, and kept OpenAI's own parser responsible for native events, including unnamed argument events without a synthesized name.
- `@anvia/openai` `1.1.5` supported Azure AI Foundry Responses streams that omit the function name from the terminal tool-argument event. Use `AzureOpenAIClient` when you need Azure event normalization.
- `@anvia/core` `1.7.1` retains final-only Responses reasoning in streams, including Azure Responses streams.

- [Full `@anvia/azure` changelog](https://github.com/anvia-hq/anvia/blob/main/packages/provider-azure/CHANGELOG.md)
- [OpenAI adapter changelog](https://github.com/anvia-hq/anvia/blob/main/packages/provider-openai/CHANGELOG.md)
- [Compatibility and versioning](/packages/compatibility-and-versioning)
- [API reference](/packages/azure/api-reference)
