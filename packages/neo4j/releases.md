# Releases

The reviewed source release is `@anvia/neo4j` **1.2.1**.

## Changes in 1.2.1

Reviewed `1.2.0` → `1.2.1` against SDK source on 2026-12-05. Adds `"default"` export conditions so `require(esm)` and CJS loaders such as `drizzle-kit` resolve the package entrypoints, and accepts Neo4j 2026's `NODE_PROPERTY_UNIQUENESS` constraint type alongside `UNIQUENESS` during managed graph constraint validation.

## Changes in 1.1.9

Reviewed `1.1.5` → `1.1.9` against SDK source on 2026-11-23. Refreshes runtime dependencies.

## Changes through 1.1.5

Reviewed `1.1.4` → `1.1.5` against SDK source on 2026-10-15. Refreshed package READMEs with current overviews, quickstarts, and links to the detailed guides. Review the source changelog for any dependency changes included in your upgrade.

See the [source changelog](https://github.com/anvia-hq/anvia/blob/a778f7f44bef2474d13c2ee227f44301471fa5d4/packages/graph-neo4j/CHANGELOG.md) for individual release entries. The reviewed version is a source baseline; consult npm for the currently published tag.

| Version | Summary |
| --- | --- |
| `1.2.1` | Added `"default"` export conditions for `require(esm)` and CJS loaders, and accepted Neo4j 2026's `NODE_PROPERTY_UNIQUENESS` constraint type in managed graph constraint validation. |
| `1.1.4` | Updated upstream runtime and schema dependencies and aligned with Graph `1.1.4`. |
| `1.1.3` | Declared compatible workspace peer ranges so additive internal dependency releases do not force major releases of dependents. |
| `1.1.2` | Moved zod to peerDependencies (`^4.4.0`), plus dependency updates. |
| `1.1.1` | Bumped upstream runtime dependencies and aligned zod to 4.5.4, updating the Core dependency to `1.1.1` and the Graph dependency to `1.1.1`. |
| `1.0.12` | Updated the Core dependency to `1.0.10` and the Graph dependency to `1.0.12`. |
| `1.0.11` | Updated the Core dependency to `1.0.9` and the Graph dependency to `1.0.11`. |
| `1.0.10` | Added property-level graph-extraction conflict resolution with structured warnings and errors, durable ingestion receipts with optional graph-plus-vector orchestration, explorer source provenance, and shared-resource tenant namespaces. |
| `1.0.9` | Updated the Core dependency to `1.0.8` and the Graph dependency to `1.0.9`. |
| `1.0.8` | Updated the Core dependency to `1.0.7` and the Graph dependency to `1.0.8`. |
| `1.0.7` | Updated the Core dependency to `1.0.6` and the Graph dependency to `1.0.7`. |
| `1.0.6` | Updated the Core dependency to `1.0.5` and the Graph dependency to `1.0.6`. |
| `1.0.5` | Updated the Core dependency to `1.0.4` and the Graph dependency to `1.0.5`. |
| `1.0.4` | Adopted the shared raw-text ingestion and reusable graph/vector embedding helpers. |
| `1.0.3` | Adopted provider-neutral schemas and Agent tools, added portable bounded exploration, and aligned retrieval with the shared graph contracts. |
| `1.0.2` | Updated for explicit cancelled-run finalization in Core. |
| `1.0.1` | Refreshed supported upstream dependencies. |
| `1.0.0` | Introduced schema-first extraction, managed and existing graph registrations, document-scoped writes, vector/hybrid retrieval, bounded traversal, provenance evidence, and Agent graph search. |

Review the package [source](https://github.com/anvia-hq/anvia/tree/main/packages/graph-neo4j) and [changelog](https://github.com/anvia-hq/anvia/blob/main/packages/graph-neo4j/CHANGELOG.md).
