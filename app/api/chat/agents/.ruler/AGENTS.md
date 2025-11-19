# AGENTS.md for `app/api/chat/agents`

## Hierarchical Policy
- Inherits from `.ruler/AGENTS.md`, `app/api/AGENTS.md`, and `app/api/chat/AGENTS.md`.
- Specializes the chat agent endpoint that uses tools (search, calculator) via LangGraph’s React agent.

## Domain Vocabulary
- React agent: `createReactAgent`-based LangGraph agent with tools.
- Tools: `SerpAPI`, `Calculator`, and any future tool objects.
- Intermediate steps: agent tool call traces and reasoning messages.

## Allowed Patterns
- `route.ts`:
  - Converts Vercel chat messages into LangChain message classes and back.
  - Configures `createReactAgent` with `ChatOpenAI`, tools, and a `SystemMessage` persona.
  - Streams only final model content in the basic mode; returns full message history when `show_intermediate_steps` is enabled.
- May read tool-specific environment variables (e.g., `SERPAPI_API_KEY`) and must keep them server-only.

## Prohibited Patterns
- No UI-specific formatting beyond plain text; intermediate steps must be representable as JSON or system messages.
- No tool invocation outside the agent; all external calls should go through the tools configured in `createReactAgent`.
- No client IP or user-agent based behavior in the agent logic.

## Boundaries
- May import tools from `@langchain/community` and `@langchain/openai` only.
- Must not import from `components/**`, `app/**`, or any `"use client"` module.
- The only supported client entrypoint is HTTP `POST /api/chat/agents`; UI code must not invoke the agent object directly.
