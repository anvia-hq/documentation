# Get started

Use Bun 1.3.14 or newer or Node.js **20.18.1 or newer**, and run commands against the intended project
directory.

## Run the CLI

Run the published CLI without installing it, or add it to the project as a development dependency. Both
package managers work:

```sh
bunx @anvia/cli --help
bunx @anvia/cli --help
bun add -d @anvia/cli
bun add -d @anvia/cli
```

The guides use `anvia` as shorthand for any of these forms. For example:

```sh
bunx @anvia/cli skills init --cwd /path/to/my-project --codex
```

These guides describe CLI `1.10.0`; check `anvia --version` for the release you have installed. If
`sandbox` is unknown, you are running a release older than `1.7.0`; if `memory` is unknown, older than
`1.6.0`; if the `generative-ui` registry item is unknown, older than `1.10.0`. If `ui` or `--apply` is
unknown, you are running a release older than `1.4.0`; see
[Troubleshooting](/packages/cli/troubleshooting#grouped-commands-or-apply-are-unknown).

## Install knowledge for your coding agent

```sh
anvia skills list
anvia skills init --codex
```

This creates `skills/<name>/` and an Anvia section in `AGENTS.md`. For Claude Code or Cursor:

```sh
anvia skills init --claude
anvia skills init --cursor
```

Target flags can be combined. They add integrations alongside the canonical `skills/` copy.
Use `--cwd <path>` for another project and `--dir <path>` for another canonical directory:

```sh
anvia skills init --codex --cursor --dir agent-skills --cwd ./my-project
```

Skills installation needs no React application, shadcn configuration, or provider API key.
Read [Agent Skills](/packages/cli/agent-skills) for the catalog and output paths. Later updates
detect the Claude Code, Cursor, and AGENTS.md integrations already installed, so only `--dir` and
`--cwd` need repeating.

In an interactive terminal, `skills init` without target flags asks which integrations to configure
and where the canonical directory lives. Pass `--yes` (or target flags and `--dir`) in scripts and CI.

## Prepare an existing React application

UI installation requires an existing Next.js or Vite application with Tailwind styling and
resolvable component aliases. Initialize shadcn from the application's root:

::: code-group

```sh [Vite]
anvia ui init vite
```

```sh [Next.js]
anvia ui init next
```

:::

`ui init` prepares shadcn and `components.json`. Use `--cwd <path>` for another directory.
`ui init --force` lets shadcn replace existing configuration. Install a complete chat composition:

```sh
anvia ui add chat
```

Follow the [component guide](/packages/cli/components) to connect `Chat` to a controller and server.
To render composed layouts and live UI surfaces, add the `generative-ui` item:

```sh
anvia ui add generative-ui
```

It scaffolds editable `generativeUILayouts` and `<GenerativeUISurfaces />`; see
[Render generative UI surfaces](/packages/cli/components#render-generative-ui-surfaces).

## Set up session memory

From a project that already has a `package.json`:

```sh
anvia memory list
anvia memory init sqlite
anvia memory check
```

`memory init` installs `@anvia/core` and the backend package with your package manager and writes a
helper file. Read [Memory](/packages/cli/memory) for each backend's files, flags, and next steps.

## Configure a sandbox

`sandbox init` writes a helper that creates a sandbox and hands the agent the sandbox tools. Choose
the mode your workload runs in:

::: code-group

```sh [Docker]
anvia sandbox init docker
```

```sh [Remote daemon]
anvia sandbox init remote --approve-exec
```

:::

Docker mode writes `createAgentSandbox()` and installs `@anvia/core` and `@anvia/sandbox`; remote
mode writes `createRemoteSandboxHub()` and adds the token and hub URL to `.env.example`. Run
`anvia sandbox check` afterwards to confirm packages, the Node.js version, and the Docker or remote
environment. See the [CLI reference](/packages/cli/api-reference#sandbox) for every flag and
[Sandboxes](/packages/sandbox) for the runtime.

## Preview and apply updates

Both update commands write nothing by default, including selected agent integrations:

```sh
anvia ui update composer
anvia skills update
```

Review the listed paths, then repeat the command with `--apply`:

```sh
anvia ui update composer --apply
anvia skills update --apply
```

Applying changes replaces differing files without merging local edits. Read the
[skill update rules](/packages/cli/agent-skills#update-skills-and-integrations) and
[component update rules](/packages/cli/components#update-generated-components) before applying.
