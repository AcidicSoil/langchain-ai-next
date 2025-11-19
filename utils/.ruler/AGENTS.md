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
