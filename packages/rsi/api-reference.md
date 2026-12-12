# `@anvia/rsi` API reference

Every export below is a public package export at the reviewed revision. `@anvia/rsi` is pre-1.0 (`0.3.0`):
names can change in a minor release. See [Releases](/packages/rsi/releases).

```ts
import {
  createRsi,
  createRsiAdmin,
  defineEvolvableAgent,
  defineCustomValue,
  defineCustomCollection,
  createInMemoryRsiStore,
  InMemoryRsiStore,
  RsiBoundsError,
  type CreateRsiOptions,
  type RsiRuntime,
  type RsiStore,
  type HarnessConfig,
} from '@anvia/rsi'
```

## `@anvia/rsi`

### Harness definition

- `defineEvolvableAgent(options)` — declares a harness and returns an `EvolvableAgentHarness` with `id`,
  `skeletonHash`, `evolvable`, `initialConfig`, `validateConfig()`, `applyPatch()`, `diff()`,
  `describeBounds()`, and `buildAgent()`.
- `defineCustomValue(spec)` / `defineCustomCollection(spec)` — declare a `value` or `collection` custom
  evolvable surface.
- `applyHarnessPatch(spec, base, patch)` — apply a `HarnessPatch` within the declared bounds.
- `buildInitialHarnessConfig(spec)` — the code-declared initial `HarnessConfig`.
- `computeHarnessOverridePatch(base, target, spec?)` — the minimal patch between two configs, used for scoped
  overrides.
- `describeEvolvableBounds(spec)` — the bounds JSON handed to the Coach.
- `diffHarnessConfigs(before, after)` — `HarnessDiffEntry[]` with dotted field paths.
- `validateHarnessConfig(spec, config)` — validates and normalizes, or throws `RsiBoundsError`.

### Runtime

- `createRsi(options)` — returns an `RsiRuntime`.
- `createRsiAdmin(options)` — returns an `RsiAdmin` control plane without a model or harness.
- `createRsiObserver(options)` — the `AgentObserver` that records runs, tool traces, and implicit signals.
- `detectImplicitSignals(run, idGenerator, createdAt)` — the signal records a run record implies.
- `triageFailingRuns(runs, signals, { negativeFeedbackThreshold, maxRuns })` — failing runs plus their signals.
- `createInMemoryRsiStore()` / `InMemoryRsiStore` — the in-memory `RsiStore`.

### Evolution and rollout

- `evaluateCandidateRevision(input)` — runs the static and replay gates for a candidate and returns an
  `RsiEvalReceipt`.
- `selectEvolutionEvidence(input)` — untriaged failing runs across the champion lineage.
- `reconcileStaleEvaluatingRevisions(input)` — rejects orphaned `evaluating` revisions; returns
  `{ revisions, reconciledRevisionIds }`.
- `computeEffectiveCoachTokens(usage, { mode?, cachedInputTokenWeight? })` — the coach budget arithmetic.
- `decideCanaryTransition(input)` — a `RolloutCheckResult` from rollout, metrics, and thresholds.
- `computeRevisionMetrics(revisionId, runs, signals, negativeFeedbackThreshold?)` — `RsiRevisionMetrics`.
- `selectRolloutTarget(rollout, routingKey)` — `{ revisionId, role }` for one request.
- `routingBucket(agentId, routingKey)` — the deterministic `[0, 1)` canary bucket.

### Scopes and locks

- `resolveLayeredConfig({ harness, revision, globalChampionConfig })` — the effective `HarnessConfig`.
- `buildScopedLockKey(kind, agentId, scopeKey)` — `evolve:` or `rollout:` lease key.
- `normalizeScopeKey(scopeKey)` — trimmed key, `undefined` for global.

### Replay

- `replayRecordedRun(input)` — replays one recorded run with fail-closed tool stubs.
- `buildReplayEvalCases(runs, { maxCases?, includeTruncatedTraces? })` — eval cases from recorded runs.
- `createTraceReplayTarget(input)` — an `EvalTarget` that replays recorded runs.
- `createReplayHealthMetric()` — the `replay_completed` metric.
- `createReplayToolHygieneMetric()` — the `replay_tool_hygiene` metric.
- `isReplayableRun(run, { includeTruncatedTraces? })` — whether a run has usable trace data.
- `createRecordedToolStubController(steps, options?)` — recorded tool step matcher.
- `canonicalizeToolArgs(args)` — stable JSON for tool-argument matching.
- `createOfflineToolTransform(options?)` — fail-closed `transformTools` for static evals and workers.

### Constants

