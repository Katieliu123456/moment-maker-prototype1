# New Model Z Launch — Moment Maker Prototype

Interactive high-fidelity prototype for the **TikTok Moment Maker** ad campaign console, themed for an automotive new vehicle launch.

## Live Preview

After deploying, visit:
```
https://<your-github-username>.github.io/moment-maker-prototype/
```

## Features

- **6-step campaign wizard**: Campaign Setup → Placements → Audience → Creative → Measurement → Review
- **Goal-driven budget allocation**: auto-splits budget across ad formats based on weighted optimization goals
- **AI-recommended audience packs & keywords**: tailored for automotive launches
- **Interactive controls**: sliders, toggles, goal editor, ad format selector
- **Real-time sidebar**: projected reach, impressions, frequency, placement mix

## One-Click Deploy to GitHub Pages

### Option A: GitHub UI (easiest)

1. Create a new repository on GitHub (e.g. `moment-maker-prototype`)
2. Upload all files from this folder
3. Go to **Settings → Pages → Source** → select `main` branch, `/ (root)` folder
4. Click **Save** — your site will be live in ~1 minute

### Option B: Command Line

```bash
# 1. Init & push
cd github-deploy
git init
git add .
git commit -m "feat: New Model Z Launch prototype"
git branch -M main
git remote add origin https://github.com/<YOUR_USERNAME>/moment-maker-prototype.git
git push -u origin main

# 2. Enable GitHub Pages (via GitHub CLI)
gh repo edit --enable-pages --pages-branch main --pages-path /
```

### Option C: GitHub Actions (auto-deploy on push)

This repo includes `.github/workflows/deploy.yml` — just push to `main` and it auto-deploys.

## Tech Stack

- Pure HTML / CSS / vanilla JavaScript
- Zero dependencies, zero build step
- Single `index.html` file (~58 KB)

## License

Internal prototype — not for public distribution.
