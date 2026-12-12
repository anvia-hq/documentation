# Releases

Reviewed source release: `1.3.1`. The entries below preserve notable v0 history.

## Changes in 1.3.1

Reviewed `1.3.0` → `1.3.1` against SDK source on 2026-12-12. Refreshes upstream runtime dependencies within their current major versions, including `redis` 6.4. No Anvia API changed.

## Changes in 1.3.0

Reviewed `1.2.1` → `1.3.0` against SDK source on 2026-12-12. Part of the RAG developer-experience release: bundled vector stores gain `delete({ documentIds })`, and their adapter clients gain `[Symbol.asyncDispose]()`. See [vector stores](/sdk/knowledges/vector-stores).

Reviewed `1.1.5` → `1.2.0` against SDK source on 2026-11-04. Added `ne`, `in` over tag fields, `gte`/`lte` over numeric fields, and n-ary `and`/`or`; undeclared fields and incompatible range/tag combinations are rejected. See [search and filters](/packages/redis/search-and-filters).

Notable releases include:

- `1.2.0` added `ne`, `in`, `gte`, and `lte` filter translation and n-ary `and`/`or`.
- `1.1.3` declared compatible workspace peer ranges so additive internal dependency releases do not force major releases of dependents.
- `1.1.2` refreshed runtime dependencies alongside the Core 1.1.2 update.
- `1.1.1` refreshed runtime dependencies alongside the Core 1.1.1 update.
- `1.0.10` through `1.0.4` refreshed runtime dependencies alongside the Core 1.0.x updates.
- `0.2.7` refreshed upstream runtime dependencies.
- `0.2.6` simplified optional query and result construction without behavior changes.
- `0.2.5` and `0.2.4` updated runtime dependencies.
- `0.2.3` aligned with refreshed core and schema-first pipeline work.
- `0.2.2` moved `@anvia/core` to peer dependencies.
- `0.2.0` introduced Redis hash storage and RediSearch HNSW retrieval.

See the complete [source changelog](https://github.com/anvia-hq/anvia/blob/main/packages/vector-redis/CHANGELOG.md).

## Changes in 1.2.1

Reviewed `1.2.0` → `1.2.1` against SDK source on 2026-11-23. Refreshes runtime dependencies.

## Changes through 1.1.4

Reviewed `1.1.3` → `1.1.4` against SDK source on 2026-10-15. Refreshed package READMEs with current overviews, quickstarts, and links to the detailed guides. Review the source changelog for any dependency changes included in your upgrade.

See the [source changelog](https://github.com/anvia-hq/anvia/blob/2322fcd9b00e4cb82166c7aca319454ee97abe4e/packages/vector-redis/CHANGELOG.md) for individual release entries. The reviewed version is a source baseline; consult npm for the currently published tag.
