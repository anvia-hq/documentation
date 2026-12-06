# Evolve and rollout

`evolve()` turns production evidence into a verified candidate; `checkRollouts()` and `approve()` decide when
that candidate serves traffic. Nothing here runs on a timer: your job or request handler calls both.

## Evolution cycle

```ts
import type { RsiEvolveProgressEvent } from '@anvia/rsi'

const cycle = await rsi.evolve({
  scopeKey: 'tenant-acme',
  throwOnLockConflict: false,
  abortSignal: controller.signal,
  onProgress: (event: RsiEvolveProgressEvent) => console.log(event.phase),
})
```

`RsiEvolveOptions`: `scopeKey?`, `onProgress?`, `throwOnLockConflict?`, `abortSignal?`.

With `throwOnLockConflict: true`, a cycle that cannot take the evolution lease throws `RsiLockError` carrying
`lockKey`, `holderId`, and `expiresAt` instead of returning a `skipped` record. Use it in a cron job that
should record a failed run rather than silently skip; leave it off in a fleet where skipping is normal.

### Phases

`onProgress` receives typed events in order, and a throwing callback never fails the cycle.

| Phase | Event fields | When |
| --- | --- | --- |
| `triaging` | `championRevisionId`, `minFailedRuns` | Before evidence selection. |
| `coaching` | `championRevisionId`, `failingRunCount` | Before the Coach call. |
| `evaluating_static` | `candidateRevisionId`, `target` (`baseline` or `candidate`), `suiteName`, `completed`, `total`, `caseId?`, `cached?` | For each static eval case. |
| `evaluating_replay` | Same, plus `runId?` | For each replayed production run. |
| `decided` | `candidateRevisionId?`, `status`, `reason` | Once per cycle, before the record is returned. |

### What a cycle checks

Before any model is called, the cycle acquires the lease for its scope (heartbeat renewal at roughly a third of
`budgets.lockTtlMs`), then returns a `skipped` cycle record when:

- the scope rollout is paused,
- a canary revision is still active,
- a promotion or rollback cooldown is in effect,
- a candidate from the same baseline is already `pending_approval`,
- `budgets.maxCyclesPerDay` non-skipped cycles already ran in the last 24 hours,
- fewer than `coach.minFailedRunsToTrigger` untriaged failing runs remain.

Orphaned `evaluating` revisions left by a crashed worker are reconciled to `rejected` at the start of every
cycle.

Then it asks the Coach for a patch, validates it against the declared bounds, refuses to evaluate a no-op patch,
evaluates it, and writes an `RsiEvalReceipt`. A `failed` verdict marks the candidate `rejected` and the cycle
`gate_failed`.

### Cycle record

```ts
type RsiCycleRecord = {
  id: string
  agentId: string
  scopeKey?: string
  championRevisionId: string
  candidateRevisionId?: string
  status:
    | 'skipped'
    | 'proposed_invalid'
    | 'gate_failed'
    | 'pending_approval'
    | 'canary_started'
    | 'promoted'
    | 'error'
  reason: string
  inspectedRunIds: string[]
  coachUsage?: Usage
  createdAt: string
  completedAt: string
}
```

Only non-`skipped` cycles count toward `maxCyclesPerDay`. `coachUsage` records the token usage of the proposal
so you can attribute coach spend.

### Promoting the candidate

After a pass, the cycle re-reads the rollout under the rollout lock and then, by mode:

| Mode | Result |
| --- | --- |
| `manual` | Candidate goes to `pending_approval`; the cycle reports `pending_approval`. Default. |
| `canary` | First configured stage starts; the cycle reports `canary_started`, or `promoted` when the first stage weight is `1`. |
| `auto` | Candidate becomes the champion immediately; the cycle reports `promoted`. |

Even in `canary` or `auto` mode the candidate is parked at `pending_approval` when the lease was lost, the
rollout lock was held by another process, or the rollout changed concurrently — champion replaced, canary
started, scope rollout paused, or the global champion moved. That fail-closed behaviour is deliberate: a
self-improvement loop must not overwrite a human rollout decision.

## Approve, reject, promote, roll back

```ts
await rsi.approve(candidateId)                      // promote to active
await rsi.approve(candidateId, { directPromote: false }) // force the canary path
await rsi.reject(candidateId, 'Duplicates an existing playbook')
await rsi.promote(candidateId)                      // explicit promotion of a stored revision
await rsi.rollback({ reason: 'Incident mitigation' })
await rsi.rollback({ targetRevisionId: previousId, reason: 'Bad latency' })
await rsi.pause({ scopeKey: 'tenant-acme' })
await rsi.resume({ scopeKey: 'tenant-acme' })
```

