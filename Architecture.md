# Architecture

## Project Structure

```
├── portfolio/
│   ├── index.html            # Single-page HTML (all sections)
│   ├── style.css             # Complete design system
│   ├── app.js                # All interactions, data, animations
│   ├── hero-overrides.css    # Hero section style tweaks
│   └── og-image.svg          # Open Graph social sharing image
├── attached_assets/          # Static media files
│   ├── *.mp4                 # Video feeds (hero, cybersecurity, AI, fullstack, data)
│   ├── *.jpg / *.png         # Org logos, placeholder images
├── server.js                 # Express server + optional MongoDB API
├── package.json              # Dependencies
└── .gitignore
```

## How It Works

### Frontend (Zero Frameworks)

- **HTML** — Single file with all sections (Hero, About, Awards, Projects, Contact, Footer)
- **CSS** — Custom design system with CSS variables for theme switching
- **JavaScript** — Vanilla JS handling:
  - Role tab switching with dashboard animations
  - Theme color changes on scroll (IntersectionObserver)
  - Achievement carousel with drag support and per-card colors
  - 3D stacked project cards with perspective transforms
  - Inline project detail with website iframe + YouTube embed (tabbed)
  - Video lazy-loading (preload=none, src set on tab activation)
  - Contact form via Formspree async POST
  - Keyboard navigation (arrow keys + Enter on project stack)
  - API enrichment from MongoDB (with local fallback)

### Backend (Minimal)

- **Express** serves static files and 2 read-only API endpoints
- **MongoDB** (optional) — if `MONGODB_URI` is set, enriches projects and achievements from database
- **Auto-ping** — keeps Render free tier awake every ~15 minutes

### Data Flow

```
Browser loads index.html
  → CSS renders immediately (local content visible)
  → app.js initializes all interactions
  → enrichFromApi() calls /api/projects and /api/achievements
  → If MongoDB responds: updates awards with live data
  → If no MongoDB: uses fallback arrays defined in app.js
  → Project data is always local (30 projects in app.js)
```

## Theme System

9 color themes driven by `data-theme` attribute on `<body>`:

| Theme | Section | CSS Variable |
|-------|---------|-------------|
| cyan | Hero, About (default) | `--cyan: #58ebe0` |
| crimson | Cybersecurity tab | `--crimson: #ff4655` |
| gold | AI tab, Awards, Leadership | `--gold: #e3c266` |
| teal | Full-stack tab | `--teal: #77e9d0` |
| blue | Data tab | `--blue: #3b82f6` |
| violet | GitHub tab | `--violet: #a87cff` |
| orange | Projects section | `--orange: #ff8f42` |
| copper | Contact section | `--copper: #dc9466` |
| emerald | Events | `--emerald: #5ee59c` |

### Per-Card Colors

Both awards and project cards use a `--card-color` CSS variable set via inline styles. Cards cycle through 9 accent colors for visual variety.

## Projects Section Architecture

```
3D Stack (perspective: 1200px)
  → 30 cards with transform: translateX/Z + rotateY
  → Active card at center (z-index highest)
  → ±5 visible cards fanning outward
  → Click side card → becomes active
  → Click active card → stack hides, detail appears inline

Detail View (same container, replaces stack)
  → Tabbed preview: WEBSITE | VIDEO
  → Website tab: scaled iframe (200% → scale 0.5)
  → Video tab: YouTube embed iframe
  → Info panel: title, desc, tags, meta, action links
  → "BACK TO ALL PROJECTS" returns to stack
```

## SEO & Social

- JSON-LD structured data (Person schema)
- Open Graph meta (title, description, image, url)
- Twitter Card (summary_large_image)
- Canonical URL
- Keyword meta tags
- SVG-based OG image at `/portfolio/og-image.svg`

## Accessibility

- `role="group"` + `aria-roledescription` on project stack
- `aria-live="polite"` on project counter
- `aria-hidden` on non-active cards
- `role="article"` with descriptive `aria-label` on each card
- Keyboard navigation (ArrowLeft/Right + Enter)
- `aria-label` on all buttons and interactive elements
