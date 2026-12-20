# Troubleshooting

## `init`, `add`, or a flag is unknown after upgrading

CLI `1.6.0` removed the root `init`, `add`, and `update` aliases, `ui add --overwrite`,
`ui update --overwrite`, and `skills update --force`. Use `anvia ui init`, `anvia ui add`,
`anvia ui update`, `ui add --force`, and `--apply`. Options are parsed strictly, so an unknown flag
fails instead of being ignored. See [Releases](/packages/cli/releases#changes-in-1-6-0).

## `memory`, `sandbox`, or `generative-ui` is unknown

The `memory` commands were added in CLI `1.6.0`, the `sandbox` commands in `1.7.0`, and the
`generative-ui` registry item in `1.10.0`. Check `anvia --version` and upgrade with
`bunx @anvia/cli@latest` if the group or item is missing.

## `sandbox check` fails

`sandbox check` exits `1` only when a check fails: a missing `@anvia/core` or `@anvia/sandbox`
package, Node.js older than 20.12.0, an unreachable Docker CLI or daemon, or an `ANVIA_CONTROL_URL`
that is not a `ws://` or `wss://` URL. A missing `ANVIA_SANDBOX_TOKEN` or a missing local image is a
warning, not a failure. Pass `--docker-path` when the Docker CLI is not on `PATH`, and
`--json` for the full report.

## `sandbox create-image` cannot find `@anvia/sandbox`

The command forwards to the package's own image builder, so `@anvia/sandbox` must be installed in the
project's `node_modules`. Run `anvia sandbox init` first, install the package with your package
manager, or run `anvia-sandbox create-image` through your package manager's exec command. An
interactive terminal offers to install the package for you.

## A command waits for input in CI

In an interactive terminal the CLI prompts for missing choices. Pass `--yes` (or `--json`) to
disable prompts; the CLI also never prompts when stdin or stdout is not a terminal. Without
prompts, `ui add` and `skills init` need explicit items and targets where a choice is required.
Cancelling a prompt exits with code `130`.

## Grouped commands or `--apply` are unknown

You are running a CLI release older than `1.4.0`, which introduced the grouped UI commands and
`--apply`. Run the latest release with `bunx @anvia/cli@latest`, or upgrade a
pinned development dependency. On an older release, use the
[root commands](/packages/cli/releases#upgrading-from-cli-1-3-0-or-earlier).

## React version cannot be found

CLI `1.3.0` and earlier request a React UI package version equal to the CLI's own version, for
example `@anvia/react-ui@1.3.0`, which may not be published. That package was merged into
`@anvia/react`; CLI `1.4.0` and later record the `@anvia/react` version with the registry instead.
Anvia packages release independently.

Upgrade the CLI, or, if you must stay on an older release, follow the
[explicit-version workaround](/packages/cli/components#install-the-registry-with-an-explicit-anvia-react-version).
Check the versions of the packages you intend to install:

```sh
bun pm view @anvia/cli version
bun pm view @anvia/react version
```

## Missing or unreadable `components.json`

Run `ui init vite` or `ui init next` from your existing application's root, or pass `--cwd` to that
directory. Component inspection and updates read `components.json`; skill commands do not.
Check that the file is readable JSON and that `aliases.components` describes your component path.

## Components alias cannot be resolved

The component updater reads `compilerOptions.paths` and `baseUrl` from the project's root
`tsconfig.json`, falling back to `jsconfig.json`. It supports exact mappings and wildcard mappings such
as this one:

```json
{
  "compilerOptions": {
    "baseUrl": ".",
    "paths": {
      "@/*": ["./src/*"]
    }
  }
}
```

With `aliases.components` set to `@/components`, that resolves to `src/components/`.
Since 1.6.0 the reader accepts JSONC (line and block comments and trailing commas) and follows
relative or absolute `extends`, including arrays. It does not follow package-name `extends` such as
`@tsconfig/vite-react`, project `references`, or Vite-specific aliases. If the mapping lives in a
referenced file such as `tsconfig.app.json`, repeat it in the root `tsconfig.json` or reach it through
a relative `extends`, consistent with the alias shadcn uses for installation.

## An update reports changes in other components

Registry items share files. An existing dependency can make a larger item count as installed,
so an update of all items can restore files for that larger composition. Use `ui update <item>`
to narrow the selection. The [component update rules](/packages/cli/components#update-generated-components)
explain this behavior and what the updater does not change.

## A skills preview changed `AGENTS.md`

This is a known limitation of CLI `1.3.0` and earlier: `skills update --agents` and `--codex` can
write immediately without `--force`. CLI `1.4.0` and later preview every selected target without
writing. Upgrade the CLI, or omit AGENTS.md target flags when comparing with an older release.
Keep your own instructions outside the Anvia markers.

## Skills or integrations remain outdated

Differing skill files, Claude copies, and Cursor rules are preserved during preview. Use `skills update --apply` to write them.
The CLI cannot distinguish a local edit from an older bundled file. Review the differences before
applying updates, and repeat `--dir` and `--cwd` if you used them for installation. Installed Claude
Code, Cursor, and AGENTS.md integrations are detected automatically; if you pass target flags,
detection is skipped and only those targets are updated.

Removing an entire skill directory keeps it out of future updates. Run `skills init` to restore it.
The AGENTS.md list is rebuilt from installed skills, but a Cursor rule for a removed skill stays
until you delete it.

## The generated chat is blank or unstyled

Mount it inside `ChatProvider` with a `useChat` controller, give the parent a height, and ensure
Tailwind scans the generated `.tsx` files. Check theme tokens and the CSS added by shadcn.
The CLI does not create a server route: `/api/chat` must return the client protocol expected by
the transport. See the [working component example](/packages/cli/components#connect-the-generated-chat).

## A command fails

Check the runtime is Bun 1.3.14 or newer or Node.js `20.18.1` or newer, `--cwd` points to the intended
project, and `--dir` has a value. `ui init` accepts only `next` or `vite`; `ui add` and `ui update` accept registry item names;
`skills` requires `list`, `init`, or `update`; `memory` requires `list`, `init`, or `check`;
`sandbox` requires `init`, `create-image`, or `check`. Docker-only sandbox flags (`--image`,
`--pull`, `--workspace`, `--volume`, `--network`) and remote-only flags (`--hub-port`,
`--sandbox-id`, `--desktop`) are rejected in the other mode, and `--volume` requires
`--workspace docker-volume`.

The CLI prints caught errors and sets exit code `1`. Unknown commands and options also fail.
Run either update command without `--apply` for a preview; `memory init --dry-run` previews memory
setup. `memory check` exits `1` only when a check fails, not on warnings.
See the [command reference](/packages/cli/api-reference#commands).
