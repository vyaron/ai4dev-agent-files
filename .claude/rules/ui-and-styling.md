---
paths:
  - "frontend/**"
---

# UI and Styling

## Libraries
- `sonner` for toast messages — keep them concise and action-oriented.
- `lucide-react` for icons — reuse the same icon name for the same concept
  across features.

## Styling engine
`frontend/` is styled with **Tailwind CSS v4** (via `@tailwindcss/postcss`),
with a single `globals.css`. Use utility classes. Do not add new `.css` files
and do not use inline styles.

## Design tokens
- Prefer CSS variables for colors, spacing, sizing, and other shared tokens.
- Declare tokens in `:root` in `globals.css` and expose them to utilities via
  `@theme inline`.
- Use nested CSS only where it improves scoping and readability.

## Accessibility
- Use semantic elements (`button`, `nav`, `main`, `label`) before `div` + handlers.
- Every form input has a visible `label`; icon-only buttons have an `aria-label`.
- Everything clickable is reachable and usable with the keyboard.
- Text meets WCAG AA contrast against its background.
