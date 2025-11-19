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
