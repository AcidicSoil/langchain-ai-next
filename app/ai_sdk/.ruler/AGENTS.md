# AGENTS.md for `app/ai_sdk`

## Hierarchical Policy
- Inherits from `.ruler/AGENTS.md` and `app/AGENTS.md`.
- Specializes rules for React Server Component (RSC) examples that use the Vercel AI SDK and LangChain via server actions.

## Domain Vocabulary
- RSC agent example: `ai_sdk/agent` demonstrating `streamEvents` from a LangChain agent.
- RSC tools example: `ai_sdk/tools` demonstrating tool-calling and structured output streaming.
- Server action: `"use server"` function invoked from a client component to run chains.

## Allowed Patterns
- `page.tsx` in `ai_sdk` may:
  - Link to `/ai_sdk/agent` and `/ai_sdk/tools`.
  - Explain behavior using `GuideInfoBox` and standard UI components.
- Sub-routes (`agent`, `tools`) may:
  - Use server actions in their local `action.ts` files to invoke LangChain and stream results.
  - Use `readStreamableValue` from `ai/rsc` to consume streams client-side.
- All LLM logic for these examples must be contained in server action files (`agent/action.ts`, `tools/action.ts`).

## Prohibited Patterns
- No direct `@langchain/*` or LM Studio SDK imports in `page.tsx` files under `app/ai_sdk/**`.
- No direct HTTP calls to model endpoints from client components; all interactions go through server actions.
- No usage of `/api/chat/**` endpoints inside this subtree; RSC examples are self-contained.

## Boundaries
- `app/ai_sdk/**` may import from `components/**`, `data/**`, and `utils/**`.
- `app/ai_sdk/agent/action.ts` and `app/ai_sdk/tools/action.ts` may import LangChain, Vercel AI SDK, and (optionally) LM Studio SDK, but must not be marked `"use client"`.
- No module outside `app/ai_sdk/**` may import these server actions for production flows; they are demo-only.