| Export | Value |
| --- | --- |
| `DEFAULT_RSI_SKILLS_TOOL_NAME` | `'read_rsi_skill'` |
| `DEFAULT_MIN_FAILED_RUNS` | `5` |
| `DEFAULT_MAX_RUNS_PER_CYCLE` | `50` |
| `DEFAULT_MAX_REJECTED_HISTORY` | `10` |
| `DEFAULT_LOCK_TTL_MS` | `300000` |
| `DEFAULT_CACHED_INPUT_TOKEN_WEIGHT` | `0.1` |
| `DEFAULT_NEGATIVE_FEEDBACK_THRESHOLD` | `0.5` |
| `DEFAULT_MAX_SNIPPET_LENGTH` | `2000` |
| `DEFAULT_MAX_TOOL_TRACE_LENGTH` | `8000` |
| `DEFAULT_MAX_TOOL_STEPS` | `50` |
| `DEFAULT_PROMOTION_POLICY` | `{ minQualityDelta: 0, maxRegressions: 0, scoreTolerance: 0, includeOptionalMetrics: false }` |

### Errors

- `RsiError` — base class with `code`.
- `RsiBoundsError` — `code: 'RSI_BOUNDS_ERROR'`, `issues`.
- `RsiStateError` — `code: 'RSI_STATE_ERROR'`.
- `RsiNotFoundError` — `code: 'RSI_NOT_FOUND'`.
- `RsiLockError` — `code: 'RSI_LOCK_ERROR'`, `lockKey`, `holderId`, `expiresAt`.
- `RsiStorageError` — `code: 'RSI_STORAGE_ERROR'`.

### Types

Harness: `DefineEvolvableAgentOptions`, `EvolvableAgentHarness`, `EvolvableSurfaceSpec`,
`EvolvableInstructionsSpec`, `EvolvableSkillsSpec`, `EvolvableToolDescriptionsSpec`, `EvolvableModelSpec`,
`EvolvableControlsSpec`, `EvolvableRetriesSpec`, `EvolvableToolChoiceSpec`, `EvolvableRetrievalEntrySpec`,
`EvolvableCompactionSpec`, `EvolvableCustomValueSpec`, `EvolvableCustomCollectionSpec`,
`EvolvableCustomSurfaceSpec`, `NumericBound`, `HarnessConfig`, `HarnessPatch`, `HarnessDiffEntry`,
`HarnessRevision`, `RevisionStatus`, `HarnessBuildAgentOverrides`, `RsiVirtualSkill`, `RsiSkillsDeliveryMode`,
`RsiRetryConfig`, `RsiRetrievalConfig`, `RsiCompactionConfig`, `RsiCustomCollectionPatch`,
`RsiCustomSurfacePatch`, `RsiCustomSurfaceAgentContribution`, `RsiCustomValidationResult`.

Runtime and control: `CreateRsiOptions`, `CreateRsiAdminOptions`, `RsiRuntime`, `RsiAdmin`, `RsiStore`,
`RolloutState`, `RolloutCheckResult`, `RsiRunOptions`, `RsiRunMetadata`, `RsiRunRecord`, `RsiRunRole`,
`RsiEffectiveLayer`, `RsiGenerateOutcome`, `RsiStreamResult`, `RsiToolTraceStep`, `RsiSignalRecord`,
`RsiSignalKind`, `RsiFeedbackInput`, `RsiRevisionMetrics`, `RsiCycleRecord`, `RsiEvalReceipt`,
`RsiEvalReplaySummary`, `RsiLockLease`, `RsiLockErrorDetails`, `ListRunsOptions`, `ListScopeFilter`.

Evolution and configuration: `RsiCoachOptions`, `CoachProposal`, `CoachProposeContext`, `CoachBudgetContext`,
`RsiCoachTokenBudgetMode`, `RsiPromotionPolicy`, `RsiEvalGateOptions`, `RsiEvalIsolationOptions`,
`RsiOfflineToolOptions`, `RsiRolloutOptions`, `RsiRolloutMode`, `RsiCanaryOptions`, `RsiRollbackThresholds`,
`RsiBudgetOptions`, `RsiEvolveOptions`, `RsiEvolveProgressPhase`, `RsiEvolveProgressEvent`,
`RsiEvolveProgressCallback`, `RsiEvolveReadiness`, `RsiReconcileEvaluationsOptions`,
`RsiReconcileEvaluationsResult`.

Replay and tools: `RsiToolStubOptions`, `RsiToolStubMatchMode`, `RsiToolStubInvocation`,
`RecordedToolStubController`, `RsiTraceReplayGateOptions`, `RsiReplayExpected`, `RsiReplayTargetOutput`,
`RsiReplayRunResult`.

