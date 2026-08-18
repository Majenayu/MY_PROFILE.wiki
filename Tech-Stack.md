# Tech Stack

## Why These Choices

### No Frontend Framework

The portfolio uses **vanilla HTML, CSS, and JavaScript** — no React, no build step, no bundler. Reasons:

- Instant load — no JS bundle to parse before content appears
- Full control over animations and interactions
- Simpler deployment (just serve static files)
- Smaller total size (~50KB JS vs 200KB+ for React

### Express (Backend)

Minimal Node.js server that:
- Serves the `portfolio/` folder as static files
- Serves `attached_assets/` for videos and images
- Provides 2 optional API endpoints (projects + achievements)
- Auto-pings to keep Render awake

### MongoDB (Optional)

If configured, enriches the portfolio with live data from a database. Without it, everything works from local fallback arrays — so the site is resilient and works offline.

### CSS Architecture

Single file, semi-minified. Key patterns:
- CSS custom properties for theming (`--accent`, `--bg`, etc.)
- `data-theme` attribute on body for theme switching
- `color-mix()` for dynamic opacity variations
- `clip-path` for the angular panel design
- No preprocessor needed

## Dependencies

Only 5 production dependencies:

| Package | Purpose |
|---------|---------|
| `express` | HTTP server and routing |
| `mongoose` | MongoDB ODM (optional) |
| `compression` | Gzip responses |
| `cors` | Cross-origin requests |
| `dotenv` | Environment variables |

Dev dependency: `nodemon` (auto-restart during development)

## Performance

- Zero client-side dependencies (no React, jQuery, etc.)
- Videos use `preload="metadata"` and lazy-load via JS
- Images use `loading="lazy"`
- Server uses `compression` middleware for gzip
- CSS and JS are single files (no network waterfall)
