# AGENTS.md for `app/langgraph`

## Hierarchical Policy
- Inherits from `.ruler/AGENTS.md` and `app/AGENTS.md`.
- Defines the client-facing LangGraph example that connects to an external LangGraph server.

## Domain Vocabulary
- Thread: conversation instance tracked by the LangGraph server.
- Branch: alternate path through the graph’s state.
- Checkpoint: saved graph state for regeneration or editing.

## Allowed Patterns
- `page.tsx`:
  - Is a client component (`"use client"`).
  - Uses `useStream` from `@langchain/langgraph-sdk/react` with a configured `assistantId` and `apiUrl`.
  - Renders messages, allows editing and regeneration via LangGraph API calls.
  - Displays thread metadata (timestamp, threadId, branches) and uses UI components for chat layout.
- May use `GuideInfoBox` as an empty state to explain the feature.

## Prohibited Patterns
- No direct import of `app/langgraph/agent/agent.ts` or other server-side graph definitions; this page treats the LangGraph server as an external API.
- No environment secrets read from the client; `apiUrl` must be a safe, public URL or local dev URL.
- No local instantiation of LangGraph graphs in the browser.

## Boundaries
- May import from `components/**` and `utils/**` but not from `app/api/**`.
- All LangGraph execution happens outside the Next.js process, configured via `langgraph.json` in the `agent` subdirectory or external deployment.
