# Typed input

Every pipeline starts with a Zod schema. The schema validates untrusted input before the first stage and determines the type received by that stage.

## 1. Define the workflow contract

```ts
import { Pipeline } from '@anvia/core/pipeline';
import { z } from 'zod';
const TicketInput = z.object({
    customer: z.string().min(1),
    subject: z.string().min(1),
    body: z.string().min(1),
});
const normalizeTicket = new Pipeline({
    id: 'normalize-ticket',
    inputSchema: TicketInput,
})
    .step({
    id: "step-1",
    run: ({ input: ticket }) => ({
        customer: ticket.customer.trim(),
        subject: ticket.subject.trim(),
        body: ticket.body.trim().replace(/\s+/g, ' '),
    })
});

```

TypeScript infers the parsed schema type for `ticket`. Invalid input rejects `run()` with a `ZodError` before the step executes.

## 2. Run the pipeline

```ts
const result = await normalizeTicket.run({
    input: {
        customer: 'Acme Co.',
        subject: 'Checkout failure',
        body: 'Checkout fails after payment authorization.',
    }
});
console.log(result.output.subject);

```

`run()` resolves to a `{ runId, output, trace? }` result. `output` holds the last stage's return value, so its type is inferred from that stage; `runId` identifies the execution in logs and traces, and `trace` is present only when the run was traced. Keep route-specific transport validation in the route, and use the pipeline schema for the workflow contract every caller must satisfy.

## 3. Use schema transforms and defaults

The first stage receives the Zod output, which may differ from the accepted input:

```ts
const searchPipeline = new Pipeline({
    id: 'search',
    inputSchema: z.object({
        query: z.string().transform((value) => value.trim()),
        limit: z.number().int().positive().default(10),
    }),
})
    .step({
    id: "step-1",
    run: ({ input: input }) => (({ query, limit }) => searchIndex.query(query, limit))(input)
});

```

Parsing runs once for each pipeline execution.

## 4. Add workflow metadata

```ts
const pipeline = new Pipeline({
  id: 'ticket-triage',
  name: 'Ticket triage',
  description: 'Normalize and route support tickets.',
  metadata: { owner: 'support' },
  inputSchema: TicketInput,
})
```

The ID is required and must be non-empty. Names, descriptions, and JSON metadata appear in graph inspection and help operational tooling explain the workflow.

## 5. Read the schema back

A built pipeline exposes the schema it was constructed with as a readonly `inputSchema: z.ZodType`.
Every fluent method returns a derived pipeline that carries the original schema, so chained stages and
composed values still report the input contract of the pipeline they came from:

```ts
const pipeline = new Pipeline({ id: 'ticket-triage', inputSchema: TicketInput })
  .step({ id: 'normalize', run: ({ input: ticket }) => ({ ...ticket, subject: ticket.subject.trim() }) })

console.log(pipeline.inputSchema === TicketInput) // true
console.log(pipeline.graph().id) // 'ticket-triage'
```

This is what tooling such as [Studio](/studio/pipelines/graph-and-inputs) uses to render input for a
pipeline it did not build: Studio converts the schema to JSON Schema, falling back to a raw editor when
the schema cannot be represented. The constructor rejects a non-Zod value with a `TypeError`
(`Pipeline inputSchema must be a Zod schema.`), so a schema never fails later at run time.

Next, add [pipeline steps](/sdk/pipelines/steps).
