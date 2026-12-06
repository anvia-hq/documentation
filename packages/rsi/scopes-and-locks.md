# Scopes and locks

A `scopeKey` is an application-defined partition — a tenant, a workspace, a customer tier — that gets its own
configuration layer, its own rollout, and its own evolution lease. `undefined` means the global layer.

## Layered configuration

The effective config for a run resolves in three layers:

```text
code initial config  →  global champion revision  →  scopeKey override patch
```

`resolveLayeredConfig({ harness, revision, globalChampionConfig })` is the function that does it, and it is
exported for tooling:

- A global revision supplies its own `config`.
- A scoped revision with an `overridePatch` applies that patch to the **global champion's** current config, so
  a tenant keeps its narrow override while inheriting every global improvement underneath it.
- A scoped revision without an override patch (or whose patch no longer applies) uses its stored `config`,
  revalidated against the current bounds and falling back to the code initial config.
- `RsiRunMetadata.effectiveLayer` reports `"global"` or `"scope"` for every run.

Scope keys are normalized: surrounding whitespace is trimmed, and a blank or NUL-containing key throws
`RsiBoundsError`. `normalizeScopeKey(scopeKey)` exposes the same normalization. Storage uses `""` for the global
layer internally, so `''` is never a valid tenant key.

## How a scope starts

A scope has no rollout until something creates one. Until then:

- `rsi.getRollout({ scopeKey })` returns a synthesized rollout that inherits the **live** global champion.
- `resolveRevision()` / `generate()` route the scope to the global champion, live, so a global promotion reaches
  every tenant that has no scoped champion.
- `rsi.getRollout()` for a scope that has a rollout whose `championId` points at a global revision is treated the
  same way: it inherits.

`bootstrap({ scopeKey })` creates an empty scoped rollout that inherits the global champion; it is idempotent.
`setScopeOverride()`, `evolve({ scopeKey })`, and the rollout mutations create one when they need it.

## Set and clear an override

```ts
const revision = await rsi.setScopeOverride(
  'tenant-acme',
  { toolDescriptions: { searchOrders: 'Only Acme order prefixes (AC-*).' }, maxTurns: 8 },
  { rationale: 'Acme uses prefixed order numbers', evaluate: true, directPromote: false },
)
```

`setScopeOverride(scopeKey, patch, { rationale?, evaluate?, directPromote? })`:

1. Refuses with `RsiStateError` while the scope has an active canary.
2. Applies the patch to the scope's current effective config, validates it against the declared bounds, and
   stores a scoped revision with `overridePatch` computed against the global champion, `baseGlobalRevisionId`
   set, `parentId` set to the current live champion, and rationale defaulting to `Scoped override for
   "<scopeKey>".`.
3. With `evaluate: true`, runs the same eval gate as `evolve()` (`status: 'evaluating'`, then a receipt). A
   failed verdict stores the revision as `rejected` and returns it.
4. Promotes the revision to the scope's champion unless `directPromote: false`, in which case it stays
   `pending_approval` for `approve()`.

So the default is an immediate scoped change and `directPromote: false` is the review path. A concurrent change to
the global champion or the scope rollout during `evaluate: true` parks the candidate at `pending_approval` and
throws `RsiStateError`, rather than silently overriding it.

```ts
await rsi.clearScope('tenant-acme')
```

`clearScope(scopeKey)` marks the scoped champion and canary `superseded`, deletes the scoped rollout, and
returns the scope to inheriting the global champion. It is idempotent; a scope with no rollout returns quietly.
Stored scoped revisions remain in the store and are still visible through `listRevisions({ allScopes: true })`.

## Inventory

```ts
const rollouts = await rsi.listRollouts()          // every scope with a rollout, plus the global one
const scoped = await rsi.listRevisions(50, { scopeKey: 'tenant-acme' })
const everything = await rsi.listRevisions(50, { allScopes: true })
const cycles = await rsi.store.listCycles(rsi.agentId, { allScopes: true, limit: 25 })
```

`ListScopeFilter` is `{ scopeKey?, allScopes? }`. Without either field, listing means the global scope. The same
convention applies to the store's `listCycles` and `listRuns` (`globalOnly: true` restricts runs to unscoped
records).

## Leases

Every mutation that must not race uses a store-backed lease. The keys are:

| Kind | Key |
| --- | --- |
| Global evolution | `buildScopedLockKey('evolve', agentId, undefined)` → `evolve:<agentId>` |
| Scoped evolution | `buildScopedLockKey('evolve', agentId, scopeKey)` → `evolve:<agentId>:scope:<scopeKey>` |
| Rollout mutation | the same with `'rollout'` as the kind |

Agent ids and scope keys are URI-encoded inside the key, so the composite is unambiguous.

`RsiStore.acquireLock(key, owner, ttlMs, now)` is the contract: it returns a lease or `undefined` when another
owner holds an unexpired one, and calling it again with the same owner extends `expiresAt`. During a cycle the
runtime renews at roughly a third of `budgets.lockTtlMs`; if renewal fails the cycle stops treating itself as the
owner and parks its candidate at `pending_approval` rather than promoting.

```ts
const lease = await rsi.getEvolutionLock({ scopeKey: 'tenant-acme' })
// { key, owner, expiresAt } | undefined
```

`getEvolutionLock()` reads the current lease and is safe from any process. `store.getLock?()` is optional in the
contract; stores that omit it simply cannot report a lease.

## Recovering from a crashed worker

A worker that dies mid-cycle leaves a revision in `evaluating` and lets its lease expire. The revision never
serves traffic and cannot be promoted, but it stays in the listing as an unfinished evaluation and confuses
dashboards, readiness counts, and lineage.

```ts
const result = await rsi.reconcileStaleEvaluations({
  scopeKey: 'tenant-acme',
  rejectionReason: 'Worker restarted',
  maxAgeMs: 3_600_000,
})

console.log(result.lockHeld, result.reconciledRevisionIds)
// false [ 'rev_...' ]
```

`reconcileStaleEvaluations({ scopeKey?, rejectionReason?, maxAgeMs? })` takes a short lease (30 seconds), so it
returns `{ scopeKey, lockHeld: true, lock, reconciledRevisionIds: [] }` without touching anything while a live
worker is mid-cycle. When it holds the lease it rejects:

- `evaluating` revisions with a non-empty `evidenceRunIds` — interrupted evolution candidates,
- with `maxAgeMs`, any `evaluating` revision updated longer ago than that — including interrupted
  `setScopeOverride({ evaluate: true })` runs.

The default reason is `Interrupted before evaluation completed.` `evolve()` performs the same reconciliation
(without `maxAgeMs`) at the start of each cycle, and `reconcileStaleEvaluatingRevisions({ store, agentId,
scopeKey?, rejectionReason?, maxAgeMs?, limit?, now })` is exported for your own maintenance jobs.

## Budgets are per scope

`budgets.maxCyclesPerDay` counts non-`skipped` cycles for the scope in the trailing 24 hours, and
`budgets.cooldownAfterPromotionMs` / `cooldownAfterRollbackMs` are stored on the scope's own rollout. One
aggressive tenant cannot consume another tenant's cycle budget, and pausing one scope leaves the others running.

## Application-owned responsibilities

Tenant identity is yours: a `scopeKey` is a label, not an authorization token. The runtime never infers a scope
from credentials, so every entry point — `generate`, `evolve`, `checkRollouts`, the HTTP routes — must be given a
scope you have already authorized for that caller. Verify revision ownership before acting on a revision id
inside a tenant-scoped authorizer.
