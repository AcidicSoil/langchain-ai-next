# AGENTS.md for `app/api/chat/retrieval`

## Hierarchical Policy
- Inherits from `.ruler/AGENTS.md`, `app/api/AGENTS.md`, and `app/api/chat/AGENTS.md`.
- Owns the retrieval-augmented chat endpoint backed by Supabase vector store.

## Domain Vocabulary
- Standalone question chain: LangChain sequence that rewrites follow-up questions.
- Retriever: Supabase-backed vector store retriever.
- Context documents: chunks returned from the vector store for answer synthesis.

## Allowed Patterns
- `route.ts`:
  - Uses Supabase client and `SupabaseVectorStore` with `OpenAIEmbeddings`.
  - Defines a condense-question chain and an answer chain with prompts and `RunnableSequence`.
  - Streams the answer via `StreamingTextResponse` using `BytesOutputParser`.
  - Attaches serialized source metadata in custom headers (e.g., `x-sources`).
- May read Supabase URL and service role key from environment variables, used server-side only.

## Prohibited Patterns
- No embedding or ingestion logic here; document ingestion is handled exclusively by `app/api/retrieval/ingest`.
- No direct streaming of raw documents to the client; only answer text and summarized source metadata.
- No client-controlled overrides for vector store parameters (table name, query function).

## Boundaries
- May import from `data/**` and `utils/**` for prompts and helpers.
- Must not import React or any client-side modules.
- Is the only chat endpoint allowed to query the Supabase vector store directly.
