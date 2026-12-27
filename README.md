# Rhola Scents

Luxury, mobile-first fragrance storefront for Rhola Scents.

**Live site:** https://gbolahan0x.github.io/rholascents/

## Current experience

- Search, category filtering and price/name sorting
- Eight-product catalog with listed prices and fragrance notes
- Product detail dialog
- Persistent shopping bag with quantity controls (`localStorage`)
- Formatted WhatsApp checkout to `+234 816 818 7528`
- Delivery, payment, returns and FAQ guidance
- SEO, Open Graph and structured-data metadata
- Keyboard focus states, labels and reduced-motion support

## Payment status

OPay online checkout is **coming soon** and is not active. Customers confirm availability, delivery and payment details on WhatsApp before paying. Do not present OPay, Paystack or Flutterwave as live until a merchant account is configured and a real test transaction succeeds.

## Connector / owner inputs needed

1. Confirm the WhatsApp Business number and whether it is the public sales/support line.
2. Choose and configure a payment merchant: OPay, Paystack or Flutterwave; provide only public checkout configuration through a secure setup flow, never secret keys in this repository.
3. Provide official Instagram and TikTok profile links.
4. Confirm whether a custom domain should replace the GitHub Pages URL.
5. Choose analytics (for example GA4 or Plausible) and provide the public measurement/site ID.
6. Provide real licensed product photos, sizes, current prices, stock status and any delivery/returns policy that should be published as fact. Pinterest may be used for visual reference only; do not scrape or hotlink Pinterest images because licensing is unclear and hotlinks can break. Current visuals are free-license Wikimedia Commons photographs stored locally in `images/`; see `images/ATTRIBUTION.md` for source pages, authors and licences. Product images illustrate scent notes and are not photographs of the actual branded bottles; replace with licensed real product photos when available.

## Development

Static site: `index.html` plus local `images/`. Serve the folder locally and open `index.html`; GitHub Pages publishes the repository root, including `images/`.
