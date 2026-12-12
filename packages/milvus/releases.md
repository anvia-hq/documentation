# Releases

Reviewed source release: `1.3.1`. The entries below preserve notable v0 history.

## Changes in 1.3.1

Reviewed `1.3.0` → `1.3.1` against SDK source on 2026-12-12. Refreshes upstream runtime dependencies within their current major versions, including `@zilliz/milvus2-sdk-node` 3.0.11. No Anvia API changed.

## Changes in 1.3.0

Reviewed `1.2.2` → `1.3.0` against SDK source on 2026-12-12. Part of the RAG developer-experience release: bundled vector stores gain `delete({ documentIds })`, and their adapter clients gain `[Symbol.asyncDispose]()`. See [vector stores](/sdk/knowledges/vector-stores).

Reviewed `1.1.5` → `1.2.0` against SDK source on 2026-11-04. Added native `ne`, `in`, `gte`, and `lte` filters and n-ary `and`/`or`; empty or null `in` lists, invalid keys, and non-finite numbers are rejected. See [search and filters](/packages/milvus/search-and-filters).

Notable releases include:

- `1.2.0` added native `ne`, `in`, `gte`, and `lte` filter translation and n-ary `and`/`or`.
- `1.1.3` declared compatible workspace peer ranges so additive internal dependency releases do not force major releases of dependents.
- `1.1.2` refreshed runtime dependencies alongside the Core 1.1.2 update.
- `1.1.1` bumped upstream runtime dependencies, aligned zod to 4.5.4 across workspaces, and updated to the Core 1.1.1 dependency.
- `1.0.11` refreshed runtime dependencies alongside the Core 1.0.10 update.
- `1.0.10` included the metadata-filter security fix (filter-key validation in Boolean expressions): filter keys must be plain identifiers, must not use reserved expression keywords as path segments, and numeric values must be finite, so hostile filter input fails fast with a descriptive error.
- `1.0.9` through `1.0.4` refreshed runtime dependencies alongside the Core 1.0.x updates.
- `0.3.8` refreshed upstream runtime dependencies.
- `0.3.7` simplified optional query and result construction without behavior changes.
- `0.3.6` aligned with refreshed core and schema-first pipeline work.
- `0.3.5` moved `@anvia/core` to a peer dependency.
- `0.3.0` introduced the Milvus adapter with filter translation, multi-embedding support, and `asTool()`.

See the complete [source changelog](https://github.com/anvia-hq/anvia/blob/main/packages/vector-milvus/CHANGELOG.md).

## Changes in 1.2.2

Reviewed `1.2.0` → `1.2.2` against SDK source on 2026-11-23. Rejects metadata keys that collide with reserved `id` and `vector` fields; refreshes dependencies.

## Changes through 1.1.5

Reviewed `1.1.3` → `1.1.5` against SDK source on 2026-10-15. Refreshed package guidance and updated the Milvus client dependency. Check the source changelog alongside server compatibility.

See the [source changelog](https://github.com/anvia-hq/anvia/blob/2322fcd9b00e4cb82166c7aca319454ee97abe4e/packages/vector-milvus/CHANGELOG.md) for individual release entries. The reviewed version is a source baseline; consult npm for the currently published tag.
