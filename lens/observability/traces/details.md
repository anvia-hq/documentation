# Trace details

Trace details keeps the operation structure, timing, and captured data together. Use it to move from a failed, slow, or expensive trace to the exact span that explains the result.

![Lens trace detail with the trajectory navigator and selected span inspector](/images/lens/trace-detail.png)

## Read the trace summary

The header identifies the trace by name and ID and summarizes its status, start time, duration, span count, token usage, and cost. These values describe the whole trace; select a span for operation-level values.

## Follow the trajectory

**Trajectory** is the default view in Lens v0.23.0. It presents captured input, ordered tool and generation steps, and the final output. Select a step to inspect its span on the right. Use **Tree** when you need the exported hierarchy rather than the execution sequence.

## Navigate the span tree

The tree preserves the exported parent-child relationships. Glyphs distinguish agents, generations, tools, evaluators, embeddings, retrieval work, and ordinary spans.

- Search spans by name.
- Expand or collapse a branch, or change the whole tree at once.
- Select a row to open that span in the inspector.
- Resize the navigation and inspector panels to suit the trace.

For a failed agent run, begin with the error-marked branch and work upward to see which parent operation owned it.

## Use the timeline

Switch from **Tree** to **Timeline** to position spans relative to the full trace. Long bars expose slow operations; nesting shows which parent owned that time. Selecting a timeline bar opens the same span in the inspector.

A long tool span usually points to an external operation. A long generation span points toward model, prompt, or provider behavior. Parent duration can include child work, so inspect the longest relevant child before optimizing the parent.

## Use Graph

Switch to **Graph** to inspect branches and joins, then pan, zoom, or fit the view. Connections are inferred from span timing and hierarchy; they are not proof of causal dependencies. Event observations are excluded. Complexity budgets can make a graph unavailable; use Tree or Timeline when the view reports that fallback. Comparison tiles do not support Graph.

The detail URL preserves selected `span` and `view`, so share it to point a colleague at the investigation location. Running traces poll every five seconds; terminal traces stop after two stable refreshes, and detected late spans restart stabilization. This is not a permanently live subscription.

## Inspect captured data

The inspector reports the selected span's status and observation type, then shows available duration, token, cost, model, service, span ID, and parent ID values. Payload sections expose captured input, output, metadata, and error information.

Use **Structure** for readable captured values and **Raw** when exact serialization matters. Payloads can be absent because capture was disabled, redacted, omitted upstream, or removed by retention; identifiers and timing remain useful in those cases.

On narrow screens, tree, timeline, graph, and data become separate tabs. Selecting a span moves to its data tab without changing the underlying trace.

To put several runs beside one another, continue with [Compare traces](/lens/observability/traces/compare). To label the trace outcome, see [Trace reviews](/lens/observability/traces/reviews).
