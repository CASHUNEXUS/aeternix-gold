# AETERNIX GOLD

A premium Persian (RTL) jewelry storefront concept by AETERNIX.

## Features
- Responsive luxury black-and-gold interface
- Persian RTL layout
- Market prices fetched from Iran Market Data public JSON feed
- Gold price estimator and karat/pure-gold converter
- Product catalog with category filters and search

## Market data
The website reads `data/latest-toman.json` from Iran Market Data and maps:
- `GOLD_18K_IRR` — 18K gold per gram
- `GOLD_24K_IRR` — 24K gold per gram
- `GOLD_MESGHAL_IRR` — gold per mesghal
- `USD_IRR_FREE` — open-market USD

The browser requests a refresh every five minutes. The upstream dataset is published on an approximately 30-minute schedule, so this is not tick-by-tick pricing. The interface displays the source timestamp and flags stale 18K data. Prices are indicative market data, not a binding quote.

Source: https://iran-market.github.io/

## Run locally
Open `index.html` in a modern browser.

## Publish with GitHub Pages
In the repository, open **Settings → Pages**, choose **Deploy from a branch**, select **main** and **/(root)**, then save.

## Production note
Before using this site for a real jewelry business, confirm the provider's terms, freshness, accuracy and permitted commercial use. For a paid API key, never place the secret in frontend JavaScript or a public GitHub repository; use a server-side proxy (for example, PHP on a hosting account). This GitHub Pages demo has no backend, checkout or payment processing.

© 2026 AETERNIX