### `RsiRuntime`

```ts
type RsiRuntime<Output = string> = {
  readonly agentId: string
  readonly store: RsiStore
  bootstrap(options?: { scopeKey?: string }): Promise<RolloutState>
  resolveRevision(routing?: {
    sessionId?: string
    scopeKey?: string
    revisionId?: string
  }): Promise<{
    revision: HarnessRevision
    role: RsiRunRole
    effectiveLayer: RsiEffectiveLayer
    effectiveConfig: HarnessConfig
  }>
  resolveAgent(routing?: {
    sessionId?: string
    scopeKey?: string
    revisionId?: string
  }): Promise<{
    agent: Agent<Output>
    revision: HarnessRevision
    role: RsiRunRole
    effectiveLayer: RsiEffectiveLayer
    effectiveConfig: HarnessConfig
  }>
  generate(options: RsiRunOptions<Output>): Promise<RsiGenerateOutcome<Output>>
  stream(options: RsiRunOptions<Output>): Promise<RsiStreamResult<Output>>
  recordFeedback(runId: string, feedback: RsiFeedbackInput): Promise<RsiSignalRecord>
  evolve(options?: RsiEvolveOptions): Promise<RsiCycleRecord>
  getEvolveReadiness(options?: { scopeKey?: string }): Promise<RsiEvolveReadiness>
  reconcileStaleEvaluations(
    options?: RsiReconcileEvaluationsOptions,
  ): Promise<RsiReconcileEvaluationsResult>
  getEvolutionLock(options?: { scopeKey?: string }): Promise<RsiLockLease | undefined>
  checkRollouts(options?: { scopeKey?: string }): Promise<RolloutCheckResult>
  replayRuns(
    runIds: readonly string[],
    options?: { revisionId?: string; scopeKey?: string; stub?: RsiToolStubOptions },
  ): Promise<readonly RsiReplayRunResult[]>
  listRevisions(limit?: number, filter?: ListScopeFilter): Promise<readonly HarnessRevision[]>
  getRevision(revisionId: string): Promise<HarnessRevision | undefined>
  getRollout(options?: { scopeKey?: string }): Promise<RolloutState>
  listRollouts(): Promise<readonly RolloutState[]>
  setScopeOverride(
    scopeKey: string,
    patch: HarnessPatch,
    options?: { rationale?: string; evaluate?: boolean; directPromote?: boolean },
  ): Promise<HarnessRevision>
  clearScope(scopeKey: string): Promise<void>
  diffRevisions(fromRevisionId: string, toRevisionId: string): Promise<readonly HarnessDiffEntry[]>
  getRevisionMetrics(
    revisionId: string,
    since?: string,
    options?: { scopeKey?: string },
  ): Promise<RsiRevisionMetrics>
  approve(revisionId: string, options?: { directPromote?: boolean }): Promise<RolloutState>
  reject(revisionId: string, reason?: string): Promise<HarnessRevision>
  promote(revisionId: string): Promise<RolloutState>
  rollback(options?: {
    targetRevisionId?: string
    reason?: string
    scopeKey?: string
  }): Promise<RolloutState>
  pause(options?: { scopeKey?: string }): Promise<RolloutState>
  resume(options?: { scopeKey?: string }): Promise<RolloutState>
  close(): Promise<void>
}
```

`RsiAdmin` exposes `listRevisions`, `getRevision`, `getLatestEvalReceipt`, `listEvalReceipts`, `listCycles`,
`listRuns`, `getRun`, `getRollout`, `listRollouts`, `getEvolveReadiness`, `getEvolutionLock`,
`reconcileStaleEvaluations`, `diffRevisions`, `getRevisionMetrics`, `recordFeedback`, `checkRollouts`, `approve`,
`reject`, `promote`, `rollback`, `pause`, `resume`, `clearScope`, and `close`. It has no `bootstrap`,
`resolveRevision`, `resolveAgent`, `generate`, `stream`, `evolve`, `setScopeOverride`, or `replayRuns`.

### `RsiStore`

`RsiStore` is a type-only contract with revision, rollout, run, signal, eval-receipt, cycle, and lease methods:
`getRevision`, `listRevisions`, `putRevision`, `updateRevisionStatus`, `getRollout`, `listRollouts`,
`putRollout`, `deleteRollout`, `putRun`, `getRun`, `listRuns`, `putSignal`, `listSignals`, `putEvalReceipt`,
`getLatestEvalReceipt`, `listEvalReceipts`, `putCycle`, `listCycles`, `acquireLock`, `getLock` (optional),
`releaseLock`, and `close` (optional). See [Stores](/packages/rsi/stores).

