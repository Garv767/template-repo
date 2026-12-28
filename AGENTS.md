# Workspace Agent Instructions

---

## Project Demo Media (`/demo?portfolio`)

Deployed projects can expose a `/demo?portfolio` endpoint so portfolio project cards automatically display a live photo, GIF, or muted looping video instead of the fallback cover image. Clicking the media opens `{homepage_url}/demo?portfolio` in a new tab.

### Response Contract
- **URL:** `{homepage_url}/demo?portfolio`
- **Methods:** Must support `HEAD` (or `GET` with `Range: bytes=0-0` if `HEAD` returns `405`).
- **Status & Content-Type:** HTTP `200` (or `206` for range-streamed video) with `Content-Type` starting with `image/` (`image/png`, `image/jpeg`, `image/webp`, `image/gif`) or `video/` (`video/mp4`, `video/webm`).
- **No HTML fallback:** Do **not** return `200 text/html` (e.g. an SPA `index.html` catch-all), or the card will fall back to the default cover image.
- **Asset placement:** Store the media file in `public/` (e.g. `public/demo.mp4`, `public/demo.gif`, or `public/demo.png`).

---

### Setup by Stack

#### 1. Next.js (App Router) — `app/demo/route.ts`
Place your asset at `public/demo.mp4` (or `.webm`, `.gif`, `.webp`, `.png`, `.jpg`):

```ts
import { NextRequest, NextResponse } from 'next/server';
import fs from 'fs';
import path from 'path';

const CANDIDATES = [
  { file: 'demo.mp4', type: 'video/mp4' },
  { file: 'demo.webm', type: 'video/webm' },
  { file: 'demo.gif', type: 'image/gif' },
  { file: 'demo.webp', type: 'image/webp' },
  { file: 'demo.png', type: 'image/png' },
  { file: 'demo.jpg', type: 'image/jpeg' },
];

function findDemoAsset() {
  for (const item of CANDIDATES) {
    const fullPath = path.join(process.cwd(), 'public', item.file);
    if (fs.existsSync(fullPath)) {
      return { ...item, fullPath, size: fs.statSync(fullPath).size };
    }
  }
  return null;
}

export async function HEAD() {
  const asset = findDemoAsset();
  if (!asset) return new NextResponse(null, { status: 404 });

  return new NextResponse(null, {
    status: 200,
    headers: {
      'Content-Type': asset.type,
      'Content-Length': String(asset.size),
      'Accept-Ranges': 'bytes',
      'Cache-Control': 'public, max-age=3600',
    },
  });
}

export async function GET(req: NextRequest) {
  const asset = findDemoAsset();
  if (!asset) return new NextResponse('Demo asset not found', { status: 404 });

  const range = req.headers.get('range');
  if (range && asset.type.startsWith('video/')) {
    const [startStr, endStr] = range.replace(/bytes=/, '').split('-');
    const start = parseInt(startStr, 10) || 0;
    const end = endStr ? Math.min(parseInt(endStr, 10), asset.size - 1) : asset.size - 1;
    const chunkSize = end - start + 1;
    const stream = fs.createReadStream(asset.fullPath, { start, end });

    return new NextResponse(stream as unknown as ReadableStream, {
      status: 206,
      headers: {
        'Content-Range': `bytes ${start}-${end}/${asset.size}`,
        'Accept-Ranges': 'bytes',
        'Content-Length': String(chunkSize),
        'Content-Type': asset.type,
        'Cache-Control': 'public, max-age=3600',
      },
    });
  }

  const buffer = fs.readFileSync(asset.fullPath);
  return new NextResponse(buffer, {
    status: 200,
    headers: {
      'Content-Type': asset.type,
      'Content-Length': String(asset.size),
      'Accept-Ranges': 'bytes',
      'Cache-Control': 'public, max-age=3600',
    },
  });
}
```

> If the app also has a UI page at `/demo`, route `/demo` to `/api/demo` only when `?portfolio` is present using `has: [{ type: 'query', key: 'portfolio' }]` in `next.config.js`.

