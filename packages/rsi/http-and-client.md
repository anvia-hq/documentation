# HTTP and client

Three subpaths make a control plane out of an `RsiRuntime`: `@anvia/rsi/http` serves it, `@anvia/rsi/client`
calls it from a browser, and `@anvia/rsi/protocol` holds the shared parsers and pure view-model helpers. All
three are browser-safe; none touches `node:*`.

## Mount the handler

```ts
// app/api/rsi/[...path]/route.ts
import { createRsiHttpHandler } from '@anvia/rsi/http'

export const handler = createRsiHttpHandler({
  runtime: rsi,
  basePath: '/api/rsi',
  authenticate: (request) => hasValidSession(request),
  authorize: (request, resource) =>
    resource.action === 'record_feedback'
      ? isAuthenticatedEndUser(request)
      : isAdminOperator(request),
})

export { handler as GET, handler as POST, handler as PUT, handler as DELETE }
```

`createRsiHttpHandler()` returns a `(request: Request) => Promise<Response>` function, so it mounts anywhere
Web Standards are available: a Next.js App Router route, Hono, Bun, Deno, or a Node fetch server.

| Option | Default | Purpose |
| --- | --- | --- |
| `runtime` | — | Single-runtime mode. Exactly one of `runtime` or `runtimes`. |
| `runtimes` | — | Multi-agent mode: a record, a `Map`, or `(agentId) => runtime`. |
| `listAgentIds` | registry keys, or empty for a function registry | Extra source of ids for `GET /agents`. |
| `authenticate` | none | Runs before any body parsing or `authorize`; `false` returns `401`. |
| `authorize` | required | Runs per action; `false` returns `403`. |
| `basePath` | none | Mount prefix; requests outside it return `404`. |
| `maxBodyBytes` | `262_144` (256 KiB) | Largest accepted JSON body. |
| `allowEvolutionTriggers` | `true` | When `false`, `POST /evolve` returns `403`. |
| `onError` | none | Called for failures mapped to 5xx, before the response is written. |

Exactly one of `runtime` and `runtimes` must be provided, and `maxBodyBytes` must be a positive integer;
anything else throws `RsiBoundsError` at construction.

### Routes

Single-runtime mode mounts the routes at the root of `basePath` and also accepts the same paths under
`/agents/:agentId/`:

| Method | Path | Action |
| --- | --- | --- |
| `GET` | `/agents` | `list_agents` — every mounted runtime's id. |
| `GET` | `/overview` | `overview` |
| `GET` | `/rollout` | `get_rollout` |
| `GET` | `/rollouts` | `list_rollouts` |
| `POST` | `/rollouts/check` | `check_rollouts` |
| `POST` | `/rollout/rollback` | `rollback` |
| `POST` | `/rollout/pause` | `pause` |
| `POST` | `/rollout/resume` | `resume` |
| `GET` | `/revisions` | `list_revisions` |
| `GET` | `/revisions/diff?from=&to=` | `diff_revisions` |
| `GET` | `/revisions/:revisionId` | `get_revision` |
| `GET` | `/revisions/:revisionId/receipt` | `get_receipt` |
| `GET` | `/revisions/:revisionId/metrics` | `get_metrics` |
| `POST` | `/revisions/:revisionId/approve` | `approve` |
| `POST` | `/revisions/:revisionId/reject` | `reject` |
| `POST` | `/revisions/:revisionId/promote` | `promote` |
| `GET` | `/cycles` | `list_cycles` |
| `GET` | `/runs` | `list_runs` |
| `POST` | `/runs/:runId/feedback` | `record_feedback` |
| `POST` | `/feedback` | `record_feedback` (with `runId` in the body) |
| `POST` | `/evolve` | `evolve` |
| `PUT` | `/scopes/:scopeKey/override` | `set_scope_override` |
| `DELETE` | `/scopes/:scopeKey` | `clear_scope` |
| `POST` | `/replay` | `replay` |

