# Capabilities

`@anvia/anthropic` is a focused completion provider.

| Capability | Support |
| --- | --- |
| Text completion | Yes |
| Streaming | Yes |
| Tools and tool results | Yes |
| Structured output | Tool input schemas only |
| Image message content | Yes, for models that accept it |
| Document input | Image and PDF files only |
| Reasoning content and usage | Normalized when returned |
| Normalized `temperature` | Rejected with a capability error (1.4.2+) |
| Forced tool choice (`toolChoice: 'required'` or a named tool) | Rejected with a capability error for `claude-opus-5-5`, `claude-sonnet-5-5`, `claude-haiku-5-5`, `claude-fable-5-1`/`5-2`, and `claude-mythos-5-1`/`5-2` (1.4.3+); other models accept it |
| Model listing | Anthropic API only, through `anthropic.listModels()` and `AnthropicClient` |
| Vertex AI | `createAnthropicVertex` and `AnthropicVertexClient` |
| Embeddings | Not implemented |
| Image/audio generation or transcription | Not implemented |

## Completion behavior

The completion handles returned by `anthropic(...)`, `createAnthropic(...)`, `createAnthropicVertex(...)`, `AnthropicClient`, and `AnthropicVertexClient` map Anvia history, documents, tools, tool choice, multimodal message parts, usage, and streaming events to Anthropic Messages.
Document input is limited to image and PDF files; other file media types are rejected. Image and file parts are supported in user messages and tool results but rejected in assistant history.

Known Claude IDs expose model-aware context information. Custom model strings remain accepted for compatible services, but no context metadata is inferred for unknown IDs.

## Tools and structured output

Tools become Anthropic tool definitions and tool results return as provider content blocks. Schema validation protects the application from malformed arguments; it does not authorize the request or make the tool idempotent.
Structured output is reachable only through tool input schemas; a request-level output schema is rejected with a capability error.
The model also declares `temperature: false`, so a request or Agent that sets `temperature` is rejected the same way before the provider call.

Provider and model restrictions still apply. Test forced tool choice, parallel calls, image content, and reasoning controls with the exact deployment target.

## Unsupported surfaces

The package does not adapt Anthropic administration, batches, files, prompt caching administration, or other native non-completion endpoints into Anvia contracts. It also does not provide embedding or media model factories. Use the underlying official client directly when those provider-native APIs are required.

## Failure behavior

SDK and provider errors propagate from completion calls and streams. The adapter rejects malformed response shapes rather than manufacturing missing content. Model-listing errors from `anthropic.listModels()` and `AnthropicClient` are wrapped in `ModelListingError`; the Vertex provider and client do not offer model listing.
