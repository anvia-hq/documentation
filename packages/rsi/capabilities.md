# Capabilities

`@anvia/rsi` is pre-1.0. This page states exactly what an evolution cycle may change, what it records, and
what it deliberately leaves to the application.

## Two layers

`defineEvolvableAgent()` takes one object and splits it in two.

| Layer | Fields | Evolvable |
| --- | --- | --- |
| Code-owned skeleton | `id`, `tools` (including `call`, `parseInput`, and `requiresApproval`), `guardrails`, `outputSchema`, `mcpServers`, `memory`, `observability`, `middlewares`, `lifecycle`, `context`, `retrievalContext`, `providerOptions`, and the `models` catalog | Never |
| Bounded surface | `instructions`, `skills`, `toolDescriptions`, `model`, `temperature`, `maxTokens`, `maxTurns`, `controls`, `retries`, `toolChoice`, `retrieval`, `compaction`, `custom` | Only when declared, and only within its bounds |

A surface field that is not declared cannot be proposed: the Coach receives the declared bounds as JSON and
every patch is validated against them, so an out-of-bounds value fails with `RsiBoundsError` and the revision
is stored as rejected instead of being evaluated.

The skeleton is fingerprinted (`skeletonHash`: 16 hex characters over the agent id, sorted model keys, sorted
retrieval keys, sorted tool names, output-schema presence, and declared bounds). When a code deploy changes the
skeleton, a stored revision is revalidated against the current bounds, and falls back to the current code
`initial` config if it no longer validates. Tool implementations, guardrails, and lifespan callbacks are
outside the fingerprint.

### Evolvable surface shapes

| Field | Shape |
| --- | --- |
| `instructions` | `{ initial, maxLength?, minLength? }` |
| `skills` | `{ initial?, allowCreate?, allowUpdate?, allowDelete?, maxSkills?, maxSkillLength?, delivery?, toolName? }` |
| `toolDescriptions` | `{ allow, initial?, maxLength? }` |
| `model` | `{ initial, allowed }` over the `models` keys |
| `temperature`, `maxTokens`, `maxTurns` | `NumericBound` — `{ initial, min, max }` |
| `controls` | `{ initial?, allowedValues }` with an enum allowlist per control key |
| `retries` | `{ initial, min, max }` attempts |
| `toolChoice` | `{ initial?, allowed }` |
| `retrieval` | Per named `VectorContext`: `{ topK?, minScore?, candidateTopK? }`, each an optional `NumericBound` |
| `compaction` | `{ afterTokens?, recentTurns?, recentTokens? }`, each an optional `NumericBound`; requires `memory.compaction` |
| `custom` | `defineCustomValue` or `defineCustomCollection` surfaces |

`skills.allowCreate`, `allowUpdate`, and `allowDelete` default to `true`; `delivery` defaults to
`"instructions"`; `toolName` defaults to `DEFAULT_RSI_SKILLS_TOOL_NAME` (`read_rsi_skill`). With
`delivery: "tool"`, instructions carry a compact `<rsi_skills_index>` and the full playbooks are loaded on
demand through that tool; the name may not collide with a registered tool. With `delivery: "instructions"`,
playbooks are appended to the agent instructions inside an `<rsi_skills>` block.

`defineEvolvableAgent()` rejects a `defaultModel` that is not in `models`, an empty `models` catalog, tool
description allowlists that name unregistered tools, and `evolvable.compaction` without `memory.compaction`.

## Revisions and routing

A revision is written once and then only has its status fields updated: `{ id, agentId, scopeKey?,
baseGlobalRevisionId?, parentId?, skeletonHash, config, overridePatch?, patch?, rationale, diagnosis?,
evidenceRunIds, status, rejectionReason?, createdAt, updatedAt }`.

| Status | Meaning |
| --- | --- |
| `candidate`, `evaluating` | Proposed and being evaluated. |
| `rejected` | Failed validation, the eval gate, or an operator decision. |
| `pending_approval` | Passed the gate and waits for `approve()`. |
| `canary` | Serving a traffic fraction of its scope. |
| `active` | The champion of its layer. |
| `superseded`, `rolled_back` | Replaced, or reverted by rollback. |

The first resolution — any `generate()`, `resolveRevision()`, or explicit `bootstrap()` — stores a global rollout
with a single `active` revision built from the code-declared initial config and the rationale
`Initial code-defined harness baseline.`

Routing is a pure function of the rollout and a routing key: `routingBucket(agentId, routingKey)` hashes into
`[0, 1)` and is compared with `canaryWeight`. A routing key comes from `sessionId`, then `scopeKey`, then a
generated identifier, so pass a stable session id whenever a canary is live. A run is never switched mid-session,
and routing adds no model calls.

## Run recording

Every `generate()`, `stream()`, `resolveAgent()`-built run served through the runtime collects one redacted
`RsiRunRecord`: `runId`, optional `memoryRunId`, `agentId`, `revisionId`, `role`, `sessionId?`, `scopeKey?`,
`status`, `blockedStage?`, `prompt`, `outputText`, `errorMessage?`, `turns`, `maxTurns`,
`exhaustedMaxTurns?`, `durationMs`, `usage`, `estimatedCost?`, `toolSteps`, `traceTruncated?`, `createdAt`.

