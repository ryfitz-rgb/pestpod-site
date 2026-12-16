# pestpod.ai: static marketing site

Plain HTML + CSS. No framework, no build step. This replaces the Squarespace site.

- `index.html` and `<page>/index.html`: every live Squarespace URL is kept the same (`/how-it-works`, `/services-store`, `/faq`, `/blog/<slug>`, `/terms-and-conditions`, `/privacy-page`, `/opt-in`, `/optin/<tech>`).
- `assets/`: CSS, logo (transparent PNG), favicons, Open Graph image.
- `render.yaml`: free Render Static Site, publish path `.`, plus 301 redirects for retired Squarespace product URLs.
- The per-tech opt-in forms (`/optin/ryan`, `/optin/blain`) POST to `https://pestpod-sms-webhook.onrender.com/api/v1/optin`. That API only accepts browser requests from `https://www.pestpod.ai` and `https://pestpod.ai` (CORS), so the forms only submit successfully once the site is on the real domain.

## Render settings (if creating the service by hand)
- Type: Static Site, free plan
- Build command: `echo "static site, no build"` (or leave blank)
- Publish directory: `.`
- Redirects: see `render.yaml` routes

Generated from `/workspace/pestpod/site-build/build.py` (scraped live content + approved copy). Pages can also be edited directly.
