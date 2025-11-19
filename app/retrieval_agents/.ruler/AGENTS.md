# AGENTS.md for `app/retrieval_agents`

## Hierarchical Policy
- Inherits from `.ruler/AGENTS.md` and `app/AGENTS.md`.
- Provides the UI for the retrieval-augmented agent exposed at `/api/chat/retrieval_agents`.

## Domain Vocabulary
- Retrieval agent: agent that can call a retriever tool backed by the vector store.
- Intermediate steps: optional visibility of agent tool calls (when enabled in `ChatWindow`).

## Allowed Patterns
- `page.tsx`:
  - Renders `ChatWindow` with `endpoint="api/chat/retrieval_agents"`.
  - Enables ingestion form and intermediate steps toggle.
  - Uses `GuideInfoBox` to describe agent behavior and prerequisites.
- May show example prompts but must remain independent of specific backend schema details.

## Prohibited Patterns
- No direct Supabase or retriever usage in the UI.
- No LangChain or LM Studio imports.
- No imports from `app/api/**`.

## Boundaries
- May import components from `components/**` and helpers from `utils/**`, `data/**`.
- Must not depend on internal representations of retriever tools; it only knows about the HTTP endpoint and response format.