#### 2. Next.js (Pages Router) — `next.config.js` + `pages/api/demo.js`
1. Add a conditional rewrite in `next.config.js`:
   ```js
   async rewrites() {
     return [
       {
         source: '/demo',
         has: [{ type: 'query', key: 'portfolio' }],
         destination: '/api/demo',
       },
     ];
   }
   ```
2. Create `pages/api/demo.js` serving `public/demo.mp4` (or `.gif` / `.png`) for `HEAD` and `GET` (including `206` Range headers for video).

#### 3. Vite / Static SPA (Vercel or Netlify)
Add the `/demo?portfolio` rule **above** the SPA `index.html` catch-all:

- **Vercel (`vercel.json`):**
  ```json
  {
    "rewrites": [
      {
        "source": "/demo",
        "has": [{ "type": "query", "key": "portfolio" }],
        "destination": "/demo.mp4"
      },
      { "source": "/(.*)", "destination": "/index.html" }
    ]
  }
  ```
- **Netlify (`netlify.toml`):**
  ```toml
  [[redirects]]
    from = "/demo"
    to = "/demo.mp4"
    status = 200
    force = true
    query = { portfolio = "" }

  [[redirects]]
    from = "/*"
    to = "/index.html"
    status = 200
  ```

#### 4. Express / Node.js
```js
const path = require('path');
const fs = require('fs');

app.all('/demo', (req, res, next) => {
  if (!('portfolio' in req.query)) return next();
  const filePath = path.join(__dirname, 'public', 'demo.mp4'); // or demo.gif / demo.png
  if (!fs.existsSync(filePath)) return res.status(404).end();
  return res.sendFile(filePath);
});
```

#### 5. Go (`net/http` or `chi`)
```go
func DemoHandler(w http.ResponseWriter, r *http.Request) {
	if !r.URL.Query().Has("portfolio") {
		http.NotFound(w, r)
		return
	}
	w.Header().Set("Cache-Control", "public, max-age=3600")
	http.ServeFile(w, r, "./public/demo.mp4") // supports HEAD, GET, Range, and Content-Type
}
```

### Verification
```bash
curl -I "https://<deployed-domain>/demo?portfolio"
```
Expected: `HTTP/2 200` (or `206`) with `content-type: image/...` or `content-type: video/...`.


---

## Creating a Project Brag Video (`/brag-slim`)

When generating a demo/launch video for a project in this workspace:

- **Format & Duration:** `1920×1080` (`landscape`), `30fps`, `40–45 seconds`.
- **1:1 Deployed UI Accuracy:** Inspect the actual page components and `docs/` screenshots so every page in the video is shown **separately** and matches its real layout, headings, columns, and charts (never merge separate pages into one combined mockup).
- **Consistent App Shell:** Keep the exact full navigation sidebar, top header bar, and persistent footer consistent across every UI scene.
- **Smooth, Varied Transitions:** Never use abrupt snap-cuts or muddy overlapping crossfades. Use distinct `0.65s–0.8s` transitions between scenes (depth fade-in, horizontal slide, vertical curtain slide, 2-stage 3D flip with zero double-exposure, circular iris expand, diagonal wipe, and zoom-out settle).
- **"What & How" Narrative Cards:** Include a clean bottom bar below the app window (never overlapping UI) explaining *what* the module does and *how* it works under the hood, held long enough to read.
- **Clean UI:** Do not include cheesy synthetic status tags (e.g., `"System Online"`, `"DB: Connected"`, `"LIVE // DB-PROD"`).
- **Deliverables & README:**
  - Output `brag-output/brag.mp4` (with the best settled frame baked as `brag-output/brag.jpg` at frame 0) and `brag-output/share-copy.txt`.
  - Generate a lightweight **highlight GIF** (`brag-output/brag-preview.gif`, ~300–500 KB, starting directly on the UI with no dark intro delay) and embed it in `README.md` linked to the raw `.mp4` so it auto-plays immediately on GitHub.
  - Copy `brag.mp4` to `public/demo.mp4` (or `public/demo/brag.mp4`) if wiring `/demo?portfolio` and/or the webapp's demo page (with `controlsList="nodownload"` and `disablePictureInPicture`).
  - Keep intermediate build files (`brag-output/work/`) out of git via `.gitignore`.

