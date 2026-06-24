# picsnip-legal

Static support &amp; legal site for **picsnip** — private, on-device image &amp; video tools (web + iOS).

Plain HTML/CSS (no build step), served via **GitHub Pages** from the repository root on the `main` branch.

## Pages
- `index.html` — landing / hub
- `faq.html` — frequently asked questions
- `terms.html` — Terms of Use
- `privacy.html` — Privacy Policy
- `style.css` — shared "Dark Studio" styling (system fonts, no third-party CDN)
- `favicon.svg`

## Live URLs
Once GitHub Pages is enabled (Settings → Pages → Deploy from branch → `main` / root):

- Home: `https://geba89.github.io/picsnip-legal/`
- Privacy: `https://geba89.github.io/picsnip-legal/privacy.html`
- Terms: `https://geba89.github.io/picsnip-legal/terms.html`
- FAQ: `https://geba89.github.io/picsnip-legal/faq.html`

Use the **Privacy** URL as the App Store "Privacy Policy URL" and the **FAQ** (or home) URL as the "Support URL".

## Editing
Edit the HTML directly and push to `main`; Pages redeploys automatically. Contact email and the "Last updated" dates live inline in each file.

## Notes to finalise
- Confirm the **governing-law** wording in `terms.html` (currently neutral — "maker's country of residence"); name a specific country if you prefer.
- These documents reflect picsnip's actual behaviour (on-device processing; iOS collects no data; the website uses consent-based Google AdSense via Cloudflare). Review before relying on them as final legal text.
