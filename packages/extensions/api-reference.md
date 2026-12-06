# `@anvia/extensions` API reference

Exports of `@anvia/extensions` **0.6.0**, grouped by subpath. Toolkit factories return core's
`Toolkit`, and every toolkit options type extends core `ToolkitOptions<ToolName>`
(`include`, `exclude`, `prefix`, `requiresApproval`, `timeoutMs`, `instructions`). See
[Toolkits](/packages/extensions/toolkits) and
[Guardrails, middlewares, and hooks](/packages/extensions/guardrails-middlewares-hooks) for defaults.

## Entry points

| Entry point | Contents |
| --- | --- |
| `@anvia/extensions` | Re-exports `./guardrails`, `./hooks`, `./middlewares`, and `./tools` |
| `@anvia/extensions/tools` | Re-exports every `./tools/*` subpath plus the tool wrappers |
| `@anvia/extensions/tools/fs` | Filesystem toolkit |
| `@anvia/extensions/tools/shell` | Shell toolkit |
| `@anvia/extensions/tools/git` | Git toolkit |
| `@anvia/extensions/tools/http` | HTTP client toolkit |
| `@anvia/extensions/tools/web-fetch` | Web fetch toolkit |
| `@anvia/extensions/tools/web-search` | Web search toolkit and providers |
| `@anvia/extensions/tools/todo` | Task-list toolkit |
| `@anvia/extensions/tools/scratchpad` | Notes toolkit |
| `@anvia/extensions/tools/datetime` | Date and time toolkit |
| `@anvia/extensions/tools/math` | Calculator toolkit |
| `@anvia/extensions/tools/web-crawl` | Web crawl toolkit and Firecrawl and Jina providers |
| `@anvia/extensions/tools/tavily` | Tavily API toolkit |
| `@anvia/extensions/tools/exa` | Exa API toolkit |
| `@anvia/extensions/tools/twelve-data` | Twelve Data toolkit and client |
| `@anvia/extensions/tools/alpha-vantage` | Alpha Vantage toolkit and client |
| `@anvia/extensions/tools/reasoning` | Reasoning toolkit |
| `@anvia/extensions/tools/user-feedback` | User question toolkit |
| `@anvia/extensions/tools/sql` | SQL toolkit and read-only guards |
| `@anvia/extensions/tools/code-interpreter` | Sandboxed code toolkit |
| `@anvia/extensions/tools/email` | Email toolkit and Resend provider |
| `@anvia/extensions/tools/ui` | Chart and table toolkit |
| `@anvia/extensions/guardrails` | Guardrail policies |
| `@anvia/extensions/middlewares` | Agent middlewares |
| `@anvia/extensions/hooks` | Lifecycle hooks |

## Tools

### `@anvia/extensions/tools/fs`

```ts
function filesystem(options: FilesystemOptions): Toolkit
type FilesystemReadToolName = 'read_file' | 'list_files' | 'grep'
type FilesystemWriteToolName = 'write_file' | 'edit_file' | 'delete_file'
type FilesystemToolName = FilesystemReadToolName | FilesystemWriteToolName
type FilesystemOptions = ToolkitOptions<FilesystemToolName> & {
  rootDir: string
  readOnly?: boolean
  maxFileBytes?: number
  maxEntries?: number
  maxMatches?: number
  maxScannedFiles?: number
  maxMatchLineChars?: number
}
```

### `@anvia/extensions/tools/shell`

```ts
function shell(options: ShellOptions): Toolkit
type ShellToolName = 'run_command'
type ShellExecutionMode = 'execFile' | 'shell'
type ShellOptions = ToolkitOptions<ShellToolName> & {
  rootDir: string
  mode?: ShellExecutionMode
  allowSubdirCwd?: boolean
  allowedCommands?: readonly string[]
  deniedCommands?: readonly string[]
  env?: Record<string, string>
  inheritEnv?: boolean
  maxOutputBytes?: number
  maxOutputChars?: number
}
type ShellCommandResult = {
  command: string
  cwd: string
  exitCode: number | null
  signal: string | null
  timedOut: boolean
  truncated: boolean
  stdout: string
  stderr: string
}
```

### `@anvia/extensions/tools/git`

