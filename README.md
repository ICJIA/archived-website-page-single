# archived-website-page-single

A single-file static archive notice for retired ICJIA microsites. Deploy this repo to Netlify and point an old site's domain at it — every URL on that domain will then serve the same "site archived" notice with a link to contact ICJIA for the original content.

## What's in here

- `index.html` — the entire page (HTML + inline CSS + inline JS + embedded SVG logo + data-URI favicon). No build step, no external assets, no JavaScript framework.
- `netlify.toml` — catch-all 200 redirect so any path on the archived domain serves the notice; security headers (CSP, HSTS, frame-ancestors, etc.).
- `.gitignore` — macOS / editor / Netlify CLI noise.

## Deploying

1. Create a new Netlify site from this repo (or `netlify deploy --prod` from the CLI).
2. Add the archived site's domain as a custom domain.
3. Update DNS to point at Netlify.

The publish directory is `.` (the repo root), no build command needed.

## Accessibility

The page is built to WCAG 2.1 AA. Verified with:

- **axe-core (AA + best-practice):** 0 violations.
- **Lighthouse accessibility:** 100/100.

Includes:

- Skip-to-main-content link (visible on keyboard focus).
- Semantic landmarks (`<header>`, `<main>`, `<article>`, `<section>`, `<footer>`).
- `aria-labelledby` on the article, accessible name on the SVG logo, `aria-hidden` on decorative icons.
- `:focus-visible` outlines on all interactive elements.
- `prefers-reduced-motion` honored (fade-in and skip-link transition both disabled).
- Windows High Contrast Mode / `forced-colors` support (uses system `Highlight`, `LinkText`, `CanvasText`).

## Updating the notice

Edit `index.html` and push. Netlify rebuilds in seconds. The `Cache-Control` header in `netlify.toml` is intentionally short (5 minutes) so changes propagate quickly.

## Local preview

No tooling required — open `index.html` directly, or run any static server:

```sh
python3 -m http.server 8000
# then visit http://localhost:8000
```
