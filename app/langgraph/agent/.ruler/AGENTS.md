# AGENTS.md for `app/langgraph/agent`

## Hierarchical Policy
- Inherits from `.ruler/AGENTS.md`.
- Represents a server-only graph definition used by a separate LangGraph server process.

## Domain Vocabulary
- StateGraph: LangGraph state machine composed with `addNode` and `addEdge`.
- MessagesAnnotation: schema describing message history.
- Graph: compiled LangGraph graph exported for external servers.

## Allowed Patterns
- `agent.ts`:
  - Uses `ChatOpenAI` with a fixed model and temperature.
  - Defines a `StateGraph` that accepts messages and timestamp in the state.
  - Adds an `agent` node that calls the LLM with a pirate persona and returns new messages plus a timestamp.
  - Exports the compiled `graph` object.
- `langgraph.json`:
  - Describes how the graph is exposed to the LangGraph server and references `.env`.

## Prohibited Patterns
- No imports from `react`, `next/*`, or any client-side libraries.
- No use of browser-specific APIs.
- No direct coupling to `app/langgraph/page.tsx`; the coupling is via the LangGraph server and `assistantId`/API URL only.

## Boundaries
- Must not be imported from client or Next.js route files.
- May import only server-safe dependencies (LangChain, LangGraph, OpenAI).
- Acts as a pure configuration and graph-definition module for external execution.
