# NFL on FOX — Season Intelligence Hub

> **FOX Sports Digital · Internal Use Only · Season 2025–26**

A static web application for internal sponsorship analytics, content recaps, and 2026 planning.

---

## Deploy via Vercel

### Option A — Connect GitHub Repo (Recommended)

1. Push this repo to GitHub (public or private)
2. Go to [vercel.com](https://vercel.com) → **Add New Project**
3. Import the GitHub repository
4. Vercel will auto-detect the static site — **no build settings needed**
5. Click **Deploy**

On every `git push` to `main`, Vercel will automatically redeploy.

### Option B — Vercel CLI

```bash
npm i -g vercel
cd nfl-fox-hub
vercel
```

Follow the prompts. Select **no framework** when asked.

---

## Project Structure

```
nfl-fox-hub/
├── index.html          ← Home / hub entry point
├── dashboard.html      ← 2025 Sponsor Dashboard (interactive)
├── recap.html          ← Season Content Recap
├── strategy.html       ← 2026 Strategy Hub
├── platform.html       ← Platform Analysis (in progress)
├── content.html        ← Content Intelligence (in progress)
├── vercel.json         ← Routing + cache headers
├── .gitignore
├── assets/
│   ├── css/
│   │   └── shared.css  ← Shared design system
│   ├── images/         ← Brand assets (FOX, NFL, Cleatus, etc.)
│   └── gifs/
│       └── README.txt  ← GIF slot naming guide
```

---

## Adding GIFs

1. Drop your `.gif` file into `assets/gifs/`
2. Name it exactly as shown in `assets/gifs/README.txt`
3. Open the relevant HTML file, find the `ACTIVATE` comment inside the gif slot
4. Replace the placeholder div with:
   ```html
   <img src="assets/gifs/your-file.gif" alt="Description">
   ```
5. Commit and push — Vercel redeploys automatically

---

## Adding New Pages

Each new page follows this pattern:

```html
<link rel="stylesheet" href="assets/css/shared.css">
```

Copy the topbar and footer blocks from `recap.html`. Build page sections using `.section`, `.card`, and `.reveal` classes from `shared.css`.

Add the new page route to `vercel.json` under `"routes"`.

---

## URL Structure

| Path | Page |
|------|------|
| `/` | Home Hub |
| `/dashboard` | 2025 Sponsor Dashboard |
| `/recap` | Season Content Recap |
| `/strategy` | 2026 Strategy Hub |
| `/platform` | Platform Analysis |
| `/content` | Content Intelligence |

---

*FOX Sports Digital · NFL on FOX Social Sponsorship Intelligence · Internal*
