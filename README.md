# Azra Görür — Portfolio

Vintage-editorial portfolio built with React + Vite + TypeScript. No backend, no paid dependencies.

## Edit content
Everything lives in `src/data/content.ts` (profile, contact, experience, projects, skills, education, activities).
Empty contact/case-study fields show a visible "add me" note, never a fake link. Put your photo in `public/` and set `profile.photo`.

## Run locally
1. Install Node.js 20+
2. `npm install`
3. `npm run dev` (open the printed local URL)
4. `npm run build` to test the production build

## Publish on GitHub Pages
1. Create an empty repository on github.com (e.g. `portfolio`).
2. In this folder: `git init && git add . && git commit -m "first commit"`
3. `git branch -M main && git remote add origin https://github.com/<user>/portfolio.git && git push -u origin main`
4. On GitHub: Settings → Pages → Source: **GitHub Actions**.
5. The included workflow builds and deploys on every push to `main`. Site: `https://<user>.github.io/portfolio/`
