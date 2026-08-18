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
6. Deploy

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

## Environment Variables

| Variable | Required | Description |
|----------|----------|-------------|
| `PORT` | No | Server port (default: 3000) |
| `MONGODB_URI` | No | MongoDB connection string for live data |

Without `MONGODB_URI`, the portfolio works with local fallback data defined in `portfolio/app.js`.