```ts
function git(options: GitOptions): Toolkit
type GitReadToolName = 'git_status' | 'git_diff' | 'git_log' | 'git_show' | 'git_branch'
type GitWriteToolName = 'git_stage' | 'git_commit'
type GitToolName = GitReadToolName | GitWriteToolName
type GitOptions = ToolkitOptions<GitToolName> & {
  rootDir: string
  readOnly?: boolean
  maxOutputBytes?: number
  maxOutputChars?: number
  gitBinary?: string
}
```

### `@anvia/extensions/tools/http`

```ts
function httpClient(options: HttpClientOptions): Toolkit
type HttpMethod = 'GET' | 'POST' | 'PUT' | 'PATCH' | 'DELETE' | 'HEAD'
type HttpClientToolName = 'http_request'
type HttpClientOptions = ToolkitOptions<HttpClientToolName> & {
  baseUrl?: string
  allowedHosts?: readonly string[]
  blockedHosts?: readonly string[]
  allowedOrigins?: readonly string[]
  allowPrivateAddresses?: boolean
  allowedMethods?: readonly HttpMethod[]
  headers?: Record<string, string>
  maxBytes?: number
  maxChars?: number
  maxRedirects?: number
  fetch?: typeof globalThis.fetch
}
```

`HttpClientOptions` also accepts `resolveAddress`, a custom DNS resolver used by the URL safety
checks.

### `@anvia/extensions/tools/web-fetch`

```ts
function webFetch(options?: WebFetchOptions): Toolkit
type WebFetchToolName = 'web_fetch'
type WebFetchOptions = ToolkitOptions<WebFetchToolName> & {
  allowedHosts?: readonly string[]
  blockedHosts?: readonly string[]
  allowedOrigins?: readonly string[]
  allowPrivateAddresses?: boolean
  maxBytes?: number
  maxChars?: number
  maxRedirects?: number
  userAgent?: string
  headers?: Record<string, string>
  fetch?: typeof globalThis.fetch
}
```

### `@anvia/extensions/tools/web-search`

```ts
function webSearch(options: WebSearchOptions): Toolkit
type WebSearchToolName = 'web_search'
type WebSearchOptions = ToolkitOptions<WebSearchToolName> & {
  provider: WebSearchProvider
  maxResults?: number
  maxResultsLimit?: number
}
interface WebSearchProvider {
  readonly name: string
  search(request: WebSearchRequest): Promise<WebSearchProviderResponse>
}
type WebSearchRequest = { query: string; maxResults: number; abortSignal?: AbortSignal }
type WebSearchProviderResponse = { results: readonly WebSearchResult[]; answer?: string }
type WebSearchResult = {
  title: string
  url: string
  snippet: string
  score?: number
  publishedDate?: string
}

function tavily(options: TavilyProviderOptions): WebSearchProvider
function exa(options: ExaProviderOptions): WebSearchProvider
function brave(options: BraveProviderOptions): WebSearchProvider
function searxng(options: SearxngProviderOptions): WebSearchProvider
function serper(options: SerperProviderOptions): WebSearchProvider
function perplexity(options: PerplexityProviderOptions): WebSearchProvider
function firecrawl(options: FirecrawlProviderOptions): WebSearchProvider
function jina(options?: JinaProviderOptions): WebSearchProvider
```

Every provider options type accepts `baseUrl`, `timeoutMs`, and `fetch`. Provider-specific options:

| Type | Options |
| --- | --- |
| `TavilyProviderOptions` | `apiKey`, `searchDepth` (`'basic' \| 'advanced'`), `topic` (`'general' \| 'news'`), `includeAnswer` |
| `ExaProviderOptions` | `apiKey`, `type` (`'auto' \| 'neural' \| 'keyword'`), `includeText`, `maxCharacters` |
| `BraveProviderOptions` | `apiKey`, `country`, `searchLang` |
| `SearxngProviderOptions` | `baseUrl` (required), `engines`, `categories`, `language`, `headers` |
| `SerperProviderOptions` | `apiKey`, `gl`, `hl` |
| `PerplexityProviderOptions` | `apiKey`, `country`, `maxTokensPerPage` |
| `FirecrawlProviderOptions` | `apiKey`, `lang`, `country` |
| `JinaProviderOptions` | `apiKey` (optional) |

### `@anvia/extensions/tools/todo`

