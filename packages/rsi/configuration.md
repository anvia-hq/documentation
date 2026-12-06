# Configuration

## `createRsi()` options

| Option | Default | Purpose |
| --- | --- | --- |
| `harness` | required | The object returned by `defineEvolvableAgent()`. |
| `coach` | required | Coach model or custom proposer plus triage, capture, and redaction settings. |
| `evals` | required | Eval suite, target factory, promotion policy, isolation, and replay. |
| `store` | `createInMemoryRsiStore()` | A `RsiStore`; in-memory loses everything on exit. |
| `rollout` | `{ mode: 'manual' }` | Promotion mode, canary stages, and rollback thresholds. |
| `budgets` | none | Cycle limits, cooldowns, coach tokens, and lock TTL. |
| `now` | `() => new Date()` | Clock used for every timestamp and cooldown decision. |
| `idGenerator` | `randomUUID()` | Source of revision, run, signal, receipt, and cycle IDs. |

`now` and `idGenerator` exist for tests and deterministic replays; leave them unset in production.

## Coach

```ts
coach: {
  model: strongModel,
  minFailedRunsToTrigger: 10,
  maxRunsPerCycle: 30,
  maxRejectedHistory: 5,
  negativeFeedbackThreshold: 0.5,
  maxSnippetLength: 1_500,
  maxToolTraceLength: 6_000,
  maxToolSteps: 25,
  estimateCost: (usage, modelKey) => usage.totalTokens * pricing[modelKey],
}
```

| Field | Default | Purpose |
| --- | --- | --- |
| `model` | none | Completion model used to propose patches. Needs `tools` + `toolChoice` (extraction) or `outputSchema`. |
| `propose` | none | Custom `(context: CoachProposeContext) => Promise<{ proposal, usage? }>`; replaces the LLM call entirely. |
| `minFailedRunsToTrigger` | `5` (`DEFAULT_MIN_FAILED_RUNS`) | Failing runs required before a cycle proposes anything. |
| `maxRunsPerCycle` | `50` (`DEFAULT_MAX_RUNS_PER_CYCLE`) | Maximum failing runs inspected per cycle. |
| `maxRejectedHistory` | `10` (`DEFAULT_MAX_REJECTED_HISTORY`) | Rejected and rolled-back revisions shown to the Coach. |
| `negativeFeedbackThreshold` | `0.5` (`DEFAULT_NEGATIVE_FEEDBACK_THRESHOLD`) | Feedback score below which a run is treated as failing. |
| `maxSnippetLength` | `2_000` (`DEFAULT_MAX_SNIPPET_LENGTH`) | Truncation for captured prompt, output, and error text. |
| `maxToolTraceLength` | `8_000` (`DEFAULT_MAX_TOOL_TRACE_LENGTH`) | Truncation for each captured tool argument, result, or error. |
| `maxToolSteps` | `50` (`DEFAULT_MAX_TOOL_STEPS`) | Tool steps kept per run record. |
| `redactor` | `createRedactor()` | Redactor for captured text, feedback, and transcript snippets; `false` disables redaction. |
| `estimateCost` | none | `(usage, modelKey) => number \| undefined`; fills `RsiRunRecord.estimatedCost`. |

One of `model` or `propose` is required; otherwise a cycle fails with `RSI_COACH_UNCONFIGURED`. A model that
supports neither extraction nor `outputSchema` fails with `RSI_COACH_UNSUPPORTED_MODEL`.

The Coach receives `CoachProposeContext`: `agentId`, `scopeKey?`, `champion` (with the effective config),
`globalChampion?` for scoped cycles, `bounds` from `harness.describeBounds()`, `failingRuns`,
`signalsByRunId`, `rejectedHistory`, `budget`, and `abortSignal`. Its output is a `CoachProposal`:
`{ diagnosis, rationale, patch, suggestedEvalCases? }`. The prompt includes failure clusters and at most 15
sample runs, and instructs the model to avoid patches that appear in the rejection history.

The coach budget is enforced after the call: if the effective tokens exceed `budgets.maxCoachTokensPerCycle`
the cycle is recorded as `error` and no candidate is created. The context also exposes `budget` so a custom
proposer can stop early.

## Eval gate

```ts
evals: {
  suite: { name: 'support-regression', cases, metrics },
  createTarget: (agent, revision) => agentEvalTarget({ agent }),
  suiteFingerprint: 'support-regression-v3',
  gate: { primaryMetric: 'answered', minQualityDelta: 0.02, maxRegressions: 0, maxCostRatio: 1.15 },
  isolation: { disableLiveTools: true, allowLiveTools: ['searchOrders'] },
  replay: { enabled: true, maxCases: 10, stub: { matchMode: 'exact' } },
}
```

| Field | Default | Purpose |
| --- | --- | --- |
| `suite` | required | A `runEvalSuite` option object without `target`. |
| `createTarget` | required | Builds the eval target for a revision's agent. |
| `suiteFingerprint` | derived | Overrides the baseline-cache fingerprint; when omitted it is a hash of the suite name, sorted metric names, and sorted case ids. |
| `gate` | `DEFAULT_PROMOTION_POLICY` | Promotion policy for the static suite. |
| `isolation` | none | Side-effect isolation applied when building eval agents. |
| `replay` | disabled | Trace-replay gate options. |

`RsiPromotionPolicy` fields, with their defaults when omitted:

