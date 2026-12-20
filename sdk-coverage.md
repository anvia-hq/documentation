# SDK coverage review

Maintain an explicit documentation decision for each non-internal public entrypoint. Import checks
only validate APIs present in examples; they cannot reveal an exported API that nobody documented.

## Source and inventory

`scripts/sdk-coverage.json` records 129 public entrypoints across 38 public SDK packages at reviewed
source revision `2c057cebff1c9f5e73269e4fab38a79065e7db11`. Each entry links its owning guide and
reference, with an export-name count and SHA-256 snapshot. The checker resolves TypeScript exports
from source, including re-exports and types; `@anvia/core/internal/*` is excluded, as would be any
package marked private. A new/removed entrypoint or changed exported name set requires editorial
review.

The map is entrypoint-level coverage, not a claim that every exported type or behavior has a
complete explanation. Name hashes do not detect changed signatures, defaults, or implementation
behavior under the same names. Review those changes against the source, checked examples, and
runtime tests. Types and aliases can belong to an existing feature/reference without a separate
tutorial. The `features` entries tie selected APIs to complete examples and named offline tests, and
one named test may cover more than one feature; `utilities` records reference coverage or a reason
for excluding a dedicated tutorial.

A sixth review, on 2026-12-20, moves the baseline from `06582535` to `2c057ceb`. It covers the
generative UI upgrade (Core 1.28.0, Client 1.12.0, React 1.6.0/1.6.1, CLI 1.10.0, Extensions 0.9.0,
Studio 1.11.1): exported name sets changed for `@anvia/core/ui` (28 → 91 exports), `@anvia/react/ui`
(31 → 68), `@anvia/react` (141 → 178), `@anvia/client` (53 → 72), `@anvia/core` (305 → 306),
`@anvia/core/tool` (58 → 59), and `@anvia/grok` (46 → 47). New feature entries tie the data-binding,
surface, catalog-negotiation, and A2UI adapter contracts to complete checked examples and offline
runtime tests. Provider model additions (`gpt-6.3-astra`, `grok-imagine-image-2.0` and
`GROK_IMAGINE_IMAGE_2_0`), the dependency-refresh patch releases (sandbox 1.6.2, Anthropic 1.5.2,
Azure 1.1.1, memory-prisma 1.5.1, Langfuse 1.4.4, Lens 1.3.4), and the Channels packages
(`@anvia/channel-agent` 0.6.0, `@anvia/slack` 0.5.0, reviewed against Channels source `6a0e62a`) are
covered on their package pages. Review the package release pages for the user-visible changes; the
snapshot only proves the exported names.

A fifth review, on 2026-12-12, moves the baseline from `a778f7f4` to `06582535`. It adds six public
entrypoints: the `@anvia/extensions/tools/arxiv`, `/wikipedia`, `/youtube`, and `/weather` toolkits,
plus `@anvia/extensions/tools/code-mode` and its optional `/quickjs` executor. Name sets changed for
`@anvia/extensions` (212 → 254 exports) and its `tools` barrel (162 → 204), and for all six provider
packages, which gained callable providers (with compatible-endpoint factories in `@anvia/openai`): `@anvia/anthropic`
(20 → 27), `@anvia/azure` (14 → 21), `@anvia/gemini` (31 → 38), `@anvia/grok` (40 → 46),
`@anvia/mistral` (25 → 31), and `@anvia/openai` (45 → 57). The dependency-refresh patch releases
(`@anvia/core` 1.27.1, `@anvia/mcp` 1.2.9, `@anvia/lens` 1.3.3, `@anvia/sandbox` 1.6.1,
`@anvia/react` 1.5.1, the vector adapters, and CLI 1.8.2) kept their exported names. Review the
package release pages for the user-visible changes; the snapshot only proves the exported names.