```ts
function todo(options?: TodoOptions): Toolkit
type TodoToolName = 'todo_read' | 'todo_write'
type TodoStatus = 'pending' | 'in_progress' | 'completed' | 'cancelled'
type TodoItem = { id: string; content: string; status: TodoStatus }
type TodoOptions = ToolkitOptions<TodoToolName> & { store?: TodoStore; maxItems?: number }
interface TodoStore
class InMemoryTodoStore implements TodoStore
```

### `@anvia/extensions/tools/scratchpad`

```ts
function scratchpad(options?: ScratchpadOptions): Toolkit
type ScratchpadToolName = 'note_get' | 'note_set' | 'note_delete' | 'note_list'
type ScratchpadOptions = ToolkitOptions<ScratchpadToolName> & {
  store?: ScratchpadStore
  maxEntries?: number
  maxValueChars?: number
}
type ScratchpadEntry
interface ScratchpadStore
class InMemoryScratchpadStore implements ScratchpadStore {
  constructor(options?: {
    maxEntries?: number
    maxValueChars?: number
    initial?: Record<string, string>
    now?: () => string
  })
}
```

`maxEntries` and `maxValueChars` on `ScratchpadOptions` apply only to the default in-memory store.

### `@anvia/extensions/tools/datetime`

```ts
function datetime(options?: DatetimeOptions): Toolkit
type DatetimeToolName = 'current_time' | 'convert_timezone' | 'date_math'
type DatetimeOptions = ToolkitOptions<DatetimeToolName> & {
  defaultTimeZone?: string
  now?: () => Date
}
```

### `@anvia/extensions/tools/math`

```ts
function math(options?: MathOptions): Toolkit
type MathToolName = 'calculate'
type MathOptions = ToolkitOptions<MathToolName> & { maxExpressionLength?: number; maxDepth?: number }
function evaluateMathExpression(
  expression: string,
  options?: { maxExpressionLength?: number; maxDepth?: number },
): number
```

### `@anvia/extensions/tools/web-crawl`

```ts
function webCrawl(options: WebCrawlOptions): Toolkit
type WebCrawlToolName = 'crawl' | 'map_site' | 'extract'
type WebCrawlPage = { url: string; title?: string; content: string }
type WebCrawlRequest = {
  url: string
  maxPages: number
  maxDepth: number
  includePaths?: readonly string[]
  excludePaths?: readonly string[]
  abortSignal?: AbortSignal
}
type WebCrawlResponse = { pages: readonly WebCrawlPage[] }
type WebMapRequest = { url: string; limit: number; search?: string; abortSignal?: AbortSignal }
type WebMapResponse = { urls: readonly string[] }
type WebExtractRequest = {
  urls: readonly string[]
  prompt?: string
  schema?: Record<string, unknown>
  abortSignal?: AbortSignal
}
type WebExtractResult = { url: string; data: unknown }
type WebExtractResponse = { results: readonly WebExtractResult[] }
interface WebCrawlProvider {
  readonly name: string
  crawl?(request: WebCrawlRequest): Promise<WebCrawlResponse>
  map?(request: WebMapRequest): Promise<WebMapResponse>
  extract?(request: WebExtractRequest): Promise<WebExtractResponse>
}
type WebCrawlOptions = ToolkitOptions<WebCrawlToolName> & UrlSafetyOptions & {
  provider: WebCrawlProvider
  maxPages?: number
  maxPagesLimit?: number
  maxDepth?: number
  maxDepthLimit?: number
  mapLimit?: number
  mapLimitLimit?: number
  maxExtractUrls?: number
  maxCharsPerPage?: number
  maxTotalChars?: number
}

function firecrawlCrawl(options: FirecrawlCrawlProviderOptions): WebCrawlProvider
function jinaCrawl(options?: JinaCrawlProviderOptions): WebCrawlProvider
type FirecrawlCrawlProviderOptions = {
  apiKey: string
  baseUrl?: string
  pollIntervalMs?: number
  maxWaitMs?: number
  timeoutMs?: number
  fetch?: typeof globalThis.fetch
}
type JinaCrawlProviderOptions = {
  apiKey?: string
  baseUrl?: string
  timeoutMs?: number
  fetch?: typeof globalThis.fetch
}
```

