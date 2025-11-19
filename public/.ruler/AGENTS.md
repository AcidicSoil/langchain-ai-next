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
