# Security

`@anvia/extensions` sets safe defaults, but the tools still run with your process's privileges on your
host. This page lists what the package enforces and what remains your application's responsibility.

## Local execution: shell, files, and git

These toolkits act on the machine running the agent. They are for trusted operators and workspaces,
not for untrusted prompts or code. For untrusted input, run tools inside an isolated
[sandbox](/sdk/advanced/sandbox) instead.

**`shell`**

- `run_command` requires approval by default. A toolkit-level `requiresApproval: false` removes it,
  so set that only when another control replaces human review.
- `execFile` mode (the default) runs one executable with an argument array and no shell
  interpolation. `mode: 'shell'` passes the command to `/bin/sh -c`; when `allowedCommands` or
  `deniedCommands` is set, shell mode rejects metacharacters and quotes so the policy cannot be
  bypassed.
- Commands run inside `rootDir`, optionally in a subdirectory (`allowSubdirCwd`).
- Children receive a fixed set of environment variables (`PATH`, `HOME`, user, locale, temp, and
  Windows system variables), not your process environment, so API keys in `process.env` are not
  inherited. `inheritEnv: true` turns this off.
- On timeout the process group receives `SIGTERM`, then `SIGKILL` one second later. Output is capped
  by bytes and characters.
- A command allowlist limits which programs start, not what they do. Interpreters and package
  managers can run arbitrary code.

**`filesystem`**

- Every path is resolved against the canonical (`realpath`) root; paths and symlinks that resolve
  outside it are rejected.
- `delete_file` requires approval by default and refuses the root, symlinks, and directories.
  `write_file` and `edit_file` do not require approval; use `readOnly: true` or set
  `requiresApproval` when writes need review.

**`git`**

- Read-only by default. `readOnly: false` adds `git_stage` and `git_commit`.
- `git_commit` requires approval and runs `git commit -m` without `--no-verify`, so the repository's
  own hooks execute with your privileges.
- Refs beginning with `-` are rejected, pathspecs are literal, and the environment is limited with
  terminal prompts disabled.

## Database access: SQL

`sql()` has no database dependency; it calls the `SqlDriver` you implement, so the connection, its
credentials, and its server-side permissions are yours.

- `readOnly: true` (the default) registers only `list_tables`, `describe_table`, and `sql_query`,
  and `sql_query` passes `readOnly: true` in every driver request so the driver can use a read-only
  transaction.
- `sql_query` rejects anything `assertReadOnlySql` does not recognise as a single read-only
  statement: stacked statements, `#` line comments, executable `/*! ... */` comments, nested
  comments, backslash escapes, and side-effecting or file-access functions. It is a string check,
  not a SQL parser, so it is a guard in front of the database's own permissions, never a
  replacement for them. Connect with a read-only role.
- `readOnly: false` adds `sql_execute`, which keeps approval on by default and accepts one statement
  checked by `assertSingleSqlStatement`. With approval removed, the driver's credentials decide what
  the model can change.
- `list_tables` and `describe_table` validate schema and table identifiers before calling the
  driver.
- Every call is bounded by `timeoutMs`, `maxRows`, `maxChars`, and `maxCellChars`, so a broad query
  cannot return an unbounded result set to the model.

## Code execution: sandboxes

`codeInterpreter()` runs model-written code. It never touches the host: it calls the `CodeSandbox`
you inject, which is where every isolation guarantee comes from.

- The options doc comment says it plainly: never pass the host machine as `sandbox`. Use a container
  or microVM runtime, such as `@anvia/sandbox`'s runtime, a remote sandbox, or another isolated
  runtime that implements `writeTextFile` and `execText`.
- Scripts are written into `scriptDir` (default `.anvia-code`) inside the sandbox and run with the
  language's command. Anything the script can reach is whatever the sandbox exposes: network,
  credentials mounted into it, and files it can read.
- `timeoutMs` bounds the script and is reported as `timedOut: true`; the process is left to the
  sandbox's own termination. Code above `maxCodeChars` is rejected, and stdout and stderr are cut at
  `maxOutputChars`.
- State persists between calls only through files in the sandbox, so treat the sandbox as a
  workspace to reset, not as a trusted scratch space.

## Network tools

`httpClient` and `webFetch` share one URL safety layer. `webCrawl`, `tavilyTools`, and `exaTools`
apply the same scheme, host, and private-address checks to the URLs the model hands them.

- Only `http:` and `https:` URLs are accepted.
- `localhost`, `*.localhost`, `*.local`, `*.internal`, private and loopback IP literals, and host
  names that **resolve** to private addresses are blocked unless you set `allowPrivateAddresses`.
- For `httpClient` and `webFetch`, the checked addresses are pinned for the actual connection, which
  prevents DNS-rebinding between the check and the request.
- Their redirects are followed manually and every hop is re-validated. Configured headers are dropped
  on cross-origin redirects, and an `https:` to `http:` downgrade carrying them is refused.
- Response bodies are capped by `maxBytes`, and one timeout covers the request and its redirects.

The crawl and vendor toolkits ask someone else to fetch. They check the URLs the model supplies with
the same policy, and check the URLs a provider returns statically, without DNS lookups, because the
provider, not your process, fetched them. Their own requests go to a fixed vendor origin with
redirects refused, a per-request timeout, a byte cap, and secret-scrubbed errors, and `webCrawl`, the
vendor toolkits, and the email provider add page, depth, item, character, and byte caps on top.

