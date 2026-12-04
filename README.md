# Edge Prize

Static rebuild of edgeprize.org, originally built in Webflow by Applied Alchemy.
Markup, CSS and the interactions runtime are the published Webflow output, re-pathed
to be self-hosted. No build step: the repository root is the site.

- `index.html` — the page
- `css/edge-prize.css` — site styles
- `js/` — jQuery 3.5.1 and the Webflow interactions runtime (scroll/load animations, nav)
- `assets/` — images, SVGs, background videos (MP4 + WebM) and posters
- `assets/fonts/` — Avenir Next LT Pro and P22 Mackinac (licensed; see the folder README)
- `vercel.json` — long-lived caching for `/assets`

Live third-party embeds: the Hylo map and a YouTube video. The Typeform "Nominate" and "Apply" buttons from the original were removed.

Local preview: `python3 -m http.server` then open http://localhost:8000