Responses are JSON with `cache-control: no-store`; `DELETE /scopes/:scopeKey` returns `204`. Feedback returns
`201`. Collection routes return `{ agents }`, `{ rollouts }`, `{ revisions }`, `{ cycles }`, `{ runs }`, or
`{ results }` around the payload. Unknown paths return `404`, wrong methods `405` with an `allow` header.

Collection routes default to the global scope. Passing `scopeKey` narrows to a tenant; passing `allScopes=true`
spans tenants and must be authorized explicitly. `GET /runs` without either returns unscoped runs only.

## Authorize

`authorize(request, resource)` receives a `RsiHttpAuthorization`:

```ts
type RsiHttpAuthorization = {
  action: RsiHttpAction // list_agents | overview | get_rollout | list_rollouts | get_revision |
                        // get_receipt | diff_revisions | get_metrics | list_revisions | list_cycles |
                        // list_runs | record_feedback | evolve | check_rollouts | approve | reject |
                        // promote | rollback | pause | resume | set_scope_override | clear_scope | replay
  agentId?: string
  scopeKey?: string
  allScopes?: boolean
  revisionId?: string
  fromRevisionId?: string
  runId?: string
  runIds?: readonly string[]
}
```

On path-addressed routes, `authorize` runs before the body is read, before the store is queried, and before the
revision is loaded — so a caller cannot probe revision existence through status codes. Where the scope or target
lives in the body, it runs immediately after the body is parsed: `POST /feedback`, `/evolve`,
`/rollouts/check`, `/rollout/rollback`, `/rollout/pause`, `/rollout/resume`, and `/replay`. Those six bodies are
capped at 16 KiB, or `maxBodyBytes` when smaller, unless an `authenticate` hook is configured — in which case the
full `maxBodyBytes` applies.

If no runtime is registered for an `agentId`, the handler returns `404`. Treat
`agentId` and `scopeKey` as untrusted input: map them to your own tenants and verify revision ownership with
`runtime.getRevision(resource.revisionId)` inside the hook.

## Errors

`mapRsiErrorToHttp(error)` produces `{ status, body }` with a stable envelope:
`{ error: { code, message, issues? } }`.

| Error | Status | Code |
| --- | --- | --- |
| `RsiProtocolError` | its own `status` (400 by default) | mapped from the status |
| `RsiBoundsError` | `400` | `bounds_error` |
| `RsiNotFoundError` | `404` | `not_found` |
| `RsiStateError` | `409` | `state_conflict` |
| `RsiLockError` | `423` | `lock_conflict` |
| `RsiStorageError` | `500` | `storage_error` (message is generic) |
| Other `RsiError` | `400` | `invalid_request` |
| Anything else | `500` | `internal_error` |

Unexpected errors never leak their message; the handler passes them to `onError` first so you can log them.

## Overview aggregate

`getRsiOverview(runtime, { scopeKey?, allScopes?, revisionLimit?, cycleLimit?, runLimit?, since?, now? })`
builds the payload behind `GET /overview`, and you can call it directly for server-rendered dashboards.
Defaults are 50 revisions, 25 cycles, and 50 runs; the newest receipts are fetched in batches of 16. The result
is an `RsiOverview`: `rollout`, `rolloutSummary`, `rollouts`, `champion`, `canary`, `pendingApproval`,
`revisions`, `receiptsByRevisionId`, `receiptSummariesByRevisionId`, `lineage`, `cycles`, `recentRuns`,
`championMetrics`, `canaryMetrics`, and `generatedAt`.

`RsiControlRuntime` is a `Pick` of `RsiRuntime`, so an `RsiAdmin`-style handle that implements the same members
can be mounted.

## Client

