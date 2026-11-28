# `@anvia/cli`

`@anvia/cli` installs Anvia knowledge for your coding agent, editable React components for your
application, and session-memory setup for your database. It runs on Node.js **20.18.1 or newer**.

Examples use `anvia` as shorthand for the published CLI. Run it with `pnpm dlx @anvia/cli` or
install `@anvia/cli` as a development dependency. The reviewed source release is `1.6.0`; at review time
(2026-11-28) npm's published tag was still `1.5.8`. Check `anvia --version`.

| Group | What it manages | Start here |
| --- | --- | --- |
| `anvia ui` | Application-owned Tailwind components over `@anvia/react` primitives | [Components](/packages/cli/components) |
| `anvia skills` | `skills/<name>/` and optional Claude Code, Cursor, or AGENTS.md integrations | [Agent Skills](/packages/cli/agent-skills) |
| `anvia memory` | Session memory on SQLite, PostgreSQL, Drizzle, or Prisma: helper file, packages, schema, and checks | [Memory](/packages/cli/memory) |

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
application or a server endpoint. The registry contains `chat`, `thread`, `message`, `composer`,
`attachment`, `markdown`, and `tool-fallback`; `anvia ui list` shows them, and `ui add` accepts
several at once. Larger items include the files they depend on.
Generated components belong to your application and can be customized directly.

The CLI records the `@anvia/react` version matching its bundled registry. Anvia packages release
independently; matching CLI and `@anvia/react` version numbers are not a compatibility requirement.

## Set up session memory

```sh
anvia memory init drizzle
anvia memory check
```

`memory init` writes a memory helper, installs `@anvia/core` and the backend package, and generates
the memory schema for Drizzle or Prisma. It does not run migrations. Read [Memory](/packages/cli/memory)
before running it in an existing project.

Continue with [Get started](/packages/cli/get-started), [API reference](/packages/cli/api-reference),
[Troubleshooting](/packages/cli/troubleshooting), or [Releases](/packages/cli/releases).
