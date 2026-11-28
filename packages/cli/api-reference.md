# `@anvia/cli` API reference

Command-line and programmatic reference for `@anvia/cli`. This page describes the reviewed source
release **1.6.0**. On 2026-11-28, when it was reviewed, npm still served `1.5.8`; check
`npm view @anvia/cli version` before relying on 1.6.0 behavior.

::: warning Stability
The `anvia` command line is the primary interface. The root `@anvia/cli` export is supported for
programmatic integration but is less stable: 1.6.0 removed and renamed exports and made several
functions async in a minor release. Pin an exact version if you import it, and read
[Changes from 1.5.x](#changes-from-1-5-x) before upgrading.
:::

## Commands

Use `anvia` as shorthand for `pnpm dlx @anvia/cli` or an installed `@anvia/cli` binary. The command
groups are `memory`, `ui`, and `skills`; task guides are [Memory setup](/packages/cli/memory),
[Components](/packages/cli/components), and [Agent Skills](/packages/cli/agent-skills).

```text
anvia skills list
anvia skills init [skills...] [--claude] [--codex] [--cursor] [--agents] [--dir <path>] [--force]
anvia skills update [skills...] [--claude] [--codex] [--cursor] [--agents] [--dir <path>] [--apply]

anvia ui init [next|vite] [--force]
anvia ui list
anvia ui add [items...] [--force]
anvia ui update [items...] [--apply]

anvia memory list
anvia memory init [sqlite|postgres|drizzle|prisma] [--output <path>] [--db-path <path>]
  [--env-var <name>] [--schema <path>] [--contract <path>] [--prisma-version <7|8>]
  [--append] [--no-install] [--skip-schema] [--force] [--dry-run]
anvia memory check [sqlite|postgres|drizzle|prisma] [--env-var <name>] [--schema <path>]
  [--contract <path>] [--prisma-version <7|8>]
```

### Global options

| Option | Effect |
| --- | --- |
| `--cwd <path>` | Project directory. Defaults to the current working directory. |
| `-y`, `--yes` | Disable prompts and use defaults. Updates still require `--apply` to write. |
| `--json` | Print machine-readable JSON and disable prompts. |
| `-h`, `--help` | Show help for the root, a group, or a command without running it. |
| `-v`, `--version` | Print the CLI version. |

Prompts appear only when stdin and stdout are both terminals and neither `--yes` nor `--json` is
set. In a terminal, `anvia` or a group without a command opens an interactive menu; otherwise it
prints help and exits `0`. Options are parsed strictly: an unknown command or option exits `1`.
Cancelling a prompt exits `130`.

### `skills`

| Command | Behavior |
| --- | --- |
| `skills list` | Print bundled skill names and descriptions. No writes. |
| `skills init [skills...]` | Write the named skills, or every bundled skill, to the canonical directory and the selected integrations immediately. Existing files that differ are skipped unless `--force`. In a terminal it asks for integrations and the directory. |
| `skills update [skills...]` | Preview changes to installed skills. `--apply` writes them; in a terminal it asks for confirmation. Without integration flags, it detects the integrations already present. Only installed skills are updated, and nothing is deleted. |

| Option | Default and effect |
| --- | --- |
| `--dir <path>` | `skills`; canonical directory inside the project |
| `--claude` | Self-contained copies in `.claude/skills/<name>/` |
| `--cursor` | Pointer rules in `.cursor/rules/<name>.mdc` |
| `--agents`, `--codex` | The Anvia section in `AGENTS.md`, between `<!-- anvia-skills:start -->` and `<!-- anvia-skills:end -->` |
| `--force` | `init` only; overwrite locally modified files |
| `--apply` | `update` only; write previewed changes |

### `ui`

| Command | Behavior |
| --- | --- |
| `ui init [next\|vite]` | Run the bundled shadcn CLI with `init --yes --no-monorepo --base radix` and the optional template. `--force` replaces existing shadcn configuration. |
| `ui list` | List registry items and mark those installed. No writes. |
| `ui add [items...]` | Install one or more registry items through shadcn, one call per item. In a terminal with no items, a picker opens; without a terminal, items are required. `--force` overwrites existing component files. Unknown names get a suggestion. |
| `ui update [items...]` | Preview differing and missing files in installed items (all items by default). `--apply` writes them directly without calling shadcn or installing packages. |

Registry items are `chat`, `thread`, `message`, `composer`, `attachment`, `markdown`, and
`tool-fallback`. `ui list` and `ui update` resolve the components directory from `components.json`
and the `tsconfig.json` or `jsconfig.json` path aliases; see [Troubleshooting](/packages/cli/troubleshooting).

### `memory`

| Command | Behavior |
| --- | --- |
| `memory list` | List backends with package names, installation status, and the recommended backend. No writes. |
| `memory init [backend]` | Scaffold session memory for `sqlite`, `postgres`, `drizzle`, or `prisma`. Writes a helper file, patches `.gitignore` or `.env.example`, installs missing `@anvia/core` and `@anvia/memory-*` packages, and runs the Drizzle or Prisma package's schema generator. In a terminal it previews and asks for confirmation. |
| `memory check [backend]` | Read-only diagnostics of packages, runtime prerequisites, environment variables, and schema. Exits `1` only when a check fails. |

| Option | Applies to | Effect |
| --- | --- | --- |
| `--output <path>` | `init` | Helper file path; defaults to `src/anvia/memory.ts` (or `anvia/` without `src/`, `.mjs` without TypeScript) |
| `--db-path <path>` | `init` | SQLite database path or `:memory:` |
| `--env-var <name>` | `init`, `check` | Connection-string environment variable |
| `--schema <path>` | `init`, `check` | Drizzle or Prisma 7 schema file |
| `--contract <path>` | `init`, `check` | Prisma 8 contract file (`.prisma`) |
| `--prisma-version <7\|8>` | `init`, `check` | Prisma major version; detected when omitted |
| `--append` | `init` | Append tables or models to the existing schema or contract instead of a separate file |
| `--no-install` | `init` | Do not install packages |
| `--skip-schema` | `init` | Do not run the schema generator |
| `--force` | `init` | Overwrite an existing helper or generated schema file |
| `--dry-run` | `init` | Preview without writing files or installing packages |

See [Memory setup](/packages/cli/memory) for backend defaults, the files each backend changes, and
the commands `init` runs.

## Public exports

Everything is exported from the package root; there are no subpaths. Every export documented on this
page:

```ts anvia-check
import {
  // Program and router
  runCli,
  createAnviaCli,
  anviaCliDomains,
  cliPackageVersion,
  createCli,
  CliUsageError,
  formatRootHelp,
  formatDomainHelp,
  formatCommandHelp,
  // Project context and package manager
  detectProjectContext,
  detectPackageManager,
  packageInstallCommand,
  packageExecCommand,
  installPackages,
  // JSONC and tsconfig
  parseJsonc,
  stripJsonc,
  loadTsConfig,
  // Prompts
  createClackPrompts,
  createPlainPrompts,
  CliCancelError,
  // Plans and output
  evaluatePlan,
  executePlan,
  emptyPlanExecutionResult,
  renderJson,
  renderPlanPreview,
  renderPlanResult,
  formatPlanLines,
  formatDisplayPath,
  // Skills
  skillsDomain,
  initSkills,
  updateSkills,
  planSkillsSync,
  inspectInstalledSkills,
  detectInstalledSkillTargets,
  bundledSkillsDirectory,
  skillNames,
  skillDescription,
  collectSkillFiles,
  normalizeSkillsDir,
  skillsTargetDirectory,
  skillsTargetNames,
  isSkillsTarget,
  // UI
  uiDomain,
  initUiProject,
  addUiRegistryItem,
  inspectInstalledUiItems,
  planUiUpdate,
  updateUiItems,
  registryItemNames,
  registryCatalog,
  isRegistryItemName,
  closestRegistryItemName,
  createRegistryItem,
  bundledRegistryDirectory,
  resolveComponentsDirectory,
  // Memory
  memoryDomain,
  initMemory,
  planMemoryInit,
  checkMemorySetup,
  missingMemoryPackages,
  supportsUnflaggedNodeSqlite,
  memoryBackendNames,
  memoryBackendCatalog,
  isMemoryBackendName,
  detectInstalledMemoryBackends,
  detectRecommendedMemoryBackend,
  detectPrismaMajorVersion,
  detectDrizzleSchemaPath,
  detectPrismaSchemaPath,
  detectPrismaContractPath,
  defaultMemoryHelperPath,
  hasDrizzleMemorySchema,
  hasPrisma7MemoryModels,
  hasPrisma8MemoryModels,
  normalizeProjectRelativePath,
  validateEnvVarName,
  validatePrisma8ContractPath,
  renderMemoryHelperFile,
  renderPostgresEnvSection,
  renderSqliteGitignoreSection,
  buildDrizzleSchemaCliArgs,
  buildPrismaSchemaCliArgs,
  resolvePackageCliEntry,
  runDrizzleSchemaCli,
  runPrismaSchemaCli,
} from '@anvia/cli'
import type {
  CliConfig,
  CliRunOptions,
  CliRuntime,
  CommandContext,
  CommandDefinition,
  CommandOptionSpec,
  DomainDefinition,
  ParsedOptionValues,
  PackageManager,
  ProjectContext,
  UiFramework,
  CommandInvocation,
  ResolvedTsConfig,
  PromptAdapter,
  PromptOption,
  ActionPlan,
  EvaluatedPlanItem,
  PlanAction,
  PlannedActionStatus,
  PlanExecutionResult,
  WriteFileAction,
  PatchMarkedSectionAction,
  InstallPackagesAction,
  RunTaskAction,
  SkillsOptions,
  SkillsPlanResult,
  SkillsTarget,
  InstalledSkillReport,
  InstalledSkillFile,
  SkillFileStatus,
  UiInspectOptions,
  UiInitOptions,
  UiAddOptions,
  InstalledItemReport,
  InstalledItemFile,
  InstalledFileStatus,
  RegistryItemName,
  RegistryCatalogEntry,
  RegistryCss,
  AnviaRegistryItem,
  RegistryFile,
  MemoryInitOptions,
  MemoryPlanResult,
  MemoryCheckOptions,
  MemoryCheckReport,
  MemoryCheckItem,
  MemoryCheckStatus,
  MemoryBackendName,
  MemoryBackendCatalogEntry,
  PrismaMajorVersion,
  SchemaPlacementMode,
  MemoryTemplateOptions,
  DrizzleSchemaCliOptions,
  PrismaSchemaCliOptions,
} from '@anvia/cli'
```

Functions that write files, install packages, or spawn processes are marked below. Exceptions
propagate to programmatic callers.

## Program and router

| Export | Signature and behavior |
| --- | --- |
| `runCli` | `(args: string[], options?: CliRunOptions) => Promise<void>`. Runs the `anvia` program with the given arguments. Usage errors throw `CliUsageError`, and a cancelled prompt throws `CliCancelError`; the `anvia` binary maps them to exit codes `1` and `130`. |
| `createAnviaCli` | `(domains?: DomainDefinition[]) => { config: CliConfig; run(args, options?): Promise<void> }`. Builds the program with the default or custom command groups. |
| `anviaCliDomains` | `DomainDefinition[]`: `memoryDomain`, `uiDomain`, `skillsDomain`. |
| `cliPackageVersion` | `() => string`. Version from the package manifest. |
| `createCli` | `(config: CliConfig) => { config; run(args, options?) }`. Generic router for your own domains: global options, help, strict option parsing, and prompts. |
| `formatRootHelp`, `formatDomainHelp`, `formatCommandHelp` | Return help text for the root, a group, or a command. |
| `CliUsageError` | Error class for invalid commands and options. |

`CliRunOptions` accepts `cwd`, `interactive` (defaults to whether stdin and stdout are terminals),
`prompts`, `writeStdout`, `writeStderr`, and `setExitCode`. Inject them to run the program in tests
without a terminal:

```ts anvia-check
import { runCli } from '@anvia/cli'

const lines: string[] = []

await runCli(['skills', 'list', '--json'], {
  interactive: false,
  writeStdout: (line) => lines.push(line),
})
```

A domain is `{ name, label, description, commands }`; each `CommandDefinition` has `name`,
`description`, optional `usage` and `options` (`CommandOptionSpec`: `type`, `short`, `description`,
`valueName`), and `run(context: CommandContext): Promise<void>`. `CommandContext` provides
`runtime` (`CliRuntime`), `project` (`ProjectContext`), `positionals`, and parsed `values`.

## Project context and package manager

| Export | Signature and behavior |
| --- | --- |
| `detectProjectContext` | `(cwd?: string) => ProjectContext`. Reads `package.json` and project files: `cwd`, `packageManager`, `hasPackageJson`, `packageName`, `framework` (`next`, `vite`, or `unknown`), `hasTypeScript`, `installedAnviaPackages`, and `dependencies`. |
| `detectPackageManager` | `(cwd: string, manifest?) => PackageManager`. Uses the `packageManager` field, then lockfiles found walking upward, then `npm_config_user_agent`, then defaults to `pnpm`. |
| `packageInstallCommand` | `(pm, packages, { dev? }) => CommandInvocation`. Builds `npm install`, `pnpm add`, `yarn add`, or `bun add`, with the dev flag when requested. |
| `packageExecCommand` | `(pm, bin, args) => CommandInvocation`. Builds `npx`, `pnpm dlx`, `yarn dlx`, or `bunx`. |
| `installPackages` | `(cwd, pm, packages, { dev?, quiet? }) => void`. **Runs** the install command synchronously; does nothing for an empty list. |

## JSONC and tsconfig

| Export | Signature and behavior |
| --- | --- |
| `stripJsonc` | `(source: string) => string`. Removes line comments, block comments, and trailing commas. |
| `parseJsonc` | `<Value>(source: string) => Value`. Parses after `stripJsonc`. |
| `loadTsConfig` | `(cwd: string) => ResolvedTsConfig \| undefined`. Reads `tsconfig.json`, or `jsconfig.json`, follows relative and absolute `extends`, and returns `{ baseDir, baseUrl?, paths }`. Package-name `extends` is not followed. |

## Prompts

| Export | Signature and behavior |
| --- | --- |
| `createClackPrompts` | `() => PromptAdapter`. Interactive prompts powered by `@clack/prompts`. |
| `createPlainPrompts` | `(writeStdout, writeStderr) => PromptAdapter`. Writes messages to the given sinks; any `select`, `multiselect`, `confirm`, or `text` call throws. |
| `CliCancelError` | Thrown when the user cancels a prompt. |

`PromptAdapter` provides `intro`, `outro`, `cancel`, `note`, `info`, `success`, `warn`, `error`,
and async `select`, `multiselect`, `confirm`, and `text`. Options are `PromptOption`
(`{ value, label, hint? }`).

## Plans and output

Commands build a list of `PlanAction`s, evaluate them against disk, then preview or execute them.

| Export | Signature and behavior |
| --- | --- |
| `evaluatePlan` | `(actions: readonly PlanAction[]) => ActionPlan`. Compares actions with disk without writing. Duplicate paths keep the first action. |
| `executePlan` | `(plan, { cwd, packageManager, quiet? }) => Promise<PlanExecutionResult>`. **Writes** files, patches marked sections, **installs** packages, and runs tasks for every item that is not `unchanged`. |
| `emptyPlanExecutionResult` | `(items?) => PlanExecutionResult` with empty lists. |
| `formatPlanLines`, `formatDisplayPath` | Format plan items and paths relative to `cwd`. |
| `renderPlanPreview`, `renderPlanResult`, `renderJson` | Write a preview, a result, or a JSON payload through a `CliRuntime`. |

| Type | Shape |
| --- | --- |
| `PlanAction` | `WriteFileAction` (`kind: 'write-file'`, `path`, `content`, `mode?`, `overwrite?`), `PatchMarkedSectionAction` (`kind: 'patch-marked-section'`, `path`, `startMarker`, `endMarker`, `section`, `createHeader?`), `InstallPackagesAction` (`kind: 'install-packages'`, `packages`, `dev?`), or `RunTaskAction` (`kind: 'run-task'`, `description`, `run`). Each accepts an optional `group`; file actions also accept `label`. |
| `PlannedActionStatus` | `create`, `update`, `unchanged`, `skip`, `install`, or `run` |
| `EvaluatedPlanItem` | `{ action, status, path?, group?, detail, nextContent? }` |
| `ActionPlan` | `{ items, hasChanges, changeCount, skippedCount }` |
| `PlanExecutionResult` | `{ created, updated, skipped, installed, ran, items }` |

## Skills

| Export | Signature and behavior |
| --- | --- |
| `initSkills` | `(options?: SkillsOptions & { force? }) => Promise<SkillsPlanResult & { result: PlanExecutionResult }>`. **Writes** immediately. Differing files are skipped unless `force`. |
| `updateSkills` | `(options?: SkillsOptions & { apply? }) => Promise<SkillsPlanResult & { result?: PlanExecutionResult }>`. Returns the preview; **writes** only with `apply: true`. Without `targets`, uses the detected integrations. |
| `planSkillsSync` | `(options: SkillsOptions & { mode: 'init' \| 'update'; force? }) => SkillsPlanResult`. Plans without writing. |
| `inspectInstalledSkills` | `(options?: SkillsOptions) => InstalledSkillReport[]`. Compares canonical copies with the bundle. |
| `detectInstalledSkillTargets` | `(cwd?, { skillsDirectory? }) => SkillsTarget[]`. Detects existing `.claude/skills`, `.cursor/rules`, and `AGENTS.md` integrations for bundled skills. |
| `skillNames` | `({ skillsDirectory? }) => string[]`. Bundled skill names, sorted. |
| `skillDescription`, `collectSkillFiles` | Read a skill's description, or list its files relative to a root. |
| `bundledSkillsDirectory`, `skillsTargetDirectory`, `normalizeSkillsDir` | Resolve the bundled source, the absolute canonical directory, or a validated project-relative directory. Paths outside the project are rejected. |
| `skillsTargetNames`, `isSkillsTarget` | `['anvia', 'claude', 'codex', 'cursor', 'agents']` and its guard. |
| `skillsDomain` | The `skills` command group. |

`SkillsOptions` is `{ cwd?, dir?, skills?, skillsDirectory?, targets? }`. `skills` limits the
operation to named skills; unknown names throw. `SkillsPlanResult` is `{ report, targets, plan }`,
where `report` is `InstalledSkillReport[]` (`{ name, installed, complete, files }`, with per-file
`status` of `up-to-date`, `modified`, or `missing`) and `plan` is the `ActionPlan` to inspect:

```ts anvia-check
import { updateSkills } from '@anvia/cli'

const projectRoot = process.cwd()
const preview = await updateSkills({ cwd: projectRoot })

for (const item of preview.plan.items) {
  if (item.status === 'create' || item.status === 'update') console.log(item.status, item.path)
}
```

`projectRoot` is your project directory.

## UI

| Export | Signature and behavior |
| --- | --- |
| `initUiProject` | `(options?: UiInitOptions) => void`. **Runs** the bundled shadcn `init` synchronously. Options: `cwd`, `force`, `template` (`'next'` or `'vite'`), `quiet`. |
| `addUiRegistryItem` | `(name: RegistryItemName, options?: UiAddOptions) => void`. **Runs** shadcn `add` with a temporary registry file, which it removes afterward. shadcn **writes** component files and **installs** dependencies. Options: `cwd`, `force`, `quiet`. |
| `inspectInstalledUiItems` | `(options?: UiInspectOptions) => InstalledItemReport[]`. Compares installed files with the registry. Throws without a readable `components.json`. |
| `planUiUpdate` | `(options?) => { report, plan }`. Plans updates for installed items without writing. |
| `updateUiItems` | `(options?: UiInspectOptions & { apply? }) => Promise<{ report, plan, result? }>`. **Writes** differing and missing files only with `apply: true`. |
| `registryItemNames`, `isRegistryItemName`, `closestRegistryItemName` | Item names, guard, and a suggestion within an edit distance of two. |
| `registryCatalog` | `Record<RegistryItemName, RegistryCatalogEntry>` with `title`, `description`, `files`, and `hasRevealCss`. |
| `createRegistryItem` | `(name, { packageVersion?, registryDirectory? }) => AnviaRegistryItem`. Builds the shadcn registry JSON that pins `@anvia/react` to the bundled version. |
| `bundledRegistryDirectory`, `resolveComponentsDirectory` | Resolve the bundled registry, or the project's components directory from `components.json` and path aliases. |
| `uiDomain` | The `ui` command group. |

`UiInspectOptions` is `{ cwd?, items?, registryDirectory? }`. `InstalledItemReport` is
`{ name, installed, complete, files }`, where each file has `filename`, `path`, and `status`.

```ts anvia-check
import { updateUiItems } from '@anvia/cli'

const projectRoot = process.cwd()
const { plan } = await updateUiItems({ cwd: projectRoot, items: ['chat'] })

if (plan.hasChanges) {
  const { result } = await updateUiItems({ cwd: projectRoot, items: ['chat'], apply: true })
  console.log(result?.updated)
}
```

## Memory

| Export | Signature and behavior |
| --- | --- |
| `initMemory` | `(options: MemoryInitOptions & { dryRun? }) => Promise<MemoryPlanResult & { result? }>`. **Writes** the helper and patches files, **installs** missing packages, and **runs** the schema generator unless `dryRun`. |
| `planMemoryInit` | `(options: MemoryInitOptions, project?) => MemoryPlanResult`. Plans without writing. |
| `checkMemorySetup` | `(options?: MemoryCheckOptions) => MemoryCheckReport`. Read-only; does not connect to a database. `ok` is false when any check has status `fail`. |
| `missingMemoryPackages` | `(project, backend) => string[]`. `@anvia/core` and the backend package when missing from `package.json`. |
| `supportsUnflaggedNodeSqlite` | `(nodeVersion: string) => boolean`. True for Node 22.13+, 23.4+, and 24+. |
| `memoryBackendNames`, `memoryBackendCatalog`, `isMemoryBackendName` | `sqlite`, `postgres`, `drizzle`, `prisma`, with label, package name, and description. |
| `detectInstalledMemoryBackends`, `detectRecommendedMemoryBackend` | Backends found in dependencies, and the default: Drizzle, then Prisma, then PostgreSQL (`pg`), then SQLite. |
| `detectPrismaMajorVersion`, `detectDrizzleSchemaPath`, `detectPrismaSchemaPath`, `detectPrismaContractPath` | Detect the Prisma major version and schema or contract paths. |
| `defaultMemoryHelperPath` | `(project) => string`. Default helper path. |
| `hasDrizzleMemorySchema`, `hasPrisma7MemoryModels`, `hasPrisma8MemoryModels` | Test file content for the generated tables or models. |
| `normalizeProjectRelativePath`, `validatePrisma8ContractPath`, `validateEnvVarName` | Validate user input. Paths outside the project throw. |
| `renderMemoryHelperFile`, `renderPostgresEnvSection`, `renderSqliteGitignoreSection` | Render the helper file and the marked `.env.example` and `.gitignore` sections. |
| `buildDrizzleSchemaCliArgs`, `buildPrismaSchemaCliArgs`, `resolvePackageCliEntry` | Build arguments for, and locate, the `@anvia/memory-drizzle` or `@anvia/memory-prisma` package CLI in `node_modules`. |
| `runDrizzleSchemaCli`, `runPrismaSchemaCli` | **Run** that package CLI synchronously with Node. |
| `memoryDomain` | The `memory` command group. |

`MemoryInitOptions` is `{ backend, cwd?, outputPath?, dbPath?, envVar?, prismaVersion?, schemaPath?,
contractPath?, placement?, install?, runSchemaGenerator?, force?, quiet? }`; `placement` is
`'separate'` or `'append'`. `MemoryPlanResult` is `{ backend, outputPath, packagesToInstall, plan,
nextSteps }`. `MemoryCheckReport` is `{ ok, backends, checks }`, with each check
`{ id, status, message, hint? }`.

```ts anvia-check
import { checkMemorySetup, initMemory } from '@anvia/cli'

const projectRoot = process.cwd()
const preview = await initMemory({ cwd: projectRoot, backend: 'sqlite', dryRun: true })
console.log(preview.plan.items.map((item) => item.path), preview.nextSteps)

const report = checkMemorySetup({ cwd: projectRoot, backend: 'sqlite' })
if (!report.ok) console.log(report.checks.filter((check) => check.status === 'fail'))
```

## Changes from 1.5.x

| 1.5.x | 1.6.0 |
| --- | --- |
| `initializeProject(options)` | `initUiProject(options)` |
| `addRegistryItem(name, { overwrite })` | `addUiRegistryItem(name, { force })` |
| `inspectInstalledItems(options)` | `inspectInstalledUiItems(options)` |
| `updateInstalledItems(options)` returning `{ updated }` | `await updateUiItems({ ...options, apply: true })` returning `{ report, plan, result? }` |
| `initSkills()` and `updateSkills()` returning `SkillsWriteResult` synchronously | Async; return `SkillsPlanResult` plus `result` |
| `SkillsWriteResult`, `SkillsTargetResult`, `SkillsWriteMode` | Removed; inspect `plan.items` and `PlanExecutionResult` |
| Root `anvia init`, `anvia add`, `anvia update` | Removed; use `anvia ui init`, `anvia ui add`, `anvia ui update` |
| `ui add --overwrite` | `ui add --force` |
| `ui update --overwrite`, `skills update --force` | Removed; use `--apply` |

`createRegistryItem`, `registryItemNames`, `isRegistryItemName`, `closestRegistryItemName`,
`skillNames`, `skillsTargetNames`, `isSkillsTarget`, `bundledSkillsDirectory`,
`skillsTargetDirectory`, and the `Installed*` report types keep their names. See
[Releases](/packages/cli/releases).
