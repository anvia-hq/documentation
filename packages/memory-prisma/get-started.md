# Get started

Use the Prisma adapter when Prisma owns the PostgreSQL schema and client lifecycle.

```sh
bun add @anvia/core @anvia/memory-prisma @prisma/client
```

Preview and write the memory models, then migrate and generate the client:

```sh
npx @anvia/memory-prisma init
npx @anvia/memory-prisma init --write
npx prisma migrate dev --name add_anvia_memory
npx prisma generate
```

```ts
import { PrismaMemoryStore } from '@anvia/memory-prisma'

const memory = new PrismaMemoryStore({ client: prisma })
```

The conventional constructor expects `agentMemorySession`, `agentMemoryMessage`, `agentMemoryError`, and `$transaction` on the generated client. Pass `{ delegates }` instead when models are exposed under different names.

## Prisma 8 PostgreSQL

Prisma 8 uses a separate runtime and contract workflow. It requires Node.js 22.18+ (or 24.11+ on
Node 24) and TypeScript 5.9+:

```sh
bun add @anvia/memory-prisma @anvia/core @prisma/orm-postgres@8.0.0-rc.28
bun add -d prisma@8.0.0-rc.42
bunx anvia-memory-prisma init --prisma-version 8 --contract src/prisma/contract.prisma
```

The Prisma 8 CLI must be `8.0.0-rc.42`. The previous `8.0.0-rc.27` CLI fails on an rc.28 contract with
`CLI.UNEXPECTED: Cannot use 'in' operator to search for 'kind' in typeChoice`. `@prisma/orm-postgres`
`8.0.0-rc.28` also requires `temporal-polyfill` (`^1.0.8`), which this package declares as an optional
peer. npm, pnpm, and Bun install it automatically; with Yarn, add `temporal-polyfill` to your
dependencies.

Add `--write` after reviewing the generated contract. The 1.3.0 CLI starts a new contract with the
required `// use prisma-8` directive and generates `@onCreate(cuid(2))` for new IDs. Emit the contract,
then build the caller-owned Prisma 8 PostgreSQL client with `contractFromJson` from
`@prisma/orm-postgres/static`. Passing the raw `contractJson` no longer type-checks:

```ts
import postgres from '@prisma/orm-postgres/runtime'
import { contractFromJson } from '@prisma/orm-postgres/static'
import { PrismaMemoryStore } from '@anvia/memory-prisma/v8'
import type { Contract } from './generated/contract.js'
import contractJson from './generated/contract.json' with { type: 'json' }

const db = postgres({
  url: process.env.DATABASE_URL!,
  contract: contractFromJson<Contract>(contractJson),
})

const memory = new PrismaMemoryStore({ client: db })
await memory.validate()
```

Run `bunx prisma contract emit` after contract changes, and keep `resolveJsonModule` enabled.

While Prisma 7 still owns the memory table migrations, create the Prisma 8 client with
`verifyContractSignature: false`, because Prisma 8 migrations have not established the database's
contract signature. This fragment adds the option to the client setup above:

```ts
const db = postgres({
  url: process.env.DATABASE_URL!,
  contract: contractFromJson<Contract>(contractJson),
  verifyContractSignature: false,
})
```

`@prisma/orm-postgres` `8.0.0-rc.28` renamed this option from `verifyMarker`, so replace
`verifyMarker: false` with `verifyContractSignature: false`. The behavior is unchanged. Without the
option, the client verifies the contract signature on first use (`'onFirstUse'`). In TypeScript,
`verifyMarker: false` no longer type-checks. In JavaScript it is ignored without an error, and the
first-use check comes back on.

### Prisma CLI dependency warnings

The tested Prisma 8 CLI (`8.0.0-rc.42`) needs no Effect overrides. It ships Composer `0.42.0`, which
pins Alchemy `2.0.0-beta.87` and Effect `4.1.4` together.

Earlier Prisma 8 CLIs, including `8.0.0-rc.27`, pinned Composer `0.34.0`. Its Alchemy
`2.0.0-beta.83` dependency could resolve Effect packages newer than its own `4.0.3` pin. If you are
on one of those and your package manager reports Effect or Vitest peer conflicts, apply these scoped overrides in
your workspace override file (shown here for pnpm) and follow Prisma's
[version-alignment guidance](https://github.com/prisma/composer/blob/main/docs/guides/deploying.md):

```yaml
packages: []
overrides:
  "alchemy@2.0.0-beta.83>@effect/sql-d1": 4.0.3
  "alchemy@2.0.0-beta.83>@effect/sql-sqlite-do": 4.0.3
  "alchemy@2.0.0-beta.83>@effect/vitest": 4.0.3
```

`packages` lists the workspace's package globs. The empty list suits a standalone app; keep your
existing globs in a monorepo. These pins apply to CLI tooling, not to the memory store runtime.
Reassess them when upgrading the Prisma CLI or Composer, and do not carry them forward to
`8.0.0-rc.42` or unrelated versions.

The `/v8` entrypoint supports inspection, transactional compaction, custom model mappings, and the
same scope/error policies as the Prisma 7 store. The application owns migrations and closes the
client during shutdown.

## Set it up with the CLI

With `@anvia/cli` 1.6.0 or later, one command installs `@anvia/core` and `@anvia/memory-prisma`, writes a `createMemoryStore(client)` helper, and runs this package's model generator (use `--prisma-version 8 --contract <path>` for Prisma 8); install the Prisma client and run migrations yourself:

```sh
bunx @anvia/cli memory init prisma --prisma-version 7
```

It does not connect to the database. See [CLI session memory](/packages/cli/memory) for options and the files it changes.

## Next

- [Schema and migrations](/packages/memory-prisma/schema-and-migrations)
- [Configuration](/packages/memory-prisma/configuration)
- [Production](/packages/memory-prisma/production)
