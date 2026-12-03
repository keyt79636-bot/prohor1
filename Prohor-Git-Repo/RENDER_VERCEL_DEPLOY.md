# Render (Backend) + Vercel (Frontend) Deployment Guide — প্রহর (Prohor)

This setup splits **Prohor** cleanly:
- **Render** hosts your always-on **Node.js backend** (`server.js` + `lib/aggregator.js`), fetching RSS news, Kolkata weather, Equifax (`EFX`), stocks, bullion, forex, and crypto levels every hour.
- **Vercel** serves your **static frontend** (`public/` or `G:\Prohor\Frontend`) on a global CDN and proxies `/api/*` requests directly to Render via `vercel.json` rewrites.

---

## Step 1: Deploy the Backend on Render

1. Push `G:\Prohor\Prohor-Git-Repo` to GitHub (`git push -u origin main`), OR push `G:\Prohor\Backend` to its own repository.
2. Sign in to [Render Dashboard](https://dashboard.render.com/).
3. Click **New + → Web Service** (or **Blueprint** to auto-read `render.yaml`) and connect your GitHub repository.
4. Confirm these settings:
   - **Runtime**: `Node`
   - **Build Command**: `npm install`
   - **Start Command**: `node server.js`
   - **Health Check Path**: `/api/health`
5. Click **Create Web Service**.
6. Copy your live Render URL once deployed, for example:
   `https://prohor-backend.onrender.com` (check `/api/health` in your browser to confirm `{"ok":true}`).

> **Note:** On Render's free tier, services sleep after 15 minutes of inactivity and wake in ~30s on the first request. While sleeping, the Vercel frontend automatically uses its bundled snapshots plus live browser weather/forex/crypto feeds.

---

## Step 2: Update the Render URL for Vercel

If Render gave you a URL different from `https://prohor-backend.onrender.com` (for example `https://prohor-backend-1a2b.onrender.com`), update the `destination` in:
- `vercel.json` (or `G:\Prohor\Frontend\vercel.json`):
  ```json
  {
    "source": "/api/(.*)",
    "destination": "https://YOUR-RENDER-URL.onrender.com/api/$1"
  }
  ```

---

## Step 3: Deploy the Frontend on Vercel

### Option A: Deploy via GitHub on Vercel Dashboard (Recommended)
1. Push your updated `vercel.json` to GitHub:
   ```powershell
   cd G:\Prohor\Prohor-Git-Repo
   git add .
   git commit -m "Configure Render backend + Vercel frontend"
   git push -u origin main
   ```
2. Open [Vercel Dashboard](https://vercel.com/new) → **Import Git Repository** → select **`Prohor`**.
3. Settings are read from `vercel.json` (`Build Command`: `npm run build`, `Output Directory`: `public`, `.vercelignore` excludes serverless `/api` so `/api/*` routes cleanly to Render).
4. Click **Deploy** and attach your custom domain under **Project Settings → Domains**.

### Option B: Direct Folder Deploy from `G:\Prohor\Frontend` (Vercel CLI)
Vercel does not use a browser zip drag-and-drop like Netlify Drop; to upload `G:\Prohor\Frontend` directly from your computer:
```powershell
npm install -g vercel
cd G:\Prohor\Frontend
vercel login
vercel --prod
```
Accept the prompts (`Link/Create project`, directory `./`), and Vercel uploads `G:\Prohor\Frontend` + `vercel.json` directly to a live `.vercel.app` URL.

---

## Tip: Change the Render Backend URL Without Redeploying
With the Vercel CLI, you can manage the proxy route dynamically at any time:
```powershell
vercel routes add "Render API Proxy" `
  --src "/api/:path*" --src-syntax path-to-regexp `
  --action rewrite --dest "https://YOUR-RENDER-URL.onrender.com/api/:path*" --yes
vercel routes publish
```
