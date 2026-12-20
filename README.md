# TrendMaster website

A static marketing site for TrendMaster, an MT5 Expert Advisor configured for XAUUSD on M5. It is published with GitHub Pages through the workflow in `.github/workflows/pages.yml`.

## Publishing

The workflow deploys the site files to GitHub Pages whenever changes reach `main`, or when run manually from the Actions tab. In the repository's **Settings > Pages**, set the build and deployment source to **GitHub Actions** if it is not already selected.

## Updating enquiry details

Sales are enquiry-only. No contact channel, price, or checkout has been configured. When confirmed details are available, update the access and enquiries section in `index.html`; do not publish unverified product or performance claims.

The refund notice is a general summary for future sales, not final purchase terms or legal advice. Have the terms reviewed for the seller’s jurisdiction and product before enabling checkout.

## Site files

- `index.html` - page content, trade-entry diagram, interactive EA workflow, replayable monthly P/L chart, and general refund notice
- `styles.css` - responsive visual design
- `.github/workflows/pages.yml` - GitHub Pages deployment
