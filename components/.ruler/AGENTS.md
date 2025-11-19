# AGENTS.md for `components`

## Hierarchical Policy
- Inherits from `.ruler/AGENTS.md` and root `AGENTS.md`.
- Owns shared UI components used across `app/**` routes.

## Domain Vocabulary
- Chat shell: components like `ChatWindow`, `ChatMessageBubble`, `IntermediateStep`.
- Layout primitives: `Navbar`, dialogs, forms, and utility UI elements.
- Guide components: informational boxes for feature introductions.

## Allowed Patterns
- Components may:
  - Be client or server components depending on `"use client"` pragma.
  - Use Next.js and React hooks for UI behavior.
  - Accept endpoint URLs, flags, and configuration props and forward them to fetch or Vercel AI SDK client helpers.
  - Define presentational logic for chat streaming, messages, and intermediate steps.
- `ChatWindow` is allowed to:
  - Call `/api` endpoints via fetch or Vercel AI SDK.
  - Handle streaming of responses and render them as messages.

## Prohibited Patterns
- No imports of LangChain or LM Studio SDK; model orchestration stays in `app/api/**`.
- No direct Supabase or database access.
- No reading of secret environment variables.
- No imports from `app/**` or `app/api/**`.

## Boundaries
- May import from `components/ui`, `components/guide`, `data/**`, and `utils/**`.
- Must be importable from `app/**` without creating cycles.
- Serves as the only location for chat UI primitives; routes must not duplicate this logic.
