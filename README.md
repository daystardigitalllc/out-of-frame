# Out of Frame

Static website for **Out of Frame**: independent wedding film & post-production studio, Springfield, TN.
Plain HTML/CSS/JS, no build step. Works on GitHub Pages, Netlify, Cloudflare Pages, or any host.

## Edit settings
Everything configurable lives in [`js/config.js`](js/config.js):

| Setting | What it does |
|---|---|
| `reel` | Highlight tiles (preview files in `video/`, plus where the full YouTube film starts when clicked) |
| `depositUrl` | Stripe **Payment Link** for deposits. Empty = button becomes "Call To Reserve" |

## Run locally
```
python -m http.server 8000
```
Then open http://localhost:8000.

## Deploy (GitHub Pages)
Repo Settings → Pages → Deploy from branch `main` / root.

## Video files
`video/hero.mp4` is the hero loop (film clips 0:05-0:10, 2:01-2:06, 4:05-4:10, 5:55-6:00). The full 1080p source is git-ignored (too large for GitHub).

## Inquiry form
The form posts to `/api/contact`, which sends through the DayStar mail service (Amazon SES, from forms@mail.daystardigital.co, Reply-To the visitor). The files were made by `scripts/forms-starter.mjs` in daystar-site; do not edit `functions/api/contact.js` or `functions/_shared/dsform.js` by hand. The only variable is the secret `DS_LEAD_SECRET`, set by the CRM (Agency > Website forms). Recipients are set there too.
