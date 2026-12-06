# Get started

Declare a harness with an explicit evolvable surface, create a runtime over a store, serve production traffic
through `rsi.generate()`, record feedback, then run an evolution cycle and resolve the rollout.

```ts
import { createTool } from '@anvia/core/tool'
import { EvalOutcome, agentEvalTarget, defineMetric } from '@anvia/core/evals'
import { OpenAIClient } from '@anvia/openai'
import { createRsi, defineEvolvableAgent } from '@anvia/rsi'
import { createSqliteRsiStore } from '@anvia/rsi/sqlite'
import { z } from 'zod'

const client = new OpenAIClient({ apiKey: process.env.OPENAI_API_KEY! })
const fastModel = client.completionModel({ modelId: 'gpt-5.6-luna', api: 'responses' })
const strongModel = client.completionModel({ modelId: 'gpt-5.6-sol', api: 'responses' })

// Application-owned tool: replace with your own order lookup.
const searchOrders = createTool({
  name: 'searchOrders',
  description: 'Search a customer order by reference.',
  inputSchema: z.object({ reference: z.string().min(1) }),
  handler: async ({ reference }) => ({ reference, status: 'in_transit' }),
})

const harness = defineEvolvableAgent({
  id: 'support-agent',
  models: { fast: fastModel, strong: strongModel },
  tools: [searchOrders],
  evolvable: {
    instructions: { initial: 'Help customers locate orders.', maxLength: 8_000 },
    toolDescriptions: { allow: ['searchOrders'], maxLength: 500 },
    model: { initial: 'fast', allowed: ['fast', 'strong'] },
    maxTurns: { initial: 6, min: 3, max: 12 },
  },
})

const rsi = createRsi({
  harness,
  store: createSqliteRsiStore({ path: './anvia-rsi.sqlite' }),
  coach: { model: strongModel, minFailedRunsToTrigger: 10 },
  evals: {
    suite: {
      name: 'support-regression',
      cases: [
        { id: 'order-status', input: 'Where is order AC-1042?' },
        { id: 'refund-policy', input: 'Can I refund a final-sale item?' },
      ],
      metrics: [
        defineMetric({
          name: 'answered',
          required: true,
          direction: 'higher_is_better',
          threshold: 1,
          evaluate({ output }) {
            const text = typeof output === 'string' ? output : String(output.output ?? '')
            return text.trim().length > 0 ? EvalOutcome.pass(1) : EvalOutcome.fail(0)
          },
        }),
      ],
    },
    createTarget: (agent) => agentEvalTarget({ agent }),
    gate: { minQualityDelta: 0.02, maxRegressions: 0, maxCostRatio: 1.15 },
    replay: { enabled: true, maxCases: 10 },
  },
  rollout: { mode: 'manual' },
})

const outcome = await rsi.generate({
  prompt: 'Where is order AC-1042?',
  sessionId: 'session-42',
  scopeKey: 'tenant-acme',
})

await rsi.recordFeedback(outcome.rsi.runId, { score: 0, label: 'wrong_date_format' })
```

## Serve production traffic

`rsi.generate()` and `rsi.stream()` are the production path. Both resolve the rollout, build the agent,
attach the RSI observer, and return routing metadata next to the normal Anvia outcome:

```ts
// prompt, sessionId, and scopeKey come from your request handler.
const outcome = await rsi.generate({ prompt, sessionId, scopeKey })

console.log(outcome.rsi.revisionId, outcome.rsi.role, outcome.rsi.effectiveLayer)
// rev_... champion scope

if (outcome.type === 'response') console.log(outcome.output)
```

`rsi.stream()` returns `{ stream, rsi }`; read `result.rsi.runId` to correlate feedback later, because the
persisted identifier differs from the streamed execution's own `runId` (the execution ID is kept on the run
record as `memoryRunId`).

Routing is deterministic per session: a session is assigned to the champion or a sticky canary by a hash of
`agentId` and the routing key. Pass a stable `sessionId` — without one the runtime falls back to the scope key
and then to a generated identifier, so consecutive calls can land on different revisions during a canary.
`rsi.resolveRevision()` and `rsi.resolveAgent()` expose the same resolution without running the agent.

## Run an evolution cycle

