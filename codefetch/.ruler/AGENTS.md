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
