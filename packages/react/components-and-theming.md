# Components and theming

The `@anvia/react` primitives are a headless behavior layer designed for composition rather than
one fixed chat layout. The experimental `@anvia/react/ui` generative UI components are the one
styled exception, covered in [styled UI components](#styled-ui-components) below.

## Compound components

Namespaces expose small parts instead of a single all-in-one widget:

```tsx
<MessagePrimitive.Root className="message">
  <MessagePrimitive.Content>
    <MessagePrimitive.Parts>
      {(part) =>
        part.type === 'text'
          ? <MessagePrimitive.Markdown className="prose" />
          : <MessagePrimitive.Part />
      }
    </MessagePrimitive.Parts>
  </MessagePrimitive.Content>
  <MessagePrimitive.Actions>
    <MessagePrimitive.Copy>Copy</MessagePrimitive.Copy>
    <MessagePrimitive.Regenerate>Try again</MessagePrimitive.Regenerate>
  </MessagePrimitive.Actions>
</MessagePrimitive.Root>
```

Render-function children can customize a part while retaining its current context. Use the exported context hooks when a separate application component needs the same state.

`ComposerPrimitive.Input` accepts `renderEntity` to customize how a mention token displays in the rich editor. It is a pure function of a `ComposerInputEntity`; returning `null` or `undefined` shows `entity.text`. The saved input and entities do not change.

## Styling choices

The primitive families export no CSS. The application owns overflow, editor focus, textarea sizing,
image layout, overlays, disabled appearance, stream reveal, color, typography, spacing, and brand.

Style through ordinary props or stable attributes:

```css
[data-role='assistant'] {
  background: var(--surface-raised);
}

[data-role='tool'][data-state='error'] {
  color: var(--danger-text);
}
```

Inspect the rendered attributes for the part being styled. The stable semantic surface is ARIA plus
`data-state` and `data-role`; internal structure is not a styling API. Prefer explicit `className`
values on the exact primitives your application composes.

The sandbox viewers expose connection state on their root:

- `SandboxTerminal` sets `data-state` to the relay state and adds `data-readonly` while the viewer is read-only.
- `SandboxDesktop` sets `data-state`, adds `data-readonly` whenever this viewer is view-only (the prop, a ticket grant, or not holding control), and sets `data-control` to `you`, `other`, or `none`.
- The default status lines use `role="status"` with `data-relay-status`; the desktop's default bar uses `data-sandbox-desktop-controls`.

Replace the status or control markup with `renderStatus` and `renderControls` when the application
needs its own presentation.

To start from editable Tailwind components, follow the
[CLI component guide](/packages/cli/components) and modify the generated application files directly.

## Design-system elements

Use `asChild` where a primitive supports it:

```tsx
<ComposerPrimitive.Submit asChild>
  <Button variant="primary">Send</Button>
</ComposerPrimitive.Submit>
```

The child must accept the forwarded props and ref. Preserve button semantics, keyboard behavior, accessible labels, and disabled state in the design-system component.

## Streamed Markdown

`MessagePrimitive.Parts` can smooth mixed message parts while preserving tool ordering.
`StreamMarkdown` is separate and context-free for applications that already own the displayed text.
Set `live` only on the growing tail and style `[data-state='revealing']` in the application. The CLI's
`markdown`, `message`, `thread`, and `chat` items install a reduced-motion-aware reveal animation.

Custom Markdown components control link, image, and code behavior. Apply the application's navigation, download, and untrusted-content policy there.

## Styled UI components

`@anvia/react/ui` (experimental, also exported from the root) renders generative UI tool calls.
Unlike the primitives, its components ship inline default styles so a chart or table is legible
without a stylesheet:

| Component | Default presentation |
| --- | --- |
| `UIChart` | Inline SVG figure with a title caption, baseline, axis labels, and a legend list |
| `UITable` | Table with an optional caption, header row, `No rows` empty state, and `—` for null cells |
| `UIStack` | Flex row or column with `sm`/`md`/`lg` gaps |
| `UIGrid` | `repeat(n, minmax(0, 1fr))` grid, one to four columns |
| `UICard` | Bordered, rounded section with an optional header and a body slot |
| `UIText` | Paragraph, or a heading with a larger weight and size |

Style them through the stable attributes rather than internal structure:

```css
[data-ui-component='card'] {
  border-radius: var(--radius-card);
  background: var(--surface-raised);
}

[data-ui-component='chart'] [data-ui-slot='legend-item'] {
  font-size: 0.75rem;
}

[data-ui-component='table'] td {
  font-variant-numeric: tabular-nums;
}
```

`data-ui-component` is the component kind (`chart`, `table`, `stack`, `grid`, `card`, `text`, and the
tool or component node kind a renderer wraps). `data-ui-slot` marks named parts: `title`, `legend`,
`legend-item`, and `legend-swatch` in a chart; `card-header`, `card-title`, `card-subtitle`, and
`card-body` in a card. Layout parts also set `data-direction`, `data-columns`, or `data-variant`.
Chart series colors read `--anvia-chart-1` through `--anvia-chart-5`, so a theme can recolor series
without replacing `UIChart`. Every component accepts `className` and `style`; `style` is merged after
the defaults, so it wins.

These components contain no data fetching, no authorization, and no error boundary: the application
decides which tool data to show and wraps custom widgets in its own boundary. See
[generative UI](/sdk/tools/generative-ui).
