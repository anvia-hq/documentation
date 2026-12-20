# Capabilities

`@anvia/grok` combines OpenAI-compatible completion adapters with xAI-specific tools and media endpoints.

| Capability | Support |
| --- | --- |
| Responses completion and streaming | Yes. The default for `grok(...)`; select with `api: 'responses'` on `GrokClient` |
| Chat Completions and streaming | Yes. The default for `GrokClient.completionModel()`; select with `grok.chat(...)` |
| Local Anvia tools | Yes |
| xAI provider tools | Responses only |
| Image generation | Yes |
| Batch text-to-speech | Yes |
| Batch transcription | Yes |
| Model listing | Yes |
| Embeddings | Not implemented |
| Video, realtime voice, streaming speech | Not implemented |

## Completion adapters

Every completion model is bound to one of two APIs, Responses or Chat Completions, and the default depends on how the model is created. Models from the callable provider (`grok(...)`, `createGrok()(...)`, `grok.responses(...)`) use the Responses API unless the options set `api: 'chat'`. Models from `GrokClient.completionModel(...)` default to Chat Completions. The handle created for Responses delegates normalized Responses behavior to the OpenAI adapter and adds Grok provider-tool and source normalization. The Chat Completions handle does not accept provider-executed tools; use the Responses API when a workflow needs Grok provider tools.

Known Grok IDs expose context limits. Provider-specific request fields can pass through completion `providerOptions`.

## Provider tools

Web search, X search, code interpreter, file search, and remote MCP return Anvia `ProviderTool` values. They are sent to xAI and never executed by Anvia's local tool runtime. Local tools and provider tools can coexist in one agent.

## Images

The image adapter accepts known image model IDs `grok-imagine-image`, `grok-imagine-image-2.0`, and `grok-imagine-image-quality` as well as custom strings. It requests base64 by default and also accepts provider URL output when `fetch` is available. Width and height map to supported xAI ratios; unknown ratios become `auto`. The computed ratio is applied after `providerOptions` are spread, so it overrides an explicit `providerOptions.aspect_ratio`.

## Speech

Text-to-speech calls `/tts` and accepts binary or JSON/base64 output. The current adapter rejects any speed other than `1` because xAI does not expose speed control through this path.

Transcription calls `/stt` with multipart audio and returns normalized text. Both operations require `fetch` and a usable API key.

## Unsupported surfaces

The package does not expose image editing, video generation, realtime voice, streaming speech, file/collection management, batches, stored completions, compaction, or native telemetry APIs. Call a provider API directly when no Anvia contract exists.
