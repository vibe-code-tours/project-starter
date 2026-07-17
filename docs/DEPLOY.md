# Deploy — get your app live from `main`

Goal: every push to `main` updates your live site automatically. Pick **one** path
below based on your stack. Do it once; after that, merging a PR = shipping.

---

## Step 0 — which path? (30-second rubric)

1. **Do you have a server?** (an `api/` folder, a Node `server.js`, a Python
   `main.py`/`requirements.txt`, or a database)
   - **Yes** → you need a host that runs code → **Path B (Vercel/Netlify).**
     GitHub Pages *cannot* run a server.
2. No server — what's the frontend?
   - **Vite / plain HTML / React-SPA / Vue / Svelte** (builds to `dist/` or `build/`) →
     **Path A (GitHub Pages).** Simplest, in-repo, free.
   - **Next.js** → default Next needs a server → **Path B (Vercel).** Zero-config.
     (Only use Pages if you set `output: 'export'` — see Traps.)

> Rule of thumb: **static site → Pages. Anything with a server or Next.js → Vercel/Netlify.**

---

## Path A — GitHub Pages (static sites)

Best for: Vite, plain HTML/CSS/JS, static React/Vue/Svelte builds.

1. Copy [`deploy.yml`](.github/workflows/deploy.yml) into `.github/workflows/` (this
   template already ships it). It auto-detects your build output
   (`dist/ build/ out/ public/ _site/` or a root `index.html`).
2. GitHub → **Settings → Pages → Source = "GitHub Actions".**
   (The workflow tries to enable this for you; if it's greyed out, set it by hand.)
3. Push to `main`. Actions builds and publishes. Your URL:
   `https://vibe-code-tours.github.io/team-NN-app/`
4. **Nothing to deploy yet?** The workflow stays green and skips — safe on day one.

No external account. No app-approval. Free unlimited on public repos.

---

## Path B — Vercel / Netlify (server apps: Next.js, APIs, databases, full-stack)

Best for: Next.js, Node/Python backends, monorepos with an `api/`, anything with a DB.

1. Sign in with GitHub at **vercel.com** (Next.js/full-stack) or **netlify.com**.
2. **Import** your `team-NN-app` repo.
3. **First-time only:** connecting installs a GitHub App on the org. An org owner
   approves it once — ping staff in `#help` if you hit an approval wall.
4. Set the **Root Directory** if your app is in a subfolder
   (e.g. `sonicsavor/`, `SoulScript/`, `apps/web/`). ← #1 cause of failed builds.
5. Add secrets in the **host's** Environment Variables UI (Vercel/Netlify) — **not**
   in code, **not** in GitHub Secrets (those are for Actions only).
6. Push to `main` → auto-deploy. Every PR gets a preview URL too.

Already have a `netlify.toml`? You're on Netlify — keep all build config **in that
file** (version-controlled), don't also set it in the Netlify UI (they conflict).

---

## Security — turn these on (5 min, all teams)

The template already ships `security.yml` (gitleaks + semgrep) and `dependabot.yml`.
Add:

- **Settings → Code security → Secret scanning → Push protection = ON.**
  Blocks a commit containing a detected key *before* it lands. Single biggest
  protection for AI-generated code.
- **Never commit `.env`.** Real keys go in the host's env-vars UI (Path B) or GitHub
  Actions Secrets (Path A workflows). `.env.example` (no real values) is fine to commit.
- **Merge Dependabot PRs weekly.** That habit *is* the security. Free on every repo.

---

## Packages

- **Commit your lockfile** (`package-lock.json` / `pnpm-lock.yaml` / `requirements.txt`).
  It's what makes CI and deploy reproducible. Never `.gitignore` it.
- **Monorepo?** (workspaces / Turbo) — tell your host which app to build via Root
  Directory + Build Command. One repo can deploy multiple apps as separate projects.

---

## Traps (read if your build fails)

- **Next.js on Pages** needs `output: 'export'` in `next.config.js` (kills SSR + API
  routes) *and* `basePath: '/team-NN-app'` or every asset link 404s. Easier: use Vercel.
- **Subfolder app** (`sonicsavor/`, `SoulScript/`, `app/ReVive/Frontend/`) → set the
  host's **Root Directory** to that folder.
- **Wrong secrets location** → GitHub Secrets ≠ Vercel/Netlify env vars. Server runtime
  reads the host's env vars.
- **`netlify.toml` + UI both set** → they fight. Keep config in the file.