`evolve()` acquires the scope's lease, triages unhandled failing runs, asks the Coach for a bounded patch,
evaluates it, and parks or promotes the candidate according to `rollout.mode`. It returns a cycle record; a
cycle that could not run reports why.

```ts
const cycle = await rsi.evolve({ onProgress: (event) => console.log(event.phase) })

if (cycle.status === 'skipped') console.log(cycle.reason)
if (cycle.status === 'pending_approval') console.log(cycle.candidateRevisionId)
```

`rollout.mode: 'manual'` (the default) parks a passing candidate at `pending_approval`. Approve it to make it
the active champion:

```ts
const rollout = await rsi.approve(cycle.candidateRevisionId!)
```

When `rollout.canary` is configured, `approve()` starts the first canary stage instead of promoting; pass
`{ directPromote: true }` to skip the stages and promote immediately, or `{ directPromote: false }` to force
the canary path. Drive canary progression from a scheduled job:

```ts
const result = await rsi.checkRollouts()

switch (result.action) {
  case 'advanced':
    console.log(`stage ${result.stageIndex} at ${result.weight}`)
    break
  case 'promoted':
    console.log(`promoted ${result.revisionId}`)
    break
  case 'rolled_back':
    console.log(`rolled back ${result.revisionId}: ${result.reasons.join(' ')}`)
    break
  case 'noop':
    console.log(result.reason)
    break
}
```

## Tenant overrides

Scopes layer on top of the global champion rather than diverging from it:

```ts
await rsi.setScopeOverride('tenant-acme', {
  toolDescriptions: { searchOrders: 'Only Acme order prefixes (AC-*).' },
  maxTurns: 8,
})

await rsi.generate({ prompt, sessionId, scopeKey: 'tenant-acme' })
await rsi.evolve({ scopeKey: 'tenant-acme' })
await rsi.clearScope('tenant-acme')
```

See [Scopes and locks](/packages/rsi/scopes-and-locks).

## Inspect and operate

```ts
const rollout = await rsi.getRollout({ scopeKey: 'tenant-acme' })
const revisions = await rsi.listRevisions(20, { scopeKey: 'tenant-acme' })
const candidate = revisions.find((revision) => revision.status === 'pending_approval')

if (candidate !== undefined) {
  const diff = await rsi.diffRevisions(rollout.championId, candidate.id)
  const replay = await rsi.replayRuns(candidate.evidenceRunIds, { revisionId: candidate.id })
}

const metrics = await rsi.getRevisionMetrics(rollout.championId, undefined, {
  scopeKey: 'tenant-acme',
})
const readiness = await rsi.getEvolveReadiness({ scopeKey: 'tenant-acme' })
const lock = await rsi.getEvolutionLock({ scopeKey: 'tenant-acme' })
```

Read-only dashboards, scheduled jobs, and API servers that must not construct a model or harness use
`createRsiAdmin({ agentId, store })` instead. It exposes the same reads, `checkRollouts`, `recordFeedback`,
`reconcileStaleEvaluations`, readiness and lock inspection, `diffRevisions`, `getRevisionMetrics`, the rollout
mutations, and `clearScope` — but not `generate`, `stream`, `evolve`, `setScopeOverride`, or `replayRuns`,
because those need a harness, a model, or recorded tool stubs. Expose either handle over HTTP with
[`@anvia/rsi/http`](/packages/rsi/http-and-client).

## Lifecycle

- Create one runtime per agent and keep it alive for the process; it is cheap to call, but it owns the store
  connection and the agent-construction path.
- Call `bootstrap()` (or let the first run do it) before mutating rollouts: `createRsiAdmin` refuses rollout
  changes for an agent that has never been bootstrapped.
- `rsi.close()` closes the store when the store exposes `close()`. SQL stores are then unusable.
- Nothing is scheduled for you. Run `evolve()` and `checkRollouts()` from your own job, one per global scope
  and per tenant scope you support, and keep several workers safe with the lease locks.

## Next

- [Capabilities](/packages/rsi/capabilities) for what can and cannot evolve.
- [Configuration](/packages/rsi/configuration) for every option and default.
- [Evolve and rollout](/packages/rsi/evolve-and-rollout) for cycle phases and the circuit breaker.
- [Stores](/packages/rsi/stores) to move off SQLite.
- [API reference](/packages/rsi/api-reference) for every export.
