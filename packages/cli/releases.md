# CLI releases

The CLI package versions independently from `@anvia/react` and the runtime SDK. The reviewed
source release is `@anvia/cli` **1.6.0**. At review time (2026-11-28) npm's published tag was
still `1.5.8`; check `anvia --version` before relying on 1.6.0 behavior.

## Changes in 1.6.0

Reviewed `1.5.8` → `1.6.0` against SDK source on 2026-11-28. The CLI was rebuilt on a shared
command foundation with `@clack/prompts`:

- **New `memory` commands.** `anvia memory list`, `memory init`, and `memory check` set up and
  diagnose session memory on SQLite, PostgreSQL, Drizzle, or Prisma 7 and 8. See [Memory](/packages/cli/memory).
- **Interactive prompts and global options.** `--cwd`, `-y`/`--yes`, `--json`, `-h`/`--help`, and
  `-v`/`--version` work on every command. In an interactive terminal, missing choices open a guided
  prompt; `--yes`, `--json`, or a non-TTY session never prompts. Cancelling exits with `130`.
- **Skills.** `skills init` and `skills update` accept skill names. `skills update` detects installed
  Claude Code, Cursor, and AGENTS.md integrations and only touches installed skills. The bundle has
  nine skills; the `release-notes` demo was removed.
- **Components.** `ui list` is new, and `ui add` accepts several items or opens a picker.
  Alias resolution reads JSONC and follows relative `extends` and `jsconfig.json`.

### Breaking changes in 1.6.0

The changelog does not flag these, so check scripts and integrations before upgrading:

| Removed | Use instead |
| --- | --- |
| `anvia init`, `anvia add`, `anvia update` | `anvia ui init`, `anvia ui add`, `anvia ui update` |
| `ui add --overwrite` | `ui add --force` |
| `ui update --overwrite`, `skills update --force` | `--apply` |
| `release-notes` bundled skill | none |
| Programmatic `initializeProject`, `addRegistryItem`, `inspectInstalledItems`, `updateInstalledItems` | `initUiProject`, `addUiRegistryItem`, `inspectInstalledUiItems`, `updateUiItems` |
| Synchronous `initSkills` and `updateSkills` returning `SkillsWriteResult` | Async functions returning a `SkillsPlanResult` plan, with `result` after writing |
| `SkillsWriteResult`, `SkillsTargetResult`, `SkillsWriteMode` types | `SkillsPlanResult`, `ActionPlan`, `PlanExecutionResult` |

See the [API reference](/packages/cli/api-reference) for the 1.6.0 programmatic API.

## Changes in 1.5.8

Reviewed `1.5.7` → `1.5.8` against SDK source on 2026-11-26. The bundled `anvia-*` Agent Skills are manual-invocation only: each `SKILL.md` sets `disable-model-invocation: true` for Claude Code, and each `agents/openai.yaml` sets `allow_implicit_invocation: false` for Codex. Invoke a skill explicitly, such as `/anvia-agent` or `$anvia-agent`.

## Changes in 1.5.7

Reviewed `1.5.6` → `1.5.7` against SDK source on 2026-11-25. Component registry templates and the
installer now target `@anvia/react`, which absorbed the headless primitives from `@anvia/react-ui`.
The bundled guidance and runtime dependency ranges were refreshed alongside that merge.

## Changes in 1.5.6

Reviewed `1.5.2` → `1.5.6` against SDK source on 2026-11-23. Adds richer vector filter support in the bundled guidance, updates the recorded-memory durable skill, and refreshes runtime dependencies.

## Changes through 1.5.1

Reviewed `1.5.0` → `1.5.1` against SDK source on 2026-10-15. Bundled the durable-goals skill guidance for persisted handoffs, verified completion, budgets, and resumable sessions. UI installation and skills installation remain separate workflows.

See the [source changelog](https://github.com/anvia-hq/anvia/blob/bb93ed32b623b7fb1c06f706427d7d481b82a60e/packages/cli/CHANGELOG.md) for individual release entries. The reviewed version is a source baseline; consult npm for the currently published tag.

| Version | Summary |
| --- | --- |
| `1.6.0` | Added `memory list/init/check`, interactive prompts, global `--cwd`/`--yes`/`--json`/`--version`, `ui list`, multi-item `ui add`, selective `skills init`/`update`, and adapter detection on `skills update`. Removed the root aliases, `--overwrite`, `skills update --force`, the `release-notes` skill, and several programmatic exports. |
| `1.5.8` | Made the bundled Agent Skills manual-invocation only for Claude Code and Codex. |
| `1.5.7` | Registry items declare `@anvia/react` after the headless primitives moved there from `@anvia/react-ui`. |
| `1.5.0` | Bundled the experimental `anvia-durable` skill (durable main agents, owned subagents, replay-safe effects, approvals, persisted waits, task graphs, remote controls, operations, and a local restart smoke check), exposed through `skills list` and `skills init`. |
| `1.4.1` | Refreshed the package README. |
| `1.4.0` | Grouped UI commands as `anvia ui init`, `ui add`, and `ui update`, keeping root `init`, `add`, and `update` as aliases. UI and skills updates now preview without writing any file (including `AGENTS.md`) and write only with `--apply`; `ui update --overwrite` and `skills update --force` remain aliases. Unknown commands and options are rejected, help is grouped, and generated registry dependencies use the matching `@anvia/react` package version. |
| `1.3.0` | Added `anvia skills init`, `skills update`, and `skills list` for installing verified Anvia Agent Skills into an application's `skills/` directory. Target flags support Claude Code, Cursor, and AGENTS.md/Codex integration. |
| `1.2.0` | Added `anvia update`: previews installed components as up-to-date, modified, or missing against the registry, and rewrites out-of-date files with `--overwrite` (never installs new items). Includes programmatic `inspectInstalledItems` / `updateInstalledItems` exports with did-you-mean suggestions. |
| `1.0.2` | Maintenance release; the changelog records no package-specific changes. |
| `1.0.1` | Maintenance release; the changelog records no package-specific changes. |
| `1.0.0` | Added shadcn-backed `init` and `add` commands for editable app-owned chat components. Those components are built on the headless primitives that now ship from `@anvia/react`. |

## Upgrading from CLI 1.3.0 or earlier

Releases before `1.4.0` use root commands only:

```sh
pnpm dlx @anvia/cli@1.3.0 init vite
pnpm dlx @anvia/cli@1.3.0 add chat
pnpm dlx @anvia/cli@1.3.0 update composer --overwrite
pnpm dlx @anvia/cli@1.3.0 skills update --force
```

These commands remain aliases from `1.4.0` through `1.5.8` and were removed in `1.6.0`. Two behaviors
changed in `1.4.0`:

- Earlier releases requested a React UI package version equal to the CLI's own version, which may
  not exist. `1.4.0` and later use the `@anvia/react` version recorded with the bundled registry. If
  you must stay on an older CLI, use the
  [explicit-version registry workaround](/packages/cli/components#install-the-registry-with-an-explicit-anvia-react-version).
- In `1.3.0`, `skills update --agents` or `--codex` could write `AGENTS.md` without `--force`.
  `1.4.0` and later preview every selected target and write only with `--apply`.

See the [CLI changelog](https://github.com/anvia-hq/anvia/blob/main/packages/cli/CHANGELOG.md)
for full release entries.
