# AGENTS.md for `app/api`

## Hierarchical Policy
- Inherits from `.ruler/AGENTS.md` and root `AGENTS.md`.
- Owns all HTTP endpoints, including chat, retrieval, agents, structured output, and ingestion.
- Child `AGENTS.md` files under `app/api/**` define endpoint-specific constraints.

## Domain Vocabulary
- Route handler: `route.ts` exporting HTTP verb functions (e.g., `POST`).
- Chat endpoint: route that accepts `messages` and streams or returns LLM responses.
- Retrieval endpoint: route that uses vector stores (Supabase) to fetch context.
- Ingestion endpoint: route that embeds documents and writes them to a vector store.

## Allowed Patterns
- Route handlers may:
  - Import LangChain (`ChatOpenAI`, `PromptTemplate`, `RunnableSequence`, tools, vector stores).
  - Import LM Studio SDK clients when a local model is used, provided runtime is Node (not Edge).
  - Use Vercel AI SDK (`StreamingTextResponse`) to stream bytes or text.
  - Read secrets and connection strings from environment variables.
- Shared helper functions may be placed in pure modules within `app/api/**` and imported by multiple handlers.

## Prohibited Patterns
- No React imports, hooks, or JSX in any `app/api/**` module.
- No `"use client"` directives anywhere under `app/api/**`.
- No imports from `components/**` or `app/**`.
- No direct writes to browser cookies or headers outside the standard Next.js response APIs.

## Boundaries
- `app/api/**` may import from `data/**` and `utils/**`, and from internal modules under `app/api/**`.
- No imports from `app/api/**` into UI code; UI must interact via HTTP or server actions only.
- LangChain and LM Studio SDK usage must remain inside this directory (or server-only equivalents) and must not leak into the client bundles.
