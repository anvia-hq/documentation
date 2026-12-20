# Capabilities

`@anvia/openai` implements seven Anvia model and provider capabilities.

| Capability | Implementation | Notes |
| --- | --- | --- |
| Completion | Responses and Chat Completions adapters | Both stream and support tools. `openai(...)`, `createOpenAI()(...)`, `openai.responses(...)` use Responses; `openai.chat(...)` and `OpenAIClient.completionModel()` use Chat Completions. `api` overrides the default. |
| Decisions | `openai.decision(modelId)`, `decisionModel({ modelId })` | Native choice, score, and check; composed independent multi-label predicates. |
| Embeddings | `openai.embedding(modelId)`, `embeddingModel({ modelId })` | Batches inputs and restores provider results to input order. |
| Images | `openai.image(modelId)`, `imageGenerationModel({ modelId })` | Requires base64 image output; URL-only responses are rejected. |
| Speech | `openai.speech(modelId)`, `speechGenerationModel({ modelId })` | Returns bytes and a media type inferred from response format. |
| Transcription | `openai.transcription(modelId)`, `transcriptionModel({ modelId })` | Uploads request bytes with the supplied filename. |
| Model listing | `openai.listModels()`, `OpenAIClient.listModels()` | Normalizes provider model metadata. |

## Completion behavior

Both completion adapters normalize Anvia messages, documents, tools, structured output, reasoning, usage, and stream events. They expose model-aware context information for known IDs.

The adapters do not make every model support every request. Image input, reasoning controls, JSON schemas, and tool behavior remain model- and endpoint-dependent.

### Responses

`api: 'responses'` selects the Responses adapter. It is the default for the callable `openai` provider. It uses provider-native Responses events and reports `provider: 'openai'`.

### Chat Completions

`api: 'chat'` selects the Chat Completions adapter. It is the default for `OpenAIClient.completionModel()` and for `createOpenAICompatible()`. It reports `provider: 'openai'` at the model level, the same provider label as the Responses adapter. The adapter accepts no document input (`documentInput: false`); document parts require the Responses API. It preserves reasoning history used by compatible providers that return fields such as `reasoning_content`.

`gpt-6.3-astra` is a known model ID with a 1M context window and 128K output limit. Known `gpt-6*` IDs, including `gpt-6-astra`, `gpt-6.2-astra`, and `gpt-6.3-astra`, use reasoning-effort controls restricted to `low`, `medium`, `high`, `xhigh`, and `max` (default `medium`).

## Embedding guarantees

The embedding adapter defaults to batches of 1,024. It validates integer indices, rejects duplicates and out-of-range indices, validates numeric vectors, and returns one `Embedding` per input in original order.

Changing `dimensions` changes the stored vector shape. Rebuild an existing vector index before querying it with a different dimension.

## Media boundaries

- Image generation reads base64 output. It deliberately rejects URL-only OpenAI image responses.
- Speech returns the complete generated audio; it is not realtime voice or streaming audio.
- Transcription is a batch upload and returns normalized text; it is not a realtime transcription session.
- Video, image editing, realtime voice, batches, files, and fine-tuning are not Anvia model factories in this package. Use the underlying OpenAI client directly for native APIs outside the adapter surface.

## Failure behavior

Provider SDK errors propagate. Adapter validation also rejects malformed embedding indices, missing image data, and transcription responses without text. `listModels()` wraps listing failures in `ModelListingError` and preserves the provider and status code when available.

## Decision boundaries

The Decisions adapter supports mixed questions, up to 200 provider questions after multi-label
expansion, 2–255 choice options, and at most 10 rubric levels. Refused questions fail the whole
decision with `DecisionRefusalError`. See [OpenAI decisions](/packages/openai/decisions).
