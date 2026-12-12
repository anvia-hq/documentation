# Schema and migrations

The CLI defaults to a dry run. With `--write`, it creates `prisma/models/anvia-memory.prisma` beside the resolved schema:

```sh
npx @anvia/memory-prisma init --schema prisma/schema.prisma
npx @anvia/memory-prisma init --schema prisma/schema.prisma --write
```

Use `--append-to-schema` when your Prisma setup does not load split schema files. The command warns before modifying the main schema, rejects conflicting model names, and only replaces its own generated marker block with `--force`.

After review, run `prisma validate`, create a migration, and regenerate the client. The runtime does not apply DDL.

`anvia memory init prisma` from [`@anvia/cli`](/packages/cli/memory) 1.6.0+ runs this generator with `--prisma-version` and `--write`, passing `--schema`/`--append-to-schema` for Prisma 7 or `--contract`/`--append-to-contract` for Prisma 8, and `--force`.

The generated models are `AgentMemorySession`, `AgentMemoryMessage`, `AgentMemoryError`, and, for versioned
writes and durable recorded memory, `AgentMemoryWrite` (`agent_memory_writes`). A store without that model
rejects `idempotencyKey` with an explanatory error, so regenerate and migrate before enabling versioned writes.
`AgentMemorySession.compactionState` is nullable JSON containing the latest summary checkpoint and
canonical message boundary; compaction does not remove covered messages. Existing installations
must generate and deploy the additive field migration, then regenerate Prisma Client.

If you change model delegate names or shapes, pass explicit `delegates` to `PrismaMemoryStore` and
retain all required fields and unique constraints. Follow the [source changelog](https://github.com/anvia-hq/anvia/blob/main/packages/memory-prisma/CHANGELOG.md) for schema-affecting changes.

## Prisma 8 contracts

Select Prisma 8 explicitly and provide one PSL contract path:

```sh
pnpm exec anvia-memory-prisma init \
  --prisma-version 8 \
  --contract src/prisma/contract.prisma \
  --write
```

Use `--append-to-contract` for an existing contract and `--force` only to replace a previously
generated Anvia block. Prisma 8 uses `--contract` and `--append-to-contract`; Prisma 7 uses
`--schema` and `--append-to-schema`. The CLI rejects mixed version flags, conflicting models, and
malformed generated markers.

For a new database, emit the reviewed contract and use the locally installed Prisma 8 CLI to
preview and apply its database update. Existing Prisma 7 installations can reuse the same tables,
but Prisma 7 should retain migration ownership during the transition. While it does, create the
Prisma 8 client with `verifyContractSignature: false`, because Prisma 8 migrations have not
established the database's contract signature. `@prisma/orm-postgres` `8.0.0-rc.28` renamed this
option from `verifyMarker` with unchanged behavior. See [Get started](/packages/memory-prisma/get-started#prisma-8-postgresql).

After upgrading, review every generated model: Prisma 8 contracts must carry the `// use prisma-8` directive and
use `@id @onCreate(cuid(2))` IDs. `--append-to-contract` warns when the directive is missing rather than adding
it, so update the contract explicitly, re-emit, validate, and only then create the migration and regenerate the
client. On the runtime side, build the Prisma 8 client with `contract: contractFromJson<Contract>(contractJson)` from
`@prisma/orm-postgres/static`; passing the raw `contractJson` no longer type-checks.
