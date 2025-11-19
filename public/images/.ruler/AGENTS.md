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
