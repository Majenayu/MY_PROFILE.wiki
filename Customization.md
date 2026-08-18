# Customization

## Updating Achievements

Edit the `fallback.awards` array in `portfolio/app.js`:

```javascript
awards: [
  { title: 'Your Achievement', rating: 'WINNER', description: 'Short description.', date: '2025', image: '/attached_assets/your-image.png' },
  // Add more...
]
```

- `title` — Achievement name
- `rating` — Badge text (WINNER, FIRST PLACE, CERTIFIED, etc.)
- `description` — One-line description
- `date` — Year
- `image` — Path to image (put files in `attached_assets/`)

## Updating Projects

Edit the `fallback.projects` array in `portfolio/app.js`:

```javascript
projects: [
  { name: 'Project Name', description: 'What it does.', techStack: ['Python', 'Node.js'], github: 'https://github.com/...', website: 'https://...' },
]
```

## Updating Role Descriptions

Each role tab has its data in the `aboutProfiles` object in `portfolio/app.js`. Edit the `bio`, `description`, `tools`, and `skills` for each role key (`cybersecurity`, `ai`, `fullstack`, `data`).

## Updating Leadership Timelines

Edit the HTML directly in `portfolio/index.html` — search for `lead-timeline-block`. Each block has:
- Header with logo, org name, date range, and stat badges
- Timeline steps with `style="left:XX%"` for proportional positioning

To add a new step, add a `lht-step-abs` div with the correct `left` percentage (0% = Sep 2023, 100% = Feb 2026).

## Updating Videos

Replace MP4 files in `attached_assets/` with the same filenames, or update the `src` paths in `portfolio/index.html`.

## Adding Organization Logos

1. Put the image in `attached_assets/`
2. Update the `<img>` tag in the leadership block in `portfolio/index.html`

## Changing Theme Colors

Edit CSS variables in `portfolio/style.css` (line 4, `:root` block):

```css
--cyan: #58ebe0;
--gold: #e3c266;
--crimson: #ff4655;
--violet: #a87cff;
```