`approve()` rejects with `RsiStateError` while a canary is active, or when the candidate was evaluated against a
revision that is no longer the live champion. It promotes when `directPromote: true` or when `rollout.canary` is
unset, and otherwise starts a canary at the first stage. `reject()` accepts a revision in `candidate` or
`pending_approval` and defaults the reason to `Rejected by operator.` `promote()` requires a revision in
`pending_approval`, `canary`, `superseded`, or `active` status and marks the previous champion and canary
`superseded`.

`rollback()` has two shapes. With an active canary and no `targetRevisionId` it aborts the canary — the canary
revision becomes `rolled_back` and the champion keeps serving. Otherwise it moves the champion back to
`targetRevisionId`, or to the current champion's `parentId` when no target is given, and marks the previous
champion and any canary `rolled_back`. Either path sets `cooldownUntil` from
`budgets.cooldownAfterRollbackMs`. A target in `rejected`, `candidate`, or `evaluating` status is refused with
`RsiStateError`, as is a revision from a different scope. `pause()` and `resume()` only flip the rollout's
`paused` flag; a paused scope still serves traffic but blocks new cycles.

## Canary progression and the circuit breaker

```ts
const result = await rsi.checkRollouts({ scopeKey: 'tenant-acme' })
```

`checkRollouts()` acquires the rollout lease, loads canary and champion metrics for the current window
(`RsiRevisionMetrics`: totals, error and guardrail-block rates, feedback counts and rates, mean score, mean
duration, mean tokens, mean cost), and applies `decideCanaryTransition()`:

1. **Rollback first.** When the canary has at least `rollbackOn.minRunsBeforeRollback` runs (default `1`) and
   `rollout.rollbackOn` is configured, any breach of `maxErrorRate`, `maxGuardrailBlockRate`,
   `maxNegativeFeedbackRate`, or `maxCostRatio` returns `rolled_back` with every breached reason. The rollout
   reverts to the champion, applies the rollback cooldown, and the candidate is marked `rolled_back`. Cost ratio
   compares mean cost (or mean tokens when cost is unrecorded) against the champion; the feedback threshold only
   applies once the canary has feedback.
2. **Wait for data.** Fewer than `canary.minRunsPerStage` runs (default `20`) in the current stage returns
   `noop` with a progress reason; so does an elapsed `minStageDurationMs` (default `0`).
3. **Advance or promote.** The next stage weight is applied, or the candidate is promoted when the next index is
   past the last stage or reaches weight `1`.

`RolloutCheckResult` is a discriminated union: `noop` (`reason`), `advanced` (`revisionId`, `stageIndex`,
`weight`), `promoted` (`revisionId`), and `rolled_back` (`revisionId`, `championId`, `reasons`).

Without `rollout.rollbackOn` there is no circuit breaker: the canary still advances on run counts, and only
`approve()`/`rollback()` change the outcome. The breaker is a guardrail against live regressions, not a
replacement for the offline eval gate.

`decideCanaryTransition({ rollout, canaryMetrics, championMetrics, canary, rollbackOn, now })` is exported if
you want to preview a decision against metrics you compute yourself.

## Inspecting state

```ts
const revisions = await rsi.listRevisions(20, { allScopes: true })
const revision = await rsi.getRevision(candidateId)
const diff = await rsi.diffRevisions(championId, candidateId)
const metrics = await rsi.getRevisionMetrics(candidateId, '2026-12-01T00:00:00.000Z', { scopeKey })
const rollout = await rsi.getRollout({ scopeKey })
const rollouts = await rsi.listRollouts()
const readiness = await rsi.getEvolveReadiness({ scopeKey })
```

`getEvolveReadiness()` is read-only: it reports `failingRunCount`, `minFailedRuns`, and `ready` without
checking pause, canary, or cooldown state and without mutating storage. Use it to decide whether it is worth
calling `evolve()`; the cycle re-checks everything itself.

## Scheduling

A workable shape for one agent with tenant scopes:

```ts
// Every N minutes, per agent.
await rsi.bootstrap() // idempotent

if ((await rsi.getEvolveReadiness()).ready) {
  await rsi.evolve()
}

await rsi.checkRollouts()

for (const rollout of await rsi.listRollouts()) {
  if (rollout.scopeKey === undefined) continue
  if ((await rsi.getEvolveReadiness({ scopeKey: rollout.scopeKey })).ready) {
    await rsi.evolve({ scopeKey: rollout.scopeKey })
  }
  await rsi.checkRollouts({ scopeKey: rollout.scopeKey })
}
```

Run that on one worker or on many: the lease locks make a second concurrent cycle or check skip rather than
double-run. Keep the cadence slower than the cooldowns you configure, and run `reconcileStaleEvaluations()` if a
worker can die mid-cycle (see [Scopes and locks](/packages/rsi/scopes-and-locks)).

## Application-owned responsibilities

The schedule, the coach model and its budget, the eval suite that decides correctness, and approval policy —
whether `approve()` is a human decision, an on-call script, or automatic — belong to the application. The
package provides the mechanism and the fail-closed defaults.
