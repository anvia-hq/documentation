# Editable components

The CLI registry copies styled React source into your application. Behavior and accessibility
come from the headless `@anvia/react` primitives; Tailwind classes and composition belong to
the generated files.

## Registry items

| Item | Files included |
| --- | --- |
| `chat` | All seven chat component files |
| `thread` | `attachment`, `markdown`, `tool-fallback`, `message`, `thread` |
| `message` | `attachment`, `markdown`, `tool-fallback`, `message` |
| `composer` | `attachment`, `composer` |
| `attachment` | `attachment` |
| `markdown` | `markdown` |
| `tool-fallback` | `tool-fallback` |
| `generative-ui` | `generative-ui` |
| `rsi-feedback` | `rsi-feedback` |
| `rsi-diff` | `rsi-diff` |
| `rsi-rollout` | `rsi-rollout` |
| `rsi-approvals` | `rsi-diff`, `rsi-approvals` |
| `rsi-console` | `rsi-diff`, `rsi-rollout`, `rsi-approvals`, `rsi-console` |

Every file has a `.tsx` extension. The target is `@components/anvia/<filename>`, resolved through
the `components` alias in `components.json`; a common result is `src/components/anvia/`.
The `chat`, `thread`, `message`, and `markdown` items also provide stream reveal CSS with a
reduced-motion fallback. The thirteen items are the eight chat items, including `generative-ui` added
in CLI `1.10.0`, and the five RSI items added in CLI `1.8.0`.

The chat items install the `@anvia/react` version recorded with the bundled registry. The five
`rsi-*` items install `@anvia/rsi` instead, and every RSI item except `rsi-feedback` also pins the
`zod` peer range that `@anvia/rsi` declares. They are client components built on
`@anvia/rsi/client` and `@anvia/rsi/protocol`: `rsi-feedback` takes an `RsiClient` and a `runId`,
`rsi-diff` renders harness configuration diffs, `rsi-rollout` shows rollout status with
pause/evolve/rollback controls, `rsi-approvals` shows the revision approval queue, and
`rsi-console` composes all three behind one client or `baseUrl`. Point `baseUrl` at your own RSI
service and authorize it in application code; installing files does not create one. `@anvia/rsi`
declares Node.js **22.16 or newer**, and its SQLite store also runs under Bun 1.3.14 or newer, so
check the runtime before installing an RSI item even though
the CLI itself runs on 20.18.1.

## Prepare your application

Use an existing Next.js or Vite React application, Node.js **20.18.1 or newer**, and Tailwind
styling. Run from the application root:

```sh
anvia ui init vite
```

Use `ui init next` for Next.js. The command delegates to shadcn with the Radix base and prepares
`components.json`. If shadcn is already configured, review that configuration before running
`ui init` or `ui init --force`.

## Install components

```sh
anvia ui add chat
```

Choose any item from the registry table above. The command writes application-owned files through
shadcn and installs the `@anvia/react` version recorded alongside the bundled registry, or
`@anvia/rsi` and its pinned `zod` for an RSI item:

```sh
anvia ui add rsi-console
```

CLI and `@anvia/react` versions are independent. Use `--cwd <path>` for another app and `--force` to replace existing
component files during installation (`--overwrite` before 1.6.0).

Since 1.6.0, `ui add` accepts several items, such as `anvia ui add composer markdown`, and installs them
one at a time; if one fails, items added before it stay written. In an interactive terminal,
`anvia ui add` with no items opens a picker. `anvia ui list` shows the registry and marks installed items.

## Connect the generated chat

After installing the registry, create a client component such as `src/support-chat.tsx`:

```tsx
'use client'

import { createHttpClientTransport } from '@anvia/client'
import { useChat } from '@anvia/react'
import { ChatProvider } from '@anvia/react'
import { Chat } from './components/anvia/chat'

const transport = createHttpClientTransport({ endpoint: '/api/chat', format: 'jsonl' })

export function SupportChat() {
  const controller = useChat({ transport })

  return (
    <div className="h-[600px]">
      <ChatProvider controller={controller}>
        <Chat />
      </ChatProvider>
    </div>
  )
}
```

Adjust the relative import when your component alias uses a different directory. The generated
chat uses the controller in `ChatProvider`; installing files does not construct an agent or
implement `/api/chat`. Follow [Agent API and interfaces](/features/agent-api) for a server
route that returns the matching client protocol. Keep provider credentials on the server.

The layout uses `h-full` and scrolling regions, so give its parent a height. Ensure Tailwind
scans the generated files and your theme defines tokens such as `background`, `foreground`,
`border`, and `muted-foreground`.

## Render generative UI surfaces

Install the `generative-ui` item to style composed `compose_ui` layouts and host live UI surfaces:

```sh
anvia ui add generative-ui
```

