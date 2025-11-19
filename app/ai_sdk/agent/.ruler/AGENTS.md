# AGENTS.md for `app/ai_sdk/agent`

## Hierarchical Policy
- Inherits from `.ruler/AGENTS.md` and `app/ai_sdk/AGENTS.md`.
- Defines the bounded context for the RSC agent streaming example.

## Domain Vocabulary
- Agent executor: LangChain `AgentExecutor` created with tools and a pulled prompt.
- Stream events: LangChain `streamEvents` API emitting structured events for each step.

## Allowed Patterns
- `action.ts` (server action):
  - Must be marked `"use server"` and run only on the server.
  - May import `ChatOpenAI`, tools like `TavilySearchResults`, `AgentExecutor`, `createToolCallingAgent`, and Vercel AI SDK `createStreamableValue`.
  - May iterate `streamEvents` and push JSON-serializable event objects into the stream.
- `page.tsx` (client component):
  - May import and call `runAgent`, then use `readStreamableValue` to consume results.
  - May accumulate events in React state for debugging or visualization.

## Prohibited Patterns
- No imports of `@langchain/*` or LM Studio SDK from `page.tsx`.
- No direct use of Tavily or other external tools on the client.
- No sharing of `runAgent` outside this subtree; production UIs should use `/api` routes instead.

## Boundaries
- `action.ts` may import from `utils/**` and `data/**` but not from `components/**` or `app/**`.
- `page.tsx` may import from `components/ui` and other generic components but not from `app/api/**`.
- LLM provider configuration (models, temperature, tools) must be encapsulated in `action.ts`.
