# CricMind Website

Launch-ready static website for CricMind. It can be hosted on GitHub Pages for testing and moved to Hostinger static hosting after testing.

## Pages

- `index.html` — homepage
- `analytics.html` — batting/bowling calculators
- `compare.html` — player comparison calculator using user-entered verified numbers
- `data.html` — data sources and licensing
- `roadmap.html` — Stage 1 roadmap
- `about.html` — about page
- `404.html` — not found page

## Important scope note

This is the public launch website. The full CricMind SaaS backend (FastAPI, PostgreSQL, Redis, ingestion jobs, auth, subscriptions, licensed live data) is a separate Stage 1 backend build and must be hosted on a backend-capable server/VPS, not GitHub Pages.

## Before production

Replace `https://cricmind.example` in `sitemap.xml` and `robots.txt` with the final domain.