The item writes one editable `generative-ui.tsx` file. It exports `generativeUILayouts`, a
`ComposedLayoutOverrides` map for `stack`, `grid`, `card`, `text`, `metric`, `badge`, `divider`,
`tabs`, `button`, `input`, `select`, and `checkbox` components styled with Tailwind classes and
shadcn theme tokens. It also exports `GenerativeUISurfaces` (and `GenerativeUISurfacesProps`), a
client component that reads the active chat's surfaces and tool outputs, renders each surface with
`UISurfaceRenderer` using `generativeUILayouts` by default, and dispatches `send_message` actions
through `chat.sendMessage()` unless `autoSendMessage` is `false`. Pass `layouts` to override the
generated layouts per host, or pass `components`, `componentSchemas`, `errorFallback`,
`onWidgetError`, `maxDepth`, `onAction`, `onSubmitForm`, `onActionError`, and `className` through to
the renderer.

Mount it inside the same `ChatProvider` as your chat:

```tsx
'use client'

import { createHttpClientTransport } from '@anvia/client'
import { ChatProvider, useChat } from '@anvia/react'
import { GenerativeUISurfaces } from './components/anvia/generative-ui'

const transport = createHttpClientTransport({ endpoint: '/api/chat', format: 'jsonl' })

export function SupportChat() {
  const controller = useChat({ transport })

  return (
    <ChatProvider controller={controller}>
      <GenerativeUISurfaces />
    </ChatProvider>
  )
}
```

Adjust the relative import when your component alias uses a different directory. The host renders
nothing when the chat has no active surfaces. It renders live surfaces from `anvia.ui.surface` or
`a2ui` `data` events and does not render `compose_ui` tool parts on its own; to render those in your
chat, configure a composed UI renderer with `generativeUILayouts`. Installing the item does not add
tools to an agent. See [UI surfaces and catalog metadata](/packages/client/api-reference#ui-surfaces-and-catalog-metadata)
and [Generative UI](/sdk/tools/generative-ui).

## Update generated components

Preview a selected item, then apply its file changes:

```sh
anvia ui update composer
anvia ui update composer --apply
```

Multiple names are accepted, for example `ui update composer markdown`. With no names, the CLI
checks all thirteen registry items. File statuses are `up-to-date`, `modified`, and `missing`.
`modified` means the content differs from the CLI's bundled source; it does not distinguish an
older version from your own edits. Applying changes replaces differing files without merging.

::: warning Shared files affect which items count as installed
An item counts as installed when any file in its dependency set exists. For example, an application
with only `attachment.tsx` is also treated as having incomplete `composer`, `message`, `thread`,
and `chat` items. An unrestricted `ui update --apply` can therefore create the other six files.
Name the item you intend to update and inspect its preview before applying it.
:::

An item with none of its files present is skipped even with `--apply`. Missing files in an
item that counts as installed are restored. Shared paths are counted and written once.
`ui update --overwrite` was removed in 1.6.0; use `--apply`.
In an interactive terminal, `--apply` asks for confirmation; pass `--yes` in scripts.

`ui update` rewrites component files directly. It does not run shadcn, upgrade npm dependencies,
refresh reveal CSS, or remove obsolete files. Review package versions and application styling
separately when changing the CLI version. Continue with [Troubleshooting](/packages/cli/troubleshooting).

## Install the registry with an explicit `@anvia/react` version

::: tip Only needed for older CLI releases or explicit pinning
CLI `1.4.0` and later install the `@anvia/react` version recorded with the bundled registry, so
`ui add` works without this workaround. CLI `1.3.0` and earlier requested a package version equal to
the CLI's own version, which may not be published. Use the public registry API below to select a
published `@anvia/react` version, such as `1.3.0`, explicitly.
:::

Install the CLI for the local registry-generation script, and install the controller and peers
used by the application:

```sh
bun add -d @anvia/cli
bun add @anvia/react@1.3.0 @anvia/client react react-dom
```

Save this as `create-anvia-registry.mjs` in the application root:

```js
import { writeFileSync } from 'node:fs'
import { createRegistryItem } from '@anvia/cli'

const item = createRegistryItem('chat', { packageVersion: '1.3.0' })
writeFileSync('anvia-chat.registry.json', `${JSON.stringify(item, null, 2)}\n`)
```

Generate the JSON and let shadcn install its files, dependency, and CSS:

```sh
node create-anvia-registry.mjs
bunx shadcn@4.21.1 add ./anvia-chat.registry.json --yes
```

Add shadcn's `--overwrite` flag only when you intend to replace existing application files.
The registry JSON and generation script can be deleted after installation. To install a narrower
item, change `'chat'` in the script to one of the registry names above.

CLI `1.3.0` and earlier use the root `anvia add <item> [--cwd <path>] [--overwrite]` command. The CLI
has no command-line flag for overriding the `@anvia/react` version; the override is available through
`createRegistryItem()`.
