# `@anvia/extensions`

`@anvia/extensions` collects ready-made building blocks for Anvia agents: toolkits for files, shell
commands, git, HTTP, web search, fetch and crawl, task lists, notes, dates, math, recorded reasoning,
user questions, SQL, sandboxed code, email, market data, transcript UI, arXiv, Wikipedia, YouTube,
weather, and code that orchestrates many tools from one sandboxed script; tool wrappers for
caching, timeouts, retries, rate limits, and summaries; guardrail policies; agent middlewares; and
lifecycle hooks for usage, cost, and audit records. Every export plugs into an existing `Agent`
option, so you can adopt one piece without the rest.

::: warning Pre-1.0
`@anvia/extensions` is **0.x**. Minor releases may change option names, defaults, and tool schemas,
and the package is outside the [stable v1 boundary](/packages/compatibility-and-versioning). Pin the
version and read the [release notes](/packages/extensions/releases) before upgrading.
:::

## Install

```sh
pnpm add @anvia/core @anvia/extensions zod
```

The reviewed release is **0.8.0**. It declares peer dependencies on `@anvia/core` and `zod`
`^4.6.7`, an **optional** peer dependency on `quickjs-emscripten` `^0.32.0` that only
`tools/code-mode/quickjs` uses, and no other runtime dependencies. It is ESM-only and requires
**Node.js 20.3 or newer**. Inside the SDK monorepo the `@anvia/core` peer is declared as
`workspace:^` and resolves to the reviewed core release, **1.27.1**. The manifest publishes 32 entry
points. Toolkits are built on core's [`createToolkit`](/sdk/tools/toolkits), so the toolkit options
`include`, `exclude`, `prefix`, `requiresApproval`, `timeoutMs`, and `instructions` work the same way
here.

## Where each export plugs in

| Subpath | Exports | Agent option |
| --- | --- | --- |
| `@anvia/extensions/tools/fs` | `filesystem()` | `tools` |
| `@anvia/extensions/tools/shell` | `shell()` | `tools` |
| `@anvia/extensions/tools/git` | `git()` | `tools` |
| `@anvia/extensions/tools/http` | `httpClient()` | `tools` |
| `@anvia/extensions/tools/web-fetch` | `webFetch()` | `tools` |
| `@anvia/extensions/tools/web-search` | `webSearch()` and eight search providers | `tools` |
| `@anvia/extensions/tools/web-crawl` | `webCrawl()` and the `firecrawlCrawl`, `jinaCrawl` providers | `tools` |
| `@anvia/extensions/tools/tavily` | `tavilyTools()` | `tools` |
| `@anvia/extensions/tools/exa` | `exaTools()` | `tools` |
| `@anvia/extensions/tools/twelve-data` | `twelveData()` and `createTwelveDataClient` | `tools` |
| `@anvia/extensions/tools/alpha-vantage` | `alphaVantage()` and `createAlphaVantageClient` | `tools` |
| `@anvia/extensions/tools/arxiv` | `arxiv()` | `tools` |
| `@anvia/extensions/tools/wikipedia` | `wikipedia()` | `tools` |
| `@anvia/extensions/tools/youtube` | `youtube()` | `tools` |
| `@anvia/extensions/tools/weather` | `weather()` | `tools` |
| `@anvia/extensions/tools/todo` | `todo()` | `tools` |
| `@anvia/extensions/tools/scratchpad` | `scratchpad()` | `tools` |
| `@anvia/extensions/tools/datetime` | `datetime()` | `tools` |
| `@anvia/extensions/tools/math` | `math()` | `tools` |
| `@anvia/extensions/tools/reasoning` | `reasoning()` | `tools` |
| `@anvia/extensions/tools/user-feedback` | `userFeedback()` | `tools` |
| `@anvia/extensions/tools/sql` | `sql()`, `assertReadOnlySql`, `assertSingleSqlStatement` | `tools` |
| `@anvia/extensions/tools/code-interpreter` | `codeInterpreter()`, `DEFAULT_CODE_LANGUAGES` | `tools` |
| `@anvia/extensions/tools/code-mode` | `codeMode()` and the `CodeModeExecutor` contract | `tools` |
| `@anvia/extensions/tools/code-mode/quickjs` | `quickJsExecutor()`, an executor for `codeMode()` | none; pass it as `codeMode({ executor })` |
| `@anvia/extensions/tools/email` | `email()` and the `resend` provider | `tools` |
| `@anvia/extensions/tools/ui` | `ui()` | `tools` |
| `@anvia/extensions/tools` | All toolkits above except `code-mode/quickjs`, plus `withToolCache`, `withToolTimeout`, `withToolRetry`, `withToolRateLimit`, `withToolSummary` | `tools` |
| `@anvia/extensions/guardrails` | `piiGuardrail`, `secretLeakGuardrail`, `patternGuardrail`, `promptInjectionGuardrail`, `topicGuardrail`, `lengthGuardrail`, `llmGuardrail` | `guardrails` |
| `@anvia/extensions/middlewares` | `toolOutputLimit`, `redactToolOutput`, `redactCompletionRequest`, `sanitizeToolErrors`, `historyWindow` | `middlewares` |
| `@anvia/extensions/hooks` | `usageHook`, `costHook`, `auditHook`, `jsonlHook`, `consoleHook` | `lifecycle` |
| `@anvia/extensions` | Everything above except `code-mode/quickjs` | depends on export |

