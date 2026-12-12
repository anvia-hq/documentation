# `@anvia/studio`

`@anvia/studio` runs the Anvia Studio development UI and HTTP runtime around registered agents,
pipelines, and graph explorers. It is the quickest way to exercise tools, inspect schemas and
context, explore a knowledge graph, replay pipeline runs, and review local traces while developing.

## Install

```bash
pnpm add @anvia/core @anvia/studio
```

## Start Studio

```ts
import { Studio } from '@anvia/studio'

const studio = new Studio([supportAgent, triagePipeline], {
  quickPrompts: {
    support: ['Summarize this ticket', 'Draft a reply'],
  },
})

studio.start({ port: 4310, hostname: '127.0.0.1' })
```

The console opens on `/home`, its sidebar lists only the destinations the registered runtime serves,
and **Cmd+K**/**Ctrl+K** opens the command palette for pages, agents, teams, and sessions.

Register constructed agents and built pipelines, not their configuration helpers. Stable target IDs become Studio URLs, stored session keys, and replay references, so keep them unique.

## Persistence

Studio uses in-memory stores by default. For local persistence, supply the SQLite store to each supported surface:

```ts
import { createSqliteSessionStore, Studio } from '@anvia/studio'

const store = createSqliteSessionStore({ path: '.anvia/studio.db' })

const studio = new Studio([agent], {
  stores: {
    sessions: store,
    traces: store,
    pipelineLogs: store,
    pipelineRuns: store,
  },
})
```

The SQLite store picks its driver from the runtime with no configuration: `bun:sqlite` under Bun and `node:sqlite` on Node.js. It needs Bun 1.3.14 or newer, or a Node.js release that provides `node:sqlite` without a flag (22.13 or newer on the 22 line, 23.4 or newer on the 23 line, or 24). The package's own Node.js floor of 20.12 covers Studio without SQLite persistence.

## Security boundary

Studio is a trusted local development surface. Binding to a public interface can expose prompts, tool execution, stored sessions, knowledge, and sandbox access. `protectShell` is accepted but currently has no effect on shell delivery; it is not authentication or authorization. Put an explicit access-control proxy in front of Studio if it must cross a trusted boundary.

## Common patterns

- Use `serve()` with an `AbortSignal` when another lifecycle owns startup and shutdown.
- Use `fetch()` or the exposed Hono `app` to mount Studio inside an existing server.
- Register model providers and per-agent policies when users should switch models in the Playground.
- Register Neo4j or Memgraph explorers through `options.graphs` for a bounded, searchable graph view.
- Provide dedicated stores when sessions, traces, or pipeline replays must survive restarts.
- Studio discovers sandboxes from agent tools but does not destroy them unless a registration opts in with `disposeOnShutdown: true`; otherwise the application owns cleanup.
- Open a pipeline's **Run**, **History**, and **Logs** tabs to supply typed input, inspect each stage's payloads, and replay a saved input; every saved run keeps one record per stage.

## Next steps

- [Public API](/packages/studio/api-reference)
- [Studio documentation](/studio/)
- [Configuration and security](/studio/configure/security-boundaries)
- [Explore knowledge graphs](/studio/graphs)
- [Package changelog](https://github.com/anvia-hq/anvia/blob/main/packages/tool-studio/CHANGELOG.md)
