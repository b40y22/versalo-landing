# Versalo landing page

One-page landing for Versalo (a fictional product): translate a Shopify store into 30 languages in one click.

- Plain HTML, inline CSS and JS, no build step, no external requests.
- Signup form validates in the browser and on success runs
  `window.dataLayer.push({event: "generate_lead", plan: "starter"})`.
- Hosted on GitHub Pages.

Run locally:

```bash
python3 -m http.server 8765
```
