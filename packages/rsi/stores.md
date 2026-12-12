# Stores

An `RsiStore` holds revisions, rollouts, run records, signals, eval receipts, cycles, and lease locks.
`@anvia/rsi` ships four implementations and a type-only contract for your own.

| Store | Import | Schema | Ownership |
| --- | --- | --- | --- |
| In-memory | `@anvia/rsi` (`InMemoryRsiStore`, `createInMemoryRsiStore`) | none | One process, lost on exit. Tests, prototypes, scripts. |
| SQLite | `@anvia/rsi/sqlite` (`SqliteRsiStore`, `createSqliteRsiStore`) | created and upgraded by the store | One host; several processes contend through SQLite locking. |
| Postgres | `@anvia/rsi/postgres` (`PostgresRsiStore`, `createPostgresRsiStore`) | `verify` (default) or `create` | Several hosts; distributed locks. |
| Drizzle | `@anvia/rsi/drizzle` (`DrizzleRsiStore`, `createDrizzleRsiStore`) | `verify` only; yours to migrate | Several hosts; distributed locks. |
| Prisma | `@anvia/rsi/prisma` (`PrismaRsiStore`, `createPrismaRsiStore`) | `verify` only; yours to migrate | Several hosts; distributed locks. |

The in-memory store is the default when `createRsi()` receives no `store`. It is a correct implementation of the
contract, including lease acquisition and expiry, but nothing survives the process.

## SQLite

```ts
import { createSqliteRsiStore } from '@anvia/rsi/sqlite'

const store = createSqliteRsiStore({ path: './anvia-rsi.sqlite' })
```

`path` is required and must not be blank; `:memory:` works for tests. The store opens `bun:sqlite` on Bun or `node:sqlite` on Node.js, chosen from the runtime with no configuration, sets
`busy_timeout = 5000`, `journal_mode = WAL`, and `synchronous = FULL`, then creates or upgrades its tables at
schema version **2** inside a transaction. Both `new SqliteRsiStore({ path })` and
`createSqliteRsiStore({ path })` are supported. The SQLite runtime requires Bun 1.3.14 or newer or Node.js 22.16 or newer, which is why the
subpath exists: the root never loads a SQLite driver.

SQLite suits a single-host deployment where the refinement loop and the agent run in the same service. There is
no read-only mode and no cross-process coordination beyond the database's own locking; a distributed lock held
by a crashed process expires on its own.

## Postgres

```ts
import { createPostgresRsiStore, postgresSchemaSql } from '@anvia/rsi/postgres'

const store = createPostgresRsiStore(
  { connectionString: process.env.DATABASE_URL! },
  { schema: 'create' },
)
```

The constructor takes `{ pool }` or `{ connectionString }`. A caller-supplied `pool` is never ended by
`close()`; a pool created from a connection string is. Revision status transitions run inside
`BEGIN` / `SELECT ... FOR UPDATE` / `COMMIT`, and evolution and rollout locks use an atomic
`ON CONFLICT DO UPDATE` so several hosts can coordinate.

`schema: 'verify'` (the default) checks that all required tables exist at the supported version and never
alters them. `schema: 'create'` runs idempotent `CREATE TABLE IF NOT EXISTS` statements first. For external
migration tooling, `postgresSchemaSql` and `POSTGRES_DDL` expose the same statements, `SQL_SCHEMA_VERSION` is
the supported version, and `SQL_TABLES` lists the eight tables:

`anvia_rsi_meta`, `anvia_rsi_revisions`, `anvia_rsi_rollouts`, `anvia_rsi_runs`, `anvia_rsi_signals`,
`anvia_rsi_eval_receipts`, `anvia_rsi_cycles`, `anvia_rsi_locks`.

## Drizzle

```ts
import { anviaRsiTables, createDrizzleRsiStore } from '@anvia/rsi/drizzle'

const store = createDrizzleRsiStore(db)
```

`db` is any Drizzle PostgreSQL database exposing `execute()` and `transaction()`. Re-export `anviaRsiTables`
from your Drizzle schema and generate migrations with your normal `drizzle-kit` workflow; the individual
`pgTable` definitions are also exported (`anviaRsiMeta`, `anviaRsiRevisions`, `anviaRsiRollouts`,
`anviaRsiRuns`, `anviaRsiSignals`, `anviaRsiEvalReceipts`, `anviaRsiCycles`, `anviaRsiLocks`).
`DrizzleRsiStore` always verifies and never creates, so `DrizzleRsiStoreOptions` omits `schema`.

