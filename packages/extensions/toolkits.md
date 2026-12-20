# Toolkits

Each toolkit factory returns a core [`Toolkit`](/sdk/tools/toolkits). Pass it in `Agent({ tools })`
next to ordinary tools. Every factory accepts the toolkit options `include`, `exclude`, `prefix`,
`requiresApproval`, `timeoutMs`, and `instructions` in addition to its own options.

- `include` and `exclude` take the unprefixed tool names listed below.
- A toolkit-level `requiresApproval` **replaces** each selected tool's own setting. Passing `false`
  removes the default approval from `shell`'s `run_command`, `delete_file`, `git_commit`,
  `sql_execute`, `send_email`, and the approval-gated Tavily and Exa tools, and from `execute_code`
  when `codeMode` is built with `approvalPolicy: 'require_execution_approval'`.
- `instructions: false` omits the toolkit's default instructions; a string replaces them.

## Toolkit reference

| Factory | Tools | Requires approval by default | Key defaults |
| --- | --- | --- | --- |
| `filesystem({ rootDir })` | `read_file`, `list_files`, `grep`; plus `write_file`, `edit_file`, `delete_file` unless `readOnly: true` | `delete_file` | `readOnly: false`, `maxFileBytes: 512_000`, `maxEntries: 200`, `maxMatches: 100`, `maxScannedFiles: 5_000`, `maxMatchLineChars: 500` |
| `shell({ rootDir })` | `run_command` | `run_command` | `mode: 'execFile'`, `allowSubdirCwd: true`, `inheritEnv: false`, `timeoutMs: 30_000`, `maxOutputBytes: 256_000`, `maxOutputChars: 16_000` |
| `git({ rootDir })` | `git_status`, `git_diff`, `git_log`, `git_show`, `git_branch`; plus `git_stage`, `git_commit` when `readOnly: false` | `git_commit` | `readOnly: true`, `timeoutMs: 15_000`, `maxOutputBytes: 512_000`, `maxOutputChars: 16_000`, `gitBinary: 'git'` |
| `httpClient({ baseUrl })` or `httpClient({ allowedHosts })` | `http_request` | none | all six methods allowed, `maxBytes: 512_000`, `maxChars: 16_000`, `maxRedirects: 3`, `timeoutMs: 15_000` |
| `webFetch()` | `web_fetch` | none | `maxBytes: 1_000_000`, `maxChars: 16_000`, `maxRedirects: 5`, `timeoutMs: 15_000`, user agent `anvia-web-fetch/0.1` |
| `webSearch({ provider })` | `web_search` | none | `maxResults: 5`; model-supplied counts capped at `maxResultsLimit` (default the larger of 10 and `maxResults`) |
| `webCrawl({ provider })` | `crawl`, `map_site`, `extract`, limited to the capabilities the provider implements | none | `maxPages: 10`, `maxPagesLimit: 50`, `maxDepth: 2`, `maxDepthLimit: 5`, `mapLimit: 100`, `mapLimitLimit: 1_000`, `maxExtractUrls: 5`, `maxCharsPerPage: 8_000`, `maxTotalChars: 40_000` |
| `tavilyTools({ apiKey })` | 14 `tavily_*` tools, one per Tavily endpoint | `tavily_generate_keys`, `tavily_deactivate_keys` | `maxResponseBytes: 8_000_000`, `maxCharsPerResult: 8_000`, `maxTotalChars: 40_000`, `maxLimit: 100`, `maxOutputChars: 100_000`, per-endpoint timeouts from 30 seconds to 5 minutes |
| `exaTools({ apiKey })` | 64 tools for search, monitors, agent runs, batches, and Websets; plus Team Management tools when `teamManagement` is set | mutating and deleting tools, Team Management key tools | `maxBytes: 2_000_000`, `maxChars: 60_000`, `maxFieldChars: 12_000`, `timeoutMs: 60_000` |
| `twelveData({ apiKey })` | one read-only tool per Twelve Data endpoint, including `batch` and `api_usage`, plus one per technical indicator | none | `maxPoints: 100`, `maxPointsLimit: max(1000, maxPoints)`, `maxChars: 40_000`, `maxResponseBytes: 2_000_000` |
| `alphaVantage({ apiKey })` | one read-only tool per Alpha Vantage function, named after the function in lower case | none | `maxChars: 24_000`, `maxBytes: 10_000_000` |
| `arxiv()` | `arxiv_search`, `arxiv_paper` | none | `maxResults: 5`, `maxResultsLimit: 20`, `maxAbstractChars: 2_000`, `maxBytes: 4_000_000`, `timeoutMs: 30_000` |
| `wikipedia()` | `wikipedia_search`, `wikipedia_page` | none | `language: 'en'`, `maxResults: 5`, `maxResultsLimit: 20`, `maxChars: 8_000`, `maxBytes: 2_000_000`, `timeoutMs: 15_000` |
| `youtube({ apiKey })` | `youtube_search`, `youtube_video`, `youtube_channel_videos` | none | `maxResults: 5`, `maxResultsLimit: 50` (the largest value accepted), `maxChars: 1_000`, `maxBytes: 4_000_000`, `timeoutMs: 20_000` |
| `weather()` | `weather_geocode`, `weather_current`, `weather_forecast` | none | `units: 'metric'`, `days: 5` (at most 16), `maxChars: 200`, `maxBytes: 2_000_000`, `timeoutMs: 20_000` |
| `todo()` | `todo_read`, `todo_write` | none | `maxItems: 50`, in-memory store |
| `scratchpad()` | `note_get`, `note_set`, `note_delete`, `note_list` | none | in-memory store with `maxEntries: 100` and `maxValueChars: 16_000` |
| `datetime()` | `current_time`, `convert_timezone`, `date_math` | none | `defaultTimeZone: 'UTC'` |
| `math()` | `calculate` | none | `maxExpressionLength: 500`, `maxDepth: 64` |
| `reasoning()` | `think`, `analyze`; plus `search_knowledge` when `knowledge` is set | none | `maxSteps: 100`, history kept in memory for the toolkit instance |
| `userFeedback()` | `ask_user` | none | core question interaction; the run suspends until the user answers |
| `sql({ driver })` | `list_tables`, `describe_table`, `sql_query`; plus `sql_execute` when `readOnly: false` | `sql_execute` | `readOnly: true`, `maxRows: 100`, `maxChars: 16_000`, `maxCellChars: 1_000`, `timeoutMs: 30_000` |
| `codeInterpreter({ sandbox })` | `run_code` | none | `languages: DEFAULT_CODE_LANGUAGES` (`python` → `python3`, `javascript` → `node`), `maxCodeChars: 50_000`, `maxOutputChars: 16_000`, `timeoutMs: 30_000`, `scriptDir: '.anvia-code'` |
| `codeMode({ executor })` | `execute_code`; plus `search_tools` when `discovery` is `'search'` or the catalog has more than `inlineThreshold` tools | `execute_code`, only with `approvalPolicy: 'require_execution_approval'` and an approval-gated bound tool | `discovery: 'auto'`, `inlineThreshold: 15`, `searchTopK: 8`, `approvalPolicy: 'reject'`, `maxCodeChars: 50_000`, `maxToolCalls: 25`, `timeoutMs: 15_000`, `maxOutputChars: 16_000`, `maxLogs: 50`, `maxLogChars: 1_000` |
| `email({ provider, from })` | `send_email` | `send_email` | `maxRecipients: 10`, `maxSubjectChars: 200`, `maxBodyBytes: 100_000`, any recipient when no allowlist is set |
| `ui()` | `show_chart`, `show_table`; plus `compose_ui` when `compose: true` | none | `compose: false`; rendered by core's UI tools and shown in Studio transcripts |

