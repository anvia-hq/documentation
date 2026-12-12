# `@anvia/cli`

`@anvia/cli` installs Anvia knowledge for your coding agent, editable React components for your
application, session-memory setup for your database, and sandbox scaffolding for
`@anvia/sandbox`. It runs on Bun 1.3.14 or newer or Node.js **20.18.1 or newer**.

Examples use `anvia` as shorthand for the published CLI. Run it with `pnpm dlx @anvia/cli` or
`bunx @anvia/cli`, or install `@anvia/cli` as a development dependency. The reviewed source release is
`1.9.0` (2026-12-12). Packages publish independently, so check `anvia --version` for the release you
have.

| Group | What it manages | Start here |
| --- | --- | --- |
| `anvia ui` | Application-owned Tailwind components over `@anvia/react` primitives | [Components](/packages/cli/components) |
| `anvia skills` | `skills/<name>/` and optional Claude Code, Cursor, or AGENTS.md integrations | [Agent Skills](/packages/cli/agent-skills) |
| `anvia memory` | Session memory on SQLite, PostgreSQL, Drizzle, or Prisma: helper file, packages, schema, and checks | [Memory](/packages/cli/memory) |
| `anvia sandbox` | Docker or remote-daemon sandbox setup, custom image builds, and Docker diagnostics | [Sandbox commands](#set-up-a-sandbox) |

```sh
pnpm dlx @anvia/cli
bunx @anvia/cli
```

## Commands at a glance

```sh
anvia ui init [next|vite]
anvia ui list
anvia ui add [items...]
anvia ui update [items...]          # preview
anvia ui update [items...] --apply

anvia skills list
anvia skills init [skills...]
anvia skills update [skills...]     # preview
anvia skills update --apply

anvia memory list
anvia memory init [sqlite|postgres|drizzle|prisma]
anvia memory check

anvia sandbox init [docker|remote]
anvia sandbox create-image [...]        # forwards to @anvia/sandbox
anvia sandbox check [docker|remote]
```

Both update commands preview changes without writing files. Pass `--apply` to write them.
Every command accepts `--cwd <path>`, `--json`, and `-y`/`--yes`. In an interactive terminal,
running `anvia` or a group such as `anvia memory` without a command opens a guided prompt; with
`--yes`, `--json`, or no TTY the CLI never prompts. `anvia --version` prints the CLI version.

Since 1.6.0 the root `init`, `add`, and `update` aliases are gone: use `anvia ui init`,
`anvia ui add`, and `anvia ui update`. See [Releases](/packages/cli/releases#changes-in-1-6-0).

## Give your coding agent Anvia knowledge

```sh
anvia skills init --codex
```

This copies all nine bundled skills, including the experimental `anvia-durable` skill, into `skills/` and adds an Anvia section to `AGENTS.md`.
Name skills to install only some of them, for example `anvia skills init anvia-agent anvia-chat --codex`.
Choose `--claude`, `--cursor`, or `--agents` for another integration, or omit target flags to
install only the canonical files. Skills installation works in any project directory.

## Install editable components

```sh
anvia ui init vite
anvia ui add chat
```

UI setup configures shadcn in an existing Next.js or Vite application. It does not create an
application or a server endpoint. The registry has twelve items: `chat`, `thread`, `message`,
`composer`, `attachment`, `markdown`, `tool-fallback`, and the RSI components `rsi-feedback`,
`rsi-diff`, `rsi-rollout`, `rsi-approvals`, and `rsi-console`. `anvia ui list` shows them, and
`ui add` accepts several at once. Larger items include the files they depend on.
Generated components belong to your application and can be customized directly.

The CLI records the `@anvia/react` version matching its bundled registry, and the `@anvia/rsi`
version for RSI items. Anvia packages release independently; matching CLI and `@anvia/react`
version numbers are not a compatibility requirement.

## Set up session memory

```sh
anvia memory init drizzle
anvia memory check
```

`memory init` writes a memory helper, installs `@anvia/core` and the backend package, and generates
the memory schema for Drizzle or Prisma. It does not run migrations. Read [Memory](/packages/cli/memory)
before running it in an existing project.

## Set up a sandbox

```sh
anvia sandbox init remote
anvia sandbox check
```

`sandbox init` writes a `createAgentSandbox()` helper for local Docker or a `createRemoteSandboxHub()`
helper for a remote daemon, installs missing `@anvia/core` and `@anvia/sandbox` packages, and, in
remote mode, adds a marked block to `.env.example`. `sandbox check` diagnoses packages, the Node.js
version, and Docker or remote environment values. `sandbox create-image` forwards its arguments to
the `@anvia/sandbox` image builder. See the [API reference](/packages/cli/api-reference#sandbox) for
every flag.

Continue with [Get started](/packages/cli/get-started), [API reference](/packages/cli/api-reference),
[Troubleshooting](/packages/cli/troubleshooting), or [Releases](/packages/cli/releases).