Import from the narrowest subpath. The root and the `./tools` barrel load every module above
except `code-mode/quickjs`, including the Node-only ones. `quickJsExecutor` is available only from
its own subpath, and it loads `quickjs-emscripten` when it first runs code, not at import.

## Runtime support

Several modules import Node built-ins at load time, so they do not run on edge or browser runtimes:

| Node-only | Why |
| --- | --- |
| `tools/fs`, `tools/shell`, `tools/git` | File system and child processes |
| `tools/http`, `tools/web-fetch`, `tools/web-search`, `tools/web-crawl`, `tools/tavily`, `tools/exa` | DNS checks and pinned Node HTTP requests for URL safety |
| `tools/alpha-vantage`, `tools/arxiv`, `tools/weather`, `tools/wikipedia` | Import the URL safety layer to validate `baseUrl`, and that module loads `node:dns`, `node:http`, `node:https`, and `node:net` |
| `tools/code-interpreter` | Generates script file names with `node:crypto` |
| `tools/email` | Measures body size with `Buffer` and imports the URL safety layer |
| `hooks` (through `jsonlHook`) | Appends to a local file |
| `@anvia/extensions`, `@anvia/extensions/tools` | Re-export the modules above |

`tools/todo`, `tools/scratchpad`, `tools/datetime`, `tools/math`, `tools/reasoning`,
`tools/user-feedback`, `tools/sql`, `tools/ui`, `tools/code-mode`, `guardrails`, and `middlewares`
import only `@anvia/core` and `zod`; `tools/code-mode/quickjs` adds type imports from
`quickjs-emscripten`. `tools/twelve-data` and `tools/youtube` call vendor APIs with `fetch` and
import no Node built-ins. The package's tests run these modules on Node only, so verify the exact
module on any non-Node runtime before relying on it. Some wrappers and providers call `.unref()` on
timers, which is a Node API.

## Next steps

- [Get started](/packages/extensions/get-started): one agent using a toolkit, a guardrail, a middleware, and a hook.
- [Toolkits](/packages/extensions/toolkits): tool names, defaults, approvals, providers, and wrappers.
- [Guardrails, middlewares, and hooks](/packages/extensions/guardrails-middlewares-hooks): defaults and behavior.
- [Security](/packages/extensions/security): what the package enforces and what your application still owns.
- [API reference](/packages/extensions/api-reference) and [Releases](/packages/extensions/releases).

For the concepts underneath, see [Toolkits](/sdk/tools/toolkits), [Guardrails](/sdk/guardrails),
[Tool middleware](/sdk/tools/middleware), and [Lifecycle hooks](/sdk/advanced/hooks).
