# AGENTS.md for `app/agents`

## Hierarchical Policy
- Inherits from `.ruler/AGENTS.md` and `app/AGENTS.md`.
- Defines the bounded context for the “Agents” chat UI that talks to the tool-calling agent endpoint.

## Domain Vocabulary
- Agent chat: conversation with an agent that can call tools (search, calculator).
- Intermediate steps: optional display of agent reasoning or tool calls.

## Allowed Patterns
- `page.tsx` may:
  - Render `ChatWindow` configured with `endpoint="api/chat/agents"`.
  - Provide an info card via `GuideInfoBox` to explain agent capabilities.
  - Enable an “intermediate steps” toggle that maps to the `show_intermediate_steps` flag sent to the API.
- May import `ChatWindow`, `GuideInfoBox`, and other UI from `components/**`.

## Prohibited Patterns
- No imports of `@langchain/*`, LM Studio SDK, or SerpAPI directly; all tool usage lives in the `/api/chat/agents` route handler.
- No direct HTTP calls to LLM providers; only calls to `/api/chat/agents`.
- No database access or Supabase client usage.

## Boundaries
- May import from `components/**`, `data/**`, `utils/**`.
- Must not import from `app/api/**` or any other route handler modules.
- All agent-specific model, tool, and prompt configuration is owned by `app/api/chat/agents`.
