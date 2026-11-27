# la-motte_staging

La Motte microsite, based on Sean's rebuild (25 Nov 2026) and updated on 26 Nov 2026 to match the new la-motte.com.

Static site, no build step and no dependencies: open `index.html` or upload the folder to any host.

## What changed from Sean's rebuild
- Sections and headings now follow the la-motte.com shop: Wines, Skincare & Scents, The Collector’s Club, Home & Table, Gifting, Art, Experiences, On the Estate (then Gallery and Contact).
- Removed: Wine Gift Catalogue and Curated Gifting (these products no longer exist on la-motte.com), and the old delivery notes (no longer stated on la-motte.com).
- The Collector’s Club section copies la-motte.com/collectors-club (27 Nov 2026): invitation, R1250 per quarter, benefits and FAQ. It is linked from the hero index, menu and footer; Sean's top bar has no room for a tenth link below 1380px.
- Images: product, wine and art cards use la-motte.com's 4:5 frame. Photos that would lose more than 20% in their frame, and all popup photos, are shown whole on a blurred copy of themselves.

- Every product, artwork, experience and estate venue is taken from la-motte.com as it was on 26 Nov 2026: titles, prices, descriptions, wine details, sold-out status and images. Products are in the same order as their shop ("Newest to Oldest").
- Every card opens a popup with the full details. Buttons go to the exact page on la-motte.com (`/shop/products/...`, `/experiences/...`, `/on-the-estate/...`). Art uses "Contact the Curator", as on their site.
- Design, layout, fonts and scripts are Sean's, unchanged apart from one rule allowing two buttons side by side in a popup.

## Files
- `index.html`: all content
- `assets/css/style.css`: design tokens at the top (colours, fonts)
- `assets/js/main.js`: carousels, detail popup, gallery lightbox, menu, contact form
- `assets/img/shop`, `assets/img/experiences`, `assets/img/estate`: current images from la-motte.com, as WebP
- `assets/img/`: hero, gallery, logos (from Sean's rebuild)
- `assets/video/`: the hiking experience film

## Notes
- Prices and stock are a snapshot of 26 Nov 2026. They do not update automatically when La Motte changes their shop.
- Fonts: Newsreader, Inter and Montserrat (Google Fonts), as Sean set them up. la-motte.com uses the licensed serif "anko".
- Contact form posts to the CA Microsites form (`FRYJHHEER0`) with the same reCAPTCHA key as before. The key must allow the domain this is hosted on.
