# `@anvia/rsi`

`@anvia/rsi` adds eval-gated recursive self-improvement to a production Anvia agent. It splits an agent into
a code-owned, immutable skeleton and a small, explicitly bounded configuration surface that a Coach model may
propose to change, verifies every proposal with `@anvia/core/evals`, and rolls it out behind a deterministic
champion/canary split with an automatic circuit breaker.

The package runs inside your own process, next to the agent it improves. It records production runs, turns
failures and feedback into evidence, proposes a bounded `HarnessPatch`, gates it, and only then changes which
revision serves traffic.

::: warning Pre-1.0
The reviewed source release is `@anvia/rsi` **0.4.0**. The package is **pre-1.0** and outside the stable v1
boundary: option names, stored records, and defaults may change in minor releases. Pin an exact version in
production and review upgrades deliberately. See [Releases](/packages/rsi/releases).
:::

## Install

```sh
pnpm add @anvia/rsi @anvia/core zod
```

Add a provider package such as `@anvia/openai` for the model the agent and the Coach use. The package is
ESM-only and declares Node.js **>=22.16.0**. `@anvia/rsi/sqlite` uses Bun's built-in `bun:sqlite` on Bun or
Node's built-in `node:sqlite` on Node.js, selected from the runtime with no configuration, so that subpath
requires Bun 1.3.14 or newer or Node.js 22.16 or newer.

| Peer | Range | Notes |
| --- | --- | --- |
| `@anvia/core` | Matching release (`workspace:^` in-repo; `1.27.1` reviewed) | Agents, observability, redaction, and `@anvia/core/evals`. |
| `zod` | `^4.6.7` | Harness, custom-surface, and Coach proposal schemas. |
| `pg` | `^8.23.1` | Optional; required only by `@anvia/rsi/postgres`. |
| `drizzle-orm` | `>=0.45.4 <1.0.0` | Optional; required only by `@anvia/rsi/drizzle`. |
| `@prisma/client` | `>=7.10.1 <8.0.0` | Optional; required only by `@anvia/rsi/prisma`. |

## The loop

```text
generate / stream          record runs, signals, feedback
        ↓                            ↓
  champion | canary  ←  rollout  ←  eval gate  ←  Coach patch
        ↑                            ↑                ↑
   approve / rollback        static + replay evals   evolve()
```

| Capability | Summary |
| --- | --- |
| Bounded evolvable surface | Only opted-in fields with declared bounds or allowlists can change; tool code, guardrails, schemas, memory, and MCP servers cannot. |
| Layered configuration | The effective config resolves as code → global → `scopeKey`, so tenants inherit global improvements unless they hold an override. |
| Deterministic routing | A session is routed to the champion or a sticky canary revision by hash; no extra model calls. |
| Run recording | Redacted, truncated run records and tool traces, with implicit failure signals and explicit feedback. |
| Evolution evidence | Triage selects untriaged failing runs across the champion lineage and excludes runs already used as evidence. |
| Coach proposals | An LLM or a custom function proposes a `HarnessPatch` plus a diagnosis and rationale. |
| Eval gate | `runEvalSuite` + `compareEvalResults` under a multi-objective promotion policy, with optional side-effect isolation. |
| Trace replay | Optional replay of recorded production runs against baseline and candidate using fail-closed recorded tool stubs. |
| Rollout | Manual, canary, or automatic promotion, with circuit-breaker rollback on live health metrics. |
| Tenant overrides | `setScopeOverride`, `clearScope`, and scoped rollouts, budgets, and locks. |
| Leases | Store-backed evolution and rollout leases with heartbeat renewal, so several workers can share one database. |
| Control plane | `createRsiAdmin`, an HTTP handler, a browser-safe client, and UI view-model helpers. |

## Entry points

| Import | Purpose |
| --- | --- |
| `@anvia/rsi` | `defineEvolvableAgent`, `createRsi`, `createRsiAdmin`, stores, helpers, defaults, errors, and types. |
| `@anvia/rsi/sqlite` | `SqliteRsiStore` over `bun:sqlite` or `node:sqlite`, kept separate so the root never loads a SQLite driver. |
| `@anvia/rsi/postgres` | `PostgresRsiStore` over a `pg` pool or connection string, plus idempotent DDL. |
| `@anvia/rsi/drizzle` | `DrizzleRsiStore` plus the `anviaRsiTables` schema you generate and migrate. |
| `@anvia/rsi/prisma` | `PrismaRsiStore` plus the `prismaRsiSchema` models you migrate. |
| `@anvia/rsi/protocol` | Browser-safe request and query parsers plus pure UI view-model helpers. |
| `@anvia/rsi/http` | A Web Standard `Request -> Response` handler, a dashboard aggregator, and an error mapper. |
| `@anvia/rsi/client` | A zero-Node-dependency typed `fetch` client for feedback widgets and admin consoles. |

## Application-owned responsibilities

`@anvia/rsi` decides which bounded configuration serves traffic. Everything around that stays yours:

- **Store hosting and lifecycle.** Provisioning, backup, migrations for SQL adapters, and schema upgrades.
- **Data retention.** Run records and tool traces hold prompts and model output. Prune them and keep the store
  in application-private storage.
- **Authorization.** The HTTP handler calls your `authorize` hook for every action; identifying the caller,
  checking tenant ownership of a revision, and CSRF protection for cookie-authenticated dashboards are yours.
- **Coach cost.** Model choice, rate limits, and `budgets.maxCoachTokensPerCycle` are application decisions.
- **Eval-suite quality.** The gate is only as good as `evals.suite`, its metrics, and `createTarget`.
- **Scheduling.** Nothing runs on a timer: your job or request handler calls `evolve()` and
  `checkRollouts()` for the global scope and each tenant scope.
- **Redaction policy.** The default redactor comes from `@anvia/core/redaction`; extend, replace, or disable it
  with `coach.redactor` to match your data rules.

## Continue

- [Get started](/packages/rsi/get-started)
- [Capabilities](/packages/rsi/capabilities)
- [Configuration](/packages/rsi/configuration)
- [Stores](/packages/rsi/stores)
- [Evolve and rollout](/packages/rsi/evolve-and-rollout)
- [Scopes and locks](/packages/rsi/scopes-and-locks)
- [HTTP and client](/packages/rsi/http-and-client)
- [API reference](/packages/rsi/api-reference)
- [Releases](/packages/rsi/releases)
