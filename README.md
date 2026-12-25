# AMINO GROUP — منظومة التأشيرات والإقامات والتوظيف العالمي

A self-contained Arabic (RTL) mobile-style web app for AMINO GROUP: visa and
residency applications, global job matching, an explore hub with Schengen /
Armenia / Georgia guides, a document vault, a CV builder, a cost calculator and
an assistant chat.

The whole app lives in one static page, `public/index.html` — no build step, no
server code, no database. All state lives in the page itself.

- `public/index.html` — the app (markup, styles and logic in one file)
- `public/assets/amino-group-logo.png` — brand logo (favicon / touch icon)

Runtime dependencies come from CDNs and load in the browser: Tailwind (CDN
build), Lucide icons and Google Fonts (IBM Plex Sans Arabic / Inter).

## Run locally

```bash
docker compose -f docker-compose.base44.yml up -d
```

Open http://localhost:3000. The `public/` folder is bind-mounted into nginx, so
edits to `public/index.html` appear on reload — there is no build or watcher.

Stop it with:

```bash
docker compose -f docker-compose.base44.yml down
```

## Deploy

The app is static, so any static host works — it just has to serve the `public/`
folder as the site root.

- **GitHub Pages** (configured here): `.github/workflows/pages.yml` publishes
  `public/` to Pages on every push to `main`. The workflow enables Pages the
  first time it runs; if the repository blocks that, turn Pages on once under
  Settings → Pages → Source: GitHub Actions, then re-run the workflow. The site
  is served under `/<repository-name>/`, which is why asset paths in
  `public/index.html` stay relative.
- **Any web server / container**: serve `public/` with nginx — `docker/nginx.conf`
  is the ready configuration (`listen 3000`, no caching).
