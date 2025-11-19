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
