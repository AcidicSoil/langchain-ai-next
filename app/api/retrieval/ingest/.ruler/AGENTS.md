# AGENTS.md for `app/api/retrieval/ingest`

## Hierarchical Policy
- Inherits from `.ruler/AGENTS.md` and `app/api/retrieval/AGENTS.md`.
- Defines the single ingestion route that processes user-uploaded text into the vector store.

## Domain Vocabulary
- Input text: raw markdown or plain text to be indexed.
- Split documents: chunks produced by the text splitter.
- Vector store: Supabase table `documents` indexed for similarity search.

## Allowed Patterns
- `route.ts`:
  - Accepts JSON `{ text }`.
  - Rejects ingestion when `NEXT_PUBLIC_DEMO === "true"` with a clear error message.
  - Uses `RecursiveCharacterTextSplitter` with fixed `chunkSize` and `chunkOverlap`.
  - Writes embedded documents to Supabase via `SupabaseVectorStore.fromDocuments`.
  - Returns JSON `{ ok: true }` on success.
- May throw 500 with error details on failure.

## Prohibited Patterns
- No streaming responses; ingestion is a simple request/response.
- No access to chat messages or chat history.
- No reads from the vector store here; only writes.

## Boundaries
- Must use the same Supabase table and query function names as retrieval chat endpoints.
- Is the only supported ingestion path for `app/retrieval` and `app/retrieval_agents` UIs.
- Must not be imported by UI modules; accessed only via HTTP `POST /api/retrieval/ingest`.
