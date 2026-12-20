# Capabilities

Studio discovers its surfaces from registered targets and configured stores.

| Surface | Package behavior |
| --- | --- |
| Home | Lands the console on `/home` with recents, snapshot sparklines for sessions, runs, and tokens, runs by agent, and the latest runs and sessions |
| Chat | Runs real agents at `/playground`, with a toolbar for the agent selector, the Sessions toggle, and New session; streams JSONL events, stores transcripts, supports cancel, approvals, questions, attachments, and model selection; renders `show_chart`, `show_table`, and `compose_ui` tool calls with Studio styling and layout overrides |
| Agents | Reports identity, model, tools, context, memory, middleware, lifecycle configuration, limits, and runtime metadata |
| Tools | Shows schemas and metadata and can invoke registered tools directly |
| MCP | Shows server/tool origin and can invoke MCP-backed tools |
| Pipelines | Exposes graphs, typed input rendered from the pipeline's derived JSON Schema, runs, logs, stored history with a record per stage, and replay |
| Graphs | Exposes bounded overviews, type filters, public node details, search, and neighborhood expansion for registered `GraphExplorer` instances |
| Sessions | Creates, lists, updates, loads, and deletes Studio chat sessions |
| Traces | Records local run/generation/tool trees with status, timing, usage, and request context |
| Knowledge | Inspects static context, dynamic context, dynamic tools, and retrieval evidence |
| Memory | Uses an agent's read-only `MemoryInspector` when available, otherwise Studio session storage |
| Sandboxes | Discovers sandboxes attached to agent sandbox tools, accepts explicit registrations, and exposes a read-only workbench with files, previews, ports, processes, and bounded logs |
| Team runs | Serves registered AgentTeam definitions with attributed JSONL run streams, steering, cancellation, and application-only interaction responses, including approval, question, and interactive JSON `tool-response` submission in the team playground |
| Status | Reports enabled capabilities, stores, registered targets, and available record counts |
| Evaluations | Registers typed suites and exposes evaluation configuration/run HTTP routes |

## Navigation

The console opens on Home. Its sidebar is grouped and collapsible: Home, Chat, and Pipelines come
first as the main section, then **Build** (Agents, Tools, MCPs, Sandboxes), **Observability**
(Sessions, Traces, Status), and **Knowledge** (the Knowledge inspector tabs, Memory, Graphs). Only
served destinations are listed: when the registered runtime does not serve a capability, that entry is
left out of the navigation instead of opening an empty page, and the Home counters and command palette
follow the same rule. Registering more targets, stores, or sandbox inspectors adds those destinations
back.

Press **Cmd+K** on macOS or **Ctrl+K** elsewhere to open the command palette. It searches pages,
agents, teams, and sessions, and also offers the theme switch.

## Capability limits

Studio can only show what the runtime exposes. Knowledge inspection is not a document editor.
Graph exploration does not expose raw Cypher or graph writes. Memory adapters without an inspector
cannot expose their durable conversations. Sandbox inspection is read-only, although the registered
agent tools may still mutate the sandbox. A sandbox whose daemon has not connected is reported as
unavailable (HTTP 503) rather than as an internal error, and its view waits for the connection.
Runtime status reports configured capabilities, not dependency health checks.

Evaluation runtime routes exist for registered suites, but the console has no dedicated Evaluations
destination; suites are exercised through their HTTP routes rather than a navigation entry. Pipeline
stage records describe workflow boundaries, so use the trace and session surfaces for the model
generations and tool calls inside an agent stage.

Studio traces are local development evidence. Use [Lens](/packages/lens) for retained team observability and evaluation workflows across deployments.

See [runtime boundary](/packages/studio/runtime-boundary) and the [API reference](/packages/studio/api-reference).
