# Deployment

## Render (Current)

The site is deployed at **https://pgayushrai.onrender.com**

### Steps to Deploy

1. Push code to GitHub (`main` branch)
2. Go to [Render Dashboard](https://dashboard.render.com)
3. Create a **Web Service** → connect your `MY_PROFILE` repo
4. Settings:
   - **Build Command:** `npm install`
   - **Start Command:** `npm start`
   - **Environment:** Node
5. Add environment variable (optional):
   - `MONGODB_URI` — your MongoDB Atlas connection string
6. Deploy — auto-deploys on every push to `main`

### Keep-Alive

Render free tier sleeps after 15 minutes of inactivity. The server has a built-in auto-ping that hits `/health` every 14 minutes 59 seconds to prevent sleeping.

## Local Development

```bash
git clone https://github.com/Majenayu/MY_PROFILE.git
cd MY_PROFILE
npm install
npm start
# Open http://localhost:3000
```

Or on a custom port:

```bash
$env:PORT='3001'; node server.js    # PowerShell
PORT=3001 node server.js            # Linux/Mac
```

## Environment Variables

| Variable | Required | Description |
|----------|----------|-------------|
| `PORT` | No | Server port (default: 3000) |
| `MONGODB_URI` | No | MongoDB connection string for live data |

Without `MONGODB_URI`, the portfolio works with local fallback data defined in `portfolio/app.js`.

## What Gets Served

| Route | Content |
|-------|---------|
| `/` | `portfolio/index.html` |
| `/portfolio/*` | Static CSS, JS, OG image |
| `/attached_assets/*` | Videos, images |
| `/api/projects` | Projects from MongoDB (or empty array) |
| `/api/achievements` | Achievements from MongoDB (or empty array) |
| `/health` | Health check (used by auto-ping) |

## External Services

| Service | Purpose | Required |
|---------|---------|----------|
| Render | Hosting | Yes |
| MongoDB Atlas | Live data enrichment | No |
| Formspree | Contact form submissions | No (falls back gracefully) |
| Canva | Resume hosting | No (just an external link) |
