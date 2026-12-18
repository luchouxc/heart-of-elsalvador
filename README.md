# Heart of El Salvador — one-page website

A lightweight static website built with HTML, CSS and vanilla JavaScript. No build step, framework, package manager or server-side code is required.

## Run locally

Open `index.html` in a browser, or run a local static server from this directory:

```bash
python3 -m http.server 8080
```

Then visit http://localhost:8080.

## Deploy to Cloudflare Pages (Git integration)

1. Create a GitHub repository and upload the contents of this folder (keep `index.html` at the repository root).
2. In Cloudflare, open **Workers & Pages → Create → Pages → Connect to Git**.
3. Select the GitHub repository and production branch.
4. Set **Framework preset** to `None`.
5. Leave **Build command** empty and set **Build output directory** to `/`.
6. Save and deploy. Every push to the production branch will trigger a new deployment.

No environment variables or build command are needed.

## Before promoting the site

- Confirm the flyer-listed price of **$30 per person**, the 50% deposit requirement, included services and payment methods are still current.
- Confirm tour availability and dates. The original flyer lists Monday–Wednesday, December 21–23 without a year; the website presents these as a sample itinerary rather than upcoming dated departures.
- Confirm the WhatsApp number and email address.
- Replace the Facebook search link in `index.html` with the official Facebook Page URL, if available.
- Consider adding a custom domain in Cloudflare Pages after the first deployment.

## Files

- `index.html` — page content and SEO metadata
- `styles.css` — responsive visual design
- `script.js` — mobile navigation and current footer year
- `assets/` — images and logo extracted from the supplied flyer
