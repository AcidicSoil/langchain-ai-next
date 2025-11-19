# AGENTS.md for `app/api/chat/retrieval_agents`

## Hierarchical Policy
- Inherits from `.ruler/AGENTS.md`, `app/api/AGENTS.md`, and `app/api/chat/AGENTS.md`.
- Specializes an agent that has a retriever tool backed by Supabase.

## Domain Vocabulary
- Retriever tool: `createRetrieverTool` wrapping a Supabase retriever.
- Meta-questions: questions about the ongoing conversation or knowledge base.

## Allowed Patterns
- `route.ts`:
  - Creates a Supabase-backed `SupabaseVectorStore` and retriever.
  - Wraps the retriever in a tool named `search_latest_knowledge`.
  - Configures `createReactAgent` with the tool and a robot persona.
  - Streams only final content in simple mode; returns full messages when `show_intermediate_steps` is requested.
- May use `OpenAIEmbeddings` only on the server.

## Prohibited Patterns
- No direct Supabase queries outside the retriever tool; all retrieval goes through the LangChain retriever abstraction.
- No UI-specific formatting or assumptions beyond plain text.
- No environment variable reads on the client; all configuration is server-only.

## Boundaries
- Shares Supabase configuration patterns with `app/api/chat/retrieval` and `app/api/retrieval/ingest` but must not duplicate ingestion logic.
- Must not import from `components/**` or `app/**`.
- The only client entrypoint is `POST /api/chat/retrieval_agents`.
