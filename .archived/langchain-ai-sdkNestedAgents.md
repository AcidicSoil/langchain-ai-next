## You asked:

src.md

File

tech-stack: langchain, next.js, vercel, lm-studio sdk

---

## ChatGPT Replied:

Thought for 3m 23s

    .ruler/AGENTS.md
    AGENTS.md
    app/AGENTS.md
    app/agents/AGENTS.md
    app/ai_sdk/AGENTS.md
    app/ai_sdk/agent/AGENTS.md
    app/ai_sdk/tools/AGENTS.md
    app/api/AGENTS.md
    app/api/chat/AGENTS.md
    app/api/chat/agents/AGENTS.md
    app/api/chat/retrieval/AGENTS.md
    app/api/chat/retrieval_agents/AGENTS.md
    app/api/chat/structured_output/AGENTS.md
    app/api/retrieval/AGENTS.md
    app/api/retrieval/ingest/AGENTS.md
    app/langgraph/AGENTS.md
    app/langgraph/agent/AGENTS.md
    app/retrieval/AGENTS.md
    app/retrieval_agents/AGENTS.md
    app/structured_output/AGENTS.md
    codefetch/AGENTS.md
    components/AGENTS.md
    components/guide/AGENTS.md
    components/ui/AGENTS.md
    data/AGENTS.md
    public/AGENTS.md
    public/images/AGENTS.md
    utils/AGENTS.md
    

    # path: .ruler/AGENTS.md
    
    # AGENTS.md for `.ruler`
    
    ## Hierarchical Policy
    - Acts as the global source-of-truth for architecture, layering, and LLM usage.
    - Every other `AGENTS.md` must explicitly inherit from this file and may only narrow or refine rules, never weaken them.
    - Rules apply to all runtime code (Next.js, LangChain, Vercel AI SDK, LM Studio SDK) unless a child directory is marked docs-only or assets-only.
    - Assumes deployment on Vercel using Next.js App Router with server components, LangChain orchestration, and optional LM Studio SDK for local models.
    
    ## Domain Vocabulary
    - UI route: `page.tsx` / `layout.tsx` under `app/**`, primarily React Server Components.
    - Route handler: `route.ts` under `app/api/**` exporting HTTP verb functions.
    - Server action: `"use server"` function callable from components or RSC flows.
    - LLM chain: LangChain or LM Studio SDK pipeline that wraps a model and tools.
    - Streaming response: incremental output via Vercel AI SDK or native web streams.
    
    ## Allowed Patterns
    - UI routes in `app/**` orchestrate layout, local UI state, and calls into `/api` routes or server actions; they do not contain long-running business logic or direct LLM calls.
    - Route handlers in `app/api/**` own LLM orchestration and retrieval: they configure LangChain, choose models (OpenAI, LM Studio, etc.), and map errors to HTTP responses.
    - Only server-only code (`app/api/**`, `"use server"` actions, or future `src/server/**`) may import:
      - `@langchain/*`, `@langchain-community/*`
      - LM Studio SDK clients
      - Vercel AI SDK server primitives (`StreamingTextResponse`, `createStreamableValue`, etc.)
      - Supabase or other database/vector-store clients.
    - React components under `app/**` and `components/**` may:
      - Import shared UI (`components/**`), pure utilities (`utils/**`), and static data (`data/**`).
      - Use client-side Vercel AI SDK helpers to consume streams produced by `/api` routes.
    - Secrets are read only in server-only code and must not be exposed via `NEXT_PUBLIC_*` or serialized into props.
    
    ## Prohibited Patterns
    - No direct HTTP calls to OpenAI, LM Studio, or other LLM endpoints from browser code; all LLM access goes through `app/api/**` or server actions.
    - No imports of LangChain, LM Studio SDK, Node-only modules (`fs`, `crypto`, etc.) from files that contain `"use client"`.
    - No React hooks (`useState`, `useEffect`, etc.) or JSX in `app/api/**` or any module whose primary role is a route handler.
    - No circular dependencies between top-level domains: `app/**` may not import from `app/api/**`; `components/**` may not import from `app/**`.
    - No prompt or schema definitions embedded inside React components; define them in server-only or shared pure modules imported by route handlers.
    - No dynamic imports whose target is determined by user-provided strings for model or tool selection.
    
    ## Boundaries
    - Layers (top → bottom):
      - UI: `app/**`, `components/**`
      - Application/API: `app/api/**`, server actions
      - Shared: `data/**`, `utils/**`
      - Assets/docs: `public/**`, `codefetch/**`
    - Allowed import directions:
      - `app/**` → `components/**`, `data/**`, `utils/**`
      - `components/**` → `components/**`, `data/**`, `utils/**`
      - `app/api/**` → `data/**`, `utils/**`
      - `data/**`, `utils/**` → must not import from `app/**`, `app/api/**`, or `components/**`.
    - LM Studio SDK usage is restricted to server-only modules under `app/api/**` or future `src/server/**`, and must never be imported into files marked `"use client"`.
    - Each directory-level `AGENTS.md` must restate inheritance from this file and define its local bounded context, allowed patterns, and boundaries.
    

    # path: AGENTS.md
    
    # AGENTS.md for project root
    
    ## Hierarchical Policy
    - Inherits global architecture and layering rules from `.ruler/AGENTS.md`.
    - Defines responsibilities of top-level directories for this LangChain + Next.js + Vercel + LM Studio project.
    - Child `AGENTS.md` files in subdirectories may specialize behavior but must respect global layering and LLM usage rules.
    
    ## Domain Vocabulary
    - App shell: Next.js App Router tree under `app/`.
    - API surface: HTTP endpoints under `app/api/**`.
    - Shared UI: React components under `components/**`.
    - Shared data: static configuration and text under `data/**`.
    - Utilities: pure functions under `utils/**`.
    - Assets: static files under `public/**`.
    - Tooling/docs: developer-only helpers under `codefetch/**`.
    
    ## Allowed Patterns
    - `app/` owns UI routes and layouts and wires them to `/api` endpoints or server actions.
    - `app/api/` owns all HTTP-facing server logic, including LangChain chains, retrieval, and streaming responses.
    - `components/` implements reusable presentational and small container components used by `app/` routes.
    - `data/` and `utils/` provide shared constants and pure helpers for all other domains, without side effects.
    - `public/` contains static assets referenced by `app/**` and `components/**` via stable URLs.
    - `codefetch/` stores code snapshots or metadata used by external tools and is not imported by runtime code.
    
    ## Prohibited Patterns
    - No top-level runtime code (outside `app/**` and `app/api/**`) may import LangChain, LM Studio SDK, or Vercel AI SDK primitives.
    - No directory may introduce new cross-layer dependencies conflicting with the global import rules declared in `.ruler/AGENTS.md`.
    - No configuration or secrets are read from `public/**` or `codefetch/**`.
    - No React components are defined outside `app/**` and `components/**`.
    
    ## Boundaries
    - Top-level directories and their roles:
      - `app/`: Next.js routes, layouts, and feature-specific pages.
      - `app/api/`: HTTP endpoints for chat, retrieval, agents, structured output, ingestion.
      - `components/`: shared UI widgets, design system primitives, chat scaffolding.
      - `data/`: static text and configuration.
      - `utils/`: low-level helpers (`cn` and similar).
      - `public/`: static assets (images, videos, icons).
      - `codefetch/`: tooling-only sources for meta-analysis.
    - No imports from `app/api/**` into `app/**` or `components/**`; interaction with APIs is via HTTP or server actions only.
    - `LM Studio` and other local model clients must be confined to `app/api/**` or future `src/server/**` and must not leak into UI code.
    

    # path: app/AGENTS.md
    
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
    

    # path: app/agents/AGENTS.md
    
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
    

    # path: app/ai_sdk/AGENTS.md
    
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
    

    # path: app/ai_sdk/agent/AGENTS.md
    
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
    

    # path: app/ai_sdk/tools/AGENTS.md
    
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
    - `page.tsx` may import design system components from `components/ui` only.
    - Other routes must not depend on `executeTool` for core behavior; it remains a demo-only API.
    

    # path: app/api/AGENTS.md
    
    # AGENTS.md for `app/api`
    
    ## Hierarchical Policy
    - Inherits from `.ruler/AGENTS.md` and root `AGENTS.md`.
    - Owns all HTTP endpoints, including chat, retrieval, agents, structured output, and ingestion.
    - Child `AGENTS.md` files under `app/api/**` define endpoint-specific constraints.
    
    ## Domain Vocabulary
    - Route handler: `route.ts` exporting HTTP verb functions (e.g., `POST`).
    - Chat endpoint: route that accepts `messages` and streams or returns LLM responses.
    - Retrieval endpoint: route that uses vector stores (Supabase) to fetch context.
    - Ingestion endpoint: route that embeds documents and writes them to a vector store.
    
    ## Allowed Patterns
    - Route handlers may:
      - Import LangChain (`ChatOpenAI`, `PromptTemplate`, `RunnableSequence`, tools, vector stores).
      - Import LM Studio SDK clients when a local model is used, provided runtime is Node (not Edge).
      - Use Vercel AI SDK (`StreamingTextResponse`) to stream bytes or text.
      - Read secrets and connection strings from environment variables.
    - Shared helper functions may be placed in pure modules within `app/api/**` and imported by multiple handlers.
    
    ## Prohibited Patterns
    - No React imports, hooks, or JSX in any `app/api/**` module.
    - No `"use client"` directives anywhere under `app/api/**`.
    - No imports from `components/**` or `app/**`.
    - No direct writes to browser cookies or headers outside the standard Next.js response APIs.
    
    ## Boundaries
    - `app/api/**` may import from `data/**` and `utils/**`, and from internal modules under `app/api/**`.
    - No imports from `app/api/**` into UI code; UI must interact via HTTP or server actions only.
    - LangChain and LM Studio SDK usage must remain inside this directory (or server-only equivalents) and must not leak into the client bundles.
    

    # path: app/api/chat/AGENTS.md
    
    # AGENTS.md for `app/api/chat`
    
    ## Hierarchical Policy
    - Inherits from `.ruler/AGENTS.md` and `app/api/AGENTS.md`.
    - Defines shared rules for all chat-style endpoints: base chat, agents, retrieval, retrieval_agents, structured_output.
    
    ## Domain Vocabulary
    - Chat message: `{ role, content }` object received from the client or produced by the model.
    - Persona: system-level role specification (pirate, parrot, puppy, robot).
    - Intermediate steps: structured tool-call and reasoning traces.
    
    ## Allowed Patterns
    - `route.ts` and sub-routes may:
      - Accept a JSON body with `messages` and optional flags (e.g., `show_intermediate_steps`).
      - Use LangChain chat models (`ChatOpenAI`) to generate responses.
      - Pipe prompts through chains, parsers, and vector stores as needed.
      - Use `StreamingTextResponse` for streaming text and standard JSON responses for structured results.
    - Subdirectories (`agents`, `retrieval`, `retrieval_agents`, `structured_output`) may specialize prompts, tools, and retrieval strategies.
    
    ## Prohibited Patterns
    - No direct coupling to UI components; responses are raw text or JSON only.
    - No environment-dependent branching based on client-provided flags beyond documented options.
    - No hard-coded references to client-only concerns (CSS classes, UI layout, etc.).
    
    ## Boundaries
    - May import from `data/**`, `utils/**`, and other server-only modules.
    - May not import from `components/**` or `app/**`.
    - Persona and behavior customization belong here; UI may only select which endpoint or flag to use, not override server prompts.
    

    # path: app/api/chat/agents/AGENTS.md
    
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
    

    # path: app/api/chat/retrieval/AGENTS.md
    
    # AGENTS.md for `app/api/chat/retrieval`
    
    ## Hierarchical Policy
    - Inherits from `.ruler/AGENTS.md`, `app/api/AGENTS.md`, and `app/api/chat/AGENTS.md`.
    - Owns the retrieval-augmented chat endpoint backed by Supabase vector store.
    
    ## Domain Vocabulary
    - Standalone question chain: LangChain sequence that rewrites follow-up questions.
    - Retriever: Supabase-backed vector store retriever.
    - Context documents: chunks returned from the vector store for answer synthesis.
    
    ## Allowed Patterns
    - `route.ts`:
      - Uses Supabase client and `SupabaseVectorStore` with `OpenAIEmbeddings`.
      - Defines a condense-question chain and an answer chain with prompts and `RunnableSequence`.
      - Streams the answer via `StreamingTextResponse` using `BytesOutputParser`.
      - Attaches serialized source metadata in custom headers (e.g., `x-sources`).
    - May read Supabase URL and service role key from environment variables, used server-side only.
    
    ## Prohibited Patterns
    - No embedding or ingestion logic here; document ingestion is handled exclusively by `app/api/retrieval/ingest`.
    - No direct streaming of raw documents to the client; only answer text and summarized source metadata.
    - No client-controlled overrides for vector store parameters (table name, query function).
    
    ## Boundaries
    - May import from `data/**` and `utils/**` for prompts and helpers.
    - Must not import React or any client-side modules.
    - Is the only chat endpoint allowed to query the Supabase vector store directly.
    

    # path: app/api/chat/retrieval_agents/AGENTS.md
    
    # AGENTS.md for `app/api/chat/retrieval_agents`
    
    ## Hierarchical Policy
    - Inherits from `.ruler/AGENTS.md`, `app/api/AGENTS.md`, and `app/api/chat/AGENTS.md`.
    - Specializes an agent that has a retriever tool backed by Supabase.
    
    ## Domain Vocabulary
    - Retriever tool: `createRetrieverTool` wrapping a Supabase retriever.
    - Meta-questions: questions about the ongoing conversation or knowledge base.
    
    ## Allowed Patterns
    - `route.ts`:
      - Creates a Supabase-backed `SupabaseVectorStore` and retriever.
      - Wraps the retriever in a tool named `search_latest_knowledge`.
      - Configures `createReactAgent` with the tool and a robot persona.
      - Streams only final content in simple mode; returns full messages when `show_intermediate_steps` is requested.
    - May use `OpenAIEmbeddings` only on the server.
    
    ## Prohibited Patterns
    - No direct Supabase queries outside the retriever tool; all retrieval goes through the LangChain retriever abstraction.
    - No UI-specific formatting or assumptions beyond plain text.
    - No environment variable reads on the client; all configuration is server-only.
    
    ## Boundaries
    - Shares Supabase configuration patterns with `app/api/chat/retrieval` and `app/api/retrieval/ingest` but must not duplicate ingestion logic.
    - Must not import from `components/**` or `app/**`.
    - The only client entrypoint is `POST /api/chat/retrieval_agents`.
    

    # path: app/api/chat/structured_output/AGENTS.md
    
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
    

    # path: app/api/retrieval/AGENTS.md
    
    # AGENTS.md for `app/api/retrieval`
    
    ## Hierarchical Policy
    - Inherits from `.ruler/AGENTS.md` and `app/api/AGENTS.md`.
    - Owns endpoints for ingestion into the retrieval vector store.
    
    ## Domain Vocabulary
    - Ingestion: process of splitting raw text and embedding chunks into Supabase.
    - Chunking: splitting input into fixed-size segments with overlap.
    - Demo mode: configuration disabling ingestion for hosted demos.
    
    ## Allowed Patterns
    - May define `ingest` endpoints that:
      - Accept text payloads as JSON.
      - Split text using `RecursiveCharacterTextSplitter`.
      - Embed and store documents with `SupabaseVectorStore` and `OpenAIEmbeddings`.
    - May guard ingestion with environment flags (e.g., `NEXT_PUBLIC_DEMO === "true"`).
    
    ## Prohibited Patterns
    - No chat or answer generation here; this directory is for ingestion, not question answering.
    - No UI coupling or assumptions about client layout.
    - No ingestion in demo mode; must return a 403-style error when disabled.
    
    ## Boundaries
    - `app/api/retrieval/ingest` is the canonical ingestion endpoint for retrieval chat flows.
    - Other endpoints must not implement embedding logic; they should rely on documents stored by this ingestion endpoint.
    - Must not import from `components/**` or `app/**`.
    

    # path: app/api/retrieval/ingest/AGENTS.md
    
    # AGENTS.md for `app/api/retrieval/ingest`
    
    ## Hierarchical Policy
    - Inherits from `.ruler/AGENTS.md` and `app/api/retrieval/AGENTS.md`.
    - Defines the single ingestion route that processes user-uploaded text into the vector store.
    
    ## Domain Vocabulary
    - Input text: raw markdown or plain text to be indexed.
    - Split documents: chunks produced by the text splitter.
    - Vector store: Supabase table `documents` indexed for similarity search.
    
    ## Allowed Patterns
    - `route.ts`:
      - Accepts JSON `{ text }`.
      - Rejects ingestion when `NEXT_PUBLIC_DEMO === "true"` with a clear error message.
      - Uses `RecursiveCharacterTextSplitter` with fixed `chunkSize` and `chunkOverlap`.
      - Writes embedded documents to Supabase via `SupabaseVectorStore.fromDocuments`.
      - Returns JSON `{ ok: true }` on success.
    - May throw 500 with error details on failure.
    
    ## Prohibited Patterns
    - No streaming responses; ingestion is a simple request/response.
    - No access to chat messages or chat history.
    - No reads from the vector store here; only writes.
    
    ## Boundaries
    - Must use the same Supabase table and query function names as retrieval chat endpoints.
    - Is the only supported ingestion path for `app/retrieval` and `app/retrieval_agents` UIs.
    - Must not be imported by UI modules; accessed only via HTTP `POST /api/retrieval/ingest`.
    

    # path: app/langgraph/AGENTS.md
    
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
    

    # path: app/langgraph/agent/AGENTS.md
    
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
    

    # path: app/retrieval/AGENTS.md
    
    # AGENTS.md for `app/retrieval`
    
    ## Hierarchical Policy
    - Inherits from `.ruler/AGENTS.md` and `app/AGENTS.md`.
    - Provides the UI for retrieval-augmented QA using the `/api/chat/retrieval` endpoint plus ingestion.
    
    ## Domain Vocabulary
    - Upload form: UI element that posts text to `/api/retrieval/ingest`.
    - Retrieval chat: conversation augmented with embedded documents.
    
    ## Allowed Patterns
    - `page.tsx`:
      - Renders `ChatWindow` wired to `endpoint="api/chat/retrieval"`.
      - Enables ingestion via `showIngestForm={true}` and uses `UploadDocumentsForm` component.
      - Uses `GuideInfoBox` to explain the two-step chain.
    - May display example queries but must not hard-code any server secrets.
    
    ## Prohibited Patterns
    - No direct Supabase client or embedding calls from the UI.
    - No LangChain imports; all chain logic is owned by `app/api/chat/retrieval` and `app/api/retrieval/ingest`.
    - No non-HTTP coupling to ingestion or retrieval logic.
    
    ## Boundaries
    - May import `ChatWindow`, `UploadDocumentsForm`, and `GuideInfoBox` from `components/**`, plus helpers from `utils/**` and `data/**`.
    - Must not import from `app/api/**`.
    - Serves as the only UX for retrieval chat; other UIs should reuse `ChatWindow` but not reimplement flow.
    

    # path: app/retrieval_agents/AGENTS.md
    
    # AGENTS.md for `app/retrieval_agents`
    
    ## Hierarchical Policy
    - Inherits from `.ruler/AGENTS.md` and `app/AGENTS.md`.
    - Provides the UI for the retrieval-augmented agent exposed at `/api/chat/retrieval_agents`.
    
    ## Domain Vocabulary
    - Retrieval agent: agent that can call a retriever tool backed by the vector store.
    - Intermediate steps: optional visibility of agent tool calls (when enabled in `ChatWindow`).
    
    ## Allowed Patterns
    - `page.tsx`:
      - Renders `ChatWindow` with `endpoint="api/chat/retrieval_agents"`.
      - Enables ingestion form and intermediate steps toggle.
      - Uses `GuideInfoBox` to describe agent behavior and prerequisites.
    - May show example prompts but must remain independent of specific backend schema details.
    
    ## Prohibited Patterns
    - No direct Supabase or retriever usage in the UI.
    - No LangChain or LM Studio imports.
    - No imports from `app/api/**`.
    
    ## Boundaries
    - May import components from `components/**` and helpers from `utils/**`, `data/**`.
    - Must not depend on internal representations of retriever tools; it only knows about the HTTP endpoint and response format.
    

    # path: app/structured_output/AGENTS.md
    
    # AGENTS.md for `app/structured_output`
    
    ## Hierarchical Policy
    - Inherits from `.ruler/AGENTS.md` and `app/AGENTS.md`.
    - Provides the UI for the structured-output chat endpoint at `/api/chat/structured_output`.
    
    ## Domain Vocabulary
    - Structured response: JSON payload with fixed fields returned by the server.
    - Visualization: representation of the JSON in a user-readable way.
    
    ## Allowed Patterns
    - `page.tsx`:
      - Renders `ChatWindow` with `endpoint="api/chat/structured_output"`.
      - Uses `GuideInfoBox` to describe schema fields (`tone`, `word_count`, `entity`, etc.).
      - Treats the server as the single source of truth for schema; front-end rendering adapts to returned JSON.
    - May format JSON in a human-friendly way (pretty-print, highlighting).
    
    ## Prohibited Patterns
    - No client-driven schema changes; UI cannot extend or shrink the schema.
    - No LangChain or Zod imports in the UI.
    - No imports from `app/api/**`.
    
    ## Boundaries
    - May import from `components/**`, `data/**`, and `utils/**`.
    - Must handle server errors gracefully, treating non-200 responses as failures to parse structured output.
    

    # path: codefetch/AGENTS.md
    
    # AGENTS.md for `codefetch`
    
    ## Hierarchical Policy
    - Inherits from `.ruler/AGENTS.md`.
    - This directory is tooling-only and not part of the runtime application.
    
    ## Domain Vocabulary
    - Source snapshot: markdown or metadata describing the current codebase layout.
    - External analysis: tools that read `codefetch/src.md` to reason about the project.
    
    ## Allowed Patterns
    - May contain markdown files, code maps, or metadata used by external tools.
    - May be read by offline analysis or CI processes.
    
    ## Prohibited Patterns
    - No files in this directory may be imported from `app/**`, `app/api/**`, `components/**`, `data/**`, or `utils/**`.
    - No runtime dependencies, environment variable reads, or side-effectful modules.
    
    ## Boundaries
    - `codefetch/**` is isolated from runtime code; static analysis should treat imports from this directory as violations.
    - Files here may reference paths or architecture but cannot participate in production builds.
    

    # path: components/AGENTS.md
    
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
    

    # path: components/guide/AGENTS.md
    
    # AGENTS.md for `components/guide`
    
    ## Hierarchical Policy
    - Inherits from `.ruler/AGENTS.md` and `components/AGENTS.md`.
    - Provides guidance and explanatory UI components.
    
    ## Domain Vocabulary
    - Guide info box: component used to explain a feature or example.
    - Info card: composed content passed as children describing usage patterns.
    
    ## Allowed Patterns
    - Components may:
      - Be client or server components depending on usage.
      - Render static or lightly dynamic instructional content.
      - Receive arbitrary children from feature pages.
    
    ## Prohibited Patterns
    - No network requests, LLM calls, or direct API consumption.
    - No imports from `app/**` or `app/api/**`.
    - No feature-specific logic; content must be driven by parents.
    
    ## Boundaries
    - May import from `components/ui`, `data/**`, and `utils/**`.
    - Should not import or depend on `ChatWindow` or other chat primitives.
    

    # path: components/ui/AGENTS.md
    
    # AGENTS.md for `components/ui`
    
    ## Hierarchical Policy
    - Inherits from `.ruler/AGENTS.md` and `components/AGENTS.md`.
    - Acts as the design system layer.
    
    ## Domain Vocabulary
    - UI primitive: basic component like `Button`, `Input`, `Checkbox`, `Dialog`, `Drawer`, `Popover`, `Textarea`.
    - Design tokens: color, spacing, and typography provided by Tailwind and theme configuration.
    
    ## Allowed Patterns
    - Components must:
      - Be highly reusable and domain-agnostic.
      - Accept generic props and children without embedding feature-specific logic.
      - Use Tailwind classes and basic React patterns only.
    - May wrap third-party UI libraries but must expose stable, typed props.
    
    ## Prohibited Patterns
    - No imports from `app/**`, `app/api/**`, or higher-level `components/**` (e.g., `ChatWindow`).
    - No LLM, LM Studio, Supabase, or Vercel AI SDK imports.
    - No environment variable reads.
    
    ## Boundaries
    - May import from `utils/**` for generic helpers (e.g., `cn`).
    - May be imported by any other React component in the repo.
    - Must remain stable to support static analysis for design consistency.
    

    # path: data/AGENTS.md
    
    # AGENTS.md for `data`
    
    ## Hierarchical Policy
    - Inherits from `.ruler/AGENTS.md` and root `AGENTS.md`.
    - Holds static data and configuration used by other layers.
    
    ## Domain Vocabulary
    - Default text: pre-filled or placeholder content such as `DefaultRetrievalText`.
    - Static configuration: non-secret constants used across UI and API.
    
    ## Allowed Patterns
    - Files may:
      - Export plain objects, arrays, strings, and simple TypeScript types.
      - Be imported by `app/**`, `components/**`, `app/api/**`, and `utils/**`.
      - Define default prompts or copy that does not include secrets.
    
    ## Prohibited Patterns
    - No environment variable reads or secrets.
    - No function definitions with side effects.
    - No imports from `app/**`, `app/api/**`, or `components/**`.
    
    ## Boundaries
    - `data/**` is at the bottom of the dependency graph: it may be imported by any other directory but must not import from them.
    - Static analysis should flag any upward imports as violations.
    

    # path: public/AGENTS.md
    
    # AGENTS.md for `public`
    
    ## Hierarchical Policy
    - Inherits from `.ruler/AGENTS.md`.
    - Contains static assets only.
    
    ## Domain Vocabulary
    - Asset: image, icon, video, or other static file served by Next.js.
    - Public URL: path under `/` that resolves to a file under `public/`.
    
    ## Allowed Patterns
    - May store images, icons, videos, and other static content referenced by the app.
    - May be referenced using `/images/...` or similar paths from `app/**` and `components/**`.
    
    ## Prohibited Patterns
    - No TypeScript, JavaScript, or executable code.
    - No secrets or configuration files.
    - No runtime imports from this directory.
    
    ## Boundaries
    - Files in `public/**` must never import anything; they are served as-is.
    - Any `import` from `public/**` in code should be treated as a static asset import (handled by Next.js), not a module.
    

    # path: public/images/AGENTS.md
    
    # AGENTS.md for `public/images`
    
    ## Hierarchical Policy
    - Inherits from `.ruler/AGENTS.md` and `public/AGENTS.md`.
    - Contains image and media assets for documentation and UI.
    
    ## Domain Vocabulary
    - Promo image: screenshot or illustration used in guides.
    - Favicon/OG image: branding assets for the app.
    
    ## Allowed Patterns
    - Store PNG, ICO, MP4, and similar binary assets referenced by meta tags and UI.
    - Reference files via static paths in `app/layout.tsx` and other pages.
    
    ## Prohibited Patterns
    - No text-based configuration or secrets.
    - No executable scripts.
    
    ## Boundaries
    - Only `app/**` and `components/**` may reference these assets via static URLs.
    - Static analysis should treat any attempt to import these as code modules as invalid.
    

    # path: utils/AGENTS.md
    
    # AGENTS.md for `utils`
    
    ## Hierarchical Policy
    - Inherits from `.ruler/AGENTS.md` and root `AGENTS.md`.
    - Provides pure helper functions and low-level utilities.
    
    ## Domain Vocabulary
    - Utility: small, stateless function like `cn` for className merging.
    - Pure function: deterministic, side-effect-free helper.
    
    ## Allowed Patterns
    - Files may:
      - Export pure functions and small type helpers.
      - Depend only on the standard library and other utilities.
      - Be imported by any other directory (`app/**`, `app/api/**`, `components/**`, `data/**`).
    
    ## Prohibited Patterns
    - No environment variable reads.
    - No network calls, database access, or LLM calls.
    - No imports from `app/**`, `app/api/**`, or `components/**`.
    
    ## Boundaries
    - `utils/**` sits at the bottom of the dependency graph alongside `data/**`.
    - Static analysis should flag any incoming imports from higher-level domains as violations.

---

