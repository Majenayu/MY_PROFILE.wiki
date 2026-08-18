# Architecture

## Project Structure

```
├── portfolio/
│   ├── index.html            # Single-page HTML (all sections)
│   ├── style.css             # Complete design system
│   ├── app.js                # All interactions, data, animations
│   └── hero-overrides.css    # Hero section style tweaks
├── attached_assets/          # Static media files
│   ├── *.mp4                 # Video feeds (hero, cybersecurity, AI, fullstack, data)
│   ├── *.jpg / *.png         # Org logos, placeholder images
├── server.js                 # Express server + optional MongoDB API
├── package.json              # Dependencies
└── .gitignore
```

## How It Works

### Frontend (Zero Frameworks)

- **HTML** — Single file with all 6 sections (Hero, About, Awards, Projects, Contact, Footer)
- **CSS** — Custom design system with CSS variables for theme switching. Minified but readable
- **JavaScript** — Vanilla JS handling:
  - Role tab switching with dashboard animations
  - Theme color changes on scroll (IntersectionObserver)
  - Achievement carousel with drag support
  - Video lazy-loading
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
  → If MongoDB responds: updates projects + awards with live data
  → If no MongoDB: uses fallback arrays defined in app.js
```

## Theme System

6 color themes driven by `data-theme` attribute on `<body>`:

| Theme | Section | CSS Variable |
|-------|---------|-------------|
| cyan | Hero, About (default) | `--cyan: #58ebe0` |
| crimson | Cybersecurity tab | `--crimson: #ff4655` |
| gold | AI tab, Awards, Leadership | `--gold: #e3c266` |
| teal | Full-stack tab | `--teal: #77e9d0` |
| blue | Data tab | `--blue: #3b82f6` |
| violet | GitHub tab | `--violet: #a87cff` |
