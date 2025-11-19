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
