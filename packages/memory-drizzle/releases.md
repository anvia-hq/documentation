# Releases

Reviewed source release: `1.2.2`. The entries below preserve notable v0 history.

Notable package releases include:

- `1.2.2` raised the `drizzle-orm` peer floor to `>=0.45.4 <1.0.0`.
- `1.1.3` declared compatible workspace peer ranges so additive internal dependency releases do not force major releases of dependents.
- `1.1.2` refreshed runtime dependencies alongside the Core 1.1.2 update.
- `1.1.1` refreshed runtime dependencies alongside the Core 1.1.1 update.
- `0.4.0` added the dry-run-first `init` CLI with generated-file, marker, conflict, and overwrite protection.
- `0.3.0` added compaction with atomic conflict detection and usage aggregation.
- `0.2.3` added read-only inspection.
- `0.2.1` preserved strict JSON metadata.
- `0.2.0` established the durable adapter contract.
- `0.1.0` introduced the Drizzle store and PostgreSQL table exports.

Read the complete [source changelog](https://github.com/anvia-hq/anvia/blob/main/packages/memory-drizzle/CHANGELOG.md) before regenerating schema or upgrading peer dependencies.

## Changes in 1.2.2

Reviewed `1.2.1` → `1.2.2` against SDK source on 2026-12-12. Raises the `drizzle-orm` peer floor to `>=0.45.4 <1.0.0`. The adapter's public API, generated schema exports, and store behavior are unchanged.

See the [source changelog](https://github.com/anvia-hq/anvia/blob/065825350d1eacc0d03aa6c8c87f34c2786d3252/packages/memory-drizzle/CHANGELOG.md) for individual release entries.

## Changes in 1.2.1

Reviewed `1.1.5` → `1.2.1` against SDK source on 2026-11-23. Implements the versioned, idempotent memory contract with `agent_memory_writes`, and rejects non-positive list limits.

## Changes through 1.1.5

Reviewed `1.1.3` → `1.1.5` against SDK source on 2026-10-15. Refreshed package READMEs with current overviews, quickstarts, and links to the detailed guides. Review the source changelog for any dependency changes included in your upgrade.

See the [source changelog](https://github.com/anvia-hq/anvia/blob/2322fcd9b00e4cb82166c7aca319454ee97abe4e/packages/memory-drizzle/CHANGELOG.md) for individual release entries. The reviewed version is a source baseline; consult npm for the currently published tag.
