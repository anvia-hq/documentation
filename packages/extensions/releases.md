# Releases

The reviewed source release is `@anvia/extensions` **0.9.0**, reviewed against SDK source at
`2c057ceb` on 2026-12-20. The package is pre-1.0: minor releases may change APIs. The reviewed
version is a source baseline; consult npm for the currently published tag.

## Changes in 0.9.0

Reviewed `0.8.0` → `0.9.0` against SDK source on 2026-12-20. Part of the generative UI upgrade
(changeset 130b483): all tool wrappers now preserve a wrapped tool's `formatModelOutput` hook, and
`withToolSummary` strips its injected summary field before calling the wrapped formatter. The `ui()`
toolkit gains a `compose: true` option that registers core's `compose_ui` composed-layout tool
alongside `show_chart` and `show_table` and updates the default toolkit instructions; `include:
['compose_ui']` also enables it. See [Toolkits](/packages/extensions/toolkits#ui) and the
[API reference](/packages/extensions/api-reference).

## Changes in 0.8.0

Adds Code Mode: one `execute_code` tool through which the model orchestrates the tools and MCP
servers you bind to it.

- `codeMode({ executor, servers?, tools? })` at `@anvia/extensions/tools/code-mode`. The model
  writes an async JavaScript function body that calls bound tools with `await`
  (`mcp.<server>.<tool>(args)` or `tools.<name>(args)`) and returns a compact result. Bound tools
  are shown to the model as TypeScript declarations, inlined in the tool description or through a
  `search_tools` tool for larger catalogs.
- Approval is fail-closed: a bound tool that requires approval makes construction throw unless
  `approvalPolicy` is `'exclude'` (drop the tool) or `'require_execution_approval'` (approval on
  the whole `execute_code` call). Runs are bounded by `maxToolCalls`, `timeoutMs`, `maxCodeChars`,
  `maxOutputChars`, `maxLogs`, and `maxLogChars`, and `onToolCall` reports each tool call.
- `quickJsExecutor()` at `@anvia/extensions/tools/code-mode/quickjs` is an executor that runs the
  script in QuickJS compiled to WebAssembly, with no host access beyond the bound tools and with
  memory, stack, and timeout limits. It uses the new optional peer dependency `quickjs-emscripten`
  `^0.32.0` and is not re-exported from the `./tools` barrel.
- The manifest now publishes 32 entry points.

## Changes in 0.7.0

Adds four read-only toolkits over public APIs. None of their tools requires approval.

- `arxiv({ baseUrl? })` at `@anvia/extensions/tools/arxiv`: `arxiv_search` and `arxiv_paper` over the
  arXiv API, with no key. A targeted Atom feed parser, arXiv-id normalization (bare ids, versions,
  old-style ids, and URLs), and a per-abstract `maxAbstractChars` bound.
- `weather({ units?, days?, baseUrl?, geocodingBaseUrl? })` at
  `@anvia/extensions/tools/weather`: `weather_geocode`, `weather_current`, and `weather_forecast`
  over Open-Meteo, with no key. WMO weather codes are mapped to descriptions, place names are
  resolved through geocoding, `units` selects metric or imperial readings, and forecasts cover 1 to
  16 days.
- `wikipedia({ language?, baseUrl? })` at `@anvia/extensions/tools/wikipedia`: `wikipedia_search`
  and `wikipedia_page` over the Wikimedia Action API, with no key. A configurable language edition,
  bounded article text, HTML-stripped snippets, and plain-text extracts.
- `youtube({ apiKey, baseUrl? })` at `@anvia/extensions/tools/youtube`: `youtube_search`,
  `youtube_video`, and `youtube_channel_videos` over the YouTube Data API v3, with video-id and
  channel-reference normalization, ISO 8601 duration parsing, API-key scrubbing, and bounded
  results. Transcripts and captions are not available, because they need OAuth or a
  proof-of-origin token.
## Changes in 0.6.0

Adds transcript UI and its rendering path.

- Toolkit: `ui` at `@anvia/extensions/tools/ui`, with `show_chart` and `show_table`.
- Studio renders the resulting tool-response interaction in the transcript with a Rendered/Raw
  toggle.

## Changes in 0.5.0

Adds four vendor API toolkits. Each mirrors the vendor's own endpoints with one tool per endpoint,
and none of them changes the `webSearch` providers of the same name.

- `exaTools({ apiKey, baseUrl? })` at `@anvia/extensions/tools/exa`, named and parameterised after
  docs.exa.ai: Search, Contents, Answer, Find Similar, Monitors, Agent runs, Batches, and the full
  Websets API (items, searches, enrichments, imports, monitors, webhooks, events), plus opt-in Team
  Management. The shared `webSearch` `exa()` adapter is unchanged.
- `tavilyTools()` at `@anvia/extensions/tools/tavily`: one tool per Tavily API endpoint with
  parameters that follow docs.tavily.com, SSRF-checked URLs, bounded responses, and the API key
  scrubbed from errors and results. The existing `webSearch` `tavily()` adapter is unchanged.
- `alphaVantage({ apiKey, baseUrl? })` at `@anvia/extensions/tools/alpha-vantage`: one read-only,
  pure-`fetch` tool per Alpha Vantage API function, with the parameter names from the Alpha Vantage
  docs. It covers core stock time series, quotes, symbol search, market status, index data, options,
  Alpha Intelligence (news sentiment, transcripts, insider, congress, and institutional data, and
  analytics), and fundamentals. Alpha Vantage's 200-OK error, rate-limit, and premium notices become
  errors, the API key is scrubbed from errors, and responses are bounded with `maxPoints`,
  `maxItems`, `maxRows`, and `maxChars`.
- `twelveData({ apiKey, baseUrl? })` at `@anvia/extensions/tools/twelve-data`: one read-only tool per
  Twelve Data REST endpoint for reference data, market data, fundamentals, analysis, regulatory data,
  ETFs, mutual funds, and money market funds, plus one tool per technical indicator, a `batch` tool,
  and `api_usage`. `batch` honors the toolkit's `include` and `exclude` per sub-request and asks for
  approval when any sub-request's tool requires it. Pure `fetch` with the key sent in a header and
  scrubbed from errors, request timeouts, byte and character caps, `maxPoints`/`outputsize` trimming,
  and clear errors for API error payloads and per-minute credit limits.

## Changes in 0.4.0

Adds five toolkits and one network surface, and brings the package to the shape it still has in
0.9.0.

- `email()` (`send_email`, approval-gated by default, with a Resend adapter, a custom
  `EmailProvider` interface, recipient allowlists, and size limits) and `webCrawl()` (`crawl`,
  `map_site`, `extract` with Firecrawl and Jina adapters, SSRF-checked URLs, page, depth, and size
  limits, and a custom `WebCrawlProvider` interface).
- `reasoning()` (`think`, `analyze`, and an optional vector-store `search_knowledge`) and
  `userFeedback()` (`ask_user`, a structured question interaction built on core's question tool).
- `sql()` at `@anvia/extensions/tools/sql` with read-only-by-default `sql_query`, `list_tables`,
  and `describe_table` over an injected driver plus an approval-gated `sql_execute`, and
  `codeInterpreter()` at `@anvia/extensions/tools/code-interpreter` to run Python and JavaScript in
  an injected sandbox such as `@anvia/sandbox`.

## Changes in 0.3.0

Expands every area of the package. See the [API reference](/packages/extensions/api-reference).

- Toolkits: `shell`, `git`, `datetime`, `scratchpad`, and `math`.
- Web-search providers: `serper`, `perplexity`, `firecrawl`, and `jina`.
- Tool wrappers: `withToolTimeout`, `withToolRetry`, `withToolRateLimit`, and `withToolSummary`.
- Guardrails: `patternGuardrail`, `promptInjectionGuardrail`, and `topicGuardrail`.
- Middlewares: `sanitizeToolErrors` and `historyWindow`.
- Hooks: `costHook` (with `calculateUsageCost`) and `jsonlHook`.

## Changes in 0.2.0

First release, alongside core's `Toolkit` primitive and lifecycle arrays in `@anvia/core` 1.25.0.

- Toolkits: `webSearch` (with `tavily`, `exa`, `brave`, and `searxng`), `webFetch`, `filesystem`,
  `httpClient`, and `todo`.
- `withToolCache`.
- Guardrails: `piiGuardrail`, `secretLeakGuardrail`, `lengthGuardrail`, and `llmGuardrail`.
- Middlewares: `toolOutputLimit`, `redactToolOutput`, and `redactCompletionRequest`.
- Hooks: `usageHook`, `auditHook`, and `consoleHook`.

See the [source changelog](https://github.com/anvia-hq/anvia/blob/2c057cebff1c9f5e73269e4fab38a79065e7db11/packages/extensions/CHANGELOG.md)
for individual release entries.

| Version | Summary |
| --- | --- |
| `0.9.0` | Preserved `formatModelOutput` across tool wrappers and added `compose: true` to the `ui()` toolkit to register `compose_ui`. |
| `0.8.0` | Added the `code-mode` toolkit (`execute_code`, plus `search_tools` for larger catalogs) and the optional QuickJS WebAssembly executor `quickJsExecutor()`. |
| `0.7.0` | Added the read-only `arxiv`, `weather`, `wikipedia`, and `youtube` toolkits. |
| `0.6.0` | Added the `ui` toolkit (`show_chart`, `show_table`) and Studio transcript rendering with a Rendered/Raw toggle. |
| `0.5.0` | Added the `exa`, `tavily`, `alpha-vantage`, and `twelve-data` API toolkits alongside the unchanged `webSearch` providers. |
| `0.4.0` | Added `email` and `webCrawl` toolkits, `reasoning` and `userFeedback` toolkits, and the `sql` and `code-interpreter` toolkits. |
| `0.3.0` | Added shell, git, datetime, scratchpad, and math toolkits; four more search providers; timeout, retry, rate-limit, and summary wrappers; pattern, prompt-injection, and topic guardrails; `sanitizeToolErrors` and `historyWindow`; `costHook` and `jsonlHook`. |
| `0.2.0` | First release: web search, web fetch, filesystem, HTTP, and todo toolkits; `withToolCache`; PII, secret, length, and LLM guardrails; output-limit and redaction middlewares; usage, audit, and console hooks. |