`UrlSafetyOptions` adds `allowedHosts`, `blockedHosts`, `allowedOrigins`, `allowPrivateAddresses`,
and `resolveAddress`. The toolkit registers only the tools its provider implements.

### `@anvia/extensions/tools/tavily`

```ts
function tavilyTools(options: TavilyToolsOptions): Toolkit
type TavilyToolName =
  | 'tavily_search'
  | 'tavily_extract'
  | 'tavily_crawl'
  | 'tavily_map'
  | 'tavily_research'
  | 'tavily_research_stream'
  | 'tavily_research_get'
  | 'tavily_feedback'
  | 'tavily_usage'
  | 'tavily_logs'
  | 'tavily_generate_keys'
  | 'tavily_deactivate_keys'
  | 'tavily_key_info'
  | 'tavily_org_usage'
type TavilyToolsOptions = ToolkitOptions<TavilyToolName> & UrlSafetyOptions & {
  apiKey: string
  baseUrl?: string
  enterpriseBaseUrl?: string
  projectId?: string
  sessionId?: string
  humanId?: string
  maxResponseBytes?: number
  maxCharsPerResult?: number
  maxTotalChars?: number
  maxLimit?: number
  maxOutputChars?: number
  timeoutMs?: number
  fetch?: typeof globalThis.fetch
}
```

### `@anvia/extensions/tools/exa`

```ts
function exaTools(options: ExaToolsOptions): Toolkit
type ExaToolName =
  | ExaSearchToolName
  | ExaMonitorToolName
  | ExaAgentToolName
  | ExaBatchToolName
  | ExaWebsetsToolName
  | ExaTeamManagementToolName
type ExaSearchToolName = 'search' | 'get_contents' | 'answer' | 'find_similar'
type ExaMonitorToolName =
  | 'create_monitor'
  | 'list_monitors'
  | 'get_monitor'
  | 'update_monitor'
  | 'delete_monitor'
  | 'trigger_monitor'
  | 'batch_monitors'
  | 'list_monitor_runs'
  | 'get_monitor_run'
type ExaAgentToolName =
  | 'create_agent_run'
  | 'list_agent_runs'
  | 'get_agent_run'
  | 'cancel_agent_run'
  | 'stop_agent_run'
  | 'delete_agent_run'
  | 'list_agent_run_events'
type ExaBatchToolName = 'create_batch' | 'list_batches' | 'get_batch' | 'cancel_batch' | 'delete_batch'
type ExaWebsetsToolName = 'create_webset' | 'list_websets' | 'get_webset' | 'update_webset'
  | 'delete_webset' | 'cancel_webset' | 'preview_webset' | 'list_webset_items'
  | 'get_webset_item' | 'delete_webset_item' | 'create_webset_search' | 'get_webset_search'
  | 'cancel_webset_search' | 'create_webset_enrichment' | 'get_webset_enrichment'
  | 'update_webset_enrichment' | 'delete_webset_enrichment' | 'cancel_webset_enrichment'
  | 'create_import' | 'list_imports' | 'get_import' | 'update_import' | 'delete_import'
  | 'create_websets_monitor' | 'list_websets_monitors' | 'get_websets_monitor'
  | 'update_websets_monitor' | 'delete_websets_monitor' | 'list_websets_monitor_runs'
  | 'get_websets_monitor_run' | 'create_webhook' | 'list_webhooks' | 'get_webhook'
  | 'update_webhook' | 'delete_webhook' | 'list_webhook_attempts' | 'list_events'
  | 'get_event' | 'get_team_info'
type ExaTeamManagementToolName =
  | 'create_api_key'
  | 'list_api_keys'
  | 'get_api_key'
  | 'update_api_key'
  | 'rotate_api_key'
  | 'revoke_previous_api_key_secret'
  | 'delete_api_key'
  | 'get_api_key_usage'
  | 'get_team_credits'
type ExaApiKeySecretEvent = { operation: 'create_api_key' | 'rotate_api_key'; publicId: string; secret: string }
type ExaWebhookSecretEvent = { operation: 'create_webhook' | 'create_monitor'; id: string; secret: string }
type ExaTeamManagementOptions = {
  apiKey?: string
  baseUrl?: string
  onSecret?: (event: ExaApiKeySecretEvent) => void | Promise<void>
}
type ExaToolsOptions = ToolkitOptions<ExaToolName> & UrlSafetyOptions & {
  apiKey: string
  baseUrl?: string
  maxBytes?: number
  maxChars?: number
  maxFieldChars?: number
  fetch?: typeof globalThis.fetch
  onWebhookSecret?: (event: ExaWebhookSecretEvent) => void | Promise<void>
  teamManagement?: ExaTeamManagementOptions
}
```

