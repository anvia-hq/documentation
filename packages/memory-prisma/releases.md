# Releases

Reviewed source release: `1.5.1`. The entries below preserve notable v0 history.

Notable package releases include:

- `1.5.1` is a dependency-only patch: moves the optional `temporal-polyfill` peer to `^1.0.9` as part of the SDK-wide dependency refresh. No Anvia API changed.
- `1.5.0` moved the Prisma 8 PostgreSQL target to `@prisma/orm-postgres 8.0.0-rc.28`, which requires the `prisma 8.0.0-rc.42` CLI and renames the client option `verifyMarker` to `verifyContractSignature`, and declared `temporal-polyfill ^1.0.8` as an optional peer. The reviewed package manifest also declares `@prisma/client >=7.10.1 <8.0.0`.
- `1.3.0` moved the Prisma 8 PostgreSQL target to `@prisma/orm-postgres 8.0.0-rc.20` with the `prisma 8.0.0-rc.27` CLI, and raised the Prisma 7 peer floor to `@prisma/client >=7.10.0 <8.0.0`.
- `1.2.1` fixed schema CLI invocation through package-manager symlinks and paths containing spaces or URL-special characters.
- `1.2.0` added the `/v8` entrypoint for Prisma 8 PostgreSQL memory, preserved Prisma 7 at the root entrypoint, made each Prisma runtime peer independently optional, and added explicit Prisma 8 initialization support.
- `1.1.3` declared compatible workspace peer ranges so additive internal dependency releases do not force major releases of dependents.
- `1.1.2` refreshed runtime dependencies alongside the Core 1.1.2 update.
- `1.1.1` bumped upstream runtime dependencies to their latest versions, aligned zod to `4.5.4`, and updated the Core dependency to `1.1.1`.
- `0.3.1` refreshed upstream runtime dependencies.
- `0.3.0` added compaction with atomic conflict detection and usage aggregation.
- `0.2.4` added optional read-only inspection.
- `0.2.2` preserved strict JSON metadata.
- `0.2.1` preserved tool-result names.
- `0.2.0` introduced the durable Prisma adapter family release.

Release entries are generated through Changesets. Consult the complete [source changelog](https://github.com/anvia-hq/anvia/blob/main/packages/memory-prisma/CHANGELOG.md) before migrating schema or changing peer versions.

## Changes in 1.5.0

Reviewed `1.4.1` → `1.5.0` against SDK source on 2026-12-12. The Prisma 8 PostgreSQL integration (`@anvia/memory-prisma/v8`) targets `@prisma/orm-postgres 8.0.0-rc.28`, which requires the `prisma@8.0.0-rc.42` CLI to emit a contract. The previous `8.0.0-rc.27` CLI fails on an rc.28 contract with `CLI.UNEXPECTED: Cannot use 'in' operator to search for 'kind' in typeChoice`. The client's contract-verification option is renamed from `verifyMarker` to `verifyContractSignature` (`'onFirstUse' | false`); existing Prisma 8 callers rename `verifyMarker: false` to `verifyContractSignature: false` with unchanged behavior. `/v8` now declares `temporal-polyfill ^1.0.8` as an optional peer. The tested CLI ships Composer `0.42.0`, which pins Alchemy `2.0.0-beta.87` and Effect `4.1.4` together, so the `alchemy@2.0.0-beta.83>@effect/*` overrides that earlier Prisma 8 CLIs needed are no longer required. The reviewed source also raises the Prisma 7 peer floor to `@prisma/client >=7.10.1 <8.0.0`; the 1.5.0 changelog entry does not list that change.

See the [source changelog](https://github.com/anvia-hq/anvia/blob/065825350d1eacc0d03aa6c8c87f34c2786d3252/packages/memory-prisma/CHANGELOG.md) for individual release entries.

## Changes in 1.4.1

Reviewed `1.3.0` → `1.4.1` against SDK source on 2026-11-23. Implements the versioned, idempotent memory contract with the `AgentMemoryWrite` model, and rejects non-positive list limits.

## Changes through 1.2.2

Reviewed `1.2.1` → `1.2.2` against SDK source on 2026-10-15. Refreshed package READMEs with current overviews, quickstarts, and links to the detailed guides. Review the source changelog for any dependency changes included in your upgrade.

See the [source changelog](https://github.com/anvia-hq/anvia/blob/2322fcd9b00e4cb82166c7aca319454ee97abe4e/packages/memory-prisma/CHANGELOG.md) for individual release entries. The reviewed version is a source baseline; consult npm for the currently published tag.
