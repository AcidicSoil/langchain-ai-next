# AGENTS.md for `app`

## Hierarchical Policy
- Inherits system-wide conventions and boundaries from `.ruler/AGENTS.md` and root `AGENTS.md`.
- Specializes how Next.js App Router pages and layouts orchestrate chat, agents, retrieval, and LangGraph features.
- Child `AGENTS.md` under `app/**` refine feature-specific rules for each route subtree.

## Domain Vocabulary
- Page: `page.tsx` exported as a React Server Component entry for a route.
- Layout: `layout.tsx` providing shared navigation, theme, and structure.
- Feature route: a folder under `app/` (`agents`, `retrieval`, `structured_output`, `ai_sdk`, `langgraph`, etc.) with its own `page.tsx`.
- Empty state: informational UI explaining a feature before any chat occurs.

## Allowed Patterns
- Pages may:
  - Import shared UI from `components/**`, static text from `data/**`, and helpers from `utils/**`.
  - Configure chat-like experiences by rendering `ChatWindow` and wiring it to specific `/api` endpoints.
  - Use `"use client"` only where hooks and interactive client behavior are required; otherwise prefer server components.
- Layouts may:
  - Define navigation, meta tags, and global providers (e.g., `<NuqsAdapter>`, `<Toaster>`).
  - Import icons, fonts, and small SVG components, but not LangChain or LM Studio SDK.
- Pages can pass endpoint paths and static prompts into components but must not import `app/api/**` modules directly.

## Prohibited Patterns
- No imports of `@langchain/*`, LM Studio SDK, Supabase, or other server-only libraries from any module that uses `"use client"`.
- No direct database access from `app/**`.
- No inline LLM prompts or chain definitions tightly coupled to JSX; prompts belong in route handlers or server-only modules.
- No imports from `app/api/**`; pages interact with APIs via HTTP fetch or components that encapsulate the client behavior.

## Boundaries
- `app/**` may import from `components/**`, `data/**`, and `utils/**` only.
- Child routes:
  - `app/agents` binds to `api/chat/agents`.
  - `app/retrieval` binds to `api/chat/retrieval` and `api/retrieval/ingest`.
  - `app/retrieval_agents` binds to `api/chat/retrieval_agents`.
  - `app/structured_output` binds to `api/chat/structured_output`.
  - `app/ai_sdk/**` binds to server actions in its subtree and not directly to `/api` routes.
  - `app/langgraph` binds to an external LangGraph server; it must not import `app/langgraph/agent`.
- No module under `app/**` may re-export or wrap `app/api/**` route handlers directly.