Sixty-four tools are registered by default. `teamManagement` adds seven of the nine Team Management
tools, and `create_api_key` and `rotate_api_key` as well once `teamManagement.onSecret` is set.

### `@anvia/extensions/tools/twelve-data`

```ts
function twelveData(options: TwelveDataOptions): Toolkit
type TwelveDataOptions = ToolkitOptions & {
  apiKey: string
  baseUrl?: string
  maxPoints?: number
  maxPointsLimit?: number
  maxChars?: number
  maxResponseBytes?: number
  fetch?: typeof globalThis.fetch
}

function createTwelveDataClient(options: TwelveDataClientOptions): TwelveDataClient
type TwelveDataClient = {
  request(
    path: string,
    params: TwelveDataParams,
    options?: TwelveDataRequestOptions,
  ): Promise<unknown>
}
type TwelveDataParams = Record<string, string | number | boolean | undefined>
type TwelveDataRequestOptions = {
  method?: 'GET' | 'POST'
  body?: unknown
  abortSignal?: AbortSignal
}
type TwelveDataClientOptions = {
  apiKey: string
  baseUrl?: string
  fetch?: typeof globalThis.fetch
  timeoutMs?: number
  maxBytes?: number
}
class TwelveDataError extends Error {
  readonly code: number
  readonly rateLimited: boolean
  readonly retryAfterSeconds: number | undefined
}
type ResponseLimits
type TruncatedList
```

The toolkit's tools are typed as core tools rather than a named tool-name union; each is named after
the Twelve Data endpoint or indicator it calls.

### `@anvia/extensions/tools/alpha-vantage`

```ts
function alphaVantage(options: AlphaVantageOptions): Toolkit
type AlphaVantageOptions = ToolkitOptions & {
  apiKey: string
  baseUrl?: string
  maxChars?: number
  maxBytes?: number
  fetch?: typeof globalThis.fetch
}

function createAlphaVantageClient(options: AlphaVantageClientOptions): AlphaVantageClient
type AlphaVantageClient = {
  request(params: AlphaVantageParams, options?: AlphaVantageRequestOptions): Promise<unknown>
}
type AlphaVantageParams = Record<
  string,
  string | number | boolean | readonly string[] | undefined
>
type AlphaVantageRequestOptions = {
  abortSignal?: AbortSignal
  transform?: (body: unknown) => unknown
}
type AlphaVantageClientOptions = {
  apiKey: string
  baseUrl?: string
  timeoutMs?: number
  maxBytes?: number
  maxChars?: number
  fetch?: typeof globalThis.fetch
}
type AlphaVantageCsvTable = { columns: string[]; rows: Record<string, string>[] }
```

Tool names are the Alpha Vantage function names in lower case, such as `time_series_daily`,
`global_quote`, and `symbol_search`.

### `@anvia/extensions/tools/reasoning`

```ts
function reasoning(options?: ReasoningOptions): Toolkit
type ReasoningToolName = 'think' | 'analyze' | 'search_knowledge'
type ReasoningNextAction = 'continue' | 'validate' | 'final_answer'
type ReasoningStep = {
  index: number
  kind: 'think' | 'analyze'
  title: string
  content: string
  action?: string
  result?: string
  nextAction?: ReasoningNextAction
  confidence?: number
  createdAt: string
}
type ReasoningKnowledgeOptions =
  | Omit<DenseVectorSearchToolOptions<unknown>, 'name'>
  | Omit<HybridVectorSearchToolOptions<unknown>, 'name'>
type ReasoningOptions = ToolkitOptions<ReasoningToolName> & {
  knowledge?: ReasoningKnowledgeOptions
  maxSteps?: number
  onStep?: (step: ReasoningStep) => void | Promise<void>
  now?: () => string
}
```

`DenseVectorSearchToolOptions` and `HybridVectorSearchToolOptions` are core
`@anvia/core/vector-store` types; `search_knowledge` is only registered when `knowledge` is set.

