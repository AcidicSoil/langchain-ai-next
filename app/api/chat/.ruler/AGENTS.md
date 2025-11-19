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