## Prisma

```ts
import { createPrismaRsiStore, prismaRsiSchema } from '@anvia/rsi/prisma'

const store = createPrismaRsiStore(prisma, { transaction: { timeout: 30_000 } })
```

`prismaRsiSchema` is the `schema.prisma` model text to paste into your schema, and `prismaRsiModelNames` lists
the model names. The store talks raw SQL through `$queryRawUnsafe` and runs transactions through
`$transaction`; `transaction.maxWait` defaults to 10,000 ms and `transaction.timeout` to 60,000 ms. Like the
Drizzle adapter it only verifies the schema.

## Custom stores

`RsiStore` is a public, type-only contract; implement it to use Redis, DynamoDB, or an internal service.

```ts
interface RsiStore {
  getRevision(revisionId: string): Promise<HarnessRevision | undefined>
  listRevisions(agentId: string, limit?: number, filter?: ListScopeFilter): Promise<readonly HarnessRevision[]>
  putRevision(revision: HarnessRevision): Promise<void>
  updateRevisionStatus(
    revisionId: string,
    status: RevisionStatus,
    options?: { readonly rejectionReason?: string | undefined; readonly updatedAt: string },
  ): Promise<void>
  getRollout(agentId: string, scopeKey?: string): Promise<RolloutState | undefined>
  listRollouts(agentId: string): Promise<readonly RolloutState[]>
  putRollout(rollout: RolloutState): Promise<void>
  deleteRollout(agentId: string, scopeKey: string): Promise<void>
  putRun(run: RsiRunRecord): Promise<void>
  getRun(runId: string): Promise<RsiRunRecord | undefined>
  listRuns(options: ListRunsOptions): Promise<readonly RsiRunRecord[]>
  putSignal(signal: RsiSignalRecord): Promise<void>
  listSignals(options: {
    readonly agentId: string
    readonly revisionId?: string | undefined
    readonly runIds?: readonly string[] | undefined
    readonly since?: string | undefined
    readonly limit?: number | undefined
  }): Promise<readonly RsiSignalRecord[]>
  putEvalReceipt(receipt: RsiEvalReceipt): Promise<void>
  getLatestEvalReceipt(revisionId: string): Promise<RsiEvalReceipt | undefined>
  listEvalReceipts(agentId: string, limit?: number): Promise<readonly RsiEvalReceipt[]>
  putCycle(cycle: RsiCycleRecord): Promise<void>
  listCycles(
    agentId: string,
    options?: {
      readonly since?: string | undefined
      readonly limit?: number | undefined
      readonly scopeKey?: string | undefined
      readonly allScopes?: boolean | undefined
    },
  ): Promise<readonly RsiCycleRecord[]>
  acquireLock(key: string, owner: string, ttlMs: number, now: Date): Promise<RsiLockLease | undefined>
  getLock?(key: string, now?: Date): Promise<RsiLockLease | undefined>
  releaseLock(key: string, owner: string): Promise<void>
  close?(): Promise<void>
}
```

Requirements the runtime depends on:

- `acquireLock` must be atomic. Calling it again with the same `owner` extends `expiresAt` (heartbeat
  renewal); another holder with an unexpired lease yields `undefined`.
- `putSignal` must upsert by `id`, so repeated feedback for one run replaces the earlier record.
- `listRuns` must honour `revisionId`, `role`, `scopeKey`, `globalOnly`, `since`, and `limit`, and return newest
  first. `globalOnly: true` restricts results to unscoped runs.
- `listCycles` with `allScopes: true` spans scopes; without a `scopeKey` it means the global scope.
- Returned values should be detached copies; the runtime stores and mutates nothing it receives.
- `close()` closes the underlying connection when present; `rsi.close()` calls it.

Store failures are surfaced to the caller as thrown errors — usually `RsiStorageError` for adapters. There is no
retry or failover inside the package.

## Versions and migrations

The SQL adapters share schema version **2**. `SqliteRsiStore` upgrades its own file; `PostgresRsiStore` verifies
unless you pass `schema: 'create'`; Drizzle and Prisma never touch your schema. Downgrading a store is not
supported: an older release reading a newer schema fails verification.

## Application-owned responsibilities

Hosting, credentials, backups, retention and pruning of run records and traces, migrations for Drizzle and
Prisma, and network access policy are all yours. The store holds prompts, model output, and tool arguments;
keep it in application-private storage and prune it on your own schedule.
