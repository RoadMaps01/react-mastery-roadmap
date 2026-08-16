# React — Complete Beginner to Mastery

An interactive, single-page, day-by-day roadmap: **182 days / 26 weeks**, starting from zero — no HTML/CSS/JS assumed — through Prerequisites → Beginner → Intermediate → Advanced → Mastery React. Curated with the best current YouTube channels (Kevin Powell, The Net Ninja, Traversy Media, Codevolution, Web Dev Simplified) and official docs at every step. Same format as the companion Python and MySQL roadmaps. No build step, no dependencies.

## 🚀 Deploy to GitHub Pages (2 minutes)

**Option A — using the GitHub website (no git required):**

1. Go to [github.com/new](https://github.com/new) and create a new repository (e.g. `react-roadmap`).
2. Click **Add file → Upload files**, drag in everything from this folder (`index.html`, `.nojekyll`, `LICENSE`, `.gitignore`), and commit.
3. Go to **Settings → Pages**.
4. Under **Build and deployment → Source**, choose **Deploy from a branch**.
5. Branch: `main`, folder: `/ (root)` → **Save**.
6. Wait ~1 minute, refresh — your live URL appears at the top of that page:
   `https://<your-username>.github.io/<repo-name>/`

**Option B — using git from your terminal:**

```bash
cd react-mastery-roadmap
git init
git add .
git commit -m "Add interactive React mastery roadmap"
git branch -M main
git remote add origin https://github.com/<your-username>/<repo-name>.git
git push -u origin main
```
Then set up Pages as in steps 3–6 above.

## 🔗 Want all three roadmaps on one site?

Drop this `index.html` into an existing roadmap repo as `react.html` (rename it on upload). Do the same for the MySQL one as `mysql.html`, and you'll have all three live under one repo:
```
https://<your-username>.github.io/<repo-name>/           (Python)
https://<your-username>.github.io/<repo-name>/mysql.html
https://<your-username>.github.io/<repo-name>/react.html
```
Say the word if you'd like a small nav bar wired up linking all three together.

## 🖥️ Preview locally first (optional)

```bash
python3 -m http.server 8000
# then visit http://localhost:8000
```

## 📌 How progress tracking works

Progress saves instantly to your browser's `localStorage` — per browser, per device, nothing sent anywhere.

## 🧭 Why this curriculum is built the way it is

- **Create React App is deprecated** — this roadmap uses **Vite** for plain React projects.
- **Next.js's App Router** (not the old Pages Router) is taught, since it's the current default for any new Next.js project in 2026.
- **Zustand + TanStack Query** are taught for state/data — the 2026 default combo — rather than defaulting straight to Redux.
- **Vitest + React Testing Library** are taught for testing, the current standard for Vite-based projects (faster and more widely adopted than Jest for new React apps).

## ✏️ Customizing the curriculum

All content lives in one JSON blob near the bottom of `index.html`:
```html
<script id="roadmap-data" type="application/json"> ... </script>
```
Edit it directly, keep `day` numbers sequential 1–182, reload. No build step.

## License

MIT.
