# Releases

The reviewed source release is `@anvia/studio` **1.11.1**. The entries below summarize recent v1
changes and preserve notable v0 Studio milestones.

## Changes in 1.11.1

Reviewed `1.11.0` → `1.11.1` against SDK source on 2026-12-20. Dependency and provider-model refresh:
bumps `@anthropic-ai/sdk`, `@anthropic-ai/vertex-sdk`, `openai`, `@langfuse/otel`,
`@langfuse/tracing`, OpenTelemetry 0.303/3.2 packages for Lens, `marked`, `ws`,
`temporal-polyfill`, `@hono/node-server`, Studio's Radix UI packages, and `highlight.js` to their
latest compatible minor or patch releases, and updates `@anvia/react` to 1.6.1. `@anvia/openai` adds
`gpt-6.3-astra` with a 1M/128K context limit, and `@anvia/grok` adds `grok-imagine-image-2.0` and the
`GROK_IMAGINE_IMAGE_2_0` constant. No Studio API changed.

## Changes in 1.11.0

Reviewed `1.10.0` → `1.11.0` against SDK source on 2026-12-20. Part of the generative UI upgrade
(changeset 130b483): the Playground renders `compose_ui` tool calls with Studio layout overrides for
cards, metrics, and badges plus Studio-styled chart and table renderers, and reports composing,
error, and invalid states in place. Team runs support interactive JSON submission for
`tool-response` interactions: the team playground shows the tool call input and validates that the
submitted response is strict JSON before sending `{ type: 'tool-response', output }`. Studio updates
to `@anvia/client` 1.12.0, `@anvia/react` 1.6.0, `@anvia/graph` 1.3.0, and `@anvia/server` 1.5.1.
See [Capabilities](/packages/studio/capabilities) and [Generative UI](/sdk/tools/generative-ui).

## Changes in 1.10.0

Reviewed `1.9.1` → `1.10.0` against SDK source on 2026-12-12. SQLite storage now also runs on Bun. The built-in SQLite store behind `createSqliteSessionStore()` picks `bun:sqlite` when it runs under Bun and `node:sqlite` on Node.js, with no configuration, and no option is Bun-specific. It needs Bun 1.3.14 or newer, or on Node.js a release that provides `node:sqlite` without a flag (22.13 or newer on the 22 line, 23.4 or newer on the 23 line, or 24). Store options, the `anvia_studio_*` tables, and the store contracts are unchanged. The SDK's Bun compatibility suite covers the SQLite session store. This release also updates `@anvia/react` to 1.5.1, `@anvia/client` to 1.11.0, and `@anvia/server` to 1.5.1. See [Configuration](/packages/studio/configuration#stores).

## Changes in 1.9.1

Reviewed `1.9.0` → `1.9.1` against SDK source on 2026-12-12. Part of the SDK-wide dependency refresh of upstream runtime dependencies within their current major versions. Studio picks up patch releases of Radix, Tiptap, `marked`, `tailwind-merge`, `@fontsource-variable/*`, and TanStack Router, and moves to `@anvia/react` 1.5.1, `@anvia/client` 1.11.0, `@anvia/graph` 1.3.0, and `@anvia/server` 1.5.1. No Anvia API changed.

## Changes in 1.9.0