| Field | Default | Applies |
| --- | --- | --- |
| `primaryMetric` | none | Names the metric for the quality delta. Unset: a single-metric comparison becomes primary, several metrics are averaged. |
| `minQualityDelta` | `0` | Required improvement on the primary metric. |
| `maxRegressions` | `0` | Number of metrics allowed to regress beyond `scoreTolerance`. |
| `scoreTolerance` | `0` | Slack counted as unchanged. |
| `maxCostRatio` | unset | Candidate cost or token ratio ceiling. |
| `minBaselineTokensForCostGate` | unset | Skips the cost gate while the baseline suite is smaller than this. |
| `maxTokenDeltaAllowance` | unset | Absolute token increase always allowed. |
| `maxLatencyRatio` | unset | Candidate latency ratio ceiling. |
| `includeOptionalMetrics` | `false` | Whether non-required metrics count toward regressions. |

`RsiEvalIsolationOptions`:

| Field | Default | Purpose |
| --- | --- | --- |
| `disableLiveTools` | `false` | Wraps every tool with `createOfflineToolTransform()`; defaults `disableMcpServers` to `true`. |
| `disableMcpServers` | follows `disableLiveTools` | Strips MCP servers from eval agents. |
| `disableMemory` | `false` | Builds eval agents without memory. |
| `allowLiveTools` | `[]` | Tool names that may still execute. |
| `allowProviderTools` | `false` | Keeps provider-side tools. |
| `bypassApproval` | `true` | Drops `requiresApproval` on allowed tools. |
| `onBlockedTool` | throws | Called instead of throwing when a blocked tool is invoked. |
| `transformTools` | none | Additional tool transform composed after isolation. |

`RsiTraceReplayGateOptions`:

| Field | Default | Purpose |
| --- | --- | --- |
| `enabled` | `false` | Adds replay cases from failing production runs. |
| `requireCases` | `true` | Fail closed when replay is enabled but no replayable trace remains. |
| `maxCases` | `10` | Maximum replay cases per cycle. |
| `includeTruncatedTraces` | `false` | Allow runs whose trace was truncated. |
| `stub` | see below | Recorded tool stub options. |
| `metrics` | health + hygiene | Extra replay metrics. |
| `gate` | none (defaults only) | Promotion policy for the replay suite; it does not inherit the static `gate`. |

`RsiToolStubOptions` defaults: `matchMode: 'exact'`, `reuseMatched: false`, `parseJsonResults: true`,
`bypassApproval: true`, `allowProviderTools: false`, `onUnmatched: 'error'`. `allowLiveTools` and `fallback`
are application-supplied.

## Rollout and budgets

```ts
rollout: {
  mode: 'canary',
  canary: { stages: [0.05, 0.25, 1], minRunsPerStage: 30, minStageDurationMs: 3_600_000 },
  rollbackOn: { minRunsBeforeRollback: 20, maxErrorRate: 0.05, maxNegativeFeedbackRate: 0.1, maxCostRatio: 1.2 },
},
budgets: {
  maxCyclesPerDay: 4,
  cooldownAfterPromotionMs: 86_400_000,
  cooldownAfterRollbackMs: 3_600_000,
  maxCoachTokensPerCycle: 200_000,
  coachTokenBudgetMode: 'billable',
  cachedInputTokenWeight: 0.1,
  lockTtlMs: 300_000,
},
```

| Field | Default |
| --- | --- |
| `rollout.mode` | `'manual'` |
| `rollout.canary.stages` | `[0.1, 0.5, 1]` |
| `rollout.canary.minRunsPerStage` | `20` |
| `rollout.canary.minStageDurationMs` | `0` |
| `rollout.rollbackOn` | unset — no circuit breaker |
| `rollout.rollbackOn.minRunsBeforeRollback` | `1` when `rollbackOn` is set |
| `budgets.maxCyclesPerDay` | unset — unlimited |
| `budgets.cooldownAfterPromotionMs` | unset — no cooldown |
| `budgets.cooldownAfterRollbackMs` | unset — no cooldown |
| `budgets.maxCoachTokensPerCycle` | unset — no coach ceiling |
| `budgets.coachTokenBudgetMode` | `'billable'` |
| `budgets.cachedInputTokenWeight` | `0.1` (`DEFAULT_CACHED_INPUT_TOKEN_WEIGHT`) |
| `budgets.lockTtlMs` | `300_000` (`DEFAULT_LOCK_TTL_MS`, five minutes) |

Canary stage weights must be finite and in `(0, 1]`, and at least one stage is required; anything else throws
`RsiBoundsError` at construction. `coachTokenBudgetMode: 'billable'` discounts cached input tokens by `cachedInputTokenWeight`, so `0.1` counts a
cached token as a tenth of a token, while `'total'` compares raw `usage.totalTokens`. The billable value is
`total - cachedInputTokens * (1 - weight)`, rounded. `computeEffectiveCoachTokens(usage, { mode,
cachedInputTokenWeight })` returns the same number so a custom proposer can enforce the same ceiling.

## `createRsiAdmin()` options

`{ agentId, store }` are required; `rollout`, `budgets`, `minFailedRunsToTrigger`, `maxRunsPerCycle`,
`negativeFeedbackThreshold`, `redactor`, `now`, and `idGenerator` are optional and default to the same values
as `createRsi()`. The admin handle reads and mutates state without a model or harness, so it cannot run
`evolve()`.

## Application-owned responsibilities

The coach model, its provider quota, and its spend are yours. So are the eval suite's cases and metrics, the
redaction policy behind `coach.redactor`, and the schedule that calls `evolve()` and `checkRollouts()`.
