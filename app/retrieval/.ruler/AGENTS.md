# AGENTS.md for `app/retrieval`

## Hierarchical Policy
- Inherits from `.ruler/AGENTS.md` and `app/AGENTS.md`.
- Provides the UI for retrieval-augmented QA using the `/api/chat/retrieval` endpoint plus ingestion.

## Domain Vocabulary
- Upload form: UI element that posts text to `/api/retrieval/ingest`.
- Retrieval chat: conversation augmented with embedded documents.

## Allowed Patterns
- `page.tsx`:
  - Renders `ChatWindow` wired to `endpoint="api/chat/retrieval"`.
  - Enables ingestion via `showIngestForm={true}` and uses `UploadDocumentsForm` component.
  - Uses `GuideInfoBox` to explain the two-step chain.
- May display example queries but must not hard-code any server secrets.

## Prohibited Patterns
- No direct Supabase client or embedding calls from the UI.
- No LangChain imports; all chain logic is owned by `app/api/chat/retrieval` and `app/api/retrieval/ingest`.
- No non-HTTP coupling to ingestion or retrieval logic.

## Boundaries
- May import `ChatWindow`, `UploadDocumentsForm`, and `GuideInfoBox` from `components/**`, plus helpers from `utils/**` and `data/**`.
- Must not import from `app/api/**`.
- Serves as the only UX for retrieval chat; other UIs should reuse `ChatWindow` but not reimplement flow.
