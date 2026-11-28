# Deployment Guide

## Option A — GitHub Pages test hosting

1. Create a GitHub repository, for example `cricmind`.
2. Push this folder as the repository root on branch `main`.
3. In GitHub: Settings → Pages → Build and deployment → Source: GitHub Actions.
4. The included workflow `.github/workflows/pages.yml` deploys the site.
5. Open the Pages URL shown in the Actions run / Pages settings.

## Option B — Hostinger after testing

1. In Hostinger hPanel, open Websites → your domain → File Manager.
2. Open `public_html`.
3. Upload the contents of this folder into `public_html` (not the outer folder itself).
4. Make sure `index.html` is directly inside `public_html`.
5. Replace `https://cricmind.example` in `sitemap.xml` and `robots.txt` with your real domain.
6. Test homepage, Analytics Lab, Compare Players, Data, Roadmap, About, and a wrong URL for the 404 page.

## Full SaaS backend note

GitHub Pages and Hostinger shared static hosting can host this public website. The full CricMind backend needs FastAPI + PostgreSQL + Redis + workers, so use a VPS/backend host for the SaaS API and connect this frontend to it later.
