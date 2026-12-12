# Models and parameters

Model IDs and provider-specific parameters are part of the deployment contract. Keep them explicit, versioned with application configuration, and covered by live tests.

## Use the endpoint's model ID

Pass the exact identifier expected by the compatible endpoint:

```ts
const model = provider('provider/model-name')
```

Model IDs are free-form strings. Use the exact identifier the endpoint expects, including gateway aliases, namespaced IDs, local names such as `qwen3:32b`, and newer releases. TypeScript accepting the string does not prove that the remote endpoint knows it.

No context limit or reasoning control is applied by default. Declare them for the selected model:

```ts
const reasoningModel = provider.chat('qwen3:32b', {
    contextLimits: { contextWindow: 64_000, maxOutputTokens: 8_192 },
    controls: {
        reasoningEffort: {
            type: 'select',
            label: 'Reasoning effort',
            options: ['low', 'high'],
        },
    },
})
```

To restrict model IDs to a reviewed set, pass the union as the generic, for example `createOpenAICompatible<'qwen3:32b' | 'llama4'>({ name, baseUrl })`.

## Treat listing as inventory

When the endpoint implements `/models`, `listModels()` returns a normalized list. A listing failure is a `ModelListingError` labeled with the provider `name`:

```ts
const inventory = await provider.listModels()

for (const available of inventory.data) {
  console.log(available.id)
}
```

Use this for diagnostics or an allow-list workflow. Do not infer tools, media, schemas, context limits, or Responses support from presence in the list. Some compatible services omit `/models` or list models that require other APIs.

When the endpoint advertises them, entries also preserve `supportedParameters`, `reasoning`, and `pricing`. `supportedParameters` comes from a string array in `supported_parameters`; `reasoning` and `pricing` are provider-specific objects passed through unchanged. None of these fields is a capability or availability guarantee, and the last two are not normalized below the object level. Validate them before using them for model selection, controls, or cost estimates, and treat missing metadata as unknown rather than unsupported. See [model-listing metadata](/sdk/providers/openai/model-listing#read-advertised-metadata) for the field shapes.

## Prefer normalized request options

Keep portable settings on the Anvia completion call:

```ts
import { generateCompletion } from '@anvia/core'

const result = await generateCompletion({
    prompt: incidentText,
    model,
    instructions: 'Summarize the incident without speculation.',
    temperature: 0.2,
    maxTokens: 300
})

console.log(result.text)
```

Ordinary application code then remains independent of the compatible provider.

## Isolate provider-specific fields

Use `providerOptions` for endpoint fields without a normalized Anvia option:

```ts
const result = await generateCompletion({
    prompt: 'Summarize this release note.',
    model,
    providerOptions: {
        thinking: { type: 'enabled', keep: 'all' },
    }
})
```

Those fields belong to the target endpoint, not to OpenAI compatibility in general. A parameter affecting reasoning, safety, latency, cost, or output format is product behavior; keep it in typed application configuration rather than scattering it through prompts.

Because provider parameters are merged into the outgoing provider request, only pass trusted, reviewed values. Do not forward an arbitrary client-supplied object as `providerOptions`.

## Promote a tested tuple

Treat endpoint, adapter, and model as one unit:

```ts
type CompatibleDeployment = {
  name: string
  baseUrl: string
  api: 'chat' | 'responses'
  model: string
}
```

Promote a known tuple between environments. Re-run compatibility tests after a provider alias, gateway route, model, adapter, or important provider parameter changes. Avoid silent model fallback because it obscures output regressions and incidents.
