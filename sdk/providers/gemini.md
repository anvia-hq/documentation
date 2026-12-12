# Gemini

`@anvia/gemini` connects Anvia to Google's Gemini API or Gemini models on Vertex AI. One callable provider, `gemini` by default, creates provider-neutral models for completions, embeddings, image generation, and transcription.

Choose the connection at the application boundary. Agents, extractors, pipelines, and media workflows receive an Anvia model and do not need to know which Google endpoint created it.

## Choose a connection

Use the default `gemini` provider for the Gemini API. It reads `GEMINI_API_KEY`, or `GOOGLE_API_KEY` when the first is unset.

Use `createGemini({ apiKey })` to supply a Gemini API key in code, `createGemini({ vertexAi: { projectId, location } })` for Vertex AI, or `createGemini({ client })` to inject an existing `GoogleGenAI` instance owned by the application. The three forms are mutually exclusive.

`GeminiClient` is the class-based alternative and takes the same three forms.

Start with the Gemini API for a simple API-key integration. Use Vertex AI when the application already relies on Google Cloud IAM, project-level quotas, or regional deployment controls.

## Create a completion model

```ts
import { gemini } from '@anvia/gemini'

export const model = gemini('gemini-3.6-flash')
```

Pass `model` to an agent, direct completion, extractor, or pipeline. Keep the provider and credentials in server-only code.

## Model factories

Call `gemini(modelId)` for text, tools, schemas, and multimodal understanding. Call `gemini.embedding(modelId)` for vectors. Call `gemini.image(modelId)` for Gemini-native image models and Imagen; it picks the Google API from the model ID unless you pass `{ api: 'generateContent' }` or `{ api: 'generateImages' }`. Call `gemini.transcription(modelId)` for audio-to-text and `gemini.listModels()` for normalized inventory.

On `GeminiClient`, the equivalents are `completionModel({ modelId })`, `embeddingModel({ modelId })`, `imageGenerationModel({ api, modelId })`, `transcriptionModel({ modelId })`, and `listModels()`.

These factories share one connection, but they are different model contracts. For example, a completion model that understands an image cannot be passed where an image-generation model is required.

## Completion capabilities

The completion adapter supports streaming, tools and tool choice, image input, document-like file input, output schemas, and reasoning content. The exact Gemini model and deployment must also support the requested capability.

## In this section

- [Setup](/sdk/providers/gemini/setup) installs the package and creates a server-side model.
- [Completions](/sdk/providers/gemini/completions) covers agents, tools, streaming, structured data, and reasoning.
- [Multimodal input](/sdk/providers/gemini/multimodal-input) explains images, documents, and media boundaries.
- [Embeddings](/sdk/providers/gemini/embeddings) configures vectors for retrieval and related workloads.
- [Image and transcription](/sdk/providers/gemini/media-models) covers the separate media model factories.
- [Vertex AI](/sdk/providers/gemini/vertex-ai) configures Google Cloud authentication.
- [Models and options](/sdk/providers/gemini/model-options) covers model IDs, provider parameters, and listing.
- [Production](/sdk/providers/gemini/production) covers operational and security guidance.