Capture is bounded: `prompt`, `outputText`, and `errorMessage` are truncated to `coach.maxSnippetLength`
(default 2,000 characters), each tool argument, result, or error to `coach.maxToolTraceLength` (default 8,000),
and at most `coach.maxToolSteps` steps (default 50) are kept per run. Truncation sets `traceTruncated`, which
excludes the run from replay unless `includeTruncatedTraces` is set. Redaction uses
`coach.redactor ?? createRedactor()` from `@anvia/core/redaction`; pass `redactor: false` to store text
unredacted, which is your call and your liability. `coach.estimateCost(usage, modelKey)` fills `estimatedCost`,
which the cost gates and the canary cost ratio prefer over token counts.

## Signals

| Kind | Emitted when | Label |
| --- | --- | --- |
| `run_failed` | The run ended `failed`. | `run_failed` |
| `guardrail_blocked` | The run was blocked by a guardrail. | `guardrail_blocked:<stage>` |
| `max_turns_exhausted` | The run hit `maxTurns`. | `max_turns_exhausted` |
| `tool_error` | A recorded tool step errored. | `tool_error:<toolName>` |
| `tool_retry_loop` | One tool errored twice or more in a run. | `tool_retry_loop:<toolName>` |

Implicit signals carry `source: "implicit"` and a score of `0`. `recordFeedback(runId, { score?, label?,
comment?, metadata? })` adds one `feedback` signal per run, keyed `feedback:<runId>`, with `source: "explicit"`
and a score between `0` and `1`; repeated feedback for the same run replaces the earlier signal. Feedback text
and metadata pass through the redactor as well. `high_cost`, `high_latency`, and `judge` are valid
`RsiSignalKind` values for records you write yourself; this package does not emit them.

Triage treats a run as failing when it ended `failed` or `blocked`, when it carries any of the implicit kinds
above, or when it carries a `feedback` or `judge` score below `coach.negativeFeedbackThreshold` (default `0.5`).

## Evolution evidence

`selectEvolutionEvidence()` walks the champion's `parentId` chain (bounded at 50 ancestors), collects every
`evidenceRunIds` entry already used by those revisions, and then triages untriaged failing runs across that
lineage, newest first, up to `coach.maxRunsPerCycle` (default 50). A run used as evidence once is not offered
again, so a cycle works on new failures rather than re-litigating old ones.

## Verification gate

A candidate reaches traffic only through `@anvia/core/evals`:

1. `evals.createTarget(agent, revision)` builds the target for each side.
2. The suite from `evals.suite` (`name`, `cases`, `metrics`, plus any other `runEvalSuite` option) runs for the
   baseline and the candidate.
3. `compareEvalResults()` is applied to the result under `evals.gate`, whose unset fields fall back to
   `DEFAULT_PROMOTION_POLICY`.
4. The outcome is stored as an `RsiEvalReceipt` with the verdict, reasons, primary metric, scores, quality
   delta, cost ratio, latency ratio, the full comparison, and an optional replay summary.

The baseline result is cached per revision, config, suite fingerprint, and isolation fingerprint, so repeated
cycles do not pay for the same baseline twice.

`evals.isolation` keeps a static gate from causing side effects: `disableLiveTools: true` wraps every tool with
`createOfflineToolTransform()`, which preserves tool definitions and schemas but throws instead of executing
non-allowlisted tools, and defaults `disableMcpServers` to `true`. `disableMemory` drops memory from eval
agents. `allowLiveTools` names the read-only tools that may still run.

## Trace replay

With `evals.replay.enabled: true`, failing production runs become extra eval cases. Each replayed run is
executed against the recorded tool steps with fail-closed stubs: `matchMode` defaults to `"exact"`,
`reuseMatched` to `false`, `parseJsonResults` to `true`, `bypassApproval` to `true`, `allowProviderTools` to
`false`, and `onUnmatched` to `"error"`. MCP servers and live memory writes are detached so a replay cannot
mutate external state. `requireCases` defaults to `true`, so an enabled replay gate fails closed when no
replayable trace remains; set it to `false` to record a `skipped` summary instead.

`rsi.replayRuns(runIds, { revisionId?, scopeKey?, stub? })` runs the same machinery on demand, and
`buildReplayEvalCases`, `createTraceReplayTarget`, `createReplayHealthMetric`, and
`createReplayToolHygieneMetric` let you compose it into your own suites.

## Not provided

- Scheduling, queues, or a worker loop. Call `evolve()` and `checkRollouts()` yourself.
- Authentication, authorization, or CSRF protection. The HTTP handler only calls your hooks.
- Retention, pruning, encryption, backups, or schema migration for SQL adapters.
- Judge-based scoring, cost accounting beyond `coach.estimateCost`, and a budget ledger beyond
  `budgets.maxCyclesPerDay` and `budgets.maxCoachTokensPerCycle`.
- Migration of stored revisions when the evolvable surface changes incompatibly; the skeleton hash only
  triggers revalidation and a fallback to the code initial config.
- Multi-agent orchestration inside one runtime: one `RsiRuntime` owns one `agentId`. The HTTP handler and the
  client accept a registry of several agents.
- A hosted service. Everything runs inside your process against your store.

## Application-owned responsibilities

Store hosting and migrations, retention, authorization, tenant isolation, secrets, coach model budget and rate
limits, eval-suite quality, redaction policy, and the scheduling of `evolve()`, `checkRollouts()`, and scope
maintenance all belong to the application.