A fourth review, on 2026-12-05, moves the baseline from `bb93ed32` to `a778f7f4`. It adds 21 public
entrypoints: the eight `@anvia/rsi` subpaths of the new pre-1.0 self-improvement package
(`@anvia/rsi`, `/sqlite`, `/postgres`, `/drizzle`, `/prisma`, `/protocol`, `/http`, `/client`), the
generative-UI surfaces `@anvia/core/ui` and `@anvia/react/ui`, and eleven
`@anvia/extensions/tools/*` toolkits (reasoning, user-feedback, sql, code-interpreter, email,
web-crawl, tavily, exa, twelve-data, alpha-vantage, ui). Existing name sets changed for `@anvia/core` (305 exports), `@anvia/extensions` (212) and its `tools` barrel (162), `@anvia/react` (141), `@anvia/studio` (179), `@anvia/cli` (193),
`@anvia/core/agent/interactions` (16) and `@anvia/core/completion` (100). Review the package release pages for the user-visible changes; the
snapshot only proves the exported names.

A third 2026-11-28 review moves the baseline from `386b66ba` to `bb93ed32`. Only `@anvia/cli`
changed: 1.6.0 rebuilt the CLI on a shared command foundation, added the `memory` domain, and grew the
root export from 30 to 139 names while removing `addRegistryItem`, `initializeProject`,
`inspectInstalledItems`, `updateInstalledItems`, `SkillsTargetResult`, `SkillsWriteMode`, and
`SkillsWriteResult`. The [CLI API reference](/packages/cli/api-reference) documents the new surface
and the [1.6.0 release notes](/packages/cli/releases#breaking-changes-in-1-6-0) map the removals.

A second 2026-11-28 review moved the baseline from `dd0dec5c` to `386b66ba`. It added the 15
`@anvia/extensions` 0.3.0 entrypoints (root, `tools`, ten toolkit subpaths, `guardrails`,
`middlewares`, and `hooks`), documented under [`@anvia/extensions`](/packages/extensions). It also
covers `@anvia/core` 1.25.1 (`createToolkit`, `isToolkit`, and toolkit types in `@anvia/core` and
`@anvia/core/tool`; `AgentLifecycleInput`, `normalizeAgentLifecycle`, and `composeAgentLifecycle` in
`@anvia/core` and `@anvia/core/agent`; the optional `forcedToolChoice` capability),
`@anvia/anthropic` 1.4.3, `@anvia/sandbox` 1.5.0 (`sandboxToolkit`, `desktopToolkit`, the Docker
`pull` policy, local `studioSandbox()` handles, and their option types in `@anvia/sandbox` and
`@anvia/sandbox/remote`), and `@anvia/studio` 1.6.0 sandbox auto-discovery and opt-in disposal.

The earlier 2026-11-28 review moved the baseline from `7815383f` to `dd0dec5c` and covers `@anvia/core`
1.24.1 and `@anvia/anthropic` 1.4.2: LLM judges omit `temperature` unless set and accept an opt-in
`temperature`, the `temperature` completion capability and Anthropic's `temperature: false`, cause
messages and inferred invalid kinds in `EvalOutcome.fromError()`, and non-retryable 4xx handling in
`extract()`. No exported names changed. The 2026-11-26 review moved the baseline from `2322fcd9`
to `7815383f`.

The 2026-11-25 review moved the baseline from `7aa42c0a` to `2322fcd9` and covers the React UI
merge into `@anvia/react` (the separate package was removed and its 14 entrypoints became
`@anvia/react/*`), the RAG and vector-store developer-experience release (`createVectorIndex()`,
chunking defaults, text-only `embedDocuments()` input, filter shorthand, reranking, `VectorStore.delete()`,
`ContextSource`, and adapter `[Symbol.asyncDispose]()`), the knowledge-graph DX release
(`createKnowledgeGraph()`, `createGraphContext()`, `formatGraphContext()`, bounded retrieval defaults,
schema strictness, progress and invalid-fact events, derived Neo4j/Memgraph resources, and Memgraph
`dotProduct` parity), the `skills` context-breakdown segment with its client, React, and Studio
plumbing, and the graduation of `@anvia/durable`, `@anvia/azure`, and `@anvia/jev` to v1.

The 2026-11-23 review moved the baseline from `e751560f` to `7aa42c0a` and covers the context token breakdown, dynamic domain search, versioned memory writes, the Durable async execution model with Postgres, Drizzle, and Prisma stores and its owning-runtime, shared-worker, store-only, and observer roles, the `@anvia/core/evals` developer-experience release (case tags and trials, target caching, judge metrics, baseline comparison, CLI flags, and dataset loading), the provider model-lineup refresh with shared helpers in `@anvia/core/internal/provider`, and evaluation metadata forwarding in the OTel, Lens, and Langfuse reporters.

The 2026-11-04 review covers the sandbox remote runtime, terminals, tunnels, and desktop;
`@anvia/client/durable-chat`; the React UI sandbox viewers; richer vector filters and metrics;
durable agent compatibility and payload admission; and the retirement of `@anvia/browser`. It
refreshes export-name snapshots and adds the new entrypoints, but a hash only records names. The
guides and checked examples establish behavior coverage.

## Run the checks

Keep an installed Anvia checkout beside the docs, or set `ANVIA_REPO` to its absolute path. The
Anvia repository is a Bun workspace, so install it with `bun install --frozen-lockfile`.

In that SDK checkout, run `bun --filter @anvia/core build` and
`bun --filter @anvia/otel build` before runtime checks. Lens imports OTel through its public exports; provider
source imports Core through workspace exports that resolve to `dist/`; a clean checkout has no
generated Core files until this build runs. Both CI validation jobs perform this prerequisite.

Run the following commands from the documentation repository:

```sh
node scripts/audit-rc-api.mjs --sdk --source
node scripts/check-sdk-coverage.mjs
node --test scripts/test-sdk-coverage.mjs
node scripts/typecheck-rc-snippets.mjs --source
node scripts/check-sdk-runtime.mjs
pnpm docs:build
```

`audit-rc-api.mjs` also accepts `--cli --source` for the CLI pages. Its unscoped form now skips the
Channels packages listed in the inventory's `externalPackages`.

The coverage checker audits static Anvia imports in TypeScript/JavaScript fences under `sdk/`,
`packages/`, `examples/`, `channels/`, `lens/`, `studio/`, and `faqs/`. SDK-owned packages must resolve
to public entrypoints and exported named/default bindings. Known Channels packages are reported as
out of scope because they need the sibling Channels implementation; unknown package names still
fail. Directories outside that list — `guide/`, `features/`, `references/`, and the root pages — are
covered only by the broader snippet typecheck. This is not an independent Channels API audit.

The broader snippet checker scans repository Markdown and public LLM text files. Complete
`anvia-check` fences enable all TypeScript diagnostics; ordinary fragments receive selected API
shape diagnostics and may rely on application variables. An unmarked fragment is collected only
when its text contains an `@anvia/` specifier, so an SDK-shaped fragment without an import line is
not checked. Only complete marked examples establish
standalone type correctness. The SDK source directory is excluded even when CI nests its checkout inside the docs repository.
Other local untracked Markdown may affect scan counts. Neither checker
validates shell commands, dynamic imports, provider availability, or deployment health.

Runtime checks execute selected actual Markdown examples with fake providers and synthetic data.
They verify deterministic contracts, not production services. The coverage CI workflow checks out
the full reviewed SDK revision from the inventory and runs these gates. The deployment workflow reads the same inventory revision for its focused checks.

## Review a changed SDK surface

1. Read the source diff and changed exports. Update the guide/reference or record a justified
   integration-only decision; do not refresh a failing snapshot just to silence the check.
2. Add complete examples for representative contracts and offline runtime cases for behavior that
   types cannot prove. Keep the feature's page, marker, symbols, and runtime-test name in the map.
3. Update the entrypoint's guide/reference links. Use one canonical page for aliases and re-exports.
4. On a clean SDK package working tree, explicitly refresh the reviewed revision and name hashes:

   ```sh
   node scripts/check-sdk-coverage.mjs --refresh
   ```

5. Inspect the inventory diff and run every check above. Commit the inventory with its explanatory
   documentation changes. CI reads this revision rather than following an unreviewed branch tip.

## Tested documentation added in this review

| Contract | Complete example | Offline checks |
| --- | --- | --- |
| Lens eval correlation | [Complete evaluation suite](/lens/evaluations/run-evaluations) | Actual trace/exported-result ID linkage with a scripted model and local receiver. |
| Lens datasets | [Published-version helper](/lens/evaluations/datasets/versions) | Object-form options, authenticated reads, and pinned dataset identity. |
| Lens prompts | [Compile helper](/packages/lens/api-reference#versioned-prompts) | Deployment selector, numeric identity, compilation failures, and closed-client behavior. |
| OpenAI decisions | [Provider example](/packages/openai/decisions) | Provider confidence, encoded state, disabled SDK retries, and refusal identity. |
| Durable goals | [Goal runtime](/packages/durable/goals) | Verified completion and reuse after database reopen. |
| Durable steering | [Queued input](/packages/durable/steering) | Deduplicated receipts, conflicting input, and committed application events. |
| Durable compaction | [Registration factory](/packages/durable/compaction) | Canonical history, summary checkpoint, and omitted summary temperature. |
| Eval expectations | [Negative controls](/sdk/evaluations#assert-intentional-negative-cases) | Expected failures and unexpected invalid judgments. |
| Eval responders | [Approval/question target](/sdk/evaluations#respond-to-agent-interactions-in-evaluations) | Continuation responses and exhausted response limits. |
| Message metadata | [Custom message schema](/sdk/messages/roles#validate-application-metadata) | Invalid fields and non-JSON transforms. |
| Continuations | [Server handler](/sdk/agents/interactions#validate-stored-continuations-and-incoming-responses) | Matching, authorization, and duplicate claims. |
| Client transports | [Custom SSE consumer](/sdk/streaming/server-transport#consume-a-custom-event-stream) | JSONL/SSE, HTTP errors, invalid data, and cancellation. |
| Client errors | [Masking and normalization](/packages/client/protocol-and-state#public-error-boundaries) | Safe public mapping versus retained local details. |
| Custom models | [Typed controls](/sdk/providers/model-boundary#_7-declare-controls-in-a-custom-model) | Defaults, overrides, invalid controls, and missing context metadata. |
| Provider output | [Catch and retry boundary](/sdk/structured-output/validation-errors#_4-handle-invalid-provider-output) | Retry kinds and streaming progress; adapter/tool errors tested separately. |
| Memory keys | [Custom-store factory](/sdk/memory/custom-stores#_6-reuse-the-official-scope-key-helper) | Scope separation and consistent keys across operations. |
| Embedding helpers | [Distance reference](/packages/core/api-reference#embedding-distances) | Zero vectors and dimension mismatches. |
| Vector filters and metrics | [Metadata filters](/sdk/knowledges/metadata-filters) | N-ary operators, `ne`/`in`/`gte`/`lte`, euclidean scoring, and filtered search. |
| Pipeline routing | [Branch selection](/sdk/pipelines/decisions-and-routing) | Only the chosen branch runs and the decision entry is retained in the output. |
| Graph helpers | [Schema adapter reference](/packages/graph/api-reference#schema-adapter-helpers) | Invalid property values and reserved names. |
| Generative UI data bindings | [Bindings and field checks](/sdk/tools/generative-ui) | JSON Pointer resolution, pointer safety, and declarative field validation. |
| Generative UI surfaces | [Live surface reducer](/sdk/tools/generative-ui) | Surface creation, transient emission, and data updates. |
| Generative UI catalog negotiation | [Client catalog metadata](/sdk/tools/generative-ui) | Metadata round-trip, invalid metadata, and UI-tool filtering. |
| A2UI v1.0 adapter | [A2UI round-trip](/sdk/tools/generative-ui) | Message validation, surface application, and composed-node round-trip. |

## Integration utility decisions

The [Core utility reference](/packages/core/api-reference#integration-utility-reference) covers
completion formatting/discriminators, local tool normalization, vector-context detection, eval
selectors/reporters, and named execution errors. Numerical distances use a compact checked example.
The [Graph reference](/packages/graph/api-reference#schema-adapter-helpers) explains its narrower
property contract. [Grok constants](/packages/grok/api-reference#named-model-constants) list the
source identifiers without claiming live availability.

Low-level guardrail runners and policy-composition helpers are intentionally integration-only: the
application guide teaches policies attached to Agents. `passesLuhn` is a checksum primitive and
gets a boundary note rather than a payment-validation tutorial. Each exclusion and exact public
import path is recorded in the inventory. These decisions do not make the APIs private.