Reviewed `1.8.0` → `1.9.0` against SDK source on 2026-12-05. Studio renders generative-UI tool responses in the transcript, with a **Rendered**/**Raw** toggle on a tool entry that carries one. The rendered side comes from the `show_chart` and `show_table` tools of the `@anvia/extensions/tools/ui` toolkit built on Core 1.27.0's `@anvia/core/ui` primitives; the raw side keeps the recorded arguments and result. This release also updates `@anvia/react` to 1.5.0, `@anvia/client` to 1.11.0, `@anvia/graph` to 1.3.0, and `@anvia/server` to 1.5.1. See [Generative UI](/sdk/tools/generative-ui).

## Changes in 1.8.0

Reviewed `1.7.0` → `1.8.0` against SDK source on 2026-12-05. The Sandboxes page is a workbench: a file pane, a file preview, and a bottom dock for processes, logs, and ports. Directory listings now load without blanking the panel. Previews add syntax highlighting, rendered markdown, HTML and SVG, inline PDF, audio, and video, more image types, and text detection for files with unknown or missing extensions.

A sandbox view panel now names the view by its own label instead of "Browser". A sandbox whose daemon has not connected is reported as unavailable (HTTP 503) instead of an internal error, and the panel shows a "Sandbox not connected" message while it waits. Run failures no longer raise the global error banner; they appear once, in the transcript, as a readable heading and message instead of raw serialized JSON. See [Sandboxes](/studio/sandboxes).

## Changes in 1.7.0

Reviewed `1.6.1` → `1.7.0` against SDK source on 2026-12-05. The console is redesigned: a neutral, monochrome theme with fewer separators; a grouped, collapsible sidebar that lists only the features the runtime serves; a Cmd/Ctrl+K command palette for pages, agents, teams, and sessions; a new Home page at `/home`, which is now the default landing route, with recents, snapshot sparklines for sessions, runs, and tokens, runs by agent, and recent runs and sessions; a Chat toolbar holding the agent selector, the Sessions toggle, and New session; compact page toolbars; and hero empty states for Sessions and Traces. The same release refreshes the UI with Mynaui icons, groups assistant replies into one turn with tool calls inside, adds richer response metrics (usage, cache, and context detail), a not-found state for sessions that no longer exist, a cooler dark theme, a new favicon, and a type scale without arbitrary font sizes. Separate assistant text parts now appear as separate transcript entries instead of running together.

Pipelines gain typed input and per-stage history. `Pipeline.inputSchema` is exposed and kept through every derived stage, so Studio renders typed input fields from its JSON Schema instead of a raw JSON box; run `stage_started` and `stage_completed` events carry the stage `input` and `output`, and Studio persists a record per stage for each pipeline run (`StudioPipelineStageRunRecord`, `StudioPipelineRunRecord.stages`). Studio's run streams also report the underlying error name and message instead of a generic failure message, so provider and tool errors are visible while debugging. See [Pipeline runs, logs, and replay](/studio/pipelines/runs-logs-and-replay) and [the API reference](/packages/studio/api-reference).

## Changes in 1.6.1

Reviewed `1.6.0` → `1.6.1` against SDK source on 2026-12-05. A hardening release across security, streaming lifecycle, storage consistency, and UI concurrency:

- `GET /agents/:agentId/runtime` projects only safe model metadata, so a provider API key cannot leak; the server bind hostname defaults to `127.0.0.1`; IPv6 host validation is normalized; UI asset filenames are validated strictly against path traversal.
- Streaming run, pipeline, tool, and eval lifecycle leases are fixed, cancellation aborts the underlying agent stream, a concurrent run on the same session is rejected with `409 Conflict`, interaction agent ownership is validated, and sandbox view WebSocket and lease concurrency is hardened.
- SQLite store multi-step operations and migrations run in transactions, compaction revisions are monotonic, `(session_id, run_id)` and `(pipeline_id, run_id)` keys are composite, in-memory and SQLite store semantics match, and child trace observations survive a suspend.
- Playground streaming paint stalls and stale asynchronous UI races in Sessions, Teams, BrowserView, SchemaArgumentEditor, Pipelines, Traces, Tools, Sandboxes, Memory, and Knowledge are fixed, runtime errors surface in the UI shell, and dead internal modules are removed.

## Changes in 1.6.0

Reviewed `1.5.3` → `1.6.0` against SDK source on 2026-11-28. Studio discovers sandboxes from registered agents' sandbox and desktop tools, controlled by `autoDiscoverSandboxes` (default `true`). Explicit `sandboxes` registrations for the same provider and ID override discovered fields. A registration's optional `dispose` runs once during `shutdown()`; `@anvia/sandbox` 1.5.0 sets it only when you opt in with `disposeOnShutdown: true`. See [Sandboxes](/studio/sandboxes).

## Changes in 1.5.3

Reviewed `1.5.1` → `1.5.3` against SDK source on 2026-11-26. Context breakdowns show a `Skills` segment with its own theme color, and Studio updates to `@anvia/react` 1.4.0 and `@anvia/client` 1.10.0.

## Changes in 1.5.1

Reviewed `1.3.24` → `1.5.1` against SDK source on 2026-11-23. Bounds JSON request bodies at 10 MiB, shows context breakdowns and tool match scores, and refreshes dependencies.

## Changes through 1.3.24

Reviewed `1.3.14` → `1.3.24` against SDK source on 2026-11-04. Added Host/Origin validation with `allowedHosts` (1.3.19), remote sandbox desktop views and asynchronous view control (1.3.22), the suspended-run guard in Playground (1.3.21), and provider-switch filtering for remembered model controls (1.3.24). Dependency releases also align Client, Server, React, React UI, and Graph.

See the [source changelog](https://github.com/anvia-hq/anvia/blob/2c057cebff1c9f5e73269e4fab38a79065e7db11/packages/tool-studio/CHANGELOG.md) for individual release entries. The reviewed version is a source baseline; consult npm for the currently published tag.

| Version | Summary |
| --- | --- |
| `1.11.1` | Dependency and provider-model refresh, including Radix UI packages, `highlight.js`, and `@anvia/react` 1.6.1; adds `gpt-6.3-astra` to `@anvia/openai` and `grok-imagine-image-2.0` to `@anvia/grok`. No Studio API changes. |
| `1.11.0` | Rendered `compose_ui` tool calls in the Playground with Studio layout overrides and added interactive JSON submission for `tool-response` team interactions; updated Client, React, Graph, and Server. |
| `1.10.0` | Added Bun support to SQLite storage: `bun:sqlite` is selected automatically under Bun and `node:sqlite` on Node.js. Needs Bun 1.3.14 or newer or a Node.js release with unflagged `node:sqlite`. No store API or schema changes; updated React, Client, and Server. |
| `1.9.1` | Dependency refresh of UI dependencies; updated React, Client, Graph, and Server. No Anvia API changes. |
| `1.9.0` | Rendered generative-UI tool responses in the transcript with a **Rendered**/**Raw** toggle, using the `@anvia/extensions/tools/ui` toolkit and Core's `@anvia/core/ui` primitives; updated React, Client, Graph, and Server. |
| `1.8.0` | Rebuilt Sandboxes as a workbench with a files pane, richer previews, and a processes/logs/ports dock; named view panels by their own label; reported a sandbox without a connected daemon as HTTP 503 instead of an internal error; moved run failures into the transcript. |
| `1.7.0` | Redesigned the console: Home at `/home` as the landing route, a grouped collapsible sidebar limited to served features, a Cmd/Ctrl+K command palette, a Chat toolbar, richer response metrics, and separate transcript entries for separate text parts. Rendered typed pipeline input from `inputSchema` and persisted a record per pipeline stage. |
| `1.6.1` | Hardened security, streaming leases, storage consistency, and UI concurrency: safe model metadata projection in the runtime route, a `127.0.0.1` bind default, `409 Conflict` for concurrent session runs, transactional SQLite writes, composite run keys, and stale-async fixes across views. |
| `1.6.0` | Added automatic sandbox discovery from agent tools (`autoDiscoverSandboxes`) and opt-in sandbox disposal during `shutdown()` through a registration `dispose` function. |
| `1.5.3` | Added the `Skills` label and color to the context breakdown and updated Client and React. |
| `1.3.24` | Filtered replayed history when a conversation switches providers and kept only model controls the newly selected model offers, avoiding HTTP 400 responses. |
| `1.3.22` | Let a sandbox desktop view open its own connection through a tunnel instead of a published port, and allowed asynchronous view control operations. |
| `1.3.21` | Blocked composer submit, new chat, agent switch, and session load/delete while a run waits for an approval or question. |
| `1.3.19` | Rejected non-loopback `Host` and foreign `Origin` requests with 403; added `allowedHosts` for non-wildcard deployments and returned 400 for invalid knowledge cursors. |
| `1.3.5` | Dependency-only release updating Client, Server, React, and React UI. |
| `1.3.4` | Dependency-only release updating Client, Server, Graph, React, and React UI. |
| `1.3.3` | Dependency-only release updating Client, Server, Graph, React, and React UI. |
| `1.3.0` | Added `close()` to the SQLite session store (`SqliteSessionStoreHandle`), which releases the SQLite handle and reopens lazily; schema setup that fails after the database opens now closes the handle before rethrowing. |
| `1.2.4` | Kept playground selectors compact, limited response actions and metrics to final assistant responses, improved fallback metric alignment, and preserved a high-contrast logo tile in dark mode. Updated React UI, Client, Graph, and React dependencies. |
| `1.2.3` | Updated upstream runtime and schema dependencies and aligned Graph, React UI, Client, and React versions. |
| `1.2.2` | Stopped persisting stack traces in trace errors; stored and returned trace failures now contain only the error name and message. |
| `1.2.1` | Dependency-only release following Core, Client, Server, and graph package updates. |
| `1.2.0` | Added a team playground with live instance trees, coordinator follow-ups, member conversations and tool activity, inter-agent messages, and attributed approval and question controls. Registered AgentTeam targets with attributed JSONL team runs, coordinator steering, cancellation, and application-only interaction responses, emitting `agent_queued` events before instances acquire a concurrency slot. |
| `1.1.1` | Bumped upstream runtime dependencies, aligned zod to 4.5.4 across workspaces, and updated to Core, Graph, React, React UI, Client, and Server 1.1.1. |
| `1.0.15` | Updated to Core 1.0.10, Client 1.0.11, Graph 1.0.12, React 1.0.12, React UI 1.0.12, and Server 1.0.11. |
| `1.0.14` | Updated to React 1.0.11 and React UI 1.0.11 (graph-explorer primitives). |
| `1.0.13` | Updated to Client, React, React UI, and Server 1.0.10. |
| `1.0.6` | Updated Core, Graph, React, React UI, and Server dependencies through the 1.0.4–1.0.9 train (typed completion model controls, canonical-memory compaction, evals DX). |
| `1.0.4` | Added a searchable, expandable knowledge-graph explorer for registered Neo4j and Memgraph graphs. |
| `1.0.3` | Aligned Studio with the Anvia dark-first design system and added independent Messages/Response, Structure, Raw, JSON, and searchable metadata-table trace payload views. |
| `1.0.2` | Added explicit cancelled-run reporting and graceful draining of active Agent and Pipeline runs before observability providers shut down. |
| `1.0.1` | Refreshed supported upstream SDK and runtime dependencies. |
| `1.0.0` | Adopted linked interaction phases and continuation storage, replaced automatic sandbox discovery with explicit inspectors, and added authorized noVNC browser views with coordinated human-control leases. Added token-count detail to memory-compaction session logs. |
| `1.0.0-rc.9` | Synchronized Studio with the Anvia 1.0 release-candidate train. |
| `0.7.54` | Updated React, Server, and React UI dependencies for Core `0.26.0` compatibility. |
| `0.7.53` | Published updated upstream runtime dependencies. |
| `0.7.52` | Adopted richer evaluation result, totals, usage/cost, negative-control, and optional Lens environment handling. |
| `0.7.49` | Adopted model-aware context usage across the Studio client stack. |
| `0.7.38` | Preserved authoritative usage on failed runs and child-agent failures in Studio traces. |
| `0.7.37` | Adopted lifecycle-driven transcript smoothing and stable-block Markdown. |
| `0.7.36` | Added automatic transient completion retries for buffered and pre-output streaming runs. |
| `0.7.35` | Added durable per-generation provider/model/token metrics and memory-adapter conversation inspection. |
| `0.7.34` | Added read-only sandbox inspection, managed `serve()` cleanup, cancellable streams, partial transcript persistence, and cancelled human-input states. |
| `0.7.29` | Preserved strict JSON message metadata in SQLite session storage. |
| `0.7.16` | Redesigned Knowledge, Memory, and Status; added MCP origin and direct MCP tool execution; accepted shared UI-style requests. |
| `0.6.0` | Added multi-provider model selection and multimodal attachments. |
| `0.5.9` | Made in-memory storage the default and preserved agent-owned memory stores. |

## Upgrade checks

- Check Studio's declared Core, Graph, Server, React, and React UI dependency ranges; these packages
  release independently.
- Back up local SQLite files before a version change when their data matters.
- Re-test custom stores against current public store contracts. Saved pipeline runs now carry an
  optional `stages` array; records written before 1.7.0 simply have none.
- Review route and UI-option behavior when embedding Studio in another server. The console entry is
  `/home`; `ui.path` remains the compatibility redirect and asset prefix, not a router base.
- Confirm the intended bind address after 1.6.1: the server hostname now defaults to `127.0.0.1`.
- Re-test approval and question interactions, linked phase history, graceful cancellation, model
  policy, graph registrations, sandbox registrations, browser-view authorization, and custom client
  scripts.

Read the complete [Studio changelog](https://github.com/anvia-hq/anvia/blob/main/packages/tool-studio/CHANGELOG.md).
