# Northline Supply — Catalog & Order Builder

A client-side B2B/D2C storefront and order builder built with HTML, CSS, and vanilla JavaScript. Designed for direct GitHub Pages deployment.

## Files

- index.html — semantic storefront structure.
- styles.css — responsive visual system; no CSS frameworks or icon libraries.
- app.js — demo catalog, Google Sheets CSV synchronization, filtering, cart, discounts, localization, and order dispatch.

## Run locally

Open index.html in a browser. The demo catalog is bundled in app.js, so the storefront loads without a network connection. Google Sheets synchronization requires a published CSV URL and a browser/network path that permits the request (CORS).

## Google Sheets catalog

1. Create a sheet with a header row.
2. Publish the sheet to the web as CSV (Google Sheets: File → Share → Publish to web, choose CSV).
3. Open Data source in the storefront and paste the published CSV URL.
4. Select Sync catalog. If the feed cannot be fetched or parsed, the currently loaded catalog remains available.

Required columns:

| Column | Required | Meaning |
|---|---|---|
| sku | Yes | Unique product code |
| name | Yes | Product name |
| price | Yes | Unit price in USD |
| category | No | Category label |
| stock | No | Available units (defaults to 0) |
| specs | No | Semicolon-separated technical specifications |
| volume_hint | No | Short bulk-pricing note |

The importer also recognizes code, product_name, title, unit_price, quantity, specifications, and description aliases. CSV parsing supports quoted commas, escaped quotes, and embedded newlines.

**Important:** The sheet must be publicly published as CSV. A private spreadsheet URL or an edit URL is not a published CSV feed. Some sheet configurations may block browser requests through CORS; use a published URL that allows browser access.

The source URL is saved in this browser's localStorage. The bundled 12-item catalog is the default fallback.

## Order dispatch

- **Telegram:** Opens Telegram's share composer by default. Optionally enter a merchant Telegram username in Data source settings to open that account with the prepared message.
- **WhatsApp:** Opens a wa.me chat with the prepared message. Enter the merchant's full international phone number (digits only; do not include +) in Data source settings.
- **Copy:** Copies the formatted order summary when clipboard access is permitted by the browser. Clipboard API access generally requires HTTPS or localhost.

Messaging apps receive the order text through the visitor's device. This static application does not transmit orders to a server, create a confirmed order, or validate payment.

Order IDs are generated in the browser for the message. They are not globally unique or reserved by a backend.

## Cart and pricing

- Cart and language preference persist in localStorage on the current browser/device.
- Quantities are clamped to the available stock in the active catalog.
- 5% discount applies at a subtotal of $1,000 or more.
- 10% discount applies at a subtotal of $2,500 or more (replaces the 5% tier).
- Prices and calculations remain in USD regardless of the selected interface language.

## Deploy to GitHub Pages

The repository includes .github/workflows/deploy-pages.yml. Once GitHub Pages is enabled for the repository with **Build and deployment → Source: GitHub Actions**, every push to main triggers deployment. The workflow can also be started manually from the Actions tab.

No build step, package manager, or server is required.

## Privacy and limitations

Catalog configuration, cart contents, language, and merchant contact settings are stored in the browser's localStorage. Do not enter sensitive customer data on a shared device. Because the project is client-side only, it has no authentication, inventory reservation, payment processing, or server-side order archive.
