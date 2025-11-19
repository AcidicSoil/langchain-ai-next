# AGENTS.md for `app/api/retrieval`

## Hierarchical Policy
- Inherits from `.ruler/AGENTS.md` and `app/api/AGENTS.md`.
- Owns endpoints for ingestion into the retrieval vector store.

## Domain Vocabulary
- Ingestion: process of splitting raw text and embedding chunks into Supabase.
- Chunking: splitting input into fixed-size segments with overlap.
- Demo mode: configuration disabling ingestion for hosted demos.

## Allowed Patterns
- May define `ingest` endpoints that:
  - Accept text payloads as JSON.
  - Split text using `RecursiveCharacterTextSplitter`.
  - Embed and store documents with `SupabaseVectorStore` and `OpenAIEmbeddings`.
- May guard ingestion with environment flags (e.g., `NEXT_PUBLIC_DEMO === "true"`).

## Prohibited Patterns
- No chat or answer generation here; this directory is for ingestion, not question answering.
- No UI coupling or assumptions about client layout.
- No ingestion in demo mode; must return a 403-style error when disabled.

## Boundaries
- `app/api/retrieval/ingest` is the canonical ingestion endpoint for retrieval chat flows.
- Other endpoints must not implement embedding logic; they should rely on documents stored by this ingestion endpoint.
- Must not import from `components/**` or `app/**`.
