# Hand & Face Tracking Particle Projects

Two browser-based projects inspired by the reels — both use **MediaPipe Tasks Vision**
(Google's free, open-source, client-side ML library). No API keys, no paid services,
no backend server needed. Everything runs in the user's browser using their webcam.

```
hand-tracking-projects/
├── particle-storm/
│   └── index.html        ← hand-controlled particle sphere
├── face-particle-filter/
│   └── index.html        ← face-tracking particle mask
└── README.md
```

## What each project does

**Particle Storm** — a swirling particle sphere. Show one hand and it drifts with you;
show two hands and the distance between your palms controls how big the sphere gets
(spread hands apart → sphere expands, bring them together → it shrinks).

**Face Particle Filter** — tracks 468 points of your face in real time and draws a
particle at each one, layered faintly over your webcam feed, so the particles move
with your expressions.

## Cost & resources — 100% free

| Need | Cost |
|---|---|
| MediaPipe hand/face models | Free, Google-hosted, loaded via CDN |
| Hosting while developing | Free (`localhost`) |
| Public hosting later | Free (GitHub Pages) |
| Tools | Free (VS Code, Chrome, GitHub account) |

The only requirement: **it must run on `http://localhost` or `https://`** — browsers
block webcam access on plain `file://` pages. That's what the local server step below is for.

## Time estimate

| Task | Time (beginner) | Time (some JS experience) |
|---|---|---|
| Environment setup (editor, local server, test webcam) | 20–30 min | 10 min |
| Get Particle Storm running as-is | 15–30 min | 5–10 min |
| Get Face Particle Filter running as-is | 15–30 min | 5–10 min |
| Tweak/customize (colors, particle count, shapes) | 1–2 hrs | 30–60 min |
| Push to GitHub + enable GitHub Pages | 15–20 min | 10 min |
| **Total for both, working + customized** | **~3–4 hrs** | **~1.5–2 hrs** |

You can realistically have both live on the internet in one evening.

## Run it locally

You need any tiny local server — opening the HTML file directly won't get camera access.

**Option A — Python (already on most machines):**
```bash
cd hand-tracking-projects/particle-storm
python3 -m http.server 8000
```
Then open `http://localhost:8000` in Chrome.

**Option B — VS Code:**
Install the free "Live Server" extension → right-click `index.html` → "Open with Live Server."

**Option C — Node:**
```bash
npx serve .
```

Do the same for `face-particle-filter/`.

Allow camera access when the browser prompts you.

## Push to GitHub

```bash
cd hand-tracking-projects
git init
git add .
git commit -m "Hand and face tracking particle experiments"
git branch -M main
git remote add origin https://github.com/<your-username>/<your-repo-name>.git
git push -u origin main
```

## Host it live for free (GitHub Pages)

1. On GitHub, go to your repo → **Settings → Pages**
2. Under "Branch," choose `main` and `/root`, save
3. Your site appears at `https://<your-username>.github.io/<your-repo-name>/particle-storm/`
   (and same pattern for `face-particle-filter/`)

No server, no hosting bill, no expiration.

## Ideas to make it your own (once it's running)

- Swap the circle particle layout in Particle Storm for other shapes (heart, star, text)
- Change particle color palette to match your brand/aesthetic
- In Face Particle Filter, only draw particles on certain face regions (eyes, lips) instead of all 468 points, for a lighter/cleaner look
- Add a pinch gesture (thumb + index finger distance) to trigger a color change or "explosion" effect
- Record the canvas as a video/gif to repost, like the original reels did

## Troubleshooting

- **Black screen / no camera prompt** → make sure you're on `localhost` or `https`, not `file://`
- **"Error: ... GPU"** → the code defaults to GPU delegate; if your machine doesn't support it, change `delegate: "GPU"` to `delegate: "CPU"` in the JS (slightly slower but works everywhere)
- **Choppy performance** → lower `NUM_PARTICLES` in Particle Storm, or reduce canvas resolution