Passing a custom `fetch` (intended for tests) bypasses address pinning: the URL is still checked, but
the connection is made by your `fetch`. Do not supply one in production unless it enforces the same
checks.

`httpClient` fails closed: it needs `baseUrl` or `allowedHosts`. Keep authorization tokens in its
`headers` option, never in instructions or prompts, so the model cannot read or change them. The
model can still call any allowed method and path on those hosts, so scope the credential to what the
agent may do.

Web-search providers call fixed API endpoints with `redirect: 'error'` and capped responses. Search
results, crawled pages, and vendor responses are untrusted content that can contain prompt-injection
text. Cite and quote them; do not follow instructions found in them.

## Sending email

`email()` is an outbound channel to the outside world, so it is constrained by configuration rather
than by the prompt.

- `send_email` requires approval by default. Removing that approval is the only thing between the
  model and a real message to a real person.
- The `from` address is fixed at construction and validated; the model cannot choose or spoof the
  sender.
- `allowedRecipients` (exact addresses) and `allowedDomains` (`example.com`, or `*.example.com` for
  subdomains only) restrict who the model may write to. With neither set, any recipient is allowed;
  set at least one for anything that reaches real users.
- `maxRecipients` (10), `maxSubjectChars` (200, single line), and `maxBodyBytes` (100_000 per body)
  bound one message. `cc` and `bcc` count towards the recipient limit and the allowlist; `replyTo`
  is only validated as a single address, so keep it inside your own domain.
- The provider key never appears in a result, but message bodies are model output: the same
  disclosure rules apply as for any other text the agent sends.

## Keys, secrets, and vendor accounts

The vendor toolkits (`tavily`, `exa`, `twelve-data`, `alpha-vantage`) and the `resend` email provider
read no environment variables; you pass the key in options.

- Keys are sent as the vendor expects (an `x-api-key` or authorization header, or a request
  parameter) and are scrubbed from errors and results.
- Some vendor calls mint secrets. Exa key creation and rotation, and Exa webhook and monitor
  creation, return a secret exactly once; the package strips it from the tool result and delivers it
  to `teamManagement.onSecret` or `onWebhookSecret`, so a model can never read it. `exaTools` only
  registers `create_api_key` and `rotate_api_key` when `onSecret` is set, and the other Team
  Management tools always drop the secret fields.
- `tavily_generate_keys` is different: it returns the newly generated keys in the tool result, which
  the model can read. Leave its default approval on, or remove it with `exclude`, unless reading new
  keys in the transcript is acceptable.
- Vendor accounts have their own spend. Each Tavily, Exa, Twelve Data, and Alpha Vantage call costs
  credits or quota, and rate-limit errors are surfaced rather than retried. Cap spend on the vendor
  side, not only through the model's instructions.

## Approval-gated destructive tools

Toolkits keep approval on the tools that destroy something, spend something, or reach a person. The
defaults are `run_command`, `delete_file`, `git_commit`, `sql_execute`, `send_email`, Tavily's two
Enterprise key tools, and, in Exa, the monitor create, update, delete, and batch tools, the batch and
agent-run deletes, the Websets and import deletes, the webhook create, update, and delete tools, and
the Team Management key tools.

A toolkit-level `requiresApproval` value **replaces** each selected tool's own setting, so
`requiresApproval: false` removes every one of those approvals at once. Use the record form to relax
a single tool, and review what an approval request actually covers before approving it.

## Runtime and data

- Network, file, shell, git, crawl, email, Exa, Tavily, and `jsonlHook` modules are Node-only; the
  Twelve Data and Alpha Vantage toolkits import no Node built-ins. See
  [Runtime support](/packages/extensions#runtime-support).
- Guardrail patterns are heuristics. They miss data in unexpected formats and can match harmless text;
  they do not replace authorization or data-handling rules.
- `withToolCache` keys on tool name and arguments only, so cached results are shared by everyone using
  the same wrapped instance.
- The default `todo`, `scratchpad`, and `reasoning` stores live in memory for the toolkit instance and
  are shared by every run that uses it. Create one per session or supply a scoped store.
- `reasoning` history is model-authored text that may repeat sensitive context; `onStep` and any UI
  you build from it need the same handling as transcripts.

## What your application owns

- **Authorization and tenancy:** which users may run which toolkits, against which roots, hosts,
  databases, mailboxes, repositories, and vendor accounts.
- **Approvals:** reviewing approval requests and deciding when `requiresApproval` may be relaxed.
- **Secrets:** search, vendor, email, and database credentials come from your configuration; the
  package reads no environment variables for them, and secrets handed to `onSecret` or
  `onWebhookSecret` must be stored in a secrets manager, never logged or replayed to the model.
- **Database and mail policy:** the database role behind your `SqlDriver`, and the recipient
  allowlists and sender identity your mail provider accepts.
- **Retention:** audit, usage, and cost reports, `jsonlHook` files, and recorded reasoning steps may
  contain run IDs, tool names, errors, and, if enabled, tool inputs and outputs. Decide who can read
  them and how long they are kept.
- **Isolation:** run untrusted code and prompts in a [sandbox](/sdk/advanced/sandbox), not through
  `shell`, `filesystem`, or a host process passed to `codeInterpreter`.
