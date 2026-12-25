# Notes for agents working in this repository

## What this is

A single-page, static app: `public/index.html` holds the entire UI and logic
(≈6,000 lines: HTML skeleton, CSS in `<style>`, and one big `<script>` with a
`state` object, `render*()` functions per screen, and an i18n dictionary).
There is no framework, no bundler, no backend and no database.

## Running and verifying

```bash
docker compose -f docker-compose.base44.yml up -d --build
curl -s -o /dev/null -w '%{http_code}\n' http://localhost:3000/   # expect 200
```

- nginx serves `public/` from a bind mount; `docker/nginx.conf` disables caching
  so a reload always shows the current file. Nothing needs restarting after an
  edit to `public/index.html`.
- No test suite, linter or type checker exists. Verification is manual: load the
  page, and drive the screens through the bottom dock (`#dock-apps`,
  `#dock-explore`, `#dock-jobs`, `#dock-vault`) and the header buttons.
- The app starts on a splash screen (`#splash-screen`) with a chime; it dismisses
  itself, and the main shell is `#app-shell` with content in `#main-content`.

## Quirks

- Tailwind, Lucide and Google Fonts load from CDNs, so the page needs internet in
  the browser to look right. Without it the markup still renders, unstyled.
- The page is a mobile-width shell (`max-width: 448px`) centered on desktop — that
  is the intended design, not a responsive bug.
- Brand images are embedded as base64 data URIs inside `public/index.html`; the
  logo file in `public/assets/` is used for the favicon.
