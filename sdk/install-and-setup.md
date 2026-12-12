# Install and setup

This guide installs stable Anvia v1, creates a provider model, and verifies one direct completion before an agent is introduced.

## Before you start

You need:

- an ESM-compatible TypeScript project;
- `pnpm` or another Node.js package manager;
- an API key for the provider you plan to use; and
- server-side code where the provider credential can remain private.

## 1. Install core and one provider

Start with the provider-neutral runtime and a single provider adapter. Anvia packages release
independently, so use versions allowed by their declared dependency and peer-dependency ranges.

```bash
pnpm add @anvia/core @anvia/openai
```

Other provider adapters use the same runtime boundary:

```bash
pnpm add @anvia/anthropic
pnpm add @anvia/gemini
pnpm add @anvia/mistral
pnpm add @anvia/grok
pnpm add @anvia/azure # Azure OpenAI and Foundry
pnpm add @anvia/jev # typed decisions
```

Add packages such as `@anvia/server`, `@anvia/react`, memory adapters, or observability integrations only when the application needs those capabilities.

To give your coding agent Anvia knowledge, install the [CLI Agent Skills](/packages/cli/agent-skills).
For editable React chat components, follow the [CLI component guide](/packages/cli/components).

## 2. Configure the credential

Keep provider credentials in the server environment and out of browser code, committed files, and client-visible errors.

```bash
export OPENAI_API_KEY=...
```

Validate required values when the application starts:

```ts
const apiKey = process.env.OPENAI_API_KEY

if (!apiKey) {
  throw new Error('OPENAI_API_KEY is required')
}
```

Failing during startup is easier to diagnose than discovering a missing credential during a user request.

## 3. Create the provider model

Each provider package exports a factory that owns provider-specific configuration. Calling the provider returns the model object consumed by the core runtime.

```ts
import { createOpenAI } from '@anvia/openai'

const openai = createOpenAI({ apiKey })

export const model = openai('gpt-5.6-sol')
```

The default is the Responses API. Use `openai.chat('gpt-5.6-sol')` for Chat Completions, or the `OpenAIClient` class for `completionModel({ modelId, api })`.

Passing the key explicitly keeps configuration inside your application's existing dependency and secret-management layer. The package also exports a default `openai` provider that reads `OPENAI_API_KEY` and optional `OPENAI_BASE_URL` from the environment when the first model is created.

## 4. Verify a direct completion

Test one model call before adding an agent. This isolates installation, credentials, endpoint access, and model selection from agent behavior.

```ts
import { generateCompletion } from '@anvia/core'
import { model } from './model'

const result = await generateCompletion({
    prompt: 'Reply with exactly: Anvia is ready.',
    model,
    instructions: 'Follow the requested output exactly.'
})

console.log(result.text)
console.log(result.usage)
```

Pass input and request options in one object. A successful result contains visible `text`, normalized `content`, token `usage`, and the original provider `rawResponse`.

## 5. Keep packages aligned

When adding another Anvia package, install its current compatible stable release:

```bash
pnpm add @anvia/server @anvia/react
```

Package alignment matters because the provider, core runtime, server transport, and UI packages share TypeScript contracts.

## Troubleshooting the first call

If verification fails, check the boundary in this order:

1. Confirm the API key exists in the server process.
2. Confirm the selected model is available to the provider account.
3. Confirm a custom base URL implements the expected OpenAI-compatible API.
4. Confirm all `@anvia/*` packages use the same release channel.
5. Log the error type and status without logging credentials or sensitive prompts.

Once the direct completion works, continue to [Your first agent](/sdk/your-first-agent).
