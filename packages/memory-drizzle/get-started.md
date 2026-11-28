# Get started

Use the Drizzle adapter when your PostgreSQL schema and migrations already belong to Drizzle.

```sh
pnpm add @anvia/core @anvia/memory-drizzle drizzle-orm
```

Preview the canonical schema exports, then write them:

```sh
npx @anvia/memory-drizzle init
npx @anvia/memory-drizzle init --write
npx drizzle-kit generate
npx drizzle-kit migrate
```

```ts
import { Agent } from '@anvia/core/agent'
import { DrizzleMemoryStore } from '@anvia/memory-drizzle'

const memory = new DrizzleMemoryStore({ db })

const agent = new Agent({
  id: 'support',
  model: model,
  memory: { store: memory, savePolicy: 'turn' },
})
```

The package's tables use Drizzle's PostgreSQL core. It does not create database objects at runtime.

## Set it up with the CLI

With `@anvia/cli` 1.6.0 or later, one command installs `@anvia/core` and `@anvia/memory-drizzle`, writes a `createMemoryStore(db)` helper, and runs this package's schema generator; install `drizzle-orm` and run Drizzle Kit yourself:

```sh
pnpm dlx @anvia/cli memory init drizzle --schema src/db/schema.ts
```

It does not connect to the database. See [CLI session memory](/packages/cli/memory) for options and the files it changes.

## Next

- [Schema and migrations](/packages/memory-drizzle/schema-and-migrations)
- [Configuration](/packages/memory-drizzle/configuration)
- [Production](/packages/memory-drizzle/production)
