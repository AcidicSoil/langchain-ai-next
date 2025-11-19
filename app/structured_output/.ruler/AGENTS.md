# AGENTS.md for `app/structured_output`

## Hierarchical Policy
- Inherits from `.ruler/AGENTS.md` and `app/AGENTS.md`.
- Provides the UI for the structured-output chat endpoint at `/api/chat/structured_output`.

## Domain Vocabulary
- Structured response: JSON payload with fixed fields returned by the server.
- Visualization: representation of the JSON in a user-readable way.

## Allowed Patterns
- `page.tsx`:
  - Renders `ChatWindow` with `endpoint="api/chat/structured_output"`.
  - Uses `GuideInfoBox` to describe schema fields (`tone`, `word_count`, `entity`, etc.).
  - Treats the server as the single source of truth for schema; front-end rendering adapts to returned JSON.
- May format JSON in a human-friendly way (pretty-print, highlighting).

## Prohibited Patterns
- No client-driven schema changes; UI cannot extend or shrink the schema.
- No LangChain or Zod imports in the UI.
- No imports from `app/api/**`.

## Boundaries
- May import from `components/**`, `data/**`, and `utils/**`.
- Must handle server errors gracefully, treating non-200 responses as failures to parse structured output.