### Files

`filesystem` resolves `rootDir` with `realpath` and rejects any path, including a symlink target,
that leaves it. `grep` skips `.git`, `node_modules`, and binary files. `delete_file` refuses the root,
symlinks, and directories.

### Shell commands

`shell` runs one executable with an argument array (`mode: 'execFile'`) and no shell interpolation.
`mode: 'shell'` runs the command through `/bin/sh -c`. Narrow what can run with `allowedCommands`
(an empty array is rejected) and `deniedCommands`. Child processes get a minimal environment (`PATH`,
`HOME`, locale, and temp variables) unless you set `inheritEnv: true`; pass extra variables through
`env`.

### Git

The default toolkit only inspects the repository. `readOnly: false` adds `git_stage` and
`git_commit`; the commit runs `git commit -m`, so repository hooks execute.

### HTTP and web fetch

`httpClient` requires `baseUrl` or a non-empty `allowedHosts`. With only `baseUrl`, requests are
limited to that host and origin. Headers you configure in `headers` (for example an authorization
token) are added to every request, override headers chosen by the model, and are dropped on
cross-origin redirects. Narrow methods with `allowedMethods`.

`webFetch` reads one `http(s)` URL and converts HTML to readable text, or returns the raw body with
`format: 'raw'`. Both toolkits share the URL protections described in
[Security](/packages/extensions/security#network-tools).

### Web search providers

`webSearch` needs a provider. Each provider calls its API with `fetch` and reads no environment
variables; pass keys from your own configuration.

| Provider | Required option | Default base URL |
| --- | --- | --- |
| `tavily({ apiKey })` | `apiKey` | `https://api.tavily.com` |
| `exa({ apiKey })` | `apiKey` | `https://api.exa.ai` |
| `brave({ apiKey })` | `apiKey` | `https://api.search.brave.com/res/v1` |
| `serper({ apiKey })` | `apiKey` | `https://google.serper.dev` |
| `perplexity({ apiKey })` | `apiKey` | `https://api.perplexity.ai` |
| `firecrawl({ apiKey })` | `apiKey` | `https://api.firecrawl.dev/v1` |
| `jina()` | none (`apiKey` optional) | `https://s.jina.ai` |
| `searxng({ baseUrl })` | `baseUrl` | none; your SearXNG instance |

Providers time out after 15 seconds by default (`timeoutMs`), refuse redirects, and cap responses at
2 MB. Implement `WebSearchProvider` (`name` and `search(request)`) for another backend.

```ts
import { webSearch, tavily } from '@anvia/extensions/tools/web-search'

const search = webSearch({
  provider: tavily({ apiKey: process.env.TAVILY_API_KEY! }),
  maxResults: 5,
})
```

The `tavily` and `exa` providers here are search adapters for `web_search`. The full API toolkits
below are separate subpaths, and the adapters are unchanged by them.

### Web crawl

`webCrawl` needs a provider that implements any of `crawl`, `map`, and `extract`; the toolkit
registers `crawl`, `map_site`, and `extract` only for the capabilities the provider has.

| Provider | Capabilities | Options |
| --- | --- | --- |
| `firecrawlCrawl({ apiKey })` | `crawl`, `map`, `extract` | `baseUrl`, `pollIntervalMs` (default 2_000), `maxWaitMs` (default 60_000), `timeoutMs` (default 30_000), `fetch` |
| `jinaCrawl()` | `crawl`, `map` | `apiKey` (optional), `baseUrl`, `timeoutMs`, `fetch` |

`crawl` takes a start URL plus `maxPages`, `maxDepth`, and include/exclude paths, and returns the
pages it found. `map_site` lists a site's URLs, optionally filtered by a search term. `extract`
takes up to `maxExtractUrls` URLs with a prompt and a JSON Schema. Model-supplied limits are capped
by `maxPagesLimit`, `maxDepthLimit`, and `mapLimitLimit`. Implement `WebCrawlProvider` for another
backend.

### Task lists, notes, dates, and math

- `todo` keeps a list of `{ id, content, status }` items (`pending`, `in_progress`, `completed`,
  `cancelled`). `todo_write` replaces the list and rejects duplicate IDs.
- `scratchpad` stores string notes by key (keys up to 128 characters).
- Both default to in-memory stores that live as long as the toolkit instance. Pass `store` with your
  own `TodoStore` or `ScratchpadStore` to persist or scope them, for example per session.
- `datetime` uses IANA time zones. `date_math` adds, subtracts, or diffs timestamps.
- `math` evaluates expressions with its own parser, never `eval`. `evaluateMathExpression` is
  exported for direct use.

### Reasoning

`reasoning()` records the model's reasoning without fetching anything or changing state.

- `think` takes `title`, `thought`, optional `action`, and optional `confidence` (0 to 1).
- `analyze` takes `title`, `result`, `analysis`, `next_action` (`continue`, `validate`, or
  `final_answer`, default `continue`), and optional `confidence`.
- Both return `{ recorded: true, step, history }`, where `history` lists `{ step, kind, title }`.
- Steps are kept in memory for the toolkit instance, up to `maxSteps` (default 100); older steps are
  dropped. `onStep` receives each recorded `ReasoningStep` for logging or UI.
- Pass `knowledge` (core dense or hybrid vector-search options without `name`) to add
  `search_knowledge`, which queries that vector store. The tool is absent otherwise.

### User feedback

`userFeedback()` adds `ask_user`, built on core's question tool: the run suspends with a
`tool-question` interaction and resumes with the user's answers, so the same agent works with
[interactions and continuations](/sdk/agents/interactions). `description` overrides the tool
description shown to the model.

### SQL

`sql({ driver })` talks to a database through a `SqlDriver` you implement on top of `pg`, `mysql2`,
`better-sqlite3`, or another client; the package has no database dependency.

- Read-only by default: `list_tables`, `describe_table`, and `sql_query`.
- `sql_query` accepts one statement and validates it with `assertReadOnlySql`, which rejects
  multiple statements, executable or nested comments, backslash escapes, and side-effecting or
  file-access functions. `sql_execute` (only with `readOnly: false`) validates with
  `assertSingleSqlStatement` and requires approval.
- `list_tables` and `describe_table` validate the schema and table identifiers before calling the
  driver.
- Results are capped by `maxRows` (100), `maxChars` (16_000), and `maxCellChars` (1_000), and each
  call is bounded by `timeoutMs` (30_000). `dialect` only adds a hint to the tool descriptions.

```ts
import { sql, type SqlDriver } from '@anvia/extensions/tools/sql'

const driver: SqlDriver = {
  async query({ sql: statement, maxRows }) {
    return reporting.query(statement, { maxRows })
  },
  async listTables() {
    return reporting.listTables()
  },
  async describeTable({ table }) {
    return reporting.describeTable(table)
  },
}

const analytics = sql({ driver, dialect: 'postgres' })
```

`reporting` is application-owned and should connect with a read-only role.

### Code interpreter

`codeInterpreter({ sandbox })` runs model-written scripts in a sandbox you inject, satisfying the
`CodeSandbox` interface (`writeTextFile` and `execText`). `@anvia/sandbox`'s
`DockerSandbox["runtime"]` fits it; so does any remote sandbox or microVM.

- `run_code` takes `language` and `code`, writes the script to `scriptDir` (default `.anvia-code`)
  inside the sandbox, runs it, and returns `{ language, timedOut, exitCode, stdout, stderr,
  durationMs, truncated }`.
- Default languages are `python` (`python3`) and `javascript` (`node`); override `languages` to add
  or replace entries. `DEFAULT_CODE_LANGUAGES` exports the defaults.
- `timeoutMs` (default 30_000) bounds the script inside the sandbox and comes back as
  `timedOut: true` with the output collected so far; it is not applied as a toolkit call timeout.
- Code above `maxCodeChars` (50_000) is rejected, and each stream is cut at `maxOutputChars`
  (16_000). No state is kept between calls except files the script writes.

### Code mode

`codeMode({ executor, servers?, tools? })` replaces many tool definitions with one `execute_code`
tool. The model writes an async JavaScript function body that calls the bound tools with `await`
(`mcp.<server>.<tool>(args)` for the MCP servers in `servers`, `tools.<name>(args)` for the tools
and toolkits in `tools`) and returns a compact result. Toolkits in `tools` are flattened to their
tools.

- **Discovery.** With `discovery: 'auto'` (the default), the `execute_code` description inlines the
  TypeScript declarations of every bound tool while the catalog has at most `inlineThreshold` (15)
  tools. Above that, and with `'search'`, the toolkit also registers `search_tools`. With
  `'inline'` it never does. `search_tools` takes `query` (an empty string lists tools) and `limit`
  (default `searchTopK`, 8, at most 50), and returns the matching tools with their declarations.
- **Input.** `execute_code` takes `code`, an async function body in plain JavaScript. A Markdown
  fence around the code is removed. Empty code, and code above `maxCodeChars`, is rejected.
- **Result.** A run returns `{ ok: true, value, logs, toolCalls, durationMs }`. When the serialized
  value is longer than `maxOutputChars`, `value` is replaced by a `valuePreview` with `truncated:
  true` and `originalLength`. A failed script returns `{ ok: false, error, timedOut, logs,
  toolCalls, durationMs }` instead of throwing.
- **Bounds.** One run makes at most `maxToolCalls` (25) tool calls. `timeoutMs` (15_000) is the
  execution deadline handed to the executor. Up to `maxLogs` (50) console lines of `maxLogChars`
  (1_000) characters are captured. When a run times out or is aborted, its in-flight tool calls
  receive an abort signal.
- **Approval.** `approvalPolicy` decides what happens to a bound tool that requires approval, which
  also applies to the tools inside a passed toolkit. `'reject'` (the default) throws at
  construction, so an approval-gated tool cannot run unguarded inside a script. `'exclude'` leaves
  those tools out. `'require_execution_approval'` keeps them and makes `execute_code` require
  approval, so one approval request covers the whole script.
- **Telemetry.** `onToolCall` receives `{ bindingId, toolName, serverName?, durationMs, ok, error? }`
  for each tool call that finishes. Calls cancelled with the run are not reported, and an error
  thrown by the callback is ignored.
- **Names.** Tool and server names become JavaScript identifiers: characters outside letters,
  digits, `_`, and `$` become `_`, a leading digit gets a `_` prefix, and a reserved word gets a
  `_` suffix. Construction throws when `executor` is missing, when no eligible tool is left, when
  two tools map to the same binding, or when two MCP server names map to the same namespace.
  `search_tools` exists only in search mode, so an `include`, `exclude`, or `requiresApproval`
  entry that names it is valid only there.

`codeMode` runs no code itself. Isolation comes from the `CodeModeExecutor` you inject, and the
package ships one: `quickJsExecutor()` at `@anvia/extensions/tools/code-mode/quickjs`.

- It runs the script in QuickJS compiled to WebAssembly. The script sees no `process`, `require`,
  or `fetch`, only the frozen `tools` and `mcp` objects and a captured `console`.
- `memoryLimitBytes` (32 MiB) and `maxStackSizeBytes` (256 KiB) are enforced by the interpreter,
  and the `timeoutMs` deadline stops an infinite loop.
- Each execution gets a new runtime and context, so nothing survives between runs. By default one
  WebAssembly module is shared; `isolatePerExecution: true` creates a new module per run, and
  `module` injects your own.
- It needs the optional peer dependency `quickjs-emscripten` (`^0.32.0`), which is loaded on the
  first execution. Without it, the first `execute_code` call fails with an error that names the
  package.
- The executor confines the script, not the tools. Bound tools run on the host with your process's
  privileges.

```ts anvia-check
import { Agent, createTool } from '@anvia/core'
import { OpenAIClient } from '@anvia/openai'
import { codeMode } from '@anvia/extensions/tools/code-mode'
import { quickJsExecutor } from '@anvia/extensions/tools/code-mode/quickjs'
import { z } from 'zod'

const client = new OpenAIClient({ apiKey: process.env.OPENAI_API_KEY! })

const invoices: Record<string, { total: number; paid: boolean }> = {
  'INV-7': { total: 420, paid: true },
}

const getInvoice = createTool({
  name: 'get_invoice',
  description: 'Look up one invoice by its id.',
  inputSchema: z.object({ invoiceId: z.string().min(1) }),
  async handler({ invoiceId }) {
    return invoices[invoiceId] ?? null
  },
})

const agent = new Agent({
  id: 'billing',
  model: client.completionModel({ modelId: 'gpt-5.6-sol', api: 'responses' }),
  tools: [codeMode({ executor: quickJsExecutor(), tools: [getInvoice] })],
})

const response = await agent.generate({ prompt: 'Summarize invoice INV-7 for me.' })
if (response.type === 'response') console.log(response.output)
```

`invoices` stands in for your billing service. Authorize the current user inside each handler;
`codeMode` adds no permissions.

### Email

`email({ provider, from })` sends mail through an `EmailProvider`; `resend({ apiKey })` is the
built-in adapter, or implement `name` and `send(request)` for another backend.

- `send_email` requires approval by default.
- The sender is fixed by `from` at construction; the model cannot choose it.
- `allowedRecipients` (exact addresses, case-insensitive) and `allowedDomains` (`example.com`, or
  `*.example.com` for subdomains) restrict recipients. With neither set, any recipient is allowed;
  setting both to empty arrays throws.
- A message must set `text` or `html`, use a single-line subject of at most `maxSubjectChars` (200),
  stay within `maxBodyBytes` (100_000) per body, and address at most `maxRecipients` (10)
  recipients across `to`, `cc`, and `bcc`.
- The result reports `provider`, `status: 'sent'`, the recipient count, `to`, `subject`, and the
  provider's `id` when it returns one.

```ts
import { email, resend } from '@anvia/extensions/tools/email'

const mail = email({
  provider: resend({ apiKey: process.env.RESEND_API_KEY! }),
  from: 'notifications@example.com',
  allowedDomains: ['customer.example.com'],
})
```

### Tavily

`tavilyTools({ apiKey })` mirrors the Tavily API, one tool per endpoint: `tavily_search`,
`tavily_extract`, `tavily_crawl`, `tavily_map`, `tavily_research`, `tavily_research_get`,
`tavily_research_stream`, `tavily_feedback`, `tavily_usage`, `tavily_logs`, and the Enterprise key
endpoints `tavily_generate_keys`, `tavily_deactivate_keys`, `tavily_key_info`, and
`tavily_org_usage`. Fourteen tools in total.

- Research is asynchronous: `tavily_research` returns a `request_id`, then poll
  `tavily_research_get`, or use `tavily_research_stream` to wait for the finished report.
- `tavily_generate_keys` and `tavily_deactivate_keys` require approval by default; the other twelve
  do not.
- URLs in requests are checked with the same host policy as `webFetch`, and URLs Tavily returns are
  checked statically without DNS lookups, because Tavily, not your process, fetched them.
- The API key is scrubbed from errors and results. Responses are capped by `maxResponseBytes`,
  `maxCharsPerResult`, `maxTotalChars`, `maxLimit`, and `maxOutputChars`.
- `baseUrl`, `enterpriseBaseUrl`, `projectId`, `sessionId`, `humanId`, and `fetch` are for
  configuration; the tracking headers attribute usage to a project and end user.

### Exa

`exaTools({ apiKey })` mirrors Exa's own API, one tool per endpoint, named after docs.exa.ai.
Sixty-four tools are registered by default:

- Search: `search`, `get_contents`, `answer`, `find_similar`.
- Monitors: `create_monitor`, `list_monitors`, `get_monitor`, `update_monitor`, `delete_monitor`,
  `trigger_monitor`, `batch_monitors`, `list_monitor_runs`, `get_monitor_run`.
- Agent runs and batches: `create_agent_run`, `list_agent_runs`, `get_agent_run`,
  `cancel_agent_run`, `stop_agent_run`, `delete_agent_run`, `list_agent_run_events`,
  `create_batch`, `list_batches`, `get_batch`, `cancel_batch`, `delete_batch`.
- Websets, items, searches, enrichments, imports, monitors, webhooks, and events:
  `create_webset`, `list_websets`, `get_webset`, `update_webset`, `delete_webset`,
  `cancel_webset`, `preview_webset`, `list_webset_items`, `get_webset_item`,
  `delete_webset_item`, `create_webset_search`, `get_webset_search`, `cancel_webset_search`,
  `create_webset_enrichment`, `get_webset_enrichment`, `update_webset_enrichment`,
  `delete_webset_enrichment`, `cancel_webset_enrichment`, `create_import`, `list_imports`,
  `get_import`, `update_import`, `delete_import`, `create_websets_monitor`,
  `list_websets_monitors`, `get_websets_monitor`, `update_websets_monitor`,
  `delete_websets_monitor`, `list_websets_monitor_runs`, `get_websets_monitor_run`,
  `create_webhook`, `list_webhooks`, `get_webhook`, `update_webhook`, `delete_webhook`,
  `list_webhook_attempts`, `list_events`, `get_event`, `get_team_info`.

Pass `teamManagement: { apiKey?, baseUrl?, onSecret }` to add the Team Management API:
`create_api_key`, `list_api_keys`, `get_api_key`, `update_api_key`, `rotate_api_key`,
`revoke_previous_api_key_secret`, `delete_api_key`, `get_api_key_usage`, and `get_team_credits`.
`create_api_key` and `rotate_api_key` are only registered when `onSecret` is set, because the new
secret is delivered to that callback and never placed in a tool result; the other seven always are.

- Agent runs, batches, Websets, and their monitors are asynchronous: create one, then poll its get
  tool until it finishes.
- Approval is required by default for `create_monitor`, `update_monitor`, `delete_monitor`,
  `batch_monitors`, `delete_agent_run`, `delete_batch`, `delete_webset`, `delete_webset_item`,
  `delete_webset_enrichment`, `delete_import`, `delete_websets_monitor`, `create_webhook`,
  `update_webhook`, `delete_webhook`, and the Team Management tools that create, rotate, update, or
  delete keys.
- URLs the model hands to Exa to fetch (`get_contents`, `find_similar`) and webhook targets are
  checked by the URL safety layer. The API key never appears in results, and
  `onWebhookSecret` receives the signing secret of a webhook or monitor the model creates.

### Twelve Data and Alpha Vantage

`twelveData({ apiKey })` and `alphaVantage({ apiKey })` are read-only financial-data toolkits. Both
call the vendor API with `fetch`, send the key the vendor expects (a header for Twelve Data, a
parameter for Alpha Vantage), and scrub it from errors and results.

- Each tool maps to one vendor endpoint or API function: reference data, market data,
  fundamentals, analysis, regulatory data, ETFs, mutual funds, and money market funds for Twelve
  Data; time series, quotes, options, indices, currencies, commodities, economic indicators,
  fundamentals, technical indicators, and Alpha Intelligence for Alpha Vantage.
- Twelve Data adds one tool per technical indicator, a `batch` tool, and `api_usage`. The `batch`
  tool honors the toolkit's `include` and `exclude` per sub-request and asks for approval when any
  sub-request's tool requires it.
- Requests are bounded by `maxPoints`, `outputsize`, `maxPointsLimit`, and `maxChars`, and by
  `maxResponseBytes` (Twelve Data) or `maxBytes` (Alpha Vantage).
- Vendor error payloads matter: Alpha Vantage's 200-OK error, rate-limit, and premium notices become
  errors, and Twelve Data reports rate-limit and per-minute credit errors instead of returning an
  empty series. Do not retry immediately; report the limit to the user.
- Alpha Vantage's CSV-only functions are parsed into `{ columns, rows }` (`AlphaVantageCsvTable`)
  instead of raw text.
- `createTwelveDataClient`, `TwelveDataError`, `createAlphaVantageClient`, and the client option
  types are exported for direct calls outside a toolkit.

### Research and reference: arXiv, Wikipedia, YouTube, and weather

`arxiv()`, `wikipedia()`, `youtube({ apiKey })`, and `weather()` are read-only lookups over public
APIs. Each calls a fixed origin with `fetch`, refuses redirects, bounds every response by
`maxBytes`, cuts long text fields at a character limit, and registers no approval-gated tool. None
of them fetches a URL the model supplies: model input is either checked against an id pattern or
sent as an API parameter. Only `youtube` needs a key.

**arXiv**

`arxiv()` calls the arXiv API at `https://export.arxiv.org` with no key.

- `arxiv_search` takes `query` in arXiv search syntax (for example `all:"graph neural networks"`,
  `ti:transformer`, `au:hinton`, or `cat:cs.LG`), optional `maxResults` (default 5, at most
  `maxResultsLimit`), `sortBy` (`relevance` by default, `lastUpdatedDate`, or `submittedDate`), and
  a zero-based `start` offset. It returns `{ query, returned, entries }`.
- `arxiv_paper` takes `id`: a bare id (`2201.00978`), a versioned id (`2201.00978v2`), an old-style
  id (`hep-th/9901001`), or an `arxiv.org/abs` or `arxiv.org/pdf` URL. Anything else is rejected
  before a request is made. It returns one entry and fails when arXiv has no such paper.
- An entry has `id` (without the version), `version`, `title`, `abstract`, `authors`, `published`,
  `updated`, `categories`, `primaryCategory`, `absUrl`, and `pdfUrl`, plus `comment`, `journalRef`,
  and `doi` when arXiv reports them.
- Abstracts are cut at `maxAbstractChars`. A response that is not an Atom feed, and an arXiv API
  error returned with a 200 status, become errors instead of empty results.
- arXiv asks clients to send at most one request every three seconds. The default instructions tell
  the model so, but the toolkit does not delay or queue requests; rate-limit on your side.

```ts anvia-check
import { Agent } from '@anvia/core'
import { OpenAIClient } from '@anvia/openai'
import { arxiv } from '@anvia/extensions/tools/arxiv'

const client = new OpenAIClient({ apiKey: process.env.OPENAI_API_KEY! })

const agent = new Agent({
  id: 'literature',
  model: client.completionModel({ modelId: 'gpt-5.6-sol', api: 'responses' }),
  instructions: 'Answer with the arXiv id of each paper you cite.',
  tools: [arxiv({ maxResults: 5 })],
})

const response = await agent.generate({ prompt: 'Find recent papers on retrieval-augmented generation.' })
if (response.type === 'response') console.log(response.output)
```

**Wikipedia**

`wikipedia()` calls the Wikimedia Action API with no key.

- `wikipedia_search` takes `query` and optional `limit` (default `maxResults`, at most
  `maxResultsLimit`) and searches articles only. It returns `{ query, totalHits, suggestion,
  results }`, where each result has `title`, `pageId`, `snippet` with HTML removed, `wordCount`,
  `timestamp`, and `url`.
- `wikipedia_page` takes an exact `title`, optional `intro` (the lead section only; the default is
  the full article text), and `maxChars` (at most the toolkit's `maxChars`). It follows redirects
  and returns the canonical `{ title, pageId, url, intro, text, truncated }`.
- `language` selects the edition (`'en'` by default) and sets both the API host and the article
  URLs. An invalid code throws at construction. `baseUrl` replaces that host for requests and
  article URLs alike.
- A title containing `|`, a missing, invalid, or special page, and a page without a plain-text
  extract all fail instead of returning empty text.
- Requests send a `User-Agent`, `anvia-extensions (https://github.com/anvia-hq/anvia)` unless
  `userAgent` overrides it, because the Wikimedia API asks every client to identify itself.

```ts anvia-check
import { Agent } from '@anvia/core'
import { OpenAIClient } from '@anvia/openai'
import { wikipedia } from '@anvia/extensions/tools/wikipedia'

const client = new OpenAIClient({ apiKey: process.env.OPENAI_API_KEY! })

const agent = new Agent({
  id: 'encyclopedia',
  model: client.completionModel({ modelId: 'gpt-5.6-sol', api: 'responses' }),
  instructions: 'Answer from Wikipedia and link the articles you used.',
  tools: [wikipedia({ language: 'en' })],
})

const response = await agent.generate({ prompt: 'Who was Alan Turing?' })
if (response.type === 'response') console.log(response.output)
```

**YouTube**

`youtube({ apiKey })` calls the YouTube Data API v3 at `https://www.googleapis.com`. Every call
spends API quota.

- `youtube_search` takes `query`, optional `maxResults` (default 5, at most `maxResultsLimit`),
  `order` (`relevance` by default, `date`, `viewCount`, or `rating`), and `channelId` to search
  inside one channel. It returns videos only.
- `youtube_video` takes `video`, a bare 11-character id or a `youtube.com` watch, shorts, embed, or
  live URL, or a `youtu.be` URL. It returns title, description, tags, the ISO 8601 `duration` and
  `durationSeconds`, `definition`, `captionsAvailable`, and view, like, and comment counts.
- `youtube_channel_videos` takes `channel`, a channel id, an `@handle`, or a channel URL, plus
  `maxResults`. It makes two API requests per call: one for the uploads playlist, one for its
  items.
- `maxResultsLimit` defaults to 50, the API page size, and cannot be set higher. Descriptions are
  cut at `maxChars`.
- The API key is sent as the `key` query parameter. It is scrubbed from errors and never reaches a
  result. Google error payloads become errors carrying the message and the first `reason`, with
  extra guidance for 401, 403, and 429.
- The tools return metadata, not a video's words. Transcripts and captions are not available, and
  the default instructions say so.

```ts anvia-check
import { Agent } from '@anvia/core'
import { OpenAIClient } from '@anvia/openai'
import { youtube } from '@anvia/extensions/tools/youtube'

const client = new OpenAIClient({ apiKey: process.env.OPENAI_API_KEY! })

const agent = new Agent({
  id: 'video-research',
  model: client.completionModel({ modelId: 'gpt-5.6-sol', api: 'responses' }),
  instructions: 'Answer with links to the videos you used.',
  tools: [youtube({ apiKey: process.env.YOUTUBE_API_KEY! })],
})

const response = await agent.generate({ prompt: 'Find talks about WebAssembly sandboxing.' })
if (response.type === 'response') console.log(response.output)
```

**Weather**

`weather()` calls Open-Meteo with no key: `https://api.open-meteo.com` for readings and
`https://geocoding-api.open-meteo.com` for place names.

- `weather_geocode` takes `name`, optional `count` (default 5, at most 100), and `language`. It
  returns places with coordinates, country, region, time zone, and population, which is how to tell
  two places with the same name apart.
- `weather_current` and `weather_forecast` take either `location` or both `latitude` and
  `longitude`. Passing both forms, neither, or only one coordinate fails before any request. With a
  name, the first geocoding match is used and returned as `location`, so confirm ambiguous places
  with `weather_geocode` first.
- `weather_forecast` takes `days` (default `days`, from 1 to 16) and returns one entry per day with
  the condition, high and low, precipitation sum and probability, maximum wind, sunrise, and sunset.
- `units` defaults to `metric` (°C, km/h, mm). `imperial` switches to °F, mph, and inches, and a
  call can override the default with its own `units`. Each result names the units it used.
- WMO weather codes are mapped to short descriptions such as `Slight rain`; `describeWeatherCode`
  is exported for direct use. Requests use `timezone=auto` and report the local time zone.
- Open-Meteo requires attribution when you present its data. The default instructions say so.

```ts anvia-check
import { Agent } from '@anvia/core'
import { OpenAIClient } from '@anvia/openai'
import { weather } from '@anvia/extensions/tools/weather'

const client = new OpenAIClient({ apiKey: process.env.OPENAI_API_KEY! })

const agent = new Agent({
  id: 'forecast',
  model: client.completionModel({ modelId: 'gpt-5.6-sol', api: 'responses' }),
  instructions: 'Credit Open-Meteo when you report weather.',
  tools: [weather({ units: 'metric', days: 5 })],
})

const response = await agent.generate({ prompt: 'Will it rain in Lisbon this week?' })
if (response.type === 'response') console.log(response.output)
```

### UI

`ui()` adds `show_chart` and `show_table`, built on core's UI tools. Pass `compose: true` to also
register `compose_ui`, a composed-layout tool built with core's `defineComposeUITool({ components:
[showChart, showTable] })` and `createComposeUITool`; passing `include: ['compose_ui']` also enables
it. When `compose_ui` is enabled, the toolkit's default instructions mention it. The run returns a
tool-response interaction carrying the chart, table, or composed tree; Studio renders `compose_ui`
tool calls in the Playground with Studio layout overrides, and shows chart and table responses in
the transcript with a Rendered/Raw toggle. No UI tool requires approval, and none writes to your
data.

```ts anvia-check
import { ui } from '@anvia/extensions/tools/ui'