### `@anvia/extensions/tools/user-feedback`

```ts
function userFeedback(options?: UserFeedbackOptions): Toolkit
type UserFeedbackToolName = 'ask_user'
type UserFeedbackOptions = ToolkitOptions<UserFeedbackToolName> & { description?: string }
```

`ask_user` is core's question tool, so a call suspends the run with a `tool-question` interaction.

### `@anvia/extensions/tools/sql`

```ts
function sql(options: SqlOptions): Toolkit
type SqlReadToolName = 'sql_query' | 'list_tables' | 'describe_table'
type SqlWriteToolName = 'sql_execute'
type SqlToolName = SqlReadToolName | SqlWriteToolName
type SqlColumn = {
  name: string
  type: string
  nullable?: boolean
  primaryKey?: boolean
  defaultValue?: string | null
}
type SqlQueryRequest = { sql: string; readOnly: boolean; maxRows: number; abortSignal?: AbortSignal }
type SqlQueryResult = {
  columns?: readonly string[]
  rows: readonly Record<string, unknown>[]
  rowCount?: number
}
interface SqlDriver {
  query(request: SqlQueryRequest): Promise<SqlQueryResult>
  listTables(request: { schema?: string; abortSignal?: AbortSignal }): Promise<readonly string[]>
  describeTable(request: {
    table: string
    schema?: string
    abortSignal?: AbortSignal
  }): Promise<readonly SqlColumn[]>
}
type SqlOptions = ToolkitOptions<SqlToolName> & {
  driver: SqlDriver
  readOnly?: boolean
  maxRows?: number
  maxChars?: number
  maxCellChars?: number
  dialect?: string
}

function assertReadOnlySql(sql: string): string
function assertSingleSqlStatement(sql: string): string
```

### `@anvia/extensions/tools/code-interpreter`

```ts
function codeInterpreter(options: CodeInterpreterOptions): Toolkit
type CodeInterpreterToolName = 'run_code'
interface CodeSandbox {
  writeTextFile(options: {
    path: string
    text: string
    abortSignal?: AbortSignal
  }): Promise<void>
  execText(options: {
    command: string
    args?: readonly string[]
    cwd?: string
    timeoutMs?: number
    abortSignal?: AbortSignal
  }): Promise<
    | { status: 'exited'; exitCode: number; stdout: string; stderr: string; durationMs: number }
    | { status: 'timed_out'; stdout: string; stderr: string; durationMs: number }
  >
}
type CodeLanguage = { command: string; extension: string; args?: readonly string[] }
type CodeInterpreterOptions = ToolkitOptions<CodeInterpreterToolName> & {
  sandbox: CodeSandbox
  languages?: Record<string, CodeLanguage>
  maxCodeChars?: number
  maxOutputChars?: number
  timeoutMs?: number
  scriptDir?: string
}
const DEFAULT_CODE_LANGUAGES: Record<string, CodeLanguage>
```

### `@anvia/extensions/tools/email`

```ts
function email(options: EmailOptions): Toolkit
function resend(options: ResendProviderOptions): EmailProvider
type EmailToolName = 'send_email'
type EmailSendRequest = {
  from: string
  to: readonly string[]
  cc?: readonly string[]
  bcc?: readonly string[]
  replyTo?: string
  subject: string
  text?: string
  html?: string
  abortSignal?: AbortSignal
}
type EmailSendResult = { id?: string }
interface EmailProvider {
  readonly name: string
  send(request: EmailSendRequest): Promise<EmailSendResult>
}
type EmailOptions = ToolkitOptions<EmailToolName> & {
  provider: EmailProvider
  from: string
  allowedRecipients?: readonly string[]
  allowedDomains?: readonly string[]
  maxRecipients?: number
  maxSubjectChars?: number
  maxBodyBytes?: number
}
type ResendProviderOptions = {
  apiKey: string
  baseUrl?: string
  timeoutMs?: number
  fetch?: typeof globalThis.fetch
}
```

### `@anvia/extensions/tools/ui`

```ts
function ui(options?: UIOptions): Toolkit
type UIToolName = 'show_chart' | 'show_table'
type UIOptions = ToolkitOptions<UIToolName>
```

The toolkit wraps core's `@anvia/core/ui` tools (`createUITool`, `showChart`, `showTable`), which
return a tool-response interaction that Studio renders in the transcript.