## `@anvia/rsi/sqlite`

- `SqliteRsiStore`: `RsiStore` over `bun:sqlite` on Bun or `node:sqlite` on Node.js, selected from the runtime.
- `createSqliteRsiStore(options)` — `{ path }`.
- `SqliteRsiStoreOptions` — `{ path: string }`.

## `@anvia/rsi/postgres`

- `PostgresRsiStore`, `createPostgresRsiStore(connection, options?)`.
- `postgresDriver(connection)` — adapts a `pg` pool or connection string to the SQL driver seam.
- `postgresSchemaSql`, `POSTGRES_DDL`, `SQL_SCHEMA_VERSION`, `SQL_TABLES`.
- Types: `PostgresPoolLike`, `PostgresStoreConnection`, `PostgresRsiStoreOptions`, `SqlDriver`, `SqlQuery`,
  `SqlRow`.

## `@anvia/rsi/drizzle`

- `DrizzleRsiStore`, `createDrizzleRsiStore(db, options?)`, `drizzleDriver(db)`.
- Schema: `anviaRsiTables`, `anviaRsiMeta`, `anviaRsiRevisions`, `anviaRsiRollouts`, `anviaRsiRuns`,
  `anviaRsiSignals`, `anviaRsiEvalReceipts`, `anviaRsiCycles`, `anviaRsiLocks`, `drizzleRsiExportNames`.
- Types: `DrizzleRsiStoreOptions`, `DrizzleDatabaseLike`.

## `@anvia/rsi/prisma`

- `PrismaRsiStore`, `createPrismaRsiStore(client, options?)`, `prismaDriver(client, transaction?)`.
- Schema: `prismaRsiSchema`, `prismaRsiModelNames`.
- Types: `PrismaRsiStoreOptions`, `PrismaClientLike`, `PrismaRawClient`.

## `@anvia/rsi/protocol`

- Parsers: `parseRsiApproveBody`, `parseRsiDiffQuery`, `parseRsiFeedbackBody`, `parseRsiListCyclesQuery`,
  `parseRsiListRevisionsQuery`, `parseRsiListRunsQuery`, `parseRsiMetricsQuery`, `parseRsiOverviewQuery`,
  `parseRsiRejectBody`, `parseRsiReplayBody`, `parseRsiRollbackBody`, `parseRsiScopeBody`,
  `parseRsiScopeQuery`, `parseRsiSetScopeOverrideBody`.
- Error: `RsiProtocolError` with `status` and `issues`.
- View models: `formatHarnessDiff`, `summarizeEvalReceipt`, `summarizeRolloutStatus`, `buildRevisionGraph`,
  `buildRsiOverviewFromData`.
- Types: `RsiHttpAction`, `RsiHttpErrorCode`, `RsiHttpErrorBody`, `RsiApproveRequestBody`, `RsiRejectRequestBody`,
  `RsiRollbackRequestBody`, `RsiScopeRequestBody`, `RsiSetScopeOverrideRequestBody`, `RsiFeedbackRequestBody`,
  `RsiReplayRequestBody`, `RsiReplayStubWireOptions`, `RsiDiffQuery`, `RsiListCyclesQuery`,
  `RsiListRevisionsQuery`, `RsiListRunsQuery`, `RsiMetricsQuery`, `RsiOverviewQuery`, `RsiOverview`,
  `RsiRolloutSummary`, `RsiRevisionGraphNode`, `RsiFormattedDiffEntry`, `RsiEvalReceiptSummary`,
  `RsiEvalMetricSummaryRow`.

## `@anvia/rsi/http`

- `createRsiHttpHandler(options)` — Web Standard `Request -> Response`.
- `getRsiOverview(runtime, options?)` — the dashboard aggregate.
- `mapRsiErrorToHttp(error)` — `{ status, body }`.
- Types: `CreateRsiHttpHandlerOptions`, `RsiHttpAuthorization`, `RsiMappedHttpError`, `RsiRuntimeRegistry`,
  `GetRsiOverviewOptions`, `RsiControlRuntime`.

## `@anvia/rsi/client`

- `createRsiClient(options)` — typed `fetch` client.
- `RsiClientError` — `status`, `code`, `issues`, `body`.
- Types: `RsiClient`, `CreateRsiClientOptions`, `RsiClientRequestOptions`, `RsiClientDiffResult`,
  `RsiClientReceiptResult`, `RsiHeadersInit`, `RsiRequestCredentials`.
