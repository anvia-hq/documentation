# Compatibility and versioning

Anvia v1 packages version and publish independently. A Studio, provider, integration, or adapter
release does not force unrelated packages onto the same version. Applications may combine package
versions when their declared dependency and peer-dependency ranges are compatible.

## Check three boundaries

Before upgrading, verify:

1. The package's `peerDependencies` accepts your `@anvia/core` version.
2. The package's runtime and peer requirements match your application.
3. Its changelog contains no migration note that affects your configuration or stored data.

Package pages summarize these boundaries, while the package manifest remains the source of truth for exact dependency ranges.

## Stable versions

Each package publishes stable releases through its own npm `latest` tag. As of the current
documentation baseline, Core is `1.28.0`, Studio is `1.11.1`, and the graph packages are `1.3.0`
(`@anvia/neo4j` is `1.2.1` and `@anvia/memgraph` is `1.2.0`); other packages can have different versions.
Check the package's release page or npm metadata rather than assuming one repository-wide version.

These are versions in the reviewed SDK source (`2c057ceb`, 2026-12-20), not a live npm-tag query.
Durable is `1.1.0`, Azure is `1.1.1`, Jev is `1.1.0`, Client is `1.12.0`, and Server is `1.5.1`. Sandbox is
`1.6.2`, Anthropic is `1.5.2`, CLI is `1.10.0`, React is `1.6.1`, and the headless primitives ship inside
`@anvia/react`. Other provider baselines are `@anvia/openai` `1.6.0`, `@anvia/gemini` `1.3.0`,
`@anvia/grok` `1.4.0`, and `@anvia/mistral` `1.4.0`. `@anvia/extensions` is `0.9.0` and `@anvia/rsi` is `0.4.0`: both are pre-1.0, outside the
stable v1 boundary, and may change in minor releases. Pin exact versions in production environments when
upgrades require deliberate review.

```json
{
  "dependencies": {
    "@anvia/core": "1.28.0",
    "@anvia/openai": "1.6.0",
    "@anvia/studio": "1.11.1"
  }
}
```

Use your workspace's preferred lockfile and update packages intentionally rather than accepting an
unreviewed range change. An internal dependency-only patch can advance an adapter even when its own
public behavior did not change.

## Lens server versus SDK

Lens server documentation has its own [source/release review](/lens/#reviewed-baselines) dated 2026-11-23, with deployment/startup guidance checked against v0.20.1. Evaluation guidance was rechecked on 2026-11-28 against Lens v0.22.1, which stores per-trial evaluation results (trial number, trial count, and cache status). The SDK inventory is reviewed at `2c057ceb` with `@anvia/lens` source 1.3.4; npm’s 1.2.5 artifact was independently checked for prompt APIs, and later source releases add OpenTelemetry 3.x alignment. Server and adapter versions are not synchronized. Use release-matched Compose assets and verify declared SDK ranges rather than refreshing coverage snapshots solely for a newer server.

## Runtime compatibility

Some adapters require a specific Node.js version, browser runtime, native dependency, database extension, or external service. These constraints differ by package. In particular:

- UI packages require compatible React versions.
- local embedding packages may download models or load native/WASM runtimes;
- database and vector adapters require compatible client libraries and schemas;
- `@anvia/sandbox` requires a supported Docker environment for `DockerSandboxClient`, or a POSIX
  daemon host with outbound WebSocket access for the remote runtime;
- the sandbox desktop requires TigerVNC's `Xvnc` or the `Xvfb`/`x11vnc` pair, plus `xdotool`,
  `xrandr`, and ImageMagick inside the image;
- `@anvia/neo4j` requires Neo4j 2026.01 or newer and matching vector dimensions;
- `@anvia/memgraph` requires Memgraph 3.6 or newer and matching vector dimensions;
- `@anvia/mcp` requires Node.js 20 or newer and pins MCP protocol `2026-07-28` by default;
- `@anvia/cli` requires Bun 1.3.14 or newer or Node.js 20.18.1 or newer; its UI setup targets existing Next.js or Vite
  applications, while skills installation works in any project. CLI `1.6.0` removed the root
  `init`/`add`/`update` aliases and several programmatic exports; see the
  [1.6.0 breaking changes](/packages/cli/releases#breaking-changes-in-1-6-0). CLI `1.3.0` and earlier have a
  [React version-selection limitation](/packages/cli/troubleshooting#react-version-cannot-be-found)
  fixed in `1.4.0`;
- the SQLite stores of `@anvia/durable`, `@anvia/rsi/sqlite`, and `@anvia/studio` pick `bun:sqlite` under Bun and
  `node:sqlite` on Node.js with no configuration. Durable and `@anvia/rsi` declare Node.js 22.16 or newer;
  on Bun the tested baseline is 1.3.14. See [runtime support](/faqs/production/runtime-support);
- Core document helpers operate on application-normalized text and do not require a file-parser peer;
- applications must use Zod 4: `@anvia/core` declares `zod ^4.6.7` as a peer, as do Durable, `@anvia/graph`, and `@anvia/neo4j`, and schema conversion uses Zod 4 APIs such as `z.toJSONSchema`;
- observability adapters require credentials and network access to their backend.

## Public API boundary

Only manifest exports are supported package entry points. Avoid imports from `src`, `dist`, or an unlisted subpath. TypeScript accepting an internal path does not make it part of the compatibility contract.

```ts
// Public
import { Agent } from '@anvia/core'
import type { Message } from '@anvia/core/completion'

// Internal and unsupported
// import { something } from '@anvia/core/dist/internal-file.js'
```

## v0 to v1 migration boundary

The v1 API uses declarative `new Agent({...})` construction and direct `agent.generate(...)` or `agent.stream(...)` runs. Builder-era APIs such as `AgentBuilder`, prompt requests, and `.send()` are not part of the v1 public surface.

Anvia `1.0.0` established the final v1 migration boundary. For a current v1 target:

- import MCP clients and transports from `@anvia/mcp`; Core retains registration contracts only;
- verify MCP servers support protocol `2026-07-28`, or configure `versionNegotiation` on `McpClient` for 2025-era servers;
- move PDF parsing or OCR into application code and pass normalized text into Core document helpers;
- rename React UI compound namespaces to `*Primitive`, remove package CSS imports, and move styling
  into application code or generated `@anvia/cli` components;
- replace `@anvia/react-ui` imports with `@anvia/react` and its subpaths, since the separate package
  was removed in `@anvia/react` `1.3.0`.

When moving from v0 to v1, select mutually compatible Core and adapter versions, then follow the
[v1 Core API reference](/packages/core/api-reference) and provider-specific configuration pages.

## Upgrade checklist

- Read the relevant entry in [Changelog](/packages/changelog).
- Check declared internal dependency and peer-dependency ranges; do not infer compatibility from
  equal or unequal version numbers alone.
- Compare public types used by your application.
- Run TypeScript, unit, integration, and evaluation suites.
- Test migrations against a copy of production data.
- Confirm traces, usage, tool calls, and streaming events still arrive as expected.
