# Package catalog

All packages below are maintained in the Anvia monorepo, except the [Channels](#channels) packages, which live in the separate Anvia Channels workspace. “First-party” describes ownership, not API stability; consult each package's compatibility notes and changelog before upgrading.

## Core runtime

| Package | Purpose | Reference |
| --- | --- | --- |
| `@anvia/core` | Agent, model, tool, memory, pipeline, evaluation, and streaming primitives | [Open](/packages/core) |
| `@anvia/client` | Framework-neutral protocol v3, transports, UI messages, interactions, and stream state | [Open](/packages/client) |
| `@anvia/durable` | Experimental durable agent execution on SQLite, Postgres, Drizzle, or Prisma: checkpoints, restart recovery, shared workers, approvals, task graphs, and owned subagents | [Open](/packages/durable) |
| `@anvia/extensions` | Pre-1.0 ready-made toolkits (web search and crawl, fetch, Exa, Tavily, arXiv, Wikipedia, YouTube, weather, filesystem, shell, git, HTTP, email, SQL, sandboxed code, code mode, reasoning, user questions, todo, scratchpad, date and time, math, market data, charts and tables), tool wrappers, guardrails, middleware, and lifecycle hooks | [Open](/packages/extensions) |
| `@anvia/rsi` | Pre-1.0 eval-gated self-improvement for a production agent harness: bounded evolvable configuration, run and feedback capture, eval and trace-replay gating, canary rollout with rollback, per-tenant scopes, and SQL stores | [Open](/packages/rsi) |
| `@anvia/mcp` | MCP SDK v2 clients, transports, discovery, result mapping, and connection ownership | [Open](/packages/mcp) |
| `@anvia/server` | Server-side event stream and UI transport helpers | [Open](/packages/server) |
| `@anvia/react` | React state hooks and strictly headless chat and completion primitives over `@anvia/client` transports | [Open](/packages/react) |
| `@anvia/cli` | Agent Skills for coding agents, editable shadcn/Tailwind application components, and session-memory setup | [Open](/packages/cli) |

## Model providers

| Package | Integration | Reference |
| --- | --- | --- |
| `@anvia/openai` | OpenAI and compatible APIs | [Open](/packages/openai) |
| `@anvia/azure` | Azure OpenAI and Azure AI Foundry with API-key or Microsoft Entra auth and Azure Responses stream normalization | [Open](/packages/azure) |
| `@anvia/anthropic` | Anthropic Claude | [Open](/packages/anthropic) |
| `@anvia/gemini` | Google Gemini | [Open](/packages/gemini) |
| `@anvia/mistral` | Mistral AI | [Open](/packages/mistral) |
| `@anvia/grok` | xAI Grok | [Open](/packages/grok) |
| `@anvia/jev` | Jev typed-decision adapter on TypeSafe's SDK: choice, multi-label, score, and boolean-probability decisions | [Open](/packages/jev) |

## Embeddings

| Package | Integration | Reference |
| --- | --- | --- |
| `@anvia/transformers` | Local Transformers.js embeddings | [Open](/packages/transformers) |

## Memory

| Package | Backend | Reference |
| --- | --- | --- |
| `@anvia/memory-sqlite` | SQLite | [Open](/packages/memory-sqlite) |
| `@anvia/memory-postgres` | PostgreSQL | [Open](/packages/memory-postgres) |
| `@anvia/memory-drizzle` | Drizzle ORM | [Open](/packages/memory-drizzle) |
| `@anvia/memory-prisma` | Prisma ORM | [Open](/packages/memory-prisma) |

## Vector stores

| Package | Backend | Reference |
| --- | --- | --- |
| `@anvia/chroma` | ChromaDB | [Open](/packages/chroma) |
| `@anvia/lancedb` | LanceDB | [Open](/packages/lancedb) |
| `@anvia/milvus` | Milvus | [Open](/packages/milvus) |
| `@anvia/pgvector` | PostgreSQL with pgvector | [Open](/packages/pgvector) |
| `@anvia/pinecone` | Pinecone | [Open](/packages/pinecone) |
| `@anvia/qdrant` | Qdrant | [Open](/packages/qdrant) |
| `@anvia/redis` | Redis vector search | [Open](/packages/redis) |
| `@anvia/weaviate` | Weaviate | [Open](/packages/weaviate) |

## Knowledge graphs

| Package | Backend | Reference |
| --- | --- | --- |
| `@anvia/graph` | Provider-neutral schemas, ingestion, retrieval tools, and exploration contracts | [Open](/packages/graph) |
| `@anvia/neo4j` | Neo4j 2026.01+ GraphRAG adapter | [Open](/packages/neo4j) |
| `@anvia/memgraph` | Memgraph 3.6+ GraphRAG adapter | [Open](/packages/memgraph) |

## Observability

| Package | Purpose | Reference |
| --- | --- | --- |
| `@anvia/logger` | Structured console and Pino logging | [Open](/packages/logger) |
| `@anvia/otel` | OpenTelemetry traces and evaluation logs | [Open](/packages/otel) |
| `@anvia/lens` | Native Lens tracing, evaluations, datasets, and prompt retrieval | [Open](/packages/lens) |
| `@anvia/langfuse` | Langfuse tracing, scoring, datasets, experiments, and prompts | [Open](/packages/langfuse) |

## Development tools

| Package | Purpose | Reference |
| --- | --- | --- |
| `@anvia/studio` | Local UI and HTTP runtime for agents and pipelines | [Open](/packages/studio) |
| `@anvia/sandbox` | Docker and remote sandboxes, terminals, tunnels, desktops, and agent tools | [Open](/packages/sandbox) |

## Channels

Pre-1.0 packages from the separate Anvia Channels workspace. They require Node.js 24 or later and are documented under [Channels](/channels/).

| Package | Purpose | Reference |
| --- | --- | --- |
| `@anvia/channel` | Platform-neutral addresses, events, messages, splitting, validation, and outbound pacing | [Open](/channels/channel) |
| `@anvia/channel-agent` | Run an Anvia agent behind any channel adapter (peer: `@anvia/core` `^1.21.0`) | [Open](/channels/channel-agent) |
| `@anvia/discord` | Discord Gateway input and REST delivery | [Open](/channels/discord) |
| `@anvia/slack` | Slack Socket Mode input and Web API delivery | [Open](/channels/slack) |
| `@anvia/telegram` | Telegram long polling, webhooks, and Bot API delivery | [Open](/channels/telegram) |
