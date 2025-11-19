# AGENTS.md for `app/ai_sdk/tools`

## Hierarchical Policy
- Inherits from `.ruler/AGENTS.md` and `app/ai_sdk/AGENTS.md`.
- Defines the bounded context for the RSC tools and structured-output example.

## Domain Vocabulary
- Tool: a function-like capability described by Zod schema and exposed via OpenAI Tools-style calling.
- WSO: `withStructuredOutput` pattern for typed responses.
- Stream events: `streamEvents` mode for event-level streaming.

## Allowed Patterns
- `action.ts`:
  - Must be `"use server"` and own all LLM, Zod, and schema definitions.
  - May define Zod schemas, convert to JSON Schema via `zod-to-json-schema`, and build a `Runnable` chain.
  - May choose between `withStructuredOutput` and explicit tool binding based on the `options` parameter.
- `page.tsx`:
  - May call `executeTool` and use `readStreamableValue` to visualize event or stream payloads.
  - May expose toggles for WSO and streamEvents flags but must treat model behavior as opaque.

## Prohibited Patterns
- No Zod schema or chain definitions in `page.tsx`; all such definitions live in `action.ts`.
- No direct HTTP calls to LLM providers from `page.tsx`.
- No database or Supabase access from this subtree.

## Boundaries
- `action.ts` may import from `utils/**` and `data/**` but not from `components/**`.
- `page.tsx` may import from `components/ui` and other generic components only.
- Other routes must not depend on `executeTool` for core behavior; it remains a demo-only API.