```ts
import { createRsiClient, RsiClientError } from '@anvia/rsi/client'

const client = createRsiClient({
  baseUrl: '/api/rsi',
  agentId: 'support',
  credentials: 'include',
  headers: () => ({ 'x-csrf-token': readCsrfToken() }),
})

const overview = await client.getOverview({ scopeKey: 'tenant-acme' })
// runId comes from your chat message, recorded by the server-side runtime.
await client.submitFeedback(runId, { score: 0, label: 'wrong_date_format' })

try {
  await client.approve(overview.rollout.championId)
} catch (error) {
  if (error instanceof RsiClientError) console.log(error.status, error.code, error.issues)
}
```

| Option | Purpose |
| --- | --- |
| `baseUrl` | Required; trailing slashes are stripped. |
| `agentId` | Targets `/agents/:agentId/...` in multi-agent mode. |
| `fetch` | Custom fetch; defaults to `globalThis.fetch`. |
| `headers` | Static headers or an async factory — auth tokens, CSRF headers. |
| `credentials` | Fetch credentials policy, for example `'include'` on cookie dashboards. |
| `signal` | Default abort signal for every request. |

Every method accepts a trailing `{ signal?, headers? }` request-options argument; the request signal is combined
with the client signal (`AbortSignal.any` when available). `client.forAgent(agentId)` returns a new client that
shares auth, headers, and fetch.

Methods: `listAgents`, `getOverview`, `getRollout`, `listRollouts`, `listRevisions`, `getRevision`,
`getEvalReceipt`, `diffRevisions`, `getRevisionMetrics`, `listCycles`, `listRuns`, `submitFeedback`, `evolve`,
`checkRollouts`, `approve`, `reject`, `promote`, `rollback`, `pause`, `resume`, `setScopeOverride`, `clearScope`,
`replayRuns`.

`RsiClientError` carries `status`, `code` (the envelope code or `'http_error'`), `issues`, and the raw `body`.
Non-JSON error bodies still raise the error with `code: 'http_error'`.

## Protocol helpers

`@anvia/rsi/protocol` is what the client and any custom UI share.

Parsers, for a server that does not use the ready-made handler: `parseRsiApproveBody`, `parseRsiDiffQuery`,
`parseRsiFeedbackBody`, `parseRsiListCyclesQuery`, `parseRsiListRevisionsQuery`, `parseRsiListRunsQuery`,
`parseRsiMetricsQuery`, `parseRsiOverviewQuery`, `parseRsiRejectBody`, `parseRsiReplayBody`,
`parseRsiRollbackBody`, `parseRsiScopeBody`, `parseRsiScopeQuery`, `parseRsiSetScopeOverrideBody`. They throw
`RsiProtocolError` with a status and issue list. Values outside the accepted range are rejected rather than
clamped: list limits must be between 1 and 1,000, overview revision limits at most 200, and a replay request at
most 100 run ids. JSON nested deeper than 32 levels and `__proto__`-style keys are rejected too.

Pure view models, all safe in a render path: `formatHarnessDiff(entries)` returns
`RsiFormattedDiffEntry[]` with `label`, `kind` (`added` / `removed` / `changed`), `beforeText`, `afterText`, and
a one-line `summary`. `summarizeEvalReceipt(receipt)` returns per-metric rows, regression and improvement
counts, and the replay verdict. `summarizeRolloutStatus(rollout, { now?, championMetrics?, canaryMetrics? })`
returns a `phase` of `paused`, `canary`, `cooldown`, or `steady` plus a `canaryPercent`.
`buildRevisionGraph(revisions, { rollout?, receiptsByRevisionId? })` returns lineage nodes with depth, children,
champion/canary/pending flags, and the latest receipt summary. `buildRsiOverviewFromData(input)` assembles an
`RsiOverview` from records you have already loaded.

## Application-owned responsibilities

Authorization is the whole security boundary: the handler only calls your `authenticate` and `authorize` hooks,
and it cannot know which tenant owns a revision id without your code. Also yours: CORS, CSRF protection for
cookie-authenticated dashboards (validate `Origin`/`Referer`, use `SameSite=Lax` or `Strict`, or require a custom
header inside `authorize`), rate limiting, and whether `POST /evolve` is exposed at all
(`allowEvolutionTriggers: false` disables it).
