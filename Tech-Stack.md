# Tech Stack

## Why These Choices

### No Frontend Framework

The portfolio uses **vanilla HTML, CSS, and JavaScript** — no React, no build step, no bundler. Reasons:

- Instant load — no JS bundle to parse before content appears
- Full control over animations and 3D transforms
- Simpler deployment (just serve static files)
- Smaller total size (~55KB JS vs 200KB+ for React)

### Express (Backend)

Minimal Node.js server that:
- Serves the `portfolio/` folder as static files
- Serves `attached_assets/` for videos and images
- Provides 2 optional API endpoints (projects + achievements)
- Auto-pings to keep Render awake

### MongoDB (Optional)

If configured, enriches the portfolio with live data from a database. Without it, everything works from local fallback arrays — so the site is resilient and works offline.

### CSS Architecture

Single file with key patterns:
- CSS custom properties for theming (`--accent`, `--bg`, etc.)
- `data-theme` attribute on body for section-based theme switching
- `color-mix()` for dynamic opacity and tint variations
- `clip-path` for angular panel designs
- `--card-color` per-element variables for individual card accents
- `perspective` + `transform: translateZ/rotateY` for 3D stack
- `padding-bottom: 56.25%` for responsive iframe aspect ratios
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
- Videos use `preload="none"` + `data-src` lazy loading (only load when tab activates)
- Images use `loading="lazy"`
- Server uses `compression` middleware for gzip
- CSS and JS are single files (no network waterfall)
- Iframes for project previews only load on user interaction
- Loading spinners shown while iframes load

## SEO & Discoverability

- JSON-LD structured data (Person schema with skills, social links, location)
- Open Graph meta tags with custom SVG image (1200x630)
- Twitter Card (summary_large_image)
- Canonical URL
- Keyword meta tags targeting: cybersecurity intern, AI ML engineer, full-stack developer, Mysuru, India, portfolio

## Accessibility

- ARIA roles and labels on interactive components
- `aria-live="polite"` for dynamic content announcements
- `aria-hidden` on decorative/inactive elements
- Keyboard navigation support (arrow keys + Enter)
- Semantic HTML structure