---

## GitHub Environment Variables & Workflow Secrets

Follow this convention when syncing `.env` files to GitHub:

1. **Backup all `.env` keys in `Local` Environment Variables (not Secrets):**
   - Push every key from local `.env` files to **Settings → Environments → `Local` → Environment variables** (`gh variable set <KEY> --env Local`).
2. **Workflow-used keys go in Repository Secrets (not inside an Environment job):**
   - Any variable referenced by a GitHub Actions workflow must **also** be added as a **Repository Secret** (`gh secret set <KEY>`).
   - Do **not** set `environment: Local` on workflow jobs—running a workflow under an environment creates a `Local` entry in GitHub's **Deployments** UI, whereas repository secrets keep the Deployments UI clean and still mask values in workflow logs.
3. **Update both places together:**
   - Whenever a variable used by a workflow changes, update it in **both** `Local` Environment Variables and Repository Secrets.

---

## Environment Variables & Secrets on GitHub

Never commit `.env`, `.env.local`, or raw API keys to Git. Always keep `.env*` in `.gitignore` and commit a `.env.example` with empty placeholder keys.

### Secrets vs. Variables
- **Secrets** (`secrets.*`): Encrypted values for API keys, database URLs, and tokens (masked in logs).
- **Variables** (`vars.*`): Non-sensitive configuration values such as `NODE_ENV`, public URLs, or feature flags.

### 1. Via GitHub Web UI
1. Open your repository on GitHub → **Settings** → **Secrets and variables** → **Actions**.
2. Choose the **Secrets** tab (or **Variables** tab).
3. Click **New repository secret** (or **New repository variable**), enter the `NAME` and `VALUE`, and save.
   - For environment-specific values (e.g. `production`, `staging`), add them under **Settings** → **Environments**.

### 2. Via GitHub CLI (`gh`)
- **Set a single secret or variable:**
  ```bash
  gh secret set DATABASE_URL --body "postgres://..."
  gh variable set NEXT_PUBLIC_API_BASE --body "/api"
  ```
- **Bulk-import from a local `.env` file:**
  ```bash
  gh secret set -f .env.local
  ```
- **List configured secrets / variables:**
  ```bash
  gh secret list
  gh variable list
  ```

### 3. Using Them in GitHub Actions (`.github/workflows/*.yml`)
```yaml
jobs:
  build:
    runs-on: ubuntu-latest
    env:
      DATABASE_URL: ${{ secrets.DATABASE_URL }}
      NEXT_PUBLIC_SITE_URL: ${{ vars.NEXT_PUBLIC_SITE_URL }}
    steps:
      - uses: actions/checkout@v4
      - run: npm ci && npm run build
```

---

## Launch Video (`/brag` → `/demo?portfolio`)

Use the `/brag` skill to generate a 15–25s landscape (`1920x1080`) launch video for the project and wire it directly to `/demo?portfolio`:

1. **Generate the video:** Run `/brag` in the project workspace (use `--format landscape` for portfolio card aspect ratio; optional `--tone polished` or `--no-music`).
2. **Locate the output:** `/brag` renders `brag-output/brag.mp4` (or `brag-output-<timestamp>/brag.mp4`) with the best poster frame baked into frame 0.
3. **Wire to `/demo?portfolio`:**
   ```bash
   cp brag-output/brag.mp4 public/demo.mp4
   ```
4. **Keep repo clean:** Add `brag-output*/` to `.gitignore` so intermediate composition/render artifacts aren't committed, and commit only `public/demo.mp4` (along with your `/demo?portfolio` route/rewrite).