### `@anvia/extensions/tools`

Re-exports all toolkit subpaths above, plus:

```ts
function withToolCache<T extends AnyTool | Toolkit>(target: T, options: ToolCacheOptions): T
function withToolTimeout<T extends AnyTool | Toolkit>(target: T, options: ToolTimeoutOptions): T
function withToolRetry<T extends AnyTool | Toolkit>(target: T, options?: ToolRetryOptions): T
function withToolRateLimit<T extends AnyTool | Toolkit>(target: T, options: ToolRateLimitOptions): T
function withToolSummary<T extends AnyTool | Toolkit>(target: T, options?: ToolSummaryOptions): T

type ToolCacheOptions = { ttlMs: number; maxEntries?: number; tools?: readonly string[]; now?: () => number }
type ToolTimeoutOptions = { timeoutMs: number; tools?: readonly string[]; message?: string }
type ToolRetryOptions = {
  maxAttempts?: number
  backoffMs?: number
  maxBackoffMs?: number
  backoffFactor?: number
  retryOn?: (error: unknown, attempt: number) => boolean
  tools?: readonly string[]
  sleep?: (ms: number, signal?: AbortSignal) => Promise<void>
}
type ToolRateLimitOptions = {
  maxCalls: number
  windowMs: number
  tools?: readonly string[]
  now?: () => number
  message?: string
}
type ToolSummaryOptions = {
  field?: string
  description?: string
  required?: boolean
  tools?: readonly string[]
  onSummary?: (event: ToolSummaryEvent) => void | Promise<void>
}
type ToolSummaryEvent = { toolName: string; summary: string; args: unknown; context?: ToolCallContext }
```

## `@anvia/extensions/guardrails`

```ts
function piiGuardrail(options?: PatternGuardrailOptions): GuardrailPolicy
function secretLeakGuardrail(options?: PatternGuardrailOptions): GuardrailPolicy
function patternGuardrail(options: CustomPatternGuardrailOptions): GuardrailPolicy
function promptInjectionGuardrail(options?: PromptInjectionGuardrailOptions): GuardrailPolicy
function topicGuardrail(options: TopicGuardrailOptions): GuardrailPolicy
function lengthGuardrail(options: LengthGuardrailOptions): GuardrailPolicy
function llmGuardrail(options: LlmGuardrailOptions): GuardrailPolicy

type GuardrailBoundarySelection = 'input' | 'output' | 'both'
type PatternGuardrailAction = 'block' | 'redact'
type PatternGuardrailOptions = {
  id?: string
  boundary?: GuardrailBoundarySelection
  action?: PatternGuardrailAction
  mode?: GuardrailMode
  patterns?: readonly RedactionPattern[]
  replacement?: string
  reason?: string
  message?: string
}
type CustomPatternGuardrailOptions = Omit<PatternGuardrailOptions, 'patterns'> & {
  patterns: readonly RedactionPattern[]
}
type PromptInjectionGuardrailOptions = {
  id?: string
  boundary?: GuardrailBoundarySelection
  mode?: GuardrailMode
  patterns?: readonly RedactionPattern[]
  extraPatterns?: readonly RedactionPattern[]
  model?: CompletionModel
  temperature?: number
  maxTokens?: number
  reason?: string
  message?: string
}
type TopicMatcher = string | RegExp
type TopicGuardrailOptions = {
  id?: string
  allowedTopics?: readonly TopicMatcher[]
  blockedTopics?: readonly TopicMatcher[]
  model?: CompletionModel
  boundary?: GuardrailBoundarySelection
  mode?: GuardrailMode
  reason?: string
  message?: string
  temperature?: number
  maxTokens?: number
}
type LengthGuardrailOptions = {
  id?: string
  maxChars: number
  boundary?: GuardrailBoundarySelection
  action?: 'block' | 'truncate'
  mode?: GuardrailMode
  suffix?: string
  reason?: string
  message?: string
}
type LlmGuardrailOptions = {
  id?: string
  model: CompletionModel
  policy: string
  boundary?: GuardrailBoundarySelection
  mode?: GuardrailMode
  message?: string
  temperature?: number
  maxTokens?: number
}

const PII_PATTERN_NAMES: readonly ['email', 'creditCard', 'phone', 'ipv4']
const SECRET_PATTERN_NAMES: readonly string[] // ten credential pattern names
const DEFAULT_PII_PATTERNS: readonly RedactionPattern[]
const DEFAULT_SECRET_PATTERNS: readonly RedactionPattern[]
const DEFAULT_PROMPT_INJECTION_PATTERNS: readonly RedactionPattern[]
```