const analyticsUi = ui({ compose: true })
console.log(analyticsUi.tools.map((tool) => tool.name))
```

## `timeoutMs` on shell, git, HTTP, and fetch

For `shell` and `git`, `timeoutMs` is the child-process timeout (30 and 15 seconds by default). It
is not passed to `createToolkit`, so no extra toolkit-level wrapper is added. For `httpClient` and
`webFetch`, `timeoutMs` bounds the whole request including redirects (15 seconds by default); an
explicit value is also passed to `createToolkit`. `arxiv`, `wikipedia`, `youtube`, and `weather`
work the same way: `timeoutMs` bounds each request (30 seconds for `arxiv`, 20 for `youtube` and
`weather`, 15 for `wikipedia` by default), and an explicit value is also passed to
`createToolkit`. `codeMode` passes `timeoutMs` to its executor as the execution deadline and keeps
it out of `createToolkit`, like `shell` and `git`. Other toolkits apply `timeoutMs` only as the
toolkit wrapper, except `sql`, `codeInterpreter`, and `tavilyTools`, which apply it to their own
calls as described above.

## Tool wrappers

The wrappers in `@anvia/extensions/tools` accept a single tool or a toolkit and return the same
type. When wrapping a toolkit, `tools` limits the wrapper to specific tool names. Approval settings of
the wrapped tools are preserved, and every wrapper also keeps a tool's `requiresResponse`,
`parseInput`, `parseOutput`, and `formatModelOutput`, so wrapping an interaction or UI tool does not
change how its result is handled or summarized for the model. `withToolSummary` removes its injected
summary field before calling `formatModelOutput`, so the formatter sees the tool's own arguments.

| Wrapper | Required options | Defaults and behavior |
| --- | --- | --- |
| `withToolCache(target, { ttlMs })` | `ttlMs` | `maxEntries: 100` with least-recently-used eviction. The key is the tool name plus its arguments. |
| `withToolTimeout(target, { timeoutMs })` | `timeoutMs` | Fails the call after the timeout; optional `message`. |
| `withToolRetry(target, options)` | none | `maxAttempts: 3` (including the first call), `backoffMs: 250`, `backoffFactor: 2`, `maxBackoffMs: 5_000`. Retries every error unless the run is aborted or `retryOn` returns `false`. |
| `withToolRateLimit(target, { maxCalls, windowMs })` | `maxCalls`, `windowMs` | Sliding window per tool name; over the limit the call fails with an error. |
| `withToolSummary(target, options)` | none | Adds a required `summary` string parameter to each tool schema, asking the model for a 2–6 word label, then strips it before the tool runs. `onSummary` receives `{ toolName, summary, args }`. Set `field`, `description`, or `required: false` to change it. |

```ts
import { withToolRetry, withToolSummary } from '@anvia/extensions/tools'
import { webFetch } from '@anvia/extensions/tools/web-fetch'

const fetchTools = withToolSummary(withToolRetry(webFetch(), { maxAttempts: 2 }))
```

```ts anvia-check
import { createUITool, defineUITool } from '@anvia/core/ui'
import { withToolCache, withToolSummary } from '@anvia/extensions/tools'
import { z } from 'zod'

const queryDefinition = defineUITool({
  name: 'run_query',
  description: 'Run a read-only query.',
  inputSchema: z.object({ sql: z.string() }),
  outputSchema: z.object({ rows: z.array(z.string()) }),
})

const queryTool = createUITool(queryDefinition, {
  handler: () => ({ rows: ['a', 'b'] }),
  formatModelOutput: (output, args) => `${args.sql}: ${output.rows.length} rows`,
})

const wrapped = withToolSummary(withToolCache(queryTool, { ttlMs: 1_000 }))
await wrapped.definition('')
const parsed = wrapped.parseInput?.({ sql: 'SELECT 1', summary: 'Count rows' })
if (parsed !== undefined) {
  console.log(wrapped.formatModelOutput?.({ rows: ['a', 'b'] }, parsed))
}
```

Use retries only for idempotent tools. A cache is shared by every caller of the wrapped instance, so
do not cache results that depend on the user or tenant unless those values are part of the
arguments.
