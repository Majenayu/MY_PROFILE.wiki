# Customization

## Updating Projects

Edit the `projectData` array inside `initProjects()` in `portfolio/app.js`:

```javascript
{ name: 'Project Name', desc: 'What it does.', tags: ['Python', 'Flask'], type: 'AI / AR', status: 'LIVE', github: 'https://github.com/...', live: 'https://...', demo: 'https://youtu.be/...' }
```

- `name` — Project title
- `desc` — One-line description
- `tags` — Tech stack (shown on card, max 3 visible)
- `type` — Category label (SECURITY, ML, WEB, IOT, etc.)
- `status` — Badge text (LIVE, DONE, ACTIVE, PROTOTYPE, PUBLISHED)
- `github` — Source code URL
- `live` — Live website URL (shown as iframe preview)
- `demo` — YouTube video URL (embedded in video tab)

## Updating Achievements

Edit the `fallback.awards` array in `portfolio/app.js`:

```javascript
{ title: 'Achievement Name', rating: 'WINNER', description: 'Short description.', date: '2025', image: '/attached_assets/your-image.png' }
```

## Updating Role Descriptions

Each role tab has its data in the `aboutProfiles` object in `portfolio/app.js`:

```javascript
cybersecurity: {
  theme: 'crimson',
  resumeUrl: 'https://canva.link/...',   // Role-specific resume
  title: 'SOC ANALYST · CYBERSECURITY BUILDER',
  bio: '...',
  description: '...',
  tools: [['TOOL NAME', 'Description'], ...],
  skills: { security: 88, ai: 70, fullstack: 76, data: 68 }
}
```

### Updating Resume Links

Each role has a `resumeUrl` field. When users switch tabs, the nav Resume button updates to that role's URL. Edit in the `aboutProfiles` object.

## Updating Leadership Timelines

Edit the HTML directly in `portfolio/index.html` — search for `lead-timeline-block`. Each block has:
- Header with logo, org name, date range, and stat badges
- Timeline steps with `style="left:XX%"` for proportional positioning

## Updating Videos

Videos use lazy-loading. The `<source>` tags use `data-src` instead of `src`. They load only when the tab is activated. Replace MP4 files in `attached_assets/` or update the `data-src` paths in `portfolio/index.html`.

## Changing Theme Colors

Edit CSS variables in `portfolio/style.css` (`:root` block):

```css
--cyan: #58ebe0;
--gold: #e3c266;
--crimson: #ff4655;
--violet: #a87cff;
--orange: #ff8f42;
```

## Changing Card Colors

The 9-color rotation for awards and projects is defined in `portfolio/app.js`:

```javascript
const cardColors = ['#58ebe0','#ff4655','#a87cff','#5ee59c','#ff8f42','#e3c266','#3b82f6','#dc9466','#77e9d0'];
```

## Updating Contact Form

The form submits to Formspree. Update the endpoint URL in `initContact()` in `portfolio/app.js`:

```javascript
const response = await fetch('https://formspree.io/f/YOUR_FORM_ID', { ... });
```

Register at [formspree.io](https://formspree.io) to get your form ID.

## Updating SEO

- **Keywords** — Edit the `<meta name="keywords">` tag in `portfolio/index.html`
- **JSON-LD** — Edit the `<script type="application/ld+json">` block in the `<head>`
- **OG Image** — Replace `portfolio/og-image.svg` with your own 1200x630 image