## `@anvia/extensions/middlewares`

```ts
function toolOutputLimit(options: ToolOutputLimitOptions): AgentMiddleware
function redactToolOutput(options?: RedactToolOutputOptions): AgentMiddleware
function redactCompletionRequest(options?: RedactCompletionRequestOptions): AgentMiddleware
function sanitizeToolErrors(options?: SanitizeToolErrorsOptions): AgentMiddleware
function historyWindow(options: HistoryWindowOptions): AgentMiddleware

type ToolOutputLimitOptions = { maxChars: number; tools?: readonly string[]; suffix?: string }
// Either a custom redactor, or patterns/replacement — not both.
type RedactCompletionRequestOptions =
  | { redactor: Redactor }
  | { patterns?: readonly RedactionPattern[]; replacement?: string }
type RedactToolOutputOptions = RedactCompletionRequestOptions & { tools?: readonly string[] }
type SanitizeToolErrorsOptions = {
  stripStackTraces?: boolean
  stripAbsolutePaths?: boolean
  pathReplacement?: string
  maxChars?: number
  fallbackMessage?: string
}
type HistoryWindowOptions = {
  maxMessages?: number
  maxChars?: number
  preserveSystemMessages?: boolean
}
```

## `@anvia/extensions/hooks`

```ts
function usageHook(options: UsageHookOptions): AgentLifecycle
function costHook(options: CostHookOptions): AgentLifecycle
function calculateUsageCost(usage: Usage, pricing: TokenPricing): CostBreakdown
function auditHook(options: AuditHookOptions): AgentLifecycle
function jsonlHook(options: JsonlHookOptions): AgentLifecycle
function consoleHook(options?: ConsoleHookOptions): AgentLifecycle

type UsageReportStatus = 'completed' | 'blocked' | 'suspended' | 'error'
type UsageReport = {
  runId: string
  status: UsageReportStatus
  steps: number
  toolCalls: number
  toolFailures: number
  durationMs: number
  usage: Usage
}
type UsageHookOptions = { onReport(report: UsageReport): void | Promise<void>; now?: () => number }

type TokenPricing = {
  inputPerMillion: number
  outputPerMillion: number
  cachedInputPerMillion?: number
  cacheCreationInputPerMillion?: number
}
type CostBreakdown = {
  uncachedInputCost: number
  cachedInputCost: number
  cacheCreationInputCost: number
  outputCost: number
  totalCost: number
}
type CostReportStatus = 'in_progress' | 'completed' | 'blocked' | 'suspended' | 'error'
type CostReport = {
  runId: string
  status: CostReportStatus
  currency: string
  usage: Usage
  cost: CostBreakdown
  budgetExceeded: boolean
}
type CostHookOptions = {
  pricing: TokenPricing
  onCost: (report: CostReport) => void | Promise<void>
  currency?: string
  budget?: number
  onBudgetExceeded?: (report: CostReport) => void | Promise<void>
}

type AuditEventType = 'run.start' | 'step.finish' | 'tool.start' | 'tool.finish' | 'run.finish' | 'run.error'
type AuditEvent // discriminated union on `type`; every event has `timestamp` and `runId`
type AuditHookOptions = {
  onEvent(event: AuditEvent): void | Promise<void>
  includeToolInput?: boolean
  includeToolOutput?: boolean
  timestamp?: () => string
}
type JsonlHookOptions =
  | { filePath: string; includeToolInput?: boolean; includeToolOutput?: boolean; redactor?: Redactor; timestamp?: () => string }
  | { write: (line: string, event: AuditEvent) => void | Promise<void>; includeToolInput?: boolean; includeToolOutput?: boolean; redactor?: Redactor; timestamp?: () => string }
type ConsoleHookOptions = {
  prefix?: string
  logToolInput?: boolean
  logToolOutput?: boolean
  writer?: (line: string) => void
}
```

Hook factories are generic over the agent's `Output` and raw response types, so they fit any agent's
`lifecycle` array.
