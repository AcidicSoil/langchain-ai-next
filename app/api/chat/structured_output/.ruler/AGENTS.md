# AGENTS.md for `app/api/chat/structured_output`

## Hierarchical Policy
- Inherits from `.ruler/AGENTS.md`, `app/api/AGENTS.md`, and `app/api/chat/AGENTS.md`.
- Defines the structured-output chat endpoint that always returns a typed JSON object.

## Domain Vocabulary
- Structured output: JSON object conforming to a Zod-defined schema.
- Function calling model: `withStructuredOutput` variant of `ChatOpenAI`.

## Allowed Patterns
- `route.ts`:
  - Defines a prompt template to “extract the requested fields”.
  - Defines a Zod schema for `{ tone, entity, word_count, chat_response, final_punctuation? }`.
  - Uses `model.withStructuredOutput(schema, { name: "output_formatter" })` to enforce schema adherence.
  - Returns JSON responses matching the schema with HTTP 200 status.
- May adjust schema fields and descriptions but must keep the response JSON-only and schema-driven.

## Prohibited Patterns
- No streaming responses from this endpoint; responses are single JSON payloads.
- No embedding of UI concerns in the schema (e.g., CSS, component names).
- No acceptance of arbitrary schema definitions from the client.

## Boundaries
- Must not import React or any client module.
- May be consumed by any UI route, but the canonical UI is `app/structured_output`.
- Schema ownership is server-side; clients must treat the schema as fixed and adapt to it.
