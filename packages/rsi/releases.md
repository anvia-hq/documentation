# Releases

The reviewed source release is `@anvia/rsi` **0.4.0**. The package is **pre-1.0** and outside the stable v1
boundary: minor releases may rename options, change stored records, or change defaults. Pin an exact version in
production and review upgrades deliberately.

## Changes in 0.4.0

Reviewed `0.3.1` → `0.4.0` against SDK source on 2026-12-12. `@anvia/rsi/sqlite` now also runs on Bun. `SqliteRsiStore` and `createSqliteRsiStore` pick `bun:sqlite` when they run under Bun and `node:sqlite` on Node.js, with no configuration or new option. The requirement is Bun 1.3.14 or newer (`bun:sqlite`) or Node.js 22.16 or newer (`node:sqlite`), which matches the package's `engines` field. Store APIs, options, and schema version 2 are unchanged, and no Bun-specific behavior was added. The SDK's Bun compatibility suite covers revisions, rollouts, and lease locks in the SQLite store.

## Changes in 0.3.1

Reviewed `0.3.0` → `0.3.1` against SDK source on 2026-12-12. Part of the SDK-wide dependency refresh of upstream runtime dependencies within their current major versions. For this package it raised the optional `drizzle-orm` peer floor to `>=0.45.4` and the optional `@prisma/client` peer floor to `>=7.10.1`. No Anvia API changed.

The version below is a source baseline, not a live npm-tag query. Consult npm for the currently published tag
before promising an install.

| Version | Summary |
| --- | --- |
| `0.4.0` | Added Bun support to `@anvia/rsi/sqlite`: `bun:sqlite` is selected automatically under Bun and `node:sqlite` on Node.js. Requires Bun 1.3.14 or newer or Node.js 22.16 or newer. No store API or schema changes. |
| `0.3.1` | Dependency refresh: raised the optional `drizzle-orm` peer floor to `>=0.45.4` and `@prisma/client` to `>=7.10.1`. No Anvia API changes. |
| `0.3.0` | Adds `createRsiAdmin()` for control-plane, API, and dashboard work without a model or harness; typed `evolve({ onProgress })` phases (`triaging`, `coaching`, `evaluating_static`, `evaluating_replay`, `decided`); `reconcileStaleEvaluations()`, `getEvolutionLock()`, `store.getLock()`, `evolve({ throwOnLockConflict })`, and a structured `RsiLockError`; billable coach token budgeting (`coachTokenBudgetMode`, `cachedInputTokenWeight`, `computeEffectiveCoachTokens()`); `minBaselineTokensForCostGate` and `maxTokenDeltaAllowance` on the promotion policy; `createOfflineToolTransform()` and `evals.isolation`; `rsi.getEvolveReadiness()`; `memoryRunId` on run records; and configurable observer trace bounds (`coach.maxToolSteps`, `coach.maxSnippetLength`, `coach.maxToolTraceLength`). Signal upserts by `id`, explicit feedback keyed `feedback:<runId>`, and evolution evidence selected across the champion lineage while excluding consumed `evidenceRunIds`. |
| `0.2.0` | Adds Postgres, Drizzle, and Prisma stores plus distributed lease locks; deterministic trace-to-eval replay with fail-closed recorded tool stubs; layered per-tenant overrides (`code → global → scopeKey`) with scoped rollouts, budgets, and locks (`setScopeOverride`, `clearScope`, `listRollouts`, `evolve({ scopeKey })`); `evolvable.custom` surfaces via `defineCustomValue` and `defineCustomCollection`; lazy `delivery: "tool"` virtual skills; and the `@anvia/rsi/protocol`, `@anvia/rsi/http`, and `@anvia/rsi/client` subpaths. |
| `0.1.0` | First release with only the root and `./sqlite` subpaths: bounded harness specifications, redacted run and implicit signal capture, Coach patch proposals with rejection memory, `@anvia/core/evals` gating, manual/canary/auto rollout with circuit-breaker rollback, and in-memory plus SQLite stores. |

## `0.2.0` in more detail

Source released as `0.2.0` at `8c37df3b`; `0.1.0` at `752ed854` exposed two subpaths, and `0.2.0` added six.
Reviewed against the SDK source on 2026-12-05.

- **Stores.** `@anvia/rsi/postgres` over a `pg` pool or connection string with idempotent DDL,
  `@anvia/rsi/drizzle` with `anviaRsiTables`, `@anvia/rsi/prisma` with `prismaRsiSchema`. Evolution and rollout
  mutations coordinate through store leases, so several hosts can share one database.
- **Replay.** Records failing production runs as eval cases, replays them against baseline and candidate with
  recorded tool stubs that never call a live tool, and detaches MCP servers and memory writes during replay.
- **Scopes.** A scope override is a patch over the live global champion, so tenant configuration tracks global
  improvements instead of forking from them.
- **Custom surfaces.** `defineCustomValue` and `defineCustomCollection` extend the evolvable surface with your own
  Zod-validated domain data, including an `apply()` hook that can contribute tools, context, and instructions.
- **API and UI.** A Web Standard HTTP handler, a browser-safe typed client, and pure view-model helpers for
  diffs, receipts, rollout status, and revision lineage.

## `0.3.0` upgrade notes

- `evolve()` now reports progress through `onProgress` and exposes `throwOnLockConflict`; a lock conflict still
  returns a `skipped` cycle record by default.
- `RsiLockError` carries `lockKey`, `holderId`, and `expiresAt`; HTTP maps it to `423` with `lock_conflict`.
- An interrupted cycle leaves nothing to clean up by hand: call `reconcileStaleEvaluations()` from a maintenance
  job, or rely on the automatic reconciliation at the start of every `evolve()`.
- Coach budgeting gained modes. `coachTokenBudgetMode` defaults to `'billable'`, which charges cached input
  tokens at `cachedInputTokenWeight` (`0.1`) rather than their full count; a ceiling that used to pass under raw
  totals may now pass more easily, and `'total'` restores the old arithmetic.
- `evals.isolation` defaults to off; turning on `disableLiveTools` also strips MCP servers from static eval
  agents unless you pass `disableMcpServers: false`.
- Reruns are cheaper and better targeted: explicit feedback is upserted per run, evidence already used by an
  ancestor revision is not re-tendered, and readiness can be checked before a cycle starts.

Because the package is pre-1.0, treat the changelog in the SDK source as the authority for a specific version and
re-run your own eval suite after upgrading. The store schema for the SQL adapters is version **2** in this
release line; downgrading a store is not supported.

## Related packages

- `@anvia/core` supplies agents, observability, redaction, and `@anvia/core/evals`; `@anvia/rsi` declares it as a
  `workspace:^` peer (core `1.27.1` reviewed) and expects a matching release.
- `@anvia/rsi` requires `zod ^4.6.7`.
- `@anvia/cli` `1.8.0` added the RSI UI registry items (`rsi-feedback`, `rsi-diff`, `rsi-rollout`,
  `rsi-approvals`, `rsi-console`) built on `@anvia/rsi/client` and `@anvia/rsi/protocol`. See
  [CLI components](/packages/cli/components).
